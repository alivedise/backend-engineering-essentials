---
id: 9009
title: Negative Caching
state: draft
slug: negative-caching
---

# [BEE-9009] Negative Caching

:::info
A cache that only remembers successful lookups does half its job. Negative caching stores the absence itself with a short TTL and turns the repeated "does not exist" answer into a cheap hit. The lever is TTL sizing: long enough to absorb lookup load, short enough that newly-created resources surface quickly.
:::

## Context

Every caching discussion assumes the store has an answer. Production systems spend real traffic budget on questions whose answer is that there is no answer.

- **DNS resolvers** field queries for domains that do not exist. Without negative caching, every query for `nonexistent.example.com` traverses the full resolution chain to an authoritative NXDOMAIN.
- **HTTP APIs** return 404 Not Found and 410 Gone for unknown or retired resources. Without cacheability, every request for a deleted product re-enters the application.
- **Application caches** fronting databases see queries for IDs that never existed, were deleted, or were authorization-denied. Each miss pays the full store roundtrip.

Negative caching stores the absence as a first-class entry: a sentinel value keyed by the same query, with a short TTL chosen to bound staleness when the absent thing is later created. The read path treats a cached absence as a hit. Repeated lookups for the same absent key cost the store at most about one read per TTL.

This article covers the three protocol layers (DNS, HTTP, application), the TTL sizing question, and two abuse vectors (cache-filling DoS and negative-cache poisoning). Read patterns live in [BEE-9008](cache-aside-and-read-through-patterns.md); HTTP caching mechanics in [BEE-9006](http-caching-and-conditional-requests.md); cache-key design in [BEE-9011](cache-key-design.md).

## What counts as a negative result

Three shapes qualify as negative-cache candidates.

**"The thing does not exist."** DNS NXDOMAIN and NODATA; HTTP 404 and 410; a database query returning zero rows; authorization denial where the resource is genuinely not visible to the caller. The answer is a property of the namespace itself.

**"The answer is final at the protocol layer."** RFC 9110 defines 404, 405, 410, 414, and 501 as heuristically cacheable (`A 404 response is heuristically cacheable; i.e., unless otherwise indicated by the method definition or explicit cache controls`). Caches may store these without an explicit `Cache-Control` opt-in.

**"A deterministic check failed."** An authorization check returning deny for `(user U, resource R)` is a negative-cache candidate until either U's permissions or R changes. The key must encode both sides of the check; invalidation on permission change becomes the correctness lever.

Transient failures are not evidence of absence. A 500 reflects origin state at the moment of the request and may succeed on retry. A connection timeout is a network event; it says nothing about namespace contents. RFC 9111 §3 requires a final status code plus explicit freshness or heuristic cacheability before storage, which excludes most 5xx unless the origin explicitly opts in. Failures can still be cached as failures, separately from absence and for a short time. In DNS this is mandatory: RFC 9520 requires resolvers to cache resolution failures for at least 1 second and at most 5 minutes. The AWS Builders' Library likewise recommends considering an error cache with its own TTL, so that a struggling dependency is not asked the same question repeatedly.

## TTL sizing: the too-long / too-short trade

The negative TTL is the staleness window for absence. A user creates a resource at time `T`; a reader queries at `T+δ`. If `δ` is shorter than a previously cached negative-TTL window, the reader sees "does not exist" despite the resource now existing. Picking the TTL is picking the acceptable `δ`.

**DNS sets the pattern.** RFC 2308 §4 reinterprets the SOA MINIMUM field as the negative-response TTL. §5 gives the operational range: `Values of one to three hours have been found to work well and would make sensible a default. Values exceeding one day have been found to be problematic.`

**Tie TTL to provisioning latency.** If a new resource becomes visible to readers within two minutes of creation, a two-minute negative TTL caps the stale-absence window at its natural bound. Negative TTLs shorter than that defeat the cache without gaining freshness; longer ones create a support channel labeled "my resource does not exist, please wait."

**Scale negative TTL below positive TTL.** The positive TTL bounds staleness of existing data; the negative TTL bounds discovery of new data. A ratio of 10-30% of the positive TTL is a starting point to tune from, not a figure taken from a standard; the provisioning latency above takes precedence.

**Shorter TTLs are a defense lever against adversarial traffic.** A cache-filling attacker wants long negative TTLs so junk entries occupy memory longer; defenders want short TTLs so entries age out under LRU pressure. On untrusted inputs, shorter wins.

## Protocol patterns: DNS vs HTTP

DNS and HTTP negative caching landed in their specs via different routes, and the mechanisms reflect the difference.

**DNS: formalized in the protocol.** RFC 2308 defines negative caching across NXDOMAIN (RCODE 3) and NODATA (NOERROR with an empty answer section). The SOA MINIMUM field carries the negative TTL, bounded by the SOA's own TTL. RFC 8767 adds stale serving for resiliency: `If the data is unable to be authoritatively refreshed when the TTL expires, the record MAY be used as though it is unexpired.` The suggested maximum stale window is `between 1 and 3 days`, and it recommends retrying unresponsive authoritative servers no more often than every 30 seconds. Failure caching has its own limits: RFC 9520 sets a 1-second minimum and a 5-minute maximum for resolution failures, consistent with the 5-minute cap in RFC 2308 §7. RFC 8198 adds aggressive negative caching via NSEC/NSEC3: a validating resolver synthesizes negative answers for ranges proved nonexistent, turning one cached NSEC record into coverage for every name in the proven range.

**HTTP: delegated to Cache-Control.** RFC 9111 §3 permits storing any response whose `status code is final` and that either has explicit freshness (`max-age`, `Expires`, `s-maxage`) or is `defined as heuristically cacheable`. RFC 9110 pins down the latter per code: 404, 405, 410, 414, and 501 are heuristically cacheable; other 4xx and 5xx are not. An origin controls how long a 404 is cached by emitting `Cache-Control: max-age=30`; a CDN in front controls the same via edge configuration.

Cloudflare's default cache behavior illustrates the edge-operator view. For resources it caches by default, when the origin sends no `Cache-Control` or `Expires` header: 200/206/301 cached 120 minutes, 302/303 cached 20 minutes, 404/410 cached 3 minutes. The 3-minute default on 404/410 fits the "short enough that new resources surface quickly" heuristic. Operators may extend caching to 4xx and 5xx via Cache Rules when application semantics allow.

## Abuse and mitigation

Negative caching creates two attack surfaces a positive-only cache does not have.

**Cache-filling DoS.** An attacker generates lookups for distinct nonexistent names (random subdomains, random IDs, random paths). Each lookup misses, populates a negative-cache entry, and evicts a legitimate positive entry under LRU pressure. Hit rate on real traffic collapses.

RFC 9156, the QNAME minimisation standard, notes a DNS variant in which one query with many labels makes a minimising resolver send a query per label: `By using random labels, the attacker can bypass the cache and always require the resolver to send many queries upstream.` RFC 9156 answers with a cap on minimisation iterations and points to RFC 8198 as a partial limit. General mitigations layer: bounded cache size with LRU eviction, per-source rate limits on the not-found path, and, for DNSSEC-signed zones, aggressive negative caching via NSEC records (RFC 8198). Application caches inherit the pattern: bound the negative partition separately from the positive partition, rate-limit the not-found path, and reject malformed identifiers before the lookup. Do not fold unbounded keys into a small hash space: two inputs that collide share one entry, and an attacker could then make a real resource look absent.

**Negative-cache poisoning.** An attacker convinces a cache to store a false "does not exist" for a real resource; legitimate clients then see the resource as gone for the full negative TTL. DNS poisoning historically came through spoofed UDP responses carrying bogus SOA records; HTTP poisoning comes through response-splitting or through compromise of an upstream returning 404 where the origin returns 200. DNSSEC signs negative answers (NSEC/NSEC3), so a resolver rejects an unsigned forged NXDOMAIN. HTTP has no equivalent signature on a 404, so defenses are structural: authenticated channels between CDN and origin, and short TTLs on negative responses from untrusted paths. The shorter the TTL, the shorter the blast radius of a successful poison.

## Implementation patterns in application caches

An application cache in front of a database (Redis, Memcached, an in-process map) needs an encoding for "negative result" distinguishable from "cache miss."

**Sentinel values.** The simplest encoding stores a marker: an empty object `{}`, a typed `NotFound` marker, or a designated string like `"__NEG__"`. The miss path writes the sentinel with a short TTL; the read path checks for the sentinel before treating the response as a hit:

```
cached = cache.get(key)
if cached is NEG_SENTINEL:
  return not_found
if cached is None:        # true miss
  value = store.read(key)
  if value is None:
    cache.set(key, NEG_SENTINEL, negative_ttl)
    return not_found
  cache.set(key, value, positive_ttl)
  return value
return cached
```

**Null-vs-missing discipline.** A cache library returning `null` for both "no entry" and "entry with null value" conflates the two. The sentinel must be syntactically distinguishable from the library's miss signal. Wrapping the value in a typed envelope (`{"kind": "negative"}` vs `{"kind": "value", "data": ...}`) removes the ambiguity at serialization time.

**Interaction with cache-aside and read-through.** [BEE-9008](cache-aside-and-read-through-patterns.md) is where the "loader threw an exception" question surfaces. A cache-aside loader returning `None` for not-found and raising for transient errors can be wrapped to cache only the former. A read-through library that caches loader exceptions (Caffeine does not) must be configured to cache genuine absence only, skipping the `StoreTimeoutException` that happens to land on the call path. Under a fixed cache size, every negative entry is a positive entry not stored; sizing the negative partition explicitly keeps the trade visible.

## Visual

```mermaid
flowchart LR
    Req[Request for key]
    Lookup{Cache lookup}
    NegHit[Negative hit:\nreturn not-found]
    PosHit[Positive hit:\nreturn value]
    Miss[Miss: query store]
    StoreChk{Store has key?}
    Found[Cache value,\nreturn value]
    Absent[Cache sentinel\nwith short TTL,\nreturn not-found]

    Req --> Lookup
    Lookup -->|negative sentinel| NegHit
    Lookup -->|value| PosHit
    Lookup -->|miss| Miss
    Miss --> StoreChk
    StoreChk -->|yes| Found
    StoreChk -->|no| Absent
```

## Example

An API endpoint `GET /api/products/:id` fronts Postgres behind Redis. Unknown IDs return 404. Without negative caching, enumeration traffic (scrapers iterating over ID ranges) keeps hitting Postgres.

The team adds negative caching at the Redis layer with key shape `product:{id}`. On miss the handler reads `SELECT * FROM products WHERE id = $1`; when the row is absent, it writes `SET product:{id} "__NEG__" EX 60` and returns 404. On subsequent reads, `GET product:{id}` returns `"__NEG__"` and the handler returns 404 without touching Postgres. The 60-second TTL matches the team's target of making new products visible within a minute.

On creation the app issues `DEL product:{new_id}` after the Postgres insert commits, which shrinks the stale-absence window for the created ID without closing it. A reader that queried Postgres before the commit can still write its sentinel after the `DEL`, and that entry lives until the 60-second TTL expires. This is the stale-read race from [BEE-9008](cache-aside-and-read-through-patterns.md), and the same version guards close it. Under enumeration against IDs 1..10M, the negative partition can fill with millions of short-TTL entries; the team caps Redis via `maxmemory-policy allkeys-lru` and reduces the negative TTL if negative entries begin evicting positive ones.

## Best Practices

- **MUST** keep the negative TTL within the longest "does not exist" window you can tolerate for a newly created resource.
- **MUST** encode a negative hit so that it cannot be confused with a cache miss.
- **MUST NOT** fill a negative cache from untrusted input without a bound on its size or a rate limit on the not-found path.
- **MUST NOT** record a transient error (5xx, timeout, connection failure) as "does not exist". Where failures are cached, store them as failures with their own short TTL; DNS resolvers MUST do so under RFC 9520.

### Common Mistakes

1. **Negative TTL outlives the provisioning window.** A team caches 404 responses for one hour while the product-creation pipeline makes new products visible in under a minute. Users attempting a purchase immediately after an admin creates the SKU see 404 for the rest of the hour. Size the negative TTL to the provisioning latency the team will defend.

2. **Caching 5xx as if it were 4xx.** A CDN configured to cache "all non-2xx" stores a 502 with a ten-minute TTL; clients receive the cached 502 even after the upstream recovers. Per RFC 9111 §3, storage requires a final status code plus explicit freshness or heuristic cacheability; 5xx other than 501 generally has neither without an explicit origin opt-in. If you cache failures to protect the origin, store them as errors with a TTL of seconds.

3. **Unbounded negative-cache key space.** An application hashes raw user-supplied paths into the negative-cache key. An attacker iterates through millions of random paths; the negative cache fills, evicts legitimate entries, and positive hit rate collapses. Bound the negative partition size, rate-limit the not-found path per source, and reject paths that cannot be valid before they reach the cache.

4. **Null-vs-missing confusion in the cache encoding.** The cache client returns `null` for both "no entry" and "entry with null value," and the application uses `null` as its not-found sentinel. Every lookup after the first treats the sentinel as a miss and re-queries the store. Use a syntactically distinct sentinel that cannot collide with the client's miss signal.

5. **Authorization denies cached without permission-change invalidation.** A service caches `authz:deny:{user}:{resource}` for ten minutes; an admin grants access, but the user still sees deny for the rest of the TTL. Either wire the permission-change path to invalidate the negative key, or shorten the authz-deny TTL to the worst-case grant-to-effect latency the team will accept.

## Related Topics

- [BEE-9001](caching-fundamentals-and-cache-hierarchy.md) -- Caching Fundamentals and Cache Hierarchy: the positive-vs-negative TTL distinction specializes the TTL concept introduced there.
- [BEE-9002](cache-invalidation-strategies.md) -- Cache Invalidation Strategies: invalidation-on-create shortens the wait for new resources that must appear quickly.
- [BEE-9006](http-caching-and-conditional-requests.md) -- HTTP Caching and Conditional Requests: this article extends the HTTP treatment to heuristically cacheable non-2xx codes (404, 410).
- [BEE-9008](cache-aside-and-read-through-patterns.md) -- Cache-Aside and Read-Through Patterns: negative caching resolves the "cache the loader exception?" question surfaced in BEE-9008 Common Mistakes #1.
- [BEE-9011](cache-key-design.md) -- Cache Key Design: negative entries share the keyspace with positive entries and inherit canonicalization, tenant-scoping, and version-epoch patterns.
- [BEE-9010](ttl-selection-and-jitter.md) -- TTL Selection, Jitter, and Probabilistic Early Expiration: covers the positive-TTL sizing that this article's negative TTL is set against.

## References

- [RFC 2308 -- Negative Caching of DNS Queries (DNS NCACHE)](https://www.rfc-editor.org/rfc/rfc2308.html) -- defines NXDOMAIN and NODATA negative caching, reinterprets SOA MINIMUM as the negative TTL (§4-§5), and gives the operational range (one to three hours; over one day is problematic).
- [RFC 8767 -- Serving Stale Data to Improve DNS Resiliency](https://www.rfc-editor.org/rfc/rfc8767.html) -- extends negative caching with a stale-serving window, recommends a maximum stale TTL "between 1 and 3 days," and recommends rechecking failed authorities no more often than every 30 seconds.
- [RFC 9520 -- Negative Caching of DNS Resolution Failures](https://www.rfc-editor.org/rfc/rfc9520.html) -- updates RFC 2308; resolvers MUST cache resolution failures for at least 1 second and MUST NOT cache them for longer than 5 minutes.
- [RFC 8198 -- Aggressive Use of DNSSEC-Validated Cache](https://www.rfc-editor.org/rfc/rfc8198.html) -- validating resolvers synthesize negative answers for ranges proved nonexistent via cached NSEC/NSEC3 records; mitigates random-QNAME flooding.
- [RFC 9156 -- DNS Query Name Minimisation to Improve Privacy](https://www.rfc-editor.org/rfc/rfc9156.html) -- describes how random labels let an attacker "bypass the cache and always require the resolver to send many queries upstream" when QNAME minimisation splits one query into many; limits iterations and references RFC 8198.
- [RFC 9111 -- HTTP Caching, §3 Storing Responses in Caches](https://www.rfc-editor.org/rfc/rfc9111.html#name-storing-responses-in-caches) -- storage requires a "final" status code and either explicit freshness or a status code "defined as heuristically cacheable."
- [RFC 9110 -- HTTP Semantics, §15.5.5 404 Not Found and §15.5.11 410 Gone](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.5.5) -- 404 and 410 responses are "heuristically cacheable; i.e., unless otherwise indicated by the method definition or explicit cache controls"; 405, 414, and 501 share the classification.
- [Cloudflare -- Default Cache Behavior](https://developers.cloudflare.com/cache/concepts/default-cache-behavior/) -- caches 200/206/301 for 120m, 302/303 for 20m, 404/410 for 3m; these apply when the response carries no `Cache-Control` or `Expires` header.
- [Cloudflare -- Cache by status code](https://developers.cloudflare.com/cache/how-to/configure-cache-status-code/) -- operators may set cache TTLs per status code or range, including 4xx and 5xx.
- [AWS Builders' Library -- Caching challenges and strategies](https://aws.amazon.com/builders-library/caching-challenges-and-strategies/) -- recommends considering a negative cache for downstream errors with a TTL distinct from positive entries.
