# Critical Rendering Path Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about the critical rendering path: 50 easy, 50 moderate and 50 advanced. It covers how the browser turns HTML, CSS and JavaScript into pixels, and how to shorten that path with script loading attributes, resource hints, critical CSS, font loading and server hints. Answers describe current evergreen browsers. Where a feature is missing in one browser, the answer says so. Server examples use Node.js.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is the critical rendering path?](#1-what-is-the-critical-rendering-path)
- [2: What are the main steps of the critical rendering path?](#2-what-are-the-main-steps-of-the-critical-rendering-path)
- [3: What is the DOM?](#3-what-is-the-dom)
- [4: What is the CSSOM?](#4-what-is-the-cssom)
- [5: What is the render tree?](#5-what-is-the-render-tree)
- [6: Why does the browser need CSS before it paints?](#6-why-does-the-browser-need-css-before-it-paints)
- [7: What is layout?](#7-what-is-layout)
- [8: What is paint?](#8-what-is-paint)
- [9: What is compositing?](#9-what-is-compositing)
- [10: What is a render-blocking resource?](#10-what-is-a-render-blocking-resource)
- [11: Why is a stylesheet in the head render-blocking?](#11-why-is-a-stylesheet-in-the-head-render-blocking)
- [12: Why does a synchronous script in the head block parsing?](#12-why-does-a-synchronous-script-in-the-head-block-parsing)
- [13: What does the defer attribute do on a script?](#13-what-does-the-defer-attribute-do-on-a-script)
- [14: What does the async attribute do on a script?](#14-what-does-the-async-attribute-do-on-a-script)
- [15: Are module scripts deferred by default?](#15-are-module-scripts-deferred-by-default)
- [16: What is the difference between a classic script and a module script when loading?](#16-what-is-the-difference-between-a-classic-script-and-a-module-script-when-loading)
- [17: What is the preload scanner?](#17-what-is-the-preload-scanner)
- [18: What is first contentful paint (FCP)?](#18-what-is-first-contentful-paint-fcp)
- [19: What is largest contentful paint (LCP)?](#19-what-is-largest-contentful-paint-lcp)
- [20: Why should the viewport meta tag be in the head?](#20-why-should-the-viewport-meta-tag-be-in-the-head)
- [21: What is the difference between reflow and repaint?](#21-what-is-the-difference-between-reflow-and-repaint)
- [22: Which CSS properties are cheap to animate?](#22-which-css-properties-are-cheap-to-animate)
- [23: What is the difference between display none and visibility hidden?](#23-what-is-the-difference-between-display-none-and-visibility-hidden)
- [24: What does the link rel preload relation do?](#24-what-does-the-link-rel-preload-relation-do)
- [25: What is the fetchpriority attribute?](#25-what-is-the-fetchpriority-attribute)
- [26: What does the preconnect link relation do?](#26-what-does-the-preconnect-link-relation-do)
- [27: What is dns-prefetch?](#27-what-is-dns-prefetch)
- [28: What is critical CSS?](#28-what-is-critical-css)
- [29: How big should inlined critical CSS be?](#29-how-big-should-inlined-critical-css-be)
- [30: How do you load a stylesheet without blocking rendering?](#30-how-do-you-load-a-stylesheet-without-blocking-rendering)
- [31: What is the problem with the CSS import rule?](#31-what-is-the-problem-with-the-css-import-rule)
- [32: What is font-display?](#32-what-is-font-display)
- [33: Why do web fonts affect the critical rendering path?](#33-why-do-web-fonts-affect-the-critical-rendering-path)
- [34: What is a fallback font with size-adjust?](#34-what-is-a-fallback-font-with-size-adjust)
- [35: What is HTTP 103 Early Hints?](#35-what-is-http-103-early-hints)
- [36: What does a server send in an Early Hints response?](#36-what-does-a-server-send-in-an-early-hints-response)
- [37: How do you send Early Hints in Node.js?](#37-how-do-you-send-early-hints-in-nodejs)
- [38: What are speculation rules?](#38-what-are-speculation-rules)
- [39: How do speculation rules look in HTML?](#39-how-do-speculation-rules-look-in-html)
- [40: What is the difference between prefetch and prerender in speculation rules?](#40-what-is-the-difference-between-prefetch-and-prerender-in-speculation-rules)
- [41: What does the eagerness setting do?](#41-what-does-the-eagerness-setting-do)
- [42: What is the Performance panel in Chrome DevTools used for?](#42-what-is-the-performance-panel-in-chrome-devtools-used-for)
- [43: How do you record a page load in the Performance panel?](#43-how-do-you-record-a-page-load-in-the-performance-panel)
- [44: What does the Coverage tab show?](#44-what-does-the-coverage-tab-show)
- [45: What is a long task?](#45-what-is-a-long-task)
- [46: What is the Main thread?](#46-what-is-the-main-thread)
- [47: What is Cumulative Layout Shift and how does the critical rendering path affect it?](#47-what-is-cumulative-layout-shift-and-how-does-the-critical-rendering-path-affect-it)
- [48: Why do images without width and height cause layout shift?](#48-why-do-images-without-width-and-height-cause-layout-shift)
- [49: What is the difference between DOMContentLoaded and the load event?](#49-what-is-the-difference-between-domcontentloaded-and-the-load-event)
- [50: How can you read FCP and LCP in JavaScript?](#50-how-can-you-read-fcp-and-lcp-in-javascript)

### Moderate Questions (51-100)

- [51: Why does a script placed after a stylesheet wait for that stylesheet?](#51-why-does-a-script-placed-after-a-stylesheet-wait-for-that-stylesheet)
- [52: Why should you avoid document.write in the critical path?](#52-why-should-you-avoid-documentwrite-in-the-critical-path)
- [53: What is modulepreload and how is it different from preload?](#53-what-is-modulepreload-and-how-is-it-different-from-preload)
- [54: What is an import map and when does it need to load?](#54-what-is-an-import-map-and-when-does-it-need-to-load)
- [55: How do you preload the LCP image?](#55-how-do-you-preload-the-lcp-image)
- [56: Why should the LCP image not use loading lazy?](#56-why-should-the-lcp-image-not-use-loading-lazy)
- [57: What does loading lazy do to the first screen?](#57-what-does-loading-lazy-do-to-the-first-screen)
- [58: What does decoding async do on an img element?](#58-what-does-decoding-async-do-on-an-img-element)
- [59: How do srcset and sizes reduce the critical path?](#59-how-do-srcset-and-sizes-reduce-the-critical-path)
- [60: When do you use the picture element?](#60-when-do-you-use-the-picture-element)
- [61: Why does a web font preload need crossorigin?](#61-why-does-a-web-font-preload-need-crossorigin)
- [62: How does preconnect interact with crossorigin?](#62-how-does-preconnect-interact-with-crossorigin)
- [63: What is the difference between preload and prefetch?](#63-what-is-the-difference-between-preload-and-prefetch)
- [64: How do you measure which resources block rendering?](#64-how-do-you-measure-which-resources-block-rendering)
- [65: How do you read the Priority column in the Network panel?](#65-how-do-you-read-the-priority-column-in-the-network-panel)
- [66: How do you simulate a slow network and CPU in DevTools?](#66-how-do-you-simulate-a-slow-network-and-cpu-in-devtools)
- [67: Why should you test with the cache disabled?](#67-why-should-you-test-with-the-cache-disabled)
- [68: How does HTTP caching affect repeat visits in the critical path?](#68-how-does-http-caching-affect-repeat-visits-in-the-critical-path)
- [69: What does a CDN change in the critical path?](#69-what-does-a-cdn-change-in-the-critical-path)
- [70: How does streaming HTML help the critical path?](#70-how-does-streaming-html-help-the-critical-path)
- [71: How do you stream HTML from Node.js?](#71-how-do-you-stream-html-from-nodejs)
- [72: What is the shell in streaming SSR?](#72-what-is-the-shell-in-streaming-ssr)
- [73: How does renderToPipeableStream help the critical path?](#73-how-does-rendertopipeablestream-help-the-critical-path)
- [74: What is the difference between streaming SSR and waiting for the full HTML?](#74-what-is-the-difference-between-streaming-ssr-and-waiting-for-the-full-html)
- [75: What is the impact of a script placed in the body end?](#75-what-is-the-impact-of-a-script-placed-in-the-body-end)
- [76: Why does a link rel stylesheet inside the body still block rendering?](#76-why-does-a-link-rel-stylesheet-inside-the-body-still-block-rendering)
- [77: What is the difference between parser-inserted and dynamically inserted scripts?](#77-what-is-the-difference-between-parser-inserted-and-dynamically-inserted-scripts)
- [78: How do you avoid forced synchronous layout?](#78-how-do-you-avoid-forced-synchronous-layout)
- [79: What is layout thrashing?](#79-what-is-layout-thrashing)
- [80: How does requestAnimationFrame relate to rendering?](#80-how-does-requestanimationframe-relate-to-rendering)
- [81: What is the recalculate style step?](#81-what-is-the-recalculate-style-step)
- [82: Why do large DOM trees slow the critical path?](#82-why-do-large-dom-trees-slow-the-critical-path)
- [83: How do you count DOM nodes in the browser?](#83-how-do-you-count-dom-nodes-in-the-browser)
- [84: What does content-visibility auto do?](#84-what-does-content-visibility-auto-do)
- [85: What does contain do in CSS?](#85-what-does-contain-do-in-css)
- [86: What is will-change and when does it hurt?](#86-what-is-will-change-and-when-does-it-hurt)
- [87: How do aspect-ratio and the aspect-ratio CSS property help?](#87-how-do-aspect-ratio-and-the-aspect-ratio-css-property-help)
- [88: How do you handle third-party scripts on the critical path?](#88-how-do-you-handle-third-party-scripts-on-the-critical-path)
- [89: What is a facade for embeds?](#89-what-is-a-facade-for-embeds)
- [90: What is the Fetch API priority option?](#90-what-is-the-fetch-api-priority-option)
- [91: How does server rendering change FCP compared with client rendering?](#91-how-does-server-rendering-change-fcp-compared-with-client-rendering)
- [92: What is a JavaScript module waterfall?](#92-what-is-a-javascript-module-waterfall)
- [93: How do you split CSS per route?](#93-how-do-you-split-css-per-route)
- [94: What are the Chrome DevTools rendering tools for layout and paint?](#94-what-are-the-chrome-devtools-rendering-tools-for-layout-and-paint)
- [95: How do you find expensive layout work in the Performance panel?](#95-how-do-you-find-expensive-layout-work-in-the-performance-panel)
- [96: What does Recalculate style cost in a big page?](#96-what-does-recalculate-style-cost-in-a-big-page)
- [97: Why is a large inline script in the head a problem?](#97-why-is-a-large-inline-script-in-the-head-a-problem)
- [98: What is the best way to load a font without causing a flash?](#98-what-is-the-best-way-to-load-a-font-without-causing-a-flash)
- [99: What is the role of the Accept header for images in the critical path?](#99-what-is-the-role-of-the-accept-header-for-images-in-the-critical-path)
- [100: How do you use the Bottom-Up tab to find render cost?](#100-how-do-you-use-the-bottom-up-tab-to-find-render-cost)

### Advanced Questions (101-150)

- [101: Walk through the browser's rendering pipeline from bytes to pixels.](#101-walk-through-the-browsers-rendering-pipeline-from-bytes-to-pixels)
- [102: How do the preload scanner and the main parser differ?](#102-how-do-the-preload-scanner-and-the-main-parser-differ)
- [103: Why does CSS parsing block rendering while HTML parsing does not?](#103-why-does-css-parsing-block-rendering-while-html-parsing-does-not)
- [104: What is the lifecycle of a frame in Chrome?](#104-what-is-the-lifecycle-of-a-frame-in-chrome)
- [105: How does the compositor thread differ from the main thread?](#105-how-does-the-compositor-thread-differ-from-the-main-thread)
- [106: What is a paint invalidation?](#106-what-is-a-paint-invalidation)
- [107: What is a display list in the paint step?](#107-what-is-a-display-list-in-the-paint-step)
- [108: What are raster tiles?](#108-what-are-raster-tiles)
- [109: How does GPU rasterization affect the critical path?](#109-how-does-gpu-rasterization-affect-the-critical-path)
- [110: What creates a stacking context and why does it matter for layers?](#110-what-creates-a-stacking-context-and-why-does-it-matter-for-layers)
- [111: What forces a compositing layer?](#111-what-forces-a-compositing-layer)
- [112: What is layer squashing?](#112-what-is-layer-squashing)
- [113: How does Chrome schedule resource downloads?](#113-how-does-chrome-schedule-resource-downloads)
- [114: How does HTTP/2 change the value of bundling?](#114-how-does-http2-change-the-value-of-bundling)
- [115: Why did Chrome remove HTTP/2 server push?](#115-why-did-chrome-remove-http2-server-push)
- [116: How do 103 Early Hints compare with the old HTTP/2 push?](#116-how-do-103-early-hints-compare-with-the-old-http2-push)
- [117: How do fetchpriority hints interact with the resource scheduler?](#117-how-do-fetchpriority-hints-interact-with-the-resource-scheduler)
- [118: How do Early Hints affect the preload scanner?](#118-how-do-early-hints-affect-the-preload-scanner)
- [119: How do speculation rules use memory and the HTTP cache?](#119-how-do-speculation-rules-use-memory-and-the-http-cache)
- [120: How does the Speculation-Rules HTTP header work?](#120-how-does-the-speculation-rules-http-header-work)
- [121: How would you build a critical CSS step in a Node.js build pipeline?](#121-how-would-you-build-a-critical-css-step-in-a-nodejs-build-pipeline)
- [122: What are the cache trade-offs of inlining critical CSS?](#122-what-are-the-cache-trade-offs-of-inlining-critical-css)
- [123: Why does runtime CSS-in-JS affect the critical path?](#123-why-does-runtime-css-in-js-affect-the-critical-path)
- [124: How does document.fonts.ready relate to rendering?](#124-how-does-documentfontsready-relate-to-rendering)
- [125: How does font-display block work in Chrome?](#125-how-does-font-display-block-work-in-chrome)
- [126: How does the LCP algorithm pick its candidate?](#126-how-does-the-lcp-algorithm-pick-its-candidate)
- [127: How do LCP subparts help you debug the metric?](#127-how-do-lcp-subparts-help-you-debug-the-metric)
- [128: How do you read navigation timing for the critical path?](#128-how-do-you-read-navigation-timing-for-the-critical-path)
- [129: What does a service worker change in the critical path?](#129-what-does-a-service-worker-change-in-the-critical-path)
- [130: How does the back-forward cache help the critical path?](#130-how-does-the-back-forward-cache-help-the-critical-path)
- [131: How does TLS and TCP setup affect preconnect?](#131-how-does-tls-and-tcp-setup-affect-preconnect)
- [132: Why can too many preconnect hints hurt performance?](#132-why-can-too-many-preconnect-hints-hurt-performance)
- [133: How does Vary affect caching of critical resources?](#133-how-does-vary-affect-caching-of-critical-resources)
- [134: How does a strict Content Security Policy affect inline critical CSS?](#134-how-does-a-strict-content-security-policy-affect-inline-critical-css)
- [135: How do you schedule long work after the first paint?](#135-how-do-you-schedule-long-work-after-the-first-paint)
- [136: How do you handle a hero video on the critical path?](#136-how-do-you-handle-a-hero-video-on-the-critical-path)
- [137: Why does a slow third-party tag affect LCP even when it is deferred?](#137-why-does-a-slow-third-party-tag-affect-lcp-even-when-it-is-deferred)
- [138: How do you check if an element is the LCP element in code?](#138-how-do-you-check-if-an-element-is-the-lcp-element-in-code)
- [139: How do you read the trace for a long layout in DevTools?](#139-how-do-you-read-the-trace-for-a-long-layout-in-devtools)
- [140: How do you save and share a performance trace?](#140-how-do-you-save-and-share-a-performance-trace)
- [141: Why do CSS custom properties affect style recalculation?](#141-why-do-css-custom-properties-affect-style-recalculation)
- [142: How does @layer change the cost of style calculation?](#142-how-does-layer-change-the-cost-of-style-calculation)
- [143: What happens to the critical path when a page uses a large image sprite sheet?](#143-what-happens-to-the-critical-path-when-a-page-uses-a-large-image-sprite-sheet)
- [144: How do you handle image LCP with a background image in CSS?](#144-how-do-you-handle-image-lcp-with-a-background-image-in-css)
- [145: What is a good strategy for prioritizing several images on one page?](#145-what-is-a-good-strategy-for-prioritizing-several-images-on-one-page)
- [146: How do you diagnose a page where TTFB is fine but LCP is four seconds?](#146-how-do-you-diagnose-a-page-where-ttfb-is-fine-but-lcp-is-four-seconds)
- [147: How would you debug a preload that is downloaded twice?](#147-how-would-you-debug-a-preload-that-is-downloaded-twice)
- [148: How would you diagnose an e-commerce page with fast FCP and slow LCP?](#148-how-would-you-diagnose-an-e-commerce-page-with-fast-fcp-and-slow-lcp)
- [149: How would you plan the critical CSS for a large marketing site?](#149-how-would-you-plan-the-critical-css-for-a-large-marketing-site)
- [150: How would you set a critical rendering path budget for a dashboard?](#150-how-would-you-set-a-critical-rendering-path-budget-for-a-dashboard)

---

# Easy Questions (1-50)

## 1: What is the critical rendering path?

The critical rendering path is the sequence of steps the browser takes to turn HTML, CSS and JavaScript into pixels on the screen. The main steps are building the DOM, building the CSSOM, combining them into the render tree, running layout, painting and compositing. Anything that delays one of these steps delays the first visible frame.

## 2: What are the main steps of the critical rendering path?

The browser parses HTML into the Document Object Model (DOM) and parses CSS into the CSS Object Model (CSSOM). It combines both trees into the render tree, which holds only visible nodes with their computed styles. Layout then calculates the size and position of each box, paint fills in pixels for each layer, and compositing joins the layers and sends them to the screen.

## 3: What is the DOM?

The DOM is the tree of objects the browser builds from the HTML markup. Each element, attribute and text node becomes a node in the tree, and JavaScript reads and changes this tree through APIs such as `document.querySelector`. The DOM does not contain styling information by itself.

## 4: What is the CSSOM?

The CSSOM is the tree of style rules the browser builds from CSS. It stores each selector with its computed properties, and it cascades rules from user agent styles, author styles and inline styles. The browser needs the full CSSOM before it can know the final style of any element.

## 5: What is the render tree?

The render tree is built from the DOM and the CSSOM. It contains only the nodes that will be drawn, so elements with `display: none` are left out, while `visibility: hidden` elements stay in the tree because they still take up space. Each node in the render tree holds its computed style.

## 6: Why does the browser need CSS before it paints?

The browser does not know how an element should look until it has all the styles that apply to it. If it painted before the CSS arrived, users would see unstyled content and then a jump to the final design, which is called a flash of unstyled content. To avoid that, browsers hold back the first paint until the stylesheets that block rendering have loaded.

## 7: What is layout?

Layout, also called reflow, calculates the exact size and position of every box in the render tree. It depends on the viewport size, the box model, fonts and the content of each element. Layout is expensive on large pages, so browsers try to run it once per frame and only when something changed.

## 8: What is paint?

Paint turns the boxes from layout into actual pixels. It fills in colors, borders, text, images and shadows, and it draws them into one or more layers. A repaint happens when a visual property changes but the box positions stay the same, such as a change to `color`.

## 9: What is compositing?

Compositing combines the painted layers in the right order and sends the result to the screen. The compositor can move layers around without repainting their contents, which is why animating `transform` and `opacity` is cheap. Compositing usually runs on a separate thread from the main thread that runs JavaScript.

## 10: What is a render-blocking resource?

A render-blocking resource is a file the browser must download and process before it can paint the first frame. Stylesheets are render-blocking by default. Scripts without `defer`, `async` or `type="module"` block parsing, and that delays the render indirectly.

## 11: Why is a stylesheet in the head render-blocking?

A `link rel="stylesheet"` in the head tells the browser it must have the CSS before rendering. The browser cannot skip it, because any element could be styled by any rule in the file. Adding a `media` attribute that does not match the current device, such as `media="print"`, stops it from blocking the first paint.

## 12: Why does a synchronous script in the head block parsing?

A classic script without `defer` or `async` stops HTML parsing while the browser fetches and runs it. The script may call `document.write` or read the DOM, so the browser must run it in the order it appears. Moving the script to the end of the body or adding `defer` lets the parser finish the HTML first.

## 13: What does the defer attribute do on a script?

The `defer` attribute tells the browser to download the script in parallel with HTML parsing and run it after the document is parsed, before `DOMContentLoaded` fires. Deferred scripts run in the order they appear in the HTML. They do not block parsing, so they are the usual choice for application code that needs the DOM.

```html
<script src="/app.js" defer></script>
```

## 14: What does the async attribute do on a script?

The `async` attribute lets the script download in parallel and run as soon as it arrives, even if parsing is still going on. Async scripts run in whatever order they finish, so they are a good fit for independent code such as analytics. A script that depends on another script should not use `async`.

## 15: Are module scripts deferred by default?

Yes. A `<script type="module">` runs like a deferred script by default, so it does not block parsing and runs after the document is parsed. Inline module scripts are deferred too. You can add `async` to a module script if it does not depend on the DOM or on other modules.

```html
<script type="module" src="/main.js"></script>
```

## 16: What is the difference between a classic script and a module script when loading?

A classic script is fetched and run as plain code with no import or export statements. A module script can import other modules, and the browser fetches the whole module graph before it runs. Module scripts use CORS mode for the request, so the server must send the right headers for cross-origin modules.

## 17: What is the preload scanner?

The preload scanner is a lightweight parser that looks ahead in the HTML while the main parser is stuck on a blocking script. It finds images, stylesheets and scripts and starts downloading them early. This is why a blocking script does not stop every download on the page.

## 18: What is first contentful paint (FCP)?

First contentful paint is the time from navigation start until the browser paints the first piece of text, image, SVG or canvas content. It is a rough signal that the page has started to show something. Google's good threshold for FCP is 1.8 seconds or less at the 75th percentile.

## 19: What is largest contentful paint (LCP)?

Largest contentful paint measures when the largest visible image, video poster, background image or block of text is painted in the viewport. It is one of the Core Web Vitals and is closely tied to the critical rendering path. A good LCP is 2.5 seconds or less at the 75th percentile.

## 20: Why should the viewport meta tag be in the head?

The viewport meta tag tells mobile browsers how wide the layout should be. Without it, many mobile browsers render the page at a desktop width and scale it down, which causes layout work that does not match the real screen. A typical tag is `<meta name="viewport" content="width=device-width, initial-scale=1">`.

## 21: What is the difference between reflow and repaint?

A reflow runs layout again because the size or position of some boxes changed. A repaint redraws pixels because a visual property changed without changing the layout, such as `background-color`. Reflow always causes a repaint, but a repaint does not need a reflow.

## 22: Which CSS properties are cheap to animate?

`transform` and `opacity` are the cheapest because they can run on the compositor thread without layout or paint. Properties such as `width`, `top` and `margin` trigger layout on each frame, which is much slower. Use `transform: translateX()` instead of changing `left` when you move an element.

```css
.card {
  transition: transform 200ms ease-out;
}

.card:hover {
  transform: translateX(8px);
}
```

## 23: What is the difference between display none and visibility hidden?

`display: none` removes the element from the render tree, so it takes no space and skips layout and paint. `visibility: hidden` keeps the element in layout, so it still takes space, but it is not painted. Both hide an element from the user, but only `display: none` removes its cost from the render tree.

## 24: What does the link rel preload relation do?

`<link rel="preload">` tells the browser to fetch a resource now, because the page will need it soon. You must set `as` so the browser can pick the right priority and check the content type. Preload only starts the download; it does not apply CSS or run JavaScript.

```html
<link
  rel="preload"
  href="/fonts/inter.woff2"
  as="font"
  type="font/woff2"
  crossorigin
/>
```

## 25: What is the fetchpriority attribute?

The `fetchpriority` attribute gives the browser a hint about how important a resource is compared with others of the same type. It accepts `high`, `low` and `auto`. Use `fetchpriority="high"` on the LCP image, and `low` on images that are below the fold.

```html
<img
  src="/hero.avif"
  width="1200"
  height="600"
  fetchpriority="high"
  alt="Product photo"
/>
```

## 26: What does the preconnect link relation do?

`<link rel="preconnect">` opens the connection to another origin early. The browser does the DNS lookup, TCP handshake and TLS handshake before the first request to that origin. Use it for a few origins that serve critical resources, such as a font host or an API domain.

```html
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
```

## 27: What is dns-prefetch?

`<link rel="dns-prefetch">` asks the browser to resolve the domain name early, but it does not open the connection. It is a lighter hint than preconnect and works in older browsers. Use it for origins that are less critical, or as a fallback next to preconnect.

## 28: What is critical CSS?

Critical CSS is the subset of styles needed to render the content above the fold. You inline it in a `<style>` tag in the head, and load the rest of the stylesheet without blocking the first paint. Keep the inlined part small, because the HTML itself is sent in the first few network round trips.

## 29: How big should inlined critical CSS be?

Keep inlined CSS small, usually under about 14 KB. The first TCP round trip can carry about 10 packets of data, and 14 KB fits in that window with the HTML head. Going beyond it means the page may need a second round trip before it can paint.

## 30: How do you load a stylesheet without blocking rendering?

You can load it with `media="print"` and switch it to `all` in an `onload` handler. Another option is to preload it with `as="style"` and then apply it. Both approaches trade some risk, because the page may paint unstyled content for a moment.

```html
<link
  rel="stylesheet"
  href="/rest.css"
  media="print"
  onload="this.media='all'"
/>
<noscript><link rel="stylesheet" href="/rest.css" /></noscript>
```

## 31: What is the problem with the CSS import rule?

An `@import` inside a stylesheet is discovered only after the parent stylesheet downloads. This creates a chain of requests that run one after another, which adds round trips. Use separate `<link>` tags or a bundler to combine the files instead.

## 32: What is font-display?

`font-display` is a descriptor inside `@font-face` that controls how text is drawn while a web font loads. Values include `swap`, which shows fallback text right away, and `optional`, which may skip the web font on slow connections. Setting it prevents invisible text while the font downloads.

```css
@font-face {
  font-family: "Inter";
  src: url("/fonts/inter.woff2") format("woff2");
  font-display: swap;
}
```

## 33: Why do web fonts affect the critical rendering path?

A web font is a resource, and text that uses it may wait for the font to load. Depending on `font-display`, the browser may hide the text or show fallback text that later shifts. Preloading the font and using `font-display: swap` keeps text visible without waiting.

## 34: What is a fallback font with size-adjust?

The `size-adjust`, `ascent-override` and `descent-override` descriptors in `@font-face` let you tune a local fallback font so it matches the web font's size. This reduces layout shift when the web font swaps in. The browser keeps the same text box sizes, so the content does not jump.

## 35: What is HTTP 103 Early Hints?

HTTP 103 Early Hints is an informational response the server sends before the final response. It carries `Link` headers that name resources the page will need, such as stylesheets and fonts. The browser can start those downloads while the server is still preparing the HTML.

## 36: What does a server send in an Early Hints response?

The server sends a 103 response with one or more `Link` headers, for example `Link: </app.css>; rel=preload; as=style`. The final 200 response repeats the same links for clients that do not support 103. Early Hints are most useful when the server spends a long time building the page.

## 37: How do you send Early Hints in Node.js?

Node.js 18.11 and later provide `response.writeEarlyHints()` on the HTTP server response object. Pass an object with a `link` property, and call it before `response.writeHead()`. Check that your HTTP layer, such as a CDN or reverse proxy, forwards 103 responses.

```javascript
import http from "node:http";

const server = http.createServer((req, res) => {
  res.writeEarlyHints({
    link: [
      "</app.css>; rel=preload; as=style",
      "</fonts/inter.woff2>; rel=preload; as=font; type=font/woff2; crossorigin",
    ],
  });

  // The slow work happens after the hints are sent.
  res.writeHead(200, {
    "Content-Type": "text/html; charset=utf-8",
    Link: "</app.css>; rel=preload; as=style",
  });
  res.end(
    '<!doctype html><html><head><link rel="stylesheet" href="/app.css"></head><body>Hello</body></html>',
  );
});

server.listen(3000);
```

## 38: What are speculation rules?

Speculation rules are a JSON document, placed in a script tag with `type="speculationrules"`, that tell the browser which URLs to prefetch or prerender. The browser decides when to run them, based on the eagerness you set. They replace the older `link rel="prerender"` hint, which was never widely supported.

## 39: How do speculation rules look in HTML?

You put the JSON in a script tag with `type="speculationrules"`. The `prerender` key lists URL rules, and `eagerness` controls how early the browser acts. Chrome and Edge support this feature, while Firefox and Safari do not yet support it, so treat it as an enhancement.

```html
<script type="speculationrules">
  {
    "prerender": [
      {
        "where": { "href_matches": "/*" },
        "eagerness": "moderate"
      }
    ]
  }
</script>
```

## 40: What is the difference between prefetch and prerender in speculation rules?

A prefetch downloads the next page's HTML and subresources into the cache, but it does not run the page's scripts. A prerender loads the whole page in a hidden tab, so navigation to it can feel instant. Prerender costs more memory and CPU, so use it only for pages the user is likely to visit.

## 41: What does the eagerness setting do?

The `eagerness` setting tells the browser how early to act on a speculation rule. Common values are `immediate`, `eager`, `moderate` and `conservative`. Lower eagerness waits for a sign of intent, such as hovering over a link, and uses fewer resources.

## 42: What is the Performance panel in Chrome DevTools used for?

The Performance panel records a timeline of the page load or interaction. It shows network requests, main thread work, parse, style, layout and paint events, and frame timing. Use it to see what blocks the first paint and which tasks run too long.

## 43: How do you record a page load in the Performance panel?

Open DevTools, go to the Performance tab, and click the reload button to record the page load. Chrome records from the start of the navigation until the page settles. Look at the Main track for long tasks and at the Experience and Timings markers for FCP and LCP.

## 44: What does the Coverage tab show?

The Coverage tab shows how much of each loaded CSS and JavaScript file runs during a session. It highlights unused bytes in each file. Use it to find styles and scripts you can defer, split or remove from the critical path.

## 45: What is a long task?

A long task is any task on the main thread that runs for more than 50 milliseconds. Long tasks delay input handling and can delay the next paint. The Performance panel marks them with a red corner on the task bar.

## 46: What is the Main thread?

The main thread runs JavaScript, style calculation, layout and most paint bookkeeping for a page. If it is busy, the browser cannot respond to input or start the next frame. Keeping it free during the first load helps FCP and LCP.

## 47: What is Cumulative Layout Shift and how does the critical rendering path affect it?

Cumulative Layout Shift measures how much visible content moves unexpectedly after the first paint. Late-loading CSS, fonts and images that have no reserved size cause this shift. Setting `width` and `height` on images and reserving space for ads or embeds keeps the layout stable.

## 48: Why do images without width and height cause layout shift?

The browser does not know the size of an image until it downloads it, so it lays out the page with zero height. When the image arrives, the layout changes and content below it moves down. Adding `width` and `height` attributes lets the browser reserve the right space before the image loads.

## 49: What is the difference between DOMContentLoaded and the load event?

`DOMContentLoaded` fires when the HTML is parsed and deferred or module scripts have run. The `load` event fires later, after images, stylesheets and other subresources finish loading. Start your app on `DOMContentLoaded` and wait for `load` only if you need every asset.

## 50: How can you read FCP and LCP in JavaScript?

Use a `PerformanceObserver` with the `paint` and `largest-contentful-paint` entry types. The `paint` entries include `first-contentful-paint`, and each LCP entry reports the element and its render time. The `web-vitals` library wraps this with functions such as `onLCP` if you want less code.

```javascript
const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log(entry.name, Math.round(entry.startTime));
  }
});

observer.observe({ type: "paint", buffered: true });
observer.observe({ type: "largest-contentful-paint", buffered: true });
```

# Moderate Questions (51-100)

## 51: Why does a script placed after a stylesheet wait for that stylesheet?

A classic script can read computed styles, so the browser will not run it while a stylesheet above it is still loading. The parser pauses at the script, and the script waits until the CSSOM is ready. This is why a slow stylesheet in the head can delay a script that sits after it.

## 52: Why should you avoid document.write in the critical path?

`document.write` inserts markup at the parser's current position, so the browser must treat a script that calls it as blocking. Use `appendChild` or `insertAdjacentHTML` on a known element instead.

## 53: What is modulepreload and how is it different from preload?

`<link rel="modulepreload">` fetches a JavaScript module and parses it ahead of time, including its static imports. Plain `preload` with `as="script"` only downloads the file and does not parse it or fetch its dependencies. Use modulepreload for the entry module and its critical imports.

```html
<link rel="modulepreload" href="/js/app.js" />
<script type="module" src="/js/app.js"></script>
```

## 54: What is an import map and when does it need to load?

An import map is a `<script type="importmap">` that maps bare module names to URLs. The browser reads it when it first sees it, so it must appear before any module script that uses the mapped names. Put it in the head, and keep it small so it does not delay the first module.

```html
<script type="importmap">
  {
    "imports": {
      "date-fns": "/vendor/date-fns/index.js"
    }
  }
</script>
```

## 55: How do you preload the LCP image?

Add a `link rel="preload"` with `as="image"` and the same `imagesrcset` and `imagesizes` as the image, if you use them. Put `fetchpriority="high"` on the `img` element as well. Without matching values, the browser may download the image twice.

```html
<link
  rel="preload"
  as="image"
  href="/hero-800.avif"
  imagesrcset="/hero-800.avif 800w, /hero-1600.avif 1600w"
  imagesizes="100vw"
  fetchpriority="high"
/>
```

## 56: Why should the LCP image not use loading lazy?

Lazy loading tells the browser to wait until the image is near the viewport, and the LCP image is already in it. The download starts later than it could, which pushes LCP out. Use `loading="eager"`, which is the default, and set `fetchpriority="high"` on that image.

## 57: What does loading lazy do to the first screen?

`loading="lazy"` defers images and iframes until they are close to the viewport. It saves bytes for content below the fold, but it adds a delay for anything that might be visible at first. Use it for images further down the page only.

## 58: What does decoding async do on an img element?

The `decoding="async"` attribute lets the browser decode the image off the main thread when possible. It helps when a page has many large images, because decoding can otherwise block paint. Browsers may still decode synchronously when the image is small or the paint needs it.

## 59: How do srcset and sizes reduce the critical path?

`srcset` lists several image files and `sizes` tells the browser how wide the image shows in the layout. The browser picks the smallest file that still looks sharp for the device. Smaller files download faster, so the LCP image arrives sooner.

```html
<img
  src="/hero-800.avif"
  srcset="/hero-800.avif 800w, /hero-1600.avif 1600w"
  sizes="(min-width: 900px) 50vw, 100vw"
  width="1600"
  height="900"
  fetchpriority="high"
  alt="Team at work"
/>
```

## 60: When do you use the picture element?

Use `<picture>` when you need different formats or different crops for different screens. The browser picks the first `source` it supports, so you can list AVIF, then WebP, and then fall back to an `img` with JPEG. Each `source` can use its own `srcset`.

## 61: Why does a web font preload need crossorigin?

Fonts are fetched in CORS mode even when they come from the same origin. A preload without `crossorigin` uses a different request mode, so the browser downloads the font twice. Add `crossorigin` to the preload link so it matches the request made by the `@font-face` rule.

## 62: How does preconnect interact with crossorigin?

A preconnect without `crossorigin` opens a connection for normal requests, but a CORS font request uses a separate connection pool. Add `crossorigin` to the preconnect if the resource you need is fetched in CORS mode. Mismatched values waste the connection.

## 63: What is the difference between preload and prefetch?

Preload fetches a resource needed for the current page at high priority. Prefetch fetches a resource for a future navigation at low priority, and the browser may skip it. Use preload for the LCP image and critical fonts, and use prefetch for the next page's scripts.

## 64: How do you measure which resources block rendering?

Lighthouse lists render-blocking requests in its "Eliminate render-blocking resources" audit. In DevTools, the Network panel shows the Priority column, and the Performance panel shows the request timing. You can also read `PerformanceResourceTiming` entries to find slow CSS or script downloads.

```javascript
const slowScripts = performance
  .getEntriesByType("resource")
  .filter(
    (entry) =>
      entry.initiatorType === "script" || entry.initiatorType === "link",
  )
  .filter((entry) => entry.responseEnd > 500)
  .map((entry) => ({ name: entry.name, end: Math.round(entry.responseEnd) }));

console.table(slowScripts);
```

## 65: How do you read the Priority column in the Network panel?

The Priority column shows the priority the browser gave each request, such as Highest, High, Medium or Low. Stylesheets and blocking scripts usually show Highest, and images below the fold show Low. If the LCP image shows a low priority, add `fetchpriority="high"` to it.

## 66: How do you simulate a slow network and CPU in DevTools?

Use the Network panel's throttling menu to pick a slower preset or a custom profile. In the Performance panel, use the CPU throttling option to slow the main thread, such as 4x slowdown. Test with both settings, because a phone with a slow CPU exposes problems that a fast laptop hides.

## 67: Why should you test with the cache disabled?

With the cache enabled, the browser may skip downloads that a first-time visitor would make. Disable cache in the Network panel to see the real first-load critical path. Then test again with the cache on to measure repeat visits.

## 68: How does HTTP caching affect repeat visits in the critical path?

A cached stylesheet or script returns from disk or memory without a network request, so the render-blocking cost drops to almost nothing. Long cache lifetimes work well for fingerprinted files, because a new build gets a new file name. Use `Cache-Control: public, max-age=31536000, immutable` for these files.

## 69: What does a CDN change in the critical path?

A CDN puts static files close to the user, which lowers the time to first byte and the download time for CSS, JavaScript and images. Each render-blocking file costs less time when it comes from a nearby edge. The CDN also supports caching of HTML when the page is static.

## 70: How does streaming HTML help the critical path?

Streaming sends the HTML in pieces as the server produces them, so the browser can parse the head and start loading CSS before the whole page is ready. The browser does not need to wait for the full response body. Send the head and critical styles early, then stream the rest.

## 71: How do you stream HTML from Node.js?

Write the head with `res.write` first, then pipe the rest of the document as it is built. Call `res.end` only when the body is finished. Set `Content-Type` before the first write.

```javascript
import http from "node:http";

http
  .createServer(async (req, res) => {
    res.writeHead(200, { "Content-Type": "text/html; charset=utf-8" });

    res.write(
      '<!doctype html><html><head><link rel="stylesheet" href="/app.css"></head><body>',
    );

    const products = await loadProducts(); // slow data call
    res.write(
      `<main>${products.map((p) => `<p>${p.name}</p>`).join("")}</main>`,
    );

    res.end("</body></html>");
  })
  .listen(3000);

async function loadProducts() {
  return [{ name: "Keyboard" }, { name: "Mouse" }];
}
```

## 72: What is the shell in streaming SSR?

The shell is the first part of the document that the server can send before any slow data is ready. In React, the shell is the content outside Suspense boundaries. Streaming the shell lets the browser start the critical CSS and layout while the rest loads.

## 73: How does renderToPipeableStream help the critical path?

`renderToPipeableStream` from `react-dom/server` in Node.js streams the HTML as React renders it. The `onShellReady` callback fires when the shell can be sent, so you can start the response before the slow parts finish. Use `onShellError` to send a fallback page if the shell fails.

```javascript
import { renderToPipeableStream } from "react-dom/server";

function handler(req, res) {
  const { pipe } = renderToPipeableStream(<App />, {
    onShellReady() {
      res.setHeader("Content-Type", "text/html; charset=utf-8");
      pipe(res);
    },
    onShellError() {
      res.statusCode = 500;
      res.end("<!doctype html><p>Something went wrong.</p>");
    },
  });
}
```

## 74: What is the difference between streaming SSR and waiting for the full HTML?

With full HTML, the server builds the whole page and then sends one response, so the browser sees nothing until the slowest part is ready. With streaming, the browser gets the head and shell first and renders as the rest arrives. Streaming improves FCP when the data for part of the page is slow.

## 75: What is the impact of a script placed in the body end?

A script at the end of the body runs after the parser has built the DOM, so it does not block the HTML that came before it. The downside is that the browser cannot start the script download until it reaches that point. Use `defer` in the head to get an early download and a late run.

## 76: Why does a link rel stylesheet inside the body still block rendering?

Browsers treat any stylesheet link as render-blocking, no matter where it sits in the document. A stylesheet in the body is discovered later, which delays its download and makes the layout wait for it. Move important stylesheets to the head and avoid putting them in the body.

## 77: What is the difference between parser-inserted and dynamically inserted scripts?

Parser-inserted scripts come from the HTML and block the parser unless they have `defer` or `async`. Dynamically inserted scripts, created with `document.createElement('script')`, are async by default and do not block parsing. Set `script.async = false` on a dynamic script if you need it to run in insertion order.

## 78: How do you avoid forced synchronous layout?

Forced synchronous layout happens when JavaScript writes a style and then reads a layout value, such as `offsetHeight`. The read forces the browser to run layout immediately. Read all layout values first, then write all style changes together.

```javascript
const boxes = [...document.querySelectorAll(".card")];

// Read first: one layout pass.
const heights = boxes.map((box) => box.offsetHeight);

// Then write: no reads between writes.
boxes.forEach((box, i) => {
  box.style.minHeight = `${heights[i] + 8}px`;
});
```

## 79: What is layout thrashing?

Layout thrashing is a loop where code alternates writes and reads of layout values, so the browser runs layout on every iteration. It can turn a small amount of work into many frames of layout. Batch reads and writes, or use `requestAnimationFrame` to group the writes.

## 80: How does requestAnimationFrame relate to rendering?

`requestAnimationFrame` runs your callback before the browser's next paint. Changes made inside it are included in the same frame. Use it for animation and batched DOM writes, and not for work that can wait until after the frame.

```javascript
function update(time) {
  // Write styles here; the browser paints after this callback.
  document.documentElement.style.setProperty("--progress", String(time % 1000));
  requestAnimationFrame(update);
}

requestAnimationFrame(update);
```

## 81: What is the recalculate style step?

Recalculate style is the step where the browser works out the computed style for each element that changed. The cost grows with the number of elements and the complexity of the selectors that match them. Fewer nodes and simpler selectors shorten this step.

## 82: Why do large DOM trees slow the critical path?

A large DOM makes style calculation, layout and hit testing do more work on every change. The parser also spends more time creating nodes before the first paint. Keep the initial DOM small and load the rest after the first render.

## 83: How do you count DOM nodes in the browser?

Use `document.getElementsByTagName('*').length` to count the elements on the page. Lighthouse also reports the total number of DOM elements in its "Avoid an excessive DOM size" audit. Its default threshold is about 800 elements, so pages above that are worth reviewing.

```javascript
console.log("DOM elements:", document.getElementsByTagName("*").length);
```

## 84: What does content-visibility auto do?

`content-visibility: auto` lets the browser skip layout and paint for an element while it is off screen. The browser uses the `contain-intrinsic-size` value to reserve space for it. This cuts the rendering work for long pages without changing the visible result.

```css
.comment {
  content-visibility: auto;
  contain-intrinsic-size: auto 480px;
}
```

## 85: What does contain do in CSS?

The `contain` property tells the browser that an element's internal layout, style or paint does not affect the rest of the page. This lets the browser limit its work when that element changes. Use `contain: layout paint` on widgets that update often.

## 86: What is will-change and when does it hurt?

`will-change` hints that a property is about to change, so the browser can prepare a layer ahead of time. Each layer uses GPU memory, so setting it on many elements can slow the page down. Add it right before an animation and remove it when the animation ends.

## 87: How do aspect-ratio and the aspect-ratio CSS property help?

The `aspect-ratio` property lets an element keep a set shape before its content loads. A video or embed with `aspect-ratio: 16 / 9` reserves the right box at first paint. This prevents layout shift when the media arrives.

```css
.video-frame {
  aspect-ratio: 16 / 9;
  width: 100%;
}
```

## 88: How do you handle third-party scripts on the critical path?

Load third-party scripts with `defer` or `async`, and load the ones that are not needed for the first screen after the load event. Use a tag manager or a worker-based approach for analytics where the tool supports it. Measure each vendor script separately in the Performance panel.

## 89: What is a facade for embeds?

A facade is a lightweight placeholder, such as a thumbnail and a play button, that stands in for a heavy embed like a video player. The real iframe loads only when the user clicks. This keeps the initial JavaScript and iframe work off the critical path.

## 90: What is the Fetch API priority option?

The `priority` option in `fetch` accepts `high`, `low` or `auto`, and it sets the priority for that request. It is the JavaScript version of `fetchpriority`. Use it for data that the first render needs, and keep background data at `low`.

```javascript
const response = await fetch("/api/hero-data", { priority: "high" });
const data = await response.json();
```

## 91: How does server rendering change FCP compared with client rendering?

With client rendering, the browser gets an almost empty HTML file, downloads the JavaScript, runs it and then builds the page, so FCP waits for all of that. With server rendering, the HTML already contains the content, so the first paint can happen as soon as the CSS is ready. The trade-off is server work per request.

## 92: What is a JavaScript module waterfall?

A module waterfall happens when each module is discovered only after its parent downloads, so the requests run one after another. Deep import chains produce this pattern. Use `modulepreload` for the known critical modules or bundle them, which cuts the number of sequential round trips.

## 93: How do you split CSS per route?

Give each route its own stylesheet, or let the framework extract the CSS a route uses. The first page then loads only the CSS it needs, which shortens the render-blocking step. Watch for duplicate CSS between routes, which can add bytes back.

## 94: What are the Chrome DevTools rendering tools for layout and paint?

The Rendering tab in DevTools (open the drawer from the three-dot menu and choose More tools, then Rendering) has options such as Paint flashing and Layout shift regions. Paint flashing outlines areas that repaint, and layout shift regions highlight content that moved. Use these to find unexpected repaints during a page load.

## 95: How do you find expensive layout work in the Performance panel?

Record a session and select a Layout event in the Main track. The Bottom-Up tab shows which functions take the most time, and the Call Tree shows the callers. A large layout event with many nodes usually means a DOM or CSS change touched too much of the page.

## 96: What does Recalculate style cost in a big page?

The cost of recalculate style depends on the number of nodes that changed and the selectors that match them. Deep descendant selectors, such as `.page .list .item span`, make each match more expensive. Use flat class names and keep selectors short.

## 97: Why is a large inline script in the head a problem?

A big inline script blocks the parser until the browser parses and runs it, and it adds bytes to the first HTML response. The head then takes longer to reach the stylesheet links. Move non-critical code to an external file with `defer`.

## 98: What is the best way to load a font without causing a flash?

Preload the font file, set `font-display: swap` or `optional`, and use a fallback with matching metrics. The font then loads early and the text shows at once. Combined, these steps cut both the invisible text period and layout shift.

## 99: What is the role of the Accept header for images in the critical path?

The browser sends an `Accept` header that lists supported image formats, and the server can use it to send AVIF or WebP when the client supports them. You can also use `Vary: Accept` so caches store one copy per format. Serving a smaller format cuts the time to download the LCP image.

## 100: How do you use the Bottom-Up tab to find render cost?

In the Performance panel, switch to the Bottom-Up tab after you record a load. It groups time by the function that spent it, so you can see which script or style function is slow. Start with the top rows, because they explain most of the main thread time.

# Advanced Questions (101-150)

## 101: Walk through the browser's rendering pipeline from bytes to pixels.

The network layer delivers bytes, and the HTML tokenizer turns them into tokens that the tree builder uses to create DOM nodes. Style resolution builds computed styles from the CSSOM, layout computes geometry, and paint records display lists for each layer. Raster turns those lists into tiles, and the compositor draws the tiles to the screen with GPU help.

## 102: How do the preload scanner and the main parser differ?

The main parser builds the DOM and must run scripts in order. The preload scanner runs on the raw byte stream ahead of the parser, and it only looks for URLs in tags it knows, such as `img`, `link` and `script`. It does not change the DOM, so it cannot see resources added by JavaScript or by CSS `url()` values inside a stylesheet it has not parsed yet.

## 103: Why does CSS parsing block rendering while HTML parsing does not?

The browser needs every matching rule to compute the style of any element, and a later rule can override an earlier one. So it cannot paint until it has the whole stylesheet that applies to the page. HTML can be parsed in pieces, because the DOM can be built incrementally and painted before the document ends.

## 104: What is the lifecycle of a frame in Chrome?

Chrome runs a begin main frame step on the main thread, which runs animation callbacks, style, layout and paint recording. The result is committed to the compositor thread, which activates the new frame and draws it with raster work done in tiles. Frames that miss their deadline are dropped or delayed, which users see as jank.

## 105: How does the compositor thread differ from the main thread?

The main thread runs JavaScript, style, layout and paint recording. The compositor thread handles scrolling, pinch zoom and transform or opacity animations that do not need the main thread. This separation is why scrolling can stay smooth while the main thread is busy, unless the scroll handler blocks it.

## 106: What is a paint invalidation?

A paint invalidation marks a region of a layer as needing repaint, for example after a change to `color` or `box-shadow`. The browser records the changed rectangles and repaints only those parts when possible. Large invalidations, such as a full-screen overlay toggle, repaint much more of the layer than the change needs.

## 107: What is a display list in the paint step?

A display list is a recorded set of drawing commands for a layer, such as draw rectangle, draw text and draw image. Paint records these commands once, and raster later executes them into pixels. This split lets the browser re-raster some tiles without redoing style or layout.

## 108: What are raster tiles?

Raster splits each layer into fixed-size tiles and draws only the tiles near the viewport first. This lets the browser show the top of the page sooner and defer the rest. Scrolling triggers raster for new tiles, which is why fast scrolling on heavy pages can show blank areas.

## 109: How does GPU rasterization affect the critical path?

GPU rasterization draws the tiles with the graphics processor instead of the CPU. It can speed up complex pages, but it adds a GPU initialization cost on first use. Browsers choose GPU or CPU raster based on the device and driver, so test on the hardware your users have.

## 110: What creates a stacking context and why does it matter for layers?

A stacking context is created by properties such as `position` with `z-index`, `opacity` below 1, `transform`, `filter`, `isolation: isolate` and `will-change` for those properties. Stacking contexts control paint order, and some of them become their own compositing layers. More layers means more memory and more compositing work.

## 111: What forces a compositing layer?

Some properties force a layer, including 3D transforms, `will-change: transform`, active transform or opacity animations, and `<video>` or `<canvas>` elements in some cases. The browser also promotes elements that overlap a promoted layer. Each layer costs GPU memory, so a page with hundreds of layers can slow down on low-end devices.

## 112: What is layer squashing?

Layer squashing merges several layers that do not overlap into one layer to save memory. Chrome performs overlap testing to decide which layers can be merged without changing the visible result. Creating overlapping elements with transforms can stop the merge and increase the layer count.

## 113: How does Chrome schedule resource downloads?

Chrome's resource scheduler assigns each request a priority based on its type, position in the document and hints such as `fetchpriority`. For HTTP/1.1 it limits connections per origin, commonly six per host. Lower-priority requests can wait while higher-priority ones complete, so a pile of images can delay a script.

## 114: How does HTTP/2 change the value of bundling?

HTTP/2 multiplexes many requests on one connection, so bundling fewer files is less necessary than it was under HTTP/1.1. Bundling still reduces request overhead and helps compression. The right balance depends on cache behavior, so measure both approaches for your app.

## 115: Why did Chrome remove HTTP/2 server push?

Server push often sent files the browser already had cached, which wasted bandwidth and competed with real requests. Chrome removed support in version 106 and recommends alternatives such as `Link` preload headers and 103 Early Hints. Do not rely on server push for new work.

## 116: How do 103 Early Hints compare with the old HTTP/2 push?

Early Hints send resource links before the final response, and the browser decides whether to fetch them, so cached files are skipped. Push forced the server to send files the client may not need. Early Hints keep the browser in control, which is why they replaced push for most cases.

## 117: How do fetchpriority hints interact with the resource scheduler?

`fetchpriority` changes the priority the scheduler assigns to a request, so a high-priority image can start before lower-priority work in the queue. It does not guarantee an order, and the browser may still limit concurrency. Use it on a small set of resources, because marking many items as high reduces its effect.

## 118: How do Early Hints affect the preload scanner?

Early Hints start the same downloads the preload scanner would start later, so the browser can fetch critical resources before it reads the HTML body. The preload scanner still runs on the final HTML, so the two paths must agree on URLs. If the URLs differ, the browser downloads the file twice.

## 119: How do speculation rules use memory and the HTTP cache?

Prefetched responses go into the HTTP cache, and prerendered pages live in a separate hidden tab that holds memory. Browsers limit the number of speculative loads and may cancel them under memory pressure. Keep the number of rules small and use conservative eagerness on large sites.

## 120: How does the Speculation-Rules HTTP header work?

The `Speculation-Rules` header points to a JSON rules file on the same origin, so you can add rules without changing the HTML. The file must be served with the `application/speculationrules+json` content type. Use it when a template or CDN makes inline script changes hard.

## 121: How would you build a critical CSS step in a Node.js build pipeline?

Render the key page templates in a headless browser at common viewport sizes, collect the CSS rules that match the visible elements, and write them into a `style` tag. Store the rest in a separate file and load it with a non-blocking pattern. Run the step in CI so it updates when the templates change.

```javascript
import { readFile, writeFile } from "node:fs/promises";

// Assume extractCriticalCss() returns the CSS needed for the first screen.
const html = await readFile("dist/index.html", "utf8");
const css = await extractCriticalCss("dist/index.html");

const output = html.replace("</head>", `<style>${css}</style></head>`);
await writeFile("dist/index.html", output);
```

## 122: What are the cache trade-offs of inlining critical CSS?

Inlined CSS is part of the HTML, so it is not cached separately, and each page sends its own copy. Pages that share a layout repeat the same bytes on every visit. Keep the inlined part small and let the external stylesheet remain cacheable.

## 123: Why does runtime CSS-in-JS affect the critical path?

Libraries that insert style tags at runtime add CSS only after JavaScript runs, so the first paint waits for the script and the style work. The browser may also do extra style recalculation when rules are inserted one by one. Use extraction at build time or a server-side style collection step for first-load styles.

## 124: How does document.fonts.ready relate to rendering?

`document.fonts.ready` is a promise that resolves when the fonts currently pending have loaded or failed. It does not block the browser's paint, but it lets scripts wait for text metrics before measuring layout. Use it for work such as text fitting, not for the first render.

## 125: How does font-display block work in Chrome?

With `font-display: block`, text that uses an unloaded font is invisible for a short block period, which is about three seconds in Chrome. After that, the browser shows the fallback font and the text stays swappable until the web font loads. Use `swap` or `optional` for body text, and keep `block` for icon fonts only when you need them.

## 126: How does the LCP algorithm pick its candidate?

The browser looks at elements that are painted in the viewport, such as images, video posters, background images and text blocks. It reports the largest candidate, and it may replace that candidate when a larger element paints. Reporting stops once the user interacts with the page or scrolls it.

## 127: How do LCP subparts help you debug the metric?

LCP attribution splits the value into time to first byte, resource load delay, resource load duration and element render delay. The `web-vitals` library exposes these through its attribution build, such as `onLCP` from `web-vitals/attribution`. Each part points to a different fix, such as faster servers, earlier discovery or lower render cost.

```javascript
import { onLCP } from "web-vitals/attribution";

onLCP((metric) => {
  const {
    timeToFirstByte,
    resourceLoadDelay,
    resourceLoadDuration,
    elementRenderDelay,
  } = metric.attribution;

  console.log({
    timeToFirstByte,
    resourceLoadDelay,
    resourceLoadDuration,
    elementRenderDelay,
  });
});
```

## 128: How do you read navigation timing for the critical path?

Use `performance.getEntriesByType('navigation')[0]` for the navigation entry. Its `responseStart` marks the first byte, `domInteractive` marks the end of parsing, and `domContentLoadedEventEnd` and `loadEventEnd` mark the later milestones. Compare these values to see where the time goes between network and render.

```javascript
const [nav] = performance.getEntriesByType("navigation");

console.log({
  ttfb: Math.round(nav.responseStart),
  domInteractive: Math.round(nav.domInteractive),
  domContentLoaded: Math.round(nav.domContentLoadedEventEnd),
  load: Math.round(nav.loadEventEnd),
});
```

## 129: What does a service worker change in the critical path?

A service worker can answer navigations from a cache, so the HTML and critical CSS come from local storage and skip the network. Navigation preload lets the browser start the network request for the page in parallel with the service worker startup. Enable it with `registration.navigationPreload.enable()` in the activate step.

```javascript
// In the service worker file
self.addEventListener("activate", (event) => {
  event.waitUntil(self.registration.navigationPreload.enable());
});
```

## 130: How does the back-forward cache help the critical path?

The back-forward cache keeps a whole page in memory when the user navigates away, so a back or forward navigation restores it without parsing or rendering from scratch. The page is restored with its scroll position and state. Avoid `unload` handlers and open connections that block eligibility, because they can stop a page from being cached.

## 131: How does TLS and TCP setup affect preconnect?

A new connection needs a TCP handshake and a TLS handshake, which can add several round trips on high-latency networks. Preconnect pays those costs early, so the first request to that origin starts with a connection already open. TLS 1.3 reduces the handshake to one round trip, which makes preconnect cheaper than before.

## 132: Why can too many preconnect hints hurt performance?

Each preconnect opens sockets that use bandwidth and CPU, and unused connections waste them. Browsers also limit the number of sockets per origin and overall. Limit preconnect to the two or three origins that serve the LCP image, fonts and the critical API.

## 133: How does Vary affect caching of critical resources?

`Vary` tells caches which request headers changed the response, such as `Accept` for image format or `Accept-Encoding` for compression. A missing `Vary` can cause a cache to serve the wrong format to a client. Set it on any response that differs by header value, and keep the list short so the cache hit rate stays high.

## 134: How does a strict Content Security Policy affect inline critical CSS?

Inline `style` elements must pass the `style-src` directive, usually with a nonce or a hash. The server can add a nonce for each response, and the template uses it on the inline style. A hash is simpler for static CSS, because the value does not change until the CSS changes.

```javascript
import { randomBytes } from "node:crypto";

export function render(criticalCss) {
  const nonce = randomBytes(16).toString("base64");
  return {
    header: `default-src 'self'; style-src 'self' 'nonce-${nonce}'`,
    html: `<style nonce="${nonce}">${criticalCss}</style>`,
  };
}
```

## 135: How do you schedule long work after the first paint?

Split long work into chunks and yield to the browser between them. `scheduler.yield()` lets the main thread handle input before the rest of the task continues, and it is available in Chrome and Edge. Use `setTimeout` as a fallback in browsers without it.

```javascript
async function processItems(items) {
  for (const item of items) {
    handle(item);
    if ("scheduler" in window) {
      await scheduler.yield();
    } else {
      await new Promise((resolve) => setTimeout(resolve, 0));
    }
  }
}

function handle(item) {
  // Work for one item goes here.
}
```

## 136: How do you handle a hero video on the critical path?

Use a poster image that is the LCP candidate, and keep the video itself lazy. The `poster` attribute on `video` is painted as the initial frame, so it counts for LCP. Set `preload="none"` or `preload="metadata"` on the video so the browser does not download the whole file early.

```html
<video
  poster="/hero.avif"
  preload="none"
  muted
  playsinline
  width="1280"
  height="720"
>
  <source src="/hero.mp4" type="video/mp4" />
</video>
```

## 137: Why does a slow third-party tag affect LCP even when it is deferred?

A deferred script still runs on the main thread, and it can delay paints or the work that puts the LCP element on screen. It also competes for bandwidth and sockets with the LCP image. Load the tag after the LCP event, or move it to a worker, so it does not share the first render's time.

## 138: How do you check if an element is the LCP element in code?

Read the `element` property of the last `largest-contentful-paint` entry. It gives the DOM node that the browser chose. Compare it with the element you expect, because lazy loading, animations and late styles can change the candidate.

```javascript
new PerformanceObserver((list) => {
  const entries = list.getEntries();
  const last = entries[entries.length - 1];
  console.log(
    "LCP element:",
    last.element?.tagName,
    Math.round(last.startTime),
  );
}).observe({ type: "largest-contentful-paint", buffered: true });
```

## 139: How do you read the trace for a long layout in DevTools?

Record the page, find the Layout event, and open the Call Tree or Bottom-Up tab to see which code forced it. Check the Layout event's details for the number of nodes laid out and whether it was forced by a read after a write. Fix the write pattern first, then remove unnecessary style changes.

## 140: How do you save and share a performance trace?

In the Performance panel, use the save profile option to download the trace as a JSON file. You can open that file again in DevTools or in Perfetto, which accepts Chrome trace format. Share the file with teammates when a bug only shows in a specific session.

## 141: Why do CSS custom properties affect style recalculation?

A change to a custom property on a high node can cause style recalculation for every descendant that uses it. The cost depends on how many elements read the property and how often it changes. Put frequently changed values on a small container, or update a class instead.

## 142: How does @layer change the cost of style calculation?

Cascade layers change the order in which rules win, but they do not add much cost to the style pass by themselves. The main cost comes from selector matching, so flat selectors inside well-named layers are the practical gain. Use layers to control the cascade for large codebases, and measure before claiming a speed gain.

## 143: What happens to the critical path when a page uses a large image sprite sheet?

A sprite sheet is one large image that must download before any icon in it can paint. It can become the LCP element or delay one, and a large file blocks its icons from showing. Use SVG for icons or split the sprite into smaller sheets for the above-the-fold set.

## 144: How do you handle image LCP with a background image in CSS?

A background image is discovered only after the browser parses the stylesheet and matches the element. It is not known to the preload scanner unless you add a preload link. Use an `img` element for the LCP image when possible, or preload the URL with `fetchpriority="high"`.

```html
<link rel="preload" as="image" href="/hero-bg.avif" fetchpriority="high" />
```

## 145: What is a good strategy for prioritizing several images on one page?

Mark the LCP image with `fetchpriority="high"` and leave other above-the-fold images at the default. Set `loading="lazy"` and `fetchpriority="low"` on images further down. Serve small sizes with `srcset` so the total bytes in the first screen stay low.

## 146: How do you diagnose a page where TTFB is fine but LCP is four seconds?

Start with LCP attribution to see which part is slow. If resource load delay is high, the browser found the image late, so add a preload or move it into HTML. If element render delay is high, check long tasks and render-blocking CSS that block the paint.

## 147: How would you debug a preload that is downloaded twice?

Open the Network panel and check the request for the same URL. Common causes are a missing `crossorigin` on a font preload, a different `imagesrcset` or `imagesizes` from the `img`, and an Early Hints `Link` that differs from the HTML tag. Make the URL, `as`, `type` and `crossorigin` match in every place the resource is declared.

## 148: How would you diagnose an e-commerce page with fast FCP and slow LCP?

Check whether the LCP element is a product image inside a lazy-loaded carousel. If so, the image starts loading late because the carousel was hidden, so remove lazy loading for the first slide and set `fetchpriority="high"`. Then check that the carousel's JavaScript does not delay the first paint.

## 149: How would you plan the critical CSS for a large marketing site?

Group pages by template, extract critical CSS per template at the common viewport sizes, and inline it in the HTML. Keep the rest in per-section stylesheets that are cacheable and loaded without blocking. Run the extraction in CI, and check the inline size budget on each build.

## 150: How would you set a critical rendering path budget for a dashboard?

Set targets for TTFB, FCP and LCP at the 75th percentile, and a size limit for the inlined CSS and the blocking JavaScript on the first screen. Add preloads for the main data request, the hero chart image or font, and use streaming SSR so the shell arrives early. Track the budget with real user data, and fail the build when a change pushes a page over the limit.
