<p align="center"><img src="assets/logo-512.png" width="128" height="128" alt="saponetta logo: a bar of soap with a waveform, radio waves and bubbles"></p>

# saponetta

**Status: design stage, nothing implemented yet.** This README and the documents in [`docs/`](docs/) describe
saponetta as if it existed (README-driven development). The code comes after the design has been reviewed.

saponetta is a small HLS radio director, a «liquidsoap light»: one static Go binary that turns a track list into one
continuous radio programme. mpd plays the queue, ffmpeg encodes it into HLS segments, and saponetta keeps the queue
full, uploads each segment to Cloudflare R2 and publishes the playlist that listeners poll through the Cloudflare CDN.
It exists for two reasons. A static juke-box site, where every visitor shuffles their own playlist in the browser,
cannot feed a dumb player such as a Sonos, which wants one URL and one shared timeline. And a small station should
survive going viral without its operator paying for it: listeners only ever touch the CDN, the audio comes from R2's
free egress, and a guard takes the station off air before any free allowance runs out.

## How it works

```mermaid
flowchart LR
  tracks["Track list<br/>JSON file or URL"]
  dj["DJ with BUTT<br/>Icecast source, phase 2"]

  subgraph origin["Origin VPS"]
    sap["saponetta"]
    mpd["mpd<br/>queue, crossfade"]
    fifo[("PCM fifo<br/>48 kHz s16le")]
    ffmpeg["ffmpeg<br/>AAC 128k, HLS 10 s"]
    hlsdir[("private HLS dir")]
    pub[("public live.m3u8<br/>nowplaying.json")]
    web["nginx"]
  end

  subgraph cf["Cloudflare, free plan"]
    r2[("R2 bucket<br/>hls/")]
    seg["seg.example.org<br/>R2 custom domain"]
    stream["stream.example.org<br/>proxied to the origin"]
    gql["GraphQL Analytics"]
  end

  subgraph listeners["Listeners"]
    browser["Browser<br/>hls.js"]
    safari["Safari<br/>native HLS"]
    sonos["Sonos<br/>x-rincon-mp3radio://"]
  end

  tg["Telegram alerts"]

  tracks --> sap
  dj -->|"live voice"| sap
  sap -->|"queue"| mpd
  mpd --> fifo --> ffmpeg --> hlsdir
  hlsdir -->|"new segment"| sap
  sap -->|"one PUT per segment"| r2
  r2 --- seg
  sap -->|"only after the PUT"| pub
  pub --> web --> stream
  gql -->|"usage every 5 min"| sap
  sap --> tg
  sap -.->|"off air: disable"| seg
  stream -->|"playlist, now playing"| browser & safari & sonos
  seg -->|"segments"| browser & safari & sonos
```

## Features

- One shared timeline with a juke-box's rotation rules: a shuffle cycle that plays every song once, a break every N
  songs, one deck per break kind with no back-to-back repeats.
- Requests and pre-rendered spoken inserts go to the head of the queue.
- Crossfade by mpd. Files at other sample rates are resampled once into a 48 kHz FLAC cache.
- AAC-LC 128 kb/s HLS in 10 s segments, with `EXT-X-PROGRAM-DATE-TIME` and a `nowplaying.json` history for the page.
- Exactly one PUT per segment to R2. The public playlist only ever names segments that are already there.
- A zero-cost guard: it reads Cloudflare's usage analytics every 5 minutes, sends escalating Telegram alerts, and goes
  off air at 90 % of any free allowance.
- Three states: ON AIR, IN MANUTENZIONE (a free allowance nearly spent) and SPENTA (R2 refuses the uploads). Off air
  is a jingle followed by `EXT-X-ENDLIST`. Recovery is manual.
- Plays in browsers (hls.js), in Safari (native) and on Sonos (`x-rincon-mp3radio://`).
- Live, in phase 2: it accepts Icecast source clients such as BUTT and mixes the voice over ducked music.
- A loopback control API: status, skip, request, insert, off, on.
- FreeBSD (rc.d) and Linux (systemd). Secrets come only from the environment.

## Documents

- [Architecture](docs/architecture.md): components, data flow, the three states, failure modes, and what saponetta
  deliberately does not do.
- [Costs](docs/costs.md): the cost model and the zero-cost audit of every Cloudflare feature used, with sources.
- [Live](docs/live.md): Icecast source ingest, BUTT, talk-over and the pacing spike.
- [Configuration](docs/configuration.md): the TOML reference, environment variables, the mpd and ffmpeg settings.
- [Operations](docs/operations.md): the command line, the control API, running on FreeBSD and on Linux.
- [Deployment](docs/deployment.md): the reference deployment on a FreeBSD VPS, R2 and the Cloudflare free plan.
- [Plan](docs/plan.md): the implementation plan, with decisions, measurements, tasks and tests.
- [Future](docs/future.md): idle mode and pre-segmented song bodies.

## License

MIT, see [LICENSE](LICENSE).
