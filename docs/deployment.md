# Reference deployment

> Design stage: this is how the first station will be deployed. Nothing is deployed yet.

The reference deployment is a small station built on an existing static juke-box site:

- **The juke-box site**, `radio.example.org`: a static page where each visitor shuffles the songs and breaks in their
  own browser, with a `tracks.json` track list. It stays exactly as it is. The stream is separate and opt-in.
- **The origin**: a FreeBSD VPS with a 1 Gbit/s port, already running nginx for the site, mostly idle. It runs mpd,
  ffmpeg and saponetta, and serves `stream.example.org`.
- **Cloudflare, free plan**, for the zone `example.org`, plus an R2 bucket with a payment method on file.
- **A build host** with docker, which builds the FreeBSD binary and uploads the juke-box media to R2.

| Hostname | What | Served by |
|---|---|---|
| `radio.example.org` | the juke-box site, unchanged | the origin, behind the CDN |
| `media.example.org` | the juke-box audio and video | R2 custom domain |
| `stream.example.org` | the listening page, `/hls/live.m3u8`, `/hls/nowplaying.json`, `/off/` | the origin, behind the CDN |
| `seg.example.org` | the live segments | R2 custom domain |

Bucket layout: `hls/` (segments only, with the lifecycle rule), `audio/` and `video/` (media, no lifecycle).

## Step 0: the juke-box media to R2

This is the deployment's job, not saponetta's, and it goes first. The site's build script prefixes every `audio` and
`video` path in `tracks.json` with `https://media.example.org/` (an empty prefix restores relative paths, which is the
rollback). The deploy script uploads the media to the bucket with rclone,
`--header-upload "Cache-Control: public, max-age=31536000, immutable"`, before the usual copy to the origin, which
keeps its copies for rollback. The site's player gets one regex fix so it still derives its spectrum images from an
absolute URL, and the site's CSP allows `media-src https://media.example.org`. A removed track is deleted from both
the origin and R2. After step 0 the juke-box audio no longer goes through the plain CDN, and saponetta's catalogue
rewrites `https://media.example.org/` back to the local copies for mpd.

## Provisioning

In the Cloudflare dashboard (or through the API where a token allows it):

1. **Billing:** a payment method, ideally a card with a low monthly limit set at the bank. Enable R2.
2. **Bucket:** location hint near the origin, Standard storage. **r2.dev access off.** Custom domains
   `media.example.org` (step 0) and `seg.example.org` (phase 1). `stream.example.org` is a normal proxied A/AAAA
   record pointing at the origin.
3. **Lifecycle:** one rule, prefix `hls/`, delete after 1 day. Nothing else: a bucket-wide rule would delete the
   juke-box.
4. **R2 API tokens**, Object Read & Write on this bucket only, one per consumer: one for the media deploy on the build
   host, one for saponetta's uploader on the origin. Each goes into its consumer's mode-600 file, by hand.
5. **Caching → Smart Tiered Cache: on.** Mandatory ([costs.md](costs.md#reads-class-b-cache-misses-only)).
6. **SSL/TLS:** zone mode Full. An Origin CA certificate for `stream.example.org`.
7. **The rules below**, by hand or with a token scoped to the zone (Cache Rules, Transform Rules, WAF, Zone Settings).
8. **The guard's token**: Account Analytics Read, plus R2 write to disable and re-enable the `seg.` custom domain.
   Nothing else.
9. **A Telegram bot** dedicated to saponetta's alerts, so no other bot's token lives on the origin. Its token and the
   chat id go into `saponetta.env`.

Cloudflare's «Usage Based Billing» notifications need a paid plan or pay-as-you-go, so the guard stands in for them.

## Cloudflare rules

The free plan allows 10 Cache Rules, 10 Transform Rules (no regex) and 5 WAF custom rules. This uses 1, 2 and 1.

- **Cache Rule:** `http.host in {"stream.example.org" "seg.example.org" "media.example.org"}` → eligible for cache;
  edge TTL from the origin's headers; **browser TTL: respect origin**. Without that last setting, a zone-wide browser
  cache TTL (4 hours on the reference zone) overrides the playlist's `max-age=5` and the stream freezes in browsers.
- **Transform Rule, URL rewrite:** on `seg.` and `media.`, the query string becomes empty, so query strings cannot
  bust the cache towards R2. (On `stream.`, nginx answers 400 to any query.)
- **Transform Rule, response header:** on `seg.`, `Access-Control-Allow-Origin: *` on every response. A segment first
  cached from a request without `Origin` (a Sonos, native Safari) must still carry it, or hls.js breaks on that
  segment for the whole location.
- **WAF custom rule, block unless:** on `seg.`, `starts_with(http.request.uri.path, "/hls/")` and
  `ends_with(http.request.uri.path, ".ts")`; on `media.`, the path starts with `/audio/` or `/video/`.

No rate limiting rule: the free one is per IP, and a per-IP threshold is a guess behind CGNAT.

## nginx on the origin

Only Cloudflare may connect: the vhost allows Cloudflare's published ranges (https://www.cloudflare.com/ips/) and
denies everything else, and sets the real client address from `CF-Connecting-IP`.

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name stream.example.org;
    include cloudflare-only.conf;     # allow <Cloudflare ranges>; deny all; real_ip settings
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name stream.example.org;

    ssl_certificate     /usr/local/etc/nginx/tls/stream.example.org.pem;   # Cloudflare Origin CA
    ssl_certificate_key /usr/local/etc/nginx/tls/stream.example.org.key;

    include cloudflare-only.conf;

    if ($args) { return 400; }

    root /usr/local/www/stream;       # the listening page and hls.js
    location = / {
        add_header Cache-Control "public, max-age=300" always;
        try_files /index.html =404;
    }
    location /js/ {                   # hls-<version>-<sha8>.min.js
        add_header Cache-Control "public, max-age=31536000, immutable" always;
    }

    location = /hls/live.m3u8 {
        alias /var/db/saponetta/pub/live.m3u8;
        types { } default_type application/vnd.apple.mpegurl;
        add_header Cache-Control "public, max-age=5" always;
    }

    location = /hls/nowplaying.json {
        alias /var/db/saponetta/pub/nowplaying.json;
        types { } default_type application/json;
        add_header Cache-Control "public, max-age=30" always;
    }

    location /off/ {
        alias /var/db/saponetta/off/;
        types { video/mp2t ts; application/vnd.apple.mpegurl m3u8; }
        add_header Cache-Control "public, max-age=31536000, immutable" always;
    }
}
```

`/var/db/saponetta/hls/`, ffmpeg's private output, is never served.

The HTTP to HTTPS redirect is fine for Sonos: in the measured test a Sonos followed a 301 to `https://`. It is
re-checked on the real stream host before go-live.

## The listening page

A static page on `stream.example.org`, kept in the deployment's private repository with the real configuration:

- if `canPlayType("application/vnd.apple.mpegurl")`, native playback; otherwise hls.js, vendored (the newest 1.x at
  least 14 days old, with its version and sha256 recorded);
- now playing: the entry of `nowplaying.json` with the latest `start` not after the date being played
  (`hls.playingDate`, or `audio.getStartDate()` plus `currentTime`);
- «off air» when the playlist answers 404 or 5xx, or is stale for more than 60 s; «station under maintenance» or
  «station off» when `nowplaying.json` says so; a link to the juke-box site in every case;
- a note that the stream is about 40 s behind.

`index.html` is served with `max-age=300` and the hls.js file as `immutable`.

## Build and ship

On the build host: `make freebsd` (docker, no Go needed), then copy `dist/saponetta-freebsd-amd64`, the configuration
and the page to the origin. Install as in [operations.md](operations.md#freebsd).

The off-air jingles: record two short clips, «station under maintenance» and «station off» (text-to-speech
placeholders are fine until real ones exist), then on the origin:

```sh
saponetta jingle maintenance.wav maintenance
saponetta jingle off.wav off
```

## Verification

Read-only checks after provisioning and install:

- `curl -sI https://stream.example.org/hls/live.m3u8`: 200, `application/vnd.apple.mpegurl`,
  **`cache-control: public, max-age=5`**, `age` ≤ 5, every URI on `https://seg.example.org/hls/`.
- Every segment in it: 200, `video/mp2t`, `immutable`, and **`access-control-allow-origin: *` even on a cache HIT
  fetched without `Origin`**.
- `https://seg.example.org/hls/<segment>?x=1` hits the same cache entry.
- `https://media.example.org/audio/<file>.mp3` with `Range: bytes=0-1`: 206, `immutable`, HIT on the second request.
  Any path outside `/audio/` and `/video/`: 403 (WAF).
- r2.dev is disabled. The lifecycle has exactly one rule, prefix `hls/`.
- `https://stream.example.org/off/<jingle>-0.ts`: 200, `immutable`, HIT on the second request.
- A direct request to the origin, bypassing Cloudflare: 403.
- With the guard's token, the GraphQL query
  `settings { r2OperationsAdaptiveGroups { enabled } r2StorageAdaptiveGroups { enabled } }` returns `true` for both.
- The dashboard shows 1 Cache Rule, 2 Transform Rules, 1 WAF rule.
- After an hour on air, the guard reports Class A at about 360 an hour (segments only) and no Class B from saponetta.
  If not, find out why before going on.

## Go-live

1. Step 0 done.
2. saponetta's phase 1 tests green.
3. Provisioning done.
4. Install on the origin, start, and the one-hour pacing check (segments every 10 s ± 1 s, program date time drift
   ≤ 1 s an hour, names never repeating across two ffmpeg restarts).
5. The verification above.
6. **Off-air drill:** `saponetta off manutenzione`; in a browser at volume 0 the jingle plays, then the player stops;
   `nowplaying.json` says off; `seg.` answers an error. `saponetta on`: new segments, and the stream resumes after a
   discontinuity.
7. **Sonos test**, at volume 0 and muted (nothing plays on a speaker without the operator's go): snapshot the speaker,
   play `x-rincon-mp3radio://stream.example.org/hls/live.m3u8`, check for 5 minutes that the transport is PLAYING and
   the position keeps advancing past 60 s, restore the snapshot. If the Sonos refuses the cross-host `https://`
   segments, switch `seg_base` to `http://` and repeat. Then try saving it as a Sonos favourite.
8. Optionally: a link to the stream on the juke-box site, and a Home Assistant script that plays the URI on a Sonos
   without touching the volume.

## Rollback

1. The kill switch: `saponetta off manutenzione`, or stop the service.
2. Remove the custom domains.
3. Set the site's media prefix back to empty and deploy.
4. `pkg delete musicpd ffmpeg`.
5. Delete the bucket.

The juke-box site is then exactly as it was before.
