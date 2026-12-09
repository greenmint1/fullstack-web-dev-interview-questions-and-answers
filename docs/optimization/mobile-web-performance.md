# Mobile Web Performance Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers describe browser behavior as of late 2026 and point out where Chromium, WebKit (Safari and every iOS browser) and Firefox differ. Code examples use HTML, CSS, JavaScript and Node.js.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What makes mobile web performance different from desktop performance?](#1-what-makes-mobile-web-performance-different-from-desktop-performance)
- [2: Why should you test on real phones and not only on a desktop browser with a narrow window?](#2-why-should-you-test-on-real-phones-and-not-only-on-a-desktop-browser-with-a-narrow-window)
- [3: What does the viewport meta tag do?](#3-what-does-the-viewport-meta-tag-do)
- [4: How does a missing viewport tag hurt performance?](#4-how-does-a-missing-viewport-tag-hurt-performance)
- [5: What was the 300 ms click delay on mobile?](#5-what-was-the-300-ms-click-delay-on-mobile)
- [6: What is CPU throttling in Chrome DevTools?](#6-what-is-cpu-throttling-in-chrome-devtools)
- [7: How do you simulate a slow network in Chrome DevTools?](#7-how-do-you-simulate-a-slow-network-in-chrome-devtools)
- [8: What does Lighthouse do in mobile mode?](#8-what-does-lighthouse-do-in-mobile-mode)
- [9: What is the difference between lab data and field data?](#9-what-is-the-difference-between-lab-data-and-field-data)
- [10: What is Core Web Vitals and which metrics are included?](#10-what-is-core-web-vitals-and-which-metrics-are-included)
- [11: What is Interaction to Next Paint (INP)?](#11-what-is-interaction-to-next-paint-inp)
- [12: Why does INP matter more on mobile?](#12-why-does-inp-matter-more-on-mobile)
- [13: What is the main thread and why does it matter on mobile?](#13-what-is-the-main-thread-and-why-does-it-matter-on-mobile)
- [14: What is a long task?](#14-what-is-a-long-task)
- [15: What does the CSS touch-action property do?](#15-what-does-the-css-touch-action-property-do)
- [16: What is overscroll-behavior and when do you use it?](#16-what-is-overscroll-behavior-and-when-do-you-use-it)
- [17: What is a passive event listener?](#17-what-is-a-passive-event-listener)
- [18: Why do passive listeners matter for scroll performance?](#18-why-do-passive-listeners-matter-for-scroll-performance)
- [19: Which touch events do browsers treat as passive by default?](#19-which-touch-events-do-browsers-treat-as-passive-by-default)
- [20: What is the difference between touch events and pointer events?](#20-what-is-the-difference-between-touch-events-and-pointer-events)
- [21: What is the device pixel ratio?](#21-what-is-the-device-pixel-ratio)
- [22: What is responsive image markup?](#22-what-is-responsive-image-markup)
- [23: What does the sizes attribute do?](#23-what-does-the-sizes-attribute-do)
- [24: What does loading="lazy" do on an image?](#24-what-does-loadinglazy-do-on-an-image)
- [25: What does decoding="async" do?](#25-what-does-decodingasync-do)
- [26: What is fetchpriority and when do you use it?](#26-what-is-fetchpriority-and-when-do-you-use-it)
- [27: What does a picture element do?](#27-what-does-a-picture-element-do)
- [28: What is the Network Information API?](#28-what-is-the-network-information-api)
- [29: What are the limits of effectiveType?](#29-what-are-the-limits-of-effectivetype)
- [30: What is Save-Data?](#30-what-is-save-data)
- [31: How does a Node.js server read the Save-Data header?](#31-how-does-a-nodejs-server-read-the-save-data-header)
- [32: What does prefers-reduced-motion do for mobile performance?](#32-what-does-prefers-reduced-motion-do-for-mobile-performance)
- [33: Why should you animate transform and opacity instead of layout properties?](#33-why-should-you-animate-transform-and-opacity-instead-of-layout-properties)
- [34: What is a Service Worker?](#34-what-is-a-service-worker)
- [35: What is a Progressive Web App (PWA)?](#35-what-is-a-progressive-web-app-pwa)
- [36: What does a web app manifest contain?](#36-what-does-a-web-app-manifest-contain)
- [37: What is the navigator.deviceMemory value?](#37-what-is-the-navigatordevicememory-value)
- [38: What is navigator.hardwareConcurrency?](#38-what-is-navigatorhardwareconcurrency)
- [39: Why does JavaScript cost more on a low-end Android phone?](#39-why-does-javascript-cost-more-on-a-low-end-android-phone)
- [40: What is layout shift on mobile and why does it happen?](#40-what-is-layout-shift-on-mobile-and-why-does-it-happen)
- [41: Why should you set width and height on images?](#41-why-should-you-set-width-and-height-on-images)
- [42: What does font-display do?](#42-what-does-font-display-do)
- [43: What is preconnect?](#43-what-is-preconnect)
- [44: What is a preload hint?](#44-what-is-a-preload-hint)
- [45: What is the Long Animation Frame (LoAF) API?](#45-what-is-the-long-animation-frame-loaf-api)
- [46: What is a scroll event handler, and why should you avoid heavy work in it?](#46-what-is-a-scroll-event-handler-and-why-should-you-avoid-heavy-work-in-it)
- [47: What is an IntersectionObserver?](#47-what-is-an-intersectionobserver)
- [48: What does the hover media feature tell you?](#48-what-does-the-hover-media-feature-tell-you)
- [49: What is a touch target and how big should it be?](#49-what-is-a-touch-target-and-how-big-should-it-be)
- [50: Why does TTFB matter more on cellular networks?](#50-why-does-ttfb-matter-more-on-cellular-networks)

### Moderate Questions (51-100)

- [51: How do you write a responsive image that works well on a 390 px wide phone and a 1440 px desktop?](#51-how-do-you-write-a-responsive-image-that-works-well-on-a-390-px-wide-phone-and-a-1440-px-desktop)
- [52: How do you write a sizes attribute that matches the CSS?](#52-how-do-you-write-a-sizes-attribute-that-matches-the-css)
- [53: How do you serve AVIF and WebP with a fallback?](#53-how-do-you-serve-avif-and-webp-with-a-fallback)
- [54: How do you add a passive touch listener that also works in older browsers?](#54-how-do-you-add-a-passive-touch-listener-that-also-works-in-older-browsers)
- [55: When would you need a non-passive touch listener?](#55-when-would-you-need-a-non-passive-touch-listener)
- [56: How do you measure INP in production with the web-vitals library?](#56-how-do-you-measure-inp-in-production-with-the-web-vitals-library)
- [57: How do you observe slow interactions with the Event Timing API?](#57-how-do-you-observe-slow-interactions-with-the-event-timing-api)
- [58: What are the three parts of input delay that make up INP?](#58-what-are-the-three-parts-of-input-delay-that-make-up-inp)
- [59: How do you reduce processing time in a click handler?](#59-how-do-you-reduce-processing-time-in-a-click-handler)
- [60: What is the difference between debounce and throttle for touch input?](#60-what-is-the-difference-between-debounce-and-throttle-for-touch-input)
- [61: What is scheduler.yield() and how do you use it?](#61-what-is-scheduleryield-and-how-do-you-use-it)
- [62: How does route-based code splitting help mobile performance?](#62-how-does-route-based-code-splitting-help-mobile-performance)
- [63: How do you keep third-party scripts from hurting INP?](#63-how-do-you-keep-third-party-scripts-from-hurting-inp)
- [64: What is the facade pattern for embedded video?](#64-what-is-the-facade-pattern-for-embedded-video)
- [65: How does a Node.js server use Client Hints to pick images?](#65-how-does-a-nodejs-server-use-client-hints-to-pick-images)
- [66: Why must you send a Vary header with Client Hints or Save-Data?](#66-why-must-you-send-a-vary-header-with-client-hints-or-save-data)
- [67: How does Brotli compression help mobile users?](#67-how-does-brotli-compression-help-mobile-users)
- [68: How should you set cache headers for hashed build assets on mobile?](#68-how-should-you-set-cache-headers-for-hashed-build-assets-on-mobile)
- [69: How do you pick a caching strategy for a Service Worker?](#69-how-do-you-pick-a-caching-strategy-for-a-service-worker)
- [70: How do you add an offline fallback page with a Service Worker?](#70-how-do-you-add-an-offline-fallback-page-with-a-service-worker)
- [71: What is Background Sync and what are its limits on mobile?](#71-what-is-background-sync-and-what-are-its-limits-on-mobile)
- [72: How does the beforeinstallprompt event work?](#72-how-does-the-beforeinstallprompt-event-work)
- [73: What is the iOS Safari 100vh problem and how do you fix it?](#73-what-is-the-ios-safari-100vh-problem-and-how-do-you-fix-it)
- [74: Why does an input field zoom in on iOS Safari?](#74-why-does-an-input-field-zoom-in-on-ios-safari)
- [75: What is the visualViewport API and why does it matter on mobile?](#75-what-is-the-visualviewport-api-and-why-does-it-matter-on-mobile)
- [76: How does the interactive-widget viewport value help with the keyboard?](#76-how-does-the-interactive-widget-viewport-value-help-with-the-keyboard)
- [77: What is bfcache and how does it help mobile navigation?](#77-what-is-bfcache-and-how-does-it-help-mobile-navigation)
- [78: How do you make a page eligible for bfcache?](#78-how-do-you-make-a-page-eligible-for-bfcache)
- [79: Why should you pause timers when the page is hidden?](#79-why-should-you-pause-timers-when-the-page-is-hidden)
- [80: What is the Battery Status API and how reliable is it?](#80-what-is-the-battery-status-api-and-how-reliable-is-it)
- [81: How does the Wake Lock API affect battery life?](#81-how-does-the-wake-lock-api-affect-battery-life)
- [82: How does the device class affect your RUM segments?](#82-how-does-the-device-class-affect-your-rum-segments)
- [83: How do you send RUM data reliably when the user leaves a page?](#83-how-do-you-send-rum-data-reliably-when-the-user-leaves-a-page)
- [84: How do you receive RUM beacons in a Node.js server?](#84-how-do-you-receive-rum-beacons-in-a-nodejs-server)
- [85: What is the Chrome UX Report (CrUX) and how do you use it?](#85-what-is-the-chrome-ux-report-crux-and-how-do-you-use-it)
- [86: How do you set a performance budget for mobile?](#86-how-do-you-set-a-performance-budget-for-mobile)
- [87: How do you run Lighthouse with a mobile profile in CI?](#87-how-do-you-run-lighthouse-with-a-mobile-profile-in-ci)
- [88: How do you calibrate DevTools CPU throttling against a real phone?](#88-how-do-you-calibrate-devtools-cpu-throttling-against-a-real-phone)
- [89: Why do font files cost so much on mobile?](#89-why-do-font-files-cost-so-much-on-mobile)
- [90: How do you subset a font for a faster mobile load?](#90-how-do-you-subset-a-font-for-a-faster-mobile-load)
- [91: What is content-visibility and how does it help long mobile pages?](#91-what-is-content-visibility-and-how-does-it-help-long-mobile-pages)
- [92: What does the CSS contain property do?](#92-what-does-the-css-contain-property-do)
- [93: Why should you avoid hover-only menus on mobile?](#93-why-should-you-avoid-hover-only-menus-on-mobile)
- [94: How do you keep the main thread free while a user types into a search box?](#94-how-do-you-keep-the-main-thread-free-while-a-user-types-into-a-search-box)
- [95: What do the inputmode and type attributes change on mobile?](#95-what-do-the-inputmode-and-type-attributes-change-on-mobile)
- [96: How does a single page app affect mobile first load?](#96-how-does-a-single-page-app-affect-mobile-first-load)
- [97: What is hydration and why is it expensive on mobile?](#97-what-is-hydration-and-why-is-it-expensive-on-mobile)
- [98: How does lazy hydration reduce INP?](#98-how-does-lazy-hydration-reduce-inp)
- [99: How do you avoid layout thrashing in mobile scroll code?](#99-how-do-you-avoid-layout-thrashing-in-mobile-scroll-code)
- [100: How do you set a mobile performance goal for a team?](#100-how-do-you-set-a-mobile-performance-goal-for-a-team)

### Advanced Questions (101-150)

- [101: How do you break down an INP regression into causes?](#101-how-do-you-break-down-an-inp-regression-into-causes)
- [102: How do you find which script blocks taps on a low-end Android phone?](#102-how-do-you-find-which-script-blocks-taps-on-a-low-end-android-phone)
- [103: When would you move work into a Web Worker on mobile?](#103-when-would-you-move-work-into-a-web-worker-on-mobile)
- [104: How do you use useTransition in React to keep input responsive?](#104-how-do-you-use-usetransition-in-react-to-keep-input-responsive)
- [105: How does streaming SSR help TTFB and first paint on slow mobile networks?](#105-how-does-streaming-ssr-help-ttfb-and-first-paint-on-slow-mobile-networks)
- [106: How do you choose between an edge render and an origin render for mobile users?](#106-how-do-you-choose-between-an-edge-render-and-an-origin-render-for-mobile-users)
- [107: What does a 103 Early Hints response do?](#107-what-does-a-103-early-hints-response-do)
- [108: Why does HTTP/3 help on mobile networks?](#108-why-does-http3-help-on-mobile-networks)
- [109: How does TCP slow start affect the first response on mobile?](#109-how-does-tcp-slow-start-affect-the-first-response-on-mobile)
- [110: What is the inlining budget for critical CSS?](#110-what-is-the-inlining-budget-for-critical-css)
- [111: How do you handle a large image pipeline without exhausting mobile memory?](#111-how-do-you-handle-a-large-image-pipeline-without-exhausting-mobile-memory)
- [112: Why can AVIF hurt on very low-end devices?](#112-why-can-avif-hurt-on-very-low-end-devices)
- [113: How do you deliver video on mobile without wasting data?](#113-how-do-you-deliver-video-on-mobile-without-wasting-data)
- [114: How do you stop font swapping from causing layout shift?](#114-how-do-you-stop-font-swapping-from-causing-layout-shift)
- [115: How do you virtualize a long list on mobile?](#115-how-do-you-virtualize-a-long-list-on-mobile)
- [116: How do CSS scroll-driven animations help on mobile?](#116-how-do-css-scroll-driven-animations-help-on-mobile)
- [117: What is the difference between an overscroll bounce and scroll chaining on iOS?](#117-what-is-the-difference-between-an-overscroll-bounce-and-scroll-chaining-on-ios)
- [118: How do you stop body scroll behind a mobile modal?](#118-how-do-you-stop-body-scroll-behind-a-mobile-modal)
- [119: What does pointercancel tell you about a gesture?](#119-what-does-pointercancel-tell-you-about-a-gesture)
- [120: How do you handle a memory-heavy page on a phone that is tight on RAM?](#120-how-do-you-handle-a-memory-heavy-page-on-a-phone-that-is-tight-on-ram)
- [121: What is measureUserAgentSpecificMemory and when can you use it?](#121-what-is-measureuseragentspecificmemory-and-when-can-you-use-it)
- [122: How do you find a memory leak in a mobile web app?](#122-how-do-you-find-a-memory-leak-in-a-mobile-web-app)
- [123: How do you clean up listeners in a component that unmounts?](#123-how-do-you-clean-up-listeners-in-a-component-that-unmounts)
- [124: What is the Page Lifecycle freeze event?](#124-what-is-the-page-lifecycle-freeze-event)
- [125: What is navigator.storage.persist and why would you call it on mobile?](#125-what-is-navigatorstoragepersist-and-why-would-you-call-it-on-mobile)
- [126: What are the storage limits for a Service Worker cache on iOS?](#126-what-are-the-storage-limits-for-a-service-worker-cache-on-ios)
- [127: How do you check storage use and quota in code?](#127-how-do-you-check-storage-use-and-quota-in-code)
- [128: How do you handle offline writes safely?](#128-how-do-you-handle-offline-writes-safely)
- [129: How do you keep a Service Worker update from breaking a mobile session?](#129-how-do-you-keep-a-service-worker-update-from-breaking-a-mobile-session)
- [130: What does the Vary header do for HTML served to mobile and desktop?](#130-what-does-the-vary-header-do-for-html-served-to-mobile-and-desktop)
- [131: How do you detect a mobile device in a Node.js server?](#131-how-do-you-detect-a-mobile-device-in-a-nodejs-server)
- [132: Why should the server return smaller JSON to mobile clients?](#132-why-should-the-server-return-smaller-json-to-mobile-clients)
- [133: How do you paginate an API for a mobile infinite scroll?](#133-how-do-you-paginate-an-api-for-a-mobile-infinite-scroll)
- [134: How do you cache an API response on the client for mobile?](#134-how-do-you-cache-an-api-response-on-the-client-for-mobile)
- [135: What is stale-while-revalidate in the HTTP Cache-Control header?](#135-what-is-stale-while-revalidate-in-the-http-cache-control-header)
- [136: What is the difference between a service worker cache and the HTTP cache?](#136-what-is-the-difference-between-a-service-worker-cache-and-the-http-cache)
- [137: How do you use the Network Information API safely for adaptive loading?](#137-how-do-you-use-the-network-information-api-safely-for-adaptive-loading)
- [138: How do you adapt to a slow network in Node.js without client APIs?](#138-how-do-you-adapt-to-a-slow-network-in-nodejs-without-client-apis)
- [139: What is a throughput test for adaptive loading?](#139-what-is-a-throughput-test-for-adaptive-loading)
- [140: How do you pick a loading strategy for third-party analytics on mobile?](#140-how-do-you-pick-a-loading-strategy-for-third-party-analytics-on-mobile)
- [141: What is a long task budget for a mobile page?](#141-what-is-a-long-task-budget-for-a-mobile-page)
- [142: How do you test INP on a page with many interactions?](#142-how-do-you-test-inp-on-a-page-with-many-interactions)
- [143: How do you measure scroll jank on a real device?](#143-how-do-you-measure-scroll-jank-on-a-real-device)
- [144: Why is Playwright useful for mobile performance tests?](#144-why-is-playwright-useful-for-mobile-performance-tests)
- [145: How do you measure an iOS Safari page without a Mac?](#145-how-do-you-measure-an-ios-safari-page-without-a-mac)
- [146: What is a WebGL context loss on mobile and how do you handle it?](#146-what-is-a-webgl-context-loss-on-mobile-and-how-do-you-handle-it)
- [147: Why is backdrop-filter costly on mobile?](#147-why-is-backdrop-filter-costly-on-mobile)
- [148: How do you avoid forced reflow when reading sizes during a scroll?](#148-how-do-you-avoid-forced-reflow-when-reading-sizes-during-a-scroll)
- [149: What is the Speculation Rules API and how does it affect mobile performance?](#149-what-is-the-speculation-rules-api-and-how-does-it-affect-mobile-performance)
- [150: How do you build a mobile performance program that lasts past one release?](#150-how-do-you-build-a-mobile-performance-program-that-lasts-past-one-release)

---

# Easy Questions (1-50)

## 1: What makes mobile web performance different from desktop performance?

Mobile devices have slower CPUs, less memory, and often less stable networks with higher latency. The screen is smaller, input comes from touch instead of a mouse, and the device runs on a battery that heat and background work can drain. A page that feels fine on a laptop on office Wi-Fi can feel slow on a mid-range phone on a crowded cellular connection.

## 2: Why should you test on real phones and not only on a desktop browser with a narrow window?

A narrow desktop window changes the layout but keeps the desktop CPU, the desktop GPU, and the fast network. Real phones show the cost of JavaScript parsing, thermal throttling, and touch timing. Emulators help with layout and quick checks, but final decisions about speed should come from real low-end and mid-range devices.

## 3: What does the viewport meta tag do?

The viewport meta tag tells a mobile browser how wide to make the layout. Without it, many mobile browsers render the page at a desktop width of about 980 CSS pixels and scale it down. The usual setting is shown below.

```html
<meta name="viewport" content="width=device-width, initial-scale=1" />
```

## 4: How does a missing viewport tag hurt performance?

The browser lays out a wide page, then shrinks it to fit the screen. The layout, text shaping, and image selection all happen at the wrong size, so the browser does extra work and often downloads larger images. Users also have to zoom and pan, which adds more interactions to a page that already feels slow.

## 5: What was the 300 ms click delay on mobile?

Older mobile browsers waited about 300 ms after a tap to see whether the user was starting a double-tap zoom. That delay made taps feel sluggish. Pages that set `width=device-width` no longer get the delay in modern browsers, and the CSS value `touch-action: manipulation` was a legacy way to turn it off on older engines.

## 6: What is CPU throttling in Chrome DevTools?

CPU throttling slows down the main thread by a factor you choose, such as 4x or 6x, so a fast laptop behaves a bit more like a mid-range phone. You set it in the Performance panel or the Sensors panel. It is a rough model. It does not match the real chip, memory limits, or thermal behavior, so treat it as a starting point and not as proof.

## 7: How do you simulate a slow network in Chrome DevTools?

Open the Network panel and pick a throttling preset such as Slow 4G or Fast 3G from the throttling dropdown. You can also create a custom profile with download speed, upload speed, and latency. This changes the timing of requests in the page, which helps you see the effect of many small requests or large bundles.

## 8: What does Lighthouse do in mobile mode?

Lighthouse in mobile mode uses a mobile form factor, a mobile user agent, and a simulated slow network and CPU profile by default. It runs a lab test on one page load. The results are useful for finding issues and tracking regressions, but they are not the same as what real users see across many devices.

## 9: What is the difference between lab data and field data?

Lab data comes from a controlled test, such as Lighthouse or WebPageTest, run on one device profile and network profile. Field data, also called real user monitoring (RUM), comes from actual visitors on their own devices and networks. Lab data helps you debug, and field data tells you whether users are actually having a slow experience.

## 10: What is Core Web Vitals and which metrics are included?

Core Web Vitals are three user-centered metrics published by Google: Largest Contentful Paint (LCP) for loading, Interaction to Next Paint (INP) for responsiveness, and Cumulative Layout Shift (CLS) for visual stability. Google evaluates them at the 75th percentile of page views. They are useful on mobile because slow CPUs and slow networks make these problems more visible.

## 11: What is Interaction to Next Paint (INP)?

INP measures the time from a user interaction, such as a tap, click, or key press, to the next frame the browser paints after handling it. It looks at the worst interaction on the page, with a small allowance for very long pages with many interactions. A good INP is 200 ms or less at the 75th percentile. INP replaced First Input Delay (FID) as a Core Web Vital in March 2024.

## 12: Why does INP matter more on mobile?

Event handlers and rendering compete for a slower main thread on mobile. A click handler that takes 50 ms on a laptop can take several hundred milliseconds on a low-end Android phone. The gap between tap and visible change grows, and users notice it as lag.

## 13: What is the main thread and why does it matter on mobile?

The main thread runs JavaScript, style calculation, layout, and most of the work that turns code into pixels. On mobile, a busy main thread blocks taps, scrolls, and animations at the same time. Keeping it free is the main goal for responsiveness on slow devices.

## 14: What is a long task?

A long task is any block of main-thread work longer than 50 ms. Long tasks delay input handling and make a page feel frozen. You can observe them with the `longtask` entry type of the Performance Observer API, which is supported in Chromium.

```js
const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log("Long task", Math.round(entry.duration), "ms");
  }
});
observer.observe({ type: "longtask", buffered: true });
```

## 15: What does the CSS touch-action property do?

`touch-action` tells the browser which touch gestures it may handle itself, such as panning or pinch zoom. A value of `manipulation` allows panning and pinch zoom but turns off double-tap zoom, which removes the old tap delay. Setting `touch-action: none` on a canvas or a drag handle lets your own JavaScript receive every pointer move.

```css
.drag-handle {
  touch-action: none;
}

.button {
  touch-action: manipulation;
}
```

## 16: What is overscroll-behavior and when do you use it?

`overscroll-behavior` controls what happens when a user scrolls past the edge of a scroll container. Setting it to `contain` stops the scroll from chaining to the parent or to the page. It is useful for modals, side panels, and chat lists on mobile, where pulling past the end can trigger a page bounce or a pull-to-refresh that the app does not want.

```css
.chat-list {
  overflow-y: auto;
  overscroll-behavior: contain;
}
```

## 17: What is a passive event listener?

A passive listener is one that promises not to call `event.preventDefault()`. The browser can start scrolling right away without waiting for your JavaScript to finish. You opt in with the `passive` option when adding the listener.

```js
element.addEventListener("touchmove", onMove, { passive: true });
```

## 18: Why do passive listeners matter for scroll performance?

Without a passive flag, the browser has to wait for a `touchmove` handler to run before it knows whether to scroll. That wait can cause scroll jank, especially when the handler is slow. A passive listener lets the browser scroll immediately, and the handler only observes the gesture.

## 19: Which touch events do browsers treat as passive by default?

Chromium treats `touchstart` and `touchmove` as passive by default when they are added to the `window`, `document`, or `body` targets, unless you say otherwise. Other targets still default to non-passive. Safari and Firefox have followed similar defaults in recent versions, but you should always set the option yourself so your intent is clear.

## 20: What is the difference between touch events and pointer events?

Touch events are specific to touch screens. Pointer events cover mouse, pen, and touch with one API, using `pointerdown`, `pointermove`, `pointerup`, and `pointercancel`. Pointer events are the better default for new code. Use `pointercancel` to handle cases where the browser takes over a gesture, such as a pan.

## 21: What is the device pixel ratio?

The device pixel ratio (DPR) is the number of physical device pixels for each CSS pixel. A phone with a DPR of 3 has three physical pixels in each CSS pixel along each axis. You read it with `window.devicePixelRatio`. High DPR screens need sharper images, which means larger files unless you serve the right size.

## 22: What is responsive image markup?

Responsive images let the browser pick the best file for the screen, DPR, and layout width. You describe the candidate files with `srcset` and tell the browser how wide the image will display with `sizes`. This avoids sending a desktop-sized image to a small phone.

```html
<img
  src="hero-800.jpg"
  srcset="hero-400.jpg 400w, hero-800.jpg 800w, hero-1600.jpg 1600w"
  sizes="(max-width: 600px) 100vw, 50vw"
  width="1600"
  height="900"
  alt="A mountain lake at dawn"
/>
```

## 23: What does the sizes attribute do?

The `sizes` attribute gives the browser the displayed width of the image before the CSS loads. The browser combines it with the DPR to choose the right candidate from `srcset`. If `sizes` is wrong or missing, the browser may download a file that is far larger than needed.

## 24: What does loading="lazy" do on an image?

`loading="lazy"` tells the browser to defer loading an image until it is near the viewport. This saves bandwidth and early main-thread work on mobile. Do not use it on the hero image or other images that appear above the fold, because it delays the largest paint.

## 25: What does decoding="async" do?

`decoding="async"` lets the browser decode an image off the main thread where possible, so decoding does not block rendering. It is a hint, and browsers may still decode synchronously. It helps most with large photos on a slow phone.

## 26: What is fetchpriority and when do you use it?

`fetchpriority` is an attribute that raises or lowers the priority of a request, such as an image or script. Setting `fetchpriority="high"` on the LCP image often helps it load sooner. Use it on one or two critical resources, because overusing it removes the benefit.

```html
<img
  src="hero.jpg"
  fetchpriority="high"
  width="1200"
  height="630"
  alt="Product photo"
/>
```

## 27: What does a picture element do?

The `<picture>` element lets you choose between sources by format or by layout. The browser takes the first `<source>` it supports and falls back to the `<img>`. It is the standard way to serve AVIF or WebP with a JPEG fallback, or to swap a crop for a narrow screen.

```html
<picture>
  <source type="image/avif" srcset="photo.avif" />
  <source type="image/webp" srcset="photo.webp" />
  <img src="photo.jpg" width="800" height="600" alt="Two people at a desk" />
</picture>
```

## 28: What is the Network Information API?

The Network Information API exposes `navigator.connection`, with fields such as `effectiveType`, `downlink`, `rtt`, and `saveData`. It is available in Chromium-based browsers and on Android WebView. Safari and Firefox do not support it, so any code that uses it must handle its absence.

## 29: What are the limits of effectiveType?

`effectiveType` reports a bucket such as `4g` or `3g`, based on recent network measurements. It is an estimate, not a live speed test, and it can be wrong on Wi-Fi or on a congested cell tower. Use it to choose a lighter experience, not to make decisions that break the page.

```js
const conn = navigator.connection;
const lowData =
  conn?.saveData || ["slow-2g", "2g", "3g"].includes(conn?.effectiveType);
```

## 30: What is Save-Data?

Save-Data is a request header and a JavaScript flag that signals the user wants reduced data usage. The header is sent as `Save-Data: on` by browsers that support it, and the JavaScript value is `navigator.connection.saveData`. Chromium on Android is the main browser that sends it. Serve smaller images, skip autoplay video, and delay non-essential scripts when it is on.

## 31: How does a Node.js server read the Save-Data header?

Node.js exposes incoming headers in lowercase on the request object. You can use the header to pick a smaller image variant or skip heavy HTML. Add `Vary: Save-Data` to the response so caches store separate copies.

```js
const http = require("node:http");

http
  .createServer((req, res) => {
    const saveData = req.headers["save-data"] === "on";
    res.setHeader("Vary", "Save-Data");
    res.setHeader("Content-Type", "text/html; charset=utf-8");
    res.end(
      saveData
        ? '<img src="/hero-small.jpg" alt="">'
        : '<img src="/hero.jpg" alt="">',
    );
  })
  .listen(3000);
```

## 32: What does prefers-reduced-motion do for mobile performance?

`prefers-reduced-motion` is a media query that reports the user's preference to reduce animation. Honoring it reduces animation work, which saves battery and avoids dropped frames on slow devices. Use it to swap large motion effects for simple fades or no motion.

```css
@media (prefers-reduced-motion: reduce) {
  .hero-video-parallax {
    transform: none;
  }
}
```

## 33: Why should you animate transform and opacity instead of layout properties?

Browsers can animate `transform` and `opacity` on the compositor thread without recalculating layout or repainting. Animating `width`, `top`, or `margin` forces layout on every frame. On a slow phone that difference decides whether an animation runs at 60 fps or stutters.

## 34: What is a Service Worker?

A Service Worker is a script that runs in the background, separate from the page, and can intercept network requests. It lets a site cache files and serve them offline or from a faster local copy. Service Workers require a secure context, which means HTTPS or `localhost`.

## 35: What is a Progressive Web App (PWA)?

A PWA is a website that uses a web app manifest, a Service Worker, and HTTPS to feel like an installed app. It can load offline, appear on the home screen, and run in its own window. On iOS, installed web apps have fewer features than on Android, and the install step is manual.

## 36: What does a web app manifest contain?

A manifest is a JSON file linked from the HTML that describes the app name, icons, start URL, display mode, and theme color. Browsers use it for install prompts and home screen icons. It does not make a site faster by itself.

```html
<link rel="manifest" href="/manifest.webmanifest" />
```

## 37: What is the navigator.deviceMemory value?

`navigator.deviceMemory` reports approximate device memory in gigabytes, rounded to values such as 0.25, 0.5, 1, 2, 4, or 8. The maximum reported value is 8. It is available in Chromium-based browsers only. Use it as a coarse device class signal, not as an exact memory size.

## 38: What is navigator.hardwareConcurrency?

`navigator.hardwareConcurrency` returns the number of logical CPU cores the browser reports. Many phones have eight cores, but the cores may be a mix of fast and slow ones, so the number does not tell you the speed. Use it to decide how many Web Workers to start, not as a performance score.

## 39: Why does JavaScript cost more on a low-end Android phone?

The phone must download, parse, compile, and run the same code, and its CPU is slower at each step. A 300 KB compressed bundle can turn into a large amount of JavaScript in memory after parsing. The total time can be several times longer on a budget device than on a laptop.

## 40: What is layout shift on mobile and why does it happen?

Layout shift happens when visible content moves after it first appears, which measures as CLS. On mobile it often comes from images without sizes, fonts that swap in with different metrics, banners that load late, and the browser address bar resizing. Reserving space for each element prevents most of it.

## 41: Why should you set width and height on images?

Setting `width` and `height` lets the browser reserve the correct box before the image loads. Modern browsers map those attributes to an aspect ratio in CSS, so the layout stays stable while the file downloads. Without them, text below the image jumps when the image arrives.

## 42: What does font-display do?

`font-display` controls what the browser shows while a web font is loading. `swap` shows fallback text right away and swaps in the web font when it arrives. `optional` skips the web font if it takes too long on a slow network. Pick the value based on how much the font affects the layout.

```css
@font-face {
  font-family: "Brand";
  src: url("/fonts/brand.woff2") format("woff2");
  font-display: swap;
}
```

## 43: What is preconnect?

`preconnect` is a resource hint that opens the DNS, TCP, and TLS connection to another origin before the browser needs it. It saves round trips when a page loads from a font host, an image CDN, or an API. On mobile, each round trip costs more, so the saving is bigger. Use it for only a few important origins.

```html
<link rel="preconnect" href="https://cdn.example.com" crossorigin />
```

## 44: What is a preload hint?

`preload` tells the browser to fetch a resource needed for the current page early, such as a font or the LCP image. Preloading resources that are not used soon wastes bandwidth on a slow connection. Always set the correct `as` value so the browser can match the request to its later use.

```html
<link
  rel="preload"
  href="/fonts/brand.woff2"
  as="font"
  type="font/woff2"
  crossorigin
/>
```

## 45: What is the Long Animation Frame (LoAF) API?

The Long Animation Frame API reports frames that take more than 50 ms and shows the scripts that caused the delay. It is available in Chromium and is useful for finding which script slows a tap or scroll. It gives more detail than a generic long task.

## 46: What is a scroll event handler, and why should you avoid heavy work in it?

A scroll handler runs as the page moves, often many times per second. If it reads layout and writes styles in the same callback, it forces extra work on each event. On a slow phone that work shows up as jank. Prefer the IntersectionObserver API for visibility checks, and batch any necessary work in `requestAnimationFrame`.

## 47: What is an IntersectionObserver?

IntersectionObserver reports when an element enters or leaves the viewport, without you polling the scroll position. Browsers run it asynchronously, so it does not block scrolling. It works well for lazy loading custom content, tracking impressions, and starting animations only when they are visible.

```js
const io = new IntersectionObserver((entries) => {
  for (const entry of entries) {
    if (entry.isIntersecting) {
      entry.target.classList.add("visible");
      io.unobserve(entry.target);
    }
  }
});
document.querySelectorAll(".reveal").forEach((el) => io.observe(el));
```

## 48: What does the hover media feature tell you?

The `hover` and `pointer` media features let CSS detect whether the primary input can hover and how precise it is. Touch-first devices report `hover: none` and `pointer: coarse`. Use these queries to size touch targets and avoid hover-only menus, instead of guessing from screen width.

```css
@media (hover: none) and (pointer: coarse) {
  .menu-button {
    min-width: 44px;
    min-height: 44px;
  }
}
```

## 49: What is a touch target and how big should it be?

A touch target is the area that responds to a tap. WCAG 2.2 level AA asks for at least 24 by 24 CSS pixels, with an exception for some inline cases. Apple's Human Interface Guidelines suggest 44 by 44 points for comfortable tapping. Bigger targets also reduce mis-taps, which means fewer repeated interactions and less wasted work.

## 50: Why does TTFB matter more on cellular networks?

Time to First Byte includes DNS, the TCP and TLS handshakes, the server work, and the trip back. On a cellular network, each round trip can take hundreds of milliseconds, so the handshakes alone can add a large delay before any HTML arrives. Reducing round trips, reusing connections, and speeding up the server all help.

---

# Moderate Questions (51-100)

## 51: How do you write a responsive image that works well on a 390 px wide phone and a 1440 px desktop?

Give the browser several widths in `srcset` and a `sizes` value that matches the CSS layout. The sizes value below says the image fills the screen on small widths and half the screen on larger ones. The browser multiplies the chosen slot by the DPR and picks the best candidate.

```html
<img
  src="card-600.jpg"
  srcset="card-300.jpg 300w, card-600.jpg 600w, card-1200.jpg 1200w"
  sizes="(max-width: 768px) 100vw, 480px"
  width="1200"
  height="800"
  alt="Ceramic mug on a wooden table"
  loading="lazy"
  decoding="async"
/>
```

## 52: How do you write a sizes attribute that matches the CSS?

Write the `sizes` value to match the rendered width at each breakpoint, not the image's natural width. If a grid shows three columns above 900 px, a column is about a third of the viewport minus gaps. Keep the `sizes` rules and the CSS media queries in sync, and check the result in the Network panel to confirm the browser picks the right file.

## 53: How do you serve AVIF and WebP with a fallback?

Use a `<picture>` element with the newest format first. Browsers that understand AVIF pick it, older ones fall back to WebP, and the last `<img>` covers everything else. Keep the same width and height on the `<img>` to avoid layout shift.

```html
<picture>
  <source
    type="image/avif"
    srcset="hero-800.avif 800w, hero-1600.avif 1600w"
    sizes="100vw"
  />
  <source
    type="image/webp"
    srcset="hero-800.webp 800w, hero-1600.webp 1600w"
    sizes="100vw"
  />
  <img
    src="hero-1600.jpg"
    width="1600"
    height="900"
    alt="Harbor at sunset"
    fetchpriority="high"
  />
</picture>
```

## 54: How do you add a passive touch listener that also works in older browsers?

Pass an options object with `passive: true`. Browsers that predate the options object read the third argument as a boolean `useCapture` flag, so the listener still runs, but it is registered in the capture phase. Use a named function so you can remove it later.

```js
function onTouchMove(event) {
  updateCarouselPosition(event.touches[0].clientX);
}

carousel.addEventListener("touchmove", onTouchMove, { passive: true });

// Later, when the carousel is destroyed:
carousel.removeEventListener("touchmove", onTouchMove);
```

## 55: When would you need a non-passive touch listener?

You need one when the handler must cancel the scroll, for example a custom drag that stops the page from moving. Set `passive: false` in that case and call `preventDefault()` only inside the gesture you own. Keep the handler small, because the browser waits for it on every move.

```js
slider.addEventListener(
  "touchmove",
  (event) => {
    if (dragging) event.preventDefault();
  },
  { passive: false },
);
```

## 56: How do you measure INP in production with the web-vitals library?

Import `onINP` from the `web-vitals` package and send the value to your analytics endpoint. The callback fires when the value is final, which is usually when the user leaves the page. Use the attribution build when you need the interaction target and the phase breakdown for debugging.

```js
import { onINP } from "web-vitals/attribution";

onINP((metric) => {
  const body = JSON.stringify({
    name: metric.name,
    value: metric.value,
    rating: metric.rating,
    target: metric.attribution?.interactionTarget,
    id: metric.id,
  });
  navigator.sendBeacon("/rum", body);
});
```

## 57: How do you observe slow interactions with the Event Timing API?

The Event Timing API reports event durations, which is the data behind INP. Use a `PerformanceObserver` with type `event` and a `durationThreshold`, which must be at least 16 ms. Each entry includes the start time, processing start, and processing end, so you can split delay from processing.

```js
const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    if (entry.interactionId) {
      console.log(entry.name, Math.round(entry.duration), "ms", entry.target);
    }
  }
});
observer.observe({ type: "event", buffered: true, durationThreshold: 16 });
```

## 58: What are the three parts of input delay that make up INP?

An interaction has input delay, which is the wait before the event handler starts, processing time, which is the handler's own run, and presentation delay, which is the time until the browser paints the result. Input delay usually comes from a busy main thread, processing comes from your handlers, and presentation delay comes from rendering work such as style and layout. Each part points to a different fix.

## 59: How do you reduce processing time in a click handler?

Do the minimum work needed to show feedback, then defer the rest. Update a loading state first, then run expensive work in a later task. Avoid reading layout and writing styles in the same handler, because that forces the browser to recalculate layout more than once.

## 60: What is the difference between debounce and throttle for touch input?

Debounce waits until input stops for a set time, which suits search boxes. Throttle runs at most once per interval, which suits drag and scroll position updates. For touch dragging, throttling to animation frames with `requestAnimationFrame` keeps the UI in sync with the display without waiting for a timer.

```js
let frameRequested = false;
let latestY = 0;

window.addEventListener(
  "scroll",
  () => {
    latestY = window.scrollY;
    if (frameRequested) return;
    frameRequested = true;
    requestAnimationFrame(() => {
      frameRequested = false;
      header.dataset.compact = String(latestY > 80);
    });
  },
  { passive: true },
);
```

## 61: What is scheduler.yield() and how do you use it?

`scheduler.yield()` returns a promise that lets the browser handle pending input and rendering before the rest of your task runs. It is available in Chromium. Use it inside long loops or between chunks of work, and fall back to a zero-delay `setTimeout` in browsers without it.

```js
const yieldToMain = () =>
  globalThis.scheduler?.yield
    ? scheduler.yield()
    : new Promise((resolve) => setTimeout(resolve, 0));

async function processRows(rows) {
  for (const row of rows) {
    renderRow(row);
    await yieldToMain();
  }
}
```

## 62: How does route-based code splitting help mobile performance?

Route-based splitting loads only the JavaScript for the current page and fetches the rest on navigation. On a slow phone, this cuts the amount of code that must be parsed and run before the page becomes interactive. Dynamic `import()` creates the split point.

```js
const routes = {
  "/checkout": () => import("./pages/checkout.js"),
  "/profile": () => import("./pages/profile.js"),
};

async function navigate(path) {
  const load = routes[path];
  if (!load) return;
  const page = await load();
  page.render(document.querySelector("main"));
}
```

## 63: How do you keep third-party scripts from hurting INP?

Load them after the page is interactive, or only when the user needs them. Each script can add long tasks and network requests on the same slow phone. Remove scripts you do not use, and set a budget for how much third-party JavaScript the page can carry.

## 64: What is the facade pattern for embedded video?

A facade shows a static preview image and a play button, then loads the real video player only after the user clicks. This avoids downloading and running a large player script on every page view. It is a common fix for YouTube and map embeds on mobile.

```html
<button
  class="video-facade"
  data-id="abc123"
  style="background-image:url(/thumbs/abc123.jpg)"
>
  Play video
</button>

<script>
  document.querySelector(".video-facade").addEventListener("click", (event) => {
    const id = event.currentTarget.dataset.id;
    const iframe = document.createElement("iframe");
    iframe.src = `https://www.youtube-nocookie.com/embed/${id}?autoplay=1`;
    iframe.allow = "autoplay; encrypted-media";
    event.currentTarget.replaceWith(iframe);
  });
</script>
```

## 65: How does a Node.js server use Client Hints to pick images?

Client Hints are request headers the browser sends when the server asks for them. Send `Accept-CH` with the hints you want, such as `Sec-CH-Viewport-Width` and `Sec-CH-DPR`, then read them on later requests. Hints are a Chromium feature, so always keep a safe default image.

```js
const http = require("node:http");

http
  .createServer((req, res) => {
    res.setHeader("Accept-CH", "Sec-CH-Viewport-Width, Sec-CH-DPR");
    res.setHeader("Vary", "Sec-CH-Viewport-Width, Sec-CH-DPR");
    const width = Number(req.headers["sec-ch-viewport-width"]) || 800;
    const dpr = Number(req.headers["sec-ch-dpr"]) || 1;
    const target = Math.min(1600, Math.round(width * dpr));
    res.setHeader("Content-Type", "text/html; charset=utf-8");
    res.end(
      `<img src="/photos/hero-${target}.jpg" alt="Hero" width="${width}">`,
    );
  })
  .listen(3000);
```

## 66: Why must you send a Vary header with Client Hints or Save-Data?

A cache stores one response per URL unless told otherwise. If the response depends on `Save-Data` or a client hint, you must list that header in `Vary`, or a CDN might serve the small image to a desktop user. Forgetting `Vary` is a common cause of wrong images in production.

## 67: How does Brotli compression help mobile users?

Brotli usually compresses text assets, such as JavaScript and CSS, smaller than gzip at similar speeds. Smaller files mean fewer round trips on a slow link and less time to decompress on the device. Serve precompressed `.br` files for static assets and compress dynamic responses on the fly.

```js
const zlib = require("node:zlib");
const fs = require("node:fs");
const http = require("node:http");

http
  .createServer((req, res) => {
    res.setHeader("Content-Encoding", "br");
    res.setHeader("Content-Type", "application/javascript");
    fs.createReadStream("dist/app.js")
      .pipe(
        zlib.createBrotliCompress({
          params: { [zlib.constants.BROTLI_PARAM_QUALITY]: 5 },
        }),
      )
      .pipe(res);
  })
  .listen(3000);
```

## 68: How should you set cache headers for hashed build assets on mobile?

Use `Cache-Control: public, max-age=31536000, immutable` for files whose names contain a content hash, such as `app.3f9a1c.js`. Browsers and CDNs can then reuse the file without asking the server again, which saves a round trip on every repeat visit. Use a short max-age or `no-cache` for the HTML so new deploys reach users quickly.

## 69: How do you pick a caching strategy for a Service Worker?

Use stale-while-revalidate for app shell files that can be a little old, cache-first for hashed assets, and network-first for data that must be fresh. Each choice trades freshness against speed on a slow connection. Keep the strategy per request type, not one global rule.

```js
self.addEventListener("fetch", (event) => {
  const url = new URL(event.request.url);
  if (url.pathname.startsWith("/assets/")) {
    event.respondWith(
      caches.match(event.request).then((hit) => hit || fetch(event.request)),
    );
  }
});
```

## 70: How do you add an offline fallback page with a Service Worker?

Cache a fallback page during install, then return it when a navigation request fails. Check that the request is a navigation so you do not replace images or API calls with HTML. This gives users a clear message instead of a browser error page on a dead connection.

```js
const OFFLINE_URL = "/offline.html";

self.addEventListener("install", (event) => {
  event.waitUntil(
    caches.open("shell-v1").then((cache) => cache.add(OFFLINE_URL)),
  );
});

self.addEventListener("fetch", (event) => {
  if (event.request.mode !== "navigate") return;
  event.respondWith(
    fetch(event.request).catch(() => caches.match(OFFLINE_URL)),
  );
});
```

## 71: What is Background Sync and what are its limits on mobile?

Background Sync lets a Service Worker retry a failed request after the connection returns, even if the page is closed. It is available in Chromium, not in Safari or Firefox. Build a fallback that retries when the page is open, and store unsent data in IndexedDB so nothing is lost.

## 72: How does the beforeinstallprompt event work?

Chromium fires `beforeinstallprompt` when the site is installable. You save the event, show your own install button, and call `prompt()` when the user clicks it. The event does not exist in Safari, so iOS users must use the Share menu to add the app to the home screen.

```js
let deferredPrompt;

window.addEventListener("beforeinstallprompt", (event) => {
  event.preventDefault();
  deferredPrompt = event;
  installButton.hidden = false;
});

installButton.addEventListener("click", async () => {
  deferredPrompt?.prompt();
  await deferredPrompt?.userChoice;
  deferredPrompt = null;
  installButton.hidden = true;
});
```

## 73: What is the iOS Safari 100vh problem and how do you fix it?

On iOS Safari, `100vh` is set to the size of the window with the toolbars hidden, so a full-height element can be taller than the visible area when the toolbars are shown. This pushes content under the bottom bar. Use the dynamic viewport units `dvh`, `svh`, or `lvh` instead, and keep a `vh` fallback for old browsers.

```css
.screen {
  height: 100vh;
  height: 100dvh;
}
```

## 74: Why does an input field zoom in on iOS Safari?

Safari zooms the page when a user focuses an input whose font size is less than 16 CSS pixels. The zoom changes the layout and can leave the page offset after the user types. Set the input font size to at least 16px, which avoids the zoom without disabling pinch zoom for the whole page.

```css
input,
select,
textarea {
  font-size: 16px;
}
```

## 75: What is the visualViewport API and why does it matter on mobile?

`window.visualViewport` describes the part of the page the user can see, which shrinks when the on-screen keyboard opens. Fixed-position bars and modals can use it to stay above the keyboard. Listen to its `resize` and `scroll` events, and avoid heavy layout work in those handlers.

```js
const vv = window.visualViewport;

vv?.addEventListener("resize", () => {
  const keyboardHeight = window.innerHeight - vv.height;
  toolbar.style.transform = `translateY(-${Math.max(0, keyboardHeight)}px)`;
});
```

## 76: How does the interactive-widget viewport value help with the keyboard?

The `interactive-widget` value in the viewport meta tag controls whether opening the on-screen keyboard resizes the layout viewport. Setting `interactive-widget=resizes-content` makes the layout shrink with the keyboard, which can reduce the need for JavaScript workarounds. Support varies, so test it on Android Chrome and Safari before relying on it.

```html
<meta
  name="viewport"
  content="width=device-width, initial-scale=1, interactive-widget=resizes-content"
/>
```

## 77: What is bfcache and how does it help mobile navigation?

The back/forward cache keeps a full page snapshot in memory, so going back restores it instantly. It is most useful on mobile, where users switch between pages often. Pages with an `unload` listener or `Cache-Control: no-store` are not eligible in many browsers, so avoid them on pages that should be cached.

## 78: How do you make a page eligible for bfcache?

Use `pagehide` or `visibilitychange` instead of `unload` to save state, and avoid `Cache-Control: no-store` on HTML that does not need it. Close open connections before the page is frozen, and test with the Chrome DevTools back/forward cache panel. Keep the page state in the DOM or the URL so a restored page is correct.

```js
window.addEventListener("pagehide", () => {
  sessionStorage.setItem("scroll", String(window.scrollY));
});
```

## 79: Why should you pause timers when the page is hidden?

Background tabs get throttled and frozen by the browser, but a page that keeps polling still wakes the CPU and radio. On a phone that drains the battery and wastes data. Listen to `visibilitychange`, stop polling when the page is hidden, and restart when it is visible.

```js
let timer = null;

function startPolling() {
  if (timer === null) timer = setInterval(fetchUpdates, 15000);
}

function stopPolling() {
  clearInterval(timer);
  timer = null;
}

document.addEventListener("visibilitychange", () => {
  document.hidden ? stopPolling() : startPolling();
});
startPolling();
```

## 80: What is the Battery Status API and how reliable is it?

The Battery Status API, through `navigator.getBattery()`, reports battery level and charging state. It is available in Chromium only, and Safari and Firefox do not support it. Browsers also limit precision to reduce fingerprinting, so do not use it for critical decisions. Treat it as an optional hint, such as lowering animation when the battery is low.

## 81: How does the Wake Lock API affect battery life?

`navigator.wakeLock.request('screen')` keeps the screen on, which keeps the display and CPU active. It is useful for recipes and maps, but it drains the battery if you forget to release it. Release the lock when the page is hidden, because the browser releases it then anyway.

```js
let wakeLock = null;

async function keepAwake() {
  if (!("wakeLock" in navigator)) return;
  wakeLock = await navigator.wakeLock.request("screen");
  wakeLock.addEventListener("release", () => (wakeLock = null));
}

function release() {
  wakeLock?.release();
  wakeLock = null;
}
```

## 82: How does the device class affect your RUM segments?

Group field data by device class, using signals such as the UA Client Hints `mobile` flag, `deviceMemory`, `hardwareConcurrency`, and viewport width. A p75 for all users hides a slow tail on low-end phones. Compare each class separately so you can see who is affected and by how much.

## 83: How do you send RUM data reliably when the user leaves a page?

Send the data from a `visibilitychange` handler with `navigator.sendBeacon`, which queues the request even as the page unloads. Do not rely on `unload`, because many mobile browsers do not run it. Keep the payload small and use a small JSON body.

```js
document.addEventListener("visibilitychange", () => {
  if (document.visibilityState !== "hidden") return;
  const payload = JSON.stringify({
    metrics: collected,
    deviceClass: getDeviceClass(),
  });
  navigator.sendBeacon(
    "/rum",
    new Blob([payload], { type: "application/json" }),
  );
});
```

## 84: How do you receive RUM beacons in a Node.js server?

Accept a POST route that parses the JSON and stores the values with the device class as a label. Respond quickly with `204 No Content` so the beacon does not hold the connection. Validate the fields, because anyone can send requests to the endpoint.

```js
const http = require("node:http");

http
  .createServer((req, res) => {
    if (req.method !== "POST" || req.url !== "/rum") {
      res.writeHead(404).end();
      return;
    }
    let body = "";
    req.on("data", (chunk) => {
      body += chunk;
      if (body.length > 10_000) req.destroy();
    });
    req.on("end", () => {
      try {
        const data = JSON.parse(body);
        console.log(data.deviceClass, data.metrics?.length ?? 0);
      } catch {
        // Ignore malformed beacons.
      }
      res.writeHead(204).end();
    });
  })
  .listen(3000);
```

## 85: What is the Chrome UX Report (CrUX) and how do you use it?

CrUX is a public dataset of field metrics from Chrome users who opted in, grouped by origin and form factor. It is a good baseline for mobile performance without adding your own RUM code. Use it through PageSpeed Insights, the CrUX API, or BigQuery, and remember it covers only Chrome users.

## 86: How do you set a performance budget for mobile?

Pick limits for the metrics that matter, such as INP under 200 ms at p75, JavaScript under a set compressed size, and LCP under 2.5 seconds on a mid-range device. Enforce the budget in CI with a tool such as Lighthouse CI or bundle size checks. Revisit the numbers when field data shows the budget is too loose or too strict.

## 87: How do you run Lighthouse with a mobile profile in CI?

Run Lighthouse with the mobile form factor and the default throttling, then assert on the metric values. Use the Node.js API so you can read the score and fail the build. Expect some variation between runs, so run several times and use the median.

```js
const lighthouse = require("lighthouse").default;
const chromeLauncher = require("chrome-launcher");

async function run(url) {
  const chrome = await chromeLauncher.launch({ chromeFlags: ["--headless"] });
  const result = await lighthouse(url, {
    port: chrome.port,
    onlyCategories: ["performance"],
    formFactor: "mobile",
    screenEmulation: {
      mobile: true,
      width: 412,
      height: 915,
      deviceScaleFactor: 2.625,
      disabled: false,
    },
  });
  await chrome.kill();
  return result.lhr.categories.performance.score * 100;
}
```

## 88: How do you calibrate DevTools CPU throttling against a real phone?

Run the same page on a real low-end phone, record the main-thread time for a known task, then pick the CPU slowdown factor that gives a similar time on the laptop. Use that factor for your local tests, and keep checking against the real device. This is more reliable than a guessed number like 4x.

## 89: Why do font files cost so much on mobile?

Each web font is a download and must be decoded before text can be drawn with it. Large families with many weights and character sets can add hundreds of kilobytes. Subset fonts to the characters you need, serve WOFF2, and load only the weights the page uses.

## 90: How do you subset a font for a faster mobile load?

Keep only the glyphs and features the page uses. Tools such as `pyftsubset` from fonttools or the `glyphhanger` CLI produce smaller WOFF2 files. Test the subset on a page with non-Latin text if your audience uses it, because missing glyphs fall back to another font.

## 91: What is content-visibility and how does it help long mobile pages?

`content-visibility: auto` lets the browser skip rendering work for off-screen sections. The browser keeps a placeholder size with `contain-intrinsic-size`, so scroll position stays stable. It is useful for long feeds and documentation pages on slow phones.

```css
.article-section {
  content-visibility: auto;
  contain-intrinsic-size: auto 600px;
}
```

## 92: What does the CSS contain property do?

`contain` tells the browser that an element's internal layout, paint, or style does not affect the rest of the page. That lets the browser limit recalculation to the element. Use `contain: layout paint` on widgets that change often, such as a counter or a live chart.

```css
.live-counter {
  contain: layout paint;
}
```

## 93: Why should you avoid hover-only menus on mobile?

Touch screens do not have a hover state in the same way a mouse does. A menu that opens on hover never opens for a touch user, and the browser may run extra work on hover emulation. Open menus on tap or focus, and use the `hover` media feature only to add extra detail on devices that support hover.

## 94: How do you keep the main thread free while a user types into a search box?

Update the UI for each keystroke, but send the request after a short pause with debounce. Keep rendering work small, and avoid rebuilding a long list on every key. Use `inputmode`, `autocomplete`, and the right `type` so the keyboard opens quickly and the browser does less work.

```html
<input
  type="search"
  inputmode="search"
  autocomplete="off"
  placeholder="Search products"
/>
```

## 95: What do the inputmode and type attributes change on mobile?

They pick the on-screen keyboard. `type="email"`, `type="tel"`, and `inputmode="numeric"` open different layouts, which saves taps and reduces errors. Better input also means fewer validation loops, which keeps the page responsive while the user types.

## 96: How does a single page app affect mobile first load?

A client-rendered app sends a small HTML shell and then downloads and runs JavaScript before any content appears. On a slow phone, the time to first content can be long. Server rendering or static generation sends meaningful HTML first, and then the client adds interactivity.

## 97: What is hydration and why is it expensive on mobile?

Hydration attaches event handlers and state to HTML that the server already rendered. The browser must download the component code and run it, which can block input on a slow phone. Reduce the amount of JavaScript per page, and hydrate only the parts that need it.

## 98: How does lazy hydration reduce INP?

Lazy hydration delays attaching handlers until the user interacts or the component becomes visible. Static parts of the page are ready to read right away, and the browser spends less time on startup. Test the first interaction carefully, because it may wait for the component code to load.

## 99: How do you avoid layout thrashing in mobile scroll code?

Layout thrashing happens when code reads a layout value, writes a style, and reads again in a loop. Batch all reads first, then all writes, or use `requestAnimationFrame` to group work. On a low-end phone, each forced layout can take several milliseconds.

```js
const items = [...document.querySelectorAll(".item")];
const heights = items.map((el) => el.offsetHeight);
items.forEach((el, i) => {
  el.style.setProperty("--h", `${heights[i]}px`);
});
```

## 100: How do you set a mobile performance goal for a team?

Start with field data for your real mobile users, pick the metrics that match user pain, and set a target at p75 by device class. Assign an owner for each budget, add checks to CI, and review the RUM dashboard every release. Good goals name the metric, the device class, the percentile, and the date.

---

# Advanced Questions (101-150)

## 101: How do you break down an INP regression into causes?

Split the interaction into input delay, processing time, and presentation delay using Event Timing entries. A high input delay points to other work on the main thread when the tap arrives, such as a timer or a hydration pass. High processing time points to your handler, and high presentation delay points to style, layout, or paint after the handler. Each result suggests a different fix, so guessing wastes time.

## 102: How do you find which script blocks taps on a low-end Android phone?

Connect the phone to desktop Chrome with remote debugging, record a Performance trace while reproducing the tap, and look at the Main track for long tasks that overlap the interaction. Inspect the bottom-up call tree to find the script and function. Repeat the trace after each fix so you can see the change on the same device.

## 103: When would you move work into a Web Worker on mobile?

Move pure computation off the main thread when it runs longer than a few frames, such as parsing a large file, sorting a big dataset, or image processing. Workers cannot touch the DOM, and messages are copied with structured clone, so send only the data you need. Starting a worker also has a cost, so reuse one worker instead of creating one per task.

```js
// main.js
const worker = new Worker("/sort-worker.js");
worker.postMessage({ rows: largeArray });
worker.onmessage = ({ data }) => render(data.sorted);

// sort-worker.js
self.onmessage = ({ data }) => {
  const sorted = data.rows.slice().sort((a, b) => a.score - b.score);
  self.postMessage({ sorted });
};
```

## 104: How do you use useTransition in React to keep input responsive?

`useTransition` marks a state update as low priority, so React can keep the input responsive while it renders the slower result. Use it for filtering a large list from a text box. Keep the input value in a normal state update and put the expensive update inside the transition.

```js
import { useState, useTransition } from "react";

export function ProductSearch({ products }) {
  const [query, setQuery] = useState("");
  const [visible, setVisible] = useState(products);
  const [isPending, startTransition] = useTransition();

  function onChange(event) {
    setQuery(event.target.value);
    startTransition(() => {
      setVisible(products.filter((p) => p.name.includes(event.target.value)));
    });
  }

  return (
    <>
      <input value={query} onChange={onChange} />
      {isPending && <span>Updating</span>}
      <ul>
        {visible.map((p) => (
          <li key={p.id}>{p.name}</li>
        ))}
      </ul>
    </>
  );
}
```

## 105: How does streaming SSR help TTFB and first paint on slow mobile networks?

Streaming sends the HTML head and the first part of the page while the server still works on slower data. The phone can start downloading CSS and rendering the top of the page earlier. Pair streaming with a fast shell, and make sure the LCP element is in the first chunk.

## 106: How do you choose between an edge render and an origin render for mobile users?

Edge rendering moves the server work closer to the user, which cuts the round trip time on a cellular network. It works well for pages that can be cached or personalized with small data. Origin rendering suits pages that need deep access to a database. Measure TTFB from several regions and carriers before deciding.

## 107: What does a 103 Early Hints response do?

Early Hints is an informational HTTP response, status 103, that sends `Link: rel=preload` headers before the final response is ready. The browser can begin fetching CSS, fonts, or the LCP image while the server works. It helps most when the server takes time to generate HTML.

```js
const http = require("node:http");

http
  .createServer((req, res) => {
    res.writeEarlyHints({
      link: [
        "</styles/app.css>; rel=preload; as=style",
        "</fonts/brand.woff2>; rel=preload; as=font; crossorigin",
      ],
    });
    res.writeHead(200, { "Content-Type": "text/html; charset=utf-8" });
    res.end(
      '<!doctype html><link rel="stylesheet" href="/styles/app.css"><h1>Hello</h1>',
    );
  })
  .listen(3000);
```

## 108: Why does HTTP/3 help on mobile networks?

HTTP/3 runs over QUIC, which avoids head-of-line blocking across streams that TCP causes. A lost packet delays only one stream, which helps on lossy mobile links. QUIC also supports connection migration, so a connection can survive a switch from Wi-Fi to cellular.

## 109: How does TCP slow start affect the first response on mobile?

A new TCP connection starts with a small congestion window, so the first few round trips carry limited data. On a high-latency cellular link, each round trip is slow, so a 100 KB response can take several round trips. Keep the critical HTML and CSS small, reuse connections, and keep the first response under about 14 KB of critical content where you can.

## 110: What is the inlining budget for critical CSS?

The first response window usually carries about 10 TCP segments, roughly 14 KB, before the browser must wait for another round trip. Inlining the critical CSS for the above-the-fold content lets the first render happen in that window. Load the rest of the CSS later, and measure the result on a throttled profile.

## 111: How do you handle a large image pipeline without exhausting mobile memory?

Generate the sizes you need at build time, cap the largest dimension for mobile, and avoid decoding images larger than the layout box. A 4000 px photo shown in a 400 px slot wastes decode time and memory. Use `decoding="async"` and keep the number of images on screen low.

## 112: Why can AVIF hurt on very low-end devices?

AVIF usually saves bytes, but decoding it takes more CPU than JPEG or WebP on some hardware. A device with a slow CPU may spend more time decoding than it saves on download. Test AVIF on the target devices, and keep WebP as the fallback when decode time is the bottleneck.

## 113: How do you deliver video on mobile without wasting data?

Use `preload="none"` or `preload="metadata"` on `<video>`, serve HLS or DASH for adaptive bitrate, and avoid autoplay when Save-Data is on. On iOS, inline playback needs the `playsinline` attribute. Poster images also help, because they keep the layout stable before the video starts.

```html
<video
  controls
  preload="metadata"
  playsinline
  poster="/img/intro.jpg"
  width="640"
  height="360"
>
  <source src="/video/intro.mp4" type="video/mp4" />
</video>
```

## 114: How do you stop font swapping from causing layout shift?

Match the fallback font metrics to the web font with the `size-adjust`, `ascent-override`, `descent-override`, and `line-gap-override` descriptors in an `@font-face` rule. The fallback then takes the same space as the web font. This keeps CLS low when `font-display: swap` replaces the fallback.

```css
@font-face {
  font-family: "Brand Fallback";
  src: local("Arial");
  size-adjust: 104%;
  ascent-override: 90%;
  descent-override: 22%;
  line-gap-override: 0%;
}

body {
  font-family: "Brand", "Brand Fallback", sans-serif;
}
```

## 115: How do you virtualize a long list on mobile?

Render only the rows near the viewport and replace the rest with spacer space. This keeps the DOM small, which cuts style and layout cost on each scroll frame. Libraries such as TanStack Virtual do this, and you can also use `content-visibility` for simpler feeds.

## 116: How do CSS scroll-driven animations help on mobile?

Scroll-driven animations let the browser run an animation tied to scroll progress on the compositor, without JavaScript reading the scroll position. The `animation-timeline: scroll()` property makes this possible. Check support in your target browsers, and keep a static fallback.

```css
@keyframes fade-in {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

.reveal {
  animation: fade-in linear both;
  animation-timeline: view();
  animation-range: entry 0% cover 30%;
}

@supports not (animation-timeline: view()) {
  .reveal {
    opacity: 1;
  }
}
```

## 117: What is the difference between an overscroll bounce and scroll chaining on iOS?

Scroll chaining passes the leftover scroll from an inner element to its parent. On iOS Safari, a scrollable element inside a fixed-position body can still chain or bounce unexpectedly. Use `overscroll-behavior: contain` on the inner element, and keep the body scroll lock approach simple, such as `overflow: hidden` on `html` with a scroll container inside.

## 118: How do you stop body scroll behind a mobile modal?

Set `overflow: hidden` on the `html` element while the modal is open, and let the modal's own content scroll with `overflow-y: auto` and `overscroll-behavior: contain`. Restore the saved scroll position when the modal closes. Older iOS versions needed extra work, so test the flow on a real device.

## 119: What does pointercancel tell you about a gesture?

`pointercancel` fires when the browser takes over a gesture, such as a pan or a native scroll, and no more pointer move events will come for it. Treat it as the end of the interaction and reset any drag state. Ignoring it leaves the UI stuck in a half-dragged state.

## 120: How do you handle a memory-heavy page on a phone that is tight on RAM?

Mobile browsers can discard a background tab to free memory, so the page must reload when the user returns. Check `document.wasDiscarded` on load, restore state from storage, and avoid keeping large objects in memory. Release canvases, images, and large arrays when the view is no longer needed.

```js
if (document.wasDiscarded) {
  const saved = JSON.parse(sessionStorage.getItem("draft") ?? "null");
  if (saved) restoreDraft(saved);
}
```

## 121: What is measureUserAgentSpecificMemory and when can you use it?

`performance.measureUserAgentSpecificMemory()` reports the memory used by the page and its same-origin iframes. It is available in Chromium and only in cross-origin isolated pages. The call is asynchronous and rate-limited, so use it for sampling in a test build, not on every page view.

## 122: How do you find a memory leak in a mobile web app?

Take heap snapshots in DevTools while you perform the same action several times, then compare them and look for objects that keep growing. Common leaks come from event listeners that never get removed, timers that keep references, and detached DOM nodes. Test on a real phone too, because garbage collection timing differs.

## 123: How do you clean up listeners in a component that unmounts?

Store the same function reference and remove it in the cleanup step. An anonymous function passed to `addEventListener` cannot be removed later. Use an `AbortController` to remove several listeners at once.

```js
function mountWidget(el) {
  const controller = new AbortController();
  const { signal } = controller;

  window.addEventListener("resize", onResize, { signal });
  el.addEventListener("pointerdown", onDown, { signal, passive: true });

  return () => controller.abort();
}
```

## 124: What is the Page Lifecycle freeze event?

Chromium can freeze a background page, which stops its timers and tasks. The `freeze` event fires before that happens, and `resume` fires when the page wakes up. Save important state on `visibilitychange` or `pagehide`, because a frozen page can be discarded later without warning.

## 125: What is navigator.storage.persist and why would you call it on mobile?

`navigator.storage.persist()` asks the browser to keep the site's stored data even under storage pressure. Browsers grant it based on engagement and the platform rules. Calling it helps an offline-first app keep its IndexedDB data, but the browser may still say no, so design for loss.

## 126: What are the storage limits for a Service Worker cache on iOS?

Safari limits script-writable storage and can clear it after a period of inactivity for sites the user has not visited recently. Installed web apps on iOS have their own storage handling. Treat the cache as a performance boost, not as the only copy of user data.

## 127: How do you check storage use and quota in code?

Call `navigator.storage.estimate()` to read the usage and quota. Use the numbers to decide when to evict old cache entries or warn the user. The values are estimates and vary by browser.

```js
const { usage, quota } = await navigator.storage.estimate();
const percentUsed = Math.round((usage / quota) * 100);
if (percentUsed > 80) pruneOldCaches();
```

## 128: How do you handle offline writes safely?

Save each change to IndexedDB with an ID and a timestamp, then send the queue when the connection returns. Make the server idempotent with the ID, so a retry does not duplicate data. Show the user which changes are still pending.

## 129: How do you keep a Service Worker update from breaking a mobile session?

A new Service Worker waits until all tabs using the old one close, unless you call `skipWaiting()`. If you skip waiting, the page may load new code that expects new cached assets. Show an update prompt, and reload only after the user agrees or at a safe point.

```js
self.addEventListener("message", (event) => {
  if (event.data === "SKIP_WAITING") self.skipWaiting();
});
```

## 130: What does the Vary header do for HTML served to mobile and desktop?

`Vary` tells caches which request headers affect the response. If the HTML differs by device, list the header that decides it, such as `Sec-CH-UA-Mobile` or `User-Agent`. Serving the wrong variant from a shared cache is a common bug, and it is worse than a slightly slower cache hit.

## 131: How do you detect a mobile device in a Node.js server?

User agent sniffing is fragile, so prefer client hints when available and fall back to a responsive layout. Read `Sec-CH-UA-Mobile` if you asked for it with `Accept-CH`. Use the result only to pick a template or image size, not to block content.

```js
function isMobileHint(req) {
  return req.headers["sec-ch-ua-mobile"] === "?1";
}
```

## 132: Why should the server return smaller JSON to mobile clients?

Each byte costs time on a slow link, and the phone must parse the JSON on its CPU. Let the client ask for only the fields it needs with a query parameter, or paginate lists with smaller pages. Compression helps, but sending less data helps more.

## 133: How do you paginate an API for a mobile infinite scroll?

Use cursor pagination with a small page size, and prefetch the next page when the user nears the end of the list. Keep page sizes small enough to render in one frame on a slow phone. Cursor pages also stay stable when new items are added.

```js
const sentinel = document.querySelector("#load-more");
const io = new IntersectionObserver(async ([entry]) => {
  if (!entry.isIntersecting) return;
  const next = await fetch(`/api/items?cursor=${nextCursor}&limit=20`).then(
    (r) => r.json(),
  );
  appendItems(next.items);
  nextCursor = next.nextCursor;
  if (!nextCursor) io.disconnect();
});
io.observe(sentinel);
```

## 134: How do you cache an API response on the client for mobile?

Use HTTP caching with `Cache-Control` for public responses, and use `stale-while-revalidate` when a slightly old answer is acceptable. In the app, keep a small in-memory or IndexedDB cache for data the user just viewed. Always set a clear expiry, so old data does not stick around.

## 135: What is stale-while-revalidate in the HTTP Cache-Control header?

`stale-while-revalidate` lets a cache serve a stale response immediately while it fetches a fresh copy in the background. It is good for lists and feeds on slow networks, because the user sees content at once. Pair it with `max-age` to set how long the response counts as fresh.

```js
res.setHeader(
  "Cache-Control",
  "public, max-age=60, stale-while-revalidate=300",
);
```

## 136: What is the difference between a service worker cache and the HTTP cache?

The HTTP cache is managed by the browser based on headers, and it works without any code. A Service Worker cache is code you write, and it can serve requests with any logic you choose. Use the HTTP cache for most static files, and use the Service Worker cache for the app shell and offline fallbacks.

## 137: How do you use the Network Information API safely for adaptive loading?

Check that `navigator.connection` exists, read `saveData` and `effectiveType`, and choose a lighter option when either signals a slow link. Keep the default path working in browsers without the API. Log the choice in RUM so you can check how often the lighter path runs.

## 138: How do you adapt to a slow network in Node.js without client APIs?

Measure the download time of a small known file on the client, then store the result in a cookie or a request header for later requests. Use the measured value to choose image sizes or disable autoplay. This works across browsers, including Safari, which has no Network Information API.

```js
const http = require("node:http");

http
  .createServer((req, res) => {
    const tier = req.headers["x-net-tier"] || "fast";
    const image = tier === "slow" ? "/img/hero-480.jpg" : "/img/hero-1600.jpg";
    res.setHeader("Content-Type", "text/html; charset=utf-8");
    res.end(`<img src="${image}" alt="Hero">`);
  })
  .listen(3000);
```

## 139: What is a throughput test for adaptive loading?

Time a fetch of a fixed-size file, such as 100 KB, then compute bytes per second. Run it once per session and cache the result. A single sample can be noisy, so treat the result as a rough tier, not an exact speed.

## 140: How do you pick a loading strategy for third-party analytics on mobile?

Load analytics after the page becomes idle or after the first interaction, and send events with `sendBeacon` when possible. Keep the analytics script small, and remove tags you do not use. Measure INP with and without the script to see its real cost on a low-end phone.

## 141: What is a long task budget for a mobile page?

A long task budget sets a limit on the total main-thread time or the count of long tasks during load. It helps keep taps responsive on slow devices. Use lab tests to enforce it in CI, and field data to confirm that users see the benefit.

## 142: How do you test INP on a page with many interactions?

Script a realistic set of taps and scrolls with a tool such as Playwright, using CPU throttling in Chromium, and record the Event Timing entries. Take the worst interaction and the 75th percentile across runs. Test the flows users actually take, such as opening a menu and submitting a form.

## 143: How do you measure scroll jank on a real device?

Use the Chrome DevTools remote debugging trace for a scroll, and look at frame timing and long frames. The Long Animation Frame API also reports slow frames in production. Compare the frame rate with and without a change, and check that the fix holds on a low-end phone.

## 144: Why is Playwright useful for mobile performance tests?

Playwright ships device descriptors for phones, sets viewport, touch, and user agent, and can run Chromium and WebKit. WebKit runs are closer to iOS Safari behavior than a Chromium-only test. You can script taps and scrolls to repeat the same flow across runs.

```js
const { webkit, devices } = require("playwright");

(async () => {
  const browser = await webkit.launch();
  const context = await browser.newContext({ ...devices["iPhone 13"] });
  const page = await context.newPage();
  await page.goto("https://example.com");
  await page.tap("text=Menu");
  await browser.close();
})();
```

## 145: How do you measure an iOS Safari page without a Mac?

WebKit on Linux is not the same as iOS Safari. Use a real iPhone with Safari Web Inspector on a Mac, or use a cloud device lab that runs real iOS devices. Treat WebKit emulation as a rough check, and confirm critical flows on hardware.

## 146: What is a WebGL context loss on mobile and how do you handle it?

Mobile GPUs can reset the WebGL context under memory pressure or after the tab was backgrounded. The browser fires `webglcontextlost`, and you must recreate the context and reload textures when `webglcontextrestored` fires. Ignoring the event leaves a blank canvas.

```js
canvas.addEventListener("webglcontextlost", (event) => {
  event.preventDefault();
  stopRenderLoop();
});

canvas.addEventListener("webglcontextrestored", () => {
  gl = canvas.getContext("webgl2");
  uploadTextures(gl);
  startRenderLoop();
});
```

## 147: Why is backdrop-filter costly on mobile?

`backdrop-filter` samples and blurs everything behind an element on each frame. On a low-end GPU this can drop frames during scroll, especially over large images. Use it on small, static surfaces, or replace it with a solid color on low-end devices.

## 148: How do you avoid forced reflow when reading sizes during a scroll?

Read all sizes in one batch before changing styles, and cache the values until the layout changes. Use `ResizeObserver` to learn about size changes without polling. Each read after a write forces a synchronous layout, which is expensive on slow phones.

```js
const ro = new ResizeObserver((entries) => {
  for (const entry of entries) {
    entry.target.dataset.width = String(Math.round(entry.contentRect.width));
  }
});
document.querySelectorAll(".card").forEach((el) => ro.observe(el));
```

## 149: What is the Speculation Rules API and how does it affect mobile performance?

The Speculation Rules API lets a page prerender or prefetch likely next pages using a JSON script. It is supported in Chromium. Prerendering can make navigation feel instant, but it uses memory and data, so limit it to high-confidence links and turn it off when Save-Data is on.

```html
<script type="speculationrules">
  {
    "prerender": [
      { "where": { "href_matches": "/checkout" }, "eagerness": "moderate" }
    ]
  }
</script>
```

## 150: How do you build a mobile performance program that lasts past one release?

Start with field data split by device class, and make a short list of the metrics that match user pain. Assign an owner for each budget, add checks to CI, and review the RUM dashboard every release. Track the results over time, and move the budgets when the product or the device mix changes.
