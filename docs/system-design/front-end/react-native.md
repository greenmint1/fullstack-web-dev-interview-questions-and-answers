# System Design with React Native Interview Questions and Answers

_Last updated: December 13, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. It treats React Native as a system design topic, covering architecture, local data, sync, networking, releases and operations, rather than basic syntax. Answers target the New Architecture (Fabric, TurboModules and JSI, which are always on from React Native 0.82) and current Expo practices such as Expo Router, EAS Update and expo-sqlite.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is React Native and how does its architecture differ from a web app?](#1-what-is-react-native-and-how-does-its-architecture-differ-from-a-web-app)
- [2: What is the New Architecture in React Native?](#2-what-is-the-new-architecture-in-react-native)
- [3: What is Fabric and what problem does it solve?](#3-what-is-fabric-and-what-problem-does-it-solve)
- [4: What are TurboModules?](#4-what-are-turbomodules)
- [5: What is JSI and why does the New Architecture depend on it?](#5-what-is-jsi-and-why-does-the-new-architecture-depend-on-it)
- [6: What was the bridge in the legacy architecture and why was it a bottleneck?](#6-what-was-the-bridge-in-the-legacy-architecture-and-why-was-it-a-bottleneck)
- [7: What is Hermes and why do mobile apps use it?](#7-what-is-hermes-and-why-do-mobile-apps-use-it)
- [8: What is Expo and when should a team choose it over bare React Native?](#8-what-is-expo-and-when-should-a-team-choose-it-over-bare-react-native)
- [9: What is a development build and how does it differ from Expo Go?](#9-what-is-a-development-build-and-how-does-it-differ-from-expo-go)
- [10: How does Expo Router map files to routes?](#10-how-does-expo-router-map-files-to-routes)
- [11: What is the difference between a stack navigator and a tab navigator in system design?](#11-what-is-the-difference-between-a-stack-navigator-and-a-tab-navigator-in-system-design)
- [12: What is offline-first and why does it matter for mobile apps?](#12-what-is-offline-first-and-why-does-it-matter-for-mobile-apps)
- [13: How do you choose between SQLite, MMKV and AsyncStorage?](#13-how-do-you-choose-between-sqlite-mmkv-and-asyncstorage)
- [14: What is AsyncStorage and what are its limits?](#14-what-is-asyncstorage-and-what-are-its-limits)
- [15: What is MMKV and when is it a good fit?](#15-what-is-mmkv-and-when-is-it-a-good-fit)
- [16: What is WatermelonDB and what does it add on top of SQLite?](#16-what-is-watermelondb-and-what-does-it-add-on-top-of-sqlite)
- [17: What is the difference between client state and server state in a mobile app?](#17-what-is-the-difference-between-client-state-and-server-state-in-a-mobile-app)
- [18: What is optimistic UI?](#18-what-is-optimistic-ui)
- [19: What is a conflict in offline sync?](#19-what-is-a-conflict-in-offline-sync)
- [20: What is last-write-wins and what are its risks?](#20-what-is-last-write-wins-and-what-are-its-risks)
- [21: What is a push notification and how does it differ from a local notification?](#21-what-is-a-push-notification-and-how-does-it-differ-from-a-local-notification)
- [22: What are APNs and FCM, and what role do they play?](#22-what-are-apns-and-fcm-and-what-role-do-they-play)
- [23: What is a deep link, and how do a custom scheme and a universal link differ?](#23-what-is-a-deep-link-and-how-do-a-custom-scheme-and-a-universal-link-differ)
- [24: What is EAS Update and what can it change?](#24-what-is-eas-update-and-what-can-it-change)
- [25: What is a runtime version and why does it matter for OTA updates?](#25-what-is-a-runtime-version-and-why-does-it-matter-for-ota-updates)
- [26: What can and cannot be shipped through an OTA update?](#26-what-can-and-cannot-be-shipped-through-an-ota-update)
- [27: What is FlashList and why use it over FlatList?](#27-what-is-flashlist-and-why-use-it-over-flatlist)
- [28: Why does startup time matter for mobile apps?](#28-why-does-startup-time-matter-for-mobile-apps)
- [29: What is the difference between cold, warm and hot start?](#29-what-is-the-difference-between-cold-warm-and-hot-start)
- [30: What is app bundle size and why does it affect install rate?](#30-what-is-app-bundle-size-and-why-does-it-affect-install-rate)
- [31: What is Hermes bytecode precompilation and why does it help startup?](#31-what-is-hermes-bytecode-precompilation-and-why-does-it-help-startup)
- [32: What is secure storage and what goes into it?](#32-what-is-secure-storage-and-what-goes-into-it)
- [33: Where should auth tokens live on a mobile device?](#33-where-should-auth-tokens-live-on-a-mobile-device)
- [34: What are access tokens and refresh tokens in a mobile app?](#34-what-are-access-tokens-and-refresh-tokens-in-a-mobile-app)
- [35: What is crash reporting and what does a crash report contain?](#35-what-is-crash-reporting-and-what-does-a-crash-report-contain)
- [36: What is the difference between product analytics and crash analytics?](#36-what-is-the-difference-between-product-analytics-and-crash-analytics)
- [37: What is code sharing between React Native and web, and what is react-native-web?](#37-what-is-code-sharing-between-react-native-and-web-and-what-is-react-native-web)
- [38: What is a monorepo and why do mobile teams use one?](#38-what-is-a-monorepo-and-why-do-mobile-teams-use-one)
- [39: What is a background task on mobile and what limits do operating systems impose?](#39-what-is-a-background-task-on-mobile-and-what-limits-do-operating-systems-impose)
- [40: What is a push token and when should the app register it?](#40-what-is-a-push-token-and-when-should-the-app-register-it)
- [41: How does a mobile client handle a flaky network?](#41-how-does-a-mobile-client-handle-a-flaky-network)
- [42: What is HTTP caching and how does it apply to a mobile client?](#42-what-is-http-caching-and-how-does-it-apply-to-a-mobile-client)
- [43: What is a retry with exponential backoff?](#43-what-is-a-retry-with-exponential-backoff)
- [44: What is a feature flag and why use one in a mobile app?](#44-what-is-a-feature-flag-and-why-use-one-in-a-mobile-app)
- [45: What is a staged rollout in the app store?](#45-what-is-a-staged-rollout-in-the-app-store)
- [46: What is a splash screen and why should you control it?](#46-what-is-a-splash-screen-and-why-should-you-control-it)
- [47: What is the Expo prebuild step and what does it generate?](#47-what-is-the-expo-prebuild-step-and-what-does-it-generate)
- [48: What is a permission prompt and how should an app handle denial?](#48-what-is-a-permission-prompt-and-how-should-an-app-handle-denial)
- [49: What is an app lifecycle state and why does it matter for sync?](#49-what-is-an-app-lifecycle-state-and-why-does-it-matter-for-sync)
- [50: What is the JavaScript thread and how does it differ from the UI thread?](#50-what-is-the-javascript-thread-and-how-does-it-differ-from-the-ui-thread)

### Moderate Questions (51-100)

- [51: How does the New Architecture change the way a state update reaches the screen?](#51-how-does-the-new-architecture-change-the-way-a-state-update-reaches-the-screen)
- [52: How do you design a TurboModule API for a native feature?](#52-how-do-you-design-a-turbomodule-api-for-a-native-feature)
- [53: When would you write a native module instead of using an existing library or Expo module?](#53-when-would-you-write-a-native-module-instead-of-using-an-existing-library-or-expo-module)
- [54: How do you structure an Expo Router app with auth-protected routes?](#54-how-do-you-structure-an-expo-router-app-with-auth-protected-routes)
- [55: How do you design deep link routing for a product page in Expo Router?](#55-how-do-you-design-deep-link-routing-for-a-product-page-in-expo-router)
- [56: How do you handle a notification tap that arrives when the app is closed?](#56-how-do-you-handle-a-notification-tap-that-arrives-when-the-app-is-closed)
- [57: How do you set up SQLite with expo-sqlite and the SQLiteProvider?](#57-how-do-you-set-up-sqlite-with-expo-sqlite-and-the-sqliteprovider)
- [58: How do you run schema migrations on a local SQLite database?](#58-how-do-you-run-schema-migrations-on-a-local-sqlite-database)
- [59: How do you model an offline write queue?](#59-how-do-you-model-an-offline-write-queue)
- [60: How do you design an outbox pattern for a mobile app?](#60-how-do-you-design-an-outbox-pattern-for-a-mobile-app)
- [61: How do you choose between a full refresh and incremental sync?](#61-how-do-you-choose-between-a-full-refresh-and-incremental-sync)
- [62: How do you sync deltas using a cursor or an updated-at timestamp?](#62-how-do-you-sync-deltas-using-a-cursor-or-an-updated-at-timestamp)
- [63: How do you detect and resolve conflicts with revision numbers?](#63-how-do-you-detect-and-resolve-conflicts-with-revision-numbers)
- [64: How does WatermelonDB sync work with a server?](#64-how-does-watermelondb-sync-work-with-a-server)
- [65: How do you make a list of 10,000 items scroll smoothly in FlashList?](#65-how-do-you-make-a-list-of-10000-items-scroll-smoothly-in-flashlist)
- [66: How do you handle images efficiently in a React Native list?](#66-how-do-you-handle-images-efficiently-in-a-react-native-list)
- [67: How do you cache API responses with TanStack Query?](#67-how-do-you-cache-api-responses-with-tanstack-query)
- [68: How do you persist a query cache across app restarts?](#68-how-do-you-persist-a-query-cache-across-app-restarts)
- [69: How do you handle token refresh when several requests fail at once?](#69-how-do-you-handle-token-refresh-when-several-requests-fail-at-once)
- [70: How do you store and rotate push tokens on the backend?](#70-how-do-you-store-and-rotate-push-tokens-on-the-backend)
- [71: How do you schedule a background sync with expo-background-task?](#71-how-do-you-schedule-a-background-sync-with-expo-background-task)
- [72: How do you test OTA updates before they reach all users?](#72-how-do-you-test-ota-updates-before-they-reach-all-users)
- [73: How do you roll back a bad EAS Update?](#73-how-do-you-roll-back-a-bad-eas-update)
- [74: How do you combine a staged store rollout with an OTA fix?](#74-how-do-you-combine-a-staged-store-rollout-with-an-ota-fix)
- [75: How do you reduce the app's JavaScript bundle size?](#75-how-do-you-reduce-the-apps-javascript-bundle-size)
- [76: How do you measure and improve cold start time?](#76-how-do-you-measure-and-improve-cold-start-time)
- [77: How do you lazy load a heavy screen or feature?](#77-how-do-you-lazy-load-a-heavy-screen-or-feature)
- [78: How do you structure navigation state and pass parameters safely?](#78-how-do-you-structure-navigation-state-and-pass-parameters-safely)
- [79: How do you protect a secret in a React Native app?](#79-how-do-you-protect-a-secret-in-a-react-native-app)
- [80: How do you handle biometric unlock with a stored session?](#80-how-do-you-handle-biometric-unlock-with-a-stored-session)
- [81: How do you capture JavaScript and native crashes with source maps?](#81-how-do-you-capture-javascript-and-native-crashes-with-source-maps)
- [82: How do you design an analytics event pipeline for a mobile app?](#82-how-do-you-design-an-analytics-event-pipeline-for-a-mobile-app)
- [83: How do you batch analytics events when the device is offline?](#83-how-do-you-batch-analytics-events-when-the-device-is-offline)
- [84: How do you share business logic between React Native and a web app?](#84-how-do-you-share-business-logic-between-react-native-and-a-web-app)
- [85: How do you structure a monorepo for mobile and web with shared packages?](#85-how-do-you-structure-a-monorepo-for-mobile-and-web-with-shared-packages)
- [86: How do you handle platform differences with files such as the iOS and Android variants?](#86-how-do-you-handle-platform-differences-with-files-such-as-the-ios-and-android-variants)
- [87: How do you debug a slow screen in production?](#87-how-do-you-debug-a-slow-screen-in-production)
- [88: How do you handle a stale JavaScript bundle after a native release?](#88-how-do-you-handle-a-stale-javascript-bundle-after-a-native-release)
- [89: How do you handle a forced upgrade when the app is too old to work?](#89-how-do-you-handle-a-forced-upgrade-when-the-app-is-too-old-to-work)
- [90: How do you design a location tracking feature that respects battery and permissions?](#90-how-do-you-design-a-location-tracking-feature-that-respects-battery-and-permissions)
- [91: How do you handle image uploads that may fail on a poor connection?](#91-how-do-you-handle-image-uploads-that-may-fail-on-a-poor-connection)
- [92: How do you handle time zones and clock skew in an offline app?](#92-how-do-you-handle-time-zones-and-clock-skew-in-an-offline-app)
- [93: How do you test sync logic?](#93-how-do-you-test-sync-logic)
- [94: How do you design pagination for infinite lists with an offline cache?](#94-how-do-you-design-pagination-for-infinite-lists-with-an-offline-cache)
- [95: How do you run gesture animations without blocking the JavaScript thread?](#95-how-do-you-run-gesture-animations-without-blocking-the-javascript-thread)
- [96: How do you handle keyboard and safe area layouts?](#96-how-do-you-handle-keyboard-and-safe-area-layouts)
- [97: How do you decide whether a change should be an OTA update or a native build?](#97-how-do-you-decide-whether-a-change-should-be-an-ota-update-or-a-native-build)
- [98: How do you handle WebSocket connections for chat when the app goes to the background?](#98-how-do-you-handle-websocket-connections-for-chat-when-the-app-goes-to-the-background)
- [99: How do you design a notification permission and opt-in flow?](#99-how-do-you-design-a-notification-permission-and-opt-in-flow)
- [100: How do you handle a large attachment download and resume?](#100-how-do-you-handle-a-large-attachment-download-and-resume)

### Advanced Questions (101-150)

- [101: Design an offline-first notes app with multi-device sync.](#101-design-an-offline-first-notes-app-with-multi-device-sync)
- [102: Design a ride-sharing passenger app with live driver location.](#102-design-a-ride-sharing-passenger-app-with-live-driver-location)
- [103: Design a chat app for React Native with offline messages and read receipts.](#103-design-a-chat-app-for-react-native-with-offline-messages-and-read-receipts)
- [104: How does the New Architecture change the failure modes of a native module?](#104-how-does-the-new-architecture-change-the-failure-modes-of-a-native-module)
- [105: Explain synchronous native calls in JSI and their risks.](#105-explain-synchronous-native-calls-in-jsi-and-their-risks)
- [106: How do you design a multi-tenant app with per-tenant feature flags and OTA channels?](#106-how-do-you-design-a-multi-tenant-app-with-per-tenant-feature-flags-and-ota-channels)
- [107: How do you design a release channel strategy with EAS Update branches and channels?](#107-how-do-you-design-a-release-channel-strategy-with-eas-update-branches-and-channels)
- [108: What happens if a runtime version mismatch occurs after a partial OTA rollout?](#108-what-happens-if-a-runtime-version-mismatch-occurs-after-a-partial-ota-rollout)
- [109: How do you guarantee exactly-once processing of queued writes?](#109-how-do-you-guarantee-exactly-once-processing-of-queued-writes)
- [110: How do you handle clock skew and causality in a distributed offline system?](#110-how-do-you-handle-clock-skew-and-causality-in-a-distributed-offline-system)
- [111: Compare CRDTs and operational transforms for a collaborative mobile editor.](#111-compare-crdts-and-operational-transforms-for-a-collaborative-mobile-editor)
- [112: How do you encrypt a local database at rest on iOS and Android?](#112-how-do-you-encrypt-a-local-database-at-rest-on-ios-and-android)
- [113: How do you handle a compromised or rooted device in the threat model?](#113-how-do-you-handle-a-compromised-or-rooted-device-in-the-threat-model)
- [114: How do you use certificate pinning without breaking users?](#114-how-do-you-use-certificate-pinning-without-breaking-users)
- [115: How do you protect against replay attacks on mobile API requests?](#115-how-do-you-protect-against-replay-attacks-on-mobile-api-requests)
- [116: How do you design token storage so that a stolen refresh token has limited value?](#116-how-do-you-design-token-storage-so-that-a-stolen-refresh-token-has-limited-value)
- [117: How do you handle deep link injection and validate incoming parameters?](#117-how-do-you-handle-deep-link-injection-and-validate-incoming-parameters)
- [118: How do you diagnose memory leaks in a long-running React Native app?](#118-how-do-you-diagnose-memory-leaks-in-a-long-running-react-native-app)
- [119: How do you diagnose a JavaScript thread stall caused by a list render?](#119-how-do-you-diagnose-a-javascript-thread-stall-caused-by-a-list-render)
- [120: What is the cost model of background execution and how do you respect it?](#120-what-is-the-cost-model-of-background-execution-and-how-do-you-respect-it)
- [121: How do you design a background upload that survives app termination?](#121-how-do-you-design-a-background-upload-that-survives-app-termination)
- [122: How do you size the local cache and evict data under storage pressure?](#122-how-do-you-size-the-local-cache-and-evict-data-under-storage-pressure)
- [123: How do you design a push notification fan-out for millions of users?](#123-how-do-you-design-a-push-notification-fan-out-for-millions-of-users)
- [124: How do you deduplicate and order push notifications across devices?](#124-how-do-you-deduplicate-and-order-push-notifications-across-devices)
- [125: How do you design a location-based feature that works offline?](#125-how-do-you-design-a-location-based-feature-that-works-offline)
- [126: How do you set and enforce performance budgets for startup, navigation and sync?](#126-how-do-you-set-and-enforce-performance-budgets-for-startup-navigation-and-sync)
- [127: How do you design a crash-free rollout gate for a new release?](#127-how-do-you-design-a-crash-free-rollout-gate-for-a-new-release)
- [128: How do you handle a database migration that fails halfway on a user's device?](#128-how-do-you-handle-a-database-migration-that-fails-halfway-on-a-users-device)
- [129: How do you design an API for a mobile client to minimize round trips?](#129-how-do-you-design-an-api-for-a-mobile-client-to-minimize-round-trips)
- [130: How do you design caching for REST or GraphQL on mobile networks?](#130-how-do-you-design-caching-for-rest-or-graphql-on-mobile-networks)
- [131: How do you handle idempotency keys for payments made from a mobile app?](#131-how-do-you-handle-idempotency-keys-for-payments-made-from-a-mobile-app)
- [132: How do you handle a large sync after a user returns after six months offline?](#132-how-do-you-handle-a-large-sync-after-a-user-returns-after-six-months-offline)
- [133: How do you support multiple accounts with isolated local data?](#133-how-do-you-support-multiple-accounts-with-isolated-local-data)
- [134: How do you support accessibility across many screens?](#134-how-do-you-support-accessibility-across-many-screens)
- [135: How do you design a remote config system that does not need an app release?](#135-how-do-you-design-a-remote-config-system-that-does-not-need-an-app-release)
- [136: How do you run end-to-end tests for offline and sync scenarios?](#136-how-do-you-run-end-to-end-tests-for-offline-and-sync-scenarios)
- [137: How do you design telemetry for a sync engine?](#137-how-do-you-design-telemetry-for-a-sync-engine)
- [138: How would you migrate a large legacy app from the old architecture to the New Architecture?](#138-how-would-you-migrate-a-large-legacy-app-from-the-old-architecture-to-the-new-architecture)
- [139: How would you migrate a bare app to Expo while keeping its native modules?](#139-how-would-you-migrate-a-bare-app-to-expo-while-keeping-its-native-modules)
- [140: How do you design a purchase flow that works across app stores and the web?](#140-how-do-you-design-a-purchase-flow-that-works-across-app-stores-and-the-web)
- [141: How do app store rules affect OTA updates?](#141-how-do-app-store-rules-affect-ota-updates)
- [142: How do you design an app for multiple regions with localization and data residency?](#142-how-do-you-design-an-app-for-multiple-regions-with-localization-and-data-residency)
- [143: How do you handle schema evolution for the local database and the server API at the same time?](#143-how-do-you-handle-schema-evolution-for-the-local-database-and-the-server-api-at-the-same-time)
- [144: How would you design a photo-sharing feed with an offline cache and an image pipeline?](#144-how-would-you-design-a-photo-sharing-feed-with-an-offline-cache-and-an-image-pipeline)
- [145: How do you design video or media playback in a mobile app?](#145-how-do-you-design-video-or-media-playback-in-a-mobile-app)
- [146: What are the trade-offs between one shared codebase and separate native apps for a large team?](#146-what-are-the-trade-offs-between-one-shared-codebase-and-separate-native-apps-for-a-large-team)
- [147: How do you diagnose a deep link that works on iOS but fails on Android?](#147-how-do-you-diagnose-a-deep-link-that-works-on-ios-but-fails-on-android)
- [148: How do you design a system to detect and recover from a corrupted local database?](#148-how-do-you-design-a-system-to-detect-and-recover-from-a-corrupted-local-database)
- [149: How do you design graceful degradation when the backend is down?](#149-how-do-you-design-graceful-degradation-when-the-backend-is-down)
- [150: How do you run a post-incident review after a bad release reached users?](#150-how-do-you-run-a-post-incident-review-after-a-bad-release-reached-users)

---

# Easy Questions (1-50)

## 1: What is React Native and how does its architecture differ from a web app?

React Native lets you build iOS and Android apps with React and JavaScript, but it renders with real native views rather than a browser DOM. Your components run in a JavaScript runtime (Hermes by default), and the framework maps them to native UI components on each platform. The main design difference from a web app is that you own the process lifecycle, the storage, the push pipeline and the release channel, so the app must handle offline use, OS limits and store review as first-class concerns.

## 2: What is the New Architecture in React Native?

The New Architecture is the set of changes that replaced the old asynchronous bridge with a synchronous, typed C++ interface. It is made of Fabric (the renderer), TurboModules (native modules loaded on demand) and JSI (the JavaScript Interface that lets JS hold direct references to native host objects). React Native enabled it by default in 0.76, and from 0.82 it cannot be turned off, so new system design work should assume it.

## 3: What is Fabric and what problem does it solve?

Fabric is the renderer for the New Architecture. In the old model, the JavaScript side produced a tree of changes and sent serialized JSON messages across the bridge to build the native UI, which caused lag during gestures and layout. Fabric builds a shadow tree in C++ that is shared between JS and native, so layout and updates can happen synchronously and concurrent React features such as transitions work correctly.

## 4: What are TurboModules?

TurboModules are the New Architecture version of native modules. They are loaded lazily, only when JavaScript first asks for them, instead of all at startup, which reduces launch cost. They are typed through a Codegen step that reads a TypeScript or Flow spec, so the JS and native sides agree on method signatures at build time.

## 5: What is JSI and why does the New Architecture depend on it?

JSI, the JavaScript Interface, is a C++ API that lets the JavaScript engine call native code and be called by it without serializing data to JSON. A JS value can hold a reference to a C++ host object, which is how MMKV, WatermelonDB's JSI adapter and Reanimated get fast synchronous access to native state. The trade-off is that a bug in a JSI host object can crash the app directly, because there is no message boundary to contain it.

## 6: What was the bridge in the legacy architecture and why was it a bottleneck?

The bridge was an asynchronous message queue between the JavaScript thread and the native side. Every call and every UI update was serialized to JSON, queued, and processed later, so a burst of work could stall the UI or delay a touch response. It also made it hard to call native code synchronously, which pushed many features into slower async patterns.

## 7: What is Hermes and why do mobile apps use it?

Hermes is the JavaScript engine that React Native ships with, built for fast startup and low memory use on mobile devices. It can compile JavaScript to bytecode ahead of time, which reduces parse time when the app launches. For system design, the engine choice affects startup budget, memory ceiling and which language features are available, so it belongs in the performance plan.

## 8: What is Expo and when should a team choose it over bare React Native?

Expo is a platform and set of libraries built on React Native. It provides a managed toolchain, a router, prebuilt native modules (expo-camera, expo-notifications and others), cloud builds through EAS Build, and over-the-air updates through EAS Update. A team should choose Expo in most new products because it removes a lot of native build work, and use bare React Native only when a required native SDK or a custom build pipeline cannot be handled with Expo modules or config plugins.

## 9: What is a development build and how does it differ from Expo Go?

Expo Go is a prebuilt app from Expo that runs your JavaScript in a sandbox with a fixed set of native modules. A development build is your own app binary, built with expo-dev-client, that includes every native module your project uses. Production apps should use development builds, because Expo Go cannot load custom native code or your own native configuration, and it also cannot load updates that target a specific runtime version.

## 10: How does Expo Router map files to routes?

Expo Router is a file-based router built on React Navigation. Each file in the app directory becomes a route, folders become URL segments, and special names such as _layout create shared navigators and layout wrappers. Dynamic segments use brackets, so app/product/[id].tsx matches /product/42. The same file structure also drives deep linking, because every route has a URL.

## 11: What is the difference between a stack navigator and a tab navigator in system design?

A stack navigator models a linear flow where each screen is pushed on top of the previous one, such as a checkout flow. A tab navigator keeps several independent roots alive at the same time, each with its own history, such as Home, Search and Profile. The choice affects state retention, back behavior and how deep links are resolved, so decide the navigation graph before you define the URL scheme.

## 12: What is offline-first and why does it matter for mobile apps?

Offline-first means the app reads and writes to a local database first, and syncs with the server in the background. Mobile networks drop, subway tunnels and airplanes exist, and users expect a note or a message to save right away. The design shifts the hard work to sync, conflict handling and local schema management, which is why it should be a deliberate choice rather than an afterthought.

## 13: How do you choose between SQLite, MMKV and AsyncStorage?

Use SQLite (for example through expo-sqlite) for relational or large datasets that you query, filter or join. Use MMKV for small, fast key-value data such as settings, flags and cached tokens, where synchronous reads matter. AsyncStorage is a simple async key-value store that works for small data but is slow for large volumes, so new designs usually avoid it for anything central.

## 14: What is AsyncStorage and what are its limits?

AsyncStorage is a key-value store that exposes an asynchronous API and persists strings. It is simple to use, but each read and write goes through an async path, and large values or many keys can slow app startup. It also stores everything unencrypted, so it should never hold secrets. Treat it as a small settings store, not a database.

## 15: What is MMKV and when is it a good fit?

MMKV is a high-performance key-value store originally from WeChat that uses memory mapping. Reads and writes are fast, and with the JSI binding they can be synchronous, which helps startup code that needs a value before first render. It fits settings, feature flags and small caches. It is not designed for relational queries, so it does not replace a database.

## 16: What is WatermelonDB and what does it add on top of SQLite?

WatermelonDB is an offline-first database for React Native built on SQLite. It adds an observable data model so that components re-render when records change, lazy loading so that large tables do not load into memory at once, and a sync protocol with pull and push steps. It is a good fit for apps with large, relational local data that need sync, but it adds its own schema and model layer that the team has to learn.

## 17: What is the difference between client state and server state in a mobile app?

Client state is data that only exists on the device, such as whether a sheet is open or a draft form value. Server state is data owned by the backend, such as a user's orders, which the app caches and refreshes. Keeping them separate matters because server state needs cache invalidation, retries and sync, while client state needs simple, local updates. Libraries such as TanStack Query handle server state, and Zustand or React state handle client state.

## 18: What is optimistic UI?

Optimistic UI updates the screen immediately after a user action, before the server confirms it. For example, a like button shows as liked at once, and the app rolls back the change if the request fails. This makes the app feel fast on slow networks. The design needs a clear rollback path and a way to reconcile the server's response with the local state.

## 19: What is a conflict in offline sync?

A conflict happens when two or more writes change the same record on different devices or sessions before they sync. For example, a user edits a note on a phone while offline, and the same note is edited on a laptop. The sync layer must detect that both versions descend from the same base and decide how to combine or choose between them.

## 20: What is last-write-wins and what are its risks?

Last-write-wins (LWW) resolves a conflict by keeping the version with the latest timestamp and discarding the other. It is simple and works well for fields that rarely conflict, such as a profile photo. Its risk is silent data loss, because the discarded edit disappears without a trace. It also depends on device clocks, which can be wrong, so it is a poor choice for text or structured content that users edit at the same time.

## 21: What is a push notification and how does it differ from a local notification?

A push notification is sent from your backend through a platform service to a device, even when the app is not running. A local notification is scheduled and shown by the app itself, without a server, such as a reminder for a timer. Push needs device tokens, server-side delivery and permission, while local notifications only need permission and the device clock.

## 22: What are APNs and FCM, and what role do they play?

Apple Push Notification service (APNs) delivers notifications to iOS devices, and Firebase Cloud Messaging (FCM) delivers them to Android devices. Your backend sends messages to these services with a credential, and they hold the connection to each device. Expo Notifications can route requests through these services, so the backend does not need to call each one directly in many setups. The services decide delivery timing, so messages are best effort rather than guaranteed.

## 23: What is a deep link, and how do a custom scheme and a universal link differ?

A deep link is a URL that opens a specific screen in the app. A custom scheme, such as myapp://product/42, works on any device with the app installed but can be claimed by another app. A universal link on iOS or an app link on Android uses an HTTPS URL and a domain file (apple-app-site-association or assetlinks.json) that proves the domain owner allows the app to open it. Production apps should use HTTPS links for anything shared publicly.

## 24: What is EAS Update and what can it change?

EAS Update is Expo's hosted service for over-the-air (OTA) updates. It delivers new JavaScript, assets and some configuration to installed apps without a store release. It cannot change native code, add or remove native modules, or change native permissions, because those require a new binary. Updates are delivered through channels and branches, so you can send a change to a test group before the whole user base.

## 25: What is a runtime version and why does it matter for OTA updates?

A runtime version is an identifier that says which native code an update was built for. Each binary only accepts updates whose runtime version matches its own, so an update that calls a native function missing from the binary is never delivered. In Expo, the runtimeVersion setting can follow a policy such as appVersion or fingerprint, and you must change it when native code changes.

## 26: What can and cannot be shipped through an OTA update?

You can ship JavaScript changes, styling, copy, images and assets that are bundled with the update, and fixes to business logic. You cannot ship new native modules, changed native dependencies, changed app permissions, new entitlements, or changes to the native SDK version. Platform policy also applies, so updates must not change the app's core purpose or bypass store review for significant features.

## 27: What is FlashList and why use it over FlatList?

FlashList is a list component from Shopify that recycles views and renders only what is on screen, with better scroll performance than FlatList in most cases. Its v2 release is built for the New Architecture and no longer needs size estimates such as estimatedItemSize. It is the usual choice for long feeds, chats and search results, where a FlatList would drop frames.

## 28: Why does startup time matter for mobile apps?

Users leave an app that takes too long to open, and the first screen sets their impression. Startup work also competes with the OS for resources, so heavy launch code can slow the whole phone. Teams set a budget for time to first interactive screen and measure it on low-end devices, not only on flagship phones, because the budget is usually broken on slower hardware first.

## 29: What is the difference between cold, warm and hot start?

A cold start means the app process was not running, so the OS creates it and the JavaScript runtime and native modules initialize from scratch. A warm start means the process still exists but the activity or UI was rebuilt. A hot start means the app came back from the background with its UI still in memory. Each has a different cost, and cold start is the one to measure first because it is the slowest and the most visible.

## 30: What is app bundle size and why does it affect install rate?

App bundle size is the download and install footprint of the app, including the native binary and JavaScript bundle. Larger apps see lower install and update rates, especially in markets with slow or metered connections. Size comes from native libraries, unused JavaScript, large images and assets, so teams track it per release and treat it like a performance budget.

## 31: What is Hermes bytecode precompilation and why does it help startup?

Hermes can compile JavaScript to bytecode at build time, so the device loads bytecode instead of parsing source text at launch. This reduces the work done during startup and lowers memory use. For a system design answer, mention that the bundle format is tied to the engine version, so an OTA update must be built with the same Hermes version as the binary.

## 32: What is secure storage and what goes into it?

Secure storage keeps small secrets in the device's hardware-backed keystore, such as the iOS Keychain or the Android Keystore. In Expo, expo-secure-store provides this. It is the right place for refresh tokens, encryption keys and anything a stolen device should not reveal. Large data does not belong there, because the stores are sized for small values.

## 33: Where should auth tokens live on a mobile device?

Store long-lived refresh tokens in secure storage, not in AsyncStorage or MMKV, because those files are readable on rooted devices and in some backups. Keep short-lived access tokens in memory where possible, so they disappear when the app closes. The design should assume that a stolen device can happen and limit how long any token stays valid.

## 34: What are access tokens and refresh tokens in a mobile app?

An access token is a short-lived credential sent with each API request, often valid for minutes. A refresh token is longer-lived and is used only to get a new access token from the auth server. Splitting them limits exposure if an access token leaks, while still letting the user stay signed in. Refresh tokens should rotate on each use, and the server should revoke the chain if a reused token appears.

## 35: What is crash reporting and what does a crash report contain?

Crash reporting captures errors and crashes from users' devices and sends them to a service such as Sentry or Firebase Crashlytics. A useful report includes the stack trace, device and OS version, app version, breadcrumbs of recent actions, and the release identifier. Source maps are needed to turn minified JavaScript stack frames back into readable file names and line numbers.

## 36: What is the difference between product analytics and crash analytics?

Product analytics records what users do, such as which screens they open, which buttons they tap and where they drop out of a flow. Crash analytics records what breaks, including native crashes, unhandled JavaScript errors and hangs. They answer different questions, use different event shapes and volumes, and are usually stored in separate tools, even though both run in the app.

## 37: What is code sharing between React Native and web, and what is react-native-web?

Code sharing means moving logic, types, validation and sometimes components used by both a mobile app and a web app into shared packages. react-native-web lets React Native components render in a browser by mapping them to DOM elements, so a team can share UI as well. Most teams share business logic and API clients first, because UI differences between a touch app and a browser are harder to hide.

## 38: What is a monorepo and why do mobile teams use one?

A monorepo keeps several packages and apps, such as the mobile app, the web app and shared libraries, in one repository. It makes it easier to change a shared type and the code that uses it in one commit. Tools such as npm workspaces, pnpm and Turborepo handle the build graph and caching. The cost is larger CI runs and the need to keep native build tooling isolated from web packages.

## 39: What is a background task on mobile and what limits do operating systems impose?

A background task lets the app do limited work while it is not on screen, such as syncing data or fetching new content. iOS and Android decide when the task runs, based on battery, network and user habits, and they stop it after a short time. So tasks must be idempotent, finish quickly and never assume a fixed schedule. Expo's expo-background-task module wraps the platform APIs for this.

## 40: What is a push token and when should the app register it?

A push token is the device-specific identifier that a push service issues so your backend can send a message to that device. The app should request it after the user has granted notification permission, and it should send the token to the backend whenever it changes. Tokens can be invalidated by the OS or reinstall, so the backend must remove tokens that the push service rejects.

## 41: How does a mobile client handle a flaky network?

The client treats the network as unreliable. It sets timeouts, retries idempotent requests with backoff, queues writes locally, and shows cached data while a refresh runs. It also checks connectivity to show the user a status, but it does not rely on that check alone, because a connected device can still have no route to the server.

## 42: What is HTTP caching and how does it apply to a mobile client?

HTTP caching uses headers such as Cache-Control, ETag and Last-Modified so that a client can reuse a response or check whether it changed. Native networking stacks on iOS and Android honor many of these headers, which saves bandwidth and battery. For API data, a client cache layer on top, such as TanStack Query, gives more control over freshness and invalidation.

## 43: What is a retry with exponential backoff?

A retry with exponential backoff waits longer after each failed attempt, for example 1 second, then 2, then 4, with a random jitter added. This avoids hammering a server that is already struggling. It should only retry operations that are safe to repeat, such as a GET or a write with an idempotency key, and it should stop after a fixed number of attempts.

## 44: What is a feature flag and why use one in a mobile app?

A feature flag is a runtime switch that turns a feature on or off for a group of users without shipping a new build. In a mobile app, it lets a team release code behind a flag, test with a small group, and disable a broken feature quickly. Flags should be fetched from a remote source and cached locally, so the app can decide sensibly when offline.

## 45: What is a staged rollout in the app store?

A staged rollout releases a new version to a percentage of users over several days, so a problem affects fewer people before it is fixed. Google Play supports percentage-based rollouts, and the App Store supports phased releases over seven days. Teams watch crash rates and support tickets during the rollout and pause it if the numbers rise.

## 46: What is a splash screen and why should you control it?

A splash screen is the static image the OS shows while the app loads. If the app hides it too early, users see a blank or half-loaded screen, and if it hides it too late, startup feels slow. In Expo, expo-splash-screen lets the app keep the splash visible until fonts, the initial data or auth state are ready, then hide it.

## 47: What is the Expo prebuild step and what does it generate?

Prebuild, run with npx expo prebuild, generates the native ios and android projects from the app config and config plugins. It is what you use when you need to change native code that the managed workflow does not cover. Generated folders can be committed or regenerated, and teams must decide which approach fits their process, because hand edits to generated files are lost when prebuild runs again.

## 48: What is a permission prompt and how should an app handle denial?

A permission prompt asks the user for access to a feature such as the camera, location or notifications. The OS shows it once in many cases, and a denial may be permanent until the user changes settings. The app should ask at the moment the feature is needed, explain why, keep working without the permission where possible, and offer a link to settings instead of prompting again.

## 49: What is an app lifecycle state and why does it matter for sync?

The app moves between active, inactive (for example during a call or control center swipe) and background states. Sync logic should save pending writes and close connections when the app goes to the background, and resume and check for changes when it becomes active. React Native exposes this through AppState, and the OS can suspend the app at any time after it leaves the foreground.

## 50: What is the JavaScript thread and how does it differ from the UI thread?

React Native runs your JavaScript on a dedicated thread, separate from the native UI thread that draws and handles touches. Work on the JS thread, such as a long loop or a heavy render, can delay state updates, but animations driven on the UI thread (for example with Reanimated worklets) keep moving. System design means keeping heavy work off the JS thread and using native or worklet paths for motion-sensitive interactions.

# Moderate Questions (51-100)

## 51: How does the New Architecture change the way a state update reaches the screen?

In the legacy model, a state update produced a serialized batch that crossed the bridge and was applied to native views later, so layout could lag behind JavaScript. With Fabric, the update creates a new shadow tree node in C++, and React can commit it synchronously in the same frame when the update is urgent. This makes gesture-driven UI and concurrent rendering behave more predictably, but components that do heavy work during render still block the JS thread.

## 52: How do you design a TurboModule API for a native feature?

Start with the smallest surface the JS side needs, such as getStatus(), start() and stop(), and return simple types or Promises. Define the spec in TypeScript so Codegen can generate the native interface, and keep it free of platform types. Put platform details behind the spec, and make every method safe to call twice, because lifecycle events in a mobile app can repeat.

```ts
// specs/NativeBeacon.ts
import type { TurboModule } from "react-native";
import { TurboModuleRegistry } from "react-native";

export interface Spec extends TurboModule {
  start(intervalMs: number): Promise<void>;
  stop(): Promise<void>;
}

export default TurboModuleRegistry.getEnforcing<Spec>("NativeBeacon");
```

## 53: When would you write a native module instead of using an existing library or Expo module?

Use an existing library or Expo module first, because it is tested across OS versions and already maintained. Write your own TurboModule only when you need a platform API no library covers, or when you have a specific performance or security requirement, such as a custom crypto path. The team then owns the native code on both platforms, so the cost of ongoing maintenance should be part of the decision.

## 54: How do you structure an Expo Router app with auth-protected routes?

Put public routes and protected routes in separate groups, such as app/(auth) and app/(app), and check the session in the root layout. The root layout redirects unauthenticated users to the sign-in group, and waits for the stored session to load before it renders a route. Keep the auth check in one place so that a deep link to a protected page is redirected correctly after sign-in.

```tsx
// app/(app)/_layout.tsx
import { Redirect, Stack } from "expo-router";
import { useSession } from "@/lib/session";

export default function AppLayout() {
  const { status } = useSession();
  if (status === "loading") return null;
  if (status === "signedOut") return <Redirect href="/sign-in" />;
  return <Stack />;
}
```

## 55: How do you design deep link routing for a product page in Expo Router?

Give the route a stable URL, such as /product/[id], and make the file path the source of truth. Configure the scheme and associated domains in app config, so iOS universal links and Android app links open the same route. Validate the id parameter on the screen and show a not-found state for unknown values, because a link from an email or an old campaign can point to a product that no longer exists.

## 56: How do you handle a notification tap that arrives when the app is closed?

When the user taps a notification, the OS launches the app and passes the notification payload to it. The app reads the last notification response on startup and routes to the target screen after the auth state is known. The payload should contain a route and an id, not a full copy of the data, so the screen loads the current state from the server or local database.

## 57: How do you set up SQLite with expo-sqlite and the SQLiteProvider?

Wrap the app in SQLiteProvider with a database name and an onInit callback that runs your schema setup. Components then call useSQLiteContext to get the database handle. Keep the schema setup in one place, use transactions for multi-statement writes, and run queries through prepared statements or the typed helpers to avoid SQL injection.

```tsx
import { SQLiteProvider } from "expo-sqlite";

export function Providers({ children }: { children: React.ReactNode }) {
  return (
    <SQLiteProvider
      databaseName="app.db"
      onInit={async (db) => {
        await db.execAsync(
          "CREATE TABLE IF NOT EXISTS notes (id TEXT PRIMARY KEY, body TEXT, updated_at INTEGER, dirty INTEGER DEFAULT 0);",
        );
      }}
    >
      {children}
    </SQLiteProvider>
  );
}
```

## 58: How do you run schema migrations on a local SQLite database?

Store a schema version in the database, for example with PRAGMA user_version, and run ordered migration functions from the stored version up to the latest one. Each migration runs inside a transaction so a failure leaves the database at the old version. Never rely on the app to recreate the database on failure, because that deletes unsynced user data.

```ts
const migrations = [
  (db) => db.execSync("CREATE TABLE notes (id TEXT PRIMARY KEY, body TEXT);"),
  (db) => db.execSync("ALTER TABLE notes ADD COLUMN updated_at INTEGER;"),
];

export function migrate(db) {
  const { user_version } = db.getFirstSync("PRAGMA user_version");
  db.withTransactionSync(() => {
    for (let v = user_version; v < migrations.length; v++) {
      migrations[v](db);
      db.execSync(`PRAGMA user_version = ${v + 1}`);
    }
  });
}
```

## 59: How do you model an offline write queue?

Every user write goes into a local table, such as a pending_ops table, with an id, a target entity, a payload, a creation time and an attempt count. The sync worker reads the queue in creation order, sends each operation, and deletes it only after the server confirms it. Queue entries must be idempotent, so a retry after a timeout does not create a duplicate.

## 60: How do you design an outbox pattern for a mobile app?

The outbox pattern writes the data change and the pending operation in the same local transaction, so a crash cannot save one without the other. A background worker then pushes the outbox to the server and marks entries as sent when acknowledged. This keeps the local state and the queue consistent even when the app is killed mid-sync.

## 61: How do you choose between a full refresh and incremental sync?

A full refresh downloads the whole dataset and is simple, but it is slow and expensive for large or long-lived accounts. Incremental sync downloads only the changes since the last successful sync. Start with a full refresh for the first run and a small dataset, then switch to incremental sync when data volume or battery cost makes the full refresh too expensive.

## 62: How do you sync deltas using a cursor or an updated-at timestamp?

The server returns each page of changes with a cursor, an opaque token that marks the position in the change log. The client stores the last cursor it received and sends it on the next request. Timestamps are simpler but fragile, because clocks differ and rows written in the same millisecond can be skipped, so a cursor from a monotonic sequence is safer.

```ts
async function pullChanges(db, api) {
  const cursor =
    (await db.getFirstAsync("SELECT value FROM meta WHERE key = ?", ["cursor"]))
      ?.value ?? null;
  const { changes, nextCursor, hasMore } = await api.get("/changes", {
    params: { cursor },
  });
  await db.withTransactionAsync(async () => {
    for (const c of changes) await applyChange(db, c);
    await db.runAsync(
      "INSERT OR REPLACE INTO meta (key, value) VALUES (?, ?)",
      ["cursor", nextCursor],
    );
  });
  if (hasMore) return pullChanges(db, api);
}
```

## 63: How do you detect and resolve conflicts with revision numbers?

Each record carries a revision number, and the client sends the revision it last saw with every update. If the server's current revision is higher, the write is a conflict, and the server returns both versions. The app then merges field by field where it can, or asks the user to pick, instead of overwriting one side silently.

## 64: How does WatermelonDB sync work with a server?

WatermelonDB's synchronize function runs a pull step and a push step. The pull step asks the server for changes since the last timestamp it received and applies them to SQLite. The push step sends locally created, updated and deleted records to the server. The server must accept the batch and return the changes it made, so the protocol is designed as a pair of endpoints that the team owns.

## 65: How do you make a list of 10,000 items scroll smoothly in FlashList?

Use FlashList with a stable keyExtractor, and avoid creating new objects or inline functions in renderItem where possible, so memoized rows do not re-render on each scroll. Keep row components light, move images to a cached image component, and test on a low-end Android device. Check the blank-area and draw-time metrics in the FlashList debug tools, because a slow row render shows up there first.

## 66: How do you handle images efficiently in a React Native list?

Request images at the size they are shown, use a cache that stores decoded images on disk, and reserve layout space before the image loads. Use expo-image or a similar library that supports memory and disk caching and progressive loading. Avoid large full-resolution images in lists, because decoding them is one of the most common causes of dropped frames.

## 67: How do you cache API responses with TanStack Query?

TanStack Query stores responses in a query cache keyed by an array, such as ['orders', userId]. Set staleTime for how long data counts as fresh and gcTime for how long unused data stays in memory. The cache lets screens show data immediately while a background refetch runs, and mutations invalidate the related keys after a write succeeds.

## 68: How do you persist a query cache across app restarts?

Use a persister, such as the MMKV or AsyncStorage persister for TanStack Query, to save the cache to storage and restore it on startup. Limit what you persist, excluding sensitive or very large responses, and set a maximum age so stale data is dropped. The restored data is shown right away, and the app still refetches in the background to catch up.

## 69: How do you handle token refresh when several requests fail at once?

When several requests get a 401 at the same time, the client should start one refresh call and make the other requests wait for its result. Store the in-flight refresh promise, and retry each waiting request once with the new token. If the refresh fails, clear the session and send the user to sign-in. Without this lock, the app can trigger many refresh calls and invalidate its own refresh token.

## 70: How do you store and rotate push tokens on the backend?

The backend stores one row per device token, linked to the user and the device id, and updates it when the app sends a new token. When the push service reports a token as invalid, the backend deletes that row. Tokens should be removed on sign-out, so a shared device does not keep receiving another user's notifications.

## 71: How do you schedule a background sync with expo-background-task?

Register a task with TaskManager.defineTask, then call registerTaskAsync from expo-background-task with a minimum interval. The task should run a short, idempotent sync that reads the outbox and pulls changes. The OS decides the real timing, so the design must work even if the task runs rarely.

```ts
import * as TaskManager from "expo-task-manager";
import * as BackgroundTask from "expo-background-task";

const SYNC_TASK = "sync-outbox";

TaskManager.defineTask(SYNC_TASK, async () => {
  const ok = await runSyncOnce();
  return ok
    ? BackgroundTask.BackgroundTaskResult.Success
    : BackgroundTask.BackgroundTaskResult.Failed;
});

await BackgroundTask.registerTaskAsync(SYNC_TASK, { minimumInterval: 15 });
```

## 72: How do you test OTA updates before they reach all users?

Publish the update to a separate channel or branch, and point a small group of internal builds at it. Those builds must have the same runtime version as the production binary, or the update will not load. Check crash reports and key flows on the test group before you promote the same update to production, instead of rebuilding it.

## 73: How do you roll back a bad EAS Update?

Republish the previous known-good update to the production branch, or repoint the channel to the old branch, so devices that fetch next time get the good version. Devices that already downloaded the bad update need a relaunch to pick up the change. Keep the rollback procedure in the release runbook, and test it, because a rollback path that nobody has run is unlikely to work under pressure.

## 74: How do you combine a staged store rollout with an OTA fix?

Keep the store rollout as the primary change channel for native changes, and use OTA updates for JavaScript fixes that apply to every binary with the same runtime version. When a bug appears during a staged rollout, ship the JS fix as an OTA update and watch crash rates on the new binaries. If the fix needs native code, pause the rollout and submit a new build.

## 75: How do you reduce the app's JavaScript bundle size?

Start by measuring the bundle with a source-map explorer, and look for large libraries that have smaller alternatives. Remove unused dependencies, import only what you need from large libraries, and load heavy screens lazily with React.lazy or Expo Router's dynamic routes. Keep images in optimized formats, and move large static assets out of the JavaScript bundle when they are not needed on launch.

## 76: How do you measure and improve cold start time?

Measure time to first interactive screen on a low-end Android device and a mid-range iPhone, using release builds only, because debug builds are much slower. Find the slow parts with profiling and startup logs, then defer work that the first screen does not need, such as analytics setup and prefetching. Keep the root layout small, and avoid synchronous reads of large data during render.

## 77: How do you lazy load a heavy screen or feature?

Split the feature behind a route or a dynamic import, so its code is loaded when the user opens it instead of at launch. In Expo Router, a route file is already a split point, so keep heavy imports inside that file rather than in the root layout. Show a placeholder while the code loads, and prefetch the route when the user is likely to open it, such as when a tab becomes visible.

## 78: How do you structure navigation state and pass parameters safely?

Pass only ids and small values in route params, and load the rest from the store or the server. Params are part of the URL, so they should be strings or simple values that can be validated. Avoid storing big objects in navigation state, because navigation state is persisted and restored in some setups, and stale objects cause bugs after a restart.

## 79: How do you protect a secret in a React Native app?

Assume that anything in the JavaScript bundle can be read, since the bundle ships inside the app and an OTA update. Do not place API secrets, private keys or signing keys in the app. Use short-lived, per-user credentials issued by the backend, and keep any secret that must stay private on the server behind an API call.

## 80: How do you handle biometric unlock with a stored session?

Store the refresh token in secure storage with an access control flag that requires biometrics or the device passcode to read it. When the app returns from the background or starts after a long time, prompt for biometrics before reading the token. If the user changes biometrics or the key is invalidated, fall back to a full sign-in rather than failing silently.

## 81: How do you capture JavaScript and native crashes with source maps?

Configure the crash SDK to upload source maps during the build for each release, and tag events with the same release identifier the app reports. Native crashes need the dSYM files for iOS and the mapping files for Android, which EAS Build can upload. Without these, stack traces show minified names and memory addresses that cannot be fixed.

## 82: How do you design an analytics event pipeline for a mobile app?

Define a small set of typed events with a versioned schema, and send them through one client module, so screens do not call the SDK directly. Each event includes a session id, app version, runtime version and device context. The pipeline should enforce a schema on the client and validate the events again on the server, because a bad event shape breaks dashboards silently.

## 83: How do you batch analytics events when the device is offline?

Write each event to a local queue, such as a table in SQLite, and flush the queue in batches when the network is available and the app is in the foreground or a background task runs. Cap the queue size and drop the oldest events beyond a limit, so storage does not grow without bound. Mark each batch with an id, so the server can drop duplicates when a retry happens.

## 84: How do you share business logic between React Native and a web app?

Move pure logic into a shared package with no platform imports, such as pricing rules, validation, date handling and the typed API client. Both apps depend on the package and get the same behavior and types. Keep UI and platform code in each app, because the navigation, storage and input models differ enough that a shared UI layer often costs more than it saves.

## 85: How do you structure a monorepo for mobile and web with shared packages?

Use a workspace layout with apps/mobile, apps/web and packages/core, plus packages/ui when components are truly shared. Set up the build graph so a change to packages/core rebuilds only the apps that depend on it. Keep the native project folders inside the mobile app, and make sure the Metro bundler is configured to watch the shared packages, or the mobile build will not see changes.

## 86: How do you handle platform differences with files such as the iOS and Android variants?

React Native resolves files with platform suffixes, such as Button.ios.tsx and Button.android.tsx, when the app imports ./Button. This keeps platform-specific code out of shared branches. Use Platform.select or Platform.OS for small differences, and move larger differences into separate files, so each platform's code is easy to review and test.

## 87: How do you debug a slow screen in production?

Start with the crash and performance data for that screen, such as the time to first render and the number of re-renders. Reproduce the slow path on a low-end device with a release build, then use the React DevTools profiler and the native profiler to find the cause. Fix the root cause, such as an unnecessary re-render or a blocking query, and then measure again on the same device.

## 88: How do you handle a stale JavaScript bundle after a native release?

When a new native build ships, the binary may load an old OTA update that expects the old native code. The runtime version check prevents this, because the old update has a different runtime version and is not delivered. Also make sure the app discards the cached bundle on the first launch of a new binary, so it does not run old JavaScript in a new native shell.

## 89: How do you handle a forced upgrade when the app is too old to work?

The app checks a minimum supported version from a remote config endpoint at startup and before critical actions. If the installed version is below the minimum, it shows a blocking screen with a link to the store. Keep the check fast and cache its result, and make the blocking screen rare, because a hard block in a bad release drives users away.

## 90: How do you design a location tracking feature that respects battery and permissions?

Ask for the lowest permission level that works, and request background location only when the feature needs it, with a clear explanation. Use the platform's significant-change or balanced-accuracy modes instead of constant high-accuracy GPS. Batch location points on the device and send them in groups, and stop tracking as soon as the user ends the activity.

## 91: How do you handle image uploads that may fail on a poor connection?

Upload with a resumable protocol or chunked uploads, store the upload state locally, and retry from the last confirmed chunk. Compress and resize the image before upload to reduce the amount of data sent. Give the user a visible state for pending and failed uploads, and let them retry, instead of hiding the failure.

## 92: How do you handle time zones and clock skew in an offline app?

Store timestamps in UTC with milliseconds, and store the user's time zone separately when a local date matters, such as a reminder for 9 AM. Device clocks can be wrong, so do not rely on them for ordering across devices. Ask the server for its time on sync, and record the offset to correct local timestamps when it matters.

## 93: How do you test sync logic?

Test the sync engine as a pure module with a fake server and an in-memory database, so you can simulate offline periods, duplicate responses, partial failures and conflicts. Run the same tests against the real SQLite database on a device or simulator for the storage behavior. Add property-based tests for the merge rules, since they catch ordering bugs that hand-written cases miss.

## 94: How do you design pagination for infinite lists with an offline cache?

Store pages in the local database with the cursor that fetched them, and show the cached pages first. When the user scrolls past the end of the cache, fetch the next page using the last stored cursor. Mark the cache as complete or partial, so the app knows whether an empty result means no data or simply no cached data yet.

## 95: How do you run gesture animations without blocking the JavaScript thread?

Use Reanimated's shared values and worklets, which run on the UI thread, and drive gestures with react-native-gesture-handler. The JavaScript thread only sets up the animation, and it does not handle each touch event. Avoid reading shared values in render, because that moves the work back to JavaScript and can cause jank.

## 96: How do you handle keyboard and safe area layouts?

Use react-native-safe-area-context to read the device insets, and avoid hard-coded padding for the notch or home indicator. For forms, use KeyboardAvoidingView or a keyboard-aware scroll view with the right behavior per platform, and test with the keyboard open on small screens. Layout bugs of this kind usually appear only on a specific device, so include a small and a large device in testing.

## 97: How do you decide whether a change should be an OTA update or a native build?

If the change touches only JavaScript, assets and config that the binary already supports, ship it as an OTA update. If it adds or changes a native module, permission, entitlement or native SDK version, it needs a new build through the store. Write this rule into the release checklist, and use the runtime version and fingerprint checks in CI to catch a native change that was shipped as OTA by mistake.

## 98: How do you handle WebSocket connections for chat when the app goes to the background?

The OS suspends sockets soon after the app leaves the foreground, so the client should close the connection on background and reconnect on active. On reconnect, it asks the server for messages after the last known message id, so it fills the gap instead of reloading the whole thread. Push notifications cover the messages that arrive while the app is not running.

## 99: How do you design a notification permission and opt-in flow?

Ask for notification permission at a point where the user sees value, such as after they set up a reminder, not on the first launch. Show a short explanation before the system prompt, and track whether the user granted it. If the user declines, offer a path to settings later and keep the app working without push.

## 100: How do you handle a large attachment download and resume?

Use a download library that supports byte-range requests, store the partial file and its expected size, and resume from the last byte when the connection returns. Verify the checksum after the download completes, and delete the partial file if the server's version changed. Run the download in the background where the OS allows, and show progress so the user knows it is still running.

# Advanced Questions (101-150)

## 101: Design an offline-first notes app with multi-device sync.

Store each note in local SQLite with a stable id, a body, a revision number and a dirty flag, and make every edit an outbox entry written in the same transaction. The sync engine pushes dirty notes with the revision it last saw, and pulls changes with a server cursor. For text, use a CRDT or an operational merge for the body, and last-write-wins only for metadata such as the title and pin state. The server stores a change log per note, so devices can catch up and the team can audit merges. The main risks are clock skew in ordering, a large first sync, and a device that stays offline for months, so the design includes a snapshot endpoint for cold starts.

## 102: Design a ride-sharing passenger app with live driver location.

The passenger app subscribes to a driver location stream over a WebSocket or a server-sent events channel, and draws the driver on the map with interpolation so motion looks smooth between updates. The backend ingests driver location at a fixed rate, stores the latest position per trip in a fast key-value store, and fans out updates through a pub/sub layer keyed by trip id. The app stops the stream when the trip is done or the app is in the background, and it falls back to polling if the socket fails. Push notifications inform the user of arrival events when the app is not open. Trip state is the source of truth on the server, and the app treats the location stream as a hint, so a dropped message never leaves the UI in a wrong state.

## 103: Design a chat app for React Native with offline messages and read receipts.

Each message has a client-generated id (a UUID or ULID) so a retry never creates a duplicate, and it is written to a local messages table with a pending status before it is sent. The client sends messages over a socket with an acknowledgement, and marks them sent or failed on the ack. Messages from the server carry a per-conversation sequence number, which lets the client detect gaps and request missing messages. Read receipts are small events that are sent in batches and merged by the highest read sequence number, so they do not need a strong ordering guarantee. Push notifications deliver messages to backgrounded devices, and the notification payload carries only a message id, so private content is fetched after authentication.

## 104: How does the New Architecture change the failure modes of a native module?

In the bridge model, a crash in native code usually happened on a native thread while the JavaScript side waited on a message, which made errors easier to isolate. With TurboModules and JSI, JavaScript can call native code synchronously and hold references to host objects, so a bug in one of them can corrupt JS memory or crash the whole process. Native code must check for null, guard shared state with locks, and never throw across the boundary. Teams should test host objects under the same load as the app and keep their surface small.

## 105: Explain synchronous native calls in JSI and their risks.

JSI allows JavaScript to call a native function and get its result immediately, which avoids the async round trip of the old bridge. This is useful for fast reads such as MMKV values at startup. The risk is that a slow synchronous call blocks the JavaScript thread for its full duration, so a disk read or a network call on that path causes jank. Synchronous calls should stay short and local, and any long work should return a Promise and run on a background thread.

## 106: How do you design a multi-tenant app with per-tenant feature flags and OTA channels?

Separate the tenant configuration from the build: the binary is the same for every tenant, and the tenant id is resolved at sign-in from the user's account. Feature flags are fetched per tenant and cached locally, with a default set that works offline. OTA channels can map to tenant groups, such as a pilot group, but each channel must use a runtime version that matches the binary. The design must prevent one tenant's config or data from leaking into another's local storage, so the local database is partitioned by tenant id or cleared on tenant switch.

## 107: How do you design a release channel strategy with EAS Update branches and channels?

Map each channel, such as production, preview and internal, to a branch that holds the published updates for it, and use separate builds that point to those channels. Promote an update by pointing the production channel at the same update group that passed the test channel, so the tested bundle is the bundle that ships. Keep the runtime version policy consistent across channels, and record which native build each channel expects. The strategy must define who can publish to production and how a rollback works, because a bad update can reach every production user in minutes.

## 108: What happens if a runtime version mismatch occurs after a partial OTA rollout?

Devices on the old binary keep the update they already have, and devices with the new binary either accept a matching update or ignore a non-matching one. If the team ships a JavaScript update that calls a native function that only exists in a new binary, devices on the old binary will crash when they load it. The fix is to bump the runtime version with the native change, so old binaries never receive the new update. Monitor crash rates by runtime version to spot the mismatch early.

## 109: How do you guarantee exactly-once processing of queued writes?

Exactly-once across a network is not possible, so the design aims for at-least-once delivery with idempotent processing. Each queued write has a unique operation id, and the server stores the id with the result, returning the stored result on a repeat. The client deletes the queue entry only after it has an acknowledged result. Together these give exactly-once effects for the user, even though the request may run more than once.

## 110: How do you handle clock skew and causality in a distributed offline system?

Physical clocks cannot order events across devices reliably, so the sync design uses logical ordering. Hybrid logical clocks combine a physical timestamp with a counter, which keeps ordering close to real time while preserving causality. Version vectors or per-device sequence numbers show whether one write happened before another, or whether they are concurrent and need a merge. The app should show users the last sync time, not a device time that may be wrong.

## 111: Compare CRDTs and operational transforms for a collaborative mobile editor.

Operational transforms rewrite incoming operations against concurrent ones, and they need a central server to order operations. This model works well for rich text editors with a central service, such as Google Docs, but it is complex to get right offline. CRDTs make every operation commutative and mergeable without a central order, so they suit offline-first editing and peer-to-peer sync. The cost of CRDTs is metadata size and memory use, which matters on phones, so the team should measure document growth and garbage collect tombstones.

## 112: How do you encrypt a local database at rest on iOS and Android?

Use an encrypted database build, such as SQLCipher, or encrypt the sensitive columns in the application layer before writing them. Store the database key in secure storage, which is backed by the Keychain or Keystore, and protect it with biometric or passcode access where the threat model requires it. Set the file protection class on iOS so the database is unreadable while the device is locked. Encryption does not protect data from a running app with a compromised process, so the threat model must say what the design defends against.

## 113: How do you handle a compromised or rooted device in the threat model?

Assume that a rooted or jailbroken device can read app storage, hook functions and tamper with the JavaScript bundle. The app can detect root or jailbreak signals and reduce risk, for example by refusing to store long-lived tokens or by limiting sensitive actions, but detection can be bypassed. The strongest protection is on the server, where it checks device attestation, limits token lifetime and watches for abnormal behavior.

## 114: How do you use certificate pinning without breaking users?

Pinning to a leaf certificate breaks the app when the certificate rotates, so pin the public key of an intermediate or a backup key instead. Ship at least two pins, one current and one for the next key, and rotate them before the old certificate expires. Keep a remote kill switch or a fallback path for a broken pin, because a pinning failure can lock out every user at once. Pinning also adds risk to debugging proxies, so disable it only in development builds.

## 115: How do you protect against replay attacks on mobile API requests?

Sign each sensitive request with a timestamp and a nonce, or use a DPoP-style proof bound to the device key, and reject requests with a stale timestamp or a reused nonce. The server stores recent nonces for a short window, such as five minutes. Idempotency keys handle retries, but they do not stop a captured request from being replayed, so both controls are needed for money-moving actions.

## 116: How do you design token storage so that a stolen refresh token has limited value?

Bind the refresh token to the device, for example by using a device-specific key in secure storage and sending a proof with each refresh. Rotate the refresh token on every use and detect reuse of an old token, which signals theft, and then revoke the whole session family. Set a sliding lifetime with a hard maximum, and let the user see and revoke active sessions in the account settings.

## 117: How do you handle deep link injection and validate incoming parameters?

Treat every deep link parameter as untrusted input, since any app or web page can open the link. Validate the route and each parameter against a schema, and reject unknown routes. Do not trigger money-moving or account-changing actions directly from a link without a confirmation screen, and require the user to be signed in and authorized for the resource.

## 118: How do you diagnose memory leaks in a long-running React Native app?

Reproduce the leak with a repeated navigation loop, such as opening and closing a screen fifty times, and watch the native and JavaScript heap sizes. Common causes are listeners that are never removed, timers left running, large images kept in memory after unmount, and cached data with no eviction policy. Use the Hermes heap snapshot and the native memory profiler to find which objects grow, then fix the owner and add a test that checks the count returns to baseline.

## 119: How do you diagnose a JavaScript thread stall caused by a list render?

Look at the render timing in the profiler during a scroll, and check whether the stall comes from a row component that does heavy work or from too many re-renders at once. Common fixes are memoizing rows, moving expensive computations out of render, and reducing the number of props that change on each scroll event. Check that the list uses a stable key and that the scroll handler does not set state on each frame.

## 120: What is the cost model of background execution and how do you respect it?

Background execution is limited by the OS for battery, network and memory, and each platform has its own budget. Work done in the background should be small, idempotent and deferrable, and it should use system scheduling rather than timers. Track background run time and wake-ups in the release metrics, and stop work when the OS signals that time is nearly up, otherwise the app can be penalized or terminated.

## 121: How do you design a background upload that survives app termination?

Use the platform's background transfer service, which keeps the upload running after the app is suspended or closed, and resumes it when the system wakes the app. Persist the upload job, its target and its progress in local storage, so a relaunch can reconcile with the server. Mark the job complete only after the server confirms the object, and clean up the temporary file after success.

## 122: How do you size the local cache and evict data under storage pressure?

Set a maximum cache size per data type, and evict by a least-recently-used policy with a priority for data the user has pinned or edited. Never evict unsynced writes or the outbox, because losing them loses user work. Check free storage at startup and when the OS signals low storage, and shrink the cache before the device runs out of space.

## 123: How do you design a push notification fan-out for millions of users?

Store device tokens in a sharded table keyed by user id, and create notification jobs in a queue rather than sending inline. Workers batch tokens per push service request, honor the service's rate limits, and retry transient failures with backoff. Use topics or segments for broad announcements, and separate the high-priority alert path from marketing sends, so a campaign does not delay an urgent message. Track delivery receipts and remove invalid tokens as they appear.

## 124: How do you deduplicate and order push notifications across devices?

Give each notification a unique id and a collapse key, so the push service and the app can replace older versions of the same update, such as a delivery status. The app stores the ids it has shown in a short-lived set and ignores repeats. Ordering across devices is not guaranteed by the push service, so the app should use the sequence or version number in the payload to decide whether a notification is stale.

## 125: How do you design a location-based feature that works offline?

Cache the data the feature needs, such as nearby points of interest or map tiles, for the area the user is likely to use, and store it locally with a version. Use the device location for queries that do not need a server, and record location-based events in the offline queue to send later. Set expectations in the UI when data is old or the location is coarse.

## 126: How do you set and enforce performance budgets for startup, navigation and sync?

Define a budget for each metric, such as cold start under two seconds on a reference low-end device, screen transition under 300 ms, and sync completion under ten seconds for a typical account. Record these metrics in release builds from real users and in CI from a controlled device farm. Block a release when a metric regresses past its budget, and review the cause before the next release, not after users complain.

## 127: How do you design a crash-free rollout gate for a new release?

Define the gate before the rollout starts, such as crash-free sessions above 99.5 percent on the new version and no regression on key flows. Watch the metrics for each rollout step, and hold or pause the rollout when a threshold fails. Compare against the previous version on the same cohort, because a bad day for the whole user base can hide a regression in the new build.

## 128: How do you handle a database migration that fails halfway on a user's device?

Run each migration inside a transaction, so a failure leaves the database at the old version, and record the version only in the same transaction. On the next launch, the app retries the migration, and if it fails again, it opens the database in read-only mode, keeps the outbox safe, and reports the error with the migration id. Never delete the database to recover, because unsynced data would be lost. Test the migration path with a fixture database from the oldest supported version.

## 129: How do you design an API for a mobile client to minimize round trips?

Shape endpoints around screens, so the home screen loads in one request instead of six, and allow sparse fieldsets so the client asks only for the fields it shows. Use pagination with cursors, and return related data inline when the client almost always needs it. Measure the number of requests per screen on a slow network, because round trips are usually the largest cost on mobile.

## 130: How do you design caching for REST or GraphQL on mobile networks?

For REST, use ETags and Cache-Control so the client can revalidate cheaply, and version the cache key with the API version. For GraphQL, use normalized client caching by entity id, so one update refreshes every screen that shows the entity. Set a clear freshness rule per data type, and cache auth-sensitive responses only in memory or in secure storage, not in shared stores.

## 131: How do you handle idempotency keys for payments made from a mobile app?

The client generates an idempotency key for each payment attempt and stores it in the outbox before the request starts. Every retry sends the same key, and the server returns the original result for a repeated key rather than charging again. Keys expire after a window, and the client must not regenerate a key for a retry of the same user action, or the duplicate protection is lost.

## 132: How do you handle a large sync after a user returns after six months offline?

Use a snapshot endpoint that returns a compacted state of the account, with a cursor for the changes after the snapshot. Download the snapshot in pages, write it in batches inside transactions, and show progress so the user knows the app is working. Apply the outbox first, so user work from before the gap is sent before the server state overwrites local copies.

## 133: How do you support multiple accounts with isolated local data?

Partition local storage by account id, either with a separate database file per account or a tenant column on every table. When the user switches accounts, close the current database, open the new one, and clear in-memory caches. Keep the outbox per account, and never send one account's queued writes with another account's token.

## 134: How do you support accessibility across many screens?

Set accessibility labels and roles on interactive components in a shared component library, so each screen inherits them. Check dynamic type and large text settings, and make sure layouts do not clip or overlap at the largest sizes. Test with VoiceOver and TalkBack on real devices in the release checklist, because automated checks catch only part of the problems.

## 135: How do you design a remote config system that does not need an app release?

Fetch a config document from the server with a version and an expiry, cache it locally, and apply the cached values on startup before the fetch completes. Keep defaults in the binary so the app works offline and on first launch. Limit what the config can change, such as copy, thresholds and feature flags, and do not let it change native behavior that the binary does not support.

## 136: How do you run end-to-end tests for offline and sync scenarios?

Use a test runner that can toggle the network on the device, such as Maestro or Detox, and script scenarios like edit offline, go to background, restore network and verify the server state. Seed the local database with fixtures from older schema versions to test migrations. Run these tests on a nightly schedule on real devices, since simulators do not reproduce every background and network behavior.

## 137: How do you design telemetry for a sync engine?

Emit events for each sync stage with a sync id, the duration, the number of records, the number of conflicts and the error class. Track the outbox depth and the age of the oldest pending write, since those reveal a stuck queue before users report data loss. Sample the high-volume events, but keep the summary counters complete so the team can see trends across all devices.

## 138: How would you migrate a large legacy app from the old architecture to the New Architecture?

Start by upgrading the React Native version and the native dependencies, and check which libraries support the New Architecture. Use the interop layer to keep old native modules working while you migrate them to TurboModules one at a time, and test each one on both platforms. Ship the migration behind a feature flag or in a separate release, and track crashes by architecture to catch regressions. Remove the interop layer only after all native modules are migrated.

## 139: How would you migrate a bare app to Expo while keeping its native modules?

Inventory the native modules and the custom native code, and check which ones have Expo equivalents or config plugins. Keep custom native code as a local Expo module or a config plugin, and generate the native projects with prebuild only if you need them. Move the build to EAS Build, and test each platform's binary against the old app's behavior before switching the store release.

## 140: How do you design a purchase flow that works across app stores and the web?

Model entitlements on the backend, not in the store receipt, so a subscription bought on iOS, Android or the web grants the same access. Verify store receipts or transactions on the server, using the store's server notifications for renewals and refunds. The app reads entitlements from the backend and caches them, and it respects store rules about linking to external purchase pages, which vary by region and change over time.

## 141: How do app store rules affect OTA updates?

The store rules allow OTA updates for code and assets that do not change the app's core purpose, and they do not allow downloading code that adds new features the store did not review. Apple and Google can reject an app that uses updates to bypass review, so keep large or policy-sensitive changes in store releases. Keep a written policy for what the OTA channel may deliver, and review it when the app adds sensitive features.

## 142: How do you design an app for multiple regions with localization and data residency?

Load translations and region-specific content as separate bundles, so the app does not ship every language to every user. Store user data in the region the law requires, and route API calls to the matching region from the account's home region, not from the device's current location. Test date, currency and number formats with real locales, because those bugs are common and hard to catch in English-only testing.

## 143: How do you handle schema evolution for the local database and the server API at the same time?

Version both schemas and make the changes additive first: add fields, then start writing them, then start reading them, and remove old fields only after every supported client has moved on. The server accepts both the old and new shapes for a window, and the client ignores unknown fields. Track the oldest client version in use, so the team knows when it is safe to drop support.

## 144: How would you design a photo-sharing feed with an offline cache and an image pipeline?

Store feed items and their metadata in SQLite, and keep thumbnails in a disk cache with a size limit. Generate several image sizes on the server, and request the one that fits the device and the list layout. Uploads go through the resumable upload path, and the post appears in the feed with a pending state until the server confirms it. Pagination and cache eviction follow the same rules as the rest of the feed.

## 145: How do you design video or media playback in a mobile app?

Use adaptive streaming with HLS or DASH so the player can switch quality with the network. Preload the next item and release the decoder for off-screen players, since each active decoder uses significant memory. Handle audio sessions and background playback through the platform APIs, and persist the playback position so the user can resume after a restart.

## 146: What are the trade-offs between one shared codebase and separate native apps for a large team?

A shared codebase lets a small team ship to both platforms, share types and logic, and move faster on features. Separate native apps give each platform full access to the newest APIs and the best performance tuning, and they avoid the coupling of a shared runtime. For a large team, the decision depends on how many platform-specific features there are, how often the native SDKs change, and whether the team has enough native experience to own both codebases.

## 147: How do you diagnose a deep link that works on iOS but fails on Android?

Check the Android app link setup first, which needs an assetlinks.json file served over HTTPS with the correct signing certificate fingerprint, including the one Play uses for app signing. Verify the intent filter in the Android manifest, the autoVerify flag, and whether the link opens in a browser instead of the app. Test with adb shell commands that send the intent directly, and check the verification status on the device with the Android app link tools.

## 148: How do you design a system to detect and recover from a corrupted local database?

Run an integrity check, such as PRAGMA integrity_check, at startup or after a crash, and keep a checksum or a last-known-good backup of the database file. If the check fails, copy the outbox and unsynced data to a recovery file, rebuild the database from the server snapshot, and then replay the recovered outbox. Log every recovery event, so the team can see how often corruption happens and on which devices.

## 149: How do you design graceful degradation when the backend is down?

The app keeps working from the local database and shows the last synced data with a clear status. Writes go to the outbox and show as pending, so the user can keep working. Feature flags can turn off non-essential calls, and the app backs off on retries to avoid overloading the recovering backend. When the backend returns, the sync engine drains the outbox in order, and the UI reconciles with the server state.

## 150: How do you run a post-incident review after a bad release reached users?

Start by stopping the spread: pause the rollout, roll back the OTA update, or both, and tell support what to say. Collect the timeline from crash data, release records and the change log, and find the trigger, the detection gap and the rollback time. Write the review without blame, turn each finding into a concrete action such as a new test, a stricter rollout gate or a runbook update, and track the actions until they are done.
