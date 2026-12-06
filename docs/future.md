# Future optimizations

Documented, not planned: no task and no spike for now. Each has a trigger that would make it worth building. Neither
changes the bill, which is $0 either way; they save free allowance or CPU.

## Idle mode

**Trigger:** the R2 writes start to matter. Always on, the station writes 259,200 segments a month, 26 % of the free
Class A allowance, whether or not anyone listens.

- saponetta serves `/hls/live.m3u8` itself, as a Go handler behind the origin's nginx, instead of nginx serving a
  static file. Every request that reaches the origin through the CDN is a free «someone is listening» signal.
- **No request for N = 60 s**: stop uploading. N is one full window (6 × 10 s). While anyone listens, the CDN has to
  come back at least every ≈10 s (a 5 s TTL, and clients reload every target duration).
- mpd and ffmpeg **keep running**. Pausing mpd would freeze the programme and starve ffmpeg, so the first listener
  would wait ≈30 s for three fresh segments.
- **The first request while idle** uploads the K = 6 segments of the current window in parallel and synchronously
  (single-flight), **then** answers. The expected extra latency is ≈1 s. To measure: p50 and p95 over 20 wakes, and
  every referenced segment answering 200 through the CDN.
- The playlist still names only segments whose PUT succeeded, so a playlist cached at the edge never points at a
  missing segment. With no deletes, there are no races.
- Bots that fetch the playlist just wake it up. The always-on figure stays the upper bound.
- **Class A:** 2 hours of listening a day is 720 segments plus 12 per wake: ≈22,000 a month with one session a day,
  ≈29,000 with 20, against 259,200 always on.

## Pre-segmented song bodies

**Trigger:** CPU pressure on the origin, or many channels.

- Pre-segment the body of each song **once, at catalogue time**: immutable segments named after the song's hash and
  an index, uploaded once.
- Encode live only the crossfade transitions and the talk-over parts.
- The hard part is the seams between the encodes:
  - cuts aligned to AAC frames (1024 samples);
  - trimming the encoder's priming and padding;
  - `EXT-X-DISCONTINUITY` where timestamps restart.
- **Acceptance criterion: no audible click at any seam, on a Sonos or in a browser.**
- Gain: CPU on the origin, and Class A from 259,200 to ≈20,000 a month, since only the transitions are uploaded live.
