# System Design with Angular Interview Questions and Answers

_Last updated: December 13, 2026_

This file has 150 system design questions about Angular: 50 easy, 50 moderate and 50 advanced. The easy questions cover core architecture ideas, the moderate ones cover practical patterns and trade-offs, and the advanced ones cover scale, failure modes, security and scenario-based design. The answers target Angular 22, the current major release (22.x), and call out where an API is newer or still being settled.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What does system design mean for an Angular front end?](#1-what-does-system-design-mean-for-an-angular-front-end)
- [2: What are standalone components and why are they the default unit of architecture?](#2-what-are-standalone-components-and-why-are-they-the-default-unit-of-architecture)
- [3: How do you organize an Angular app by feature or domain instead of by type?](#3-how-do-you-organize-an-angular-app-by-feature-or-domain-instead-of-by-type)
- [4: What is the difference between smart and presentational components?](#4-what-is-the-difference-between-smart-and-presentational-components)
- [5: How do signal inputs and outputs define a component contract?](#5-how-do-signal-inputs-and-outputs-define-a-component-contract)
- [6: What is dependency injection and why does Angular architecture rely on it?](#6-what-is-dependency-injection-and-why-does-angular-architecture-rely-on-it)
- [7: What is the difference between root-level and route-level providers?](#7-what-is-the-difference-between-root-level-and-route-level-providers)
- [8: What is an HTTP interceptor and what do teams use it for?](#8-what-is-an-http-interceptor-and-what-do-teams-use-it-for)
- [9: What is a signal, and how is a computed signal different?](#9-what-is-a-signal-and-how-is-a-computed-signal-different)
- [10: What is an effect, and when should you avoid it?](#10-what-is-an-effect-and-when-should-you-avoid-it)
- [11: What is lazy loading in the router, and why does it matter?](#11-what-is-lazy-loading-in-the-router-and-why-does-it-matter)
- [12: What is @defer, and what triggers does it support?](#12-what-is-defer-and-what-triggers-does-it-support)
- [13: What is the default change detection strategy, and how does OnPush differ?](#13-what-is-the-default-change-detection-strategy-and-how-does-onpush-differ)
- [14: What is zoneless change detection?](#14-what-is-zoneless-change-detection)
- [15: What is server-side rendering, and why do teams adopt it?](#15-what-is-server-side-rendering-and-why-do-teams-adopt-it)
- [16: What is hydration?](#16-what-is-hydration)
- [17: What is Nx, and why do enterprise teams use it?](#17-what-is-nx-and-why-do-enterprise-teams-use-it)
- [18: What is the difference between a buildable and a publishable library in Nx?](#18-what-is-the-difference-between-a-buildable-and-a-publishable-library-in-nx)
- [19: How are module boundaries enforced in Nx?](#19-how-are-module-boundaries-enforced-in-nx)
- [20: What are functional route guards?](#20-what-are-functional-route-guards)
- [21: What is a resolver, and when should you use one?](#21-what-is-a-resolver-and-when-should-you-use-one)
- [22: What is a route-level feature boundary?](#22-what-is-a-route-level-feature-boundary)
- [23: What are the control flow blocks (@if, @for, @switch) and why do they matter?](#23-what-are-the-control-flow-blocks-if-for-switch-and-why-do-they-matter)
- [24: What does track do in @for, and why does it matter?](#24-what-does-track-do-in-for-and-why-does-it-matter)
- [25: What is Content Security Policy, and how does it relate to Angular?](#25-what-is-content-security-policy-and-how-does-it-relate-to-angular)
- [26: How does Angular protect against XSS in templates?](#26-how-does-angular-protect-against-xss-in-templates)
- [27: Where should authentication checks and authorization checks live?](#27-where-should-authentication-checks-and-authorization-checks-live)
- [28: How do you store and refresh tokens in an Angular app, and what are the trade-offs?](#28-how-do-you-store-and-refresh-tokens-in-an-angular-app-and-what-are-the-trade-offs)
- [29: What is i18n in Angular, and what are the main approaches?](#29-what-is-i18n-in-angular-and-what-are-the-main-approaches)
- [30: What does strictTemplates do, and why enable it?](#30-what-does-stricttemplates-do-and-why-enable-it)
- [31: What is the difference between reactive forms and template-driven forms?](#31-what-is-the-difference-between-reactive-forms-and-template-driven-forms)
- [32: What are Signal Forms?](#32-what-are-signal-forms)
- [33: What is a micro-frontend, and why would a company split its Angular app this way?](#33-what-is-a-micro-frontend-and-why-would-a-company-split-its-angular-app-this-way)
- [34: What is Native Federation?](#34-what-is-native-federation)
- [35: What is the difference between a shell app and a remote in a federated setup?](#35-what-is-the-difference-between-a-shell-app-and-a-remote-in-a-federated-setup)
- [36: What is a design system, and how does it fit into an Angular workspace?](#36-what-is-a-design-system-and-how-does-it-fit-into-an-angular-workspace)
- [37: What is a barrel file (index.ts), and what does it cost?](#37-what-is-a-barrel-file-indexts-and-what-does-it-cost)
- [38: How do you test a presentational component differently from a smart component?](#38-how-do-you-test-a-presentational-component-differently-from-a-smart-component)
- [39: What is the test pyramid for an Angular app, and where do end-to-end tests fit?](#39-what-is-the-test-pyramid-for-an-angular-app-and-where-do-end-to-end-tests-fit)
- [40: What is a Web Worker used for in an Angular app?](#40-what-is-a-web-worker-used-for-in-an-angular-app)
- [41: What are feature flags, and where do they belong in an Angular app?](#41-what-are-feature-flags-and-where-do-they-belong-in-an-angular-app)
- [42: What is an API layer or service facade, and why put one between components and HTTP?](#42-what-is-an-api-layer-or-service-facade-and-why-put-one-between-components-and-http)
- [43: How do you decide between global state and local component state?](#43-how-do-you-decide-between-global-state-and-local-component-state)
- [44: What is a signal store, and what problem does it solve?](#44-what-is-a-signal-store-and-what-problem-does-it-solve)
- [45: What is NgRx, and when do you use it instead of a signal-based service?](#45-what-is-ngrx-and-when-do-you-use-it-instead-of-a-signal-based-service)
- [46: What is the DI hierarchy in an Angular app?](#46-what-is-the-di-hierarchy-in-an-angular-app)
- [47: What is the Resource API (resource and httpResource)?](#47-what-is-the-resource-api-resource-and-httpresource)
- [48: What is a performance budget, and how do you set one in Angular?](#48-what-is-a-performance-budget-and-how-do-you-set-one-in-angular)
- [49: What is the difference between prerendering and server-side rendering at request time?](#49-what-is-the-difference-between-prerendering-and-server-side-rendering-at-request-time)
- [50: What is a client-only route, and when do you choose it?](#50-what-is-a-client-only-route-and-when-do-you-choose-it)

### Moderate Questions (51-100)

- [51: How do you design a signal store for a feature?](#51-how-do-you-design-a-signal-store-for-a-feature)
- [52: How do you choose between a signal store and NgRx for a feature?](#52-how-do-you-choose-between-a-signal-store-and-ngrx-for-a-feature)
- [53: How do you handle side effects in a signal store?](#53-how-do-you-handle-side-effects-in-a-signal-store)
- [54: How do you implement optimistic updates?](#54-how-do-you-implement-optimistic-updates)
- [55: How do you cancel stale HTTP requests when a user changes a filter?](#55-how-do-you-cancel-stale-http-requests-when-a-user-changes-a-filter)
- [56: How do you design an HTTP API layer with typed clients and error normalization?](#56-how-do-you-design-an-http-api-layer-with-typed-clients-and-error-normalization)
- [57: How do you implement retry with backoff, and where should it stop?](#57-how-do-you-implement-retry-with-backoff-and-where-should-it-stop)
- [58: How do you refresh a token in an interceptor without a request storm?](#58-how-do-you-refresh-a-token-in-an-interceptor-without-a-request-storm)
- [59: How do you cache HTTP responses on the client?](#59-how-do-you-cache-http-responses-on-the-client)
- [60: How do you use @defer for a heavy chart on a dashboard?](#60-how-do-you-use-defer-for-a-heavy-chart-on-a-dashboard)
- [61: How do you preload lazy routes without slowing startup?](#61-how-do-you-preload-lazy-routes-without-slowing-startup)
- [62: How do you debug a slow initial load in an Angular app?](#62-how-do-you-debug-a-slow-initial-load-in-an-angular-app)
- [63: How do you migrate an app from Zone.js to zoneless change detection?](#63-how-do-you-migrate-an-app-from-zonejs-to-zoneless-change-detection)
- [64: How do you find and avoid ExpressionChangedAfterItHasBeenCheckedError?](#64-how-do-you-find-and-avoid-expressionchangedafterithasbeencheckederror)
- [65: How do you avoid unnecessary change detection in a large list?](#65-how-do-you-avoid-unnecessary-change-detection-in-a-large-list)
- [66: How do you structure route providers for a feature with its own services?](#66-how-do-you-structure-route-providers-for-a-feature-with-its-own-services)
- [67: How do you use injection tokens for configuration across libraries?](#67-how-do-you-use-injection-tokens-for-configuration-across-libraries)
- [68: How do you share a library in an Nx monorepo without circular imports?](#68-how-do-you-share-a-library-in-an-nx-monorepo-without-circular-imports)
- [69: How do you enforce a rule that feature libraries cannot import each other?](#69-how-do-you-enforce-a-rule-that-feature-libraries-cannot-import-each-other)
- [70: How do you version and publish a shared library in a monorepo?](#70-how-do-you-version-and-publish-a-shared-library-in-a-monorepo)
- [71: How do you migrate a monolith to micro-frontends in steps?](#71-how-do-you-migrate-a-monolith-to-micro-frontends-in-steps)
- [72: How do you share state between two micro-frontends?](#72-how-do-you-share-state-between-two-micro-frontends)
- [73: How do you handle a remote micro-frontend that fails to load at runtime?](#73-how-do-you-handle-a-remote-micro-frontend-that-fails-to-load-at-runtime)
- [74: How do you choose a hydration mode for an SSR page?](#74-how-do-you-choose-a-hydration-mode-for-an-ssr-page)
- [75: How do you handle browser-only APIs in SSR code?](#75-how-do-you-handle-browser-only-apis-in-ssr-code)
- [76: How do you handle cookies and auth during SSR?](#76-how-do-you-handle-cookies-and-auth-during-ssr)
- [77: How do you design a multi-step form with validation across steps?](#77-how-do-you-design-a-multi-step-form-with-validation-across-steps)
- [78: How do you write cross-field and async validators?](#78-how-do-you-write-cross-field-and-async-validators)
- [79: When do you build a custom form control with ControlValueAccessor, and when with model inputs?](#79-when-do-you-build-a-custom-form-control-with-controlvalueaccessor-and-when-with-model-inputs)
- [80: How do you implement role-based UI and route access in an admin portal?](#80-how-do-you-implement-role-based-ui-and-route-access-in-an-admin-portal)
- [81: How do you render a table with 100,000 rows in a browser?](#81-how-do-you-render-a-table-with-100000-rows-in-a-browser)
- [82: How do you localize dates, numbers and currency without rebuilding the app?](#82-how-do-you-localize-dates-numbers-and-currency-without-rebuilding-the-app)
- [83: How do you set a Content Security Policy for an Angular app?](#83-how-do-you-set-a-content-security-policy-for-an-angular-app)
- [84: How do you prevent CSRF in an Angular app that calls a cookie-based API?](#84-how-do-you-prevent-csrf-in-an-angular-app-that-calls-a-cookie-based-api)
- [85: How do you handle session timeout and logout across tabs?](#85-how-do-you-handle-session-timeout-and-logout-across-tabs)
- [86: How do you set up global error handling with telemetry?](#86-how-do-you-set-up-global-error-handling-with-telemetry)
- [87: How do you test components with signal inputs in zoneless mode?](#87-how-do-you-test-components-with-signal-inputs-in-zoneless-mode)
- [88: How do you write contract tests between the front end and the API?](#88-how-do-you-write-contract-tests-between-the-front-end-and-the-api)
- [89: How do you run end-to-end tests in CI for an Nx monorepo?](#89-how-do-you-run-end-to-end-tests-in-ci-for-an-nx-monorepo)
- [90: How do you measure Core Web Vitals in production?](#90-how-do-you-measure-core-web-vitals-in-production)
- [91: How do you keep bundle size under control over time?](#91-how-do-you-keep-bundle-size-under-control-over-time)
- [92: How do you run third-party scripts without blocking the app?](#92-how-do-you-run-third-party-scripts-without-blocking-the-app)
- [93: How does the Angular CDK help with overlays and accessibility?](#93-how-does-the-angular-cdk-help-with-overlays-and-accessibility)
- [94: How do you split an admin portal's routes for a large menu?](#94-how-do-you-split-an-admin-portals-routes-for-a-large-menu)
- [95: How do you structure environment config for several deployments without rebuilding?](#95-how-do-you-structure-environment-config-for-several-deployments-without-rebuilding)
- [96: How do you handle WebSocket or Server-Sent Events updates in signal state?](#96-how-do-you-handle-websocket-or-server-sent-events-updates-in-signal-state)
- [97: How do you throttle high-frequency updates such as price ticks?](#97-how-do-you-throttle-high-frequency-updates-such-as-price-ticks)
- [98: How do you keep the UI responsive while showing live price changes?](#98-how-do-you-keep-the-ui-responsive-while-showing-live-price-changes)
- [99: How do you handle concurrent edits to the same record?](#99-how-do-you-handle-concurrent-edits-to-the-same-record)
- [100: What trade-offs come with a fully signal-based architecture compared with RxJS-heavy code?](#100-what-trade-offs-come-with-a-fully-signal-based-architecture-compared-with-rxjs-heavy-code)

### Advanced Questions (101-150)

- [101: How does the Angular signal graph update, and what is a glitch-free computation?](#101-how-does-the-angular-signal-graph-update-and-what-is-a-glitch-free-computation)
- [102: How does zoneless change detection decide when to render?](#102-how-does-zoneless-change-detection-decide-when-to-render)
- [103: Why do OnPush and signals reduce work together?](#103-why-do-onpush-and-signals-reduce-work-together)
- [104: How does the injector hierarchy resolve a token, and what can go wrong with the wrong scope?](#104-how-does-the-injector-hierarchy-resolve-a-token-and-what-can-go-wrong-with-the-wrong-scope)
- [105: How do you prevent memory leaks in a long-lived single-page app?](#105-how-do-you-prevent-memory-leaks-in-a-long-lived-single-page-app)
- [106: How does hydration work internally, and what causes hydration mismatches?](#106-how-does-hydration-work-internally-and-what-causes-hydration-mismatches)
- [107: How do you design incremental hydration for a product catalog page?](#107-how-do-you-design-incremental-hydration-for-a-product-catalog-page)
- [108: How do you design an SSR cache, and what must never be cached?](#108-how-do-you-design-an-ssr-cache-and-what-must-never-be-cached)
- [109: How do you choose the rendering strategy per route?](#109-how-do-you-choose-the-rendering-strategy-per-route)
- [110: How do you scale a front-end architecture across 50 teams in one monorepo?](#110-how-do-you-scale-a-front-end-architecture-across-50-teams-in-one-monorepo)
- [111: How do you use CODEOWNERS and module boundaries together?](#111-how-do-you-use-codeowners-and-module-boundaries-together)
- [112: How do you share dependencies in a Native Federation setup and avoid duplicate copies of Angular?](#112-how-do-you-share-dependencies-in-a-native-federation-setup-and-avoid-duplicate-copies-of-angular)
- [113: What version skew problems arise with micro-frontends, and how do you handle them?](#113-what-version-skew-problems-arise-with-micro-frontends-and-how-do-you-handle-them)
- [114: How do you design a runtime config and feature flag system that avoids rebuilds?](#114-how-do-you-design-a-runtime-config-and-feature-flag-system-that-avoids-rebuilds)
- [115: How do you protect a banking dashboard from data leakage across tenants in the browser?](#115-how-do-you-protect-a-banking-dashboard-from-data-leakage-across-tenants-in-the-browser)
- [116: What must never live in the browser, and how do you design around it?](#116-what-must-never-live-in-the-browser-and-how-do-you-design-around-it)
- [117: How do you prevent clickjacking and set security headers for an Angular SPA?](#117-how-do-you-prevent-clickjacking-and-set-security-headers-for-an-angular-spa)
- [118: What are the trade-offs between storing tokens in memory, web storage and HttpOnly cookies?](#118-what-are-the-trade-offs-between-storing-tokens-in-memory-web-storage-and-httponly-cookies)
- [119: How do you design a backend-for-frontend (BFF) for an Angular app?](#119-how-do-you-design-a-backend-for-frontend-bff-for-an-angular-app)
- [120: How do you design an offline-first Angular app with a service worker?](#120-how-do-you-design-an-offline-first-angular-app-with-a-service-worker)
- [121: How would you design a real-time trading dashboard with a throttled update pipeline?](#121-how-would-you-design-a-real-time-trading-dashboard-with-a-throttled-update-pipeline)
- [122: How do you keep the UI at a smooth frame rate under heavy live updates?](#122-how-do-you-keep-the-ui-at-a-smooth-frame-rate-under-heavy-live-updates)
- [123: How do you design for partial API outages on a dashboard?](#123-how-do-you-design-for-partial-api-outages-on-a-dashboard)
- [124: How do you design circuit breakers and graceful degradation in the front end?](#124-how-do-you-design-circuit-breakers-and-graceful-degradation-in-the-front-end)
- [125: How do you design observability across micro-frontends?](#125-how-do-you-design-observability-across-micro-frontends)
- [126: How do you run zero-downtime deploys for an SPA and its micro-frontends?](#126-how-do-you-run-zero-downtime-deploys-for-an-spa-and-its-micro-frontends)
- [127: What causes a ChunkLoadError after a deploy, and how do you handle it?](#127-what-causes-a-chunkloaderror-after-a-deploy-and-how-do-you-handle-it)
- [128: How do you design an audit trail for user actions in the front end?](#128-how-do-you-design-an-audit-trail-for-user-actions-in-the-front-end)
- [129: How do you keep state in sync across browser tabs and windows?](#129-how-do-you-keep-state-in-sync-across-browser-tabs-and-windows)
- [130: How do you design an admin portal where menus and routes respect permissions, but the server is the real control?](#130-how-do-you-design-an-admin-portal-where-menus-and-routes-respect-permissions-but-the-server-is-the-real-control)
- [131: Scenario: design an Angular banking dashboard. What are the main decisions?](#131-scenario-design-an-angular-banking-dashboard-what-are-the-main-decisions)
- [132: Scenario: design an admin portal with about 200 internal tools and per-tenant theming.](#132-scenario-design-an-admin-portal-with-about-200-internal-tools-and-per-tenant-theming)
- [133: Scenario: design a large data grid with server-side paging, sorting and filtering.](#133-scenario-design-a-large-data-grid-with-server-side-paging-sorting-and-filtering)
- [134: Scenario: design a checkout flow that survives a refresh and a failed payment.](#134-scenario-design-a-checkout-flow-that-survives-a-refresh-and-a-failed-payment)
- [135: How do you keep a Signal Forms form with hundreds of fields responsive?](#135-how-do-you-keep-a-signal-forms-form-with-hundreds-of-fields-responsive)
- [136: How do you design i18n for a product with 20 languages and lazy translations?](#136-how-do-you-design-i18n-for-a-product-with-20-languages-and-lazy-translations)
- [137: How do you handle right-to-left languages and locale-specific layout at scale?](#137-how-do-you-handle-right-to-left-languages-and-locale-specific-layout-at-scale)
- [138: How do you treat accessibility as an architectural concern?](#138-how-do-you-treat-accessibility-as-an-architectural-concern)
- [139: How do you migrate a large app from NgModules to standalone components and from decorators to signals?](#139-how-do-you-migrate-a-large-app-from-ngmodules-to-standalone-components-and-from-decorators-to-signals)
- [140: How do you plan an Angular major version upgrade in a large monorepo?](#140-how-do-you-plan-an-angular-major-version-upgrade-in-a-large-monorepo)
- [141: How do you manage the risk of experimental Angular APIs in production code?](#141-how-do-you-manage-the-risk-of-experimental-angular-apis-in-production-code)
- [142: How do you add performance regression tests to CI?](#142-how-do-you-add-performance-regression-tests-to-ci)
- [143: How would you diagnose a memory leak that appears only after hours of use?](#143-how-would-you-diagnose-a-memory-leak-that-appears-only-after-hours-of-use)
- [144: How do you design cache invalidation for a resource-backed dashboard?](#144-how-do-you-design-cache-invalidation-for-a-resource-backed-dashboard)
- [145: How do you design pagination and infinite scroll that survive navigating back?](#145-how-do-you-design-pagination-and-infinite-scroll-that-survive-navigating-back)
- [146: How do you design the API client layer for REST and GraphQL in one Angular app?](#146-how-do-you-design-the-api-client-layer-for-rest-and-graphql-in-one-angular-app)
- [147: Scenario: a micro-frontend release breaks the shared design system. How do you contain it?](#147-scenario-a-micro-frontend-release-breaks-the-shared-design-system-how-do-you-contain-it)
- [148: How would you design a plugin system for an enterprise Angular platform?](#148-how-would-you-design-a-plugin-system-for-an-enterprise-angular-platform)
- [149: How do you decide between Module Federation and Native Federation for a new platform?](#149-how-do-you-decide-between-module-federation-and-native-federation-for-a-new-platform)
- [150: Scenario: design the audit and approval workflow for large financial transactions in an Angular app.](#150-scenario-design-the-audit-and-approval-workflow-for-large-financial-transactions-in-an-angular-app)

---

# Easy Questions (1-50)

## 1: What does system design mean for an Angular front end?

It means deciding how the browser app is split into parts, how those parts talk to each other and to the backend, how state flows, and how the app is built, tested, deployed and kept fast as the team and the codebase grow. In Angular that covers components, routing, dependency injection, state, the HTTP layer, rendering strategy (client, server or hybrid), build tooling and team boundaries. Good answers name the trade-offs, such as a shared library versus duplicated code, or lazy loading versus a single bundle, rather than only listing features.

## 2: What are standalone components and why are they the default unit of architecture?

A standalone component declares its own imports (`imports: [...]`) and does not need an NgModule to be used. Since Angular 19 new components are standalone by default. This removes NgModule plumbing, makes dependencies explicit per component, and makes lazy loading simpler because a route can load a component directly.

```typescript
import { Component } from "@angular/core";
import { RouterLink } from "@angular/router";

@Component({
  selector: "app-nav",
  imports: [RouterLink],
  template: `<a routerLink="/orders">Orders</a>`,
})
export class NavComponent {}
```

## 3: How do you organize an Angular app by feature or domain instead of by type?

Type-based folders (`components/`, `services/`, `pipes/`) spread one feature across many folders, so changes touch unrelated places. Feature or domain folders group everything for one business area together: `features/orders/` holds its routes, components, services, store and tests. Shared code goes into a separate `shared/` or `libs/` area with clear rules. The main benefit is that a team can own a folder end to end, and the folder can later become a library or a lazy-loaded route without a rewrite.

## 4: What is the difference between smart and presentational components?

A smart (container) component fetches data, holds or reads state, and handles side effects. A presentational component receives data through inputs, emits events through outputs, and has no knowledge of services or routes. Presentational components are easier to reuse, test and document, and they work well with OnPush. The split is a guideline, not a rule. Over-splitting every small widget adds indirection without benefit, so apply it where reuse or testing actually matters.

## 5: How do signal inputs and outputs define a component contract?

`input()`, `input.required()`, `output()` and `model()` declare the public API of a component as typed, readonly signals and an event emitter. Inputs are read as signals (`this.label()`), so computed values and effects track them automatically. The contract is visible in the class, and it works with `strictTemplates` so a wrong binding fails at build time.

```typescript
import { Component, computed, input, output } from "@angular/core";

@Component({ selector: "app-price", template: `{{ label() }}` })
export class PriceComponent {
  readonly amount = input.required<number>();
  readonly currency = input("USD");
  readonly changed = output<number>();

  readonly label = computed(
    () => `${this.amount().toFixed(2)} ${this.currency()}`,
  );
}
```

## 6: What is dependency injection and why does Angular architecture rely on it?

Dependency injection (DI) means a class declares what it needs, and the framework supplies it. In Angular, `inject()` or constructor parameters request a service, and the injector decides which instance to create. DI lets you swap a real API client for a fake in tests, scope a service to one feature, and share one instance across the app, without components knowing how the object is built. It is the main tool for keeping layers decoupled in a large app.

## 7: What is the difference between root-level and route-level providers?

A service marked `providedIn: 'root'` is a singleton for the whole app. A provider listed in a route's `providers` array creates a new instance that lives only while that route and its children are active, and it is destroyed when the user leaves. Route-level providers suit feature state (for example, a checkout store) that should reset between visits. Putting such state at root by mistake causes stale data to leak between screens.

```typescript
export const routes: Routes = [
  {
    path: "checkout",
    providers: [CheckoutStore],
    loadComponent: () =>
      import("./checkout/checkout.page").then((m) => m.CheckoutPage),
  },
];
```

## 8: What is an HTTP interceptor and what do teams use it for?

An interceptor is a function that sees every outgoing HTTP request and incoming response. Angular uses functional interceptors registered with `provideHttpClient(withInterceptors([...]))`. Typical uses are attaching an auth header, adding a correlation ID, normalizing errors, showing a global loading indicator, and retrying idempotent requests. Keep interceptors small and free of business logic, because they run on every call and are hard to debug when they grow.

## 9: What is a signal, and how is a computed signal different?

A signal is a reactive value with a getter, for example `count()`, and a setter (`set` or `update`). Angular tracks which signals a template or computation reads, so it knows what to refresh when a value changes. A computed signal is a read-only derived value that recalculates lazily when its inputs change and caches the result until then. Use `computed` for derived data instead of copying values into a second signal.

## 10: What is an effect, and when should you avoid it?

`effect()` runs a function when the signals it reads change, typically to sync with something outside Angular, such as `localStorage`, a canvas or a third-party widget. Avoid using effects to set other signals as a way of deriving state, because that makes data flow hard to follow and can cause extra work. Use `computed` for derived values and event handlers for user actions. Effects are cleaned up automatically when their injection context (usually a component) is destroyed.

## 11: What is lazy loading in the router, and why does it matter?

Lazy loading defers downloading a route's code until the user navigates to it. With `loadComponent` or `loadChildren` and a dynamic `import()`, the bundler splits that code into a separate chunk. This keeps the initial bundle small, which improves first load on slow networks. In an enterprise app it also keeps rarely used admin screens from slowing down the main user flow.

```typescript
export const routes: Routes = [
  {
    path: "admin",
    loadChildren: () =>
      import("./admin/admin.routes").then((m) => m.ADMIN_ROUTES),
  },
];
```

## 12: What is @defer, and what triggers does it support?

`@defer` is a template block that lazy loads the code of the components inside it and renders them later. It accepts triggers such as `on idle`, `on viewport`, `on interaction`, `on hover`, `on timer(2s)` and `when condition`. You can add `@placeholder`, `@loading` and `@error` blocks to show state while the code loads. It is useful for heavy widgets below the fold, such as a chart or a map, that the user may never open.

```typescript
@defer (on viewport) {
  <app-revenue-chart [range]="range()" />
} @placeholder (minimum 300ms) {
  <div class="chart-skeleton"></div>
}
```

## 13: What is the default change detection strategy, and how does OnPush differ?

With the default strategy, Angular checks every component in the tree after an event, timer or HTTP callback, which is simple but costly in large trees. `ChangeDetectionStrategy.OnPush` makes a component check only when one of its inputs changes by reference, an event fires inside it, or a signal it reads updates. Combined with immutable data and signals, OnPush keeps large dashboards responsive. Use it for almost all components in a new codebase.

## 14: What is zoneless change detection?

Zoneless change detection removes Zone.js, the library that patched browser APIs to detect when to re-render. Angular instead schedules rendering when signals update, when inputs change, when events fire in templates, or when `ChangeDetectorRef.markForCheck` is called. Enable it with `provideZonelessChangeDetection()` in `bootstrapApplication`. It makes the app smaller and easier to reason about, and it is the default for new projects in recent majors. Existing apps must check for code that relied on Zone.js to update the view, such as plain `setTimeout` updates of non-signal fields.

```typescript
import { bootstrapApplication } from "@angular/platform-browser";
import { provideZonelessChangeDetection } from "@angular/core";
import { AppComponent } from "./app/app.component";

bootstrapApplication(AppComponent, {
  providers: [provideZonelessChangeDetection()],
});
```

## 15: What is server-side rendering, and why do teams adopt it?

Server-side rendering (SSR) runs the Angular app on a Node server (or an edge runtime) and sends fully rendered HTML to the browser. The user sees content sooner, which helps first contentful paint and search engine indexing, and the browser then takes over (hydration). Teams adopt it for public pages, marketing and catalog content. For an internal admin app behind a login, SSR is often not worth the extra server cost.

## 16: What is hydration?

Hydration is the step where Angular reuses the DOM produced by SSR and attaches the client-side component state and event listeners, instead of rebuilding the page. It avoids a flash of re-rendered content. Enable it with `provideClientHydration()`. If the server HTML and the client render differ, Angular reports a hydration mismatch and may re-render the affected part, so server and browser code paths should produce the same output.

## 17: What is Nx, and why do enterprise teams use it?

Nx is a build and workspace tool for monorepos. It gives you a shared workspace for several Angular apps and libraries, a project graph that knows which projects depend on which, cached and parallel builds and tests, and `affected` commands that run only what a change could touch. Enterprise teams use it to share UI and domain code across apps while keeping build times and ownership under control. Its generators and lint rules also make project structure consistent.

## 18: What is the difference between a buildable and a publishable library in Nx?

A buildable library is compiled as part of the workspace build, so consuming apps rebuild it along with the code that imports it. A publishable library is packaged as an npm package with its own version and build output, so other repos can install it. Buildable libraries are the usual choice inside one monorepo. Publishable ones fit when several products in different repos need the same code and should upgrade on their own schedule.

## 19: How are module boundaries enforced in Nx?

Each Nx project can have tags (for example `scope:orders` and `type:feature`). The `@nx/enforce-module-boundaries` ESLint rule reads those tags and the project graph, and it fails the lint step when a project imports from a project it is not allowed to depend on, such as a feature importing another feature. It also catches deep imports into a library's internals. This turns architecture rules into an automatic check in CI instead of a review comment.

## 20: What are functional route guards?

A functional guard is a plain function typed as `CanActivateFn`, `CanMatchFn`, or `CanDeactivateFn`. It uses `inject()` to read services and returns `true`, `false`, a `UrlTree` for redirect, or an observable or promise of one of these. Functional guards replaced the older class-based guards that implemented `CanActivate` as an interface. They are shorter, easier to test, and they compose with other helpers.

```typescript
export const adminGuard: CanActivateFn = () => {
  const auth = inject(AuthService);
  const router = inject(Router);
  return auth.hasRole("admin") || router.createUrlTree(["/forbidden"]);
};
```

## 21: What is a resolver, and when should you use one?

A resolver is a function that fetches data before the route activates, so the component receives its data already loaded. Use one when a screen cannot render meaningfully without the data, such as an order detail page, and you want navigation to wait or fail cleanly. For slow or optional data, load inside the component with a `resource` or a signal store instead, so the page can show a skeleton immediately.

## 22: What is a route-level feature boundary?

A route-level feature boundary is the point where a feature's routes, providers and lazy chunk start. Typically one feature owns one `loadChildren` entry that exports its own route array. Everything under it can depend on its own services, while the rest of the app talks to the feature only through its public route or exported API. This keeps load behavior, ownership and dependencies aligned.

## 23: What are the control flow blocks (@if, @for, @switch) and why do they matter?

They are built-in template syntax that replaced `*ngIf`, `*ngFor` and `*ngSwitch`. They are part of the compiler, so they need no imports, they type check better, and `@for` requires a `track` expression. Their main system-level benefit is that the compiler can optimize them, and they produce a smaller runtime. Migrate with the Angular CLI schematic and then remove the old directives from imports.

```typescript
@for (order of orders(); track order.id) {
  <app-order-row [order]="order" />
} @empty {
  <p>No orders yet.</p>
}
```

## 24: What does track do in @for, and why does it matter?

`track` tells Angular how to identify each item across renders, usually by a stable ID. With a stable key, Angular moves existing DOM nodes instead of destroying and recreating them, which keeps focus, scroll position and component state. Tracking by object reference or index can cause flicker and lost state when the list is filtered or reordered. In large tables, correct tracking is one of the cheapest performance wins.

## 25: What is Content Security Policy, and how does it relate to Angular?

Content Security Policy (CSP) is an HTTP response header that tells the browser which sources of scripts, styles and other resources are allowed. It is a defense in depth layer against XSS. Angular's compiled output avoids inline scripts, but an app may still need inline styles or a nonce for certain integrations. Angular supports a CSP nonce through the `CSP_NONCE` token, and the policy should be set by the server, not by the client code.

## 26: How does Angular protect against XSS in templates?

Angular treats values bound into templates as untrusted by default. Interpolation and property bindings are escaped or sanitized, so a string like `<script>` shows as text instead of running. Angular's `DomSanitizer` strips dangerous HTML, styles and URLs from bindings. The protection stops at bypass points: `bypassSecurityTrust*` methods, `innerHTML` set from code, and third-party libraries that write raw HTML. Those spots need code review and a clear policy.

## 27: Where should authentication checks and authorization checks live?

Authentication (who the user is) and authorization (what they may do) must be enforced on the server. The front end uses guards and permission-driven menus only to improve the experience, by hiding screens the user cannot use and redirecting them early. A determined user can change client code or call the API directly, so every API endpoint must check the token and the permission again. Treat client checks as UX, not as security.

## 28: How do you store and refresh tokens in an Angular app, and what are the trade-offs?

Options are an in-memory variable, `sessionStorage` or `localStorage`, and an HttpOnly, Secure, SameSite cookie set by the server. In-memory tokens are the safest against theft by script but are lost on reload. Web storage survives reloads but any injected script can read it. HttpOnly cookies are not readable by JavaScript and suit a backend-for-frontend design. Refresh should happen in one place (an interceptor with a single in-flight refresh), so many parallel 401 responses do not trigger many refresh calls.

## 29: What is i18n in Angular, and what are the main approaches?

Angular has a built-in compile-time approach: you mark text with the `i18n` attribute or `$localize` tagged templates, extract messages with `ng extract-i18n`, and build one app per locale. This gives fast runtime output but a build per language. Runtime approaches load translation JSON on demand, usually with a community library such as Transloco, so one build serves many locales. Choose by how many locales you need, whether translators update text without a deploy, and how strict the bundle size budget is.

## 30: What does strictTemplates do, and why enable it?

`strictTemplates` makes the Angular compiler type check template expressions, input bindings and event payloads against the component types. Errors such as a wrong input type or a misspelled property appear at build time instead of as runtime `undefined` values. It also enables stricter checks for `$event`, and `@for` and `@if` expressions. Enable it in `angularCompilerOptions` in `tsconfig.json` for every new app, because it is the main template safety net.

## 31: What is the difference between reactive forms and template-driven forms?

Reactive forms build the form model in TypeScript (`FormGroup`, `FormControl`) and the template binds to it. They are explicit, easy to test and scale to complex validation. Template-driven forms use `ngModel` and put most logic in the template. They are fine for very small forms, but they are harder to unit test and to combine with async or cross-field rules. Most enterprise apps choose reactive forms, or the newer Signal Forms where they fit.

## 32: What are Signal Forms?

Signal Forms is Angular's newer forms model, built on signals. You create a form from a signal that holds the model with `form()` from `@angular/forms/signals`, add validation rules in the same call, and bind fields in the template with the `FormField` directive (`[formField]`). Field state such as value, touched and validity is exposed as signals, so it fits naturally with `computed` and zoneless rendering. Check the stability note for your Angular version before using it in a public API, as the forms area has changed quickly.

```typescript
import { Component, signal } from "@angular/core";
import { form, FormField, required, email } from "@angular/forms/signals";

@Component({
  selector: "app-signup",
  imports: [FormField],
  template: `<input [formField]="signup.email" />`,
})
export class SignupComponent {
  readonly model = signal({ email: "" });
  readonly signup = form(this.model, (p) => {
    required(p.email);
    email(p.email);
  });
}
```

## 33: What is a micro-frontend, and why would a company split its Angular app this way?

A micro-frontend is a separately built and deployed piece of the user interface, owned by one team, that a shell app loads at runtime. Companies split a large product this way so teams can release independently, use their own pipelines, and limit the blast radius of a change. The cost is more operational complexity: shared dependencies, version skew, shared navigation and design consistency. Splitting is worth it when team count and release pressure justify that cost, not as a default.

## 34: What is Native Federation?

Native Federation is a way to share code between separately built Angular apps using native browser ES modules and import maps, instead of the webpack Module Federation runtime. It is implemented by the community package `@angular-architects/native-federation`, and it works with the Angular CLI esbuild-based builder. Each remote exposes modules, the shell loads them at runtime, and shared libraries such as `@angular/core` are negotiated so the page does not load two copies. Check the package's compatibility table for your Angular version.

## 35: What is the difference between a shell app and a remote in a federated setup?

The shell (also called host) is the app the user opens first. It owns the layout, global navigation, authentication session and routing to other parts. A remote is a separately deployed app or module that exposes routes or components for the shell to load. The shell declares which remotes exist, usually from runtime configuration, so a remote's URL can change without rebuilding the shell. Clear contracts (routes, events and shared service interfaces) between the two prevent tight coupling.

## 36: What is a design system, and how does it fit into an Angular workspace?

A design system is a shared set of UI components, tokens (colors, spacing, typography), and usage rules. In an Angular workspace it is usually a library project, for example `libs/ui`, with standalone components, a theming layer and documentation. Apps import from the library's public API only. Keeping the design system separate from business features lets several products stay visually consistent and lets the UI team version its releases.

## 37: What is a barrel file (index.ts), and what does it cost?

A barrel file re-exports the public symbols of a folder through one `index.ts`, so consumers write `import { X } from './feature'`. It makes the public API clear. The costs are that it can create circular imports, it can hurt tree shaking when a barrel pulls in heavy modules, and it hides which file a symbol comes from. Use barrels at library boundaries, and avoid deep barrels inside a feature that imports from each other.

## 38: How do you test a presentational component differently from a smart component?

A presentational component is tested by setting its inputs and checking its rendered output and emitted outputs. No services or HTTP mocks are needed, so the tests are fast and stable. A smart component is tested by providing fake or spy services with `TestBed`, triggering a load, and checking that the right data and calls reach the presentational children. Test the wiring in the smart component and the rendering in the presentational one, so each test has one reason to fail.

## 39: What is the test pyramid for an Angular app, and where do end-to-end tests fit?

The pyramid puts many fast unit tests at the base (pure functions, stores, components), fewer integration tests in the middle (a feature with its real router and fake HTTP backend), and few end-to-end tests at the top (a browser driving the real app against a test environment). End-to-end tests are slow and flaky when overused, so reserve them for critical user journeys such as sign-in, checkout and money transfers. A healthy suite is mostly the lower layers.

## 40: What is a Web Worker used for in an Angular app?

A Web Worker runs JavaScript on a separate thread so heavy computation does not block the UI. Typical uses are parsing large files, running a pricing or risk calculation, or sorting and filtering tens of thousands of rows. The worker receives data by message and returns results by message, so data is copied (or transferred). Only move work there when profiling shows the main thread is the bottleneck, because messaging adds overhead and complexity.

## 41: What are feature flags, and where do they belong in an Angular app?

A feature flag is a switch that turns a feature on or off without a new deploy. In the front end, flags are usually read at startup from a runtime config or a flag service, provided through an injection token, and checked in route guards or `@if` blocks. The flag value must never be the only control for a security rule, because the browser can be changed. Remove flags once a feature is fully released, so the code does not fill with dead branches.

## 42: What is an API layer or service facade, and why put one between components and HTTP?

An API layer is a set of services that wrap HTTP calls with typed methods, base URLs, error normalization and caching. Components call `ordersApi.list(filter)` instead of building URLs. This keeps backend details in one place, so a route rename or a new header touches one file. It also gives the team a single point for tests (a fake API) and for changing transport, for example moving from REST to a BFF.

## 43: How do you decide between global state and local component state?

Keep state local when only one component or a small subtree needs it, such as whether a dropdown is open. Move state into a feature or global store when several unrelated screens read it, when it must survive navigation, or when it is shared between micro-frontends. The default should be local. Promoting state too early creates coupling and makes components harder to reuse and test.

## 44: What is a signal store, and what problem does it solve?

A signal store is a service that holds a feature's state as signals and exposes computed values and methods to change it. The NgRx `@ngrx/signals` package provides `signalStore()` with building blocks such as `withState`, `withComputed` and `withMethods`, plus `patchState` for immutable updates. It solves the problem of scattered `BehaviorSubject`s and ad hoc services by giving each feature one typed, testable place for its state, without the full ceremony of actions and reducers.

## 45: What is NgRx, and when do you use it instead of a signal-based service?

NgRx is a state management library with a store, actions, reducers, selectors and effects, plus tooling for debugging and time travel. It suits large teams that want strict event logging, a single predictable flow and rich DevTools across many features. A lighter signal store or a plain service is enough for most features. A reasonable rule is to start with signal stores and add full NgRx only where its audit trail, effect model or cross-team conventions give real value.

## 46: What is the DI hierarchy in an Angular app?

Angular has several injectors arranged in a tree. The root environment injector serves `providedIn: 'root'` services and app-wide providers. Route injectors are created for lazy routes that declare `providers`. Element injectors belong to component trees and can be provided through a component's `providers` or `viewProviders`. A lookup walks up from the nearest element injector to the route, then the root. Knowing this order explains why a service may be a new instance in one screen and a shared one in another.

## 47: What is the Resource API (resource and httpResource)?

`resource()` runs an async function whenever its reactive dependencies change, and exposes the value, loading state and errors as signals. `httpResource()` does the same for HTTP calls with `HttpClient` semantics. They replace many hand-written `switchMap` pipelines with a `params` signal that drives the request. Check the stability status in your Angular version before relying on them in a shared library. Note that `resource` cancels older requests when inputs change, which is what you usually want for search boxes.

```typescript
import { Component, signal } from "@angular/core";
import { httpResource } from "@angular/common/http";

@Component({ selector: "app-search", template: `...` })
export class SearchComponent {
  readonly term = signal("");
  readonly results = httpResource<string[]>(() =>
    this.term()
      ? `/api/search?q=${encodeURIComponent(this.term())}`
      : undefined,
  );
}
```

## 48: What is a performance budget, and how do you set one in Angular?

A performance budget is a limit on bundle sizes, which the build checks on every run. In `angular.json`, the `budgets` array under the build target sets warning and error thresholds for the initial bundle and for component styles. Teams also set limits on Core Web Vitals in CI through a monitoring tool. Budgets keep regressions visible when someone adds a large dependency, instead of finding out months later.

## 49: What is the difference between prerendering and server-side rendering at request time?

Prerendering builds HTML pages once at build time for known routes, then serves static files from a CDN. It is cheap and fast, and it suits content that changes rarely. SSR renders HTML per request on a server, so it works for personalized or frequently changing pages, at a higher server cost. Many apps mix them: prerender the marketing pages, render product pages on request, and run admin screens as client-only.

## 50: What is a client-only route, and when do you choose it?

A client-only route renders entirely in the browser, with no server HTML for that route. It suits authenticated screens, where the server cannot know the user's data and where SEO does not matter, such as an internal admin tool or a trading screen. It keeps the server simple and avoids hydration complexity. The trade-off is a blank or skeleton first paint, so pair it with a light shell and good loading states.

# Moderate Questions (51-100)

## 51: How do you design a signal store for a feature?

Start from the screens. List what the UI reads (derived views such as filtered rows or totals) and what it does (load, select, update). Put the raw data and UI flags in `withState`, derived values in `withComputed`, and actions in `withMethods`. Keep side effects such as HTTP in methods, and keep the store free of component references. Give each store one feature boundary, and make it provided in the route's `providers` when its state should reset between visits.

## 52: How do you choose between a signal store and NgRx for a feature?

Look at team size, how many features need an audit trail, and whether you need action history or DevTools time travel. A signal store fits a feature owned by one or two teams, with a few async operations and straightforward updates. NgRx fits many teams sharing one state model, where every change must be an explicit, logged event and effects are reused across features. Mixing both is acceptable if the boundary is clear, for example NgRx for global session state and signal stores for feature screens.

## 53: How do you handle side effects in a signal store?

Use `rxMethod` for streams such as search input, which takes an observable or a signal and runs a request for each value. Combine it with `switchMap` so a newer search cancels the older request. For one-off async calls, use `async` methods that call `patchState` before and after the await. Keep the status (idle, loading, error) in state so the UI can show it, and never let a failed call leave the store in a loading state forever.

## 54: How do you implement optimistic updates?

Apply the change to the local state immediately, send the request, and keep a snapshot of the previous state. If the request succeeds, replace the temporary item with the server version (for example, the real ID). If it fails, restore the snapshot and show an error. Give pending items a visual state, so the user knows they are not yet saved. Optimistic updates suit low-risk edits such as renaming a label, but not money movements, where the UI should wait for the server's confirmation.

## 55: How do you cancel stale HTTP requests when a user changes a filter?

Use `switchMap` in an RxJS pipeline, or a `resource` or `httpResource` whose params signal drives the request, because both cancel the older request when a new value arrives. Without this, slow responses from an earlier filter can overwrite newer results. Make sure the cancellation reaches the network: `HttpClient` aborts the request when the subscription is unsubscribed, so the pattern works end to end.

## 56: How do you design an HTTP API layer with typed clients and error normalization?

Create one service per backend area that exposes typed methods and returns domain models, not raw DTOs. Map error responses in one place into a common shape, such as `{ code, message, fieldErrors }`, so components do not parse status codes. Add the base URL, default headers and timeouts in an interceptor, not in each method. Generate the types from an OpenAPI spec where the backend publishes one, so a contract change fails the build.

```typescript
export interface ApiError {
  status: number;
  code: string;
  message: string;
}

export function toApiError(err: unknown): ApiError {
  if (err instanceof HttpErrorResponse) {
    return {
      status: err.status,
      code: err.error?.code ?? "UNKNOWN",
      message: err.error?.message ?? err.message,
    };
  }
  return { status: 0, code: "CLIENT", message: "Unexpected error" };
}
```

## 57: How do you implement retry with backoff, and where should it stop?

Retry only idempotent requests (GET, and PUT or DELETE where the backend supports it) and only for network errors, 502, 503 and 504. Use exponential backoff with jitter and a small maximum attempt count, for example three. Do not retry 4xx responses, because the request is wrong and retrying only repeats the failure. For writes, send an idempotency key so a retry after a timeout cannot create a duplicate payment. Use the RxJS `retry` operator with a config object that sets the count and a delay function, and keep that logic in one helper.

## 58: How do you refresh a token in an interceptor without a request storm?

When a request gets a 401, the interceptor starts a single refresh call and stores its observable or promise. Other requests that fail with 401 while the refresh is running wait for that same result instead of starting their own. When the refresh finishes, they retry once with the new token. If the refresh fails, clear the session and redirect to sign-in. Never retry a request that already retried, or the app can loop.

## 59: How do you cache HTTP responses on the client?

Cache at the API layer, not in each component. Keep a map keyed by URL and parameters, store the response with a timestamp, and serve it while it is fresh (stale-while-revalidate is a common pattern). Invalidate the entry when a related write succeeds. For reference data that changes rarely, such as countries or currencies, a long lifetime is fine. For balances or prices, a short lifetime or no cache is the safer choice, because stale numbers in a financial UI cause real mistakes.

## 60: How do you use @defer for a heavy chart on a dashboard?

Wrap the chart in `@defer (on viewport)` so its code loads only when the user scrolls to it. Add a `@placeholder` with the same height as the final chart, so the layout does not jump when it loads. Use `@loading` for a spinner if loading is slow, and `@error` for a message if the chunk fails. Keep the data fetch outside the deferred block when possible, so the data starts loading in parallel with the code.

## 61: How do you preload lazy routes without slowing startup?

Use a preloading strategy such as `withPreloading(PreloadAllModules)` for small apps, or write a custom `PreloadingStrategy` that preloads routes the user is likely to visit next, such as routes linked from the current screen or flagged by a `preload: true` route data property. Preloading runs after the initial navigation, so it does not block the first screen, but it still uses bandwidth. On slow networks or metered connections, preload only a short list.

## 62: How do you debug a slow initial load in an Angular app?

Start with the network waterfall in DevTools to see when the main bundle, the lazy chunks and the API calls begin and end. Then check the bundle size report from `ng build --stats-json` or the budget output. Look for large libraries pulled into the initial bundle, unnecessary eager imports, and blocking API calls in a resolver on the critical path. Use Angular DevTools and the browser performance panel to see whether hydration or change detection takes long after the bytes arrive.

## 63: How do you migrate an app from Zone.js to zoneless change detection?

Enable `provideZonelessChangeDetection()` in a branch and run the test suite and the main flows. Typical failures are components that update fields in `setTimeout`, third-party callbacks, or observables that set plain properties without signals or `markForCheck`. Convert important state to signals, use `ChangeDetectorRef.markForCheck()` where needed, and replace `NgZone.run` workarounds. Remove the Zone.js polyfill from the build only after the app and tests pass without it, and keep a plan to roll back.

## 64: How do you find and avoid ExpressionChangedAfterItHasBeenCheckedError?

The error means a value used in a template changed during the same change detection cycle, after Angular had already checked that binding. It usually comes from setting state in a lifecycle hook that runs after the view is checked, or from a binding that calls a method returning a new object each time. Fix it by moving the state change to the earlier hook, making the value a computed signal, or returning a stable reference. Do not hide the error by wrapping the change in `setTimeout`, because that moves the bug rather than fixing it.

## 65: How do you avoid unnecessary change detection in a large list?

Use OnPush on the row component, pass immutable input objects, and use a stable `track` expression in `@for`. Keep the event handlers and signal reads inside the row, so only that row updates. For very long lists, use virtual scrolling from the Angular CDK so only visible rows exist in the DOM. Measure with Angular DevTools before and after, because the cost is often in the parent template or in a pipe that recalculates each cycle.

## 66: How do you structure route providers for a feature with its own services?

Export a route array from the feature (`checkout.routes.ts`) and attach a `providers` list to the parent route. Put services that belong only to the feature there, so they are created when the feature starts and destroyed when it ends. Services that many features need go in a shared library with `providedIn: 'root'`. Avoid providing the same service at both root and route level unless you want two instances, because the closer one shadows the other and that difference is easy to miss.

## 67: How do you use injection tokens for configuration across libraries?

Create an `InjectionToken` in the shared library, for example `API_BASE_URL`, and document its type. Apps provide the value once in `bootstrapApplication` or in a route's providers. Libraries inject the token and never read global variables or hard-coded URLs. This makes a library reusable across apps and environments, and in tests you provide a fake value without touching the real config.

```typescript
import { InjectionToken, inject } from "@angular/core";

export const API_BASE_URL = new InjectionToken<string>("API_BASE_URL");

export class OrdersApi {
  private readonly baseUrl = inject(API_BASE_URL);
}
```

## 68: How do you share a library in an Nx monorepo without circular imports?

Put shared code in libraries with clear layers, for example `shared/util` at the bottom, `data-access` above it, `feature` above that, and apps at the top. Enforce that dependencies point one way using project tags and the module boundaries lint rule. When two libraries need each other, move the shared part into a third library both import. Circular imports show up in the Nx project graph, so check it when a new import fails lint.

## 69: How do you enforce a rule that feature libraries cannot import each other?

Tag each feature library with `type:feature` and add a constraint in `.eslintrc` or `eslint.config.js` for the `@nx/enforce-module-boundaries` rule, for example `type:feature` may depend only on `type:data-access`, `type:ui` and `type:util`. Run lint in CI, and use `nx affected -t lint` so the check covers changed projects. Document the rule so teams know why a PR fails, because a clear reason prevents teams from turning off the rule.

## 70: How do you version and publish a shared library in a monorepo?

Decide between two models. In the single-version model, every app uses the library from the same commit, so there is no versioning and breaking changes need a coordinated update. In the publish model, the library is built, versioned with semantic versioning and released to a private npm registry, so apps upgrade on their own schedule. Use Nx release tooling or a changelog process, and keep a deprecation window for breaking changes so consumers can move before the old API is removed.

## 71: How do you migrate a monolith to micro-frontends in steps?

Use the strangler pattern. Keep the existing app as the shell, then move one self-contained area at a time into a remote, starting with a low-risk section that has clear data ownership. Route traffic to the new remote behind a feature flag, compare behavior, then switch the route fully. Agree on shared contracts (auth, navigation, design tokens) before the first split, because those are where most migrations fail.

## 72: How do you share state between two micro-frontends?

Prefer not to share mutable state. Pass data as route parameters or through a small, versioned contract, such as an event bus with typed events, or a shared library that exposes a stable API for session and user data. Do not share an internal store object across builds, because the two copies of the store will drift. If the state must be shared, make one remote the owner and have others read through its public API.

## 73: How do you handle a remote micro-frontend that fails to load at runtime?

Wrap the remote's routes or elements in a fallback. The shell should catch the load error, show a message with a retry action, and keep the navigation working. Set a timeout on the remote import so a slow CDN does not hang the page. Log the failure with the remote's name and version, so the on-call team can see which team's release caused the problem. The shell must not crash because one remote is down.

## 74: How do you choose a hydration mode for an SSR page?

Full hydration is the default and works for most pages. Incremental hydration, enabled with `withIncrementalHydration()` and `@defer` blocks, keeps parts of the page as static HTML until the user interacts with them or they enter the viewport. Use it for long content pages with a few interactive widgets, such as articles with a comment section. Full hydration is simpler for highly interactive screens where most of the page needs state right away.

## 75: How do you handle browser-only APIs in SSR code?

Guard code that touches `window`, `document`, `localStorage` or `navigator` by checking the platform with `isPlatformBrowser` from `@angular/common`, or by using `afterNextRender` and `afterRender` hooks, which run only in the browser. Inject `DOCUMENT` instead of using the global `document`, so the server can provide its own. Keep such code in one service, so the rest of the app stays platform agnostic and is easier to test.

## 76: How do you handle cookies and auth during SSR?

On the server, the request's cookies must be forwarded to the backend API for any personalized data, otherwise the server renders the logged-out version and hydration then replaces it. Do this in an interceptor or a server-side request context that copies the incoming cookie header. Never cache a personalized response for other users. For security, keep the session cookie HttpOnly and Secure, and prefer rendering only public content on the server when the page is user specific.

## 77: How do you design a multi-step form with validation across steps?

Model the whole form once, with one source of truth for all steps, and keep each step as a sub-group or a group of fields. Validate each step before moving on and keep the valid data when the user goes back. Save a draft to the backend or to storage when the user leaves, so a refresh does not lose input. Let the final step validate the whole model again, because the server can reject a value that passed on the client.

## 78: How do you write cross-field and async validators?

A cross-field validator reads two fields and sets an error on the group or on one control, for example "end date must be after start date". An async validator calls the server, such as checking whether a username exists, and returns an observable of errors. Debounce the input before the call, cancel stale checks with `switchMap`, and show a pending state. Run the final check again on submit, because the async result can be stale.

## 79: When do you build a custom form control with ControlValueAccessor, and when with model inputs?

Use `ControlValueAccessor` when the control must plug into reactive forms, such as a custom date picker bound with `formControl`. Use `model()` or a signal input plus output when the component is used in templates and state is simple. Both approaches must handle disabled state, touched state and value changes. Pick one per design system and document it, so consumers know what to bind.

## 80: How do you implement role-based UI and route access in an admin portal?

Load the user's roles and permissions once after sign-in and store them in a session service. Use guards for route access and a permission directive or a `@if` check for buttons and menus. Build the menu from a config list where each item declares its required permission, so adding a page requires one change. Repeat the checks on the server for every action, and log denied attempts for audit.

## 81: How do you render a table with 100,000 rows in a browser?

Use virtual scrolling from the Angular CDK so only visible rows exist in the DOM. Use server-side paging and filtering when possible, so the client never loads all the rows. Keep row components OnPush with stable `track` keys, and avoid per-row pipes that do heavy work. Test with real data volumes, because a table that looks fast with 500 rows can freeze at 100,000 rows.

## 82: How do you localize dates, numbers and currency without rebuilding the app?

Use Angular's `DatePipe`, `DecimalPipe`, `CurrencyPipe`, or the `Intl` API with the user's locale. Read the locale from the session or the browser, register locale data with `registerLocaleData` when using the built-in pipes with non-default locales, and choose the currency from the account, not from the browser. For runtime language switches, pair this with a translation loader so one build serves all locales.

## 83: How do you set a Content Security Policy for an Angular app?

Serve the policy as an HTTP header from the web server or CDN. Allow only your own origin for scripts, use hashes or a nonce for any inline script, and avoid `unsafe-inline` for scripts. Angular's CSP nonce is provided through the `CSP_NONCE` token and added to the generated style and script tags that need it. Test the policy in report-only mode first, read the violation reports, and then enforce it.

## 84: How do you prevent CSRF in an Angular app that calls a cookie-based API?

Use a SameSite cookie policy (Lax or Strict for session cookies where the design allows it) and require a custom header or an anti-CSRF token on state-changing requests. Angular's `HttpClient` reads an XSRF token from a cookie named `XSRF-TOKEN` and sends it in the `X-XSRF-TOKEN` header for non-GET requests, when the request is same-origin or the URL is configured. The server must check that the header matches the cookie. Do not rely on Angular's helper alone, because the backend is the one that enforces the check.

## 85: How do you handle session timeout and logout across tabs?

Track user activity and a server-side session expiry. Show a warning before the timeout and let the user extend the session. Broadcast logout to other tabs with the `BroadcastChannel` API or a `storage` event, so every tab clears its state and redirects to sign-in. Clear in-memory state and cached data on logout, because a shared computer otherwise shows the previous user's data after navigation.

## 86: How do you set up global error handling with telemetry?

Provide a custom `ErrorHandler` with `{ provide: ErrorHandler, useClass: GlobalErrorHandler }` in the app providers. Inside it, send the error with a route name, user role and release version to the telemetry service, and show a friendly message. Also listen for unhandled promise rejections and failed chunk loads. Filter out noise, such as expected 401 responses, so the error dashboard stays useful.

## 87: How do you test components with signal inputs in zoneless mode?

Use `TestBed.configureTestingModule` with `provideZonelessChangeDetection()` if the app is zoneless, and set inputs with `fixture.componentRef.setInput('amount', 10)`, which works with `input()` signals. Call `await fixture.whenStable()` or flush the effects you need, and then check the DOM. Avoid relying on `fixture.detectChanges()` as the only trigger for updates in tests of zoneless components, because the scheduler has its own timing.

## 88: How do you write contract tests between the front end and the API?

Keep a schema or example responses for each endpoint, generated from the backend's OpenAPI document when possible. Test the API layer against those fixtures, so a changed field name fails the front-end build. Run provider verification tests on the backend side, using a tool such as Pact, so the backend team sees when the front end depends on a field they plan to remove. Contract tests catch integration breaks that unit tests with mocks miss.

## 89: How do you run end-to-end tests in CI for an Nx monorepo?

Use `nx affected -t e2e` so only the apps that depend on changed code run their end-to-end suite. Start the app in a test environment with stubbed or seeded backend data, run the browser tests in parallel shards, and keep the critical user journeys in a separate suite that runs on every merge. Use Nx's computation cache for builds, so unchanged projects are restored from cache rather than rebuilt.

## 90: How do you measure Core Web Vitals in production?

Use the `web-vitals` library or a real user monitoring (RUM) tool to record Largest Contentful Paint, Interaction to Next Paint and Cumulative Layout Shift for each route, release and device class. Send the values to a backend with the route name, so you can compare releases. Use lab tools such as Lighthouse in CI for regressions, and use real user data to judge whether users actually feel a problem.

## 91: How do you keep bundle size under control over time?

Set `budgets` in `angular.json` so the build fails or warns on growth. Run a bundle analysis tool on each release to find large dependencies, and replace heavy libraries with lighter ones or with native browser APIs where possible. Import only what you need from large libraries, use lazy routes and `@defer`, and review the initial bundle in every pull request that adds a dependency.

## 92: How do you run third-party scripts without blocking the app?

Load them after the first render with `afterNextRender`, or with a dynamic script tag that has `async` or `defer`. Wrap them in a service that exposes a typed API and handles load failure. Load analytics and chat widgets only on routes that need them. Check the CSP and privacy requirements for each script, because a script that the app loads can read everything on the page.

## 93: How does the Angular CDK help with overlays and accessibility?

The CDK provides building blocks such as the `Overlay` service for dialogs and menus, `FocusTrap` for keeping keyboard focus inside a dialog, `LiveAnnouncer` for screen reader messages, and `CdkVirtualScrollViewport` for long lists. Using them avoids writing focus management and positioning from scratch, which is error prone. Pair them with semantic HTML and tests with an accessibility checker, because the CDK does not replace correct labels and roles.

## 94: How do you split an admin portal's routes for a large menu?

Give each menu section its own lazy route with its own route file, and load the menu config as data rather than importing every page component. The shell renders the menu from permissions and the route list, so a rarely used section is not in the first bundle. Preload the sections the user is most likely to open, based on role. Keep the route names stable, because bookmarks and links depend on them.

## 95: How do you structure environment config for several deployments without rebuilding?

Build the app once and load a small runtime config file (for example `config.json`) at startup, before the router starts. Use `provideAppInitializer` or a similar startup hook to fetch it, and expose the values through an injection token. Keep secrets off the client, and set the file per environment in the deployment pipeline. This avoids separate builds per environment and makes it safe to promote the same artifact from staging to production.

## 96: How do you handle WebSocket or Server-Sent Events updates in signal state?

Open the connection in a service, receive each message, and update the matching item in the store with `patchState` or a signal `update`. Use a stable ID to find the row, and ignore messages for items that are no longer loaded. Reconnect with backoff, and after a reconnect reload the data once, because events may be missing during the gap. Close the connection when the owning service or route is destroyed.

## 97: How do you throttle high-frequency updates such as price ticks?

Do not write every tick straight into the view. Buffer updates in the store or a plain variable and flush them at a fixed interval (for example with `auditTime(100)` in an RxJS pipeline), or on each animation frame using `requestAnimationFrame`. Keep the tick value in a signal per row only where needed. The UI then updates a few times per second, which the eye can follow, while the data stays complete.

## 98: How do you keep the UI responsive while showing live price changes?

Limit the number of rows that update at once with virtual scrolling, and make only the changed cell reactive, so Angular does not re-render the whole table. Batch updates as in the previous answer, and avoid heavy computed values that depend on every tick. Measure frame times in DevTools under realistic load, because a fast demo with five rows hides problems that appear at 500 rows.

## 99: How do you handle concurrent edits to the same record?

Use optimistic concurrency. The server returns a version or an ETag with each record, and the client sends it back on save. If the version is stale, the server rejects the write with a conflict status, and the UI shows the latest data and asks the user to merge or retry. Do not silently overwrite another user's change, and do not ignore the conflict response in an interceptor.

## 100: What trade-offs come with a fully signal-based architecture compared with RxJS-heavy code?

Signals are simpler for synchronous state, derived values and template reads, and they work well with zoneless rendering and with the newer Resource API. RxJS remains the better fit for event streams that need operators such as debounce, retry, merging and cancellation over time. Most apps need both: signals for state the view reads, and observables at the edges, such as WebSockets and streams of user input. Convert between them with `toSignal` and `toObservable` at clear boundaries, and avoid converting back and forth in many places.

# Advanced Questions (101-150)

## 101: How does the Angular signal graph update, and what is a glitch-free computation?

Each signal keeps a list of consumers (computeds, effects and template reads), and each computed keeps a list of the signals it read. When a signal is written, Angular marks the dependent computeds as possibly stale, and it recomputes a value only when something reads it or an effect needs it. A glitch is when a computed shows an intermediate state, such as a total computed from a half-updated pair of values. Signals avoid glitches because a computed always reads the consistent values of its sources at the time it is evaluated.

## 102: How does zoneless change detection decide when to render?

Angular schedules a change detection pass when something marks a view dirty. The triggers are a signal read in a template changing, an input being set through the component API, an event listener in a template firing, `markForCheck` or a `resource` settling. The scheduler then checks only the views that are marked, which is why a well-designed zoneless app does much less work than one that checks the whole tree after every timer. A missed trigger shows as a stale view, so test every async path that writes to a plain field.

## 103: Why do OnPush and signals reduce work together?

OnPush limits checking to components whose inputs changed, received an event or whose signals changed. Signals limit the dirty marking to the exact views that read the changed value, so a change in one row does not mark the whole list. Together, a change in a deep component updates only the components on its read path, and the rest of the tree is skipped. The gain depends on keeping inputs immutable and avoiding reads of broad objects that change on every tick.

## 104: How does the injector hierarchy resolve a token, and what can go wrong with the wrong scope?

Lookup starts at the element injector of the component that asked and walks up through its parent elements, then to the route injector of the active route, and then to the environment injector at the root. The first provider found wins. A wrong scope causes two classic failures. A root service that holds per-screen data leaks state between visits and keeps old objects in memory. A route-level provider created twice (for example in a parent and a child route) gives two instances, and components then see different data depending on where they sit. Verify the scope by logging instance IDs during development.

## 105: How do you prevent memory leaks in a long-lived single-page app?

Leaks come from subscriptions that never close, event listeners and timers not removed, effects or observables that keep references to destroyed components, and caches that grow without limit. Use `takeUntilDestroyed()` or `async` pipes so subscriptions end with the component, remove DOM listeners in `DestroyRef.onDestroy`, cap caches with a size limit or time-to-live, and clean up WebSocket connections when the route leaves. Check with the heap snapshot tool in the browser, comparing heap size after opening and closing the same screen several times.

## 106: How does hydration work internally, and what causes hydration mismatches?

During SSR, Angular serializes the app's state and marks the DOM nodes it created. On the client, hydration walks the existing DOM, reuses those nodes and attaches listeners, instead of creating new ones. A mismatch happens when the client's view tree does not match the server HTML, for example a `Date.now()` value rendered in both places, a `localStorage` read that differs between server and browser, a browser-only extension that inserts nodes, or an invalid HTML structure that the browser rewrites. Angular reports mismatches in development, and the fix is to make the render deterministic or to move the browser-only part into an `afterNextRender` hook.

## 107: How do you design incremental hydration for a product catalog page?

Render the product grid as static HTML from the server, because it is the content search engines need. Mark the add-to-cart buttons and the filter panel with `@defer (on interaction)` or `@defer (on viewport)` blocks so their code and state are hydrated only when used. The image gallery can wait for `on idle`. This keeps the Time to Interactive low on mobile, while the page still works for indexing. Test that keyboard users can reach the deferred controls, because an element that has not hydrated may not respond until its trigger fires.

## 108: How do you design an SSR cache, and what must never be cached?

Cache public, non-personalized HTML and API responses at the CDN or the server, keyed by route, locale and a version of the release. Set a short time-to-live for prices and stock and a longer one for static content, and invalidate on publish. Never cache responses that include user data, session information or a cookie-dependent view, and set `Cache-Control: private` for those. Also make sure a cached page does not carry a previous user's state into the HTML that the server sends.

## 109: How do you choose the rendering strategy per route?

Make the decision per route, not per app. Use prerendering for stable public pages, SSR for public pages whose data changes often and needs to be indexed, and client-only rendering for authenticated screens where the server cannot know the data. Decide by three questions: does the page need search engine indexing, is the content the same for every user, and how fast must it change. Record the choice in the route config, so the build, the server and the CDN follow the same rule.

## 110: How do you scale a front-end architecture across 50 teams in one monorepo?

Organize the workspace by domain, with each team owning a set of projects and tags that express its scope and layer. Enforce module boundaries in lint so teams cannot import each other's internals. Use `nx affected` and remote caching in CI so a change runs only the tests and builds it can affect, and keep build times flat as the repo grows. Publish a platform team's shared libraries with a clear versioning policy, and keep app shells thin, so most work happens inside a bounded area.

## 111: How do you use CODEOWNERS and module boundaries together?

CODEOWNERS assigns review responsibility for paths in the repo, so a change to the orders library requires the orders team to approve it. Module boundaries enforce what code may depend on what. Together they cover two different risks: ownership (who must agree) and architecture (what is allowed). Keep the owner map in step with the Nx project tags, so a team that owns a library also owns the tag rules that apply to it.

## 112: How do you share dependencies in a Native Federation setup and avoid duplicate copies of Angular?

Declare shared packages such as `@angular/core`, `@angular/common` and the router as shared in the federation config, with matching versions or compatible ranges. The shell and each remote then negotiate one copy at runtime, and the loader rejects a remote that needs an incompatible major version. Duplicate copies cause errors such as two injection contexts or two router instances, and they double the download. Keep every app on the same Angular major, and test the combined build in CI before any remote is deployed.

## 113: What version skew problems arise with micro-frontends, and how do you handle them?

Skew happens when the shell and a remote are built from different versions of a shared library, or when a remote expects a route, event or API shape that the shell no longer provides. Handle it with versioned contracts for shared events and routes, backward-compatible changes (add fields, do not rename them), and a deprecation window before removal. Run contract tests between the shell and each remote in CI, and keep a list of which remote version is live in each environment so incidents are easy to trace.

## 114: How do you design a runtime config and feature flag system that avoids rebuilds?

Load one config file at startup, which contains the endpoints, the feature flags and the environment name. Expose the flags through a typed service, and read them in guards and `@if` blocks, not in many scattered places. Store the flags in a central system that supports per-user targeting and gradual rollout, and cache them for the session. Treat the client flags as a UX switch, and enforce any security-relevant rule on the server, because the client config can be changed.

## 115: How do you protect a banking dashboard from data leakage across tenants in the browser?

The browser must never be the enforcement point for tenant isolation. The backend filters every query by tenant and user identity from the verified token. In the client, avoid caching data across sessions, clear stores on logout and on tenant switch, and key any cache by tenant and user. Do not put other tenants' IDs or aggregates in the bundle or in global state. Review any shared component that caches results, because a bug there can show one customer's balance to another.

## 116: What must never live in the browser, and how do you design around it?

Client secrets, API keys with write access, private signing keys, database credentials and any value that grants access beyond the signed-in user must stay on the server. Anything in the bundle or in `localStorage` is public. Design around it with a backend-for-frontend or a token exchange on the server, so the browser holds only a short-lived, scoped token, and the server calls third-party services with the secret. A public key or a publishable client ID is fine to ship.

## 117: How do you prevent clickjacking and set security headers for an Angular SPA?

Send `Content-Security-Policy` with `frame-ancestors 'none'` (or a short list of trusted parents) to block embedding in other sites. Add `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, a `Referrer-Policy`, and a restrictive `Permissions-Policy`. Set these at the CDN or the web server, because the single-page app itself cannot reliably set headers for its own document. Check the result with a scanner in CI, so a deployment that drops a header fails.

## 118: What are the trade-offs between storing tokens in memory, web storage and HttpOnly cookies?

Memory is the safest against script theft but is lost on reload, so the app must refresh tokens silently at startup. Web storage survives reloads, but any script on the page, including a compromised third-party script, can read the token. HttpOnly cookies cannot be read by JavaScript, which reduces token theft, but they bring CSRF concerns, so they need SameSite settings and an anti-CSRF check. Many banking apps pick HttpOnly cookies behind a backend-for-frontend, and they combine that with a strict CSP.

## 119: How do you design a backend-for-frontend (BFF) for an Angular app?

A BFF is a small server owned by the front-end team that sits between the Angular app and the domain services. It handles the login flow and token storage, aggregates several backend calls into one screen-shaped response, hides internal URLs, and enforces per-screen rules. The browser talks only to the BFF through same-site cookies. The cost is an extra service to operate, so it fits teams where the security or aggregation needs are real, not simple apps with one API.

## 120: How do you design an offline-first Angular app with a service worker?

Angular's service worker (`@angular/service-worker`) caches the app shell and assets, so the app loads offline. For data, define a cache strategy per endpoint: network first for fresh-sensitive data, cache first for reference data, and a local store such as IndexedDB for user edits. Queue writes locally when offline and replay them in order when the connection returns, with idempotency keys so a retry does not duplicate them. Show the user the sync state, and resolve conflicts on the server with a version check.

## 121: How would you design a real-time trading dashboard with a throttled update pipeline?

The market data source pushes ticks over a WebSocket into a single service. The service batches ticks into frames, for example every 100 to 250 milliseconds, and writes them to a store keyed by instrument. Each row subscribes only to its own instrument signal, the table uses virtual scrolling and OnPush, and charts update on the same frame schedule. Keep the sort and filter order stable for the user while values change, and cap the total number of subscriptions the client opens.

## 122: How do you keep the UI at a smooth frame rate under heavy live updates?

Keep the per-tick work small: write the raw value, avoid creating new objects per tick, and do not run sorting on every update. Move expensive derived values, such as sorted lists, to a throttled computed that runs at the batch rate. Use `requestAnimationFrame` to schedule visual updates, and profile with the Performance panel to find long tasks. Off-load heavy calculations, such as risk, to a Web Worker when profiling shows they block the main thread.

## 123: How do you design for partial API outages on a dashboard?

Treat each widget as its own data source with its own loading, error and empty states. Use `@defer` blocks or separate resources, so a failing service shows a clear message in one tile while the other tiles keep working. Set request timeouts, and avoid putting every call in one `forkJoin` that fails as a whole. Show the last known good value with its timestamp, so users know the data may be stale.

## 124: How do you design circuit breakers and graceful degradation in the front end?

Track recent failures per endpoint in the API layer. When the failure rate passes a threshold, open the circuit: stop calling the endpoint for a cool-down period, return a fallback (cached data or a disabled feature), and show a banner. After the cool-down, let a few trial requests through and close the circuit when they succeed. Keep the threshold simple and log every open and close event, because a breaker that opens silently hides outages from the team.

## 125: How do you design observability across micro-frontends?

Give every request a correlation ID generated in the shell or the first interceptor, and pass it through to the backend, so one user action can be traced across remotes and services. Tag every log, error and performance metric with the app name, the remote version and the route. Use a shared telemetry library so each team sends data in the same format. Set alerts on error rate and Core Web Vitals per remote, so the owning team is notified about its own regressions.

## 126: How do you run zero-downtime deploys for an SPA and its micro-frontends?

Use immutable, hashed asset files and keep old versions available until users have finished their sessions. Deploy the remotes first, and make the shell load the remote versions from a config that points to the new URL only after the files are live. Keep backward-compatible contracts for at least one release, and roll back by repointing the config, not by rebuilding. Monitor the error rate during the rollout and stop it when the rate rises.

## 127: What causes a ChunkLoadError after a deploy, and how do you handle it?

When the user has an old version of the app open, the lazy chunk names it asks for may no longer exist on the server, because the new deploy replaced the hashed files. The router then fails to load the chunk with a `ChunkLoadError`. Handle it by keeping old chunk files on the CDN for a while, by listening for the router's navigation error and reloading the page once, and by showing a "new version available" message. Do not reload in a loop, and log the error with the route name so the team sees how often it happens.

## 128: How do you design an audit trail for user actions in the front end?

Record actions that change money, permissions or personal data, together with the user, time, screen, before and after values, and a request ID. Send the events to the backend, where they are stored in an append-only log, because the browser cannot be trusted to keep an audit record. In the client, use a single function to emit events, so no screen logs in a different format. Mask sensitive values before sending, and never store full card numbers or tokens in the log.

## 129: How do you keep state in sync across browser tabs and windows?

Use `BroadcastChannel` for messages between tabs on the same origin, or the `storage` event for simple values. Send typed events such as `session:logout` or `cart:updated`, and have each tab update its own store when it receives one. Avoid sending full state objects, because that causes loops and large payloads. For critical data, each tab should still confirm with the server before a write, so a stale tab cannot overwrite newer data.

## 130: How do you design an admin portal where menus and routes respect permissions, but the server is the real control?

Build the menu and routes from a permission map that the server returns, and hide anything the user cannot use. Protect each route with a guard, and show a clear "no access" screen. Then assume the client can be bypassed: each API endpoint checks the permission again, returns 403 for denied actions, and writes an audit log entry. Test the server rules with the permission matrix, because the front end only mirrors them.

## 131: Scenario: design an Angular banking dashboard. What are the main decisions?

Start with the user journeys: account overview, transactions, transfers and alerts. Decide the rendering model (authenticated client-only, with a light public login page), the auth flow (a backend-for-frontend holding tokens in HttpOnly cookies), and the state model (one store per account area, with the server as the source of truth). Split the app into feature areas with lazy routes, and keep the transfer flow as its own route with strict validation and idempotency keys. Add audit logging, a strict CSP, session timeout, and per-widget error handling. Plan the test pyramid with end-to-end tests for sign-in and transfers, and make performance budgets part of the build.

## 132: Scenario: design an admin portal with about 200 internal tools and per-tenant theming.

Use one shell that owns layout, navigation, auth and theming, and load each tool as a lazy route or a remote. Keep the tools in a catalog that the server filters by the user's permissions. Theme with design tokens (CSS custom properties) set from a tenant config loaded at startup, so the same build serves every tenant. Give each tool an owner and a lint-enforced boundary, and cap the shared dependencies so the shell stays small. Track page load and error rates per tool, so the platform team can spot slow tools early.

## 133: Scenario: design a large data grid with server-side paging, sorting and filtering.

Hold the query (page, sort, filters) in one signal object, and derive the request from it with `httpResource` or `resource`, so a change in any part cancels the older request. Keep the page data in the store and show the previous page while the next one loads, so the grid does not flash. Use a stable row key from the server, virtual scrolling for long pages, and a server-side total count. Persist the query in the URL with the router, so a shared link opens the same view.

## 134: Scenario: design a checkout flow that survives a refresh and a failed payment.

Save the cart and the checkout state on the server, keyed by the cart ID, and store only the cart ID in the URL or session storage. After a refresh, reload the state from the server, not from memory. For payment, create an order with an idempotency key before the payment call, and handle the outcomes separately: success, decline (let the user retry with the same order), and unknown (poll the order status before any retry, so the user is not charged twice). Keep the payment fields inside the provider's hosted form, so card data never touches the Angular app.

## 135: How do you keep a Signal Forms form with hundreds of fields responsive?

Split the model into groups, and render each group in its own component with OnPush, so one field's change does not re-check the whole form. Keep validation rules cheap and avoid async validators on every keystroke. Use `@defer` for sections the user reaches late, such as an advanced panel. Measure the number of re-renders with Angular DevTools while typing, and watch for computed values that recalculate the entire model on each change.

## 136: How do you design i18n for a product with 20 languages and lazy translations?

Choose a runtime loader that fetches one locale file per language on demand, keyed by feature, so a language switch does not load every string. Keep translation keys namespaced by feature, and enforce them with a lint or a build check that finds missing keys. Use the translation service for every user-facing string, including error messages from the API, which should carry codes instead of text. Pseudo-localize in tests, so layout breaks show up before translators finish.

## 137: How do you handle right-to-left languages and locale-specific layout at scale?

Set the `dir` attribute on the root element from the active locale, and use logical CSS properties (`margin-inline-start`, `padding-inline-end`) instead of left and right. Mirror icons that imply direction, but not logos or numbers. Test the layouts in both directions with automated screenshots. Keep the locale switch in one place, so a new language does not require changes across many components.

## 138: How do you treat accessibility as an architectural concern?

Accessibility affects the design system, routing and the testing strategy. Build accessible primitives once in the design system, with labels, roles, keyboard support and focus styles. On route changes, move focus to the new page heading and announce the change with `LiveAnnouncer`. Run an accessibility linter and automated checks in CI, and reserve manual testing with screen readers for critical journeys. Make accessibility part of the definition of done, so it is not a late fix.

## 139: How do you migrate a large app from NgModules to standalone components and from decorators to signals?

Use the Angular CLI schematics for each step, and migrate one feature at a time, starting with leaf components that have few dependents. Run both forms of the code in the same app, because Angular supports a mix. Update the tests in the same pull request, and keep each migration in a separate commit so a regression is easy to revert. Finish with a lint rule that blocks the old patterns in new code, so the migration does not reverse itself.

## 140: How do you plan an Angular major version upgrade in a large monorepo?

Read the update guide for each major version and use `ng update` one major at a time, rather than jumping several versions. Upgrade a branch first, run all tests and the end-to-end suite, and check the deprecated APIs the update reports. Update the shared libraries (Nx, Angular Material or CDK, and third-party packages) to compatible versions in the same window. Keep the upgrade in a short-lived branch, and ship it to staging for a few days before production.

## 141: How do you manage the risk of experimental Angular APIs in production code?

Check the stability status of each API in the version you use, and prefer stable APIs in shared libraries. Wrap any experimental API behind a small internal interface, so a change in the framework touches one file. Pin the Angular version and test upgrades in a branch before adopting a patch. Write a short note in the codebase listing the experimental APIs in use and the reason for each, so the team knows what to review on each upgrade.

## 142: How do you add performance regression tests to CI?

Run a Lighthouse CI job on a fixed set of key routes with a stable test environment, and fail the build when a score or a metric crosses an agreed threshold. Combine it with bundle size budgets and a test that counts the number of rendered rows or re-renders for key screens. Keep the thresholds slightly above the current values to allow noise, and tighten them over time. Store the results per commit, so a regression can be traced to a merge.

## 143: How would you diagnose a memory leak that appears only after hours of use?

Reproduce it with a scripted user session that opens and closes the same screens many times, and record heap snapshots after each cycle. Compare the snapshots to find detached DOM nodes and objects whose count grows. Look for subscriptions, event listeners, timers and caches that keep references to closed screens. Fix the root cause, then confirm the heap stays flat over a longer run, because a short test often hides slow leaks.

## 144: How do you design cache invalidation for a resource-backed dashboard?

Give each cached resource a key that includes the user, tenant and query parameters. Invalidate by event: when a write succeeds, clear the keys that depend on it, instead of waiting for a timeout. Use a short time-to-live for data that other users can change, and let the user refresh manually. For shared views, use a server push (WebSocket or SSE) to mark keys as stale, so every open tab updates.

## 145: How do you design pagination and infinite scroll that survive navigating back?

Store the list position, the page cursor and the scroll offset in the store or the URL, so that returning from a detail page restores the same place. Use cursor-based pagination when the data changes often, because offsets skip or repeat rows. Keep the loaded pages in memory for the session, and restore scroll after the content renders. Test the back button explicitly, because it is the most common complaint about infinite lists.

## 146: How do you design the API client layer for REST and GraphQL in one Angular app?

Keep a single transport boundary: one HTTP service with interceptors for auth and errors, and a thin adapter per protocol, one for REST and one for GraphQL. Feature code calls domain methods and gets domain models, not raw responses. Generate the GraphQL types from the schema, and keep cache rules close to the adapter, so each protocol's caching behavior is explicit. Two protocols in one app are workable, but each one adds a set of rules to maintain, so choose one per area when possible.

## 147: Scenario: a micro-frontend release breaks the shared design system. How do you contain it?

First, roll back the affected remote or pin the design system version in the shell, so users recover quickly. Then find the change: the design system release notes, the version list of each remote, and the visual regression results. Contain future breaks with version ranges that are tested together in CI, a visual regression suite run against every remote, and a release channel where new design system versions go to one canary remote first. Assign an owner to the design system's public API, and treat breaking changes like a breaking API change with a deprecation window.

## 148: How would you design a plugin system for an enterprise Angular platform?

Define a stable plugin contract: an interface for the extension point, typed inputs and outputs, and a manifest that declares the plugin's routes, permissions and version. Load plugins as lazy remotes or lazy routes, and register them through an injection token that the platform reads at startup. Give each plugin a scoped injector with only the services its contract allows, and run its code under the same permission checks as built-in screens. Version the contract carefully, because every plugin depends on it.

## 149: How do you decide between Module Federation and Native Federation for a new platform?

Both let separately built apps share code at runtime. Webpack Module Federation has a long track record and a large ecosystem, and it fits teams already on webpack. Native Federation uses browser ES modules and import maps and works with the Angular CLI's esbuild-based builds, and it suits teams on current Angular tooling. Check the current status of each option against your Angular version, the build tool you use, and the support you need from the community or your platform team, then run a short spike that loads a real remote before you commit.

## 150: Scenario: design the audit and approval workflow for large financial transactions in an Angular app.

Model the workflow as a state machine in the backend: draft, submitted, approved, rejected and executed, with each transition recorded in an append-only log. The Angular app shows the current state and only the actions the user may take, based on role and limits, and the server enforces the same rules on each transition. Use an idempotency key for the final execution step, so a retry cannot pay twice. Show the approver the full context (amounts, beneficiary, history), require a second factor for high-value approvals, and send notifications on each change. Test the workflow with a state-transition test suite, because a missed transition in the client usually means a missed check on the server too.
