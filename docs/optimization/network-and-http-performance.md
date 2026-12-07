# Network and HTTP Performance Interview Questions and Answers

_Last updated: December 7, 2026_

This file has 150 interview questions and answers about network and HTTP performance: 50 easy, 50 moderate and 50 advanced. It covers HTTP/1.1, HTTP/2, HTTP/3 over QUIC, TLS, compression with Brotli and zstd, resource hints, 103 Early Hints, caching, CDNs and time to first byte. Code examples use Node.js (`node:http`, `node:http2`, `node:zlib`) and browser APIs that work in current Chrome, Firefox and Safari.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is the difference between latency and bandwidth?](#1-what-is-the-difference-between-latency-and-bandwidth)
- [2: What is Time to First Byte (TTFB) and how do you measure it?](#2-what-is-time-to-first-byte-ttfb-and-how-do-you-measure-it)
- [3: What are the main differences between HTTP/1.1, HTTP/2 and HTTP/3?](#3-what-are-the-main-differences-between-http11-http2-and-http3)
- [4: What is head-of-line blocking?](#4-what-is-head-of-line-blocking)
- [5: Why do round trips often matter more than bytes for small resources?](#5-why-do-round-trips-often-matter-more-than-bytes-for-small-resources)
- [6: What happens during a DNS lookup, and why does it slow pages down?](#6-what-happens-during-a-dns-lookup-and-why-does-it-slow-pages-down)
- [7: What is the TCP three-way handshake?](#7-what-is-the-tcp-three-way-handshake)
- [8: How much does the TLS handshake cost?](#8-how-much-does-the-tls-handshake-cost)
- [9: What is connection keep-alive?](#9-what-is-connection-keep-alive)
- [10: What is multiplexing?](#10-what-is-multiplexing)
- [11: What do HPACK and QPACK do?](#11-what-do-hpack-and-qpack-do)
- [12: Why can large cookies slow down a site?](#12-why-can-large-cookies-slow-down-a-site)
- [13: Which compression encodings are used on the web?](#13-which-compression-encodings-are-used-on-the-web)
- [14: How is Brotli different from gzip?](#14-how-is-brotli-different-from-gzip)
- [15: What is zstd and where does it fit?](#15-what-is-zstd-and-where-does-it-fit)
- [16: Which files should you not compress?](#16-which-files-should-you-not-compress)
- [17: How do you compress responses in plain Node.js?](#17-how-do-you-compress-responses-in-plain-nodejs)
- [18: What does the Vary header do for compressed responses?](#18-what-does-the-vary-header-do-for-compressed-responses)
- [19: What is a CDN and how does it make a site faster?](#19-what-is-a-cdn-and-how-does-it-make-a-site-faster)
- [20: What is a cache hit ratio and why should you track it?](#20-what-is-a-cache-hit-ratio-and-why-should-you-track-it)
- [21: What does the Cache-Control header do?](#21-what-does-the-cache-control-header-do)
- [22: What is an ETag?](#22-what-is-an-etag)
- [23: What is a 304 Not Modified response?](#23-what-is-a-304-not-modified-response)
- [24: What does preconnect do?](#24-what-does-preconnect-do)
- [25: How is dns-prefetch different from preconnect?](#25-how-is-dns-prefetch-different-from-preconnect)
- [26: What does preload do, and what happens when you use it wrong?](#26-what-does-preload-do-and-what-happens-when-you-use-it-wrong)
- [27: What is prefetch?](#27-what-is-prefetch)
- [28: What is modulepreload?](#28-what-is-modulepreload)
- [29: What is the fetchpriority attribute?](#29-what-is-the-fetchpriority-attribute)
- [30: How does lazy loading save network work?](#30-how-does-lazy-loading-save-network-work)
- [31: What is the 103 Early Hints status code?](#31-what-is-the-103-early-hints-status-code)
- [32: How do you send 103 Early Hints from Node.js?](#32-how-do-you-send-103-early-hints-from-nodejs)
- [33: What is HTTP/3 and why is it built on UDP?](#33-what-is-http3-and-why-is-it-built-on-udp)
- [34: How does a browser find out that a server supports HTTP/3?](#34-how-does-a-browser-find-out-that-a-server-supports-http3)
- [35: What is 0-RTT?](#35-what-is-0-rtt)
- [36: What was server push, and why is it rarely used now?](#36-what-was-server-push-and-why-is-it-rarely-used-now)
- [37: How does minification help network speed?](#37-how-does-minification-help-network-speed)
- [38: What is round-trip time (RTT)?](#38-what-is-round-trip-time-rtt)
- [39: What is TCP slow start?](#39-what-is-tcp-slow-start)
- [40: What is the initial congestion window?](#40-what-is-the-initial-congestion-window)
- [41: How can a service worker improve network performance?](#41-how-can-a-service-worker-improve-network-performance)
- [42: How do you read the network timing of each resource in the browser?](#42-how-do-you-read-the-network-timing-of-each-resource-in-the-browser)
- [43: Why is a compressed JavaScript bundle still slow to load?](#43-why-is-a-compressed-javascript-bundle-still-slow-to-load)
- [44: What is a request waterfall?](#44-what-is-a-request-waterfall)
- [45: What is a CORS preflight request, and why does it cost time?](#45-what-is-a-cors-preflight-request-and-why-does-it-cost-time)
- [46: Why do redirect chains hurt performance?](#46-why-do-redirect-chains-hurt-performance)
- [47: What does the Content-Length header do?](#47-what-does-the-content-length-header-do)
- [48: How do you check which protocol and encoding a response used in Chrome DevTools?](#48-how-do-you-check-which-protocol-and-encoding-a-response-used-in-chrome-devtools)
- [49: Why do WebP and AVIF help network performance?](#49-why-do-webp-and-avif-help-network-performance)
- [50: Why should you subset fonts and use WOFF2?](#50-why-should-you-subset-fonts-and-use-woff2)

### Moderate Questions (51-100)

- [51: How do you choose a Brotli quality level for responses?](#51-how-do-you-choose-a-brotli-quality-level-for-responses)
- [52: What is pre-compression, and how does it help?](#52-what-is-pre-compression-and-how-does-it-help)
- [53: What is the CPU cost of compressing on the fly, and where should it run?](#53-what-is-the-cpu-cost-of-compressing-on-the-fly-and-where-should-it-run)
- [54: Why do requests fail with 502 errors when Node.js sits behind a load balancer?](#54-why-do-requests-fail-with-502-errors-when-nodejs-sits-behind-a-load-balancer)
- [55: How do you reuse connections for outgoing requests in Node.js?](#55-how-do-you-reuse-connections-for-outgoing-requests-in-nodejs)
- [56: How do you serve HTTP/2 in Node.js?](#56-how-do-you-serve-http2-in-nodejs)
- [57: Why does domain sharding hurt HTTP/2?](#57-why-does-domain-sharding-hurt-http2)
- [58: Is bundling still useful with HTTP/2?](#58-is-bundling-still-useful-with-http2)
- [59: What is HTTP/2 connection coalescing?](#59-what-is-http2-connection-coalescing)
- [60: What are the risks of too many preconnect hints?](#60-what-are-the-risks-of-too-many-preconnect-hints)
- [61: How do you avoid preload mistakes?](#61-how-do-you-avoid-preload-mistakes)
- [62: What is the Priority header in HTTP?](#62-what-is-the-priority-header-in-http)
- [63: Which resources are good candidates for 103 Early Hints?](#63-which-resources-are-good-candidates-for-103-early-hints)
- [64: How should you set caching for hashed assets and for HTML?](#64-how-should-you-set-caching-for-hashed-assets-and-for-html)
- [65: What do stale-while-revalidate and stale-if-error do?](#65-what-do-stale-while-revalidate-and-stale-if-error-do)
- [66: How do query strings and cookies affect CDN caching?](#66-how-do-query-strings-and-cookies-affect-cdn-caching)
- [67: What is origin shielding or tiered caching?](#67-what-is-origin-shielding-or-tiered-caching)
- [68: How do you invalidate CDN caches without slowing down users?](#68-how-do-you-invalidate-cdn-caches-without-slowing-down-users)
- [69: How do you show backend timing in the browser?](#69-how-do-you-show-backend-timing-in-the-browser)
- [70: How do you collect real user network timings?](#70-how-do-you-collect-real-user-network-timings)
- [71: How do you find out which part of a slow first request is the problem?](#71-how-do-you-find-out-which-part-of-a-slow-first-request-is-the-problem)
- [72: Why can slow DNS lookups stall a Node.js server?](#72-why-can-slow-dns-lookups-stall-a-nodejs-server)
- [73: What changed about the default HTTP agent in Node.js 19?](#73-what-changed-about-the-default-http-agent-in-nodejs-19)
- [74: How do you ask the browser to fetch the next page in advance?](#74-how-do-you-ask-the-browser-to-fetch-the-next-page-in-advance)
- [75: How do responsive images cut network cost?](#75-how-do-responsive-images-cut-network-cost)
- [76: How should you load web fonts to avoid slow text?](#76-how-should-you-load-web-fonts-to-avoid-slow-text)
- [77: How do you reduce the number of API requests a page makes?](#77-how-do-you-reduce-the-number-of-api-requests-a-page-makes)
- [78: How do you keep API payloads small?](#78-how-do-you-keep-api-payloads-small)
- [79: Why might a server limit the number of concurrent HTTP/2 streams?](#79-why-might-a-server-limit-the-number-of-concurrent-http2-streams)
- [80: Why should you flush HTML early when you stream a response?](#80-why-should-you-flush-html-early-when-you-stream-a-response)
- [81: How do you compress a stream without loading the whole response into memory?](#81-how-do-you-compress-a-stream-without-loading-the-whole-response-into-memory)
- [82: Why did HTTP/1.1 pipelining fail in browsers?](#82-why-did-http11-pipelining-fail-in-browsers)
- [83: How do you retry requests without making a slow service slower?](#83-how-do-you-retry-requests-without-making-a-slow-service-slower)
- [84: What is a hedged request?](#84-what-is-a-hedged-request)
- [85: How do you set a timeout on fetch?](#85-how-do-you-set-a-timeout-on-fetch)
- [86: How do you limit parallel requests in plain JavaScript?](#86-how-do-you-limit-parallel-requests-in-plain-javascript)
- [87: What does the cost of TLS on a server look like, and how do you reduce it?](#87-what-does-the-cost-of-tls-on-a-server-look-like-and-how-do-you-reduce-it)
- [88: How do certificate chains affect page load time?](#88-how-do-certificate-chains-affect-page-load-time)
- [89: What is ALPN?](#89-what-is-alpn)
- [90: What is the Beacon API and when should you use it for analytics?](#90-what-is-the-beacon-api-and-when-should-you-use-it-for-analytics)
- [91: Why does Nagle's algorithm matter for low-latency APIs?](#91-why-does-nagles-algorithm-matter-for-low-latency-apis)
- [92: How do third-party scripts hurt network performance?](#92-how-do-third-party-scripts-hurt-network-performance)
- [93: What is a facade for embedded content?](#93-what-is-a-facade-for-embedded-content)
- [94: How do you use Early-Data safely on the server?](#94-how-do-you-use-early-data-safely-on-the-server)
- [95: How do you find the slow request in a page's network waterfall?](#95-how-do-you-find-the-slow-request-in-a-pages-network-waterfall)
- [96: How does a CDN help with Early Hints?](#96-how-does-a-cdn-help-with-early-hints)
- [97: Why should you use a tag-based purge for API responses?](#97-why-should-you-use-a-tag-based-purge-for-api-responses)
- [98: How do you keep large JSON responses fast on mobile?](#98-how-do-you-keep-large-json-responses-fast-on-mobile)
- [99: How do you use Node.js to measure compression ratio and CPU time?](#99-how-do-you-use-nodejs-to-measure-compression-ratio-and-cpu-time)
- [100: What is the difference between lab tests and field data for network performance?](#100-what-is-the-difference-between-lab-tests-and-field-data-for-network-performance)

### Advanced Questions (101-150)

- [101: How does a QUIC connection survive a change of network?](#101-how-does-a-quic-connection-survive-a-change-of-network)
- [102: How does QUIC detect and recover from packet loss?](#102-how-does-quic-detect-and-recover-from-packet-loss)
- [103: Why do some networks block or slow down UDP traffic, and how does that affect HTTP/3?](#103-why-do-some-networks-block-or-slow-down-udp-traffic-and-how-does-that-affect-http3)
- [104: What is congestion control, and why does it set the real throughput?](#104-what-is-congestion-control-and-why-does-it-set-the-real-throughput)
- [105: How do CUBIC and BBR differ, and when does BBR help?](#105-how-do-cubic-and-bbr-differ-and-when-does-bbr-help)
- [106: What is bufferbloat and how does it affect latency?](#106-what-is-bufferbloat-and-how-does-it-affect-latency)
- [107: How do HTTP/2 flow-control windows limit download speed?](#107-how-do-http2-flow-control-windows-limit-download-speed)
- [108: How do you calculate the window size needed for a long link?](#108-how-do-you-calculate-the-window-size-needed-for-a-long-link)
- [109: How do TLS record sizes affect time to first byte?](#109-how-do-tls-record-sizes-affect-time-to-first-byte)
- [110: How do session tickets help TLS performance, and what is the risk?](#110-how-do-session-tickets-help-tls-performance-and-what-is-the-risk)
- [111: What is certificate compression?](#111-what-is-certificate-compression)
- [112: Why do post-quantum key exchanges affect handshake performance?](#112-why-do-post-quantum-key-exchanges-affect-handshake-performance)
- [113: What does HTTP/3 cost a server compared to HTTP/2?](#113-what-does-http3-cost-a-server-compared-to-http2)
- [114: How do you protect the origin from a cache stampede?](#114-how-do-you-protect-the-origin-from-a-cache-stampede)
- [115: How do cache keys for personalized pages work at scale?](#115-how-do-cache-keys-for-personalized-pages-work-at-scale)
- [116: What is the HTTP/2 Rapid Reset issue, and why does it matter for performance?](#116-what-is-the-http2-rapid-reset-issue-and-why-does-it-matter-for-performance)
- [117: How do you reason about tail latency in a service that calls many backends?](#117-how-do-you-reason-about-tail-latency-in-a-service-that-calls-many-backends)
- [118: How many connections should a service keep to an upstream?](#118-how-many-connections-should-a-service-keep-to-an-upstream)
- [119: How do you enable keep-alive between Nginx and an upstream?](#119-how-do-you-enable-keep-alive-between-nginx-and-an-upstream)
- [120: What is TIME_WAIT, and how can it exhaust ports?](#120-what-is-time_wait-and-how-can-it-exhaust-ports)
- [121: What is the difference between a Layer 4 and a Layer 7 load balancer for performance?](#121-what-is-the-difference-between-a-layer-4-and-a-layer-7-load-balancer-for-performance)
- [122: How does TLS termination at the edge reduce latency?](#122-how-does-tls-termination-at-the-edge-reduce-latency)
- [123: Why does Node.js run out of sockets under load?](#123-why-does-nodejs-run-out-of-sockets-under-load)
- [124: Why can a single slow DNS server slow a whole service?](#124-why-can-a-single-slow-dns-server-slow-a-whole-service)
- [125: Why do low-latency APIs turn off Nagle's algorithm?](#125-why-do-low-latency-apis-turn-off-nagles-algorithm)
- [126: How does streaming server-side rendering improve perceived speed?](#126-how-does-streaming-server-side-rendering-improve-perceived-speed)
- [127: What trade-offs come with running logic at the edge?](#127-what-trade-offs-come-with-running-logic-at-the-edge)
- [128: How do serverless functions reuse network connections?](#128-how-do-serverless-functions-reuse-network-connections)
- [129: How do you reduce connection setup cost to a database over the network?](#129-how-do-you-reduce-connection-setup-cost-to-a-database-over-the-network)
- [130: How does CDN pricing affect performance decisions?](#130-how-does-cdn-pricing-affect-performance-decisions)
- [131: How do you tell whether the network is the bottleneck for a page?](#131-how-do-you-tell-whether-the-network-is-the-bottleneck-for-a-page)
- [132: What do p75 and field data mean for Core Web Vitals?](#132-what-do-p75-and-field-data-mean-for-core-web-vitals)
- [133: What tools help you see the protocol details of a slow connection?](#133-what-tools-help-you-see-the-protocol-details-of-a-slow-connection)
- [134: How do HTTP range requests help with large files?](#134-how-do-http-range-requests-help-with-large-files)
- [135: How does adaptive streaming reduce network waste?](#135-how-does-adaptive-streaming-reduce-network-waste)
- [136: How can preload hints hurt performance?](#136-how-can-preload-hints-hurt-performance)
- [137: How does the browser decide the order of requests?](#137-how-does-the-browser-decide-the-order-of-requests)
- [138: What performance points matter for gRPC over HTTP/2?](#138-what-performance-points-matter-for-grpc-over-http2)
- [139: How do you choose between WebSockets, SSE and polling for live data?](#139-how-do-you-choose-between-websockets-sse-and-polling-for-live-data)
- [140: What is WebTransport and when does it help?](#140-what-is-webtransport-and-when-does-it-help)
- [141: How does Happy Eyeballs help when IPv6 is slow?](#141-how-does-happy-eyeballs-help-when-ipv6-is-slow)
- [142: Does DNS over HTTPS make pages slower?](#142-does-dns-over-https-make-pages-slower)
- [143: How do DNS TTL values affect failover and performance?](#143-how-do-dns-ttl-values-affect-failover-and-performance)
- [144: What is anycast, and how do CDNs use it?](#144-what-is-anycast-and-how-do-cdns-use-it)
- [145: When can compression make a small response bigger?](#145-when-can-compression-make-a-small-response-bigger)
- [146: How do you set a network performance budget?](#146-how-do-you-set-a-network-performance-budget)
- [147: Scenario: TTFB is 1.2 seconds in Asia but 200 ms in your home region. What do you check?](#147-scenario-ttfb-is-12-seconds-in-asia-but-200-ms-in-your-home-region-what-do-you-check)
- [148: Scenario: After moving a Node.js service behind a load balancer, users see random 502 errors. What is the likely cause?](#148-scenario-after-moving-a-nodejs-service-behind-a-load-balancer-users-see-random-502-errors-what-is-the-likely-cause)
- [149: Scenario: A mobile API returns large JSON, and users on slow networks wait a long time. How do you speed it up?](#149-scenario-a-mobile-api-returns-large-json-and-users-on-slow-networks-wait-a-long-time-how-do-you-speed-it-up)
- [150: Scenario: A live dashboard has 10,000 connected clients. How do you keep the network cost low?](#150-scenario-a-live-dashboard-has-10000-connected-clients-how-do-you-keep-the-network-cost-low)

---

# Easy Questions (1-50)

## 1: What is the difference between latency and bandwidth?

Latency is the time one packet takes to travel from the client to the server and back. Bandwidth is how much data can move per second. A page that makes many small requests usually suffers from latency, while a large file download usually depends on bandwidth. Buying a faster connection does little for a slow round trip.

## 2: What is Time to First Byte (TTFB) and how do you measure it?

TTFB is the time from the start of a navigation to the moment the browser receives the first byte of the response. It includes redirects, DNS lookup, the TCP and TLS handshakes, the server work and the trip back. You can read it from the Navigation Timing API:

```js
const [nav] = performance.getEntriesByType("navigation");
console.log("TTFB (ms):", nav.responseStart);
```

A high TTFB often means a slow server, a slow database query, a missing cache or a long distance to the server.

## 3: What are the main differences between HTTP/1.1, HTTP/2 and HTTP/3?

HTTP/1.1 handles one request at a time on each connection, so browsers open several connections to the same host. HTTP/2 sends many requests as streams over one TCP connection and compresses headers with HPACK. HTTP/3 runs over QUIC, which is built on UDP, and removes the TCP-level blocking that HTTP/2 still has.

## 4: What is head-of-line blocking?

It happens when one delayed item holds up everything queued behind it. In HTTP/1.1 a slow response blocks the next response on the same connection. HTTP/2 solves that at the HTTP level, but TCP still sees one byte stream, so one lost packet stalls every stream. HTTP/3 avoids this because QUIC tracks each stream separately.

## 5: Why do round trips often matter more than bytes for small resources?

Each round trip costs a full network latency, which can be 100 ms or more on mobile networks. A small file that fits in one packet takes one round trip no matter how small it is. Connection setup adds several more round trips before any data flows. Cutting requests and handshakes often saves more time than cutting bytes.

## 6: What happens during a DNS lookup, and why does it slow pages down?

The browser turns a hostname such as `api.example.com` into an IP address by asking a DNS resolver. The answer is cached for a while, but the first lookup for each new host still costs a network round trip. Every extra third-party host adds another lookup. Fewer hosts, `dns-prefetch` and `preconnect` all reduce this cost.

## 7: What is the TCP three-way handshake?

Before any data is sent, the client sends a SYN, the server answers with SYN-ACK, and the client replies with ACK. That costs one full round trip. Only after this does the TLS handshake start, so a new HTTPS connection needs at least two round trips before the first request can be sent.

## 8: How much does the TLS handshake cost?

TLS 1.3 completes a full handshake in one round trip. TLS 1.2 usually needs two. Session resumption and 0-RTT can cut the cost further on repeat visits. Since TLS 1.3 is the default in current browsers and servers, the handshake cost is mostly one round trip plus the certificate check.

## 9: What is connection keep-alive?

Keep-alive means the client reuses an open TCP and TLS connection for more than one request instead of closing it after each response. HTTP/1.1 connections are persistent by default. Reusing a connection skips the DNS, TCP and TLS setup for every later request, which saves several round trips.

## 10: What is multiplexing?

Multiplexing sends several requests and responses at the same time over one connection. Their frames or packets are interleaved, so a slow response does not block the others at the HTTP layer. HTTP/2 and HTTP/3 both support multiplexing, and HTTP/1.1 does not.

## 11: What do HPACK and QPACK do?

HPACK compresses HTTP/2 headers, and QPACK does the same job for HTTP/3. Both keep a table of headers seen earlier on the connection, so repeated headers such as `user-agent` and `accept` cost only a few bytes after the first request. This is why headers matter less than they used to on HTTP/2 and HTTP/3.

## 12: Why can large cookies slow down a site?

The browser sends cookies for a domain with every request to that domain, including requests for images, scripts and API calls. A 4 KB cookie adds 4 KB to each of those requests, and that cost is paid before the server does any work. Keep cookies small, and serve static assets from a domain that does not set cookies.

## 13: Which compression encodings are used on the web?

The server picks one encoding for the response and names it in the `Content-Encoding` header. The most common values are `gzip`, `br` (Brotli) and `zstd`. The browser lists what it supports in the `Accept-Encoding` request header, and the server should choose from that list.

## 14: How is Brotli different from gzip?

Brotli usually makes text files such as HTML, CSS and JavaScript smaller than gzip does, often by a noticeable margin at similar quality levels. It is supported by all modern browsers. Browsers only accept `br` over HTTPS, so Brotli does not help on plain HTTP pages.

## 15: What is zstd and where does it fit?

Zstandard (zstd) is a compression format that is fast to compress and very fast to decompress. Recent versions of Chrome and some other browsers accept `Content-Encoding: zstd`. It is a good choice for dynamic responses when the client supports it, and you should keep gzip or Brotli as fallbacks.

## 16: Which files should you not compress?

Files that are already compressed, such as JPEG, PNG, WebP, AVIF, WOFF2, MP4 and ZIP, should not be compressed again. Compressing them uses CPU and usually gives a size that is the same or slightly bigger. Text formats such as HTML, CSS, JavaScript, JSON and SVG are the ones that benefit.

## 17: How do you compress responses in plain Node.js?

Read the `Accept-Encoding` header, pick the best encoding the client supports, and set `Content-Encoding` only when the compressed data is ready. Brotli quality 4 is a sensible setting for responses built on each request.

```js
const http = require("node:http");
const zlib = require("node:zlib");

const body = "<h1>Hello</h1>".repeat(500);

http
  .createServer((req, res) => {
    const accept = req.headers["accept-encoding"] || "";
    res.setHeader("Content-Type", "text/html; charset=utf-8");
    res.setHeader("Vary", "Accept-Encoding");

    if (accept.includes("br")) {
      zlib.brotliCompress(
        body,
        {
          params: { [zlib.constants.BROTLI_PARAM_QUALITY]: 4 },
        },
        (err, data) => {
          if (err) return res.end(body);
          res.setHeader("Content-Encoding", "br");
          res.end(data);
        },
      );
    } else if (accept.includes("gzip")) {
      zlib.gzip(body, (err, data) => {
        if (err) return res.end(body);
        res.setHeader("Content-Encoding", "gzip");
        res.end(data);
      });
    } else {
      res.end(body);
    }
  })
  .listen(3000);
```

## 18: What does the Vary header do for compressed responses?

`Vary: Accept-Encoding` tells caches that the response depends on the request's encoding. Without it, a browser cache or CDN can store the gzip version and send it to a client that asked for Brotli, or send compressed bytes to a client that cannot read them. Always send `Vary` when the encoding changes by request.

## 19: What is a CDN and how does it make a site faster?

A content delivery network is a set of edge servers spread around the world. It caches responses close to users, so the round trip is shorter and the origin server gets fewer requests. CDNs also terminate TLS near the user, and many support HTTP/2, HTTP/3 and Brotli without any changes to your app.

## 20: What is a cache hit ratio and why should you track it?

The cache hit ratio is the share of requests answered from the cache instead of the origin. A higher ratio means lower latency, less load on your servers and lower bandwidth cost. A low ratio often has a cause such as unique query strings, cookies that vary the cache key or very short TTLs.

## 21: What does the Cache-Control header do?

`Cache-Control` tells browsers and shared caches how long a response can be reused and who may store it. Common directives include `max-age`, `s-maxage` (for shared caches such as CDNs), `public`, `private`, `no-cache` (revalidate before use) and `no-store` (never store). Hashed static files can use `public, max-age=31536000, immutable`.

## 22: What is an ETag?

An ETag is a version identifier that the server sends with a response, often a hash of the content. The browser sends it back in an `If-None-Match` header on the next request. If the content has not changed, the server can skip the body. ETags save bandwidth, but they still cost a round trip for the check.

## 23: What is a 304 Not Modified response?

A 304 means the cached copy is still valid, so the server sends headers only and no body. The browser then uses its stored copy. This saves transfer time and bytes for large resources, but the request still goes to the server, so it does not remove the round trip.

## 24: What does preconnect do?

`preconnect` asks the browser to do the DNS lookup, TCP handshake and TLS handshake for an origin before any request needs it. It is useful for a few critical third-party origins, such as an API or a font host.

```html
<link rel="preconnect" href="https://api.example.com" crossorigin />
```

Use it sparingly. Connections that are opened but never used are wasted, and browsers close them after a short time.

## 25: How is dns-prefetch different from preconnect?

`dns-prefetch` only resolves the hostname. It costs less than `preconnect`, so it is a good choice for less important hosts, such as analytics or ad domains. Use `preconnect` for hosts that the first screen needs right away.

```html
<link rel="dns-prefetch" href="https://metrics.example.com" />
```

## 26: What does preload do, and what happens when you use it wrong?

`preload` tells the browser to fetch a resource now, with high priority, because the current page needs it soon. The `as` attribute tells the browser the resource type, which sets its priority and headers. Fonts must also use `crossorigin`, or the browser downloads them twice.

```html
<link
  rel="preload"
  href="/fonts/inter.woff2"
  as="font"
  type="font/woff2"
  crossorigin
/>
```

## 27: What is prefetch?

`prefetch` downloads a resource at low priority, usually for the next page a user is likely to open. The browser fetches it when it is idle, so it should not compete with resources for the current page. Use it for likely next steps, not for everything.

```html
<link rel="prefetch" href="/checkout.js" />
```

## 28: What is modulepreload?

`modulepreload` is the version of preload for ES modules. It downloads a module and parses it ahead of time, and it can also load the module's imports. It helps when a page loads several modules in a chain, because the browser can find the whole chain early.

```html
<link rel="modulepreload" href="/assets/app.js" />
```

## 29: What is the fetchpriority attribute?

`fetchpriority` lets you set the priority of an image, script, or preload fetch. For example, `fetchpriority="high"` on the hero image tells the browser to load it before less important images. Use `fetchpriority="low"` for images below the fold.

```html
<img src="/hero.avif" alt="Product photo" fetchpriority="high" />
```

## 30: How does lazy loading save network work?

`loading="lazy"` on images and iframes tells the browser to wait until the element is near the viewport before fetching it. Pages with many images download only what the user will see first. Do not lazy load the main image that makes up the largest visible content, because that delays the largest contentful paint.

## 31: What is the 103 Early Hints status code?

A 103 response is an informational response that the server sends before the final response. It carries `Link` headers that name resources the page will need, such as CSS and JavaScript. The browser can start downloading them while the server is still building the HTML. This helps when the server takes a long time to answer.

## 32: How do you send 103 Early Hints from Node.js?

Node.js has `response.writeEarlyHints()`, available from Node.js 18.11. Call it before the final `writeHead`. The browser starts the preloads, and then the full response comes later.

```js
const http = require("node:http");

http
  .createServer((req, res) => {
    res.writeEarlyHints({
      link: [
        "</app.css>; rel=preload; as=style",
        "</app.js>; rel=preload; as=script",
      ],
    });

    // Slow work, such as a database query, happens here.
    setTimeout(() => {
      res.writeHead(200, { "Content-Type": "text/html; charset=utf-8" });
      res.end(
        '<!doctype html><link rel="stylesheet" href="/app.css"><script src="/app.js"></script>',
      );
    }, 300);
  })
  .listen(3000);
```

## 33: What is HTTP/3 and why is it built on UDP?

HTTP/3 uses QUIC as its transport, and QUIC runs on UDP. QUIC is built in user space, so it can change faster than TCP, which is built into operating system kernels and is slow to update. QUIC also includes TLS 1.3 in its handshake, so the connection setup is shorter than TCP plus TLS.

## 34: How does a browser find out that a server supports HTTP/3?

The server advertises HTTP/3 with an `Alt-Svc` response header, such as `Alt-Svc: h3=":443"; ma=86400`. The browser connects over HTTP/2 or HTTP/1.1 first, reads the header, and then tries HTTP/3 for later requests. Newer setups can also publish HTTPS DNS records that advertise HTTP/3 before the first connection.

## 35: What is 0-RTT?

0-RTT lets a client send application data in its first packet on a resumed TLS 1.3 or QUIC connection, without waiting for the handshake. It saves one round trip. The data can be replayed by an attacker, so servers should accept 0-RTT only for safe, repeatable requests such as `GET`.

## 36: What was server push, and why is it rarely used now?

HTTP/2 server push let a server send a resource before the browser asked for it. In practice it often sent files the browser already had cached. Chrome removed support in 2022. Teams now use `Link` preload headers, 103 Early Hints and `preload` tags instead.

## 37: How does minification help network speed?

Minification removes whitespace, comments and long names from JavaScript and CSS, so there are fewer bytes to send. Compression then works on the smaller text, and the saving adds up. Minification and compression are separate steps, and you should use both.

## 38: What is round-trip time (RTT)?

RTT is the time a small packet takes to go from one host to another and back. It is the basic unit for network cost. Connection setup, first byte delay and many browser timings are counted in RTTs. If the RTT to a server is 150 ms, a new HTTPS connection costs at least 300 ms before the first request is sent.

## 39: What is TCP slow start?

A new TCP connection starts by sending a small amount of data and doubles the amount on each round trip until it reaches the network's limit. That is why a new connection is slow for the first few kilobytes. Reusing an existing connection avoids the slow start cost for later responses.

## 40: What is the initial congestion window?

The congestion window is how many packets a sender can have in flight before it gets an acknowledgment. The initial window is the starting value. Modern systems use about 10 segments by default (RFC 6928). A response that fits in the first window arrives in one round trip after the handshake.

## 41: How can a service worker improve network performance?

A service worker sits between the page and the network, and it can answer requests from the Cache Storage API. Cached pages and assets can be shown in milliseconds, even on a slow connection. Use a service worker for assets that rarely change, and be careful with HTML caching, because stale pages can confuse users.

## 42: How do you read the network timing of each resource in the browser?

The Resource Timing API returns one entry per resource. Each entry has timing fields such as `domainLookupStart`, `connectStart`, `responseStart` and `responseEnd`, plus sizes such as `transferSize` and `decodedBodySize`. A `transferSize` of 0 usually means the browser used its cache.

```js
const resources = performance.getEntriesByType("resource");

for (const r of resources) {
  console.log(r.name, {
    dns: r.domainLookupEnd - r.domainLookupStart,
    connect: r.connectEnd - r.connectStart,
    ttfb: r.responseStart - r.requestStart,
    transferBytes: r.transferSize,
  });
}
```

## 43: Why is a compressed JavaScript bundle still slow to load?

Compression only reduces the download size. The browser still has to decompress the file, parse it and run it on the main thread. A 300 KB bundle that compresses to 90 KB still costs time to parse and execute, especially on phones. Keep bundles small and split code so the page loads only what it needs.

## 44: What is a request waterfall?

A waterfall is a chart of requests over time, where one request starts only after another one finishes. A common example is a script that loads, then requests data, then loads an image from that data. Preloading, inlining critical data and avoiding chained imports shorten the waterfall.

## 45: What is a CORS preflight request, and why does it cost time?

For some cross-origin requests, such as ones with custom headers or methods like `PUT`, the browser first sends an `OPTIONS` request to ask permission. That adds a round trip before the real request. Setting `Access-Control-Max-Age` lets the browser reuse the answer, and browsers cap that value.

## 46: Why do redirect chains hurt performance?

Each redirect is a full extra request, and a redirect to a new host also adds DNS, TCP and TLS setup. A chain such as `http` to `https` to `www` to a final path can add several hundred milliseconds. Link to the final URL directly, and make the redirect rules one hop long.

## 47: What does the Content-Length header do?

`Content-Length` gives the size of the response body in bytes. The client can show progress and knows when the body ends. Without it, HTTP/1.1 uses chunked transfer encoding, and HTTP/2 and HTTP/3 use their own framing. A correct length helps the browser plan how much data to expect.

## 48: How do you check which protocol and encoding a response used in Chrome DevTools?

Open the Network panel and enable the Protocol column, which shows values such as `h2` and `h3`. The Content-Encoding header in the response headers tells you the compression. The Size column shows the transfer size and the uncompressed size, so you can see how much compression saved.

## 49: Why do WebP and AVIF help network performance?

WebP and AVIF are image formats that usually give smaller files than JPEG or PNG at a similar visual quality. Smaller images reduce the number of bytes on slow connections and improve the largest contentful paint. Serve them with a fallback, or use the `picture` element and let the browser choose.

## 50: Why should you subset fonts and use WOFF2?

A font file often includes characters that a page never uses. Subsetting keeps only the glyphs your language and pages need, which can cut the font size by a large amount. WOFF2 is a compressed font format that browsers support, and it is smaller than WOFF or TTF.

# Moderate Questions (51-100)

## 51: How do you choose a Brotli quality level for responses?

Brotli goes from 0 to 11. Quality 11 gives the smallest output but is very slow, so it suits files compressed once at build time. For responses compressed on each request, quality 4 to 6 gives a good balance of size and CPU time. Measure both the output size and the time on your real responses before you pick a value.

## 52: What is pre-compression, and how does it help?

Pre-compression means you create `.br` and `.gz` versions of static files at build time, usually with the highest quality setting. The server then sends the stored file that matches `Accept-Encoding`, and it spends no CPU on compression at request time. Most CDNs and static hosts can serve these files directly.

## 53: What is the CPU cost of compressing on the fly, and where should it run?

Compression uses CPU on every response unless the result is cached. On a busy origin, high Brotli levels can use a large share of the CPU, and that slows the response itself. Compress at the CDN edge or in a reverse proxy, cache the result, and keep the origin to fast levels.

## 54: Why do requests fail with 502 errors when Node.js sits behind a load balancer?

Node.js closes idle keep-alive sockets after `server.keepAliveTimeout`, which is 5 seconds by default. If the load balancer keeps an idle connection for longer, it may send a request on a socket that Node has just closed. The fix is to set `keepAliveTimeout` higher than the load balancer's idle timeout.

```js
const http = require("node:http");

const server = http.createServer(handler);
server.keepAliveTimeout = 65_000; // above the load balancer idle timeout
server.listen(3000);

function handler(req, res) {
  res.end("ok");
}
```

## 55: How do you reuse connections for outgoing requests in Node.js?

The `http` and `https` modules use a global agent. Node.js enabled keep-alive by default on the global agent in version 19. For your own pool, create an `Agent` with `keepAlive: true` and a `maxSockets` limit, and pass it to each request.

```js
const https = require("node:https");

const agent = new https.Agent({ keepAlive: true, maxSockets: 50 });

https.get("https://api.example.com/items", { agent }, (res) => {
  res.resume();
  console.log(res.statusCode);
});
```

## 56: How do you serve HTTP/2 in Node.js?

Use `node:http2` and `createSecureServer`, which requires TLS. Browsers only speak HTTP/2 over TLS in practice. Setting `allowHTTP1: true` lets older clients connect over HTTP/1.1 on the same port.

```js
const http2 = require("node:http2");
const fs = require("node:fs");

const server = http2.createSecureServer({
  key: fs.readFileSync("key.pem"),
  cert: fs.readFileSync("cert.pem"),
  allowHTTP1: true,
});

server.on("stream", (stream, headers) => {
  stream.respond({ ":status": 200, "content-type": "text/plain" });
  stream.end("hello over http/2");
});

server.listen(8443);
```

## 57: Why does domain sharding hurt HTTP/2?

Domain sharding spreads assets across several hostnames to get more parallel connections on HTTP/1.1. HTTP/2 uses one connection per host, so extra hosts mean extra DNS lookups, TCP connections and TLS handshakes, and they stop the streams from sharing one congestion window. Serve assets from one or two hosts instead.

## 58: Is bundling still useful with HTTP/2?

Yes, but for different reasons than before. HTTP/2 makes many small files cheaper, so bundling is no longer needed to avoid the connection limit. A bundle still compresses better as one file, though, and it avoids per-request overhead and waterfalls. Split bundles by route, not into hundreds of tiny files.

## 59: What is HTTP/2 connection coalescing?

Coalescing means the browser reuses one HTTP/2 connection for several hostnames when they resolve to the same IP address and the TLS certificate covers all of them. This saves handshakes. You can use it to reduce connections, but only when the hostnames really share the same server and certificate.

## 60: What are the risks of too many preconnect hints?

Each preconnect opens a TCP and TLS connection that competes with the requests for the current page. If the origin is never used, the connection is wasted, and the browser's limit on sockets may block more important requests. Limit preconnect to the two or three origins that the first screen needs.

## 61: How do you avoid preload mistakes?

Check that `as` is correct, because the wrong value can make the browser fetch the file twice. Add `crossorigin` to font preloads and to any fetch made with CORS, so the preload matches the real request. Preload only resources the page uses soon, and check the Network panel to confirm each preload is used.

## 62: What is the Priority header in HTTP?

The Priority header, defined in RFC 9218, sends the client's request for importance as two values. `u` sets urgency from 0 (most urgent) to 7 (least), and `i` tells the server whether the response can be sent in parts. Servers can use it to order responses on HTTP/2 and HTTP/3. Browser support is still growing, so treat it as a hint.

## 63: Which resources are good candidates for 103 Early Hints?

Early Hints work best for the files that the HTML will certainly need, such as the main CSS, the main JavaScript and the hero image. Send them when the page takes a long time to render on the server. Do not send hints for files that depend on the user or that may change between the hint and the response.

## 64: How should you set caching for hashed assets and for HTML?

Hashed files such as `app.4f9c2.js` never change, so they can use `Cache-Control: public, max-age=31536000, immutable`. The HTML that points to them should be short-lived or revalidated, for example `Cache-Control: no-cache`. This way users get new code right away and the static files stay cached.

## 65: What do stale-while-revalidate and stale-if-error do?

`stale-while-revalidate` lets a cache return an expired response at once while it fetches a fresh copy in the background. `stale-if-error` lets the cache serve an expired response when the origin fails. Both raise the cache hit rate and keep pages fast, and they accept that some users see slightly old content.

```js
res.setHeader(
  "Cache-Control",
  "public, max-age=60, stale-while-revalidate=300, stale-if-error=86400",
);
```

## 66: How do query strings and cookies affect CDN caching?

A CDN builds a cache key from the URL, and by default it may include the full query string. Tracking parameters such as `utm_source` create many keys for the same page, and cookies can split the cache per user. Strip tracking parameters at the edge, and cache only the cookies and headers that really change the response.

## 67: What is origin shielding or tiered caching?

Origin shielding adds one extra cache layer between the regional edge caches and your origin. When many edges miss at once, only the shield sends the request to the origin. This cuts origin load and makes a cache miss cheaper, especially for content that many regions request.

## 68: How do you invalidate CDN caches without slowing down users?

Purging a path or a tag is fast, but it is only needed for content that cannot be versioned. For assets, change the file name, so the old copy stays cached and the new one is fetched once. For HTML and API responses, use short TTLs, stale-while-revalidate, or tag-based purge after an update.

## 69: How do you show backend timing in the browser?

Send a `Server-Timing` header from the server. The browser exposes its values in the `serverTiming` list of each resource's timing entry, so you can split TTFB into server work and network time.

```js
// Server
res.setHeader(
  "Server-Timing",
  'db;dur=53;desc="Database", app;dur=12;desc="Render"',
);

// Browser
const [nav] = performance.getEntriesByType("navigation");
const timings = nav.serverTiming || [];
console.log(timings.map((t) => `${t.name}: ${t.duration} ms`));
```

## 70: How do you collect real user network timings?

Use the Navigation Timing API for page loads and the Resource Timing API for individual requests, and send them to your analytics. `PerformanceObserver` lets you record entries as they arrive, and `buffered: true` includes entries from before the observer was created. Field data from real users is more useful than a single lab test.

```js
new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    navigator.sendBeacon(
      "/metrics",
      JSON.stringify({
        ttfb: entry.responseStart,
        dns: entry.domainLookupEnd - entry.domainLookupStart,
        tcp: entry.connectEnd - entry.connectStart,
      }),
    );
  }
}).observe({ type: "navigation", buffered: true });
```

## 71: How do you find out which part of a slow first request is the problem?

Split the time before the first byte into its parts. DNS time is `domainLookupEnd - domainLookupStart`, connection time is `connectEnd - connectStart`, and the TLS part is `connectEnd - secureConnectionStart`. If those are small and `responseStart` is still high, the time is spent on the server, so look at the application and database.

## 72: Why can slow DNS lookups stall a Node.js server?

Node.js resolves hostnames in `dns.lookup()` through the libuv thread pool, which has 4 threads by default. Many slow lookups can fill the pool and delay file reads, crypto and other work that also uses it. Use `dns.resolve()` for network lookups, cache results, or raise the pool size with `UV_THREADPOOL_SIZE`.

## 73: What changed about the default HTTP agent in Node.js 19?

Node.js 19 made keep-alive the default for the global HTTP agent. Before that, each outgoing request could open a new connection and close it when done. Now outgoing requests reuse sockets by default. If you still see many open sockets, check `maxSockets`, which is unlimited by default.

## 74: How do you ask the browser to fetch the next page in advance?

The Speculation Rules API lets a page list URLs to prefetch or prerender. Chrome supports it, and other browsers may not, so it is an enhancement. Prerendering loads the whole page in a hidden tab, so use it only for URLs the user will likely open.

```html
<script type="speculationrules">
  {
    "prerender": [
      { "where": { "href_matches": "/products/*" }, "eagerness": "moderate" }
    ]
  }
</script>
```

## 75: How do responsive images cut network cost?

`srcset` and `sizes` let the browser pick the image that fits the screen and pixel density. A phone then downloads a smaller file than a desktop screen. Serve several widths and modern formats, and keep the main image eager so it loads fast.

```html
<img
  src="/photo-800.webp"
  srcset="/photo-400.webp 400w, /photo-800.webp 800w, /photo-1600.webp 1600w"
  sizes="(max-width: 600px) 100vw, 50vw"
  alt="Product photo"
/>
```

## 76: How should you load web fonts to avoid slow text?

Preload the one font used for the first screen, and set `font-display: swap` so text shows in a fallback font while the web font loads. Limit the number of font files and weights, and subset them. Each extra weight is another download that can delay the page.

## 77: How do you reduce the number of API requests a page makes?

Batch related items into one request, or let the server return the data a page needs in one response. GraphQL persisted queries and REST endpoints that return nested data both help. Measure the request count per page before and after, because each request has latency and overhead.

## 78: How do you keep API payloads small?

Return only the fields the client uses, support sparse field selection, and paginate long lists. Use gzip or Brotli on JSON responses, since JSON compresses well. Avoid sending large nested objects that the screen never shows.

## 79: Why might a server limit the number of concurrent HTTP/2 streams?

Each stream uses memory, buffers and CPU on the server. If clients open too many streams, a server can run short of resources and slow down for everyone. The server sets `SETTINGS_MAX_CONCURRENT_STREAMS` to limit this. Choose a limit based on load tests, not on a guess.

## 80: Why should you flush HTML early when you stream a response?

Flushing sends the first part of the page, such as the head and the CSS links, before the server finishes building the rest. The browser can start loading CSS and fonts while the server works. Use `res.flushHeaders()` to send headers early in Node.js, and write the page in chunks.

```js
res.writeHead(200, { "Content-Type": "text/html; charset=utf-8" });
res.write('<!doctype html><link rel="stylesheet" href="/app.css"><body>');
res.flushHeaders();
// Write the rest of the page as the data becomes ready.
res.end("</body>");
```

## 81: How do you compress a stream without loading the whole response into memory?

Use `stream.pipeline()` with a Brotli or gzip transform. Data is compressed and sent in chunks as it is produced, so the server does not hold the whole body in memory. `pipeline` also cleans up the streams if one of them fails.

```js
const { pipeline } = require("node:stream");
const zlib = require("node:zlib");
const fs = require("node:fs");

function sendCompressed(req, res, filePath) {
  res.setHeader("Content-Encoding", "gzip");
  res.setHeader("Vary", "Accept-Encoding");
  pipeline(fs.createReadStream(filePath), zlib.createGzip(), res, (err) => {
    if (err) console.error("stream failed", err);
  });
}
```

## 82: Why did HTTP/1.1 pipelining fail in browsers?

Pipelining sent several requests on one connection without waiting for each response. The server had to send responses in order, so one slow response blocked the rest, and some proxies broke it. Browsers turned it off, and HTTP/2 multiplexing solved the problem properly.

## 83: How do you retry requests without making a slow service slower?

Retry only idempotent requests, and use exponential backoff with jitter, so many clients do not retry at the same moment. Cap the number of attempts and the total time. Blind retries increase the load on a service that is already struggling.

```js
async function fetchWithRetry(url, attempts = 3) {
  for (let i = 0; i < attempts; i++) {
    try {
      const res = await fetch(url, { signal: AbortSignal.timeout(2000) });
      if (res.ok) return res;
    } catch (err) {
      if (i === attempts - 1) throw err;
    }
    const delay = 2 ** i * 100 + Math.random() * 100;
    await new Promise((r) => setTimeout(r, delay));
  }
  throw new Error("request failed");
}
```

## 84: What is a hedged request?

A hedged request sends a second copy of a request to another server if the first one has not answered after a set delay, then uses whichever answer comes first. It cuts tail latency, but it adds load, so use it only for slow, read-only calls. Cancel the slower copy when the first one returns.

## 85: How do you set a timeout on fetch?

Use `AbortSignal.timeout()` with the `signal` option. It aborts the request after the given number of milliseconds, so a slow server cannot hold a page or a worker forever.

```js
const res = await fetch("https://api.example.com/items", {
  signal: AbortSignal.timeout(3000),
});
```

## 86: How do you limit parallel requests in plain JavaScript?

Run requests through a small worker pool, so only a fixed number are in flight at once. This keeps the browser from opening too many connections and keeps the server from getting a burst of traffic. Libraries exist for this, but the pattern is short enough to write yourself.

```js
async function mapLimit(items, limit, fn) {
  const results = [];
  let next = 0;

  async function worker() {
    while (next < items.length) {
      const i = next++;
      results[i] = await fn(items[i]);
    }
  }

  await Promise.all(Array.from({ length: limit }, worker));
  return results;
}

// Usage: at most 4 requests at a time.
// await mapLimit(urls, 4, (u) => fetch(u).then((r) => r.json()));
```

## 87: What does the cost of TLS on a server look like, and how do you reduce it?

The TLS handshake uses CPU for key exchange, and that cost grows with new connections. Session resumption with tickets skips most of the work for returning clients. Modern CPUs have AES hardware support, which makes bulk encryption cheap. Keep connections alive and enable resumption before you add servers.

## 88: How do certificate chains affect page load time?

The server sends the certificate and any intermediate certificates during the handshake. A long chain adds bytes to the first flight, which can add a round trip on slow links. Use the shortest valid chain, and make sure the server sends the intermediate certificates so clients do not fetch them.

## 89: What is ALPN?

ALPN (Application-Layer Protocol Negotiation) is a TLS extension. The client lists the protocols it supports, such as `h2` and `http/1.1`, and the server picks one during the handshake. ALPN means HTTP/2 starts with no extra round trip, which is why it is used instead of an upgrade request.

## 90: What is the Beacon API and when should you use it for analytics?

`navigator.sendBeacon()` sends a small POST request that the browser completes even when the page is closing. It does not block the page or wait for a response. Use it for analytics and logs at page exit, and keep the payload small. It is not designed for large uploads.

```js
document.addEventListener("visibilitychange", () => {
  if (document.visibilityState === "hidden") {
    navigator.sendBeacon("/analytics", JSON.stringify({ event: "leave" }));
  }
});
```

## 91: Why does Nagle's algorithm matter for low-latency APIs?

Nagle's algorithm holds back small TCP writes until earlier data is acknowledged, so small responses can wait for a delayed ACK. Setting `TCP_NODELAY`, which Node.js exposes as `socket.setNoDelay(true)`, sends small writes at once. Use it for latency-sensitive APIs that send small messages.

## 92: How do third-party scripts hurt network performance?

Each third-party script adds DNS lookups, connections and requests, and it can load more scripts. Those requests can also block rendering if they are not marked `async` or `defer`. Load non-essential scripts after the page is interactive, and count third-party requests as a budget.

## 93: What is a facade for embedded content?

A facade shows a static image or button in place of an iframe, such as a video player, and loads the real embed only after the user clicks. The page avoids several connections and large scripts on load. This pattern can save hundreds of kilobytes on each page that has an embed.

## 94: How do you use Early-Data safely on the server?

When 0-RTT is enabled, a proxy marks early requests with the `Early-Data: 1` header (RFC 8470). The origin should answer those requests only if they are safe to replay, such as `GET` requests that have no side effects. For other requests, return `425 Too Early` so the client retries after the handshake.

## 95: How do you find the slow request in a page's network waterfall?

Sort the Network panel by start time and look for the longest bar before the response starts. The timing bar for each request is split into segments for DNS, connect, TLS, waiting for the first byte and download, and the waiting segment is mostly server time. A long wait on one request, which blocks others, is usually the bottleneck to fix first.

## 96: How does a CDN help with Early Hints?

A CDN can cache the HTML and send a 103 response from the edge before the origin responds. It uses the Link headers from the last origin response, so the browser starts downloading assets while the origin answers. This needs care, because the hints must match the current build.

## 97: Why should you use a tag-based purge for API responses?

Tag-based purge lets you mark responses with tags, such as `product:42`, and then clear every cached response with that tag in one call. You avoid listing every URL that contains a product. Many CDNs support tags through a response header, but the header name depends on the vendor.

## 98: How do you keep large JSON responses fast on mobile?

Send less data, compress the JSON, and cache it on a CDN. Stream large lists or page them, so the first items render early. Measure the transfer size and the time to parse on a mid-range phone, since parsing can take longer than the download.

## 99: How do you use Node.js to measure compression ratio and CPU time?

Time the compression function with `process.hrtime.bigint()` and compare the input and output sizes. Run it on real payloads, because text, JSON and images behave differently. The result shows how much CPU each level costs and how much size it saves.

```js
const zlib = require("node:zlib");

function measure(buf, quality) {
  const start = process.hrtime.bigint();
  const out = zlib.brotliCompressSync(buf, {
    params: { [zlib.constants.BROTLI_PARAM_QUALITY]: quality },
  });
  const ms = Number(process.hrtime.bigint() - start) / 1e6;
  return { quality, bytes: out.length, ms: ms.toFixed(2) };
}

const sample = Buffer.from(
  JSON.stringify(Array.from({ length: 5000 }, (_, i) => ({ id: i }))),
);
for (const q of [4, 6, 9, 11]) console.log(measure(sample, q));
```

## 100: What is the difference between lab tests and field data for network performance?

Lab tests run on one machine, with a fixed network profile, so they are repeatable and good for finding regressions. Field data comes from real users on real networks, and it shows the slow tail that lab tests miss. Use lab tests to debug and field data to decide what to improve. Core Web Vitals in search and analytics use the field data.

# Advanced Questions (101-150)

## 101: How does a QUIC connection survive a change of network?

QUIC identifies a connection with connection IDs, not with the client's IP address and port. When a phone moves from Wi-Fi to cellular, the client can keep using the same connection ID from the new address. TCP connections break in the same situation, so the client must reconnect and pay the handshake cost again.

## 102: How does QUIC detect and recover from packet loss?

QUIC gives each packet a unique packet number, even when it resends the data, so an acknowledgment is never ambiguous. It uses a probe timeout (PTO) to send a probe when no acknowledgment arrives, instead of waiting for a long retransmission timer. Loss in one stream does not block the data for other streams.

## 103: Why do some networks block or slow down UDP traffic, and how does that affect HTTP/3?

Some firewalls and corporate networks block UDP port 443 or rate-limit it. A browser that cannot reach the server over HTTP/3 falls back to HTTP/2 over TCP, so the page still loads but without the gain. Track the share of requests that use HTTP/3 in your field data, and check that your load balancer and firewall allow UDP.

## 104: What is congestion control, and why does it set the real throughput?

Congestion control decides how fast a sender transmits, based on signs of loss or delay. A sender that is too fast fills the router queues, and a sender that is too slow wastes capacity. The result is that a single connection rarely reaches the full link speed on its own, especially at the start of a transfer.

## 105: How do CUBIC and BBR differ, and when does BBR help?

CUBIC is the default loss-based algorithm in Linux and many other systems. It grows the window until it sees loss, which can fill queues and add latency. BBR estimates the bandwidth and the minimum round-trip time, and it paces packets to match them. BBR often helps on long or lossy paths, but it can be unfair to other flows, so test it on your own traffic.

## 106: What is bufferbloat and how does it affect latency?

Bufferbloat is when routers or modems hold too many packets in large queues. Throughput looks fine, but latency under load rises to hundreds of milliseconds. Active queue management, such as CoDel and FQ-CoDel, keeps queues short. For your app, it means a file upload can make every other request slow on the same link.

## 107: How do HTTP/2 flow-control windows limit download speed?

Each stream and the connection have a flow-control window, which is the amount of data the receiver accepts before it sends a WINDOW_UPDATE. A small window stops the sender even when the network has room, so large downloads go slowly. Node.js exposes HTTP/2 settings such as `initialWindowSize`, and raising them can help large transfers on fast, long links.

## 108: How do you calculate the window size needed for a long link?

The bandwidth-delay product tells you how much data must be in flight to fill the link: bandwidth times round-trip time. For 100 Mbps and a 100 ms RTT, the result is 10 Mbit, or 1.25 MB. A window smaller than that caps the speed, no matter how fast the link is.

## 109: How do TLS record sizes affect time to first byte?

TLS splits data into records, and the receiver can only decrypt a record once all of it has arrived. Large records use the CPU and bytes well, but the first byte waits for the full record to arrive. Smaller records at the start of a response can reduce the time to first byte on slow links. Most servers use the default and do not tune this.

## 110: How do session tickets help TLS performance, and what is the risk?

Session tickets let the server store the session state on the client side, encrypted with a server key. A returning client sends the ticket and skips the full key exchange. The risk is that a stolen key lets someone decrypt past sessions, so rotate ticket keys regularly and keep the rotation window short.

## 111: What is certificate compression?

RFC 8879 lets the server compress the certificate chain during the TLS handshake. The client advertises the algorithms it supports, such as Brotli. Smaller handshakes fit in fewer packets, which can save a round trip on connections that start slowly. Check that your TLS library and load balancer support it before you rely on it.

## 112: Why do post-quantum key exchanges affect handshake performance?

Post-quantum hybrid key exchange sends larger key shares in the ClientHello, which is the first message of the handshake. The bigger message may need more packets, and some middleboxes break on it. Browsers and servers that use these methods must plan for the extra bytes, especially on slow connections.

## 113: What does HTTP/3 cost a server compared to HTTP/2?

QUIC runs in user space, so the server handles each packet separately and uses more CPU than TCP, which the kernel and network cards can offload. Techniques such as UDP segmentation offload (GSO) and larger socket buffers reduce that cost. Measure CPU per request and per gigabit before you move all traffic to HTTP/3.

## 114: How do you protect the origin from a cache stampede?

A cache stampede happens when a popular key expires and many clients miss at once, so all of them hit the origin. Request coalescing (also called single-flight) lets one request fetch the value while the others wait for the same result. Stale-while-revalidate lets the cache keep serving the old value during the refresh.

```js
const inflight = new Map();

async function getCached(key, loader) {
  if (inflight.has(key)) return inflight.get(key);

  const promise = loader(key).finally(() => inflight.delete(key));
  inflight.set(key, promise);
  return promise;
}
```

This works inside one process. Across many servers, coalescing needs to happen at the CDN or in a shared cache layer.

## 115: How do cache keys for personalized pages work at scale?

If the page changes per user, a cache key that includes the user makes the cache useless. A common approach is to cache the shared shell at the edge and fetch the personal part in a separate request, or to use edge-side includes. Keep the cache key limited to the headers and cookies that really change the response.

## 116: What is the HTTP/2 Rapid Reset issue, and why does it matter for performance?

CVE-2023-44487 showed that a client could open and cancel streams very quickly, which made servers do work for each stream without limit. It caused large traffic spikes and denial of service across many vendors. Servers now limit how fast a client can open and reset streams, and you should check that your proxy and server have the fixes.

## 117: How do you reason about tail latency in a service that calls many backends?

If one page calls ten services and each has a 1 percent chance of being slow, the page is slow about 10 percent of the time. Tail latency grows with the number of calls. Reduce fan-out, set timeouts for each call, and use hedged requests or parallel calls with a deadline for the calls that matter most.

## 118: How many connections should a service keep to an upstream?

Little's law gives a simple estimate: concurrency equals throughput times latency. A service with 500 requests per second and a 200 ms upstream latency needs about 100 requests in flight. The pool must be larger than that with some headroom, and each connection costs memory and file descriptors on both sides.

## 119: How do you enable keep-alive between Nginx and an upstream?

Add a `keepalive` directive in the upstream block, use HTTP/1.1 for proxying, and clear the `Connection` header. Without these, Nginx opens a new connection for each proxied request, which adds handshake cost.

```nginx
upstream app {
  server 10.0.0.10:3000;
  keepalive 32;
}

server {
  location / {
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_pass http://app;
  }
}
```

## 120: What is TIME_WAIT, and how can it exhaust ports?

After a TCP connection closes, the side that closed first keeps the socket in TIME_WAIT for a while, which is usually about a minute on Linux. A proxy or load tester that opens many short connections can use up its ephemeral ports. Keep-alive, connection pools and fewer short-lived connections are the main fixes.

## 121: What is the difference between a Layer 4 and a Layer 7 load balancer for performance?

A Layer 4 load balancer forwards TCP or UDP packets without reading HTTP, so it is fast and cheap. A Layer 7 load balancer reads HTTP, can reuse upstream connections, route by path and terminate TLS, but it uses more CPU. Choose L4 for raw throughput and long-lived TCP, and L7 when you need HTTP features or connection reuse.

## 122: How does TLS termination at the edge reduce latency?

When the edge terminates TLS close to the user, the handshake runs over a short distance. The edge keeps a warm connection to the origin, and that connection can be on a fast internal or backbone network. The user waits for the short handshake, not for a long one to the origin.

## 123: Why does Node.js run out of sockets under load?

Each outgoing request that uses a new socket takes a file descriptor and an ephemeral port. Without a limit, a burst of requests can open thousands of sockets, which hit the OS limit and slow everything down. Set `maxSockets` on the agent, reuse connections, and watch the open socket count with metrics.

## 124: Why can a single slow DNS server slow a whole service?

Each new connection, and each cache miss in the resolver, waits for DNS. If the resolver is slow, new connections are slow, and the connection pool cannot refill fast enough. Run a local caching resolver, respect DNS TTLs, and track DNS time as its own metric.

## 125: Why do low-latency APIs turn off Nagle's algorithm?

Nagle's algorithm delays small writes to combine them into larger packets. That is good for bulk transfers, but for a request-response API, it can add a delayed ACK wait of up to hundreds of milliseconds. Setting `TCP_NODELAY` sends small messages at once. Disable it when messages are small and the latency matters more than packet count.

## 126: How does streaming server-side rendering improve perceived speed?

With streaming, the server sends the shell of the page right away, and later sends the slower parts as they finish. The browser paints the first content early, even when some data is still loading. The total work is the same, but the user sees a page sooner. Watch out for buffering in proxies and compression middleware, which can hold the chunks back.

## 127: What trade-offs come with running logic at the edge?

Edge functions run close to the user, so they cut the round trip to the origin. Their start-up time is short, but their CPU and memory limits are small, and they often cannot reach a database in one region quickly. Use the edge for routing, headers, caching and personalization that need little data, and keep heavy queries at the origin.

## 128: How do serverless functions reuse network connections?

A serverless instance can run many invocations, so a database or HTTP client created outside the handler is reused while the instance stays warm. Creating a new client in every invocation adds TLS and connection setup to each request. Keep clients in module scope, and limit how many connections each instance opens, because many instances can exhaust the database.

## 129: How do you reduce connection setup cost to a database over the network?

Use a connection pool, keep connections warm, and place the app in the same region as the database. A proxy in front of the database can hold a pool shared across many short-lived instances. Each TLS handshake to a far database region can cost many round trips, so the pool size and location matter more than the query.

## 130: How does CDN pricing affect performance decisions?

CDNs charge for bandwidth and sometimes for each request. Serving large images or videos from the origin costs more per gigabyte than from the edge, and cache misses add origin egress costs. Higher cache hit rates often cut both latency and the bill, so measure cost per thousand requests with the cache hit ratio.

## 131: How do you tell whether the network is the bottleneck for a page?

Compare TTFB with the time spent after the first byte. If TTFB is high, the server or the handshake is slow. If the download time is high, bandwidth or the response size is the problem. If the page is slow but the network times are short, the bottleneck is most likely parsing, rendering or JavaScript.

## 132: What do p75 and field data mean for Core Web Vitals?

Core Web Vitals are measured from real users, and Google uses the 75th percentile of page loads to judge a page. That means a fix that helps the median user may not help the slowest quarter of users. Track p75 by country, device and connection type, because network problems often hit one group.

## 133: What tools help you see the protocol details of a slow connection?

Use `tcpdump` or Wireshark to see packets, retransmissions and handshake timing. For QUIC, `qlog` files record packet and stream events in a standard format, which tools such as qvis can read. Chrome's `chrome://net-export` captures network logs that include HTTP/2 and QUIC events.

## 134: How do HTTP range requests help with large files?

A `Range` header asks for part of a file, and the server replies with `206 Partial Content`. Clients can resume downloads, seek in media and fetch only the first part of a large file. Parallel range requests can speed up some transfers, but many small ranges add overhead, so test before you use them.

## 135: How does adaptive streaming reduce network waste?

HLS and DASH split a video into short segments at several bitrates. The player measures bandwidth and picks the next segment's quality. This avoids buffering on slow links and avoids sending high bitrate video that the screen cannot show. CDNs cache the segments, so the origin serves each one only once per region.

## 136: How can preload hints hurt performance?

A preload uses bandwidth and a connection at high priority. If it fetches a file that is not needed right away, it can delay the resources that are needed, such as the main CSS or the hero image. Preload only the few resources on the critical path, and check the priority in the waterfall.

## 137: How does the browser decide the order of requests?

Each request gets a priority based on its type, its position in the document and hints such as `fetchpriority`. Scripts and styles in the head are high priority, and images below the fold are lower. The browser may change priorities as the page loads, so use hints to fix the cases where the default is wrong.

## 138: What performance points matter for gRPC over HTTP/2?

gRPC reuses a few long-lived HTTP/2 connections, so connection setup happens rarely. Its binary protobuf messages are small, and HPACK compresses headers. The main risks are a single connection hitting its stream limit, flow-control windows that are too small, and load balancers that spread one connection's streams to one backend. Set deadlines on every call.

## 139: How do you choose between WebSockets, SSE and polling for live data?

Polling is simple but wastes requests when nothing changes. Server-Sent Events are one-way, run over HTTP, and reconnect on their own, which suits feeds and dashboards. WebSockets are two-way and have the least overhead per message, but they need connection management and sticky routing. Choose based on message rate and direction, and measure the cost of idle connections.

## 140: What is WebTransport and when does it help?

WebTransport is an API for sending data over HTTP/3 with streams and datagrams. Datagrams are unreliable and unordered, which suits real-time data such as game state, where a late packet is worse than a lost one. It avoids head-of-line blocking between streams, but it needs HTTP/3 support on the server.

## 141: How does Happy Eyeballs help when IPv6 is slow?

Happy Eyeballs (RFC 8305) starts a connection over IPv6 and, after a short delay, starts one over IPv4. Whichever connects first wins. This keeps a broken IPv6 path from delaying every page load by a long timeout, and it is the default in modern browsers.

## 142: Does DNS over HTTPS make pages slower?

DNS over HTTPS adds a TLS and HTTP connection to the resolver, so the first lookup can cost more than plain DNS. Once the connection is open, lookups are reused, and the cost is often small. The effect depends on the resolver's location and whether the browser caches answers, so measure it on real users.

## 143: How do DNS TTL values affect failover and performance?

A low TTL lets a site move traffic quickly, but resolvers ask again more often, which adds lookup time for users. A high TTL reduces lookups but delays failover. Choose a TTL that matches how fast you need to switch, and keep it at a few minutes for records that change during an incident.

## 144: What is anycast, and how do CDNs use it?

Anycast announces one IP address from many places. Routing sends each user to the nearest location, usually by network distance. CDNs use it so a single address reaches the closest edge, which cuts latency without DNS tricks. A failure at one site moves traffic to the next nearest one.

## 145: When can compression make a small response bigger?

Compression adds headers and a small amount of framing, so a response of a few bytes can grow after compression. Many servers skip compression below a size threshold, often around 1 KB, and compress larger responses. Check the size of real responses before you set the threshold.

## 146: How do you set a network performance budget?

Set limits for each page, such as total bytes, number of requests, number of third-party hosts and number of connections. Include the size after compression, not only the source size. Add a check in CI or in the build that fails when a page goes over the budget, so the limit stays enforced.

## 147: Scenario: TTFB is 1.2 seconds in Asia but 200 ms in your home region. What do you check?

First check whether the requests reach a CDN edge near Asia, or go to the origin across the world. Look at the cache hit ratio for the HTML and whether the cache key includes things that vary. Then check the TLS handshake and whether connections are reused. Add `Server-Timing` to split origin time from network time, and consider an edge cache or a region closer to users.

## 148: Scenario: After moving a Node.js service behind a load balancer, users see random 502 errors. What is the likely cause?

The load balancer probably reuses idle connections for longer than Node.js keeps them open. Node closes an idle socket after `keepAliveTimeout`, while the load balancer sends a request on it at the same moment, which causes a 502. Set the Node.js keep-alive timeout above the load balancer's idle timeout, and check the load balancer's metrics for resets.

## 149: Scenario: A mobile API returns large JSON, and users on slow networks wait a long time. How do you speed it up?

Measure the response size, the transfer time and the parse time on a mid-range phone. Reduce the payload with field selection and pagination, enable Brotli for JSON, and cache the common responses at the CDN. If the parse time is high, send smaller objects or stream the list so the first items render early.

## 150: Scenario: A live dashboard has 10,000 connected clients. How do you keep the network cost low?

Compare the message rate and the direction of data. Server-Sent Events or WebSockets can push only changed values, with a sequence number so clients can catch up after a short drop. Batch updates into fewer messages each second, and send a snapshot from a cache when a client reconnects. Watch the number of connections per server, the memory used per connection and the bandwidth at peak.
