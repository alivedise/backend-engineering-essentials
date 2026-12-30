---
id: 9010
title: TTL Selection, Jitter, and Probabilistic Early Expiration
state: draft
slug: ttl-selection-and-jitter
---

# [BEE-9010] TTL Selection, Jitter, and Probabilistic Early Expiration

:::info
TTL is a correctness lever dressed up as a performance knob. It bounds the staleness window between a store write and a cache invalidation, shapes how many keys expire in the same second, and decides whether a backend sees a smooth refresh load or a synchronized cliff. Jitter spreads the cliff; probabilistic early expiration shrinks it for a single hot key.
:::

## Context

Practitioners pick TTL like a deadline. Five minutes feels safe. Ten minutes feels generous. An hour feels suspicious. The number is the staleness budget a reader may observe between two real events: a writer updated the store, and the cache got the memo.

TTL is also a coordinator. N keys written at the same second expire at the same second; the cache that absorbed steady traffic for five minutes suddenly stops absorbing it. [BEE-9005](cache-stampede-and-thundering-herd.md) surveys six mitigation mechanisms at surface depth. This article goes deeper on two of them (jitter, XFetch), frames TTL as a correctness decision, and maps the protocol-layer freshness machinery that encodes the same trade-offs at HTTP and DNS.

Related operational levers: [BEE-9002](cache-invalidation-strategies.md) treats TTL as a fallback consistency mechanism, [BEE-9009](negative-caching.md) covers negative-TTL sizing relative to positive TTL, [BEE-9006](http-caching-and-conditional-requests.md) covers `Cache-Control` and `Age`, [BEE-9001](caching-fundamentals-and-cache-hierarchy.md) introduces the TTL concept this article specializes.

## TTL as a correctness decision

A cache stores a value observed at time `T`. A reader at `T+δ` receives whatever was cached; the store may have been updated anywhere inside `(T, T+δ)`. TTL caps `δ`. A 5-minute TTL on an inventory count means a customer may see a count up to 5 minutes out of date. Picking the number is picking the acceptable staleness.

The sizing question becomes "how long is a stale read tolerable?" For a product title, the answer may be an hour. For an inventory count under flash-sale conditions, 2 seconds. For an account balance, zero, which means the value does not belong in a cache.

Two sizing heuristics follow. First, tie TTL to observed mutation frequency. If a key is written about once per hour, a TTL of a few minutes means a reader sees the old value for at most those few minutes after each write; a TTL near an hour means most cached reads can be stale. Second, align TTL to the business-visible event it must react to: a pricing change at the top of the hour wants entries that expire at the hour boundary, so the old price is not served past it, and a deploy that invalidates a computed cache wants a TTL shorter than the deploy cadence so the worst-case stale read is bounded by the next deploy even if the invalidation event drops.

TTL is also a backstop. When event-driven invalidation fails (message bus lag, dropped event, misconfigured consumer), TTL is the ceiling on staleness. The team that ships invalidation-on-write without a TTL signs up for unbounded staleness on any invalidation failure; a 24-hour TTL alongside the event-driven path caps the blast radius at one day.

## Jitter: preventing synchronized expiry

When N keys share an expiry time, all N miss simultaneously. Cache warm-up jobs, bulk imports, and deploy-time prefetch scripts create this shape: the script writes 50,000 keys in under a second with `SET key value EX 300`, and five minutes later a single second sees 50,000 misses.

Jitter spreads the cliff. Each key's TTL is drawn from a small random range:

```
effective_ttl = base_ttl + uniform(-jitter_range, +jitter_range)
```

A range of 5-20% of the base TTL is a common-sense starting point; no standard sets it. At `base_ttl=300` and `jitter_range=30`, 50,000 keys spread their expiry across 60 seconds instead of 1 second; peak refresh rate drops by roughly 60×.

The same reasoning appears in the AWS Architecture Blog's "Exponential Backoff and Jitter," which compares full, equal, and decorrelated jitter for retries: adding randomness turns synchronized spikes into a roughly constant rate.

For TTL jitter the problem is simpler: one draw per key at write time over a small range. The `base + uniform(0, jitter_range)` form never shortens the TTL and extends the worst-case staleness by `jitter_range`; symmetric `±jitter_range` keeps the average at `base_ttl` and has the same worst case. Either variant spreads synchronized expiry.

Tuning the range. A small range is enough when writes already spread across tens of seconds. A wider range fits writes that land in a single second (deploy-time warm-up, scheduled batch). The longest effective TTL, `base_ttl + jitter_range`, MUST stay within the staleness budget, and the shortest MUST stay long enough for the cache to absorb load.

Jitter addresses the synchronized-write shape. A hot key with a single expiry still sees every concurrent request miss at that moment; that case needs the stampede-prevention mechanisms in [BEE-9005](cache-stampede-and-thundering-herd.md) (mutex, singleflight, XFetch, stale-while-revalidate). Jitter and per-key stampede prevention solve different problems.

## Probabilistic early expiration (XFetch)

Vattani, Chierichetti, and Lowenstein ("Optimal Probabilistic Cache Stampede Prevention," VLDB 2015) shrink the expiry cliff for a single hot key by moving some refreshes earlier. Each read takes a random draw; if the draw crosses a threshold that rises as expiry approaches, the reader refreshes now instead of waiting. The threshold is weighted by recompute cost, so expensive recomputes trigger sooner and the backend sees a few overlapping recomputes instead of one per waiting reader.

The decision rule (Figure 3 of the paper, in the form given by Wikipedia's "Cache stampede" article):

```
if (!value || (time() - delta * beta * log(rand(0, 1))) >= expiry) {
  recompute()
}
```

- `delta` -- the measured recompute time, stored alongside the value.
- `beta` -- tuning constant; default `1.0`.
- `log(rand(0, 1))` -- natural logarithm of uniform `(0, 1]`, never positive; subtracting `delta * beta * log(U)` pushes the comparison point forward. The expected offset scales with `delta`, so expensive recomputes trigger sooner.
- `expiry` -- absolute expiry timestamp.

The paper proves that drawing the gap from an exponential distribution is asymptotically optimal: no other distribution with an equally short lead can keep the stampede much smaller. For the default `beta = 1` it puts the expected stampede at about 2.4 processes on a busy key, however many readers there are. A larger `beta` buys fewer overlapping recomputes with an earlier refresh, and a smaller one does the reverse.

**Working out the numbers for your key.** Suppose reads for a key arrive as a Poisson process at `r` per second. A read arriving `t` seconds before expiry triggers a refresh with probability `e^(-t / (beta * delta))`. Integrating over the window gives three results, which are derived here rather than quoted from the paper:

- The probability that no read triggers before expiry, so the first refresh is a hard miss, is `e^(-r * beta * delta)`.
- When `r * beta * delta` is well above 1, the first refresh fires about `beta * delta * (ln(r * beta * delta) + 0.58)` seconds before expiry.
- On such a busy key, the expected number of recomputes that start before the first one finishes, counting the first, is `e^(1/beta)`: about 2.7 at `beta = 1`, 1.6 at 2, 1.3 at 4, and 7.4 at 0.5. The value at `beta = 1` is slightly above the paper's 2.4.

The lead scales with the recompute time and only logarithmically with the read rate. It does not depend on the TTL.

```python
import math, random, time

def read_xfetch(key, recompute_fn, ttl_seconds, beta=1.0):
    entry = cache.get_with_metadata(key)  # {value, expiry, delta}
    now = time.time()

    if entry and now - entry["delta"] * beta * math.log(1.0 - random.random()) < entry["expiry"]:
        return entry["value"]

    start = time.time()
    value = recompute_fn()
    delta = time.time() - start
    cache.set_with_metadata(key, value, expiry=time.time() + ttl_seconds, delta=delta)
    return value
```

XFetch pays off when `r * beta * delta`, the number of reads that arrive during one recompute scaled by `beta`, is at least about 3; the chance of a hard miss is then 5% or less. For a key with 100 reads per second and a 150 ms recompute, the product is 15 and the first refresh fires about 0.5 seconds before expiry, in the last 0.2% of a 300-second TTL. For a key with 1 read per minute the draw almost never fires before expiry; use singleflight or a mutex instead.

Tuning by regime:

- **Default (`beta = 1`)** -- the authors' default; two to three overlapping recomputes at a high read rate.
- **Expensive recompute (`beta = 2` to `4`)** -- the lead grows by at least the same factor; overlapping recomputes drop to about 1.6 and 1.3.
- **Low `beta` (0.5 or lower)** -- refreshes start closer to expiry; expect about 7 overlapping recomputes at `beta = 0.5`. Suitable only when the recompute is cheap enough to overlap.

XFetch composes with jitter: jitter handles the synchronized-write shape across N keys; XFetch handles the single-hot-key stampede. Teams with both shapes apply both.

## Adaptive TTL based on volatility

Volatility varies across keys. A product title changes once per quarter; its inventory count changes per checkout. Assigning the same TTL to both wastes hits on titles and produces stale inventory reads.

Adaptive TTL sizes each key's expiry against its observed or declared mutation rate. Two implementations:

**Declared volatility.** The writer annotates each record with a `volatility_class` (`static`, `slow`, `volatile`, `hot`); the cache layer maps class to TTL (1 hour, 10 minutes, 1 minute, 10 seconds). A key's TTL changes only when its class does.

**Observed volatility.** The cache maintains an EMA of inter-write intervals and sets TTL to a fraction of the current EMA (e.g., 30%). A key mutating once per second converges to ~300ms TTL; a key mutating once per day converges to ~7 hours. Cost: one bookkeeping write per update plus per-key state.

A busy key's TTL can collapse toward zero under observed sizing, stopping the cache from absorbing load. Adaptive TTL MUST enforce a floor (for example, 100ms-1s) independent of the observed interval, and MUST cap at a ceiling so rare-write keys do not accumulate unbounded staleness.

DynamoDB DAX illustrates declared volatility at library level: item cache defaults to 5-minute TTL, separately configurable from the query cache's 5-minute TTL via `record-ttl-millis` and `query-ttl-millis`. The operator picks different TTLs for item reads vs query results, matching each to its underlying mutation rate.

## Protocol-level freshness: HTTP and DNS

HTTP and DNS encode the same TTL framing at the protocol layer.

**HTTP.** RFC 9111 §4.2 defines freshness lifetime as the length of time between response generation and expiration. §4.2.1 gives the precedence: `s-maxage` for shared caches, then `max-age`, then `Expires - Date`, then heuristic. §4.2.2 caps heuristic freshness at "some fraction of the interval since that time. A typical setting of this fraction might be 10%," tied to `Last-Modified`. The `Age` response header carries "the cache's estimate of the number of seconds since the origin server generated or validated the response," so downstream caches compute remaining freshness without re-asking the origin. The `s-maxage`-overrides-`max-age` pattern lets the operator ship a longer shared TTL to CDNs while keeping a shorter private TTL at the browser. Origin-side jitter applies the same way: a burst of responses may carry slightly different `max-age` values to avoid synchronized CDN expiry.

**DNS.** Each record carries a positive TTL in seconds; negative answers use the SOA MINIMUM field per RFC 2308 (covered in [BEE-9009](negative-caching.md)). Positive TTLs follow the same staleness-budget framing: a record that changes on deploy wants a short TTL, a record that changes once a year tolerates a long one. The DNS specifications cited here define no equivalent of XFetch.

Memcached has an `exptime` footgun: the value is interpreted as seconds-from-now if at most 30 days (`60*60*24*30 = 2592000` seconds), and as an absolute Unix epoch otherwise. A team intending a 1000-hour TTL that sends `set key 0 3600000 <bytes>` writes an entry that expired in 1970. Keep relative values at or under 30 days, or pass an explicit Unix timestamp for longer horizons. Redis's `EX` option has no such switch; it is always a relative number of seconds.

## Visual

```mermaid
flowchart LR
    Now[Now: time = t]
    Expiry["Expiry: time = t + TTL"]
    Read[Read arrives]
    Draw["Draw U ~ uniform(0,1]<br/>compute d*beta*ln(U)"]
    Gate{"now - d*beta*ln(U)<br/>>= expiry?"}
    Serve[Serve cached value]
    Refresh[Refresh now<br/>re-cache with new TTL]

    Read --> Draw --> Gate
    Gate -- "no (most of the TTL)" --> Serve
    Gate -- "yes (probability rises as<br/>time approaches expiry)" --> Refresh
    Now -.-> Expiry
```

## Example

A product recommendation cache fronts a service that takes ~150ms per compute. The team uses Redis with a 5-minute base TTL. At peak, ~10,000 trending product keys see 5-20 reads per second each, plus a front-page key that sees 1,000.

A naive deploy populates all 10,000 keys during warm-up in a 2-second window. Five minutes later, 10,000 keys expire across the same 2 seconds; the recommendation service sees a ~5,000 RPS spike against a ~33 RPS baseline, and its tail latency climbs.

The fix layers two mechanisms. Write-time jitter sets each key's TTL to `300 + uniform(-30, +30)` seconds, widening the expiry spread from 2 to about 62 seconds and dropping the peak refresh rate to ~160 RPS. Each refresh draws a new offset, so later cycles spread further and drift toward the ~33 RPS baseline. XFetch handles overlapping recomputes per key and leaves the fleet-wide rate alone. On the front-page key, an uncoordinated expiry would send about 150 overlapping recomputes (1,000 reads per second for 150 ms); with `beta = 1` the expected number is about 2.7, starting about 0.8 seconds early. On the ordinary keys XFetch does less: at 20 reads per second 5% of windows still end in a hard miss, and at 5 reads per second 47% do. Those keys see only about two to four overlapping recomputes at expiry in the first place, so the team relies on singleflight there. The team applies neither mechanism to account-balance lookups, which are not cached because the staleness budget is zero.

These figures come from the formulas above and agree with a simulation of 20,000 expiry windows per case (Poisson arrivals, 300-second TTL, fixed 150 ms recompute): hard-miss rates of 47% at 5 reads per second and 5% at 20, and 2.7 overlapping recomputes at 100 and at 1,000.

## Best Practices

- **MUST** size positive TTLs so that observable staleness stays inside the window you will defend. Protocol-level TTLs (HTTP `max-age`, DNS record TTLs and the SOA MINIMUM) follow the same rule.
- **SHOULD** add jitter when many keys are written together, so that they do not expire together.
- **MAY** use probabilistic early expiration (XFetch) for hot keys with an expensive recompute. Start at `beta = 1`, the authors' default, and raise it for fewer overlapping recomputes at the cost of an earlier refresh.
- **SHOULD** keep a TTL behind event-driven invalidation, so that a lost event cannot leave an entry stale forever.

### Common Mistakes

1. **Bulk-populating every cache entry with the same TTL.** A warm-up script sets 50,000 keys to `EX 300`; five minutes later they all expire in the same second and the backend absorbs a 50,000-miss burst. Apply write-time jitter: a 5-20% random offset per key turns the cliff into a spread.

2. **Setting XFetch `beta` too low on expensive recomputes.** A team picks `beta=0.3` to avoid refreshing early. With a 2-second recompute and one read per second, 55% of windows reach expiry with no early refresh, against 14% at `beta=1`. On busier keys the expected number of overlapping recomputes rises to about 28. Default to `beta=1`; raise it for expensive recomputes where overlapping work would overload the backend.

3. **Memcached `exptime` over 30 days.** `set key 0 7776000 <bytes>` (90 days) is parsed as an absolute Unix timestamp that landed in 1970; the entry is expired at write time. Keep relative values at or under `2592000` seconds, or pass an explicit Unix epoch for longer horizons.

4. **Treating TTL as a performance knob.** A team extends TTL from 5 minutes to 2 hours because "the hit rate went up." The staleness window is now 24 times as long; a user opens a product page and sees a price that was last true 100 minutes ago. TTL extensions MUST be justified against the staleness window the team will defend. Hit rate is a downstream metric; the budget being spent is freshness. If hit rate is the goal, add XFetch or warm the cache.

5. **Adaptive TTL without a floor.** Observed-volatility sizing scales TTL to 30% of the EMA inter-write interval. A key with a stuck-in-a-retry-loop writer sees 1,000 writes per second; TTL converges to 0.3ms, the cache stops absorbing reads, and the backend takes full read load. Floor the adaptive TTL at an operator-chosen minimum (100ms-1s) and cap it at a maximum (hours) so both ends stay bounded.

## Related Topics

- [BEE-9001](caching-fundamentals-and-cache-hierarchy.md) -- Caching Fundamentals and Cache Hierarchy: introduces the TTL concept this article specializes for operational tuning.
- [BEE-9002](cache-invalidation-strategies.md) -- Cache Invalidation Strategies: TTL is the fallback mechanism when event-driven invalidation misses; this article treats sizing that fallback.
- [BEE-9005](cache-stampede-and-thundering-herd.md) -- Cache Stampede and Thundering Herd: surveys mitigation mechanisms; this article goes deeper on the math of jitter and XFetch specifically.
- [BEE-9006](http-caching-and-conditional-requests.md) -- HTTP Caching and Conditional Requests: the HTTP-layer expression of the same freshness-lifetime framing, with `Cache-Control`, `Age`, and the s-maxage precedence cascade.
- [BEE-9009](negative-caching.md) -- Negative Caching: negative-TTL sizing references positive-TTL sizing; this article provides the positive-TTL side of the trade-off.
- [BEE-9013](purge-strategies-and-surrogate-keys.md) -- Purge Strategies and Surrogate Keys: purge is the operator-initiated event that cuts short the TTL window this article sizes; soft purge composes with `stale-while-revalidate` sized using the framing here.

## References

- [Vattani, Chierichetti, and Lowenstein -- "Optimal Probabilistic Cache Stampede Prevention" (VLDB 2015)](https://www.vldb.org/pvldb/vol8/p886-vattani.pdf) -- primary source for the XFetch algorithm and its optimality analysis. Theorem 7 gives the stampede-size result, Theorem 8 the optimality result, and Figure 3 the algorithm with its default `beta = 1`.
- [Cache stampede -- Wikipedia](https://en.wikipedia.org/wiki/Cache_stampede) -- secondary source carrying the XFetch rule verbatim: `if (!value || (time() - delta * beta * log(rand(0, 1))) >= expiry)`; notes `beta=1` "works well in practice" and `beta > 1` "favour earlier recomputations."
- [Avoiding Cache Stampede with XFetch -- pjatk.in](https://pjatk.in/avoiding-cache-stampede.html) -- practitioner analysis: `beta > 1.0` "favours earlier recomputations," `beta < 1.0` "favours later recomputations."
- [RFC 9111 -- HTTP Caching, §4.2 Freshness](https://www.rfc-editor.org/rfc/rfc9111.html#name-freshness) -- freshness lifetime, precedence order (`s-maxage > max-age > Expires > heuristic`), `Age` header semantics, and the 10% heuristic fallback tied to `Last-Modified`.
- [Memcached protocol -- exptime semantics](https://github.com/memcached/memcached/blob/master/doc/protocol.txt) -- `exptime` is seconds-from-now if at most `60*60*24*30 = 2592000`, absolute Unix epoch otherwise.
- [DynamoDB DAX -- Cluster management](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DAX.cluster-management.html) -- 5-minute default TTL for both item and query caches, separately configurable via `record-ttl-millis` and `query-ttl-millis`.
- [DynamoDB DAX -- Concepts](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DAX.concepts.html) -- "The item cache has a Time to Live (TTL) setting, which is 5 minutes by default"; TTL of zero disables time-based expiration.
- [Exponential Backoff and Jitter -- AWS Architecture Blog](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/) -- compares full, equal, and decorrelated jitter and gives the rationale for spreading synchronized retries; the same reasoning applies to TTL expiry.
- [Timeouts, Retries, and Backoff with Jitter -- AWS Builders' Library](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) -- "Jitter adds some amount of randomness to the backoff to spread the retries around in time"; synchronized clients "line up and trigger their requests at the same time."
