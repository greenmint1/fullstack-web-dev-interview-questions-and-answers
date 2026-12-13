# System Design with React Interview Questions and Answers

_Last updated: December 13, 2026_

This file has 150 questions on designing large front-end applications with React: 50 easy, 50 moderate and 50 advanced. The easy questions cover core design concepts, the moderate ones cover practical patterns and trade-offs, and the advanced ones cover scale, failure modes, security and "design X" scenarios. The answers target React 19.3 (the latest stable release at the time of writing) and the React Compiler 1.0. Where Server Components need a framework, examples use Next.js App Router.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What does system design with React cover that a basic React tutorial does not?](#1-what-does-system-design-with-react-cover-that-a-basic-react-tutorial-does-not)
- [2: What is component composition and why does it matter in a large React app?](#2-what-is-component-composition-and-why-does-it-matter-in-a-large-react-app)
- [3: What is the difference between presentational and container components, and is the split still useful?](#3-what-is-the-difference-between-presentational-and-container-components-and-is-the-split-still-useful)
- [4: How do you decide where a component's state should live?](#4-how-do-you-decide-where-a-components-state-should-live)
- [5: What is lifting state up, and when does it stop scaling?](#5-what-is-lifting-state-up-and-when-does-it-stop-scaling)
- [6: When should you use useState and when should you use useReducer?](#6-when-should-you-use-usestate-and-when-should-you-use-usereducer)
- [7: What is prop drilling and how do you reduce it without overusing context?](#7-what-is-prop-drilling-and-how-do-you-reduce-it-without-overusing-context)
- [8: How does React Context work, and what are its scaling limits?](#8-how-does-react-context-work-and-what-are-its-scaling-limits)
- [9: What is server state and how does it differ from client state?](#9-what-is-server-state-and-how-does-it-differ-from-client-state)
- [10: What is URL state and why should filters and pagination often live in the URL?](#10-what-is-url-state-and-why-should-filters-and-pagination-often-live-in-the-url)
- [11: What is a feature-based folder structure and how does it differ from a type-based one?](#11-what-is-a-feature-based-folder-structure-and-how-does-it-differ-from-a-type-based-one)
- [12: What is a barrel file and what problems can it cause in a large app?](#12-what-is-a-barrel-file-and-what-problems-can-it-cause-in-a-large-app)
- [13: What are the differences between CSR, SSR and SSG?](#13-what-are-the-differences-between-csr-ssr-and-ssg)
- [14: What is hydration and what does it cost?](#14-what-is-hydration-and-what-does-it-cost)
- [15: What is a Server Component and what can it do that a Client Component cannot?](#15-what-is-a-server-component-and-what-can-it-do-that-a-client-component-cannot)
- [16: What does the use client directive mark, and where should the boundary go?](#16-what-does-the-use-client-directive-mark-and-where-should-the-boundary-go)
- [17: What is Suspense and what does it let you show while data loads?](#17-what-is-suspense-and-what-does-it-let-you-show-while-data-loads)
- [18: What is an error boundary and what does it catch and not catch?](#18-what-is-an-error-boundary-and-what-does-it-catch-and-not-catch)
- [19: What is React's rendering model and what is reconciliation?](#19-what-is-reacts-rendering-model-and-what-is-reconciliation)
- [20: What does a key do in a list, and what breaks when keys are unstable?](#20-what-does-a-key-do-in-a-list-and-what-breaks-when-keys-are-unstable)
- [21: When does a component re-render?](#21-when-does-a-component-re-render)
- [22: What do useMemo and useCallback do, and when are they worth it?](#22-what-do-usememo-and-usecallback-do-and-when-are-they-worth-it)
- [23: What is the React Compiler and what does it automate?](#23-what-is-the-react-compiler-and-what-does-it-automate)
- [24: What is list virtualization and when do you need it?](#24-what-is-list-virtualization-and-when-do-you-need-it)
- [25: What is code splitting in React and how is it done?](#25-what-is-code-splitting-in-react-and-how-is-it-done)
- [26: What is a request waterfall and why is it slow?](#26-what-is-a-request-waterfall-and-why-is-it-slow)
- [27: What is the difference between controlled and uncontrolled inputs?](#27-what-is-the-difference-between-controlled-and-uncontrolled-inputs)
- [28: Why does accessibility matter in system design?](#28-why-does-accessibility-matter-in-system-design)
- [29: Why use semantic HTML before ARIA attributes?](#29-why-use-semantic-html-before-aria-attributes)
- [30: What is the difference between i18n and l10n?](#30-what-is-the-difference-between-i18n-and-l10n)
- [31: How does client-side routing differ from server routing?](#31-how-does-client-side-routing-differ-from-server-routing)
- [32: What are nested layout routes?](#32-what-are-nested-layout-routes)
- [33: Why do teams use a monorepo for React apps?](#33-why-do-teams-use-a-monorepo-for-react-apps)
- [34: What is the difference between a design system and a component library?](#34-what-is-the-difference-between-a-design-system-and-a-component-library)
- [35: What are the unit, integration and end-to-end tests in a React app?](#35-what-are-the-unit-integration-and-end-to-end-tests-in-a-react-app)
- [36: What does React Testing Library encourage you to test?](#36-what-does-react-testing-library-encourage-you-to-test)
- [37: What is stale-while-revalidate?](#37-what-is-stale-while-revalidate)
- [38: What is optimistic UI?](#38-what-is-optimistic-ui)
- [39: What does startTransition do?](#39-what-does-starttransition-do)
- [40: How does useDeferredValue differ from debouncing?](#40-how-does-usedeferredvalue-differ-from-debouncing)
- [41: What is a render prop and is it still needed?](#41-what-is-a-render-prop-and-is-it-still-needed)
- [42: How do custom hooks act as a system boundary?](#42-how-do-custom-hooks-act-as-a-system-boundary)
- [43: What is the difference between a single-page app and a multi-page app?](#43-what-is-the-difference-between-a-single-page-app-and-a-multi-page-app)
- [44: What are Core Web Vitals and why do they matter for React apps?](#44-what-are-core-web-vitals-and-why-do-they-matter-for-react-apps)
- [45: What usually contributes most to bundle size in a React app?](#45-what-usually-contributes-most-to-bundle-size-in-a-react-app)
- [46: What is a Server Action?](#46-what-is-a-server-action)
- [47: What is a state machine and when does it help in a React app?](#47-what-is-a-state-machine-and-when-does-it-help-in-a-react-app)
- [48: What does the React DevTools Profiler show?](#48-what-does-the-react-devtools-profiler-show)
- [49: How do you keep secrets out of the client bundle?](#49-how-do-you-keep-secrets-out-of-the-client-bundle)
- [50: What does the use function do in React 19?](#50-what-does-the-use-function-do-in-react-19)

### Moderate Questions (51-100)

- [51: How do you choose between TanStack Query, SWR and a hand-written fetch layer?](#51-how-do-you-choose-between-tanstack-query-swr-and-a-hand-written-fetch-layer)
- [52: How do you avoid request waterfalls in a React app?](#52-how-do-you-avoid-request-waterfalls-in-a-react-app)
- [53: How do you design a cache key scheme for server state?](#53-how-do-you-design-a-cache-key-scheme-for-server-state)
- [54: How do you invalidate cached data after a mutation?](#54-how-do-you-invalidate-cached-data-after-a-mutation)
- [55: How do you handle race conditions when requests overlap?](#55-how-do-you-handle-race-conditions-when-requests-overlap)
- [56: How do you implement pagination: offset, cursor or infinite query?](#56-how-do-you-implement-pagination-offset-cursor-or-infinite-query)
- [57: When is a global store like Zustand, Redux Toolkit or Jotai justified?](#57-when-is-a-global-store-like-zustand-redux-toolkit-or-jotai-justified)
- [58: How do you split a store to avoid unnecessary re-renders?](#58-how-do-you-split-a-store-to-avoid-unnecessary-re-renders)
- [59: What are the trade-offs of context for frequently updating values?](#59-what-are-the-trade-offs-of-context-for-frequently-updating-values)
- [60: How does useSyncExternalStore work?](#60-how-does-usesyncexternalstore-work)
- [61: How do you structure a form with many fields?](#61-how-do-you-structure-a-form-with-many-fields)
- [62: How do you use Server Actions with useActionState and useFormStatus?](#62-how-do-you-use-server-actions-with-useactionstate-and-useformstatus)
- [63: How does useOptimistic work and how do you roll back a failed update?](#63-how-does-useoptimistic-work-and-how-do-you-roll-back-a-failed-update)
- [64: How do you design a multi-step wizard that keeps state across steps?](#64-how-do-you-design-a-multi-step-wizard-that-keeps-state-across-steps)
- [65: How do you set up error boundaries across an app?](#65-how-do-you-set-up-error-boundaries-across-an-app)
- [66: How do you choose the granularity of Suspense boundaries?](#66-how-do-you-choose-the-granularity-of-suspense-boundaries)
- [67: How does streaming server rendering work in React?](#67-how-does-streaming-server-rendering-work-in-react)
- [68: What are progressive hydration and selective hydration?](#68-what-are-progressive-hydration-and-selective-hydration)
- [69: How do you use the App Router's data fetching in Server Components?](#69-how-do-you-use-the-app-routers-data-fetching-in-server-components)
- [70: How do you decide between SSR, SSG, ISR and CSR for a page?](#70-how-do-you-decide-between-ssr-ssg-isr-and-csr-for-a-page)
- [71: How do you cache an SSR React app at the CDN?](#71-how-do-you-cache-an-ssr-react-app-at-the-cdn)
- [72: How do you debug a hydration mismatch?](#72-how-do-you-debug-a-hydration-mismatch)
- [73: How do you debug an unnecessary re-render?](#73-how-do-you-debug-an-unnecessary-re-render)
- [74: How do you implement virtualization with TanStack Virtual?](#74-how-do-you-implement-virtualization-with-tanstack-virtual)
- [75: How do you memoize list items and when does it help?](#75-how-do-you-memoize-list-items-and-when-does-it-help)
- [76: How does the React Compiler change the way you write memoization?](#76-how-does-the-react-compiler-change-the-way-you-write-memoization)
- [77: How do you manage focus in a modal dialog?](#77-how-do-you-manage-focus-in-a-modal-dialog)
- [78: How do you build an accessible combobox for autocomplete?](#78-how-do-you-build-an-accessible-combobox-for-autocomplete)
- [79: How do you build an accessible sortable data table?](#79-how-do-you-build-an-accessible-sortable-data-table)
- [80: How do you announce async updates to screen reader users?](#80-how-do-you-announce-async-updates-to-screen-reader-users)
- [81: How do you organize translations and locale-based routing?](#81-how-do-you-organize-translations-and-locale-based-routing)
- [82: How do you handle pluralization, dates and numbers in i18n?](#82-how-do-you-handle-pluralization-dates-and-numbers-in-i18n)
- [83: How do you design route-based code splitting with prefetching?](#83-how-do-you-design-route-based-code-splitting-with-prefetching)
- [84: How do you structure nested layouts and route-level loaders?](#84-how-do-you-structure-nested-layouts-and-route-level-loaders)
- [85: How do you handle authentication in a React app?](#85-how-do-you-handle-authentication-in-a-react-app)
- [86: How do you set up a monorepo with shared UI packages and apps?](#86-how-do-you-set-up-a-monorepo-with-shared-ui-packages-and-apps)
- [87: How do you enforce module boundaries between features?](#87-how-do-you-enforce-module-boundaries-between-features)
- [88: How do you test components that fetch data?](#88-how-do-you-test-components-that-fetch-data)
- [89: How do you test Server Components and Server Actions?](#89-how-do-you-test-server-components-and-server-actions)
- [90: How do you set up a testing pyramid for a design system?](#90-how-do-you-set-up-a-testing-pyramid-for-a-design-system)
- [91: How do you version and publish a shared component library?](#91-how-do-you-version-and-publish-a-shared-component-library)
- [92: How do you handle feature flags in a React app?](#92-how-do-you-handle-feature-flags-in-a-react-app)
- [93: How do you handle real-time updates over WebSockets or SSE in React?](#93-how-do-you-handle-real-time-updates-over-websockets-or-sse-in-react)
- [94: How do you build a debounced search input without stale results?](#94-how-do-you-build-a-debounced-search-input-without-stale-results)
- [95: How do you monitor real user performance in a production React app?](#95-how-do-you-monitor-real-user-performance-in-a-production-react-app)
- [96: How do you report client-side errors in production?](#96-how-do-you-report-client-side-errors-in-production)
- [97: How do you handle large file uploads with progress in React?](#97-how-do-you-handle-large-file-uploads-with-progress-in-react)
- [98: When is the reducer and context pattern enough for a complex subtree?](#98-when-is-the-reducer-and-context-pattern-enough-for-a-complex-subtree)
- [99: How does the Activity component help keep UI state across navigation?](#99-how-does-the-activity-component-help-keep-ui-state-across-navigation)
- [100: How do you decide between client-side and server-side rendering for a dashboard behind login?](#100-how-do-you-decide-between-client-side-and-server-side-rendering-for-a-dashboard-behind-login)

### Advanced Questions (101-150)

- [101: How does concurrent rendering work, and what does interruptible rendering mean?](#101-how-does-concurrent-rendering-work-and-what-does-interruptible-rendering-mean)
- [102: What are lanes in React's scheduler, and how do transitions get lower priority?](#102-what-are-lanes-in-reacts-scheduler-and-how-do-transitions-get-lower-priority)
- [103: How does useTransition interact with Suspense?](#103-how-does-usetransition-interact-with-suspense)
- [104: Why can concurrent rendering break code that has side effects in render, and how do you avoid it?](#104-why-can-concurrent-rendering-break-code-that-has-side-effects-in-render-and-how-do-you-avoid-it)
- [105: What is the Fiber tree, and what happens in the commit phase?](#105-what-is-the-fiber-tree-and-what-happens-in-the-commit-phase)
- [106: How do Server Components serialize their output?](#106-how-do-server-components-serialize-their-output)
- [107: What are the security risks of Server Actions and how do you secure them?](#107-what-are-the-security-risks-of-server-actions-and-how-do-you-secure-them)
- [108: How do you prevent XSS in a React app, and when does dangerouslySetInnerHTML become dangerous?](#108-how-do-you-prevent-xss-in-a-react-app-and-when-does-dangerouslysetinnerhtml-become-dangerous)
- [109: How do you handle CSRF with Server Actions and cookie-based auth?](#109-how-do-you-handle-csrf-with-server-actions-and-cookie-based-auth)
- [110: What hydration failures happen under streaming, and how do you recover?](#110-what-hydration-failures-happen-under-streaming-and-how-do-you-recover)
- [111: How do you design a streaming page so a slow component does not block the shell?](#111-how-do-you-design-a-streaming-page-so-a-slow-component-does-not-block-the-shell)
- [112: What are the trade-offs of partial prerendering?](#112-what-are-the-trade-offs-of-partial-prerendering)
- [113: How do you design caching across the browser, CDN and server for RSC responses?](#113-how-do-you-design-caching-across-the-browser-cdn-and-server-for-rsc-responses)
- [114: How do you handle stale data and consistency between browser tabs?](#114-how-do-you-handle-stale-data-and-consistency-between-browser-tabs)
- [115: How would you design a news feed with infinite scroll, virtualization and optimistic likes?](#115-how-would-you-design-a-news-feed-with-infinite-scroll-virtualization-and-optimistic-likes)
- [116: How would you design an autocomplete with keyboard navigation, caching and cancellation?](#116-how-would-you-design-an-autocomplete-with-keyboard-navigation-caching-and-cancellation)
- [117: How would you design a Kanban board with drag and drop and optimistic moves across users?](#117-how-would-you-design-a-kanban-board-with-drag-and-drop-and-optimistic-moves-across-users)
- [118: How would you design a chat UI that handles millions of messages and real-time updates?](#118-how-would-you-design-a-chat-ui-that-handles-millions-of-messages-and-real-time-updates)
- [119: How would you design a data table with millions of rows?](#119-how-would-you-design-a-data-table-with-millions-of-rows)
- [120: How would you design the front end of a collaborative text editor?](#120-how-would-you-design-the-front-end-of-a-collaborative-text-editor)
- [121: How would you design a dashboard whose widgets load and fail independently?](#121-how-would-you-design-a-dashboard-whose-widgets-load-and-fail-independently)
- [122: How would you design a checkout flow that must not double charge?](#122-how-would-you-design-a-checkout-flow-that-must-not-double-charge)
- [123: How do you reduce Total Blocking Time caused by hydration on a large page?](#123-how-do-you-reduce-total-blocking-time-caused-by-hydration-on-a-large-page)
- [124: How do you diagnose a memory leak in a long-lived single-page app?](#124-how-do-you-diagnose-a-memory-leak-in-a-long-lived-single-page-app)
- [125: How does the React Compiler's output differ from manual memoization, and what can break it?](#125-how-does-the-react-compilers-output-differ-from-manual-memoization-and-what-can-break-it)
- [126: How do you design a micro-frontend architecture with React, and what are the failure modes?](#126-how-do-you-design-a-micro-frontend-architecture-with-react-and-what-are-the-failure-modes)
- [127: How do you isolate a failing micro-frontend?](#127-how-do-you-isolate-a-failing-micro-frontend)
- [128: How do you version a design system with breaking changes across many apps?](#128-how-do-you-version-a-design-system-with-breaking-changes-across-many-apps)
- [129: How do you design a multi-tenant React app with per-tenant theming and features?](#129-how-do-you-design-a-multi-tenant-react-app-with-per-tenant-theming-and-features)
- [130: How do you build an offline-first React app with a service worker and local storage?](#130-how-do-you-build-an-offline-first-react-app-with-a-service-worker-and-local-storage)
- [131: How do you handle time zones and locale formatting in a global scheduling UI?](#131-how-do-you-handle-time-zones-and-locale-formatting-in-a-global-scheduling-ui)
- [132: How do you design a component API that is hard to misuse?](#132-how-do-you-design-a-component-api-that-is-hard-to-misuse)
- [133: What is the compound component pattern and when is it better than props?](#133-what-is-the-compound-component-pattern-and-when-is-it-better-than-props)
- [134: What are headless components and how do they fit in a design system?](#134-what-are-headless-components-and-how-do-they-fit-in-a-design-system)
- [135: How do you handle accessibility at scale?](#135-how-do-you-handle-accessibility-at-scale)
- [136: How do you set up error reporting and source maps for production React?](#136-how-do-you-set-up-error-reporting-and-source-maps-for-production-react)
- [137: How do you protect a React app against supply chain risks?](#137-how-do-you-protect-a-react-app-against-supply-chain-risks)
- [138: How do you handle environment config and secrets across build time and runtime?](#138-how-do-you-handle-environment-config-and-secrets-across-build-time-and-runtime)
- [139: How do you roll out a major React upgrade across a large monorepo?](#139-how-do-you-roll-out-a-major-react-upgrade-across-a-large-monorepo)
- [140: How do you migrate a large class-based or Redux-heavy app incrementally?](#140-how-do-you-migrate-a-large-class-based-or-redux-heavy-app-incrementally)
- [141: How do you measure the cost of a render-heavy page and set budgets in CI?](#141-how-do-you-measure-the-cost-of-a-render-heavy-page-and-set-budgets-in-ci)
- [142: How do you handle a very large form without re-rendering everything?](#142-how-do-you-handle-a-very-large-form-without-re-rendering-everything)
- [143: How do you design a notification system's UI with priorities and deduplication?](#143-how-do-you-design-a-notification-systems-ui-with-priorities-and-deduplication)
- [144: How do you design permission-aware UI while keeping server authorization as the source of truth?](#144-how-do-you-design-permission-aware-ui-while-keeping-server-authorization-as-the-source-of-truth)
- [145: How do you test concurrency bugs in React, such as races, transitions and Suspense?](#145-how-do-you-test-concurrency-bugs-in-react-such-as-races-transitions-and-suspense)
- [146: What are the failure modes of optimistic updates under network partitions and retries?](#146-what-are-the-failure-modes-of-optimistic-updates-under-network-partitions-and-retries)
- [147: How do you design an offline-first app with conflict resolution?](#147-how-do-you-design-an-offline-first-app-with-conflict-resolution)
- [148: How does the View Transitions API integrate with routing, and what are the pitfalls?](#148-how-does-the-view-transitions-api-integrate-with-routing-and-what-are-the-pitfalls)
- [149: How do you scale a design-system-driven app across many teams, and what governance keeps it consistent?](#149-how-do-you-scale-a-design-system-driven-app-across-many-teams-and-what-governance-keeps-it-consistent)
- [150: How would you design the front end of a map UI with millions of markers?](#150-how-would-you-design-the-front-end-of-a-map-ui-with-millions-of-markers)

---

# Easy Questions (1-50)

## 1: What does system design with React cover that a basic React tutorial does not?

It covers how the parts of a front-end app fit together at scale: component boundaries, where state lives, how data is fetched and cached, how pages are rendered (client, server or streamed), how the code is split across teams, and how the app stays fast, accessible and testable. A tutorial teaches hooks and JSX. A system design answer explains why the code is organized a certain way, what breaks with 10 teams or millions of users, and what each choice costs.

## 2: What is component composition and why does it matter in a large React app?

Composition means building UI by nesting components and passing content in as children or as named props, instead of writing one large component controlled by many flags.

```jsx
function Card({ header, footer, children }) {
  return (
    <section className="card">
      <header>{header}</header>
      <div>{children}</div>
      <footer>{footer}</footer>
    </section>
  );
}
```

The parent controls what goes inside, so new variants do not require editing the base component. Prefer this over props such as `isCompact`, `isOutlined` and `hasIcon`, which multiply into hard-to-test combinations.

## 3: What is the difference between presentational and container components, and is the split still useful?

The classic pattern has container components that fetch data and pass it to presentational components that only render props. With hooks, the same split is usually done by moving data access into a custom hook and keeping the component focused on rendering. The mental model still helps: pure view components are easy to test and to document in a design system catalog, and a thin layer wires them to data. Do not split components only to follow the pattern.

## 4: How do you decide where a component's state should live?

Start with the smallest scope that works. Use local state for UI-only details such as an open menu. Lift state to the nearest common ancestor when siblings share it. Move it to context or a store only when many distant components need it. Server data belongs in a server-state cache, not in component state. Ask who reads the state, who writes it, how often it changes, and whether it should survive a refresh or be shareable through a link.

## 5: What is lifting state up, and when does it stop scaling?

Lifting state means moving it to the closest common parent so siblings can read it through props and callbacks. This works well for small trees. It stops scaling when the value has to pass through many layers that do not use it (prop drilling), when several unrelated areas need it, or when the parent re-renders far more often than the children need. At that point use composition, context for rarely changing values, or a store with selectors.

## 6: When should you use useState and when should you use useReducer?

Use `useState` for independent values such as a boolean or a string. Use `useReducer` when the next state depends on several fields or when many events move the state through related transitions, such as a multi-step form or a shopping cart. A reducer makes each transition explicit and testable as a pure function. The `dispatch` function has a stable identity, so it can be passed deep into the tree without causing extra re-renders.

## 7: What is prop drilling and how do you reduce it without overusing context?

Prop drilling is passing props through intermediate components that do not use them. The first fix is composition: render the consuming component higher in the tree and pass it down as `children` or as an element prop. Context works for a small set of stable values. For data that changes often and is read in many places, use a store with selectors so each component subscribes only to the slice it needs.

## 8: How does React Context work, and what are its scaling limits?

Context passes a value to a whole subtree without props. When the provider's value changes identity, every component that calls `useContext` for it re-renders, even if it reads only one field. Context has no selectors and cannot skip updates. Fixes include splitting contexts by how often they change, memoizing the provider value, and using a store with `useSyncExternalStore`. Context suits theme, locale, the current user and dependency injection.

## 9: What is server state and how does it differ from client state?

Server state is data owned by a backend that the client caches. It can go stale, is shared with other users, and needs fetching, refetching, deduplication, retries and invalidation. Client state is owned by the browser, such as an open panel, a selected tab or draft text. Putting server data into a general client store creates copies that drift out of date. Use a server-state library such as TanStack Query or SWR, or framework loaders, for server data, and `useState` or a small store for client state.

## 10: What is URL state and why should filters and pagination often live in the URL?

URL state is state stored in the path or in search parameters, such as filters, sort order, the current page or the search query. It makes views shareable, keeps the back button working, survives a refresh and lets the server render the same view. Read it through the router, for example `useSearchParams` in React Router or the `searchParams` prop in Next.js. Validate values, because users can edit them. Keep short-lived UI state, such as a hover or a tooltip, out of the URL.

## 11: What is a feature-based folder structure and how does it differ from a type-based one?

A feature-based structure groups code by business capability, so `features/cart` holds that feature's components, hooks, API calls and tests. A type-based structure groups by kind, with one `components/` folder, one `hooks/` folder and one `api/` folder for the whole app. Feature folders limit coupling and let teams own an area. Shared primitives go in a separate folder.

```text
src/
  app/            routes, providers, app shell
  features/
    cart/
      components/
      hooks/
      api.js
      index.js
    search/
  shared/
    ui/
    lib/
```

## 12: What is a barrel file and what problems can it cause in a large app?

A barrel is an `index.js` file that re-exports everything in a folder. It makes imports short, but it can hurt. Bundlers may fail to tree-shake, which pulls unused code into the bundle, and it slows builds and tests. Barrels also create circular imports between features. Import from the file that defines the export, or let a feature expose only its public API through one barrel, and enforce the boundary with a lint rule such as `import/no-restricted-paths`.

## 13: What are the differences between CSR, SSR and SSG?

With client-side rendering (CSR), the server sends a mostly empty HTML shell and the browser runs the JavaScript to build the page. With server-side rendering (SSR), the server renders HTML for each request and the client then hydrates it. With static site generation (SSG), the HTML is built ahead of time and served from a CDN. CSR is simple and cheap to host but has slow first paint and weak SEO. SSR shows content sooner but costs server time per request. SSG is fastest and cheapest but can be stale until the next build. Real apps usually mix these per route.

## 14: What is hydration and what does it cost?

Hydration is when React attaches state and event handlers to HTML that the server already rendered, instead of building the DOM again. The page looks ready before it can respond, because the JavaScript has to download and run first. If the server output and the first client render differ, React reports a mismatch. Reduce the cost with less JavaScript, Server Components, streaming and selective hydration. Calling `Date.now()` or reading `window` during render is a common cause of mismatches.

## 15: What is a Server Component and what can it do that a Client Component cannot?

A Server Component renders only on the server. It can read a database or a file directly, and its code is not sent to the browser. It cannot use state, effects, event handlers or browser APIs. React serializes its output and the client merges it into the page. Use Server Components for data-heavy, non-interactive parts of a page, and place Client Components inside them where interactivity is needed.

## 16: What does the use client directive mark, and where should the boundary go?

The `"use client"` directive at the top of a module marks that module, and every module it imports, as client code. Put the boundary at the smallest interactive component, such as a button or a dropdown, not at the page root. Otherwise a large subtree ships JavaScript to the browser. Props that cross the boundary must be serializable, so pass plain data or Server Actions, not arbitrary functions.

## 17: What is Suspense and what does it let you show while data loads?

Suspense is a boundary with a `fallback` prop. When a child suspends, React shows the fallback instead of the child. A component suspends when it reads an unresolved promise with `use()`, when a data-aware framework waits on a loader, or when lazy-loaded code is still downloading. Place boundaries near the content they cover, so independent sections can load and appear on their own schedule instead of one slow request blocking the whole page.

## 18: What is an error boundary and what does it catch and not catch?

An error boundary is a component that catches errors thrown while rendering its children. React 19 still requires a class component for this, or a library such as `react-error-boundary`, which wraps the pattern in a function-style API. It catches errors during render, in lifecycle methods and in constructors of its children. It does not catch errors in event handlers, which need `try/catch`, or in asynchronous code that is not tied to rendering. Use route-level boundaries plus boundaries around independent widgets, so one failing widget does not blank the whole page.

## 19: What is React's rendering model and what is reconciliation?

React renders by calling components to produce a new element tree. Reconciliation compares that tree with the previous one to find the smallest set of DOM changes, and the commit phase applies them. The render phase must be pure, meaning the same inputs give the same output and nothing outside is mutated. Effects and layout effects run after the commit. Element types and keys decide how nodes are matched between renders.

## 20: What does a key do in a list, and what breaks when keys are unstable?

A key tells React which item is which between renders, so it can reuse the right DOM node and its state. Use a stable ID from the data. Using the array index breaks when items are reordered, inserted or removed: input text sticks to the wrong row and animations jump. Keys generated with `Math.random()` are worse, because every render remounts every item.

## 21: When does a component re-render?

A component re-renders when its own state changes, when its parent re-renders (unless the component is memoized), or when a context value it reads changes. A re-render is cheap for small components. It becomes a problem for large subtrees or expensive calculations. Measure with the React DevTools Profiler before optimizing. A re-render does not mean the DOM changes; React commits only the nodes whose output differs.

## 22: What do useMemo and useCallback do, and when are they worth it?

`useMemo` caches a computed value between renders. `useCallback` caches a function identity. They help when a value is passed to a memoized child, used as an effect dependency, or when the calculation is expensive. They are not worth it for cheap work in small trees, because the cache itself costs memory and comparisons.

```jsx
const Chart = memo(function Chart({ points, onSelect }) {
  /* render chart */
});

function Dashboard({ rows }) {
  const [selected, setSelected] = useState(null);
  const points = useMemo(() => rows.map(toPoint), [rows]);
  const handleSelect = useCallback((id) => setSelected(id), []);
  return <Chart points={points} onSelect={handleSelect} />;
}
```

## 23: What is the React Compiler and what does it automate?

The React Compiler is a build-time tool, with version 1.0 stable since October 2025, that analyzes components and hooks and adds memoization where it is safe. Developers can write plain code and let the compiler skip unnecessary work. It works with Babel and bundlers such as Vite and Next.js. It depends on code that follows the Rules of React, such as pure render and no mutation of props or state. An ESLint plugin reports the code the compiler cannot optimize. It does not replace decisions about where state should live.

## 24: What is list virtualization and when do you need it?

Virtualization renders only the rows that are visible in the viewport, plus a small overscan, so the DOM size stays about the same no matter how long the list is. It is needed for lists of several hundred items or more, large tables and chat logs. Libraries such as TanStack Virtual and react-window handle the layout. The trade-offs are that row heights must be known or estimated, browser find-in-page stops working on unrendered rows, and the ARIA row counts must be set so screen readers still see the full size.

## 25: What is code splitting in React and how is it done?

Code splitting splits the bundle into chunks that load on demand, so users do not download code for screens they never open. Use `lazy` with a dynamic `import()` inside a `Suspense` boundary, or rely on route-level splitting in the framework.

```jsx
import { lazy, Suspense } from "react";

const Reports = lazy(() => import("./features/reports/Reports.jsx"));

export function App() {
  return (
    <Suspense fallback={<p>Loading reports</p>}>
      <Reports />
    </Suspense>
  );
}
```

Split at routes and heavy widgets such as charts or editors, not at every component. Prefetch the chunk for a likely next route, for example on link hover or when the browser is idle.

## 26: What is a request waterfall and why is it slow?

A request waterfall happens when one request must finish before the next one starts, even though they could run in parallel. For example, a page loads a user, then the user's projects, then each project's tasks. Each step adds a full network round trip. Fix it by fetching in parallel when the inputs are known, moving data requests up to route loaders or Server Components, or having the server return a combined response.

## 27: What is the difference between controlled and uncontrolled inputs?

A controlled input has its value stored in React state and updated in the `onChange` handler, so React always knows the current value. An uncontrolled input lets the DOM hold the value, and you read it when needed through a ref or `FormData`. Controlled inputs suit live validation and formatting. Uncontrolled inputs suit simple forms and large forms where re-rendering on every keystroke is wasteful.

## 28: Why does accessibility matter in system design?

Accessibility affects who can use the product and whether the product can be sold to governments and large companies, which often require WCAG conformance. It is hard to add late, because focus management, keyboard support and labels shape the component API. Designing accessible primitives once in a shared component library is far cheaper than fixing every feature later.

## 29: Why use semantic HTML before ARIA attributes?

Semantic elements such as `<button>`, `<nav>`, `<dialog>` and `<label>` bring keyboard behavior, roles and focus handling for free. ARIA only changes how assistive technology describes an element; it does not add behavior. Use `<div role="button">` only when a native element cannot be used, and then you must add keyboard handling yourself. A `<button>` is almost always the right choice.

## 30: What is the difference between i18n and l10n?

Internationalization (i18n) is the engineering work that makes an app ready for many locales: externalized strings, locale-aware date and number formatting, and layouts that handle right-to-left text. Localization (l10n) is the per-locale work of translating strings and adapting content. Engineers build the i18n system once, and translators and product teams fill in the l10n content.

## 31: How does client-side routing differ from server routing?

With client-side routing, the browser loads one app shell and the router changes the view without a full page load. The URL changes through the History API. With server routing, each URL is a separate request and the server returns a new page. Client routing is fast after the first load but needs care with SEO, scroll restoration and code splitting. Modern frameworks combine both: server rendering for the first page and client navigation after that.

## 32: What are nested layout routes?

A nested route is a route whose layout wraps child routes. For example, a dashboard layout with a sidebar and header can wrap `/dashboard/reports` and `/dashboard/settings`. The layout stays mounted while children change, so its state and scroll position survive navigation. Each level can also have its own loader and error boundary, which keeps failures contained.

## 33: Why do teams use a monorepo for React apps?

A monorepo keeps several apps and shared packages, such as a design system, utilities and a configuration package, in one repository. Changes that span packages can be made and tested in one pull request, and shared code is versioned consistently. Tools such as Turborepo, Nx and pnpm workspaces add caching and task ordering. The costs are larger CI pipelines and the need for clear ownership and module boundaries.

## 34: What is the difference between a design system and a component library?

A component library is a set of reusable components such as buttons, dialogs and tables. A design system is the larger body of work around it: design tokens (colors, spacing, typography), the components, usage guidelines, accessibility standards, documentation and a process for changing them. A library is the code. A design system is how teams agree to use the code.

## 35: What are the unit, integration and end-to-end tests in a React app?

Unit tests check one function or component in isolation, which is fast and cheap. Integration tests check several units working together, such as a form that calls a hook and renders results. End-to-end tests run the real app in a browser against a running backend, covering critical journeys like sign-in or checkout. A common balance is many unit tests, a moderate number of integration tests and a small set of end-to-end tests for the flows that matter most.

## 36: What does React Testing Library encourage you to test?

React Testing Library encourages tests that act like a user: find elements by role, label or text, interact with them, and assert on what appears on screen. It discourages tests that check internal state or implementation details, because those break on refactors without any user-visible change. Tests written this way protect behavior, which is what the system design needs to keep stable.

## 37: What is stale-while-revalidate?

Stale-while-revalidate (SWR) serves cached data immediately, even if it may be out of date, and fetches a fresh copy in the background. When the response arrives, the UI updates. It makes screens feel instant and keeps data fresh without a loading spinner on every visit. The trade-off is that users may briefly see old data, so it suits lists and profiles better than balances or stock levels. The name is also the title of the SWR library.

## 38: What is optimistic UI?

Optimistic UI shows the expected result of an action immediately, before the server confirms it. For example, a liked post shows as liked at once. If the request fails, the UI rolls back and shows an error. It makes the app feel fast on slow networks. It needs a clear rollback path and must not be used for actions where a wrong short-term display would cause harm, such as a payment.

## 39: What does startTransition do?

`startTransition` marks a state update as non-urgent. React keeps the current UI responsive while it renders the update in the background and can interrupt it if a more urgent input arrives. Typing into a field stays urgent, while filtering a large list can be a transition.

```jsx
import { startTransition, useState } from "react";

function Search({ items }) {
  const [query, setQuery] = useState("");
  const [filter, setFilter] = useState("");

  function onChange(event) {
    setQuery(event.target.value);
    startTransition(() => setFilter(event.target.value));
  }

  return <input value={query} onChange={onChange} />;
}
```

## 40: How does useDeferredValue differ from debouncing?

`useDeferredValue` gives back a value that lags behind the latest one, and React renders with the old value first, then updates when it has time. Debouncing waits for a fixed quiet period before running work, even if the machine is idle. `useDeferredValue` adapts to rendering speed and needs no timer, but it only affects rendering. Debounce is still the right choice for network requests that should not fire on every keystroke.

## 41: What is a render prop and is it still needed?

A render prop is a function prop that returns UI, so a component can share its logic while the caller decides what to render. It was a common way to share behavior before hooks. Custom hooks now cover most of those cases with less nesting. Render props still appear in some libraries, and they are useful when the rendered output needs to be decided by the caller at render time.

## 42: How do custom hooks act as a system boundary?

A custom hook wraps a piece of behavior, such as fetching a product or tracking a window's size, behind a small function API. Components call the hook and do not know whether the data comes from a cache, a store or a network call. This lets the team change the data source without touching the UI, and it makes the logic testable on its own.

## 43: What is the difference between a single-page app and a multi-page app?

A single-page app (SPA) loads one HTML document and updates the view with JavaScript as the user navigates. A multi-page app (MPA) loads a new HTML document for each page. SPAs give smooth transitions and shared state across screens, at the cost of a larger first download and more care with SEO. MPAs are simpler to cache and index but reload more. Many React apps are hybrids that render each route on the server.

## 44: What are Core Web Vitals and why do they matter for React apps?

Core Web Vitals are metrics that Google uses to measure user experience: Largest Contentful Paint (LCP) for loading speed, Interaction to Next Paint (INP) for responsiveness, and Cumulative Layout Shift (CLS) for visual stability. React apps often struggle with INP because of large JavaScript bundles and heavy re-renders, and with LCP when content waits on client-side data. Measure them with real users, not only in a lab.

## 45: What usually contributes most to bundle size in a React app?

The biggest contributors are large third-party libraries, such as charting, date and editor packages, that are imported in full, and code that is shipped to every route when it belongs to one. Duplicate versions of the same package and unused barrel exports also add weight. Tools such as `source-map-explorer` or the bundler's visualizer show which modules dominate, so the team can split, replace or lazy-load them.

## 46: What is a Server Action?

A Server Action is an async function marked with `"use server"` that runs on the server and can be called from a form or a client component. It is the mutation side of the React server model: it updates data, and the framework then refreshes the affected UI. It runs as a server endpoint, so it must validate its input and check authorization itself.

```jsx
// actions.js
"use server";

export async function createTask(formData) {
  const title = String(formData.get("title") ?? "").trim();
  if (!title) return { error: "Title is required" };
  await db.tasks.insert({ title });
  return { ok: true };
}
```

## 47: What is a state machine and when does it help in a React app?

A state machine defines a fixed set of states, the events that move between them, and what is allowed in each state. For example, a payment flow can be idle, processing, succeeded or failed, with no direct path from idle to succeeded. It helps when a flow has many conditions that a set of booleans would describe badly, such as a wizard or upload. Libraries such as XState implement this, and a reducer can handle simpler cases.

## 48: What does the React DevTools Profiler show?

The Profiler records a session of renders and shows which components rendered, how long each took and why they rendered, such as a changed prop, state or context. It helps find expensive components and needless re-renders before any optimization. Profile a production-like build, because development builds have extra checks that make the timings misleading.

## 49: How do you keep secrets out of the client bundle?

Anything in client code, including environment variables prefixed for the browser, is visible to every user. Keep API keys and database credentials on the server, in Server Components, Server Actions or a backend route. Client code should call your own API, which holds the secret and enforces access rules. Build-time config such as a public API base URL is fine, but it must never contain a private key.

## 50: What does the use function do in React 19?

`use` reads a resource during render. It can read a promise, in which case the component suspends until the promise resolves and the nearest Suspense boundary shows its fallback. It can also read context, and unlike `useContext`, it can be called inside conditionals. Pass the promise from a parent or a loader rather than creating a new promise on every render, or the component will suspend forever.

# Moderate Questions (51-100)

## 51: How do you choose between TanStack Query, SWR and a hand-written fetch layer?

TanStack Query and SWR handle caching, deduplication, background refetching, retries and cache invalidation, which are the hard parts of server state. A hand-written layer with `useEffect` and `fetch` is fine for a small app with a few endpoints, but it tends to grow ad-hoc caching and race handling. Pick a library for most apps, because it gives one cache policy the whole team can reason about. Pick a hand-written layer only when the app is tiny or the data needs are unusual. Framework loaders can replace these libraries for route-level data.

## 52: How do you avoid request waterfalls in a React app?

Start requests as early as possible. Fetch sibling data in parallel with `Promise.all` or separate queries that run at the same time. Move data needs up to the route loader or to a Server Component, so the data starts loading before the component renders. Use `prefetchQuery` or route prefetching when the next screen is predictable. Avoid having a child component fetch data that depends on its parent's response when the ID is already known.

## 53: How do you design a cache key scheme for server state?

Keys should include every input that changes the response, arranged from general to specific, for example `["orders", tenantId, { status, page }]`. Keys that omit an input return the wrong data to users. Keep keys in one module with factory functions, so components and invalidation code use the same shape. Include the tenant or user ID when data is per account, so one user's cache never appears for another after sign-out.

## 54: How do you invalidate cached data after a mutation?

After a successful write, mark the affected queries as stale so they refetch. In TanStack Query, call `queryClient.invalidateQueries` with a key prefix, such as `["orders"]`, to cover related lists and details. For a precise update, write the new value into the cache with `setQueryData` from the mutation response. Avoid invalidating everything, because it causes a burst of refetches and makes the UI flicker.

## 55: How do you handle race conditions when requests overlap?

If a user types quickly, an older response can arrive after a newer one and overwrite it. Libraries cancel or ignore stale responses by keying each request to its input. In hand-written code, use an `AbortController` in the effect cleanup, or a flag that ignores results from an earlier effect run.

```jsx
useEffect(() => {
  const controller = new AbortController();
  fetch(`/api/search?q=${encodeURIComponent(query)}`, {
    signal: controller.signal,
  })
    .then((res) => res.json())
    .then(setResults)
    .catch((err) => {
      if (err.name !== "AbortError") setError(err);
    });
  return () => controller.abort();
}, [query]);
```

## 56: How do you implement pagination: offset, cursor or infinite query?

Offset pagination is simple and lets users jump to any page, but it gets slow on large tables and shows duplicates or gaps when rows are inserted during browsing. Cursor pagination returns an opaque position token, which stays stable and scales well, but it cannot jump to a page. An infinite query appends pages as the user scrolls, which suits feeds. Pick cursor pagination for feeds and large datasets, and offset for admin tables that need page numbers.

## 57: When is a global store like Zustand, Redux Toolkit or Jotai justified?

A global store fits client state that many distant parts of the app read and write, such as a multi-step editor's draft, a selected workspace or a shopping cart before checkout. It is not needed for server data, which belongs in a server-state cache. Zustand is small and simple, Redux Toolkit suits teams that need strict conventions and devtools, and Jotai fits fine-grained atoms. Choose one, keep it small and document which state belongs in it.

## 58: How do you split a store to avoid unnecessary re-renders?

Read only the slice you need with a selector, such as `useStore((s) => s.cart.count)`, so a component re-renders only when that value changes. Split large state into slices or atoms by how it changes and who reads it. Keep derived values out of the store and compute them with selectors or `useMemo`, so the store holds the minimum source data.

## 59: What are the trade-offs of context for frequently updating values?

Context re-renders every consumer when its value changes and cannot select a slice. For a value that changes on each mouse move, a scroll position or a timer, every consumer re-renders many times a second. Use context for values that change rarely, such as theme or locale. For frequent updates, use a store with selectors, or keep the update local to the component that needs it.

## 60: How does useSyncExternalStore work?

`useSyncExternalStore` subscribes a component to a store that lives outside React, such as a browser API or a custom store. It takes a `subscribe` function, a function that returns the current snapshot, and an optional server snapshot for rendering on the server. React re-renders when the snapshot changes and handles the tearing that can happen in concurrent rendering. Libraries such as Zustand use it internally.

```jsx
import { useSyncExternalStore } from "react";

function subscribeOnline(callback) {
  window.addEventListener("online", callback);
  window.addEventListener("offline", callback);
  return () => {
    window.removeEventListener("online", callback);
    window.removeEventListener("offline", callback);
  };
}

function useIsOnline() {
  return useSyncExternalStore(
    subscribeOnline,
    () => navigator.onLine,
    () => true,
  );
}
```

## 61: How do you structure a form with many fields?

For large forms, use a library such as React Hook Form or TanStack Form, which keeps field values outside of React state and re-renders only the fields whose errors or values change. Validate with a schema library such as Zod, and share that schema between client and server. For simple forms, native form elements with the `action` prop and `FormData` are enough and work without JavaScript when the form is progressively enhanced.

## 62: How do you use Server Actions with useActionState and useFormStatus?

`useActionState` wraps an action so it receives the previous state and returns the next one, which is how a form shows validation errors from the server. `useFormStatus` reads whether the parent form is submitting, so a submit button can show a pending state. Both are used inside a form whose `action` is a Server Action or a client function.

```jsx
"use client";
import { useActionState } from "react";
import { useFormStatus } from "react-dom";
import { createTask } from "./actions";

function SubmitButton() {
  const { pending } = useFormStatus();
  return <button disabled={pending}>{pending ? "Saving" : "Save"}</button>;
}

export function NewTask() {
  const [state, formAction] = useActionState(createTask, null);
  return (
    <form action={formAction}>
      <input name="title" />
      {state?.error && <p role="alert">{state.error}</p>}
      <SubmitButton />
    </form>
  );
}
```

## 63: How does useOptimistic work and how do you roll back a failed update?

`useOptimistic` returns a value that shows an expected state while an async action runs. When the action finishes, React shows the real state again, so a failed action rolls back automatically, as long as the real state comes from the source of truth. Make sure the action updates that source (for example, a server-state cache or a parent prop), not a local copy. Show an error message so users know what happened.

## 64: How do you design a multi-step wizard that keeps state across steps?

Keep the wizard's data in one place above the steps, such as a reducer or a store, and give each step only the fields it needs. Store the current step in the URL when users should be able to refresh or share a step, and validate each step before moving on. Persist drafts to local storage or the server if a user may leave and return. Keep the step components as presentational as possible, so they are easy to test one at a time.

## 65: How do you set up error boundaries across an app?

Place a boundary at the root for crashes that should blank the app safely, at each route for failures that should keep navigation working, and around independent widgets so one broken chart does not hide the rest of the page. Each boundary should show a fallback with a retry action that resets the failed part, and it should send the error to the monitoring service. Pair boundaries with `reset` keys so a route change clears a previous error.

## 66: How do you choose the granularity of Suspense boundaries?

Too few boundaries means the whole page shows one spinner until the slowest data arrives. Too many produces a flicker of many small spinners. Place boundaries around sections that load independently, such as a header, a sidebar and a main feed, and give each a fallback shaped like its content so the layout does not jump. Use transitions for updates the user triggers, so the existing content stays on screen while new content loads.

## 67: How does streaming server rendering work in React?

With streaming, the server sends the HTML shell right away and then streams the rest as each Suspense boundary's data resolves. The browser shows content early and React fills in the sections later, with a small script swapping each one into place. Use `renderToReadableStream` or `renderToPipeableStream` for custom servers, or rely on the framework's streaming support. The slowest section no longer delays the whole page.

## 68: What are progressive hydration and selective hydration?

Selective hydration lets React hydrate parts of the page in priority order. A section the user interacts with is hydrated first, even if it appears later in the HTML, and React replays the event after hydration. Progressive hydration delays hydrating parts of the page until they are needed or visible. Both reduce the time before the page responds, and they depend on Suspense boundaries that wrap the slow parts.

## 69: How do you use the App Router's data fetching in Server Components?

In Next.js App Router, an async Server Component can `await` a data call directly, and the framework caches and streams the result. Fetch close to where the data is used, because React and the framework deduplicate identical requests in the same render. Keep secrets and database calls in the server component, and pass only the data the client needs to interactive child components.

```jsx
// app/orders/page.jsx (Server Component)
import { getOrders } from "@/lib/orders";
import OrderList from "./OrderList";

export default async function OrdersPage() {
  const orders = await getOrders();
  return <OrderList orders={orders} />;
}
```

## 70: How do you decide between SSR, SSG, ISR and CSR for a page?

Use SSG for content that changes rarely and is the same for everyone, such as marketing pages and docs. Use ISR (incremental static regeneration) when content changes on a schedule and some staleness is fine, such as a product catalog. Use SSR for personalized pages that must be fresh on each request. Use CSR for pages behind login, such as a dashboard, where SEO does not matter and the data is user-specific and interactive.

## 71: How do you cache an SSR React app at the CDN?

Cache only responses that are the same for many users. Set `Cache-Control` headers with `s-maxage` for public pages and `private` for personal ones. Vary responses only on inputs that really change the output, such as locale, and keep cookies out of the cache key for public pages, or the cache will store one user's page for everyone. Purge or revalidate on content change, and check that the origin still handles cache misses.

## 72: How do you debug a hydration mismatch?

React reports the mismatched element in the console. Common causes are reading `window`, `localStorage`, `Date.now()`, `Math.random()` or user locale during the first render, and invalid HTML such as a `<div>` inside a `<p>`. Move browser-only values into an effect, or render them after mount behind a flag. Use `suppressHydrationWarning` only for a single element whose difference is expected, like a timestamp, and never as a general fix.

## 73: How do you debug an unnecessary re-render?

Record a session in the React DevTools Profiler with "Record why each component rendered" enabled. Look for components that rendered without a changed prop or state, which usually means the parent re-rendered or a context value changed. Fix the cause: move state down, memoize expensive children with `memo`, stabilize props, or split a context. Confirm the fix in a production build, because development mode adds extra renders.

## 74: How do you implement virtualization with TanStack Virtual?

Create a virtualizer with the scroll container's ref and a row count, estimate each row's size, and render only the items returned by `getVirtualItems`, positioned with absolute offsets inside a container whose height is the total size. Measure dynamic rows with the `measureElement` ref so the layout stays correct.

```jsx
import { useRef } from "react";
import { useVirtualizer } from "@tanstack/react-virtual";

export function Messages({ messages }) {
  const parentRef = useRef(null);
  const virtualizer = useVirtualizer({
    count: messages.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 56,
    overscan: 8,
  });

  return (
    <div ref={parentRef} style={{ height: 480, overflow: "auto" }}>
      <div style={{ height: virtualizer.getTotalSize(), position: "relative" }}>
        {virtualizer.getVirtualItems().map((row) => (
          <div
            key={messages[row.index].id}
            style={{
              position: "absolute",
              top: 0,
              transform: `translateY(${row.start}px)`,
            }}
          >
            {messages[row.index].text}
          </div>
        ))}
      </div>
    </div>
  );
}
```

## 75: How do you memoize list items and when does it help?

Wrap the row component in `memo` and pass it stable props: stable IDs, and callbacks from `useCallback` or the compiler. When the list re-renders because of an unrelated change, memoized rows skip work. It helps when rows are expensive or the list is long. It does not help if every row receives a new object prop on each render, because the comparison always fails.

## 76: How does the React Compiler change the way you write memoization?

With the compiler enabled, you mostly stop writing `useMemo`, `useCallback` and `memo` by hand, because the compiler inserts equivalent caching where it can prove it is safe. Existing manual memoization still works. Keep it where the compiler reports it cannot optimize a component, or remove it in a codebase migration after checking that behavior is unchanged. The compiler depends on the Rules of React, so code that mutates values during render will be skipped rather than optimized.

## 77: How do you manage focus in a modal dialog?

When the dialog opens, move focus to its first focusable element or its heading, and trap Tab and Shift+Tab inside it. Close it with Escape, and return focus to the element that opened it when it closes. Use the native `<dialog>` element with `showModal()`, which handles the modal layer and inert background, and add a visible label with `aria-labelledby`. Test with a keyboard only.

## 78: How do you build an accessible combobox for autocomplete?

Follow the WAI-ARIA combobox pattern. The input has `role="combobox"`, `aria-expanded`, `aria-controls` pointing to the list, and `aria-activedescendant` pointing to the highlighted option. Arrow keys move the highlight, Enter selects, and Escape closes. Announce the result count with a live region. Native `<datalist>` works for simple cases, but custom styling and async results usually need the full pattern.

## 79: How do you build an accessible sortable data table?

Use a real `<table>` with `<th scope="col">` headers. Each sortable header is a `<button>` inside the `<th>` with `aria-sort` set to `ascending`, `descending` or `none`. For very large tables, set `aria-rowcount` and `aria-colcount` when rows are virtualized, and keep the header row rendered. Announce the sort change with a polite live region, since the visual change alone is not enough.

## 80: How do you announce async updates to screen reader users?

Put a container with `aria-live="polite"` in the DOM before the update happens, then change its text. Use `assertive` only for errors that need immediate attention. Dynamically inserting the live region together with its message is unreliable in many screen readers. Keep announcements short, and do not announce every keystroke or every item in a fast-moving feed.

## 81: How do you organize translations and locale-based routing?

Store messages in per-locale files keyed by stable IDs, not by English text, so copy edits do not break lookups. Put the locale in the URL path (for example `/fr/orders`) for SEO and shareable links, and redirect users to their preferred locale on first visit. Load only the active locale's messages to keep the bundle small, and add a check in CI that every locale has the same keys.

## 82: How do you handle pluralization, dates and numbers in i18n?

Use `Intl` APIs, such as `Intl.PluralRules`, `Intl.DateTimeFormat` and `Intl.NumberFormat`, or a library such as react-intl or i18next that wraps them. Do not concatenate plurals by hand, because languages have different plural forms. Store dates in UTC or as ISO strings and format them in the user's time zone at display time. Let the user's locale control number separators and currency placement, not string templates.

## 83: How do you design route-based code splitting with prefetching?

Make each route a chunk, and let the router load the chunk for a route before the user navigates. Prefetch on link hover or viewport entry, and prefetch likely next steps after the current page is idle. Keep shared code in common chunks so each route does not download the same library again. Measure the cost, because prefetching too many routes wastes bandwidth on slow mobile networks.

## 84: How do you structure nested layouts and route-level loaders?

Put shared chrome, such as navigation and a sidebar, in a layout route that wraps the child routes. Give each route a loader that fetches its data, and have the router start all loaders in parallel as the user navigates, instead of each component fetching after rendering. Show a pending state for the nearest boundary, and let each route have its own error element so failures stay local.

## 85: How do you handle authentication in a React app?

Client-side guards only control what the UI shows; they are not security. The server must check the session or token on every protected request. Use route guards to redirect unauthenticated users for a good experience, and check permissions on the server in API routes, Server Actions and loaders. Store session tokens in HTTP-only cookies rather than in `localStorage`, so scripts cannot read them.

## 86: How do you set up a monorepo with shared UI packages and apps?

Put each app in `apps/` and shared code in `packages/`, such as `packages/ui`, `packages/config` and `packages/api-client`. Each package exports a public entry point with `exports` in its `package.json`. Use a task runner such as Turborepo or Nx to run builds and tests in dependency order with caching. Keep versions of shared dependencies aligned to avoid duplicate React copies, which break hooks.

## 87: How do you enforce module boundaries between features?

Use lint rules to forbid imports that reach into another feature's internals, so a feature can import only from `shared/` or from another feature's public index file. Tools such as `eslint-plugin-boundaries` or Nx module boundary rules enforce this in CI. Clear boundaries stop features from becoming tangled, and they make it obvious when a piece of code should move to `shared/`.

## 88: How do you test components that fetch data?

Use Mock Service Worker (MSW) to intercept network requests at the network layer, so the component runs its real fetch and caching code. Return fixtures for success, empty, slow and error cases, and assert on what the user sees. Mocking the hook or the fetch function directly skips the cache logic, which is often where bugs live. Give each test a fresh query client so one test's cache does not leak into the next.

## 89: How do you test Server Components and Server Actions?

Test Server Components by rendering them in an end-to-end test, or by calling the async component function and checking its output, since they are plain async functions. Test Server Actions as ordinary functions with a `FormData` input, mocking the database, and check validation, authorization and returned errors. Add one end-to-end test for each critical form, so the browser-level wiring is covered too.

## 90: How do you set up a testing pyramid for a design system?

Unit test each primitive's logic and accessibility with React Testing Library and `jest-axe` or `vitest-axe`. Use visual regression tests in Storybook with Chromatic or Playwright snapshots for appearance across themes and breakpoints. Keep a few interaction tests for composite components such as combobox and dialog. Run accessibility checks on every story, so regressions are caught where the component is built.

## 91: How do you version and publish a shared component library?

Use semantic versioning and a changelog. Publish from CI with tools such as Changesets, which record each change as a bump for the affected packages. Keep breaking changes behind major versions and provide codemods or migration notes. Let consumer apps upgrade on their own schedule, and keep a deprecation window where the old API still works and warns.

## 92: How do you handle feature flags in a React app?

Evaluate flags on the server when the decision affects data or security, and pass the results to the client as a plain object in context or in the loader's data. For client-only UI experiments, a flag service SDK can run in the browser. Clean up flags after rollout, because stale flag checks spread through the code. Test both the on and off paths, and never rely on a client flag to hide a feature that must be secured.

## 93: How do you handle real-time updates over WebSockets or SSE in React?

Open one connection per app session and share it through a context or a store, rather than one per component. Feed messages into the same server-state cache with `setQueryData` or into a store, so components that show the same data update together. Handle reconnects with backoff, resend a sequence number or re-fetch on reconnect to fill any gap, and close the connection in the cleanup when the user signs out.

## 94: How do you build a debounced search input without stale results?

Debounce the network call, not the input value, so the field stays responsive. Use a `useDeferredValue` or a debounced value to decide when to query. Cancel the previous request with `AbortController` or ignore responses for old keys, and keep the last good results visible while the new query loads. Show a loading indicator only if the response takes longer than a short delay.

## 95: How do you monitor real user performance in a production React app?

Send Web Vitals (LCP, INP and CLS) from real sessions with the `web-vitals` library or a RUM service, tagged by route, device class and country. Use the React Profiler's `Profiler` component in a staging build to track slow commits for critical flows. Set alert thresholds on the 75th percentile, which matches how Google scores the data, and review regressions after each release.

## 96: How do you report client-side errors in production?

Use an error reporting service such as Sentry, and capture errors from error boundaries, `window.onerror`, unhandled promise rejections and the `onCaughtError` and `onUncaughtError` options of `createRoot`. Upload source maps at build time, and keep them private, so stack traces are readable without being public. Attach the route, release version and user ID, but scrub personal data such as form contents.

## 97: How do you handle large file uploads with progress in React?

Use `XMLHttpRequest` or a library that exposes upload progress, since `fetch` does not report upload progress in all browsers. For large files, upload in chunks through a presigned URL to object storage, retry failed chunks, and let the user resume after a reload by storing the upload ID. Show progress from the bytes sent, and cancel the request in cleanup so unmounting does not leave an upload running.

## 98: When is the reducer and context pattern enough for a complex subtree?

A reducer with context works well for a self-contained subtree such as a form editor or a playground, where a few actions update related state and only the subtree reads it. It stops being enough when the state is read in many unrelated places, when it must persist across page loads, or when updates are frequent enough to re-render many consumers. At that point, move the state to a store with selectors or a server-state cache.

## 99: How does the Activity component help keep UI state across navigation?

`Activity` (added in React 19.2) lets you render a subtree in a visible or hidden mode. When hidden, React keeps its state and DOM but pauses its effects and defers its updates, so a tab or a page can return with its input values and scroll position intact. It is useful for tabs and back navigation. Hidden content still uses memory, so hide only what users are likely to return to.

## 100: How do you decide between client-side and server-side rendering for a dashboard behind login?

A dashboard is personal, interactive and not indexed, so client rendering is usually simplest: the shell loads fast and data is fetched per user. Server rendering helps when the first screen must appear quickly on slow devices, or when it can reuse streamed data from Server Components. A common approach is to render the shell and the critical data on the server with streaming, and keep interactive charts on the client. Measure LCP and INP on real devices before choosing.

# Advanced Questions (101-150)

## 101: How does concurrent rendering work, and what does interruptible rendering mean?

In concurrent rendering, React can start rendering an update, pause it, throw the work away or resume it when a more urgent update arrives, such as a keypress. Rendering is split into the render phase, which can be interrupted because it has no side effects, and the commit phase, which is synchronous and applies the DOM changes. This is why render functions must be pure: an interrupted render may run again, and any side effect in it could run twice or be applied to a version of the UI that never appears.

## 102: What are lanes in React's scheduler, and how do transitions get lower priority?

React assigns each update a lane that represents its priority, such as synchronous input, default, transition or idle. Higher-priority lanes are processed first, and lower-priority work can be interrupted by them. Updates inside `startTransition` get transition lanes, so a slow render of a list does not block typing. Lanes are an internal detail, but knowing them explains why a state update inside a transition can appear later and why a high-priority update may leave an earlier transition unfinished.

## 103: How does useTransition interact with Suspense?

When a transition triggers a component to suspend, React keeps the old UI on screen instead of showing the fallback, so the user does not see the page flash to a spinner. It shows the pending state through the `isPending` flag. Without a transition, the nearest Suspense boundary shows its fallback. Use this for navigations and filters, where the old content is still useful while the new content loads.

## 104: Why can concurrent rendering break code that has side effects in render, and how do you avoid it?

Because React may render a component more than once, or discard a render, code that writes to global variables, starts a network call, or mutates a shared object during render can run multiple times or leave state inconsistent. Move side effects into effects or event handlers, keep derived values pure, and use `useRef` only for values that are set outside render. Strict Mode double-invokes render in development to expose these bugs early.

## 105: What is the Fiber tree, and what happens in the commit phase?

Fiber is React's internal representation of the component tree, where each node keeps its props, state, effects and pending work. React builds a work-in-progress tree while rendering and then swaps it with the current tree at commit. During commit, React applies DOM mutations, runs layout effects synchronously, and schedules passive effects. Understanding this helps explain why effects run after paint and why layout effects can block it.

## 106: How do Server Components serialize their output?

A Server Component renders to a special format called the React Server Component payload, a streamed description of the UI tree in which server-only code is replaced by its output, and Client Components are referenced by module ID with serialized props. The client receives this stream, renders the Server Component output, and hydrates the Client Components. Props crossing the boundary must be serializable, so the payload can carry plain values, Server Actions and some special types such as promises, but not arbitrary closures.

## 107: What are the security risks of Server Actions and how do you secure them?

Each Server Action is a public HTTP endpoint, so anyone can call it with any input, even if the UI does not show the button. Validate every input with a schema, check authorization for the specific record on every call rather than trusting the UI, and limit the data returned to what the caller may see. Rate limit sensitive actions, and do not return internal errors or stack traces. Treat the action's arguments as untrusted, including IDs that belong to other users (insecure direct object reference).

## 108: How do you prevent XSS in a React app, and when does dangerouslySetInnerHTML become dangerous?

React escapes text in JSX, which blocks most XSS by default. The risk comes from `dangerouslySetInnerHTML`, from `href` or `src` values starting with `javascript:`, and from user-controlled attributes or inline scripts. If HTML must be rendered, sanitize it with DOMPurify on the server and client, and use a strict Content Security Policy with nonces or hashes. Validate URLs before putting them in links and allow only `http`, `https` and `mailto` schemes.

## 109: How do you handle CSRF with Server Actions and cookie-based auth?

Server Actions are invoked with a POST request, and the framework checks the request's origin against the host, which blocks most cross-site form posts. Also set cookies with `SameSite=Lax` or `Strict`, use the `Secure` and `HttpOnly` flags, and do not accept actions from unknown origins behind a proxy. For APIs called from other origins, use explicit CSRF tokens and check the `Origin` header on every state-changing request.

## 110: What hydration failures happen under streaming, and how do you recover?

With streaming, a Suspense boundary can finish after the browser has started running the page, so a client component may hydrate while its server HTML is still arriving. If the server and client output differ, React discards the server HTML for that boundary and renders it on the client, which causes a visible flash and can hide the bug. Recover by keeping the server and client render deterministic, placing browser-only values behind effects, and monitoring hydration errors in production so they are not silently absorbed.

## 111: How do you design a streaming page so a slow component does not block the shell?

Put the fast, critical UI, such as the header, navigation and page title, outside any Suspense boundary so it is part of the shell. Wrap each independent data section in its own boundary with a fallback that matches its layout. Start the data fetches in parallel, not in sequence, and avoid awaiting a slow call in the layout. Set a timeout on slow sources and render a degraded state, so one dependency cannot hold the page indefinitely.

## 112: What are the trade-offs of partial prerendering?

Partial prerendering (PPR) builds a static shell at build time and leaves dynamic holes that stream in per request, so the static part comes from the CDN and the dynamic part from the server, in one response. It gives fast first paint with personalized content. The costs are that dynamic parts must be marked clearly, the team must reason about which data is static and which is per user, and caching and error handling become more complex.

## 113: How do you design caching across the browser, CDN and server for RSC responses?

Cache the static shell at the CDN with long lifetimes and revalidate on content change. Cache data fetches on the server with tags, so a mutation can invalidate exactly the affected entries. Cache per-user responses in the browser only for short periods, using `private` directives. Be careful with RSC payload requests, which may vary by headers, and make sure the cache key includes headers and cookies that change the output, or users will receive each other's content.

## 114: How do you handle stale data and consistency between browser tabs?

Each tab has its own cache, so a change in one tab does not reach the others unless you sync it. Use the `BroadcastChannel` API or the `storage` event to send invalidation messages, and let each tab refetch the affected queries. Refetch on window focus and reconnect for data that changes often. For critical flows such as checkout, re-check state on the server before acting, instead of trusting a cached value in the tab.

## 115: How would you design a news feed with infinite scroll, virtualization and optimistic likes?

Use an infinite query keyed by feed and filter, with cursor pagination from the server, and prefetch the next page when the user nears the end. Virtualize the list, measure dynamic item heights, and keep the scroll position when returning from an item. For likes, update the cached item with `setQueryData` immediately, send the mutation, and roll back the item if it fails. Dedupe items across pages by ID, and use a real-time channel or polling to insert new posts without moving the user's position.

## 116: How would you design an autocomplete with keyboard navigation, caching and cancellation?

Use the accessible combobox pattern. Debounce or defer the query, then cache results by normalized query text so backspacing reuses earlier responses. Cancel an in-flight request when the query changes with `AbortController`, and keep a stale result visible only while the new one loads. Rank and limit results on the server, and handle empty and error states. Measure how many requests each keystroke triggers, and make sure a slow network does not make the list jump.

## 117: How would you design a Kanban board with drag and drop and optimistic moves across users?

Model each card with a stable ID, its column and a fractional position key, so a move changes one record instead of renumbering the whole column. Use a drag library such as dnd-kit with a keyboard sensor for accessibility, and update the local order immediately. Send the move as a mutation, and when another user changes the board, apply server events and resolve conflicts by the server's order. Show the moved card in a pending state until the server confirms, and roll it back if the move was rejected.

## 118: How would you design a chat UI that handles millions of messages and real-time updates?

Load the latest page of messages first, and virtualize the list with a reverse scroll and an anchor so new messages arrive at the bottom without moving the view. Load older pages as the user scrolls up, keyed by message ID cursors. Batch incoming real-time events into a single update per animation frame, and render optimistic local messages with a temporary ID that is replaced by the server ID. Keep one connection per session, handle reconnects by fetching messages after the last seen ID, and never store the entire history in memory.

## 119: How would you design a data table with millions of rows?

The data must stay on the server. Use server-side sorting, filtering and cursor pagination, with a row count estimate for the scrollbar. On the client, virtualize rows and columns, keep the query key in the URL so views are shareable, and use stable row IDs. Stream large exports as files rather than through the table. Show skeleton rows while data loads, and keep column state such as widths and visibility in local storage. Measure the time to first row, not only the total time.

## 120: How would you design the front end of a collaborative text editor?

Use a CRDT or operational transformation engine, such as Yjs, to merge concurrent edits without a central lock. Keep the document model in the engine, and bind it to the editor component, so React renders derived views rather than owning the text. Send updates over WebSocket and persist them to the server, and show presence through awareness data. Test with multiple simulated clients that reorder and disconnect, because most bugs appear in merge paths.

## 121: How would you design a dashboard whose widgets load and fail independently?

Give each widget its own query, boundary and fallback, so a slow or failing widget shows its own state while the rest render. Fetch in parallel, and avoid one aggregated endpoint that fails as a whole unless the data is truly atomic. Add a timeout and a retry with backoff for each widget, and offer a manual retry. Keep the layout size fixed so loading and error states do not shift the page, which protects CLS.

## 122: How would you design a checkout flow that must not double charge?

The front end cannot guarantee payment safety alone. Generate an idempotency key when the user starts the order and send it with each submit, so repeated clicks or retries return the same result. Disable the submit button while pending, and show the server's status instead of guessing. Use the payment provider's hosted fields or SDK so card data never reaches your JavaScript. After a timeout, query the order status before letting the user try again.

## 123: How do you reduce Total Blocking Time caused by hydration on a large page?

Ship less JavaScript: use Server Components for static parts and keep Client Components small and near the leaves. Split code by route and by widget, and defer non-critical widgets with `lazy` or by hydrating them on interaction. Avoid large synchronous work during render, and move heavy computation to a Web Worker. Use selective hydration with Suspense so the parts users interact with become responsive first.

## 124: How do you diagnose a memory leak in a long-lived single-page app?

Take heap snapshots in Chrome DevTools before and after repeated navigation, then compare the retained objects. Common causes are event listeners and timers that are not removed in effect cleanups, subscriptions to stores that are never unsubscribed, caches that grow without a limit, and detached DOM nodes held by refs or closures. Use the Memory panel's allocation timeline while you navigate, and set a cache size limit or a garbage collection policy for long sessions.

## 125: How does the React Compiler's output differ from manual memoization, and what can break it?

The compiler caches at a finer granularity than most hand-written code, memoizing expressions inside components as well as whole components. It can skip work that manual code misses. It breaks when the code violates the Rules of React: mutating props or state, reading refs during render, or relying on object identity that the compiler cannot prove. The compiler then skips the affected component, so check the ESLint plugin's report during CI, and do not assume every component is optimized.

## 126: How do you design a micro-frontend architecture with React, and what are the failure modes?

Each team owns a vertical slice with its own build and deploy, and a shell app composes them at runtime with Module Federation, import maps or iframes. The shell owns routing, auth and layout, and shares React as a singleton, since two React copies break hooks. Failure modes include version skew between slices, duplicated libraries that bloat the page, inconsistent styling, and a slow remote blocking the shell. Keep the contract small and versioned, and load remotes behind error boundaries.

## 127: How do you isolate a failing micro-frontend?

Wrap each remote in its own error boundary and loading fallback, so a failed script load shows a placeholder while the shell keeps working. Set a timeout on the remote's entry script and fall back to a cached or static version of the widget. Log the remote's name and version with the error, so the owning team can see which deploy broke. Never let a remote crash the shell's router or auth state.

## 128: How do you version a design system with breaking changes across many apps?

Publish semantic versions, and keep the old major version available for a deprecation window. Use codemods for mechanical renames, and write migration guides for changes that need judgment. Add deprecation warnings in development, and track adoption with a report of which apps use which version. Make upgrades a per-app decision, so one team's delay does not block another team's release.

## 129: How do you design a multi-tenant React app with per-tenant theming and features?

Resolve the tenant from the domain or the path on the server, and pass its configuration through the loader or a root context. Map tokens such as colors and logos to CSS custom properties so theming needs no component changes. Gate features by tenant configuration on the server and check them again in the API. Cache tenant config per tenant key, and never let a cache entry from one tenant appear for another.

## 130: How do you build an offline-first React app with a service worker and local storage?

Cache the app shell and static assets with a service worker using Workbox, and store user data in IndexedDB through a library such as Dexie. Read from local storage first, write mutations to an outbox queue with their own IDs, and sync when the connection returns. Show sync status to the user, and retry with backoff. Plan for storage limits and for clearing data on sign-out.

## 131: How do you handle time zones and locale formatting in a global scheduling UI?

Store instants in UTC on the server and keep the user's time zone as a separate preference. Convert and format only at display time, using `Intl.DateTimeFormat` with the `timeZone` option. Recurring events need the rule in the owner's time zone, because daylight saving changes shift local times. Test around DST transitions, and show the time zone name next to each time when the audience crosses zones.

## 132: How do you design a component API that is hard to misuse?

Make required props required in the type, and avoid boolean flags that combine into invalid states. Prefer a discriminated union for variants, such as `{ kind: "link", href }` or `{ kind: "button", onClick }`. Keep the component responsible for accessibility, so callers cannot forget a label. Provide sensible defaults, and throw or warn in development when a required composition is missing, such as a menu without a trigger.

## 133: What is the compound component pattern and when is it better than props?

A compound component is a set of components that share implicit state through context, such as `Tabs`, `Tabs.List`, `Tabs.Tab` and `Tabs.Panel`. Callers arrange the parts, which allows flexible layouts and keeps the component's internal wiring private. It beats a props-based API when the structure varies or when the parts need to read shared state. A single prop-driven component is simpler when the layout never changes.

```jsx
const TabsContext = createContext(null);

function Tabs({ defaultValue, children }) {
  const [value, setValue] = useState(defaultValue);
  return (
    <TabsContext.Provider value={{ value, setValue }}>
      {children}
    </TabsContext.Provider>
  );
}

function TabPanel({ value, children }) {
  const ctx = useContext(TabsContext);
  return ctx.value === value ? <div role="tabpanel">{children}</div> : null;
}
```

## 134: What are headless components and how do they fit in a design system?

Headless components supply behavior, state and accessibility, such as keyboard handling and ARIA attributes, without styles. Libraries such as Radix UI and React Aria work this way. The design system adds the styled layer on top, so brand styling stays consistent while the hard behavior is tested once. Teams gain accessibility without reimplementing it, and the cost is an extra dependency that must be kept up to date.

## 135: How do you handle accessibility at scale?

Automate checks in CI with axe-based tools on every page and story, and make them block merges for critical violations. Automated tools catch only a portion of issues, so run manual keyboard and screen reader tests on critical flows each release. Keep an accessibility checklist in the component review, and track the number of known issues as a metric. Train engineers on common patterns, and reuse shared primitives instead of building custom controls.

## 136: How do you set up error reporting and source maps for production React?

Generate source maps during the build and upload them to the error service, not to the public CDN. Tag each release with a version and match it to the uploaded maps, so stack traces map back to the right source. Capture React component stacks from the `onUncaughtError` and `onCaughtError` options of `createRoot`. Set up alerts for new error types, and group errors by release, so regressions are easy to find.

## 137: How do you protect a React app against supply chain risks?

Commit the lockfile and install with `npm ci` in CI so versions are fixed. Turn on dependency scanning and review update pull requests, and avoid installing packages with install scripts unless needed. Pin major versions of build and runtime packages, and check for typosquatted or unmaintained packages before adding them. Limit who can publish internal packages, and use provenance-enabled publishing where the registry supports it.

## 138: How do you handle environment config and secrets across build time and runtime?

Separate public config, such as a public API base URL or a feature flag key, from secrets. Public config can be injected at build time, but a single build should run in every environment, so prefer runtime config served by the app or read from the server. Secrets stay on the server and never reach the client bundle. Validate configuration at startup, and fail fast when a required value is missing.

## 139: How do you roll out a major React upgrade across a large monorepo?

Start with a compatibility audit of libraries and a codemod for the API changes. Upgrade shared packages first, then one low-risk app as a pilot, and track error rates and performance before widening the rollout. Run both versions side by side only when the dependency tree allows it, because two React copies break hooks. Keep the upgrade in small pull requests, and set an end date for the old version.

## 140: How do you migrate a large class-based or Redux-heavy app incrementally?

Use the strangler pattern: build new features in the new architecture and move old screens one at a time, starting with leaf components. Let old and new code share state through an adapter, such as a store that both read, and keep the public API stable. Migrate server data first, so the new code can use a cache instead of duplicating Redux selectors. Remove old code only after the new path has run in production for a while.

## 141: How do you measure the cost of a render-heavy page and set budgets in CI?

Measure render time with the React Profiler API in a benchmark test, and record bundle size and Web Vitals in CI for each pull request. Set budgets for JavaScript size per route and for the number of renders in a critical flow, and fail the build when a budget is exceeded. Compare against the main branch, not an absolute number, so the team sees the change each pull request introduces.

## 142: How do you handle a very large form without re-rendering everything?

Keep field values outside the React render cycle with an uncontrolled form library such as React Hook Form, which subscribes each field to its own value. Split the form into sections with their own components, and validate per section on blur or on submit. Use `useWatch` or a field subscription only where another field depends on the value. Use a schema validator and async validation sparingly, because each call adds network and CPU cost.

## 143: How do you design a notification system's UI with priorities and deduplication?

Model each notification with an ID, a priority, a type and a dedupe key, and keep a single queue in a store. Show high-priority messages immediately and queue the rest with a limit on how many are visible at once. Drop duplicates by key within a time window, and announce each one through a polite live region. Let users dismiss or snooze, and store that preference on the server so it follows them across devices.

## 144: How do you design permission-aware UI while keeping server authorization as the source of truth?

Fetch the user's permissions with the session and hide controls the user cannot use, so the UI stays clean. Treat that check as a hint: every API route, loader and Server Action must check the permission again against the target record. Keep the permission model in one shared definition used by the client and the server, so they cannot drift. Show a clear message when a request is denied, rather than an empty screen.

## 145: How do you test concurrency bugs in React, such as races, transitions and Suspense?

Use tests that control timing, with deferred promises that resolve in a chosen order, and assert on the final UI after each step. Test rapid input sequences so stale responses are ignored. Run tests in Strict Mode to catch effects that are not idempotent. For transitions, check that the previous UI remains visible during pending states. Keep a small set of end-to-end tests that run under throttled network conditions.

## 146: What are the failure modes of optimistic updates under network partitions and retries?

If a request reaches the server but the response is lost, the client thinks it failed and rolls back, while the server has applied the change. Retrying then duplicates the action unless the server is idempotent. Other failures include out-of-order responses that overwrite newer state, and rollbacks that remove changes made by other users. Use idempotency keys, version numbers or ETags for conflict checks, and reconcile with the server after reconnect.

## 147: How do you design an offline-first app with conflict resolution?

Store a local copy of the data and a queue of pending operations. Give each record a version and a last-modified timestamp from the server, and detect conflicts when a queued change targets a record that changed remotely. For simple fields, use last-writer-wins with a clear rule. For text or structured content, use a CRDT or merge rules and show the user a conflict when automatic merge is unsafe. Test sync with a simulated network that drops and reorders requests.

## 148: How does the View Transitions API integrate with routing, and what are the pitfalls?

React 19.3 made `ViewTransition` and the Fragment refs API stable. Wrap elements that should animate in a `ViewTransition` component, and wrap a navigation in `startTransition` so the browser captures the old and new states. The browser then animates shared elements between them. Pitfalls include animating too many elements, which hurts performance, and forgetting `prefers-reduced-motion`, which should disable or shorten the motion. Test that focus and screen reader announcements still work after the animation.

## 149: How do you scale a design-system-driven app across many teams, and what governance keeps it consistent?

Publish the design system as a versioned package with clear ownership, contribution guidelines and an intake process for new components. Keep tokens and primitives central, and let teams compose them in their features. Use lint rules and codemods to discourage local copies of shared components, and review usage data to find duplicates to merge. Hold regular office hours and a public roadmap, so teams can influence the system instead of forking it.

## 150: How would you design the front end of a map UI with millions of markers?

Never send every marker to the browser. The server returns markers for the current viewport and zoom level, clustered on the server or with a supercluster index, and the client requests new tiles or bounds as the user pans. Render with a WebGL layer such as deck.gl or MapLibre, which handles large point sets better than DOM elements. Keep the marker data in a store keyed by tile, cancel requests for tiles the user has left, and make markers keyboard accessible through a separate list view that mirrors the visible results.
