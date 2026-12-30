---
id: 9008
title: Cache-Aside and Read-Through Patterns
state: draft
slug: cache-aside-and-read-through-patterns
---

# [BEE-9008] Cache-Aside and Read-Through Patterns

:::info
Where the cache-fill logic lives decides the failure envelope. Cache-aside puts it in the application; read-through pushes it into the cache library. The choice shapes how concurrent misses coalesce, how the classic stale-read race manifests, and where ownership of correctness sits.
:::

## Context

Every read path decides one thing: on a cache miss, who goes to the store and puts the result back. Two arrangements dominate production deployments.

- **Cache-aside** (also called lookaside or, in AWS wording, "lazy loading") keeps the logic in the application. The app reads the cache, sees a miss, reads the store, and writes the cache. The application owns correctness of the fill.
- **Read-through** delegates the fill to a cache library. The application calls one method; on a miss, the library invokes a `CacheLoader`, stores the returned value, and returns it. The library owns correctness of the fill.

The patterns look interchangeable in a single-threaded example and diverge sharply under concurrency and failure. [BEE-9007](write-through-write-behind-write-around.md) covered the write-path counterpart; this article is the read-path treatment. Keys are assumed to be designed already; see [BEE-9011](cache-key-design.md). Cache invalidation as a general topic lives in [BEE-9002](cache-invalidation-strategies.md), which sketches the stale-read race; this article extends that treatment from the read-pattern angle.

A single service often uses both patterns: Caffeine read-through for hot in-process reads, cache-aside against a shared Redis behind it. Mixing them in a deployment is fine; mixing them on the same key is where correctness bugs live.

## Cache-aside (lookaside)

Cache-aside keeps the fill logic in application code. The shape is three steps:

```
function get(key):
  value = cache.get(key)
  if value is null:              # miss
    value = store.read(key)
    cache.set(key, value, ttl)
  return value
```

AWS ElastiCache documents the pattern under the name "lazy loading," defines it as "a caching strategy that loads data into the cache only when necessary," and lists the miss cost: "Each cache miss results in three trips": the cache request, the database query, and the cache write. AWS also calls out the stale-data risk that [BEE-9002](cache-invalidation-strategies.md) covers in depth, because this strategy does not update the cache when the database changes.

The names vary. Practitioners use "cache-aside" and "lazy loading" interchangeably; AWS documentation defaults to "lazy loading." Ehcache calls the same shape "cache-aside," contrasted with its own "cache-as-SoR" pattern where "the pattern delegates SoR reading and writing activities to the cache."

**What the application owns.** The cache boundary is two library calls: `cache.get(key)` and `cache.set(key, value, ttl)`. Everything else is application code: the store read, error handling, the decision whether to cache a negative result, the TTL, and any single-flight coalescing across concurrent misses for the same key. Cache-aside gives maximum control at the cost of writing and testing that logic uniformly across every call site.

**The miss path runs in application code.** A cache-aside miss issues the store read inside the request handler, on whatever thread handled the cache lookup. If the store times out, the application decides what to return: a cached stale value, a default, or an error. No library default picks for the application.

**Single-flight is not free.** N concurrent requests on the same cold key issue N store reads under naive cache-aside. The fix (a per-key mutex or a singleflight helper) has to be written explicitly and applied at every call site. Missing it on one path is a thundering herd waiting for cold-cache restart or a popular-key expiry.

## Read-through

Read-through puts the fill logic inside the cache library. The application calls one method:

```
value = cache.get(key)   // library handles miss internally
```

On a miss, the library invokes a `CacheLoader` supplied at construction time, caches the returned value, and returns it. Caffeine's wiki puts the shape: "A `LoadingCache` is a `Cache` built with an attached `CacheLoader`." Ehcache 3.x describes the same shape under its "cache-as-SoR" name: "using the cache as though it were the primary system-of-record" where "the pattern delegates SoR reading and writing activities to the cache." In Ehcache, a loader component backs read-through and a writer component backs write-through; the two compose into one configuration.

**Single-flight for free.** Caffeine's `LoadingCache.get(K key)` Javadoc states: "If another call to get is currently loading the value for the key, this thread simply waits for that thread to finish and returns its loaded value," and "the entire method invocation is performed atomically, so the function is applied at most once per key." Concurrent misses coalesce to one loader invocation; the application writes no coalescing code.

**Asynchronous loading.** Caffeine's `AsyncCacheLoader` handles loaders returning a `CompletableFuture`; the wiki notes "a `CacheLoader` should be supplied when the computation is best expressed in a synchronous fashion. Alternatively, an `AsyncCacheLoader` should be supplied when the computation is expressed asynchronously." The same single-flight guarantee applies.

**What the library owns.** Fill atomicity, coalescing, and the decision to invoke the loader. It does not own the loader's failure policy. If the loader throws, Caffeine propagates the exception and leaves the mapping unestablished, so the failure is not cached. Other libraries may differ; read the specific library's loader-exception semantics before relying on either behavior.

**What the application still owns.** Picking the TTL, bypass decisions, cache-unavailable handling, and composing the loader with retries, circuit breakers, or fallbacks. The library removes the ceremony; the application still shapes the fill behavior.

## The stale-read race

Both patterns can serve stale data when a reader's miss-fill races a concurrent writer's invalidation. [BEE-9002](cache-invalidation-strategies.md) sketches the shape at the invalidation level; the read-pattern angle is worth restating:

```
Reader A:                     Writer B:
1. cache.get(k) -> miss
2. store.read(k) -> v_old
3.                            store.write(k, v_new)
4.                            cache.delete(k)
5. cache.set(k, v_old, ttl)   # A caches the stale value
```

A's store read observes the pre-write value. B's invalidation happens before A's cache set. The cache holds `v_old` with a full TTL ahead of it; nothing short of a manual delete or TTL expiry will unstick it. Azure's cache-aside documentation describes the related write-order hazard: "if you remove the cached item first, there's a small window of time when a client might fetch the item before the data store is updated... the cache miss causes the application to retrieve the outdated item from the data store and add it back to the cache. This sequence leads to stale data in the cache."

Three mitigations come up in practice.

**Leases.** The Facebook memcache NSDI '13 paper introduced the lease mechanism in §3.2.1. Memcached issues a lease token to a reader on miss; the reader must present the token when writing the fill. A concurrent invalidation revokes the token, so a fill arriving with a stale token is rejected. A practitioner write-up, "Handling Stale Sets and Thundering Herds of Cache," describes the mechanism: "A memcached instance gives a lease to a client to set data back into the cache when that client experiences a cache miss... verification can fail if memcached has invalidated the lease token due to receiving a delete request for that item." The paper also limits token issuance to one every 10 seconds per key, which addresses the cold-cache thundering herd below.

**CAS tokens.** Memcached's basic `cas` command does not close this race. The protocol defines `cas` as "a check and set operation which means 'store this data but only if no one else has updated since I last fetched it,'" and its token as "a unique 64-bit value of an existing entry." On a miss there is no entry, so `gets` returns no token to present. `cas` protects refreshing an entry that is still cached: if another client changed it, the store returns `EXISTS`; if a delete removed it, the store returns `NOT_FOUND`. For miss fills, the memcached meta commands offer a lease-like sequence. `mg` with the `N` flag creates an empty stub on a miss and marks one client as the winner with a `W` flag; adding the `c` flag returns the stub's CAS value. The winner reads the store and writes with `ms` and `C(token)`. If a delete removed the stub in the meantime, the write fails with `NF`.

**Version guards.** The writer increments a version counter alongside the store write; the reader records the version before the store read; the fill writes `(value, version)` only if the recorded version still matches the current one. The comparison and the write have to be one atomic step on the cache server, for example a Redis Lua script that compares a version key and then sets the value. Checking in the application and writing afterwards leaves the same race open. Version guards compose with the version-epoch pattern from [BEE-9011](cache-key-design.md).

Cache-aside picks a mitigation explicitly. Read-through inherits whatever the library provides. Caffeine's Javadoc states that the behavior of `invalidate` "is undefined for an entry that is being loaded (or reloaded) and is otherwise not present," which is exactly this race. A Caffeine read-through deployment therefore either accepts a stale-read window bounded by TTL or layers an application-level version guard on top.

## Concurrent-miss load storm

A cold cache or a popular-key expiry produces N simultaneous misses on the same key. Without coalescing, each miss issues its own store read. For a 20 ms row and 10,000 req/s on a single key, an uncoalesced expiry turns one miss into roughly 200 simultaneous queries until the first finishes.

**Cache-aside needs explicit coalescing.** Options: a per-key mutex in a shared map, a single-flight helper routing duplicate requests to the first in-flight load, or request collapsing at the client layer. The AWS Builders' Library treats this as a general pattern: for concurrent misses against the same uncached resource, "ensure that only one pending request is out for uncached resources."

**Read-through coalesces by default.** Caffeine's per-key atomicity guarantee ("the function is applied at most once per key") means N concurrent `get(k)` calls trigger one loader invocation and N return paths. Check that your library documents the same guarantee before relying on it.

**Cross-process coalescing is out of scope for both patterns.** Two application instances calling `cache.get(k)` on a shared cache each coalesce their own threads; neither coordinates with the other. Cross-process coalescing needs a separate mechanism: leases at the cache backend, a request-collapsing proxy, or background refresh ahead of expiry. Full stampede-mitigation treatment lives in [BEE-9005](cache-stampede-and-thundering-herd.md).

## Selection guidance

| Axis | Cache-aside | Read-through |
|---|---|---|
| Fill-logic ownership | Application | Cache library |
| Single-flight across threads | Manual (mutex or singleflight) | Built-in where documented (Caffeine) |
| Loader-failure policy flexibility | Full (app decides) | Library-dependent |
| Per-call-site uniformity | Depends on discipline | Library boundary enforces it |
| Testability of fill path | Straightforward (plain function) | Exercise loader through the library |
| Dependency weight | Just a cache client | Cache library with loader API |
| Fit when fill logic varies per call site | Natural | Awkward |

**Workload signals.**

- **Uniform fill across many call sites, JVM stack, single-flight needed**: read-through. Caffeine documents per-key coalescing.
- **Per-call-site fill variation, custom error handling, non-JVM stack, or a cache client lacking a `CacheLoader`-style API** (most Redis and Memcached clients): cache-aside.
- **Read-after-write consistency is primary**: neither pattern solves this alone. Pair the read pattern with a write pattern from [BEE-9007](write-through-write-behind-write-around.md) and a stale-read mitigation from the section above.
- **Cross-process coalescing required**: pick a stampede-prevention mechanism independent of the read pattern.

Tiered shapes work too: read-through in an in-process Caffeine cache, cache-aside against a shared Redis behind it. Single-flight within the JVM, application-controlled fill at the Redis boundary.

## Visual

```mermaid
flowchart LR
    subgraph CA[Cache-aside]
      CA_app[Application] --> CA_cache[Cache]
      CA_cache -.miss.-> CA_app
      CA_app -.on miss.-> CA_store[Store]
      CA_store -.value.-> CA_app
      CA_app -.fill.-> CA_cache
    end

    subgraph RT[Read-through]
      RT_app[Application] --> RT_cache[Cache library]
      RT_cache -.internal miss.-> RT_loader[CacheLoader]
      RT_loader --> RT_store[Store]
      RT_store -.fill.-> RT_cache
    end
```

## Example

A user-profile service fetches `profile:user:42` from Postgres behind Redis or Caffeine. The caller view is identical; fill ownership differs.

**Cache-aside against Redis.** The HTTP handler calls `GET profile:user:42`. Miss. It reads `SELECT * FROM profiles WHERE user_id = 42` from Postgres, serializes the row, and calls `SET profile:user:42 "..." EX 300`. To prevent a thundering herd on expiry, the handler wraps the store read in a per-key `singleflight.Do` helper so concurrent misses share one query. A concurrent write invalidates via `DEL profile:user:42`; if the invalidation races a miss fill, a stale value can land, bounded by the 300-second TTL. The team can add a version guard by keeping a version key next to the payload and filling through a Lua script that rejects a fill whose recorded version is no longer current.

**Read-through against Caffeine.** The service constructs `Caffeine.newBuilder().maximumSize(10_000).expireAfterWrite(Duration.ofMinutes(5)).build(userId -> profileRepository.load(userId))`. The handler calls `cache.get(42)`. On miss, Caffeine invokes the loader exactly once per key across concurrent threads; waiting threads receive the same loaded value. The loader is the same `profileRepository.load` the cache-aside version would call. Single-flight ceremony is replaced by the library contract. Write-side invalidation uses `cache.invalidate(42)` after the store commit; because its behavior is undefined while the entry is loading, the five-minute `expireAfterWrite` remains the bound on staleness.

The fill logic is identical in both cases. Ownership, coalescing behavior, and error-handling defaults differ.

## Best Practices

- **MUST** define how concurrent misses for the same key are handled: coalesced to one store read, or allowed to load more than once with the extra load documented.
- **MUST NOT** let a cache-aside fill overwrite the effect of a concurrent write without a guard (a lease, or a version check that is atomic with the write). Where no guard exists, document the TTL as the staleness bound.
- **MUST** document what a read-through loader does on failure: propagate, retry, or return a fallback.
- **MUST** fall back to the store of record when the cache is unavailable, without crashing the call path.

### Common Mistakes

1. **Caching loader exceptions as "no-result" by accident.** A read-through library that caches loader exceptions (Caffeine does not) turns a transient store outage into a persistent wrong answer. Read the library's loader-exception semantics before relying on it. If the library caches exceptions, wrap the loader to translate transient failures into retries and only cache real absences. The full treatment of negative results lives in [BEE-9009](negative-caching.md).

2. **No coalescing on cold-cache restart with cache-aside.** After a deploy that flushes the cache, the first wave of requests issues N store reads per hot key. Every cache-aside miss path has to wrap the store read in a singleflight helper or a per-key mutex, not just the paths the author remembered.

3. **Read-through plus manual invalidation fighting each other.** A team adds Caffeine read-through for hot reads and keeps a separate `cache.invalidate(key)` path for writes. If the write path does not use the same cache reference as the read path, invalidations target one cache and reads serve from another. Wire the cache through DI or a factory and test the invalidate-then-read path.

4. **Assuming read-through makes the cache authoritative for writes.** Read-through handles only the read path. Writes still need an explicit write pattern from [BEE-9007](write-through-write-behind-write-around.md). A service that adds Caffeine read-through and leaves writes going directly to the store without invalidation serves stale data until TTL expiry.

5. **Holding a per-key mutex across the full store read in cache-aside.** If each waiter repeats the store read after it gets the lock, concurrent readers for that key run one after another and the lock becomes the bottleneck. A mutex works only when waiters check the cache again after acquiring it. Use a singleflight pattern (one in-flight load, other callers wait on the result future) instead of a mutex that queues N readers behind one slow query.

## Related Topics

- [BEE-9001](caching-fundamentals-and-cache-hierarchy.md) -- Caching Fundamentals and Cache Hierarchy: cache-aside and read-through are introduced in the patterns overview; this article treats both in depth.
- [BEE-9002](cache-invalidation-strategies.md) -- Cache Invalidation Strategies: the stale-read race covered here is the read-path counterpart to BEE-9002's general invalidation treatment.
- [BEE-9005](cache-stampede-and-thundering-herd.md) -- Cache Stampede and Thundering Herd: the concurrent-miss load storm covered here is the read-pattern view of a stampede; full mitigation patterns live there.
- [BEE-9007](write-through-write-behind-write-around.md) -- Write-Through, Write-Behind, and Write-Around Caching: the write-path counterpart to the read-path choices covered here.
- [BEE-9009](negative-caching.md) -- Negative Caching: loader-exception caching and when absence is itself cacheable; resolves the forward reference in Common Mistake #1.
- [BEE-9011](cache-key-design.md) -- Cache Key Design: both patterns operate on the keys designed there; version guards compose with the version-epoch pattern from BEE-9011.

## References

- [Caffeine wiki -- Population](https://github.com/ben-manes/caffeine/wiki/Population) -- `LoadingCache` is "a Cache built with an attached CacheLoader"; `AsyncCacheLoader` for loaders returning `CompletableFuture`.
- [Caffeine Javadoc -- LoadingCache.get(K key)](https://javadoc.io/doc/com.github.ben-manes.caffeine/caffeine/latest/com.github.benmanes.caffeine/com/github/benmanes/caffeine/cache/LoadingCache.html) -- per-key atomic loader invocation, and undefined `invalidate` behavior during a load: "If another call to get is currently loading the value for the key, this thread simply waits for that thread to finish"; "the function is applied at most once per key."
- [Ehcache 3.10 -- Caching patterns](https://www.ehcache.org/documentation/3.10/caching-patterns.html) -- distinguishes cache-aside ("application code uses the cache directly") from cache-as-SoR ("using the cache as though it were the primary system-of-record" where "the pattern delegates SoR reading and writing activities to the cache").
- [AWS -- ElastiCache Caching strategies](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Strategies.html) -- documents cache-aside as "lazy loading," defines it as "a caching strategy that loads data into the cache only when necessary," and lists the three-trip miss cost and stale-data risk.
- [Azure Architecture Center -- Cache-Aside Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside) -- documents the write-order hazard: "if you remove the cached item first... the cache miss causes the application to retrieve the outdated item from the data store and add it back to the cache."
- [Scaling Memcache at Facebook -- NSDI 2013 (USENIX)](https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf) -- §3.2.1 introduces the lease mechanism: a memcached instance issues a token on miss, revokes the token on concurrent delete, and rejects stale sets whose token no longer matches.
- [Handling Stale Sets and Thundering Herds of Cache -- DEV Community (practitioner writeup of NSDI '13 §3.2)](https://dev.to/lazypro/handling-stale-sets-and-thundering-herds-of-cache-170c) -- practitioner-language description of the stale-set race and the lease mitigation: "A memcached instance gives a lease to a client to set data back into the cache... verification can fail if memcached has invalidated the lease token due to receiving a delete request for that item."
- [Memcached -- Protocol documentation](https://github.com/memcached/memcached/blob/master/doc/protocol.txt) -- `cas` is "a check and set operation which means 'store this data but only if no one else has updated since I last fetched it'"; `<cas unique>` is "a unique 64-bit value of an existing entry"; the meta commands `mg` (`N`, `c`, `W` flags) and `ms` (`C` flag) support guarded miss fills.
- [AWS Builders' Library -- Caching challenges and strategies](https://aws.amazon.com/builders-library/caching-challenges-and-strategies/) -- general guidance on request coalescing for concurrent misses: "ensure that only one pending request is out for uncached resources."
