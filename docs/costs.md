# Costs

The target is to pay nothing, at any number of listeners. This page has the arithmetic and an audit of every
Cloudflare feature the design relies on. Prices and limits are as published on 2026-12-06, for a 30-day month.
*est.* marks an estimate; *H* marks a hypothesis.

## R2 prices

Free every month: 10 GB-month of storage, 1 million Class A operations (writes) and 10 million Class B operations
(reads). Beyond that: $0.015 per GB-month, **$4.50 per million Class A**, **$0.36 per million Class B**. Egress is
free, and so is DeleteObject. Requests that fail authentication or authorization are not charged. 404s are not
mentioned, so assume they are billed.

## Writes (Class A), independent of listeners

Only the segments are written: the playlist and `nowplaying.json` live on the origin. Always on, one 10 s segment at
a time is 8,640 a day, **259,200 a month: 26 % of the free allowance, $0**. With 6 s segments it would be 432,000
(43 %). A juke-box's media in the same bucket adds fewer than 100 a month. The idle mode in [future.md](future.md)
would bring 2 hours of listening a day down to about 22,000–29,000 a month.

## Reads (Class B), cache misses only

Listeners never reach R2: the CDN does, once per segment per cache location (or per upper tier). That is 0.1 a
second, **259,200 per location per month**.

| Listeners | Smart Tiered Cache on (≈ one upper tier) | Tiered Cache off (D = locations with listeners) |
|---|---|---|
| 0 | 0, $0 | 0, $0 |
| 1,000 | ≈0.26M, under 10M even with 38× duplicate misses: **$0** | D ≈ 30 *(est.)*: 7.8M, $0 |
| 10,000 | the same: **$0** | D ≈ 100 *(est.)*: 25.9M, $5.73 |
| Ceiling | the same: **$0** | D = 330, every Cloudflare city: 85.5M, **$27.19** |

With Smart Tiered Cache on, the legitimate segment reads are about 2.6 % of the free Class B allowance whatever the
audience. Without it, the ceiling crosses 90 % and the guard would take the station off air, so **Smart Tiered Cache
is mandatory**.

Media in the same bucket (the reference deployment's juke-box, about 90 objects) cost one miss per object per
location per eviction. At an estimated one eviction a day in every city that is 0.89M a month, $0.

## Storage

The lifecycle rule removes old segments with day granularity, so at most ≈2.8 GB of segments (one day at 128 kb/s)
sit in the bucket. The reference deployment's media add ≈0.3 GB. ≈3.1 GB of 10: $0.

## Totals

Legitimate traffic, by design: 26 % of the free Class A, ≈2.6 % of the free Class B for the segments (≈12 % with the
reference media), ≈31 % of the free storage. **It never costs anything, because the guard goes off air first.**

## Attack tail

The only way to a bill is junk cache misses that get past the WAF allowlist, since they count as Class B.

- On `seg.`: at 90 % the guard disables the custom domain. The overshoot is the attack rate times (5 minutes plus the
  analytics delay): 5,000 requests a second for 10 minutes is 3M reads, 2M of them past the 1M margin, $0.72.
- On `media.`: what to do at the threshold is an open question ([plan.md](plan.md#open-questions)).
- Anything worse is stopped at the bank. Cloudflare has no spending cap of its own, so the card on the account should
  have a low monthly limit set by the bank. It is a backstop, not a budget.

## Failed payments

From Cloudflare's billing policy: a failed payment for a usage-based product suspends that product. R2 requests then
return errors; the data is kept, and can be deleted after 30 days without a valid payment method. An overdue balance
blocks purchases and billing changes, and the debt stays owed. Free zones are not affected. saponetta reads 401/403
on its PUTs for one whole window as that suspension and goes SPENTA ([architecture.md](architecture.md#states)).

## Origin load

In normal mode only small text crosses the CDN to the origin. Per location: the playlist at 0.2 requests a second ×
≈1 KB (six entries with program date time and absolute URLs, *est.*) plus `nowplaying.json` at 0.033 a second ×
≈1.5 KB. That is ≈0.25 KB/s (≈2 kb/s) and 0.23 requests a second.

- Tiered Cache on: ≈0.23 requests a second, ≈2 kb/s, ≈0.65 GB a month.
- Tiered Cache off, at the ceiling (D = 330): ≈77 requests a second, ≈0.66 Mb/s, ≈214 GB a month.

Either is trivial for nginx, and a 1 KB playlist is not a «large file».

## Listener cap

Workers pricing: the paid plan is $5 a month including 10M requests, then $0.30 per million, and CPU at $0.02 per
million ms beyond 30M. «Workers runs before the Cloudflare cache, the caching of a request still incurs costs.» The
free plan allows 100,000 requests a day. Gating only the playlist (0.1 requests a second per listener):

| Listeners | Requests a month | Cost |
|---|---|---|
| 1,000 | 259.2M | **≈$84** |
| 10,000 | 2,592M | **≈$831** |

That is why there is no listener cap ([architecture.md](architecture.md#what-saponetta-deliberately-does-not-do)).

## Rejected alternatives

- **Cloudflare Stream:** $1 per 1,000 minutes delivered. 1,000 listeners × 1 hour a day is $1,800 a month.
- **A long-lived public MP3 stream from the origin:** one origin connection per listener. 10,000 × 128 kb/s is
  1.28 Gb/s, more than the reference origin's 1 Gbit/s port (its 30-day peak was 1.13 Gb/s).
- **A fixed-price VPS for the audio** (about €5–6 a month for 20 TB): a fixed fee for audio that R2 serves for free,
  and a failover is excluded anyway.
- **Free streaming platforms** (Zeno.fm, YouTube Live): both insert their own ads. *H:* automated content matching
  would flag parody songs, and the content policies are a further risk.

## Cloudflare terms

*Service-Specific Terms, Application Services* (updated September 28, 2026), «Content Delivery Network (Free, Pro, or
Business)», verbatim:

> Cloudflare’s content delivery network (the “CDN”) Service can be used to cache and serve web pages and websites.
> Unless you are an Enterprise customer, Cloudflare offers specific Paid Services (e.g., the Developer Platform,
> Images, and Stream) that you must use in order to serve video and other large files via the CDN. Cloudflare reserves
> the right to disable or limit your access to or use of the CDN, or to limit your End Users’ access to certain of
> your resources through the CDN, if you use or are suspected of using the CDN without such Paid Services to serve
> video or a disproportionate percentage of pictures, audio files, or other large files. We will use reasonable
> efforts to provide you with notice of such action.

- The Developer Platform terms list R2 among the Developer Platform services, so audio served from R2 through its
  custom domain is the prescribed path. The station's audio never goes through «the CDN without Paid Services».
- The clause has two levers. One is account-wide («your access to or use of the CDN»), the other acts on resources
  («certain of your resources»). Neither is per zone, so a separate zone would only shield against the second.
- *H:* R2 used within its free allowance might not count as a «Paid Service». The terms do not define it, and R2
  requires a payment method.
- There is no failover of the audio to the origin, so the audio never goes back on the plain CDN. If R2 cannot be
  used, the station goes off air with a jingle and any website on the zone stays up.

## Zero-cost audit

Every Cloudflare feature the design relies on, with its free allowance and what the reference deployment uses.

| Feature | Free plan or free allowance | Used | Source |
|---|---|---|---|
| R2 storage | 10 GB-month | ≤ ≈3.1 GB (segments ≤2.8, media 0.3): 31 % | [r2/pricing](https://developers.cloudflare.com/r2/pricing/) |
| R2 Class A | 1M a month | 259,200 (26 %) | same |
| R2 Class B | 10M a month | ≈0.26M segments + ≈0.9M media *(est.)*: ≈12 %, Tiered Cache on | same |
| R2 egress | free | all audio | same |
| R2 DeleteObject | «Free operations include DeleteObject» | 0 (the lifecycle deletes) | same |
| R2 lifecycle rules | up to 1,000 per bucket, prefix scope; no charge stated for expiry («no longer billable once it has been deleted»); deletion within 24 h | 1 (`hls/`, 1 day) | [r2/buckets/object-lifecycles](https://developers.cloudflare.com/r2/buckets/object-lifecycles/) |
| R2 custom domains | no separate charge stated; the zone must be in the same account; r2.dev is rate-limited and «not for production» | 2 (`seg.`, `media.`), r2.dev off | [r2/buckets/public-buckets](https://developers.cloudflare.com/r2/buckets/public-buckets/) |
| **R2 enablement** | **a payment method on file** (*H:* the docs are silent and the dashboard asks). The only non-free requirement; the bank-side card limit covers it | 1 | |
| Smart Tiered Cache | available on Free | on (zone) | [cache/how-to/tiered-cache](https://developers.cloudflare.com/cache/how-to/tiered-cache/) |
| Cache Rules | Free: 10 | 1 | [cache/how-to/cache-rules](https://developers.cloudflare.com/cache/how-to/cache-rules/) |
| Transform Rules (URL rewrite, response header) | Free: 10 in total, no regex | 2 (strip the query on `seg.` and `media.`; ACAO on `seg.`) | [rules/transform](https://developers.cloudflare.com/rules/transform/) |
| Origin Rules | Free: 10, destination port override only | 0: two hostnames instead | [rules/origin-rules](https://developers.cloudflare.com/rules/origin-rules/) |
| WAF custom rules | Free: 5, no regex, Block allowed | 1 | [waf/custom-rules](https://developers.cloudflare.com/waf/custom-rules/) |
| Rate limiting rules | Free: 1, by IP only, 10 s period | 0 (a per-IP threshold is a guess behind CGNAT) | [waf/rate-limiting-rules](https://developers.cloudflare.com/waf/rate-limiting-rules/) |
| GraphQL Analytics | API on all plans, datasets vary by plan, 300 queries per 5 minutes per user. The R2 datasets are not in the plan table (*H*: checked with the guard's token, [plan.md](plan.md#task-10-provisioning-check-and-stream-config)) | 288 queries a day | [graphql-api/limits](https://developers.cloudflare.com/analytics/graphql-api/limits/), [r2/platform/metrics-analytics](https://developers.cloudflare.com/r2/platform/metrics-analytics/) |
| DNS records | Free zones created on or after 2024-09-01: 200 | +4 (`stream.` A and AAAA, two R2 custom domains) | [dns/manage-dns-records](https://developers.cloudflare.com/dns/manage-dns-records/) |
| Always Use HTTPS | Free, zone-wide only | not needed, left untouched | [ssl/…/always-use-https](https://developers.cloudflare.com/ssl/edge-certificates/additional-options/always-use-https/) |
| Origin CA certificate | Free | 1 (`stream.`) | [ssl/origin-configuration/origin-ca](https://developers.cloudflare.com/ssl/origin-configuration/origin-ca/) |
| Workers, Stream, Usage Based Billing notifications | Workers Free: 100k a day, then paid; Stream: $1 per 1,000 minutes; the billing notifications need Pro or above, or pay-as-you-go | **not used** (the guard stands in for the notifications) | [workers pricing](https://developers.cloudflare.com/workers/platform/pricing/), [stream pricing](https://developers.cloudflare.com/stream/pricing/), [notifications](https://developers.cloudflare.com/notifications/notification-available/) |

**Nothing used is paid.** The one condition is R2's payment method. Without a card on file, the only alternatives are
serving the segments from the origin through the free CDN, which this design excludes, or no stream.

## Assumption: one R2 user per account

The guard reads account-wide R2 usage. saponetta assumes the station is the only thing using R2 on the account, so the
whole free allowance is the station's. Anything else in R2 on the same account eats the same allowance and makes the
guard trip sooner.
