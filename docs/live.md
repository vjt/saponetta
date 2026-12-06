# Live

> Design stage, and phase 2 of the [plan](plan.md#phase-2-live-after-phase-1-runs): nothing here is built until
> phase 1 has been running on air.

A DJ goes live by talking over the music: the programme keeps playing, ducked under the voice. saponetta takes the
voice in over the Icecast source protocol, so the first client is BUTT on a laptop, and any encoder that speaks
Icecast or (optionally) SRT works too. There is no Icecast daemon.

Committed: **the pacing spike, then Icecast ingest and talk-over, then a first live with BUTT.** Optional, decided
after that first live: an SRT listener for phone and OBS clients, and a small web app with controls and a microphone.

## Pacing spike

The risk is two PCM pipes with two clocks, the music from mpd and the voice from the DJ: stalls, drift, silence. Two
designs are prototyped on the origin with test PCM, one hour each, with no speakers. The evidence goes in
`docs/spike-live.md`.

- **A, ffmpeg mixes.** Input 0 is the mpd fifo (music). Input 1 is a pipe written by saponetta (voice, s16le 48 kHz,
  real digital silence while nobody talks). Filter:
  `[1]asplit[sc][v];[0][sc]sidechaincompress[m];[m][v]amix=inputs=2:normalize=0`.
- **B, saponetta is the one clock.** saponetta reads the mpd fifo and the voice, ducks the music in Go (an envelope
  follower on the voice), and writes one PCM stream to ffmpeg on its own 20 ms ticker. If mpd is late, saponetta
  writes silence.

**Pass** needs every item:

1. Segment cadence: |t_n − t_0 − 10n| ≤ 1 s over the hour.
2. Program date time drift ≤ 1 s per hour.
3. No digital silence longer than 20 ms inside the music (ffmpeg `silencedetect`, compared with the source).
4. 20 voice connect and disconnect cycles never stall the cadence (item 1 holds).
5. A 5 s mpd pause: segments keep coming (silence) and the cadence holds.
6. Voice latency (a click written at a known wall time, found again through program date time) ≤ 500 ms on top of
   the HLS delay.

**Pick** A if it passes everything, because it is less code in saponetta. Otherwise B. If B fails too, stop and
rethink before building ingest.

## Icecast source ingest

saponetta speaks the server side of the Icecast source protocol itself. What the clients send, read from their code:

- **libshout** (`src/proto_http.c`, used by BUTT and others) sends an `OPTIONS *` probe and reads `Allow:`. If PUT is
  allowed it sends `PUT <mount> HTTP/1.1` with `Expect: 100-continue` and waits 4 s; otherwise it sends
  `SOURCE <mount> HTTP/1.0`. Both carry `Authorization: Basic`, `Content-Type` and `ice-*` headers. A «poke» sends
  `Content-Length: 0`.
- **ffmpeg** (`libavformat/icecast.c`) sends PUT with `Expect: 100-continue` and no chunking; `-legacy_icecast 1`
  switches it to SOURCE. Headers `Ice-Name`, `Ice-Description`, `Ice-URL`, `Ice-Genre`, `Ice-Public`.
- *H:* BUTT's exact handshake has not been read; the client matrix below tests it.

saponetta's side:

- `OPTIONS *` → `200` with `Allow: GET, PUT, SOURCE, OPTIONS`.
- `PUT` with `Expect: 100-continue` → `HTTP/1.1 100 Continue`, then `HTTP/1.1 200 OK`.
- `SOURCE … HTTP/1.0` → `HTTP/1.0 200 OK`.
- After the reply the body is raw bytes until the connection closes. A chunked body is decoded.
- Basic auth: any user name, one password per mount, compared in constant time. A wrong password gets 401 before any
  of the body is read. An unknown mount gets 404, a second source on a busy mount 409.
- The poke gets 200 and the connection is closed.
- Go's `net/http` cannot read a raw streaming body with no length, so ingest parses the request line and headers and
  then hijacks the connection.
- A decoder child, `ffmpeg -i pipe:0 -f s16le -ar 48000 -ac 2 pipe:1`, turns whatever the client sends into the PCM of
  the voice path chosen by the spike.

**Never public.** Ingest binds only to loopback and to the address of a VPN interface (WireGuard in the reference
deployment). A source can put anything on air.

`GET /status` shows whether a source is live, and which.

## Clients

The matrix, on the origin at volume 0, with the outcome recorded per client:

- ffmpeg with PUT, and with `-legacy_icecast 1`;
- **BUTT on a laptop over the VPN**: the first live;
- OBS through its custom ffmpeg output;
- Icefall on an iPhone, if wanted.

Phone apps, from their App Store listings:

- **Icefall: Icecast Stream Client**: free, Icecast 2, iOS 12 or later. Works with Icecast ingest as it is.
- **iziCast**: $7.99, Icecast, Shoutcast, RTMP.
- **Larix Broadcaster**: free with in-app purchases; SRT caller, listener and rendezvous; an audio-only mode. *H:* one
  user review reports a time limit on self-hosted endpoints in the free tier.

## DJ how-to

- Point the client at the VPN address of the origin, port and mount from the configuration, with the mount's
  password. MP3 or AAC, any rate: the decoder child converts it.
- Monitor locally, never from the stream: the stream is about 40–46 s behind.
- For the same reason a phone-in cannot be a live conversation.
- The ducking parameters are in the configuration ([configuration.md](configuration.md#ingest-phase-2)), with
  defaults to be set by ear.

## Optional: SRT listener

For Larix on a phone and for OBS's native SRT. saponetta supervises
`ffmpeg -i "srt://<vpn address>:<port>?mode=listener&passphrase=<from env>&pbkeylen=32" -f s16le -ar 48000 -ac 2 pipe:1`
and feeds the same voice path. One DJ at a time. The passphrase never appears in logs. The FreeBSD ffmpeg package is
built with SRT (measured). Matrix: Larix audio-only on an iPhone (and whether the free tier limits self-hosted
endpoints), OBS native SRT, and `ffmpeg -f lavfi -i sine … srt://…`.

## Optional: web app

Only if no phone app does the job. Otherwise it is controls-only, or dropped.

- Served by saponetta, behind the same loopback and VPN bind as ingest, because it can put things on air. Auth is a
  per-user passphrase that gives a `Secure`, `SameSite=Strict` session cookie.
- Controls: now playing, queue, skip, requests, inserts (upload of a pre-rendered file), live on and off, a listener
  estimate, the free-tier status, and on and off air. All through the [control API](operations.md#control-api).
- Microphone, only if wanted: `getUserMedia`, 48 kHz PCM frames over a WebSocket, into the same voice path. Lessons
  from an earlier browser microphone project:
  - create **one AudioContext at 48 kHz inside a user tap** (iOS only starts audio from a gesture), so the browser
    resamples the microphone, and fall back to the default rate where a rate is refused;
  - ask for `echoCancellation`, `noiseSuppression` and `autoGainControl` (an iPhone gives echo cancellation, not noise
    suppression);
  - reopen a track that goes `mute` or `ended`, or that sends only zeros;
  - follow `ctx.onstatechange`, since iOS suspends the context on calls or when the microphone opens, and resume it;
  - hold a wake lock, because a locked screen closes the microphone on iOS.
