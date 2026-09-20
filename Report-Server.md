# Report Server

`server/ac_server.py` — a minimal report-ingestion and ban-lookup service.
Stdlib-only Python (`http.server` + `sqlite3`), **zero third-party
dependencies**, no kernel involvement.

Deliberately **not an enforcement point**: this project has no game or
matchmaking server to enforce anything against. It's the API a real one would
call.

## Quick start

```sh
AC_SERVER_REPORT_KEY=<report-key> AC_SERVER_ADMIN_KEY=<admin-key> \
    ./server/ac_server.py --host 127.0.0.1 --port 8787 --db ac_server.db
```

Both keys are **required** at startup — the server refuses to run with no auth
configured rather than defaulting to open. A key can never be valid for both
tiers at once (`-old` keys included); the server refuses to start on a
collision.

Point a daemon at it with [`AC_REPORT_URL`/`AC_REPORT_KEY`](Monitoring-Daemon#reporting-to-the-ban-pipeline).

## Endpoints

Two bearer-token tiers:

| Endpoint | Key | Purpose |
|---|---|---|
| `POST /report` | report-key | what the daemon sends |
| `POST /ban` | admin-key | `{client_id, reason}` |
| `POST /unban` | admin-key | `{client_id}` |
| `GET /banned/<id>` | admin-key | what a game server would call |
| `GET /reports/<id>` | admin-key | raw reports for a human to review |

`GET /reports/<id>` pages newest-first via `?limit=`/`?offset=`, capped at 1000
rows per response; bad values get a `400`. Paging exists so history past the
most recent rows stays reachable through the API.

Client IDs are validated against a bounded alnum/`.`/`_`/`-` pattern before
touching the database; report bodies are capped at 4 KiB.

## Reports never auto-ban

A report is a client-side daemon's **unverified claim about itself**, running on
the exact machine a cheat author controls. It can be wrong, spoofed, or replayed
by someone probing for false positives.

Accumulated reports are for a human to review via `GET /reports/<id>` before
deciding to `POST /ban`. Auto-banning on unverified client input would turn a
bug or a spoofed report into a banned real player — a worse failure mode than a
slower human-in-the-loop pipeline. Same design instinct as `--hash --save` never
auto-creating baselines.

## Transports

### TCP (default)

`--host`/`--port`. Plain HTTP — see [No TLS](#no-tls) below.

### Unix domain socket

```sh
AC_SERVER_REPORT_KEY=... AC_SERVER_ADMIN_KEY=... \
    ./server/ac_server.py --unix-socket /run/anticheat/ac_server.sock --db ac_server.db
```

Daemon side: `AC_REPORT_URL=unix:///run/anticheat/ac_server.sock`. Exact same
HTTP/1.1 request, over `AF_UNIX SOCK_STREAM` instead of a network connection.

This is the natural fit when daemon and server are co-located, and it **removes
the plaintext-credential exposure entirely** — there's no network segment for
the `Authorization: Bearer` key to cross. `--host`/`--port` are ignored when set.
Plain TCP keeps working unchanged; this is an additional option, not a
replacement.

**The trust boundary changes, it doesn't just narrow.** For this transport it's
*filesystem permissions on the socket path*, not network reachability:

- The socket is created `0600` (owner-only, same reasoning as the DB file's
  permissions) and the mode is reapplied on every bind. Widen durably with
  `--unix-socket-mode` / `--unix-socket-group` — e.g. `0660` plus a group
  containing only your daemon user, so a different-user daemon can connect
  without a chmod the next restart would undo. Prefer group bits over other
  bits, and name the smallest group possible.
- **`0600` on the socket is not the whole boundary.** It gates *opening* the
  bound socket, not deleting or replacing the path before the server binds. Put
  the socket in a directory writable only by the server's own user — e.g.
  `/run/anticheat/` owned by the service user. Binding refuses group- or
  other-writable parent directories.
- A stale socket file is unlinked before binding, but "stale" is **checked, not
  assumed**: binding refuses the path outright if something is still listening
  on it, or if it exists and isn't a socket.
- Per-source-IP rate limiting doesn't mean much here — every connection shares
  one fixed bucket and is recorded with `source_addr: "unix"`, since there's no
  per-peer network address to key on. `--trust-proxy` is a TCP-only concept and
  is **rejected outright** alongside `--unix-socket`; trusting a client-supplied
  header here would just let that client forge its own `source_addr`.

## Rate limiting

Every endpoint, not just `/report`, is limited per source IP —
`--rate-limit`/`--rate-window`, default 60 requests per 60 s. This bounds a
compromised client flooding ingestion, and stops an attacker freely hammering
`/banned/<id>` to enumerate client IDs or brute-force the admin key.

It's a simple fixed-window counter (so it allows a brief double-rate burst right
at a window boundary), not built for distributed scale — enough to bound abuse
against a single small process, which is the deployment this targets.
`--max-connections` separately caps concurrent handler threads; excess
connections get an immediate `503` + close rather than spawning threads without
bound.

## Retention, push notification, and review

- **Every accepted report is logged to stderr**, one line.
- **`--report-webhook-url`** POSTs each accepted report as JSON from a
  background thread — the push signal for a human reviewer, who otherwise learns
  about new reports only by polling. It **never blocks ingestion**: a bounded
  queue (`--notify-queue-size`, default 1000) drops and counts payloads under
  sustained backpressure rather than stalling the report path, and a dead
  endpoint only logs.
- **Rows are trimmed oldest-first on every insert.**
  `--max-reports-per-client` (default 1000) bounds one `client_id`;
  `--max-total-reports` (default 100000) bounds the whole table — the per-client
  cap alone can't stop someone minting new IDs from growing the file without
  bound. Either cap is disabled with `0`.
- **VACUUM runs on a cadence** (`--vacuum-interval`, default 1000 trimming
  inserts, and only once at least 100 freelist pages are reclaimable), not on
  every insert — VACUUM rewrites the whole file. `0` disables.

## Behavior under failure

- An uncaught exception in a handler — a real disk-full or locked-database
  error, not just a bad request — returns a clean **`500`**, not a dropped
  connection with no response.
- A client disconnecting mid-response is handled quietly rather than logged as a
  bug.
- **`SIGTERM`** (what `systemctl stop` and most orchestrators send) triggers the
  same clean shutdown as Ctrl-C. Without that handler its default disposition
  would hard-kill the process with no Python cleanup.

## No TLS

There is **no TLS in `ac_server.py` itself**. This is plain HTTP, meant for
localhost/LAN or behind a reverse proxy that terminates TLS. That's a real gap
for a production deployment, stated rather than papered over: this is the
minimal version of the pipeline.

If the daemon and server are co-located, [`--unix-socket`](#unix-domain-socket)
sidesteps the gap entirely rather than working around it.

### Behind a reverse proxy

Pass `--trust-proxy` **plus at least one `--trusted-proxy-cidr`** naming only
that proxy, so the rate limiter and each report's recorded `source_addr` use the
real client IP (the last, proxy-authored hop of `X-Forwarded-For`) instead of
the proxy's own address.

`--trust-proxy` without a CIDR **refuses to start**. A peer outside the CIDRs
falls back to the raw TCP peer, exactly as if the header were absent. Keep the
range as small as possible — every reachable peer inside it can forge
`X-Forwarded-For` outright, so a broad subnet shared with untrusted clients
defeats the allowlist. The proxy must be configured to *append* to any existing
`X-Forwarded-For`.

Caddy (automatic cert via Let's Encrypt):

```caddy
ac.example.com {
    reverse_proxy 127.0.0.1:8787
}
```

nginx:

```nginx
server {
    listen 443 ssl;
    server_name ac.example.com;
    ssl_certificate     /etc/letsencrypt/live/ac.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/ac.example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:8787;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

`proxy_add_x_forwarded_for` is the append behavior `--trust-proxy` depends on.

## Key rotation

Keys are static for the life of the process. To avoid a hard cutover where every
daemon and admin client must update in lockstep, each tier accepts one
additional `-old` key during a rotation window (`--report-key-old` /
`--admin-key-old`, or `AC_SERVER_REPORT_KEY_OLD` / `AC_SERVER_ADMIN_KEY_OLD`):

1. Restart with the **new** key as `--report-key`/`--admin-key` and the
   about-to-be-retired one as `--report-key-old`/`--admin-key-old`. Both are
   accepted during this window.
2. Roll every daemon (`AC_REPORT_KEY`) and admin client to the new key.
3. Restart once more without the `-old` flags to finish.

This is **not** zero-downtime in the connection sense — `ac_server.service` is a
plain `Type=simple` unit with no socket activation, so `systemctl restart` still
stops the listener before starting the replacement. What `-old` avoids is a
*coordinated* cutover.

## Deployment

`server/ac_server.service` is a ready-to-copy systemd unit: dedicated non-root
user, `Restart=on-failure`, and standard sandboxing (`ProtectSystem=strict`,
`NoNewPrivileges=true`, …) — the process only ever touches its own DB file and
the network. It relies on the `SIGTERM` handling above for a clean stop, so no
`KillSignal=` override is needed. Install steps are in the comment block at the
top of the file.

## Backups

The `bans` table is the one piece of state that actually matters operationally;
`reports` is useful history but not authoritative. SQLite's online backup handles
this without stopping the server, via the external `sqlite3` CLI — a separate
package on most distros, *not* a Python dependency and not installed just
because `ac_server.py` imports the stdlib `sqlite3` module:

```sh
sudo install -d -m 0700 -o anticheat -g anticheat /var/lib/anticheat/backups
sqlite3 /var/lib/anticheat/ac_server.db ".backup /var/lib/anticheat/backups/ac_server-$(date +%F).db"
```

**The backup directory must exist first** — `.backup` fails with "unable to open
database file" if its parent is missing; it won't create one. Run the `sqlite3`
line from cron or a systemd timer. WAL mode is already enabled
(`Store._connect()`), so this doesn't block concurrent reads/writes.

## Flags

| Flag | Default | Notes |
|---|---|---|
| `--host` | `127.0.0.1` | ignored with `--unix-socket` |
| `--port` | `8787` | ignored with `--unix-socket` |
| `--unix-socket PATH` | off | `AF_UNIX` transport |
| `--unix-socket-mode MODE` | `0600` | reapplied on every bind |
| `--unix-socket-group GROUP` | off | chown before the mode is applied |
| `--db` | `ac_server.db` | created `0600` |
| `--report-key` / `--admin-key` | env | **required** |
| `--report-key-old` / `--admin-key-old` | off | rotation window |
| `--rate-limit` | `60` | per source IP, every endpoint |
| `--rate-window` | `60` | seconds |
| `--max-connections` | see `DEFAULT_MAX_CONNECTIONS` | excess → immediate `503` |
| `--max-reports-per-client` | `1000` | `0` disables |
| `--max-total-reports` | `100000` | `0` disables |
| `--vacuum-interval` | `1000` | trimming inserts; `0` disables |
| `--report-webhook-url` | off | background push |
| `--report-webhook-timeout` | `5` | seconds, per attempt |
| `--notify-queue-size` | `1000` | bounded; drops + counts under backpressure |
| `--trust-proxy` | off | requires `--trusted-proxy-cidr`; TCP only |
| `--trusted-proxy-cidr CIDR` | none | repeatable |

## Tests

| Test | Needs | Covers |
|---|---|---|
| `server/test_server.sh` | nothing | full flow: report → review → ban → query → unban → query |
| `server/test_ratelimiter_unit.py` | nothing | `RateLimiter._buckets` actually shrinks after `_prune()` |
| `server/test_*_unit.py` | nothing | auth dispatch, framing, retention, pagination/quota, logging hygiene, notify/vacuum, unix socket |
| `server/stress_test.sh` | nothing | `$STRESS_CONCURRENCY` workers hammering `/report` for `$STRESS_DURATION` s |

`test.sh`'s baseline-tamper check additionally starts a real `ac_server.py` and
confirms the daemon's report arrives over real HTTP — proof the two sides' wire
format agrees, not just that each compiles. The stress test runs nightly
(`.github/workflows/stress.yml`), not per push:

```sh
STRESS_DURATION=1800 STRESS_CONCURRENCY=50 ./server/stress_test.sh
```

---

Canonical source: `README.md` → "Ban-pipeline reporting", and
`THREAT_MODEL.md`'s Unix-domain-socket note.
