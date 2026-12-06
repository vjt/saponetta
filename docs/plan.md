# saponetta: implementation plan

> **For agentic workers:** use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans
> to implement this plan task by task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** one shared, continuous radio programme as live HLS on `stream.example.org`, played out on a FreeBSD VPS (the
origin) and served from Cloudflare R2. It must survive going viral with nobody pressing buttons, and cost nothing.

**Architecture** ([architecture.md](architecture.md)): on the origin (FreeBSD packages only), mpd plays the queue to
a raw PCM fifo and ffmpeg encodes it into 10 s AAC HLS segments. saponetta, a single Go binary, is the director:

- it keeps mpd's queue full, following the juke-box site's rotation rules;
- it puts requests and pre-rendered spoken inserts at the head of the queue;
- it uploads each segment to R2 (`seg.example.org`) with exactly one PUT;
- only **after** that PUT does it rewrite the public playlist and `nowplaying.json`, as static files that the origin's
  nginx serves on `stream.example.org` behind the CDN (playlist edge TTL 5 s, Tiered Cache on). The playlist only ever
  names segments already on R2. Always on; idle mode is a [future optimization](future.md);
- it runs the **zero-cost guard**: it reads Cloudflare GraphQL every 5 minutes and sends escalating Telegram alerts.
  - If any R2 free allowance is projected past **90 %** by month end, the stream goes IN MANUTENZIONE.
  - If R2 refuses the uploads (suspended), it goes SPENTA.
  - Either way it stops uploading and the origin serves a static playlist (jingle + `EXT-X-ENDLIST`). Recovery is
    manual, and the segments never fail over to the origin;
- in phase 2 it takes live DJ sources over the Icecast source protocol (BUTT), mixed over ducked music. SRT and a web
  app are optional after that.

Listeners touch only the CDN. Cache misses go to R2 (audio) or to the origin (small text).

**Tech stack:** Go 1.26 (stdlib, `BurntSushi/toml`, `fsnotify/fsnotify`), musicpd 0.24.20 and ffmpeg 9.0.2 from
FreeBSD packages, Cloudflare R2 (S3 API, SigV4), the Cloudflare cache with Smart Tiered Cache, Cloudflare GraphQL
Analytics, the Telegram Bot API, nginx on the origin (`stream.`: page, playlist, `nowplaying.json`, off-air jingles),
optionally Home Assistant (a Sonos button).

**Requirements** (the operator's rulings):

- the juke-box site stays as it is; the stream is separate and opt-in;
- HLS on `stream.example.org`;
- R2 is the live origin from day one;
- **pay zero:**
  - the guard goes off air before the R2 free allowance runs out (IN MANUTENZIONE);
  - on an R2 suspension the station goes SPENTA;
  - **never** an automatic failover of the segments to the origin: the origin must not take the listener load;
  - recovery is manual; there is no listener cap;
  - a card limit set at the bank is only a backstop;
- no liquidsoap, no docker, no separate playout box: mpd and ffmpeg on the origin, directed by saponetta;
- no Icecast daemon;
- moving the site's media to R2 is step 0 of the deployment;
- the crossfade comes from mpd (0 s in the reference deployment); talk-over comes from a second voice input with
  ducking, after a pacing spike.

---

## Decisions

| # | Decision | Why |
|---|---|---|
| D1 | **Audio (segments, media) on R2 + the Cloudflare cache from day one.** The origin is the playout and the origin of the small text files and the off-air jingles, **never** of live audio. | R2 reads depend on cache misses per location or upper tier, not on listeners. With Smart Tiered Cache that is 2.6 % of the free reads at any listener count ([costs.md](costs.md)). It is also the Developer Platform path that the CDN terms prescribe for audio ([costs.md](costs.md#cloudflare-terms)). |
| D2 | **Pay zero = a guard that goes off air before the free allowance runs out** (D15). No listener cap, no failover. | A failover would move the segment load onto the origin, which is ruled out. A cap at the edge needs a Worker on every playlist poll, and Workers bill cache hits too: ≈**$84 a month at 1k listeners, ≈$831 at 10k**. Free Workers run out after ≈17 minutes a day at 1k. |
| D3 | **Two hostnames.** `stream.example.org` is proxied to the origin: page, `live.m3u8` (`max-age=5`) and `nowplaying.json` (`max-age=30`). `seg.example.org` is the R2 custom domain for the segments. The playlist names segments by absolute URL (`-hls_base_url https://seg.example.org/hls/`). | Splitting paths on one hostname needs an Origin Rule with a DNS record or Host override, which is **Enterprise-only** (Free has 10 Origin Rules with destination port only). A small text playlist on the free CDN is not «large files». R2 writes drop to 259k a month (26 % of free). Listeners hear ≥30 s behind the encoder, so a 30 s-old now-playing file is still ahead of them. |
| D4 | **10 s segments, 6 in the window, 5 kept past it.** | Sonos asks for segments of ≥10–15 s. R2 writes: 10 s = 26 % of the free allowance, 6 s = 43 %. The cost is ≈40–46 s of end-to-end delay. |
| D5 | **AAC-LC 128 kb/s, 48 kHz stereo, MPEG-TS** (ffmpeg's native `aac`). | Sonos HLS is AAC only («MP3 under HLS» is unsupported) and the limit is 48 kHz. All the reference songs are 48 kHz. |
| D6 | **Now playing = `nowplaying.json` (history with start times) + `#EXT-X-PROGRAM-DATE-TIME`.** No ID3. | Timed ID3 with ffmpeg's hls muxer would need a separate timed-metadata input, which is not cheap. Program date time costs one flag. The page matches the date it is playing against the history. |
| D7 | **Resample cache in saponetta:** files that are not at 48 kHz (breaks, TTS inserts) get a cached 48 kHz FLAC through ffmpeg/swr before they are queued. | The FreeBSD musicpd package is built with `SOXR=off` and `SAMPLERATE=off` (measured), so mpd would use its built-in fallback resampler, which the MPD documentation calls low quality (*H*: from the MPD docs, not re-read). |
| D8 | **Crossfade = mpd `crossfade N`**, set by saponetta from the configuration; **0 s** in the reference deployment. | Native. The reference breaks already carry 1 s of silence at each end, and N > 1 would eat it. |
| D9 | **One timeline**, rules ported from the site's player: a shuffle cycle, a break every 2 songs, ident/flash/spot each from its own deck. | It is the real radio. The site keeps its per-listener juke-box. |
| D10 | **Live is phase 2:** talk-over with ducking on a second voice input. **Spike first** (Task L1) between (A) ffmpeg with two PCM inputs, `sidechaincompress` + `amix`, and (B) saponetta as the one clock, mixing in Go and feeding one PCM stream to ffmpeg. | The risk is two pipes with two clocks: stalls, drift, silence. The spike settles it with numbers. |
| D11 | **Ingest:** saponetta itself speaks the **Icecast source protocol** (PUT with `Expect: 100-continue`, legacy SOURCE, the OPTIONS probe). Bound to the VPN and loopback only; one password per mount. The first live is **BUTT on a laptop**. **Optional, after that first live:** an SRT listener (an ffmpeg child) for Larix on a phone, and a saponetta web app (phone microphone + controls), only if no phone app is good enough («don't reinvent BUTT»). | No Icecast daemon. Phones already have apps: Icefall (Icecast, free) and Larix (SRT, free with in-app purchases). |
| D12 | **Sonos = `x-rincon-mp3radio://stream.example.org/hls/live.m3u8`** through the CDN; an HTTP to HTTPS redirect is fine. | **Measured:** a plain `https://…m3u8` gives UPnP error 701. The `x-rincon-mp3radio://host/path` form plays, with `Sonos/86.11` fetching the playlist and the segments. That test was 60 s of VOD served by nginx on another host behind Cloudflare, whose `http://` answers `301 → https://` at the edge (measured): the Sonos followed the redirect, so the stream host does NOT need plain HTTP. In that test the segments were on the same host. Live, with segments as **absolute https URLs on `seg.`**, is re-tested at volume 0 (Task 11). A LAN Icecast fallback is dropped. |
| D13 | **Build:** `CGO_ENABLED=0 GOOS=freebsd GOARCH=amd64` inside the `golang:1.26.11` docker image on the build host. | The build host has no Go, and docker is there (measured). One static binary, copied to the origin, rc.d. |
| D14 | **No explicit segment deletes.** The R2 lifecycle rule (1 day, `hls/`) removes old segments. | No race between a playlist cached at the edge and a segment already deleted. DeleteObject is free anyway. Storage stays ≤ ≈2.8 GB (1 day at 128 kb/s, lifecycle granularity), $0. One code path fewer. |
| D15 | **Two off-air states, same mechanics.** **IN MANUTENZIONE** (jingle 1): Class A, Class B or storage projected at month end ≥ **90 %** of the free allowance, or already ≥ 90 % to date. The projection is month-to-date + max(month-to-date rate, last-24 h rate) × days left. **SPENTA** (jingle 2): R2 answers 401/403 to the PUTs for one whole window (6 segments, 60 s), which is what a suspension after a declined payment looks like. **Mechanics:** stop uploads, `mpd pause`, stop ffmpeg. `live.m3u8` becomes static: `EXT-X-DISCONTINUITY`, the jingle's segments, `EXT-X-ENDLIST`. The origin serves the jingle segments under `/off/`, `immutable`. `nowplaying.json` says `{"state":"off","reason":…}`. The `seg.` custom domain is disabled so leftover or hostile reads stop reaching R2. **Recovery is manual only** (`POST /on`), never automatic, not even at the turn of the month. 5xx and timeouts only alert. | **Why 90 %:** the guard checks every 5 minutes. The fastest legitimate use is the Tiered-off ceiling (33 reads/s), which needs ≈8.4 h to burn the last 10 % of Class B (1M) and ≈1,000 h for Class A. The margin covers the check interval plus an undocumented GraphQL delay even if it is hours, and nothing legitimate goes past it. A hostile flood can ([costs.md](costs.md#attack-tail)); the bank-side card limit is the backstop for that. ENDLIST makes players stop instead of polling forever. The jingle is a few immutable segments, so the origin serves each one about once per cache tier. |

**Rejected:**

- liquidsoap (the operator's call; it is the upgrade path if saponetta's mixer ever runs short).
- An Icecast daemon (the operator's call).
- A public long-lived MP3 stream: one origin connection per listener, and 10k × 128 kb/s = 1.28 Gb/s, more than the
  origin's 1.13 Gb/s measured peak on a 1 Gbit/s port.
- Cloudflare Stream: $1 per 1,000 minutes delivered, so 1k listeners × 1 h a day = $1,800 a month.
- A fixed-price VPS for the audio (≈€5–6 a month, 20 TB): a fixed fee for audio that R2 serves for free, and a
  failover is excluded anyway.
- Free platforms (Zeno.fm, YouTube Live), *H*: automated content matching on parody songs and the content policies;
  both insert their own ads.

## Measurements

2026-12-06. **M** = measured, **H** = hypothesis.

- **M** The reference juke-box site (a private repository):
  - its deploy script copies `htdocs/` to the origin with rsync (no `--delete`);
  - `tracks.json` holds `tracks` (51 songs; `audio` = `audio/<id>-<md5 8>.mp3`; `requested_by`) and `jingles`
    (33 breaks; `kind` = ident by default, flash, spot; `by`);
  - the player rules: `BREAK_EVERY = 2`; the kinds ident, flash and spot in rotation; one deck per kind with no
    back-to-back repeat; a cycle plays every song once;
  - the player derives its spectrum image URL with `^audio\/(.*)\.mp3`.
- **M** Audio: 85 files, 265 MB. 61 are 48 kHz (every song), 24 are 44.1 kHz (spots, flashes, a few idents). VBR
  177–201k or CBR 128/192k; 5 embed cover art. `video/`: 5 mp4, 8.3 MB.
- **M** The reference zone:
  - Cloudflare **Free** plan; SSL **Full**; **Browser Cache TTL 14400 s**; **Tiered Cache off** (before this plan);
    Always Use HTTPS off.
  - The site's mp3s come back `cf-cache-status: HIT`.
- **M** The origin:
  - FreeBSD 14.5, a few vCPUs, CPU ≈90 % idle over 7 days.
  - Network: egress average ≈0.45 Mb/s, **30-day peak 1.13 Gb/s**.
  - Packages: **musicpd 0.24.20** (1.4 MiB, 15 dependencies; `CURL FFMPEG LAME OPUS FLAC VORBIS SNDFILE` on,
    `SOXR SAMPLERATE MAD SHOUTCAST` off). It **depends on `ffmpeg`**, so the full **ffmpeg 9.0.2** package (40 MiB,
    39 dependencies, `SRT=on`, `LAME=on`) comes with it.
  - Go 1.26.11 is installed. nginx has the stream module (dynamic, not loaded), realip and dav.
- **M** The build host: no `go`; docker 26.1.5; `golang:1.26.11` exists for arm64; rclone 1.60.1 has the Cloudflare
  provider.
- **M** Sonos: two Play:1 on S2 `86.11-82170`. The test on one of them is summarized in D12.
- **M** Source protocols, read from the code:
  - libshout `proto_http.c`: an `OPTIONS *` probe reads `Allow:`. With PUT allowed it sends
    `PUT <mount> HTTP/1.1` + `Expect: 100-continue` (4 s wait); otherwise `SOURCE <mount> HTTP/1.0`. Both carry
    `Authorization: Basic`, `Content-Type`, `ice-*`. A «poke» sends `Content-Length: 0`.
  - ffmpeg `icecast.c`: PUT with `chunked_post=0` and `send_expect_100=1`; `-legacy_icecast 1` switches to SOURCE.
    Headers `Ice-Name/-Description/-URL/-Genre/-Public`.
  - Go's `net/http` cannot read a raw streaming body with no length, so ingest parses the request and hijacks the
    connection (Task L2).
- **M** iPhone apps (App Store listings):
  - **Icefall: Icecast Stream Client**: free, Icecast 2, iOS 12+.
  - **iziCast**: $7.99, Icecast/Shoutcast/RTMP.
  - **Larix Broadcaster**: free with in-app purchases; SRT caller, listener and rendezvous; an audio-only mode. One
    user review reports a time limit on self-hosted endpoints in the free tier (*H*).
- **H** BUTT's exact Icecast handshake is not read; the matrix in Task L2 tests it. Whether the mpd `fifo` output paces
  at real time is checked in Task 6 and Task L1.

## Cost

The full model, the Cloudflare terms and the zero-cost audit are in [costs.md](costs.md). The numbers this plan
depends on:

- **Class A (writes):** segments only, always on: 8,640 a day = **259,200 a month, 26 % of the free 1M**, $0. At 6 s
  segments it would be 43 %.
- **Class B (reads, cache misses only):** 259,200 per cache location per month. With Smart Tiered Cache, ≈0.26M at
  any listener count (2.6 % of the free 10M). With Tiered Cache off, the ceiling (every Cloudflare city, D = 330) is
  85.5M ($27.19), which would cross 90 %: **Smart Tiered Cache is mandatory.**
- **Storage:** ≤ ≈2.8 GB of segments (lifecycle granularity) + ≈0.3 GB of media, 31 % of the free 10 GB.
- **Attack tail:** junk misses past the WAF count as Class B. On `seg.`, the overshoot after the guard trips is about
  attack rate × (5 min + GraphQL delay): 5,000 r/s × 10 min = 3M, of which 2M past the margin = $0.72.
- **Origin load:** ≈0.23 requests/s and ≈2 kb/s with Tiered Cache on; ≈77 requests/s and ≈0.66 Mb/s at the Tiered-off
  ceiling. Trivial either way.
- **Assumption:** the station is the only R2 user on the account, so the whole free allowance is its own.

## Global constraints

- **Spend: zero.** The guard keeps every R2 class under 90 % of the free allowance. The bank-side card limit is only a
  backstop. No Workers, no Stream, no paid feature ([costs.md](costs.md#zero-cost-audit)).
- **Listeners** reach only the CDN. Cache misses reach R2 for audio (`seg.`, `media.`), and the origin only for small
  text and the off-air jingles (`stream.`: page, playlist, `nowplaying.json`, `/off/`).
- **Smart Tiered Cache on** for the zone.
- **The stream host may redirect HTTP to HTTPS**: the Sonos test followed a 301 to https (measured). Re-checked on
  `stream.` in Task 11.
- **The juke-box site:** player, requests and votes unchanged. Allowed: the media base URL with a one-line spectrum
  regex fix (step 0), and an optional link to the stream.
- **The origin:**
  - the new packages are **musicpd + ffmpeg only**;
  - changes under `/usr/local/etc` and `/etc` are kept under version control.
- **saponetta is a PUBLIC repository:**
  - English; no hostnames, IPs, zone or account ids, or keys in code, tests, examples or history;
  - examples use `example.org`, 192.0.2.0/24 and 2001:db8::/32;
  - the hygiene check's denylist lives **outside** the repository, in the deployment's private repository;
  - secrets come only from the environment, loaded by rc.d from a mode-600 file.
- **Ingest** (phase 2) binds to loopback and the origin's VPN address only. Nothing public.
- **Nothing plays on a speaker** without the operator's go. Sonos tests run at volume 0 and muted.
- **The R2 bucket:** `hls/` (segments only), `audio/` and `video/` (media). **The lifecycle covers `hls/` only.**
- **Hostnames:**
  - `stream.example.org`: proxied to the origin.
  - `seg.example.org`: R2 custom domain, segments.
  - `media.example.org`: R2 custom domain, juke-box media.
- **saponetta:** `go test ./...`, `go vet ./...`.

## Review focus

1. **A bucket-wide lifecycle rule deletes the juke-box.** The rule is prefix `hls/` only. The deployment's step 0
   checks it, and the guard's daily media check (Task 8) fetches the newest `audio/` object.
2. **The zone's 4 h Browser Cache TTL overrides the playlist's `max-age=5`**, so the stream freezes in browsers. The
   Cache Rule says «Browser TTL: respect origin». Task 10 verifies it with `curl -sI`.
3. **ffmpeg restarts and segment names repeat**, so the CDN serves day-old immutable audio.
   `-hls_start_number_source epoch` is in the args builder test (Task 6), and the Task 6 run restarts ffmpeg and checks
   that names never repeat.
4. **The playlist on the origin names a segment that isn't on R2 yet.** The 404 gets cached by the CDN (by default it
   caches 404s for a few minutes, with no headers needed) and breaks that segment for a whole location. Also: a
   segment cached without CORS headers (fetched by a Sonos or by native Safari, with no `Origin`) then breaks hls.js.
   - Fixes: saponetta rewrites the public playlist only after the PUT succeeded, so it lists only segments already on
     R2, and the `seg.` host always sends `Access-Control-Allow-Origin: *` through a response-header Transform Rule.
   - Checks: Task 7 tests `TestPlaylistPublishedOnlyAfterPut` and `TestOnePutNoHeadNoList`; Task 10 checks ACAO on a
     HIT fetched without `Origin`, and ≈360 Class A per hour.
5. **The guard goes blind** (a GraphQL error, or zero Class A while uploads succeed), so the station runs past the
   free allowance. A Task 8 test says this means «guard blind» plus an alert, never «$0».

---

## File structure

**This repository, `github.com/vjt/saponetta`:**

- `cmd/saponetta/main.go`: flags, subcommands, config, wiring, signals.
- `internal/config/`: TOML config; secrets from the environment (`*_env` keys).
- `internal/catalogue/`: the track list from a file or URL; configurable JSON keys; URL → local path rewrite; keeps the
  last good copy.
- `internal/rotation/`: queue rules (cycle, break every N, kind decks, requests and inserts first).
- `internal/resample/`: the 48 kHz FLAC cache through ffmpeg for sources at other rates.
- `internal/mpd/`: a minimal MPD protocol client over a unix socket (`command`, `idle`).
- `internal/director/`: keeps the queue one item ahead; crossfade; now-playing history.
- `internal/encoder/`: the ffmpeg supervisor and args builder.
- `internal/hls/`: the media playlist parser and directory watcher.
- `internal/s3/`: SigV4 `PutObject`/`DeleteObject`, nothing else.
- `internal/uploader/`: one PUT per segment, then an atomic rewrite of the public playlist and `nowplaying.json`; the
  off-air playlist.
- `internal/guard/`: GraphQL usage, classes, projection, escalating alerts, the off-air states (IN MANUTENZIONE /
  SPENTA) with the `seg.` custom domain toggle, and the manual `On`.
- `internal/notify/`: Telegram `sendMessage`.
- `internal/status/`: loopback HTTP: `GET /status`, `POST /off`, `POST /on`, `POST /insert`, `POST /request`,
  `POST /skip`.
- Phase 2: `internal/ingest/` (Icecast source protocol) and `internal/mix/` (the voice path; the Go mixer if the spike
  picks B). Optional: `internal/web/` (the web app) and `internal/srt/` (the ffmpeg listener child).
- `examples/saponetta.toml`, `examples/mpd.conf`, `examples/rc.d/saponetta`, `examples/saponetta.service`.
- `Makefile` (`test`, `vet`, `freebsd` via docker `golang:1.26.11`, `hygiene`), `.github/workflows/test.yml`,
  `README.md`, `docs/`, `LICENSE` (MIT).

**The deployment's private repository** (not here):

- the real `saponetta.toml` (no secrets) and `mpd.conf`;
- a reference copy of the rc.d script (the copy of record is under version control on the origin);
- the listening page and the vendored hls.js;
- a deploy script that builds saponetta and ships the binary, the configuration and the page to the origin;
- the hygiene denylist;
- the sources of the two off-air jingles (text-to-speech placeholders until real ones are recorded);
- the step 0 changes to the juke-box site.

**On the origin:**

- `/usr/local/etc/rc.d/saponetta`; `rc.conf`: `saponetta_enable`, `saponetta_env_file`, `musicpd_enable`.
- `/usr/local/etc/musicpd.conf`.
- the nginx vhost for `stream.` (page + `/var/db/saponetta/pub/` under `/hls/`, and `/off/` for the jingle segments,
  `immutable`).
- `/var/db/saponetta/{hls,pub,off,cache,state,inserts}` (`hls/` = ffmpeg's private output, `pub/` = the public
  playlist and `nowplaying.json`, `off/` = the jingle segments) and `/var/run/saponetta/{mpd.sock,pcm.fifo}`.
- Secrets: `/usr/local/etc/saponetta.env` (mode 600).

---

## Phase 0: the juke-box media to R2 (the deployment's step, goes first)

Not saponetta's code: the reference deployment moves the juke-box site's media to R2 before the stream exists. The
site's build script prefixes every `audio`/`video` path with `https://media.example.org/` (tested; an empty prefix
restores the relative paths and is the rollback); the player's spectrum regex becomes
`/(?:^|\/)audio\/(.*)\.mp3(#.*)?$/` and nothing else in the player changes; the deploy script uploads `audio/` and
`video/` with rclone and `Cache-Control: public, max-age=31536000, immutable` before the usual copy to the origin; the
site's CSP allows `media-src https://media.example.org`. Verified read-only: a ranged request answers 206, `immutable`,
HIT on the second request; a path outside `/audio/` and `/video/` answers 403; the lifecycle has exactly one rule,
prefix `hls/` (Review focus 1); and in a browser at volume 0 the audio loads from `media.`, seeking works, the spectrum
shows, a video break plays, and there is no CSP error. Details in [deployment.md](deployment.md#step-0-the-juke-box-media-to-r2).

## Phase 1: saponetta + HLS (no live)

Every Go task follows the same cycle:

1. write the failing tests;
2. `go test ./internal/<pkg>/ -run <Name> -v` → FAIL;
3. implement;
4. → PASS;
5. `go vet ./...`;
6. commit (`<pkg>: <what>`).

Each task lists only its decisions.

### Task 1: Skeleton, config, hygiene

**Interfaces:** `config.Load(path string) (*Config, error)`. Each `*_env` key is resolved with `os.Getenv`, and a
missing one is an error naming the key. Config sections: `[mpd]`, `[catalogue]`, `[rotation]`, `[encoder]`,
`[upload]`, `[offair]`, `[guard]`, `[notify]`, `[status]`, `[ingest]` (phase 2). Reference:
[configuration.md](configuration.md).

- [ ] Tests:
  - `TestLoadExample` (it parses `examples/saponetta.toml`);
  - `TestMissingSecretEnvNamesKey`;
  - `TestUnknownKeyRejected`.
- [ ] `make hygiene` fails if a tracked file matches a line of `$SAPONETTA_HYGIENE_DENY` (a path to a file outside the
  repository) or contains an IPv4/IPv6 literal outside 127.0.0.0/8, 192.0.2.0/24 and 2001:db8::/32. CI runs it with
  no denylist (IP check only). Run it locally with the deployment's denylist before every push.
- [ ] `make freebsd` →
  `docker run --rm -v $PWD:/src -w /src -e CGO_ENABLED=0 -e GOOS=freebsd -e GOARCH=amd64 golang:1.26.11 go build -trimpath -o dist/saponetta-freebsd-amd64 ./cmd/saponetta`.
  Check: `file dist/saponetta-freebsd-amd64` → `ELF 64-bit LSB executable, x86-64, … FreeBSD … statically linked`.

### Task 2: Catalogue and rotation

**Interfaces:**

- `catalogue.Item{ID, Title, Artist, Kind, Path string}`.
- `catalogue.Load(src string, keys Keys, rewrite []Rewrite) (Catalogue, error)`. `Keys{Songs:"tracks",
  Breaks:"jingles", Audio:"audio", Title:"title", Artist:["requested_by","by"], Kind:"kind", DefaultKind:"ident"}`
  in the reference configuration. `Rewrite{Prefix, To}` maps `https://media.example.org/` →
  `/usr/local/www/radio/`.
- `rotation.New(state State, rng *rand.Rand, breakEvery int, kinds []string)`, with `.Next(c Catalogue) Item`,
  `.Request(id string) error` and `.State() State` (JSON-safe, persisted in `/var/db/saponetta/state/rotation.json`).

- [ ] Tests:
  - `TestCycleEverySongOnce` (51 → 51 distinct);
  - `TestBreakEverySecondSong`;
  - `TestKindsRotate`;
  - `TestDeckNoBackToBackAcrossRefill`;
  - `TestNewCycleNotStartingWithLast`;
  - `TestRemovedSongDroppedFromHeardAndDecks`;
  - `TestAddedSongJoinsCurrentCycle`;
  - `TestKindlessIsDefaultKind`;
  - `TestRequestCountsAsHeard`;
  - `TestBadSourceKeepsLastGood`;
  - `TestRewriteToLocalPath`;
  - `TestStateRoundTrip`.
  Fixtures are an anonymized copy of the `tracks.json` shape.

### Task 3: Resample cache

**Interfaces:** `resample.Prepare(path string, rate int, cacheDir string) (string, error)`. It returns `path` as is
when ffprobe reports `rate`. Otherwise it returns `cacheDir/<basename>.<rate>.flac`, made once with
`ffmpeg -i path -ar rate -c:a flac`. The cache is keyed by base name, which is content-hashed on the reference site.

- [ ] Tests (ffmpeg/ffprobe through an `exec` seam; fake binaries in tests):
  - `TestNativeRatePassthrough`;
  - `TestOtherRateConvertedOnceThenCached`;
  - `TestFfmpegFailureReturnsError`.

### Task 4: MPD client

**Interfaces:**

- `mpd.Dial(socket string) (*Client, error)`.
- `(*Client).Cmd(name string, args ...string) ([]Pair, error)` quotes arguments per the protocol and maps `ACK` to
  `*mpd.Error{Code, Cmd, Msg}`.
- `(*Client).Idle(subsystems ...string) ([]string, error)`.
- Command lists are not needed.
- Absolute `file:///…` URIs are allowed only for local socket clients, which is why the client uses the unix socket.

- [ ] Tests against a fake MPD (`net.Pipe`/unix socket, scripted dialogue):
  - `TestGreeting`;
  - `TestQuotingSpacesAndQuotes`;
  - `TestAckMapsToError`;
  - `TestIdleReturnsChanged`;
  - `TestBinaryResponsesRejected`;
  - `TestReconnectAfterEOF`.

### Task 5: Director

**Interfaces:** `director.Run(ctx, mpd *mpd.Client, rot *rotation.Rotation, cat func() catalogue.Catalogue, prep
func(string) (string, error), np chan<- NowPlaying)`. At start it sends `consume 1`, `crossfade <N>` and `play`. On
every `idle player playlist` event it keeps **exactly one item after the current one**.

- An insert (`POST /insert {path}`) or a request (`POST /request {id}`) is added with `addid <uri> <pos>` at
  current+1, ahead of the scheduled next item. The scheduled item stays.
- `NowPlaying{History []Entry}`: `Entry{Title, Artist, Kind, Start time.Time}` with Start = now − `elapsed` from
  `status`; the last 10 entries.

- [ ] Tests with the fake MPD:
  - `TestStartSetsConsumeCrossfadePlay`;
  - `TestKeepsOneAhead`;
  - `TestInsertGoesNext`;
  - `TestRequestGoesNextAndCountsAsHeard`;
  - `TestNowPlayingStartFromElapsed`;
  - `TestMpdRestartRecovers`;
  - `TestEmptyCatalogueNeverEmptiesQueue` (the last good item repeats and an alert goes out).

### Task 6: Encoder and HLS watcher (and the phase 1 pacing check)

**Interfaces:**

- `encoder.Args(c EncoderConfig) []string` returns exactly:
  `-hide_banner -loglevel warning -f s16le -ar 48000 -ac 2 -i <fifo> -c:a aac -b:a 128k -f hls -hls_time 10 -hls_list_size 6 -hls_delete_threshold 5 -hls_flags delete_segments+program_date_time+temp_file+independent_segments -hls_start_number_source epoch -hls_base_url <seg_base> -hls_segment_filename <dir>/seg%d.ts <dir>/live.m3u8`.
  `<seg_base>` = `https://seg.example.org/hls/` in the reference configuration. `<dir>` is private: nginx never serves
  it in normal mode. `delete_segments` only cleans up locally.
- `encoder.Supervise(ctx, args)` restarts ffmpeg when it exits and logs each exit with its status.
- `hls.Parse(r io.Reader) (Playlist{MediaSequence int, Segments []Segment{URI, Duration, PDT}}, error)`.
- `hls.Watch(dir) <-chan Playlist` uses fsnotify (kqueue on FreeBSD) and emits on each rename of `live.m3u8`.
- mpd config: `audio_output { type "fifo" name "hls" path "/var/run/saponetta/pcm.fifo" format "48000:16:2" }`.

- [ ] Tests:
  - `TestArgsExact` (Review focus 3: `epoch` is present);
  - `TestParseLivePlaylist`;
  - `TestParseRejectsMaster`;
  - `TestWatchEmitsOnRename`;
  - `TestSuperviseRestarts`.
- [ ] **Pacing check, on the origin after Task 12's install, 1 h, no speakers.**
  - Segment wall-clock creation times satisfy |t_n − t_0 − 10n| ≤ 1 s over the hour.
  - PDT minus wall clock drifts ≤ 1 s/h.
  - Restart ffmpeg twice: new names never repeat, and `MEDIA-SEQUENCE` keeps increasing.
  **If the fifo output is not paced in real time** (segments arrive faster than every 10 s), add `-readrate 1` to
  `Args` and re-run. Record which way it went in [configuration.md](configuration.md#ffmpeg).

### Task 7: S3 client and uploader

**Interfaces:**

- `s3.New(endpoint, bucket, keyID, secret string)` with `.Put(ctx, key string, body io.Reader, size int64, ctype,
  cache string) error` and `.Delete(ctx, key string) error`. SigV4 region `auto`; `UNSIGNED-PAYLOAD` is not used (the
  payload sha256 is computed); **no HEAD, no LIST, no checksum headers**.
- `uploader.Run(ctx, pls <-chan hls.Playlist, np <-chan NowPlaying, pubDir string)`:
  - PUTs each new segment to `hls/<name>` with `video/mp2t` and `public, max-age=31536000, immutable`;
  - only then rewrites `pubDir/live.m3u8` atomically (tmp + rename), keeping exactly the segments whose PUT
    succeeded;
  - rewrites `pubDir/nowplaying.json` on each change;
  - **no deletes** (D14: the lifecycle does it);
  - if a PUT fails, the public playlist keeps its last good version, so clients stall rather than 404, and the failure
    is counted. 401/403 for one whole window → `Off("spenta")` (D15). 5xx and timeouts only alert;
  - `Off(reason)` writes the static off playlist (`EXT-X-DISCONTINUITY`, the jingle's segments, `EXT-X-ENDLIST`) and
    `nowplaying.json` `{"state":"off","reason":…}`, and makes no more PUTs until `On()`.
- `saponetta jingle <in.wav> <name>` encodes a jingle once with the same settings (`-hls_playlist_type vod`) into
  `/var/db/saponetta/off/<name>-<sha8>-<i>.ts` plus `<name>.m3u8`.
- nginx on `stream.` sets the text headers: `live.m3u8` → `application/vnd.apple.mpegurl`, `public, max-age=5`;
  `nowplaying.json` → `application/json`, `public, max-age=30`.

- [ ] Tests:
  - `TestSigV4AWSVector` (AWS's published SigV4 test vector);
  - against a fake S3 (`httptest`):
    - `TestOnePutNoHeadNoList` (Review focus 4);
    - `TestPlaylistPublishedOnlyAfterPut` (Review focus 4);
    - `TestFailedPutKeepsLastGoodPlaylist`;
    - `TestPublicPlaylistUsesSegBase`;
    - `TestNoDeleteCalls`;
    - `TestOffPlaylistDiscontinuityJingleEndlist`;
    - `TestNoPutsWhileOff`;
    - `TestAuthErrorsForOneWindowGoSpenta`;
    - `Test5xxOnlyAlerts`;
    - `TestRetryOn5xxNotOn4xx`;
    - `TestFailureCountedInStatus`.

### Task 8: Guard, notify, off air

**Interfaces:**

- `guard.Classify(action string) Class` (A, B or Free). The lists are copied verbatim from the R2 pricing page at
  implementation time. **An unknown action counts as A** and raises an alert.
- `guard.Bill(u Usage, p Prices) float64`: USD, for the daily report only. It is always $0 while the guard works.
- `guard.Project(mtd, last24h Usage, daysElapsed, daysInMonth float64) Usage` = month-to-date + max(month-to-date
  rate, last-24 h rate) × days left.
- `guard.Due(state, mtd, projected) []Alert`. Escalating alerts, once a month per level: each class at 50 % and 75 %
  of the free allowance (projected).
- At **90 %** (projected or to date) of any class → `Off("manutenzione")` (D15): stop uploads, pause mpd, stop
  ffmpeg, the off playlist, and disable the `seg.` custom domain through the R2 API. Then notify.
- `guard.On()` is manual only (`POST /on`): re-enable `seg.`, start ffmpeg, `play`, resume uploads, notify. The turn
  of the month never turns the station back on. The off state is persisted across restarts.
- Blind check: saponetta's own count of successful PUTs in the period is > 0 while GraphQL reports 0 Class A.
- `notify.Telegram(token, chat).Send(text) error`.
- Data: GraphQL `r2OperationsAdaptiveGroups` (`sum{requests}` by `actionType`, `accountTag` filter, month to date and
  the last 24 h) and `r2StorageAdaptiveGroups` (daily `max{payloadSize}` → GB-month).
- A daily line: month-to-date operations per class, the projected $, and the newest `audio/` object fetched through its
  public URL.

- [ ] Tests (GraphQL fixtures, a fake Cloudflare API, a fake Telegram):
  - `TestClassifyUnknownIsA`;
  - `TestBillFreeTierZero`;
  - `TestBillAbove` (A 1.5M, B 20M, 12 GB → 2.25 + 3.60 + 0.03);
  - `TestProjectUsesMaxRate`;
  - `TestAlertsEscalateOncePerMonth` (50/75);
  - `TestProjected90GoesManutenzione`;
  - `TestToDate90GoesManutenzione`;
  - `TestMonthRolloverStaysOff`;
  - `TestZeroClassAWhileUploadsOkIsBlind` (Review focus 5);
  - `TestGraphQLErrorIsBlind`;
  - `TestOffDisablesSegDomainAndNotifies`;
  - `TestOnIsManualOnly`;
  - `TestMediaCheck404Alerts`.

### Task 9: Status and control

**Interfaces:** HTTP on `[status] listen` (127.0.0.1 only), and thin CLI clients `saponetta status|on|off|skip`
([operations.md](operations.md#control-api)):

- `GET /status` → JSON: now playing, queue, last upload, uploader failures, month-to-date operations per class and %
  of free, on/off state and reason.
- `POST /off {"reason": …}` and `POST /on` (manual recovery).
- `POST /insert {"path": …}` (under `inserts_dir`).
- `POST /request {"id": …}`.
- `POST /skip`.

On the origin: `curl -s 127.0.0.1:<port>/status`.

- [ ] Tests:
  - `TestStatusShape`;
  - `TestInsertOutsideDirRejected`;
  - `TestUnknownRequestID404`;
  - `TestNonLoopbackBindRefused`.

### Task 10: Provisioning check and stream config

- [ ] The operator does the provisioning in [deployment.md](deployment.md#provisioning).
- [ ] The zone rules, by hand or through the API with a token scoped to the zone (free plan: 10 Transform Rules, no
  regex), as in [deployment.md](deployment.md#cloudflare-rules):
  - Cache Rule: `http.host in {"stream.example.org" "seg.example.org" "media.example.org"}` → eligible for cache.
    Edge TTL: use the origin header. **Browser TTL: respect origin.**
  - URL rewrite on `seg.`/`media.`: query → empty. That blocks query cache-busting toward R2. On `stream.`, nginx
    answers 400 to any query.
  - Response header on `seg.`: `Access-Control-Allow-Origin: *` (Review focus 4).
  - WAF block unless:
    - on `seg.`: `starts_with(path, "/hls/") and ends_with(path, ".ts")`;
    - on `media.`: the path starts with `/audio/` or `/video/`.
- [ ] Verify, read-only:
  - `curl -sI https://stream.example.org/hls/live.m3u8` → 200, `application/vnd.apple.mpegurl`,
    **`cache-control: public, max-age=5`** (Review focus 2), `age` ≤ 5, every URI on `https://seg.example.org/hls/`.
  - Every segment in it → 200, `video/mp2t`, `immutable`, **`access-control-allow-origin: *` even on a HIT fetched
    without `Origin`**.
  - `seg.…?x=1` hits the same cache entry.
  - `r2.dev` is disabled.
  - `https://stream.example.org/off/<jingle>-0.ts` → 200, `immutable`, HIT on the second request.
  - With the guard token, GraphQL `settings { r2OperationsAdaptiveGroups { enabled } r2StorageAdaptiveGroups { enabled } }`
    → both `true` ([zero-cost audit](costs.md#zero-cost-audit), *H*).
  - The dashboard shows 1 Cache Rule, 2 Transform Rules and 1 WAF rule (Free: 10, 10 and 5).
- [ ] After 1 h, the guard's numbers: Class A ≈360/h (segments only) and Class B from saponetta = 0. If not, find out
  why before going on.

### Task 11: Page, Sonos, Home Assistant

- [ ] The listening page (in the deployment's private repository; [deployment.md](deployment.md#the-listening-page)):
  - If `canPlayType("application/vnd.apple.mpegurl")` → native. Otherwise hls.js (vendored, the newest 1.x at least
    14 days old, version and sha256 in the commit).
  - Now playing: the entry in `nowplaying.json` with the largest `start` ≤ the program date being played
    (`hls.playingDate` or `audio.getStartDate()` + `currentTime`).
  - If the playlist is 404/5xx or stale for more than 60 s: «off air». If `nowplaying.json` says off: «station under
    maintenance» or «station off». Each with a link to the juke-box site.
  - The page says the stream is ≈40 s behind.
  - Verify in a browser driven over DevTools, with `play` wrapped to `volume = 0`: `currentTime` advances, and the
    title changes within 2 s of the audible boundary (compared against PDT).
- [ ] The deploy script ships the page to the origin (`index.html` at `max-age=300`, the js `immutable`, both set by
  nginx). hls.js fetches segments cross-origin from `seg.`, which is why ACAO is needed (Task 10).
- [ ] **Sonos, with the operator's go, on one Play:1:**
  1. Snapshot the speaker, mute, volume 0.
  2. `play_media` with `x-rincon-mp3radio://stream.example.org/hls/live.m3u8`.
  3. For 5 minutes, `GetTransportInfo` = PLAYING and `RelTime` advancing past the 60 s mark that ended the VOD test.
     The segments come cross-host over https from `seg.`; if the Sonos refuses them, switch `<seg_base>` to `http://`
     and repeat.
  4. Restore the snapshot.
  Also try saving it as a Sonos favourite in the app.
- [ ] A Home Assistant script plays that URI on a Sonos without touching the volume. A wall-panel button if wanted.

### Task 12: Origin install and go-live

- [ ] `pkg install musicpd` (pulls ffmpeg). Then `ffmpeg -version`; `musicpd --version` lists the `fifo` output.
- [ ] `/var/db/saponetta`, `/var/run/saponetta`, user `saponetta`. musicpd runs as `saponetta`, with its socket at
  `/var/run/saponetta/mpd.sock`. The rc.d script `saponetta` uses `daemon -r` and `saponetta_env_file`, and requires
  musicpd ([operations.md](operations.md#freebsd)).
- [ ] The vhost ([deployment.md](deployment.md#nginx-on-the-origin)):
  - `stream.` (live from go-live): root = the page. `location /hls/` serves `/var/db/saponetta/pub/` (`live.m3u8` with
    `max-age=5`, `nowplaying.json` with `max-age=30`).
  - `location /off/` serves `/var/db/saponetta/off/` with `public, max-age=31536000, immutable`.
  - Allow only Cloudflare's ranges, with realip; `if ($args) {return 400;}`.
  - An Origin CA certificate for `stream.` (zone SSL is Full). The DNS for `stream.` is a proxied A/AAAA to the origin.
- [ ] Jingles: `saponetta jingle` on the two sources (placeholders until real ones are recorded).
  - Check: `nginx -t`, then a direct `curl --resolve …` to the origin, bypassing Cloudflare, gets 403.
- [ ] Start. Run Task 6's pacing check. Run Task 10's verification. Off-air drill with the operator:
  1. `POST /off {"reason":"manutenzione"}`;
  2. in a browser at volume 0, the jingle plays, then the player stops (ENDLIST);
  3. `nowplaying.json` says off; `seg.` answers an error;
  4. `POST /on` → new segments, and the stream resumes after a DISCONTINUITY.
- [ ] Commit the origin's configuration changes. Document operations, the kill switch and the rollback in the
  deployment's README. Optionally, a link to the stream on the juke-box site.

## Phase 2: live (after phase 1 runs)

Committed: **L1 spike → L2 Icecast ingest + talk-over → a first live with BUTT from a laptop.** Optional, decided by
the operator after the first live: L3 (the saponetta web app) and L4 (SRT/Larix). Overview in [live.md](live.md).

### Task L1: Pacing spike (pass/fail before building)

Both designs are prototyped on the origin with test PCM. No speakers, 1 h per run, and the evidence goes in
`docs/spike-live.md`.

- **A:** ffmpeg with input 0 = the mpd fifo (music) and input 1 = a saponetta pipe (voice, s16le 48k, written as real
  digital silence when idle). Filter `[1]asplit[sc][v];[0][sc]sidechaincompress[m];[m][v]amix=inputs=2:normalize=0`.
- **B:** saponetta reads the mpd fifo and the voice, ducks in Go (an envelope follower on the voice), and writes one PCM
  stream to ffmpeg on its own 20 ms ticker. If mpd is late, saponetta writes silence.

**Pass**, every item:

1. Segment cadence: |t_n − t_0 − 10n| ≤ 1 s over 1 h.
2. PDT drift ≤ 1 s/h.
3. No digital silence >20 ms inside the music (ffmpeg `silencedetect`, compared with the source).
4. 20 voice connect/disconnect cycles never stall the cadence (item 1 holds).
5. A 5 s mpd pause → segments keep coming (silence), and the cadence holds.
6. Voice path latency (a click written at a known wall time, located through PDT) ≤ 500 ms on top of the HLS delay.

**Pick** A if it passes everything, since it is less code in saponetta. Otherwise B. If B also fails, stop and report
to the operator.

### Task L2: Icecast source ingest

**Interfaces:**

- `ingest.Listen(addr string, mounts map[string]string /*mount → password*/) (<-chan Source, error)`.
- `Source{Mount, ContentType string, Body io.ReadCloser}`.
- Handshake:
  - `OPTIONS *` → `200` with `Allow: GET, PUT, SOURCE, OPTIONS`;
  - `PUT` with `Expect: 100-continue` → `HTTP/1.1 100 Continue` then `HTTP/1.1 200 OK`;
  - `SOURCE … HTTP/1.0` → `HTTP/1.0 200 OK`;
  - after the reply, the body is raw bytes until close. Chunked bodies are decoded if present.
  - Basic auth: any user, the password per mount, constant-time comparison.
  - The «poke» (`Content-Length: 0`) → 200 and close.
- A decoder child `ffmpeg -i pipe:0 -f s16le -ar 48000 -ac 2 pipe:1` feeds the voice path from Task L1.

- [ ] Tests (raw TCP transcripts in the style of libshout and ffmpeg):
  - `TestOptionsProbeAllowsPut`;
  - `TestPutExpect100`;
  - `TestLegacySource10`;
  - `TestPoke`;
  - `TestWrongPassword401NoBodyRead`;
  - `TestUnknownMount404`;
  - `TestChunkedBody`;
  - `TestSecondSourceSameMount409`;
  - `TestBindRefusesNonConfiguredAddr`.
- [ ] Talk-over: wire design A or B (from Task L1). Defaults for the ducking parameters are in the configuration and
  set by ear. `GET /status` shows live yes/no and the source. Test `TestVoiceIdleIsSilenceNotStall`.
- [ ] Matrix on the origin at volume 0: ffmpeg PUT, `ffmpeg -legacy_icecast 1`, **BUTT on a laptop over the VPN**,
  OBS through its custom ffmpeg output, and Icefall on an iPhone if wanted. Record the outcome per client in
  [live.md](live.md#clients).
- [ ] **First live**, at the operator's chosen time: BUTT → `<vpn address>:<port>`, mount and password. DJ how-to in
  [live.md](live.md#dj-how-to): monitor locally, never from the stream. It is ≈40–46 s behind, so phone-ins cannot be
  live conversations.

### Task L3 (optional, decided after the first live): saponetta web app

Build it only if no phone app does the job (Larix over SRT, or Icefall/iziCast over Icecast). Otherwise it is
controls-only, or dropped.

- **Served by saponetta**, with auth: a per-user passphrase → a session cookie, `Secure`, `SameSite=Strict`. It sits
  behind the same VPN/loopback bind as ingest, because it can put things on air.
- **Controls:** now playing, queue, skip, requests, inserts (upload of a pre-rendered file), live on/off, a listener
  estimate, free-allowance status and on/off. All through the Task 9 endpoints.
- **Microphone, only if wanted:** `getUserMedia` → 48 kHz PCM frames over a WebSocket → the same voice path as L2.
  The browser lessons are in [live.md](live.md#optional-web-app).
- Tests: `TestAuthRequiredEverywhere`, `TestSessionCookieFlags`, `TestWebSocketFramesReachVoicePath` (a fake mixer).

### Task L4 (optional): SRT listener for Larix and OBS

- [ ] `srt.Run(ctx, addr, passphrase)` supervises
  `ffmpeg -i "srt://<vpn address>:<port>?mode=listener&passphrase=<env>&pbkeylen=32" -f s16le -ar 48000 -ac 2 pipe:1`
  and feeds the voice path. One DJ at a time. The FreeBSD ffmpeg package has `SRT=on` (measured).
- [ ] Tests:
  - `TestArgsListenerModePassphraseFromEnv` (the passphrase never appears in logs);
  - `TestRestartAfterDisconnect`.
- [ ] Matrix: Larix audio-only on an iPhone (also check the reported time limit on self-hosted endpoints in the free
  tier), OBS native SRT, and `ffmpeg -f lavfi -i sine … srt://…`.

---

## Switch procedures

- **Go-live:**
  1. Step 0 done.
  2. Phase 1 Tasks 1–9 green.
  3. Provisioning done.
  4. Task 12 install.
  5. Task 10 checks.
  6. Off-air drill.
  7. Sonos test.
  8. Optional link from the juke-box site.
- **Automatic off air:** at 90 % of a free allowance → IN MANUTENZIONE. On R2 401/403 for one window → SPENTA. The
  jingle plays, players stop, and the operator gets a Telegram message. Nothing moves to the origin.
- **Back on air:** only the operator, with `POST /on` (or `saponetta on`), after checking the cause: a new month with
  room in the free allowance, or the payment fixed.
- **Kill switch (site untouched):** `POST /off {"reason":"manutenzione"}` (jingle + ENDLIST), or stop the service
  (the page says «off air»).
- **Full rollback:** [deployment.md](deployment.md#rollback).

## Effort

| Part | Agent | Operator |
|---|---|---|
| Step 0 media | 2 h | ≈15 min in the dashboard + check the site |
| Phase 1 saponetta (Tasks 1–9) | ≈26 h | review the repository |
| Phase 1 wiring (Tasks 10–12) | ≈5 h | dashboard ≈15 min; OK for the Sonos test and the drill |
| Phase 2 committed (L1 spike, L2 ingest + talk-over) | ≈12 h | BUTT test and the first live |
| Phase 2 optional (L3 web app ≈8 h, L4 SRT ≈3 h) | ≈11 h | decides after the first live |
| **Total committed** | **≈45 h** | ≈1.5 h |

## Open questions

1. **`media.` at the 90 % threshold:** disable its custom domain as well (the juke-box stops playing until the media
   prefix is rolled back), or keep it up and accept the residual risk on media reads? The legitimate media misses are
   ≈0.9M a month.
2. **After the first BUTT live:** is a phone app enough, or is the saponetta web app wanted (microphone + controls,
   or controls only)? The phone apps are Larix (SRT, free, with a reported limit on self-hosted endpoints, so L4) and
   Icefall (Icecast, free, works with L2 as it is).

Settled: the zone rules are created through the API with a token scoped to the zone; `pkg install musicpd` (with
ffmpeg) is approved; the crossfade is 0 s; nothing else on the account uses R2; the payment method is a card with a
monthly limit set at the bank, added by the operator, and the target spend is 0.

## Sources

- [Cloudflare Service-Specific Terms, Application Services](https://www.cloudflare.com/service-specific-terms-application-services/) · [Developer Platform](https://www.cloudflare.com/service-specific-terms-developer-platform/)
- [Billing policy](https://developers.cloudflare.com/billing/understand/billing-policy/) · [Troubleshoot failed payments](https://developers.cloudflare.com/billing/troubleshoot/troubleshoot-failed-payments/)
- [R2 pricing](https://developers.cloudflare.com/r2/pricing/) · [R2 public buckets](https://developers.cloudflare.com/r2/buckets/public-buckets/) · [R2 object lifecycles](https://developers.cloudflare.com/r2/buckets/object-lifecycles/) · [R2 metrics (GraphQL)](https://developers.cloudflare.com/r2/platform/metrics-analytics/)
- [Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/) · [Stream pricing](https://developers.cloudflare.com/stream/pricing/) · [Notifications](https://developers.cloudflare.com/notifications/notification-available/)
- [Origin Rules (DNS/Host override Enterprise-only)](https://developers.cloudflare.com/rules/origin-rules/) · [Transform Rules](https://developers.cloudflare.com/rules/transform/) · [Cache keys](https://developers.cloudflare.com/cache/how-to/cache-keys/)
- [Tiered Cache](https://developers.cloudflare.com/cache/how-to/tiered-cache/) · [Default cache behavior](https://developers.cloudflare.com/cache/concepts/default-cache-behavior/) · [Cache Rules settings](https://developers.cloudflare.com/cache/how-to/cache-rules/settings/) · [Rate limiting](https://developers.cloudflare.com/waf/rate-limiting-rules/)
- [Sonos HLS](https://docs.sonos.com/docs/http-live-streaming-hls) · [Sonos supported audio formats](https://docs.sonos.com/docs/supported-audio-formats)
- libshout [`src/proto_http.c`](https://gitlab.xiph.org/xiph/icecast-libshout/-/blob/master/src/proto_http.c) · FFmpeg [`libavformat/icecast.c`](https://github.com/FFmpeg/FFmpeg/blob/master/libavformat/icecast.c)
- [Icefall (App Store)](https://apps.apple.com/us/app/icefall-icecast-stream-client/id1512089290) · [iziCast](https://apps.apple.com/us/app/izicast/id1462571191) · [Larix Broadcaster](https://apps.apple.com/us/app/-/id1042474385) · [Softvelum Larix iOS](https://softvelum.com/larix/ios/)
- [FreshPorts audio/liquidsoap (deleted)](https://www.freshports.org/audio/liquidsoap)
