# Architecture

> Design stage: this page describes saponetta as it will be built. Nothing is implemented yet. The reasons behind
> each choice are in the decision table of [plan.md](plan.md#decisions).

## Overview

saponetta runs on one machine, the origin, next to two stock programs:

- **mpd** plays the queue and writes raw PCM (48 kHz, 16-bit, stereo) to a fifo. It also does the crossfade.
- **ffmpeg** reads the fifo and encodes AAC-LC at 128 kb/s into 10-second MPEG-TS HLS segments, in a directory that
  nobody serves.

saponetta directs both and has four jobs of its own:

1. **Director.** It reads the track list, applies the rotation rules and keeps mpd's queue exactly one item ahead of
   what is playing. Requests and spoken inserts go in at the head of the queue.
2. **Uploader and publisher.** It uploads each new segment to R2 with exactly one PUT. Only after that PUT has
   succeeded does it rewrite the public playlist and `nowplaying.json`, which the origin's web server serves behind
   the CDN.
3. **Guard.** It reads Cloudflare's usage analytics every 5 minutes, alerts on Telegram as the free allowances fill
   up, and takes the station off air before any of them runs out.
4. **Control.** A loopback-only HTTP API for status, skip, requests, inserts, off and on.

In phase 2 it also takes a live DJ over the Icecast source protocol and mixes the voice over ducked music
([live.md](live.md)).

## Components

| Component | Runs on | Role |
|---|---|---|
| saponetta | origin | director, uploader, guard, control; live ingest in phase 2 |
| mpd | origin | queue, playback, crossfade, PCM into the fifo |
| ffmpeg | origin | PCM to AAC to HLS segments, in a private directory |
| nginx (any web server) | origin | `stream.example.org`: the listening page, the public playlist, `nowplaying.json`, the off-air jingle segments |
| R2 bucket, prefix `hls/` | Cloudflare | the live segments, removed by a 1-day lifecycle rule |
| `seg.example.org` | Cloudflare | the bucket's custom domain, cached at the edge |
| `stream.example.org` | Cloudflare | proxied to the origin; caches the playlist for 5 s |
| GraphQL Analytics | Cloudflare | R2 operation and storage counts for the guard |
| a Telegram bot | Telegram | alerts and one daily usage line |

## Data flow

1. **Catalogue.** saponetta loads the track list from a JSON file or URL. The key names are configurable, so a
   juke-box site's existing track list works as it is. Public media URLs are rewritten to local paths
   (`https://media.example.org/` → `/usr/local/www/radio/`). A list that is bad or unreachable keeps the last good one.
2. **Rotation.** There is one timeline for every listener: a shuffle cycle that plays every song once before any
   repeats, a break every N songs, and one deck per break kind (ident, flash, spot) taken in turn, with no
   back-to-back repeat, not even across a deck refill. The rotation state is persisted, so a restart continues the
   cycle.
3. **Resample.** The FreeBSD mpd package is built without soxr and libsamplerate, so mpd would fall back to its
   low-quality built-in resampler. Any file that is not at 48 kHz is converted once by ffmpeg into a cached 48 kHz
   FLAC instead.
4. **Queue.** saponetta talks to mpd over its unix socket, because mpd accepts absolute `file://` URIs only from local
   socket clients. It sets `consume 1`, the crossfade and `play`, then on every `idle player playlist` event keeps
   exactly one item after the current one. Requests and inserts go in at current + 1, ahead of the scheduled item,
   which stays.
5. **Encode.** ffmpeg runs under saponetta's supervision with a fixed argument list
   ([configuration.md](configuration.md#ffmpeg)). Segment numbers start from the epoch, so a restarted ffmpeg never
   reuses a name.
6. **Upload.** A watcher sees each rewrite of ffmpeg's private playlist. For each new segment saponetta sends one
   `PutObject` to `hls/<name>` with `video/mp2t` and `public, max-age=31536000, immutable`. There is no HEAD, no
   LIST and no DELETE: the lifecycle rule removes old segments.
7. **Publish.** Only after the PUT has succeeded does saponetta rewrite the public `live.m3u8`, atomically (temporary
   file and rename). It names only segments already on R2, by absolute URL on `seg.example.org`. If a PUT fails, the
   public playlist keeps its last good version: players stall instead of fetching a 404 that the CDN would cache.
8. **Now playing.** saponetta writes `nowplaying.json` with the last ten entries and their start times. ffmpeg stamps
   the segments with `EXT-X-PROGRAM-DATE-TIME`, and the page shows the entry with the latest start that is not after
   the date it is playing.

```json
{"state": "on",
 "history": [{"title": "A song", "artist": "Someone", "kind": "song", "start": "2030-01-01T12:00:00Z"}]}
```

## Two hostnames

- `stream.example.org` is an ordinary proxied record that points at the origin. It serves the page,
  `/hls/live.m3u8` (`max-age=5`), `/hls/nowplaying.json` (`max-age=30`) and the off-air jingles under `/off/`.
- `seg.example.org` is the R2 bucket's custom domain. It serves the segments and nothing else.

A single hostname split by path would need an Origin Rule that overrides the DNS record or the Host header, and that
is Enterprise-only: on the free plan, Origin Rules can only override the destination port. Two hostnames cost
nothing. The audio goes through R2, which is the path the Cloudflare terms prescribe for audio
([costs.md](costs.md#cloudflare-terms)). The CDN in front of the origin only carries a playlist of about 1 KB and a
small JSON file.

## Listening

| Player | How |
|---|---|
| Browsers | hls.js, fetching the segments cross-origin from `seg.`, which always answers `Access-Control-Allow-Origin: *` |
| Safari, iOS | native HLS |
| Sonos | `x-rincon-mp3radio://stream.example.org/hls/live.m3u8` |

Under HLS a Sonos accepts only AAC, at 48 kHz at most, and asks for segments of at least 10–15 s. Hence 10 s segments
of AAC-LC at 48 kHz. A plain `https://…/live.m3u8` URL makes a Sonos answer UPnP error 701, while the
`x-rincon-mp3radio://` form plays (measured, see [plan.md](plan.md#measurements)). A Sonos follows an HTTP to HTTPS
redirect, so the stream host does not need to serve plain HTTP.

Listeners are about 40–46 s behind the encoder (estimate).

## States

saponetta is always in one of three states.

| State | Trigger | Listeners get | Back on air |
|---|---|---|---|
| **ON AIR** | the first start, or `POST /on` | the programme | |
| **IN MANUTENZIONE** («under maintenance») | an R2 free allowance (Class A, Class B or storage) is at 90 % to date, or projected to reach 90 % by month end | the «station under maintenance» jingle, then the end of the stream | manual only |
| **SPENTA** («switched off») | R2 answers 401 or 403 to the PUTs for one whole window (6 segments, 60 s), which is what a suspension after a failed payment looks like | the «station off» jingle, then the end of the stream | manual only |

The projection is the month-to-date usage plus the larger of the month-to-date rate and the last-24-hours rate,
times the days left. On the way to 90 % the guard alerts once a month at each of 50 % and 75 % of each allowance.

Both off states work the same way:

1. stop uploading, pause mpd, stop ffmpeg;
2. replace the public `live.m3u8` with a static playlist: `EXT-X-DISCONTINUITY`, the jingle's segments (served by the
   origin under `/off/` as `immutable`), `EXT-X-ENDLIST`. Players play the jingle and stop instead of polling forever;
3. write `nowplaying.json` as `{"state":"off","reason":"manutenzione"}` (or `"spenta"`);
4. disable the `seg.` custom domain through the R2 API, so leftover or hostile reads stop reaching R2;
5. notify on Telegram.

The off state is persisted, so a restart does not bring the station back. Recovery is manual (`POST /on`): it
re-enables `seg.`, starts ffmpeg, resumes mpd and the uploads, and notifies. The new segments follow a discontinuity.
**The turn of the month never turns the station back on**: someone has to check the cause first.

5xx answers and timeouts from R2 only alert. They do not change the state.

### Why 90 %

The guard checks every 5 minutes. The fastest legitimate use is the ceiling with Tiered Cache off (about 33 reads a
second, see [costs.md](costs.md)), which needs about 8.4 hours to burn the last 10 % of the Class B allowance; Class A
would need about 1,000 hours. The margin covers the check interval and any undocumented delay in the analytics, even
hours of it, and nothing legitimate goes past it. A hostile flood can; a card capped at the bank is the backstop for
that.

## Invariants

- The public playlist names only segments whose PUT succeeded.
- Segment names never repeat (epoch start numbers), so the edge never serves day-old immutable audio under a reused
  name.
- saponetta never deletes from R2: the lifecycle rule (prefix `hls/`, 1 day) does. A playlist cached at the edge never
  points at a deleted segment.
- One PUT per segment and nothing else on the hot path: no HEAD, no LIST, no checksum headers.
- A blind guard (analytics errors, or zero Class A reported while saponetta's own PUTs succeed) raises an alert. It
  never reads as $0.
- An R2 action type the guard does not know counts as Class A and raises an alert.

## Failure modes

| Failure | Effect | Handling |
|---|---|---|
| Origin down | the stream stops and the page says «off air»; the juke-box site is untouched | bring the origin back |
| Track list bad or unreachable | none | the last good list keeps playing |
| Track list empty | none | the last good item repeats; alert |
| mpd restarts | a short gap | saponetta reconnects and refills the queue |
| ffmpeg exits | a short gap | restarted with new segment names; `EXT-X-MEDIA-SEQUENCE` keeps increasing |
| A PUT fails (5xx, timeout) | players stall on the last good playlist | retried; counted in `/status`; alert |
| R2 refuses the PUTs (401/403) for a window | SPENTA | manual recovery after fixing the payment |
| A free allowance reaches 90 % | IN MANUTENZIONE | manual recovery, normally in the next month |
| The analytics fail or report zero writes | the guard is blind | alert |
| The newest juke-box media object is missing from R2 | none for the stream | daily check; alert |

## What saponetta deliberately does not do

- **No automatic failover to the origin.** If R2 cannot be used, the station goes off air. Serving the segments from
  the origin would move the whole listener load onto one VPS, and the audio would go back through the plain CDN,
  which the Cloudflare terms reserve for paid services.
- **No listener cap.** Enforcing one at the edge needs a Worker on every playlist poll, and Workers bill cache hits
  too: about $84 a month at 1,000 listeners and $831 at 10,000 ([costs.md](costs.md#listener-cap)). The free Workers
  allowance would run out after about 17 minutes a day at 1,000 listeners. The cache already makes the bill
  independent of the audience.
- **No automatic recovery**, neither after a suspension nor at the turn of the month.
- **No talk-over until the pacing spike passes.** Two PCM inputs with two clocks can stall, drift or drop into
  silence, so phase 2 starts with a measured spike ([live.md](live.md#pacing-spike)).
- **No ID3 timed metadata.** ffmpeg's HLS muxer would need a separate timed-metadata input. Program date time costs
  one flag, and the page matches it against `nowplaying.json`.
- **No Icecast daemon and no long-lived public MP3 stream.** Each listener would hold a connection to the origin, and
  10,000 × 128 kb/s is 1.28 Gb/s, more than a 1 Gbit/s VPS port.
- **No mixing engine beyond talk-over.** If that ever runs short, the upgrade is liquidsoap.
- **No per-listener counts.** For an estimate, divide the `.ts` requests per hour in the zone analytics by 360.
