# Configuration

> Design stage: this is the configuration saponetta will read. Nothing is implemented yet.

saponetta reads one TOML file, `/usr/local/etc/saponetta.toml` by default on FreeBSD and `/etc/saponetta.toml` on
Linux (`-config` overrides it). Unknown keys are an error, so a typo never silently falls back to a default.

**Secrets and account identifiers never go in the file.** Every key ending in `_env` names an environment variable,
read at start; a missing variable is an error that names the key. The rc.d script or the systemd unit loads the
variables from a file readable only by root (mode 600). That way the TOML file can live in a repository, even a public
one.

## Example

The paths are FreeBSD's. On Linux, `/var/run/saponetta` becomes `/run/saponetta`, `/var/db/saponetta` becomes
`/var/lib/saponetta` and the binaries live in `/usr/bin`.

```toml
[mpd]
socket         = "/var/run/saponetta/mpd.sock"
crossfade      = 0                         # seconds, sent as mpd "crossfade N"
sample_rate    = 48000                     # anything else is resampled once into the cache
resample_cache = "/var/db/saponetta/cache"

[catalogue]
source  = "https://radio.example.org/tracks.json"   # a URL or a local path
refresh = "5m"

[catalogue.keys]
songs        = "tracks"
breaks       = "jingles"
audio        = "audio"
title        = "title"
artist       = ["requested_by", "by"]      # the first one present wins
kind         = "kind"
default_kind = "ident"

[[catalogue.rewrite]]
prefix = "https://media.example.org/"
to     = "/usr/local/www/radio/"

[rotation]
break_every = 2
kinds       = ["ident", "flash", "spot"]
state       = "/var/db/saponetta/state/rotation.json"

[encoder]
ffmpeg   = "/usr/local/bin/ffmpeg"
fifo     = "/var/run/saponetta/pcm.fifo"
hls_dir  = "/var/db/saponetta/hls"         # private: never served
seg_base = "https://seg.example.org/hls/"

[upload]
endpoint_env          = "SAPONETTA_R2_ENDPOINT"
bucket                = "radio"
prefix                = "hls/"
access_key_id_env     = "SAPONETTA_R2_ACCESS_KEY_ID"
secret_access_key_env = "SAPONETTA_R2_SECRET_ACCESS_KEY"
public_dir            = "/var/db/saponetta/pub"   # live.m3u8 and nowplaying.json
history               = 10

[offair]
dir      = "/var/db/saponetta/off"
base_url = "https://stream.example.org/off/"

[offair.jingles]
manutenzione = "maintenance"   # made with: saponetta jingle maintenance.wav maintenance
spenta       = "off"

[guard]
interval       = "5m"
alerts         = [0.50, 0.75]
threshold      = 0.90
auth_window    = 6                         # segments of 401/403 before SPENTA
account_id_env = "SAPONETTA_CF_ACCOUNT_ID"
api_token_env  = "SAPONETTA_CF_GUARD_TOKEN"
seg_domain     = "seg.example.org"
media_check    = true                      # daily: fetch the newest catalogue audio by its public URL

[notify]
telegram_token_env = "SAPONETTA_TELEGRAM_TOKEN"
telegram_chat_env  = "SAPONETTA_TELEGRAM_CHAT"

[status]
listen      = "127.0.0.1:8090"
inserts_dir = "/var/db/saponetta/inserts"

# Phase 2
[ingest]
listen = ["127.0.0.1:8000", "192.0.2.1:8000"]   # loopback and the VPN address, never public

[[ingest.mount]]
path         = "/live"
password_env = "SAPONETTA_INGEST_LIVE_PASSWORD"

[ingest.ducking]                  # placeholders until set by ear
depth_db   = -12
attack_ms  = 50
release_ms = 800
```

## Sections

### `[mpd]`

| Key | Meaning |
|---|---|
| `socket` | mpd's unix socket. A unix socket is required: mpd accepts absolute `file://` URIs only from local socket clients. |
| `crossfade` | seconds, sent to mpd at start. 0 when the breaks already carry their own silence. |
| `sample_rate` | the rate mpd's output runs at. Files at another rate are converted once, with ffmpeg, into a FLAC in `resample_cache`, keyed by the file's base name. |
| `resample_cache` | directory of the converted files. |

### `[catalogue]`

| Key | Meaning |
|---|---|
| `source` | the track list, a path or an `https://` URL. |
| `refresh` | how often to reload it. A list that fails to load or parse keeps the last good one; an empty one repeats the last good item and alerts. |
| `keys.songs`, `keys.breaks` | the JSON arrays of songs and of breaks. |
| `keys.audio`, `keys.title`, `keys.artist`, `keys.kind` | the fields of each entry. `artist` may list several fields; the first one present wins. |
| `keys.default_kind` | the kind of a break that has none. |
| `rewrite` | `prefix` → `to` pairs that turn public media URLs into local paths for mpd. |

### `[rotation]`

| Key | Meaning |
|---|---|
| `break_every` | a break after every N songs. |
| `kinds` | the break kinds, taken in turn, each from its own deck with no back-to-back repeat. |
| `state` | where the rotation state (cycle, decks, history) is persisted as JSON. |

### `[encoder]`

| Key | Meaning |
|---|---|
| `ffmpeg` | the ffmpeg binary. |
| `fifo` | the PCM fifo written by mpd's `fifo` output. |
| `hls_dir` | ffmpeg's private output directory. The web server must not serve it. |
| `seg_base` | the absolute URL prefix of the segments in the public playlist. |

Segment length (10 s), window (6 segments), bitrate (AAC-LC 128 kb/s) and sample rate (48 kHz) are fixed by design:
Sonos needs AAC at 48 kHz at most and segments of at least 10 s, and the Class A budget assumes one write every
10 s ([plan.md](plan.md#decisions), D4 and D5).

### `[upload]`

| Key | Meaning |
|---|---|
| `endpoint_env` | the R2 S3 endpoint, `https://<account id>.r2.cloudflarestorage.com`. |
| `bucket`, `prefix` | where the segments go. The bucket's lifecycle rule must cover exactly this prefix. |
| `access_key_id_env`, `secret_access_key_env` | an R2 API token with Object Read & Write on this bucket only. |
| `public_dir` | where the public `live.m3u8` and `nowplaying.json` are written (temporary file, then rename). The web server serves this directory. |
| `history` | the number of entries in `nowplaying.json`. |

### `[offair]`

| Key | Meaning |
|---|---|
| `dir` | the jingle segments made by `saponetta jingle`, served by the web server as `immutable`. |
| `base_url` | their public URL prefix, used in the off-air playlist. |
| `jingles.manutenzione`, `jingles.spenta` | the jingle played in each off state. |

### `[guard]`

| Key | Meaning |
|---|---|
| `interval` | how often to read the analytics. 5 minutes is 288 queries a day, far under the API limit. |
| `alerts` | fractions of each free allowance (projected to month end) that send one alert each, once a month. |
| `threshold` | the fraction, projected or to date, that sends the station IN MANUTENZIONE. |
| `auth_window` | consecutive segments refused with 401/403 that send the station SPENTA. |
| `account_id_env` | the Cloudflare account id, for the analytics filter and the custom domain API. |
| `api_token_env` | a token with Account Analytics Read and R2 write (to disable and re-enable the custom domain), nothing else. |
| `seg_domain` | the custom domain disabled when off air. |
| `media_check` | once a day, fetch the newest catalogue audio by its public URL and alert if it is missing. |

### `[notify]`

| Key | Meaning |
|---|---|
| `telegram_token_env`, `telegram_chat_env` | a bot dedicated to saponetta's alerts, and the chat it writes to. |

### `[status]`

| Key | Meaning |
|---|---|
| `listen` | the control API address. A non-loopback address is refused. |
| `inserts_dir` | `POST /insert` only accepts files under this directory. |

### `[ingest]` (phase 2)

| Key | Meaning |
|---|---|
| `listen` | addresses for Icecast sources: loopback and a VPN interface. Never a public address. |
| `mount` | one entry per mount: `path` and `password_env`. |
| `ducking` | how far and how fast the music ducks under the voice. Defaults are set by ear. |

## Environment

The variable names are whatever the `*_env` keys say. With the example above:

| Variable | Content |
|---|---|
| `SAPONETTA_R2_ENDPOINT` | `https://<account id>.r2.cloudflarestorage.com` |
| `SAPONETTA_R2_ACCESS_KEY_ID`, `SAPONETTA_R2_SECRET_ACCESS_KEY` | the uploader's R2 token |
| `SAPONETTA_CF_ACCOUNT_ID` | the account id |
| `SAPONETTA_CF_GUARD_TOKEN` | the guard's API token |
| `SAPONETTA_TELEGRAM_TOKEN`, `SAPONETTA_TELEGRAM_CHAT` | the alerts bot and chat |
| `SAPONETTA_INGEST_LIVE_PASSWORD` | the `/live` mount's password (phase 2) |

## mpd

saponetta adds files by absolute path, so mpd needs no music database. The parts that matter:

```
user             "saponetta"
bind_to_address  "/var/run/saponetta/mpd.sock"

audio_output {
    type    "fifo"
    name    "hls"
    path    "/var/run/saponetta/pcm.fifo"
    format  "48000:16:2"
}
```

On FreeBSD this is `/usr/local/etc/musicpd.conf`.

## ffmpeg

saponetta builds the argument list itself; it is not configurable beyond the paths and `seg_base`:

```
-hide_banner -loglevel warning
-f s16le -ar 48000 -ac 2 -i <fifo>
-c:a aac -b:a 128k
-f hls -hls_time 10 -hls_list_size 6 -hls_delete_threshold 5
-hls_flags delete_segments+program_date_time+temp_file+independent_segments
-hls_start_number_source epoch
-hls_base_url <seg_base>
-hls_segment_filename <hls_dir>/seg%d.ts <hls_dir>/live.m3u8
```

`-hls_start_number_source epoch` keeps segment names unique across restarts. `delete_segments` only cleans the private
directory: nothing is ever deleted from R2 by saponetta. If mpd's fifo output turns out not to be paced in real time
(plan Task 6), `-readrate 1` is added.
