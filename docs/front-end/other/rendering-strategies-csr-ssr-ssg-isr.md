# Rendering Strategies (CSR, SSR, SSG, ISR) Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. It covers client-side rendering (CSR), server-side rendering (SSR), static site generation (SSG), incremental static regeneration (ISR), streaming, edge rendering, partial prerendering and caching. Code examples use JavaScript and TypeScript. Framework examples use the Next.js 16 App Router, Nuxt and Astro, and the answers describe the current APIs as of late 2026.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is rendering in a web app?](#1-what-is-rendering-in-a-web-app)
- [2: What is the difference between client-side and server-side rendering?](#2-what-is-the-difference-between-client-side-and-server-side-rendering)
- [3: What is client-side rendering (CSR)?](#3-what-is-client-side-rendering-csr)
- [4: What is server-side rendering (SSR)?](#4-what-is-server-side-rendering-ssr)
- [5: What is static site generation (SSG)?](#5-what-is-static-site-generation-ssg)
- [6: What is incremental static regeneration (ISR)?](#6-what-is-incremental-static-regeneration-isr)
- [7: What is the main downside of pure CSR for the first page load?](#7-what-is-the-main-downside-of-pure-csr-for-the-first-page-load)
- [8: What does the browser receive in the first response for a CSR app?](#8-what-does-the-browser-receive-in-the-first-response-for-a-csr-app)
- [9: What does the browser receive in the first response for an SSR page?](#9-what-does-the-browser-receive-in-the-first-response-for-an-ssr-page)
- [10: What is hydration?](#10-what-is-hydration)
- [11: What is a hydration mismatch?](#11-what-is-a-hydration-mismatch)
- [12: What is time to first byte (TTFB)?](#12-what-is-time-to-first-byte-ttfb)
- [13: What is first contentful paint (FCP)?](#13-what-is-first-contentful-paint-fcp)
- [14: What is largest contentful paint (LCP)?](#14-what-is-largest-contentful-paint-lcp)
- [15: Why does rendering strategy affect SEO?](#15-why-does-rendering-strategy-affect-seo)
- [16: When would you choose SSG over SSR?](#16-when-would-you-choose-ssg-over-ssr)
- [17: When would you choose CSR over SSR?](#17-when-would-you-choose-csr-over-ssr)
- [18: What is a single page application (SPA)?](#18-what-is-a-single-page-application-spa)
- [19: What is a multi page application (MPA)?](#19-what-is-a-multi-page-application-mpa)
- [20: What happens during the build step of an SSG site?](#20-what-happens-during-the-build-step-of-an-ssg-site)
- [21: What is a static export in Next.js?](#21-what-is-a-static-export-in-nextjs)
- [22: What does generateStaticParams do in the Next.js App Router?](#22-what-does-generatestaticparams-do-in-the-nextjs-app-router)
- [23: What does the revalidate option do in a Next.js fetch call?](#23-what-does-the-revalidate-option-do-in-a-nextjs-fetch-call)
- [24: What does 'use client' mean in Next.js?](#24-what-does-use-client-mean-in-nextjs)
- [25: Are components in the Next.js App Router server components by default?](#25-are-components-in-the-nextjs-app-router-server-components-by-default)
- [26: What is a React Server Component?](#26-what-is-a-react-server-component)
- [27: Can a server component use useState or useEffect?](#27-can-a-server-component-use-usestate-or-useeffect)
- [28: What does Suspense do when rendering on the server?](#28-what-does-suspense-do-when-rendering-on-the-server)
- [29: What is loading.js in the Next.js App Router?](#29-what-is-loadingjs-in-the-nextjs-app-router)
- [30: What does it mean for a route to be dynamically rendered in Next.js?](#30-what-does-it-mean-for-a-route-to-be-dynamically-rendered-in-nextjs)
- [31: What happens when a Next.js page calls cookies() or headers()?](#31-what-happens-when-a-nextjs-page-calls-cookies-or-headers)
- [32: What is the default caching behavior of fetch in Next.js 15 and later?](#32-what-is-the-default-caching-behavior-of-fetch-in-nextjs-15-and-later)
- [33: How does Nuxt decide whether to render a page on the server?](#33-how-does-nuxt-decide-whether-to-render-a-page-on-the-server)
- [34: What is nuxi generate used for?](#34-what-is-nuxi-generate-used-for)
- [35: What does Astro ship to the browser by default?](#35-what-does-astro-ship-to-the-browser-by-default)
- [36: What is an Astro island?](#36-what-is-an-astro-island)
- [37: What does the client:visible directive do in Astro?](#37-what-does-the-clientvisible-directive-do-in-astro)
- [38: Why does a CDN matter for static rendering?](#38-why-does-a-cdn-matter-for-static-rendering)
- [39: What is the difference between a Node.js server and a static host?](#39-what-is-the-difference-between-a-nodejs-server-and-a-static-host)
- [40: What does Cache-Control: max-age do?](#40-what-does-cache-control-max-age-do)
- [41: What does s-maxage do in a Cache-Control header?](#41-what-does-s-maxage-do-in-a-cache-control-header)
- [42: What does stale-while-revalidate mean in a cache header?](#42-what-does-stale-while-revalidate-mean-in-a-cache-header)
- [43: What is the difference between build time and request time?](#43-what-is-the-difference-between-build-time-and-request-time)
- [44: Why do CSR apps show a 404 when a user refreshes a deep link, and how do you fix it?](#44-why-do-csr-apps-show-a-404-when-a-user-refreshes-a-deep-link-and-how-do-you-fix-it)
- [45: What is progressive enhancement?](#45-what-is-progressive-enhancement)
- [46: What is streaming in server rendering?](#46-what-is-streaming-in-server-rendering)
- [47: What is the Pages Router getStaticProps function in Next.js?](#47-what-is-the-pages-router-getstaticprops-function-in-nextjs)
- [48: What is getServerSideProps in the Next.js Pages Router?](#48-what-is-getserversideprops-in-the-nextjs-pages-router)
- [49: Why does Nuxt send a payload along with the server rendered HTML?](#49-why-does-nuxt-send-a-payload-along-with-the-server-rendered-html)
- [50: What is a streaming response compared with a normal response?](#50-what-is-a-streaming-response-compared-with-a-normal-response)

### Moderate Questions (51-100)

- [51: How does the Next.js App Router decide whether a route is static or dynamic?](#51-how-does-the-nextjs-app-router-decide-whether-a-route-is-static-or-dynamic)
- [52: What is the cacheComponents flag in Next.js 16?](#52-what-is-the-cachecomponents-flag-in-nextjs-16)
- [53: What does the 'use cache' directive do?](#53-what-does-the-use-cache-directive-do)
- [54: How do you control how long a 'use cache' result lasts?](#54-how-do-you-control-how-long-a-use-cache-result-lasts)
- [55: What is cacheTag and how is it used?](#55-what-is-cachetag-and-how-is-it-used)
- [56: What does revalidateTag do in Next.js 16?](#56-what-does-revalidatetag-do-in-nextjs-16)
- [57: What does updateTag do, and how is it different from revalidateTag?](#57-what-does-updatetag-do-and-how-is-it-different-from-revalidatetag)
- [58: What does revalidatePath do?](#58-what-does-revalidatepath-do)
- [59: What does refresh() from next/cache do?](#59-what-does-refresh-from-nextcache-do)
- [60: How do you update data in a Server Action and keep the page fresh?](#60-how-do-you-update-data-in-a-server-action-and-keep-the-page-fresh)
- [61: What is the difference between time based and on demand revalidation?](#61-what-is-the-difference-between-time-based-and-on-demand-revalidation)
- [62: What are the main caching layers in the Next.js App Router?](#62-what-are-the-main-caching-layers-in-the-nextjs-app-router)
- [63: What is request memoization in Next.js?](#63-what-is-request-memoization-in-nextjs)
- [64: What is the Router Cache in the Next.js App Router?](#64-what-is-the-router-cache-in-the-nextjs-app-router)
- [65: Why should you be careful with route segment config like dynamic and revalidate in Next.js 16?](#65-why-should-you-be-careful-with-route-segment-config-like-dynamic-and-revalidate-in-nextjs-16)
- [66: What is partial prerendering (PPR)?](#66-what-is-partial-prerendering-ppr)
- [67: How does partial prerendering work in Next.js 16?](#67-how-does-partial-prerendering-work-in-nextjs-16)
- [68: Why does partial prerendering need Suspense boundaries?](#68-why-does-partial-prerendering-need-suspense-boundaries)
- [69: What is the static shell in partial prerendering?](#69-what-is-the-static-shell-in-partial-prerendering)
- [70: How does streaming SSR use Suspense boundaries?](#70-how-does-streaming-ssr-use-suspense-boundaries)
- [71: What is selective hydration?](#71-what-is-selective-hydration)
- [72: What is progressive hydration?](#72-what-is-progressive-hydration)
- [73: What is resumability and how does it differ from hydration?](#73-what-is-resumability-and-how-does-it-differ-from-hydration)
- [74: What is a request waterfall in server rendering?](#74-what-is-a-request-waterfall-in-server-rendering)
- [75: How do you avoid request waterfalls in Server Components?](#75-how-do-you-avoid-request-waterfalls-in-server-components)
- [76: What is edge rendering?](#76-what-is-edge-rendering)
- [77: What are the limits of edge runtimes compared with Node.js?](#77-what-are-the-limits-of-edge-runtimes-compared-with-nodejs)
- [78: When is edge rendering a good choice?](#78-when-is-edge-rendering-a-good-choice)
- [79: How do you run a Next.js route on the edge runtime?](#79-how-do-you-run-a-nextjs-route-on-the-edge-runtime)
- [80: Where does Next.js middleware run and what is it used for?](#80-where-does-nextjs-middleware-run-and-what-is-it-used-for)
- [81: What is the Vary header and why does it matter for SSR caching?](#81-what-is-the-vary-header-and-why-does-it-matter-for-ssr-caching)
- [82: Why can caching personalized pages leak data?](#82-why-can-caching-personalized-pages-leak-data)
- [83: What does Cache-Control no-store mean?](#83-what-does-cache-control-no-store-mean)
- [84: What does the first request after an ISR page expires look like?](#84-what-does-the-first-request-after-an-isr-page-expires-look-like)
- [85: What is a cache stampede or thundering herd, and how do you reduce it?](#85-what-is-a-cache-stampede-or-thundering-herd-and-how-do-you-reduce-it)
- [86: How do you set ISR style revalidation in Nuxt?](#86-how-do-you-set-isr-style-revalidation-in-nuxt)
- [87: What is the difference between swr and isr in Nuxt route rules?](#87-what-is-the-difference-between-swr-and-isr-in-nuxt-route-rules)
- [88: How do you prerender a page in Astro?](#88-how-do-you-prerender-a-page-in-astro)
- [89: How do you turn on server rendering for part of an Astro site?](#89-how-do-you-turn-on-server-rendering-for-part-of-an-astro-site)
- [90: What are Astro server islands?](#90-what-are-astro-server-islands)
- [91: What does the ClientRouter component do in Astro?](#91-what-does-the-clientrouter-component-do-in-astro)
- [92: How does React Router framework mode choose between SSR and SPA output?](#92-how-does-react-router-framework-mode-choose-between-ssr-and-spa-output)
- [93: How do you stop a client only widget from running on the server?](#93-how-do-you-stop-a-client-only-widget-from-running-on-the-server)
- [94: How do you measure rendering performance in production?](#94-how-do-you-measure-rendering-performance-in-production)
- [95: What is INP and how does rendering strategy affect it?](#95-what-is-inp-and-how-does-rendering-strategy-affect-it)
- [96: How do you cache a slow database query in a Next.js 16 app?](#96-how-do-you-cache-a-slow-database-query-in-a-nextjs-16-app)
- [97: How can you tell whether a Next.js response came from the cache?](#97-how-can-you-tell-whether-a-nextjs-response-came-from-the-cache)
- [98: How would you refresh a list on a page after a client side action in Next.js?](#98-how-would-you-refresh-a-list-on-a-page-after-a-client-side-action-in-nextjs)
- [99: What does Next.js do with an unmatched route in the App Router?](#99-what-does-nextjs-do-with-an-unmatched-route-in-the-app-router)
- [100: How do you decide which rendering strategy to use for a new page?](#100-how-do-you-decide-which-rendering-strategy-to-use-for-a-new-page)

### Advanced Questions (101-150)

- [101: How does the React Server Components payload differ from HTML?](#101-how-does-the-react-server-components-payload-differ-from-html)
- [102: How does Next.js use the RSC payload during client navigation?](#102-how-does-nextjs-use-the-rsc-payload-during-client-navigation)
- [103: What is the role of the client component reference in the RSC payload?](#103-what-is-the-role-of-the-client-component-reference-in-the-rsc-payload)
- [104: Why can't a server component pass a function prop to a client component?](#104-why-cant-a-server-component-pass-a-function-prop-to-a-client-component)
- [105: How does React decide what to stream first in an SSR response?](#105-how-does-react-decide-what-to-stream-first-in-an-ssr-response)
- [106: How would you use renderToPipeableStream to handle crawlers differently from users?](#106-how-would-you-use-rendertopipeablestream-to-handle-crawlers-differently-from-users)
- [107: What happens to the status code when a streamed response fails after the shell is sent?](#107-what-happens-to-the-status-code-when-a-streamed-response-fails-after-the-shell-is-sent)
- [108: How do redirects and notFound work in a streaming App Router page?](#108-how-do-redirects-and-notfound-work-in-a-streaming-app-router-page)
- [109: How would you design an on demand ISR system for a product catalog with millions of pages?](#109-how-would-you-design-an-on-demand-isr-system-for-a-product-catalog-with-millions-of-pages)
- [110: Why does a large generateStaticParams list slow down deployments?](#110-why-does-a-large-generatestaticparams-list-slow-down-deployments)
- [111: What does dynamicParams control in Next.js?](#111-what-does-dynamicparams-control-in-nextjs)
- [112: How does an in-memory ISR cache behave on serverless platforms?](#112-how-does-an-in-memory-isr-cache-behave-on-serverless-platforms)
- [113: How do you run Next.js ISR in a self-hosted setup?](#113-how-do-you-run-nextjs-isr-in-a-self-hosted-setup)
- [114: How do you make sure a CDN purge reaches every cached copy?](#114-how-do-you-make-sure-a-cdn-purge-reaches-every-cached-copy)
- [115: What is origin shielding?](#115-what-is-origin-shielding)
- [116: What is stale-if-error and when does it help?](#116-what-is-stale-if-error-and-when-does-it-help)
- [117: How do you avoid cache key explosion when caching personalized content?](#117-how-do-you-avoid-cache-key-explosion-when-caching-personalized-content)
- [118: How do query strings affect caching, and how do you normalize them?](#118-how-do-query-strings-affect-caching-and-how-do-you-normalize-them)
- [119: How do you handle version skew during a deployment of an SSR app?](#119-how-do-you-handle-version-skew-during-a-deployment-of-an-ssr-app)
- [120: What is a hydration cost, and how do you measure it?](#120-what-is-a-hydration-cost-and-how-do-you-measure-it)
- [121: How do you secure a revalidation webhook?](#121-how-do-you-secure-a-revalidation-webhook)
- [122: What is cache poisoning in an SSR app and how do you prevent it?](#122-what-is-cache-poisoning-in-an-ssr-app-and-how-do-you-prevent-it)
- [123: How do Server Actions protect against forged requests?](#123-how-do-server-actions-protect-against-forged-requests)
- [124: Why should you not trust the rendering component to check authorization?](#124-why-should-you-not-trust-the-rendering-component-to-check-authorization)
- [125: How do you design a data access layer that works with cached and dynamic rendering?](#125-how-do-you-design-a-data-access-layer-that-works-with-cached-and-dynamic-rendering)
- [126: How do you handle a page that mixes static and personal data?](#126-how-do-you-handle-a-page-that-mixes-static-and-personal-data)
- [127: What is the trade-off between SSR and a CSR fallback for a dashboard?](#127-what-is-the-trade-off-between-ssr-and-a-csr-fallback-for-a-dashboard)
- [128: How do you decide between the edge and a regional server for SSR?](#128-how-do-you-decide-between-the-edge-and-a-regional-server-for-ssr)
- [129: How do you prevent a waterfall caused by fetching in multiple layouts?](#129-how-do-you-prevent-a-waterfall-caused-by-fetching-in-multiple-layouts)
- [130: What does React.cache do in a Server Component?](#130-what-does-reactcache-do-in-a-server-component)
- [131: How would you migrate a large Pages Router app to the App Router without downtime?](#131-how-would-you-migrate-a-large-pages-router-app-to-the-app-router-without-downtime)
- [132: What changed in fetch caching between Next.js 14 and Next.js 15?](#132-what-changed-in-fetch-caching-between-nextjs-14-and-nextjs-15)
- [133: How does Nuxt's Nitro server handle route rules at the edge?](#133-how-does-nuxts-nitro-server-handle-route-rules-at-the-edge)
- [134: How do you test that a cached page is revalidated after a change?](#134-how-do-you-test-that-a-cached-page-is-revalidated-after-a-change)
- [135: How would you design a news site with fast pages and live scores?](#135-how-would-you-design-a-news-site-with-fast-pages-and-live-scores)
- [136: How would you add an A/B test that runs at the edge without breaking caching?](#136-how-would-you-add-an-ab-test-that-runs-at-the-edge-without-breaking-caching)
- [137: How do you budget TTFB across rendering stages?](#137-how-do-you-budget-ttfb-across-rendering-stages)
- [138: What is the Server-Timing header and how is it used for rendering work?](#138-what-is-the-server-timing-header-and-how-is-it-used-for-rendering-work)
- [139: What is a partial prerender fallback, and why can it show stale content?](#139-what-is-a-partial-prerender-fallback-and-why-can-it-show-stale-content)
- [140: How does rendering affect accessibility?](#140-how-does-rendering-affect-accessibility)
- [141: What is the main risk of a client only SPA for security?](#141-what-is-the-main-risk-of-a-client-only-spa-for-security)
- [142: How do you handle environment variables in SSR and static builds?](#142-how-do-you-handle-environment-variables-in-ssr-and-static-builds)
- [143: How do you handle time zones and dates in SSG output?](#143-how-do-you-handle-time-zones-and-dates-in-ssg-output)
- [144: How would you debug a hydration error that only happens in production?](#144-how-would-you-debug-a-hydration-error-that-only-happens-in-production)
- [145: How does Astro's island architecture reduce JavaScript, and what is its cost?](#145-how-does-astros-island-architecture-reduce-javascript-and-what-is-its-cost)
- [146: How do you choose between an SPA, MPA and hybrid for a large admin tool?](#146-how-do-you-choose-between-an-spa-mpa-and-hybrid-for-a-large-admin-tool)
- [147: What observability data should you collect for a rendering pipeline?](#147-what-observability-data-should-you-collect-for-a-rendering-pipeline)
- [148: How do you load test an SSR or ISR app?](#148-how-do-you-load-test-an-ssr-or-isr-app)
- [149: How do you decide whether a page should use stale-while-revalidate or wait for fresh data?](#149-how-do-you-decide-whether-a-page-should-use-stale-while-revalidate-or-wait-for-fresh-data)
- [150: How would you explain the trade-offs of CSR, SSR, SSG, ISR and PPR to a team?](#150-how-would-you-explain-the-trade-offs-of-csr-ssr-ssg-isr-and-ppr-to-a-team)

---

# Easy Questions (1-50)

## 1: What is rendering in a web app?

Rendering is the work of turning data and code into the HTML, CSS and visual output that the browser shows. In a web app, that work can happen on the server, in the browser, at build time, or at the edge. The rendering strategy you pick decides where and when that work runs, and that affects speed, cost, freshness and SEO.

## 2: What is the difference between client-side and server-side rendering?

With client-side rendering (CSR), the browser downloads JavaScript and builds the page itself. With server-side rendering (SSR), the server builds the HTML for each request and sends it to the browser, which can show it before the JavaScript runs. Both can end up with an interactive page, but the first paint and the first HTML the browser gets are different.

## 3: What is client-side rendering (CSR)?

CSR means the browser runs the JavaScript that creates the page's content. A typical CSR app serves a near-empty `index.html` with a `<script>` tag, then React, Vue or another library fetches data and builds the DOM. Tools like Vite, Create React App (now retired) and Nuxt in SPA mode produce CSR apps. CSR is simple to host because the output is just static files.

## 4: What is server-side rendering (SSR)?

SSR means the server runs the rendering code for each incoming request. It fetches the data, renders the HTML, and sends the finished page. The browser can display the content as soon as the HTML arrives, and then the client-side JavaScript attaches event handlers, a step called hydration. SSR gives fresh content on every request, but the server does work for every visit.

## 5: What is static site generation (SSG)?

SSG renders pages once, at build time, and saves the HTML files. When a user asks for a page, the server or CDN sends the saved file without running any rendering code. SSG is the fastest option and the cheapest to host, but the content is only as fresh as the last build. Blogs, docs and marketing pages are common SSG cases.

## 6: What is incremental static regeneration (ISR)?

ISR is a middle ground between SSG and SSR. Pages are built as static files, but they are rebuilt in the background after a set time or when something triggers a refresh. The first visitor after the expiry time may get the old page while the new one is being generated. Next.js and Nuxt (through Nitro route rules) both support ISR style caching. The term was made popular by Next.js.

## 7: What is the main downside of pure CSR for the first page load?

The browser has to download, parse and run the JavaScript before it can show real content. On slow networks or low-end phones, users may see a blank page or a spinner for a long time. Search engines and social media preview bots may also see little content if they do not run JavaScript. Code splitting and preloading can reduce the wait, but they do not remove it.

## 8: What does the browser receive in the first response for a CSR app?

The first response is usually a small HTML file with an empty container element, such as `<div id="root"></div>`, and links to JavaScript and CSS files. The page content is missing until the scripts run and fetch the data they need.

```html
<!doctype html>
<html>
  <head>
    <title>My app</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/assets/index-abc123.js"></script>
  </body>
</html>
```

## 9: What does the browser receive in the first response for an SSR page?

The first response is a complete HTML document with the content already in place, plus the same script tags as a CSR app. Users and crawlers can read the text before the JavaScript loads. The scripts then hydrate the page so buttons and forms start working.

## 10: What is hydration?

Hydration is the step where client-side JavaScript takes HTML that the server (or build step) already rendered and attaches event listeners and component state to it. The DOM is reused rather than rebuilt. Until hydration finishes, the page looks right but clicks may do nothing.

## 11: What is a hydration mismatch?

A hydration mismatch happens when the HTML the client renders during hydration is different from the HTML the server sent. Common causes are reading `window`, `localStorage` or the current time during render, random IDs, and invalid HTML nesting. React logs a warning and may throw away the server HTML and re-render on the client. The fix is to make the first client render match the server output, and to move browser-only code into an effect or a client-only component.

## 12: What is time to first byte (TTFB)?

TTFB is the time from when the browser sends a request to when it receives the first byte of the response. It includes DNS lookup, connection setup, server work and network travel. SSR usually has a higher TTFB than SSG or a CDN-cached page because the server must render before it can respond. Streaming can help by sending the first bytes early.

## 13: What is first contentful paint (FCP)?

FCP is the time until the browser paints the first piece of text, an image, or other visible content from the DOM. A CSR page often has a late FCP because the scripts must run first. SSR and SSG pages can show content much earlier.

## 14: What is largest contentful paint (LCP)?

LCP measures how long it takes for the largest visible element in the viewport, such as a hero image or a large heading, to render. Google treats an LCP under 2.5 seconds as good. Rendering strategy affects LCP because the largest element often depends on data and images that the page needs before it can show them.

## 15: Why does rendering strategy affect SEO?

Search engine crawlers read the HTML they get. Google can run JavaScript, but it renders in a second pass that can be slow, and other crawlers may not run JavaScript at all. Pages that ship full HTML (SSR, SSG, ISR) are easier to index than pages that depend on client-side fetching. Metadata like the title and description should also be in the initial HTML.

## 16: When would you choose SSG over SSR?

Choose SSG when the content is the same for every user and changes rarely, such as documentation, a blog or a landing page. SSG pages cost little to serve and load fast from a CDN. Choose SSR when the page depends on the request, such as a logged-in dashboard or a page with personal data, or when the content must be fresh on every visit.

## 17: When would you choose CSR over SSR?

Choose CSR for pages behind a login where SEO does not matter and the content is private, such as an internal admin tool. CSR also suits apps where most of the value comes after the first load, like a drawing tool or a data-heavy editor. A CSR app is also easier to host because it needs no server to render pages.

## 18: What is a single page application (SPA)?

An SPA loads one HTML page and then changes the content with JavaScript as the user moves around. The router updates the URL with the History API and renders the new view in the browser. SPAs feel fast after the first load, but the first load is heavier, and SEO needs extra work.

## 19: What is a multi page application (MPA)?

An MPA is a site where each page is a separate HTML document. Every link click asks the server (or a static file host) for a new page. MPAs are simple and SEO friendly. Frameworks like Astro and Next.js can mix MPA navigation with client-side transitions to get some of the speed of an SPA.

## 20: What happens during the build step of an SSG site?

The build runs the rendering code once for each route, writes the HTML (and usually the JSON data and assets) to an output folder, and stops. For dynamic routes, the build needs a list of the paths to create. In Next.js this list comes from `generateStaticParams`. In Astro it comes from `getStaticPaths` in the page file. Deploying the output folder to a CDN finishes the process.

## 21: What is a static export in Next.js?

A static export produces a folder of plain HTML, CSS and JavaScript files with no Node.js server. You turn it on with `output: 'export'` in the config. It works on any static host. Features that need a server, such as the default image optimizer, route handlers that read request data, middleware, and ISR, do not work in this mode.

```js
// next.config.mjs
/** @type {import('next').NextConfig} */
const nextConfig = {
  output: "export",
};

export default nextConfig;
```

## 22: What does generateStaticParams do in the Next.js App Router?

`generateStaticParams` tells Next.js which values of a dynamic route segment to render at build time. It returns an array of param objects. Each object becomes a static page.

```js
// app/blog/[slug]/page.js
export async function generateStaticParams() {
  const posts = await fetch("https://api.example.com/posts").then((res) =>
    res.json(),
  );

  return posts.map((post) => ({ slug: post.slug }));
}

export default async function BlogPost({ params }) {
  const { slug } = await params;
  // render the post for this slug
  return <h1>{slug}</h1>;
}
```

## 23: What does the revalidate option do in a Next.js fetch call?

Inside a Server Component, you can pass `next: { revalidate: seconds }` to `fetch`. Next.js caches the response and treats it as fresh for that many seconds. After that, the next request gets the stale copy while a new copy is fetched in the background. This is the fetch level version of time based revalidation.

```js
const res = await fetch("https://api.example.com/products", {
  next: { revalidate: 60 },
});
const products = await res.json();
```

## 24: What does 'use client' mean in Next.js?

The `'use client'` directive at the top of a file marks it as a client component. The file and the components it imports are bundled for the browser and can use state, effects and browser events. Components without the directive are server components by default in the App Router.

```jsx
"use client";

import { useState } from "react";

export default function LikeButton() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>Like {count}</button>;
}
```

## 25: Are components in the Next.js App Router server components by default?

Yes. In the App Router every component is a React Server Component unless a file starts with `'use client'` or the component is imported from a client file. Server components run only on the server. They can read the database or file system directly and send no JavaScript for themselves to the browser.

## 26: What is a React Server Component?

A React Server Component is a component that renders on the server and sends its output to the client as a special serialized format (the RSC payload), not as JavaScript that has to run in the browser. It can be async and can await data. Its code does not ship to the browser, which means smaller bundles.

## 27: Can a server component use useState or useEffect?

No. State and effects need the browser, so they only work in client components. A server component can pass data as props to a client component, and the client component can hold the state. This split is the main design rule of the App Router.

## 28: What does Suspense do when rendering on the server?

Suspense marks a part of the tree that may take time to load. When the server streams the page, it sends the fallback first, then sends the real content when the wrapped component is ready. This lets the rest of the page appear before a slow query finishes.

```jsx
import { Suspense } from "react";
import Reviews from "./reviews";

export default function ProductPage() {
  return (
    <main>
      <h1>Product</h1>
      <Suspense fallback={<p>Loading reviews...</p>}>
        <Reviews />
      </Suspense>
    </main>
  );
}
```

## 29: What is loading.js in the Next.js App Router?

`loading.js` is a special file that Next.js wraps around a route segment in a Suspense boundary. It shows while the page's server components are loading. It gives an instant loading state on navigation without writing Suspense by hand.

## 30: What does it mean for a route to be dynamically rendered in Next.js?

A dynamically rendered route is rendered for each request, not at build time. Next.js switches a route to dynamic when it uses request data, such as `cookies()`, `headers()`, `searchParams` or an uncached fetch. The result is fresh for each visitor but cannot be shared across users.

## 31: What happens when a Next.js page calls cookies() or headers()?

Calling these request APIs tells Next.js that the page depends on the incoming request. The route becomes dynamic and is rendered per request. In Next.js 15 and later, `cookies()`, `headers()` and `params` are async, so you must `await` them.

```js
import { cookies } from "next/headers";

export default async function Page() {
  const cookieStore = await cookies();
  const theme = cookieStore.get("theme")?.value ?? "light";
  return <p>Theme: {theme}</p>;
}
```

## 32: What is the default caching behavior of fetch in Next.js 15 and later?

In Next.js 15 and later, `fetch` is not cached by default. Each call runs when the route renders. To cache a request, you pass `cache: 'force-cache'`, or use `next: { revalidate }` for time based refresh. Earlier Next.js versions cached `fetch` by default, and that change confused many upgrades.

## 33: How does Nuxt decide whether to render a page on the server?

Nuxt renders pages on the server by default, which is the `ssr: true` setting. You can set `ssr: false` in `nuxt.config` to build a client only SPA. You can also turn SSR off for some routes only, using route rules. The output depends on the build command, so `nuxi build` produces a Node server, and `nuxi generate` produces static files.

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  ssr: true,
  routeRules: {
    "/admin/**": { ssr: false },
  },
});
```

## 34: What is nuxi generate used for?

`nuxi generate` crawls the app from its routes, renders each page to HTML at build time, and writes a folder of static files. It is Nuxt's way to make an SSG site. The result can be served from any static host or CDN.

## 35: What does Astro ship to the browser by default?

Astro sends no JavaScript to the browser by default. Each page is rendered to HTML, and only components that need interactivity are sent as JavaScript. This is why Astro sites often have very small payloads. You can still use React, Vue, Svelte and other UI libraries inside Astro pages.

## 36: What is an Astro island?

An island is an interactive component in an otherwise static page. Astro renders the component to HTML on the server, then hydrates only that component in the browser. The rest of the page stays as plain HTML. The term comes from the idea that interactive parts are separate from a static sea of HTML.

## 37: What does the client:visible directive do in Astro?

`client:visible` tells Astro to load and hydrate the component only when it scrolls into view. This delays the JavaScript for components that are below the fold. Other directives include `client:load`, which hydrates right away, and `client:idle`, which waits until the browser is idle.

```astro
---
import Newsletter from '../components/Newsletter.jsx';
---

<Newsletter client:visible />
```

## 38: Why does a CDN matter for static rendering?

A CDN (content delivery network) keeps copies of your files on servers near the users. For SSG output, the CDN can answer every request with a saved HTML file, so the origin server does no work at all. This lowers latency and cost, and it handles traffic spikes well.

## 39: What is the difference between a Node.js server and a static host?

A Node.js server runs your rendering code for each request or on demand, and it needs a running process. A static host (such as an object store with a CDN) only serves files that already exist. SSR and ISR need a server or serverless functions, while SSG and CSR can run on a static host.

## 40: What does Cache-Control: max-age do?

`max-age` tells the browser and any shared cache how many seconds the response can be used without asking the server again. For example, `Cache-Control: max-age=60` means the browser can reuse the page for one minute. It applies to private caches like the browser, and `s-maxage` applies to shared caches like a CDN.

## 41: What does s-maxage do in a Cache-Control header?

`s-maxage` sets how long shared caches, such as a CDN or reverse proxy, can keep the response. It overrides `max-age` for shared caches only. A common pattern for SSR pages is `Cache-Control: public, s-maxage=60` so the CDN caches the HTML for a minute while browsers still ask for fresh copies.

## 42: What does stale-while-revalidate mean in a cache header?

`stale-while-revalidate` lets a cache serve an expired response for a set number of seconds while it fetches a new copy in the background. The user gets a fast answer, and the next user gets the fresh copy. It is the HTTP idea behind ISR and the SWR library.

```js
// Node.js route handler (Express style)
app.get("/prices", (req, res) => {
  res.set("Cache-Control", "public, s-maxage=60, stale-while-revalidate=300");
  res.send(renderPricesPage());
});
```

## 43: What is the difference between build time and request time?

Build time is when the code runs once to produce output files, before any user visits. Request time is when the server runs code because a user asked for a page. SSG does its work at build time, SSR does it at request time, and ISR does it at build time and then again in the background after the page expires.

## 44: Why do CSR apps show a 404 when a user refreshes a deep link, and how do you fix it?

On a static host, a refresh on `/products/42` asks the server for a file at that path. No such file exists because the app only has `index.html`, so the host returns 404. The fix is a rewrite rule that sends every unknown path to `index.html`, so the client router can handle the URL. The JSON below is the Vercel format, and other hosts have their own syntax for the same rule.

```json
{
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
}
```

## 45: What is progressive enhancement?

Progressive enhancement means the page works with plain HTML first, and JavaScript adds extra behavior on top. A link still navigates, and a form still submits, even if the script fails to load. Server rendered pages and Astro's default behavior fit this idea well.

## 46: What is streaming in server rendering?

Streaming means the server sends the HTML in chunks as each part is ready, instead of waiting for the whole page to finish. The browser can start painting the shell while slow parts are still loading. React's `renderToPipeableStream` (Node.js) and `renderToReadableStream` (Web Streams) are the APIs for this.

## 47: What is the Pages Router getStaticProps function in Next.js?

`getStaticProps` is a Pages Router function that runs at build time and returns props for the page. You can add a `revalidate` value to make the page ISR. It belongs to the older Pages Router, and the App Router uses Server Components and the `fetch` options instead. You will still see it in many existing projects.

```js
// pages/posts/index.js (Pages Router)
export async function getStaticProps() {
  const posts = await fetch("https://api.example.com/posts").then((r) =>
    r.json(),
  );
  return { props: { posts }, revalidate: 60 };
}

export default function Posts({ posts }) {
  return posts.map((post) => <p key={post.id}>{post.title}</p>);
}
```

## 48: What is getServerSideProps in the Next.js Pages Router?

`getServerSideProps` runs on every request and returns the props for the page. It is the Pages Router version of SSR. In the App Router, the same result comes from an async Server Component that reads request data, or from a route marked dynamic.

## 49: Why does Nuxt send a payload along with the server rendered HTML?

When Nuxt renders a page on the server, data fetched with `useAsyncData` or `useFetch` is saved in a payload. The payload is sent to the browser with the HTML. During hydration, Nuxt reads that data instead of fetching it again, so the page does not show a loading state or make a duplicate request.

## 50: What is a streaming response compared with a normal response?

A normal response is sent once, after the server has the complete body. A streaming response sends pieces as they become ready. Streaming lowers the time before the user sees something, but it also means the status code and headers must be set before the body starts, so a late error cannot change the status code.

# Moderate Questions (51-100)

## 51: How does the Next.js App Router decide whether a route is static or dynamic?

Without the newer caching model, Next.js decides based on the code. If a route reads request data like `cookies()`, `headers()` or `searchParams`, or uses an uncached fetch, it renders per request. Otherwise it can be prerendered at build time. With `cacheComponents` enabled in Next.js 16, pages are dynamic by default, and you opt parts of the work into caching with the `'use cache'` directive.

## 52: What is the cacheComponents flag in Next.js 16?

`cacheComponents` is a config option that turns on the newer caching and partial prerendering model. It replaces the older `experimental.ppr` and `dynamicIO` flags. When it is on, data and components are dynamic by default, and you cache them explicitly with `'use cache'`, `cacheLife` and `cacheTag`.

```js
// next.config.mjs
const nextConfig = {
  cacheComponents: true,
};

export default nextConfig;
```

## 53: What does the 'use cache' directive do?

`'use cache'` at the top of an async function or component tells Next.js to store its return value in the cache. The next call with the same arguments returns the stored value instead of running the function again. The cache key includes the arguments, so different inputs get different entries. It works on the server only.

## 54: How do you control how long a 'use cache' result lasts?

Call `cacheLife` inside the cached function. It accepts a named profile such as `'seconds'`, `'minutes'`, `'hours'`, `'days'`, `'weeks'` or `'max'`. You can also pass a custom profile defined in the config. The profile sets how long the value is fresh and how long it can be served stale.

```js
import { cacheLife } from "next/cache";

export async function getPricing() {
  "use cache";
  cacheLife("hours");
  const res = await fetch("https://api.example.com/pricing");
  return res.json();
}
```

## 55: What is cacheTag and how is it used?

`cacheTag` attaches one or more labels to a cached entry. Later, you can expire every entry that has a given label with `revalidateTag` or `updateTag`. Tags let you invalidate related data, such as every page that shows product 42, without knowing the paths.

```js
import { cacheLife, cacheTag } from "next/cache";

export async function getProduct(id) {
  "use cache";
  cacheTag(`product-${id}`);
  cacheLife("days");
  const res = await fetch(`https://api.example.com/products/${id}`);
  return res.json();
}
```

## 56: What does revalidateTag do in Next.js 16?

`revalidateTag` marks every cache entry with the given tag as stale. The next request gets the stale value right away, and Next.js fetches a fresh one in the background. In Next.js 16 you pass a second argument that sets the profile, such as `'max'`, which is the recommended stale-while-revalidate behavior.

```js
"use server";

import { revalidateTag } from "next/cache";

export async function refreshCatalog() {
  revalidateTag("catalog", "max");
}
```

## 57: What does updateTag do, and how is it different from revalidateTag?

`updateTag` expires the entries with a tag immediately, so the next read gets fresh data and waits for it. It can only be called from a Server Action. It suits read-your-own-writes cases, where the user who just saved a change must see it on the next screen. `revalidateTag` is better when a few stale responses are acceptable and speed matters more.

```js
"use server";

import { updateTag } from "next/cache";
import { db } from "@/lib/db";

export async function renameProject(id, name) {
  await db.project.update({ where: { id }, data: { name } });
  updateTag(`project-${id}`);
}
```

## 58: What does revalidatePath do?

`revalidatePath` clears the cached output for a route path, and, when you pass `'layout'` or `'page'`, a segment of it. It is useful when a change affects a known page, such as a blog index after a new post. Tag based invalidation is usually better for data that shows up on many pages.

```js
"use server";

import { revalidatePath } from "next/cache";

export async function publishPost(slug) {
  // save the post first, then clear the blog index
  revalidatePath("/blog");
}
```

## 59: What does refresh() from next/cache do?

`refresh()` is called from a Server Action to re-fetch the uncached data on the current page without losing client state. Client state such as form input and open dialogs stays in place. It is a good fit for a dynamic value shown on a page after an action, like a counter in the header.

## 60: How do you update data in a Server Action and keep the page fresh?

Write the change to the database inside the action, then call the right invalidation function for the data that changed. Use `updateTag` when the user needs the new value right away. Use `revalidateTag` with a profile when it is fine to show the old value for a moment. Pass the action to a form or call it from a client component.

```jsx
// app/projects/[id]/rename-form.jsx
"use client";

import { renameProject } from "./actions";

export default function RenameForm({ id }) {
  return (
    <form action={renameProject.bind(null, id)}>
      <input name="name" required />
      <button type="submit">Save</button>
    </form>
  );
}
```

## 61: What is the difference between time based and on demand revalidation?

Time based revalidation expires cached data after a fixed number of seconds, so updates appear on their own with some delay. On demand revalidation expires data only when code calls a function, such as after a webhook from a CMS or after a user save. Most real apps use both: a time limit as a safety net, and on demand calls for the changes they know about.

## 62: What are the main caching layers in the Next.js App Router?

Older Next.js versions described four layers: the request memo, the Data Cache, the Full Route Cache and the Router Cache. Request memoization removes duplicate `fetch` calls in one render. The Data Cache stores fetch results on the server. The Full Route Cache stores rendered HTML and payloads on the server. The Router Cache keeps visited pages in the browser. In Next.js 16 the server side model is built around `'use cache'`, but the browser Router Cache still exists.

## 63: What is request memoization in Next.js?

Request memoization means that identical `GET` `fetch` calls made during one server render return the same result. If two components both call `fetch` with the same URL and options, only one request goes out. The memo lasts for one request only, so it does not affect the next visitor.

## 64: What is the Router Cache in the Next.js App Router?

The Router Cache lives in the browser. It keeps the rendered server component payload for routes the user has visited, so going back and forth between pages is fast. Mutations and `revalidatePath` or `revalidateTag` calls clear the affected parts of it. The timing for how long entries stay can be tuned in the config.

## 65: Why should you be careful with route segment config like dynamic and revalidate in Next.js 16?

Older apps set `export const dynamic = 'force-dynamic'` or `export const revalidate = 60` on a route to control caching. With `cacheComponents` on, Next.js recommends using `'use cache'` with `cacheLife` instead. Mixing the two models can confuse the cache, so pick one approach for a project and check the build output to see which routes are static or dynamic.

## 66: What is partial prerendering (PPR)?

Partial prerendering renders a page as a static shell at build time, and leaves the dynamic parts as holes. The static shell is sent from the CDN right away, and the dynamic holes are streamed in on each request. You get the speed of a static page and the freshness of a dynamic one in the same response.

## 67: How does partial prerendering work in Next.js 16?

With `cacheComponents` on, Next.js prerenders the parts of the route that do not depend on request data. Components that need request data are wrapped in `Suspense`, and their fallbacks become part of the static shell. When a request comes in, the server renders only the holes and streams them into the shell.

```jsx
import { Suspense } from "react";
import { cookies } from "next/headers";
import Greeting from "./greeting";

export default function Page() {
  return (
    <main>
      <h1>Dashboard</h1>
      <Suspense fallback={<p>Loading your data...</p>}>
        <Greeting />
      </Suspense>
    </main>
  );
}
```

## 68: Why does partial prerendering need Suspense boundaries?

Suspense marks the exact boundary between the static part and the dynamic part. Without a boundary, one dynamic read in a layout or page can make the entire route dynamic. Put Suspense close to the component that reads request data, so the rest of the page stays static.

## 69: What is the static shell in partial prerendering?

The static shell is the HTML that Next.js prerenders at build time for a route. It includes the layout, the static content and the fallbacks for each Suspense boundary. The CDN can serve it instantly, and it is the first thing the user sees while the dynamic holes load.

## 70: How does streaming SSR use Suspense boundaries?

The server sends the shell first, with each Suspense boundary showing its fallback. When a slow component finishes, the server streams its HTML and a small script that swaps the fallback for the real content. The page does not need to wait for the slowest data source, and the user sees the important parts sooner.

## 71: What is selective hydration?

Selective hydration is React's ability to hydrate Suspense boundaries one at a time, in the order they are needed. If a user clicks a part that has not hydrated yet, React moves that boundary to the front of the queue. This lowers the time that the page looks ready but does not respond.

## 72: What is progressive hydration?

Progressive hydration means the framework hydrates parts of the page over time instead of all at once. A component can wait until it is visible, until the browser is idle, or until the user interacts with it. Astro's `client:visible` and `client:idle` directives are examples of this idea.

## 73: What is resumability and how does it differ from hydration?

Resumability, used by Qwik, avoids the hydration step. The server serializes the app state and event listeners into the HTML, so the browser can start running event handlers without rebuilding the component tree. Hydration reruns the component code on the client to attach listeners. Resumability aims to send less JavaScript at startup.

## 74: What is a request waterfall in server rendering?

A waterfall happens when one request must wait for another before it can start. In React Server Components this often happens when a parent component awaits data, then renders a child that fetches more data. Each step adds a full round trip, so the page is slower than it needs to be.

## 75: How do you avoid request waterfalls in Server Components?

Start independent requests together, using `Promise.all`, instead of awaiting them one after another. Move the fetch closer to the top of the tree when the data is needed, and use `Suspense` so one slow request does not block the rest of the page. Caching repeated calls with `'use cache'` also removes waterfalls on later renders.

```js
export default async function Page({ params }) {
  const { id } = await params;
  const [product, reviews] = await Promise.all([
    getProduct(id),
    getReviews(id),
  ]);
  return <ProductView product={product} reviews={reviews} />;
}
```

## 76: What is edge rendering?

Edge rendering runs your rendering code on servers in many locations, close to the user, instead of in one region. The runtime is usually a lightweight V8 isolate, such as Vercel's Edge runtime or Cloudflare Workers. It lowers network latency for the first byte, especially for users far from the origin server.

## 77: What are the limits of edge runtimes compared with Node.js?

Edge runtimes support only a subset of Node.js APIs. Many npm packages that use the file system, native modules or certain Node built-ins do not run there. There are also tighter limits on code size, CPU time and memory. Long database connections are harder to manage because each isolate starts fresh. Teams often keep the database in one region, which can cancel out the edge benefit.

## 78: When is edge rendering a good choice?

Edge rendering suits work that is small, fast and close to the request: redirects, rewrites, A/B tests, geolocation based content, auth checks and cache lookups. It is less suited to heavy SSR that calls a single database in one region, because the page still waits on that database.

## 79: How do you run a Next.js route on the edge runtime?

Set the `runtime` route segment config to `'edge'` in the route file. The default is `'nodejs'`. Only use this when the code and its packages can run on the edge runtime, because it does not get the full Node.js API.

```js
// app/geo/route.js
export const runtime = "edge";

export async function GET(request) {
  const country = request.headers.get("x-vercel-ip-country") ?? "unknown";
  return Response.json({ country });
}
```

## 80: Where does Next.js middleware run and what is it used for?

Middleware runs before a request reaches a route. It can rewrite, redirect, read cookies and set headers. In Next.js it has historically run on the edge runtime, and newer versions also allow the Node.js runtime. Keep it light, because it runs on every matched request, and do not use it as the only auth check for sensitive data.

## 81: What is the Vary header and why does it matter for SSR caching?

`Vary` tells caches which request headers change the response, such as `Accept-Language` or `Accept-Encoding`. A cache stores one copy per combination of those header values. If a page changes with a cookie but the response does not say `Vary: Cookie`, a CDN can serve one user's page to another.

## 82: Why can caching personalized pages leak data?

A shared cache, such as a CDN, can answer many users with the same copy. If a page shows a user's name or cart and is cached publicly, the next visitor can see it. Personal pages should use `Cache-Control: private` or `no-store`, or the cache key must include the user identity. The safer default is to keep personal content out of shared caches.

## 83: What does Cache-Control no-store mean?

`no-store` tells every cache, including the browser, not to save the response at all. It is the right choice for sensitive pages such as bank statements. `no-cache` is different: it allows storing the response but requires the cache to check with the server before reusing it.

## 84: What does the first request after an ISR page expires look like?

The first request after expiry still gets the stale page, which is fast. Next.js starts regenerating the page in the background. The next request after the new page is ready gets the fresh version. If the background build fails, the stale page usually keeps being served, which protects users from errors.

## 85: What is a cache stampede or thundering herd, and how do you reduce it?

A stampede happens when many requests hit an expired cache at the same moment, and each one tries to rebuild the value. This overloads the database or the origin. Caches reduce it by letting one request rebuild while others get the stale value, and by coalescing identical in-flight requests into one.

## 86: How do you set ISR style revalidation in Nuxt?

Nuxt uses route rules in `nuxt.config`. The `isr` rule gives a route a revalidation time in seconds, and it works where the hosting platform supports ISR. The `swr` rule caches a response and serves stale copies while it refreshes in the background, and it works on any Nitro server.

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  routeRules: {
    "/": { prerender: true },
    "/blog/**": { isr: 3600 },
    "/pricing": { swr: 600 },
    "/admin/**": { ssr: false },
  },
});
```

## 87: What is the difference between swr and isr in Nuxt route rules?

`swr` is handled by Nitro's own cache on the server, so it works on any Node.js host. `isr` asks the hosting platform to store and regenerate the page, which is only possible on platforms that support it. If your host does not support ISR, use `swr` or a prerendered route.

## 88: How do you prerender a page in Astro?

Astro is static by default in version 5, so every page is prerendered unless you tell it otherwise. To render one page on the server, export `prerender = false` from its frontmatter. This needs a server adapter so Astro knows how to run the server code.

```astro
---
// src/pages/dashboard.astro
export const prerender = false;

const user = Astro.locals.user;
---

<h1>Hello {user?.name ?? 'guest'}</h1>
```

## 89: How do you turn on server rendering for part of an Astro site?

Add an adapter, such as the Node.js, Netlify or Cloudflare adapter. Then pick `output: 'server'` if most pages are dynamic, or keep the default static output and set `prerender = false` on the pages that need a server. Both options are valid, and the choice depends on which pages change per request.

## 90: What are Astro server islands?

A server island is a component marked with `server:defer`. Astro sends the static page first, with a fallback in place of the component. The component is rendered on the server later and streamed into its slot. It lets personal data such as a user menu stay fresh while the rest of the page is cached.

```astro
---
import UserMenu from '../components/UserMenu.astro';
---

<header>
  <UserMenu server:defer>
    <p slot="fallback">Loading menu...</p>
  </UserMenu>
</header>
```

## 91: What does the ClientRouter component do in Astro?

`ClientRouter`, from `astro:transitions`, adds client side navigation to a multi page Astro site. When the user clicks a link, Astro fetches the next page's HTML and swaps the content, so the page feels like an SPA. It replaces the older `ViewTransitions` component in Astro 5.

```astro
---
import { ClientRouter } from 'astro:transitions';
---

<html>
  <head>
    <ClientRouter />
  </head>
  <body>
    <slot />
  </body>
</html>
```

## 92: How does React Router framework mode choose between SSR and SPA output?

React Router v7 framework mode renders on the server by default. Setting `ssr: false` in `react-router.config.ts` turns the app into a client only SPA. You can also use the `prerender` option to build static HTML for chosen paths. Loaders run on the server during SSR, and client loaders can run in the browser.

## 93: How do you stop a client only widget from running on the server?

Put the browser code in a `useEffect`, which runs only after hydration. Or wrap the component with a client check, such as Nuxt's `<ClientOnly>` component. In Next.js App Router, `next/dynamic` with `ssr: false` must be called from a client component, not a server component. Keep the widget's markup stable so hydration does not mismatch.

```jsx
"use client";

import { useEffect, useState } from "react";

export default function Clock() {
  const [now, setNow] = useState(null);

  useEffect(() => {
    setNow(new Date().toLocaleTimeString());
  }, []);

  return <time>{now ?? "..."}</time>;
}
```

## 94: How do you measure rendering performance in production?

Use the `web-vitals` library to collect Core Web Vitals from real users. It exports functions such as `onTTFB`, `onLCP` and `onINP`, which report values as they become known. Send the values to your analytics endpoint and compare them by route, since SSR, SSG and CSR pages behave differently.

```js
import { onINP, onLCP, onTTFB } from "web-vitals";

function send(metric) {
  navigator.sendBeacon("/api/vitals", JSON.stringify(metric));
}

onTTFB(send);
onLCP(send);
onINP(send);
```

## 95: What is INP and how does rendering strategy affect it?

Interaction to Next Paint (INP) measures how quickly the page responds to clicks, taps and key presses. Heavy hydration blocks the main thread, so a page that looks ready can still respond slowly. Smaller client bundles, islands and deferred hydration help INP because there is less JavaScript to run when the user first acts.

## 96: How do you cache a slow database query in a Next.js 16 app?

Wrap the query in a function that uses `'use cache'`, add `cacheTag` for the records it reads, and set `cacheLife` for how fresh it must be. Then call `updateTag` or `revalidateTag` from the action that changes those records.

```js
import { cacheLife, cacheTag } from "next/cache";
import { db } from "@/lib/db";

export async function getTopProducts(category) {
  "use cache";
  cacheTag(`category-${category}`);
  cacheLife("minutes");
  return db.product.findMany({
    where: { category },
    orderBy: { sales: "desc" },
    take: 10,
  });
}
```

## 97: How can you tell whether a Next.js response came from the cache?

Next.js adds an `x-nextjs-cache` response header on many responses, with values such as `HIT`, `MISS` and `STALE`. A CDN in front of the app may also add its own header, such as `age` or a cache status. Check the headers in the browser developer tools or with `curl -I` when you test caching, and do not assume a page is cached just because you set a header.

## 98: How would you refresh a list on a page after a client side action in Next.js?

Call a Server Action from the client component. Inside the action, write the change and then call `updateTag` or `revalidateTag` for the list's tag. The page then gets the new data on the next render, or right away when using `refresh()` from `next/cache` for uncached values.

## 99: What does Next.js do with an unmatched route in the App Router?

Next.js renders the nearest `not-found.js` file for that route segment, or the root one if none is nearer. Calling `notFound()` from a server component also triggers it. The response status code is set to 404 for these pages, which matters for search engines.

## 100: How do you decide which rendering strategy to use for a new page?

Start with the question of how often the data changes and who sees it. Static content that is shared by all users can be SSG or ISR. Shared content that changes often can use ISR with on demand revalidation. Personal content needs SSR or dynamic rendering with private caching. Only use CSR for private, interactive areas where SEO does not matter. Check the Core Web Vitals after you ship, and change the strategy if the numbers do not match the plan.

# Advanced Questions (101-150)

## 101: How does the React Server Components payload differ from HTML?

HTML is a document the browser parses directly. The RSC payload is a streamed, line based format that describes the rendered tree: client component references, props, text, and placeholders for Suspense boundaries. The browser's React runtime reads it to rebuild the tree and to fill in the client components. Server rendered HTML is produced from the same tree for the first paint, so the page shows content before the payload is parsed.

## 102: How does Next.js use the RSC payload during client navigation?

When a user clicks a link inside the App Router, Next.js fetches the RSC payload for the target route instead of a full HTML page. The client merges the new server tree with the current one, keeping the layouts and client state that do not change. This is why layouts persist across navigations and why only the changed parts re-render.

## 103: What is the role of the client component reference in the RSC payload?

Server components cannot ship their code to the client, so the payload contains references to client modules instead, identified by an ID that maps to a bundle chunk. The browser loads those chunks and renders the client components with the props the payload supplies. Props passed from server to client must be serializable, which is why functions cannot be passed as props.

## 104: Why can't a server component pass a function prop to a client component?

Functions cannot be serialized into the RSC payload. A callback that runs in the browser needs code that lives in the client bundle. Instead, pass a Server Action (a function marked with `'use server'`), which the payload represents as a reference, or create the handler in the client component.

## 105: How does React decide what to stream first in an SSR response?

React renders the component tree until it reaches the shell, the part that is not inside any incomplete Suspense boundary. That shell is sent first. Each Suspense boundary that suspends is sent as its fallback, and when its data is ready React sends the content and an inline script that swaps it in. `onShellReady` fires when the shell is ready, and `onAllReady` fires when everything is ready.

## 106: How would you use renderToPipeableStream to handle crawlers differently from users?

Start the response on `onShellReady` for normal browsers, so they see the page sooner. For crawlers that do not run JavaScript well, wait for `onAllReady` so the full HTML is in the first response. The choice is based on the User-Agent header, and it must not change the content users see.

```js
import { renderToPipeableStream } from "react-dom/server";

app.get("*", (req, res) => {
  const isBot = /googlebot|bingbot/i.test(req.headers["user-agent"] ?? "");
  const onReady = isBot ? "onAllReady" : "onShellReady";

  const { pipe } = renderToPipeableStream(<App url={req.url} />, {
    [onReady]() {
      res.setHeader("Content-Type", "text/html; charset=utf-8");
      pipe(res);
    },
    onShellError() {
      res.statusCode = 500;
      res.send("<h1>Server error</h1>");
    },
  });
});
```

## 107: What happens to the status code when a streamed response fails after the shell is sent?

The status code and headers are sent with the first bytes, so they cannot change later. If an error happens inside a Suspense boundary after the shell is out, React sends the fallback or a client render error instead, and the status stays 200. This is why errors in the shell must be caught early, and why `redirect()` or `notFound()` need to run before the stream starts.

## 108: How do redirects and notFound work in a streaming App Router page?

`redirect()` and `notFound()` throw special errors that Next.js handles by setting a status code and location header. They only work when the call happens before the shell is sent. If a redirect is needed after the shell has already been sent, the page has to fall back to a client side redirect. Check auth and access early, in a layout or in middleware, before the slow part starts.

## 109: How would you design an on demand ISR system for a product catalog with millions of pages?

Pre-render only the top pages with `generateStaticParams` and let others render on the first request with `dynamicParams` set to true. Cache each product page with `'use cache'`, and tag it with its product ID and its category. A product update from the CMS calls a webhook that runs `revalidateTag` for that product's tag and for the category listing, so the CDN and the data cache stay in step.

## 110: Why does a large generateStaticParams list slow down deployments?

Every entry in `generateStaticParams` is rendered during the build. A list of a million products can make the build take hours, and it may fail on memory or timeouts. Limit it to the pages that matter most, and rely on on demand rendering for the rest. Rendering on demand also keeps deployments short, since the build does not depend on catalog size.

## 111: What does dynamicParams control in Next.js?

`dynamicParams` controls what happens when a request asks for a dynamic segment that was not in `generateStaticParams`. When it is `true`, which is the default, Next.js renders the page on demand and caches it. When it is `false`, unknown paths return a 404. Setting it to `false` is useful when the set of valid paths is fixed.

## 112: How does an in-memory ISR cache behave on serverless platforms?

Each serverless instance has its own memory and may be started and stopped at any time. An in-memory cache entry from one instance is not visible to others, so the same page can be regenerated many times, and a revalidation call may only clear one instance. Production ISR needs a shared cache, such as the platform's storage or a Redis based cache handler, so every instance reads and writes the same entries.

## 113: How do you run Next.js ISR in a self-hosted setup?

A self-hosted `next start` process keeps the ISR cache on disk and in memory by default. When you run several instances behind a load balancer, they do not share that cache, so you need a shared storage layer. Next.js lets you plug in a custom cache handler for its page and data caches, and the docs for your version describe the exact config. Check that revalidation calls reach every instance.

## 114: How do you make sure a CDN purge reaches every cached copy?

A CDN can cache the response at many edge locations. Use cache tags or surrogate keys if the CDN supports them, so one call purges every object with that key. Otherwise, purge by URL for each affected path, and include query variants. Set short `s-maxage` values for pages that change often, so a missed purge expires on its own quickly.

## 115: What is origin shielding?

Origin shielding adds one extra CDN cache layer between the edge locations and the origin. Cache misses from many edge nodes go to the shield first, so the origin sees one request per object instead of one per region. It protects SSR servers and databases during traffic spikes and purges.

## 116: What is stale-if-error and when does it help?

`stale-if-error` lets a cache serve an expired response for a set time if the origin returns an error or cannot be reached. It keeps a page available during an outage. Use it for content where a slightly old page is better than an error, such as news and product listings, and not for account or payment pages.

## 117: How do you avoid cache key explosion when caching personalized content?

Keep the cache key small. Cache the shared part of the page, such as the layout and product data, and fetch the personal part separately, as a server island or a client fetch. Avoid putting every cookie or header in the `Vary` list, because each unique value creates a separate cache entry and lowers the hit rate.

## 118: How do query strings affect caching, and how do you normalize them?

Most caches treat every unique query string as a different URL. Tracking parameters such as `utm_source` can create thousands of cache entries for one page. Normalize the key at the CDN or in middleware by stripping unknown parameters, or by redirecting to the clean URL. Keep parameters that change content, like sort order and page number.

## 119: How do you handle version skew during a deployment of an SSR app?

During a rolling deploy, a browser may load a page from the old build and then call a server action or fetch a chunk that only exists in the new build. Next.js uses a deployment ID to detect this and reloads the page when needed. Keep old assets online for a period, use content hashed file names, and test that a long open tab still works after a deploy.

## 120: What is a hydration cost, and how do you measure it?

Hydration cost is the CPU time the browser spends running component code to attach event handlers. It grows with the size of the client bundle and the number of client components on the page. You can measure it with the browser's Performance panel by looking for long tasks during startup, and with INP and TBT on real devices.

## 121: How do you secure a revalidation webhook?

Require a shared secret in a header, compare it with a constant-time check, and reject requests without it. Do not accept a tag or path from an unauthenticated caller without checking it against a list, because anyone could clear your cache. Log every call, and rate limit the endpoint.

```js
// app/api/revalidate/route.js
import { revalidateTag } from "next/cache";
import { timingSafeEqual } from "node:crypto";

export async function POST(request) {
  const given = Buffer.from(request.headers.get("x-revalidate-secret") ?? "");
  const expected = Buffer.from(process.env.REVALIDATE_SECRET ?? "");

  if (given.length !== expected.length || !timingSafeEqual(given, expected)) {
    return new Response("Unauthorized", { status: 401 });
  }

  const { tag } = await request.json();
  revalidateTag(tag, "max");
  return Response.json({ revalidated: true, tag });
}
```

## 122: What is cache poisoning in an SSR app and how do you prevent it?

Cache poisoning happens when a request with an unusual header, such as `X-Forwarded-Host` or a crafted `Host` value, changes the HTML and the cache stores that response for everyone. Prevent it by not reflecting unkeyed headers into the page, by setting `Vary` for any header the page reads, and by checking the host against an allowlist.

## 123: How do Server Actions protect against forged requests?

Server Actions are sent as POST requests with an action ID. Next.js checks that the request came from the same origin and uses an encrypted action ID that changes between builds. Still, the action must check the user's session and permissions itself, because the ID only identifies the function, not the caller.

## 124: Why should you not trust the rendering component to check authorization?

Client components and even server components can be reached by URL, and a server action can be called directly by anyone who knows its ID. Authorization must happen where the data is read or written, such as in the data access layer or the action. Hiding a button or a route in the UI is only a convenience.

## 125: How do you design a data access layer that works with cached and dynamic rendering?

Put every database and API call behind a small set of functions. Those functions handle the session check, the query and the cache tags. Pages call these functions and never query the database directly. This keeps caching rules in one place and makes it easy to see what each tag invalidates.

## 126: How do you handle a page that mixes static and personal data?

Render the static part from the cache at the edge or from the static shell. Put the personal part behind Suspense, a server island or a client fetch, and mark it as uncached or private. The user sees the shared content immediately, and the personal content arrives when it is ready.

## 127: What is the trade-off between SSR and a CSR fallback for a dashboard?

SSR gives a faster first paint and data in the HTML, but each request costs server CPU and the page waits on the slowest query. CSR returns the shell quickly and fetches data in the browser, which spreads the load but can show many spinners. Many teams use SSR for the layout and the first data, and fetch secondary widgets on the client.

## 128: How do you decide between the edge and a regional server for SSR?

Measure where the database sits and how much data the page reads. If the page makes many database calls, moving the render to the edge may add latency, because each call crosses regions. If the page is mostly cache hits or simple logic, the edge saves time for users far from the origin.

## 129: How do you prevent a waterfall caused by fetching in multiple layouts?

Layouts and pages in the App Router can each fetch data. Parallel route segments and nested layouts can start requests in a chain. Fetch shared data once with `'use cache'` or `React.cache` for the same request, and start independent calls together. Check the request timeline in the server logs to find the slow chain.

## 130: What does React.cache do in a Server Component?

`cache` from React memoizes a function for the duration of one server request. If several components call the same function with the same arguments, the work runs once and the rest get the same result. It is useful for functions that are not `fetch` calls, such as a database query helper. It does not persist across requests.

```js
import { cache } from "react";
import { db } from "@/lib/db";

export const getUser = cache(async (id) => {
  return db.user.findUnique({ where: { id } });
});
```

## 131: How would you migrate a large Pages Router app to the App Router without downtime?

Run both routers in the same app, because Next.js supports them side by side. Move routes one group at a time, starting with low-risk static pages. Keep shared components framework neutral, and test cache behavior for each migrated route, since default fetch caching changed. Use a feature flag or a route split at the CDN to switch traffic when a group is ready.

## 132: What changed in fetch caching between Next.js 14 and Next.js 15?

In Next.js 14, `fetch` was cached by default, which made GET requests static unless you opted out. In Next.js 15 the default is no caching, so you must opt in with `cache: 'force-cache'` or `next: { revalidate }`. Code that relied on the old default can get slower or return fresh data where it used to be cached, so audit the routes after an upgrade.

## 133: How does Nuxt's Nitro server handle route rules at the edge?

Nitro compiles route rules into the server build, and the hosting preset decides how each rule runs. On Node.js presets, `swr` and `cache` rules use Nitro's cache storage. On edge or serverless presets, the platform may handle caching and ISR. Route rules like `headers` and `redirect` are applied before the render, so they cost little.

## 134: How do you test that a cached page is revalidated after a change?

Write an integration test that loads the page, changes the underlying data, calls the revalidation route or action, and loads the page again. Check the content and the cache headers each time. Run the test against a production build, because development mode disables much of the caching behavior.

## 135: How would you design a news site with fast pages and live scores?

Render article pages as static or ISR with on demand revalidation when an editor publishes. Put live scores in a client component that polls or subscribes to a stream, or in a server island that refreshes at a short interval. The article body stays cached at the CDN, and the live part updates without a full page load.

## 136: How would you add an A/B test that runs at the edge without breaking caching?

Assign the variant in middleware, using a cookie. Rewrite the request to a variant path, and set the cookie on the response. Mark the cache key with `Vary: Cookie`, or put the variant in the URL, so each variant has its own cache entry. Without this, the first user's variant can be served to everyone.

```js
import { NextResponse } from "next/server";

export function middleware(request) {
  const existing = request.cookies.get("bucket")?.value;
  const bucket = existing ?? (Math.random() < 0.5 ? "a" : "b");

  const url = request.nextUrl.clone();
  url.pathname = `/${bucket}${request.nextUrl.pathname}`;

  const response = NextResponse.rewrite(url);
  if (!existing) {
    response.cookies.set("bucket", bucket, {
      path: "/",
      maxAge: 60 * 60 * 24 * 30,
    });
  }
  response.headers.set("Vary", "Cookie");
  return response;
}
```

## 137: How do you budget TTFB across rendering stages?

Break the request into its stages: DNS, TLS, edge lookup, origin queue, data fetch, render, and network to the client. Set a target for each stage, such as 200 ms for data fetch and 50 ms for render. Use server timing headers to report the stages, and look at the slowest one first, because a fast render does not help if the database call takes 800 ms.

## 138: What is the Server-Timing header and how is it used for rendering work?

`Server-Timing` lets the server report named timings, such as `db;dur=42` or `render;dur=12`. The browser shows them in the network panel, so you can see which step made the page slow. It is a good way to debug SSR performance without adding extra logging to the client.

```js
app.get("/product/:id", async (req, res) => {
  const start = performance.now();
  const product = await db.product.findUnique({ where: { id: req.params.id } });
  const dbTime = performance.now() - start;

  res.setHeader("Server-Timing", `db;dur=${dbTime.toFixed(1)}`);
  res.send(renderProduct(product));
});
```

## 139: What is a partial prerender fallback, and why can it show stale content?

In partial prerendering, the static shell is built once and reused. If the shell includes data that changes, such as a banner or a price, it can be stale until the next build or revalidation. Keep changing data in the dynamic holes, and tag the shell's data so it can be revalidated without a full rebuild.

## 140: How does rendering affect accessibility?

If the content is only in the DOM after JavaScript runs, screen readers and some other tools can see an empty page while it loads. SSR and SSG give them the text right away. Focus management is also harder after streaming, because content can appear and shift. Announce major updates with ARIA live regions, and avoid moving focus unless the user asked for it.

## 141: What is the main risk of a client only SPA for security?

All client code and its config are public, since the browser has to download them. Secrets must never be in client code, so the app needs a server or a backend API for anything private. Route guards in the router only hide screens. The server must check every request.

## 142: How do you handle environment variables in SSR and static builds?

Variables without a public prefix are only available on the server. Frameworks like Next.js inline variables with the `NEXT_PUBLIC_` prefix into the client bundle at build time. A static build bakes these values into the HTML, so changing them needs a rebuild. Use server side reads for values that change often.

## 143: How do you handle time zones and dates in SSG output?

A static page built on a server in one time zone bakes in whatever date or time it computed. Values like "today" can be wrong for users elsewhere. Format dates on the client for display when the exact time matters, or use the user's locale with `Intl.DateTimeFormat`, and avoid putting the build time into content unless the page is rebuilt often.

## 144: How would you debug a hydration error that only happens in production?

Production builds strip detailed messages, so reproduce it with a production build locally. Look for code that reads browser state during render, such as `window`, `Date.now()` or random values, and for HTML the parser fixes, such as a `<p>` inside a `<p>`. Use React's error message with its code to find the cause, and check any extension that edits the DOM.

## 145: How does Astro's island architecture reduce JavaScript, and what is its cost?

Astro renders the whole page as HTML and hydrates only the island components, so the rest of the page sends no JavaScript. The cost is that each island is a separate framework root, so state is not shared by default. Shared state needs a store, such as nanostores, that islands can subscribe to, and cross island communication has to be planned.

## 146: How do you choose between an SPA, MPA and hybrid for a large admin tool?

An admin tool usually needs login, many forms and live data, and SEO matters little. An SPA gives smooth navigation after login, but the initial bundle can be large. A hybrid model with server rendered pages for the layout and data, and client components for forms, balances speed and simplicity. Measure the first load for the slowest user group before picking.

## 147: What observability data should you collect for a rendering pipeline?

Track TTFB, render time, cache hit rate for each route, the number of revalidations, origin errors, stream errors, and the size of the HTML and JavaScript. Tag each metric by route and by cache status. A cache hit rate that drops after a deploy often points to a changed cache key or a missing tag.

## 148: How do you load test an SSR or ISR app?

Test with realistic URL mixes, not just the home page. Include cache misses, purges and personal pages, and run against a staging environment that uses the same cache and CDN setup. Watch origin CPU, database connections and the cache hit rate. Stop when the p95 TTFB or error rate passes your limit, and record the result for the next release.

## 149: How do you decide whether a page should use stale-while-revalidate or wait for fresh data?

If a slightly old value is harmless, such as a product's review count, use stale-while-revalidate, which keeps the response fast and refreshes in the background. If the user must see their own change, or the value controls money or access, wait for fresh data with `updateTag` or no cache. Write the rule down per route, so the team does not guess later.

## 150: How would you explain the trade-offs of CSR, SSR, SSG, ISR and PPR to a team?

CSR is simple to host and suits private, interactive tools, but the first load is slower and SEO is weaker. SSR gives fresh, indexable pages at a cost of server work per request. SSG is the fastest and cheapest, but needs a rebuild for changes. ISR keeps the speed of static pages and refreshes them on a schedule or on demand. PPR combines a static shell with dynamic parts. Pick the simplest strategy that meets the freshness and speed needs of each route, and measure it with real users.
