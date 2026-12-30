---
id: 9013
title: Purge Strategies and Surrogate Keys
state: draft
slug: purge-strategies-and-surrogate-keys
---

# [BEE-9013] Purge Strategies and Surrogate Keys

:::info
Purge is invalidation's action layer. [BEE-9002](cache-invalidation-strategies.md) frames *when* to invalidate; this article covers *how* the purge is executed across URL, pattern, and surrogate-key mechanisms, where soft purge fits, and why purges are eventually consistent at the edge.
:::

## Context

[BEE-9002](cache-invalidation-strategies.md) §"Purge vs. Ban" distinguishes the two primitives at surface depth: purge deletes one object by exact URL, ban marks a pattern of objects invalid. That surface treatment is the entry point. Operators reaching for a purge at scale hit questions the surface does not answer: how does one write event invalidate a dozen cache slots whose URLs the writer does not know; how does the edge avoid an origin stampede when a popular page is purged; how long is the window during which some edge still serves the old object; what does a thousand path-invalidations per hour cost.

This article covers purge granularity (URL, pattern, tag), surrogate-key indexing as an out-of-band addressing scheme for bulk invalidation, soft purge composed with RFC 5861's freshness extensions, propagation delay as a hazard window, and the cost model that decides which mechanism fits a workload.

Related articles: [BEE-9011](cache-key-design.md) covers the cache key as the primary addressing scheme; surrogate keys are an alternate scheme purpose-built for purge. [BEE-9006](http-caching-and-conditional-requests.md) covers `Cache-Control` and `stale-while-revalidate` at the HTTP layer. [BEE-9010](ttl-selection-and-jitter.md) covers TTL as the fallback that backstops every purge.

## Purge granularity: URL, pattern, tag

Three granularities dominate in practice; each trades precision against batch size and infrastructure cost.

**URL purge** targets one exact key. Fastly's `POST /purge/<cached_url>` removes the object at that URL from every cache server. Cloudflare's `POST /zones/{zone_id}/purge_cache` with `{"files": [...]}` does the same. Lookup is O(1) because the URL is the primary key. This is the surgical tool: precise, cheap, and appropriate when the writer knows exactly which URL changed.

**Pattern purge** matches objects by regex, prefix, or path glob. Varnish's `ban` directive (`ban req.url ~ "^/products/"`) and CloudFront invalidation paths (`/images/*`) are the canonical forms. Evaluation cost is O(N) over the candidate set; Varnish keeps active bans on a list and tests cached objects against it on lookup. A background thread, the ban lurker, tests objects ahead of requests and helps retire old bans, but only for bans that do not refer to the request. Pattern purge fits "invalidate this URL subtree" when the subtree is uniform enough to be expressible as a pattern.

**Tag purge** reaches objects through a side index. Origin emits a `Surrogate-Key` (Fastly), `Cache-Tag` (Cloudflare), or operator-named tag header (CloudFront) on the response; the CDN stores each object with its tag set; a purge of tag `post-42` reaches every object tagged `post-42` in one call. Lookup cost is O(K) where K is the number of objects per tag. Tag purge fits "invalidate everything derived from entity X" even when X has no clean URL pattern.

The shape of the workload decides. Single-URL writes favor URL purge; structured subtree rewrites favor pattern purge; entity writes that fan out to many derived views favor tag purge. Many teams combine URL purge for targeted invalidations with surrogate keys for batch invalidations that cross URL patterns.

## Surrogate keys and cache tags

A surrogate key is an application-supplied tag that names a group of cached objects. At the origin, the response writer lists one or more tags in a response header. At the edge, the CDN indexes each cached object by its tag set. At purge time, a tag name resolves to the object set through the index, and each object is evicted or marked stale.

Fastly uses the `Surrogate-Key` response header with **space-separated** tags (stripped before delivery to the client). Individual keys may be up to 1,024 bytes; the full header value up to 16,384 bytes. When either limit is reached during parsing, Fastly ignores the current key and every key after it. The purge API exposes two shapes: `POST /service/<sid>/purge/<key>` for a single key and `POST /service/<sid>/purge` accepting up to 256 keys per batch request via JSON body or a `Surrogate-Key` request header.

Cloudflare uses `Cache-Tag` with **comma-separated** tags. The limit is 1,000 tags per cached resource and 1,024 bytes per tag, within a 128 KB limit on all response headers together. Extra tags do not stop the response from being cached, but a purge by an extra tag can miss it. The purge API is `POST /zones/{zone_id}/purge_cache` with a `tags` field, up to 100 tags per request by default. Cache tag purge is available across Free, Pro, Business, and Enterprise plan tiers with per-tier rate limits (Free: 5 requests per minute; Enterprise: 50 requests per second).

CloudFront added invalidation by cache tag in April 2026. The distribution names the response header that carries comma-separated tags (`CacheTagConfig`), and an invalidation item is the tag prefixed with `#`, such as `#post-42`. CloudFront uses only the first 50 entries and the first 8,192 bytes of the header. Each tag is limited to 256 characters and matches case-insensitively. A distribution without the configuration ignores the header.

Design guidance on tag cardinality:

- **Tags per object**: low tens on average. Common shapes are entity, parent, type, listing: `post-42 author-7 type-post listing-homepage listing-tag-rust`. Tags beyond the provider's limit cannot be relied on for purging, and CloudFront's limit is 50.
- **Objects per tag**: every matched object is refetched on its next request, so a tag that covers most of the site behaves like a purge-all for the origin. Split such tags, or use soft purge.
- **Tag naming**: stable identifiers from the data model. `post-<id>` survives refactors; `homepage-en-2026-04` churns on every layout change and accumulates orphans.
- **Orphan tags**: tags only exist while at least one cached object references them. A tag purge for a non-existent tag is a no-op, so retiring tags costs nothing.

Application-side emission is mechanical. The response writer collects the entity IDs that contributed to the response and joins them into the header:

```python
def emit_post_page(post_id):
    post = db.fetch_post(post_id)
    tags = [f"post-{post_id}", f"author-{post.author_id}", "type-post"]
    response.headers["Surrogate-Key"] = " ".join(tags)
    return render(post)
```

When the post is edited, the application issues one purge of `post-42` and every cached view that referenced post 42 drops together.

## Soft purge and RFC 5861 composition

A hard purge removes the object from cache immediately. The next request for that URL misses and hits the origin. If the object had N concurrent readers at purge time, each becomes a miss; the origin sees a burst proportional to read volume. This is the [BEE-9005](cache-stampede-and-thundering-herd.md) thundering-herd shape triggered on demand by operator action.

A soft purge avoids the burst by marking the object stale rather than removing it. If the response also permits stale serving, subsequent requests get the stale object while the cache revalidates against origin in the background. The burst becomes a background refresh, and user-visible latency stays on the cached path.

The HTTP-layer mechanism is RFC 5861's `stale-while-revalidate=<seconds>` Cache-Control extension. The RFC defines it as: "caches MAY serve the response in which it appears after it becomes stale, up to the indicated number of seconds." A response with `Cache-Control: max-age=600, stale-while-revalidate=30` stays fresh for 600 seconds, then may be served stale for an additional 30 seconds while a revalidation fetch runs. `stale-if-error=<seconds>` composes with 500/502/503/504 errors: the stale object may satisfy the request up to N seconds past expiry if origin returns an error.

Soft purge wires operator-initiated invalidation into the same mechanism. Fastly's API triggers it with the `fastly-soft-purge: 1` header on a purge request; the operation marks the affected object stale rather than inaccessible, so it can still be used. Marking it stale is not enough by itself: Fastly recommends configuring `stale_while_revalidate`, together with `stale_if_error`, before using soft purge. Without a stale-while-revalidate window, the next request waits for a revalidation at origin. A note on standard coverage: RFC 9111 §4.2.4 defines the general conditions under which caches may serve stale responses but does not normatively incorporate RFC 5861; caches implementing soft purge depend on the extension for the stale-while-revalidate semantics.

Soft purge is the right default when origin recompute is expensive or when the purged URL has heavy concurrent read volume. Hard purge is appropriate when the old value is wrong enough that serving it until revalidation completes would cause harm (price error, stale permissions, security-relevant content).

## Purge propagation delay

Purges are eventually consistent across edges. The moment the purge API returns 200, only the purge dispatcher has the news. Each edge cache has to receive the instruction and update its local index before it stops serving the old object. The window between the API acknowledgment and global propagation is the hazard.

Fastly's engineering blog says that every POP "should be done in around 150ms" for a URL or surrogate key purge, and that a purge is "almost always complete within 250ms." CloudFront's documentation says invalidation requests are forwarded to all edge locations "within a few seconds"; AWS reported in 2026 that invalidations take effect in under 5 seconds at P95, and that end-to-end completion, including the status report, takes under 25 seconds at P95. Cloudflare describes its purge architecture as designed for times under 150 ms. These are vendor descriptions of typical behavior, not guarantees, so measure from your own regions.

Three consequences follow for system design. **Race against user-visible events.** A price change at 12:00:00 issued as a purge at 12:00:00.000 may still be served at the old price from some edges for a fraction of a second on Fastly and for several seconds on CloudFront. A sale page that must show the new price at the top of the hour has to issue the purge seconds earlier and accept that some edges show the new price early. **Multi-edge verification.** Correctness-critical purges are verified by re-requesting from multiple edge POPs and confirming each returns the new object; the verification window is itself a lower bound on "when is the purge actually done." **Soft purge smooths load, not staleness.** Once an edge receives a soft purge, it can serve the old object once more while it revalidates, so each edge converges at its own pace without the miss burst of a hard purge. It lengthens the time the old value is visible.

## Visual

```mermaid
flowchart LR
    Write[Write event:<br/>post-42 edited]
    Purge["Issue purge:<br/>POST /service/&lt;sid&gt;/purge/post-42<br/>with fastly-soft-purge: 1"]
    Dispatcher[CDN purge dispatcher]
    Index[Tag index:<br/>post-42 → objects]
    Edge1[Edge PoP 1]
    Edge2[Edge PoP 2]
    Edge3[Edge PoP 3]
    Read["Reader hits edge N<br/>during propagation"]
    Stale[Serve stale + trigger<br/>background revalidate]
    Fresh[Serve fresh from origin<br/>re-cache, clear stale flag]

    Write --> Purge --> Dispatcher
    Dispatcher --> Index
    Index --> Edge1
    Index --> Edge2
    Index --> Edge3
    Read --> Stale --> Fresh
```

## Example

A blog platform caches post pages, author pages, tag listings, and the homepage behind a CDN. Each response emits a surrogate key set:

| URL | Surrogate keys |
| --- | --- |
| `/posts/42` | `post-42 author-7 type-post` |
| `/authors/7` | `author-7 post-42 post-37 type-author-profile` |
| `/tags/rust` | `listing-tag-rust post-42 post-40 type-listing` |
| `/` (homepage) | `listing-homepage post-42 post-41 type-listing` |
| `/posts/42/comments` | `post-42 comments-of-post-42` |

Each listing carries the key of every post it displays, so an edit to post 42 needs one purge, `post-42`. It reaches the post page, its comments, the author page, the tag listing, and the homepage, including any place that shows the post's title. The purge carries `Fastly-Soft-Purge: 1` and the responses carry `stale-while-revalidate`, so the affected URLs do not become hard misses; each edge serves the stale version while it revalidates in the background. Listings that show many posts need paging to stay under the provider's tag limit.

A change in membership needs a second key. When post 42 gains the `rust` tag, the listing does not carry `post-42` yet, so the application also purges `listing-tag-rust`. Publishing a new post purges `listing-homepage` and the author's key for the same reason.

The team's monitoring tracks purge-to-global-observation latency by re-requesting each affected URL from three geographically-distant edges 250ms after the purge API returns. That budget matches Fastly's published figure. For CloudFront the team starts at 30 seconds, above the published P95 for end-to-end completion, and adjusts it from its own measurements.

## Best Practices

- **MUST** make purge operations idempotent, so that retries and duplicates do not change the result.
- **SHOULD** prefer soft purge with a configured stale-while-revalidate window when a synchronized miss burst would hurt the origin. Use hard purge when serving the old value once more would cause harm.
- **MUST** bound the number of surrogate keys per object below the provider's limit.
- **MUST** treat purge propagation as eventually consistent, and design reads to tolerate edges that still serve the old object.
- **SHOULD** keep a TTL behind every purge, so that a lost purge does not leave the old object in place forever.

### Common Mistakes

1. **Unbounded tag cardinality per object.** A page emits a surrogate key per visitor segment: `user-123 user-456 user-789 ...`. The header passes the provider's limit (16 KB on Fastly, 1,000 tags on Cloudflare, 50 tags on CloudFront). The response is still cached, but the tags past the limit do not work, so a later purge misses objects without an error. Cap tags per object in the low tens, and tag by segment or by entity instead of by individual user.

2. **Pattern purges at user-request scale.** A deploy hook runs `ban req.url ~ "^/products/"` on every catalog update, thousands of times per hour. The ban list grows and lookups have more bans to test, which costs CPU. The ban lurker cannot help here: it has no request object, so it cannot evaluate `req.*`. For bulk clearances, copy the URL to a response header (`set beresp.http.url = bereq.url;`) and ban on `obj.http.url`, which the lurker can process. Switch entity-scoped invalidations to surrogate keys; reserve pattern purges for bulk clearances.

3. **Hard purge on high-read URLs.** The homepage is hard-purged twice per minute during a deploy window. Each purge is followed by a burst of concurrent misses that can saturate origin CPU. Switch to soft purge with `stale-while-revalidate=60`; user-visible latency stays flat and origin sees one refresh per edge rather than one per concurrent request.

4. **Treating purge propagation as synchronous.** A pipeline issues `PURGE` and immediately publishes a "price updated" social post linking the product. Users clicking the link before the purge has propagated may still land on an edge serving the old price. Issue the purge before the user-visible event, or verify propagation by requesting from multiple edges first.

5. **CloudFront per-path invalidation at event-driven volumes.** A team invalidates 50 paths per edit across 200 edits per hour: 10,000 paths per hour and 240,000 per day, against a free allowance of 1,000 paths per month. Consolidate with a trailing wildcard (`/products/42/*` counts as one path), or invalidate by cache tag, where one tag item counts as one path however many objects it matches. Tag items draw on the same 1,000-path allowance.

## Related Topics

- [BEE-9002](cache-invalidation-strategies.md) -- Cache Invalidation Strategies: frames the when; this article covers the how. Purge vs. Ban is introduced there and specialized here.
- [BEE-9005](cache-stampede-and-thundering-herd.md) -- Cache Stampede and Thundering Herd: soft purge is an operator-initiated mitigation of the same stampede shape that reader-side mechanisms (mutex, singleflight, XFetch) address.
- [BEE-9006](http-caching-and-conditional-requests.md) -- HTTP Caching and Conditional Requests: `Cache-Control`, `stale-while-revalidate`, and `stale-if-error` are the protocol-layer levers soft purge composes with.
- [BEE-9010](ttl-selection-and-jitter.md) -- TTL Selection, Jitter, and Probabilistic Early Expiration: TTL backstops every purge; if the purge event is lost, TTL bounds the staleness window.
- [BEE-9011](cache-key-design.md) -- Cache Key Design: the primary cache key is what URL purge addresses; surrogate keys are a parallel addressing scheme for bulk invalidation.

## References

- [Fastly Documentation -- Working with surrogate keys](https://www.fastly.com/documentation/guides/full-site-delivery/purging/working-with-surrogate-keys/) -- surrogate keys are space-separated tags on the `Surrogate-Key` response header; per-key limit 1,024 bytes; per-header-value limit 16,384 bytes; once a limit is reached, the current key and all following keys are ignored.
- [Fastly Documentation -- Getting started with purging](https://www.fastly.com/documentation/guides/full-site-delivery/purging/getting-started-with-purging/) -- purge types and the difference between soft and hard purge.
- [Fastly Documentation -- Soft purges](https://www.fastly.com/documentation/guides/full-site-delivery/purging/soft-purges/) -- recommends configuring `stale_while_revalidate` and `stale_if_error` before using soft purge.
- [Fastly Blog -- Is purging still the hardest problem in computer science?](https://www.fastly.com/blog/is-purging-still-the-hardest-problem-in-computer-science) -- purge propagation "in around 150ms," "almost always complete within 250ms."
- [Fastly Documentation -- Purging API reference](https://www.fastly.com/documentation/reference/api/purging/) -- `POST /purge/<cached_url>` for URL purge, `POST /service/<sid>/purge/<key>` for single-key purge, `POST /service/<sid>/purge` for batch of up to 256 keys; `fastly-soft-purge: 1` header triggers soft purge.
- [Cloudflare Docs -- Cache Tags purge](https://developers.cloudflare.com/cache/how-to/purge-cache/purge-by-tags/) -- `Cache-Tag` is a comma-separated response header; 1,000 tags per cached resource, 1,024 bytes per tag; extra tags do not prevent caching but can be missed by a purge.
- [Cloudflare Docs -- Purge cache](https://developers.cloudflare.com/cache/how-to/purge-cache/) -- purge-by-tag, hostname, and prefix available across Free, Pro, Business, and Enterprise plans with per-tier rate limits (Free: 5/min; Enterprise: 50/sec).
- [Cloudflare Blog -- Instant Purge for all](https://blog.cloudflare.com/instant-purge-for-all/) -- describes the purge architecture built for times under 150 ms.
- [Cloudflare API -- Zone purge endpoint](https://developers.cloudflare.com/api/cache/methods/purge/) -- `POST /zones/{zone_id}/purge_cache` accepts `tags`, `hosts`, `prefixes`, `files`, or `purge_everything`.
- [AWS -- Invalidating files (CloudFront Developer Guide)](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation.html) -- CloudFront removes cached content before TTL via invalidation paths; wildcard paths (`/images/*`) count as one path for billing.
- [AWS -- Invalidating content by cache tags](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/invalidation-by-tags.html) and [What you need to know when invalidating tags](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/invalidation-specifying-tags.html) -- `CacheTagConfig`, the `#` prefix, and the limits of 50 entries, 8,192 bytes, and 256 characters.
- [AWS -- Invalidate files](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation_Requests.html) -- requests are forwarded to all edge locations within a few seconds.
- [AWS Networking Blog -- Manage caches with precision using CloudFront invalidation by cache tag](https://aws.amazon.com/blogs/networking-and-content-delivery/manage-caches-with-precision-using-amazon-cloudfront-invalidation-by-cache-tag/) (2026) -- P95 figures for taking effect and for end-to-end completion.
- [AWS -- Paying for file invalidation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/PayingForInvalidation.html) -- 1,000 invalidation paths per month are free per AWS account; each additional path is billed individually regardless of how many files it matches; tag items count toward the same allowance.
- [Varnish Users Guide -- Purging and banning](https://www.varnish.org/docs/users-guide/purging/) -- the ban list, the ban lurker, and why bans on `req.*` should be avoided.
- [RFC 5861 -- HTTP Cache-Control Extensions for Stale Content](https://www.rfc-editor.org/rfc/rfc5861.html) -- defines `stale-while-revalidate=<seconds>` as "caches MAY serve the response in which it appears after it becomes stale, up to the indicated number of seconds"; `stale-if-error=<seconds>` applies to 500, 502, 503, and 504 errors; both compose additively with `max-age`.
- [RFC 9111 -- §4.2.4 Serving Stale Responses](https://www.rfc-editor.org/rfc/rfc9111.html#name-serving-stale-responses) -- a cache MUST NOT serve stale when prohibited by `no-cache`, `must-revalidate`, `s-maxage`, or `proxy-revalidate`; permitted under disconnection, client `max-stale`, or extension directives; RFC 5861 appears only as an informative reference.
