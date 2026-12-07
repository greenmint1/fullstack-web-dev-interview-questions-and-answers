# Rendering Strategies Performance Interview Questions and Answers

_Last updated: December 7, 2026_

This file has 150 interview questions and answers about the speed and cost of rendering strategies in web apps: 50 easy, 50 moderate and 50 advanced. The focus is on performance trade-offs such as time to first byte, time to interactive, hydration cost, cache hit rates and server load. Examples use JavaScript and Node.js, with Next.js 16 (App Router) and React 19 where a framework is needed.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is client-side rendering (CSR)?](#1-what-is-client-side-rendering-csr)
- [2: What is server-side rendering (SSR)?](#2-what-is-server-side-rendering-ssr)
- [3: What is static site generation (SSG)?](#3-what-is-static-site-generation-ssg)
- [4: What is incremental static regeneration (ISR)?](#4-what-is-incremental-static-regeneration-isr)
- [5: What is hydration?](#5-what-is-hydration)
- [6: What is the main performance difference between CSR and SSR?](#6-what-is-the-main-performance-difference-between-csr-and-ssr)
- [7: What is time to first byte (TTFB) and why does it matter for rendering?](#7-what-is-time-to-first-byte-ttfb-and-why-does-it-matter-for-rendering)
- [8: What is first contentful paint (FCP)?](#8-what-is-first-contentful-paint-fcp)
- [9: What is largest contentful paint (LCP)?](#9-what-is-largest-contentful-paint-lcp)
- [10: What is interaction to next paint (INP)?](#10-what-is-interaction-to-next-paint-inp)
- [11: Why is a static page usually the cheapest to serve?](#11-why-is-a-static-page-usually-the-cheapest-to-serve)
- [12: What is a CDN and how does it help rendering performance?](#12-what-is-a-cdn-and-how-does-it-help-rendering-performance)
- [13: What does the Cache-Control header do for rendered pages?](#13-what-does-the-cache-control-header-do-for-rendered-pages)
- [14: What is a single page application (SPA)?](#14-what-is-a-single-page-application-spa)
- [15: What is streaming SSR?](#15-what-is-streaming-ssr)
- [16: What is a loading state in the context of rendering?](#16-what-is-a-loading-state-in-the-context-of-rendering)
- [17: What is code splitting and why does it help rendering?](#17-what-is-code-splitting-and-why-does-it-help-rendering)
- [18: What is lazy loading in a rendered page?](#18-what-is-lazy-loading-in-a-rendered-page)
- [19: What is the main cost of SSR that CSR does not have?](#19-what-is-the-main-cost-of-ssr-that-csr-does-not-have)
- [20: What is edge rendering?](#20-what-is-edge-rendering)
- [21: What is a server component?](#21-what-is-a-server-component)
- [22: What is a client component?](#22-what-is-a-client-component)
- [23: What does the term "bundle size" mean?](#23-what-does-the-term-bundle-size-mean)
- [24: What is a prefetch?](#24-what-is-a-prefetch)
- [25: What is the difference between a build and a request in SSG versus SSR?](#25-what-is-the-difference-between-a-build-and-a-request-in-ssg-versus-ssr)
- [26: What is a cold start in edge or serverless rendering?](#26-what-is-a-cold-start-in-edge-or-serverless-rendering)
- [27: How does caching affect SSR performance?](#27-how-does-caching-affect-ssr-performance)
- [28: What is a cache hit ratio?](#28-what-is-a-cache-hit-ratio)
- [29: Why might a static page still be slow?](#29-why-might-a-static-page-still-be-slow)
- [30: What is the trade-off between freshness and performance in rendering?](#30-what-is-the-trade-off-between-freshness-and-performance-in-rendering)
- [31: What is a render blocking resource?](#31-what-is-a-render-blocking-resource)
- [32: What is the defer attribute on a script tag?](#32-what-is-the-defer-attribute-on-a-script-tag)
- [33: What does a 304 Not Modified response save?](#33-what-does-a-304-not-modified-response-save)
- [34: What is the difference between a full page load and a client-side navigation?](#34-what-is-the-difference-between-a-full-page-load-and-a-client-side-navigation)
- [35: What is a fallback page?](#35-what-is-a-fallback-page)
- [36: What is a skeleton screen?](#36-what-is-a-skeleton-screen)
- [37: What is layout shift and how does rendering affect it?](#37-what-is-layout-shift-and-how-does-rendering-affect-it)
- [38: How do you reduce layout shift for an SSR page?](#38-how-do-you-reduce-layout-shift-for-an-ssr-page)
- [39: What is a hydration mismatch?](#39-what-is-a-hydration-mismatch)
- [40: What is the cost of rendering on every request?](#40-what-is-the-cost-of-rendering-on-every-request)
- [41: What does "time to interactive" (TTI) mean?](#41-what-does-time-to-interactive-tti-mean)
- [42: What is the first load versus repeat visit difference for CSR?](#42-what-is-the-first-load-versus-repeat-visit-difference-for-csr)
- [43: Why do hashed file names help caching?](#43-why-do-hashed-file-names-help-caching)
- [44: What is a service worker in terms of performance?](#44-what-is-a-service-worker-in-terms-of-performance)
- [45: What is progressive enhancement?](#45-what-is-progressive-enhancement)
- [46: What is a rendering budget?](#46-what-is-a-rendering-budget)
- [47: What is Lighthouse used for in rendering work?](#47-what-is-lighthouse-used-for-in-rendering-work)
- [48: What is field data versus lab data?](#48-what-is-field-data-versus-lab-data)
- [49: What is the web-vitals library?](#49-what-is-the-web-vitals-library)
- [50: Which rendering strategy would you pick for a blog with rarely changing posts?](#50-which-rendering-strategy-would-you-pick-for-a-blog-with-rarely-changing-posts)

### Moderate Questions (51-100)

- [51: How does ISR keep a page fast and fresh at the same time?](#51-how-does-isr-keep-a-page-fast-and-fresh-at-the-same-time)
- [52: How do you set up ISR in the Next.js App Router?](#52-how-do-you-set-up-isr-in-the-nextjs-app-router)
- [53: What is on-demand revalidation and why is it faster than a timer?](#53-what-is-on-demand-revalidation-and-why-is-it-faster-than-a-timer)
- [54: What is the risk of a very short revalidate time?](#54-what-is-the-risk-of-a-very-short-revalidate-time)
- [55: How do you measure the cost of SSR on a Node.js server?](#55-how-do-you-measure-the-cost-of-ssr-on-a-nodejs-server)
- [56: What is the difference between TTFB and total response time for streamed SSR?](#56-what-is-the-difference-between-ttfb-and-total-response-time-for-streamed-ssr)
- [57: Why does streaming help a page with one slow data source?](#57-why-does-streaming-help-a-page-with-one-slow-data-source)
- [58: How do Suspense boundaries affect the number of streamed chunks?](#58-how-do-suspense-boundaries-affect-the-number-of-streamed-chunks)
- [59: What is the cost of waterfalls in SSR, and how do you avoid them?](#59-what-is-the-cost-of-waterfalls-in-ssr-and-how-do-you-avoid-them)
- [60: What does preloading data mean for SSR performance?](#60-what-does-preloading-data-mean-for-ssr-performance)
- [61: How does hydration cost scale with page size?](#61-how-does-hydration-cost-scale-with-page-size)
- [62: What is partial hydration?](#62-what-is-partial-hydration)
- [63: What is selective hydration in React?](#63-what-is-selective-hydration-in-react)
- [64: What is an island architecture?](#64-what-is-an-island-architecture)
- [65: What are client directives in Astro, and how do they affect performance?](#65-what-are-client-directives-in-astro-and-how-do-they-affect-performance)
- [66: What is resumability, and how does it differ from hydration?](#66-what-is-resumability-and-how-does-it-differ-from-hydration)
- [67: Why can resumability reduce startup cost?](#67-why-can-resumability-reduce-startup-cost)
- [68: What are the trade-offs of resumability?](#68-what-are-the-trade-offs-of-resumability)
- [69: What is edge rendering's main performance advantage?](#69-what-is-edge-renderings-main-performance-advantage)
- [70: What limits do edge runtimes usually have?](#70-what-limits-do-edge-runtimes-usually-have)
- [71: How do you decide between edge and region-based SSR?](#71-how-do-you-decide-between-edge-and-region-based-ssr)
- [72: What is the cost of a database call from an edge function?](#72-what-is-the-cost-of-a-database-call-from-an-edge-function)
- [73: How does a CDN cache key affect dynamic page caching?](#73-how-does-a-cdn-cache-key-affect-dynamic-page-caching)
- [74: What is stale-while-revalidate and how does it help rendering?](#74-what-is-stale-while-revalidate-and-how-does-it-help-rendering)
- [75: How do you avoid overloading an origin during a cache miss storm?](#75-how-do-you-avoid-overloading-an-origin-during-a-cache-miss-storm)
- [76: What is the cost of sending the full app state in an SSR page?](#76-what-is-the-cost-of-sending-the-full-app-state-in-an-ssr-page)
- [77: How do you reduce the size of serialized state in HTML?](#77-how-do-you-reduce-the-size-of-serialized-state-in-html)
- [78: Does gzip or Brotli help with SSR for every page?](#78-does-gzip-or-brotli-help-with-ssr-for-every-page)
- [79: How does rendering strategy affect the cost of a traffic spike?](#79-how-does-rendering-strategy-affect-the-cost-of-a-traffic-spike)
- [80: What is a render cache at the application level?](#80-what-is-a-render-cache-at-the-application-level)
- [81: What is a problem with an unbounded in-memory render cache?](#81-what-is-a-problem-with-an-unbounded-in-memory-render-cache)
- [82: When should you cache fragments instead of whole pages?](#82-when-should-you-cache-fragments-instead-of-whole-pages)
- [83: How does the "use cache" directive in Next.js help performance?](#83-how-does-the-use-cache-directive-in-nextjs-help-performance)
- [84: How does partial prerendering (PPR) work?](#84-how-does-partial-prerendering-ppr-work)
- [85: What is the main performance gain from PPR?](#85-what-is-the-main-performance-gain-from-ppr)
- [86: What is the main trade-off of PPR?](#86-what-is-the-main-trade-off-of-ppr)
- [87: How do you keep rendering cheap for a page with many user-specific parts?](#87-how-do-you-keep-rendering-cheap-for-a-page-with-many-user-specific-parts)
- [88: What happens to the cost of a page when you read cookies at the top of the route?](#88-what-happens-to-the-cost-of-a-page-when-you-read-cookies-at-the-top-of-the-route)
- [89: How does React's Activity or keeping off-screen trees mounted affect rendering cost?](#89-how-does-reacts-activity-or-keeping-off-screen-trees-mounted-affect-rendering-cost)
- [90: What is the cost of rendering large lists on the server?](#90-what-is-the-cost-of-rendering-large-lists-on-the-server)
- [91: What is windowing and when should you use it?](#91-what-is-windowing-and-when-should-you-use-it)
- [92: How does a large DOM affect rendering performance?](#92-how-does-a-large-dom-affect-rendering-performance)
- [93: What is the impact of third-party scripts on rendering?](#93-what-is-the-impact-of-third-party-scripts-on-rendering)
- [94: How do you load a non-critical third-party script without blocking the page?](#94-how-do-you-load-a-non-critical-third-party-script-without-blocking-the-page)
- [95: What is the cost of a client-side data fetch after SSR?](#95-what-is-the-cost-of-a-client-side-data-fetch-after-ssr)
- [96: What is the "double render" cost of hydration?](#96-what-is-the-double-render-cost-of-hydration)
- [97: Why do you measure the server and the client separately?](#97-why-do-you-measure-the-server-and-the-client-separately)
- [98: How do you use server timing headers to find slow parts of a render?](#98-how-do-you-use-server-timing-headers-to-find-slow-parts-of-a-render)
- [99: What is a good first step when a server-rendered page is slow?](#99-what-is-a-good-first-step-when-a-server-rendered-page-is-slow)
- [100: When would you choose CSR over SSR for performance reasons?](#100-when-would-you-choose-csr-over-ssr-for-performance-reasons)

### Advanced Questions (101-150)

- [101: How would you design a rendering strategy for a large e-commerce catalog?](#101-how-would-you-design-a-rendering-strategy-for-a-large-e-commerce-catalog)
- [102: How do you prerender millions of product pages without a huge build?](#102-how-do-you-prerender-millions-of-product-pages-without-a-huge-build)
- [103: What is the cost of a full rebuild for a large static site?](#103-what-is-the-cost-of-a-full-rebuild-for-a-large-static-site)
- [104: How would you reduce origin load during a sale that changes prices every hour?](#104-how-would-you-reduce-origin-load-during-a-sale-that-changes-prices-every-hour)
- [105: How do you reason about the cost of ISR versus SSR for a news site?](#105-how-do-you-reason-about-the-cost-of-isr-versus-ssr-for-a-news-site)
- [106: How do you pick a revalidate time for a page?](#106-how-do-you-pick-a-revalidate-time-for-a-page)
- [107: What is the cost of rendering a page that depends on a slow third-party API?](#107-what-is-the-cost-of-rendering-a-page-that-depends-on-a-slow-third-party-api)
- [108: How does the size of a rendered page affect TTFB and total time?](#108-how-does-the-size-of-a-rendered-page-affect-ttfb-and-total-time)
- [109: What is the cost of JavaScript execution on a low-end phone?](#109-what-is-the-cost-of-javascript-execution-on-a-low-end-phone)
- [110: How do you test rendering performance on a slow network?](#110-how-do-you-test-rendering-performance-on-a-slow-network)
- [111: How do you measure hydration time in a React app?](#111-how-do-you-measure-hydration-time-in-a-react-app)
- [112: What is a long task and why does it matter for SSR pages?](#112-what-is-a-long-task-and-why-does-it-matter-for-ssr-pages)
- [113: How do you reduce hydration work in a large React tree?](#113-how-do-you-reduce-hydration-work-in-a-large-react-tree)
- [114: How does React Server Components change the cost of a page?](#114-how-does-react-server-components-change-the-cost-of-a-page)
- [115: What is the cost of passing large props from a server component to a client component?](#115-what-is-the-cost-of-passing-large-props-from-a-server-component-to-a-client-component)
- [116: What is the difference between a static shell and a dynamic hole in PPR?](#116-what-is-the-difference-between-a-static-shell-and-a-dynamic-hole-in-ppr)
- [117: Why might PPR not help a page where every part is personalized?](#117-why-might-ppr-not-help-a-page-where-every-part-is-personalized)
- [118: How do you check which parts of a Next.js page are static or dynamic?](#118-how-do-you-check-which-parts-of-a-nextjs-page-are-static-or-dynamic)
- [119: How does caching interact with request-time data such as cookies?](#119-how-does-caching-interact-with-request-time-data-such-as-cookies)
- [120: What is the cost of a cache that stores per-user HTML?](#120-what-is-the-cost-of-a-cache-that-stores-per-user-html)
- [121: How do you prevent a cache from serving the wrong user's content?](#121-how-do-you-prevent-a-cache-from-serving-the-wrong-users-content)
- [122: How do you handle an SSR page that needs a fresh database read but still wants fast TTFB?](#122-how-do-you-handle-an-ssr-page-that-needs-a-fresh-database-read-but-still-wants-fast-ttfb)
- [123: What is the cost of database connections per request in SSR?](#123-what-is-the-cost-of-database-connections-per-request-in-ssr)
- [124: How does a slow database query change the best rendering strategy?](#124-how-does-a-slow-database-query-change-the-best-rendering-strategy)
- [125: How do you measure the cache hit ratio for a Node.js render cache?](#125-how-do-you-measure-the-cache-hit-ratio-for-a-nodejs-render-cache)
- [126: What is the cost of a cache stampede on an SSR origin?](#126-what-is-the-cost-of-a-cache-stampede-on-an-ssr-origin)
- [127: How do you use a CDN to protect an SSR origin?](#127-how-do-you-use-a-cdn-to-protect-an-ssr-origin)
- [128: What is the cost of purging a CDN cache too often?](#128-what-is-the-cost-of-purging-a-cdn-cache-too-often)
- [129: How do cache tags help rendering performance?](#129-how-do-cache-tags-help-rendering-performance)
- [130: How do you choose between SSG and SSR for a page with a 10-minute freshness need?](#130-how-do-you-choose-between-ssg-and-ssr-for-a-page-with-a-10-minute-freshness-need)
- [131: What is the cost of server-side rendering a page that users rarely visit?](#131-what-is-the-cost-of-server-side-rendering-a-page-that-users-rarely-visit)
- [132: How do you choose an SSR runtime for cost and speed?](#132-how-do-you-choose-an-ssr-runtime-for-cost-and-speed)
- [133: What is the cost of running a heavy image transform inside the render?](#133-what-is-the-cost-of-running-a-heavy-image-transform-inside-the-render)
- [134: What is the benefit of a responsive image in a rendered page?](#134-what-is-the-benefit-of-a-responsive-image-in-a-rendered-page)
- [135: Why does the fetchpriority attribute matter for LCP?](#135-why-does-the-fetchpriority-attribute-matter-for-lcp)
- [136: What is the cost of render-blocking fonts?](#136-what-is-the-cost-of-render-blocking-fonts)
- [137: How do you reduce the cost of a large CSS file on an SSR page?](#137-how-do-you-reduce-the-cost-of-a-large-css-file-on-an-ssr-page)
- [138: What is the trade-off of inlining critical CSS?](#138-what-is-the-trade-off-of-inlining-critical-css)
- [139: How do you check whether a rendering change made a page faster in production?](#139-how-do-you-check-whether-a-rendering-change-made-a-page-faster-in-production)
- [140: How do you run an A/B test for a rendering strategy?](#140-how-do-you-run-an-ab-test-for-a-rendering-strategy)
- [141: What is the cost of a rendering strategy that works only in the lab?](#141-what-is-the-cost-of-a-rendering-strategy-that-works-only-in-the-lab)
- [142: How do you explain the cost of SSR to a product manager?](#142-how-do-you-explain-the-cost-of-ssr-to-a-product-manager)
- [143: When does full SSR still make sense for performance?](#143-when-does-full-ssr-still-make-sense-for-performance)
- [144: How do you avoid a slow redirect chain in SSR?](#144-how-do-you-avoid-a-slow-redirect-chain-in-ssr)
- [145: What is the cost of a client-side redirect after the page loads?](#145-what-is-the-cost-of-a-client-side-redirect-after-the-page-loads)
- [146: How do you control the cost of logging in an SSR render?](#146-how-do-you-control-the-cost-of-logging-in-an-ssr-render)
- [147: How do you reduce the cost of error pages in SSR?](#147-how-do-you-reduce-the-cost-of-error-pages-in-ssr)
- [148: How do you choose the cache lifetime for a static asset versus an HTML page?](#148-how-do-you-choose-the-cache-lifetime-for-a-static-asset-versus-an-html-page)
- [149: What is the impact of many small requests on a rendered page?](#149-what-is-the-impact-of-many-small-requests-on-a-rendered-page)
- [150: How would you tune a slow SSR page that serves a large shop catalog end to end?](#150-how-would-you-tune-a-slow-ssr-page-that-serves-a-large-shop-catalog-end-to-end)

---

# Easy Questions (1-50)

## 1: What is client-side rendering (CSR)?

With client-side rendering, the server sends a small HTML shell and a JavaScript bundle. The browser runs the JavaScript, fetches data, and builds the page. The first paint is slower on slow devices because the browser has to download and run the bundle before it shows real content.

## 2: What is server-side rendering (SSR)?

With server-side rendering, the server builds the full HTML for each request and sends it to the browser. The user sees content sooner, because the browser can paint HTML before the JavaScript loads. The cost is that the server does work on every request, so it needs more CPU and it can get slower under load.

## 3: What is static site generation (SSG)?

Static site generation builds HTML pages once, at build time. The result is a set of files that a CDN can serve. A static page needs no server work per request, so it is usually the fastest and cheapest option. It works best for pages whose content changes rarely.

## 4: What is incremental static regeneration (ISR)?

Incremental static regeneration lets you serve a static page and rebuild it in the background after a set time or when you ask for it. Users keep getting a fast cached page, and the content is refreshed without a full site rebuild. Next.js supports this with the revalidate option and on-demand revalidation.

## 5: What is hydration?

Hydration is the step where the browser attaches JavaScript event handlers and state to HTML that the server already rendered. The page looks ready before hydration, but buttons and inputs do not respond until it finishes. Hydration costs CPU time on the main thread, so large pages can feel slow even when the HTML arrives fast.

## 6: What is the main performance difference between CSR and SSR?

CSR moves the work to the user's device. SSR moves the work to the server. CSR gives a cheaper server but a slower first render on weak devices. SSR gives a faster first paint for the content but costs more server time per request.

## 7: What is time to first byte (TTFB) and why does it matter for rendering?

TTFB is the time from the browser sending a request to receiving the first byte of the response. SSR and edge rendering affect it directly, because the server must build the HTML before it can send any bytes. A slow TTFB delays every later metric, including first contentful paint.

## 8: What is first contentful paint (FCP)?

First contentful paint is the time when the browser shows the first piece of text or an image from the page. SSG and SSR usually give a good FCP because the HTML already has content. CSR often has a poor FCP because the page is blank until the bundle runs.

## 9: What is largest contentful paint (LCP)?

Largest contentful paint is the time when the biggest visible element finishes rendering. For a server-rendered page, LCP depends on the HTML arriving quickly and on the hero image loading. Preloading the hero image helps LCP in every rendering strategy.

## 10: What is interaction to next paint (INP)?

INP measures how fast the page responds to user input over the whole visit. Large JavaScript bundles and slow hydration make INP worse, because the main thread is busy and cannot handle clicks. This is why a fast-looking SSR page can still feel slow to use.

## 11: Why is a static page usually the cheapest to serve?

A static page is a file. A CDN can serve it from a server close to the user, with no code running on your servers. The cost per request is very low, and the page stays fast during traffic spikes. The trade-off is that the content is only as fresh as the last build or revalidation.

## 12: What is a CDN and how does it help rendering performance?

A content delivery network stores copies of your files on servers around the world. It serves each file from the location closest to the user, so the network trip is shorter. This helps static pages a lot and helps cached SSR responses too, when the response headers allow caching.

## 13: What does the Cache-Control header do for rendered pages?

The Cache-Control header tells browsers and CDNs how long they can keep a response. For example, s-maxage tells a shared cache such as a CDN how long to keep the page. Setting this header well is one of the simplest ways to lower server load for pages that do not change per user.

```javascript
// Node.js (plain http): let a CDN cache a rendered page for 60 seconds
import { createServer } from "node:http";

createServer((req, res) => {
  res.setHeader("Content-Type", "text/html; charset=utf-8");
  res.setHeader(
    "Cache-Control",
    "public, s-maxage=60, stale-while-revalidate=300",
  );
  res.end("<h1>Product list</h1>");
}).listen(3000);
```

## 14: What is a single page application (SPA)?

A single page application loads one HTML page and then updates the view with JavaScript as the user moves around. Navigation after the first load is fast because only data is fetched. The first load is heavy, because the whole app bundle must download before the page works.

## 15: What is streaming SSR?

Streaming SSR sends the HTML in chunks as each part is ready, instead of waiting for the whole page. The browser can start showing the header and the first sections while slow data is still loading. This lowers the time to first byte of useful content for pages with slow parts.

## 16: What is a loading state in the context of rendering?

A loading state is the fallback UI shown while part of a page is not ready. In streaming SSR, React uses Suspense boundaries for this. Good fallbacks keep the page usable while data loads, which can make a page feel faster even when the total time is the same.

## 17: What is code splitting and why does it help rendering?

Code splitting breaks the JavaScript bundle into smaller files. The browser loads only the code needed for the current page or view. Smaller bundles download and run faster, which improves first load for CSR and reduces hydration work for SSR.

## 18: What is lazy loading in a rendered page?

Lazy loading delays loading a resource until it is needed, such as an image below the fold or a component behind a click. It cuts the initial download size. The page renders sooner because the browser does less work before the first paint.

## 19: What is the main cost of SSR that CSR does not have?

SSR needs a running server that builds HTML for each request, or a cache in front of it. That server needs CPU, memory and scaling. CSR only needs a server that returns static files. This extra running cost is the price of a faster first render.

## 20: What is edge rendering?

Edge rendering runs the rendering code on servers located close to the user, often in a CDN's edge network. It lowers network latency, so TTFB is better than a single central server. The edge has tight limits on CPU time, memory and some Node.js APIs, so heavy rendering may not fit.

## 21: What is a server component?

A React Server Component runs only on the server. It can read data directly and does not ship its code to the browser. Less JavaScript reaches the browser, which lowers hydration work. Server components are a way to get SSR-like performance with less client JavaScript.

## 22: What is a client component?

A client component runs in the browser and can use state, effects and event handlers. It is part of the JavaScript bundle and must be hydrated. Keep client components small and near the leaves of the component tree to keep the bundle small.

## 23: What does the term "bundle size" mean?

Bundle size is the number of bytes of JavaScript the browser must download for a page. A larger bundle takes longer to download and parse, and it takes longer to hydrate. Checking bundle size is a common first step in any rendering performance review.

## 24: What is a prefetch?

Prefetching means fetching a page or resource before the user asks for it, usually when a link becomes visible. A prefetched page can appear almost instantly when the user clicks. Prefetching uses extra bandwidth, so it is best for links that users are likely to click.

## 25: What is the difference between a build and a request in SSG versus SSR?

In SSG, the build step runs the rendering code once and stores the result. In SSR, the rendering code runs for each request. This is why SSG pages cost less to serve, and why SSR pages show fresher data without a rebuild.

## 26: What is a cold start in edge or serverless rendering?

A cold start happens when a platform creates a new instance to handle a request. The first request on that instance takes longer because the code and runtime must load. Cold starts add latency to SSR and edge functions, and they are more noticeable for infrequent pages.

## 27: How does caching affect SSR performance?

A cache stores a rendered response so the next request skips the render. If the cache hit rate is high, the server does little work and TTFB drops. If the cache is missed often, SSR performs like it has no cache at all.

## 28: What is a cache hit ratio?

The cache hit ratio is the share of requests served from a cache instead of the origin. A ratio of 90 percent means only 10 percent of requests reach the server. Teams watch this number to see whether their caching rules work for real traffic.

## 29: Why might a static page still be slow?

A static page can be slow if its images are large, if it loads many scripts, or if the CDN is not caching it. Static files are fast to serve, but the page's assets still set the load time. Optimizing assets often helps more than changing the rendering strategy.

## 30: What is the trade-off between freshness and performance in rendering?

Fresher content usually needs more work per request. Static pages are fast but can be stale. SSR is fresh but costs server time. Caching and revalidation let you pick a point between these two extremes for each page.

## 31: What is a render blocking resource?

A render blocking resource is a stylesheet or script that the browser must load before it paints the page. Large CSS files in the head delay the first paint. Inlining critical CSS or deferring scripts reduces this delay.

## 32: What is the defer attribute on a script tag?

The defer attribute tells the browser to download a script in parallel with HTML parsing and run it after the document is parsed. It does not block the first paint. Deferred scripts help SSR and SSG pages because the HTML shows before the script runs.

## 33: What does a 304 Not Modified response save?

A 304 response tells the browser that its cached copy is still valid. The server sends no body, only headers. This saves bandwidth and reduces the time to finish a request, which helps repeat visits to rendered pages.

## 34: What is the difference between a full page load and a client-side navigation?

A full page load asks the server for a new HTML document and reloads all assets. A client-side navigation swaps the content with JavaScript and only fetches what changed. Client-side navigation is usually faster after the first load, but the first load costs more.

## 35: What is a fallback page?

A fallback page is a shell that the server sends while the real content is still being prepared. It is common in ISR and streaming setups. The user sees a skeleton quickly, and the real content replaces the skeleton when it is ready.

## 36: What is a skeleton screen?

A skeleton screen is a placeholder with the same layout as the final content, shown while data loads. It makes the wait feel shorter and avoids layout shift. It is a UI technique, but it works best with streaming or client-side data loading.

## 37: What is layout shift and how does rendering affect it?

Layout shift happens when visible content moves after the page has rendered. It is measured by cumulative layout shift (CLS). Rendering causes it when the HTML changes size after it arrives, for example when hydration swaps in new markup or when images load without set sizes.

## 38: How do you reduce layout shift for an SSR page?

Set width and height on images and reserve space for ads, embeds and late content. Use the same markup on the server and the client so hydration does not replace the DOM. These steps keep the page stable while it loads and hydrates.

## 39: What is a hydration mismatch?

A hydration mismatch happens when the HTML from the server does not match what the client renders. React then discards the server markup and renders again on the client. This wastes the work the server did and can cause a visible flicker.

## 40: What is the cost of rendering on every request?

Each request uses CPU, memory and database calls. Under high traffic, this cost grows fast and can slow responses for everyone. Caching, static generation or moving work out of the request path keeps the cost under control.

## 41: What does "time to interactive" (TTI) mean?

Time to interactive is the point when the page is visually ready and reliably responds to input. SSR can show content early, but the page is not interactive until hydration and the JavaScript that it needs have finished. Reducing JavaScript is the main way to improve TTI.

## 42: What is the first load versus repeat visit difference for CSR?

On the first visit, the browser downloads the full app bundle. On repeat visits, the bundle may come from the browser cache, so the page starts faster. CSR apps gain the most from long cache lifetimes on hashed bundle files.

## 43: Why do hashed file names help caching?

A hashed file name changes when the file content changes, such as app.3f9a1c.js. Browsers and CDNs can cache these files for a long time without the risk of serving old code. The HTML file that links to them is then the only file that needs short cache times.

## 44: What is a service worker in terms of performance?

A service worker is a script that sits between the page and the network. It can serve cached pages and assets even when the network is slow. It can make repeat visits fast, but a bad caching rule can also serve stale pages.

## 45: What is progressive enhancement?

Progressive enhancement starts with working HTML and adds JavaScript for extra behavior. Pages load and show content even when the script is slow or fails. This approach keeps the first render fast and lowers the amount of JavaScript that must run before the page is useful.

## 46: What is a rendering budget?

A rendering budget is a limit on a page's cost, such as a maximum bundle size, a maximum LCP, or a maximum server time per request. Teams set budgets to catch regressions early. A budget turns "the page feels slow" into a number that a build can check.

## 47: What is Lighthouse used for in rendering work?

Lighthouse is a tool that runs a page in a test browser and reports scores for speed, accessibility and other areas. It helps compare rendering strategies on the same page. Lab results differ from real user data, so teams also use field data from real visitors.

## 48: What is field data versus lab data?

Lab data comes from a test run in a controlled browser. Field data comes from real users, often collected with the web-vitals library or the Chrome User Experience Report. Field data shows the real effect of a rendering choice on real devices and networks.

## 49: What is the web-vitals library?

The web-vitals library is a small package that measures Core Web Vitals in the browser, such as LCP, INP and CLS. You can send the numbers to your analytics endpoint. It gives you the field data needed to check whether a new rendering strategy helped.

```javascript
// Browser: send Core Web Vitals to an analytics endpoint
import { onLCP, onINP, onCLS } from "web-vitals";

function send(metric) {
  navigator.sendBeacon(
    "/analytics",
    JSON.stringify({
      name: metric.name,
      value: metric.value,
      id: metric.id,
    }),
  );
}

onLCP(send);
onINP(send);
onCLS(send);
```

## 50: Which rendering strategy would you pick for a blog with rarely changing posts?

Static site generation is the best fit. The posts are served from a CDN with almost no server cost, and the pages load fast on every device. You can add ISR or on-demand revalidation later, so a post update appears without a full rebuild.

# Moderate Questions (51-100)

## 51: How does ISR keep a page fast and fresh at the same time?

ISR serves the cached static page on every request, so the response is fast. When the cached copy is older than the revalidate time, the next request still gets the old page, and the server rebuilds the page in the background. The following request gets the new page. Users never wait for the rebuild, but they can see content that is one request out of date.

## 52: How do you set up ISR in the Next.js App Router?

Export a revalidate value from a route segment. The value is in seconds, and the page is rebuilt after that time when a new request arrives. You can also call revalidatePath or revalidateTag from a server action or route handler when content changes.

```javascript
// app/blog/[slug]/page.js
export const revalidate = 3600; // rebuild in the background at most once an hour

export default async function Post({ params }) {
  const { slug } = await params;
  const res = await fetch(`https://cms.example.com/posts/${slug}`);
  const post = await res.json();
  return (
    <article>
      <h1>{post.title}</h1>
      <p>{post.body}</p>
    </article>
  );
}
```

## 53: What is on-demand revalidation and why is it faster than a timer?

On-demand revalidation rebuilds a page when your code says the content changed. A CMS webhook can call the app, and the page updates right away. A timer may serve old content for the whole interval, or rebuild pages that nobody changed. On-demand revalidation lowers wasted builds and keeps freshness high.

## 54: What is the risk of a very short revalidate time?

A very short revalidate time means the page is rebuilt often, even when nothing changed. Each rebuild calls the data source, which adds load to the database or CMS. It can also raise your hosting bill. Pick the longest time that still meets the freshness needs of the page.

## 55: How do you measure the cost of SSR on a Node.js server?

Measure the time spent inside the render function, not only total request time. Use performance.now() or the performance hooks around the render call and record the result. You can also watch event loop lag with perf_hooks, because a slow render blocks other requests.

```javascript
// Node.js: time a render call and record event loop delay
import { performance, monitorEventLoopDelay } from "node:perf_hooks";

const loopDelay = monitorEventLoopDelay({ resolution: 20 });
loopDelay.enable();

async function timedRender(renderFn) {
  const start = performance.now();
  const html = await renderFn();
  const ms = performance.now() - start;
  console.log(
    `render ${ms.toFixed(1)} ms, loop p99 ${(loopDelay.percentile(99) / 1e6).toFixed(1)} ms`,
  );
  return html;
}
```

## 56: What is the difference between TTFB and total response time for streamed SSR?

TTFB measures when the first byte arrives. For streamed SSR, that can happen while the rest of the page is still rendering. Total response time measures the end of the last chunk. A good streaming setup keeps TTFB low and gets the slow parts to the browser as early as possible.

## 57: Why does streaming help a page with one slow data source?

Without streaming, the whole page waits for the slowest query. With streaming, the fast parts such as the header and navigation go out first, and the slow section fills in later behind a Suspense boundary. The user sees more content sooner, even though the slow query takes the same time.

## 58: How do Suspense boundaries affect the number of streamed chunks?

Each boundary that is still loading becomes a fallback in the first chunk. When its data is ready, React streams a new chunk with the real content and a small script that swaps it in. Many small boundaries give more chunks and faster partial paints, but also more markup and more swap work. Put boundaries around slow sections, not around every element.

## 59: What is the cost of waterfalls in SSR, and how do you avoid them?

A waterfall happens when one fetch must finish before the next one starts, such as a parent that loads a user and then a child that loads that user's orders. Each step adds a full round trip. Start independent fetches together with Promise.all, or move the fetch up so that all data loads in parallel.

```javascript
// Node.js: run independent queries in parallel instead of one after another
async function loadDashboard(userId, db) {
  const [user, orders, stats] = await Promise.all([
    db.users.findById(userId),
    db.orders.recentFor(userId),
    db.stats.forUser(userId),
  ]);
  return { user, orders, stats };
}
```

## 60: What does preloading data mean for SSR performance?

Preloading starts a data request before the component that needs it renders. In React, you can start a promise in a parent or in a route loader and pass it down. The request runs in parallel with other rendering work, which shortens the total time to a complete page.

## 61: How does hydration cost scale with page size?

Hydration must walk the component tree and attach handlers to every interactive element. A bigger page with more client components takes longer, and the main thread is blocked during that time. This is why large SSR pages can have a good LCP but a poor INP.

## 62: What is partial hydration?

Partial hydration hydrates only the interactive parts of the page, and leaves the static parts as plain HTML. The browser does less JavaScript work because static parts never run hydration code. Frameworks such as Astro use this model with islands.

## 63: What is selective hydration in React?

Selective hydration lets React hydrate parts of the page in a priority order. When a user clicks on a part that is not hydrated yet, React moves that part to the front of the queue. Suspense boundaries define the units that can hydrate separately. This keeps interaction fast on large pages.

## 64: What is an island architecture?

Islands architecture renders most of a page as static HTML and adds small interactive components, called islands, that hydrate on their own. Each island ships only its own JavaScript. The page stays light because the static HTML needs no JavaScript.

## 65: What are client directives in Astro, and how do they affect performance?

Astro lets you choose when an island hydrates, using directives such as client:load, client:idle, client:visible and client:media. Using client:visible for a component below the fold delays its JavaScript until it scrolls into view. Choosing the right directive lowers the work done during the first load.

```javascript
// Astro component usage (shown as a comment, since the file is .astro)
// <Carousel client:visible />   hydrate when the component scrolls into view
// <Search client:load />        hydrate right away because the user needs it at once
```

## 66: What is resumability, and how does it differ from hydration?

Resumability means the server sends HTML with the app state and event listeners already serialized into it. The browser does not replay the component tree to rebuild that state. The app resumes where the server left off, and only the code for an event runs when the user acts. Qwik is the best-known framework that uses this model.

## 67: Why can resumability reduce startup cost?

Hydration runs a lot of code up front, even when the user does nothing. Resumability defers that work until a user event needs it. The initial page load does little JavaScript work, which helps INP and time to interactive on slow devices.

## 68: What are the trade-offs of resumability?

Resumability needs a framework that can serialize state and listeners into HTML, which adds size to the markup. Each event handler may load its own small chunk, so the first interaction can wait for a download. The model fits content-heavy sites with few interactive parts better than dashboards with constant updates.

## 69: What is edge rendering's main performance advantage?

Edge rendering places the render step near the user, which cuts network round trips. A request from Tokyo to a server in Virginia can cost over 150 ms of network time alone. An edge node in Tokyo removes most of that cost, so TTFB is much lower for dynamic pages.

## 70: What limits do edge runtimes usually have?

Edge runtimes often limit CPU time per request, memory, and which Node.js APIs are available. A render that uses a large library or a heavy loop can hit those limits. Check the runtime limits before moving an SSR route to the edge, and measure the cold start and CPU time there.

## 71: How do you decide between edge and region-based SSR?

Use the edge for light, fast rendering that needs low latency, such as personalized headers or redirects. Use a regional server when the render needs a database that lives in one region, because a database call from the edge to a far region can cost more time than the edge saves. Measure both before picking one.

## 72: What is the cost of a database call from an edge function?

Each database query adds a round trip. If the database is in one region and the edge runs in many, every call from a distant edge can add 100 ms or more. Use a regional database replica, a cache near the edge, or move the query into a region that is close to the database.

## 73: How does a CDN cache key affect dynamic page caching?

A CDN stores responses by cache key, usually the URL. If a page changes with a cookie or a header that is not in the key, a user can get another user's page, or the cache hit rate drops. Only vary the cache key by the inputs that really change the page, such as the locale or the path.

## 74: What is stale-while-revalidate and how does it help rendering?

Stale-while-revalidate lets a cache serve an old response while it fetches a new copy in the background. Users get a fast response, and the cache still refreshes. Set it in the Cache-Control header with a window that matches how stale a page may be.

## 75: How do you avoid overloading an origin during a cache miss storm?

When a popular page expires, many requests can reach the origin at once. This is called a thundering herd. Use request coalescing at the cache, or serve stale content while one request refreshes the cache. These steps keep the origin from doing the same render hundreds of times.

## 76: What is the cost of sending the full app state in an SSR page?

SSR often embeds the data the client needs inside a script tag, so the client does not refetch it. If that data is large, the HTML gets heavy and takes longer to download and parse. Send only the fields the client uses, and trim the payload before embedding it.

## 77: How do you reduce the size of serialized state in HTML?

Select only the fields the page needs, use short names for repeated keys in large lists, and remove fields that the client can compute. Compression at the server, such as Brotli or gzip, shrinks the HTML further. Measure the size of the document before and after each change.

```javascript
// Node.js (Express): compress HTML responses with the compression middleware
import express from "express";
import compression from "compression";

const app = express();
app.use(compression()); // compresses responses with gzip or deflate when the client accepts it
app.get("/", (req, res) => res.send("<h1>Home</h1>"));
app.listen(3000);
```

## 78: Does gzip or Brotli help with SSR for every page?

Compression helps most for large text responses such as HTML, CSS and JavaScript. It costs CPU on the server, so cache the compressed output for static or cached pages. For very small responses, the savings are too small to matter.

## 79: How does rendering strategy affect the cost of a traffic spike?

Static pages scale through the CDN, so a spike costs little extra. SSR pages scale with server instances, so a spike can need more servers and cost more. Caching SSR output at the CDN turns a spike into mostly cache hits, which keeps the origin stable.

## 80: What is a render cache at the application level?

A render cache stores the HTML or the render result for a key, such as a product ID and locale, in memory or in a shared store. The next render for that key returns the cached result. It helps when rendering is expensive and the data changes slowly.

```javascript
// Node.js: a small in-memory cache for rendered HTML with a time limit
const cache = new Map();
const TTL_MS = 60_000;

async function cachedRender(key, renderFn) {
  const hit = cache.get(key);
  if (hit && Date.now() - hit.at < TTL_MS) return hit.html;
  const html = await renderFn();
  cache.set(key, { html, at: Date.now() });
  return html;
}
```

## 81: What is a problem with an unbounded in-memory render cache?

An unbounded cache grows until the process runs out of memory. The Map in the example above never removes old entries. Use a bounded cache such as an LRU cache with a maximum size, or a shared store such as Redis with an expiry time.

## 82: When should you cache fragments instead of whole pages?

Cache a fragment when only part of the page is expensive or when parts change at different rates. A product page can cache its description for a day and fetch the price fresh. Fragment caching keeps most of the speed benefit while the page stays up to date.

## 83: How does the "use cache" directive in Next.js help performance?

The use cache directive marks a function or component so its result is stored and reused. With cacheComponents enabled in Next.js 16, you can cache parts of a render and combine them with dynamic parts in one page. Cached parts are served quickly, and only the dynamic parts run on each request.

## 84: How does partial prerendering (PPR) work?

Partial prerendering builds the static shell of a page at build time, and leaves holes for dynamic parts. The server sends the shell right away from the CDN, and then streams the dynamic parts for each request. The user gets an instant first paint, and personal content still comes from the server.

## 85: What is the main performance gain from PPR?

PPR gives a fast first byte from the CDN, because the shell is static. The dynamic parts stream in later, so the slow data does not delay the first paint. It is a good fit for product pages with a static layout and personal prices or stock levels.

## 86: What is the main trade-off of PPR?

PPR needs a clear split between static and dynamic parts in the component tree. Code that reads request data, such as cookies or headers, must sit inside a Suspense boundary. A poor split can make the static shell small, which removes most of the benefit.

## 87: How do you keep rendering cheap for a page with many user-specific parts?

Put user-specific data in small components behind Suspense, so the rest of the page can be cached or prerendered. Avoid reading cookies or headers at the top of the page, because that makes the whole page dynamic. Check the page output to see which parts are static and which are dynamic.

## 88: What happens to the cost of a page when you read cookies at the top of the route?

Reading cookies at the top of a route turns the whole route into a dynamic route. Each request then renders the full page on the server, and the CDN can rarely cache it. Move the cookie read into the smallest component that needs it.

## 89: How does React's Activity or keeping off-screen trees mounted affect rendering cost?

Keeping hidden views mounted lets React reuse their state, but it also keeps their DOM and hydration work alive. React 19.2 added the Activity component, which can hide a tree and lower its update priority. Use it for tabs or panels that users switch between often, and check memory use.

## 90: What is the cost of rendering large lists on the server?

A large list makes the HTML big and increases the render time. The browser must also hydrate every row. Paginate the list, or use windowing on the client so only visible rows exist in the DOM.

## 91: What is windowing and when should you use it?

Windowing renders only the rows that are visible in the viewport, plus a small buffer. Libraries such as TanStack Virtual do this on the client. It cuts DOM size and paint cost for long lists, but it needs fixed row sizes or measurement logic.

## 92: How does a large DOM affect rendering performance?

A large DOM takes longer to style, lay out and paint. Each change to the DOM can trigger a larger layout update. The DOM size is also part of the cost of hydration. Keep the DOM small, especially on mobile devices.

## 93: What is the impact of third-party scripts on rendering?

Third-party scripts such as ads, analytics and chat widgets add network requests and main thread work. They can block rendering and delay hydration. Load them after the page is interactive, or use a worker-based approach for analytics.

## 94: How do you load a non-critical third-party script without blocking the page?

Use the async or defer attribute, or load the script after the load event. For analytics, you can also send events with navigator.sendBeacon to avoid blocking the page during navigation. Measure the effect on INP after each change.

```javascript
// Browser: load a non-critical widget after the page has finished loading
window.addEventListener("load", () => {
  const script = document.createElement("script");
  script.src = "https://widgets.example.com/chat.js";
  script.async = true;
  document.body.append(script);
});
```

## 95: What is the cost of a client-side data fetch after SSR?

If the server renders the page with no data and the client fetches it later, the user waits for two trips. The first trip is the HTML, and the second trip is the data request. Fetch the data on the server, or preload it, so the page arrives complete.

## 96: What is the "double render" cost of hydration?

The server renders the HTML once, and the client runs the same component code again during hydration. This is extra work on the device. Keep expensive computations out of render code, or move them to the server, so the client does not repeat them.

## 97: Why do you measure the server and the client separately?

Server time shows how much CPU the rendering costs and how much your hosting bill grows. Client time shows how long the browser takes to hydrate and become interactive. A change can help one and hurt the other, so measure both before you decide.

## 98: How do you use server timing headers to find slow parts of a render?

The Server-Timing header lets the server report named durations, such as db or render, to the browser. Chrome DevTools shows these in the Network panel. It gives a fast view of which step takes the most time for a single request.

```javascript
// Node.js: report render and database time with the Server-Timing header
import { createServer } from "node:http";

createServer(async (req, res) => {
  const t0 = performance.now();
  const rows = await new Promise((r) => setTimeout(() => r(["a"]), 40)); // fake db call
  const dbMs = performance.now() - t0;
  const html = `<ul>${rows.map((r) => `<li>${r}</li>`).join("")}</ul>`;
  res.setHeader(
    "Server-Timing",
    `db;dur=${dbMs.toFixed(1)}, total;dur=${(performance.now() - t0).toFixed(1)}`,
  );
  res.setHeader("Content-Type", "text/html; charset=utf-8");
  res.end(html);
}).listen(3000);
```

## 99: What is a good first step when a server-rendered page is slow?

Check where the time goes first: TTFB, server render time or data queries. If the database is the slow part, fix the query or add an index before changing the rendering strategy. If the render is slow, cache it or move the page toward static or partial prerendering.

## 100: When would you choose CSR over SSR for performance reasons?

CSR is a good fit for a logged-in app where most of the content is private, behind a login, and users stay for a long time. The server cost is low, and after the first load, navigation is fast. Choose it when the first-load cost is acceptable and SEO and first paint on the public pages are not a concern.

# Advanced Questions (101-150)

## 101: How would you design a rendering strategy for a large e-commerce catalog?

Prerender category and product pages as static shells, and cache them at the CDN with on-demand revalidation when prices or content change. Keep the cart and the user's price or stock in dynamic parts behind Suspense. This keeps most traffic off the origin, and it keeps personal data fresh. Measure the cache hit ratio and the origin load before and after the change.

## 102: How do you prerender millions of product pages without a huge build?

Prerender only the most visited pages at build time, and render the rest on the first request. Then cache them with ISR, so later requests are fast. A build that renders every page can take hours and miss the deploy window, so limit the build to the top pages.

## 103: What is the cost of a full rebuild for a large static site?

A full rebuild renders every page again, even when only a few changed. It uses build minutes and can take a long time as the site grows. Incremental builds, ISR, or on-demand revalidation keep the rebuild cost tied to the number of changed pages.

## 104: How would you reduce origin load during a sale that changes prices every hour?

Cache the product pages at the CDN with a short revalidate time, and use stale-while-revalidate so users never wait on the origin. Push price changes with on-demand revalidation for the affected pages. Keep the price in a small dynamic part if it differs by user.

## 105: How do you reason about the cost of ISR versus SSR for a news site?

ISR serves most reads from the cache, so the origin only renders once per revalidate window. SSR renders on every request, which costs much more at high traffic. For news, a short revalidate window with on-demand revalidation for breaking stories gives fresh content at a much lower cost than SSR.

## 106: How do you pick a revalidate time for a page?

Look at how often the content changes and how stale a user may see it without harm. A product description may be fine at one day, and a stock level may need seconds. Set the longest time that meets the business need, then add on-demand revalidation for changes that must appear at once.

## 107: What is the cost of rendering a page that depends on a slow third-party API?

The page waits for that API on every render unless you cache the response. A slow API can make the whole page slow even when the rest of the data is fast. Cache the API response, set a timeout, or stream the section that depends on it behind Suspense.

```javascript
// Node.js: call a slow API with a timeout and fall back to cached data
async function fetchReviews(productId, cache) {
  try {
    const res = await fetch(`https://reviews.example.com/p/${productId}`, {
      signal: AbortSignal.timeout(300), // give up after 300 ms
    });
    const data = await res.json();
    cache.set(productId, data);
    return data;
  } catch {
    return cache.get(productId) ?? [];
  }
}
```

## 108: How does the size of a rendered page affect TTFB and total time?

A bigger page takes more time to build, and it takes longer to send over the network. The browser also needs more time to parse it. Streaming helps TTFB, but total time still grows with the page size. Trim the markup and the data before you tune the rest.

## 109: What is the cost of JavaScript execution on a low-end phone?

A low-end phone can run JavaScript many times slower than a laptop. A page that feels fast on a laptop can take several seconds to hydrate on such a device. Test on a throttled CPU in Chrome DevTools, because a lab laptop hides this cost.

## 110: How do you test rendering performance on a slow network?

Use Chrome DevTools to apply CPU throttling and a network profile such as Slow 4G. Run the same test many times and compare the median values. Field data from real users shows whether the test matches reality.

## 111: How do you measure hydration time in a React app?

Use the React Profiler or the Chrome Performance panel to find hydration work. Look for long tasks on the main thread during the first few seconds. You can also use performance.mark around the hydrateRoot call in a test build to measure the time directly.

```javascript
// Browser: measure the time for a client-side hydrateRoot call
import { hydrateRoot } from "react-dom/client";
import App from "./App.js";

performance.mark("hydrate-start");
hydrateRoot(document.getElementById("root"), <App />);
performance.mark("hydrate-end");
performance.measure("hydration", "hydrate-start", "hydrate-end");
```

## 112: What is a long task and why does it matter for SSR pages?

A long task is any main thread work that takes more than 50 ms. Hydration often creates long tasks, and they block clicks and key presses. Split the work with smaller components, deferred work, or moving code to the server.

## 113: How do you reduce hydration work in a large React tree?

Move as much as possible into server components, keep client components small, and lazy load heavy parts that the user does not need at first. Avoid large context providers high in the tree, because a change there can re-render a lot of components. Measure the bundle and the hydration time after each change.

## 114: How does React Server Components change the cost of a page?

Server components run on the server and send only their output, so their code is not in the browser bundle. This lowers JavaScript size and hydration time. The cost moves to the server, where render and data calls happen per request or per cache entry.

## 115: What is the cost of passing large props from a server component to a client component?

Props that cross from a server to a client component are serialized and sent to the browser. A large object adds bytes to the page and can slow hydration. Pass only the fields the client component uses, or pass an ID and fetch the rest on the client.

## 116: What is the difference between a static shell and a dynamic hole in PPR?

The static shell is the part of the page that is the same for every visitor, and it is prerendered. A dynamic hole is a part that depends on request data, and it is filled at request time. The hole sits behind a Suspense boundary so that the shell can ship first.

## 117: Why might PPR not help a page where every part is personalized?

If every component reads user data, the static shell is almost empty. The CDN can serve little, and most of the work happens on the server. In that case, ISR for the public parts or plain SSR with caching may be cheaper and simpler.

## 118: How do you check which parts of a Next.js page are static or dynamic?

Run the production build and read the route table it prints. Routes marked as static, dynamic or partially prerendered show the mode each route uses. Use this output before and after a change to confirm the strategy you expect.

## 119: How does caching interact with request-time data such as cookies?

Cookies and headers are request-time data, so a cache entry that reads them must include that data in its key, or it must not be cached. Using "use cache: private" in Next.js lets you cache per user data with a lifetime, but it is not shared between users. Choose the cache scope that matches the data's audience.

## 120: What is the cost of a cache that stores per-user HTML?

Per-user HTML has a low hit rate, because each user has a different page. The cache fills with entries that are used only once, and it uses memory and CDN storage. Keep per-user data small and separate from the shared shell, so the shared part stays cached.

## 121: How do you prevent a cache from serving the wrong user's content?

Never put per-user data in a shared cache key without the user ID or a session key. Use Vary headers or private caching for personalized responses, and set Cache-Control to private where needed. A wrong cache entry is a privacy problem as well as a speed problem.

```javascript
// Node.js: mark personalized HTML as private so shared caches do not store it
import { createServer } from "node:http";

createServer((req, res) => {
  res.setHeader("Cache-Control", "private, no-store");
  res.setHeader("Content-Type", "text/html; charset=utf-8");
  res.end("<p>Hello, your account</p>");
}).listen(3000);
```

## 122: How do you handle an SSR page that needs a fresh database read but still wants fast TTFB?

Stream the page so the static parts go out first, and keep the database read behind a Suspense boundary. Use a read replica or a cache layer close to the app to lower query time. Combined, these changes keep TTFB low while the page still shows current data.

## 123: What is the cost of database connections per request in SSR?

Opening a new database connection for every request adds latency and can exhaust the database's connection limit under load. Use a connection pool, and reuse it across requests. In serverless or edge setups, use a pooler or a driver built for short-lived connections.

```javascript
// Node.js: share one connection pool across requests
import pg from "pg";

const pool = new pg.Pool({ max: 10 }); // reuse connections instead of opening one per request

export async function getProduct(id) {
  const { rows } = await pool.query("SELECT * FROM products WHERE id = $1", [
    id,
  ]);
  return rows[0];
}
```

## 124: How does a slow database query change the best rendering strategy?

A slow query makes SSR slow for every request that runs it. If the data changes rarely, caching the result or moving the page to ISR removes the query from most requests. If the data changes often, the fix is to speed up the query with indexes, or to load the slow part behind a stream.

## 125: How do you measure the cache hit ratio for a Node.js render cache?

Count hits and misses in your cache code, and export the numbers to your metrics system. The ratio is hits divided by the total number of lookups. Watch the ratio over time, because a fall in the ratio often means a deploy or a traffic change has broken the key.

```javascript
// Node.js: count hits and misses for a render cache
const stats = { hits: 0, misses: 0 };

export function cacheRatio() {
  const total = stats.hits + stats.misses;
  return total === 0 ? 0 : stats.hits / total;
}

export function record(hit) {
  if (hit) stats.hits += 1;
  else stats.misses += 1;
}
```

## 126: What is the cost of a cache stampede on an SSR origin?

When a popular entry expires, many requests can miss the cache and render the same page at once. That spike can overload the database and the server. Use request coalescing, so one render serves all waiting requests for the same key.

```javascript
// Node.js: coalesce concurrent renders for the same key into one promise
const inflight = new Map();

export function coalescedRender(key, renderFn) {
  if (inflight.has(key)) return inflight.get(key);
  const p = renderFn().finally(() => inflight.delete(key));
  inflight.set(key, p);
  return p;
}
```

## 127: How do you use a CDN to protect an SSR origin?

Put the CDN in front of the origin and cache responses for pages that are shared between users. Set s-maxage in Cache-Control for the CDN, and keep the browser max-age short. The origin then sees only the cache misses, which keeps its load steady during traffic spikes.

## 128: What is the cost of purging a CDN cache too often?

Purging removes cached pages, so the next requests all go to the origin. Frequent or wide purges, such as purging every page on each deploy, can cause a load spike. Purge only the paths that changed, or use tags to target a set of pages.

## 129: How do cache tags help rendering performance?

Cache tags let you mark cached pages with labels, such as product-42. When product 42 changes, you purge or revalidate only the pages with that tag. This keeps the cache warm for pages that did not change, and it avoids a full rebuild.

## 130: How do you choose between SSG and SSR for a page with a 10-minute freshness need?

ISR with a 600 second revalidate time is usually the best fit. The page is served from the cache, and the origin runs a render at most once every 10 minutes. SSR would render on every request, which costs more for the same freshness.

## 131: What is the cost of server-side rendering a page that users rarely visit?

A rarely visited SSR page keeps its server code loaded and uses memory, even when few users arrive. Its cold start is slower because the cache is empty. For rarely visited pages, SSG or ISR is often cheaper, because the file is ready before the first visit.

## 132: How do you choose an SSR runtime for cost and speed?

Compare the price per request, the CPU time per render, and the cold start time. A runtime with a fast cold start can be cheaper for bursty traffic. Test the real render on each runtime with a load test before you commit to one.

## 133: What is the cost of running a heavy image transform inside the render?

An image transform during render uses CPU and adds time to every page request. Move resizing to build time, to an image service, or to a cache, so the render only returns a URL. The page then loads faster, and the server does less work.

## 134: What is the benefit of a responsive image in a rendered page?

Responsive images let the browser pick the smallest good file for the screen size. The browser downloads less data on phones, which speeds up LCP. Use the srcset and sizes attributes, and set width and height to avoid layout shift.

```javascript
// Browser (JSX): a responsive hero image that avoids layout shift
export function Hero() {
  return (
    <img
      src="/images/hero-800.jpg"
      srcSet="/images/hero-400.jpg 400w, /images/hero-800.jpg 800w, /images/hero-1600.jpg 1600w"
      sizes="(max-width: 600px) 100vw, 800px"
      width={800}
      height={450}
      alt="Product hero"
    />
  );
}
```

## 135: Why does the fetchpriority attribute matter for LCP?

The fetchpriority attribute tells the browser that an image or resource is more important than others. Setting it to high on the hero image lets the browser start that download sooner. It helps LCP without changing the rendering strategy.

## 136: What is the cost of render-blocking fonts?

Web fonts can hide text until they load, which delays the first meaningful paint. Use font-display: swap or optional, and preload the font file that the first screen needs. Keep the number of font files low.

## 137: How do you reduce the cost of a large CSS file on an SSR page?

Split CSS by route, inline the critical CSS for the first screen, and load the rest later. Remove unused rules with a build step that checks the actual usage. Smaller CSS speeds up the first paint in every rendering strategy.

## 138: What is the trade-off of inlining critical CSS?

Inlining critical CSS removes a round trip before the first paint, so the page shows sooner. The HTML grows, and the inlined CSS is not cached separately from the page. Inline only the styles needed for the first screen, and keep the rest in a cached file.

## 139: How do you check whether a rendering change made a page faster in production?

Compare field data before and after the release, using the same pages and the same user mix. Look at LCP, INP and TTFB at the 75th percentile. A lab test can confirm a change, but the field numbers show whether real users saw the gain.

## 140: How do you run an A/B test for a rendering strategy?

Send a share of users to the new strategy, and keep the rest on the old one. Measure the same field metrics for both groups, plus the server cost per request and the cache hit ratio. Keep the test long enough to cover normal traffic changes, such as weekdays and weekends.

## 141: What is the cost of a rendering strategy that works only in the lab?

A lab test runs on a fast machine with a clean cache and no real user data. A strategy that looks fast in the lab can be slow for users with old phones or cold caches. Always check the field data after a release to confirm the result.

## 142: How do you explain the cost of SSR to a product manager?

Explain that each page view with SSR uses server time, and that the cost grows with traffic. Show the cache hit ratio and the monthly server cost, then compare it with the cost of ISR or static pages. Present the trade-off as fresh data for a set cost, not as a choice between fast and slow.

## 143: When does full SSR still make sense for performance?

SSR is a good choice when the content changes for every user and must be fresh, such as a live price for each visitor. With a fast render and good caching of shared parts, the first paint can still be quick. Measure the render time and the data time before you accept the cost.

## 144: How do you avoid a slow redirect chain in SSR?

Each redirect is a full round trip, and a chain of redirects adds several trips before the page renders. Handle common redirects at the CDN or edge, and keep the redirect target stable. Check the chain with a tool such as curl -I to count the hops.

## 145: What is the cost of a client-side redirect after the page loads?

A redirect done with JavaScript after the page loads makes the user wait for the HTML, the bundle, the hydration and then the redirect. A server-side redirect sends the user to the new page with no page render. Use server or edge redirects when the target is known in advance.

## 146: How do you control the cost of logging in an SSR render?

Logging every render with full objects can slow the server and fill log storage. Log only errors and summary timings, and sample the rest. Use structured logs with fields you can filter on, so the cost of search stays low.

## 147: How do you reduce the cost of error pages in SSR?

Error pages that render on every request can add load during an outage, when traffic is already high. Serve a static error page from the CDN for the common cases, and keep the dynamic error page for the cases that need it. This keeps the origin up during incidents.

## 148: How do you choose the cache lifetime for a static asset versus an HTML page?

Static assets with hashed names can be cached for a year, because a new release uses a new file name. HTML pages need shorter lifetimes, because they point to new assets and content. A common setup is long cache times for assets and short or revalidated times for HTML.

## 149: What is the impact of many small requests on a rendered page?

Each request adds connection setup and a round trip, even with HTTP/2 or HTTP/3. Many small requests can delay the page even when each file is small. Bundle files where it helps, and check the waterfall in DevTools to find the chain of requests that slows the page.

## 150: How would you tune a slow SSR page that serves a large shop catalog end to end?

Start by measuring TTFB, server render time and the database time with Server-Timing. Cache shared parts at the CDN with ISR or on-demand revalidation, and move personal data into small streamed parts. Keep the client bundle small with server components, and check the field data for LCP and INP after each change.
