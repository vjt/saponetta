# Operations

> Design stage: the commands, endpoints and service files below describe saponetta as it will be built.

## Command line

```
saponetta [-config FILE]                      run the station
saponetta [-config FILE] jingle IN.wav NAME   encode an off-air jingle once
saponetta [-config FILE] status               print GET /status
saponetta [-config FILE] off REASON           go off air (manutenzione or spenta)
saponetta [-config FILE] on                   back on air
saponetta [-config FILE] skip                 skip the current item
```

`status`, `off`, `on` and `skip` are thin clients of the control API at `[status] listen`.

`jingle` encodes `IN.wav` with the stream's settings (AAC-LC 128 kb/s, 48 kHz, 10 s MPEG-TS segments, a VOD playlist)
into `[offair] dir`, as `NAME-<sha8>-<i>.ts` plus `NAME.m3u8`. The content hash in the names makes the segments safe to
serve as `immutable`. The off-air playlist copies the entries of `NAME.m3u8`.

## Control API

HTTP on `[status] listen`, loopback only (saponetta refuses to start on any other address).

| Request | Effect |
|---|---|
| `GET /status` | JSON: state and reason, now playing, the queue, the last upload, upload failures, month-to-date operations per R2 class and % of the free allowance, whether a live source is on (phase 2) |
| `POST /off {"reason": "manutenzione"}` | go off air with that reason's jingle (the kill switch) |
| `POST /on` | back on air (the only way back) |
| `POST /insert {"path": "…"}` | play a pre-rendered file next; it must be under `[status] inserts_dir` |
| `POST /request {"id": "…"}` | play a catalogue song next; it counts as heard in the current cycle. Unknown id: 404 |
| `POST /skip` | skip the current item |

From the origin:

```sh
curl -s 127.0.0.1:8090/status
curl -s -X POST 127.0.0.1:8090/off -d '{"reason":"manutenzione"}'
curl -s -X POST 127.0.0.1:8090/on
```

## Going off air and back

- **Automatic:** at 90 % of a free allowance, IN MANUTENZIONE; when R2 refuses the PUTs for a whole window, SPENTA.
  The jingle plays, players stop, a Telegram message goes out. Nothing moves to the origin
  ([architecture.md](architecture.md#states)).
- **Kill switch:** `saponetta off manutenzione` (jingle, then the end of the stream). Or stop the service: the playlist
  goes stale and the listening page says «off air».
- **Back on air:** `saponetta on`, only after checking the cause: a new month with room in the free allowance, or the
  payment fixed. The turn of the month never does it.

## Logs and alerts

- saponetta logs to stdout and stderr: `/var/log/saponetta.log` through `daemon -o` on FreeBSD, the journal on Linux.
  Every ffmpeg exit is logged with its status.
- Telegram: the escalating usage alerts (50 % and 75 % projected, once a month each), every state change, blind-guard
  alerts, upload failures, the daily media check, and one daily line with month-to-date operations per class and the
  projected bill (always $0 while the guard works).
- No per-listener counts by design. For an estimate, divide the `.ts` requests per hour in the zone analytics by 360.

## FreeBSD

Packages: `pkg install musicpd`. musicpd depends on ffmpeg, so the full ffmpeg package comes with it (with SRT and
LAME enabled). Nothing else is needed: saponetta is one static binary.

```sh
pw useradd saponetta -d /var/db/saponetta -s /usr/sbin/nologin
install -d -o saponetta -m 0750 /var/db/saponetta \
    /var/db/saponetta/hls /var/db/saponetta/pub /var/db/saponetta/off \
    /var/db/saponetta/cache /var/db/saponetta/state /var/db/saponetta/inserts \
    /var/run/saponetta
install -m 0555 saponetta-freebsd-amd64 /usr/local/bin/saponetta
install -m 0600 /dev/null /usr/local/etc/saponetta.env   # then fill it in
```

The web server must be able to read `pub/` and `off/` (add its user to the `saponetta` group, or adjust the modes).

`/usr/local/etc/rc.d/saponetta`:

```sh
#!/bin/sh

# PROVIDE: saponetta
# REQUIRE: LOGIN NETWORKING musicpd
# KEYWORD: shutdown

. /etc/rc.subr

name=saponetta
rcvar=saponetta_enable

load_rc_config $name

: ${saponetta_enable:="NO"}
: ${saponetta_user:="saponetta"}
: ${saponetta_config:="/usr/local/etc/saponetta.toml"}
: ${saponetta_log:="/var/log/saponetta.log"}
# saponetta_env_file is handled by rc.subr: the file is sourced and its variables exported.

pidfile="/var/run/saponetta/daemon.pid"
command="/usr/sbin/daemon"
command_args="-r -P ${pidfile} -o ${saponetta_log} /usr/local/bin/saponetta -config ${saponetta_config}"
start_precmd="saponetta_precmd"

saponetta_precmd()
{
	install -d -o ${saponetta_user} -m 0750 /var/run/saponetta
	[ -e "${saponetta_log}" ] || install -o ${saponetta_user} -m 0640 /dev/null "${saponetta_log}"
}

run_rc_command "$1"
```

`daemon -r` restarts saponetta if it exits. The rc.d `${name}_user` setting makes rc.subr run the command as that
user.

`/etc/rc.conf`:

```sh
musicpd_enable="YES"
saponetta_enable="YES"
saponetta_env_file="/usr/local/etc/saponetta.env"
```

`/usr/local/etc/saponetta.env` (mode 600, owned by root):

```sh
SAPONETTA_R2_ENDPOINT="https://<account id>.r2.cloudflarestorage.com"
SAPONETTA_R2_ACCESS_KEY_ID="…"
SAPONETTA_R2_SECRET_ACCESS_KEY="…"
SAPONETTA_CF_ACCOUNT_ID="…"
SAPONETTA_CF_GUARD_TOKEN="…"
SAPONETTA_TELEGRAM_TOKEN="…"
SAPONETTA_TELEGRAM_CHAT="…"
```

Configuration under `/usr/local/etc` is worth keeping in version control on the origin.

## Linux

Packages: `mpd` and `ffmpeg` from the distribution. Paths: `/etc/saponetta.toml`, `/etc/saponetta.env` (mode 600),
`/var/lib/saponetta`, `/run/saponetta`.

`/etc/tmpfiles.d/saponetta.conf`, so the socket and fifo directory exists before mpd starts:

```
d /run/saponetta 0750 saponetta saponetta -
```

`/etc/systemd/system/saponetta.service`:

```ini
[Unit]
Description=saponetta HLS radio director
Requires=mpd.service
After=mpd.service network-online.target
Wants=network-online.target

[Service]
User=saponetta
Group=saponetta
EnvironmentFile=/etc/saponetta.env
ExecStart=/usr/bin/saponetta -config /etc/saponetta.toml
Restart=always
RestartSec=2
StateDirectory=saponetta
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
ReadWritePaths=/var/lib/saponetta /run/saponetta

[Install]
WantedBy=multi-user.target
```

mpd runs as `saponetta` too (`user` in `/etc/mpd.conf`, or a drop-in for `mpd.service`), so both can use the socket
and the fifo.

## Building

saponetta is pure Go with no cgo: one static binary per target.

```sh
make test          # go test ./...
make vet           # go vet ./...
make freebsd       # dist/saponetta-freebsd-amd64, built in the golang docker image
make hygiene       # see below
```

`make freebsd` runs
`docker run --rm -v $PWD:/src -w /src -e CGO_ENABLED=0 -e GOOS=freebsd -e GOARCH=amd64 golang:1.26.11 go build -trimpath -o dist/saponetta-freebsd-amd64 ./cmd/saponetta`,
so the build host needs docker but no Go.

`make hygiene` fails if a tracked file contains an IPv4 or IPv6 literal outside 127.0.0.0/8, 192.0.2.0/24 and
2001:db8::/32, or matches a line of the denylist at `$SAPONETTA_HYGIENE_DENY`. The denylist (your real hostnames, ids
and the like) lives outside the repository; CI runs the IP check only.
