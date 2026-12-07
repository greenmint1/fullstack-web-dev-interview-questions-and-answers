# Next.js Optimization Interview Questions and Answers

_Last updated: December 7, 2026_

150 questions about making Next.js apps faster, cheaper to run and easier to scale. The questions are split into three levels: 50 easy, 50 moderate and 50 advanced. They cover rendering modes, caching, Cache Components, images, fonts, bundles, Server Components, Turbopack, proxy (formerly middleware) and deployment.

The answers target Next.js 16 with the App Router, React 19.2 and Turbopack as the default bundler. Where an older API still shows up in real projects, it is marked as legacy.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What are the main areas to optimize in a Next.js app?](#1-what-are-the-main-areas-to-optimize-in-a-nextjs-app)
- [2: Why are Server Components good for performance?](#2-why-are-server-components-good-for-performance)
- [3: What is the difference between a Server Component and a Client Component in terms of JavaScript sent to the browser?](#3-what-is-the-difference-between-a-server-component-and-a-client-component-in-terms-of-javascript-sent-to-the-browser)
- [4: What does the use client directive do, and what does it cost?](#4-what-does-the-use-client-directive-do-and-what-does-it-cost)
- [5: Why should you keep use client as low in the component tree as possible?](#5-why-should-you-keep-use-client-as-low-in-the-component-tree-as-possible)
- [6: What is the children pattern for keeping server content out of the client bundle?](#6-what-is-the-children-pattern-for-keeping-server-content-out-of-the-client-bundle)
- [7: What does next/image do for performance?](#7-what-does-nextimage-do-for-performance)
- [8: Why does next/image need width and height, or fill?](#8-why-does-nextimage-need-width-and-height-or-fill)
- [9: What does the sizes prop do on next/image?](#9-what-does-the-sizes-prop-do-on-nextimage)
- [10: What does priority do on next/image, and when should you use it?](#10-what-does-priority-do-on-nextimage-and-when-should-you-use-it)
- [11: What is the difference between next/font/google and loading a font from a CDN link?](#11-what-is-the-difference-between-nextfontgoogle-and-loading-a-font-from-a-cdn-link)
- [12: How does next/font avoid layout shift?](#12-how-does-nextfont-avoid-layout-shift)
- [13: What does next/link prefetch do?](#13-what-does-nextlink-prefetch-do)
- [14: What does the strategy option on next/script do?](#14-what-does-the-strategy-option-on-nextscript-do)
- [15: Why use next/dynamic for big components?](#15-why-use-nextdynamic-for-big-components)
- [16: Does Next.js split code automatically?](#16-does-nextjs-split-code-automatically)
- [17: What is a static route, and why is it fast?](#17-what-is-a-static-route-and-why-is-it-fast)
- [18: What makes a route dynamic?](#18-what-makes-a-route-dynamic)
- [19: What does generateStaticParams do?](#19-what-does-generatestaticparams-do)
- [20: What is loading.js, and how does it help perceived speed?](#20-what-is-loadingjs-and-how-does-it-help-perceived-speed)
- [21: What is streaming with Suspense?](#21-what-is-streaming-with-suspense)
- [22: Why use the Metadata API instead of adding head tags by hand?](#22-why-use-the-metadata-api-instead-of-adding-head-tags-by-hand)
- [23: What does Turbopack change for development speed?](#23-what-does-turbopack-change-for-development-speed)
- [24: Is Turbopack the default bundler in Next.js 16?](#24-is-turbopack-the-default-bundler-in-nextjs-16)
- [25: How do you check the size of your JavaScript bundles?](#25-how-do-you-check-the-size-of-your-javascript-bundles)
- [26: What is the default caching behavior of fetch in Next.js 16?](#26-what-is-the-default-caching-behavior-of-fetch-in-nextjs-16)
- [27: What does cache force-cache do in fetch?](#27-what-does-cache-force-cache-do-in-fetch)
- [28: What does next revalidate do in fetch?](#28-what-does-next-revalidate-do-in-fetch)
- [29: Which Node.js version does Next.js 16 need?](#29-which-nodejs-version-does-nextjs-16-need)
- [30: What is output standalone?](#30-what-is-output-standalone)
- [31: Where does proxy run in Next.js 16?](#31-where-does-proxy-run-in-nextjs-16)
- [32: What is tree shaking, and does it help Next.js apps?](#32-what-is-tree-shaking-and-does-it-help-nextjs-apps)
- [33: What is a barrel file, and why can it slow things down?](#33-what-is-a-barrel-file-and-why-can-it-slow-things-down)
- [34: Why should you keep the number of NEXT_PUBLIC variables small?](#34-why-should-you-keep-the-number-of-next_public-variables-small)
- [35: Is fetching data with useEffect in a client component a good default for pages?](#35-is-fetching-data-with-useeffect-in-a-client-component-a-good-default-for-pages)
- [36: Are GET route handlers cached by default?](#36-are-get-route-handlers-cached-by-default)
- [37: Which image formats does next/image serve by default?](#37-which-image-formats-does-nextimage-serve-by-default)
- [38: What is the Cache-Control header, and why does it matter for speed?](#38-what-is-the-cache-control-header-and-why-does-it-matter-for-speed)
- [39: Why should you not measure speed with next dev?](#39-why-should-you-not-measure-speed-with-next-dev)
- [40: What is hydration?](#40-what-is-hydration)
- [41: What is LCP, and how does next/image relate to it?](#41-what-is-lcp-and-how-does-nextimage-relate-to-it)
- [42: What is CLS, and how does next/font help?](#42-what-is-cls-and-how-does-nextfont-help)
- [43: What is the React Compiler, and is it on by default?](#43-what-is-the-react-compiler-and-is-it-on-by-default)
- [44: Why does the Next.js 16 dev server start faster?](#44-why-does-the-nextjs-16-dev-server-start-faster)
- [45: What is the difference between a static and a dynamic image URL in next/image?](#45-what-is-the-difference-between-a-static-and-a-dynamic-image-url-in-nextimage)
- [46: What does the Link component's prefetch prop do?](#46-what-does-the-link-components-prefetch-prop-do)
- [47: Why is a plain img tag slower than next/image for photos?](#47-why-is-a-plain-img-tag-slower-than-nextimage-for-photos)
- [48: What does the image placeholder blur option do?](#48-what-does-the-image-placeholder-blur-option-do)
- [49: What is the difference between a Server Component and a Route Handler for loading data?](#49-what-is-the-difference-between-a-server-component-and-a-route-handler-for-loading-data)
- [50: What is a quick way to find slow pages in a Next.js app?](#50-what-is-a-quick-way-to-find-slow-pages-in-a-nextjs-app)

### Moderate Questions (51-100)

- [51: How does the Data Cache work in Next.js 16?](#51-how-does-the-data-cache-work-in-nextjs-16)
- [52: How do you avoid request waterfalls in Server Components?](#52-how-do-you-avoid-request-waterfalls-in-server-components)
- [53: How do you fix a waterfall caused by nested components?](#53-how-do-you-fix-a-waterfall-caused-by-nested-components)
- [54: What does React.cache do for performance?](#54-what-does-reactcache-do-for-performance)
- [55: Is unstable_cache still used in Next.js 16?](#55-is-unstable_cache-still-used-in-nextjs-16)
- [56: What does revalidatePath cost, and when should you use it?](#56-what-does-revalidatepath-cost-and-when-should-you-use-it)
- [57: What does revalidateTag with the max profile do?](#57-what-does-revalidatetag-with-the-max-profile-do)
- [58: When should you use updateTag instead of revalidateTag?](#58-when-should-you-use-updatetag-instead-of-revalidatetag)
- [59: What is ISR, and how do you use it in Next.js 16?](#59-what-is-isr-and-how-do-you-use-it-in-nextjs-16)
- [60: What is on-demand revalidation?](#60-what-is-on-demand-revalidation)
- [61: What does export const dynamic = force-static do?](#61-what-does-export-const-dynamic--force-static-do)
- [62: Why does calling cookies or headers make a route dynamic?](#62-why-does-calling-cookies-or-headers-make-a-route-dynamic)
- [63: What does connection() do?](#63-what-does-connection-do)
- [64: What does after() do?](#64-what-does-after-do)
- [65: Where should you put Suspense boundaries for speed?](#65-where-should-you-put-suspense-boundaries-for-speed)
- [66: How does loading.js work with nested routes?](#66-how-does-loadingjs-work-with-nested-routes)
- [67: What is Partial Prerendering in Next.js 16?](#67-what-is-partial-prerendering-in-nextjs-16)
- [68: What does cacheComponents: true change?](#68-what-does-cachecomponents-true-change)
- [69: What does the use cache directive do?](#69-what-does-the-use-cache-directive-do)
- [70: What do cacheLife profiles mean?](#70-what-do-cachelife-profiles-mean)
- [71: What is cacheTag used for?](#71-what-is-cachetag-used-for)
- [72: How long does the client-side Router Cache keep pages?](#72-how-long-does-the-client-side-router-cache-keep-pages)
- [73: How do you use a custom loader for next/image?](#73-how-do-you-use-a-custom-loader-for-nextimage)
- [74: Why did the default minimumCacheTTL for images change in Next.js 16?](#74-why-did-the-default-minimumcachettl-for-images-change-in-nextjs-16)
- [75: Why are image qualities limited to 75 by default in Next.js 16?](#75-why-are-image-qualities-limited-to-75-by-default-in-nextjs-16)
- [76: What is images.localPatterns for?](#76-what-is-imageslocalpatterns-for)
- [77: Why use remotePatterns instead of the old domains setting?](#77-why-use-remotepatterns-instead-of-the-old-domains-setting)
- [78: What does serverExternalPackages do?](#78-what-does-serverexternalpackages-do)
- [79: What does optimizePackageImports do?](#79-what-does-optimizepackageimports-do)
- [80: How does reactCompiler: true affect build time?](#80-how-does-reactcompiler-true-affect-build-time)
- [81: When is next/dynamic with ssr false useful, and what does it cost?](#81-when-is-nextdynamic-with-ssr-false-useful-and-what-does-it-cost)
- [82: How do you load a heavy library only when the user clicks something?](#82-how-do-you-load-a-heavy-library-only-when-the-user-clicks-something)
- [83: How do Server Actions affect performance?](#83-how-do-server-actions-affect-performance)
- [84: Why can large props passed to a Client Component slow the page?](#84-why-can-large-props-passed-to-a-client-component-slow-the-page)
- [85: Why should the matcher be set in proxy?](#85-why-should-the-matcher-be-set-in-proxy)
- [86: Why should proxy avoid heavy database calls?](#86-why-should-proxy-avoid-heavy-database-calls)
- [87: What does the default.js file do for parallel routes in Next.js 16?](#87-what-does-the-defaultjs-file-do-for-parallel-routes-in-nextjs-16)
- [88: How do you set cache headers for pages or API routes?](#88-how-do-you-set-cache-headers-for-pages-or-api-routes)
- [89: What are the three rendering modes in Next.js, and how do they differ for speed?](#89-what-are-the-three-rendering-modes-in-nextjs-and-how-do-they-differ-for-speed)
- [90: How do you check which routes are static or dynamic?](#90-how-do-you-check-which-routes-are-static-or-dynamic)
- [91: What is the effect of force-dynamic on a page?](#91-what-is-the-effect-of-force-dynamic-on-a-page)
- [92: How do you measure Core Web Vitals in a real Next.js app?](#92-how-do-you-measure-core-web-vitals-in-a-real-nextjs-app)
- [93: How do you avoid layout shift for images with unknown size?](#93-how-do-you-avoid-layout-shift-for-images-with-unknown-size)
- [94: How do variable fonts reduce font cost?](#94-how-do-variable-fonts-reduce-font-cost)
- [95: How do you limit font subsets to save bytes?](#95-how-do-you-limit-font-subsets-to-save-bytes)
- [96: What does preload: false do for a font?](#96-what-does-preload-false-do-for-a-font)
- [97: How do you keep a Next.js site fast behind a CDN?](#97-how-do-you-keep-a-nextjs-site-fast-behind-a-cdn)
- [98: What is the cost of generateStaticParams with dynamicParams set to false?](#98-what-is-the-cost-of-generatestaticparams-with-dynamicparams-set-to-false)
- [99: What is a good way to handle a slow API inside a page?](#99-what-is-a-good-way-to-handle-a-slow-api-inside-a-page)
- [100: How do you decide between client fetching and server fetching for speed?](#100-how-do-you-decide-between-client-fetching-and-server-fetching-for-speed)

### Advanced Questions (101-150)

- [101: How does the Cache Components model split a page into a static shell and dynamic holes?](#101-how-does-the-cache-components-model-split-a-page-into-a-static-shell-and-dynamic-holes)
- [102: What code ends up in the static shell with cacheComponents?](#102-what-code-ends-up-in-the-static-shell-with-cachecomponents)
- [103: Why does cacheComponents give a build error for data outside Suspense?](#103-why-does-cachecomponents-give-a-build-error-for-data-outside-suspense)
- [104: How do you migrate from unstable_cache to use cache?](#104-how-do-you-migrate-from-unstable_cache-to-use-cache)
- [105: How does the cache key work for a use cache function?](#105-how-does-the-cache-key-work-for-a-use-cache-function)
- [106: How do you cache per-user data safely?](#106-how-do-you-cache-per-user-data-safely)
- [107: What is the difference between caching data and caching a component's output?](#107-what-is-the-difference-between-caching-data-and-caching-a-components-output)
- [108: How much JavaScript does the RSC payload add to a page?](#108-how-much-javascript-does-the-rsc-payload-add-to-a-page)
- [109: What is the difference between TTFB and time to last byte for a streamed page?](#109-what-is-the-difference-between-ttfb-and-time-to-last-byte-for-a-streamed-page)
- [110: Does streaming hurt SEO or crawlers?](#110-does-streaming-hurt-seo-or-crawlers)
- [111: What are the speed trade-offs of the Node.js runtime and the Edge runtime?](#111-what-are-the-speed-trade-offs-of-the-nodejs-runtime-and-the-edge-runtime)
- [112: What does the Turbopack filesystem cache store, and how do you reset it?](#112-what-does-the-turbopack-filesystem-cache-store-and-how-do-you-reset-it)
- [113: When should you use next build --webpack in Next.js 16?](#113-when-should-you-use-next-build---webpack-in-nextjs-16)
- [114: Why do large Next.js builds run out of memory, and how do you fix it?](#114-why-do-large-nextjs-builds-run-out-of-memory-and-how-do-you-fix-it)
- [115: How do you check and reduce the browser support target?](#115-how-do-you-check-and-reduce-the-browser-support-target)
- [116: Why does tree shaking sometimes fail in a Next.js app?](#116-why-does-tree-shaking-sometimes-fail-in-a-nextjs-app)
- [117: How do you handle very large lists without slowing the page?](#117-how-do-you-handle-very-large-lists-without-slowing-the-page)
- [118: What are the trade-offs of the built-in image optimizer at scale?](#118-what-are-the-trade-offs-of-the-built-in-image-optimizer-at-scale)
- [119: Why does sharp matter for image optimization?](#119-why-does-sharp-matter-for-image-optimization)
- [120: How do you prevent a stampede when many ISR pages expire at once?](#120-how-do-you-prevent-a-stampede-when-many-isr-pages-expire-at-once)
- [121: How do you revalidate thousands of pages efficiently?](#121-how-do-you-revalidate-thousands-of-pages-efficiently)
- [122: How should you handle database connections in Server Components?](#122-how-should-you-handle-database-connections-in-server-components)
- [123: How do you avoid N+1 queries in Server Components?](#123-how-do-you-avoid-n1-queries-in-server-components)
- [124: How do you build a per-request batch loader with React.cache?](#124-how-do-you-build-a-per-request-batch-loader-with-reactcache)
- [125: Does generateMetadata delay the page?](#125-does-generatemetadata-delay-the-page)
- [126: Why are large file uploads a bad fit for Server Actions?](#126-why-are-large-file-uploads-a-bad-fit-for-server-actions)
- [127: How do you limit the body size in a Route Handler or Server Action?](#127-how-do-you-limit-the-body-size-in-a-route-handler-or-server-action)
- [128: How do you keep the CDN cache hit rate high for dynamic pages?](#128-how-do-you-keep-the-cdn-cache-hit-rate-high-for-dynamic-pages)
- [129: What does the staleTimes config do?](#129-what-does-the-staletimes-config-do)
- [130: How do you share a cache across many server instances?](#130-how-do-you-share-a-cache-across-many-server-instances)
- [131: How do you measure server render time in production?](#131-how-do-you-measure-server-render-time-in-production)
- [132: What is the effect of useSearchParams on static rendering?](#132-what-is-the-effect-of-usesearchparams-on-static-rendering)
- [133: How does the bundle split work per route, and why does it matter?](#133-how-does-the-bundle-split-work-per-route-and-why-does-it-matter)
- [134: How do you reduce the cost of CSS-in-JS in a Next.js app?](#134-how-do-you-reduce-the-cost-of-css-in-js-in-a-nextjs-app)
- [135: How does compression work in Next.js responses?](#135-how-does-compression-work-in-nextjs-responses)
- [136: How do you keep static assets cacheable for a long time?](#136-how-do-you-keep-static-assets-cacheable-for-a-long-time)
- [137: What is the cost of rewrites in next.config?](#137-what-is-the-cost-of-rewrites-in-nextconfig)
- [138: How do you diagnose a slow TTFB on a dynamic page?](#138-how-do-you-diagnose-a-slow-ttfb-on-a-dynamic-page)
- [139: How do you diagnose a sudden JavaScript bundle growth after adding a library?](#139-how-do-you-diagnose-a-sudden-javascript-bundle-growth-after-adding-a-library)
- [140: How do you diagnose a slow LCP image?](#140-how-do-you-diagnose-a-slow-lcp-image)
- [141: How do you find a memory leak or growing memory in a Next.js server?](#141-how-do-you-find-a-memory-leak-or-growing-memory-in-a-nextjs-server)
- [142: What does the next/font preconnect or font loading setup change for speed?](#142-what-does-the-nextfont-preconnect-or-font-loading-setup-change-for-speed)
- [143: How do you test that a Next.js change improved speed?](#143-how-do-you-test-that-a-nextjs-change-improved-speed)
- [144: What is a good way to set a performance budget for a Next.js app?](#144-what-is-a-good-way-to-set-a-performance-budget-for-a-nextjs-app)
- [145: How does Turbopack change the way you debug slow builds?](#145-how-does-turbopack-change-the-way-you-debug-slow-builds)
- [146: Why are deployment choices part of Next.js performance?](#146-why-are-deployment-choices-part-of-nextjs-performance)
- [147: Scenario: your product page is fast in dev but slow in production. What do you check?](#147-scenario-your-product-page-is-fast-in-dev-but-slow-in-production-what-do-you-check)
- [148: Scenario: a marketing page has a big JavaScript bundle after a redesign. What steps do you take?](#148-scenario-a-marketing-page-has-a-big-javascript-bundle-after-a-redesign-what-steps-do-you-take)
- [149: Scenario: product images make the LCP slow on mobile. What do you change?](#149-scenario-product-images-make-the-lcp-slow-on-mobile-what-do-you-change)
- [150: Scenario: a Next.js server uses more memory each day until it restarts. How do you investigate?](#150-scenario-a-nextjs-server-uses-more-memory-each-day-until-it-restarts-how-do-you-investigate)

---

# Easy Questions (1-50)

## 1: What are the main areas to optimize in a Next.js app?

Most of the speed work falls into five areas: how much JavaScript the browser downloads and runs, how each route is rendered (static, dynamic or streamed), how data is fetched and cached, how images and fonts are loaded, and how fast the server answers. Fix the biggest cost first. Measure before you change anything.

## 2: Why are Server Components good for performance?

Server Components run only on the server. Their code is not sent to the browser, and the data they read does not need an extra client request. This means less JavaScript to download and parse, and fewer round trips before the page is useful.

## 3: What is the difference between a Server Component and a Client Component in terms of JavaScript sent to the browser?

A Server Component adds no JavaScript to the client bundle, even if it imports big libraries. A Client Component is marked with the `use client` directive at the top of its file, and its code and its dependencies are sent to the browser and run there. The rule is simple: the more code that stays on the server, the smaller the bundle.

## 4: What does the use client directive do, and what does it cost?

The directive marks a file as the boundary between server and client code. The component and everything it imports become part of the client bundle. It also means the component is hydrated in the browser, so it costs download time, parse time and CPU time on the device.

```js
"use client";

import { useState } from "react";

export default function LikeButton() {
  const [liked, setLiked] = useState(false);
  return (
    <button onClick={() => setLiked(!liked)}>{liked ? "Liked" : "Like"}</button>
  );
}
```

## 5: Why should you keep use client as low in the component tree as possible?

Everything below a Client Component boundary is pulled into the client bundle, even parts that could render on the server. If a large layout is marked as a client component, the whole layout and its imports ship to the browser. A small client leaf, such as a button or a search box, keeps the rest of the tree on the server.

## 6: What is the children pattern for keeping server content out of the client bundle?

A Client Component can accept server-rendered content through the `children` prop (or another prop holding JSX). The server renders the children first, and the client component only places the result in the page. This keeps heavy server-only code out of the client bundle.

```js
// app/page.js (Server Component)
import Sidebar from "./sidebar";
import ServerNav from "./server-nav";

export default function Page() {
  return (
    <Sidebar>
      <ServerNav />
    </Sidebar>
  );
}
```

## 7: What does next/image do for performance?

It serves images in the right size and format, lazy loads them by default, and reserves space on the page so the layout does not jump. It also caches the optimized results. The component is `next/image` imported from `next/image`, and it uses the built-in image optimizer at `/_next/image`.

## 8: Why does next/image need width and height, or fill?

The component needs to know the image size before the file loads. With `width` and `height`, the browser can reserve the right box and avoid layout shift. With `fill`, the image takes the size of its parent, which must be sized by its own CSS.

```js
import Image from "next/image";
import photo from "./photo.jpg";

export default function Hero() {
  return <Image src={photo} alt="Team photo" placeholder="blur" />;
}
```

When you import a local file like this, Next.js knows the width and height at build time.

## 9: What does the sizes prop do on next/image?

The `sizes` prop tells the browser how wide the image will be at different viewport widths. The browser uses this to pick the best candidate from the `srcset` list before it downloads anything. Without `sizes` on a full-width or responsive image, the browser may download a much larger file than it needs.

```js
<Image
  src="/cover.jpg"
  width={1200}
  height={630}
  alt="Cover"
  sizes="(max-width: 768px) 100vw, 50vw"
/>
```

## 10: What does priority do on next/image, and when should you use it?

The `priority` prop turns off lazy loading for that image and tells Next.js to preload it. Use it only for the image that is the Largest Contentful Paint element, usually the hero image above the fold. Using it on many images makes the page load more data at once and can slow it down.

## 11: What is the difference between next/font/google and loading a font from a CDN link?

With `next/font/google`, Next.js downloads the font at build time and serves it from your own domain. The browser does not need to open a connection to a third-party font host, and no request goes to that host from the user's device. A CDN `<link>` tag adds a DNS lookup, a connection and a render-blocking request.

## 12: How does next/font avoid layout shift?

`next/font` generates a fallback font with size adjustments (`adjustFontFallback` is on by default). The fallback is sized to match the final font's metrics, so when the real font loads, the text does not jump. This helps the Cumulative Layout Shift score.

```js
import { Inter } from "next/font/google";

const inter = Inter({
  subsets: ["latin"],
  display: "swap",
});

export default function RootLayout({ children }) {
  return (
    <html lang="en" className={inter.className}>
      <body>{children}</body>
    </html>
  );
}
```

## 13: What does next/link prefetch do?

For links in the viewport, `next/link` loads the code and data of the target route in the background. When the user clicks, the navigation is faster because the work is already done. Prefetching happens in production, not in `next dev`, and it can be turned off per link with `prefetch={false}`.

## 14: What does the strategy option on next/script do?

The `strategy` prop controls when a third-party script loads. `beforeInteractive` loads before hydration, `afterInteractive` (the default) loads after hydration starts, and `lazyOnload` loads during idle time. Pick the latest strategy that still works, so the script does not compete with the code the page needs first.

```js
import Script from "next/script";

export default function Layout({ children }) {
  return (
    <>
      {children}
      <Script src="https://example.com/chat-widget.js" strategy="lazyOnload" />
    </>
  );
}
```

## 15: Why use next/dynamic for big components?

`next/dynamic` (or a plain `import()` call) moves a component into its own chunk. The chunk is downloaded only when the component is needed. This is useful for charts, editors, maps and modals that most visitors never open.

## 16: Does Next.js split code automatically?

Yes. Each route gets its own JavaScript chunks, so a visitor to one page does not download the code of other pages. Shared code is moved into shared chunks that the browser can cache. You still need to split large components yourself with dynamic imports.

## 17: What is a static route, and why is it fast?

A static route is rendered once, at build time (or on the first request in some setups), and the HTML is saved. Each visitor then gets a file from the cache or CDN, with no work done on the server. It is the cheapest and fastest mode.

## 18: What makes a route dynamic?

A route becomes dynamic when it reads request-time information. Examples are `cookies()`, `headers()`, `searchParams`, `connection()` or uncached `fetch` data in a Server Component. Dynamic routes are rendered on each request, which costs more server time and makes the CDN cache less useful.

## 19: What does generateStaticParams do?

It returns the list of dynamic route params to build ahead of time. For a route like `app/blog/[slug]/page.js`, it returns the slugs to render during the build. This turns dynamic routes into static HTML files for the most common pages.

```js
export async function generateStaticParams() {
  const posts = await getTopPosts(100);
  return posts.map((post) => ({ slug: post.slug }));
}
```

## 20: What is loading.js, and how does it help perceived speed?

`loading.js` is a special file that Next.js wraps around a route segment in a Suspense boundary. The shell and the loading UI show right away, and the page content streams in when it is ready. Users see something quickly even when the data is slow.

## 21: What is streaming with Suspense?

Streaming sends parts of the HTML as soon as they are ready instead of waiting for the whole page. Wrap a slow component in `<Suspense fallback={...}>` and the rest of the page is sent first. The browser can paint the page early and fill in the slow part later.

## 22: Why use the Metadata API instead of adding head tags by hand?

The Metadata API (`metadata` export or `generateMetadata`) writes the correct `<title>`, description and social tags on the server. Hand-written client-side head changes are slower to appear and can be missed by crawlers. The API also dedupes tags for you.

## 23: What does Turbopack change for development speed?

Turbopack is the Rust-based bundler that Next.js uses. It updates only the changed modules during development and starts faster than the older webpack setup. It also uses a filesystem cache, so restarts are faster too.

## 24: Is Turbopack the default bundler in Next.js 16?

Yes. In Next.js 16, Turbopack is the default for both `next dev` and `next build`. You no longer need the `--turbopack` flag. To keep webpack for a build, you can run `next build --webpack`.

## 25: How do you check the size of your JavaScript bundles?

Run `next build` and read the route table. For a deeper look, use a bundle analyzer. The `@next/bundle-analyzer` package works with webpack builds, so you can run it with `next build --webpack` to see a chart of each chunk. Look for big libraries that only one page needs.

## 26: What is the default caching behavior of fetch in Next.js 16?

`fetch` is not cached by default in Next.js 15 and later. Each `fetch` call in a Server Component runs again on every request unless you ask for caching. You opt in with `cache: 'force-cache'` or a `next.revalidate` value, or you use `'use cache'` when Cache Components are enabled.

## 27: What does cache force-cache do in fetch?

It tells Next.js to store the response in the Data Cache and reuse it for later requests. The data is not fetched again until the cache is invalidated. It is useful for data that changes rarely, like a list of countries or a product category tree.

```js
const res = await fetch("https://api.example.com/countries", {
  cache: "force-cache",
});
const countries = await res.json();
```

## 28: What does next revalidate do in fetch?

It caches the response for the given number of seconds and then refreshes it in the background on the next request. Visitors get the cached value while the fresh one is loaded. This is the time-based way to keep data fresh without running a request on every page view.

```js
const res = await fetch("https://api.example.com/prices", {
  next: { revalidate: 60 },
});
```

## 29: Which Node.js version does Next.js 16 need?

Next.js 16 needs Node.js 20.9 or newer. Node.js 18 is no longer supported. Newer Node versions also run the build and server faster, so keep the runtime version up to date in your hosting setup.

## 30: What is output standalone?

Setting `output: 'standalone'` in `next.config.js` makes Next.js copy only the files the server needs into a small folder. The folder can be copied into a Docker image with far fewer files. This reduces image size and the time it takes to start a container.

```js
// next.config.mjs
/** @type {import('next').NextConfig} */
const nextConfig = {
  output: "standalone",
};

export default nextConfig;
```

## 31: Where does proxy run in Next.js 16?

In Next.js 16, the file formerly called `middleware` is called `proxy`. It runs on the Node.js runtime before a request reaches a route. Because it runs on every matching request, any slow work in it slows down every page.

## 32: What is tree shaking, and does it help Next.js apps?

Tree shaking removes code that is imported but never used, as long as the bundler can see that it is unused. It works best with ES modules (`import` and `export`). Libraries that mark their packages with `"sideEffects": false` let the bundler drop more code.

## 33: What is a barrel file, and why can it slow things down?

A barrel file is an `index.js` that re-exports many modules from one folder. Importing one name from it can make the bundler load all the re-exported modules, which slows the build and can add unused code to the bundle. Import from the specific file when you can.

## 34: Why should you keep the number of NEXT_PUBLIC variables small?

Variables that start with `NEXT_PUBLIC_` are copied into the client bundle at build time. Every one of them is visible to the browser, and large values make the bundle bigger. Keep secrets and server-only values without the prefix so they stay on the server.

## 35: Is fetching data with useEffect in a client component a good default for pages?

Usually no. Fetching in a client component starts after the JavaScript has loaded and hydrated, so the data request begins late. Fetching in a Server Component starts on the server, often in parallel with rendering, and sends HTML that is already filled in.

## 36: Are GET route handlers cached by default?

In Next.js 15 and later, `GET` route handlers are not cached by default. Each request runs the handler again. If the data behind the handler rarely changes, you can opt in to caching with the route segment config or with `'use cache'`, depending on your setup.

## 37: Which image formats does next/image serve by default?

By default, `next/image` converts images to WebP. AVIF is smaller but costs more CPU to encode. You can turn it on with the `images.formats` option in `next.config.js`, and check the server cost before you enable it for all images.

```js
// next.config.mjs
const nextConfig = {
  images: {
    formats: ["image/avif", "image/webp"],
  },
};

export default nextConfig;
```

## 38: What is the Cache-Control header, and why does it matter for speed?

`Cache-Control` tells browsers and CDNs how long a response can be stored and reused. A good value on static files lets repeat visits load from the browser cache. Next.js sets long cache headers on hashed files in `/_next/static` already, so you usually need to set headers only for your own pages and API routes.

## 39: Why should you not measure speed with next dev?

Development mode adds extra checks, hot reload code and unminified bundles. The pages are slower than in production, so the numbers mislead. Build with `next build` and run `next start` (or your production host) before you measure.

## 40: What is hydration?

Hydration is the step where React attaches event handlers and state to HTML that the server already sent. Hydration has a cost: the browser must download and run the client code. Less client code means less work for hydration, and the page becomes interactive sooner.

## 41: What is LCP, and how does next/image relate to it?

Largest Contentful Paint is the time until the biggest visible element is painted, often a hero image. Next.js helps by sizing images correctly, serving modern formats and letting you use `priority` on the LCP image so it loads early. Slow LCP is often a sign that the hero image is lazy loaded by mistake.

## 42: What is CLS, and how does next/font help?

Cumulative Layout Shift measures how much visible content moves while the page loads. Late font swaps are a common cause. `next/font` reserves matching fallback metrics, and `next/image` reserves space for images, so the layout moves less.

## 43: What is the React Compiler, and is it on by default?

The React Compiler adds automatic memoization to components at build time, so fewer re-renders happen without manual `useMemo` and `useCallback`. In Next.js 16 it is supported, but it is off by default. You turn it on with `reactCompiler: true` in `next.config.js` and install `babel-plugin-react-compiler`.

## 44: Why does the Next.js 16 dev server start faster?

In Next.js 16, the config file is no longer loaded twice when `next dev` starts, and the dev server has its own output folder (`.next/dev`). This removes repeated startup work. Turbopack's filesystem cache also makes restarts quicker.

## 45: What is the difference between a static and a dynamic image URL in next/image?

A local image imported from a file has a fixed URL and can be cached for a long time. A remote image or a query-string URL needs an entry in `images.remotePatterns` or `images.localPatterns`, and each unique size or quality creates a separate optimized file. Limiting the sizes and qualities you allow keeps the image cache small.

## 46: What does the Link component's prefetch prop do?

It controls whether `next/link` fetches the target route in advance. The default prefetches the route when the link is in view. Set `prefetch={false}` for links to large pages that most users never open, to save bandwidth and server work.

```js
import Link from "next/link";

export default function Nav() {
  return (
    <Link href="/reports/annual" prefetch={false}>
      Annual report
    </Link>
  );
}
```

## 47: Why is a plain img tag slower than next/image for photos?

A plain `<img>` sends the same file to every device and loads eagerly unless you add `loading="lazy"`. It has no automatic resizing, no modern formats and no reserved space. For large photos, `next/image` usually cuts the bytes sent by a large amount.

## 48: What does the image placeholder blur option do?

`placeholder="blur"` shows a small, blurred version of the image while the full image loads. For local static imports, Next.js creates the blur data at build time. It improves how the page feels while loading, and it costs only a few bytes.

## 49: What is the difference between a Server Component and a Route Handler for loading data?

A Server Component reads data directly during rendering and sends HTML. A Route Handler is an HTTP endpoint that returns JSON or another format. Use Server Components for page data, and use Route Handlers for external clients or for client-side calls that need an endpoint.

## 50: What is a quick way to find slow pages in a Next.js app?

Start with the route table from `next build` and the real user data from your analytics or Real User Monitoring tool. Then check the slowest routes with Lighthouse or the browser's performance panel on the production build. Fix the routes with the most visitors and the worst numbers first.

# Moderate Questions (51-100)

## 51: How does the Data Cache work in Next.js 16?

The Data Cache stores the results of `fetch` calls (and of functions wrapped in `'use cache'` when Cache Components are on). A cached entry is reused across requests and across users, until it expires or is invalidated. The cache lives on the server, so it saves calls to your API or database, not browser work.

## 52: How do you avoid request waterfalls in Server Components?

A waterfall happens when one request waits for another that could have run at the same time. Start independent calls together with `Promise.all`, and move data fetches up to the component that needs them, not one level at a time. Each await in a row adds its full latency to the page.

```js
// Slow: each call waits for the previous one
const user = await getUser(id);
const posts = await getPosts(id);

// Faster: both run at once
const [user, posts] = await Promise.all([getUser(id), getPosts(id)]);
```

## 53: How do you fix a waterfall caused by nested components?

When a parent fetches data and a child fetches more data using the parent result, the requests run in a chain. Start the independent requests early, and pass promises down instead of awaiting them in the parent. The child can then `use` the promise, and Suspense shows a fallback while it waits.

## 54: What does React.cache do for performance?

`cache` from `react` memoizes a function for the length of one server request. If three components call `getUser(id)` during the same render, the function runs once and the other two calls reuse the result. It helps with duplicate database calls, but it does not share data between requests.

```js
import { cache } from "react";
import { db } from "./db";

export const getUser = cache(async (id) => {
  return db.user.findUnique({ where: { id } });
});
```

## 55: Is unstable_cache still used in Next.js 16?

It still exists as a legacy API, and many older projects use it. The newer way is the `'use cache'` directive with `cacheLife` and `cacheTag`. For new code, use `'use cache'` when Cache Components are on, and read `unstable_cache` only when you maintain older code.

## 56: What does revalidatePath cost, and when should you use it?

`revalidatePath` marks a route as stale so the next request gets fresh output. It works well for a few pages, like the page that shows one edited item. For many pages with the same data, tags are cheaper because one call updates them all.

## 57: What does revalidateTag with the max profile do?

In Next.js 16, `revalidateTag` needs a second argument, a `cacheLife` profile. Passing `'max'` marks the tagged data as stale. Visitors get the stale value while the fresh one is fetched in the background (stale-while-revalidate). The one-argument form is deprecated.

```js
"use server";

import { revalidateTag } from "next/cache";

export async function savePost(id, data) {
  await db.post.update({ where: { id }, data });
  revalidateTag(`post-${id}`, "max");
}
```

## 58: When should you use updateTag instead of revalidateTag?

Use `updateTag` in a Server Action when the same user must see their change right away. It expires the cached data and refreshes it within the same request, which gives read-your-writes behavior. Use `revalidateTag` for content where a short delay is fine, like blog posts or catalog pages.

## 59: What is ISR, and how do you use it in Next.js 16?

Incremental Static Regeneration serves a static page and rebuilds it after a set time. Without Cache Components, you set `export const revalidate = 60` in a page or layout. With Cache Components, use `cacheLife` inside a `'use cache'` function, because the segment-level `revalidate` setting is not the tool to use there.

## 60: What is on-demand revalidation?

On-demand revalidation means your code asks Next.js to refresh a page or tag when the data changes, instead of waiting for a timer. You call `revalidatePath` or `revalidateTag` from a Server Action or a Route Handler, often from a CMS webhook. Visitors then see new content on the next request, and no polling runs.

## 61: What does export const dynamic = force-static do?

It tells Next.js to treat the route as static, even if the code reads something that would make it dynamic. Reads such as `cookies()` return empty values at build time. It is a blunt tool. Use it only when you are sure the page does not depend on the request.

## 62: Why does calling cookies or headers make a route dynamic?

These functions depend on the incoming request, so their output cannot be known at build time. Next.js must render the route for each request when it reads them. Move the request-dependent part into a small component wrapped in Suspense, so the rest of the page can still be static or cached.

## 63: What does connection() do?

`connection()` from `next/server` marks the route as dynamic on purpose. It is useful when you need to read `process.env` at request time, not at build time, or when you want to skip caching for one part of the page. Call it before reading the value.

```js
import { connection } from "next/server";

export default async function Page() {
  await connection();
  const flag = process.env.FEATURE_FLAG;
  return <p>{flag}</p>;
}
```

## 64: What does after() do?

`after()` from `next/server` runs a task after the response is sent. Use it for logging, analytics or cache warming that the user does not need to wait for. The response is not delayed by that work, so the page feels faster.

```js
import { after } from "next/server";

export default async function Page() {
  const data = await getData();
  after(async () => {
    await logView("home");
  });
  return <main>{data.title}</main>;
}
```

## 65: Where should you put Suspense boundaries for speed?

Put them around the slow parts of the page, not around the whole page. The fast parts render and stream first, and the slow parts show a fallback until they finish. Too many boundaries add overhead, so group related slow parts under one boundary.

## 66: How does loading.js work with nested routes?

Each route segment can have its own `loading.js`. When a user navigates, the nearest loading file for the target segment shows right away. Nested loading files let each part of the layout show its own fallback, so the page feels responsive while each part loads.

## 67: What is Partial Prerendering in Next.js 16?

Partial Prerendering builds the static shell of a page at build time and leaves holes for the dynamic parts. The shell is served instantly from the CDN, and the holes are filled in per request. In Next.js 16 it is turned on through `cacheComponents`, not the old `experimental.ppr` flag.

## 68: What does cacheComponents: true change?

With `cacheComponents` on, Next.js builds the static shell from the code that is prerendered, and you mark cached data with `'use cache'`. Data outside Suspense must be cached or it causes a build error, so the shell stays clean. The `dynamic`, `revalidate` and `fetchCache` segment configs are not used in this mode.

```js
// next.config.mjs
const nextConfig = {
  cacheComponents: true,
};

export default nextConfig;
```

## 69: What does the use cache directive do?

`'use cache'` marks a function, component or file as cacheable. Its result is stored and reused for later calls with the same arguments. Put it at the top of a function or a file, and set how long the result lives with `cacheLife`.

```js
import { cacheLife } from "next/cache";

export async function getProducts(category) {
  "use cache";
  cacheLife("hours");
  return db.product.findMany({ where: { category } });
}
```

## 70: What do cacheLife profiles mean?

A `cacheLife` profile sets how long cached data is fresh and how long it can be served while stale. Built-in profiles include `seconds`, `minutes`, `hours`, `days`, `weeks` and `max`. You can also pass a custom object with `stale`, `revalidate` and `expire` values for finer control.

## 71: What is cacheTag used for?

`cacheTag` attaches one or more tags to a cached result. Later, `revalidateTag` or `updateTag` can clear every cached entry with that tag. This lets one change refresh several cached functions that show the same data.

```js
import { cacheLife, cacheTag } from "next/cache";

export async function getPost(id) {
  "use cache";
  cacheLife("days");
  cacheTag(`post-${id}`);
  return db.post.findUnique({ where: { id } });
}
```

## 72: How long does the client-side Router Cache keep pages?

The Router Cache lives in the browser and keeps visited route segments so back and forward navigation is instant. Static segments stay for several minutes, and dynamic segments default to a short time, so they are fetched again more often. You can tune these times with the `staleTimes` setting in `next.config.js`.

## 73: How do you use a custom loader for next/image?

A custom `loader` lets `next/image` build URLs for an external image CDN, such as one that resizes images on demand. Next.js then skips its own optimizer for those images. This moves the resize work to a service built for it, and it can improve cache hit rates.

```js
// image-loader.js
export default function cdnLoader({ src, width, quality }) {
  return `https://cdn.example.com/${src}?w=${width}&q=${quality || 75}`;
}
```

```js
<Image
  loader={cdnLoader}
  src="products/shoe.jpg"
  width={600}
  height={600}
  alt="Shoe"
/>
```

## 74: Why did the default minimumCacheTTL for images change in Next.js 16?

The default time to keep optimized images went from 60 seconds to 4 hours. Upstream images without a `Cache-Control` header were revalidated every minute, which cost CPU and money. Four hours is a more reasonable default for most images. Set `images.minimumCacheTTL` lower if your images change often.

## 75: Why are image qualities limited to 75 by default in Next.js 16?

Each allowed `quality` value creates a separate optimized file for each image size. In Next.js 16, the default `images.qualities` is `[75]`, so only one quality is generated unless you list more. If you pass a quality that is not in the list, Next.js uses the nearest allowed value.

## 76: What is images.localPatterns for?

It allows local image URLs with specific paths or query strings to go through the optimizer. In Next.js 16, local images with query strings need a matching `localPatterns` entry. This stops anyone from making the optimizer produce an unlimited number of variants by changing the query string.

## 77: Why use remotePatterns instead of the old domains setting?

`remotePatterns` lets you set the protocol, hostname, port and path, so only the images you expect can be optimized. The `domains` setting allows any path on a host. It is deprecated, and it is less safe and less precise.

## 78: What does serverExternalPackages do?

It tells the server build to skip bundling certain packages and load them from `node_modules` at runtime instead. Large packages with native code or dynamic requires, such as some database drivers, often work better this way. It also keeps the server bundle smaller.

```js
// next.config.mjs
const nextConfig = {
  serverExternalPackages: ["sharp"],
};

export default nextConfig;
```

## 79: What does optimizePackageImports do?

It rewrites imports from big icon and utility packages so only the used modules are loaded, even when you import several names from the package root. Many common libraries are already handled by default. Add other large packages to the list if the bundle analysis shows them.

```js
// next.config.mjs
const nextConfig = {
  experimental: {
    optimizePackageImports: ["lodash-es", "my-ui-kit"],
  },
};

export default nextConfig;
```

## 80: How does reactCompiler: true affect build time?

The React Compiler runs through Babel, so builds and dev compiles take longer. In return, the output has fewer unneeded re-renders. Measure both sides on your own app before you turn it on for all routes, and keep an eye on the dev server start time.

## 81: When is next/dynamic with ssr false useful, and what does it cost?

`ssr: false` renders the component only in the browser, which is useful for components that read `window` or depend on the browser. The server does not render it, so the first HTML shows a loading state. Use it sparingly, because the content appears later and can cause layout shift.

## 82: How do you load a heavy library only when the user clicks something?

Import the library inside the click handler with `import()`. The bundler puts it in its own chunk, and it downloads only after the first click. This keeps large editors, PDF tools or chart libraries out of the first page load.

```js
"use client";

export default function ExportButton() {
  async function handleClick() {
    const { exportToPdf } = await import("./pdf-tools");
    exportToPdf();
  }
  return <button onClick={handleClick}>Export</button>;
}
```

## 83: How do Server Actions affect performance?

Each Server Action is a POST request, so it adds a round trip. Keep the payload small, and avoid sending large files through an action. For file uploads or big responses, use a Route Handler, because it gives you more control over the body and streaming.

## 84: Why can large props passed to a Client Component slow the page?

Props from a Server Component to a Client Component are serialized into the RSC payload. A large array or a deep object is sent to the browser, even if the component shows only a few fields. Pass only the fields the client component needs.

## 85: Why should the matcher be set in proxy?

Without a `matcher`, proxy runs for every request, including images, scripts and static files. Set a matcher that limits it to the routes that need it. This keeps the extra work off requests that do not need auth or redirects.

```js
// proxy.js
import { NextResponse } from "next/server";

export function proxy(request) {
  if (!request.cookies.has("session")) {
    return NextResponse.redirect(new URL("/login", request.url));
  }
  return NextResponse.next();
}

export const config = {
  matcher: ["/account/:path*"],
};
```

## 86: Why should proxy avoid heavy database calls?

Proxy runs before every matched request, so slow work there adds to every page's time to first byte. Keep it to cheap checks, such as reading a cookie or a header and returning a redirect. Put the database check in the route or in a Server Component, where the cost is paid only for that page.

## 87: What does the default.js file do for parallel routes in Next.js 16?

Each parallel route slot now needs an explicit `default.js` file, or the build fails. The file tells Next.js what to render when the slot has no matching state, such as on a hard reload. Returning `null` or calling `notFound()` keeps the old behavior.

## 88: How do you set cache headers for pages or API routes?

Set the `Cache-Control` header in the response, or use the `headers` option in `next.config.js` for matching paths. Shared CDN caches read `s-maxage`, and `stale-while-revalidate` lets the CDN serve an old copy while it refreshes. Use these headers only on responses that are safe to share.

```js
// app/api/rates/route.js
export async function GET() {
  const rates = await getRates();
  return Response.json(rates, {
    headers: {
      "Cache-Control": "public, s-maxage=300, stale-while-revalidate=600",
    },
  });
}
```

## 89: What are the three rendering modes in Next.js, and how do they differ for speed?

Static pages are built ahead of time and served from the CDN, which is the fastest. Dynamic pages render on each request and cost server time for every visit. Streamed pages send the HTML in parts as data arrives. Most real pages mix all three, and the best mode depends on how often the data changes.

## 90: How do you check which routes are static or dynamic?

The route table printed by `next build` marks each route as static, as SSG (prerendered from `generateStaticParams`), or as dynamic. The legend under the table explains the symbols. Check the table after each big change, because one call to `cookies()` in a shared layout can switch many routes to dynamic.

## 91: What is the effect of force-dynamic on a page?

It makes the route render on each request, even if the page could be static. It is useful for pages that must always show fresh data, like a live dashboard. It costs server time and makes CDN caching of the HTML much less effective.

## 92: How do you measure Core Web Vitals in a real Next.js app?

Export a `reportWebVitals` function from `next/web-vitals` (or use `useReportWebVitals` in a client component) and send the metrics to your analytics endpoint. Real user data shows the speed that visitors actually get, which lab tools like Lighthouse can miss. Compare both when you check a change.

```js
// app/web-vitals.js
"use client";

import { useReportWebVitals } from "next/web-vitals";

export function WebVitals() {
  useReportWebVitals((metric) => {
    navigator.sendBeacon("/api/vitals", JSON.stringify(metric));
  });
  return null;
}
```

## 93: How do you avoid layout shift for images with unknown size?

Use `fill` with a parent that has a fixed aspect ratio, or set a CSS `aspect-ratio` on the container. Without a box to reserve, the page jumps when the image loads. Reserve space for user uploads and ads too.

## 94: How do variable fonts reduce font cost?

A variable font holds many weights and widths in one file, so one download can replace several static files. With `next/font`, you pick the weight range and the page loads a single file. This cuts requests and bytes when the design uses more than two or three weights.

## 95: How do you limit font subsets to save bytes?

Pass a `subsets` list to `next/font` so only the glyph ranges you need are included. A site in English usually needs only `latin`. Adding more subsets increases the file size even when the text does not use those characters.

## 96: What does preload: false do for a font?

It turns off the preload hint that Next.js adds for the font. Use it for fonts that appear only on some pages, or for less important fonts, so the browser does not download them early. The font still loads when the page needs it.

## 97: How do you keep a Next.js site fast behind a CDN?

Make the most pages static or cacheable, send correct `Cache-Control` headers, and serve `/_next/static` files from the CDN with long cache times. Check the cache hit rate after each change. Requests that the CDN cannot cache still reach your server, so they set the real cost.

## 98: What is the cost of generateStaticParams with dynamicParams set to false?

With `dynamicParams = false`, a URL that is not in the list returns a 404 without rendering. This is cheap and safe for a fixed set of pages. Pages not built ahead of time cannot be served later, so use it only when the list is complete.

## 99: What is a good way to handle a slow API inside a page?

Put the slow call in its own component with a Suspense boundary, so the rest of the page streams first. Add a timeout and a fallback so one slow service does not block the whole page. Cache the result if the data allows it.

## 100: How do you decide between client fetching and server fetching for speed?

Fetch on the server when the data is needed for the first paint and does not change for each user interaction. Use client fetching for data that follows user input, such as search results while typing. The server approach saves a round trip for the first view, and the client approach avoids a full page render for every change.

# Advanced Questions (101-150)

## 101: How does the Cache Components model split a page into a static shell and dynamic holes?

At build time, Next.js renders everything it can without request data and saves that output as the static shell. Parts that need request data, or that are wrapped in Suspense, become holes. The shell is sent from the CDN right away, and each hole streams in on the request. The design gives the speed of static pages with the freshness of dynamic ones.

## 102: What code ends up in the static shell with cacheComponents?

Code that does not read request data and whose data is cached with `'use cache'` runs during the prerender. Synchronous code that reads `cookies()`, `headers()` or `searchParams` must sit under a Suspense boundary, or the build reports an error. The rule keeps the shell predictable, so its size and content are clear before the app ships.

## 103: Why does cacheComponents give a build error for data outside Suspense?

Uncached async data outside Suspense would block the whole shell, so the page would not be static at all. Next.js stops the build and asks you to either cache the data with `'use cache'` or wrap the reader in Suspense. The error is useful because it finds the slow parts before they reach production.

## 104: How do you migrate from unstable_cache to use cache?

Move the logic into an async function, add `'use cache'` as the first line, and call `cacheLife` and `cacheTag` for the timing and tags. Remove the separate key array, because arguments now form the key. Test that the tags still match the code that calls `updateTag` or `revalidateTag`.

## 105: How does the cache key work for a use cache function?

The arguments of the function, along with the build ID and the function's identity, form the cache key. Arguments must be serializable, like strings, numbers, plain objects and arrays. Passing an object that changes on every render creates a new key each time, which means a cache miss on every call.

## 106: How do you cache per-user data safely?

Read the user ID on the request, then pass it to a cached function as an argument. The user ID becomes part of the key, so each user gets their own entry. Never read `cookies()` or `headers()` inside a `'use cache'` function, because the cached value could be served to other users.

```js
import { cacheLife } from "next/cache";
import { cookies } from "next/headers";

async function loadDashboard(userId) {
  "use cache";
  cacheLife("minutes");
  return db.dashboard.findUnique({ where: { userId } });
}

export default async function Page() {
  const session = (await cookies()).get("uid")?.value;
  const data = await loadDashboard(session);
  return <pre>{JSON.stringify(data)}</pre>;
}
```

## 107: What is the difference between caching data and caching a component's output?

Caching data stores the result of a fetch or query, and the component still renders on each request. Caching a component stores its rendered output, so the render is skipped on a hit. Cache data when the data is shared, and cache a component only when its markup depends only on its cache arguments.

## 108: How much JavaScript does the RSC payload add to a page?

The RSC payload is the serialized tree of Server Components and props that the browser reads to build the client view. It grows with the data passed to Client Components and with the number of rendered rows. Keep the props small, avoid sending whole database records, and paginate long lists to keep the payload under control.

## 109: What is the difference between TTFB and time to last byte for a streamed page?

Time to first byte is when the first HTML bytes arrive. With streaming, the shell can arrive quickly even if a slow child is still pending. Time to last byte is when the whole response ends. A streamed page can have a good TTFB and a long last byte, so measure both.

## 110: Does streaming hurt SEO or crawlers?

Some crawlers wait for the full HTML and do not run JavaScript. Streamed content still arrives in the same response, but a slow component may come late. For pages that must be indexed, keep the content that matters in the first part of the response and avoid slow components above it.

## 111: What are the speed trade-offs of the Node.js runtime and the Edge runtime?

The Edge runtime starts faster and runs close to users, which helps with cold starts. It has a smaller set of Node APIs and fewer libraries. The Node.js runtime is more complete and often has better database driver support. In Next.js 16, proxy always runs on Node.js, so use the Edge runtime for route handlers only when the latency gain matters.

## 112: What does the Turbopack filesystem cache store, and how do you reset it?

The filesystem cache keeps compiler artifacts in the `.next` folder, so later dev and build runs skip work they have already done. If the cache gets corrupted or grows too much, delete the matching folder inside `.next` and run the build again. In CI, cache the `.next/cache` folder between runs to speed up builds.

## 113: When should you use next build --webpack in Next.js 16?

Use it when a project depends on a webpack-only plugin or loader that Turbopack does not support. Check the build time and output size on both bundlers before switching. Because Turbopack is the default, the better long-term fix is to replace the blocking plugin with a Turbopack-compatible option when one exists.

## 114: Why do large Next.js builds run out of memory, and how do you fix it?

Big apps with thousands of pages or heavy generation can use more memory than the default Node.js heap allows. Raising the limit with `NODE_OPTIONS=--max-old-space-size=8192` can help, but the better fix is to reduce the work: generate fewer static pages at build time and move the rest to on-demand rendering with caching.

## 115: How do you check and reduce the browser support target?

The browser target comes from the `browserslist` setting in `package.json`, or the defaults that Next.js uses. Older targets add polyfills and extra code to the bundle. Narrow the list to browsers your users run, and check the bundle size after each change.

## 116: Why does tree shaking sometimes fail in a Next.js app?

Tree shaking needs static ES module imports and a package marked as side-effect free. CommonJS packages, dynamic requires and files that run code at import time block it. Check the package's `sideEffects` field and the bundle report to find the file that pulls in extra code.

## 117: How do you handle very large lists without slowing the page?

Paginate or stream the data from the server so the response stays small. On the client, use a virtual list that renders only the visible rows. The server avoids sending thousands of records, and the browser avoids creating thousands of DOM nodes.

## 118: What are the trade-offs of the built-in image optimizer at scale?

The built-in optimizer runs in your server and uses CPU to resize and encode images. At high traffic it can be the main cost of the app. A CDN with its own image service, or a custom loader, can move that work away from the server. Compare the cost per thousand images and the cache hit rate before you decide.

## 119: Why does sharp matter for image optimization?

Next.js uses the `sharp` library to resize and convert images on the Node.js runtime. It is installed for you in most setups, but in some environments it must be available in the production image. Check it in the standalone output, because a missing native binary causes slow or failed image requests.

## 120: How do you prevent a stampede when many ISR pages expire at once?

Stagger the revalidation times, and use `stale` values so the cache can serve old data while one request refreshes it. Next.js runs one background regeneration per key, but a large set of keys that expire together still creates a burst. Spread the expiry times to smooth the load.

## 121: How do you revalidate thousands of pages efficiently?

Tag the cached data by entity, such as `product-123`, and call `revalidateTag` once for each change. Path-based revalidation touches each route separately, which is slower for many pages. Use tags when many pages share the same data.

## 122: How should you handle database connections in Server Components?

Create one connection pool per server process, not one per request. Serverless hosts may start many instances, so set a small pool size per instance and use a pooler such as PgBouncer or the host's built-in pooler. Opening a new connection on every request adds latency and can exhaust the database.

```js
// lib/db.js
import { Pool } from "pg";

const globalForDb = globalThis;

export const pool =
  globalForDb.__pool ??
  new Pool({ connectionString: process.env.DATABASE_URL, max: 5 });

if (process.env.NODE_ENV !== "production") globalForDb.__pool = pool;
```

## 123: How do you avoid N+1 queries in Server Components?

An N+1 problem happens when a list fetches one related record per row. Components that each fetch their own data cause this easily. Load the related data in one query in the parent, or use a batch loader so many `load(id)` calls in the same request become one query.

## 124: How do you build a per-request batch loader with React.cache?

Wrap a batch function with `cache` from `react` so each request gets one shared loader. Collect the IDs requested during the same tick, then run one query for all of them. This keeps the data fetching in the components while cutting the number of queries.

## 125: Does generateMetadata delay the page?

Yes, if it awaits slow data. Next.js waits for the metadata to resolve before it sends the head for crawlers that need it, so a slow metadata fetch can delay the first byte. Keep metadata fetches fast, reuse the same cached data as the page, and use `React.cache` so the data is fetched once.

## 126: Why are large file uploads a bad fit for Server Actions?

Server Actions parse the whole request body as form data and run in the same request path as the page. A big file blocks the action, uses memory and counts toward the body size limit. Upload to object storage with a signed URL, or use a Route Handler that streams the body.

## 127: How do you limit the body size in a Route Handler or Server Action?

Next.js has a default body size limit for Server Actions, and the Server Actions settings in `next.config.js` let you raise or lower it. Route Handlers read the request as a stream, so you can count the bytes as they arrive. Set a limit that matches your use case, so a bad client cannot fill the memory.

## 128: How do you keep the CDN cache hit rate high for dynamic pages?

Vary the cache key only by what changes the output. Do not add cookies to the cache key unless the page depends on them. Use `s-maxage` and `stale-while-revalidate` in `Cache-Control`, and avoid setting `Set-Cookie` on public responses, because most CDNs do not cache responses with it.

## 129: What does the staleTimes config do?

`staleTimes` controls how long the Router Cache keeps static and dynamic route data in the browser. Longer times make navigation faster but can show older data. Set the values to match how often your content changes, and test the back button behavior after the change.

## 130: How do you share a cache across many server instances?

By default, the Data Cache and ISR entries are kept per instance, and each instance warms its own copy. Hosts that run many instances use a shared cache handler, usually backed by Redis or a similar store, so one revalidation reaches all of them. Without a shared handler, a tag revalidation may miss instances that have a copy.

## 131: How do you measure server render time in production?

Use the `instrumentation.js` file with `register()` to hook into the server lifecycle. You can add timing around the route, send spans to an OpenTelemetry collector, and log slow requests. The `@vercel/otel` package is one option for the OpenTelemetry setup on Vercel, and other hosts have their own packages.

## 132: What is the effect of useSearchParams on static rendering?

Reading `useSearchParams` in a client component during prerendering makes the page render on the client only, up to the nearest Suspense boundary. If there is no boundary, the build fails with a missing Suspense error. Wrap the component that reads search params in Suspense so the rest of the page stays static.

## 133: How does the bundle split work per route, and why does it matter?

Each route loads its own JavaScript chunks, plus shared chunks that many routes use. A large dependency imported in a shared layout is downloaded on every route, even the simple ones. Move heavy dependencies into the routes that use them, so the shared chunk stays small.

## 134: How do you reduce the cost of CSS-in-JS in a Next.js app?

Runtime CSS-in-JS libraries need client code to inject styles, which adds JavaScript and can break streaming with Server Components. Compile-time options, CSS Modules, or plain CSS files avoid that cost. If you keep a runtime library, keep it out of the Server Component path.

## 135: How does compression work in Next.js responses?

Next.js compresses responses with gzip by default through the `compress` option in `next.config.js`. The default is on. If a CDN or reverse proxy already compresses the response, turn off the Next.js setting to avoid double work.

## 136: How do you keep static assets cacheable for a long time?

Next.js gives files under `/_next/static` names with content hashes, so the browser can cache them for a year. Do not rename or rebuild these files with a random name, because that breaks caching. For files in `public`, use a versioned name or set the header yourself.

## 137: What is the cost of rewrites in next.config?

A rewrite runs on each matching request before the route is found. It adds a lookup, and a rewrite to an external URL adds a full proxy round trip. Prefer a static redirect for moved pages, and check that rewrites do not match static assets by mistake.

## 138: How do you diagnose a slow TTFB on a dynamic page?

Start by finding which part of the request is slow, using timing logs or traces around the route. Check proxy time, data fetch time, and the database query time. Look for waterfalls and for requests that could run in parallel. Then decide whether the page can use caching, a shorter dynamic section or a Suspense boundary.

## 139: How do you diagnose a sudden JavaScript bundle growth after adding a library?

Run the bundle analyzer and compare the output with the last good build. Look for the new chunk, check whether the library is imported in a shared layout or a Client Component, and see if a barrel import pulls in extra modules. Then move the import into the route that needs it or load it with dynamic import.

## 140: How do you diagnose a slow LCP image?

Check whether the LCP element is the hero image, and whether it has `priority`. Look at the `sizes` value, because a wrong value can download a large file on a small screen. Check the image format and the cache headers, and confirm that the image is not blocked behind a slow client fetch.

## 141: How do you find a memory leak or growing memory in a Next.js server?

Watch the memory use over time under load, then take heap snapshots. Check in-memory caches, global variables and long-lived lists in server code. Also check the cache size settings for the in-memory ISR cache, because a large limit can keep too much data in the process.

## 142: What does the next/font preconnect or font loading setup change for speed?

`next/font` self-hosts the file, so no DNS lookup or connection to a font host happens. The font file still loads over the network, so the best gain comes from fewer weights, fewer subsets and the right `display` value. Check the Network panel to confirm that each font file loads once.

## 143: How do you test that a Next.js change improved speed?

Build the production app, run it the same way as in production, and measure the same routes before and after with the same data. Use several runs, because a single run can vary a lot. Compare bundle size, route timings and Core Web Vitals from real users.

## 144: What is a good way to set a performance budget for a Next.js app?

Choose limits for the main JavaScript size per route, the LCP and the CLS, and the server time for key pages. Add a check in CI that fails the build when a route goes over the limit. Keep the budget tight enough to catch regressions, and loosen it only with a clear reason.

## 145: How does Turbopack change the way you debug slow builds?

Turbopack can produce a trace of the build, which you can open in a trace viewer. The trace shows which modules take the most time to compile. Use it to find slow loaders or large graphs, and fix those first. In Next.js 16, the trace command is `next internal trace` with an output path.

## 146: Why are deployment choices part of Next.js performance?

The same code runs at different speeds depending on the host, the region, the CDN and the database location. A server far from the database adds latency to every dynamic request. Put the app and the database in the same region, and use a CDN close to users for static and cached responses.

## 147: Scenario: your product page is fast in dev but slow in production. What do you check?

Dev mode is not a fair test, so first build the app and measure again with `next start`. Then check the route in the build output, look for dynamic reads such as `cookies()` in a shared layout, and check the data fetch timing. Finally, check the CDN cache headers and the database latency from the server's region.

## 148: Scenario: a marketing page has a big JavaScript bundle after a redesign. What steps do you take?

Run the bundle analyzer on the production build and find the largest chunks. Check for `'use client'` on large layouts, a shared provider that imports heavy libraries, and barrel imports. Move the client code down the tree, load heavy widgets with dynamic import, and remove any unused packages.

## 149: Scenario: product images make the LCP slow on mobile. What do you change?

Confirm the image is the LCP element, then set `priority` and a correct `sizes` value. Use an appropriate width and height so the layout is stable. Check that the image is served as WebP or AVIF, and that the cache lifetime is long. Test on a throttled mobile profile to confirm the change.

## 150: Scenario: a Next.js server uses more memory each day until it restarts. How do you investigate?

Check the rate of growth under the same load, then take heap snapshots at two points in time and compare them. Look for unbounded caches, module-level arrays or maps that grow with each request, and listeners that are added but never removed. Fix the leak at its source, and check that restarts are not hiding it in the metrics.
