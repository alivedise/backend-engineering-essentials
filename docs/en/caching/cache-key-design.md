---
id: 9011
title: Cache Key Design
state: draft
slug: cache-key-design
---

# [BEE-9011] Cache Key Design

:::info
A cache key is the contract between a cache layer and its users. Get the key right and hit rate climbs, invalidation becomes tractable, and multi-tenant isolation holds. Get it wrong and every request becomes a miss, or one tenant reads another tenant's data.
:::

## Context

A cache key is a function from request attributes to a string that addresses a cache slot. The function determines three load-bearing properties of the cache:

- **Hit rate.** Two equivalent requests must map to the same key. If they do not, the cache fragments and every request looks like the first.
- **Invalidation tractability.** The set of keys affected by a write must be computable. If the key composition is opaque, invalidation degenerates into a global purge.
- **Isolation.** In a shared cache, two distinct principals must not collide on the same key. Collisions on the read path become information disclosure.

Practitioners tend to accept whatever cache key their HTTP library, CDN, or Redis client hands them until one of three events forces the question: a `Vary: User-Agent` deploy shreds the CDN hit rate; a shared multi-tenant cache starts returning tenant A's data to tenant B; or a response-shape migration breaks clients because old entries still sit in the cache with no way to invalidate them atomically.

This article covers cache key composition and the operator decisions that shape it. Invalidation mechanics live in [BEE-9002](cache-invalidation-strategies.md); Cache-Control and conditional revalidation live in [BEE-9006](http-caching-and-conditional-requests.md). Both articles assume the keying picture developed here.

## What goes into a cache key

Cache key composition has three layers.

**Primary components** are the method and target URI. RFC 9111 §2 defines the cache key as "the information a cache uses to choose a response... composed from, at a minimum, the request method and target URI used to retrieve the stored response." For HTTP caches in practice, this expands to scheme, host, path, and query string. Cloudflare's default cache key includes scheme, host, URI with query string, and a small set of forwarded headers (`Origin`, `X-Forwarded-Host`, `X-Forwarded-Scheme`). Fastly's default hash includes `req.url` and `req.http.host`.

**Secondary components** come from the response side via the `Vary` header. The origin declares which request headers participate in the cache key for this specific representation. A response with `Vary: Accept-Encoding` creates one cache slot per distinct value of the client's `Accept-Encoding` header. The Vary dance is covered in detail below.

**Operator-chosen components** are fields the cache operator explicitly adds. At the CDN layer, AWS CloudFront cache policies "specify the HTTP headers, cookies, and query strings that CloudFront includes in the cache key." Cloudflare Cache Rules expose the same three axes plus host and device-type classification. Fastly's VCL builds the key by appending to `req.hash` in the `vcl_hash` subroutine (open-source Varnish uses `hash_data()` for the same step). The default composition can be replaced or extended:

```vcl
sub vcl_hash {
  set req.hash += req.url;
  set req.hash += req.http.host;
  set req.hash += req.http.X-Verified-Tenant;  # operator-added; set by the edge after auth
  set req.hash += req.vcl.generation;          # keeps purge-all working
  return(hash);
}
```

The tenant component must come from an identity the edge has verified, and any client-supplied copy of that header must be removed first; see the tenant section below. Fastly also documents that a custom hash needs `req.vcl.generation` for purge-all to work.

At the application layer, the same three axes show up under different names: Redis keys are whatever string the caller passes to `SET`; in-process caches take tuples or composed strings. The principles below apply regardless of layer.

## URL and request canonicalization

Two requests can differ byte-for-byte and still be semantically identical. A good cache canonicalizes them to the same key before hashing.

**Scheme and host lowercasing.** RFC 3986 notes that "schemes are case-insensitive, the canonical form is lowercase." The same applies to host: `HTTP://Example.COM/Path` and `http://example.com/Path` are the same resource. Path is case-sensitive on most servers, so leave it alone.

**Query-parameter ordering.** The URLs `?b=2&a=1` and `?a=1&b=2` address the same resource, but they hash to different keys if the cache treats the query string as opaque. Cloudflare offers Query String Sort as an option. CloudFront treats a different parameter order as a different request, and its documentation recommends always listing parameters in the same order. Sort alphabetically before hashing, provided the origin does not give meaning to parameter order.

**Tracking-parameter stripping.** Parameters like `utm_source`, `utm_medium`, `fbclid`, and `gclid` do not change the response the origin returns. Leaving them in the cache key gives every inbound campaign click a unique cache slot. Strip the known tracking prefixes before hashing.

**Path-segment normalization.** RFC 3986 §6 directs implementers to remove `.` and `..` path segments via the §5.2.4 algorithm. `/a/./b` resolves to `/a/b`; `/a/../b` resolves to `/b`. Without normalization, `/api/./users` and `/api/users` fragment. Also normalize trailing slashes, consistent with the origin's routing: if the origin treats `/users` and `/users/` identically, the cache must too.

Do the canonicalization once, at the cache boundary, before hashing. Canonicalizing at multiple layers wastes compute and creates subtle skew when layers disagree.

## The Vary header and secondary keys

RFC 9111 §4.1 specifies that "caches differentiate these responses by incorporating some of the original request's header fields into the cache key as well, using information in the Vary response header field." The origin controls Vary; the cache obeys it.

When reusing a cached response, the cache "MUST NOT use that stored response without revalidation unless all the presented request header fields nominated by that Vary field value match those fields in the original request." In practice this means one cache slot per distinct value of each nominated header.

The Vary field's cardinality determines how the cache fragments.

**`Vary: Accept-Encoding`** is the canonical correct use. Clients advertise gzip, br, identity, and a few combinations. The raw header is noisier than the set of encodings: the Fastly post cited below found 44 distinct values in a sample of 100,000 requests. Normalize it to the few encodings the origin can produce, and the cache holds one compressed variant per encoding and serves each client the encoding it can decode.

**`Vary: User-Agent`** is the canonical anti-pattern. In the same sample of 100,000 requests, Fastly's engineering blog found just under 8,000 different User-Agent strings. The cache slices into thousands of near-identical shards, hit rate collapses, and origin load climbs. The post says of `Vary` in general that it is "frequently used incorrectly, which can lead to abysmal hit ratios."

**`Vary: Cookie`** is worse. Fastly describes it as "probably one of the most unique request headers, and is therefore very bad." Any cookie change (session rotation, tracking pixel, consent banner toggle) produces a fresh cache slot. For shared caches, `Vary: Cookie` effectively disables caching.

Rough cardinality estimates for planning. The User-Agent row is in line with the Fastly sample; the others are illustrative, so measure your own traffic:

| Vary target | Typical distinct values | Fragmentation impact |
|---|---|---|
| `Accept-Encoding` | 3-5 after normalization | Acceptable |
| `Accept-Language` | 10-30 | Acceptable with normalization |
| `User-Agent` | 1,000-10,000+ | Severe |
| `Cookie` | Unbounded per user | Cache disabled |

If personalization or device-type differentiation is required, normalize the header at the edge before Vary sees it: map User-Agent to a low-cardinality `X-Device-Class` header with values like `mobile`, `tablet`, `desktop`, then `Vary: X-Device-Class`.

## Tenant scoping and isolation

Multi-tenant systems with a shared cache face a specific correctness hazard: if the key does not scope by tenant, tenant A's write can populate a slot that tenant B's read then returns. The cache becomes a cross-tenant information-disclosure channel.

The mitigation is to prepend a tenant identifier to every key:

```
tenant:42:product-list:v3
tenant:99:product-list:v3
```

The tenant identifier MUST come from a verified source: the validated session or token, or a hostname the platform maps to a tenant. A header such as `X-Tenant-Id` sent by the client is attacker-controlled. If it feeds the key directly, a caller can change one value and read another tenant's cached responses. When the edge passes the tenant in a header, it must strip any client-supplied copy and set the value itself after authentication.

The prefix can be applied at the application layer (before calling `SET` or `GET`) or at the edge layer (via a component the edge derives after authentication). Either works as long as it is enforced uniformly. A mixed regime, where some code paths scope and others do not, creates the exact hazard the scoping prefix was meant to prevent.

When tenant-aware keying is cheaper than physical separation: when tenants share workloads, when the cache's hot set is tenant-distributed, and when tenant counts run into the thousands or millions. When physical separation wins: when tenants have drastically different access patterns that would thrash a shared LRU, when a single large tenant would starve smaller ones, or when regulatory boundaries require it.

Shared resources across tenants (a public catalog, a system prompt, a globally cached asset) are the harder case. Two options: maintain a parallel global namespace with explicit allowlisting of paths that are safe to share, or double-cache (tenant-scoped hot slot + global cold slot) and accept the memory cost. Picking one and documenting the boundary is better than leaving the decision implicit per call site.

## Versioned keys for zero-downtime change

Response shapes change. A new field gets added, an enum gets renamed, a date representation flips from epoch seconds to ISO-8601. Cached entries produced before the change no longer match clients' expectations after the deploy.

The "key epoch" pattern embeds a version prefix in the key:

```
v3:tenant:42:product-list
v4:tenant:42:product-list   # after schema bump
```

Bumping the prefix atomically invalidates the entire namespace. Writes after the bump populate `v4`; old `v3` entries become unreachable and age out via their TTL. There is no bulk purge operation to coordinate, no distributed scan of cache nodes, no race between the deploy and the purge call.

Two parameters shape the pattern.

**Version granularity.** A single global prefix invalidates everything on every schema change (simple, blunt). A per-resource-type prefix (`product:v4`, `user:v7`) invalidates only the affected namespace (more surgical, requires maintaining the mapping). For most systems, per-resource-type strikes the right balance.

**Transition window.** During the first minutes after a version bump, the cache holds both `v3` and `v4` entries. The hot set temporarily doubles. Cache sizing must tolerate the transient doubling, or the deploy forces eviction of unrelated hot data.

The pattern composes with tenant scoping by convention: `<version>:tenant:<id>:...`. Put the version first so that a global schema change can be expressed as a single prefix swap; put the tenant second so that tenant-level operations (adding, removing, flushing a tenant) remain local. Reversing this order works but makes global schema changes more expensive to implement.

## Hash collisions and key length

Some caches hash keys internally. Varnish's `vcl_hash` composes a hash from one or more `hash_data()` entries; sharded client-side caches hash to route to a shard. Others store the key verbatim as the slot identifier. Each mode has its own sizing and safety constraints.

**Hash width.** A 64-bit hash reaches a 50% chance of at least one collision at about 5 billion distinct keys (birthday bound). At 300 million keys the chance is about 0.24%. If that is too high for data where a collision would cross a tenant boundary, use 128-bit or store the full key with the value and compare it on read. Beyond that, step up to 128-bit. For caches that must be cryptographically collision-resistant (for example, when the key doubles as a capability token), use SHA-256 or better; non-cryptographic hashes like xxHash are fast but not collision-resistant against an adversary.

**Key length at the cache backend.** Memcached's protocol documentation states that "the length limit of a key is set at 250 characters" and that "the key must not include control characters or whitespace." Redis allows keys up to 512 MB. A Memcached deployment hitting the 250-byte limit must hash application keys before storing; a Redis deployment has orders of magnitude more headroom but pays memory per byte stored.

**Memory cost.** Every key occupies memory alongside its value. For a cache holding 100 million small entries, the difference between 32-byte and 128-byte keys is roughly 10 GB of additional RAM. Short, structured keys (`v3:t:42:p:987`) beat long JSON-encoded keys at scale.

**Security.** Cache keys appear in logs, metrics, traces, and error messages. They MUST NOT contain secrets: no session tokens, no bearer tokens, no authentication headers. If user identity must participate in the key, use a hashed identifier or an opaque internal ID.

## Visual

```mermaid
flowchart LR
    Req[Raw HTTP request]
    Canon["Canonicalize:<br/>lowercase host, sort query,<br/>strip tracking params,<br/>resolve path dots"]
    Tenant["Prefix tenant id:<br/>tenant:t_id:..."]
    Ver["Prefix version epoch:<br/>v3:tenant:t_id:..."]
    Vary["Append Vary-selected<br/>request headers"]
    Hash["Hash or truncate<br/>to backend limit"]
    Slot[(Cache slot)]

    Req --> Canon --> Tenant --> Ver --> Vary --> Hash --> Slot
```

## Example

A multi-tenant SaaS catalog API caches `GET /api/projects` behind a CDN and Redis. The edge validates the bearer token, which belongs to tenant 42. A typical incoming request arrives with noise:

```
GET /api/projects?utm_source=newsletter&limit=20&sort=name&offset=0
Host: EXAMPLE.COM
Accept-Encoding: gzip, br
Authorization: Bearer <token>
```

The edge canonicalizes the URL: lowercase the host, strip the `utm_*` parameter, sort the remaining query parameters alphabetically:

```
https://example.com/api/projects?limit=20&offset=0&sort=name
```

It then prepends the schema-version prefix and the tenant taken from the verified token, and appends the negotiated encoding as the Vary component:

```
v3:tenant:42:https://example.com/api/projects?limit=20&offset=0&sort=name|ae=gzip
```

Hashed, this becomes a ~40-byte Redis key: `v3:42:ps:ab7f2e...`. The Redis GET either returns the cached payload or misses, populating the slot from the origin. When the next deploy introduces a schema change, bumping the global prefix from `v3` to `v4` invalidates every project entry atomically without touching Redis directly.

## Best Practices

- **MUST** make the key identify one semantically distinct value, and **SHOULD** keep it minimal, because each extra component multiplies cardinality.
- **MUST** canonicalize before hashing, so that requests differing only in query-parameter order, host case, or encoding produce the same key.
- **MUST** take any tenant or user component from verified credentials, never from an unverified client header.
- **SHOULD** embed scoping prefixes (schema version, tenant) for isolation and safe evolution.
- **MUST NOT** put secrets in keys, because keys are routinely logged and traced.

### Common Mistakes

1. **Defaulting to `Vary: User-Agent` for mobile-vs-desktop personalization.** The User-Agent string's cardinality runs into the thousands; the cache slices into thousands of near-identical shards and hit rate collapses. Normalize to a low-cardinality `X-Device-Class` header at the edge and Vary on that instead.

2. **Forgetting tenant scoping in a shared cache.** Without a tenant prefix, tenant A's write can populate a slot that tenant B's read then returns. The defect hides in tests that cover one tenant at a time, then breaks the first time two tenants hit the same path in production. Scope uniformly with a tenant identity taken from verified credentials, or use physically separate cache instances.

3. **Caching without canonicalizing query-parameter order.** Every permutation of `?a=1&b=2`, `?b=2&a=1`, `?a=1&b=2&utm_source=x` hashes to a distinct slot. The cache fragments invisibly; the miss rate is the only symptom. Sort and strip before hashing.

4. **Including session tokens or auth headers in the cache key.** Cache keys appear in logs, traces, and error reports. Putting a bearer token in the key exports it to every observability surface in the stack. Hash the identity or use an opaque internal ID.

5. **Using 32-bit hashes for caches with hundreds of millions of keys.** The birthday bound puts a 50% chance of a collision at only about 77,000 keys for a 32-bit hash. One collision serves the wrong value to a user; you will not notice until the support ticket arrives. Use at least 64-bit hashes, 128-bit for large caches, SHA-256 when the key must be collision-resistant against adversaries.

## Related Topics

- [BEE-9001](caching-fundamentals-and-cache-hierarchy.md) -- Caching Fundamentals and Cache Hierarchy: keys exist at every layer of the hierarchy, and each layer's constraints shape what a reasonable key looks like.
- [BEE-9002](cache-invalidation-strategies.md) -- Cache Invalidation Strategies: keys are the addressing scheme invalidation operates on; the version-epoch pattern covered here is one invalidation strategy among several.
- [BEE-9006](http-caching-and-conditional-requests.md) -- HTTP Caching and Conditional Requests: Cache-Control and conditional revalidation work on top of the cache key composition covered here, with Vary as the explicit bridge.
- [BEE-9007](write-through-write-behind-write-around.md) -- Write-Through, Write-Behind, and Write-Around Caching: each write path operates on the keys designed here.
- [BEE-9008](cache-aside-and-read-through-patterns.md) -- Cache-Aside and Read-Through Patterns: both read patterns operate on the keys designed here; the version-epoch pattern composes with the version-guard mitigation against the stale-read race.
- [BEE-9013](purge-strategies-and-surrogate-keys.md) -- Purge Strategies and Surrogate Keys: surrogate keys are a side-index addressing scheme parallel to the primary cache key covered here, purpose-built for batch invalidation.

## References

- [RFC 9111 -- HTTP Caching, §2 Overview of Cache Operation](https://www.rfc-editor.org/rfc/rfc9111.html#name-overview-of-cache-operation) -- defines the cache key as "the information a cache uses to choose a response... composed from, at a minimum, the request method and target URI."
- [RFC 9111 -- HTTP Caching, §4.1 Calculating Cache Keys with the Vary Header Field](https://www.rfc-editor.org/rfc/rfc9111.html#name-calculating-cache-keys-with) -- caches differentiate responses by incorporating request header fields named in Vary into the cache key.
- [RFC 3986 -- URI Generic Syntax, §6 Normalization and Comparison](https://www.rfc-editor.org/rfc/rfc3986.html#section-6) -- scheme case-insensitive with lowercase canonical form; dot-segment removal procedure referenced at §5.2.4.
- [MDN -- Vary HTTP response header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Vary) -- defines Vary and notes that the same Vary value must be used on all responses for a given URL.
- [Fastly VCL -- vcl_hash subroutine](https://www.fastly.com/documentation/reference/vcl/subroutines/hash/) -- default hash includes `req.url` and `req.http.host`, plus the generation value that supports purge-all.
- [Fastly VCL -- req.hash](https://www.fastly.com/documentation/reference/vcl/variables/cache-object/req-hash/) -- components are appended with `set req.hash +=`; `req.vcl.generation` must be included for purge-all to work.
- [Varnish Users Guide -- Hashing](https://www.varnish.org/docs/users-guide/vcl-hashing/) -- open-source Varnish composes the hash with `hash_data()`.
- [Fastly Engineering Blog -- Best Practices: Using the Vary Header](https://www.fastly.com/blog/best-practices-using-vary-header) -- practitioner source on Vary: User-Agent cardinality blowup (just under 8,000 distinct values in 100,000 requests), the 44 raw Accept-Encoding values in the same sample, and Vary: Cookie as "one of the most unique request headers."
- [Cloudflare Docs -- Cache keys](https://developers.cloudflare.com/cache/how-to/cache-keys/) -- default cache key composition and Cache Rules for customizing query-string, headers, cookies, host, and device-type components.
- [Cloudflare Docs -- Query String Sort](https://developers.cloudflare.com/cache/advanced-configuration/query-string-sort/) -- sorts query strings into a consistent order before the cache lookup.
- [AWS -- Controlling the cache key with CloudFront cache policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/controlling-the-cache-key.html) -- CloudFront cache policies specify which HTTP headers, cookies, and query strings enter the cache key.
- [AWS -- Caching content based on query string parameters](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/QueryStringParameters.html) -- parameter order and case affect caching; recommends listing parameters in a consistent order.
- [Memcached -- Protocol documentation](https://github.com/memcached/memcached/blob/master/doc/protocol.txt) -- "Currently the length limit of a key is set at 250 characters... the key must not include control characters or whitespace."
- [Redis -- Keys and values](https://redis.io/docs/latest/develop/using-commands/keyspace/) -- "The maximum allowed key size is 512 MB."
