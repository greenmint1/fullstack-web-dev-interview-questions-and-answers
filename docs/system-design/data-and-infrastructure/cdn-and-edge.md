# System Design with CDN and Edge Interview Questions and Answers

_Last updated: December 13, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. It treats CDNs and edge platforms as system design building blocks, so the answers focus on architecture, cache design, failure modes and trade-offs rather than syntax. Examples use Cloudflare (Workers, KV, R2, Durable Objects), Amazon CloudFront (with CloudFront Functions and Lambda@Edge) and general HTTP caching rules from RFC 9111. Quotas and limits change often, so check the vendor documentation for exact numbers before you design against them.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a CDN and what problem does it solve?](#1-what-is-a-cdn-and-what-problem-does-it-solve)
- [2: What is an origin server and how does a CDN sit in front of it?](#2-what-is-an-origin-server-and-how-does-a-cdn-sit-in-front-of-it)
- [3: What is a point of presence (PoP)?](#3-what-is-a-point-of-presence-pop)
- [4: How does anycast routing send a user to the nearest edge?](#4-how-does-anycast-routing-send-a-user-to-the-nearest-edge)
- [5: What is the difference between an edge location and a region?](#5-what-is-the-difference-between-an-edge-location-and-a-region)
- [6: What is a cache hit and a cache miss at the edge?](#6-what-is-a-cache-hit-and-a-cache-miss-at-the-edge)
- [7: What is a cache key and why does it matter?](#7-what-is-a-cache-key-and-why-does-it-matter)
- [8: What does the Cache-Control header control?](#8-what-does-the-cache-control-header-control)
- [9: What is the difference between max-age and s-maxage?](#9-what-is-the-difference-between-max-age-and-s-maxage)
- [10: What do the public and private directives mean for CDN caching?](#10-what-do-the-public-and-private-directives-mean-for-cdn-caching)
- [11: What are ETag and Last-Modified used for at the edge?](#11-what-are-etag-and-last-modified-used-for-at-the-edge)
- [12: How does a conditional request save bandwidth?](#12-how-does-a-conditional-request-save-bandwidth)
- [13: What is a TTL in a CDN and where does it come from?](#13-what-is-a-ttl-in-a-cdn-and-where-does-it-come-from)
- [14: What is the Vary header and how does it affect caching?](#14-what-is-the-vary-header-and-how-does-it-affect-caching)
- [15: What does no-store mean and when do you use it?](#15-what-does-no-store-mean-and-when-do-you-use-it)
- [16: What is a purge or invalidation?](#16-what-is-a-purge-or-invalidation)
- [17: Why should you use versioned file names instead of purging?](#17-why-should-you-use-versioned-file-names-instead-of-purging)
- [18: How do static and dynamic content differ for CDN design?](#18-how-do-static-and-dynamic-content-differ-for-cdn-design)
- [19: Does the CDN cache 404 responses?](#19-does-the-cdn-cache-404-responses)
- [20: What is TLS termination at the edge?](#20-what-is-tls-termination-at-the-edge)
- [21: What is the difference between a cache-first and an origin-first request path?](#21-what-is-the-difference-between-a-cache-first-and-an-origin-first-request-path)
- [22: What is a CDN compared with a reverse proxy?](#22-what-is-a-cdn-compared-with-a-reverse-proxy)
- [23: What is the difference between a CDN and a load balancer?](#23-what-is-the-difference-between-a-cdn-and-a-load-balancer)
- [24: What is a signed URL and what problem does it solve?](#24-what-is-a-signed-url-and-what-problem-does-it-solve)
- [25: What is a signed cookie?](#25-what-is-a-signed-cookie)
- [26: How does a CDN handle HTTP Range requests?](#26-how-does-a-cdn-handle-http-range-requests)
- [27: What is a web application firewall (WAF)?](#27-what-is-a-web-application-firewall-waf)
- [28: What is DDoS mitigation at the edge?](#28-what-is-ddos-mitigation-at-the-edge)
- [29: What is geo routing or geo blocking?](#29-what-is-geo-routing-or-geo-blocking)
- [30: How does a CDN improve time to first byte (TTFB)?](#30-how-does-a-cdn-improve-time-to-first-byte-ttfb)
- [31: What is the difference between push and pull CDNs?](#31-what-is-the-difference-between-push-and-pull-cdns)
- [32: Why do you track the CDN hit ratio?](#32-why-do-you-track-the-cdn-hit-ratio)
- [33: How does a CDN treat query strings in the cache key?](#33-how-does-a-cdn-treat-query-strings-in-the-cache-key)
- [34: What is a cache-busting URL?](#34-what-is-a-cache-busting-url)
- [35: What is stale-while-revalidate?](#35-what-is-stale-while-revalidate)
- [36: What is the Age header?](#36-what-is-the-age-header)
- [37: What does the immutable directive mean?](#37-what-does-the-immutable-directive-mean)
- [38: What is the difference between browser cache and CDN cache?](#38-what-is-the-difference-between-browser-cache-and-cdn-cache)
- [39: What is an edge cache compared with an origin cache?](#39-what-is-an-edge-cache-compared-with-an-origin-cache)
- [40: Why are cookies a problem for caching?](#40-why-are-cookies-a-problem-for-caching)
- [41: What does a Set-Cookie header do to a cacheable response?](#41-what-does-a-set-cookie-header-do-to-a-cacheable-response)
- [42: What gets cached when a CDN serves video?](#42-what-gets-cached-when-a-cdn-serves-video)
- [43: What is an image CDN?](#43-what-is-an-image-cdn)
- [44: Why does a CDN cache HLS and DASH segments?](#44-why-does-a-cdn-cache-hls-and-dash-segments)
- [45: What is an edge function or edge runtime?](#45-what-is-an-edge-function-or-edge-runtime)
- [46: How do Cloudflare Workers and Lambda@Edge differ at a basic level?](#46-how-do-cloudflare-workers-and-lambdaedge-differ-at-a-basic-level)
- [47: What is Cloudflare R2?](#47-what-is-cloudflare-r2)
- [48: What is Workers KV?](#48-what-is-workers-kv)
- [49: What is a Durable Object?](#49-what-is-a-durable-object)
- [50: What is multi-CDN and why would you use it?](#50-what-is-multi-cdn-and-why-would-you-use-it)

### Moderate Questions (51-100)

- [51: How do you choose cache keys to balance hit ratio and correctness?](#51-how-do-you-choose-cache-keys-to-balance-hit-ratio-and-correctness)
- [52: How do you normalize query strings and headers to raise the hit ratio?](#52-how-do-you-normalize-query-strings-and-headers-to-raise-the-hit-ratio)
- [53: How does Vary: Accept-Encoding work with compression?](#53-how-does-vary-accept-encoding-work-with-compression)
- [54: How do you set Cache-Control differently for a product page and a static asset?](#54-how-do-you-set-cache-control-differently-for-a-product-page-and-a-static-asset)
- [55: How do you set max-age and s-maxage differently so browsers and the CDN behave differently?](#55-how-do-you-set-max-age-and-s-maxage-differently-so-browsers-and-the-cdn-behave-differently)
- [56: How do you implement stale-while-revalidate and stale-if-error?](#56-how-do-you-implement-stale-while-revalidate-and-stale-if-error)
- [57: How do you purge by tag or surrogate key?](#57-how-do-you-purge-by-tag-or-surrogate-key)
- [58: What is a soft purge compared with a hard purge?](#58-what-is-a-soft-purge-compared-with-a-hard-purge)
- [59: How do you invalidate CloudFront objects and what does it cost?](#59-how-do-you-invalidate-cloudfront-objects-and-what-does-it-cost)
- [60: How does a purge propagate across PoPs and how do you verify it?](#60-how-does-a-purge-propagate-across-pops-and-how-do-you-verify-it)
- [61: What is origin shielding and when does it help?](#61-what-is-origin-shielding-and-when-does-it-help)
- [62: How do you design origin failover with origin groups?](#62-how-do-you-design-origin-failover-with-origin-groups)
- [63: How do you put an S3 bucket behind a CDN securely?](#63-how-do-you-put-an-s3-bucket-behind-a-cdn-securely)
- [64: How do you choose between signed URLs and signed cookies for a paywall?](#64-how-do-you-choose-between-signed-urls-and-signed-cookies-for-a-paywall)
- [65: How do you implement token authentication for video segments?](#65-how-do-you-implement-token-authentication-for-video-segments)
- [66: How do you sign image transformation URLs so attackers cannot request arbitrary sizes?](#66-how-do-you-sign-image-transformation-urls-so-attackers-cannot-request-arbitrary-sizes)
- [67: How do you prevent a cache stampede at the origin?](#67-how-do-you-prevent-a-cache-stampede-at-the-origin)
- [68: What is request coalescing and why does it matter?](#68-what-is-request-coalescing-and-why-does-it-matter)
- [69: How do you combine edge caching with server-side includes or edge rendering?](#69-how-do-you-combine-edge-caching-with-server-side-includes-or-edge-rendering)
- [70: How do you cache API responses safely at the CDN?](#70-how-do-you-cache-api-responses-safely-at-the-cdn)
- [71: How do you handle personalized pages with a CDN in front?](#71-how-do-you-handle-personalized-pages-with-a-cdn-in-front)
- [72: How do you write a Cloudflare Worker that adds caching to an origin response?](#72-how-do-you-write-a-cloudflare-worker-that-adds-caching-to-an-origin-response)
- [73: How do you write a CloudFront Function for a URL rewrite?](#73-how-do-you-write-a-cloudfront-function-for-a-url-rewrite)
- [74: How do you choose between CloudFront Functions and Lambda@Edge?](#74-how-do-you-choose-between-cloudfront-functions-and-lambdaedge)
- [75: How do you use Workers KV for feature flags or redirects, and what consistency should you expect?](#75-how-do-you-use-workers-kv-for-feature-flags-or-redirects-and-what-consistency-should-you-expect)
- [76: How do you choose between KV, R2, D1 and Durable Objects for edge data?](#76-how-do-you-choose-between-kv-r2-d1-and-durable-objects-for-edge-data)
- [77: How do you store and serve user uploads with R2 and presigned URLs?](#77-how-do-you-store-and-serve-user-uploads-with-r2-and-presigned-urls)
- [78: How does geo routing with DNS differ from geo routing at the CDN?](#78-how-does-geo-routing-with-dns-differ-from-geo-routing-at-the-cdn)
- [79: How do you set a WAF rate limit for a login endpoint?](#79-how-do-you-set-a-waf-rate-limit-for-a-login-endpoint)
- [80: How do you tell bots from real users at the edge?](#80-how-do-you-tell-bots-from-real-users-at-the-edge)
- [81: How do you debug a low cache hit ratio?](#81-how-do-you-debug-a-low-cache-hit-ratio)
- [82: How do you debug stale content after a deploy?](#82-how-do-you-debug-stale-content-after-a-deploy)
- [83: How do you debug a 502 or 504 from the CDN?](#83-how-do-you-debug-a-502-or-504-from-the-cdn)
- [84: How do you use cache status headers when debugging?](#84-how-do-you-use-cache-status-headers-when-debugging)
- [85: How do you handle CORS when a CDN sits in front of the origin?](#85-how-do-you-handle-cors-when-a-cdn-sits-in-front-of-the-origin)
- [86: How do you handle compression at the edge: gzip compared with brotli?](#86-how-do-you-handle-compression-at-the-edge-gzip-compared-with-brotli)
- [87: How do you set origin timeouts and keep-alive connections?](#87-how-do-you-set-origin-timeouts-and-keep-alive-connections)
- [88: How do you cache HTML safely with cookies stripped?](#88-how-do-you-cache-html-safely-with-cookies-stripped)
- [89: How do you collect logs and real-time analytics from the edge?](#89-how-do-you-collect-logs-and-real-time-analytics-from-the-edge)
- [90: How do you design a multi-origin setup with path-based routing?](#90-how-do-you-design-a-multi-origin-setup-with-path-based-routing)
- [91: How do you migrate DNS and CDN with zero downtime?](#91-how-do-you-migrate-dns-and-cdn-with-zero-downtime)
- [92: How do you test edge configuration changes before rollout?](#92-how-do-you-test-edge-configuration-changes-before-rollout)
- [93: How do you run a canary release at the edge?](#93-how-do-you-run-a-canary-release-at-the-edge)
- [94: How do you use a long TTL for CSS and JavaScript without breaking deploys?](#94-how-do-you-use-a-long-ttl-for-css-and-javascript-without-breaking-deploys)
- [95: How do you protect the origin so only the CDN can reach it?](#95-how-do-you-protect-the-origin-so-only-the-cdn-can-reach-it)
- [96: How do you enforce HTTPS and HSTS at the edge?](#96-how-do-you-enforce-https-and-hsts-at-the-edge)
- [97: How do you serve a single page application with a fallback to index.html?](#97-how-do-you-serve-a-single-page-application-with-a-fallback-to-indexhtml)
- [98: How do you set up multi-CDN failover with DNS health checks?](#98-how-do-you-set-up-multi-cdn-failover-with-dns-health-checks)
- [99: How do you model CDN bandwidth cost against origin egress?](#99-how-do-you-model-cdn-bandwidth-cost-against-origin-egress)
- [100: How do you handle live video ingest and delivery at the edge?](#100-how-do-you-handle-live-video-ingest-and-delivery-at-the-edge)

### Advanced Questions (101-150)

- [101: How does a CDN store objects internally across memory and disk?](#101-how-does-a-cdn-store-objects-internally-across-memory-and-disk)
- [102: What is tiered caching and how does it reduce origin load?](#102-what-is-tiered-caching-and-how-does-it-reduce-origin-load)
- [103: How does consistent hashing decide which cache node holds an object?](#103-how-does-consistent-hashing-decide-which-cache-node-holds-an-object)
- [104: How do eviction policies such as LRU and LFU affect a CDN?](#104-how-do-eviction-policies-such-as-lru-and-lfu-affect-a-cdn)
- [105: How do you design for a thundering herd after a global purge?](#105-how-do-you-design-for-a-thundering-herd-after-a-global-purge)
- [106: How does a purge become consistent across the fleet, and what are the failure modes?](#106-how-does-a-purge-become-consistent-across-the-fleet-and-what-are-the-failure-modes)
- [107: How do TLS session resumption and OCSP stapling work at the edge?](#107-how-do-tls-session-resumption-and-ocsp-stapling-work-at-the-edge)
- [108: How do you manage certificates at scale with SNI?](#108-how-do-you-manage-certificates-at-scale-with-sni)
- [109: How does HTTP/3 over QUIC change edge behavior?](#109-how-does-http3-over-quic-change-edge-behavior)
- [110: How does anycast interact with TCP, and why can route changes break sessions?](#110-how-does-anycast-interact-with-tcp-and-why-can-route-changes-break-sessions)
- [111: How would you design a global e-commerce catalog cache with per-region pricing?](#111-how-would-you-design-a-global-e-commerce-catalog-cache-with-per-region-pricing)
- [112: How would you design a video streaming CDN for a launch with one million concurrent viewers?](#112-how-would-you-design-a-video-streaming-cdn-for-a-launch-with-one-million-concurrent-viewers)
- [113: How would you design a live event stream with low latency at the edge?](#113-how-would-you-design-a-live-event-stream-with-low-latency-at-the-edge)
- [114: How do you protect against cache poisoning through unkeyed headers?](#114-how-do-you-protect-against-cache-poisoning-through-unkeyed-headers)
- [115: How do you protect against request smuggling and host header attacks behind a CDN?](#115-how-do-you-protect-against-request-smuggling-and-host-header-attacks-behind-a-cdn)
- [116: How do you design layered DDoS defense across the network, transport and application?](#116-how-do-you-design-layered-ddos-defense-across-the-network-transport-and-application)
- [117: How do you handle a layer 7 HTTP flood that bypasses the cache?](#117-how-do-you-handle-a-layer-7-http-flood-that-bypasses-the-cache)
- [118: How do you rate limit by API key at the edge?](#118-how-do-you-rate-limit-by-api-key-at-the-edge)
- [119: How does a global rate limit work when counters are per PoP?](#119-how-does-a-global-rate-limit-work-when-counters-are-per-pop)
- [120: How do you verify JWTs at the PoP without calling the origin?](#120-how-do-you-verify-jwts-at-the-pop-without-calling-the-origin)
- [121: How do you handle key rotation for signed URLs and JWTs?](#121-how-do-you-handle-key-rotation-for-signed-urls-and-jwts)
- [122: What are the failure modes of an edge function?](#122-what-are-the-failure-modes-of-an-edge-function)
- [123: How do you test and observe edge functions in production?](#123-how-do-you-test-and-observe-edge-functions-in-production)
- [124: How do you architect multi-region writes with edge reads and eventual consistency?](#124-how-do-you-architect-multi-region-writes-with-edge-reads-and-eventual-consistency)
- [125: How do you use Durable Objects for rate limiters, WebSocket rooms and counters?](#125-how-do-you-use-durable-objects-for-rate-limiters-websocket-rooms-and-counters)
- [126: How do you handle the consistency window of KV after a write?](#126-how-do-you-handle-the-consistency-window-of-kv-after-a-write)
- [127: How does R2's lack of egress fees change architecture decisions?](#127-how-does-r2s-lack-of-egress-fees-change-architecture-decisions)
- [128: How do you design an image pipeline with a CDN and cached derivatives?](#128-how-do-you-design-an-image-pipeline-with-a-cdn-and-cached-derivatives)
- [129: How do you design a video-on-demand pipeline with transcoding, packaging and delivery?](#129-how-do-you-design-a-video-on-demand-pipeline-with-transcoding-packaging-and-delivery)
- [130: How does adaptive bitrate delivery affect manifest caching?](#130-how-does-adaptive-bitrate-delivery-affect-manifest-caching)
- [131: How do you set TTLs for HLS manifests compared with segments?](#131-how-do-you-set-ttls-for-hls-manifests-compared-with-segments)
- [132: How do you handle origin failover mid-stream without playback errors?](#132-how-do-you-handle-origin-failover-mid-stream-without-playback-errors)
- [133: How do you design multi-CDN traffic steering for latency and cost?](#133-how-do-you-design-multi-cdn-traffic-steering-for-latency-and-cost)
- [134: How do you use real user measurement (RUM) to choose a CDN?](#134-how-do-you-use-real-user-measurement-rum-to-choose-a-cdn)
- [135: How do you handle an origin outage with serve-stale and a static fallback?](#135-how-do-you-handle-an-origin-outage-with-serve-stale-and-a-static-fallback)
- [136: How does the CDN influence SEO and crawling?](#136-how-does-the-cdn-influence-seo-and-crawling)
- [137: How do you handle data residency and GDPR at the edge?](#137-how-do-you-handle-data-residency-and-gdpr-at-the-edge)
- [138: How do you personalize at the edge while keeping a high cache hit ratio?](#138-how-do-you-personalize-at-the-edge-while-keeping-a-high-cache-hit-ratio)
- [139: How do you design checkout pages so they bypass the cache safely?](#139-how-do-you-design-checkout-pages-so-they-bypass-the-cache-safely)
- [140: How do you run cookie-based A/B tests without destroying the cache?](#140-how-do-you-run-cookie-based-ab-tests-without-destroying-the-cache)
- [141: How do you design a multi-tenant SaaS on a CDN with per-tenant hostnames?](#141-how-do-you-design-a-multi-tenant-saas-on-a-cdn-with-per-tenant-hostnames)
- [142: How do you handle custom domains and certificates for a SaaS product at the edge?](#142-how-do-you-handle-custom-domains-and-certificates-for-a-saas-product-at-the-edge)
- [143: How would you design a CDN strategy for a global e-commerce site on Black Friday?](#143-how-would-you-design-a-cdn-strategy-for-a-global-e-commerce-site-on-black-friday)
- [144: How would you design video delivery for a sports streaming platform?](#144-how-would-you-design-video-delivery-for-a-sports-streaming-platform)
- [145: How would you design a global static site with edge functions and KV?](#145-how-would-you-design-a-global-static-site-with-edge-functions-and-kv)
- [146: How would you diagnose a sudden 30 percent drop in hit ratio in one region?](#146-how-would-you-diagnose-a-sudden-30-percent-drop-in-hit-ratio-in-one-region)
- [147: How would you handle a purge that accidentally removed the wrong content?](#147-how-would-you-handle-a-purge-that-accidentally-removed-the-wrong-content)
- [148: How would you build an origin protection and cost plan after a surprise bill?](#148-how-would-you-build-an-origin-protection-and-cost-plan-after-a-surprise-bill)
- [149: How would you migrate from one CDN to another with no downtime?](#149-how-would-you-migrate-from-one-cdn-to-another-with-no-downtime)
- [150: How would you design a CDN for an API with WebSocket and long polling traffic?](#150-how-would-you-design-a-cdn-for-an-api-with-websocket-and-long-polling-traffic)

---

# Easy Questions (1-50)

## 1: What is a CDN and what problem does it solve?

A content delivery network is a fleet of servers spread across many cities and networks that keeps copies of your content close to users. Without one, every request travels to your origin, so distant users pay for long round trips and your origin carries all the load. A CDN cuts latency, absorbs traffic spikes and reduces the bandwidth your origin must serve. It also adds a layer where you can terminate TLS, filter attacks and run small pieces of logic.

## 2: What is an origin server and how does a CDN sit in front of it?

The origin is the system of record that produces the content, such as an application server, an object store bucket or a media packager. The CDN sits between users and the origin as the public hostname. On a cache hit it answers from its own storage, and on a miss it fetches from the origin, stores the response if the headers allow it, and returns it to the user. Your origin should accept traffic only from the CDN, otherwise attackers can bypass every protection you added at the edge.

## 3: What is a point of presence (PoP)?

A PoP is a data center where the CDN runs its servers, usually inside or next to internet exchanges and carrier networks. Providers run from hundreds of PoPs, and each one holds a cache and can run edge code. When people say "the edge", they mean the set of PoPs. More PoPs closer to users lowers latency, but each PoP has its own cache, so a large footprint also means more cache copies to warm and purge.

## 4: How does anycast routing send a user to the nearest edge?

Anycast means many PoPs announce the same IP address range over BGP. Internet routers pick the path with the best routing metric, which usually lands the user at a nearby PoP without any DNS trickery. The same IP works everywhere, so failover is mostly automatic: if a PoP withdraws its route, traffic shifts to the next best PoP. The catch is that BGP picks by network policy and not by real latency, so a user can sometimes reach a PoP that is close on paper but slow in practice.

## 5: What is the difference between an edge location and a region?

A region is a cluster of data centers in one geographic area that hosts your compute and databases, and you choose where it lives. An edge location is a PoP run by the CDN provider, and you do not pick its exact city. Regions are where state is written and processed, while edge locations are where cached responses and short-lived logic run close to users. A typical design keeps the source of truth in one or a few regions and pushes reads and cacheable content to the edge.

## 6: What is a cache hit and a cache miss at the edge?

A cache hit means the PoP already holds a fresh copy of the requested object, so it serves it without contacting the origin. A cache miss means the PoP has no usable copy, so it forwards the request to the origin or the next cache tier, stores the answer if it is cacheable, and then serves it. The ratio of hits to total requests is the hit ratio, and it is the main number that tells you whether the CDN is saving origin work.

## 7: What is a cache key and why does it matter?

The cache key is the set of request attributes that identify a cached object. By default it is usually the scheme, host and path, sometimes with the query string. Two requests with the same key share one cached response, and two requests with different keys get separate entries. If the key is too narrow you serve the wrong content to users, and if it is too wide you fragment the cache and lower the hit ratio. Designing the cache key is one of the most important decisions in CDN architecture.

## 8: What does the Cache-Control header control?

Cache-Control is the main HTTP header that tells caches whether and how long they may store a response. Directives such as max-age, s-maxage, public, private, no-cache, no-store, must-revalidate and immutable let the origin set rules for browsers and shared caches separately. The CDN reads these headers when it decides whether to store the object and for how long. Getting these headers right at the origin is often more effective than any setting in the CDN dashboard.

```js
// Express-style origin response: cache for 5 minutes in the browser,
// 1 hour at the shared CDN.
res.set("Cache-Control", "public, max-age=300, s-maxage=3600");
res.send(body);
```

## 9: What is the difference between max-age and s-maxage?

max-age sets the freshness lifetime for every cache, including the browser. s-maxage sets it only for shared caches such as CDNs and proxies, and when both are present shared caches use s-maxage. This split is useful when you want the CDN to hold content for an hour so it can absorb load, but you want browsers to re-check more often so users see updates sooner. Note that s-maxage applies only to shared caches, so a browser never uses it.

## 10: What do the public and private directives mean for CDN caching?

The public directive says that shared caches may store the response even if it would normally be considered private, such as when it has an Authorization header. The private directive says that only the end user's browser may cache it, so a CDN must not store it. Responses that carry personal data should use private or no-store. Misusing public on personalized pages is a common cause of one user seeing another user's data.

## 11: What are ETag and Last-Modified used for at the edge?

ETag is a validator, usually a hash or version of the response body, and Last-Modified is a timestamp of its last change. When a cached copy goes stale, the cache can send a conditional request to the origin with If-None-Match or If-Modified-Since. If the content has not changed, the origin replies 304 Not Modified with no body, which saves bandwidth and time. Validators let the CDN refresh objects cheaply even when the content is cached with a short lifetime.

## 12: How does a conditional request save bandwidth?

A conditional request asks the origin "give me the body only if it changed". The cache sends the stored ETag in If-None-Match, and the origin compares it to the current version. If they match, the origin returns a small 304 response, and the cache keeps its stored body and refreshes its lifetime. For large files such as images or videos this avoids moving the whole object again, although the origin still handles one request per revalidation.

## 13: What is a TTL in a CDN and where does it come from?

TTL, or time to live, is how long a cached object stays fresh before the cache must check the origin again. It usually comes from the origin's Cache-Control max-age or s-maxage, or from an Expires header. Many CDNs also let you set a default TTL or override the origin's value with a rule in their configuration. The TTL is the trade-off between freshness and load: long TTLs protect the origin, while short TTLs make updates appear sooner.

## 14: What is the Vary header and how does it affect caching?

Vary lists request headers that the origin's response depends on, such as Accept-Encoding or Accept-Language. The cache stores a separate variant for each distinct value of those headers, which keeps the wrong language or encoding from being served to the wrong user. Vary on a header with many distinct values, such as User-Agent or Cookie, can destroy the hit ratio because each combination gets its own entry. Many CDNs ignore Vary unless you configure which headers join the cache key.

## 15: What does no-store mean and when do you use it?

no-store tells every cache, including browsers, not to keep any copy of the response. You use it for sensitive pages such as banking statements, one-time tokens or responses that contain personal data. It is stronger than no-cache, which allows storing a copy but requires revalidation before every use. Do not rely on no-store to protect pages from edge caching alone, because some systems also need private to be set to keep shared caches out.

## 16: What is a purge or invalidation?

A purge removes objects from the CDN's caches before their TTL expires, so the next request fetches a fresh copy from the origin. Providers expose it as an API call, a dashboard action or, for CloudFront, an invalidation request for paths. Purges are not instant everywhere, because the request must reach every PoP, and each provider has its own limits and costs. Purging should be an exception, since designs that rely on it for every release are fragile.

## 17: Why should you use versioned file names instead of purging?

A versioned file name, such as app.3f9c1d.js, includes a content hash, so each new build creates a new URL. The old URL stays valid and cached, and the new one is fetched fresh on first use, so you never need to purge. Those files can use a very long max-age with the immutable directive. This pattern makes deploys safe and cheap, while HTML pages that reference the files keep short TTLs so users get the new URLs quickly.

## 18: How do static and dynamic content differ for CDN design?

Static content, such as images, scripts and styles, does not change per request, so it can be cached for long periods with versioned URLs. Dynamic content, such as API responses or personalized pages, depends on the user, the time or the data, so it needs short TTLs, careful cache keys or no caching at all. Most real sites are a mix, so the design sets different rules per path pattern. The goal is to cache aggressively where content is shared and to keep personalized responses out of shared caches.

## 19: Does the CDN cache 404 responses?

Many CDNs cache error responses such as 404 and 410 for a short time, which reduces repeated origin hits for missing pages. This is useful for bots that request many nonexistent URLs, but it can make a newly created page look missing for a while. Check your provider's defaults and set explicit TTLs for error codes if the behavior matters for your launch or migration. Responses such as 500 are usually not cached, and that default is worth confirming.

## 20: What is TLS termination at the edge?

TLS termination means the edge server holds the certificate, completes the TLS handshake with the user and then talks to the origin, often over a new connection. This moves the expensive handshake work to PoPs close to users, which lowers time to first byte for new connections. It also lets the CDN enforce modern TLS versions and cipher suites in one place. The connection between the CDN and origin needs its own encryption and certificate checks, because termination does not secure that hop by itself.

## 21: What is the difference between a cache-first and an origin-first request path?

In a cache-first design, the edge answers from its cache whenever it can and contacts the origin only on a miss or expiry. In an origin-first design, the edge always forwards the request, usually for dynamic responses or when the origin must make the final decision, such as checking a session. Most systems use cache-first for static and shared data and origin-first for writes and per-user actions. Edge functions can move some decisions earlier in the path without sending every request to the origin.

## 22: What is a CDN compared with a reverse proxy?

A reverse proxy such as Nginx or HAProxy sits in front of your servers and forwards requests to them, usually inside one data center or region. A CDN is a globally distributed reverse proxy with caching, many PoPs and built-in security services. You can run both: the CDN handles public traffic and caching at the edge, while your own reverse proxy handles routing inside your network. The CDN does not replace your load balancer, which still spreads requests across application instances.

## 23: What is the difference between a CDN and a load balancer?

A load balancer spreads incoming requests across a pool of servers that you run, typically in one region, and checks their health. A CDN serves the same content from many locations, and it may hold a copy so the origin never sees the request. A load balancer decides which backend answers, while a CDN decides whether the origin needs to answer at all. In a production system the CDN usually sits in front of the load balancer.

## 24: What is a signed URL and what problem does it solve?

A signed URL is a link that contains a cryptographic signature and usually an expiry time, so the CDN serves the object only if the signature is valid and not expired. It is used to restrict access to private content, such as paid downloads, user uploads or premium video, without requiring a login on every request. The CDN verifies the signature with a public key or shared secret that you configure, and the origin never has to check each request. Signed URLs can be shared, so keep their expiry short and tie them to a path or user when possible.

## 25: What is a signed cookie?

A signed cookie is a set of signed values stored in browser cookies that grant access to many objects under one path, instead of one URL at a time. It is useful when a page loads many private assets, such as a set of video segments or a folder of files, and you do not want to sign each URL. The CDN checks the cookie on every request, so the cookie should have a short lifetime and a narrow path scope. Use signed URLs for single files and signed cookies for a group of files under one origin.

## 26: How does a CDN handle HTTP Range requests?

A Range request asks for part of a file, which is how video players seek and how download managers resume. Many CDNs cache the full object and answer Range requests from it, which lets them serve seeks without going to the origin again. Some cache partial byte ranges as separate entries, which saves space for very large files but needs careful key design. Check whether your origin sends Accept-Ranges and whether the CDN supports Range on cache hits, because a misconfigured setup can turn every seek into an origin request.

## 27: What is a web application firewall (WAF)?

A WAF inspects HTTP requests and blocks or challenges the ones that match rules, such as SQL injection patterns, cross-site scripting payloads, known bad bots or traffic that breaks your own limits. Managed rule sets from the provider cover common attacks, and you add custom rules for your own endpoints. The WAF runs at the edge, so malicious requests never reach your origin. Rules should start in log or count mode before you block, because a false positive on a checkout or login endpoint costs real revenue.

## 28: What is DDoS mitigation at the edge?

A distributed denial of service attack floods a target with traffic from many sources so that legitimate users cannot get through. Because CDNs have a huge aggregate capacity spread over many PoPs, they can absorb volumetric attacks that would overwhelm one data center. They also drop malformed packets, rate limit abusive clients and challenge suspicious traffic. The origin still needs to be hidden behind the CDN, because an attacker who finds the origin IP can skip all of this.

## 29: What is geo routing or geo blocking?

Geo routing sends users to different origins, content or caches based on their country or region, usually determined from the client IP address. Geo blocking denies access from certain countries, for example to meet licensing rules or to reduce abuse. Both depend on IP geolocation, which is good at country level but unreliable for city level and for users behind VPNs or mobile carriers. Design the feature so that a wrong guess causes a slower page, not a legal or data problem.

## 30: How does a CDN improve time to first byte (TTFB)?

TTFB is the time from sending the request to receiving the first byte of the response. A CDN lowers it by shortening the network path, by reusing TLS and TCP connections between the user and the PoP, and by answering from cache without waiting for the origin. Dynamic responses still pay the origin round trip unless the CDN keeps warm connections to it. Measure TTFB separately for cache hits and misses, because averages hide the cases you care about.

## 31: What is the difference between push and pull CDNs?

In a pull CDN, the edge fetches an object from the origin the first time someone asks for it and caches it afterwards. In a push CDN, you upload content to the CDN ahead of time, which suits large, known files such as software releases or video assets. Pull is simpler to run and works with most sites, and push gives you control over what is available and when. Many modern platforms are pull-based with optional pre-warming of popular objects.

## 32: Why do you track the CDN hit ratio?

The hit ratio is the share of requests served from cache, and it shows how much work the CDN saves the origin. A falling hit ratio usually means something in the cache key, headers or TTLs changed, and it leads to higher origin load and cost. Track it per path group, country and status code, because a healthy global average can hide a broken section of the site. Also track byte hit ratio, since a few large objects can matter more for cost than many small ones.

## 33: How does a CDN treat query strings in the cache key?

By default many CDNs include the full query string in the cache key, so /list?page=2 and /list?page=3 are cached separately. That is correct for content that varies by query, but it wastes space when query parameters are tracking tags such as utm_source that do not change the response. You can configure the CDN to ignore specific parameters or to include only an allowlist. Whitelisting the parameters your origin actually uses is usually the safest choice.

## 34: What is a cache-busting URL?

A cache-busting URL changes the address of a resource when its content changes, so caches treat it as a new object. Common methods are adding a content hash to the file name, adding a version query string such as ?v=42 or changing the path at each deploy. The first method is the most reliable because the query string may be ignored by some caches. Cache busting lets you use long TTLs safely, since the old and new versions never collide.

## 35: What is stale-while-revalidate?

stale-while-revalidate is a Cache-Control extension that lets a cache serve a stale response immediately while it fetches a fresh copy in the background. For example, max-age=60, stale-while-revalidate=300 means users get fast answers for five minutes after the first minute, and the cache refreshes behind them. It keeps latency low and smooths origin load, at the cost of users sometimes seeing data that is a few minutes old. Use it for content where a short delay is acceptable.

## 36: What is the Age header?

Age tells the client how many seconds a response has been sitting in a shared cache since the origin produced it. A cache adds Age when it serves a stored response, so you can see whether a response came from the CDN and how old it is. Compare Age with max-age to estimate how much freshness remains. Debugging stale content often starts with reading Age and the CDN's cache status header on the response.

## 37: What does the immutable directive mean?

immutable tells a browser that the response will never change during its freshness lifetime, so it should not send a conditional request even when the user reloads the page. It pairs with versioned file names and a long max-age such as one year. Without it, browsers may revalidate on reload, which adds round trips for assets that will not change. Use immutable only for URLs that include a content hash, because any mistake makes users stuck with an old file.

## 38: What is the difference between browser cache and CDN cache?

The browser cache is private to one user and lives on their device, while the CDN cache is shared by all users routed to the same PoP. Cache-Control lets you set different lifetimes for each with max-age and s-maxage. A purge at the CDN does not clear the browser cache, so the TTL you give to browsers is the time you must wait for them to refresh. Plan your deploys with both caches in mind.

## 39: What is an edge cache compared with an origin cache?

An edge cache sits in the CDN near users and serves responses to many clients across the world. An origin cache sits in your own infrastructure, for example Redis or an in-memory cache in front of a database, and it reduces database load for the application. Both can exist in one system: the edge protects against network distance and traffic spikes, while the origin cache protects the database from repeated computation. They should use consistent invalidation rules, or users see different data depending on which layer answered.

## 40: Why are cookies a problem for caching?

If the cache key ignores cookies, a response that depends on a cookie, such as a logged-in name, can be served to every visitor. If the cache key includes all cookies, almost every request becomes unique because each user has different cookie values, so the hit ratio drops to near zero. The fix is to strip or ignore cookies that do not affect the response and to use separate hostnames or paths for personalized content. Analytics cookies are the usual culprit, because they change on every visit but do not change the page.

## 41: What does a Set-Cookie header do to a cacheable response?

A response that sets a cookie is often treated as personalized, and many CDNs refuse to cache it because the cookie might be specific to one user. Some CDNs cache it anyway and strip the Set-Cookie header, which can be dangerous if the cookie is a session token. The safe design is to keep Set-Cookie off cacheable responses and set cookies only on routes that are never shared. If a page must set a cookie and still be cached, the team must verify exactly what the CDN does with that header.

## 42: What gets cached when a CDN serves video?

A video stream is usually split into many small segments, each a separate HTTP object, plus a playlist or manifest that lists them. The segments are immutable and cache well, so they can have long TTLs, while manifests change more often and need shorter lifetimes, especially for live streams. Players request segments in order, so the CDN sees a steady stream of cacheable requests. The design goal is to make most of the bytes come from the edge while keeping manifests fresh.

## 43: What is an image CDN?

An image CDN stores original images and produces resized, cropped or re-encoded variants on request, using URL parameters such as width, format or quality. The first request for a variant triggers the transform, and the result is cached, so later requests are fast. Modern formats such as AVIF and WebP can be chosen based on the Accept header, which means the cache key must include that header or the variant selection must be done at the edge. Image CDNs cut bandwidth a lot, but they must limit the set of allowed variants to avoid cache abuse.

## 44: Why does a CDN cache HLS and DASH segments?

HLS and DASH are adaptive streaming formats that split video into short chunks at several bitrates, with manifests that tell the player which chunks exist. Each chunk is a normal file, so the CDN can cache it as a standard object and serve it to many viewers. Caching works best when many viewers watch the same content at the same time, which is typical for popular or live events. The player picks the bitrate, so the CDN does not need to know about quality choices.

## 45: What is an edge function or edge runtime?

An edge function is a small piece of code that runs at the PoP for each request, before or after the cache, to change the request or response. Typical uses are redirects, header rewrites, authentication checks, A/B tests and personalization of cached pages. Edge runtimes are not full Node.js servers: they have strict limits on CPU time, memory and available APIs, and they start quickly. Think of them as a programmable layer in front of your origin, not as a replacement for it.

## 46: How do Cloudflare Workers and Lambda@Edge differ at a basic level?

Cloudflare Workers run JavaScript and WebAssembly on Cloudflare's network in a V8 isolate model, with fast startup and a broad set of edge services such as KV, R2 and Durable Objects. Lambda@Edge runs Node.js or Python functions in AWS Lambda, deployed from a region and replicated to CloudFront edge locations. Lambda@Edge can run on origin request and origin response events, while CloudFront Functions handle lighter viewer-side tasks. The right choice depends on your provider, your language and the limits you need.

## 47: What is Cloudflare R2?

R2 is an object storage service with an S3-compatible API and no egress fees for data served to the internet. It suits static assets, user uploads and backups where bandwidth cost would otherwise dominate. You can place a Worker or a custom domain in front of a bucket, so requests are served from the edge. R2 is an origin you own, so it still needs cache headers and access rules like any other origin.

## 48: What is Workers KV?

Workers KV is a global key-value store that Workers read at the edge with very low latency. It is optimized for read-heavy data such as configuration, feature flags, redirects and cached lookups. Writes take time to propagate because values are cached across the network, so KV is eventually consistent. Use it for data that can be a little stale, and use a stronger store when a read must reflect the latest write.

## 49: What is a Durable Object?

A Durable Object is a Cloudflare primitive that gives you a single, named instance of code with its own persistent storage, and the platform guarantees that only one instance runs for a given name at a time. It is useful when you need coordination, such as a counter, a rate limiter, a chat room or a WebSocket hub. Requests for the same object route to the same location, which gives strong consistency for that object's state. The trade-off is that each object is a bottleneck for its own traffic, so you design them around logical units such as a user or a room.

## 50: What is multi-CDN and why would you use it?

Multi-CDN means serving the same site or content through two or more CDN providers at once. Teams use it to avoid a single vendor outage, to improve performance in regions where one provider is weak and to negotiate on price. The cost is more configuration, separate cache invalidation paths and more complex monitoring. Traffic is usually steered with DNS, health checks or real user measurements, and the origin must accept requests from all providers.

# Moderate Questions (51-100)

## 51: How do you choose cache keys to balance hit ratio and correctness?

Start from the question "which request inputs change the response?" and include only those in the cache key. Path and host are almost always needed, a few query parameters often are, and a small set of headers or cookie values may be needed for language or device variants. Everything else, such as tracking parameters, most cookies and request IDs, should be removed from the key. Review the key whenever the origin adds a new input, because a missed input causes wrong content to be served to users.

## 52: How do you normalize query strings and headers to raise the hit ratio?

Normalization makes equivalent requests share one cache entry. You can sort query parameters, drop unknown ones, lowercase known values and map many User-Agent strings to a small set of device classes. Do this at the edge with a rule or function before the cache lookup, not in the origin, because the origin cannot change the cache key. Keep the normalized values deterministic and documented, since a subtle change to the mapping can split or merge cache entries overnight.

## 53: How does Vary: Accept-Encoding work with compression?

Compression changes the bytes of a response, so a gzip copy and a brotli copy of the same file must be stored separately. Vary: Accept-Encoding tells caches to keep one variant per encoding the client accepts. Many CDNs compress at the edge on the fly, which avoids storing multiple origin variants and keeps the cache key simple. Check that the origin does not send a compressed response to a client that did not ask for one, because the CDN may cache that mistake for everyone.

## 54: How do you set Cache-Control differently for a product page and a static asset?

A static asset with a content hash in its file name can use public, max-age of one year and immutable, because it never changes. A product page changes when prices, stock or descriptions change, so it needs a shorter s-maxage, perhaps 60 to 300 seconds, plus stale-while-revalidate so users rarely wait. Browser lifetimes should be shorter than CDN lifetimes so users see updates when the CDN refreshes. The origin should set these headers per route, so the rules live with the code that knows the data.

## 55: How do you set max-age and s-maxage differently so browsers and the CDN behave differently?

Set s-maxage to the lifetime that protects the origin, such as an hour, and set max-age to a shorter value that controls how often browsers check. The CDN follows s-maxage, while browsers follow max-age, so you get a long shared cache and a fresh-enough browser view. Remember that a purge clears only the CDN, so after a purge the browser still holds its own copy until max-age expires. For urgent content, keep max-age very low or use no-cache for the browser.

## 56: How do you implement stale-while-revalidate and stale-if-error?

stale-while-revalidate lets the cache serve a stale copy while it refreshes in the background, which hides origin latency from users. stale-if-error lets the cache serve a stale copy when the origin returns an error or times out, which keeps the site up during partial outages. Set both on the origin response, for example max-age=60, stale-while-revalidate=300, stale-if-error=86400. Not every CDN supports every directive in the same way, so test them in the provider's behavior and check which ones you can rely on.

## 57: How do you purge by tag or surrogate key?

Tag-based purge lets you mark responses with one or more labels, such as product:4821 or category:shoes, and then purge every object with that label in one call. The origin adds the tag in a response header, for example Surrogate-Key in Fastly or Cache-Tag in Cloudflare, and the purge API takes a list of tags. This avoids purging by URL, which is slow when a product appears on many pages. Tag purge availability depends on the plan, so check the provider's documentation before you design around it.

```js
// Origin response for a product page with two tags (Fastly-style header).
res.set(
  "Surrogate-Key",
  `product:${product.id} category:${product.categoryId}`,
);
res.set("Cache-Control", "public, s-maxage=300, stale-while-revalidate=60");
```

## 58: What is a soft purge compared with a hard purge?

A hard purge removes the object from the cache immediately, so the next request is a miss and goes to the origin, which can cause a spike. A soft purge, sometimes called marking stale, keeps the object but flags it as stale, so the next request gets the old copy while the cache revalidates or refetches. Soft purge protects the origin from a surge after a big change, and it is safe when a short period of old content is acceptable. Use a hard purge when old content must disappear, such as after removing sensitive data.

## 59: How do you invalidate CloudFront objects and what does it cost?

CloudFront invalidation removes objects from edge caches by path, and it is requested through the API, the CLI or the console. The first set of paths each month is free, and beyond that you pay per path, so wildcard paths such as /images/* count as one path but can invalidate many objects. Invalidations are not instant and can take several minutes to finish across all edge locations. Prefer versioned file names for assets and reserve invalidation for HTML or content that cannot be versioned.

```js
import {
  CloudFrontClient,
  CreateInvalidationCommand,
} from "@aws-sdk/client-cloudfront";

const client = new CloudFrontClient({});
await client.send(
  new CreateInvalidationCommand({
    DistributionId: process.env.DISTRIBUTION_ID,
    InvalidationBatch: {
      CallerReference: `deploy-${Date.now()}`,
      Paths: { Quantity: 1, Items: ["/index.html"] },
    },
  }),
);
```

## 60: How does a purge propagate across PoPs and how do you verify it?

A purge request enters the provider's control plane, which distributes the instruction to every PoP. Propagation usually takes seconds to a few minutes, but it is not atomic, so for a short window some PoPs serve old content and others serve new content. To verify, request the URL from several regions or use a probe service, check the cache status header and the Age header, and compare the content hash. Build the verification into the deploy pipeline so that a stuck purge is noticed before users report it.

## 61: What is origin shielding and when does it help?

Origin shielding adds one designated cache tier between the regional PoP caches and the origin, so that all misses from around the world funnel through one place first. This reduces how many distinct requests reach the origin, which matters for content with a long tail of unpopular objects or for origins that are expensive to query. It adds a little latency for misses and costs extra per request, so it is most useful when origin load or egress cost is high. Enable it for origins that are slow or costly, and skip it when the origin is already cheap and fast.

## 62: How do you design origin failover with origin groups?

An origin group lists a primary origin and one or more secondaries, and the CDN switches to a secondary when the primary returns specific status codes such as 500, 502, 503 or 504. Failover is per request, so a secondary must hold the same content and accept the same host headers, or the switch will break pages. Test the failover path regularly, because a secondary that has never served real traffic often fails on the first outage. Keep write paths out of automatic failover unless you have considered data consistency.

## 63: How do you put an S3 bucket behind a CDN securely?

Keep the bucket private and grant read access only to the CDN, using CloudFront Origin Access Control (OAC) with a bucket policy that allows the distribution's service principal to read. Do not make the bucket public, because users could bypass the CDN, your signed URLs and your WAF rules. Enable the bucket's default encryption and block public access settings. Use the CDN's logs to watch for unexpected direct access patterns.

## 64: How do you choose between signed URLs and signed cookies for a paywall?

Use signed URLs when access is per file and the links can be generated at the moment the user asks for a file, such as a single download. Use signed cookies when a user needs many files under a path, such as a course with hundreds of video lessons, because one cookie covers them all. For a paywall, the server checks entitlement and then issues the signed credential with a short expiry. Keep the signing keys in a secrets manager and rotate them on a schedule.

## 65: How do you implement token authentication for video segments?

Generate a short-lived token on the server that contains the user, the content ID, an expiry and a signature, and append it to the manifest URL or set it as a cookie. The CDN or an edge function checks the token before serving the playlist or segment, so unauthorized users never see the media. Segment URLs in the manifest must carry the token or inherit it from a cookie, which requires the packager or player to pass it along. Keep tokens short-lived and bind them to an IP range or session where the product allows it.

## 66: How do you sign image transformation URLs so attackers cannot request arbitrary sizes?

If the image service accepts a width, height and format in the URL, anyone can ask for thousands of variants and fill the cache or your transformation budget. Sign the transformation parameters with an HMAC and reject URLs whose signature does not match. Alternatively, publish an allowlist of sizes that the frontend uses and reject anything outside it. Either approach keeps the set of cached variants bounded and protects compute cost.

## 67: How do you prevent a cache stampede at the origin?

A stampede, also called a thundering herd, happens when a popular object expires and thousands of requests arrive at the origin before the first refresh finishes. Use stale-while-revalidate so only one request refreshes the cache while others get the old copy, and set staggered TTLs with a small random jitter so that many keys do not expire together. Request coalescing at the CDN or a lock in the origin cache also collapses duplicate misses into one. Load test the path, because stampedes often appear only at peak.

## 68: What is request coalescing and why does it matter?

Request coalescing means that when many requests for the same uncached object arrive at the same time, the cache forwards only one to the origin and holds the others until the response arrives. The result is shared with all waiting clients. This protects the origin during launches, viral events and cache misses after purges. Confirm that the CDN supports it for your content type, and remember that it does not help with requests that have different cache keys.

## 69: How do you combine edge caching with server-side includes or edge rendering?

A common pattern is to cache a page shell at the edge and fill the personalized or fresh parts with a request to the origin or an edge function. Edge Side Includes (ESI) is an older markup-based way to do this, and some CDNs still support it, while newer designs use a Worker or function to compose responses. The static shell gets a long TTL, and small fragments get their own short TTLs. This keeps most of the page cached while letting specific parts stay current.

## 70: How do you cache API responses safely at the CDN?

Cache only GET or HEAD responses that are the same for every user who sends the same request, and mark them public with a short s-maxage. Do not cache responses that depend on an Authorization header, a session cookie or a user identifier unless the cache key includes it, which usually makes the cache useless. Include the API version in the path so that schema changes do not produce stale shapes. Validate that the response contains no personal data before you enable caching for a route.

## 71: How do you handle personalized pages with a CDN in front?

Serve the shared shell from the edge and fetch the user-specific data from an authenticated API on the client, or inject it at the edge if the logic is small. Put personalized responses on paths or hostnames that the CDN never caches, and mark them private or no-store. Keep the user's session out of the cache key of shared pages so that one user never sees another's data. Measure the hit ratio for each route group, since mixing personalized and shared traffic is a common reason for low hit ratios.

## 72: How do you write a Cloudflare Worker that adds caching to an origin response?

A Worker receives each request, can check the cache, fetch from the origin and write the response to the cache. The Workers Cache API uses caches.default, and fetch options can set a cache TTL for subrequests. The example below caches successful GET responses for an hour and passes others through. Check the current Workers documentation for the exact options in your runtime version, since cache behavior depends on the plan and headers.

```js
export default {
  async fetch(request, env, ctx) {
    if (request.method !== "GET") return fetch(request);

    const cache = caches.default;
    const cached = await cache.match(request);
    if (cached) return cached;

    const response = await fetch(request);
    if (response.status !== 200) return response;

    const toCache = new Response(response.body, response);
    toCache.headers.set("Cache-Control", "public, max-age=3600");
    ctx.waitUntil(cache.put(request, toCache.clone()));
    return toCache;
  },
};
```

## 73: How do you write a CloudFront Function for a URL rewrite?

A CloudFront Function runs on the viewer request event and is written in a restricted JavaScript dialect, so it must be fast and small. A common use is mapping pretty URLs such as /blog/post to /blog/post/index.html for a static site. The function changes the request object and returns it, and it must avoid features such as async calls. Keep the logic simple and test it with the provided test tooling before deployment.

```js
function handler(event) {
  var request = event.request;
  var uri = request.uri;
  if (uri.endsWith("/")) {
    request.uri += "index.html";
  } else if (!uri.includes(".")) {
    request.uri += "/index.html";
  }
  return request;
}
```

## 74: How do you choose between CloudFront Functions and Lambda@Edge?

Use CloudFront Functions for very high volume, tiny tasks on viewer events, such as header changes, redirects and URL rewrites, because they are cheap and run in a fraction of a millisecond. Use Lambda@Edge when you need Node.js or Python libraries, network calls, origin events or more memory and time. Lambda@Edge costs more and has a larger cold start footprint, so keep it for logic that the lighter option cannot express. Check current quotas in the AWS documentation before you commit to a design, since the limits differ between the two.

## 75: How do you use Workers KV for feature flags or redirects, and what consistency should you expect?

KV suits flags and redirect maps because reads are fast and the data is small and read heavily. Writes take time to reach all locations, so a flag change might take about a minute to appear everywhere, and a stale read is possible during that window. Design the code so that a flag change is safe to apply gradually, and store a version in each value so clients can detect old data. If a change must take effect instantly, read it from the origin or a Durable Object instead.

## 76: How do you choose between KV, R2, D1 and Durable Objects for edge data?

Choose KV for read-heavy, small, eventually consistent data such as configuration and flags. Choose R2 for large binary objects such as images, videos and uploads, which you can serve through the edge with no egress fee. Choose D1 for relational data that needs SQL queries and transactions, with reads close to users. Choose Durable Objects when one logical entity needs strong consistency, coordinated writes or real-time connections. Match the store to the consistency and access pattern, not to what is closest in the dashboard.

## 77: How do you store and serve user uploads with R2 and presigned URLs?

The client asks your API for an upload, and the API returns a presigned URL that allows a single PUT to a specific object key with a size limit and expiry. The client uploads directly to R2, so large files do not pass through your application servers. Later, downloads go through the CDN with a signed URL or a Worker that checks permissions. Validate file type and content after upload, because the presigned URL only controls where the bytes go.

## 78: How does geo routing with DNS differ from geo routing at the CDN?

DNS geo routing answers each resolver's query with an IP for a region, so it works before any HTTP request and it can send users to different origins or CDNs. It is coarse because it uses the resolver's location, which may be far from the user. CDN-level geo routing happens per request inside the platform using the client IP, so it is more accurate and can change behavior within one hostname. Many designs use DNS to choose the provider and the CDN rules to choose the content.

## 79: How do you set a WAF rate limit for a login endpoint?

Create a rule that matches the login path and the POST method, then counts requests per client IP or per account over a time window, and blocks or challenges when the count exceeds a threshold. Pick the threshold from real traffic, and start with a challenge to reduce the risk of blocking users behind shared NAT addresses. Add a second rule keyed on the username so that credential stuffing from many IPs is still limited. Log matches before enforcing, so you can see the effect on real users.

## 80: How do you tell bots from real users at the edge?

Providers score traffic with signals such as TLS fingerprints, header order, request rate, IP reputation and browser challenges, and expose a bot score you can use in rules. Use these scores to allow known good crawlers, challenge suspicious clients and block clear abuse. No single signal is reliable, so combine them and avoid rules that break screen readers, older browsers or APIs used by partners. Give customer support a way to see why a request was challenged.

## 81: How do you debug a low cache hit ratio?

Start by sampling requests and reading the cache status header for hits, misses, expired and dynamic responses, then group the misses by path. Common causes are cookies or query strings in the cache key, Vary on a noisy header, Cache-Control: private or no-store from the origin, and short TTLs on content that rarely changes. Check that the origin sends validators and that the CDN respects them. Fix the largest group first and watch the hit ratio after each change.

## 82: How do you debug stale content after a deploy?

Compare the Age and cache status headers from several PoPs to see whether the old copy is still cached or whether the browser is holding it. Check the HTML's Cache-Control, since a long s-maxage on the page keeps old asset references alive. Confirm that the purge or invalidation completed in the provider's console and that it covered the right paths. If the old content has a long TTL and no purge path, fix the release process so the next deploy can invalidate it.

## 83: How do you debug a 502 or 504 from the CDN?

A 502 usually means the CDN could not get a valid response from the origin, such as a closed connection, a TLS mismatch or a crash in the origin. A 504 means the origin did not answer within the CDN's timeout. Check the origin's logs and load for the same time window, the CDN's origin health and certificate settings, and whether the origin is reachable on the expected port and host header. Also check the origin timeouts and keep-alive settings, because a short origin keep-alive can cause sporadic 502s under load.

## 84: How do you use cache status headers when debugging?

Providers add headers such as CF-Cache-Status on Cloudflare or X-Cache on CloudFront that report hit, miss, expired, revalidated or bypass. Read them from a browser's network panel or curl with -I, and send requests from different locations to see how each PoP behaves. Log these headers in the CDN's analytics so that you can see patterns over time. Remember that headers returned to the client may differ from internal logs, so confirm the field names in the provider's docs.

## 85: How do you handle CORS when a CDN sits in front of the origin?

The browser sends an Origin header and the origin answers with Access-Control-Allow-Origin, and the CDN must not cache one origin's response for another origin. Include the Origin header in the cache key only for allowed origins, or set Vary: Origin on responses that differ by origin. Preflight OPTIONS requests can be answered at the edge, which reduces origin load. Test CORS from a real browser after every change to the CDN rules, because a wrong Vary can cause intermittent failures.

## 86: How do you handle compression at the edge: gzip compared with brotli?

Brotli usually compresses text better than gzip, so it reduces bytes on the wire more, but it costs more CPU to compress. Compress static text at build time with brotli at a high level and serve the pre-compressed files, and let the edge handle gzip or dynamic brotli for responses created on the fly. Check that the CDN compresses only content types that benefit, such as text, JavaScript and JSON, and skips images and video. Verify the Content-Encoding and Vary headers after changing the setting.

## 87: How do you set origin timeouts and keep-alive connections?

The CDN keeps connections to the origin open so that it does not repeat the TCP and TLS handshake for every miss. Set the origin's keep-alive timeout longer than the CDN's idle timeout, or the origin may close a connection the CDN is about to reuse, causing 502 errors. Set the read timeout to a value above your slowest legitimate response, and lower it when the origin is known to hang. Measure p95 and p99 latency for origin fetches to choose these values rather than guessing.

## 88: How do you cache HTML safely with cookies stripped?

Remove cookies that do not change the page, such as analytics cookies, at the edge before the cache lookup, and keep only the cookies that affect rendering. Cookies that carry a session or user identity must not be in a shared cache, so the route using them should be excluded or marked private. The origin should set Cache-Control explicitly for HTML and not rely on defaults. Check that the CDN does not cache responses that set cookies, because that can share one user's session with others.

## 89: How do you collect logs and real-time analytics from the edge?

Enable request logs that include the cache status, PoP, country, status code, latency and bytes sent, and stream them to your analytics pipeline with a log push or a Worker that forwards entries. Watch the sampling rate and retention, since high-traffic sites produce large volumes and cost money to store. Real-time dashboards help during launches and incidents, while aggregated reports help with cost and trend analysis. Mask or drop personal data in logs before they leave the edge.

## 90: How do you design a multi-origin setup with path-based routing?

Route /api/* to an API origin, /static/* to a bucket, and everything else to the web application, using behaviors or rules in the CDN. Each origin has its own cache policy, timeouts and authentication, so one behavior can cache aggressively while another never caches. Keep the same public hostname so that cookies and CORS work across paths, and document which path belongs to which origin. Changing a path rule can move traffic to the wrong origin, so test each rule with real URLs.

## 91: How do you migrate DNS and CDN with zero downtime?

Lower the DNS TTL well before the change, then set up the new CDN with the same hostnames, certificates and rules, and test it using a hosts file or a test hostname. Shift a small share of traffic first, using weighted DNS or a canary hostname, and watch errors, latency and hit ratio. Once the new path is stable, raise the share to full traffic and keep the old CDN available for a rollback window. Restore the normal DNS TTL after the migration is complete.

## 92: How do you test edge configuration changes before rollout?

Keep the configuration in version control and apply it through code, such as Terraform or the provider's API, so that every change is reviewed. Run a staging distribution or a separate hostname with the same rules, and send a set of representative requests through it with a test suite that checks status codes, headers and cache behavior. Use a dry-run or log-only mode for security rules before you enforce them. Keep a tested rollback path, because some edge changes take minutes to apply everywhere.

## 93: How do you run a canary release at the edge?

Route a small percentage of users to the new version with a cookie, a header or a weighted rule, then compare error rates, latency and business metrics against the control group. A Worker or edge function can make the split decision and set a cookie so that the same user stays in the same group. Keep the canary cache separate, so new code does not poison the cache for everyone. Increase the share gradually and stop if any metric moves beyond agreed thresholds.

## 94: How do you use a long TTL for CSS and JavaScript without breaking deploys?

Name each build artifact with a content hash, reference it from HTML, and give it max-age of a year with immutable. The HTML that points to these files keeps a short TTL, so each new page load picks up the latest asset names. Old versions remain in caches for a long time, which is safe because nothing new references them except old pages still open in browsers. Keep old assets available on the origin for a few releases so that users with old tabs do not see missing files.

## 95: How do you protect the origin so only the CDN can reach it?

Restrict the origin's firewall or security group to the CDN's published IP ranges, and check a secret header that the CDN adds to each request, rejecting requests without it. Use authenticated origin pulls or mutual TLS where the provider supports them, so the origin verifies the CDN's certificate. Keep the origin's hostname private, because public DNS records can reveal it. Rotate the secret header on a schedule and update the CDN and origin together.

## 96: How do you enforce HTTPS and HSTS at the edge?

Redirect plain HTTP to HTTPS at the edge so that the origin never serves unencrypted pages, and set a Strict-Transport-Security header with a long max-age. Add includeSubDomains and preload only after you have checked every subdomain and are sure HTTPS works everywhere, because preload is hard to undo. Use the edge to set the TLS minimum version and to manage certificates automatically. Test the redirect for POST requests and API clients, which should not break.

## 97: How do you serve a single page application with a fallback to index.html?

Route requests for real files, such as /assets/app.js, to the bucket or origin, and return index.html for any path that does not match a file so that the client-side router can handle it. Set index.html to a short TTL so new deploys take effect quickly, and version the other assets. Be careful that the fallback does not return 200 for missing API paths, because that hides errors and can break clients. Use a function or a custom error response rule to limit the fallback to page routes.

## 98: How do you set up multi-CDN failover with DNS health checks?

Run health checks from several regions against each CDN's hostname or a probe path, and let the DNS provider return the healthy CDN when the primary fails. Keep DNS TTLs low enough for a quick switch but not so low that resolvers constantly query, which costs money and can add latency. Make sure both CDNs have the same certificates, hostnames and origin access, and test the failover by disabling the primary in a controlled window. A failover that has never been exercised usually fails during the first real outage.

## 99: How do you model CDN bandwidth cost against origin egress?

Estimate requests and bytes per content type, then multiply by the CDN's price for transfer and requests, and separately estimate origin egress for misses. A higher hit ratio lowers origin costs but not CDN delivery costs, so compare the total for each path. Some providers charge differently for regions, and some object stores have no egress fees to the internet, which can change the answer. Revisit the model whenever traffic patterns or cache rules change.

## 100: How do you handle live video ingest and delivery at the edge?

Live video starts with an encoder pushing a stream to an ingest endpoint, which packages it into segments and a manifest. The delivery side caches segments for a few seconds to minutes and keeps manifests on very short TTLs, since they change every segment duration. The edge serves the playlist and segments to many viewers, and the origin handles only the ingest path and packaging. Plan for ingest redundancy, because a single failed encoder interrupts every viewer at once.

# Advanced Questions (101-150)

## 101: How does a CDN store objects internally across memory and disk?

Most CDN servers keep the hottest objects in RAM and store the larger, less popular ones on SSD or HDD in the same machine. A request first checks memory, then disk, and a hit on disk may promote the object back into memory. Small objects such as HTML and API responses benefit from memory, while large video and image files usually live on disk, where sequential reads are efficient. Capacity planning therefore depends on the object size distribution, not only on total bytes.

## 102: What is tiered caching and how does it reduce origin load?

Tiered caching adds a second layer of caches, often in a few regional hubs, between the many edge PoPs and the origin. When an edge misses, it asks the regional tier first, and only the regional tier's misses reach the origin. This collapses misses from many PoPs into fewer requests, so the origin sees a much smaller share of traffic on long-tail content. The trade-off is one extra hop on misses, and the design must respect cache-control rules at each tier.

## 103: How does consistent hashing decide which cache node holds an object?

Consistent hashing maps both cache keys and nodes onto a ring, so each key goes to the first node clockwise from its hash position. When a node joins or leaves, only the keys between it and its neighbor move, instead of nearly all keys as with simple modulo hashing. Virtual nodes spread the load more evenly when hardware differs. For CDNs this keeps the hit ratio stable during scaling events, which avoids sudden origin spikes.

## 104: How do eviction policies such as LRU and LFU affect a CDN?

LRU evicts the least recently used object, which works well for recency-driven traffic such as news. LFU evicts the least frequently used object, which protects popular content from being pushed out by a burst of one-time requests. Many CDN caches use approximations such as TinyLFU admission with LRU eviction. A scan of many unique URLs, such as a crawler, can flush useful content from LRU caches, so admission control matters.

## 105: How do you design for a thundering herd after a global purge?

A global purge makes every PoP miss at the same time, so the origin can receive a burst from all regions at once. Avoid broad purges and use tags or versioned URLs for most changes. When a purge is necessary, combine soft purge or stale serving with origin shielding and request coalescing, so that only one request per object reaches the origin. Rate limit the origin's refresh path and run the purge outside peak hours if the content allows it.

## 106: How does a purge become consistent across the fleet, and what are the failure modes?

The purge request is written to the provider's control plane, which distributes it to thousands of servers. Delivery is eventually consistent, so during propagation some servers serve old content, and a server that is down or partitioned may keep stale objects until it returns. Failure modes include purges that never reach a region, purges that succeed for one hostname but not another and purges that remove the wrong key because the cache key changed. Monitor by fetching the URL from many regions after each purge and alert when a copy is still stale.

## 107: How do TLS session resumption and OCSP stapling work at the edge?

Session resumption lets a returning client skip the full TLS handshake by reusing a session ticket or session ID, which cuts a round trip and some CPU. OCSP stapling lets the edge attach a signed certificate status response to the handshake, so the browser does not need to contact the certificate authority, which improves privacy and speed. Both are provided by most CDNs, but their security settings matter: ticket keys must be rotated regularly, and resumed sessions need forward secrecy. Verify that stapling is working with an external TLS checker after certificate renewals.

## 108: How do you manage certificates at scale with SNI?

Server Name Indication lets a single IP address serve many hostnames, each with its own certificate, because the client names the host in the first handshake message. A CDN with thousands of customer domains uses SNI to pick the right certificate per hostname. Automated issuance and renewal avoid outages from expired certificates, and certificate transparency logs help detect unauthorized issuance. Watch for clients that do not support SNI, which are rare today but still exist in some embedded systems.

## 109: How does HTTP/3 over QUIC change edge behavior?

HTTP/3 runs over QUIC, which uses UDP and builds encryption and streams into the transport layer. This removes TCP head-of-line blocking, so a lost packet delays only one stream, which helps mobile users on lossy networks. Connection migration lets a session survive a change of IP address, such as moving from Wi-Fi to cellular. Edge teams must check UDP reachability through corporate firewalls and fall back to HTTP/2 when needed.

## 110: How does anycast interact with TCP, and why can route changes break sessions?

With anycast, the same IP can be served by different PoPs, and a route change can move an established TCP connection to a PoP that has no state for it. The new PoP then resets the connection, which breaks long-lived sessions such as WebSockets or large uploads. Providers reduce this by keeping routes stable, by using consistent hashing across PoPs for sticky state and by making clients reconnect cleanly. Designs that need long sessions should tolerate reconnection rather than assume a fixed path.

## 111: How would you design a global e-commerce catalog cache with per-region pricing?

Split the page into a shared catalog part, such as product names, images and descriptions, which can be cached for a long time with tags, and a regional part, such as price, tax and stock, which needs shorter TTLs or a separate fetch. Put the region in the cache key or in a separate hostname or path, so prices never cross borders. Use tag purge for catalog updates and a fast price path for changes that must appear within seconds. Measure how often prices change and set TTLs from that data, not from a guess.

## 112: How would you design a video streaming CDN for a launch with one million concurrent viewers?

Start by estimating bitrate: one million viewers at 5 Mbps is about 5 Tbps of delivery, which needs many PoPs and multiple providers. Use a tiered cache so popular segments stay at the edge, and keep the origin and packager behind origin shielding so a launch does not pull every new segment from one place. Manifests and the first segments are the critical path, so pre-warm them and use request coalescing. Monitor rebuffering, bitrate switches and cache hit ratio per region, and keep a fallback rendition or provider ready in case of a regional failure.

## 113: How would you design a live event stream with low latency at the edge?

Low-latency live streaming uses short segments or chunked transfer, and players fetch partial segments as they are produced, so latency can drop to a few seconds. The edge must cache partial segments for a very short time and keep manifests current, which creates a high request rate on small objects. Ingest should be redundant, and the packager should run in more than one region so that a failure does not stop the stream. Latency goals trade against buffer size and cost, so test with real players on realistic networks.

## 114: How do you protect against cache poisoning through unkeyed headers?

Cache poisoning happens when an attacker sends a header that changes the response, such as X-Forwarded-Host, but that header is not part of the cache key, so the poisoned response is cached and served to everyone. Find these headers by checking which inputs the origin reads and which ones the cache key includes, then either strip them at the edge or add them to the key. Test with tools that vary headers and watch for reflected values in cached responses. Treat any header the origin reflects into HTML or redirects as a risk until proven otherwise.

## 115: How do you protect against request smuggling and host header attacks behind a CDN?

Request smuggling exploits disagreements between the CDN and the origin about where one HTTP request ends, usually through conflicting Content-Length and Transfer-Encoding headers. Use HTTP/2 end to end or normalize requests at the edge so the origin receives unambiguous messages. Host header attacks work when the origin trusts the Host header to build absolute URLs or reset-password links, so allowlist the expected hostnames at the origin. Keep CDN and origin software patched, since parsers differ in subtle ways.

## 116: How do you design layered DDoS defense across the network, transport and application?

The network layer handles volumetric floods that saturate bandwidth, and the CDN's large capacity and anycast spread absorb them. The transport layer handles SYN floods and malformed connections, and the provider's edge drops or challenges them before they consume origin resources. The application layer handles requests that look legitimate but are expensive, such as searches or logins, which need rate limits, challenges and caching. The origin should be hidden, and the design should assume that some traffic will reach it.

## 117: How do you handle a layer 7 HTTP flood that bypasses the cache?

An HTTP flood uses valid requests with random query strings or unique paths, so each one is a cache miss that reaches the origin. Stop it with a cache-key normalization rule that drops unknown parameters, a WAF rule that challenges requests missing from the normal path set and rate limits per client. For expensive endpoints, put a cheap precheck at the edge, such as a token or signature, so that unauthenticated requests never reach the database. Keep an incident playbook that lists the switch to challenge mode.

## 118: How do you rate limit by API key at the edge?

Identify the API key from a header, check its format at the edge and count requests per key over a window. Edge rate limiting is typically done with WAF rules, a managed rate limiting feature or a Durable Object that holds a counter per key. Reject invalid keys early so that they cost little, and return headers such as Retry-After so clients can back off. Decide whether limits apply per PoP or globally, because the answer determines how accurate the counts are.

## 119: How does a global rate limit work when counters are per PoP?

If each PoP counts requests independently, a client that spreads traffic across regions can exceed the global limit, because every PoP sees only a fraction. Global accuracy needs a shared counter, such as a Durable Object placed near the key, a regional store or an approximate method where each PoP syncs counts periodically. Each approach trades accuracy against latency and cost. Most products accept a small overshoot, and the design should state the maximum overshoot it allows.

## 120: How do you verify JWTs at the PoP without calling the origin?

Fetch the issuer's public keys once, cache them at the edge and verify the signature, expiry, audience and issuer on each request. Verification is CPU work with no network call, so it scales well and keeps unauthenticated requests off the origin. Cache the key set with a short TTL and refresh it on an unknown key ID, so rotations work without a deploy. Keep the token lifetime short because revocation is hard when checks happen at the edge.

## 121: How do you handle key rotation for signed URLs and JWTs?

Use a key identifier in each token or signature so that the verifier can pick the right key. During rotation, publish the new public key before any token is signed with it, keep the old key valid until every token signed with it has expired, and then remove it. For HMAC signed URLs, rotate the secret on a schedule and keep both secrets valid for a short overlap. Test the rotation in staging, because an edge cache of the old key set can cause failures after the switch.

```js
// Verify an HMAC-SHA256 signature with the Web Crypto API (available in Workers and Node.js 18+).
async function verify(secret, message, signatureHex) {
  const enc = new TextEncoder();
  const key = await crypto.subtle.importKey(
    "raw",
    enc.encode(secret),
    { name: "HMAC", hash: "SHA-256" },
    false,
    ["verify"],
  );
  const bytes = Uint8Array.from(
    signatureHex.match(/../g).map((h) => parseInt(h, 16)),
  );
  return crypto.subtle.verify("HMAC", key, bytes, enc.encode(message));
}
```

## 122: What are the failure modes of an edge function?

Edge functions can hit CPU or memory limits, time out, throw uncaught exceptions, exceed subrequest limits or read stale configuration from KV. A failure in a function on the request path can take down every route it covers, so a bug is often a full outage. Design fail-open or fail-closed behavior on purpose for each function, and keep the function small so that it is easy to reason about. Add a kill switch that lets you bypass the function without a deploy.

## 123: How do you test and observe edge functions in production?

Write unit tests with a runtime emulator such as Miniflare or the provider's local development tools, and run integration tests against a staging route. Use structured logs with request IDs, sample traces where the platform supports them and export metrics such as error rates and CPU time. Deploy with gradual rollout and compare error metrics before and after. Remember that logs from the edge can be delayed, so keep alerts on fast signals such as error ratios.

## 124: How do you architect multi-region writes with edge reads and eventual consistency?

Choose a home region for each entity so that writes for that entity go to one place, which avoids conflicts without global locks. Reads can come from the edge with a cache or a replicated store, and the application accepts that a read may lag the latest write by a known window. For actions that must be seen immediately, the client can read from the home region or use a version check. Write the consistency rules into the API contract so that product teams know what to expect.

## 125: How do you use Durable Objects for rate limiters, WebSocket rooms and counters?

A Durable Object is a good fit for a rate limiter for one key, because one instance holds the counter and serializes updates. For a chat room, one object per room accepts WebSocket connections and broadcasts messages without a shared database. For a counter, one object per counter gives strong consistency without locks in a database. Avoid routing all traffic to a single object, since each one has a throughput limit, and shard by key when volume is high.

## 126: How do you handle the consistency window of KV after a write?

KV writes can take up to about a minute to appear in every location, and negative lookups can be cached too, so a newly created key may look missing for a short time. Design writes so that readers tolerate old values, for example by storing a version and a timestamp in each value and having readers ignore values older than they expect. For a critical flag, write to a Durable Object or an origin database first and treat KV as a cache. Test the behavior with a delayed read in your test suite.

## 127: How does R2's lack of egress fees change architecture decisions?

When delivery bandwidth is the largest cost, serving large objects from R2 through the edge can cost much less than from a cloud storage service that charges for egress. This favors storing media and downloads in R2 and serving them through the CDN, while databases and compute stay where they are. The team still pays for operations, storage and any compute at the edge, so the total cost must be modeled. It also changes multi-cloud designs, because moving data between clouds still costs money even when serving to the internet is free.

## 128: How do you design an image pipeline with a CDN and cached derivatives?

Store originals in an object store, generate derivatives on demand at the edge or in a worker, and cache each derivative with a long TTL under a key that includes its size, format and quality. Use a signed transformation URL to limit variants and keep the cache bounded. Pre-generate the most common sizes at upload time so the first user does not wait. Handle uploads with a quarantine step that scans images before they become public.

## 129: How do you design a video-on-demand pipeline with transcoding, packaging and delivery?

Upload the source file to storage, transcode it into several resolutions and bitrates with a job queue, and package each output into HLS or DASH segments with manifests. Store the outputs as immutable objects with content hashes and serve them through the CDN with long TTLs, while manifests keep shorter TTLs. Keep the transcoding workers separate from the delivery path so that a spike in uploads does not affect playback. Store the source for reprocessing, and keep an audit trail for licensing.

## 130: How does adaptive bitrate delivery affect manifest caching?

The player downloads a master playlist that lists renditions, then fetches a media playlist for the chosen rendition, and these playlists refer to segments. The master playlist rarely changes and can be cached for minutes or hours. Media playlists change for live content and need short TTLs or no caching. Segments are immutable, so they can be cached for a long time, and the CDN benefits most from the segments that many players request at the same moment.

## 131: How do you set TTLs for HLS manifests compared with segments?

Segments are numbered and never change once written, so their TTL can be long, often hours or days. Live media playlists change every segment duration, so their TTL is at most a few seconds and sometimes zero. VOD playlists are static and can be cached like segments. Give each type its own cache behavior so that a rule for one does not accidentally apply to the other.

## 132: How do you handle origin failover mid-stream without playback errors?

Players request segments in order, so if the origin fails for one segment the player may stall or switch rendition. Keep two packagers or origins with identical segment names and timing, so a failover reads the same objects. Use origin groups with short timeouts and let the CDN retry the other origin for media requests. Test failover during playback in staging, because even a short gap can break a live stream if segment numbering differs.

## 133: How do you design multi-CDN traffic steering for latency and cost?

Measure latency and error rates per region and provider with real user monitoring, then choose the best CDN for each region using DNS or a traffic manager. Account for contract commitments and per-GB prices so the steering also controls cost. Keep the same certificates, origins and cache rules on each provider, and avoid mixing caches where possible, because each provider invalidates separately. Review the split monthly, since performance and prices change.

## 134: How do you use real user measurement (RUM) to choose a CDN?

RUM collects timings such as time to first byte, load time and errors from real browsers, grouped by country, network and provider. Compare the distributions, especially the 75th and 95th percentiles, rather than averages. Synthetic tests from fixed locations help catch regressions, but they miss the mix of devices and networks your users have. Use the data to decide where to add a provider or change a routing rule.

## 135: How do you handle an origin outage with serve-stale and a static fallback?

Set stale-if-error so the CDN keeps serving the last good copy for a defined time when the origin fails. For pages that must always render, publish a static fallback version of key pages to a bucket and have the CDN serve it on origin failure. This keeps the storefront or content readable while the team fixes the problem. Clearly tell users when content may be stale, and block writes that cannot be safely replayed.

## 136: How does the CDN influence SEO and crawling?

Search engines read the same headers as browsers, so a wrong status code or a redirect loop at the edge can remove pages from the index. Cache headers affect how quickly updated content is discovered, and a long TTL on a changed page can delay indexing. Canonical hostnames, HTTPS redirects and robots rules must be consistent at the edge. Monitor crawl errors and status codes in search console tools after each CDN change.

## 137: How do you handle data residency and GDPR at the edge?

Edge caching copies content to many countries, so cached personal data may leave the region where the law requires it to stay. Keep personal data out of shared caches, use private or no-store responses and route regulated data to in-region services. Logs may contain IP addresses, so set retention limits and mask fields before export. Document which edge features process personal data and sign the right contracts with the provider.

## 138: How do you personalize at the edge while keeping a high cache hit ratio?

Cache the shared page with a long TTL and insert personalization in a small, uncached fragment, loaded by the client or composed by an edge function. Use a segment cookie or a coarse attribute, such as a country or a plan tier, as a cache key dimension rather than a user ID. Limit the number of segments so that each one stays well cached. Measure the hit ratio after every personalization change, since a single new dimension can cut it sharply.

## 139: How do you design checkout pages so they bypass the cache safely?

Checkout pages depend on the user's cart, address and payment state, so they must never be stored in a shared cache. Route them to a separate path or hostname with Cache-Control private or no-store, and strip cookies only where you have confirmed they are not needed. Make sure that no part of the checkout is cached by a browser after logout. Test with two users in the same PoP to confirm that no data leaks between them.

## 140: How do you run cookie-based A/B tests without destroying the cache?

Assign each visitor to a variant with a cookie, but make the cache key include only the variant name and not the whole cookie. Let the edge serve the matching cached variant, so each variant gets its own cache entries with high hit ratios. Keep the number of variants small, because each one multiplies the cache space. Make sure the assignment cookie is set on the first response and that analytics uses the same value.

## 141: How do you design a multi-tenant SaaS on a CDN with per-tenant hostnames?

Map each tenant hostname to the tenant's configuration at the edge, so that the cache key includes the host and the same code serves every tenant. Use the host in the cache key for pages that differ per tenant, and use tenant-specific tags for purges. Isolate sensitive tenants with dedicated caching rules or private paths. Watch for cache growth, because thousands of tenants multiply the number of entries.

## 142: How do you handle custom domains and certificates for a SaaS product at the edge?

Tenants point a CNAME at the CDN, and the CDN issues a certificate for the custom hostname after it verifies domain control. The provider handles renewal, while your product checks ownership before accepting a domain and stores the mapping in a database. Keep the verification flow resilient, because DNS changes take time and certificate issuance can fail. Provide clear status to customers so they can fix misconfigured records.

## 143: How would you design a CDN strategy for a global e-commerce site on Black Friday?

Prepare weeks ahead by reviewing cache rules, raising origin capacity and load testing the checkout and search paths with realistic traffic. Pre-warm popular product pages and images, use tags for fast catalog updates and move price changes to a separate fast path. Put the checkout and cart on dedicated, rate-limited routes, and set WAF rules in log mode first to avoid blocking real buyers. Run a war room with dashboards for hit ratio, origin errors, latency and bot traffic, and keep a rollback plan for each change.

## 144: How would you design video delivery for a sports streaming platform?

The traffic is bursty: most viewers join within minutes of kickoff, so the design must handle a steep ramp. Use multi-CDN with real-time steering, pre-warm the first segments of each stream and keep manifests on short TTLs with request coalescing. Plan the ingest and packaging chain with redundant encoders and a backup origin, and test failover before the season begins. Measure rebuffering and bitrate quality per region so that the steering reacts to real experience, not only to health checks.

## 145: How would you design a global static site with edge functions and KV?

Host the built files in an object store or the CDN's asset service, with content hashes in file names and long TTLs for assets, and short TTLs for HTML. Use an edge function for redirects, headers and simple A/B tests, and read redirect maps and flags from KV, which is fast to read and easy to update. Accept that KV changes take about a minute to appear, and avoid relying on it for anything that must be immediate. Add a deploy process that purges HTML and checks that the new version is live in several regions.

## 146: How would you diagnose a sudden 30 percent drop in hit ratio in one region?

Start by checking whether the drop is limited to one PoP, one path group or one client type, using the analytics and cache status logs. Look for recent changes to cache rules, origin headers, cookies, query parameters or Vary settings, and check whether a new tracking parameter or bot traffic is creating unique keys. Compare origin request volume with the drop to confirm the cause, and check whether a regional provider incident is in progress. Fix the cause, then watch the hit ratio recover and write down what the change was.

## 147: How would you handle a purge that accidentally removed the wrong content?

Stop further purges and identify the scope, including which hostnames, paths or tags were affected and for how long. Because purged objects are gone, the origin serves the content next, so check that the origin is healthy and not overloaded by the refill. If the origin is correct, the content returns on the next requests, but every page that failed to load during the window was a lost visit that cannot be recovered. Afterwards, add a review step for broad purges, require paths or tags to be confirmed, and record the incident.

## 148: How would you build an origin protection and cost plan after a surprise bill?

Start with the logs to find which paths, hostnames and countries drove the bill, and whether the cause was high origin egress, a hit ratio drop, bot traffic or large unneeded objects. Lock the origin behind the CDN, cap the most expensive routes with rate limits and enable caching where it is safe. Set budget alerts on bandwidth and requests, and review the price model for each provider and region. Add a monthly cost review to the engineering process so the costs are visible before the next bill.

## 149: How would you migrate from one CDN to another with no downtime?

Inventory every rule, certificate, redirect, header and function on the old CDN, and rebuild them on the new one as code. Run both CDNs in parallel with the same origin, test each route, and compare responses byte for byte where it matters, including headers and status codes. Shift traffic gradually with weighted DNS and keep the old CDN ready for rollback until error and latency metrics are stable. Retire the old CDN only after cache purges, certificate renewals and monitoring have been verified on the new one.

## 150: How would you design a CDN for an API with WebSocket and long polling traffic?

Cache only the cacheable GET endpoints and send everything else to the origin with no caching, using a path-based behavior. WebSocket connections pass through the edge as upgrade requests, so confirm that the CDN supports them and set idle timeouts that match the application's ping interval. Long polling holds connections open, which uses more origin concurrency, so size the origin for many idle requests and set sensible timeouts. Route connections to a regional origin or a Durable Object to keep sessions consistent, and handle reconnection on the client.
