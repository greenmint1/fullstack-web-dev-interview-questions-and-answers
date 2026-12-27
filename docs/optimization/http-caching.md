# HTTP Caching Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions about HTTP caching: 50 easy, 50 moderate and 50 advanced. It covers Cache-Control and its directives, validators and conditional requests, shared and private caches, CDNs, service workers and browser caches. The answers follow RFC 9111 (HTTP Caching), with RFC 5861 for stale-while-revalidate and stale-if-error, RFC 8246 for immutable and RFC 9213 for CDN-Cache-Control. Code examples use Node.js with Express 5 and Fastify 5.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is HTTP caching?](#1-what-is-http-caching)
- [2: Which specification defines HTTP caching today?](#2-which-specification-defines-http-caching-today)
- [3: What is a private cache and what is a shared cache?](#3-what-is-a-private-cache-and-what-is-a-shared-cache)
- [4: What is the Cache-Control header?](#4-what-is-the-cache-control-header)
- [5: What does max-age mean?](#5-what-does-max-age-mean)
- [6: What is freshness and what is staleness?](#6-what-is-freshness-and-what-is-staleness)
- [7: What does no-cache mean in Cache-Control?](#7-what-does-no-cache-mean-in-cache-control)
- [8: What does no-store mean?](#8-what-does-no-store-mean)
- [9: What is the difference between no-cache and no-store?](#9-what-is-the-difference-between-no-cache-and-no-store)
- [10: What does private mean in Cache-Control?](#10-what-does-private-mean-in-cache-control)
- [11: What does public mean in Cache-Control?](#11-what-does-public-mean-in-cache-control)
- [12: What is an ETag?](#12-what-is-an-etag)
- [13: What is Last-Modified?](#13-what-is-last-modified)
- [14: What is a 304 Not Modified response?](#14-what-is-a-304-not-modified-response)
- [15: What is a conditional request?](#15-what-is-a-conditional-request)
- [16: What is the difference between a freshness check and a validation?](#16-what-is-the-difference-between-a-freshness-check-and-a-validation)
- [17: Why should you use long max-age values for hashed static files?](#17-why-should-you-use-long-max-age-values-for-hashed-static-files)
- [18: What is the immutable directive?](#18-what-is-the-immutable-directive)
- [19: Why should index.html not get a long max-age?](#19-why-should-indexhtml-not-get-a-long-max-age)
- [20: What is the Expires header?](#20-what-is-the-expires-header)
- [21: What is the Date header used for in caching?](#21-what-is-the-date-header-used-for-in-caching)
- [22: What is the Age header?](#22-what-is-the-age-header)
- [23: What does a browser do on a normal page reload?](#23-what-does-a-browser-do-on-a-normal-page-reload)
- [24: What is the difference between a cache miss and a stale hit?](#24-what-is-the-difference-between-a-cache-miss-and-a-stale-hit)
- [25: What is a heuristic freshness lifetime?](#25-what-is-a-heuristic-freshness-lifetime)
- [26: What is a CDN and how does HTTP caching affect it?](#26-what-is-a-cdn-and-how-does-http-caching-affect-it)
- [27: What is s-maxage?](#27-what-is-s-maxage)
- [28: What is the Vary header?](#28-what-is-the-vary-header)
- [29: What is a cache key?](#29-what-is-a-cache-key)
- [30: Are query strings part of the cache key?](#30-are-query-strings-part-of-the-cache-key)
- [31: Why do cookies make caching harder?](#31-why-do-cookies-make-caching-harder)
- [32: What is a Surrogate-Control header?](#32-what-is-a-surrogate-control-header)
- [33: What is CDN-Cache-Control?](#33-what-is-cdn-cache-control)
- [34: How do you purge a CDN cache?](#34-how-do-you-purge-a-cdn-cache)
- [35: What is a surrogate key or cache tag?](#35-what-is-a-surrogate-key-or-cache-tag)
- [36: What is the ETag strong versus weak form?](#36-what-is-the-etag-strong-versus-weak-form)
- [37: How does Express generate an ETag?](#37-how-does-express-generate-an-etag)
- [38: How do you check if a request is fresh in Express?](#38-how-do-you-check-if-a-request-is-fresh-in-express)
- [39: How do you add an ETag to a Fastify route?](#39-how-do-you-add-an-etag-to-a-fastify-route)
- [40: How do you set Cache-Control in Fastify?](#40-how-do-you-set-cache-control-in-fastify)
- [41: How do you serve static files with long caching in Fastify?](#41-how-do-you-serve-static-files-with-long-caching-in-fastify)
- [42: What does Last-Modified look like in Node.js?](#42-what-does-last-modified-look-like-in-nodejs)
- [43: What is the difference between If-None-Match and If-Modified-Since?](#43-what-is-the-difference-between-if-none-match-and-if-modified-since)
- [44: What are If-Match and If-Unmodified-Since used for?](#44-what-are-if-match-and-if-unmodified-since-used-for)
- [45: Does a POST response get cached?](#45-does-a-post-response-get-cached)
- [46: What happens to the cache when a request has an Authorization header?](#46-what-happens-to-the-cache-when-a-request-has-an-authorization-header)
- [47: What is the Pragma header?](#47-what-is-the-pragma-header)
- [48: How do you stop all caching for one response in Express?](#48-how-do-you-stop-all-caching-for-one-response-in-express)
- [49: What is the Vary header for Accept-Language?](#49-what-is-the-vary-header-for-accept-language)
- [50: How does caching relate to the browser back and forward buttons?](#50-how-does-caching-relate-to-the-browser-back-and-forward-buttons)

### Moderate Questions (51-100)

- [51: What does stale-while-revalidate do?](#51-what-does-stale-while-revalidate-do)
- [52: What does stale-if-error do?](#52-what-does-stale-if-error-do)
- [53: What is the difference between stale-while-revalidate and stale-if-error?](#53-what-is-the-difference-between-stale-while-revalidate-and-stale-if-error)
- [54: How do you emulate stale-while-revalidate in Express without a CDN?](#54-how-do-you-emulate-stale-while-revalidate-in-express-without-a-cdn)
- [55: What does must-revalidate do?](#55-what-does-must-revalidate-do)
- [56: What does proxy-revalidate do?](#56-what-does-proxy-revalidate-do)
- [57: What is a request with only-if-cached?](#57-what-is-a-request-with-only-if-cached)
- [58: Which status codes are cacheable by default?](#58-which-status-codes-are-cacheable-by-default)
- [59: Why do 301 redirects get cached so hard?](#59-why-do-301-redirects-get-cached-so-hard)
- [60: How do you cache a 404 response safely?](#60-how-do-you-cache-a-404-response-safely)
- [61: What is cache busting?](#61-what-is-cache-busting)
- [62: Why is a query string version like app.js?v=2 weaker than a hashed file name?](#62-why-is-a-query-string-version-like-appjsv2-weaker-than-a-hashed-file-name)
- [63: How do you purge a browser cache for one URL?](#63-how-do-you-purge-a-browser-cache-for-one-url)
- [64: What does Clear-Site-Data do?](#64-what-does-clear-site-data-do)
- [65: What is the Cache-Status header?](#65-what-is-the-cache-status-header)
- [66: What is the X-Cache header?](#66-what-is-the-x-cache-header)
- [67: How do you check whether a URL is cached with curl?](#67-how-do-you-check-whether-a-url-is-cached-with-curl)
- [68: What is the Surrogate-Key header for in a single origin setup?](#68-what-is-the-surrogate-key-header-for-in-a-single-origin-setup)
- [69: How does a 304 response update the cache?](#69-how-does-a-304-response-update-the-cache)
- [70: Why should you not send a 304 with a body?](#70-why-should-you-not-send-a-304-with-a-body)
- [71: Why does a CDN sometimes ignore your Cache-Control header?](#71-why-does-a-cdn-sometimes-ignore-your-cache-control-header)
- [72: What does the private directive do to a CDN?](#72-what-does-the-private-directive-do-to-a-cdn)
- [73: How do you cache an API response in a browser and a CDN with different lifetimes?](#73-how-do-you-cache-an-api-response-in-a-browser-and-a-cdn-with-different-lifetimes)
- [74: What is origin shield?](#74-what-is-origin-shield)
- [75: How do stale responses affect the freshness of a CDN after a deploy?](#75-how-do-stale-responses-affect-the-freshness-of-a-cdn-after-a-deploy)
- [76: How does a service worker caching layer differ from the HTTP cache?](#76-how-does-a-service-worker-caching-layer-differ-from-the-http-cache)
- [77: Does a service worker bypass the HTTP cache?](#77-does-a-service-worker-bypass-the-http-cache)
- [78: How do you write a cache-first fetch handler?](#78-how-do-you-write-a-cache-first-fetch-handler)
- [79: How do you write a network-first fetch handler?](#79-how-do-you-write-a-network-first-fetch-handler)
- [80: How do you write stale-while-revalidate in a service worker?](#80-how-do-you-write-stale-while-revalidate-in-a-service-worker)
- [81: Why must you clone a response before putting it in the cache?](#81-why-must-you-clone-a-response-before-putting-it-in-the-cache)
- [82: What is precaching in a service worker?](#82-what-is-precaching-in-a-service-worker)
- [83: How do you remove old caches in a service worker?](#83-how-do-you-remove-old-caches-in-a-service-worker)
- [84: Why does a new service worker sometimes not take effect right away?](#84-why-does-a-new-service-worker-sometimes-not-take-effect-right-away)
- [85: How often does the browser check for a service worker update?](#85-how-often-does-the-browser-check-for-a-service-worker-update)
- [86: What does updateViaCache do?](#86-what-does-updateviacache-do)
- [87: How much data can Cache Storage hold?](#87-how-much-data-can-cache-storage-hold)
- [88: How do you hash a response body to create an ETag in Node.js?](#88-how-do-you-hash-a-response-body-to-create-an-etag-in-nodejs)
- [89: Why does compression change the ETag?](#89-why-does-compression-change-the-etag)
- [90: How do you handle a conditional request after an ETag change from a proxy?](#90-how-do-you-handle-a-conditional-request-after-an-etag-change-from-a-proxy)
- [91: What is a cache-bypass in a development setup?](#91-what-is-a-cache-bypass-in-a-development-setup)
- [92: How do you cache a range request for video?](#92-how-do-you-cache-a-range-request-for-video)
- [93: Why should a GET endpoint that takes a large body not be cached?](#93-why-should-a-get-endpoint-that-takes-a-large-body-not-be-cached)
- [94: How does cookie based personalization interact with the cache key on a CDN?](#94-how-does-cookie-based-personalization-interact-with-the-cache-key-on-a-cdn)
- [95: What is the Cache-Control header for a user profile API that is read often?](#95-what-is-the-cache-control-header-for-a-user-profile-api-that-is-read-often)
- [96: How do you use fetch with an HTTP cache mode in the browser?](#96-how-do-you-use-fetch-with-an-http-cache-mode-in-the-browser)
- [97: What is bfcache and how do HTTP headers affect it?](#97-what-is-bfcache-and-how-do-http-headers-affect-it)
- [98: How do you tell whether a page was restored from bfcache?](#98-how-do-you-tell-whether-a-page-was-restored-from-bfcache)
- [99: How should a CDN cache a JSON API response that varies by Accept header?](#99-how-should-a-cdn-cache-a-json-api-response-that-varies-by-accept-header)
- [100: Why does Cache-Control private with a CDN not protect against an incorrect cache key?](#100-why-does-cache-control-private-with-a-cdn-not-protect-against-an-incorrect-cache-key)

### Advanced Questions (101-150)

- [101: How does RFC 9111 decide whether a stored response is fresh?](#101-how-does-rfc-9111-decide-whether-a-stored-response-is-fresh)
- [102: Why does Age matter when a CDN sits between the origin and the browser?](#102-why-does-age-matter-when-a-cdn-sits-between-the-origin-and-the-browser)
- [103: What is the risk of Date header clock skew between servers?](#103-what-is-the-risk-of-date-header-clock-skew-between-servers)
- [104: How do ETags behave across several app instances?](#104-how-do-etags-behave-across-several-app-instances)
- [105: What is the difference between a strong comparison and a weak comparison for ETags?](#105-what-is-the-difference-between-a-strong-comparison-and-a-weak-comparison-for-etags)
- [106: When does Last-Modified lose to an ETag?](#106-when-does-last-modified-lose-to-an-etag)
- [107: What is a Vary explosion and how do you avoid it?](#107-what-is-a-vary-explosion-and-how-do-you-avoid-it)
- [108: What is an unkeyed input in web cache poisoning?](#108-what-is-an-unkeyed-input-in-web-cache-poisoning)
- [109: How do you protect against web cache deception?](#109-how-do-you-protect-against-web-cache-deception)
- [110: What is Set-Cookie and why must shared caches avoid storing it?](#110-what-is-set-cookie-and-why-must-shared-caches-avoid-storing-it)
- [111: How do you use Cache-Control for a server-rendered HTML page that has both a shared shell and personal data?](#111-how-do-you-use-cache-control-for-a-server-rendered-html-page-that-has-both-a-shared-shell-and-personal-data)
- [112: What does a tiered cache mean?](#112-what-does-a-tiered-cache-mean)
- [113: How does request collapsing at the edge work?](#113-how-does-request-collapsing-at-the-edge-work)
- [114: What is a purge race condition?](#114-what-is-a-purge-race-condition)
- [115: What is soft purge?](#115-what-is-soft-purge)
- [116: How do you avoid a revalidation storm after a TTL expires on a popular object?](#116-how-do-you-avoid-a-revalidation-storm-after-a-ttl-expires-on-a-popular-object)
- [117: How do you test a caching policy before shipping it?](#117-how-do-you-test-a-caching-policy-before-shipping-it)
- [118: What is a cache deception risk with query parameters?](#118-what-is-a-cache-deception-risk-with-query-parameters)
- [119: What happens when HTTP cache and service worker cache both hold the same resource?](#119-what-happens-when-http-cache-and-service-worker-cache-both-hold-the-same-resource)
- [120: How do you invalidate a service worker cache and the HTTP cache together after a release?](#120-how-do-you-invalidate-a-service-worker-cache-and-the-http-cache-together-after-a-release)
- [121: How do you cache server-side rendered pages in Next.js with an HTTP cache?](#121-how-do-you-cache-server-side-rendered-pages-in-nextjs-with-an-http-cache)
- [122: What is early hints and how does it relate to caching?](#122-what-is-early-hints-and-how-does-it-relate-to-caching)
- [123: How do you measure the effect of HTTP caching in production?](#123-how-do-you-measure-the-effect-of-http-caching-in-production)
- [124: How does caching change under HTTP/2 and HTTP/3?](#124-how-does-caching-change-under-http2-and-http3)
- [125: What is the risk of an ETag made from a database auto-increment ID alone?](#125-what-is-the-risk-of-an-etag-made-from-a-database-auto-increment-id-alone)
- [126: Why does Vary: Origin matter when your API supports CORS?](#126-why-does-vary-origin-matter-when-your-api-supports-cors)
- [127: What does res.vary do in Express?](#127-what-does-resvary-do-in-express)
- [128: How do HEAD requests interact with caching?](#128-how-do-head-requests-interact-with-caching)
- [129: How should you design a per-route cache policy in an Express app?](#129-how-should-you-design-a-per-route-cache-policy-in-an-express-app)
- [130: How do you set a per-route policy in Fastify?](#130-how-do-you-set-a-per-route-policy-in-fastify)
- [131: How do you migrate from Expires to Cache-Control on a large site?](#131-how-do-you-migrate-from-expires-to-cache-control-on-a-large-site)
- [132: How does a stale error response get served with stale-if-error during an outage?](#132-how-does-a-stale-error-response-get-served-with-stale-if-error-during-an-outage)
- [133: How do you choose between tag-based purge and versioned keys?](#133-how-do-you-choose-between-tag-based-purge-and-versioned-keys)
- [134: How should a cache layer decide what to cache for an API with rate limits?](#134-how-should-a-cache-layer-decide-what-to-cache-for-an-api-with-rate-limits)
- [135: What is the risk of caching a 500 response?](#135-what-is-the-risk-of-caching-a-500-response)
- [136: How do you handle a cache when the origin changes a resource's meaning but not its URL?](#136-how-do-you-handle-a-cache-when-the-origin-changes-a-resources-meaning-but-not-its-url)
- [137: How does caching work with a reverse proxy like nginx in front of Node.js?](#137-how-does-caching-work-with-a-reverse-proxy-like-nginx-in-front-of-nodejs)
- [138: Why should a proxy-level cache not ignore Set-Cookie without thinking?](#138-why-should-a-proxy-level-cache-not-ignore-set-cookie-without-thinking)
- [139: How does a cache help with a slow origin that responds with large files?](#139-how-does-a-cache-help-with-a-slow-origin-that-responds-with-large-files)
- [140: What is a cache-aware load balancer?](#140-what-is-a-cache-aware-load-balancer)
- [141: How do you handle HTTP caching for a global app with users in several regions?](#141-how-do-you-handle-http-caching-for-a-global-app-with-users-in-several-regions)
- [142: What is an edge-side rule and why would you use one?](#142-what-is-an-edge-side-rule-and-why-would-you-use-one)
- [143: How do you handle cache headers for a file that changes with the same name?](#143-how-do-you-handle-cache-headers-for-a-file-that-changes-with-the-same-name)
- [144: What is the difference between no-cache with ETag and max-age=0?](#144-what-is-the-difference-between-no-cache-with-etag-and-max-age0)
- [145: How can a cache cause a bug during a rolling deploy?](#145-how-can-a-cache-cause-a-bug-during-a-rolling-deploy)
- [146: How do you debug a stale page that users keep seeing?](#146-how-do-you-debug-a-stale-page-that-users-keep-seeing)
- [147: What are the trade-offs of caching at the CDN versus the browser?](#147-what-are-the-trade-offs-of-caching-at-the-cdn-versus-the-browser)
- [148: How do you cache for a product page that has price, stock and reviews with different freshness needs?](#148-how-do-you-cache-for-a-product-page-that-has-price-stock-and-reviews-with-different-freshness-needs)
- [149: How would you design HTTP caching for an API that returns user-specific and shared data in one response?](#149-how-would-you-design-http-caching-for-an-api-that-returns-user-specific-and-shared-data-in-one-response)
- [150: How would you explain HTTP caching strategy to a team that is new to it?](#150-how-would-you-explain-http-caching-strategy-to-a-team-that-is-new-to-it)

---

# Easy Questions (1-50)

## 1: What is HTTP caching?

HTTP caching is the reuse of a response to an earlier request so the browser, a proxy or a CDN does not have to ask the origin server again. The server controls this with response headers such as `Cache-Control`, `ETag` and `Last-Modified`. A cache hit saves a network round trip, and a fast cache hit also saves server work and bandwidth.

## 2: Which specification defines HTTP caching today?

RFC 9111, "HTTP Caching", published in June 2022. It replaces RFC 7234 and works with the HTTP semantics in RFC 9110. Other related specs add directives on top of it, such as RFC 5861 for `stale-while-revalidate` and `stale-if-error`, and RFC 9213 for `CDN-Cache-Control`.

## 3: What is a private cache and what is a shared cache?

A private cache belongs to one user, such as the browser cache. A shared cache serves many users, such as a corporate proxy, a reverse proxy or a CDN edge. The difference matters because a shared cache must not store a response meant for one user and send it to another.

## 4: What is the Cache-Control header?

It is the main header for controlling caching. The server sends it in a response to set rules, and clients can send it in a request to ask for specific behavior. A response can contain several comma-separated directives:

```http
Cache-Control: public, max-age=3600, must-revalidate
```

## 5: What does max-age mean?

`max-age=<seconds>` sets how long a response counts as fresh after it was generated. While it is fresh, a cache can reuse it without contacting the origin. After that time the response is stale, and the cache must revalidate it before using it again.

## 6: What is freshness and what is staleness?

A stored response is fresh while its age is less than its freshness lifetime. The age is how long it has been since the origin created the response. Once the age passes the lifetime, the response is stale. A stale response is not thrown away, because the cache can still revalidate it with a conditional request.

## 7: What does no-cache mean in Cache-Control?

Despite the name, `no-cache` does not mean "do not store". It means the cache may store the response, but it must send it to the origin for revalidation before each reuse. The origin can answer with a `304 Not Modified` and the cache then uses its stored copy.

## 8: What does no-store mean?

`no-store` tells caches not to keep any copy of the response. This is the directive to use for sensitive data, such as a bank balance or a page with personal details. Browsers also use it to decide whether a page can be kept in the back/forward cache.

```js
app.get("/account", (req, res) => {
  res.set("Cache-Control", "no-store");
  res.json({ balance: 120.5 });
});
```

## 9: What is the difference between no-cache and no-store?

`no-store` means no copy may be kept anywhere. `no-cache` means a copy may be kept, but it must be checked with the origin before it is reused. Use `no-store` for secrets and `no-cache` when you want the freshest data but still want the 304 savings from validators.

## 10: What does private mean in Cache-Control?

`private` says that only a private cache, such as a browser, may store the response. Shared caches such as CDNs must not store it. Use it for responses that depend on the logged-in user, like a profile page.

```http
Cache-Control: private, max-age=60
```

## 11: What does public mean in Cache-Control?

`public` allows shared caches to store the response when the request had an `Authorization` header. Without it, a shared cache may not store such a response unless the response also has `must-revalidate` or `s-maxage`. For a request without credentials, a plain `max-age` already allows shared storage, so `public` is often optional.

## 12: What is an ETag?

An ETag is a validator, an opaque string the server sets to identify one version of a resource. The client stores it and sends it back in `If-None-Match`. If the current version still has the same ETag, the server replies `304 Not Modified` with no body.

```http
HTTP/1.1 200 OK
ETag: "5d8c72a5edda8"
Cache-Control: no-cache
```

## 13: What is Last-Modified?

`Last-Modified` is a date-based validator that says when the resource last changed. The client sends the value back in `If-Modified-Since`. The server replies `304` if the resource has not changed since that time. Its precision is one second, so it is less exact than an ETag.

## 14: What is a 304 Not Modified response?

It is the server's reply to a conditional request that says the stored copy is still valid. The body is empty. The response still carries headers such as `ETag`, `Cache-Control` and `Date`, which the cache uses to update the stored entry. It saves bandwidth but still costs one round trip.

## 15: What is a conditional request?

A conditional request includes a validator header such as `If-None-Match` or `If-Modified-Since`. The server checks the condition and either sends the full response or a short answer like `304`. Conditional requests let a cache check freshness without downloading the body again.

## 16: What is the difference between a freshness check and a validation?

A freshness check happens with no network request. The cache compares the age with the freshness lifetime and reuses the response if it is still fresh. A validation sends a request to the origin with a validator header, and the origin decides whether the stored copy is still good.

## 17: Why should you use long max-age values for hashed static files?

A file name with a content hash, such as `app.3f9c2b.js`, changes whenever its content changes. The old URL never needs to be refreshed, so it can be cached for a year. This removes repeated requests for the same file and keeps users on the right version.

```js
import express from "express";

const app = express();
app.use(
  "/assets",
  express.static("dist/assets", {
    maxAge: "1y",
    immutable: true,
  }),
);
```

## 18: What is the immutable directive?

`immutable` tells the cache that the response will not change during its freshness lifetime. The browser then does not revalidate it, even when the user presses reload. Use it only for URLs whose content never changes, such as hashed bundle names.

```http
Cache-Control: public, max-age=31536000, immutable
```

## 19: Why should index.html not get a long max-age?

The HTML file is the entry point that names the hashed bundles. If it is cached for a year, users keep an old HTML page that points to old bundles, and they may miss new releases. Keep HTML on `no-cache` or a short `max-age` and let the hashed assets carry the long cache time.

## 20: What is the Expires header?

`Expires` is an older way to give an absolute time when a response becomes stale. It uses a date string, so clock skew between the server and the cache can make it wrong. When both `Expires` and `Cache-Control: max-age` are present, `max-age` wins. New code should set `Cache-Control` and can drop `Expires`.

## 21: What is the Date header used for in caching?

The origin sets `Date` to when it generated the response. A cache uses it with `Age` and the `Expires` header to compute how old a response is. A clock that is far off can cause wrong freshness, so servers should keep their clocks synced with NTP.

## 22: What is the Age header?

`Age` tells how many seconds a response has been sitting in a cache since the origin generated it. A CDN usually adds it. A client can compare it with `max-age` to see how much freshness is left. An `Age` value larger than the freshness lifetime means the response is already stale.

```http
HTTP/1.1 200 OK
Cache-Control: public, max-age=600
Age: 245
```

## 23: What does a browser do on a normal page reload?

A normal reload revalidates the main resource with the server using conditional requests. Sub-resources with a fresh `max-age` are usually served from the cache without a request. A hard reload, which some browsers call Shift+Reload or Cmd+Shift+R, sends `Cache-Control: no-cache` and forces a full refetch.

## 24: What is the difference between a cache miss and a stale hit?

A miss means the cache has no usable copy, so it must fetch from the origin and get a full `200` response. A stale hit means the cache has a copy, but it is stale, so it must revalidate it. A revalidation that ends in `304` is still cheaper than a miss because no body is sent.

## 25: What is a heuristic freshness lifetime?

When a response has no explicit freshness information, a cache may guess a lifetime. RFC 9111 allows this. Many caches use about 10 percent of the time since `Last-Modified`. Heuristic caching can surprise developers, so set `Cache-Control` explicitly on responses that must be fresh or must not be stored.

## 26: What is a CDN and how does HTTP caching affect it?

A content delivery network runs edge servers around the world. Each edge is a shared cache that stores responses close to users. The CDN decides what to store and for how long mostly from the `Cache-Control` headers the origin sends. Good headers mean more hits at the edge and fewer requests reaching the origin.

## 27: What is s-maxage?

`s-maxage=<seconds>` sets a freshness lifetime for shared caches only. It overrides `max-age` in shared caches, but browsers ignore it. A common pattern is a short browser lifetime with a longer edge lifetime.

```http
Cache-Control: public, max-age=60, s-maxage=3600
```

## 28: What is the Vary header?

`Vary` lists request headers that the response depends on. A cache may only reuse the stored response for a new request if those headers match the old request. For example, `Vary: Accept-Encoding` keeps gzip and Brotli copies apart.

```http
Vary: Accept-Encoding
```

## 29: What is a cache key?

The cache key is the value a cache uses to find a stored response. By default it is the method and the full URL. Some caches add headers from `Vary`, and CDNs let you add or remove parts such as query strings or cookies. A key that is too broad can mix up users, and a key that is too narrow lowers the hit ratio.

## 30: Are query strings part of the cache key?

Usually yes. `/products?page=2` and `/products?page=3` are two different cache entries. Many CDNs let you ignore query parameters that do not change the response, such as tracking tags, so that they do not split the cache.

## 31: Why do cookies make caching harder?

A shared cache that uses cookies as part of the key stores one copy per cookie value, which hurts the hit ratio. Responses that depend on cookies should use `private` or send `Vary: Cookie`. Many CDNs strip cookies from the cache key for static files so that a logged-in user does not stop the cache from working.

## 32: What is a Surrogate-Control header?

`Surrogate-Control` is a header that some CDNs and reverse proxies read to set edge caching rules. The origin can send a longer edge lifetime here while browsers still see the normal `Cache-Control`. It is not part of RFC 9111. Vendors such as Akamai and Fastly support it, and the CDN removes it before the response reaches the client.

```http
Cache-Control: public, max-age=60
Surrogate-Control: max-age=86400
```

## 33: What is CDN-Cache-Control?

`CDN-Cache-Control` is defined in RFC 9213, "Targeted HTTP Cache Control". It sets caching rules for CDNs only and leaves `Cache-Control` for browsers and other caches. A CDN that supports it uses it instead of `Cache-Control` and `s-maxage`. Targeted fields can also be vendor specific, such as `Cloudflare-CDN-Cache-Control`.

```http
Cache-Control: no-cache
CDN-Cache-Control: max-age=3600
```

## 34: How do you purge a CDN cache?

Purging removes stored copies from the CDN edges before their TTL ends. Most CDNs offer purge by URL, by prefix, by cache tag or surrogate key, or the whole zone. A purge is an API call to the CDN, and it takes time to spread across all edges, so it is not instant everywhere.

## 35: What is a surrogate key or cache tag?

A surrogate key is a label the origin attaches to a response, such as `product-42`. Later, a purge by that key removes every cached response that carries it. Fastly uses the `Surrogate-Key` header and Cloudflare uses `Cache-Tag`. This lets you purge a product page, its API and its list pages in one call.

```js
app.get("/products/:id", (req, res) => {
  res.set("Cache-Control", "public, s-maxage=3600");
  res.set("Surrogate-Key", `product-${req.params.id} catalog`);
  res.json({ id: req.params.id });
});
```

## 36: What is the ETag strong versus weak form?

A strong ETag, such as `"abc"`, means the bytes are identical. A weak ETag, written `W/"abc"`, means the content is semantically equivalent, for example a page with a different whitespace. Weak validators are fine for `If-None-Match` checks. Byte-range and `If-Match` checks need strong ETags.

## 37: How does Express generate an ETag?

By default, Express 5 creates a weak ETag for the body of `res.send()` and `res.json()` responses. When the request has a matching `If-None-Match` header and the method is GET or HEAD, Express sends `304` automatically. You can change the algorithm with the `etag` setting on the app.

```js
import express from "express";

const app = express();
app.set("etag", "strong"); // or 'weak', or false to turn it off

app.get("/status", (req, res) => {
  res.json({ ok: true });
});
```

## 38: How do you check if a request is fresh in Express?

`req.fresh` is true when the request's conditional headers match the response headers that are already set on `res`, such as `ETag` or `Last-Modified`. You can use it to send a `304` yourself. The `res.send()` method does the same check for you.

```js
app.get("/report", (req, res) => {
  const updatedAt = new Date("2026-12-01T10:00:00Z");
  res.set("Last-Modified", updatedAt.toUTCString());
  res.set("Cache-Control", "no-cache");
  if (req.fresh) {
    return res.status(304).end();
  }
  res.json({ rows: [] });
});
```

## 39: How do you add an ETag to a Fastify route?

Fastify does not add ETags to route responses on its own. Install the `@fastify/etag` plugin. It creates ETags for responses and sends `304` when `If-None-Match` matches. The `weak` option defaults to false, and `replyWith304: false` turns off the 304 shortcut.

```js
import Fastify from "fastify";
import etag from "@fastify/etag";

const app = Fastify();
await app.register(etag);

app.get("/status", async () => ({ ok: true }));
```

## 40: How do you set Cache-Control in Fastify?

Use `reply.header()` in the handler, or set a default in a hook. The header name is case-insensitive, so `cache-control` works too.

```js
app.get("/countries", async (request, reply) => {
  reply.header("Cache-Control", "public, max-age=300");
  return [{ code: "GE", name: "Georgia" }];
});
```

## 41: How do you serve static files with long caching in Fastify?

The `@fastify/static` plugin has `maxAge`, `immutable` and `cacheControl` options. The `maxAge` value is in milliseconds, and `immutable` adds the `immutable` directive. Pair this with hashed file names.

```js
import fastifyStatic from "@fastify/static";

await app.register(fastifyStatic, {
  root: new URL("./dist/assets", import.meta.url).pathname,
  prefix: "/assets/",
  maxAge: 31536000 * 1000,
  immutable: true,
});
```

## 42: What does Last-Modified look like in Node.js?

Use a `Date` object and `toUTCString()`, because HTTP dates use the RFC 7231 format. The value must be in GMT. Express `res.sendFile()` sets `Last-Modified` from the file's mtime for you.

```js
res.set("Last-Modified", new Date(record.updatedAt).toUTCString());
```

## 43: What is the difference between If-None-Match and If-Modified-Since?

`If-None-Match` checks an ETag, and it is the stronger check. `If-Modified-Since` checks a date. When a request has both headers, the server should use `If-None-Match` and ignore `If-Modified-Since`. Modern servers send both so older clients still get a useful answer.

## 44: What are If-Match and If-Unmodified-Since used for?

They protect updates from lost-update conflicts. A client sends `If-Match` with the ETag it last read. If the current ETag differs, the server replies `412 Precondition Failed` and does not change the resource. This is often used for `PUT` and `PATCH`.

```js
app.put("/notes/:id", (req, res) => {
  const current = getNote(req.params.id); // your data access
  if (req.get("If-Match") !== current.etag) {
    return res.status(412).end();
  }
  // apply the update
  res.status(204).end();
});
```

## 45: Does a POST response get cached?

Generally no. Caches store responses to `GET` and, less often, `HEAD`. A `POST` response is not stored unless the response has explicit freshness information and a `Content-Location` matching the target, which is rare. Do not depend on caching for write requests.

## 46: What happens to the cache when a request has an Authorization header?

Shared caches must not reuse a response for a request that has `Authorization` unless the response has `public`, `must-revalidate` or `s-maxage`. This stops one user's data from leaking to another user through a shared cache. Private caches such as browsers can still store it.

## 47: What is the Pragma header?

`Pragma: no-cache` is an HTTP/1.0 header. Some clients still send it. RFC 9111 says caches should treat it as `Cache-Control: no-cache` in requests when no `Cache-Control` is present. Set `Cache-Control` on responses and do not rely on `Pragma`.

## 48: How do you stop all caching for one response in Express?

Set `Cache-Control: no-store` and also remove validators such as `ETag` and `Last-Modified` if they should not be sent. Express sends an `ETag` by default for `res.send()`, so turn it off for that response or use `no-store` so caches do not keep it.

```js
app.get("/session", (req, res) => {
  res.set("Cache-Control", "no-store");
  res.removeHeader("ETag");
  res.json({ user: req.user?.id ?? null });
});
```

## 49: What is the Vary header for Accept-Language?

When a page returns a different language based on `Accept-Language`, the response must include `Vary: Accept-Language`. Without it a shared cache may send French content to an English reader. Add only the headers the response truly uses, because each one splits the cache.

## 50: How does caching relate to the browser back and forward buttons?

Browsers keep a back/forward cache, called bfcache, that stores the full page state in memory. Pages with `Cache-Control: no-store` are usually not kept there. This is why a page with sensitive data may reload from the network when the user goes back. Avoid `unload` handlers, because they can block bfcache eligibility.

# Moderate Questions (51-100)

## 51: What does stale-while-revalidate do?

It is defined in RFC 5861. The directive lets a cache serve a stale response for a set number of seconds while it fetches a fresh copy in the background. The user gets a fast answer and the next request gets the new data.

```http
Cache-Control: max-age=60, stale-while-revalidate=300
```

## 52: What does stale-if-error do?

It is also defined in RFC 5861. It lets a cache serve a stale response when the origin returns an error or cannot be reached, for a set number of seconds after the response went stale. It keeps a site up during a short backend outage.

```http
Cache-Control: max-age=60, stale-if-error=86400
```

## 53: What is the difference between stale-while-revalidate and stale-if-error?

`stale-while-revalidate` is about speed. It serves stale data at once and refreshes in the background, so it applies on a normal request. `stale-if-error` is about availability. It only serves stale data when the origin fails. You can use both on the same response.

## 54: How do you emulate stale-while-revalidate in Express without a CDN?

Keep an in-memory or Redis copy with a soft expiry and a hard expiry. After the soft expiry, return the old value and start one background refresh. Guard the refresh so only one runs at a time. This matters only when the HTTP cache does not do it for you.

```js
const cache = new Map();

async function cachedFetch(key, ttlMs, staleMs, load) {
  const now = Date.now();
  const hit = cache.get(key);
  if (hit && now < hit.softExpiry) return hit.value;
  if (hit && now < hit.hardExpiry) {
    if (!hit.refreshing) {
      hit.refreshing = true;
      load()
        .then((value) => cache.set(key, mk(value)))
        .catch(() => {
          hit.refreshing = false;
        });
    }
    return hit.value;
  }
  const value = await load();
  cache.set(key, mk(value));
  return value;

  function mk(value) {
    return {
      value,
      softExpiry: Date.now() + ttlMs,
      hardExpiry: Date.now() + ttlMs + staleMs,
      refreshing: false,
    };
  }
}
```

## 55: What does must-revalidate do?

`must-revalidate` says that once a response is stale, a cache must not reuse it without checking with the origin. If the origin cannot be reached, the cache must return a `504 Gateway Timeout` instead of stale data. It stops a cache from ignoring the freshness rules during an outage.

## 56: What does proxy-revalidate do?

It works like `must-revalidate` but only for shared caches. A private cache such as a browser may still use the stale copy when it is disconnected. Use it when the shared cache must always check with the origin.

## 57: What is a request with only-if-cached?

A client sends `Cache-Control: only-if-cached` to ask a cache for a stored copy only. If the cache does not have one, it returns `504` and does not contact the origin. Service workers and offline tools use this idea, though many apps handle it in code instead.

## 58: Which status codes are cacheable by default?

RFC 9111 says some status codes are heuristically cacheable, which means a cache may store them even without explicit freshness. These include `200`, `203`, `204`, `206`, `300`, `301`, `308`, `404`, `405`, `410`, `414` and `501`. A `302` or `307` is not cached unless it has explicit freshness. Always set `Cache-Control` for error responses so caches do not guess.

## 59: Why do 301 redirects get cached so hard?

Browsers cache a `301` redirect with a long lifetime because it is meant to be permanent. If you later change the target, the browser may still follow the old one until its cache clears. Use `302` or `307` while you are testing, and use `301` or `308` only when the move is final.

## 60: How do you cache a 404 response safely?

Set a short `max-age` on the 404 so a newly published page appears soon. A missing page that gets cached for a long time can keep users from reaching content that now exists. Express sends 404s without caching headers by default, so set them on the route that returns the error.

## 61: What is cache busting?

Cache busting makes a browser or CDN treat a file as new so it fetches the updated version. The two common ways are a content hash in the file name and a version in the query string. A hash in the name is more reliable, because some caches ignore query strings.

## 62: Why is a query string version like app.js?v=2 weaker than a hashed file name?

Some proxies and CDNs are set to ignore query strings in the cache key, so `app.js?v=2` may be served as the old `app.js`. A file name with a content hash changes the URL itself, which every cache respects. Query strings still work for a quick fix on a small site.

## 63: How do you purge a browser cache for one URL?

You cannot force another user's browser to purge a URL. You can change the URL, which is cache busting. You can also set a short `max-age` and a `no-cache` policy so the next visit revalidates. Clear-Site-Data is for the current origin only, when a user visits it.

```http
Clear-Site-Data: "cache"
```

## 64: What does Clear-Site-Data do?

`Clear-Site-Data` is a response header that tells the browser to clear data for the current origin, such as `"cache"`, `"cookies"` or `"storage"`. It is useful on logout. The browser must receive it from a page on that origin over HTTPS.

## 65: What is the Cache-Status header?

`Cache-Status` is defined in RFC 9211. A cache adds it to a response to say whether the cache hit, missed or stored the response. A value such as `Cache-Status: Fastly; hit` is useful when you debug a CDN. Vendors often use their own headers, such as `X-Cache`, before a standard is adopted.

```http
Cache-Status: ExampleCDN; hit; ttl=120
```

## 66: What is the X-Cache header?

`X-Cache` is an informal header that many CDNs add, with values like `HIT` or `MISS`. It is not standard. It is handy for quick checks with `curl -I`, but the standard `Cache-Status` header is the better choice for tools.

## 67: How do you check whether a URL is cached with curl?

Send the request with `-I` to read only the headers, then look at `Cache-Control`, `Age`, `ETag` and the CDN's own hit header. Run the request twice and compare the `Age` value.

```bash
curl -sI https://example.com/assets/app.3f9c2b.js | grep -iE 'cache|age|etag'
```

## 68: What is the Surrogate-Key header for in a single origin setup?

It is only useful when a CDN supports it. Without a CDN, the header does nothing. Add it when your CDN vendor supports tag-based purging, and keep the tags short because most vendors cap their size.

## 69: How does a 304 response update the cache?

When a cache gets a `304`, it merges the headers in the `304` into its stored response and keeps the body it already has. It also updates the freshness time. This is why a `304` must include the same `Cache-Control`, `ETag` and `Vary` headers as the original `200`.

## 70: Why should you not send a 304 with a body?

A `304` has no body by definition. Sending one breaks the protocol, and clients may read the next response incorrectly. Node.js and Express drop the body for `304`, so use `res.status(304).end()`.

## 71: Why does a CDN sometimes ignore your Cache-Control header?

CDNs often use their own rules set in a dashboard or cache rules that override the origin header. Some also cap the TTL, skip caching when a cookie is present, or ignore `Vary` for some values. Check the CDN's rules before blaming the origin.

## 72: What does the private directive do to a CDN?

A CDN treats a `private` response as not cacheable at the edge. It stores it only in the browser. Use `private` for personal data and `public` with `s-maxage` for shared data.

## 73: How do you cache an API response in a browser and a CDN with different lifetimes?

Set `max-age` for the browser and `s-maxage` for shared caches. Add `CDN-Cache-Control` for a CDN lifetime that is not used by other shared caches. Be careful, because a long edge lifetime needs a purge plan when the data changes.

```js
app.get("/prices", (req, res) => {
  res.set("Cache-Control", "public, max-age=30, s-maxage=600");
  res.json({ updatedAt: new Date().toISOString() });
});
```

## 74: What is origin shield?

An origin shield is a single CDN location that sits between the regular edges and the origin. Edges send misses to the shield first, so the origin sees fewer requests. It lowers origin load when many edges miss the same object at the same time.

## 75: How do stale responses affect the freshness of a CDN after a deploy?

A CDN can keep serving the previous version until its TTL ends, so users may see mixed versions for a while. Use hashed asset names, purge the HTML path, and keep `max-age` short on HTML. A purge is faster than waiting for the TTL, but it is not instant on every edge.

## 76: How does a service worker caching layer differ from the HTTP cache?

The HTTP cache is managed by the browser using response headers. A service worker is a script that sits between the page and the network. It can answer `fetch` events itself from the Cache Storage API, with rules written in code. Its cache is separate, and it is only used for the origin that registered the worker.

## 77: Does a service worker bypass the HTTP cache?

Not always. A `fetch()` call inside the service worker still goes through the HTTP cache unless you pass a `cache` option. Use `cache: 'no-store'` or `cache: 'reload'` when the worker must get fresh data. The `cache` option accepts `default`, `no-store`, `reload`, `no-cache`, `force-cache` and `only-if-cached`.

```js
const res = await fetch("/api/prices", { cache: "no-store" });
```

## 78: How do you write a cache-first fetch handler?

Check the cache first and only go to the network on a miss. Store the successful response for next time. This works well for hashed assets that never change.

```js
const CACHE = "static-v3";

self.addEventListener("fetch", (event) => {
  if (event.request.method !== "GET") return;
  event.respondWith(
    (async () => {
      const cache = await caches.open(CACHE);
      const cached = await cache.match(event.request);
      if (cached) return cached;
      const res = await fetch(event.request);
      if (res.ok) await cache.put(event.request, res.clone());
      return res;
    })(),
  );
});
```

## 79: How do you write a network-first fetch handler?

Try the network first and fall back to the cache when the request fails. This suits pages and API data where fresh content matters most, but the user still needs something offline.

```js
self.addEventListener("fetch", (event) => {
  if (event.request.method !== "GET") return;
  event.respondWith(
    (async () => {
      const cache = await caches.open("pages-v1");
      try {
        const res = await fetch(event.request);
        if (res.ok) await cache.put(event.request, res.clone());
        return res;
      } catch {
        const cached = await cache.match(event.request);
        return cached ?? Response.error();
      }
    })(),
  );
});
```

## 80: How do you write stale-while-revalidate in a service worker?

Return the cached response right away, and start a network request in the background that updates the cache. Use `event.waitUntil()` so the browser does not stop the worker before the update is stored.

```js
self.addEventListener("fetch", (event) => {
  if (event.request.method !== "GET") return;
  event.respondWith(
    (async () => {
      const cache = await caches.open("api-v1");
      const cached = await cache.match(event.request);
      const network = fetch(event.request).then(async (res) => {
        if (res.ok) await cache.put(event.request, res.clone());
        return res;
      });
      event.waitUntil(
        network.then(
          () => {},
          () => {},
        ),
      );
      return cached ?? network;
    })(),
  );
});
```

## 81: Why must you clone a response before putting it in the cache?

A `Response` body is a stream and can be read only once. If you pass the same object to `cache.put()` and return it to the page, the second read fails. Call `res.clone()` and store one copy while the other goes back to the page.

## 82: What is precaching in a service worker?

Precaching stores a fixed list of files during the `install` event, so the app works offline from the first visit. Use `cache.addAll()` and make it part of `event.waitUntil()`. If any file in the list fails, the whole install fails, so keep the list to files you know exist.

```js
const PRECACHE = ["/", "/app.3f9c2b.js", "/app.7a1e0d.css"];

self.addEventListener("install", (event) => {
  event.waitUntil(
    caches.open("precache-v4").then((cache) => cache.addAll(PRECACHE)),
  );
});
```

## 83: How do you remove old caches in a service worker?

Give each cache a version name and, in the `activate` event, delete every cache that is not in the current list. Old caches take disk space and can serve stale files, so this step is required when you change the cache name.

```js
const KEEP = ["precache-v4", "api-v1"];

self.addEventListener("activate", (event) => {
  event.waitUntil(
    (async () => {
      const names = await caches.keys();
      await Promise.all(
        names.filter((n) => !KEEP.includes(n)).map((n) => caches.delete(n)),
      );
    })(),
  );
});
```

## 84: Why does a new service worker sometimes not take effect right away?

A new worker goes into the `waiting` state while an old worker still controls open pages. It becomes active only when no page uses the old one. Calling `self.skipWaiting()` in `install` and `self.clients.claim()` in `activate` makes the new worker take over sooner, but that can break pages that rely on the old assets, so plan for it.

## 85: How often does the browser check for a service worker update?

The browser checks the worker script for updates on navigations and on `register()` calls. The worker is replaced only when the script bytes differ. Whether that check goes through the HTTP cache depends on `updateViaCache`. Set it to `'none'` when you register the worker, so the browser always fetches the script from the network.

```js
navigator.serviceWorker.register("/sw.js", { updateViaCache: "none" });
```

## 86: What does updateViaCache do?

It controls whether the HTTP cache may be used when the browser checks for updates to the service worker script or the scripts it imports. The values are `imports` (the default), `all` and `none`. Using `none` avoids a stale worker when the server sends a long `max-age` on `sw.js`.

## 87: How much data can Cache Storage hold?

The limit is set by the browser and depends on disk space, and it is shared by all storage for the origin. Browsers may evict data under pressure. Use `navigator.storage.estimate()` to see usage and quota, and call `navigator.storage.persist()` to ask that the origin's data is not evicted first.

```js
const { usage, quota } = await navigator.storage.estimate();
console.log(`Using ${usage} of ${quota} bytes`);
```

## 88: How do you hash a response body to create an ETag in Node.js?

Use `crypto.createHash('sha1')` or a stronger hash on the body and wrap the result in quotes. This works for JSON that comes from a database, when the timestamp or version does not exist. Hash the same serialized string you send, or the ETag will not match.

```js
import { createHash } from "node:crypto";

app.get("/catalog", (req, res) => {
  const body = JSON.stringify(loadCatalog());
  const etag = `"${createHash("sha256").update(body).digest("base64url")}"`;
  res.set("ETag", etag);
  res.set("Cache-Control", "no-cache");
  if (req.get("If-None-Match") === etag) return res.status(304).end();
  res.type("json").send(body);
});
```

## 89: Why does compression change the ETag?

The gzip or Brotli copy of a response is a different byte stream from the plain copy, so its ETag should differ too. Some servers handle this for you. nginx, for example, adds a suffix such as `-gzip` to the ETag of compressed responses. If your middleware or proxy does not, a shared cache can mix up the two encodings. Keep `Vary: Accept-Encoding` on compressed responses either way.

## 90: How do you handle a conditional request after an ETag change from a proxy?

Some proxies rewrite or drop the ETag, for example by changing a strong ETag to weak. A strong `If-Match` check then fails. Check the proxy's documentation and test with `curl -H 'If-None-Match: ...'`. Keep the ETag unchanged end to end when you can.

## 91: What is a cache-bypass in a development setup?

It is a way to skip the cache while you develop. Browser DevTools can disable the cache, which sends `no-cache` on every request. In a build tool, dev servers usually send `no-cache` headers by default. Turn this off in production by making sure the built assets have hashed names and long lifetimes.

## 92: How do you cache a range request for video?

Serve `206 Partial Content` for requests with a `Range` header and include `Accept-Ranges: bytes`. A CDN can cache the full file and answer ranges from it. Use `If-Range` with a strong ETag so the client does not mix two versions of the same file.

```js
import { createReadStream, statSync } from "node:fs";

app.get("/video.mp4", (req, res) => {
  const path = "media/video.mp4";
  const { size } = statSync(path);
  res.set("Accept-Ranges", "bytes");
  res.set("Cache-Control", "public, max-age=86400");
  res.type("mp4");
  // Parse req.headers.range and set 206 plus Content-Range in a real app.
  res.set("Content-Length", size);
  createReadStream(path).pipe(res);
});
```

## 93: Why should a GET endpoint that takes a large body not be cached?

HTTP caches key on the URL, so a `POST` search with a body is not cached, and the origin gets every request. Move the search to a `GET` with a query string if the results are safe to share, so caches can help. Long query strings can exceed some proxy limits, so keep them short.

## 94: How does cookie based personalization interact with the cache key on a CDN?

If the origin sends `Vary: Cookie`, a CDN may create a separate entry for each cookie value, and the hit ratio drops to almost zero. A better pattern is to cache the shared part of the page at the CDN and load the personal part with a separate `private` request from the browser.

## 95: What is the Cache-Control header for a user profile API that is read often?

Use `Cache-Control: private, no-cache` on the response so that only the browser stores it, and always revalidates. Add an `ETag` so unchanged profiles return `304`. Do not add `public`, because a shared cache must not serve one user's profile to another.

## 96: How do you use fetch with an HTTP cache mode in the browser?

Pass the `cache` option to `fetch()`. Use `force-cache` to accept a stale entry without a network call, `no-cache` to revalidate, and `reload` to replace the entry from the network. `only-if-cached` works only in same-origin requests and needs `mode: 'same-origin'`.

```js
const res = await fetch("/api/feature-flags", { cache: "no-cache" });
const flags = await res.json();
```

## 97: What is bfcache and how do HTTP headers affect it?

The back/forward cache keeps a page in memory after the user leaves it, so going back is instant. Responses with `Cache-Control: no-store` have traditionally been excluded, and so have pages with open connections or an `unload` handler. Some browsers have been testing ways to let certain `no-store` pages into bfcache, and the rules differ by browser and version, so test the real behavior rather than assume it.

## 98: How do you tell whether a page was restored from bfcache?

Listen for the `pageshow` event and check `event.persisted`. When it is `true`, the page came from bfcache and its state is still in memory. Use this to refresh data that may be out of date.

```js
window.addEventListener("pageshow", (event) => {
  if (event.persisted) {
    refreshCartBadge();
  }
});
```

## 99: How should a CDN cache a JSON API response that varies by Accept header?

Send `Vary: Accept` only if the response really changes with the header. Many APIs return one format, and then the header adds nothing. If you do return two formats, list only those headers and keep the set small, so the cache does not store a copy for each variant.

## 100: Why does Cache-Control private with a CDN not protect against an incorrect cache key?

`private` tells shared caches not to store the response, which protects user data. It does not fix a broken cache key, so if the origin sends a shared `public` response for a personal URL, the CDN will store it. Check which URLs are public and test with two users who share a CDN in front of your app.

# Advanced Questions (101-150)

## 101: How does RFC 9111 decide whether a stored response is fresh?

The cache computes `current_age` from the `Age` header, the `Date` header and the time the response spent in transit. Then it compares `current_age` with `freshness_lifetime`, which comes from `s-maxage` or `max-age` (shared caches check `s-maxage` first), then `Expires`, then a heuristic. A response is fresh while `current_age` is less than `freshness_lifetime`. Correct clocks and correct `Age` values are both needed for this to work.

## 102: Why does Age matter when a CDN sits between the origin and the browser?

The CDN adds `Age` when it serves a stored copy. The browser then subtracts the age from the lifetime it is given. If the CDN forgets to set `Age`, the browser thinks the response is younger than it is, and it may keep a stale page for longer than the origin intended.

## 103: What is the risk of Date header clock skew between servers?

If one app server has a clock that is minutes ahead, the `Date` and `Expires` values it sends are wrong. Caches compute the wrong age and freshness. Run NTP or a managed time sync on all instances, and avoid `Expires` where possible because it depends on the clock.

## 104: How do ETags behave across several app instances?

An ETag built from `mtime` and file size can differ between instances that serve the same file, because the deploy step set different timestamps. Then a `304` from one instance does not match the ETag from another, and users see extra downloads. Build the ETag from the content hash or from a version number stored in the database.

## 105: What is the difference between a strong comparison and a weak comparison for ETags?

Strong comparison requires two ETags to be byte-for-byte equal, with no `W/` prefix on either side. Weak comparison ignores the `W/` prefix and compares the opaque tag. `If-None-Match` uses weak comparison for GET and HEAD. `If-Match` and `If-Range` use strong comparison, so a weak ETag never passes those checks.

## 106: When does Last-Modified lose to an ETag?

If the request has `If-None-Match`, the server must ignore `If-Modified-Since` when it decides whether to send `304`. Some caches keep only `Last-Modified`, so the response should send both validators. If the two disagree, the ETag wins for the server's decision.

## 107: What is a Vary explosion and how do you avoid it?

It happens when a response varies on a header with many values, such as `User-Agent`, `Cookie` or `Accept-Language` with dozens of locales. A shared cache keeps one copy per combination, so the hit ratio falls to near zero. Avoid `Vary: User-Agent` and normalize the input, such as mapping device classes to a small set and using that in the URL.

```js
function deviceClass(ua = "") {
  return /mobile/i.test(ua) ? "mobile" : "desktop";
}

app.get("/home", (req, res) => {
  // The edge sets X-Device-Class from User-Agent, so the origin sees two classes only.
  const device =
    req.get("X-Device-Class") ?? deviceClass(req.get("User-Agent"));
  res.set("Cache-Control", "public, s-maxage=300");
  res.set("Vary", "X-Device-Class");
  res.send(renderHome(device));
});
```

## 108: What is an unkeyed input in web cache poisoning?

An unkeyed input is part of a request that changes the response but is not part of the cache key. A header like `X-Forwarded-Host` often builds absolute URLs in a page. If the cache stores that page under the normal URL, an attacker can send a poisoned header and every user gets the poisoned page. Fix it by not reading untrusted forwarding headers, or by adding them to `Vary` or the key.

## 109: How do you protect against web cache deception?

Web cache deception tricks a cache into storing a private page under a static-looking path, such as `/account/profile/style.css`. The origin ignores the suffix and returns the profile. Return `Cache-Control: no-store` or `private` on all personal pages, and configure the CDN to cache only known static paths or file types.

## 110: What is Set-Cookie and why must shared caches avoid storing it?

A `Set-Cookie` header gives a cookie to one user. If a shared cache stores that response, the next user may get the cookie of the first user. Mark responses that set cookies as `private` or `no-store`, and keep cookie setting out of public cacheable routes.

## 111: How do you use Cache-Control for a server-rendered HTML page that has both a shared shell and personal data?

Split the page. Serve the shell from the CDN with `public, s-maxage=...` and let the browser fill in the personal part with a separate `private` request. Or use edge-side includes (ESI) where the CDN combines a cached fragment with a fresh one. Do not cache the whole page with personal data as `public`.

## 112: What does a tiered cache mean?

A tiered cache has more than one layer of shared cache, such as a regional cache in front of the edge and an origin shield in front of the origin. A miss at the edge goes to the regional tier, not straight to the origin. Tiers cut origin load, but a purge must reach every tier, and a stale copy can live in several tiers at once.

## 113: How does request collapsing at the edge work?

When many requests for the same missing object arrive at once, the CDN sends one request to the origin and holds the others until it gets the answer. This is a form of single-flight at the edge. Collapsing applies to cacheable misses. Responses the CDN must not store, such as `private` or `no-store` ones, still reach the origin once per request.

## 114: What is a purge race condition?

A purge can finish while an old response is still on its way from the origin. That response then gets stored with the old data after the purge. Avoid it by purging after the origin's write is committed, and by using versioned URLs for data that changes often, so an old copy cannot land under the new key.

## 115: What is soft purge?

A soft purge marks a cached object as stale instead of deleting it. The CDN keeps serving the old copy while it revalidates with the origin, using a conditional request. This keeps the origin from taking a full load all at once after a purge.

## 116: How do you avoid a revalidation storm after a TTL expires on a popular object?

When a shared key expires, thousands of edges can revalidate at the same time. Use `stale-while-revalidate` so one request refreshes the object while users get the old copy. Add TTL jitter, so keys expire at different times, and use origin shield to collapse the refreshes at one tier.

```http
Cache-Control: public, s-maxage=300, stale-while-revalidate=60, stale-if-error=3600
```

## 117: How do you test a caching policy before shipping it?

Run the app behind the same proxy or CDN in a staging setup. Check `Cache-Control`, `Vary`, `ETag` and the CDN hit header for each route with `curl -I`. Run a second request to confirm the cache hit, change the content and confirm the purge or new hashed URL shows the new value. Add these checks to integration tests so a header regression fails the build.

```js
import { test } from "node:test";
import assert from "node:assert/strict";

test("catalog sends a shared cache lifetime and an ETag", async () => {
  const res = await fetch("http://localhost:3000/catalog");
  assert.match(res.headers.get("cache-control"), /s-maxage=\d+/);
  assert.ok(res.headers.get("etag"));
});
```

## 118: What is a cache deception risk with query parameters?

Some caches ignore query strings in the key, while the origin uses them to choose content. A request like `/profile?x=1` can get the cached response for `/profile`, and an attacker can use a crafted link. Use the same key rules at the origin and the cache, and make personal routes `private` no matter what the URL looks like.

## 119: What happens when HTTP cache and service worker cache both hold the same resource?

The service worker is checked first. If the worker answers from its own cache, the HTTP cache is not used. If the worker calls `fetch()`, the HTTP cache may answer. This two-layer setup can serve a stale copy from one layer after a new version is published in the other, so set clear rules for each layer and version the names.

## 120: How do you invalidate a service worker cache and the HTTP cache together after a release?

Change the service worker file name or its contents so the browser installs a new worker. Use new cache names in the new worker, and delete old ones in `activate`. Make sure `sw.js` itself is served with `no-cache` or `updateViaCache: 'none'`, so the new worker is seen quickly.

## 121: How do you cache server-side rendered pages in Next.js with an HTTP cache?

Next.js lets you set headers on a route, and a CDN in front of Next uses them. A common pattern is `public, s-maxage=60, stale-while-revalidate=600` for pages that change often. Check the Next.js version docs, because the built-in caching rules changed across versions, and confirm the headers in production instead of guessing.

## 122: What is early hints and how does it relate to caching?

`103 Early Hints` lets a server send `Link` headers for preload before the final response is ready. It helps the browser start fetching assets sooner. Early hints do not change the cache rules, but the assets they point to should still have good `Cache-Control` headers, or the preload work is wasted on the next visit.

```http
HTTP/1.1 103 Early Hints
Link: </assets/app.3f9c2b.css>; rel=preload; as=style
```

## 123: How do you measure the effect of HTTP caching in production?

Track the CDN hit ratio by path, the origin request rate, and the number of `304` responses from the origin. Add real user metrics for time to first byte and the transfer size from the Resource Timing API (`transferSize` is 0 for a memory or disk cache hit). Compare these numbers before and after a change.

```js
const [nav] = performance.getEntriesByType("navigation");
console.log(nav.transferSize, nav.encodedBodySize);
```

## 124: How does caching change under HTTP/2 and HTTP/3?

The caching rules in RFC 9111 are the same, because caching works on the HTTP semantics, not the transport. The main effect is on connection reuse and request count. Fewer, larger assets with long lifetimes often beat many small files, but hashed bundles still help. Check whether your CDN handles the changed protocol the same way.

## 125: What is the risk of an ETag made from a database auto-increment ID alone?

An ID can be reused after a deleted row or a restore from backup. The same ETag then describes a different resource, and a client keeps a stale copy. Include a version or updated timestamp with the ID, and rotate the ETag after a restore.

## 126: Why does Vary: Origin matter when your API supports CORS?

If the server sends `Access-Control-Allow-Origin` that echoes the request's `Origin`, the response depends on that header. Without `Vary: Origin`, a shared cache may store the response for one origin and serve it to another, and the browser then blocks the response. Add `Vary: Origin` whenever the allowed origin changes per request.

```js
app.use((req, res, next) => {
  const allowed = ["https://app.example.com", "https://admin.example.com"];
  const origin = req.get("Origin");
  if (allowed.includes(origin)) {
    res.set("Access-Control-Allow-Origin", origin);
    res.vary("Origin");
  }
  next();
});
```

## 127: What does res.vary do in Express?

It adds a field name to the `Vary` header without removing the ones that are already there. It avoids duplicates and keeps the header valid when several middleware add their own fields. Use it instead of setting `Vary` directly.

## 128: How do HEAD requests interact with caching?

A `HEAD` response has the same headers as the `GET` response but no body. Caches can use `HEAD` to refresh the metadata of a stored `GET` response, which is a cheap validation. Make sure `HEAD` returns the same `Cache-Control`, `ETag` and `Content-Length` as `GET`, or the refresh will not match.

## 129: How should you design a per-route cache policy in an Express app?

Put the policy in one place, not in each handler. Map route patterns to header values, then apply them in a single middleware. This makes the rules easy to review and test, and it avoids a route that forgets to set `Cache-Control`.

```js
const policies = [
  { match: /^\/assets\//, value: "public, max-age=31536000, immutable" },
  {
    match: /^\/api\/catalog/,
    value: "public, s-maxage=300, stale-while-revalidate=60",
  },
  { match: /^\/api\//, value: "private, no-cache" },
];

app.use((req, res, next) => {
  const rule = policies.find((p) => p.match.test(req.path));
  res.set("Cache-Control", rule ? rule.value : "no-store");
  next();
});
```

Keep the fallback as `no-store` so a new route is not cached by accident.

## 130: How do you set a per-route policy in Fastify?

Use an `onSend` hook. It runs for every response, so you can set the header in one place and still let a route override it. Fastify sends the reply after the hook returns, so the header is set before the response goes out.

```js
const policies = [
  { prefix: "/assets/", value: "public, max-age=31536000, immutable" },
  { prefix: "/api/", value: "private, no-cache" },
];

app.addHook("onSend", async (request, reply, payload) => {
  if (!reply.hasHeader("cache-control")) {
    const rule = policies.find((p) => request.url.startsWith(p.prefix));
    reply.header("Cache-Control", rule ? rule.value : "no-store");
  }
  return payload;
});
```

## 131: How do you migrate from Expires to Cache-Control on a large site?

Send both for a short period. `Cache-Control` wins for caches that support it, and `Expires` covers old caches. Check that the two values agree, then drop `Expires`. Test the change with a clock that is off, because `Expires` depends on time.

## 132: How does a stale error response get served with stale-if-error during an outage?

When the origin returns `500`, `502`, `503` or `504`, or does not answer, a cache with `stale-if-error` may return the stored copy. The window is limited by the directive's number of seconds. A `200` from the origin with bad content does not trigger this rule, so validate content at the origin and not only the status code.

## 133: How do you choose between tag-based purge and versioned keys?

Versioned keys change the URL when data changes, such as `/products/42?v=17`, so old copies expire on their own and nothing is purged. Tag-based purge keeps URLs stable but depends on the CDN's API and speed. Use versions for assets and data that have a clear version, and tags for pages that are shared across many URLs.

## 134: How should a cache layer decide what to cache for an API with rate limits?

Cache responses that are expensive to compute and safe to share, and skip anything that depends on the caller's quota. A cached response also skips the rate limiter, so check whether the limit should run before the cache or after it. Often the limit should count cache misses only, so cached traffic does not block users.

## 135: What is the risk of caching a 500 response?

A cache can store a `500` if the response is cacheable by default, which some are, or if it has explicit freshness. Users then get the error for the whole cache lifetime. Set `no-store` on error responses, or keep their lifetime short, and let `stale-if-error` serve the last good copy instead.

## 136: How do you handle a cache when the origin changes a resource's meaning but not its URL?

This is a broken contract, and the cache cannot know about it. Fix it by adding a version to the URL or the cache key, and by purging the old copies. Document that a URL's meaning does not change, and treat a change as a new resource.

## 137: How does caching work with a reverse proxy like nginx in front of Node.js?

nginx can cache upstream responses with `proxy_cache`, and it reads `Cache-Control` and `Expires` from the upstream unless you use `proxy_ignore_headers`. Set the upstream headers as the source of truth, and add a `proxy_cache_key` only when you need a different key. Keep `Vary` in mind, because nginx stores one copy per `Vary` combination.

## 138: Why should a proxy-level cache not ignore Set-Cookie without thinking?

If nginx or another proxy ignores `Set-Cookie` while caching, the cookie can go to other users. Use `proxy_ignore_headers` only with care, and strip `Set-Cookie` in cacheable responses so that personal cookies never sit in a shared cache.

## 139: How does a cache help with a slow origin that responds with large files?

The cache avoids the origin transfer on each request. For large files, a CDN or shared cache can serve ranges from its stored copy. Make sure the cache stores the full object and that range requests are supported, or each range turns into an origin request.

## 140: What is a cache-aware load balancer?

It is a load balancer that routes requests for the same key to the same backend, so each backend's local cache stays hot. It is useful when the cache lives in the app instance, not in Redis. The trade-off is that a hot key can overload one backend, and a backend failure drops its share of the cache.

## 141: How do you handle HTTP caching for a global app with users in several regions?

Keep the cache at the edge in each region and set rules that are the same everywhere. Data that is regional should carry the region in the key, or it leaks across regions. Purges need to reach every region, and a delay of a few seconds can happen, so design the UI to tolerate old data for that time.

## 142: What is an edge-side rule and why would you use one?

An edge-side rule runs on the CDN, for example to rewrite a URL, strip a cookie or set a header before the cache lookup. It lets you change the cache key without changing the origin. The risk is that the rule is not in the app repo, so teams often forget it during debugging. Keep edge rules in code and review them with the app.

## 143: How do you handle cache headers for a file that changes with the same name?

Do not do this. If a file must keep its name, use `Cache-Control: no-cache` with an `ETag`, so each use is validated and the file can change at any time. Use a short `max-age` and `stale-while-revalidate` only where a brief delay is acceptable.

## 144: What is the difference between no-cache with ETag and max-age=0?

`max-age=0` makes the response stale at once, so the cache revalidates before each use, which is the same behavior as `no-cache` for most caches. The difference is in the directive's meaning. `no-cache` means revalidate before any reuse, and `max-age=0` means the freshness lifetime is zero. Use `no-cache` for clarity, and add `must-revalidate` when you need strict revalidation.

## 145: How can a cache cause a bug during a rolling deploy?

Old and new instances can send different headers or different ETags for the same URL. A cache stores one of them, and users see mixed responses or extra downloads until the TTL ends. Keep the header format the same across versions, and let the new version roll out with a new hashed URL.

## 146: How do you debug a stale page that users keep seeing?

Find out which cache holds it. Check the browser's network panel and the response headers, and see whether `Age` is growing. Check the CDN hit header and the origin logs for the request. Then purge the right layer or change the URL, and confirm with a second request. Do not guess which layer is at fault.

## 147: What are the trade-offs of caching at the CDN versus the browser?

A browser cache is private and removes the network round trip for the user, but each user keeps their own copy and the origin cannot purge it. A CDN cache is shared, so one miss serves many users, and a purge affects all users at once. Use the browser for assets and private data with a short lifetime, and the CDN for shared content that you can purge.

## 148: How do you cache for a product page that has price, stock and reviews with different freshness needs?

Split the response into parts with different lifetimes. The product description can use a long CDN TTL with a tag purge when content changes. Price and stock can use a short TTL or a fetch from a small API that is not cached at the CDN. Reviews can be loaded separately. Assemble the page on the client or with edge-side includes.

## 149: How would you design HTTP caching for an API that returns user-specific and shared data in one response?

Avoid mixing them if you can. If you must, make the response `private` and let the browser cache it, or split into two endpoints, one shared and one personal. Set `Vary` only where it changes the response, and test with two users behind the same CDN to be sure no personal data leaks.

## 150: How would you explain HTTP caching strategy to a team that is new to it?

Start with the request path: browser, service worker, browser HTTP cache, CDN, origin. Explain the three rules that matter most, which are freshness with `max-age` or `s-maxage`, revalidation with `ETag` or `Last-Modified`, and the difference between shared and private caches. Give each team a route policy table, add tests for headers, and agree on how purges and versioned URLs are used before a release.
