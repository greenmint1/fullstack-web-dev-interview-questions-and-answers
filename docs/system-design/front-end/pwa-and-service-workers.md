# System Design with PWA and Service Workers Interview Questions and Answers

_Last updated: December 13, 2026_

This file has 150 questions and answers: 50 easy, 50 moderate and 50 advanced. It treats Progressive Web Apps and service workers as a system design topic, covering offline-first architecture, caching and sync, storage limits, push notifications, updates and failure modes. Answers target the current Service Worker, Cache Storage, IndexedDB, Push and Workbox APIs as shipped in modern browsers, and call out where Chromium, Safari and Firefox differ.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a Progressive Web App?](#1-what-is-a-progressive-web-app)
- [2: What is a service worker and where does it run?](#2-what-is-a-service-worker-and-where-does-it-run)
- [3: Why does a service worker sit between the page and the network?](#3-why-does-a-service-worker-sit-between-the-page-and-the-network)
- [4: What are the main phases of a service worker lifecycle?](#4-what-are-the-main-phases-of-a-service-worker-lifecycle)
- [5: What does the install event do and when is it used?](#5-what-does-the-install-event-do-and-when-is-it-used)
- [6: What does the activate event do?](#6-what-does-the-activate-event-do)
- [7: What is a waiting service worker?](#7-what-is-a-waiting-service-worker)
- [8: Why is HTTPS required for service workers?](#8-why-is-https-required-for-service-workers)
- [9: What is the scope of a service worker?](#9-what-is-the-scope-of-a-service-worker)
- [10: How does service worker registration work?](#10-how-does-service-worker-registration-work)
- [11: What is offline-first architecture?](#11-what-is-offline-first-architecture)
- [12: How does offline-first differ from online-first with an offline fallback?](#12-how-does-offline-first-differ-from-online-first-with-an-offline-fallback)
- [13: What is precaching?](#13-what-is-precaching)
- [14: What is runtime caching?](#14-what-is-runtime-caching)
- [15: What is the Cache Storage API?](#15-what-is-the-cache-storage-api)
- [16: What does cache-first mean and where does it fit?](#16-what-does-cache-first-mean-and-where-does-it-fit)
- [17: What does network-first mean and where does it fit?](#17-what-does-network-first-mean-and-where-does-it-fit)
- [18: What is stale-while-revalidate?](#18-what-is-stale-while-revalidate)
- [19: What is the app shell model?](#19-what-is-the-app-shell-model)
- [20: What is a web app manifest?](#20-what-is-a-web-app-manifest)
- [21: What manifest fields are needed for installability?](#21-what-manifest-fields-are-needed-for-installability)
- [22: What is the beforeinstallprompt event and what is its browser support?](#22-what-is-the-beforeinstallprompt-event-and-what-is-its-browser-support)
- [23: What is IndexedDB and when do you use it over Cache Storage?](#23-what-is-indexeddb-and-when-do-you-use-it-over-cache-storage)
- [24: What is localStorage and why is it a poor fit for offline data?](#24-what-is-localstorage-and-why-is-it-a-poor-fit-for-offline-data)
- [25: What is the Background Sync API?](#25-what-is-the-background-sync-api)
- [26: What is the Push API and what does it need?](#26-what-is-the-push-api-and-what-does-it-need)
- [27: What is the Notifications API?](#27-what-is-the-notifications-api)
- [28: What is VAPID?](#28-what-is-vapid)
- [29: What is navigation preload?](#29-what-is-navigation-preload)
- [30: What is Workbox?](#30-what-is-workbox)
- [31: What is skipWaiting and what risk does it carry?](#31-what-is-skipwaiting-and-what-risk-does-it-carry)
- [32: What is clients.claim?](#32-what-is-clientsclaim)
- [33: What happens when cache.addAll fails during install?](#33-what-happens-when-cacheaddall-fails-during-install)
- [34: What is storage quota and how is it measured?](#34-what-is-storage-quota-and-how-is-it-measured)
- [35: What is the difference between best-effort and persistent storage?](#35-what-is-the-difference-between-best-effort-and-persistent-storage)
- [36: What does a service worker do with a fetch event?](#36-what-does-a-service-worker-do-with-a-fetch-event)
- [37: What is the difference between a navigation request and a subresource request?](#37-what-is-the-difference-between-a-navigation-request-and-a-subresource-request)
- [38: Why is Cache Storage keyed by request URL?](#38-why-is-cache-storage-keyed-by-request-url)
- [39: What is an opaque response and why does it matter for caching?](#39-what-is-an-opaque-response-and-why-does-it-matter-for-caching)
- [40: How is a service worker different from a Web Worker?](#40-how-is-a-service-worker-different-from-a-web-worker)
- [41: When does the browser check for a service worker update?](#41-when-does-the-browser-check-for-a-service-worker-update)
- [42: What is cache busting?](#42-what-is-cache-busting)
- [43: What are content-hashed filenames and why do they help a service worker?](#43-what-are-content-hashed-filenames-and-why-do-they-help-a-service-worker)
- [44: What is a conflict in offline editing?](#44-what-is-a-conflict-in-offline-editing)
- [45: Why should an offline app show connection state to the user?](#45-why-should-an-offline-app-show-connection-state-to-the-user)
- [46: What is the difference between the online event and real connectivity?](#46-what-is-the-difference-between-the-online-event-and-real-connectivity)
- [47: What is the Lighthouse PWA audit used for?](#47-what-is-the-lighthouse-pwa-audit-used-for)
- [48: What is Periodic Background Sync?](#48-what-is-periodic-background-sync)
- [49: What is a push subscription?](#49-what-is-a-push-subscription)
- [50: How is the Cache Storage API different from the HTTP cache?](#50-how-is-the-cache-storage-api-different-from-the-http-cache)

### Moderate Questions (51-100)

- [51: How do you design a service worker update flow for users with open tabs?](#51-how-do-you-design-a-service-worker-update-flow-for-users-with-open-tabs)
- [52: How do you choose between cache-first and network-first per route?](#52-how-do-you-choose-between-cache-first-and-network-first-per-route)
- [53: How do you implement stale-while-revalidate with Workbox?](#53-how-do-you-implement-stale-while-revalidate-with-workbox)
- [54: How does Workbox precaching work with the build pipeline?](#54-how-does-workbox-precaching-work-with-the-build-pipeline)
- [55: How do you avoid precache bloat in a large app?](#55-how-do-you-avoid-precache-bloat-in-a-large-app)
- [56: How do you handle SPA navigation requests offline?](#56-how-do-you-handle-spa-navigation-requests-offline)
- [57: How do you use navigation preload and when is it worth it?](#57-how-do-you-use-navigation-preload-and-when-is-it-worth-it)
- [58: How do you implement Background Sync with a queue for failed writes?](#58-how-do-you-implement-background-sync-with-a-queue-for-failed-writes)
- [59: Why should Background Sync be treated as best-effort?](#59-why-should-background-sync-be-treated-as-best-effort)
- [60: How do Periodic Sync and its limits affect design?](#60-how-do-periodic-sync-and-its-limits-affect-design)
- [61: How do you ask for push permission well on iOS?](#61-how-do-you-ask-for-push-permission-well-on-ios)
- [62: How do Web Push payloads work with encryption and the push service?](#62-how-do-web-push-payloads-work-with-encryption-and-the-push-service)
- [63: How do you handle expired push subscriptions?](#63-how-do-you-handle-expired-push-subscriptions)
- [64: How do you design an IndexedDB schema for offline data?](#64-how-do-you-design-an-indexeddb-schema-for-offline-data)
- [65: How do you store large binary files like images offline?](#65-how-do-you-store-large-binary-files-like-images-offline)
- [66: How do you detect storage eviction and recover?](#66-how-do-you-detect-storage-eviction-and-recover)
- [67: How do you request persistent storage?](#67-how-do-you-request-persistent-storage)
- [68: How do you cache API responses with expiration and max entries?](#68-how-do-you-cache-api-responses-with-expiration-and-max-entries)
- [69: How do you cache cross-origin resources safely?](#69-how-do-you-cache-cross-origin-resources-safely)
- [70: How do you handle auth tokens in an offline-capable app?](#70-how-do-you-handle-auth-tokens-in-an-offline-capable-app)
- [71: How do you debug a service worker that serves stale code?](#71-how-do-you-debug-a-service-worker-that-serves-stale-code)
- [72: How do you use the DevTools Application panel for service workers?](#72-how-do-you-use-the-devtools-application-panel-for-service-workers)
- [73: How do you test offline behavior in automated tests?](#73-how-do-you-test-offline-behavior-in-automated-tests)
- [74: How do you version caches and clean up old ones on activate?](#74-how-do-you-version-caches-and-clean-up-old-ones-on-activate)
- [75: How do you message between the page and the service worker?](#75-how-do-you-message-between-the-page-and-the-service-worker)
- [76: How do you show an install prompt on iOS where beforeinstallprompt is absent?](#76-how-do-you-show-an-install-prompt-on-ios-where-beforeinstallprompt-is-absent)
- [77: How do you design the manifest for install on Android and desktop?](#77-how-do-you-design-the-manifest-for-install-on-android-and-desktop)
- [78: How do you detect standalone mode and use it in the app?](#78-how-do-you-detect-standalone-mode-and-use-it-in-the-app)
- [79: How do you do optimistic UI updates for offline writes?](#79-how-do-you-do-optimistic-ui-updates-for-offline-writes)
- [80: How do you make offline writes safe to retry with idempotency keys?](#80-how-do-you-make-offline-writes-safe-to-retry-with-idempotency-keys)
- [81: What is last-write-wins and what are its downsides?](#81-what-is-last-write-wins-and-what-are-its-downsides)
- [82: How do version vectors and CRDTs help with offline conflicts?](#82-how-do-version-vectors-and-crdts-help-with-offline-conflicts)
- [83: How do you handle partial sync and pagination offline?](#83-how-do-you-handle-partial-sync-and-pagination-offline)
- [84: How do you prefetch content for offline reading?](#84-how-do-you-prefetch-content-for-offline-reading)
- [85: How do you split a large precache into smaller caches?](#85-how-do-you-split-a-large-precache-into-smaller-caches)
- [86: How do you cache responsive images?](#86-how-do-you-cache-responsive-images)
- [87: How do you handle a 401 response when the session expires offline?](#87-how-do-you-handle-a-401-response-when-the-session-expires-offline)
- [88: How do you report service worker errors from production users?](#88-how-do-you-report-service-worker-errors-from-production-users)
- [89: How do you design fallback responses for failed fetches?](#89-how-do-you-design-fallback-responses-for-failed-fetches)
- [90: How do service workers work across micro frontends or multiple scopes?](#90-how-do-service-workers-work-across-micro-frontends-or-multiple-scopes)
- [91: How do you combine a service worker with a CDN and cache headers?](#91-how-do-you-combine-a-service-worker-with-a-cdn-and-cache-headers)
- [92: Can one service worker serve several subdomains?](#92-can-one-service-worker-serve-several-subdomains)
- [93: How do you design notifications so they are not spammy?](#93-how-do-you-design-notifications-so-they-are-not-spammy)
- [94: How do you use notification actions and click handling?](#94-how-do-you-use-notification-actions-and-click-handling)
- [95: What is the Badging API and where is it used?](#95-what-is-the-badging-api-and-where-is-it-used)
- [96: How do the share target and file handlers work in the manifest?](#96-how-do-the-share-target-and-file-handlers-work-in-the-manifest)
- [97: Is Workbox worth its size and abstraction cost?](#97-is-workbox-worth-its-size-and-abstraction-cost)
- [98: How do you structure the service worker file in a bundled app?](#98-how-do-you-structure-the-service-worker-file-in-a-bundled-app)
- [99: How do you test an update path end to end?](#99-how-do-you-test-an-update-path-end-to-end)
- [100: How do you measure offline performance and cache hit rate?](#100-how-do-you-measure-offline-performance-and-cache-hit-rate)

### Advanced Questions (101-150)

- [101: Design an offline-capable field-work app for inspectors with intermittent connectivity.](#101-design-an-offline-capable-field-work-app-for-inspectors-with-intermittent-connectivity)
- [102: Design an offline-first news reader with background refresh.](#102-design-an-offline-first-news-reader-with-background-refresh)
- [103: Design an offline-capable e-commerce catalog and cart.](#103-design-an-offline-capable-e-commerce-catalog-and-cart)
- [104: How do you design the storage layer so eviction does not lose user data?](#104-how-do-you-design-the-storage-layer-so-eviction-does-not-lose-user-data)
- [105: How do you model the failure modes of a sync queue?](#105-how-do-you-model-the-failure-modes-of-a-sync-queue)
- [106: How do you bound sync queue growth and handle poison messages?](#106-how-do-you-bound-sync-queue-growth-and-handle-poison-messages)
- [107: How do you roll out a service worker update to millions of clients?](#107-how-do-you-roll-out-a-service-worker-update-to-millions-of-clients)
- [108: How do you handle breaking API changes when old service workers still run?](#108-how-do-you-handle-breaking-api-changes-when-old-service-workers-still-run)
- [109: How do you handle IndexedDB schema migrations across versions?](#109-how-do-you-handle-indexeddb-schema-migrations-across-versions)
- [110: How does the IndexedDB upgrade transaction work and what blocks it?](#110-how-does-the-indexeddb-upgrade-transaction-work-and-what-blocks-it)
- [111: How do you prevent cache poisoning and stale-cache attacks?](#111-how-do-you-prevent-cache-poisoning-and-stale-cache-attacks)
- [112: How do you protect the service worker scope against XSS?](#112-how-do-you-protect-the-service-worker-scope-against-xss)
- [113: What does the Service-Worker-Allowed header do and when is it risky?](#113-what-does-the-service-worker-allowed-header-do-and-when-is-it-risky)
- [114: How do you handle the Cache Storage quota on Safari and iOS?](#114-how-do-you-handle-the-cache-storage-quota-on-safari-and-ios)
- [115: How do you design real-time features when the app is offline most of the time?](#115-how-do-you-design-real-time-features-when-the-app-is-offline-most-of-the-time)
- [116: How do you design server side support for offline clients?](#116-how-do-you-design-server-side-support-for-offline-clients)
- [117: How do you design conflict resolution using hybrid logical clocks?](#117-how-do-you-design-conflict-resolution-using-hybrid-logical-clocks)
- [118: How do you design a three-way merge for offline document edits?](#118-how-do-you-design-a-three-way-merge-for-offline-document-edits)
- [119: How do you handle clock skew on offline devices?](#119-how-do-you-handle-clock-skew-on-offline-devices)
- [120: How do you design authorization for offline data on the device?](#120-how-do-you-design-authorization-for-offline-data-on-the-device)
- [121: How do you handle logout and data wipe on shared devices?](#121-how-do-you-handle-logout-and-data-wipe-on-shared-devices)
- [122: How do you encrypt data at rest in IndexedDB?](#122-how-do-you-encrypt-data-at-rest-in-indexeddb)
- [123: How do you design Web Push fan out at scale?](#123-how-do-you-design-web-push-fan-out-at-scale)
- [124: How do you handle push delivery failures, TTL and urgency?](#124-how-do-you-handle-push-delivery-failures-ttl-and-urgency)
- [125: How do you design the backend for Web Push and rotate VAPID keys?](#125-how-do-you-design-the-backend-for-web-push-and-rotate-vapid-keys)
- [126: How do you handle a service worker that gets stuck in the waiting state?](#126-how-do-you-handle-a-service-worker-that-gets-stuck-in-the-waiting-state)
- [127: How does the update check interact with HTTP caching of sw.js?](#127-how-does-the-update-check-interact-with-http-caching-of-swjs)
- [128: How do you roll back a bad service worker release?](#128-how-do-you-roll-back-a-bad-service-worker-release)
- [129: How do you design a precache manifest for multi-page apps with long-lived caches?](#129-how-do-you-design-a-precache-manifest-for-multi-page-apps-with-long-lived-caches)
- [130: How do you handle streaming responses in a service worker?](#130-how-do-you-handle-streaming-responses-in-a-service-worker)
- [131: How do you handle range requests for offline video and audio?](#131-how-do-you-handle-range-requests-for-offline-video-and-audio)
- [132: How do you build a background sync pipeline that survives browser restarts?](#132-how-do-you-build-a-background-sync-pipeline-that-survives-browser-restarts)
- [133: How do you reduce time to interactive with service worker caching?](#133-how-do-you-reduce-time-to-interactive-with-service-worker-caching)
- [134: How do you use streams and response cloning carefully?](#134-how-do-you-use-streams-and-response-cloning-carefully)
- [135: What are the memory, CPU and termination limits of a service worker?](#135-what-are-the-memory-cpu-and-termination-limits-of-a-service-worker)
- [136: What happens if a service worker is terminated during waitUntil?](#136-what-happens-if-a-service-worker-is-terminated-during-waituntil)
- [137: How do you observe offline behavior on the server without flooding it?](#137-how-do-you-observe-offline-behavior-on-the-server-without-flooding-it)
- [138: How do you version and cache localized assets?](#138-how-do-you-version-and-cache-localized-assets)
- [139: How do you design graceful degradation across Chrome, Safari and Firefox?](#139-how-do-you-design-graceful-degradation-across-chrome-safari-and-firefox)
- [140: Design a PWA rollout plan for an enterprise with managed devices and no app store.](#140-design-a-pwa-rollout-plan-for-an-enterprise-with-managed-devices-and-no-app-store)
- [141: How do you handle geolocation and sensor data offline?](#141-how-do-you-handle-geolocation-and-sensor-data-offline)
- [142: How do you handle camera and file uploads offline?](#142-how-do-you-handle-camera-and-file-uploads-offline)
- [143: How do you manage data use and battery cost for offline sync?](#143-how-do-you-manage-data-use-and-battery-cost-for-offline-sync)
- [144: How do you design the cache key for responses that vary by header?](#144-how-do-you-design-the-cache-key-for-responses-that-vary-by-header)
- [145: How do you handle GDPR and data deletion for personal data cached on devices?](#145-how-do-you-handle-gdpr-and-data-deletion-for-personal-data-cached-on-devices)
- [146: How do you test service workers under failure injection?](#146-how-do-you-test-service-workers-under-failure-injection)
- [147: When should you choose a PWA over a native app for an offline-heavy product?](#147-when-should-you-choose-a-pwa-over-a-native-app-for-an-offline-heavy-product)
- [148: What happens if the user installs the PWA and the origin changes domain?](#148-what-happens-if-the-user-installs-the-pwa-and-the-origin-changes-domain)
- [149: How do you design an offline-capable checkout that must not double charge?](#149-how-do-you-design-an-offline-capable-checkout-that-must-not-double-charge)
- [150: How do you run a post-incident review for a bad service worker release?](#150-how-do-you-run-a-post-incident-review-for-a-bad-service-worker-release)

---

# Easy Questions (1-50)

## 1: What is a Progressive Web App?

A Progressive Web App is a website that uses a few browser features (a service worker, a web app manifest, HTTPS) to behave like an installable app: it can load without a network, be added to the home screen, and send notifications. From a system design view, it is a normal web deployment with an extra client-side runtime that can own caching, sync and push. The "progressive" part means the same codebase works in a plain browser tab and gets extra capabilities where the browser supports them.

## 2: What is a service worker and where does it run?

A service worker is a JavaScript worker that runs in its own thread, separate from the page. It has no DOM access and it is event driven: it wakes up for events such as `install`, `activate`, `fetch`, `push` and `sync`, then the browser can stop it when it is idle. Because it sits on the network path for its scope, it can answer requests from a cache, which is the basis of offline support.

## 3: Why does a service worker sit between the page and the network?

The service worker acts as a programmable proxy for every fetch the page makes inside its scope. This lets the app decide per request whether to hit the network, read a cache, or combine both. The design benefit is that caching logic lives in one place and not scattered across API clients. The cost is that a bug in this layer can break every request for every user, so it needs the same care as a load balancer config.

## 4: What are the main phases of a service worker lifecycle?

A service worker goes through registration, installation, waiting and activation. The browser downloads the script and fires `install`, where you usually precache the app shell. The new worker then waits until no page is controlled by the old worker, and `activate` runs when it takes over. Most update bugs come from misunderstanding the waiting phase, because a new version can sit in `waiting` for a long time while old tabs stay open.

## 5: What does the install event do and when is it used?

The `install` event fires once for each new version of the service worker script. Inside it, you call `event.waitUntil()` with a promise, and the browser will not finish installing until that promise resolves. This is where you precache static assets. If the promise rejects, the new version is discarded and the old one keeps running, which makes install a good atomic checkpoint.

```js
self.addEventListener("install", (event) => {
  event.waitUntil(
    caches
      .open("app-shell-v2")
      .then((cache) =>
        cache.addAll(["/", "/app.js", "/app.css", "/offline.html"]),
      ),
  );
});
```

## 6: What does the activate event do?

The `activate` event fires when the new service worker takes control, after the old one is gone or after it is told to skip waiting. It is the right place to delete old caches, because the new version no longer needs them and the old version is no longer serving requests. Put cleanup here, not in `install`, so the old version keeps working until the switch is safe.

## 7: What is a waiting service worker?

A waiting service worker is a new version that finished installing but has not taken control yet. It waits because the old version still controls open pages, and changing the worker under a running page could serve mismatched assets. The app can detect this state through `registration.waiting` and show the user a "reload to update" prompt, which is safer than forcing an immediate switch.

## 8: Why is HTTPS required for service workers?

Service workers can intercept and rewrite network traffic for a whole origin, so a man in the middle could inject code if the connection were not authenticated. Browsers therefore limit them to secure contexts: HTTPS pages and `localhost` during development. This is a security boundary, not a performance choice, so any staging or internal environment needs a valid certificate before you can test offline behavior there.

## 9: What is the scope of a service worker?

The scope is the URL path prefix a service worker controls. By default it is the directory where the script file lives, so a script at `/sw.js` controls the entire origin. You can narrow the scope at registration with the `scope` option. A worker cannot control paths above its script location unless the server sends a `Service-Worker-Allowed` header, which is a deliberate opt in.

## 10: How does service worker registration work?

The page calls `navigator.serviceWorker.register()` with the script URL and an optional scope. The browser then runs the lifecycle in the background, and the call resolves with a `ServiceWorkerRegistration` object. Registration is idempotent for the same script and scope, so calling it on every page load is fine. Registering inside a `load` handler keeps it from competing with first paint.

```js
if ("serviceWorker" in navigator) {
  navigator.serviceWorker.register("/sw.js", { scope: "/" });
}
```

## 11: What is offline-first architecture?

Offline-first means the app treats the local copy of data as the primary source for the user, and treats the server as a replica that syncs in the background. The UI reads and writes local storage first, so it responds instantly and keeps working without a network. Sync then reconciles local changes with the server when connectivity returns. It is a different default from "online app with an offline fallback", and it changes how you design data models, conflicts and errors.

## 12: How does offline-first differ from online-first with an offline fallback?

An online-first app depends on the network for every read and shows an error page or a cached snapshot when it is offline. An offline-first app reads from local storage on every interaction, so offline is the normal path and not an exception. The practical difference is that offline-first needs a local database, a sync queue and conflict handling, while the fallback model needs only a cache and an offline page. Choose offline-first when users edit data in places with poor connectivity.

## 13: What is precaching?

Precaching stores a known list of URLs in Cache Storage during the `install` event, so they are available before the first offline visit. The list is usually generated at build time from the asset manifest, with content-hashed filenames. Precaching suits the app shell and critical assets that the app always needs. Large or rarely used content should not be precached, because it delays install and grows storage use for every user.

## 14: What is runtime caching?

Runtime caching stores responses at the moment the app requests them, inside the `fetch` handler. It suits content whose URLs are not known at build time, such as API responses, user images or article pages. Runtime caches need limits, such as a maximum entry count and a maximum age, because nothing else removes them. Without limits, a runtime cache grows until the browser evicts it.

## 15: What is the Cache Storage API?

Cache Storage is a key-value store of request and response pairs, accessed through the global `caches` object from both pages and service workers. Each named cache is a `Cache` object with methods such as `match`, `put`, `add`, `addAll` and `delete`. It is designed for HTTP responses, so it works well for static files and API responses but is not a general database. Pair it with IndexedDB when you need to query structured records.

## 16: What does cache-first mean and where does it fit?

Cache-first checks the cache first and only goes to the network when the entry is missing. It gives the fastest response and works fully offline, which makes it right for versioned static assets such as hashed JavaScript, CSS and fonts. It is the wrong choice for data that changes often, because users see stale content until the entry expires or is replaced.

## 17: What does network-first mean and where does it fit?

Network-first tries the network first and falls back to the cache when the request fails or times out. It favors fresh data while still giving an offline result. It suits API responses where freshness matters but an old copy is better than an error page, such as a dashboard. The trade-off is latency: on a slow connection, the user waits for the timeout before the cache answers, so set a sensible network timeout.

## 18: What is stale-while-revalidate?

Stale-while-revalidate returns the cached response immediately and fetches a fresh copy in the background to update the cache for the next request. The user gets a fast response, and the cache converges toward fresh data over time. It suits content where a few seconds or minutes of staleness is fine, such as article lists, avatars or product images. It is not suitable for data where stale values cause harm, such as account balances.

## 19: What is the app shell model?

The app shell is the minimal HTML, CSS and JavaScript needed to render the UI frame, precached so it loads instantly even offline. Content such as articles or records loads separately, from cache or network, and fills the shell. The model separates the fixed part of the app, which changes only on deploys, from the dynamic data, which changes per user or per request. It keeps first load fast on flaky networks and gives you a clear boundary for versioning.

## 20: What is a web app manifest?

The web app manifest is a JSON file, linked from HTML with a `<link rel="manifest">` tag, that describes the app for installation. It holds the name, short name, start URL, display mode, icons, theme colors and scope. Browsers use it to decide whether the site is installable and how the installed app looks. It is metadata only and does not add any caching or offline behavior by itself.

## 21: What manifest fields are needed for installability?

Chromium's installability criteria require a `name` or `short_name`, a `start_url`, a `display` value of `standalone`, `fullscreen`, `minimal-ui` or `window-controls-overlay`, and icons including a 192 by 192 and a 512 by 512 image. The site must also be served over HTTPS and register a service worker with a fetch handler, which was required in older versions of the criteria. Check the current criteria in the browser's install audit rather than relying on a memorized list, because they have changed over time.

## 22: What is the beforeinstallprompt event and what is its browser support?

`beforeinstallprompt` is a Chromium event that fires when the site meets the install criteria. You can cancel it with `preventDefault()`, save the event, and call `prompt()` on it later from a user gesture, such as a button tap. Safari on iOS and iPadOS does not fire this event, so you must show manual instructions there, such as "tap Share, then Add to Home Screen". Firefox also does not offer this prompt. Design the install flow so it degrades to instructions rather than failing silently.

```js
let deferredPrompt;
window.addEventListener("beforeinstallprompt", (event) => {
  event.preventDefault();
  deferredPrompt = event;
  installButton.hidden = false;
});

installButton.addEventListener("click", async () => {
  deferredPrompt?.prompt();
  deferredPrompt = null;
});
```

## 23: What is IndexedDB and when do you use it over Cache Storage?

IndexedDB is a transactional, asynchronous, object database built into the browser. It stores structured objects with indexes, supports range queries, and can hold data that is not an HTTP response. Use it for user generated records, offline edits, and any data you need to query or update individually. Use Cache Storage for HTTP responses and static files, where a request URL is the natural key.

## 24: What is localStorage and why is it a poor fit for offline data?

localStorage is a synchronous key-value store limited to strings, with a quota of a few megabytes per origin in most browsers. Its synchronous API blocks the main thread on each call, and it is not available inside service workers. For offline data, these limits make it unsuitable for queues, large lists or binary content. It can still hold small settings such as a theme choice or a feature flag.

## 25: What is the Background Sync API?

Background Sync lets a page register a sync tag with `registration.sync.register(tag)`, and the service worker receives a `sync` event when connectivity is available again, even if the page is closed. It exists so that a failed write can be retried later without the user keeping the tab open. Browser support is limited: Chromium-based browsers support it, while Safari and Firefox do not. Treat it as an enhancement and keep a fallback retry path in the page.

## 26: What is the Push API and what does it need?

The Push API lets a server send a message to a service worker through a push service run by the browser vendor, even when no page is open. The client creates a push subscription with `pushManager.subscribe()`, using the server's public VAPID key, and sends the resulting endpoint and keys to your backend. Your server then posts encrypted payloads to that endpoint. The browser shows a notification from the service worker's `push` handler.

## 27: What is the Notifications API?

The Notifications API lets a page or service worker display system notifications, and it has a permission model that the user grants or denies. `Notification.requestPermission()` asks for it, and `registration.showNotification()` displays one from a service worker, which is required for notifications triggered by push. Notifications are a user facing channel, so they need a clear reason and frequency limits.

## 28: What is VAPID?

VAPID, short for Voluntary Application Server Identification, is a standard that lets your server identify itself to a push service with a signed JSON Web Token and a public key. The public key is given to the client when it subscribes, and the matching private key stays on the server. Push services use it to tie subscriptions to your application and to allow you to reach them. Losing the private key means existing subscriptions can no longer be reached by that key pair.

## 29: What is navigation preload?

Navigation preload starts the network request for a navigation in parallel with the service worker boot, so the network does not wait for the worker to spin up. You enable it with `registration.navigationPreload.enable()` during `activate`, then read the result from `event.preloadResponse` in the fetch handler. It helps when the service worker is cold and the network is slow. Its benefit shrinks when the worker is always warm, so measure it before assuming a gain.

## 30: What is Workbox?

Workbox is a set of JavaScript libraries from Google that wraps common service worker patterns: precaching, routing, caching strategies, expiration, background sync and navigation preload. It also ships build tools that generate the precache manifest from your build output. It does not replace the service worker model; it packages the repetitive and error prone parts so that you write routing rules and strategy choices instead of raw `fetch` and `caches` code.

## 31: What is skipWaiting and what risk does it carry?

`self.skipWaiting()` tells a waiting service worker to activate as soon as it installs, instead of waiting for old tabs to close. It lets updates apply immediately, which helps when a security fix must reach users fast. The risk is that a page loaded from the old version can now talk to the new worker and new API. Pair it with a reload prompt or make API responses backwards compatible for a while.

## 32: What is clients.claim?

`clients.claim()` lets the active service worker take control of pages that are open and were not controlled by any worker, which is common on the first visit. Without it, a newly registered worker controls only pages loaded after activation. Combining `skipWaiting()` with `clients.claim()` gives immediate control of all open pages, which is a deliberate choice with the same trade offs as `skipWaiting()`.

## 33: What happens when cache.addAll fails during install?

`cache.addAll()` fetches every URL and only stores the cache if every request succeeds. If one asset returns a 404 or the network drops, the promise rejects, and the install fails, leaving the previous worker in control. This is useful for atomic precaching but makes the build output a single point of failure. Validate that every precached URL exists in the deployed build before publishing.

## 34: What is storage quota and how is it measured?

Storage quota is the amount of storage the browser allows an origin across Cache Storage, IndexedDB and other storage APIs. You can read approximate usage and quota with `navigator.storage.estimate()`, which returns `usage` and `quota` in bytes. Quotas are dynamic and depend on the browser, disk size and whether the storage is persistent. Treat the quota value as a hint and handle write failures in your code.

```js
const { usage, quota } = await navigator.storage.estimate();
const percentUsed = ((usage / quota) * 100).toFixed(1);
```

## 35: What is the difference between best-effort and persistent storage?

Best-effort storage can be evicted by the browser when the device runs low on disk space, and the user gets no warning. Persistent storage asks the browser not to evict the origin's data under normal pressure. Request it with `navigator.storage.persist()`, and check the result with `navigator.storage.persisted()`. Browsers decide whether to grant it based on heuristics such as engagement or installation, so do not assume the request will succeed.

## 36: What does a service worker do with a fetch event?

A `fetch` event fires for every network request the page makes in the worker's scope. The handler can call `event.respondWith()` with a response built from the cache, the network, or both. If the handler does not call `respondWith()`, the browser performs the request normally. This is the single place where caching strategies are applied, so routing rules should be explicit and easy to read.

## 37: What is the difference between a navigation request and a subresource request?

A navigation request is the request for an HTML document when the user loads or moves between pages, identified by `request.mode === 'navigate'`. A subresource request is for scripts, styles, images or API calls made by the page. Navigations need a fallback to an offline page or the app shell, while subresources can often fail quietly or use a placeholder. Mixing them in one handler is a common source of broken offline pages.

## 38: Why is Cache Storage keyed by request URL?

Cache Storage matches entries by the full request URL, including the query string, and by the `Request` method, which is `GET` for most cached entries. This means `/api/items?page=2` and `/api/items?page=3` are separate entries. Headers do not form part of the default key, so responses that vary by header need extra design, such as separate URLs or a custom key. Knowing the key rules prevents surprising cache misses and hits.

## 39: What is an opaque response and why does it matter for caching?

An opaque response is the result of a cross origin request made with `mode: 'no-cors'`, which the page or worker cannot read. Its status is reported as 0 and its body is hidden. You can cache it, but you cannot check whether it succeeded, so a cached error page can be stored as if it were valid. Avoid caching opaque responses from APIs you control, and use CORS for them.

## 40: How is a service worker different from a Web Worker?

A Web Worker is a script started by a page for a specific task, lives only while that page lives, and communicates through `postMessage`. A service worker is shared by all pages in its scope, outlives them, and handles network events and push events. The browser can terminate a service worker when idle and restart it on the next event. Use a Web Worker for heavy computation and a service worker for network mediation and background events.

## 41: When does the browser check for a service worker update?

The browser checks for an update when the user navigates to a page in scope, and also on push and sync events. It fetches the script and compares it byte by byte with the installed version, and if the bytes differ it starts installation of the new version. Browsers also cap how long they will rely on cached copies of the script, so keep `sw.js` served with `Cache-Control: no-cache` to make updates reliable.

## 42: What is cache busting?

Cache busting makes a client fetch a new file when its content changes, by changing its URL. The usual method is a content hash in the filename, such as `app.3f9c2a.js`, so a new deploy produces new URLs and the old cache entries are not reused by mistake. HTML and the service worker itself must not be cached with long lifetimes, because they point to the new hashed names.

## 43: What are content-hashed filenames and why do they help a service worker?

Content-hashed filenames include a hash of the file's contents in the name. Because a changed file gets a new name, a cache-first strategy can safely serve it forever with no expiration. A precache manifest built from these names is also exact: the service worker only refetches assets that changed. Without hashing, the worker needs revalidation or versioned cache names to avoid serving stale code.

## 44: What is a conflict in offline editing?

A conflict happens when two copies of the same record change independently and the system cannot apply both changes without choosing one. A common case is one user editing a document offline on a phone while another user edits it on a laptop. The sync layer must detect the conflict, usually by comparing a base version with the server version, and decide how to merge or which change wins. Conflicts are a data design problem more than a browser problem.

## 45: Why should an offline app show connection state to the user?

A user who edits offline should know whether their changes are saved locally, queued, or synced. A visible status such as "3 changes waiting to sync" prevents the user from closing the app and assuming work is lost. It also helps support teams explain behavior. Show state from the sync queue, not just from the browser's connectivity flag, because a device can be online with a failing server.

## 46: What is the difference between the online event and real connectivity?

`navigator.onLine` and the `online` and `offline` events report whether the device has a network interface connected to something, not whether your server is reachable. A captive portal, a broken VPN or a dead backend can all report `online` while requests fail. Use the events as a hint to trigger sync, and treat actual request success or failure as the source of truth for whether sync worked.

## 47: What is the Lighthouse PWA audit used for?

Lighthouse is a Chrome auditing tool that checks performance, accessibility, SEO and PWA criteria. Its PWA checks include manifest validity, service worker registration and an offline start response. Lighthouse is useful in CI to catch regressions in installability, but it does not test real offline behavior across a user journey. Pair it with manual or automated offline tests.

## 48: What is Periodic Background Sync?

Periodic Background Sync lets an installed PWA ask the browser to wake its service worker at intervals to refresh content, using a `periodicsync` event. Chromium supports it for installed apps, and the browser decides the actual frequency based on engagement and battery. Other browsers do not support it. Use it as a nice-to-have freshness boost, never as a guarantee that data updates on time.

## 49: What is a push subscription?

A push subscription is the object returned by `pushManager.subscribe()`. It holds the push service endpoint URL and the keys the server needs to encrypt payloads for that device and browser. Each browser and device pair gets a separate subscription, and the server must store these per user. Subscriptions can expire or be revoked by the browser, so the server must handle the failure response and remove stale rows.

## 50: How is the Cache Storage API different from the HTTP cache?

The HTTP cache is managed by the browser based on response headers such as `Cache-Control`, `ETag` and `Expires`, and you do not control its contents directly. Cache Storage is a script controlled store that you fill and read through the service worker, and it ignores most caching headers unless your code checks them. Use the HTTP cache for normal resources with good headers, and Cache Storage when you need offline access or custom rules.

# Moderate Questions (51-100)

## 51: How do you design a service worker update flow for users with open tabs?

Start with the assumption that some users keep a tab open for days, so the new worker will wait. Detect `registration.waiting` and show a non-blocking "Update available" banner. When the user accepts, post a `SKIP_WAITING` message to the waiting worker and reload on `controllerchange`. Avoid forced reloads in the middle of a form, because losing unsaved input is worse than a stale version. Keep API responses compatible across at least one release so old pages still work.

```js
navigator.serviceWorker.addEventListener("controllerchange", () => {
  window.location.reload();
});

// Called when the user accepts the update banner
function applyUpdate(registration) {
  registration.waiting?.postMessage({ type: "SKIP_WAITING" });
}
```

The waiting worker must listen for that message and call `self.skipWaiting()`.

## 52: How do you choose between cache-first and network-first per route?

Decide per route based on two questions: how often does the content change, and what is the cost of showing an old copy? Hashed static assets use cache-first because they never change under the same URL. API responses for lists and dashboards use network-first with a timeout, so users get fresh data when online and a cached copy when not. Personal or financial data often uses network-only with no caching, because a stale value can mislead the user. Write these rules in one route table so the choice is visible in review.

## 53: How do you implement stale-while-revalidate with Workbox?

Use the `StaleWhileRevalidate` strategy from `workbox-strategies`, register it with `registerRoute`, and give it a named cache so it can be managed separately. Add the `ExpirationPlugin` to limit entries and age, because a stale-while-revalidate cache has no natural limit. Cache only responses that succeed by setting `cacheableResponse` to `statuses: [0, 200]`, so error pages do not replace good data.

```js
import { registerRoute } from "workbox-routing";
import { StaleWhileRevalidate } from "workbox-strategies";
import { ExpirationPlugin } from "workbox-expiration";
import { CacheableResponsePlugin } from "workbox-cacheable-response";

registerRoute(
  ({ url }) => url.pathname.startsWith("/api/articles"),
  new StaleWhileRevalidate({
    cacheName: "articles",
    plugins: [
      new CacheableResponsePlugin({ statuses: [0, 200] }),
      new ExpirationPlugin({
        maxEntries: 100,
        maxAgeSeconds: 7 * 24 * 60 * 60,
      }),
    ],
  }),
);
```

## 54: How does Workbox precaching work with the build pipeline?

The build tool, usually `workbox-build`, `workbox-webpack-plugin` or `vite-plugin-pwa`, scans the output folder and writes a precache manifest: a list of URLs with revision hashes. At runtime, `precacheAndRoute(self.__WB_MANIFEST)` installs those entries and serves them cache-first. When a revision changes, Workbox fetches only the changed files and removes entries that no longer appear in the manifest. This keeps installs small and makes the cache match the deployed build exactly.

## 55: How do you avoid precache bloat in a large app?

Precache only the app shell and the routes a first-time user needs, and move other content into runtime caches with limits. Split large assets such as maps, PDFs and video out of the precache list and exclude them through the build tool's glob options. Track the total precache size in CI and fail the build above a budget. A big precache slows the first install and uses storage even for users who never open those routes.

## 56: How do you handle SPA navigation requests offline?

In a single page app, every deep link like `/orders/123` is a navigation request that the server would normally answer with `index.html`. Offline, the service worker has to answer the same way, so register a `NavigationRoute` in Workbox or a custom handler that returns the cached shell for any navigation that is not a file. Exclude API paths and static files from this rule so they do not return HTML by mistake. Test deep links after a hard reload while offline, because most bugs appear there.

## 57: How do you use navigation preload and when is it worth it?

Enable navigation preload in `activate`, then in the fetch handler for navigations use `event.preloadResponse` when it is available and fall back to the network or the cache otherwise. It is worth it when the service worker must start cold on each navigation and the network is slow. If your navigations are answered from the precache, the network request is never needed and the preload just adds a wasted request. Check the cache hit rate before enabling it.

```js
self.addEventListener("activate", (event) => {
  event.waitUntil(self.registration.navigationPreload?.enable());
});

self.addEventListener("fetch", (event) => {
  if (event.request.mode !== "navigate") return;
  event.respondWith(
    (async () => {
      const preload = await event.preloadResponse;
      return preload || fetch(event.request);
    })(),
  );
});
```

## 58: How do you implement Background Sync with a queue for failed writes?

Write each failed mutation into an IndexedDB outbox with its method, URL, body and an idempotency key, then register a sync tag. The `sync` event in the service worker reads the outbox in order and replays each request. On a success response, it deletes the entry; on a network error, it throws so the browser retries later; on a permanent client error, it moves the entry to a dead letter store. Workbox's `BackgroundSyncPlugin` implements the same idea for fetch requests, but it stores requests in IndexedDB, so the outbox design still matters for the UI.

## 59: Why should Background Sync be treated as best-effort?

The browser decides when a sync event fires, and it can delay or drop it based on battery, network conditions and the user's settings. Sync is not available in Safari or Firefox, and Chromium may skip it if the origin has low engagement. A user may also close the browser before the sync runs. The application must therefore show pending state, keep the outbox until the server confirms, and offer a manual retry when the app is opened.

## 60: How do Periodic Sync and its limits affect design?

Periodic Background Sync runs only for installed PWAs in supported Chromium browsers, and the interval is a hint that the browser can stretch. It needs a permission and cannot be relied on for timing. Design it as a freshness improvement, such as prefetching the latest headlines, and keep the foreground fetch path as the correct one. Never put business critical writes behind a periodic event.

## 61: How do you ask for push permission well on iOS?

On iOS and iPadOS 16.4 and later, push works only for web apps added to the Home Screen, and the permission request must come from a user gesture. Start with an in-app explanation that the user can dismiss, and call `Notification.requestPermission()` only after the user taps a clear "Turn on notifications" button. If the user denies, iOS does not show the system prompt again for that app, so send them to the Settings path instead. Detect standalone mode with `matchMedia('(display-mode: standalone)')` before offering push.

## 62: How do Web Push payloads work with encryption and the push service?

The server encrypts each payload with keys from the subscription, using the message encryption scheme from the Web Push standard, then sends it to the subscription endpoint with a VAPID authorization header. The push service holds the message and delivers it to the browser when the device is reachable, and the browser wakes the service worker to handle the `push` event. Payloads are size limited, so send an ID and fetch details in the worker. Use a library such as `web-push` in Node.js instead of writing the crypto yourself.

```js
import webpush from "web-push";

webpush.setVapidDetails(
  "mailto:ops@example.com",
  process.env.VAPID_PUBLIC_KEY,
  process.env.VAPID_PRIVATE_KEY,
);

await webpush.sendNotification(subscription, JSON.stringify({ id: orderId }), {
  TTL: 3600,
  urgency: "normal",
});
```

## 63: How do you handle expired push subscriptions?

A push service returns status 404 or 410 when a subscription is no longer valid, usually because the user uninstalled the app or revoked permission. Treat those responses as a signal to delete the subscription row, and log other failures for retry with backoff. Do not delete on transient errors such as 429 or 5xx. Refresh subscriptions when the client sees `pushsubscriptionchange` in the service worker and send the new endpoint to the server.

## 64: How do you design an IndexedDB schema for offline data?

Create one object store per entity, with a key path that matches the server identifier or a client generated UUID for records created offline. Add indexes for each query the UI runs, because IndexedDB cannot do ad hoc filtering. Keep a separate store for the outbox and another for sync metadata such as last sync cursor. Store a `version` field on each record so the sync layer can detect conflicts.

```js
import { openDB } from "idb";

const db = await openDB("field-app", 2, {
  upgrade(db, oldVersion) {
    if (oldVersion < 1) {
      const tasks = db.createObjectStore("tasks", { keyPath: "id" });
      tasks.createIndex("byStatus", "status");
    }
    if (oldVersion < 2) {
      db.createObjectStore("outbox", { keyPath: "id", autoIncrement: true });
    }
  },
});
```

## 65: How do you store large binary files like images offline?

IndexedDB can store `Blob` and `ArrayBuffer` values directly, which avoids base64 overhead and keeps large files out of the main thread. Store the file as a blob in its own object store keyed by ID, and keep metadata such as size, hash and mime type in the main store. Limit the number of files kept locally and show the user the total size. Cache Storage also works for image URLs that the app already fetches, which can be simpler for read only media.

## 66: How do you detect storage eviction and recover?

Browsers can evict best-effort storage without notice, so the app should detect missing data rather than assume it is there. On startup, compare the local database against the server's sync cursor, and if the local store is empty or the version differs, trigger a full resync. Eviction usually removes everything for an origin, flags included, so a local marker cannot reliably tell you data was lost. Rely on the server as the source of truth whenever possible. Explain the situation to the user if local data is missing and sync cannot restore it, such as unsynced edits lost to eviction.

## 67: How do you request persistent storage?

Call `navigator.storage.persist()` after the user has done something meaningful, such as saving their first record, and check `navigator.storage.persisted()` on later visits. Explain in the UI why the app keeps data on the device. Browsers decide to grant it on their own heuristics, and the result can change, so the app should work either way. Treat a denial as a reason to sync more often, not as an error.

## 68: How do you cache API responses with expiration and max entries?

Use a network-first or stale-while-revalidate strategy with `ExpirationPlugin`, setting both `maxEntries` and `maxAgeSeconds`. The entry limit bounds storage, and the age limit stops very old data from being served. For authenticated responses, make sure the cache key includes the user identity or clear the cache on logout, so one user's data is never served to another. Keep the limits per route so a large image cache does not push out small but important API responses.

## 69: How do you cache cross-origin resources safely?

Request cross-origin resources with CORS when you can, because then the response is readable and its status can be checked before caching. Opaque responses from `no-cors` requests cannot be validated, and a cached error page would be stored as if it were fine. For third party scripts, prefer to self host or avoid caching them in the service worker at all. Keep the cache allow list explicit by origin so an unexpected domain cannot fill the cache.

## 70: How do you handle auth tokens in an offline-capable app?

Keep access tokens in memory or in a short-lived cookie, and avoid putting long-lived refresh tokens in IndexedDB or Cache Storage, because any script in the origin can read them. The service worker can attach the token to requests from the outbox, but it should read it from a secure channel or request it from the page with a message. When a sync fails with 401, pause the queue, prompt the user to sign in, and resume after the token refresh. Never cache responses that contain another user's data.

## 71: How do you debug a service worker that serves stale code?

Start by checking which worker controls the page in DevTools, under Application, Service Workers, and whether a new version is waiting. Confirm that `sw.js` is served with `no-cache`, because a cached script hides the update. Look for the old cache names in Cache Storage and check that the precache manifest revision changed. Use "Update on reload" and "Bypass for network" during debugging, and remember that a closed tab does not release the old worker until all controlled pages are gone.

## 72: How do you use the DevTools Application panel for service workers?

The Application panel shows registered workers with their status, scope, source and update triggers. It lists Cache Storage entries with request, response and headers, and it shows IndexedDB databases with their object stores and records. The Offline checkbox in the Network tab simulates loss of network, and "Update on reload" forces the worker to fetch the script on each load. Use it to inspect the cache contents directly rather than guessing from the app's behavior.

## 73: How do you test offline behavior in automated tests?

Use Playwright with `context.setOffline(true)` to simulate loss of network in a real browser, and check that the app shell loads and that writes land in the outbox. Test the service worker by waiting for it to be active before going offline, because registration takes time. Add a test that restores connectivity and checks that the outbox drains to the server. Mock the server with a real endpoint instead of stubbing `fetch`, so the caching path is exercised.

```js
await page.goto("/");
await page.evaluate(() => navigator.serviceWorker.ready);
await context.setOffline(true);
await page.reload();
await expect(page.getByRole("heading", { name: "Tasks" })).toBeVisible();
```

## 74: How do you version caches and clean up old ones on activate?

Give each cache a version in its name, such as `articles-v3`, and keep a list of the names the current worker uses. In `activate`, call `caches.keys()` and delete any cache whose name is not in the list. This prevents old data from being read by new code and stops storage from growing forever. Workbox does this for precache entries automatically, but custom runtime caches still need explicit cleanup.

```js
const CURRENT = ["app-shell-v5", "articles-v3"];

self.addEventListener("activate", (event) => {
  event.waitUntil(
    caches
      .keys()
      .then((names) =>
        Promise.all(
          names
            .filter((n) => !CURRENT.includes(n))
            .map((n) => caches.delete(n)),
        ),
      ),
  );
});
```

## 75: How do you message between the page and the service worker?

Use `navigator.serviceWorker.controller.postMessage()` from the page and `self.addEventListener('message')` in the worker. For replies, use a `MessageChannel` and pass a port with the message, which keeps request and response paired. Use `clients.matchAll()` in the worker to notify open pages. Keep message types as constants in a shared module so typos do not silently break features.

```js
// page
const channel = new MessageChannel();
navigator.serviceWorker.controller.postMessage({ type: "GET_QUEUE_SIZE" }, [
  channel.port2,
]);
channel.port1.onmessage = (event) => console.log(event.data.size);

// service worker
self.addEventListener("message", (event) => {
  if (event.data?.type === "GET_QUEUE_SIZE") {
    event.ports[0].postMessage({ size: 0 });
  }
});
```

## 76: How do you show an install prompt on iOS where beforeinstallprompt is absent?

Detect iOS Safari that is not already in standalone mode, then show a small, dismissible card with two steps: tap the Share button, then choose Add to Home Screen. Store the dismissal in localStorage so the card does not return on every visit. Do not try to fake the prompt, and do not hide the feature behind the install flow, because iOS users can still use the site in a tab.

## 77: How do you design the manifest for install on Android and desktop?

Give the manifest a stable `id`, a `start_url` that loads the offline shell, and a `scope` that covers the whole app, because the `id` identifies the app across updates and changing it creates a second install. Provide 192 and 512 pixel PNG icons, plus a `maskable` icon so Android can crop it into its shape. Set `display` to `standalone` for an app-like window, and use `theme_color` and `background_color` for the splash screen and title bar. Test the install on Chrome desktop and on Android before each release.

```json
{
  "id": "/",
  "name": "Field Inspector",
  "short_name": "Inspector",
  "start_url": "/?source=pwa",
  "scope": "/",
  "display": "standalone",
  "theme_color": "#1d4ed8",
  "background_color": "#ffffff",
  "icons": [
    { "src": "/icons/192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icons/512.png", "sizes": "512x512", "type": "image/png" },
    {
      "src": "/icons/maskable.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "maskable"
    }
  ]
}
```

## 78: How do you detect standalone mode and use it in the app?

Check `window.matchMedia('(display-mode: standalone)').matches` and, on iOS Safari, the legacy `navigator.standalone` property. Use the result to decide whether to show install prompts, enable push, or change navigation. Do not change core behavior based on this check alone, because the same code should work in a browser tab. Log the mode with each session so you can see how much traffic comes from installed apps.

## 79: How do you do optimistic UI updates for offline writes?

Apply the change to the local store and re-render at once, then send the request through the outbox. Mark the record as pending so the UI can show a small indicator, and roll back only if the server rejects the change with a validation error. Rollbacks should be rare and explained to the user, so validate on the client with the same rules the server uses. Optimistic updates work best when the server response is a confirmation, not a new value the UI must show.

## 80: How do you make offline writes safe to retry with idempotency keys?

Generate a unique key on the client for each mutation, for example a UUID, and send it in a header such as `Idempotency-Key`. The server stores the key with the result and returns the same response for a repeated request. This matters because a request can reach the server, succeed, and lose its response when the connection drops, after which the client retries. Without the key, the retry creates a duplicate order or comment.

## 81: What is last-write-wins and what are its downsides?

Last-write-wins keeps the version with the latest timestamp and discards the other. It is simple to build and works for fields that rarely change in parallel, such as a user's profile photo. The downside is silent data loss when two people edit the same field, and it depends on clocks that can disagree across devices. Use it only where losing one of two edits is acceptable, and record the discarded value so support can recover it.

## 82: How do version vectors and CRDTs help with offline conflicts?

A version vector records, for each replica, how many changes it has seen, so the system can tell whether one edit happened before another or whether they are concurrent. A concurrent pair needs a merge rule. CRDTs are data types, such as counters, sets and text sequences, where merging concurrent changes is defined and always converges. They suit collaborative text and counters. They add complexity and storage overhead, so most business records are better served by a field level merge with a clear rule.

## 83: How do you handle partial sync and pagination offline?

Sync in pages with a cursor, and store the cursor with the data so the next run continues where the last one stopped. Mark which ranges are complete, so the UI does not show a partial list as full. For large datasets, sync only the records the user is likely to need, such as the last 30 days or the assigned work items, and offer a manual "download more" action. Show a clear indicator when the local dataset is partial.

## 84: How do you prefetch content for offline reading?

Fetch the content the user is likely to read while online, such as the top articles of the day, and store it in IndexedDB or a named cache. Run this when the app is idle and on Wi-Fi where you can detect it, and cap the total size. Use a manifest of content IDs so the cache can be pruned as items age out. Tell the user what is available offline so they trust it.

## 85: How do you split a large precache into smaller caches?

Put the shell and the critical routes in the precache, and load secondary features behind route based code splitting with a runtime cache. Each lazy chunk gets cached on first use with a cache first strategy because its filename is hashed. This keeps the first install fast and lets the cache grow with real usage. Set expiration on the lazy cache so unused features eventually release storage.

## 86: How do you cache responsive images?

Serve images through a cache first strategy keyed by the full URL, including the width parameter that the CDN uses for resizing. Keep a limit on entries, because each size is a separate cache entry. Use `srcset` and `sizes` in HTML so the browser picks the right size, and make sure the service worker caches the variant the browser chose, not a single canonical image. Otherwise offline users see blank images on different screen sizes.

## 87: How do you handle a 401 response when the session expires offline?

An offline app can hold data past the token lifetime, so the sync queue will eventually get a 401. Stop replaying requests, keep the outbox intact, and show the user a sign-in prompt that preserves their pending changes. After sign in, resume the queue with the new token. Do not delete the outbox on 401, because that discards work the user did offline.

## 88: How do you report service worker errors from production users?

Wrap the handlers in a try and catch that sends the error, the request URL and the worker version to your logging endpoint, using a `fetch` with `keepalive` or a queued log in IndexedDB if the network is down. Listen for `unhandledrejection` and `error` events inside the worker. Include the cache names and the version in each report so you can see which release a failure belongs to. Sample high volume events to limit cost.

## 89: How do you design fallback responses for failed fetches?

For navigations, return the cached shell or a static offline page with a clear message and a retry button. For API calls, return a cached response if one exists, or a structured JSON error that the client can recognize as offline, rather than an empty 200. For images, return a small placeholder so the layout does not break. Define these fallbacks in one place and test each route with the network disabled.

## 90: How do service workers work across micro frontends or multiple scopes?

A service worker controls one scope, and two apps on the same origin under different paths can each register their own worker. Two workers on overlapping scopes compete for the same requests, so avoid that layout. The usual approach is one shell worker at the origin root that routes requests to shared caches, and each micro frontend contributes its precache list at build time. Coordinate the update flow so the shell does not reload while a micro frontend has unsaved state.

## 91: How do you combine a service worker with a CDN and cache headers?

The CDN caches what the browser fetches, and the service worker caches what the browser needs offline, so both layers need correct rules. Serve hashed assets with `Cache-Control: public, max-age=31536000, immutable`, serve `index.html` and `sw.js` with `no-cache`, and keep API responses private or uncached at the CDN. Purge the CDN for the HTML entry on deploy if your CDN caches it. Otherwise a new worker can point to old hashed assets that are gone.

## 92: Can one service worker serve several subdomains?

No. A service worker is bound to one origin, which includes the scheme, host and port, so `app.example.com` and `admin.example.com` each need their own worker and their own caches. Sharing a worker across subdomains requires a single origin or an iframe based approach that has its own storage partitioning issues. Design separate apps as separate origins, and share data through an API rather than through the worker.

## 93: How do you design notifications so they are not spammy?

Send a notification only when the user needs to act or when a change matters to them, and let users choose categories and quiet hours. Collapse related events into one notification using a `tag`, so a stream of updates replaces the previous notification instead of stacking. Keep a per-user frequency cap on the server. Track opt out and mute rates, because a rising mute rate is the earliest sign that the messages are not useful.

## 94: How do you use notification actions and click handling?

Pass an `actions` array to `showNotification()` for short buttons such as "Reply" or "Mark done", and handle them with the `notificationclick` event, which exposes `event.action`. In the click handler, call `event.notification.close()` and open or focus a window with `clients.matchAll()` before calling `clients.openWindow()`. Action buttons are not supported on every platform, so the main click must do something useful on its own.

```js
self.addEventListener("notificationclick", (event) => {
  event.notification.close();
  const url = event.notification.data?.url || "/";
  event.waitUntil(
    clients
      .matchAll({ type: "window", includeUncontrolled: true })
      .then((windows) => {
        const existing = windows.find((w) => w.url.includes(url));
        return existing ? existing.focus() : clients.openWindow(url);
      }),
  );
});
```

## 95: What is the Badging API and where is it used?

The Badging API sets a number or dot on the installed app's icon through `navigator.setAppBadge(count)` and clears it with `navigator.clearAppBadge()`. It is useful for showing unread counts without a push notification. Support is limited to some platforms and installed apps, so feature detect it and keep the in app count as the source of truth. Update the badge from the service worker when a push changes the count, so it stays correct while the app is closed.

## 96: How do the share target and file handlers work in the manifest?

The `share_target` member lets an installed app appear in the operating system share sheet, and the `file_handlers` member lets it open specific file types. The manifest declares the method, the parameters and the accepted types, and the service worker handles the incoming POST so the data reaches the app. Support differs by platform, so check the current support before promising the feature. Validate and size limit every shared file, because it arrives from another app.

## 97: Is Workbox worth its size and abstraction cost?

Workbox adds bundle size only in the service worker, not in the page, and its modules are small and tree shakeable. The benefit is tested precaching, expiration and background sync, which are easy to get wrong by hand. The cost is one more layer to learn and debug, and its abstractions can hide what the worker does. For a small app with one or two routes, a hand written worker can be simpler. For anything with several strategies, Workbox usually pays for itself.

## 98: How do you structure the service worker file in a bundled app?

Keep the service worker source in its own entry point, compile it with the same build as the app, and inject the precache manifest at build time, instead of writing a plain file by hand. Keep routing rules in a separate module with pure functions so they can be unit tested. Name the output `sw.js` at the origin root, because the scope depends on its location. Make sure the bundler does not hash the service worker filename, or the registration path breaks.

## 99: How do you test an update path end to end?

Build version one, load it in a browser, then deploy version two to a test server and check that the waiting worker appears and the banner shows. Accept the update and confirm the page reloads on the new version and that old caches are removed. Run the test with an open form to confirm the banner does not discard unsaved input. Automate it with Playwright by serving two builds and switching the server between them.

## 100: How do you measure offline performance and cache hit rate?

Log each fetch decision as one of cache hit, network hit, or fallback, with the route name and the latency, sampling if traffic is high. Compute the cache hit rate per route and compare first load time with and without the worker in a field tool such as the Web Vitals library. Track storage usage per user from `navigator.storage.estimate()` and the failure rate of the sync queue. These numbers show whether the offline design helps users, which a lab test alone cannot prove.

# Advanced Questions (101-150)

## 101: Design an offline-capable field-work app for inspectors with intermittent connectivity.

Start from the work: inspectors visit sites with no signal for hours, fill checklists and photograph defects, then sync when they return to a van or office. The client is offline-first. The app shell is precached, assignments and reference data are synced into IndexedDB with a cursor, and every edit is written locally with a client UUID, a local timestamp and a base version of the record it changed. Photos are stored as blobs and uploaded in a separate queue with resumable chunks, so a large file does not block checklist sync. The server exposes a delta endpoint that returns changed records since a cursor, plus an endpoint for batched mutations that accepts idempotency keys and returns per-item results. Conflicts are rare because each inspector owns their assignments, so a field-level merge with a "needs review" state covers the remaining cases. Storage is requested as persistent on first save, and the app warns when the device is near quota. Observability is a local event log that uploads when connectivity returns, so support can reconstruct what happened on site.

## 102: Design an offline-first news reader with background refresh.

Separate what must be fresh from what can be stale. The shell and the article reader are precached, and the front page and section lists use stale-while-revalidate with a short max age, so opening the app is instant. Articles opened by the user are stored in IndexedDB with a size and count budget and evicted by least recent use, with pinned articles exempt. Prefetch the top stories when the app is idle and online, and keep a manifest of IDs so the cache can be pruned. Background refresh uses Periodic Background Sync where it is supported to fetch the front page, and the foreground refresh is the correct path everywhere else. The article body is the expensive part, so use the image CDN's responsive variants and cache only the variants the reader used. Read state and bookmarks are small mutations, so they go through the outbox with last-write-wins on a per-article field, which is acceptable for this data. Expect stale content in the list view and show "updated 12 minutes ago" so the user knows the age.

## 103: Design an offline-capable e-commerce catalog and cart.

Split the flows by their correctness needs. Browsing the catalog is read heavy and tolerant of staleness, so use stale-while-revalidate for listing pages and product pages with a cache keyed by product ID and a version, and precache only the category landing pages. The cart is local state in IndexedDB, synced to the server when online, and it can be edited offline. Prices, stock and tax are never trusted from the cache: the checkout request always goes to the network, and the server recalculates totals and returns the authoritative price before payment. Use network-only for account, order and payment routes, and never cache their responses. Offline, the user can browse and build a cart, and the app should say clearly that checkout requires a connection. When the cart syncs, the server reconciles items that are out of stock or repriced and tells the user what changed. Payment idempotency keys protect against double charges when a request succeeds on the server but the response is lost.

## 104: How do you design the storage layer so eviction does not lose user data?

Eviction removes origin data under pressure, so the design must keep the server authoritative for anything that matters and treat the device as a cache with unsynced work. Keep the outbox as the only place where unsynced writes exist, and make sure it is never evicted: request persistent storage, and show the user the count of pending changes. Store reference data that can be re-downloaded in a separate, clearly bounded store, so eviction of that data costs only time. Write the outbox entry before the UI reports success, so a crash between the two cannot lose a change. When the app starts, compare local state with the server cursor and resync anything missing. Document which data is durable on device and which is a cache, so product decisions are made deliberately.

## 105: How do you model the failure modes of a sync queue?

List the states a mutation can be in: pending, in flight, succeeded, failed with a retryable error, failed with a permanent error, and conflicted. Each transition has a cause. Lost connectivity or a 5xx leaves the item pending with backoff. A 4xx with a validation reason moves it to a dead letter state for the user to fix. A 409 or a version mismatch moves it to conflicted and invokes the merge logic. Crashes during in flight leave the item marked in flight on restart, so the queue must treat in flight as pending and rely on idempotency keys to avoid duplicates. Write tests for each transition and for the crash between sending and recording the response.

## 106: How do you bound sync queue growth and handle poison messages?

A poison message is an entry that always fails, such as a payload the server rejects because of a schema change, and it blocks everything behind it if the queue is strictly ordered. Use per-entity ordering rather than a global order where possible, so one bad record does not stall unrelated work. After a fixed number of attempts with exponential backoff, move the entry to a dead letter store and surface it to the user with a repair action. Cap the queue size and show a warning before it reaches the cap, because a device that has been offline for weeks can otherwise fill storage. Compaction can merge several pending updates to the same record into one, which reduces both size and replay time.

## 107: How do you roll out a service worker update to millions of clients?

A new worker reaches users gradually as they navigate, so the rollout is a distributed system with mixed versions in the field. Deploy the server changes first in a backwards compatible way, so old workers and pages still work. Publish the new worker and its assets behind a version marker that the server can check, and use a staged rollout by percentage for the release, with the ability to pause it. Monitor install and activate error rates, cache error counts and API errors by worker version. Keep the shell small so that a failed update costs little. Plan for users who never reload: they keep the old version until their tab closes, which is a long tail you must support.

## 108: How do you handle breaking API changes when old service workers still run?

An old service worker can keep serving cached pages and sending requests in an old format for weeks, because users do not open the app often. Treat the API as a contract with every worker version that might be alive, which means additive changes first, then a deprecation period, then removal. Include the client version in request headers, so the server can return a clear "upgrade required" response that the app handles gracefully. Keep the outbox payload format versioned, and migrate queued entries after an update rather than assuming they match the current shape. Set the removal date based on the longest realistic gap between a user's visits.

## 109: How do you handle IndexedDB schema migrations across versions?

IndexedDB upgrades happen only when the version number increases, inside an upgrade transaction in `onupgradeneeded` or the `upgrade` callback. Write migrations as a sequence keyed by old version, so a user who skipped two releases runs every step in order. Create new stores and indexes in the upgrade, and move data in a separate step where the old data is read and rewritten, because the upgrade transaction blocks other access. Keep migrations idempotent and test them by creating a database at each old version and opening it with the new code. Never delete the outbox store during a migration without first draining it.

## 110: How does the IndexedDB upgrade transaction work and what blocks it?

When a version increase is requested, the browser fires `versionchange` on other open connections to the same database, and the upgrade waits until those connections close. If another tab keeps an old connection open and does not handle `versionchange`, the upgrade is blocked and the `blocked` event fires. The app should close its connection on `versionchange` and reopen after the upgrade. Only one version change runs at a time, and any error in the upgrade aborts it, leaving the database at the old version.

## 111: How do you prevent cache poisoning and stale-cache attacks?

Cache poisoning happens when an attacker gets a malicious or wrong response stored under a URL that the worker trusts, such as through an open redirect, a reflected parameter or a CDN misconfiguration. Limit caching to known paths and origins, and never cache responses that set cookies, return `Set-Cookie`, or depend on request headers you have not included in the key. Validate responses before caching by checking status, content type and a schema for JSON. Stale-cache attacks reuse a valid old response for a user whose permission was removed, so clear user scoped caches on logout and set maximum ages on sensitive data.

## 112: How do you protect the service worker scope against XSS?

A service worker can intercept every request in its scope, so an XSS on any page in that scope can register a new worker or change what is cached. Use a strict Content Security Policy with no inline scripts and a nonce or hash for allowed scripts, and restrict `script-src` to your own origin. Avoid `eval`, untrusted JSON loaded as script, and user controlled URLs in `importScripts` or in registration. Review any user generated content that is rendered on the same origin, because it has the same power as the page.

## 113: What does the Service-Worker-Allowed header do and when is it risky?

The `Service-Worker-Allowed` response header lets the server permit a service worker script in a path higher than its own location, which the default scope rules would not allow. It is risky because a script in a low path can then control a broader part of the origin. Set it only when the script is known to be trusted and the wider scope is intended. Prefer placing the script at the top of the scope it needs, so the header is not required.

## 114: How do you handle the Cache Storage quota on Safari and iOS?

Safari applies stricter storage rules than Chromium, and its limits for script written storage differ by context, including whether the site is installed to the Home Screen. Script written data can be removed after a period without user interaction in Safari tabs, so do not rely on the cache alone for data the user created. Keep the cache small and budgeted, and make sure the app can rebuild its cache from the server. Test on a real device with a long gap between visits, because emulators do not reproduce the eviction timing.

## 115: How do you design real-time features when the app is offline most of the time?

Real-time channels such as WebSocket or Server-Sent Events do not work offline, and they keep the connection open in a way that drains battery. Use them only while the app is in the foreground and online, and use push or periodic sync to deliver updates when the app is closed. When the connection returns, fetch the delta since the last cursor rather than replaying every event, because events missed during the outage cannot be replayed reliably. Treat real-time events as hints to sync, not as the source of truth, so the local store converges even if an event is lost.

## 116: How do you design server side support for offline clients?

The server needs delta sync, tombstones and per-client cursors. Delta sync returns records changed after a cursor, which is a server side version or timestamp and not the client clock. Deletions are kept as tombstones for a retention period, so a client that was offline can learn that a record was removed. Each mutation endpoint accepts idempotency keys and returns the current server version of the record, so the client can detect conflicts. Retention for tombstones must be longer than the longest expected offline period, or deleted records return to devices that were away.

## 117: How do you design conflict resolution using hybrid logical clocks?

Wall clocks on phones are unreliable, so ordering edits by device time causes wrong winners. A hybrid logical clock combines physical time with a logical counter so that each event gets a timestamp that respects causality and stays close to real time. The server assigns or merges these timestamps when it receives changes, so the order is consistent across devices. HLCs help last-write-wins and merge decisions stay consistent, but they do not solve semantic conflicts, such as two people editing different sentences of one paragraph. Those still need a field or operation level rule.

## 118: How do you design a three-way merge for offline document edits?

A three-way merge uses the common ancestor, which is the base version the client edited from, plus the local version and the server version. Each changed field or block is compared with the base, so changes that touch different parts merge automatically and changes to the same part become conflicts. Store the base version with each local edit so the merge has its ancestor even after many offline changes. For rich text, merge at the block or operation level, because character level merges create confusing results. Show the user both versions for true conflicts and keep the losing version recoverable.

## 119: How do you handle clock skew on offline devices?

Devices can report times that are minutes or days off, because users change clocks or batteries reset. Never use device time as the sole ordering key for business rules or for expiry checks that matter. Record the device time for display, and let the server assign the authoritative time on receipt. Compare the server time from a response header against the device clock on each sync and warn the user if they differ by a large margin. For offline expiry such as a session or a coupon, store the server issued expiry and only check it against the device clock as an approximation.

## 120: How do you design authorization for offline data on the device?

Anything stored on the device is readable by anyone who can use the device, so the cache must hold only what the signed in user is allowed to see. Scope all local stores by user ID, so a second user on the same browser does not see the first user's data. Enforce authorization on the server for every mutation, because the client's copy of a permission can be stale or edited. When a user loses access, the server sends a tombstone or a revocation signal, and the client purges that data on the next sync. Sensitive records can be kept out of the device entirely.

## 121: How do you handle logout and data wipe on shared devices?

Logout must remove user scoped data: delete the user's IndexedDB databases, clear user scoped named caches, and unregister push subscriptions on the server. Do not rely on the app's own cleanup, because an error in one step leaves data behind, so run the wipe as a single function and log each step. Keep the outbox unsent only if the user confirms that pending changes will be lost, because logout otherwise discards work. Shared devices need a short maximum age and a sign-out on inactivity, so a forgotten session cannot expose stored data.

## 122: How do you encrypt data at rest in IndexedDB?

IndexedDB has no built in encryption, so encrypt sensitive values before writing them with the Web Crypto API, using AES-GCM and a key that is not stored next to the ciphertext. A key derived from the user's passphrase with PBKDF2 or a similar function keeps the data unreadable without the passphrase, but it adds friction for offline use. Non extractable keys can be stored in IndexedDB as `CryptoKey` objects, which protects them from script reads but not from a compromised origin. Be honest in the design that browser encryption protects against casual access and not against malware on the device.

```js
async function encryptValue(key, plaintext) {
  const iv = crypto.getRandomValues(new Uint8Array(12));
  const data = new TextEncoder().encode(plaintext);
  const cipher = await crypto.subtle.encrypt(
    { name: "AES-GCM", iv },
    key,
    data,
  );
  return { iv, cipher };
}
```

## 123: How do you design Web Push fan out at scale?

A push campaign to millions of subscriptions is a fan out job that must not block the request path. Store subscriptions in a sharded table keyed by user, and publish notification jobs to a queue. Workers read the queue in batches, send to the push service with bounded concurrency, and respect per endpoint rate limits. Track delivery outcomes and remove dead endpoints. Stagger sends by time zone and by user preference, and enforce a per user frequency cap before enqueueing, so the cost is controlled before the push service is called.

## 124: How do you handle push delivery failures, TTL and urgency?

The TTL header tells the push service how long to hold a message if the device is unreachable, and an expired message is dropped. Set TTL to the time after which the message is no longer useful, so a stale "your order is ready" message does not arrive a day later. The `Urgency` header lets the push service prioritize and can save battery by batching low urgency messages. Retry only on transient responses with backoff, and treat 404 and 410 as subscription removal. Log the status codes per push service, because each vendor has its own limits and behaviors.

## 125: How do you design the backend for Web Push and rotate VAPID keys?

Store the VAPID public and private keys in a secret manager, and sign requests with the current key. Rotating VAPID keys is hard because existing subscriptions were created with the old public key, and the push service ties them to that key. A safe rotation keeps the old key pair available for signing until subscriptions have been refreshed, and the client re-subscribes on the next visit or on `pushsubscriptionchange`. Avoid rotating keys without a plan, because a mistake makes every subscription fail at once.

## 126: How do you handle a service worker that gets stuck in the waiting state?

A worker stays in waiting when controlled pages never close, which is common with a tab that is left open for days or with a kiosk device. Give the app a way to ask the waiting worker to take over, such as the update banner, and let the server tell the client a required update exists so the banner is not optional. Measure the waiting duration in production with a timestamp in the page, and alert when the median is high. Avoid relying on users to close tabs, because you cannot control that behavior.

## 127: How does the update check interact with HTTP caching of sw.js?

The browser checks `sw.js` for changes by fetching it, and it is expected to bypass the HTTP cache for that check, but intermediaries and CDNs may still cache it. If an old copy of the script is served, the browser sees no change and the update never starts, which looks like a stuck release. Serve `sw.js` with `Cache-Control: no-cache` and make sure the CDN does not cache it beyond that. Verify the response headers after every deploy, because a CDN rule can change the behavior without any code change.

## 128: How do you roll back a bad service worker release?

A rollback is itself a new worker that must be installed, so the fix path depends on the failure. If the new worker is broken, publish a corrected version quickly, because users with the bad worker will not go back to an older one automatically. Keep a kill switch: a tiny worker that unregisters itself and clears caches, and make sure the page can request it through a server flag. Test the kill switch before you need it, and remember that unregistering does not run for users whose tabs never reload.

## 129: How do you design a precache manifest for multi-page apps with long-lived caches?

Multi-page apps produce many HTML files with links to hashed assets, and the manifest must include each page and its assets without pulling every page into the first install. Precache the entry pages and the shared assets, and use runtime caching for the rest with a strategy suited to the page type. Give HTML pages a short-lived cache, because the HTML points to asset names that change on deploy. When the HTML is older than the assets, the page can reference missing files, so validate that the cache for each page matches its asset versions.

## 130: How do you handle streaming responses in a service worker?

A streamed response, such as server rendered HTML or a text stream from an API, can be passed through `respondWith` and cached only after the stream completes. Caching a response consumes its body, so use `response.clone()` before putting one copy in the cache and returning the other. Partial or aborted streams must not be cached, so check that the stream finished. For long streams, prefer a fast first byte and cache the finished result separately.

```js
const response = await fetch(event.request);
if (response.ok) {
  const copy = response.clone();
  event.waitUntil(
    caches.open("pages").then((cache) => cache.put(event.request, copy)),
  );
}
return response;
```

## 131: How do you handle range requests for offline video and audio?

Media players request byte ranges, and a cached full file must answer those ranges with status 206. `Cache.match` returns the full response for a plain request, so the worker must slice the stored blob for ranged requests itself. The simpler design is to store media as a blob in IndexedDB, create an object URL, and let the player read it without the worker handling ranges. Check that seeking works on Safari, which is strict about range responses.

## 132: How do you build a background sync pipeline that survives browser restarts?

The outbox lives in IndexedDB, so it survives restarts, and the sync registration is best effort, so a restart can drop it. On startup, the app checks the outbox and drains it if connectivity is available, and the service worker's `sync` event is an optimization, not the mechanism. Each item carries its attempt count and next retry time, so restarts do not reset backoff. Use the outbox's own state machine so a half sent request is detected and handled through idempotency keys. Test by killing the browser during a large sync and checking that nothing is lost or duplicated.

## 133: How do you reduce time to interactive with service worker caching?

Cache the shell and the bundles needed for the first screen with a cache first strategy, so the second visit does not wait for the network. Keep the service worker script small and avoid heavy work in the install event, because a long install delays the first controlled response. Use navigation preload only if the worker is cold often, and measure. Split code so the first render needs little JavaScript, because cached bytes still have to be parsed and executed.

## 134: How do you use streams and response cloning carefully?

A `Response` body can be read only once, so cloning is required when the same body is used for the page and for the cache. Clone before reading, and avoid cloning large bodies in memory when a streaming approach is possible. Cloning a stream with `tee` duplicates the data, which can double memory usage on large downloads. Keep the cache write off the critical path with `waitUntil`, so the response is not delayed by storage.

## 135: What are the memory, CPU and termination limits of a service worker?

The browser can terminate a service worker when it is idle, when it has run too long in an event, or when the device is under pressure, so no state can live only in memory. Any event handler that takes too long, especially in `install` or `activate`, risks termination before it finishes. Heavy work such as parsing a large dataset should be split into chunks that save progress to IndexedDB. Design every event handler to be resumable and every long operation to store its progress.

## 136: What happens if a service worker is terminated during waitUntil?

`waitUntil` extends the event lifetime until its promise settles, which keeps the worker alive, but the browser still enforces a time limit. If the worker is terminated before the promise resolves, the work is lost, and the browser may retry the event later for sync and push. Make each unit of work idempotent and checkpointed, so a retry does not duplicate or corrupt data. Do not chain many unrelated operations under one `waitUntil`, because a single slow step can fail the whole batch.

## 137: How do you observe offline behavior on the server without flooding it?

The server cannot see requests that never arrive, so it must infer offline use from the sync pattern: a burst of uploads after a long gap, or a cursor that falls far behind. Log sync sessions with a summary, such as the number of mutations, the time offline and the failure count, and sample detailed traces. Do not log each offline navigation, because it is local and would add cost without value. Alert on a rise in sync failures or conflicts, which points to a regression in the client or the server contract.

## 138: How do you version and cache localized assets?

Each locale's assets need their own hashed names and a clear precache policy. Precache only the user's current language, chosen from the language setting, and fetch other locales on demand with runtime caching. Store the locale in the cache name or in the URL, so switching languages does not serve text from the wrong locale. When a translation file changes, its hash changes, which makes cache busting automatic.

## 139: How do you design graceful degradation across Chrome, Safari and Firefox?

Build the core offline experience on features all three support, such as the Cache Storage API, IndexedDB and fetch, and treat Background Sync, Periodic Sync, Badging and install prompts as enhancements. Detect each feature at runtime, and provide a visible fallback for each, such as manual sync buttons and install instructions. Test in each engine on real devices, because Safari on iOS behaves differently from Safari on macOS. Document the support matrix for the product team, so feature promises match what each platform can do.

## 140: Design a PWA rollout plan for an enterprise with managed devices and no app store.

Start with the device profile: company managed laptops and tablets, a fixed browser version, and a policy that controls which sites can be installed. Install the PWA through the organization's device management policy, so users get it without an app store, and set the start URL and scope through the manifest. Use a staged rollout by department, with a feedback channel and a rollback plan using the kill switch. Storage is managed by IT, so check that persistent storage is allowed by the policy and that the app works if it is not. Define the support process for offline data issues, since users will report missing data and the team must know how to inspect the local store.

## 141: How do you handle geolocation and sensor data offline?

The device can capture location and sensor readings offline, but the browser's geolocation API needs a fix from the device, which may not be available indoors or in remote areas. Store each reading with its capture time, accuracy and a source tag, and send them through the outbox in order. Do not treat the last known location as current; show its age and accuracy. Ask for permission only when the feature is used, and stop watching when the user leaves the screen to save battery.

## 142: How do you handle camera and file uploads offline?

Capture the image or file locally into IndexedDB as a blob, record the metadata, and upload it later through a separate queue. Large uploads should use chunks with resume support, so a dropped connection does not restart the whole transfer. Compress images on the device before storing them, with a size budget set per record. Check the total storage size before accepting a new capture, and warn the user when the device is near the limit.

## 143: How do you manage data use and battery cost for offline sync?

Background sync and push both spend battery and mobile data, so the sync policy must be explicit. Batch uploads, prefer Wi-Fi for large media, and use a backoff that grows after failures instead of retrying on every event. Let users choose whether media syncs on cellular data, and show how much data a sync will use. Measure the number of wake ups and bytes per user, because these costs are invisible in a lab test.

## 144: How do you design the cache key for responses that vary by header?

The default Cache Storage key ignores headers, so a response that varies by `Accept-Language` or `Authorization` can be served to the wrong client. Build a custom key that includes the varying value, such as a normalized URL with a language parameter, and store it as a synthetic request in the cache. Make sure the key does not include secrets such as tokens, because the cache is readable by the origin's scripts. Prefer separate URLs over headers, because they are simpler to reason about and to purge.

```js
function keyFor(request, locale) {
  const url = new URL(request.url);
  url.searchParams.set("lang", locale);
  return new Request(url.toString());
}
```

## 145: How do you handle GDPR and data deletion for personal data cached on devices?

Personal data cached on a device is still personal data, so the deletion process must include the client. When a user requests deletion, the server marks the account, the client wipes user scoped stores on the next sync, and the push subscriptions are removed. Keep a record of the deletion request and its completion without storing the personal data itself. Explain in the privacy policy what is stored on the device and for how long, and limit the retention of cached personal data to the minimum the feature needs.

## 146: How do you test service workers under failure injection?

Simulate the failures that matter: network loss mid request, a 500 from the API, a timeout, a corrupted cache entry, an update that fails install, and a quota error on write. Use a proxy such as a test server that can drop or delay responses, and check that the app shows the right state and the outbox keeps the data. Inject quota errors by filling storage in a test profile. Run these tests in CI on each release, because they catch regressions that normal happy path tests miss.

## 147: When should you choose a PWA over a native app for an offline-heavy product?

Choose a PWA when the product must reach users through a link with no install step, when the team ships web code only, and when the needed device features are available in the browser. Choose a native app when the product needs background execution that the browser does not offer, deep device integration, or reliable background sync and push on iOS. Offline heavy products can work as PWAs if the data is modest and the sync is designed carefully. Weigh the iOS limits against the cost of two codebases, and decide based on the features your users need most.

## 148: What happens if the user installs the PWA and the origin changes domain?

The installed app is tied to its manifest `id` and its origin, so a move to a new domain creates a new app for the browser. The old install keeps its own storage and service worker, and it will not receive updates for the new origin. Plan a redirect from the old domain that keeps the user in the app where possible, and communicate the change in the app before it happens. Because data is stored per origin, users need a sync path that moves their local data or rebuilds it from the server.

## 149: How do you design an offline-capable checkout that must not double charge?

Checkout cannot run fully offline because payment needs the server and the processor, so the app should queue the intent, not the charge. Save the cart and address locally, then require a connection to submit the order. When the user taps pay, create a server side order with an idempotency key stored in the outbox before the request is sent. If the response is lost, the retry with the same key returns the original result. Show the user the order status from the server, not from local state, so they never see a success that the server did not confirm.

## 150: How do you run a post-incident review for a bad service worker release?

Start with the timeline: when the release went out, when the error rate changed, and when the rollback or kill switch took effect. Identify the cohort affected by worker version, browser and platform, and whether affected users could recover their data. Find the root cause in the release process, such as a missing test for install failure, a CDN caching sw.js, or an API change that broke old workers. Record the fixes as changes to the rollout gates, the test suite and the monitoring, not only as a code patch.
