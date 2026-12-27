# System Design with Micro-frontends Interview Questions and Answers

_Last updated: December 13, 2026_

This file has 150 interview questions and answers: 50 easy, 50 moderate and 50 advanced. The easy questions cover the core ideas behind splitting a web front end into independently owned apps. The moderate questions cover integration patterns, shared dependencies, routing, deployment and testing. The advanced questions cover scale, failure modes, security and "design X" scenarios. The answers reflect the current ecosystem: Webpack and Rspack based Module Federation 2.0 (the `@module-federation/enhanced` and `@module-federation/runtime` packages), Native Federation with import maps, single-spa and standard browser APIs.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a micro-frontend?](#1-what-is-a-micro-frontend)
- [2: What problem do micro-frontends solve that a single front-end codebase does not?](#2-what-problem-do-micro-frontends-solve-that-a-single-front-end-codebase-does-not)
- [3: When should a team choose micro-frontends over a single SPA?](#3-when-should-a-team-choose-micro-frontends-over-a-single-spa)
- [4: When are micro-frontends the wrong choice?](#4-when-are-micro-frontends-the-wrong-choice)
- [5: What is team topology and why does it drive the frontend split?](#5-what-is-team-topology-and-why-does-it-drive-the-frontend-split)
- [6: What is a vertical split and how does it differ from a horizontal split?](#6-what-is-a-vertical-split-and-how-does-it-differ-from-a-horizontal-split)
- [7: Give an example of a vertical split in an e-commerce site.](#7-give-an-example-of-a-vertical-split-in-an-e-commerce-site)
- [8: Give an example of a horizontal split and when it fits.](#8-give-an-example-of-a-horizontal-split-and-when-it-fits)
- [9: What is a shell or container application?](#9-what-is-a-shell-or-container-application)
- [10: What are the main composition options for micro-frontends?](#10-what-are-the-main-composition-options-for-micro-frontends)
- [11: What is build-time composition?](#11-what-is-build-time-composition)
- [12: What is server-side composition?](#12-what-is-server-side-composition)
- [13: What is edge-side composition?](#13-what-is-edge-side-composition)
- [14: What is client-side composition?](#14-what-is-client-side-composition)
- [15: What is an iframe-based micro-frontend and what are its trade-offs?](#15-what-is-an-iframe-based-micro-frontend-and-what-are-its-trade-offs)
- [16: How do Web Components help micro-frontends?](#16-how-do-web-components-help-micro-frontends)
- [17: What is Module Federation?](#17-what-is-module-federation)
- [18: What is Native Federation?](#18-what-is-native-federation)
- [19: What is a shared dependency and why would you share React or Angular between micro-frontends?](#19-what-is-a-shared-dependency-and-why-would-you-share-react-or-angular-between-micro-frontends)
- [20: What is version skew in micro-frontends?](#20-what-is-version-skew-in-micro-frontends)
- [21: What is a manifest in a micro-frontend deployment?](#21-what-is-a-manifest-in-a-micro-frontend-deployment)
- [22: What does deployment independence mean and what does it require?](#22-what-does-deployment-independence-mean-and-what-does-it-require)
- [23: What is a contract in micro-frontends?](#23-what-is-a-contract-in-micro-frontends)
- [24: What is a design system and why does it matter for micro-frontends?](#24-what-is-a-design-system-and-why-does-it-matter-for-micro-frontends)
- [25: What is routing ownership in a micro-frontend setup?](#25-what-is-routing-ownership-in-a-micro-frontend-setup)
- [26: What is cross-app communication in micro-frontends?](#26-what-is-cross-app-communication-in-micro-frontends)
- [27: What is the difference between an event bus and a shared store?](#27-what-is-the-difference-between-an-event-bus-and-a-shared-store)
- [28: How do you share authentication state across micro-frontends?](#28-how-do-you-share-authentication-state-across-micro-frontends)
- [29: What is a remote entry?](#29-what-is-a-remote-entry)
- [30: What are the host and the remote in Module Federation?](#30-what-are-the-host-and-the-remote-in-module-federation)
- [31: What is single-spa?](#31-what-is-single-spa)
- [32: What is a bounded context and how does it relate to a micro-frontend?](#32-what-is-a-bounded-context-and-how-does-it-relate-to-a-micro-frontend)
- [33: What is a strangler fig migration from a monolith?](#33-what-is-a-strangler-fig-migration-from-a-monolith)
- [34: What is lazy loading of a micro-frontend?](#34-what-is-lazy-loading-of-a-micro-frontend)
- [35: What is an ownership boundary?](#35-what-is-an-ownership-boundary)
- [36: What should a shell show when a micro-frontend fails to load?](#36-what-should-a-shell-show-when-a-micro-frontend-fails-to-load)
- [37: Why does CSS isolation matter in micro-frontends?](#37-why-does-css-isolation-matter-in-micro-frontends)
- [38: What is a shared singleton?](#38-what-is-a-shared-singleton)
- [39: What are the performance costs of micro-frontends?](#39-what-are-the-performance-costs-of-micro-frontends)
- [40: Do micro-frontends require multiple repositories?](#40-do-micro-frontends-require-multiple-repositories)
- [41: What is a versioned release of a micro-frontend?](#41-what-is-a-versioned-release-of-a-micro-frontend)
- [42: Why do micro-frontend bundles use a CDN?](#42-why-do-micro-frontend-bundles-use-a-cdn)
- [43: What is the difference between an integration test and a contract test in micro-frontends?](#43-what-is-the-difference-between-an-integration-test-and-a-contract-test-in-micro-frontends)
- [44: What is a feature flag in micro-frontends?](#44-what-is-a-feature-flag-in-micro-frontends)
- [45: What is a hydration boundary?](#45-what-is-a-hydration-boundary)
- [46: What is an extension point or slot?](#46-what-is-an-extension-point-or-slot)
- [47: What is the role of a platform team in micro-frontends?](#47-what-is-the-role-of-a-platform-team-in-micro-frontends)
- [48: What does Conway's law imply for micro-frontends?](#48-what-does-conways-law-imply-for-micro-frontends)
- [49: What naming conventions help with micro-frontends?](#49-what-naming-conventions-help-with-micro-frontends)
- [50: What is the difference between the cold path and the hot path in shell rendering?](#50-what-is-the-difference-between-the-cold-path-and-the-hot-path-in-shell-rendering)

### Moderate Questions (51-100)

- [51: How does Module Federation 2.0 differ from the original Module Federation?](#51-how-does-module-federation-20-differ-from-the-original-module-federation)
- [52: How do you configure shared dependencies with singleton and requiredVersion?](#52-how-do-you-configure-shared-dependencies-with-singleton-and-requiredversion)
- [53: What does strictVersion do and when does it cause failures?](#53-what-does-strictversion-do-and-when-does-it-cause-failures)
- [54: How do you handle two micro-frontends that use different React versions?](#54-how-do-you-handle-two-micro-frontends-that-use-different-react-versions)
- [55: How does Native Federation load shared code using import maps?](#55-how-does-native-federation-load-shared-code-using-import-maps)
- [56: How do you design a federation manifest?](#56-how-do-you-design-a-federation-manifest)
- [57: How do you load a remote at runtime with dynamic remotes?](#57-how-do-you-load-a-remote-at-runtime-with-dynamic-remotes)
- [58: How do you route across micro-frontends with a shell router?](#58-how-do-you-route-across-micro-frontends-with-a-shell-router)
- [59: How do you handle nested routes owned by different teams?](#59-how-do-you-handle-nested-routes-owned-by-different-teams)
- [60: How do you implement cross-app events with CustomEvent?](#60-how-do-you-implement-cross-app-events-with-customevent)
- [61: How do you pass data from the shell to a micro-frontend?](#61-how-do-you-pass-data-from-the-shell-to-a-micro-frontend)
- [62: How do you share a design system across micro-frontends?](#62-how-do-you-share-a-design-system-across-micro-frontends)
- [63: How do you version a design system that many apps depend on?](#63-how-do-you-version-a-design-system-that-many-apps-depend-on)
- [64: How do you implement single sign-on in a micro-frontend shell?](#64-how-do-you-implement-single-sign-on-in-a-micro-frontend-shell)
- [65: How do you handle token refresh across micro-frontends?](#65-how-do-you-handle-token-refresh-across-micro-frontends)
- [66: How do you share global state without tight coupling?](#66-how-do-you-share-global-state-without-tight-coupling)
- [67: How do you mount a React micro-frontend inside an Angular shell?](#67-how-do-you-mount-a-react-micro-frontend-inside-an-angular-shell)
- [68: How do you use the single-spa lifecycle for apps?](#68-how-do-you-use-the-single-spa-lifecycle-for-apps)
- [69: How do you isolate CSS between micro-frontends?](#69-how-do-you-isolate-css-between-micro-frontends)
- [70: How does Shadow DOM help with style encapsulation?](#70-how-does-shadow-dom-help-with-style-encapsulation)
- [71: How do you deploy each micro-frontend independently with a versioned manifest?](#71-how-do-you-deploy-each-micro-frontend-independently-with-a-versioned-manifest)
- [72: How do you roll back a single micro-frontend without affecting others?](#72-how-do-you-roll-back-a-single-micro-frontend-without-affecting-others)
- [73: How do you run a canary release for a micro-frontend?](#73-how-do-you-run-a-canary-release-for-a-micro-frontend)
- [74: How do you test a micro-frontend in isolation?](#74-how-do-you-test-a-micro-frontend-in-isolation)
- [75: How do you write consumer-driven contract tests between the shell and a remote?](#75-how-do-you-write-consumer-driven-contract-tests-between-the-shell-and-a-remote)
- [76: How do you run end-to-end tests across several micro-frontends?](#76-how-do-you-run-end-to-end-tests-across-several-micro-frontends)
- [77: How do you measure and budget bundle size across micro-frontends?](#77-how-do-you-measure-and-budget-bundle-size-across-micro-frontends)
- [78: How do you avoid duplicate dependencies in the browser?](#78-how-do-you-avoid-duplicate-dependencies-in-the-browser)
- [79: How do you handle a remote that fails to load at runtime?](#79-how-do-you-handle-a-remote-that-fails-to-load-at-runtime)
- [80: How do you migrate a monolith route by route?](#80-how-do-you-migrate-a-monolith-route-by-route)
- [81: How do you wrap a legacy page without rewriting it?](#81-how-do-you-wrap-a-legacy-page-without-rewriting-it)
- [82: How do you keep SEO for micro-frontend pages that render on the client?](#82-how-do-you-keep-seo-for-micro-frontend-pages-that-render-on-the-client)
- [83: How do you implement server-side rendering with micro-frontends?](#83-how-do-you-implement-server-side-rendering-with-micro-frontends)
- [84: How do you choose between edge composition and origin server composition for a page?](#84-how-do-you-choose-between-edge-composition-and-origin-server-composition-for-a-page)
- [85: How do you prefetch data for a micro-frontend without coupling to its API?](#85-how-do-you-prefetch-data-for-a-micro-frontend-without-coupling-to-its-api)
- [86: How do you handle analytics and error tracking across micro-frontends?](#86-how-do-you-handle-analytics-and-error-tracking-across-micro-frontends)
- [87: How do you structure a monorepo with Nx for micro-frontends?](#87-how-do-you-structure-a-monorepo-with-nx-for-micro-frontends)
- [88: How do you share types between the shell and the remotes?](#88-how-do-you-share-types-between-the-shell-and-the-remotes)
- [89: How do you debug a failed remote load in the browser?](#89-how-do-you-debug-a-failed-remote-load-in-the-browser)
- [90: How do you monitor performance for each micro-frontend?](#90-how-do-you-monitor-performance-for-each-micro-frontend)
- [91: How do you handle focus and accessibility across app boundaries?](#91-how-do-you-handle-focus-and-accessibility-across-app-boundaries)
- [92: How do you handle internationalization across micro-frontends?](#92-how-do-you-handle-internationalization-across-micro-frontends)
- [93: How do you organize shared utilities without creating a shared monolith?](#93-how-do-you-organize-shared-utilities-without-creating-a-shared-monolith)
- [94: How do you decide what belongs in the shell versus a micro-frontend?](#94-how-do-you-decide-what-belongs-in-the-shell-versus-a-micro-frontend)
- [95: How do you render a micro-frontend inside a modal owned by another app?](#95-how-do-you-render-a-micro-frontend-inside-a-modal-owned-by-another-app)
- [96: How do you prevent a shared library upgrade from breaking all apps?](#96-how-do-you-prevent-a-shared-library-upgrade-from-breaking-all-apps)
- [97: How do you handle browser caching for remote entry files?](#97-how-do-you-handle-browser-caching-for-remote-entry-files)
- [98: How do you run local development with several micro-frontends?](#98-how-do-you-run-local-development-with-several-micro-frontends)
- [99: How do you manage environment config per micro-frontend?](#99-how-do-you-manage-environment-config-per-micro-frontend)
- [100: What are the common mistakes when adopting micro-frontends?](#100-what-are-the-common-mistakes-when-adopting-micro-frontends)

### Advanced Questions (101-150)

- [101: How does Module Federation resolve shared modules at run time?](#101-how-does-module-federation-resolve-shared-modules-at-run-time)
- [102: How does the shared scope choose between several providers of the same package?](#102-how-does-the-shared-scope-choose-between-several-providers-of-the-same-package)
- [103: What happens with side-effectful modules in shared dependencies?](#103-what-happens-with-side-effectful-modules-in-shared-dependencies)
- [104: How do you design a shared dependency policy for 10 teams?](#104-how-do-you-design-a-shared-dependency-policy-for-10-teams)
- [105: How does Native Federation's import map affect browser caching?](#105-how-does-native-federations-import-map-affect-browser-caching)
- [106: What are the main failure modes of run-time module loading?](#106-what-are-the-main-failure-modes-of-run-time-module-loading)
- [107: How do you protect against a compromised remote?](#107-how-do-you-protect-against-a-compromised-remote)
- [108: How do you secure remote entry URLs and manifests with integrity checks?](#108-how-do-you-secure-remote-entry-urls-and-manifests-with-integrity-checks)
- [109: What is the security risk of sharing the window object between apps?](#109-what-is-the-security-risk-of-sharing-the-window-object-between-apps)
- [110: How does a Content Security Policy affect micro-frontend loading?](#110-how-does-a-content-security-policy-affect-micro-frontend-loading)
- [111: How do you design authentication so the shell and the remotes agree on identity?](#111-how-do-you-design-authentication-so-the-shell-and-the-remotes-agree-on-identity)
- [112: How do you handle XSS risks when composing HTML from several teams?](#112-how-do-you-handle-xss-risks-when-composing-html-from-several-teams)
- [113: How would you design a micro-frontend platform for an e-commerce site owned by 10 teams?](#113-how-would-you-design-a-micro-frontend-platform-for-an-e-commerce-site-owned-by-10-teams)
- [114: How would you split a product detail page owned by five teams?](#114-how-would-you-split-a-product-detail-page-owned-by-five-teams)
- [115: How would you design the checkout flow across micro-frontends?](#115-how-would-you-design-the-checkout-flow-across-micro-frontends)
- [116: How would you handle a shared cart state that is updated from the header and the product page?](#116-how-would-you-handle-a-shared-cart-state-that-is-updated-from-the-header-and-the-product-page)
- [117: How would you design a shell that must keep rendering during a partial outage of one remote?](#117-how-would-you-design-a-shell-that-must-keep-rendering-during-a-partial-outage-of-one-remote)
- [118: How do you scale the number of remotes to 50 without a slow shell?](#118-how-do-you-scale-the-number-of-remotes-to-50-without-a-slow-shell)
- [119: How do you reduce total JavaScript when many remotes bring their own framework?](#119-how-do-you-reduce-total-javascript-when-many-remotes-bring-their-own-framework)
- [120: How do you handle a breaking API change in a shared library used by 15 apps?](#120-how-do-you-handle-a-breaking-api-change-in-a-shared-library-used-by-15-apps)
- [121: How do you roll out a change to shared singleton code safely?](#121-how-do-you-roll-out-a-change-to-shared-singleton-code-safely)
- [122: How do you design the manifest service for high availability?](#122-how-do-you-design-the-manifest-service-for-high-availability)
- [123: How do you cache remote entries and manifests at the edge?](#123-how-do-you-cache-remote-entries-and-manifests-at-the-edge)
- [124: What are the Core Web Vitals risks of micro-frontends and how do you mitigate them?](#124-what-are-the-core-web-vitals-risks-of-micro-frontends-and-how-do-you-mitigate-them)
- [125: How do you prevent layout shift when remotes load late?](#125-how-do-you-prevent-layout-shift-when-remotes-load-late)
- [126: How do you design a preloading strategy for micro-frontends the user is likely to open next?](#126-how-do-you-design-a-preloading-strategy-for-micro-frontends-the-user-is-likely-to-open-next)
- [127: How do you decide whether a micro-frontend should be server rendered or client rendered?](#127-how-do-you-decide-whether-a-micro-frontend-should-be-server-rendered-or-client-rendered)
- [128: How do you handle streaming SSR with independently rendered fragments?](#128-how-do-you-handle-streaming-ssr-with-independently-rendered-fragments)
- [129: How do you design a multi-region deployment for micro-frontends?](#129-how-do-you-design-a-multi-region-deployment-for-micro-frontends)
- [130: How do you handle a remote whose API is down while the shell is healthy?](#130-how-do-you-handle-a-remote-whose-api-is-down-while-the-shell-is-healthy)
- [131: How do you detect version skew in production?](#131-how-do-you-detect-version-skew-in-production)
- [132: How do you design observability that ties errors to the owning team?](#132-how-do-you-design-observability-that-ties-errors-to-the-owning-team)
- [133: How do you run a schema registry for cross-app events?](#133-how-do-you-run-a-schema-registry-for-cross-app-events)
- [134: How do you evolve a cross-app event without breaking consumers?](#134-how-do-you-evolve-a-cross-app-event-without-breaking-consumers)
- [135: How do you handle a race condition when two remotes update the same state?](#135-how-do-you-handle-a-race-condition-when-two-remotes-update-the-same-state)
- [136: How do you design routing ownership so two apps never claim the same URL?](#136-how-do-you-design-routing-ownership-so-two-apps-never-claim-the-same-url)
- [137: How do you handle deep links into a micro-frontend that has been removed?](#137-how-do-you-handle-deep-links-into-a-micro-frontend-that-has-been-removed)
- [138: How do you avoid memory leaks when mounting and unmounting remotes repeatedly?](#138-how-do-you-avoid-memory-leaks-when-mounting-and-unmounting-remotes-repeatedly)
- [139: How do you isolate global event listeners and timers between remotes?](#139-how-do-you-isolate-global-event-listeners-and-timers-between-remotes)
- [140: How do you measure the organizational cost of micro-frontends?](#140-how-do-you-measure-the-organizational-cost-of-micro-frontends)
- [141: When should two micro-frontends be merged back together?](#141-when-should-two-micro-frontends-be-merged-back-together)
- [142: How would you migrate a 2 million line monolith to micro-frontends over two years?](#142-how-would-you-migrate-a-2-million-line-monolith-to-micro-frontends-over-two-years)
- [143: How would you design a micro-frontend system for a bank with strict audit needs?](#143-how-would-you-design-a-micro-frontend-system-for-a-bank-with-strict-audit-needs)
- [144: How do you design a release pipeline for a design system that many independent consumers use?](#144-how-do-you-design-a-release-pipeline-for-a-design-system-that-many-independent-consumers-use)
- [145: How do you run A/B tests consistently across micro-frontends?](#145-how-do-you-run-ab-tests-consistently-across-micro-frontends)
- [146: How do you load localization data for many remotes at scale?](#146-how-do-you-load-localization-data-for-many-remotes-at-scale)
- [147: How do you design a micro-frontend system for an offline-capable mobile web app?](#147-how-do-you-design-a-micro-frontend-system-for-an-offline-capable-mobile-web-app)
- [148: How do you choose between Module Federation, Native Federation, single-spa and iframes for a given project?](#148-how-do-you-choose-between-module-federation-native-federation-single-spa-and-iframes-for-a-given-project)
- [149: How do you evaluate a micro-frontend framework choice as a long-term decision?](#149-how-do-you-evaluate-a-micro-frontend-framework-choice-as-a-long-term-decision)
- [150: What trade-offs would you present to leadership before approving micro-frontends?](#150-what-trade-offs-would-you-present-to-leadership-before-approving-micro-frontends)

---

# Easy Questions (1-50)

## 1: What is a micro-frontend?

A micro-frontend is a part of a web user interface that one team builds, tests, and deploys on its own, and that runs in the same browser page as other parts. The idea is to apply the microservices split to the front end. Each piece owns a business area, such as search, product detail or checkout, and the page is assembled from these pieces at build, request or run time.

## 2: What problem do micro-frontends solve that a single front-end codebase does not?

In a single codebase, every team shares one repository, one build, one release train and often one framework version. As the number of teams grows, merges conflict, builds get slow and a small change can block a release. Micro-frontends let each team ship on its own schedule and choose changes that fit its area, while the overall page still works for users.

## 3: When should a team choose micro-frontends over a single SPA?

Choose them when several independent teams own distinct parts of one product and the coordination cost of a shared release is hurting delivery. A product with 10 or more teams touching the same pages is a typical case. For a team of five or fewer working on one app, a well-modularized single SPA is usually cheaper and simpler.

## 4: When are micro-frontends the wrong choice?

They are the wrong choice when the product is small, when one team owns most of the UI, or when the pages need very tight, synchronous state across many areas. They also fit poorly when the company does not have the platform engineering to maintain shared tooling. Adding the split before the team boundaries exist usually creates a distributed monolith: separate deploys with constant coordinated changes.

## 5: What is team topology and why does it drive the frontend split?

Team topology describes how teams are organized and how they interact, such as stream-aligned teams that own a product area, platform teams that provide tools, and enabling teams that help others adopt practices. Conway's law says systems tend to mirror the communication structure of the organization. A good micro-frontend split follows the ownership boundaries of stream-aligned teams, so a change needing one team does not need a meeting with five others.

## 6: What is a vertical split and how does it differ from a horizontal split?

A vertical split gives each team a full slice of the page or journey, from UI to data for that feature, such as the product listing or the cart. A horizontal split gives teams layers, for example one team owns the header and navigation across all pages, and another owns the content area. Vertical splits suit feature teams. Horizontal splits suit shared chrome that appears on every page.

## 7: Give an example of a vertical split in an e-commerce site.

A product detail team owns the product page area, including gallery, price and add-to-cart button. A search team owns the listing and filter panel. A checkout team owns the cart summary and payment steps. Each team can deploy without touching the others, and the shell only needs to know where each slice mounts and which route it answers.

## 8: Give an example of a horizontal split and when it fits.

A platform or design team owns the global header, footer and cookie banner, and these load on every page of the site. Feature teams render inside a content slot below the header. This fits shared chrome that changes rarely and must look identical everywhere. The risk is that the shared layer becomes a bottleneck, so it should expose a small, stable interface.

## 9: What is a shell or container application?

The shell is the host app that the user loads first. It renders the global layout, handles top-level routing, loads authentication context, and mounts the micro-frontends into named regions. Some shells also provide shared services such as a logger or an event bus. The shell should stay thin, because every change to it affects every team.

## 10: What are the main composition options for micro-frontends?

The common options are build-time composition, server-side composition, edge-side composition, client-side composition at run time, iframes, and Web Components. Each option decides when the pieces are joined and where the joining happens. The choice affects caching, SEO, latency, isolation, shared dependencies and how independently teams can deploy.

## 11: What is build-time composition?

With build-time composition, each micro-frontend is published as a package, and the shell pulls the versions it needs as npm dependencies and bundles them into one output. This is simple and gives the best optimization, because the bundler can deduplicate code. The cost is coupling: each team must release a new shell build to ship a change, so the deploy independence is weak.

## 12: What is server-side composition?

In server-side composition, a server assembles the HTML of the page from fragments that come from different services, often by making requests to each team's rendering endpoint and stitching the results together. Tools such as Podium, Mustache-based templates and custom Node.js gateways follow this pattern. Users get a complete HTML document quickly, and SEO works, but the composition server becomes a critical dependency and needs careful timeouts.

## 13: What is edge-side composition?

Edge-side composition moves the assembly to a CDN or edge runtime close to the user. Services like Cloudflare Workers or Akamai EdgeWorkers can fetch fragments, cache them separately and combine them into one response. Edge composition reduces round trips to the origin and keeps the page fast, but the fragment cache rules and the edge code become a shared responsibility that must be governed.

## 14: What is client-side composition?

Client-side composition loads the micro-frontends in the browser at run time. The shell fetches a manifest or remote entry, loads the JavaScript for each slice and mounts it into a DOM node. This gives the best deploy independence, because a team can publish a new remote and users get it without a shell release. The trade-off is more JavaScript, more loading waterfalls and a harder SEO story unless the pages are also server rendered.

## 15: What is an iframe-based micro-frontend and what are its trade-offs?

An iframe loads a separate HTML document inside the page, giving strong isolation for CSS, JavaScript globals and crashes. Teams can even use different browsers' execution contexts or origins. The costs are weak integration: resizing, routing, focus, accessibility and shared styling are hard to coordinate. Iframes also add memory overhead and make deep links and browser history harder, so they fit embedded third-party widgets better than core product flows.

## 16: How do Web Components help micro-frontends?

Web Components are standard custom elements, with Shadow DOM and HTML templates, that the browser supports without a framework. A team can publish a widget as a custom element such as a product-card, and any shell can render it with a plain tag. They give a framework-neutral contract, but they do not solve shared state, routing or data loading, so they are usually one part of a larger composition choice.

## 17: What is Module Federation?

Module Federation is a feature of Webpack 5 (and Rspack) that lets one build expose modules to other builds at run time. A host app declares remotes, and a remote declares exposes. The host loads the remote's remoteEntry file, which describes its modules and shared dependencies, then imports a module from it as if it were local. Module Federation 2.0 extends this with a runtime API, plugins and better support for multiple bundlers.

## 18: What is Native Federation?

Native Federation is an approach for Angular and other frameworks that does not depend on Webpack's runtime. It builds each app into ES modules, writes a manifest that maps remote names to entry points, and uses browser import maps and dynamic import to load shared code. The Angular implementation is distributed as the `@angular-architects/native-federation` package, and its main entry points are `initFederation` and `loadRemoteModule`. It is a good fit when the build tooling should stay close to the browser's native module system.

## 19: What is a shared dependency and why would you share React or Angular between micro-frontends?

A shared dependency is a library that more than one micro-frontend needs, such as React, Angular, a router or a design system package. If each app bundles its own copy, the page downloads and runs several versions of the same library. Sharing one instance avoids the duplicate cost and lets components from different apps use the same context and hooks. The price is coordination, because every shared package now has a version that all apps must support.

## 20: What is version skew in micro-frontends?

Version skew happens when different micro-frontends on the same page use different versions of a shared library, a design system or a shared contract. For example, the shell may run React 18 while a remote runs React 19. Skew can cause duplicate instances, broken context, styling drift or runtime errors. Good teams limit skew with a shared dependency policy and track which versions are live in production.

## 21: What is a manifest in a micro-frontend deployment?

A manifest is a file that lists the micro-frontends currently live, with their entry URLs, versions and sometimes their exposed routes or dependencies. The shell reads the manifest at load time to know what to mount. Because the manifest is a small JSON file, a team can publish a new version by updating it, which lets the shell pick up changes without its own release. The manifest must be cached carefully, since a stale value points users to old bundles.

## 22: What does deployment independence mean and what does it require?

Deployment independence means a team can release its micro-frontend without a release from another team, and users see the change without a coordinated window. It requires stable contracts between the pieces, backward-compatible shared dependencies, a way for the shell to discover the new version such as a manifest, and monitoring to catch failures per app. It does not mean the pieces never interact; it means their interfaces change slowly and in a compatible way.

## 23: What is a contract in micro-frontends?

A contract is the agreed interface between two pieces, such as the events a remote emits, the props a mount function accepts, the routes it owns or the shape of the shared store slice it reads. Contracts should be versioned and documented, because they are the only thing the teams share at runtime. Breaking a contract causes errors in another team's app even when that team did not change its code.

## 24: What is a design system and why does it matter for micro-frontends?

A design system is a shared set of UI components, tokens (colors, spacing, typography), and usage rules. In micro-frontends it is the main tool for making separately built apps look and behave like one product. It is usually published as a versioned package or as Web Components, and each team upgrades on its own schedule. Without it, the pages drift apart visually and users notice the seams.

## 25: What is routing ownership in a micro-frontend setup?

Routing ownership decides which app answers which URL. The shell usually owns the top-level route tree and maps path prefixes, such as `/cart` or `/product`, to micro-frontends. Each micro-frontend owns the sub-routes under its prefix. Clear ownership prevents two apps from claiming the same path, and it lets the shell decide which app to load before any remote code runs.

## 26: What is cross-app communication in micro-frontends?

Cross-app communication is how one micro-frontend tells another that something happened or asks it for data. Examples include a cart badge in the header updating after an add-to-cart in a product page. The main options are browser events, a shared event bus provided by the shell, a shared store, URL state and direct function calls through a published API. Each option trades coupling, ordering guarantees and debuggability.

## 27: What is the difference between an event bus and a shared store?

An event bus passes messages such as "cart.item-added" from a publisher to subscribers without holding state. A shared store keeps current state, such as the cart contents, and any app can read it. Events suit notifications and loosely coupled reactions. A store suits data that many apps need right now, such as the logged-in user. Using a store for everything creates a hidden global that every team depends on.

## 28: How do you share authentication state across micro-frontends?

Authentication is usually handled once by the shell or by an identity provider session, and the micro-frontends read the identity from a shared source. The shell can expose the current user through a small, read-only API or through a cookie set by the backend. Each remote calls its own APIs with the same session cookie or a token from a common auth client. Remotes should not each run their own login flow.

## 29: What is a remote entry?

A remote entry is the entry file a micro-frontend publishes so that a host can load it. With Module Federation it is the `remoteEntry.js` file generated by the build, which contains a container object with `init` and `get` functions. With Native Federation it is a manifest plus the ES module entries that the import map points to. The remote entry does not contain the app's pages; it only tells the host what can be loaded.

## 30: What are the host and the remote in Module Federation?

The host is the application that consumes modules from other builds. The remote is the application that exposes modules. A single app can act as both. The host's configuration lists the remotes with their names and URLs, and the remote's configuration lists the modules it exposes and the shared dependencies it can provide. This roles-based model is what allows independent deploys.

## 31: What is single-spa?

single-spa is an open source framework for running multiple JavaScript frameworks in one page. Each micro-frontend exports lifecycle functions such as bootstrap, mount and unmount, and a root config app decides which ones are active for the current URL. It works with React, Angular, Vue and others, and it lets apps coexist with different framework versions. It handles routing and activation, but it does not handle shared dependency deduplication by itself.

## 32: What is a bounded context and how does it relate to a micro-frontend?

A bounded context is a part of the business domain with its own language, data model and rules, a concept from domain-driven design. A micro-frontend works best when it maps to one bounded context, because then the team can change the UI and the data for that area together. If one micro-frontend has to know the internal models of three contexts, the boundaries are wrong and changes will cross teams.

## 33: What is a strangler fig migration from a monolith?

A strangler fig migration replaces a legacy system piece by piece. New routes or features are built as micro-frontends, and a router or proxy sends traffic to them, while the old monolith keeps serving everything else. Over time, more routes move until the monolith can be retired. The key is that the old and new parts run side by side from day one, so each slice can be released and rolled back.

## 34: What is lazy loading of a micro-frontend?

Lazy loading means the browser fetches a micro-frontend only when the user needs it, such as when they open the checkout route. The shell can use dynamic import, or a loader function that calls the remote's container, so the code is not in the first download. This keeps the initial load small and the first paint fast, at the cost of a delay when the user first reaches that area.

## 35: What is an ownership boundary?

An ownership boundary is the line that says which team is responsible for a given piece of code, data, route, design component or production alert. Good boundaries are written down, enforced in code owners files or repo structure, and reflected in on-call rotations. Unclear ownership is one of the most common causes of slow incident response in multi-team front ends.

## 36: What should a shell show when a micro-frontend fails to load?

The shell should show a fallback that is useful and honest, such as a message with a retry button, a cached version of the content, or a simpler page from a backup route. The failure should be reported with the remote name and version so the owning team gets an alert. The rest of the page should keep working, which is the main reason for isolating each slice with an error boundary or a try and catch around the mount.

## 37: Why does CSS isolation matter in micro-frontends?

Every micro-frontend loads its own stylesheets into the same document, so a global selector in one app can change the look of another. Common defenses are CSS Modules or scoped class names, a naming convention such as BEM with a team prefix, CSS in the Shadow DOM, and a design system that provides most of the styling. Without isolation, a tweak in one team's page can break a button on another team's page.

## 38: What is a shared singleton?

A shared singleton is a library that the page keeps only one copy of, even when several micro-frontends import it. React is a common example, because two React copies break hooks and context. Module Federation and Native Federation both support declaring a dependency as a singleton so that the first loaded version is reused. The shared version must be compatible with all consumers, so singletons need a careful upgrade plan.

## 39: What are the performance costs of micro-frontends?

Each micro-frontend adds JavaScript, network requests for its entry, and framework bootstrap time. Duplicate libraries increase download and parse cost, and waterfalls appear when a remote loads another. Runtime composition also delays first render if the shell waits for every remote. These costs can be controlled with shared singletons, preloading, lazy loading, caching of entries and a performance budget per team.

## 40: Do micro-frontends require multiple repositories?

No. Micro-frontends are about independent builds and deploys, not about repository layout. Many teams keep one monorepo, managed with a tool such as Nx or Turborepo, where each micro-frontend is a separate app with its own build and deploy pipeline. Separate repos give stronger ownership but make shared tooling and refactoring harder. The choice should follow team boundaries and release needs.

## 41: What is a versioned release of a micro-frontend?

A versioned release is a build of a micro-frontend that has a unique identifier, usually a semantic version or a content hash, and that is stored with its assets. The manifest or the host config points to a specific version. Versioned releases allow rollback and let the team compare what is live with what was tested. Without versioning, a deploy overwrites the old assets and rollback means a rebuild.

## 42: Why do micro-frontend bundles use a CDN?

Bundles and remote entries are static files that many users request, so a CDN caches them close to users and cuts latency. Versioned file names let the CDN cache them for a long time. The manifest or the entry file has a short cache time, so a new version is picked up quickly. Teams must set cache headers so that a mutable entry file is never cached for a year.

## 43: What is the difference between an integration test and a contract test in micro-frontends?

An integration test runs the shell and one or more real remotes together and checks the user flow. A contract test checks a single boundary, such as the props a remote accepts or the events it emits, by running the consumer and the provider against the same schema or fixtures. Contract tests run faster and catch breaking changes before a deploy, while integration tests catch wiring and layout bugs.

## 44: What is a feature flag in micro-frontends?

A feature flag is a runtime switch that enables or disables a piece of behavior without a deploy. In micro-frontends, flags let a team ship a remote to production but keep a new feature hidden until it is ready, or let the shell route a percentage of users to a new version of a micro-frontend. Flags should be read from a shared service so that the shell and remotes see the same values for a user.

## 45: What is a hydration boundary?

A hydration boundary is the point where server-rendered HTML becomes interactive in the browser. In a micro-frontend page, each remote may hydrate on its own schedule, so the page has several hydration boundaries. Good practice is to hydrate the visible, interactive parts first and to avoid one slow remote blocking the rest. Mismatches between the server and client output must also be contained inside each boundary.

## 46: What is an extension point or slot?

An extension point is a named place in the shell or in another micro-frontend where a different team can plug in content. For example, the product page may expose a "recommendations" slot that a recommendations team fills. The owner defines the slot's props and size rules, and the filler agrees to them. Slots let teams add features without editing each other's code.

## 47: What is the role of a platform team in micro-frontends?

A platform team builds and maintains the shared tooling: the build config, the module federation setup, the shell, the design system pipeline, the deploy system, observability and the documentation. Its customers are the feature teams. A good platform team keeps the paved road easy to follow, so teams do not reinvent the setup. Without a platform team, each team configures federation differently and the system becomes fragile.

## 48: What does Conway's law imply for micro-frontends?

Conway's law says that a system's structure copies the communication structure of the organization that builds it. For micro-frontends, this means that if two teams always coordinate, their code will tend to be intertwined, and splitting the pages will not remove that coupling. The practical lesson is to design the team boundaries first, or to change the team structure alongside the architecture, rather than to draw boxes on a diagram and hope.

## 49: What naming conventions help with micro-frontends?

Stable names make the system easier to debug and automate. Give each app a unique name that is used in the build, the manifest, the logs and the route prefix, for example `checkout` or `product-detail`. Use one prefix for custom events, such as `checkout:cart-updated`, and one prefix for CSS classes or custom elements. Keep names short and avoid renaming them, since a rename breaks every link and config that refers to them.

## 50: What is the difference between the cold path and the hot path in shell rendering?

The cold path is the work needed the first time a user opens the site: loading the shell, the manifest, the shared libraries and the first remote. The hot path is what happens during in-app navigation, when the shell only needs to mount or unmount a remote that is already loaded. Teams should measure both, because a fast hot path can hide a slow cold start. Optimizations such as preloading and caching usually focus on the cold path.

# Moderate Questions (51-100)

## 51: How does Module Federation 2.0 differ from the original Module Federation?

The original Module Federation in Webpack 5 was configured almost entirely in build time config, and the runtime behavior was limited to the container's `init` and `get` calls. Module Federation 2.0 adds a runtime package, `@module-federation/runtime`, with APIs such as `init` and `loadRemote`, a plugin system for hooks like remote loading and version resolution, and support for other bundlers such as Rspack through the `@module-federation/enhanced` package. This makes it possible to change remotes and shared rules at run time, for example when a remote is replaced during a rollout.

## 52: How do you configure shared dependencies with singleton and requiredVersion?

Each shared package is declared in both the host and the remote with a `singleton` flag and a `requiredVersion` range. The first app to load a package provides it, and later apps reuse it if the version satisfies their range. The config below is for a Webpack build:

```js
// webpack.config.js (remote "catalog")
const { ModuleFederationPlugin } = require("webpack").container;

module.exports = {
  plugins: [
    new ModuleFederationPlugin({
      name: "catalog",
      filename: "remoteEntry.js",
      exposes: { "./ProductList": "./src/ProductList" },
      shared: {
        react: { singleton: true, requiredVersion: "^18.2.0" },
        "react-dom": { singleton: true, requiredVersion: "^18.2.0" },
      },
    }),
  ],
};
```

The range should be as wide as the team can actually support, so that a patch release does not cause a mismatch.

## 53: What does strictVersion do and when does it cause failures?

`strictVersion` tells Module Federation to throw an error when the provided shared version does not satisfy the consumer's required range, instead of falling back to a local copy with a warning. Turning it on protects against silent mismatches, but a single out-of-range app can then fail to load in production. Many teams leave it off in production and track version mismatches through logs and dashboards, and turn it on in staging to catch problems early.

## 54: How do you handle two micro-frontends that use different React versions?

First decide whether the mismatch can be removed, because the simplest fix is to upgrade one app. If it cannot be removed, keep React as a singleton only within the group that shares it, and let the other app bundle its own copy, with the understanding that the two cannot share context, hooks state or portals across the boundary. Pass data as props or events rather than through React context. Set a deadline for the upgrade and track it in the platform backlog.

## 55: How does Native Federation load shared code using import maps?

Native Federation builds each app's shared dependencies into separate ES module files, then generates an import map that maps each bare specifier, such as `@angular/core`, to one hashed URL. The browser resolves imports from the map, so each shared package is loaded once. Remotes are loaded with dynamic import, and the shared package versions are negotiated when the federation is initialized. Because it uses the browser's own module loader, it avoids Webpack's runtime container.

## 56: How do you design a federation manifest?

A federation manifest is a JSON document that lists each remote's name, version, entry URL and exposed modules, plus the shared packages and their versions. It should be small, versioned and served with a short cache time, and it should be generated by the deploy pipeline rather than edited by hand. Validate the manifest in CI, so that a broken URL or a missing field is caught before it reaches production.

```json
{
  "catalog": {
    "version": "2.3.1",
    "remoteEntry": "https://cdn.example.com/catalog/2.3.1/remoteEntry.js",
    "exposes": ["./ProductList"]
  },
  "checkout": {
    "version": "5.0.0",
    "remoteEntry": "https://cdn.example.com/checkout/5.0.0/remoteEntry.js",
    "exposes": ["./CartPage"]
  }
}
```

## 57: How do you load a remote at runtime with dynamic remotes?

A dynamic remote is one whose URL is not known at build time. The host reads the URL from the manifest and registers it at run time, then loads a module from it. With `@module-federation/runtime` this is done with `init` and `loadRemote`, and the remote name in the call uses the form `name/exposedModule`:

```js
import { init, loadRemote } from "@module-federation/runtime";

async function loadCatalog(manifest) {
  init({
    name: "shell",
    remotes: [{ name: "catalog", entry: manifest.catalog.remoteEntry }],
  });
  const module = await loadRemote("catalog/ProductList");
  return module.default;
}
```

Handle the promise rejection, because a missing or broken entry fails here, not at build time.

## 58: How do you route across micro-frontends with a shell router?

The shell owns the top-level router and maps path prefixes to micro-frontends. When the URL changes, the shell decides which app should be mounted, and it unmounts the previous one. Inside each app, the team uses its own router, mounted under the prefix, for example `/cart/*`. Keep the URL as the source of truth, so that a deep link opens the correct app and the correct page without a sequence of clicks.

## 59: How do you handle nested routes owned by different teams?

Nested routes need a clear owner for each level. The rule that works best is that the shell owns the first path segment and each micro-frontend owns everything under it. If a product page has a reviews tab owned by another team, the product team should mount a slot for reviews and the reviews team should own the route under `/product/:id/reviews`. Avoid letting two teams register the same pattern, and write a test that loads every top-level route to catch collisions.

## 60: How do you implement cross-app events with CustomEvent?

The browser's `CustomEvent` and `window.dispatchEvent` offer a framework-neutral way to publish events without a dependency. The publisher uses a namespaced event name and a typed `detail` object, and any subscriber listens for the same name. Keep payloads small and serializable, and version the event name when the payload changes. Remove listeners on unmount to avoid leaks.

```js
// Publisher: cart micro-frontend
window.dispatchEvent(
  new CustomEvent("checkout:cart-updated", {
    detail: { version: 1, itemCount: 3, totalCents: 4599 },
  }),
);

// Subscriber: header micro-frontend
function onCartUpdated(event) {
  renderBadge(event.detail.itemCount);
}

window.addEventListener("checkout:cart-updated", onCartUpdated);
// on unmount:
window.removeEventListener("checkout:cart-updated", onCartUpdated);
```

## 61: How do you pass data from the shell to a micro-frontend?

The shell passes data through the mount function or through component props, and it should pass only what the remote needs, such as the locale, the auth token reference and the route params. Avoid passing whole objects from the shell's store, because that couples the remote to the shell's internal model. Define the input as a typed contract, and version it. When the data changes over time, pass a subscription or a small store reference instead of a static copy.

## 62: How do you share a design system across micro-frontends?

Publish the design system as a versioned package that exports components, tokens and a theme. Each micro-frontend installs a version and wraps its root with the theme provider. Because the package is shared, the design system is a good candidate for a shared singleton, although some teams ship CSS variables and Web Components to avoid runtime sharing. Provide a changelog, a visual regression suite and a migration guide, since every app upgrades on its own schedule.

## 63: How do you version a design system that many apps depend on?

Use semantic versioning and make breaking changes rare and deliberate. Keep old major versions working for a published support window, and make the new version available side by side during migration. Ship codemods for the common renames and track adoption per app on a dashboard. Teams can then see which apps are on an old major and schedule the upgrade with the design team, rather than finding out during a release.

## 64: How do you implement single sign-on in a micro-frontend shell?

Do the login once in the shell or in a dedicated auth service that uses an OIDC flow with the identity provider. The session is held in an HTTP-only cookie or in a token managed by a shared auth client, and each remote calls its APIs through a common fetch wrapper that attaches the credentials. Remotes read the user profile from the shell, not from their own login page. If a remote is loaded without a session, it should redirect to the shared login route rather than start its own flow.

## 65: How do you handle token refresh across micro-frontends?

Only one component should refresh the token, normally the shared auth client in the shell or in a shared package. All apps call the same fetch wrapper, which checks expiry and queues requests while a refresh is in progress, so that several remotes do not start parallel refreshes that invalidate each other's refresh tokens. Broadcast the new token or the new session state to the other apps through an event, and handle the case where the refresh fails by logging the user out everywhere.

## 66: How do you share global state without tight coupling?

Keep the shared state small and well defined, such as the user, the locale, the feature flags and the cart count. Store each slice in the team that owns it, and expose it through a read-only selector or an event. Avoid one global store that every team writes to, because it creates a hidden dependency and conflicting updates. When two apps need the same data, the owning team should publish the state, and the other team should subscribe to changes.

## 67: How do you mount a React micro-frontend inside an Angular shell?

Each framework has its own rendering model, so the Angular shell provides a host element and calls a mount function exported by the React app. The mount function creates a React root in that element, and the shell calls the returned unmount function when the route changes. The Angular side wraps the call in a component whose `ngOnDestroy` runs the cleanup. Keep the boundary narrow: pass primitive props and callbacks, not Angular services.

```jsx
// react-remote/src/mount.jsx
import { createRoot } from "react-dom/client";
import { ProductDetail } from "./ProductDetail";

export function mount(el, props) {
  const root = createRoot(el);
  root.render(<ProductDetail {...props} />);
  return () => root.unmount();
}
```

## 68: How do you use the single-spa lifecycle for apps?

Each single-spa application exports `bootstrap`, `mount` and `unmount` functions, and may also export `update` for parcels. The root config registers each app with a name, a loader function and an `activeWhen` route match. single-spa calls `bootstrap` once, then `mount` when the route is active and `unmount` when it is not. The functions must return promises, and cleanup must remove listeners, timers and subscriptions so that repeated mounts do not leak memory.

## 69: How do you isolate CSS between micro-frontends?

Use one of three approaches: scoped class names from CSS Modules or a build tool that hashes class names, a shared prefix convention for global styles, or Shadow DOM where each app's styles live inside the component. CSS Modules is the most common choice because it works with any framework and costs nothing at run time. Keep global resets and tokens in the design system, and forbid global selectors like `body` or `h1` in app code through a lint rule.

## 70: How does Shadow DOM help with style encapsulation?

Shadow DOM gives an element a separate DOM subtree whose styles do not leak out and whose page styles do not leak in, except for inherited properties such as font and color. A micro-frontend that mounts into a shadow root is protected from global CSS, but its own components must receive their styles inside that root. Shadow DOM can complicate focus handling, form submission, portals and third-party widgets, so teams should test those cases before choosing it.

## 71: How do you deploy each micro-frontend independently with a versioned manifest?

The team's pipeline builds the app, uploads the assets under a versioned path, runs its tests and then updates the manifest entry for its app to the new version. The shell reads the manifest on the next page load, so the change reaches users without a shell deploy. The pipeline should keep the previous version in the manifest history, and it should use a lock or a compare-and-swap update, so two teams publishing at once do not overwrite each other's entries.

## 72: How do you roll back a single micro-frontend without affecting others?

Point that app's manifest entry back to the previous version. Because assets are versioned and kept, the old files are still on the CDN, so the rollback is a manifest change and takes seconds. Check that the old version still satisfies the current shared dependency and contract versions, since a rollback can bring back an old contract. After the rollback, the team should open an incident review and keep the failing version available for debugging.

## 73: How do you run a canary release for a micro-frontend?

Publish the new version to a separate entry and have the shell or an edge rule route a small share of users to it, for example by a cookie set at the edge or by a hash of the user ID. Compare error rates, Core Web Vitals and conversion between the two groups, and increase the share step by step. Feature flags can serve the same purpose, but the routing rule must be consistent for each user across a session, so that the user does not bounce between versions.

## 74: How do you test a micro-frontend in isolation?

Run the app with a mock shell, meaning a small harness that provides the mount props, the auth state, the event bus and the API mocks that the real shell would provide. Use component tests for UI behavior and a local dev server that loads the app's own entry. This lets a team test its work without any other team's app running. The harness should be part of the app repo and kept in step with the real shell contract.

## 75: How do you write consumer-driven contract tests between the shell and a remote?

The consumer, usually the shell, writes the expectations it has of the remote, such as the mount props, the events it listens for and the shape of the data it reads. These expectations are published as a contract file, and the provider runs them in its own CI. If the provider changes a prop name, its build fails before the change is released. Tools such as Pact can manage this flow for HTTP APIs, while event and props contracts can use a JSON schema and a small test suite.

## 76: How do you run end-to-end tests across several micro-frontends?

Run the real shell with the real remotes in a staging environment that matches production, then drive the key user journeys with a browser test tool such as Playwright. Keep the number of these tests small, around the paths that cross team boundaries, such as adding to the cart from a product page and reading the badge in the header. Pin the remote versions to what is in the staging manifest, so a failure points to a specific release.

```js
// e2e/cart-badge.spec.js
const { test, expect } = require("@playwright/test");

test("adding a product updates the header badge", async ({ page }) => {
  await page.goto("https://staging.example.com/product/123");
  await page.getByRole("button", { name: "Add to cart" }).click();
  await expect(page.getByTestId("cart-badge")).toHaveText("1");
});
```

## 77: How do you measure and budget bundle size across micro-frontends?

Measure the transferred size of each remote's entry and its chunks, not only the source size, and track it per team in CI. Set a budget for the initial load of the shell and for each route, and fail the build or post a warning when a change exceeds it. Use the bundle analyzer of the bundler to find large dependencies, and check whether a shared library is included twice in the page.

## 78: How do you avoid duplicate dependencies in the browser?

Declare the common libraries as shared singletons in every app, align their versions through a shared dependency policy, and check the network panel or a script that lists the loaded modules. In Native Federation, the import map makes duplicates easy to spot, since each package has one URL. Also check transitive dependencies, because two apps can each pull in a different version of a utility library that is not declared as shared.

## 79: How do you handle a remote that fails to load at runtime?

Wrap every remote load in a try and catch, with a timeout, and render a fallback in its slot. Report the failure with the remote name, version and error type, so the owning team sees it in its dashboard. Do not retry forever. A single retry after a short delay can help with a transient network issue, and then the fallback should show. The rest of the page must keep working, which is why each slot should be an error boundary.

```js
async function loadWithFallback(loader, fallback, timeoutMs = 5000) {
  const timeout = new Promise((_, reject) =>
    setTimeout(() => reject(new Error("remote timeout")), timeoutMs),
  );
  try {
    return await Promise.race([loader(), timeout]);
  } catch (error) {
    reportRemoteFailure(error);
    return fallback;
  }
}
```

## 80: How do you migrate a monolith route by route?

Put a router or a CDN rule in front of the monolith, and create a new micro-frontend for one route at a time. The router sends the new route to the new app and everything else to the monolith. Share the auth session and the header during the migration, so the user does not notice the switch. Each step is a release, with a rollback path back to the monolith route, and the team tracks the percent of traffic that is on the new code.

## 81: How do you wrap a legacy page without rewriting it?

Use a proxy or a thin shell route that loads the legacy page's HTML or bundle into a slot, and let the new header and footer wrap it. The legacy app keeps its own styles and scripts, but it is isolated inside an iframe or a shadow root, or the team limits its global side effects. This buys time for a rewrite, and it gives users a consistent frame while the old code is retired route by route.

## 82: How do you keep SEO for micro-frontend pages that render on the client?

Search engines can index client-rendered content, but it is slower and less reliable, so important pages should be server rendered or pre-rendered. Compose the HTML on the server or at the edge, so that the title, meta tags, structured data and main content are in the first response. Client-side micro-frontends can then hydrate on top of that markup. Check the rendered output with a crawler, since a missing title or a blank main element is a common regression.

## 83: How do you implement server-side rendering with micro-frontends?

Each remote exposes a server render function, and the composition server calls it to produce HTML for its slot, then embeds the result into the page. The server must pass the same props that the client uses, and it must serialize the initial state into the page so the client can hydrate without a mismatch. Use timeouts for each remote render, and fall back to an empty slot with a client-side load when a remote is slow.

## 84: How do you choose between edge composition and origin server composition for a page?

Choose edge composition when fragments can be cached independently and the page is requested by many users, such as a product page with a few personalized parts. Choose origin composition when the logic needs private data, a database or a complex session, since edge runtimes have tighter limits on CPU time, memory and libraries. Mixing both is common: the edge assembles public fragments, and the origin fills personalized ones.

## 85: How do you prefetch data for a micro-frontend without coupling to its API?

The shell or the router can call a prefetch function that the remote exports, such as `prefetch(params)`, which warms its cache before the module renders. This keeps the data logic in the team that owns the API. The shell should not know the endpoint paths, only that the remote offers a prefetch hook. Prefetch should be optional, and it should not run for every link, since wasted requests cost money and server load.

## 86: How do you handle analytics and error tracking across micro-frontends?

Use one shared analytics client, usually in the shell or a shared package, and give it a global context with the app name, version and user session. Each micro-frontend sends events through that client, with its own namespace. For errors, install a global handler that tags each error with the remote name, using the stack trace or the remote's entry URL to attribute it. Without this tagging, a bug in one team's app shows up as a generic error in everyone's dashboard.

## 87: How do you structure a monorepo with Nx for micro-frontends?

Put each micro-frontend in its own app folder with its own build target and project config, and put shared code in libraries with clear boundaries. Nx enforces module boundaries through tags, so that a checkout app cannot import from a product app's internals. Affected builds run only for the changed apps, which keeps CI fast. Shared libraries are versioned by the monorepo, but the apps still deploy separately.

## 88: How do you share types between the shell and the remotes?

Put the contract types in a small shared package, published with versions, or in a monorepo library. The remote imports types from the contract package and the shell does the same, so both sides check the same definition at compile time. Types should describe only the public contract, such as props, events and routes, and not the internal state of a team. Changing a contract type is a breaking change and should follow the same versioning rules as the code.

## 89: How do you debug a failed remote load in the browser?

Open the network tab and check the request for the remote entry, its status code and its content type, since a 404 or an HTML error page returned as JavaScript are common causes. Then check the console for the Module Federation error, which often names the missing module or the failed shared version. Compare the manifest value with what is deployed, and check the cache headers. Finally, try the entry URL directly in a new tab.

## 90: How do you monitor performance for each micro-frontend?

Tag the Web Vitals metrics, such as LCP, INP and CLS, with the app that owns the element that caused them, using attribution data from the web-vitals library. Record the time from route change to the mount of each remote, and the time spent loading shared code. A dashboard per team lets owners see their own regressions without reading the whole page's data.

## 91: How do you handle focus and accessibility across app boundaries?

Focus should move predictably when a route changes or a modal opens, even if the new content comes from another app. The shell should set focus to the new page heading or main element after navigation, and remotes should expose a method to focus their first heading on mount. Shadow DOM and iframes can block focus management, so test keyboard flows and screen reader announcements in each composition option before standardizing on one.

## 92: How do you handle internationalization across micro-frontends?

The shell decides the locale from the URL or the user preference and passes it to every remote through props or a shared context. Each team loads its own translation bundle lazily, keyed by locale and app name, so that the shell does not load everybody's strings. Share number, date and currency formatting through one helper, so the same price looks the same in every area of the page.

## 93: How do you organize shared utilities without creating a shared monolith?

Keep shared code small and stable: logging, the fetch wrapper, date formatting and the design system. Each library should have an owner and a clear purpose, and it should have no business logic. When a helper starts to change with a product area, move it into the team that owns the area. A rule of thumb is that the shared library should change slowly, and if it changes weekly, it is too big.

## 94: How do you decide what belongs in the shell versus a micro-frontend?

Put something in the shell when every page needs it, it changes rarely and it must be consistent, such as the header, the navigation, the auth context and the layout. Put something in a micro-frontend when a single team owns it and changes it often, such as a product feature. If the shell starts to need business logic, that logic belongs to a team. Keeping the shell thin protects the speed of every other team.

## 95: How do you render a micro-frontend inside a modal owned by another app?

Pick one owner for the modal host, usually the shell, and let it provide a portal target in the document body. The remote renders its content through a mount function into that target, and it passes a close callback. Focus trapping, the escape key and the scroll lock should belong to the host, so every modal behaves the same. The remote should not assume it controls the page's scroll or the top layer.

## 96: How do you prevent a shared library upgrade from breaking all apps?

Upgrade in steps. First publish a version that is compatible with the old and the new API, then move the apps one by one, and only then remove the old API. Use a feature flag or a version range so the upgrade can be paused. Run the contract tests and the e2e suite for each app against the new version in CI before the rollout, and watch the error rate per app while the migration runs.

## 97: How do you handle browser caching for remote entry files?

Give each versioned asset a long cache time and a content hash in its file name, since those files never change. The entry file, such as `remoteEntry.js`, is often not hashed, so it needs a short cache time or a revalidation header, such as `Cache-Control: no-cache`, to pick up new builds. The manifest should be revalidated on every page load, and the CDN should purge the old entry when a new version is published.

## 98: How do you run local development with several micro-frontends?

Use a dev tool that starts the shell and the remotes that the developer needs, and point the shell at local URLs for those remotes and at the staging URLs for the rest. Keep a list of the local overrides in a config file, so a developer can switch a remote from local to staging with one flag. The shell should show which versions are local, so a developer does not test against the wrong build.

## 99: How do you manage environment config per micro-frontend?

Each app should read its configuration from a build-time or runtime config object that the deploy pipeline provides for each environment. Avoid a single global config that every team edits, since a change for one app can break another. Secrets should not be in the bundle at all, because anything in a browser bundle is public. Store the API hosts in the config, and let the shell provide the shared values, such as the environment name, as props.

## 100: What are the common mistakes when adopting micro-frontends?

The most common mistake is splitting the UI before the team boundaries are clear, which creates a distributed monolith with frequent coordinated releases. Other mistakes include sharing a global store that every team writes to, letting the shell accumulate business logic, skipping the version policy for shared libraries, and having no fallback when a remote fails. Teams also underestimate the cost of the platform work, such as the manifest, the observability and the design system, and they forget to measure the performance cost of duplicate code.

# Advanced Questions (101-150)

## 101: How does Module Federation resolve shared modules at run time?

Each app registers its shared modules in a shared scope object that is passed to the container's `init` call. When a host loads a remote, the runtime compares the shared entries from both sides by package name and version, picks a provider that satisfies the required range, and returns that instance to every consumer. If the first loaded app provides a version, later apps reuse it, so the order of loading matters. The runtime caches the module factories, so the same instance is returned for the rest of the page's life.

## 102: How does the shared scope choose between several providers of the same package?

When more than one app offers the same package, the runtime picks the highest version that satisfies the most consumers, using the `requiredVersion` ranges and the `singleton` flag. If the chosen version does not satisfy a consumer, that consumer either falls back to its own copy, when singleton is false, or fails under strict version rules. The selection is made at load time, so a new remote added later can change which copy is used. Teams should test the combined set of remotes, not each one alone.

## 103: What happens with side-effectful modules in shared dependencies?

A shared package that runs code on import, such as one that patches global prototypes or registers a custom element, runs once when it is first loaded. If another app loads a different version later, it may register the same element again and throw an error, or it may overwrite the earlier patch. The fix is to keep shared packages free of global side effects, to make the registration idempotent and to load such packages from the shell at startup.

## 104: How do you design a shared dependency policy for 10 teams?

Define a short list of shared packages that must be singletons, such as the framework, the router and the design system, and a rule for their version range. Set a support window, for example that the platform supports the current major and the one before it, and publish the supported versions in the docs. Automate the checks in CI with a script that reads each app's lockfile and reports mismatches. Give the platform team the power to block a release that breaks the policy, and give the teams a clear path to request an exception.

## 105: How does Native Federation's import map affect browser caching?

Because each shared package is a separate hashed file referenced by the import map, the browser caches each package independently, and a version bump in one library does not invalidate the others. The import map itself is a small document that must be regenerated and served with a short cache time, since it determines which hashes the page uses. If the import map and an old module file come from different builds, the page can load a mix of versions, so the map and its files must be deployed together.

## 106: What are the main failure modes of run-time module loading?

Common failures include a network error when the entry is fetched, a 404 when the manifest points to a deleted version, a content type mismatch that makes the browser refuse to run a script, a shared version that does not satisfy a consumer, a runtime exception during the module's top-level code and a timeout on a slow CDN edge. Each should be caught, reported with the remote name and version, and turned into a fallback. Failures in one remote should never stop the shell from rendering.

## 107: How do you protect against a compromised remote?

A remote runs with the same privileges as the shell, so a compromised one can read the DOM, the storage and the tokens of the whole page. Limit the damage by loading remotes only from known origins, by restricting the manifest to a signed or access-controlled source, by keeping tokens in HTTP-only cookies and by giving each remote a narrow API surface through the shell. Monitor the remote entry hashes and alert on unexpected changes. Treat remote code as trusted code, and review the supply chain of each team's dependencies.

## 108: How do you secure remote entry URLs and manifests with integrity checks?

Subresource Integrity, set with the `integrity` attribute on script tags, checks the hash of a static file against a value that the page provides. It works for a fixed URL, but a dynamic remote entry changes its hash on each build, so SRI is hard to use with loaded containers. A practical approach is to serve the manifest from an authenticated, versioned location, sign the manifest with a key that the shell verifies, and keep the list of allowed remote origins in the shell's own config.

## 109: What is the security risk of sharing the window object between apps?

Anything placed on `window` is visible to every script on the page, including scripts from other teams and third-party tags. A remote can read or overwrite a global another team relies on, and a malicious or buggy script can change the behavior of the whole page. Prefer explicit APIs passed as arguments, the event bus with validated payloads and namespaced custom events. If a global is unavoidable, freeze it, make it read-only and document the owner.

## 110: How does a Content Security Policy affect micro-frontend loading?

A CSP controls which origins can serve scripts, styles and connections. Each remote origin must be listed in `script-src` and `connect-src`, and any inline script that the composition uses must be allowed with a nonce or hash. Native Federation and Module Federation both load code dynamically, so a strict policy such as `script-src 'self'` breaks them unless the remote origins are included. Changing a remote's domain therefore needs a CSP change, and that should go through the platform team's review.

## 111: How do you design authentication so the shell and the remotes agree on identity?

Use one identity provider and one session model. The shell handles the OIDC redirect and sets the session, and the remotes read the identity from a shared source, such as an endpoint that returns the current user, or from a claim passed by the shell. Every API must validate the same token or session cookie, and each remote should use the same audience and scopes. Logout must clear the session for all micro-frontends, which means it should go through the shell or broadcast an event that every app handles.

## 112: How do you handle XSS risks when composing HTML from several teams?

Any HTML fragment from another team can carry a script, so the composition layer must treat it as untrusted unless it is produced by a trusted renderer. Escape user content in the templates, use a sanitizer such as DOMPurify for any HTML that must be rendered, and avoid `innerHTML` with data from other apps. A strict CSP and Trusted Types, where the browser supports them, reduce the impact of a mistake. Review the server-side composition code as carefully as any other public endpoint.

## 113: How would you design a micro-frontend platform for an e-commerce site owned by 10 teams?

Start with the team map: each team gets a vertical slice, such as search, listing, product detail, reviews, cart, checkout, account, promotions, recommendations and content. The shell owns the header, footer, layout, routing table and auth context. Use client-side composition with a versioned manifest for deploy independence, Module Federation or Native Federation for shared React or Angular, and a design system package for consistent UI. The product page is server rendered at the edge for SEO, with the cart and checkout loaded client side. Shared services include analytics, feature flags, logging and an event bus with a schema registry. A platform team runs the shell, the manifest service, the CI templates and the dashboards, and each team has a monthly SLO for its slice. The checkout team has the strictest rules, including a payment compliance review and a canary release for each change.

## 114: How would you split a product detail page owned by five teams?

Name each zone of the page by its owner: the gallery and media, price and promotions, inventory and delivery, reviews and ratings, and recommendations. The page shell renders the layout and the critical content, such as the title and the main image, on the server, so that the first paint and SEO do not depend on any remote. Each zone is a remote or a fragment with a fallback, and each has its own data prefetch and its own error boundary. The layout reserves space for each zone to avoid layout shift. The product team owns the page route and the slot contract, and it decides how zones are ordered and how they fail.

## 115: How would you design the checkout flow across micro-frontends?

Keep checkout steps in one micro-frontend, or in a small set owned by one team, because the steps share validation and state, and splitting them creates many handoffs. The cart is a separate app that emits its state through an event and a shared cart service. The payment component may come from a third party or a PCI-scoped team, so it should be isolated, often in an iframe provided by the payment vendor. Each step reads the order from the same API, and a failed remote must not lose the user's cart, so the state lives on the server, not only in the browser.

## 116: How would you handle a shared cart state that is updated from the header and the product page?

The cart service owns the state and exposes the current count and total through a read API and a change event. The header and the product page subscribe to the event and do not write to the cart directly. Each add-to-cart call goes to the cart API with an idempotency key, so a double click or a retry does not add the item twice. The event carries a version or sequence number, so an old event that arrives late does not overwrite a newer count.

## 117: How would you design a shell that must keep rendering during a partial outage of one remote?

Load each remote into its own slot with a timeout and an error boundary, and render the rest of the page first. The shell must not block on the manifest for every remote; it should use a cached manifest when the manifest service is down. The layout reserves placeholder space, and the fallback offers a link to the old version or a simpler view. Test the shell with each remote turned off in a chaos drill, because the first time a team discovers a hidden dependency should not be during an incident.

## 118: How do you scale the number of remotes to 50 without a slow shell?

Keep the shell's work proportional to the routes the user visits, not the total number of remotes. The shell loads only the remote for the current route and loads the shared libraries once. The manifest should be sharded or indexed by route, so the shell does not download data for all 50 apps. Build tooling should emit small entry files, and the team should set a budget on the shell's own size. Measure the time to first interaction on each route, and remove or merge the apps that have few users or that always load together.

## 119: How do you reduce total JavaScript when many remotes bring their own framework?

Standardize the framework and its major version across the platform, and declare it as a shared singleton so that it is downloaded once. Set a policy that new remotes must share the platform's framework and design system, and give the platform team a list of exceptions. Use tree shaking and lazy loading for each remote's code, and remove unused dependencies in CI with a report. Where two frameworks are unavoidable, accept the cost, and show it in the performance budget so the trade-off is visible.

## 120: How do you handle a breaking API change in a shared library used by 15 apps?

Treat it as a migration program. Publish the new major version alongside the old one, document the changes and provide a codemod. Track which apps have moved, using the dependency data from each app's lockfile, and set a deadline. Keep the old major working for the support window, and add a lint rule that warns the teams still on the old version. Only remove the old major when the tracking shows no traffic on it, or when the remaining teams have an agreed exception.

## 121: How do you roll out a change to shared singleton code safely?

Shared singletons affect every app that loads them, so the rollout should be staged. Publish the new version as a candidate, make it the shared version for a small set of apps or a percentage of traffic, and compare error rates and performance. Make sure the new version works with the old consumers, because during the rollout both versions may be used. A rollback should change the manifest or the shared version pin, not the code, and it must be tested before the rollout starts.

## 122: How do you design the manifest service for high availability?

The manifest is on the critical path of every page load, so serve it from a CDN with a short cache time and a stale-while-revalidate policy. Store the source of truth in a database that has backups, and generate the static file from it on each publish. The shell should keep a last-known-good manifest in local storage or in its own bundle as a fallback. Write publishes must be atomic, so the manifest never points to a file that does not exist yet, and every change must be logged with the author and time.

## 123: How do you cache remote entries and manifests at the edge?

Cache the versioned assets for a long time, since their content never changes, and cache the manifest and the unhashed entry files with a short time to live. Purge the edge cache for the specific keys on publish, not the whole site, to avoid a cold cache for everyone. Use a cache key that includes the version where possible, so two versions do not overwrite each other. Measure the cache hit rate per app, because a low hit rate shows a problem with headers or query strings.

## 124: What are the Core Web Vitals risks of micro-frontends and how do you mitigate them?

Each remote adds JavaScript that delays interaction, which hurts INP. Late-loading remotes can push content down the page, which causes CLS. Waterfalls from loading a manifest, then an entry, then a chunk delay the LCP. Mitigations include shared singletons, preloading the entries for likely routes, reserving space for slots, server rendering the largest element and loading non-critical remotes after the first interaction. Set a budget for each metric per route and check it in the release gate.

## 125: How do you prevent layout shift when remotes load late?

Give each slot a fixed or minimum height that matches the typical content, using CSS aspect ratios or skeletons. Load images with explicit width and height attributes, and avoid inserting content above existing content after the first paint. Use the same skeleton component from the design system for all remotes, so the placeholder looks like the content it replaces. Check the CLS score for each route, since a remote that changes the size of its content after the fact is a common cause.

## 126: How do you design a preloading strategy for micro-frontends the user is likely to open next?

Use signals the shell already has: the route the user is on, the links visible in the viewport, the hover or focus events on a link and the path that most users take. Preload only the entry and the shared code for the likely next app, and do it during idle time with `requestIdleCallback` or a low priority fetch. Limit the number of preloads and skip them on slow connections or when the data saver setting is on. Measure whether the preloads are used, since a preload that is never used adds cost without benefit.

## 127: How do you decide whether a micro-frontend should be server rendered or client rendered?

Server render what is needed for the first paint and for search engines: the layout, the title, the main content and the data that is public. Client render what is private, personalized, interactive and not needed for SEO, such as a cart drawer or a live stock widget. Consider the cost of hydration as well: a large client-rendered app delays interaction even when the HTML is sent by the server. Make the decision per route, and record it in the route's owner document.

## 128: How do you handle streaming SSR with independently rendered fragments?

Stream the HTML in chunks: send the document head and the shell layout first, then send each fragment as soon as its render finishes, with a timeout for each. Use a placeholder for a slow fragment and fill it in later with a small script that replaces the placeholder, or leave the fragment to load on the client. Keep the hydration data for each fragment in its own script tag, so each boundary can hydrate independently. Monitor time to first byte and the time each fragment takes, because one slow fragment should not hold back the response.

## 129: How do you design a multi-region deployment for micro-frontends?

Deploy the static assets to a CDN with global edges, and replicate the manifest and the composition servers in each region. Keep the manifest source of truth in one region and push the published version to all regions, with a health check before the switch. The remote's APIs usually decide the latency, so place them near their users or use regional read replicas. Be explicit about which version each region serves during a rollout, since a mismatch between regions causes hard to reproduce bugs.

## 130: How do you handle a remote whose API is down while the shell is healthy?

The remote should render a degraded view: cached data if it is safe to show, a clear message if not, and the parts that do not need the failing API should still work. The shell should not treat a slow API as a broken app, so timeouts and retries belong inside the remote, with a circuit breaker to stop calling a failing service. The failure should be counted in the owning team's error budget, and the status page should reflect it, so the team sees the impact.

## 131: How do you detect version skew in production?

Each app reports its own version, the versions of its shared packages and the version of the manifest it used, along with each page view or error. The platform collects these values and computes the number of distinct versions per shared package, per route and per region. Alert when a package has more versions than the policy allows, and show the list to the teams that are out of range. Skew that exists only for a few minutes during a rollout is normal, so alert on skew that lasts longer than the rollout window.

## 132: How do you design observability that ties errors to the owning team?

Attach the app name, the version and the route to every log, trace and error. Use a trace ID that spans the shell, the remote and the API, so one request can be followed across all of them. Route alerts by ownership, using a service catalog that maps each app to a team and a pager rotation. The shell reports its own errors separately from the remotes' errors, so that a platform alert is not sent to a feature team by mistake.

## 133: How do you run a schema registry for cross-app events?

Store each event's schema in a shared registry, versioned by its name and major version, and validate the payload in development and in tests. The publisher checks its outgoing events against the schema in CI, and consumers check their expectations against the same schema. A registry gives one place to see who produces and who consumes each event, which helps with impact analysis before a change. Keep the registry simple, such as a Git repository of JSON Schema files with a review process, unless the number of events makes it worth a service.

## 134: How do you evolve a cross-app event without breaking consumers?

Add fields rather than rename or remove them, and treat new fields as optional for consumers. When a change must be breaking, publish a new event name or a new major version, have the publisher emit both for a period, and move consumers one at a time. Track the consumers of the old version and remove it only when none is left. Document the deprecation date in the schema, so that a consumer team has a clear deadline.

## 135: How do you handle a race condition when two remotes update the same state?

Shared state needs a single writer, so if two remotes update the same value, the design is wrong. Where it cannot be avoided, use a server as the source of truth, send each update with a version number, and reject or merge stale updates. On the client, apply events in order using their sequence numbers and ignore duplicates. Test the race explicitly, for example by firing both updates in a random order in an automated test.

## 136: How do you design routing ownership so two apps never claim the same URL?

Keep a route registry in the shell or in the manifest, where each entry has a prefix, an owner and a version. The build or CI step rejects a new registration that overlaps an existing prefix, unless it is an intentional override. The shell matches routes in order from most specific to least specific, and it logs any URL that matches more than one app. Review route changes as carefully as API changes, because a collision leads to a page owned by the wrong team.

## 137: How do you handle deep links into a micro-frontend that has been removed?

Keep the route table in the shell and redirect old prefixes to the new location with permanent redirects, so that bookmarks, search results and emails keep working. If the content is gone, return a 404 or 410 status code on the server, and render a helpful page rather than a blank shell. Keep the redirect rules in source control with an owner, and remove them after the search engine has updated its index, which usually takes months.

## 138: How do you avoid memory leaks when mounting and unmounting remotes repeatedly?

Every subscription, timer, event listener, observable and framework root created during mount must be released in unmount. Store the cleanup functions in one place so they are called even when the mount failed halfway. Check with the browser's heap snapshot after several navigations between two apps: if the memory keeps growing, a listener or a root is still alive. Avoid storing references to DOM nodes in a shared store, because the shared store keeps the nodes alive after the app is gone.

## 139: How do you isolate global event listeners and timers between remotes?

Give each remote a wrapper for `addEventListener` and `setInterval` that records what it added, so the shell can remove all of them when the remote unmounts. Use `AbortController` with the `signal` option, so one call removes every listener that a component registered. Check the list of listeners in the browser's developer tools after unmount to confirm there is nothing left. Shared global handlers, such as a resize listener, should belong to the shell, not to a remote.

## 140: How do you measure the organizational cost of micro-frontends?

Track the number of cross-team tickets, the time from a change to its production release, the number of incidents that involved more than one team, and the time spent by the platform team on support requests. Compare these numbers with the baseline from the monolith. Survey the teams about the friction in the release process and the clarity of the ownership model. These measures show whether the split is paying off, and they reveal when the boundaries need to change.

## 141: When should two micro-frontends be merged back together?

Merge them when they always change together, share most of their data and state, are owned by the same team in practice, and need to be released at the same time. A signal is a long list of cross-app events that exist only to keep two parts in sync. Another signal is a page that cannot be tested without the other app running. Merging back is not a failure; it is a correction of a boundary that did not match the work.

## 142: How would you migrate a 2 million line monolith to micro-frontends over two years?

Start with the platform: the shell, the manifest, the CI templates, the design system and the observability, and run a pilot with one team on one low-risk route. Use the strangler pattern with a router in front, and move routes in order of business value and of team readiness, not by the code's structure. Set a rule that new features are built only as micro-frontends from day one, so the monolith shrinks over time. Measure the share of traffic on the new code, the release frequency and the incident rate, and pause the migration if the metrics get worse. Plan the retirement of the monolith's shared code and its owner, because the last part is often the hardest.

## 143: How would you design a micro-frontend system for a bank with strict audit needs?

Each micro-frontend must have a recorded version, a signed build and an approval trail for every deploy, and the manifest changes must be logged and reviewable. The shell handles authentication, session timeouts and the audit log for user actions, and it passes an audit context to each remote through a narrow API. Shared libraries are vetted and pinned, with a software bill of materials for each release. The sensitive flows, such as payments and transfers, are isolated in their own app with stricter CSP rules, and their access is limited by role. Every incident is traced to the version, the owner and the approval that shipped it.

## 144: How do you design a release pipeline for a design system that many independent consumers use?

Automate the release: semantic versioning based on the commit messages, a changelog, the generated type definitions and a visual regression suite. Publish a preview build that consumers can try before the final release, and run each consumer app's own tests against the candidate in CI. Track which versions each app uses, and provide a deprecation policy with dates. Give consumer teams a way to report a visual regression quickly, and make rollback a version pin change in the consumer's manifest.

## 145: How do you run A/B tests consistently across micro-frontends?

Assign the user to a variant once, at the edge or in the shell, and store the assignment in a cookie or a first-party identifier, so every app reads the same value. Pass the variant to each remote through the shell context rather than letting each app randomize on its own. Log the variant in the analytics of every app, so the experiment can be measured across the whole journey. Make sure the variant does not change between apps in the same session, or the experiment results will be mixed.

## 146: How do you load localization data for many remotes at scale?

Split the translation files by app and by locale, so a user only downloads the strings for the routes they visit and the locale they use. Serve them from a CDN with versioned names, and let each remote request its own bundle through a shared loader that caches the result. Use a fallback chain, such as the user's locale, then the regional default, then English, and report missing keys to the owning team. Keep the number format and currency formatting in one shared helper.

## 147: How do you design a micro-frontend system for an offline-capable mobile web app?

A service worker is the core tool for offline support. It caches the shell, the manifest and the versioned remote entries, and it must update them carefully, since an old cached manifest can point to bundles that no longer exist. Use a versioned cache for each release and delete old caches only after the new version is active. Remotes should handle missing network data by showing cached content or a queued action. Background sync can replay writes when the user is back online, and the server must be idempotent so a replay does not duplicate an order.

## 148: How do you choose between Module Federation, Native Federation, single-spa and iframes for a given project?

Start from the constraints. Choose Module Federation when the team uses Webpack or Rspack, needs runtime sharing of React or Angular and wants a mature plugin ecosystem. Choose Native Federation when the team uses Angular and wants builds that follow the browser's native module system. Choose single-spa when the apps use several frameworks and the team needs a lifecycle-based router across them. Choose iframes when strong isolation matters more than integration, such as for embedded third-party content, and be prepared for the limits on routing and layout. Write down the decision and the conditions that would change it, and revisit the decision when the constraints change.

## 149: How do you evaluate a micro-frontend framework choice as a long-term decision?

Evaluate the project's maintenance state, the release cadence and the number of maintainers, since a single maintainer is a risk for a core part of the page. Test the framework with a realistic prototype, including a failure, a rollback, a shared library upgrade and a deploy by two teams at once. Check how easily the team can leave: if the choice locks the build tool, the framework version or the runtime, the exit cost is high. Keep the integration behind a thin internal interface, so that the rest of the code does not depend on the framework's API.

## 150: What trade-offs would you present to leadership before approving micro-frontends?

Present the benefits in terms the business uses: faster independent releases, clearer ownership, the ability to hire and scale teams and smaller blast radius for a bad change. Present the costs with numbers: the platform team size, the extra JavaScript and the performance budget, the work on shared libraries and the observability, and the time to migrate. Describe the risks, such as a distributed monolith, version skew and a weak design system, and how each will be watched. Propose a pilot with clear success measures and a stop condition, so that leadership can decide with evidence rather than a promise.
