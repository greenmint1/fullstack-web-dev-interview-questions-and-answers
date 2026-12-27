# System Design with Vue.js and Nuxt Interview Questions and Answers

_Last updated: December 13, 2026_

This file has 150 interview questions and answers: 50 easy, 50 moderate and 50 advanced. It treats Vue and Nuxt as building blocks for real systems, so the questions cover architecture, state, rendering modes, caching, deployment, scale and trade-offs rather than syntax. The answers target Vue 3.5 (the current stable line, with 3.6 and its Vapor mode still in release candidates) and Nuxt 4 (4.7 at the time of writing).

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What does system design mean for a Vue and Nuxt application?](#1-what-does-system-design-mean-for-a-vue-and-nuxt-application)
- [2: What is the difference between Vue and Nuxt in an architecture?](#2-what-is-the-difference-between-vue-and-nuxt-in-an-architecture)
- [3: How do you decide between a plain Vue SPA and Nuxt?](#3-how-do-you-decide-between-a-plain-vue-spa-and-nuxt)
- [4: What does a typical Nuxt 4 project folder structure look like?](#4-what-does-a-typical-nuxt-4-project-folder-structure-look-like)
- [5: Why does Nuxt 4 put app code inside the app directory?](#5-why-does-nuxt-4-put-app-code-inside-the-app-directory)
- [6: What is the Composition API and why does it matter for architecture?](#6-what-is-the-composition-api-and-why-does-it-matter-for-architecture)
- [7: What is a composable and how do you structure one?](#7-what-is-a-composable-and-how-do-you-structure-one)
- [8: How do you split a feature into folders in a Vue app?](#8-how-do-you-split-a-feature-into-folders-in-a-vue-app)
- [9: What is the role of script setup in a component design?](#9-what-is-the-role-of-script-setup-in-a-component-design)
- [10: What is reactivity in Vue 3 and what are ref and reactive?](#10-what-is-reactivity-in-vue-3-and-what-are-ref-and-reactive)
- [11: When do you use ref versus reactive?](#11-when-do-you-use-ref-versus-reactive)
- [12: What is computed and when should you use it over a method?](#12-what-is-computed-and-when-should-you-use-it-over-a-method)
- [13: What is watch versus watchEffect?](#13-what-is-watch-versus-watcheffect)
- [14: What are props and emits, and why are they part of the component contract?](#14-what-are-props-and-emits-and-why-are-they-part-of-the-component-contract)
- [15: What is provide and inject and when is it a good fit?](#15-what-is-provide-and-inject-and-when-is-it-a-good-fit)
- [16: What is the difference between a smart and a presentational component?](#16-what-is-the-difference-between-a-smart-and-a-presentational-component)
- [17: What is Pinia and why did it replace Vuex?](#17-what-is-pinia-and-why-did-it-replace-vuex)
- [18: What is server state and how does it differ from client state?](#18-what-is-server-state-and-how-does-it-differ-from-client-state)
- [19: What is useFetch in Nuxt?](#19-what-is-usefetch-in-nuxt)
- [20: What is useAsyncData and when do you pick it over useFetch?](#20-what-is-useasyncdata-and-when-do-you-pick-it-over-usefetch)
- [21: What does the Nuxt rendering mode mean?](#21-what-does-the-nuxt-rendering-mode-mean)
- [22: What is server-side rendering and what does it cost?](#22-what-is-server-side-rendering-and-what-does-it-cost)
- [23: What is static site generation in Nuxt?](#23-what-is-static-site-generation-in-nuxt)
- [24: What is hydration and why can it fail?](#24-what-is-hydration-and-why-can-it-fail)
- [25: What is Nitro in Nuxt?](#25-what-is-nitro-in-nuxt)
- [26: What are server routes in Nuxt and where do they live?](#26-what-are-server-routes-in-nuxt-and-where-do-they-live)
- [27: What is a Nuxt layer?](#27-what-is-a-nuxt-layer)
- [28: What is file-based routing in Nuxt?](#28-what-is-file-based-routing-in-nuxt)
- [29: What is a plugin in Nuxt and when should you use one?](#29-what-is-a-plugin-in-nuxt-and-when-should-you-use-one)
- [30: What is middleware in Nuxt?](#30-what-is-middleware-in-nuxt)
- [31: What is the difference between route middleware and server middleware?](#31-what-is-the-difference-between-route-middleware-and-server-middleware)
- [32: What is useState in Nuxt and why is it SSR safe?](#32-what-is-usestate-in-nuxt-and-why-is-it-ssr-safe)
- [33: What is the runtime config and how does it differ from public runtime config?](#33-what-is-the-runtime-config-and-how-does-it-differ-from-public-runtime-config)
- [34: How do you handle a failed page or component in Vue and Nuxt?](#34-how-do-you-handle-a-failed-page-or-component-in-vue-and-nuxt)
- [35: What is Suspense in Vue and where does it sit in the design?](#35-what-is-suspense-in-vue-and-where-does-it-sit-in-the-design)
- [36: What is the difference between lazy loading and code splitting in Vue?](#36-what-is-the-difference-between-lazy-loading-and-code-splitting-in-vue)
- [37: What are navigation guards in Vue Router and where do they fit?](#37-what-are-navigation-guards-in-vue-router-and-where-do-they-fit)
- [38: What is i18n and what does @nuxtjs/i18n provide?](#38-what-is-i18n-and-what-does-nuxtjsi18n-provide)
- [39: What is a component library and how do you pick one?](#39-what-is-a-component-library-and-how-do-you-pick-one)
- [40: What is Vite and why does Nuxt use it?](#40-what-is-vite-and-why-does-nuxt-use-it)
- [41: What is a micro-frontend?](#41-what-is-a-micro-frontend)
- [42: What is a design system and how do tokens fit?](#42-what-is-a-design-system-and-how-do-tokens-fit)
- [43: What is the difference between Nuxt modules and layers?](#43-what-is-the-difference-between-nuxt-modules-and-layers)
- [44: What is auto-import in Nuxt?](#44-what-is-auto-import-in-nuxt)
- [45: What is app.vue and why does it matter?](#45-what-is-appvue-and-why-does-it-matter)
- [46: What is vue-tsc and why run it in CI?](#46-what-is-vue-tsc-and-why-run-it-in-ci)
- [47: What is the difference between a Vue plugin and a composable?](#47-what-is-the-difference-between-a-vue-plugin-and-a-composable)
- [48: What is Vitest and what does Vue Test Utils add?](#48-what-is-vitest-and-what-does-vue-test-utils-add)
- [49: What is the components directory auto-registration in Nuxt?](#49-what-is-the-components-directory-auto-registration-in-nuxt)
- [50: What is a dynamic route in Nuxt and how do you read its params?](#50-what-is-a-dynamic-route-in-nuxt-and-how-do-you-read-its-params)

### Moderate Questions (51-100)

- [51: How do you design a Pinia store boundary for a large app?](#51-how-do-you-design-a-pinia-store-boundary-for-a-large-app)
- [52: How do you persist Pinia state across SSR and client without leaks?](#52-how-do-you-persist-pinia-state-across-ssr-and-client-without-leaks)
- [53: When should server state live in TanStack Query instead of Pinia?](#53-when-should-server-state-live-in-tanstack-query-instead-of-pinia)
- [54: How do you set up TanStack Query in Nuxt with SSR hydration?](#54-how-do-you-set-up-tanstack-query-in-nuxt-with-ssr-hydration)
- [55: How do you prevent duplicate requests and stale data with useFetch keys?](#55-how-do-you-prevent-duplicate-requests-and-stale-data-with-usefetch-keys)
- [56: How do you pick a cache strategy with useFetch and getCachedData?](#56-how-do-you-pick-a-cache-strategy-with-usefetch-and-getcacheddata)
- [57: How do you design route rules: prerender, swr, isr, ssr false?](#57-how-do-you-design-route-rules-prerender-swr-isr-ssr-false)
- [58: What does ISR mean in Nuxt and which presets support it?](#58-what-does-isr-mean-in-nuxt-and-which-presets-support-it)
- [59: How do you build a hybrid app mixing static pages and dynamic pages?](#59-how-do-you-build-a-hybrid-app-mixing-static-pages-and-dynamic-pages)
- [60: How do you invalidate a cached page or API response?](#60-how-do-you-invalidate-a-cached-page-or-api-response)
- [61: How do you structure Nitro server API routes with validation?](#61-how-do-you-structure-nitro-server-api-routes-with-validation)
- [62: How do you share types between the Nitro API and the client?](#62-how-do-you-share-types-between-the-nitro-api-and-the-client)
- [63: How do you handle authentication with cookies in Nuxt?](#63-how-do-you-handle-authentication-with-cookies-in-nuxt)
- [64: How do you protect routes with middleware and server checks?](#64-how-do-you-protect-routes-with-middleware-and-server-checks)
- [65: How do you handle sessions and refresh tokens in an SSR app?](#65-how-do-you-handle-sessions-and-refresh-tokens-in-an-ssr-app)
- [66: How do you design a shared Nuxt layer for multiple apps?](#66-how-do-you-design-a-shared-nuxt-layer-for-multiple-apps)
- [67: How do you version and publish a layer?](#67-how-do-you-version-and-publish-a-layer)
- [68: How do you do i18n with locale routes and SEO?](#68-how-do-you-do-i18n-with-locale-routes-and-seo)
- [69: How do you lazy load a heavy component without hurting SSR?](#69-how-do-you-lazy-load-a-heavy-component-without-hurting-ssr)
- [70: How do you handle the ClientOnly boundary and its trade-offs?](#70-how-do-you-handle-the-clientonly-boundary-and-its-trade-offs)
- [71: How do you avoid hydration mismatch from time, random IDs or locale?](#71-how-do-you-avoid-hydration-mismatch-from-time-random-ids-or-locale)
- [72: How do you manage a form with validation in a large Vue app?](#72-how-do-you-manage-a-form-with-validation-in-a-large-vue-app)
- [73: How do you design a data table component for large lists?](#73-how-do-you-design-a-data-table-component-for-large-lists)
- [74: How do you virtualize long lists in Vue?](#74-how-do-you-virtualize-long-lists-in-vue)
- [75: How do you optimise reactivity with shallowRef, markRaw and avoid deep reactive data?](#75-how-do-you-optimise-reactivity-with-shallowref-markraw-and-avoid-deep-reactive-data)
- [76: How do you use v-memo and v-once and when do they help?](#76-how-do-you-use-v-memo-and-v-once-and-when-do-they-help)
- [77: How do you reduce bundle size in a Nuxt app?](#77-how-do-you-reduce-bundle-size-in-a-nuxt-app)
- [78: How do you choose a deployment preset in Nitro?](#78-how-do-you-choose-a-deployment-preset-in-nitro)
- [79: How do you deploy Nuxt to a serverless platform and what breaks?](#79-how-do-you-deploy-nuxt-to-a-serverless-platform-and-what-breaks)
- [80: How do you deploy a Nuxt app to a Node server with a cache layer?](#80-how-do-you-deploy-a-nuxt-app-to-a-node-server-with-a-cache-layer)
- [81: How do you use route-level caching with Nitro cached handlers?](#81-how-do-you-use-route-level-caching-with-nitro-cached-handlers)
- [82: How do you handle environment variables across build and runtime?](#82-how-do-you-handle-environment-variables-across-build-and-runtime)
- [83: How do you set up error handling and a global error page?](#83-how-do-you-set-up-error-handling-and-a-global-error-page)
- [84: How do you add telemetry and error tracking?](#84-how-do-you-add-telemetry-and-error-tracking)
- [85: How do you test composables in isolation?](#85-how-do-you-test-composables-in-isolation)
- [86: How do you test a Nuxt page with Nuxt test utils?](#86-how-do-you-test-a-nuxt-page-with-nuxt-test-utils)
- [87: How do you test Pinia stores?](#87-how-do-you-test-pinia-stores)
- [88: How do you mock server responses in tests with MSW?](#88-how-do-you-mock-server-responses-in-tests-with-msw)
- [89: How do you write end-to-end tests with Playwright for a Nuxt app?](#89-how-do-you-write-end-to-end-tests-with-playwright-for-a-nuxt-app)
- [90: How do you structure a monorepo with multiple Nuxt apps?](#90-how-do-you-structure-a-monorepo-with-multiple-nuxt-apps)
- [91: How do you add a design system component library to Nuxt?](#91-how-do-you-add-a-design-system-component-library-to-nuxt)
- [92: How do you handle theming and dark mode with SSR?](#92-how-do-you-handle-theming-and-dark-mode-with-ssr)
- [93: How do you handle accessibility in a component library?](#93-how-do-you-handle-accessibility-in-a-component-library)
- [94: How do you manage feature flags in a Nuxt app?](#94-how-do-you-manage-feature-flags-in-a-nuxt-app)
- [95: How do you implement optimistic updates with TanStack Query?](#95-how-do-you-implement-optimistic-updates-with-tanstack-query)
- [96: How do you handle pagination and infinite scroll with server state?](#96-how-do-you-handle-pagination-and-infinite-scroll-with-server-state)
- [97: How do you handle file uploads in a Nuxt app?](#97-how-do-you-handle-file-uploads-in-a-nuxt-app)
- [98: How do you use WebSockets or server-sent events with Nuxt server routes?](#98-how-do-you-use-websockets-or-server-sent-events-with-nuxt-server-routes)
- [99: How do you pick between Vuex and Pinia during a migration?](#99-how-do-you-pick-between-vuex-and-pinia-during-a-migration)
- [100: How do you debug a slow Nuxt page in production?](#100-how-do-you-debug-a-slow-nuxt-page-in-production)

### Advanced Questions (101-150)

- [101: How does the Vue reactivity system track dependencies internally?](#101-how-does-the-vue-reactivity-system-track-dependencies-internally)
- [102: How does the Vue compiler split static and dynamic parts of a template?](#102-how-does-the-vue-compiler-split-static-and-dynamic-parts-of-a-template)
- [103: What is Vapor mode and what problem does it solve?](#103-what-is-vapor-mode-and-what-problem-does-it-solve)
- [104: What trade-offs does Vapor mode bring for a large app?](#104-what-trade-offs-does-vapor-mode-bring-for-a-large-app)
- [105: How does the Vue scheduler batch updates and why does it matter?](#105-how-does-the-vue-scheduler-batch-updates-and-why-does-it-matter)
- [106: How does Nuxt's payload work and how does it reduce hydration cost?](#106-how-does-nuxts-payload-work-and-how-does-it-reduce-hydration-cost)
- [107: What are Nuxt islands and when do they help?](#107-what-are-nuxt-islands-and-when-do-they-help)
- [108: How does Nuxt decide what to prerender at build time?](#108-how-does-nuxt-decide-what-to-prerender-at-build-time)
- [109: How do you handle streaming SSR and where can it fail?](#109-how-do-you-handle-streaming-ssr-and-where-can-it-fail)
- [110: How do you handle a slow upstream API during SSR without blocking the page?](#110-how-do-you-handle-a-slow-upstream-api-during-ssr-without-blocking-the-page)
- [111: How do you design a cache key strategy across user-specific and public content?](#111-how-do-you-design-a-cache-key-strategy-across-user-specific-and-public-content)
- [112: What are the security risks of SSR state leaking between requests?](#112-what-are-the-security-risks-of-ssr-state-leaking-between-requests)
- [113: How do you guard against XSS in Vue templates and v-html?](#113-how-do-you-guard-against-xss-in-vue-templates-and-v-html)
- [114: How do you protect Nitro routes against CSRF and abuse?](#114-how-do-you-protect-nitro-routes-against-csrf-and-abuse)
- [115: How would you design a content site with Nuxt Content and static generation?](#115-how-would-you-design-a-content-site-with-nuxt-content-and-static-generation)
- [116: How would you design a real-time dashboard in Nuxt?](#116-how-would-you-design-a-real-time-dashboard-in-nuxt)
- [117: How would you design an e-commerce product catalog in Nuxt?](#117-how-would-you-design-an-e-commerce-product-catalog-in-nuxt)
- [118: How would you keep a checkout flow reliable in Vue and Nuxt?](#118-how-would-you-keep-a-checkout-flow-reliable-in-vue-and-nuxt)
- [119: How do you design micro-frontends with Vue and Nuxt and what are the trade-offs?](#119-how-do-you-design-micro-frontends-with-vue-and-nuxt-and-what-are-the-trade-offs)
- [120: How do you split a Nuxt monolith into multiple apps behind one domain?](#120-how-do-you-split-a-nuxt-monolith-into-multiple-apps-behind-one-domain)
- [121: How do you handle runtime composition or module federation with Vue?](#121-how-do-you-handle-runtime-composition-or-module-federation-with-vue)
- [122: What breaks when you run Nuxt on edge runtimes?](#122-what-breaks-when-you-run-nuxt-on-edge-runtimes)
- [123: How do you scale a Nuxt SSR server horizontally?](#123-how-do-you-scale-a-nuxt-ssr-server-horizontally)
- [124: How do you measure and budget Core Web Vitals for a Nuxt app?](#124-how-do-you-measure-and-budget-core-web-vitals-for-a-nuxt-app)
- [125: How do you handle a failed chunk load after a deploy?](#125-how-do-you-handle-a-failed-chunk-load-after-a-deploy)
- [126: How do you run zero-downtime deploys of a Nuxt app with changing asset hashes?](#126-how-do-you-run-zero-downtime-deploys-of-a-nuxt-app-with-changing-asset-hashes)
- [127: How do you debug memory leaks in a long-running SSR server?](#127-how-do-you-debug-memory-leaks-in-a-long-running-ssr-server)
- [128: How do you handle a hydration mismatch that only appears in production?](#128-how-do-you-handle-a-hydration-mismatch-that-only-appears-in-production)
- [129: How do you design error recovery for API failures in a dashboard?](#129-how-do-you-design-error-recovery-for-api-failures-in-a-dashboard)
- [130: How do you prevent request waterfalls in nested components and pages?](#130-how-do-you-prevent-request-waterfalls-in-nested-components-and-pages)
- [131: How do you design a reactive store that scales to thousands of entities?](#131-how-do-you-design-a-reactive-store-that-scales-to-thousands-of-entities)
- [132: How do you isolate SSR request state in Pinia and composables?](#132-how-do-you-isolate-ssr-request-state-in-pinia-and-composables)
- [133: How do you use Nuxt layers across a multi-tenant product?](#133-how-do-you-use-nuxt-layers-across-a-multi-tenant-product)
- [134: How do you design RBAC authorization across client and server?](#134-how-do-you-design-rbac-authorization-across-client-and-server)
- [135: How do you handle CSP headers with inline scripts in Nuxt?](#135-how-do-you-handle-csp-headers-with-inline-scripts-in-nuxt)
- [136: How do you keep secrets out of the client bundle?](#136-how-do-you-keep-secrets-out-of-the-client-bundle)
- [137: How do you implement rate limiting in Nitro routes?](#137-how-do-you-implement-rate-limiting-in-nitro-routes)
- [138: How do you run background jobs with a Nuxt app?](#138-how-do-you-run-background-jobs-with-a-nuxt-app)
- [139: How do you handle localised content and fallbacks at scale?](#139-how-do-you-handle-localised-content-and-fallbacks-at-scale)
- [140: How do you design an offline-tolerant client with a service worker in Nuxt?](#140-how-do-you-design-an-offline-tolerant-client-with-a-service-worker-in-nuxt)
- [141: How do you plan a rewrite of a legacy Options API app to Composition API?](#141-how-do-you-plan-a-rewrite-of-a-legacy-options-api-app-to-composition-api)
- [142: How do you plan a migration from Nuxt 3 to Nuxt 4?](#142-how-do-you-plan-a-migration-from-nuxt-3-to-nuxt-4)
- [143: How do you choose between Nuxt and a pure SPA for an internal admin tool?](#143-how-do-you-choose-between-nuxt-and-a-pure-spa-for-an-internal-admin-tool)
- [144: How do you design a backend-for-frontend with Nitro?](#144-how-do-you-design-a-backend-for-frontend-with-nitro)
- [145: How do you monitor cache hit ratio and render time for an SSR app?](#145-how-do-you-monitor-cache-hit-ratio-and-render-time-for-an-ssr-app)
- [146: How do you handle a stale ISR page after a CMS update?](#146-how-do-you-handle-a-stale-isr-page-after-a-cms-update)
- [147: How do you reason about the cost of SSR versus static at scale?](#147-how-do-you-reason-about-the-cost-of-ssr-versus-static-at-scale)
- [148: How do you run A/B tests in a Nuxt app without flicker?](#148-how-do-you-run-ab-tests-in-a-nuxt-app-without-flicker)
- [149: How do you design a permission-aware dashboard that caches per role?](#149-how-do-you-design-a-permission-aware-dashboard-that-caches-per-role)
- [150: How would you structure a large Vue and Nuxt codebase with clear team ownership?](#150-how-would-you-structure-a-large-vue-and-nuxt-codebase-with-clear-team-ownership)

---

# Easy Questions (1-50)

## 1: What does system design mean for a Vue and Nuxt application?

It means deciding how the parts of the app fit together: where data comes from, where state lives, how pages are rendered, how code is split across teams, and how the app is deployed and scaled. For Vue and Nuxt, the key decisions are the component and composable boundaries, the state split between client and server, the rendering mode per route, and the server layer that Nitro provides. Good design makes each of these choices explicit and easy to change later.

## 2: What is the difference between Vue and Nuxt in an architecture?

Vue is a UI library that handles components, reactivity and rendering in the browser. Nuxt is a framework built on Vue and Vite that adds routing, server rendering, static generation, data fetching helpers, a server layer through Nitro, and build and deploy presets. Vue decides how a view updates. Nuxt decides where and when that view is rendered and how the app is delivered.

## 3: How do you decide between a plain Vue SPA and Nuxt?

Pick a plain Vue SPA with Vite when the app sits behind a login, has no SEO needs, and has no need for a server layer. Pick Nuxt when public pages need fast first paint and indexing, when you want per-route rendering choices, or when you need API routes close to the UI. A common middle path is Nuxt with `ssr: false` for an internal admin tool, which keeps the same conventions without a rendering server.

## 4: What does a typical Nuxt 4 project folder structure look like?

Nuxt 4 moves app code into an `app/` directory, while server code stays at the root. A typical layout is:

```text
app/
  app.vue
  pages/
  layouts/
  components/
  composables/
  middleware/
  plugins/
  stores/
server/
  api/
  routes/
  utils/
nuxt.config.ts
```

Group feature code under `app/features/<name>` only when the team and the number of screens justify it. Otherwise keep the default folders and let auto-imports do the wiring.

## 5: Why does Nuxt 4 put app code inside the app directory?

The `app/` directory separates browser-facing code from the server and config files at the root. It keeps `server/`, `shared/` and config out of the client build graph, which makes ownership clearer and avoids accidental imports of server-only code into components. It also makes the boundary visible in code review, which matters once a project has several teams.

## 6: What is the Composition API and why does it matter for architecture?

The Composition API lets you group logic by feature inside `setup()` or `<script setup>` instead of splitting it across `data`, `methods` and `computed` options. Because the logic is plain functions, you can move it into composables and reuse it across components and apps. That makes it the foundation for sharing behaviour, testing it in isolation, and keeping large components readable.

## 7: What is a composable and how do you structure one?

A composable is a function whose name starts with `use` and that returns reactive state and functions. It can use other composables and lifecycle hooks, and it should be called inside `setup()` or another composable. A small example:

```ts
// app/composables/useCounter.ts
export function useCounter(initial = 0) {
  const count = ref(initial);
  const double = computed(() => count.value * 2);
  const increment = () => count.value++;
  return { count, double, increment };
}
```

Keep each composable focused on one concern, and let it take inputs as refs or getters so callers can pass reactive values.

## 8: How do you split a feature into folders in a Vue app?

Put the feature's components, composables, types and API calls in one folder, and expose only a small public surface through an `index.ts` file. Other features import from that surface and never reach into internal files. This keeps dependencies one-directional: shared UI and utilities at the bottom, features in the middle, and pages at the top. It also makes a feature easier to move, delete or own by a team.

## 9: What is the role of script setup in a component design?

`<script setup>` is the compile-time syntax for the Composition API. Top-level bindings are exposed to the template automatically, and `defineProps`, `defineEmits` and `defineModel` declare the component's contract. It reduces boilerplate, and the compiler can optimise the output. For architecture, it pushes components toward a small, typed interface and keeps logic in composables.

## 10: What is reactivity in Vue 3 and what are ref and reactive?

Vue 3 tracks which effects read which reactive values and reruns only those effects when the values change. `ref` wraps a single value and is read through `.value` in script (auto-unwrapped in templates). `reactive` wraps an object and returns a proxy that tracks property access. `reactive` relies on JavaScript Proxies, and `ref` uses a getter and setter on a wrapper object. Destructuring a `reactive` object loses reactivity for its primitive properties, so use `toRefs` when you need to pull them out.

## 11: When do you use ref versus reactive?

Use `ref` by default. It works for primitives, objects and arrays, can be passed around as a single value, and is easy to replace wholesale. Use `reactive` for a small, stable object whose shape you do not replace. Teams that standardise on `ref` avoid the destructuring trap and make the code easier to review.

## 12: What is computed and when should you use it over a method?

`computed` caches its result and recalculates only when its reactive dependencies change. A method runs on every render that calls it. Use `computed` for derived data, such as a filtered list or a total, and use a method for actions or work that depends on arguments that change per call.

## 13: What is watch versus watchEffect?

`watch` observes specific sources and gives you the old and new values, and it runs lazily by default. `watchEffect` runs immediately and tracks whatever reactive values it reads. Use `watch` when you need to react to a specific change, such as a route parameter, and `watchEffect` for side effects that depend on several values at once. Avoid using either to derive state that `computed` can express.

## 14: What are props and emits, and why are they part of the component contract?

Props flow data down and emits send events up, so together they form the public API of a component. Declaring them with types makes the contract visible and testable. Keeping the contract small, with few props and clearly named events, is what allows a component to be reused across features without leaking internals.

## 15: What is provide and inject and when is it a good fit?

`provide` and `inject` pass a value down a component tree without threading props through every level. They suit scoped dependencies such as a form context, a table configuration, or a tenant-specific service. They are a poor fit for global app state, because the dependency is implicit and hard to trace. Use a Pinia store for that.

## 16: What is the difference between a smart and a presentational component?

A smart component fetches data, holds state and calls actions. A presentational component receives props and emits events and does no data work itself. Separating them lets you test and style the presentational layer in isolation and swap data sources without touching the UI. In Vue this split usually maps to pages and feature containers on one side and reusable UI components on the other.

## 17: What is Pinia and why did it replace Vuex?

Pinia is the official state management library for Vue 3. It offers stores defined with `defineStore`, full TypeScript inference without extra typing ceremony, no mutation-only rule, and a flat structure without modules nesting. The Vue team recommends it for new projects, and Vuex is now in maintenance mode. It is the sensible default for client state in a new Vue or Nuxt app.

## 18: What is server state and how does it differ from client state?

Server state is data owned by a backend and cached on the client, such as a product list or a user's orders. It can be stale, shared across users, and changed by others. Client state is data the browser owns, such as a theme, an open modal or a draft form. Mixing the two in one store is a common source of stale data bugs, so most teams keep them in separate tools.

## 19: What is useFetch in Nuxt?

`useFetch` is a Nuxt composable that wraps `$fetch` and handles SSR. On the server it fetches data during rendering and serialises the result into the payload, then the client reuses it during hydration instead of fetching again. It returns reactive `data`, `pending`, `error` and `refresh`. It takes a URL or a function and an options object with a `key` that identifies the request in the cache.

```ts
const {
  data: products,
  pending,
  error,
} = await useFetch("/api/products", {
  query: { category: "shoes" },
});
```

## 20: What is useAsyncData and when do you pick it over useFetch?

`useAsyncData` takes a unique key and an async function that can call any code, not only `$fetch`. Use it when you need to call an SDK, combine several sources, or run custom logic. Use `useFetch` for plain HTTP calls to an API, because it sets up the key and the request options for you. Both share the same SSR and payload behaviour.

## 21: What does the Nuxt rendering mode mean?

A rendering mode defines when HTML is produced: at request time on the server (SSR), at build time (static generation or prerendering), or in the browser only (client-side rendering). Nuxt lets you pick the mode per route through `routeRules`, so a marketing page can be prerendered while a dashboard renders client-side. The choice affects first paint, freshness, server cost and SEO.

## 22: What is server-side rendering and what does it cost?

Server-side rendering runs the Vue app on the server for each request and sends complete HTML. It improves first paint on slow devices and makes content visible to crawlers. The cost is server CPU for every request, higher time to first byte when data is slow, and the need to keep server and browser code safe to run in both places. Caching the rendered output or the data reduces that cost.

## 23: What is static site generation in Nuxt?

Static site generation renders pages to HTML files at build time, using `nuxt generate` or prerender rules. The output can be served from a CDN with no server at request time. It suits content that changes rarely, such as docs or a blog. The trade-off is that content updates need a rebuild unless you combine prerendering with revalidation.

## 24: What is hydration and why can it fail?

Hydration is the step where Vue attaches event listeners and reactivity to HTML that the server already rendered. It fails, or produces a mismatch, when the server output differs from the first client render, for example because of the current time, a random ID, a locale that differs between server and browser, or a `window` check in the template. Vue then warns and may re-render the affected part, which costs performance and can flash content.

## 25: What is Nitro in Nuxt?

Nitro is the server engine inside Nuxt. It runs the SSR renderer and the `server/` directory routes, and it builds the output for a target platform through presets. The same code can run on a Node server, a serverless function, an edge runtime or as static files. Nitro also provides the caching helpers, storage drivers and route handling used by Nuxt's data layer.

## 26: What are server routes in Nuxt and where do they live?

Server routes are handlers in `server/api/` for `/api/*` paths and in `server/routes/` for other paths. They use `defineEventHandler`, which receives an event and returns JSON or other data. They run on the server only, so they are the right place for secrets, database access and calls to private services.

```ts
// server/api/products.get.ts
export default defineEventHandler(async (event) => {
  const query = getQuery(event);
  return listProducts({ category: query.category as string | undefined });
});
```

## 27: What is a Nuxt layer?

A layer is a reusable Nuxt project that another project extends. It can contribute components, composables, pages, server routes, plugins and config. Layers let one team ship a shared base, such as a UI kit with auth and i18n setup, and let several apps consume it. They are declared in the `extends` option of `nuxt.config.ts`.

## 28: What is file-based routing in Nuxt?

Nuxt builds the router from the files in `app/pages/`. A file named `products/index.vue` maps to `/products`, and `products/[id].vue` maps to `/products/:id`. Nested folders create nested routes, and a `[...slug].vue` file catches the rest of the path. This keeps the route table in sync with the file tree, which reduces configuration drift.

## 29: What is a plugin in Nuxt and when should you use one?

A plugin is a file in `app/plugins/` that runs once when the app starts, on the server, the client or both. Use it to register global libraries, set up a client such as the TanStack Query client, or provide helpers through `provide`. Keep plugins small. Heavy work in a plugin delays every page.

## 30: What is middleware in Nuxt?

Nuxt has route middleware that runs before navigation to a page, and it can redirect or block the route. It lives in `app/middleware/` and is attached with `definePageMeta({ middleware: ['auth'] })`. Use it for client-side navigation checks, such as sending anonymous users to a login page. It is not a security boundary on its own, because the API must still check permissions.

## 31: What is the difference between route middleware and server middleware?

Route middleware runs in the Vue app during navigation, on the client and during SSR, and it controls which pages render. Server middleware lives in `server/middleware/` and runs for every request to the Nitro server, before any route handler. Use server middleware for request-level tasks such as reading a session cookie or adding headers, and route middleware for navigation decisions.

## 32: What is useState in Nuxt and why is it SSR safe?

`useState` creates a shared reactive value keyed by name. On the server, it is stored per request, so one user's value does not leak to another. The value is serialised into the payload and restored on the client during hydration. Use it for small shared state such as a locale or a banner flag. Plain module-level `ref` objects are shared across requests on the server and cause leaks.

## 33: What is the runtime config and how does it differ from public runtime config?

`runtimeConfig` holds values read at runtime with `useRuntimeConfig()`, and environment variables can override them without a rebuild. Keys at the top level are private and available only on the server. Keys under `runtimeConfig.public` are exposed to the browser, so they must never contain secrets. This split is the main guard against leaking API keys into the client bundle.

## 34: How do you handle a failed page or component in Vue and Nuxt?

Nuxt uses `app/error.vue` as the global error page for unhandled errors in rendering or navigation. In components, `onErrorCaptured` lets a parent catch errors from its children and show a fallback. For API failures, handle the `error` value returned by `useFetch` in the template rather than letting it bubble to the global page. Each layer should show a message that fits its scope.

## 35: What is Suspense in Vue and where does it sit in the design?

`Suspense` is a built-in component that shows a fallback while a descendant with async `setup()` or an async component is pending. It lets you place loading states at the right level of the tree. Nuxt uses it for page transitions and async data. It is still marked experimental in Vue, so keep usage narrow and test error handling around it.

## 36: What is the difference between lazy loading and code splitting in Vue?

Code splitting is the build-time process that puts modules into separate chunks. Lazy loading is the runtime decision to fetch a chunk when it is needed, usually with `defineAsyncComponent` or a dynamic `import()`. Vite splits chunks automatically for route components in Nuxt, so manual splitting is only needed for heavy components inside a page, such as a chart or an editor.

## 37: What are navigation guards in Vue Router and where do they fit?

Navigation guards run before, during and after route changes. `beforeEach` and `beforeEnter` can allow, redirect or cancel a navigation. In Nuxt you use route middleware instead of raw guards, and it wraps the same router hooks. Put navigation rules in one place, so a reviewer can see every rule that can redirect a user.

## 38: What is i18n and what does @nuxtjs/i18n provide?

Internationalisation is the work of supporting several languages, date formats and currencies. `@nuxtjs/i18n` is the official Nuxt module that adds locale routing, translation loading, language detection and SEO tags such as `hreflang`. It supports lazy-loaded locale files, which keeps the initial bundle small. Choose the URL strategy early, because changing it later breaks links.

## 39: What is a component library and how do you pick one?

A component library is a set of prebuilt, themeable UI components such as buttons, inputs and tables. Pick one based on Vue 3 and Nuxt support, accessibility, theming options, bundle impact, and whether it tree-shakes well. Check how it handles SSR and whether its components render on the server without browser-only APIs. Wrap it in your own components so that a future change of library touches one folder.

## 40: What is Vite and why does Nuxt use it?

Vite is a build tool that serves source files with native ES modules during development and bundles them with Rollup for production. Nuxt uses Vite as the default bundler for the client, which gives fast hot reload and good tree shaking. Nuxt also supports webpack, but Vite is the default for new projects.

## 41: What is a micro-frontend?

A micro-frontend is a way to split one web product into parts that separate teams build, deploy and run independently. Each part owns a route or a region of the page. The parts are composed at runtime or at build time. The benefit is team autonomy, and the cost is shared styling, routing and performance budgets that need explicit contracts.

## 42: What is a design system and how do tokens fit?

A design system is a shared set of components, patterns and rules for how the product looks and behaves. Design tokens are named values for colour, spacing, type and radius, stored once and consumed by components. Tokens let you change a theme or support dark mode in one place. Keep tokens in a package that both the component library and the apps depend on.

## 43: What is the difference between Nuxt modules and layers?

A module adds functionality to Nuxt through code that runs at build time, such as registering a component directory or adding a server route. A layer is a full project of files and config that another project extends. Use a module when you need to change how Nuxt builds the app, and a layer when you want to share pages, components and config between apps.

## 44: What is auto-import in Nuxt?

Nuxt auto-imports composables such as `ref`, `computed` and `useFetch`, plus components from `app/components/`, so you do not write import lines for them. It makes the code shorter, but it also hides dependencies. In large codebases, teams often keep auto-imports on and rely on lint rules and editor support to keep the dependency graph visible.

## 45: What is app.vue and why does it matter?

`app.vue` is the root component that Nuxt renders for every page. It holds the global layout shell, such as a `NuxtLayout` and a `NuxtPage`, and it is the place for global head tags and app-wide components. Because it wraps every route, changes to it affect the whole app, so keep it small and let layouts handle page-level chrome.

## 46: What is vue-tsc and why run it in CI?

`vue-tsc` is a TypeScript type checker for `.vue` files. The Vite build does not type check, so type errors in templates and component props can reach production. Running `vue-tsc --noEmit` in CI catches prop mismatches, wrong event payloads and broken template expressions. Nuxt projects usually run `nuxi typecheck` for the same purpose.

## 47: What is the difference between a Vue plugin and a composable?

A Vue plugin is installed once with `app.use()` and can add global properties, directives, components or provide values to the whole app. A composable is an ordinary function that you call where you need it and that holds its own state. Use a plugin for app-wide setup and a composable for reusable behaviour. Avoid building a plugin when a composable would do.

## 48: What is Vitest and what does Vue Test Utils add?

Vitest is a test runner that shares Vite's config and transforms, so Vue components test with the same pipeline as the app. Vue Test Utils mounts components, sets props, triggers events and queries rendered output. Together they cover unit and component tests. For Nuxt, `@nuxt/test-utils` adds helpers that run tests with the Nuxt environment loaded.

## 49: What is the components directory auto-registration in Nuxt?

Nuxt scans `app/components/` and registers each component under a name derived from its path. A file at `app/components/ui/Button.vue` becomes `<UiButton>`. This removes import boilerplate, and the naming follows folder structure. Keep the nesting shallow enough that names stay readable, and avoid two files that map to the same name.

## 50: What is a dynamic route in Nuxt and how do you read its params?

A dynamic route is a file whose name is in square brackets, such as `app/pages/products/[slug].vue`. Inside the page, `useRoute().params.slug` gives the value. Validate it before use, because the value is a string from the URL. Use `definePageMeta` with a `validate` function to reject bad values before the page renders.

# Moderate Questions (51-100)

## 51: How do you design a Pinia store boundary for a large app?

Draw the store boundary around a piece of client state that several components share and that has its own lifecycle, such as the cart drawer state or the current user preferences. Keep server data out of stores when a query library handles it. Name stores after the domain, avoid one global store, and have each store expose actions and getters only, not raw internal refs. Small, domain-named stores are easier to test and to split between teams.

## 52: How do you persist Pinia state across SSR and client without leaks?

Create the Pinia instance per request on the server, which Nuxt does by default, and let Nuxt serialise the state into the payload. On the client, hydrate the store from that payload so the first render matches the server. Persist to `localStorage` only in client code guarded by `import.meta.client`, and version the stored shape so old data can be discarded after a release.

## 53: When should server state live in TanStack Query instead of Pinia?

Use TanStack Query when the data comes from an API and needs caching, background refetching, deduplication, retries and invalidation. Pinia stores hold data that the client owns, so you would have to write all of those behaviours by hand if you used it for server data. A clean split is Query for server data and Pinia for UI state, such as a selected filter or an open panel.

## 54: How do you set up TanStack Query in Nuxt with SSR hydration?

Install `@tanstack/vue-query`, create a Nuxt plugin that makes a `QueryClient` for each request on the server, and use `dehydrate` and `hydrate` to pass the cache to the client. Prefetch in the server render with `prefetchQuery`, then call `useQuery` in components. Creating a new client per request avoids sharing one user's data with another.

```ts
// app/plugins/query.ts
import {
  QueryClient,
  VueQueryPlugin,
  hydrate,
  dehydrate,
} from "@tanstack/vue-query";

export default defineNuxtPlugin((nuxtApp) => {
  const queryClient = new QueryClient();
  nuxtApp.vueApp.use(VueQueryPlugin, { queryClient });
  if (import.meta.server) {
    nuxtApp.hooks.hook("app:rendered", () => {
      nuxtApp.payload.vueQueryState = dehydrate(queryClient);
    });
  }
  if (import.meta.client) {
    hydrate(queryClient, nuxtApp.payload.vueQueryState);
  }
});
```

Check the current `@tanstack/vue-query` docs for the exact hook names, because the Nuxt integration has changed across versions.

## 55: How do you prevent duplicate requests and stale data with useFetch keys?

Nuxt deduplicates requests that share a key, so give each request a stable, unique key that includes its parameters. A key such as `products-${category.value}` makes `useFetch` refetch when the category changes and reuse the cached value otherwise. Without a key, Nuxt derives one from the call site, which breaks when two calls in different components share the same code path with different arguments.

## 56: How do you pick a cache strategy with useFetch and getCachedData?

`getCachedData` lets you return a value from your own cache before a request runs. Nuxt passes it the key and the context, which tells you whether the call is an initial load, a refresh or a navigation. A common pattern is to return the cached value on client navigation and ignore it on a manual refresh. Keep the rule simple, because a wrong cache hit shows users stale data with no error.

## 57: How do you design route rules: prerender, swr, isr, ssr false?

`routeRules` in `nuxt.config.ts` sets the rendering and caching behaviour per path pattern. `prerender: true` builds the page at build time. `swr` serves a cached response and refreshes it in the background for a set time. `isr` caches pages on platforms that support it and regenerates them after a time window. `ssr: false` renders the page in the browser only. Write the rules from the most specific path to the most general, and review them as part of the architecture.

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  routeRules: {
    "/": { prerender: true },
    "/blog/**": { isr: 3600 },
    "/products/**": { swr: 300 },
    "/account/**": { ssr: false },
  },
});
```

## 58: What does ISR mean in Nuxt and which presets support it?

Incremental static regeneration serves a static page and regenerates it after a time window, so the page stays fast without a rebuild for every change. In Nuxt, the `isr` route rule maps to the platform's support for this behaviour. Support depends on the Nitro preset, and at the time of writing Vercel and Netlify have the strongest built-in support. Confirm the preset docs before you depend on it, because a preset without support can silently fall back to a different caching behaviour.

## 59: How do you build a hybrid app mixing static pages and dynamic pages?

Prerender the pages whose content changes rarely, such as the home page and the docs, and render the rest on demand with SSR. Set the rules per path in `routeRules`, and add a cache rule such as `swr` to the dynamic listing pages. The client then hydrates both kinds the same way. The main design task is to define which content can be stale and for how long, because that decides each rule.

## 60: How do you invalidate a cached page or API response?

Invalidate at the source of the change. For a cached Nitro function, call the cache helper's `removeItem` or a similar API with the cache key, and for a route rule, trigger a revalidation from your CMS webhook through a protected server route. On the client, `queryClient.invalidateQueries` clears query data for matching keys. Name the cache keys in one place so the code that writes the data and the code that invalidates it use the same key.

## 61: How do you structure Nitro server API routes with validation?

Put one resource per folder in `server/api/`, use the method suffix in file names such as `products.post.ts`, and validate input at the edge of the handler. A schema library such as Zod works well, with `readValidatedBody` for request bodies and `getValidatedQuery` for query strings. Keep business logic in `server/utils/` so the handler only parses input, calls a service and maps the result to a response.

## 62: How do you share types between the Nitro API and the client?

Put the request and response types in a shared folder, such as `shared/types/`, which Nuxt exposes to both the server and the app. Import the types into the handler and the composable that calls it. Nuxt's `$fetch` and `useFetch` can infer response types from the server route, so the client gets typed results without a separate client generator. Keep runtime schemas in the same shared folder so validation and types stay in sync.

## 63: How do you handle authentication with cookies in Nuxt?

Use an HTTP-only, `Secure`, `SameSite` session cookie set by a server route after login, and read it in server handlers and server middleware. The browser never sees the token, so scripts cannot read it. The `nuxt-auth-utils` module wraps this pattern with sealed sessions, and you can write the same thing by hand with the Nitro cookie helpers. Put the user object in a server-readable session rather than in the client state.

## 64: How do you protect routes with middleware and server checks?

Use route middleware to send anonymous users to login, which improves the user experience. Then enforce the same rule in every API route that returns protected data, because the client check can be bypassed. A simple pattern is a server utility like `requireUser(event)` that throws a 401 error. Treat the client guard as a UX layer and the server check as the security layer.

## 65: How do you handle sessions and refresh tokens in an SSR app?

Keep the refresh token in an HTTP-only cookie that only server routes read, and let a server route exchange it for an access token when needed. Do not store refresh tokens in `localStorage`, because any script on the page can read them. During SSR, read the cookie from the incoming request and forward it to the upstream API with the same user context. Add a short lock or queue in the refresh route, so parallel requests do not all refresh at once.

## 66: How do you design a shared Nuxt layer for multiple apps?

Build the layer around what every app needs: the design system wrapper, auth setup, i18n configuration, base layouts and a shared API client. Keep app-specific pages and branding out of it, and expose configuration through `runtimeConfig` or a layer-level config object. Test the layer with its own playground app, so changes are checked before the consuming apps pick them up.

## 67: How do you version and publish a layer?

Publish the layer as an npm package with semantic versioning, and have each app pin a version range in its `extends` entry. Breaking changes to component names, composable signatures or config keys need a major version and a migration note. Run each consuming app's build in CI against the new layer version before you merge, so a breaking change shows up as a failed build rather than a production bug.

## 68: How do you do i18n with locale routes and SEO?

Use `@nuxtjs/i18n` with a URL strategy such as `prefix_except_default`, so the default locale has clean URLs and others get a prefix. Let the module generate `hreflang` links and localised canonical URLs, and load translation files lazily per locale. Store translated slugs and route names in the content layer when the URL itself must be localised, and make sure every locale has the same set of pages before you publish.

## 69: How do you lazy load a heavy component without hurting SSR?

Use `defineAsyncComponent` for heavy components that are not needed for the first paint, such as a rich text editor or a chart. If the component must render on the server for SEO, keep it in the SSR render and split only its non-critical parts. For client-only widgets, wrap them in `<ClientOnly>` with a skeleton fallback, so the server output stays stable and the widget loads after hydration.

## 70: How do you handle the ClientOnly boundary and its trade-offs?

`<ClientOnly>` renders its slot only on the client, which avoids server and browser differences from browser-only APIs such as `window`. The trade-off is that the server sends a fallback, so the content is missing from the HTML and invisible to crawlers, and it pops in after hydration. Use it for true client-only widgets, and use `import.meta.client` checks in composables for small differences inside a component.

## 71: How do you avoid hydration mismatch from time, random IDs or locale?

Move values that differ between server and client into data fetched or computed in one place, and pass them through the payload. For IDs, use `useId()` from Vue 3.5 or a Nuxt helper that is stable across the server and client. For times, format on the server and send the string, or render the relative time after mount. Locale must match in the request and the client, so set it from the same source, such as the URL, on both sides.

## 72: How do you manage a form with validation in a large Vue app?

Use a form library that binds to schema validation, such as VeeValidate with Zod or a similar schema library, and define the schema once so the client and the server validate the same rules. Keep the form state in a composable scoped to the form, not in a global store. Show field errors from server validation in the same place as client errors, so the user sees one set of messages.

## 73: How do you design a data table component for large lists?

Separate the table's data model from its rendering. The table takes a column definition, a row source and paging or sorting state, and it emits events for changes. Pagination and sorting should happen on the server for large sets, and the table only renders what it receives. Use stable row keys, and keep cell renderers small so that a page change does not rerender every column.

## 74: How do you virtualize long lists in Vue?

Virtualization renders only the rows in the viewport and replaces the rest with spacing. Libraries such as `@tanstack/vue-virtual` handle the measurement and scroll math, and you pass the row count and a render function. Use it when the list has thousands of rows and the DOM cost is the bottleneck. For most product lists, server-side pagination with a page size of 20 to 50 is simpler and fast enough.

## 75: How do you optimise reactivity with shallowRef, markRaw and avoid deep reactive data?

Deep reactivity wraps every nested object in a proxy, which costs memory and time on large data sets. Use `shallowRef` for data that is replaced as a whole, such as an API response, so Vue tracks only the top-level value. Use `markRaw` for objects that must never be proxied, such as chart instances or class instances from a third-party library. Keep large read-only data out of reactive state altogether.

```ts
const rows = shallowRef<Row[]>([]);
const chart = markRaw(new Chart(canvas, config));
```

## 76: How do you use v-memo and v-once and when do they help?

`v-memo` skips re-rendering a subtree unless the listed values change, which helps in long lists where each row is expensive and only some rows change. `v-once` renders a subtree once and never updates it, which suits static content such as a long legal notice. Measure first with Vue DevTools, because both add complexity and can hide bugs if the memo dependency list is wrong.

## 77: How do you reduce bundle size in a Nuxt app?

Start by measuring with the bundle analyser for Vite, then remove large dependencies that are used for a small task, such as a full date library for one format. Lazy load heavy components and routes, import only the parts of a library you need, and keep server-only code out of the client graph. Check the output of each route, because one shared import pulled into a layout can grow every page.

## 78: How do you choose a deployment preset in Nitro?

Pick the preset that matches where the app runs: a Node server or container for long-running processes, a serverless target for scale-to-zero traffic, an edge target for low latency with runtime limits, or static output for a CDN. Consider cold starts, execution time limits, the availability of a cache and storage driver, and the features each platform supports, such as ISR. Set the preset in `nuxt.config.ts` or with the `NITRO_PRESET` environment variable.

## 79: How do you deploy Nuxt to a serverless platform and what breaks?

Serverless functions start cold, have time and memory limits, and do not keep in-memory state between requests. Any module-level cache, WebSocket connection or local file write will behave differently than on a server. Move caches to an external store, keep database connections pooled or per request, and check that heavy server work fits the function's time limit. Test the production preset in a staging environment before you rely on it.

## 80: How do you deploy a Nuxt app to a Node server with a cache layer?

Build with `nuxt build`, run the output with `node .output/server/index.mjs`, and put the process behind a reverse proxy that handles TLS and static assets. Add a shared cache such as Redis through a Nitro storage driver, so several instances see the same cached data. Set `NUXT_` environment variables at runtime, not at build time, so one build can run in many environments.

## 81: How do you use route-level caching with Nitro cached handlers?

Nitro provides `defineCachedEventHandler` and `defineCachedFunction` to cache a handler's response or a function's result for a set time, with a key that you control. Use them for public API responses that are expensive to compute, and set `varies` for headers or query values that change the response. Avoid caching responses that depend on the user session unless the key includes the user.

```ts
// server/api/catalog.get.ts
export default defineCachedEventHandler(async () => fetchCatalog(), {
  maxAge: 60,
  swr: true,
  name: "catalog",
});
```

## 82: How do you handle environment variables across build and runtime?

Put values that change per environment in `runtimeConfig` and set them through `NUXT_` prefixed environment variables at runtime. Values that are truly fixed at build time, such as a feature flag baked into the bundle, can be set in `nuxt.config.ts`. Document which variables are public and which are private, and validate them at startup so a missing value fails fast rather than during the first request.

## 83: How do you set up error handling and a global error page?

Create `app/error.vue` for render and navigation errors and show a friendly message with a retry action where it makes sense. On the server, throw `createError` with a status code for expected failures, and log unexpected ones. Keep error messages free of internal details, since the page is public. Add an error boundary component around risky widgets, so one failing panel does not take the whole page down.

## 84: How do you add telemetry and error tracking?

Add an error tracking SDK as a Nuxt plugin on the client and a Nitro plugin on the server, and hook into `vue:error` and `app:error` to forward unhandled errors. Tag each event with the route, the release version and the request ID, so a bug can be traced back to the deploy and request. Sample traces and session replays to control cost, and scrub personal data before sending.

## 85: How do you test composables in isolation?

Call the composable from a small test function or wrap it in a test component, then assert on the returned refs and functions. Mock the fetch or service it depends on, so the test does not hit the network. Keep composables free of DOM access where possible, so they run in a plain Node test environment and stay fast. Test the state transitions, such as loading, success and error, rather than the internal implementation.

## 86: How do you test a Nuxt page with Nuxt test utils?

Use `@nuxt/test-utils` with Vitest, and set `environment: 'nuxt'` in the Vitest config so the test runs with the Nuxt context loaded. Use `mountSuspended` to mount a page or component that uses `useFetch` or other Nuxt composables. Mock server calls with `mockNuxtImport` or a mocked API route, and assert on the rendered text and the emitted events.

## 87: How do you test Pinia stores?

Create a fresh Pinia instance in each test with `setActivePinia(createPinia())`, then call the store's actions and check its state and getters. Keep stores free of component dependencies, so you can test them without mounting anything. Stub external services at the module boundary. Run the store tests in CI on every change, because stores are the usual place where shared state bugs hide.

## 88: How do you mock server responses in tests with MSW?

Mock Service Worker intercepts requests at the network level, so the same mock handlers work for browser tests, component tests and Node tests. Define handlers for each API route with realistic payloads and error cases, and reset them between tests. Use the same contract types as the server, so a changed response breaks the mock's type check rather than passing silently.

## 89: How do you write end-to-end tests with Playwright for a Nuxt app?

Run the production build with `nuxt preview` or the Node preset in CI, then point Playwright at that URL. Test the critical journeys, such as login, checkout and search, and wait for network idle or specific elements rather than fixed timeouts. Use a seeded test database or fixtures, so each run starts from known data. Keep the suite small and focused on flows that would lose money or users if broken.

## 90: How do you structure a monorepo with multiple Nuxt apps?

Use a workspace manager such as pnpm or npm workspaces. Put shared code in packages, such as a design system, a layer, a type package and an API client, and put each app in its own folder that depends on those packages. Build and test only the packages affected by a change, using a task runner such as Turborepo or Nx. Keep one lint and TypeScript config that the apps extend.

## 91: How do you add a design system component library to Nuxt?

Create a layer or a plugin that registers the library's components and styles once, and wrap the most used components in your own names so the apps depend on your API, not the library's. Import the CSS once in the layer, and set the theme tokens in one file. Check that every component you use renders on the server without browser-only APIs, because a failure there shows up as a hydration error.

## 92: How do you handle theming and dark mode with SSR?

Read the user's theme choice from a cookie on the server, and set the matching class on the `html` element in the first render. Without that, the page flashes the wrong theme before a client script runs. Use CSS variables from design tokens, so the switch changes one set of values. Store the preference in a cookie rather than `localStorage`, because the server can read a cookie.

## 93: How do you handle accessibility in a component library?

Build keyboard support, focus management, ARIA roles and labels into each component, not into each page. Test components with automated checks such as axe in unit tests, and check focus order and screen reader output for complex widgets such as menus and dialogs. Document the accessibility contract of each component, such as which props are required for a label, so consuming teams do not break it.

## 94: How do you manage feature flags in a Nuxt app?

Fetch flags on the server with the user context and pass them to the client through the payload or a cookie, so the first render uses the same flags as the server. Use a small composable like `useFlag('new-checkout')` that reads from that state. Keep flags short-lived, and remove the code path once a flag is fully rolled out, so the codebase does not accumulate dead branches.

## 95: How do you implement optimistic updates with TanStack Query?

In a mutation's `onMutate`, cancel in-flight queries for the key, save the previous data, and write the expected new data into the cache. In `onError`, restore the saved data, and in `onSettled`, invalidate the query so the cache matches the server. This makes the UI feel instant. Use it for actions that usually succeed, such as toggling a favourite, and avoid it for payments or other actions where a false success is harmful.

## 96: How do you handle pagination and infinite scroll with server state?

Model the list as a query with a page or cursor parameter. For infinite scroll, use `useInfiniteQuery` with a `getNextPageParam` function that reads the cursor from the last page. Cursor pagination is more stable than offset pagination when items are added while the user scrolls. Keep the page size fixed on the server and limit the number of pages kept in memory for very long lists.

## 97: How do you handle file uploads in a Nuxt app?

Upload large files directly to object storage with a short-lived signed URL, so the file does not pass through the Nuxt server. The server route issues the signed URL after checking the user's permission and the file's size and type. Show upload progress on the client and confirm the upload with a second request that stores the metadata. Scan uploads for malware if users can share them.

## 98: How do you use WebSockets or server-sent events with Nuxt server routes?

Server-sent events work over a normal HTTP response and suit one-way updates such as a dashboard feed. Nitro supports WebSocket handlers through its experimental websocket option, and the adapter must support them. Serverless and edge targets often do not keep long connections, so use a managed realtime service there. Keep the client reconnect logic in a composable with backoff.

## 99: How do you pick between Vuex and Pinia during a migration?

For a new project, use Pinia. For an existing Vuex app, migrate store by store and keep Vuex running alongside Pinia until the last module moves. Start with the stores that have the fewest dependencies, add tests before each move, and remove the Vuex dependency only when no module imports it. Avoid a big-bang rewrite, because a half-finished state layer is harder to debug than either library alone.

## 100: How do you debug a slow Nuxt page in production?

Start with the server timing: check the time to first byte, the time each data call takes, and whether a cache hit or miss is involved. Use Server-Timing headers or Nitro logs to see which call is slow, and check for request waterfalls where one call waits for another. On the client, check the Core Web Vitals and the size of the payload, since a large payload slows hydration. Fix the slowest step first, and measure again to confirm the change.

# Advanced Questions (101-150)

## 101: How does the Vue reactivity system track dependencies internally?

When an effect runs, Vue records each reactive property it reads and links that property to the running effect. Writing to the property marks the linked effects as dirty and queues them for a rerun. Vue 3.5 reworked this into a version-based system that avoids redundant reruns and keeps the cost of a read low, even in large dependency graphs. Knowing this helps when you reason about why an effect reran, or why it did not.

## 102: How does the Vue compiler split static and dynamic parts of a template?

The compiler marks static subtrees, hoists them out of the render function so they are created once, and generates patch flags for dynamic bindings. During an update, Vue skips any subtree with no dynamic content and only patches the bindings that the flags say can change. This is why a large template with mostly static markup updates cheaply. Writing templates with clear, separate dynamic bindings helps the compiler do this well.

## 103: What is Vapor mode and what problem does it solve?

Vapor mode is an alternative rendering backend in Vue that compiles templates to direct DOM operations and skips the virtual DOM diff for components that opt in. It reduces memory use and the work done per update, which helps very large trees and low-powered devices. As of the Vue 3.6 release candidates, it is opt-in per component through a `vapor` attribute on `<script setup>`, and it coexists with virtual DOM components. Check the current Vue release notes before you plan production use, because the stable release status changes.

## 104: What trade-offs does Vapor mode bring for a large app?

The gain is lower runtime overhead for components that do heavy DOM updates, but you get a mixed rendering model during migration, where some components use the virtual DOM and some do not. Libraries that depend on render functions or internal VNode APIs may need updates, and the debugging story is different. A sound plan is to measure a hot component first, opt in one leaf component at a time, and keep the default path for the rest.

## 105: How does the Vue scheduler batch updates and why does it matter?

Vue queues component updates and flushes them in one pass, so multiple state changes in the same tick cause one render, not many. The `nextTick` function waits for that flush. This matters for design because code that reads the DOM right after a state change must wait for `nextTick`, and code that changes state in a loop should batch the writes. It also explains why `watch` callbacks with the default `flush: 'pre'` run before the DOM update.

## 106: How does Nuxt's payload work and how does it reduce hydration cost?

During SSR, Nuxt collects the data fetched by `useFetch`, `useAsyncData` and `useState` into a payload, and it embeds that payload in the HTML. On the client, hydration reads the payload instead of calling the APIs again, so the first render does not wait for the network. The cost is a larger HTML document, so keep the payload small by fetching only the fields a page uses and by moving large data to lazy requests.

## 107: What are Nuxt islands and when do they help?

Nuxt islands render a server-only component as static HTML and send only the HTML for it, with no component JavaScript on the client. The `<NuxtIsland>` component and `.server.vue` components are the entry points. They help with heavy, mostly static sections such as a blog sidebar or product spec tables, where interactivity is not needed. Islands add a request per island, so group related server content into one island to avoid a fan-out of requests.

## 108: How does Nuxt decide what to prerender at build time?

Nuxt crawls the links from the entry pages and renders each reachable route when prerendering is enabled, and it also renders any route with `prerender: true` in `routeRules`. Dynamic routes need an explicit list of paths, or a crawl that finds links to them. If a route is missed by the crawl and not listed, it falls back to the runtime behaviour. Generate the path list from the CMS or the database during build, and fail the build when the list is empty.

## 109: How do you handle streaming SSR and where can it fail?

Streaming SSR sends the HTML in chunks as each part resolves, so the shell reaches the browser early. Suspense boundaries and async components decide where the chunks split. It can fail when a stream error occurs after the headers are sent, because the status code can no longer change, so the page may show a broken state. Put error boundaries around the slow parts, and keep the critical data fetch before the first chunk.

## 110: How do you handle a slow upstream API during SSR without blocking the page?

Set a timeout on the server-side fetch and return a fallback when it expires, so the page renders without the slow block. Use `lazy` fetches or `useFetch` with `server: false` for parts that the user does not need for the first paint. Cache the last good response so the fallback can show recent data. Track the timeout rate, because a silent fallback can hide an outage.

## 111: How do you design a cache key strategy across user-specific and public content?

Split responses into public and personalised parts. Public responses use keys based only on the path and the query parameters, and they can sit at a shared CDN. Personalised responses either skip the shared cache or include the user or tenant ID in the key, and they use a private cache-control header. Review every cache key for missing dimensions, such as locale, currency or role, because a missing one serves one user's content to another.

## 112: What are the security risks of SSR state leaking between requests?

A module-level variable on the server is shared by every request in that process, so a value set for one user can be read in another request. This happens with a plain `ref` at module scope, a singleton store, or a cached client that holds a user token. Use `useState`, per-request Pinia instances and per-request clients, and never store user data in a module variable. Test it by loading two users in parallel and checking that neither sees the other's data.

## 113: How do you guard against XSS in Vue templates and v-html?

Vue escapes text interpolation by default, which covers most cases. The risk is `v-html`, which inserts raw HTML, so only use it with content that has been sanitised by a library such as DOMPurify on the server or client. Also validate URLs in `href` and `src` bindings, since `javascript:` URLs bypass escaping. Add a Content Security Policy that blocks inline scripts as a second line of defence.

## 114: How do you protect Nitro routes against CSRF and abuse?

Cookie-based sessions need CSRF protection for state-changing requests. Use `SameSite=Lax` or `Strict` cookies, check the `Origin` header on unsafe methods, or use a double-submit token. Add rate limiting on login, signup and expensive endpoints, and validate every input with a schema. Log failed authentication attempts so you can spot credential stuffing early.

## 115: How would you design a content site with Nuxt Content and static generation?

Store content as Markdown or structured files in the repo or a headless CMS, and let Nuxt Content query it at build time. Prerender the pages with `prerender: true`, and generate the sitemap and feeds during build. For a site that updates often, rebuild on a CMS webhook through the deploy platform's API, and use ISR or SWR for the few pages that change between builds. The key trade-off is build time against freshness, so keep the build incremental where the platform allows it.

## 116: How would you design a real-time dashboard in Nuxt?

Load the initial state through `useFetch` on the server, so the first render has data, and then open a realtime channel for updates. Use SSE or WebSockets from a Nitro route, or a managed realtime service for scale, and merge each update into a `shallowRef` or a query cache. Throttle the UI updates to a fixed rate, so a burst of events does not rerender every chart at once. Handle disconnects with backoff, and show the data age so users know when the view is stale.

## 117: How would you design an e-commerce product catalog in Nuxt?

Prerender category and product pages for SEO and speed, and use `swr` or ISR for prices and stock, which change more often. Serve the catalog through a Nitro route that reads from a search index or a cache, and keep the inventory check at the cart or checkout step, since cached stock is only an estimate. Use a locale and currency strategy in the URL, and emit structured data for search engines. Monitor the cache hit rate and the staleness of price data.

## 118: How would you keep a checkout flow reliable in Vue and Nuxt?

Treat checkout as a server-owned process: the client sends intent, and the server creates the order and the payment session with an idempotency key. Use a mutation with clear pending, success and failure states, and never mark an order as paid from the client alone. Recover after a refresh by reading the order state from the server. Run the payment callback through a verified webhook, so the result is correct even if the browser closes.

## 119: How do you design micro-frontends with Vue and Nuxt and what are the trade-offs?

Split the product by business domain, and give each domain its own Nuxt app or remote module, served under one domain through a router or edge proxy. Share the design system and auth session through a common package and cookies. The benefit is team autonomy and independent deploys, and the cost is duplicated bundles, harder cross-app navigation, and the need for a contract for shared events and styles. Start with fewer, larger slices, since too many small ones multiply the operational work.

## 120: How do you split a Nuxt monolith into multiple apps behind one domain?

Route traffic at the edge by path prefix, such as `/shop` to one app and `/account` to another. Keep the session cookie on the parent domain so users stay signed in across apps, and move shared code into layers or packages. Migrate one section at a time, with a clear owner per path, and keep the link structure stable so search rankings are not lost. Test the navigation between apps, since a client-side link that crosses an app boundary needs a full page load.

## 121: How do you handle runtime composition or module federation with Vue?

Module federation loads a remote Vue component bundle at runtime, which allows independent deploys without rebuilding the host. Use a federation plugin for Vite and agree on the versions of Vue and shared libraries, because two copies of Vue in one page break reactivity. Load remotes lazily and provide a fallback for a failed remote, so one broken module does not block the page. Federation is harder to make work with SSR, so check the support before choosing it.

## 122: What breaks when you run Nuxt on edge runtimes?

Edge runtimes limit the Node APIs available, so packages that use the file system, native modules or certain crypto functions fail. Execution time and memory are tight, and in-memory caches do not persist between requests. Database drivers must support HTTP or a serverless protocol. Test the edge build against the real runtime, and check each dependency for edge compatibility before you commit to the target.

## 123: How do you scale a Nuxt SSR server horizontally?

Run several stateless instances behind a load balancer, and keep sessions in cookies or a shared store rather than in process memory. Cache rendered output and API responses in a shared cache, so instances do not repeat the same work. Set limits for concurrent renders and timeouts for upstream calls, so a slow dependency does not fill the event loop. Scale on CPU and response time, and watch the memory growth of each instance.

## 124: How do you measure and budget Core Web Vitals for a Nuxt app?

Collect field data from real users with the web-vitals library or an analytics tool, and track Largest Contentful Paint, Interaction to Next Paint and Cumulative Layout Shift per route. Set a budget for each route, such as a maximum payload size and a target LCP, and fail the build or raise an alert when a change breaks it. Lab tests in CI help catch regressions, but the real user data shows what the design costs in practice.

## 125: How do you handle a failed chunk load after a deploy?

After a deploy, a user with an old page open may request a chunk file that no longer exists, and the import fails. Catch the failed dynamic import, and reload the page once or show a prompt to refresh. Keep old build assets available for a short period after deploy, and use content hashes in the file names, so cached assets never clash with new ones.

## 126: How do you run zero-downtime deploys of a Nuxt app with changing asset hashes?

Run the new version alongside the old one and switch traffic only when health checks pass, using a rolling or blue-green deploy. Keep the previous build available so in-flight users can still load their assets. Make API changes backwards compatible for one release, so old clients keep working during the switch. Track the rollout with the release version tag so you can roll back quickly.

## 127: How do you debug memory leaks in a long-running SSR server?

Look for growth in heap size over time under steady load, then take heap snapshots and compare them. Common causes are module-level caches with no size limit, event listeners added per request and never removed, and per-request objects kept in a global array. Add a bounded LRU cache for memoised values, and clean up timers and subscriptions in request scope. Run a load test in staging before you ship the fix.

## 128: How do you handle a hydration mismatch that only appears in production?

Production differs from development in minification, caching, the order of data loading and the timezone or locale of the server. Reproduce it by running the production build locally with the same environment, then compare the server HTML with the first client render. Look for values that depend on the time, the locale, a cookie that the server did not see, or data that changed between the server and client fetch. Fix the source of the difference rather than suppressing the warning.

## 129: How do you design error recovery for API failures in a dashboard?

Give each widget its own loading, empty and error state, so one failed call does not blank the page. Retry transient failures with exponential backoff, and show the last good data with a stale marker when a refresh fails. Log the error with the request ID, and offer a manual refresh action. Avoid retry loops on permission errors, because a 403 will not succeed on retry.

## 130: How do you prevent request waterfalls in nested components and pages?

A waterfall happens when a child component starts its request only after the parent renders. Lift the data calls to the page or a route-level composable, and start them in parallel with `Promise.all` on the server. Use the same key across components instead of fetching the same resource twice. Prefetch the next route's data on hover or on route middleware when the target is predictable.

```ts
// app/pages/products/[slug].vue
const [product, reviews] = await Promise.all([
  useFetch(`/api/products/${slug}`),
  useFetch(`/api/products/${slug}/reviews`),
]);
```

## 131: How do you design a reactive store that scales to thousands of entities?

Store entities in a normalised map keyed by ID, and keep lists as arrays of IDs. This makes updates a single lookup and avoids copying large arrays on each change. Use `computed` for filtered views, and keep the entity objects `shallowRef` or plain objects if you never mutate fields directly. For server data, prefer a query cache with normalised keys, so the same entity is updated in one place.

## 132: How do you isolate SSR request state in Pinia and composables?

Nuxt creates a new Pinia instance for each request on the server, so stores are isolated as long as you do not create a store outside the setup function. Composables must not keep state at module scope, because that state persists between requests. Put shared state behind `useState` or inside the per-request app context. Write a test that renders two requests with different users and checks that neither sees the other's values.

## 133: How do you use Nuxt layers across a multi-tenant product?

Build a base layer with the shared behaviour and a tenant layer per customer that adds branding, feature flags and content. Pick the tenant at request time from the host name or path, and load the matching config through `runtimeConfig` or a server-side lookup. Avoid building one Nuxt build per tenant unless isolation is required, because build count grows with tenant count. Test that tenant data never crosses over in cache keys or payloads.

## 134: How do you design RBAC authorization across client and server?

Define roles and permissions in one shared module, and map each protected route and API action to a permission. The client uses those permissions to show or hide UI, and the server checks them again for every request. Store the role claims in the server session, not in the client state, so the UI cannot be tricked into showing privileged actions. Log denied attempts for audit.

## 135: How do you handle CSP headers with inline scripts in Nuxt?

Nuxt injects inline scripts for the payload and hydration, so a strict CSP needs nonces or hashes. Enable Nuxt's nonce support or use a module that adds a nonce to each response, and set the `script-src` directive to allow only that nonce. Avoid inline event handlers in your own templates. Test the policy in report-only mode first, because a too-strict policy breaks hydration silently for some users.

## 136: How do you keep secrets out of the client bundle?

Put secrets in private `runtimeConfig` keys or environment variables that only server code reads, and never reference them in `.vue` files or composables that run on the client. Check the built client output for the secret's value as part of CI. Import server-only helpers through the `server/` folder so the bundler does not include them in the client graph. Rotate any secret that has ever appeared in a bundle.

## 137: How do you implement rate limiting in Nitro routes?

Keep a counter per client key, such as the IP address for public routes or the user ID for authenticated routes, and reject requests above the limit with a 429 status. Store the counters in a shared store such as Redis, because an in-memory counter resets on each instance and does not work across a scaled deployment. Use a sliding window or token bucket, and apply stricter limits to login and password reset than to read endpoints.

## 138: How do you run background jobs with a Nuxt app?

Nuxt handles requests, not long-running work, so move jobs such as email sending, report generation and image processing to a queue or a separate worker. The Nitro server enqueues the job and returns quickly with a job ID, and the client polls or listens for the result. Scheduled tasks can run through the platform's cron service that calls a protected route, or through a dedicated worker process. Make every job idempotent, since retries will happen.

## 139: How do you handle localised content and fallbacks at scale?

Store each translatable field per locale, and define a fallback chain such as `fr-CA` to `fr` to `en`. Resolve the chain on the server, so the client receives the final value and not a list of candidates. Track which keys are missing in each locale and show the fallback language on the page, so users know the content is not translated. Load only the locale bundles that a page needs.

## 140: How do you design an offline-tolerant client with a service worker in Nuxt?

Use a service worker through a module such as `@vite-pwa/nuxt` to cache the app shell and static assets, so the app opens without a network. Cache API responses with a stale-while-revalidate strategy for read data, and queue writes in IndexedDB to replay when the connection returns. Be careful with cached HTML, because a stale shell can run old code against a new API. Version the cache and clear old versions on activation.

## 141: How do you plan a rewrite of a legacy Options API app to Composition API?

Migrate by feature, not by file, and start with the screens that change most often. Extract shared logic into composables as you touch each feature, and keep the public component APIs the same during the migration so the other features keep working. Add tests for the current behaviour first, then refactor. Measure the bundle size and the defect rate before and after, to confirm the rewrite is paying off.

## 142: How do you plan a migration from Nuxt 3 to Nuxt 4?

Read the Nuxt 4 upgrade guide, then run the compatibility checks and fix the breaking changes in a branch. The main changes are the `app/` source directory, the shared data behaviour of `useAsyncData` and `useFetch`, and some changed defaults for the router and data keys. Upgrade the modules first, then the framework, and run the full test suite and a staging deploy before you release. Nuxt 3 is end-of-life, so plan the move in the current release cycle.

## 143: How do you choose between Nuxt and a pure SPA for an internal admin tool?

For an internal tool behind a login, a pure SPA with `ssr: false` in Nuxt, or a plain Vite build, is usually enough, because SEO and first paint on the public web do not matter. Nuxt still helps with the file routing, the server routes for a backend-for-frontend, and the shared conventions across the team. Choose a pure client build when no server layer is needed, and keep the decision under review as the tool grows.

## 144: How do you design a backend-for-frontend with Nitro?

A backend-for-frontend is a server layer owned by the UI team that aggregates several backend services into the shapes the screens need. Nitro routes call the services in parallel, combine the results, and return one response per screen. This keeps the client simple, hides service details, and centralises auth and caching. Watch for it becoming a second monolith, and keep business rules in the domain services.

## 145: How do you monitor cache hit ratio and render time for an SSR app?

Emit a metric on every cache lookup with a hit or miss label, and a timing metric for each render and each upstream call. Send them to your metrics system and set alerts for a drop in hit ratio or a rise in p95 render time. Add the route name and the cache layer as labels so you can see which pages are costly. Review the numbers after each release, since a change in a key or header can drop the hit ratio silently.

## 146: How do you handle a stale ISR page after a CMS update?

Set up a webhook from the CMS that calls a protected server route, and have that route invalidate the affected paths or tags. Revalidate the page by path on the platform's API, rather than waiting for the time window to expire. Keep a short maximum age for pages where stale content has a real cost, such as prices. Test the webhook path in staging, because a broken webhook leaves pages stale without any visible error.

## 147: How do you reason about the cost of SSR versus static at scale?

Static pages cost storage and CDN bandwidth, and they are cheap to serve at any traffic level. SSR costs compute for each cache miss, so its cost depends on the hit ratio and the render time. For a page with a high read rate and rare changes, static or cached output wins. For personalised pages with low traffic, SSR is cheaper than building and storing a variant for each user. Model both with real traffic numbers before you choose.

## 148: How do you run A/B tests in a Nuxt app without flicker?

Assign the variant on the server, based on a cookie or a user ID, and render the chosen variant in the first response. Client-side assignment causes a flash because the page first shows the control and then swaps. Store the assignment in a cookie so it stays stable across visits, and record the exposure event when the variant renders. Clean up the losing variant after the test, so the codebase does not keep dead branches.

## 149: How do you design a permission-aware dashboard that caches per role?

Cache by role and tenant rather than by user where the data is the same for everyone with that role, and include both in the cache key. Filter the data on the server with the user's permissions before caching, so a cached entry never contains data the role cannot see. Keep per-user fields such as a name or saved filters out of the shared cache and fetch them separately. Test the cache by checking that a viewer role never gets an admin-only field.

## 150: How would you structure a large Vue and Nuxt codebase with clear team ownership?

Split the codebase into layers and features with explicit owners, and enforce the rules with lint and build checks. The design system and shared layers are owned by a platform team, feature folders by product teams, and the server routes by the team that owns the data behind them. Define the public API of each package, review changes to shared code with the platform team, and publish changelogs. Measure the bundle size, build time and error rate per team, so ownership decisions are backed by data.
