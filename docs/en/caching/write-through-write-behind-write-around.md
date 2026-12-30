---
id: 9007
title: Write-Through, Write-Behind, and Write-Around Caching
state: draft
slug: write-through-write-behind-write-around
---

# [BEE-9007] Write-Through, Write-Behind, and Write-Around Caching

:::info
The three write paths pick different trade-offs between read-after-write consistency, write latency, and durability. Choose the path that matches the workload before designing the rest of the cache.
:::

## Context

Every mutating request has to decide what the cache does about it. Three paths dominate the literature and the production deployments that cite it:

- **Write-through** writes to cache and store synchronously; later reads can be served the new value from the cache.
- **Write-behind** (write-back) writes to cache synchronously and flushes to the store asynchronously; the caller gets its acknowledgement before the store commits.
- **Write-around** writes to the store only and leaves the cache alone, optionally invalidating stale entries.

The choice looks local but shapes the whole system. [BEE-9001](caching-fundamentals-and-cache-hierarchy.md) introduces these patterns at a glance; [BEE-9002](cache-invalidation-strategies.md) treats write-through as one invalidation strategy among several. This article takes all three paths as first-class topics: their mechanics, their failure modes, and the workload signals that point at one over the others. Keys are assumed to be designed already; see [BEE-9011](cache-key-design.md).

A single deployment often uses more than one path across tables or routes: write-through for sessions, write-behind for click counters, write-around for bulk imports. Choose per workload, document the choice, and keep the cache-store write order explicit everywhere the pattern appears.

## Write-through caching

Write-through commits to the cache and to the store on every mutation before the caller sees an acknowledgement. The AWS ElastiCache strategies guide defines the pattern as one that "adds data or updates data in the cache whenever data is written to the database." The Ehcache project describes the same shape from the cache's side: "when the cache is asked to store a value for a key, the cache invokes the writer to store the value in the SoR, as well as updating the cache."

The mechanics are a two-step commit that the application, a cache library, or an inline proxy performs on every write:

```
function write(key, value):
  store.update(key, value)     # source of truth first
  cache.set(key, value, ttl)   # then cache
  return ack
```

Reads after the write can be served from the cache without going to the store. The AWS ElastiCache strategies guide lists the advantage as "Data in the cache is never stale." That holds only while writes to a key do not overlap and both steps succeed; the next two paragraphs cover the exceptions.

**Concurrent writers.** The store write and the cache write are two separate steps, so two writers to the same key can interleave. Writer A commits to the store, writer B commits after it, B updates the cache, and then A updates the cache. The store holds B's value and the cache holds A's until the TTL expires or another write lands. Serializing writes per key, or attaching a version to the value and rejecting a cache write that carries an older version, closes the gap. Deleting the key instead of updating it avoids this particular race, which turns the write path into write-around.

**Failure modes.** The cache write can fail after the store commits. The application has two choices: roll the store write back (expensive, requires store-side transactional support) or log the divergence and let a short TTL cap the staleness window. The second path is simpler and makes TTL the backstop. The AWS guide calls out a complementary gap: "If you spin up a new node, whether due to a node failure or scaling out, there is missing data." Write-through populates the cache on write but does not populate on replacement, so new cache nodes stay cold for keys that are no longer being written.

**Write amplification.** Every write pays two round-trips. Under a write-heavy workload the cache becomes a second bottleneck alongside the store. The AWS guide observes that "most data is never read, which is a waste of resources" when write-through is applied indiscriminately.

**When to use.** Read-after-write consistency is the primary signal: session creation, configuration updates, feature-flag edits, anywhere a read issued milliseconds after a write must see the new value. Where writers can overlap, add the per-key ordering described above. Write volume has to be manageable (each mutation pays for two writes) and the data written has to be re-read often enough that the cache fill pays for itself.

## Write-behind (write-back) caching

Write-behind commits to the cache synchronously and flushes to the store asynchronously through a queue or a background worker. Ehcache describes the trade directly: "write-behind queues the data for writing at a later time. This allows the user's thread to move along more quickly, at the cost of introducing some lag in time before the SoR is updated." The Prisma Data Guide adds that if the cache fails before the delayed write reaches the database, data can be lost.

The mechanics put a queue between the cache and the store:

```
function write(key, value):
  cache.set(key, value)                 # new value visible to readers
  queue.enqueue(WriteJob(key, value))   # must be durable before the ack
  return ack

function flushWorker():
  while true:
    job = queue.dequeueBatch()
    store.updateBatch(job)              # coalesced writes to the store
```

Write latency drops to a cache write plus an enqueue; the caller does not wait on the store. Batches can coalesce repeated writes to the same key (the counter pattern), turning N cache writes into one store write.

**Durability failure modes.** The cache is not a store of record. Between the ack and the flush, the acknowledged write lives only in the cache and the flush queue. If neither is durable and the cache process dies before the flush, the write is gone. Redis's persistence documentation spells out the envelope: the suggested default `appendfsync everysec` policy means "you may lose 1 second of data if there is a disaster"; `appendfsync always` is "very very slow, very safe"; `appendfsync no` leaves durability to the operating system, which "Linux will flush [...] every 30 seconds" by default. A write-behind deployment that uses Redis as the cache is effectively inheriting whichever envelope the `appendfsync` setting picks, on top of the flush-queue lag to the actual store.

**Batch-flush thundering herd.** After a cache or worker outage, the flush queue accumulates. The AWS Builders' Library guide on queue backlogs describes queue-based systems as having two modes of operation: "if a failure or unexpected load pattern causes the arrival rate to exceed the processing rate, it quickly flips into a more sinister operating mode," in which latency keeps growing and the backlog takes a long time to clear. When the worker comes back, it tries to drain the backlog at full speed against the store, which was sized for steady-state load rather than catch-up bursts. If the store slows under that burst, the queue can grow faster than it drains. Cap the worker's drain rate at what the store can absorb.

**Write-behind durability backstop.** Production write-behind deployments pair the cache with a durable queue (Kafka, SQS, a WAL-backed message bus) so the write survives a cache crash. Cache durability alone (AOF with `always`) gives single-node safety but pays most of the latency cost that write-behind was supposed to avoid.

**When to use.** High write volume where each write is small and coalescable (click counters, view counts, last-seen timestamps, leaderboard increments), and where the application tolerates a bounded staleness window on the store of record. Write-behind without an explicit durability plan should not ship.

## Write-around caching

Write-around writes to the store and leaves the cache untouched, usually with an invalidation of the affected key to keep later reads from serving stale data. The Prisma Data Guide defines it as "data is always written to the database and the data that is read goes to the cache," and describes the best fit as data that is written once, not updated, and read rarely or not at all.

The mechanics are the cheapest of the three:

```
function write(key, value):
  store.update(key, value)
  cache.delete(key)            # optional; invalidate stale copy
  return ack
```

Reads on a populated key hit the cache. Reads on a written-around key miss, fall through to the store, and populate the cache for later reads under whatever read-path strategy the system uses ([BEE-9008](cache-aside-and-read-through-patterns.md) covers cache-aside and read-through; this article assumes the read path is already chosen).

**Read-miss storm after bulk writes.** A batch write of N keys invalidates N cache entries in one shot. If those keys are popular, the next request wave hits the store as N concurrent misses. The larger the batch, the larger the resulting herd. Bulk imports, nightly ETL, and schema migrations all look like this. Mitigations overlap with the stampede patterns covered in [BEE-9005](cache-stampede-and-thundering-herd.md): staggered invalidation, request coalescing on miss, or a warm-up pass that repopulates the cache before the invalidation lands.

**Cold-cache penalty for recent data.** Data written under write-around is not in the cache until someone reads it. If the workload is "write then read within seconds" (session creation, order placement, notification dispatch), write-around gives the worst cold-read latency of the three patterns. Write-through is the natural choice for that shape.

**When to use.** Workloads where writes are bulk, sparse, or unlikely to be re-read soon. Log ingestion, analytics event batching, historical data loads, admin-side bulk updates. Write-around keeps the cache's hot set focused on read-heavy keys instead of filling it with cold bulk-write payloads.

## Comparison and selection

The three paths differ on four axes that map to workload signals.

| Axis | Write-through | Write-behind | Write-around |
|---|---|---|---|
| Read-after-write consistency | Strong if writes to a key are serialized; otherwise the cache can keep an older value | Eventual at the store (lag ≤ flush lag) | Strong at store, cold at cache |
| Write latency | Cache + store RTT | Cache + enqueue RTT | Store RTT only |
| Durability risk | Low (store is authoritative) | Cache-crash window before flush | Low (store is authoritative) |
| Operational complexity | Low | High (queue, workers, backlog SLOs) | Low to moderate |
| Cache churn on writes | High (fills on every write) | High | Low (writes skip cache) |

**Workload signals.**

- **Read-after-write critical, moderate write rate, data gets re-read soon**: write-through. Sessions, feature flags, config, user-profile edits.
- **High write rate, coalescable writes, bounded-staleness acceptable on the store**: write-behind with a durable queue. Counters, click tracking, view counts, telemetry aggregates.
- **Bulk or infrequent writes, reads rare or delayed**: write-around. Log ingestion, ETL, bulk imports, archive updates.
- **Mixed**: pick per table or per route. Documenting the choice per data class beats a global default.

Weigh the failure-mode column against the latency column. Write-through trades write latency for durability and consistency; write-behind trades a cache-crash durability window for caller-visible latency; write-around trades cold-read latency on recently-written keys for a lean cache. Each is wrong for at least one workload in any real system.

## Visual

```mermaid
flowchart LR
    subgraph WT[Write-through]
      WT_req[Client write] --> WT_store[Store]
      WT_store --> WT_cache[Cache]
      WT_cache --> WT_ack[Ack]
    end

    subgraph WB[Write-behind]
      WB_req[Client write] --> WB_cache[Cache]
      WB_cache --> WB_ack[Ack]
      WB_cache --> WB_queue[Flush queue]
      WB_queue -.async.-> WB_store[Store]
    end

    subgraph WA[Write-around]
      WA_req[Client write] --> WA_store[Store]
      WA_store --> WA_ack[Ack]
      WA_req -.invalidate.-> WA_cache[Cache]
    end
```

## Example

An e-commerce cart is written under each of the three patterns. The cache is Redis and the store is Postgres.

**Write-through.** The checkout service adds a line item to the cart. It runs `UPDATE cart SET items = ... WHERE cart_id = 42` against Postgres, then `SET cart:42 "..."  EX 3600` against Redis, then returns 200 to the client. The client's next GET `/cart/42` hits Redis and sees the new line item without touching Postgres. If the Redis `SET` fails after the Postgres commit, the service logs a cache-divergence event and lets the 3600-second TTL cap the staleness window.

**Write-behind.** The analytics service counts views for product 987. In one `MULTI`/`EXEC` transaction it runs `INCR product:987:views` for readers and `XADD views * product 987 delta 1` to record the change on a Redis stream, then returns 200. A background flush worker reads the stream every second through a consumer group (`XREADGROUP`), sums the deltas per product, issues one `UPDATE analytics SET views = views + N WHERE product_id = 987` against Postgres, and calls `XACK` after the commit. The stream is the flush queue, so its durability is Redis's durability: with AOF `everysec`, a crash can lose about one second of acknowledged views, which the service accepts for counter data. A worker that crashes between the commit and `XACK` replays its batch and counts it twice; the service either accepts that or stores the last applied stream ID in the same Postgres transaction and skips replays.

**Write-around.** The catalog service runs a nightly import of 50,000 product rows. It writes each row directly to Postgres and issues `DEL product:<id>` against Redis so any still-cached stale copies are invalidated. Cache population happens on the first read of each product the next morning, paced by user traffic rather than by the import batch.

## Best Practices

- **MUST** choose the write path from explicit durability and latency requirements, not from a library default.
- **MUST** define what write-through does when the store commits but the cache write fails, and how concurrent writes to the same key are ordered.
- **MUST** pair write-behind with a durable queue, or with a cache whose persistence matches the data-loss budget. A crash before the flush MUST NOT silently drop more acknowledged writes than that budget allows.
- **SHOULD** invalidate the key when writing around the cache, so later reads do not get the stale copy.
- **MUST** keep the store of record usable when the cache is unavailable: reads fall back to it, and write-behind either writes to it directly or rejects the write.

### Common Mistakes

1. **Shipping write-behind without a durability backstop.** A pure in-memory Redis plus a worker queue in the same process gives you the write-latency of write-behind and no durability from either side. If the cache crashes between the ack and the flush, the write is gone. Pair write-behind with a durable queue (Kafka, SQS, a WAL-backed bus) or with cache persistence that matches your data-loss SLO, and measure the flush lag as a first-class SLO.

2. **Assuming write-through makes the cache durable.** The cache is still a cache. Evictions, restarts, and memory pressure can remove entries that were just populated via write-through. The AWS guide notes that "if you spin up a new node [...] there is missing data": new cache nodes never saw the original write. Always keep the store as the source of truth and size the cache for the hot set.

3. **Using write-around for data that gets re-read immediately.** Session creation followed by the first page load, order placement followed by the order-confirmation render, and similar "write then read within seconds" shapes all pay the full cold-read penalty under write-around. Write-through is the right pattern for write-then-read-soon workloads.

4. **Forgetting to invalidate on write-around.** If the write path writes to the store and leaves the cache alone, any stale entry in the cache will keep being served until its TTL expires. Explicit `DEL` on write is what makes write-around safe; a short TTL only caps the staleness window.

5. **Not sizing for write-behind backlog recovery.** The steady-state flush rate has to exceed the steady-state arrival rate with headroom, and the store has to be able to absorb a catch-up burst after an outage without falling into the backlog mode the AWS Builders' Library guide warns about. Test the recovery path; do not assume the queue drains cleanly.

## Related Topics

- [BEE-9001](caching-fundamentals-and-cache-hierarchy.md) -- Caching Fundamentals and Cache Hierarchy: introduces the three write paths as part of the broader patterns overview; this article treats each in depth.
- [BEE-9002](cache-invalidation-strategies.md) -- Cache Invalidation Strategies: write-through is one invalidation strategy among several; this article covers write-through's mechanics and failure modes in full, with write-behind and write-around as companions.
- [BEE-9005](cache-stampede-and-thundering-herd.md) -- Cache Stampede and Thundering Herd: the read-miss storm that write-around triggers after bulk writes is a stampede; mitigations live there.
- [BEE-9008](cache-aside-and-read-through-patterns.md) -- Cache-Aside and Read-Through Patterns: the read-path counterpart to the write-path choices covered here.
- [BEE-9011](cache-key-design.md) -- Cache Key Design: the key composition covered in BEE-9011 is what each write path operates on.

## References

- [AWS -- ElastiCache Caching strategies](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Strategies.html) -- defines write-through ("adds data or updates data in the cache whenever data is written to the database") and lazy loading; covers pros, cons, and TTL combination.
- [AWS Builders' Library -- Avoiding insurmountable queue backlogs](https://aws.amazon.com/builders-library/avoiding-insurmountable-queue-backlogs/) -- the two operating modes of queue-based systems and how long a backlog takes to clear.
- [Azure Architecture Center -- Cache-Aside Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside) -- contrasts cache-aside with read-through and write-through/write-behind as commercial-cache features, and covers the write-order race where cache invalidation before the store commit can re-cache stale data.
- [Ehcache 3.10 -- Caching patterns](https://www.ehcache.org/documentation/3.10/caching-patterns.html) -- canonical definitions: write-through "invokes the writer to store the value in the SoR, as well as updating the cache"; write-behind "queues the data for writing at a later time [...] at the cost of introducing some lag."
- [Redis -- Persistence documentation](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/) -- AOF `appendfsync` options (`always`, `everysec`, `no`); `everysec` means "you may lose 1 second of data if there is a disaster"; `no` relies on the kernel, which "Linux will flush data every 30 seconds."
- [Prisma Data Guide -- Introduction to database caching](https://www.prisma.io/dataguide/managing-databases/introduction-database-caching) -- three-way definition of write-through, write-back/write-behind ("writes after a delay"), including the data-loss risk when the cache fails first, and write-around ("data is always written to the database and the data that is read goes to the cache").
- [Scaling Memcache at Facebook -- NSDI 2013 (USENIX)](https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf) -- §3 covers Facebook's demand-filled look-aside architecture and lease-based stale-set prevention, and §2 explains the choice to delete cached data on write because deletes are idempotent.
- [Engineering at Meta -- Cache Made Consistent (2022)](https://engineering.fb.com/2022/06/08/core-infra/cache-made-consistent/) -- describes how mishandled invalidations leave inconsistent values in a cache and how Meta measures and fixes them.
