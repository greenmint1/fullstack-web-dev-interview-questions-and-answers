# System Design with State Management (Redux, Zustand, TanStack Query) Interview Questions and Answers

_Last updated: December 13, 2026_

This file has 150 interview questions and answers on state management as a system design topic: how to split state, where it should live, and how to keep it correct and fast as an app grows. It contains 50 easy, 50 moderate and 50 advanced questions. The answers target TanStack Query v5, Zustand v5, Redux Toolkit 2 with RTK Query, Jotai v2, XState v5 and React 18 or later. Code examples use JavaScript with React.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is state in a front-end app, and why does managing it become a system design problem?](#1-what-is-state-in-a-front-end-app-and-why-does-managing-it-become-a-system-design-problem)
- [2: How do you classify state into UI, client, server, URL and form state?](#2-how-do-you-classify-state-into-ui-client-server-url-and-form-state)
- [3: What is the difference between server state and client state?](#3-what-is-the-difference-between-server-state-and-client-state)
- [4: Why is UI state such as open modals and selected tabs usually kept local to the component?](#4-why-is-ui-state-such-as-open-modals-and-selected-tabs-usually-kept-local-to-the-component)
- [5: When should state live in the URL instead of in a store?](#5-when-should-state-live-in-the-url-instead-of-in-a-store)
- [6: Why are form values often treated as their own category of state?](#6-why-are-form-values-often-treated-as-their-own-category-of-state)
- [7: What is a single source of truth, and is it always a good goal in a front-end app?](#7-what-is-a-single-source-of-truth-and-is-it-always-a-good-goal-in-a-front-end-app)
- [8: What is the difference between a client cache and a client store?](#8-what-is-the-difference-between-a-client-cache-and-a-client-store)
- [9: What does "lifting state up" mean, and when does it stop being enough?](#9-what-does-lifting-state-up-mean-and-when-does-it-stop-being-enough)
- [10: What is a global store, and what does it cost when every component reads from it?](#10-what-is-a-global-store-and-what-does-it-cost-when-every-component-reads-from-it)
- [11: What is prop drilling, and how do context and stores solve it differently?](#11-what-is-prop-drilling-and-how-do-context-and-stores-solve-it-differently)
- [12: What does React Context do well, and why is it a poor fit for frequently changing state?](#12-what-does-react-context-do-well-and-why-is-it-a-poor-fit-for-frequently-changing-state)
- [13: What is Redux Toolkit, and what problems does it solve in a large app?](#13-what-is-redux-toolkit-and-what-problems-does-it-solve-in-a-large-app)
- [14: What is RTK Query, and how does it relate to Redux Toolkit?](#14-what-is-rtk-query-and-how-does-it-relate-to-redux-toolkit)
- [15: What is Zustand, and why does it fit small to mid-size stores?](#15-what-is-zustand-and-why-does-it-fit-small-to-mid-size-stores)
- [16: What is Jotai, and how does its atom model differ from a single store?](#16-what-is-jotai-and-how-does-its-atom-model-differ-from-a-single-store)
- [17: What is TanStack Query, and what does it manage that a store does not?](#17-what-is-tanstack-query-and-what-does-it-manage-that-a-store-does-not)
- [18: What is a query key, and why does it matter for caching?](#18-what-is-a-query-key-and-why-does-it-matter-for-caching)
- [19: What are stale time and garbage collection time in TanStack Query v5?](#19-what-are-stale-time-and-garbage-collection-time-in-tanstack-query-v5)
- [20: What does gcTime replace in TanStack Query v5?](#20-what-does-gctime-replace-in-tanstack-query-v5)
- [21: What is a mutation, and how does it differ from a query?](#21-what-is-a-mutation-and-how-does-it-differ-from-a-query)
- [22: What are derived values, and where should they be computed?](#22-what-are-derived-values-and-where-should-they-be-computed)
- [23: What is a selector, and why do selectors matter for re-renders?](#23-what-is-a-selector-and-why-do-selectors-matter-for-re-renders)
- [24: What is hydration in the context of client state and server-rendered pages?](#24-what-is-hydration-in-the-context-of-client-state-and-server-rendered-pages)
- [25: What is persistence, and what should you avoid persisting?](#25-what-is-persistence-and-what-should-you-avoid-persisting)
- [26: What is normalization, and why do apps normalize entities?](#26-what-is-normalization-and-why-do-apps-normalize-entities)
- [27: What is an optimistic update?](#27-what-is-an-optimistic-update)
- [28: What is a state machine, and when is one more useful than a boolean flag set?](#28-what-is-a-state-machine-and-when-is-one-more-useful-than-a-boolean-flag-set)
- [29: What are signals, and how do they differ from React state?](#29-what-are-signals-and-how-do-they-differ-from-react-state)
- [30: What is cross-tab synchronization?](#30-what-is-cross-tab-synchronization)
- [31: What does "server cache" mean compared with a server database?](#31-what-does-server-cache-mean-compared-with-a-server-database)
- [32: What is a loading, error and empty state, and why should each be modelled explicitly?](#32-what-is-a-loading-error-and-empty-state-and-why-should-each-be-modelled-explicitly)
- [33: Why do controlled and uncontrolled inputs matter for state design?](#33-why-do-controlled-and-uncontrolled-inputs-matter-for-state-design)
- [34: What is the role of middleware in a Redux store?](#34-what-is-the-role-of-middleware-in-a-redux-store)
- [35: What are the main re-render triggers in React that state design affects?](#35-what-are-the-main-re-render-triggers-in-react-that-state-design-affects)
- [36: What is a reducer?](#36-what-is-a-reducer)
- [37: What is the difference between a store slice and a feature module?](#37-what-is-the-difference-between-a-store-slice-and-a-feature-module)
- [38: What is a query invalidation?](#38-what-is-a-query-invalidation)
- [39: Why do Redux actions matter for debugging?](#39-why-do-redux-actions-matter-for-debugging)
- [40: How do you tell whether a piece of state is an input or a cached copy of server data?](#40-how-do-you-tell-whether-a-piece-of-state-is-an-input-or-a-cached-copy-of-server-data)
- [41: What is immutability, and why do most state libraries depend on it?](#41-what-is-immutability-and-why-do-most-state-libraries-depend-on-it)
- [42: What are devtools for state libraries, and what do they show you?](#42-what-are-devtools-for-state-libraries-and-what-do-they-show-you)
- [43: What does a retry policy do for server state?](#43-what-does-a-retry-policy-do-for-server-state)
- [44: What is prefetching, and where does it fit in a state design?](#44-what-is-prefetching-and-where-does-it-fit-in-a-state-design)
- [45: Do you always need a provider for a state library?](#45-do-you-always-need-a-provider-for-a-state-library)
- [46: What is the difference between global and scoped stores?](#46-what-is-the-difference-between-global-and-scoped-stores)
- [47: What is a store subscription?](#47-what-is-a-store-subscription)
- [48: How does a Redux Toolkit createSlice reducer differ from a plain reducer?](#48-how-does-a-redux-toolkit-createslice-reducer-differ-from-a-plain-reducer)
- [49: How do you decide between Zustand and Redux Toolkit for a new app?](#49-how-do-you-decide-between-zustand-and-redux-toolkit-for-a-new-app)
- [50: What is the stale-while-revalidate pattern?](#50-what-is-the-stale-while-revalidate-pattern)

### Moderate Questions (51-100)

- [51: How do you split server state and client state when a page uses both?](#51-how-do-you-split-server-state-and-client-state-when-a-page-uses-both)
- [52: How do you normalize entities in Redux Toolkit with createEntityAdapter?](#52-how-do-you-normalize-entities-in-redux-toolkit-with-createentityadapter)
- [53: When do you normalize data in a client cache, and when is nesting fine?](#53-when-do-you-normalize-data-in-a-client-cache-and-when-is-nesting-fine)
- [54: How do you structure query keys for hierarchical invalidation?](#54-how-do-you-structure-query-keys-for-hierarchical-invalidation)
- [55: How do you implement an optimistic update with rollback in TanStack Query v5?](#55-how-do-you-implement-an-optimistic-update-with-rollback-in-tanstack-query-v5)
- [56: How do you implement an optimistic update in RTK Query?](#56-how-do-you-implement-an-optimistic-update-in-rtk-query)
- [57: What goes wrong with optimistic updates when two mutations race, and how do you handle it?](#57-what-goes-wrong-with-optimistic-updates-when-two-mutations-race-and-how-do-you-handle-it)
- [58: How do you invalidate the cache after a mutation, and what are the trade-offs versus direct cache writes?](#58-how-do-you-invalidate-the-cache-after-a-mutation-and-what-are-the-trade-offs-versus-direct-cache-writes)
- [59: How do you push real-time updates into the TanStack Query cache with WebSocket messages?](#59-how-do-you-push-real-time-updates-into-the-tanstack-query-cache-with-websocket-messages)
- [60: How do you push real-time updates into an RTK Query cache?](#60-how-do-you-push-real-time-updates-into-an-rtk-query-cache)
- [61: How do you apply server-sent events or WebSocket messages to a Zustand store without re-rendering the whole app?](#61-how-do-you-apply-server-sent-events-or-websocket-messages-to-a-zustand-store-without-re-rendering-the-whole-app)
- [62: How do you persist Zustand state with the persist middleware and versioning?](#62-how-do-you-persist-zustand-state-with-the-persist-middleware-and-versioning)
- [63: How do you handle hydration mismatches when persisted state loads after the first render?](#63-how-do-you-handle-hydration-mismatches-when-persisted-state-loads-after-the-first-render)
- [64: How do you transfer server state from the server to the client in an SSR app with TanStack Query?](#64-how-do-you-transfer-server-state-from-the-server-to-the-client-in-an-ssr-app-with-tanstack-query)
- [65: How do you pass RTK store state from server to client during SSR?](#65-how-do-you-pass-rtk-store-state-from-server-to-client-during-ssr)
- [66: How do you use Jotai's atomWithStorage for persistence?](#66-how-do-you-use-jotais-atomwithstorage-for-persistence)
- [67: How do you write derived selectors with createSelector and avoid recomputation?](#67-how-do-you-write-derived-selectors-with-createselector-and-avoid-recomputation)
- [68: How do you avoid unnecessary re-renders with Zustand selectors and useShallow?](#68-how-do-you-avoid-unnecessary-re-renders-with-zustand-selectors-and-useshallow)
- [69: How do you prevent re-renders in Redux with useSelector equality checks?](#69-how-do-you-prevent-re-renders-in-redux-with-useselector-equality-checks)
- [70: What is the role of React.memo, useMemo and useCallback when state changes often?](#70-what-is-the-role-of-reactmemo-usememo-and-usecallback-when-state-changes-often)
- [71: How do Jotai atoms limit re-renders compared with a single context value?](#71-how-do-jotai-atoms-limit-re-renders-compared-with-a-single-context-value)
- [72: How do you model a multi-step form with a state machine?](#72-how-do-you-model-a-multi-step-form-with-a-state-machine)
- [73: How do you use XState with React to replace boolean flags?](#73-how-do-you-use-xstate-with-react-to-replace-boolean-flags)
- [74: How do you sync state between tabs with the BroadcastChannel API?](#74-how-do-you-sync-state-between-tabs-with-the-broadcastchannel-api)
- [75: How do you sync state between tabs with the storage event?](#75-how-do-you-sync-state-between-tabs-with-the-storage-event)
- [76: How do you choose a state library for a team of ten developers?](#76-how-do-you-choose-a-state-library-for-a-team-of-ten-developers)
- [77: What questions should you ask before adopting a global store?](#77-what-questions-should-you-ask-before-adopting-a-global-store)
- [78: How do you move server data from Redux to TanStack Query?](#78-how-do-you-move-server-data-from-redux-to-tanstack-query)
- [79: How do you migrate a Redux store to Zustand incrementally?](#79-how-do-you-migrate-a-redux-store-to-zustand-incrementally)
- [80: How do you run two state libraries side by side during a migration?](#80-how-do-you-run-two-state-libraries-side-by-side-during-a-migration)
- [81: How do you test components and stores that rely on TanStack Query?](#81-how-do-you-test-components-and-stores-that-rely-on-tanstack-query)
- [82: How do you test Redux slices and RTK Query endpoints?](#82-how-do-you-test-redux-slices-and-rtk-query-endpoints)
- [83: How do you handle errors from mutations and show them without losing the user's input?](#83-how-do-you-handle-errors-from-mutations-and-show-them-without-losing-the-users-input)
- [84: How do you design retry behavior for different kinds of queries?](#84-how-do-you-design-retry-behavior-for-different-kinds-of-queries)
- [85: How do you cancel an in-flight request with AbortSignal in TanStack Query?](#85-how-do-you-cancel-an-in-flight-request-with-abortsignal-in-tanstack-query)
- [86: How do you implement pagination and infinite scroll in the cache?](#86-how-do-you-implement-pagination-and-infinite-scroll-in-the-cache)
- [87: How do you keep a list cache consistent when an item is created or deleted?](#87-how-do-you-keep-a-list-cache-consistent-when-an-item-is-created-or-deleted)
- [88: How do you handle form state for a checkout address form with server validation?](#88-how-do-you-handle-form-state-for-a-checkout-address-form-with-server-validation)
- [89: How do you decide the polling interval for live data and back off when the tab is hidden?](#89-how-do-you-decide-the-polling-interval-for-live-data-and-back-off-when-the-tab-is-hidden)
- [90: What is the difference between refetchInterval polling and a push channel?](#90-what-is-the-difference-between-refetchinterval-polling-and-a-push-channel)
- [91: How do you use Suspense with server state in React?](#91-how-do-you-use-suspense-with-server-state-in-react)
- [92: How do you debug a store update that causes too many re-renders?](#92-how-do-you-debug-a-store-update-that-causes-too-many-re-renders)
- [93: How do you debug a query that does not refetch after a mutation?](#93-how-do-you-debug-a-query-that-does-not-refetch-after-a-mutation)
- [94: How do you use the TanStack Query devtools and Redux DevTools to find cache problems?](#94-how-do-you-use-the-tanstack-query-devtools-and-redux-devtools-to-find-cache-problems)
- [95: How do you handle authentication state and token refresh across queries?](#95-how-do-you-handle-authentication-state-and-token-refresh-across-queries)
- [96: How do you organize feature folders for stores, queries and components?](#96-how-do-you-organize-feature-folders-for-stores-queries-and-components)
- [97: How do you use context to inject a store instance per component tree?](#97-how-do-you-use-context-to-inject-a-store-instance-per-component-tree)
- [98: How do you use a signals library for fine-grained UI updates?](#98-how-do-you-use-a-signals-library-for-fine-grained-ui-updates)
- [99: Why should you avoid storing non-serializable values in Redux?](#99-why-should-you-avoid-storing-non-serializable-values-in-redux)
- [100: How do you handle concurrent edits from the same user in two open forms?](#100-how-do-you-handle-concurrent-edits-from-the-same-user-in-two-open-forms)

### Advanced Questions (101-150)

- [101: Design the state layer for a collaborative document editor.](#101-design-the-state-layer-for-a-collaborative-document-editor)
- [102: Design the state layer for an e-commerce shopping cart that works offline.](#102-design-the-state-layer-for-an-e-commerce-shopping-cart-that-works-offline)
- [103: Design the state layer for a live operations dashboard with thousands of updating metrics.](#103-design-the-state-layer-for-a-live-operations-dashboard-with-thousands-of-updating-metrics)
- [104: Design a client cache for a social feed with infinite scroll and real-time likes.](#104-design-a-client-cache-for-a-social-feed-with-infinite-scroll-and-real-time-likes)
- [105: How would you design a state layer that survives a WebSocket disconnect and reconnect?](#105-how-would-you-design-a-state-layer-that-survives-a-websocket-disconnect-and-reconnect)
- [106: How do you reconcile optimistic local state with a conflicting server version?](#106-how-do-you-reconcile-optimistic-local-state-with-a-conflicting-server-version)
- [107: How do you design conflict resolution with CRDTs or operational transforms in the client state?](#107-how-do-you-design-conflict-resolution-with-crdts-or-operational-transforms-in-the-client-state)
- [108: What are the failure modes of a client cache that serves stale data for too long?](#108-what-are-the-failure-modes-of-a-client-cache-that-serves-stale-data-for-too-long)
- [109: How do you design a cache eviction strategy for a long-running single page app?](#109-how-do-you-design-a-cache-eviction-strategy-for-a-long-running-single-page-app)
- [110: How do you bound memory usage when a store keeps a large normalized dataset?](#110-how-do-you-bound-memory-usage-when-a-store-keeps-a-large-normalized-dataset)
- [111: How do you partition a client store for a large app?](#111-how-do-you-partition-a-client-store-for-a-large-app)
- [112: How does React's concurrent rendering change how state updates are scheduled?](#112-how-does-reacts-concurrent-rendering-change-how-state-updates-are-scheduled)
- [113: What is tearing, and why does concurrent rendering make external stores vulnerable to it?](#113-what-is-tearing-and-why-does-concurrent-rendering-make-external-stores-vulnerable-to-it)
- [114: What are the internals of a selector-based subscription in Zustand?](#114-what-are-the-internals-of-a-selector-based-subscription-in-zustand)
- [115: How does Jotai's dependency graph decide which atoms to recompute?](#115-how-does-jotais-dependency-graph-decide-which-atoms-to-recompute)
- [116: How does TanStack Query deduplicate requests and share in-flight promises?](#116-how-does-tanstack-query-deduplicate-requests-and-share-in-flight-promises)
- [117: How does RTK Query track subscriptions and remove unused cache entries?](#117-how-does-rtk-query-track-subscriptions-and-remove-unused-cache-entries)
- [118: How does Redux middleware ordering affect side effects and rollbacks?](#118-how-does-redux-middleware-ordering-affect-side-effects-and-rollbacks)
- [119: How do you design undo and redo over a store with optimistic updates?](#119-how-do-you-design-undo-and-redo-over-a-store-with-optimistic-updates)
- [120: How do you handle a server that returns a 409 conflict after an optimistic write?](#120-how-do-you-handle-a-server-that-returns-a-409-conflict-after-an-optimistic-write)
- [121: What are the security risks of storing auth tokens in client state?](#121-what-are-the-security-risks-of-storing-auth-tokens-in-client-state)
- [122: What must never go into client-side storage, and why?](#122-what-must-never-go-into-client-side-storage-and-why)
- [123: How do you protect a client cache against cross-user data leaks on logout?](#123-how-do-you-protect-a-client-cache-against-cross-user-data-leaks-on-logout)
- [124: How do you guard against prototype pollution or injection when hydrating state from storage or the URL?](#124-how-do-you-guard-against-prototype-pollution-or-injection-when-hydrating-state-from-storage-or-the-url)
- [125: How do you version a persisted schema and migrate old data safely?](#125-how-do-you-version-a-persisted-schema-and-migrate-old-data-safely)
- [126: How do you design cross-tab sync that avoids feedback loops and lost writes?](#126-how-do-you-design-cross-tab-sync-that-avoids-feedback-loops-and-lost-writes)
- [127: How do you design an SSR state transfer that does not leak per-request data across users?](#127-how-do-you-design-an-ssr-state-transfer-that-does-not-leak-per-request-data-across-users)
- [128: How do you handle streaming SSR and Suspense boundaries with query data?](#128-how-do-you-handle-streaming-ssr-and-suspense-boundaries-with-query-data)
- [129: How do you measure re-render cost in a production app?](#129-how-do-you-measure-re-render-cost-in-a-production-app)
- [130: How do you set performance budgets for state updates in a large app?](#130-how-do-you-set-performance-budgets-for-state-updates-in-a-large-app)
- [131: How do you design the rollout of a migration from a global store to server-first state?](#131-how-do-you-design-the-rollout-of-a-migration-from-a-global-store-to-server-first-state)
- [132: Design a state layer for a multi-tenant admin app with role-based views.](#132-design-a-state-layer-for-a-multi-tenant-admin-app-with-role-based-views)
- [133: How do you choose between a state machine and a store for a checkout flow?](#133-how-do-you-choose-between-a-state-machine-and-a-store-for-a-checkout-flow)
- [134: How do you design XState actors that own async work and cancel it on exit?](#134-how-do-you-design-xstate-actors-that-own-async-work-and-cancel-it-on-exit)
- [135: How do you model an upload queue with retries and cancellation as state?](#135-how-do-you-model-an-upload-queue-with-retries-and-cancellation-as-state)
- [136: How do you handle clock skew and timestamps in optimistic and real-time state?](#136-how-do-you-handle-clock-skew-and-timestamps-in-optimistic-and-real-time-state)
- [137: How do you design a state layer that works offline first with a sync queue?](#137-how-do-you-design-a-state-layer-that-works-offline-first-with-a-sync-queue)
- [138: What are the failure modes of a refetch storm after reconnect, and how do you prevent it?](#138-what-are-the-failure-modes-of-a-refetch-storm-after-reconnect-and-how-do-you-prevent-it)
- [139: How do you observe state in production: logging, tracing and error boundaries?](#139-how-do-you-observe-state-in-production-logging-tracing-and-error-boundaries)
- [140: How do you handle partial failures when a mutation touches several entities?](#140-how-do-you-handle-partial-failures-when-a-mutation-touches-several-entities)
- [141: How do you design a cache key strategy that avoids collisions across locales and permissions?](#141-how-do-you-design-a-cache-key-strategy-that-avoids-collisions-across-locales-and-permissions)
- [142: How do you decide the boundary between the backend API shape and the client state shape?](#142-how-do-you-decide-the-boundary-between-the-backend-api-shape-and-the-client-state-shape)
- [143: How do you design a feature flag system that reads from the state layer?](#143-how-do-you-design-a-feature-flag-system-that-reads-from-the-state-layer)
- [144: How do you design a notification and toast system as state?](#144-how-do-you-design-a-notification-and-toast-system-as-state)
- [145: How do you test race conditions in state updates?](#145-how-do-you-test-race-conditions-in-state-updates)
- [146: What are the trade-offs of putting business rules in the client state layer?](#146-what-are-the-trade-offs-of-putting-business-rules-in-the-client-state-layer)
- [147: How do you design a state layer for a mobile web app with flaky networks?](#147-how-do-you-design-a-state-layer-for-a-mobile-web-app-with-flaky-networks)
- [148: How do you run several micro-frontends that share state?](#148-how-do-you-run-several-micro-frontends-that-share-state)
- [149: Walk through a design review for a new real-time collaborative feature. What do you check?](#149-walk-through-a-design-review-for-a-new-real-time-collaborative-feature-what-do-you-check)
- [150: What would you do if the state library you chose became unmaintained?](#150-what-would-you-do-if-the-state-library-you-chose-became-unmaintained)

---

# Easy Questions (1-50)

## 1: What is state in a front-end app, and why does managing it become a system design problem?

State is any data that can change over time and affects what the user sees or what the app does next. A small component can hold its state locally, but once several screens share data, poll a server, or survive a page reload, the question becomes where each piece lives, who may change it, and how changes reach the places that read it. That is a design problem because a wrong choice creates stale screens, duplicated logic and bugs that only show up under real network timing.

## 2: How do you classify state into UI, client, server, URL and form state?

A useful split has five groups. UI state covers things like an open menu or a selected tab. Client state is app data the browser owns, such as a cart draft or a theme preference. Server state is a copy of data owned by a backend and cached in the browser. URL state lives in the address bar, such as filters and page numbers. Form state holds user input and validation results. Each group has different owners, lifetimes and update rules, so each one usually gets a different tool.

## 3: What is the difference between server state and client state?

Server state is owned by another system. The browser only holds a copy that may be out of date, and it needs fetching, caching, refetching and invalidation. Client state is owned by the app itself, so the app is the source of truth and nothing needs to be fetched. Mixing the two in one store is a common mistake, because server data needs staleness rules that client data does not.

## 4: Why is UI state such as open modals and selected tabs usually kept local to the component?

UI state rarely matters outside the component that renders it. Keeping it local means it is created when the component mounts and cleaned up when it unmounts, with no global cleanup code. A global store for every toggle adds indirection, makes the store noisy, and triggers subscriptions in parts of the app that do not care.

## 5: When should state live in the URL instead of in a store?

Put state in the URL when a user should be able to share, bookmark or reload the exact view. Search filters, sort order, page number and selected record ID are good examples. The back button then works with those values for free. Keep purely transient state, such as hover or drag position, out of the URL because every change would create a history entry or a noisy navigation.

## 6: Why are form values often treated as their own category of state?

Form input changes on every keystroke, has validation rules, and must be reset, submitted and sometimes restored after an error. It also has a lifetime tied to the form, not to the app. Form libraries such as React Hook Form keep field values inside the form and only report what the rest of the app needs. Pushing each keystroke into a global store is usually slow and hard to reason about.

## 7: What is a single source of truth, and is it always a good goal in a front-end app?

A single source of truth means each fact is stored in one place, and other places derive or reference it. It prevents two copies from drifting apart. It is not always the right goal for server data, though, because the browser can never be the true source of server records. For server data, the realistic goal is one cache per query key, with clear rules for when that copy is refreshed.

## 8: What is the difference between a client cache and a client store?

A client cache holds copies of data that come from somewhere else, usually a server, and tracks metadata such as freshness, errors and in-flight requests. TanStack Query and RTK Query are cache-first libraries. A client store holds data the app owns and updates through actions, such as a Zustand store or a Redux slice for a wizard. Both live in memory in the browser, but they follow different rules for refetching and invalidation.

## 9: What does "lifting state up" mean, and when does it stop being enough?

Lifting state up means moving state to the nearest common parent of the components that need it, then passing it down as props. It is the right fix when two or three siblings share one value. It stops being enough when the state must reach a deep, unrelated part of the tree, or many components across different routes. At that point prop passing becomes noise and a store or context is a better fit.

## 10: What is a global store, and what does it cost when every component reads from it?

A global store is one object in memory that the whole app can read and update. The cost is coupling: a change to any part of the store can trigger reads everywhere. Libraries limit this with selectors, so a component only re-renders when the slice it reads changes. Without selectors, a single update can re-render most of the tree.

## 11: What is prop drilling, and how do context and stores solve it differently?

Prop drilling passes a value through several layers that do not use it, just so a deep child can read it. React context solves it by letting any descendant read a value without props in between. A store solves it by letting any component subscribe to a value directly. Context re-renders every consumer when its value changes, while a store with selectors can narrow updates to only the readers that need them.

## 12: What does React Context do well, and why is it a poor fit for frequently changing state?

Context is good for values that rarely change, such as the current user, theme or locale, and for injecting a store or a service into a subtree. It is a poor fit for values that change often because every component that calls useContext re-renders when the value changes, even if it only reads one field. Keeping the context value stable, or splitting it into several contexts, reduces the problem but does not remove it.

## 13: What is Redux Toolkit, and what problems does it solve in a large app?

Redux Toolkit is the official toolset for Redux. It provides configureStore with good defaults such as Immer for immutable updates and the Redux DevTools integration, createSlice to write reducers and action creators together, and createAsyncThunk for async work. It reduces the boilerplate that made older Redux code verbose. It is most useful when many features share state and the team needs predictable, traceable updates.

```javascript
import { configureStore, createSlice } from "@reduxjs/toolkit";

const cartSlice = createSlice({
  name: "cart",
  initialState: { items: [] },
  reducers: {
    itemAdded(state, action) {
      state.items.push(action.payload);
    },
  },
});

export const { itemAdded } = cartSlice.actions;
export const store = configureStore({ reducer: { cart: cartSlice.reducer } });
```

## 14: What is RTK Query, and how does it relate to Redux Toolkit?

RTK Query is a data fetching and caching layer that ships inside Redux Toolkit. You define endpoints with createApi, and it generates hooks that fetch, cache, deduplicate and refetch data. It stores results in the Redux store, so DevTools and middleware can see them. It is a good choice when the app already uses Redux and wants server state in the same store.

## 15: What is Zustand, and why does it fit small to mid-size stores?

Zustand is a small state library with a create function that returns a hook. A store is a plain object with state and actions, and components read it through selectors. It needs no provider, has little boilerplate and works outside React too. It suits apps that want global client state without the ceremony of Redux, although large teams sometimes miss the strict action discipline Redux enforces.

```javascript
import { create } from "zustand";

export const useCartStore = create((set) => ({
  items: [],
  addItem: (item) => set((state) => ({ items: [...state.items, item] })),
}));
```

## 16: What is Jotai, and how does its atom model differ from a single store?

Jotai models state as many small atoms. Each atom holds one value, and atoms can derive from other atoms. Components subscribe to the atoms they read, so there is no single big store to select from. This fits fine-grained state, such as per-row values in a table. It is less natural for state that must be serialized as one object, such as a whole app snapshot.

## 17: What is TanStack Query, and what does it manage that a store does not?

TanStack Query manages server state. It fetches data, caches it by query key, tracks freshness and loading states, retries failed requests, refetches on focus or reconnect, deduplicates identical requests, and removes unused cache entries after a set time. A store holds the value you give it. TanStack Query holds a value plus the rules for when it is stale and how to refresh it.

## 18: What is a query key, and why does it matter for caching?

A query key is an array that identifies a cached query. TanStack Query compares keys by value, so `["products", { category: "shoes" }]` and `["products", { category: "bags" }]` are separate cache entries. Every input the request depends on must appear in the key. If the key leaves out a filter, two different results share one cache entry and users see the wrong data.

## 19: What are stale time and garbage collection time in TanStack Query v5?

Stale time is how long cached data counts as fresh. While it is fresh, TanStack Query returns the cache without refetching when a component mounts. Garbage collection time, set with `gcTime`, is how long unused cache entries stay in memory after no component reads them. Stale time controls freshness. Garbage collection time controls memory use. Both are set per query or as defaults on the QueryClient.

## 20: What does gcTime replace in TanStack Query v5?

In v5, `gcTime` replaces `cacheTime`. The rename was made because the option controls when an unused entry is garbage collected, not how long data is cached in general. Teams upgrading from v4 need to rename the option in their defaults and queries. The v5 migration guide lists this and the other breaking changes.

## 21: What is a mutation, and how does it differ from a query?

A query reads data and can run many times with no side effects. A mutation changes data on the server, such as creating an order or updating a profile. In TanStack Query, `useMutation` runs the change and gives you hooks to update or invalidate the cache afterward. Mutations are not cached or deduplicated the way queries are, so each call is a real write.

## 22: What are derived values, and where should they be computed?

A derived value is computed from other state, such as a cart total computed from line items. Deriving it on read avoids storing a copy that can drift out of date. Compute derived values in a selector, a memoized function, or a computed atom, close to where they are read. Store them only when computing them is expensive and the input changes rarely.

## 23: What is a selector, and why do selectors matter for re-renders?

A selector is a function that takes the store state and returns the part a component needs. Libraries compare the returned value each time the store changes. If the value is the same, the component does not re-render. Good selectors make re-renders proportional to what changed. Bad selectors that return new objects each time can cause extra renders or loops.

## 24: What is hydration in the context of client state and server-rendered pages?

Hydration is the step where React attaches event handlers and state to HTML that the server already rendered. For state, it means the client must start with the same data the server used, or the first render will not match the HTML and React will warn or patch the mismatch. Libraries offer ways to pass server data into the client cache or store so hydration matches.

## 25: What is persistence, and what should you avoid persisting?

Persistence saves state to storage such as localStorage or IndexedDB so it survives a reload. It suits preferences, drafts and some UI settings. Avoid persisting server data unless you have a clear refresh rule, because it goes stale. Never persist secrets, access tokens in readable storage, or personal data the app does not need after a session ends.

## 26: What is normalization, and why do apps normalize entities?

Normalization stores each entity once, keyed by ID, and refers to it by ID everywhere else. A list of orders and a detail view of one order both point to the same record, so an update in one place shows up in the other. Without normalization, the same product can appear in five cached responses with five different versions, and some stay stale after an update.

```javascript
// Normalized shape: entities by id, plus an ordered list of ids
const state = {
  users: { byId: { 1: { id: 1, name: "Ana" } }, allIds: [1] },
  posts: { byId: { 10: { id: 10, authorId: 1, title: "Hi" } }, allIds: [10] },
};
```

## 27: What is an optimistic update?

An optimistic update changes the UI as if the server had already accepted a write, then sends the request. If the request succeeds, the UI stays as it is. If it fails, the app rolls back to the saved value and shows an error. It makes actions such as liking a post feel instant, but it needs a rollback plan and a clear rule for what the user sees while the request is pending.

## 28: What is a state machine, and when is one more useful than a boolean flag set?

A state machine is a set of named states, the events that move between them, and the allowed transitions. It is more useful than booleans when the valid combinations are limited, such as idle, loading, success and error. Several boolean flags such as `isLoading` and `isError` can be true at the same time, which is a bug waiting to happen. A machine makes illegal combinations impossible to reach.

## 29: What are signals, and how do they differ from React state?

Signals are reactive values that track which computations read them and update only those computations. A signal change does not re-render a component tree. It updates the parts of the UI that read the value, often directly in the DOM. React state re-runs the component function and reconciles the output. Signals suit highly interactive views with many small updates, and libraries such as `@preact/signals-react` bring them to React.

## 30: What is cross-tab synchronization?

Cross-tab synchronization keeps state consistent when the same user has the app open in several tabs. A tab that changes shared state sends a message, and other tabs apply it. Typical channels are the BroadcastChannel API and the `storage` event. It matters for things like sign-out, a shared cart, or a theme change. Without it, one tab can keep showing a signed-in view after another tab has logged out.

## 31: What does "server cache" mean compared with a server database?

The server database is the source of truth. A server cache is a copy stored closer to the user, such as the browser cache in TanStack Query or RTK Query. It answers reads quickly and can be stale. The client must treat its copy as a view of the data, with a clear refresh policy, and must not assume its copy is current after a delay.

## 32: What is a loading, error and empty state, and why should each be modelled explicitly?

Loading, error and empty are three different states that a screen can be in, and each needs its own UI. Treating them as one "no data" case leads to blank screens that look broken. Server cache libraries expose these states directly, for example `isPending`, `isError` and the data itself. Model them so each screen has a clear branch for each state.

## 33: Why do controlled and uncontrolled inputs matter for state design?

A controlled input takes its value from React state and reports changes through an event handler, so the app always knows the value. An uncontrolled input keeps its value in the DOM and is read through a ref when needed. Controlled inputs suit validation and live previews. Uncontrolled inputs suit large forms where reading every keystroke into state would cost re-renders.

## 34: What is the role of middleware in a Redux store?

Middleware sits between dispatching an action and the reducer. It can log actions, handle side effects, delay actions or cancel them. Redux Toolkit includes thunk support by default and a listener middleware for reacting to actions. Middleware is where cross-cutting rules live, such as analytics events or retry logic, so reducers stay pure.

## 35: What are the main re-render triggers in React that state design affects?

A component re-renders when its own state changes, when its parent re-renders with new props, when a context it reads changes, or when an external store it subscribes to reports a new value. State design controls the last two most directly. Keeping state close to its readers, narrowing selectors and avoiding a single context for everything are the most effective ways to limit unneeded renders.

## 36: What is a reducer?

A reducer is a pure function that takes the current state and an action and returns the next state. It never mutates its input in plain JavaScript, and it has no side effects such as network calls. Redux uses reducers for every slice. Redux Toolkit lets you write reducers that look like mutations because Immer produces the immutable result for you.

## 37: What is the difference between a store slice and a feature module?

A store slice is one part of the global state, such as `cart` or `auth`. A feature module is a folder that groups everything for one feature: components, hooks, API calls and the state it owns. A feature can own one slice, several, or none. Keeping state inside the feature module makes deletion and ownership clearer than a flat `store/` folder full of unrelated reducers.

## 38: What is a query invalidation?

Invalidation marks cached data as stale so it is refetched the next time it is needed or the next time a component using it mounts. In TanStack Query, `queryClient.invalidateQueries` takes a query key prefix and marks every matching query. It is the usual way to refresh a list after a create or delete, because it asks the server for the current state instead of guessing it.

## 39: Why do Redux actions matter for debugging?

An action is a plain object with a type and a payload that records something that happened. Because every state change goes through an action, the log of actions tells you how the store got to its current state. Redux DevTools replays these actions, which makes bugs reproducible. Actions named after events such as `orderPlaced` read better than names that describe a setter.

## 40: How do you tell whether a piece of state is an input or a cached copy of server data?

Ask whether the app would lose the value on reload and whether the server could change it without the app knowing. An input, such as a draft in a form, is owned by the user and the app. A cached copy has a source elsewhere, so it needs a key, a freshness rule and a refetch path. Mixing the two creates bugs where drafts get overwritten by refetches.

## 41: What is immutability, and why do most state libraries depend on it?

Immutability means you never change an existing object or array in place. You create a new one with the changes. Libraries rely on this because they detect changes by comparing references. If you mutate an object in place, the reference stays the same, so selectors and React skip the update. Immer and Redux Toolkit let you write mutating code that produces new objects.

## 42: What are devtools for state libraries, and what do they show you?

Devtools record state changes and let you inspect each step. Redux DevTools shows actions, state diffs and time travel. The TanStack Query devtools show each query key, its status, its cached data and when it was last fetched. Zustand supports the Redux DevTools protocol through its devtools middleware. Good devtools turn "why is this stale?" into a question you can answer from the screen.

## 43: What does a retry policy do for server state?

A retry policy repeats a failed query a set number of times, usually with increasing delays. It helps with brief network drops or a server that is restarting. It should not retry validation errors or 4xx responses, because repeating them will fail the same way. TanStack Query retries queries three times by default with exponential delay and lets you set `retry` and `retryDelay`.

## 44: What is prefetching, and where does it fit in a state design?

Prefetching loads data into the cache before a user needs it, such as when they hover over a link. It makes navigation feel instant. In TanStack Query you call `queryClient.prefetchQuery` with the same key and function the real query uses, so the later read finds the cache filled. It adds requests, so limit it to likely next steps.

## 45: Do you always need a provider for a state library?

No. Zustand stores are module-level and work without a provider, which is one of its selling points. Redux and TanStack Query need a provider, `<Provider store={store}>` and `<QueryClientProvider client={queryClient}>`, so hooks can find the store or cache. A provider also makes tests easier, because each test can create a fresh instance.

## 46: What is the difference between global and scoped stores?

A global store is one instance for the whole app. A scoped store is created per subtree, often through context, so each instance has its own state. Scoped stores suit components that can appear many times with separate state, such as a dashboard widget or an editor tab. Global stores suit values that must be shared everywhere, such as the signed-in user.

## 47: What is a store subscription?

A subscription is a registration that tells the store to call a listener when the state changes. React hooks such as those from Zustand and Redux subscribe on your behalf and unsubscribe on unmount. Subscriptions are the reason a component updates without a parent re-render. Forgetting to unsubscribe in custom code causes memory leaks and stale callbacks.

## 48: How does a Redux Toolkit createSlice reducer differ from a plain reducer?

A plain reducer is a function with a switch statement that you write by hand. `createSlice` generates the action creators and action types from the reducer keys, and its reducers can be written as mutations because Immer turns them into immutable updates. The output is still a normal reducer, so plain reducers and slices can live in the same store.

## 49: How do you decide between Zustand and Redux Toolkit for a new app?

Choose Redux Toolkit when the team wants strict action patterns, DevTools history, middleware and RTK Query in one toolset, usually for larger apps with many contributors. Choose Zustand when the state is small to medium, the team wants little ceremony, and the app does not need an action log. Either works for server state if you pair it with TanStack Query, so the choice is mostly about client state style.

## 50: What is the stale-while-revalidate pattern?

Stale-while-revalidate returns the cached value immediately, even if it is stale, and refreshes it in the background. The user sees data at once, then the screen updates when the new response arrives. TanStack Query and RTK Query both work this way by default. It trades a brief chance of showing old data for a fast first paint.

# Moderate Questions (51-100)

## 51: How do you split server state and client state when a page uses both?

Keep each type in its own tool. Fetch the product list with TanStack Query, and keep the selected filter tab in a store or in the URL. Components then read server data from the query hook and UI choices from client state. Avoid copying server data into a store to read it elsewhere. Read it from the query with the same key, so there is one cached copy.

## 52: How do you normalize entities in Redux Toolkit with createEntityAdapter?

`createEntityAdapter` gives you a slice shape with `ids` and `entities`, plus generated selectors and reducer helpers such as `setAll`, `upsertMany` and `removeOne`. You pass it to `createSlice` through the `extraReducers` or by writing the reducers yourself. It removes the boilerplate of normalizing by hand, and its selectors keep reads consistent.

```javascript
import { createEntityAdapter, createSlice } from "@reduxjs/toolkit";

const postsAdapter = createEntityAdapter({
  sortComparer: (a, b) => b.createdAt.localeCompare(a.createdAt),
});

const postsSlice = createSlice({
  name: "posts",
  initialState: postsAdapter.getInitialState(),
  reducers: {
    postsReceived: postsAdapter.setAll,
    postRemoved: postsAdapter.removeOne,
  },
});
```

## 53: When do you normalize data in a client cache, and when is nesting fine?

Normalize when the same entity appears in several places, when it changes independently, or when edits must reach every view. Nesting is fine for data that is read once as a whole, such as a receipt with its line items, and never updated on its own. Normalizing everything adds lookups and code, so choose it for shared, mutable entities only.

## 54: How do you structure query keys for hierarchical invalidation?

Put the most general part first and the most specific last, such as `["orders"]`, `["orders", "list", filters]` and `["orders", "detail", id]`. Then `invalidateQueries({ queryKey: ["orders"] })` refreshes every order query, while `{ queryKey: ["orders", "detail", id] }` refreshes one. Use a key factory object so every component builds keys the same way, and so a typo does not create a silent cache miss.

```javascript
export const orderKeys = {
  all: ["orders"],
  lists: () => [...orderKeys.all, "list"],
  list: (filters) => [...orderKeys.lists(), filters],
  detail: (id) => [...orderKeys.all, "detail", id],
};
```

## 55: How do you implement an optimistic update with rollback in TanStack Query v5?

Use `useMutation` with `onMutate` to cancel outgoing refetches, snapshot the cache, and write the optimistic value. Return the snapshot as context. In `onError`, restore it from the context. In `onSettled`, invalidate the query so the cache matches the server. Cancel the refetch first, or an in-flight response can overwrite the optimistic value.

```javascript
const likeMutation = useMutation({
  mutationFn: (postId) => api.likePost(postId),
  onMutate: async (postId) => {
    await queryClient.cancelQueries({ queryKey: postKeys.detail(postId) });
    const previous = queryClient.getQueryData(postKeys.detail(postId));
    queryClient.setQueryData(postKeys.detail(postId), (old) => ({
      ...old,
      liked: true,
    }));
    return { previous };
  },
  onError: (_err, postId, context) => {
    queryClient.setQueryData(postKeys.detail(postId), context.previous);
  },
  onSettled: (_data, _err, postId) => {
    queryClient.invalidateQueries({ queryKey: postKeys.detail(postId) });
  },
});
```

## 56: How do you implement an optimistic update in RTK Query?

RTK Query endpoints can run `onQueryStarted` in a mutation. Inside it, call `dispatch(api.util.updateQueryData("getPost", id, (draft) => { ... }))` to change a cached query right away and get a patch result. If the mutation rejects, call `patchResult.undo()`. The pattern mirrors TanStack Query's approach, but the cache lives in the Redux store, so DevTools shows each patch.

## 57: What goes wrong with optimistic updates when two mutations race, and how do you handle it?

Two quick changes to the same record can resolve out of order. If the first request fails after the second succeeds, rolling back to the first snapshot erases the second change. A fix is to queue writes per entity so only one is in flight, or to roll back by re-applying the server state after all pending writes settle. Count pending mutations per key and skip rollbacks that are no longer the latest.

## 58: How do you invalidate the cache after a mutation, and what are the trade-offs versus direct cache writes?

Invalidation is simple and always correct for what the server returns, but it costs an extra request and a brief stale view. A direct write with `setQueryData` updates the screen at once and saves a request, but it duplicates server logic in the client, so computed fields may be wrong. Use direct writes for simple, predictable changes and invalidation for anything with server-side rules.

## 59: How do you push real-time updates into the TanStack Query cache with WebSocket messages?

Open one socket per app, not per component. When a message arrives, call `queryClient.setQueryData` for the matching key, or `invalidateQueries` if the message only says something changed. Keep the handler outside React where possible, and close the socket on sign-out. This keeps every screen that reads the key in sync without polling.

```javascript
socket.onmessage = (event) => {
  const message = JSON.parse(event.data);
  if (message.type === "order.updated") {
    queryClient.setQueryData(orderKeys.detail(message.order.id), message.order);
  }
};
```

## 60: How do you push real-time updates into an RTK Query cache?

Use `updateCachedData` inside `onCacheEntryAdded` in an endpoint. That function waits for the first cache entry, then lets you listen to a socket or stream and update the draft as messages arrive. It must await `cacheEntryRemoved` before closing the connection, so the socket stops when no component reads the query.

## 61: How do you apply server-sent events or WebSocket messages to a Zustand store without re-rendering the whole app?

Call `set` with a narrow update for the one record that changed, and make sure components read it through selectors. Zustand only re-renders a component when its selected value changes, so a message for one order updates only the order card. Avoid selecting the whole state object in components that read one field.

## 62: How do you persist Zustand state with the persist middleware and versioning?

Wrap the store in `persist` with a `name` for the storage key, `partialize` to choose the fields to save, and `version` with `migrate` to upgrade old saved shapes. `createJSONStorage` lets you pick the storage engine. Without a version bump, a change to the stored shape can crash the app for returning users.

```javascript
import { create } from "zustand";
import { persist, createJSONStorage } from "zustand/middleware";

export const usePrefs = create(
  persist((set) => ({ theme: "light", setTheme: (theme) => set({ theme }) }), {
    name: "prefs",
    version: 2,
    storage: createJSONStorage(() => localStorage),
    partialize: (state) => ({ theme: state.theme }),
  }),
);
```

## 63: How do you handle hydration mismatches when persisted state loads after the first render?

Storage is read after the first render in some setups, so the first HTML and the first client render disagree. Options are to render a placeholder until the store reports it has hydrated, which the persist API exposes through `useStore.persist.hasHydrated()` and `useStore.persist.onFinishHydration()`, or to avoid reading storage during render. Show a neutral state until the value is known, so the UI does not flash or throw a mismatch warning.

## 64: How do you transfer server state from the server to the client in an SSR app with TanStack Query?

On the server, create a new QueryClient per request, prefetch the queries the page needs, then dehydrate it with `dehydrate`. Pass the result to `<HydrationBoundary state={dehydrate(queryClient)}>` on the page. The client then starts with the same cache, so no refetch happens on mount. Never share one QueryClient between requests on the server, or one user's data can leak into another user's response.

## 65: How do you pass RTK store state from server to client during SSR?

Create a store per request on the server, dispatch the actions that load the page data, and serialize `store.getState()` into the HTML as a preloaded state. The client creates its store with that preloaded state. Because each request gets its own store, data stays separate per user. RTK Query follows the same rule: the API slice state is part of the preloaded state.

## 66: How do you use Jotai's atomWithStorage for persistence?

`atomWithStorage` from `jotai/utils` returns an atom that reads and writes a storage key. It handles JSON conversion and syncs across tabs for the default storage. Use it for small preferences, and keep the atom's value shape stable, since changing it invalidates what users already have saved.

```javascript
import { atomWithStorage } from "jotai/utils";

export const sidebarOpenAtom = atomWithStorage("sidebar-open", true);
```

## 67: How do you write derived selectors with createSelector and avoid recomputation?

`createSelector` from Reselect, which Redux Toolkit re-exports, memoizes a function that depends on input selectors. It recomputes only when one of the inputs changes by reference. Use it for expensive derived data such as filtered and sorted lists. Pass parameters through a factory when a selector needs an argument, so each component gets its own memoized instance.

## 68: How do you avoid unnecessary re-renders with Zustand selectors and useShallow?

Select only the fields a component reads, such as `useStore((s) => s.count)`. When a selector must return several fields, return a new object and wrap the selector with `useShallow` from `zustand/react/shallow`, so the comparison is by field rather than by object identity. In Zustand v5, a selector that returns a new object without `useShallow` can trigger a render loop.

```javascript
import { useShallow } from "zustand/react/shallow";

const { items, total } = useCartStore(
  useShallow((s) => ({ items: s.items, total: s.total })),
);
```

## 69: How do you prevent re-renders in Redux with useSelector equality checks?

`useSelector` accepts an equality function as its second argument. The default is reference equality. You can pass `shallowEqual` from react-redux when the selector returns a plain object, so the component updates only when its fields change. For derived data, memoize the selector instead, since an equality check cannot avoid recomputing the value.

## 70: What is the role of React.memo, useMemo and useCallback when state changes often?

`React.memo` skips a child re-render when its props are shallowly equal. `useMemo` caches an expensive value between renders, and `useCallback` keeps a function reference stable so memoized children do not re-render. They help only when the expensive part is real and the props are stable. Fixing the state shape or the selectors first usually removes the need for them.

## 71: How do Jotai atoms limit re-renders compared with a single context value?

A component that calls `useAtomValue` on one atom re-renders only when that atom changes. A context holding one object re-renders every consumer when any field changes, unless you split it. Atoms give fine-grained subscriptions by default, which makes them a strong fit for grids and lists where each row owns a value.

## 72: How do you model a multi-step form with a state machine?

List the steps and the events that move between them, such as `NEXT`, `BACK` and `SUBMIT`. Each step is a state, and guards block illegal moves, such as submitting before validation passes. The form's data lives in the machine's context. This keeps the step logic out of components and makes the valid paths easy to test.

## 73: How do you use XState with React to replace boolean flags?

Define the machine with `setup` and `createMachine`, then create an actor with `createActor` or the `useActor` and `useSelector` hooks from `@xstate/react`. Read `snapshot.matches("submitting")` instead of checking several flags. Use `useSelector` to subscribe to a slice of the snapshot so the component only re-renders when that part changes.

## 74: How do you sync state between tabs with the BroadcastChannel API?

Create a `BroadcastChannel` with a shared name in each tab. When a tab changes shared state, post a message with the new value or a change event. Each tab listens and applies the message to its own store. Ignore messages that originate from the same tab, and do not treat the message as authoritative if the server has a different version.

```javascript
const channel = new BroadcastChannel("cart");

export function publishCart(items) {
  channel.postMessage({ type: "cart.changed", items });
}

channel.onmessage = (event) => {
  if (event.data.type === "cart.changed")
    cartStore.setState({ items: event.data.items });
};
```

## 75: How do you sync state between tabs with the storage event?

The `storage` event fires in every other tab when localStorage changes. Listen on `window` and read the changed key from `event.key` and `event.newValue`. It works in older browsers and needs no extra channel. Its limits are that it fires only for other tabs, not the one that wrote, and that values are strings, so you must parse them.

## 76: How do you choose a state library for a team of ten developers?

Start from the state types, not from a library. List which state is server data, which is client data, and which needs a strict history. Then pick the smallest set that covers each type, usually TanStack Query for server state plus Zustand or Redux Toolkit for client state. Weigh team familiarity, DevTools needs, bundle size and how many people will write new features, and write the decision down so it can be revisited.

## 77: What questions should you ask before adopting a global store?

Ask whether the state is really shared by distant components, whether props or the URL would do, and whether the data comes from the server, in which case a query cache may be the better home. Ask who will own each slice, how updates are tested, and how the store will be reset on logout. A store with no owners tends to collect unrelated state until nobody can change it safely.

## 78: How do you move server data from Redux to TanStack Query?

Migrate one resource at a time. Create a query hook that calls the same API, keep the Redux slice read-only for the old screens, and switch each screen to the new hook. Once no screen reads the old slice, delete its thunks and reducers. Run both during the transition, and make sure invalidations from mutations reach both caches.

## 79: How do you migrate a Redux store to Zustand incrementally?

Move one feature slice at a time. Create a Zustand store with the same state shape and actions, then have the old Redux action creators dispatch into the new store through a bridge, or have components read from the new store directly for migrated features. Remove the Redux slice once its readers are gone. Keep the Redux store alive until the last slice moves, so the app keeps working between steps.

## 80: How do you run two state libraries side by side during a migration?

Keep the boundary clear. Each feature uses one library, and a small adapter file bridges any values that must cross. Avoid copying the same state into both libraries and keeping them in sync by hand, because that doubles the bug surface. Write down which library owns each feature, and add a lint rule or review check so new code uses the chosen one.

## 81: How do you test components and stores that rely on TanStack Query?

Create a new QueryClient per test with `retry: false` and `gcTime: 0`, and wrap the component in `QueryClientProvider`. Mock the network with a tool such as MSW rather than mocking the hook, so the real query logic runs. Wait for the UI with `findBy` queries or `waitFor`, not with fixed timeouts.

## 82: How do you test Redux slices and RTK Query endpoints?

Test slice reducers as plain functions: give a state and an action, check the result. For RTK Query, build a store with the API middleware and reducer, dispatch the endpoint, and assert on the cache with `api.endpoints.getPost.select(id)(store.getState())`. Mock HTTP at the network layer so the real `fetchBaseQuery` path runs.

## 83: How do you handle errors from mutations and show them without losing the user's input?

Keep the form values in form state, not in the mutation result, so a failure does not clear them. Show the error next to the form, using `mutation.error` or the error returned from the mutation. Map server validation errors to fields, and keep a generic fallback for unknown failures. Do not reset the form in `onError`.

## 84: How do you design retry behavior for different kinds of queries?

Retry reads that are safe to repeat, such as GET requests, with a short exponential backoff. Do not retry writes unless the server supports idempotency keys, or the write could happen twice. Skip retries for 4xx responses, except perhaps 408 and 429 with a delay. Set `retry` per query or on the mutation, not one value for everything.

```javascript
useQuery({
  queryKey: orderKeys.list(filters),
  queryFn: () => api.listOrders(filters),
  retry: (failureCount, error) => error.status >= 500 && failureCount < 2,
});
```

## 85: How do you cancel an in-flight request with AbortSignal in TanStack Query?

TanStack Query passes a `signal` in the query function context. Forward it to `fetch`, and the request is aborted when the query is cancelled or when the component that needed it unmounts. Without the signal, the request still finishes and its result is ignored, so the network and server still do the work.

```javascript
useQuery({
  queryKey: postKeys.detail(id),
  queryFn: ({ signal }) =>
    fetch(`/api/posts/${id}`, { signal }).then((r) => r.json()),
});
```

## 86: How do you implement pagination and infinite scroll in the cache?

Use `useInfiniteQuery` with `initialPageParam` and `getNextPageParam`. Each page is cached under the same key, and `data.pages` holds them in order. Keep the page size and filters in the key, so changing a filter starts a new list. In v5, `initialPageParam` is required, and TanStack Query does not infer it for you.

## 87: How do you keep a list cache consistent when an item is created or deleted?

After a create, add the new item to the list cache with `setQueryData` or invalidate the list keys. After a delete, remove the item from every list and clear its detail key with `removeQueries`. Invalidating lists is the safe default, because filtered and paged lists may have different membership than a simple insert suggests.

## 88: How do you handle form state for a checkout address form with server validation?

Keep the field values in the form library, such as React Hook Form. Validate format on the client, then send the address to the server for checks such as delivery area or tax rules. Map server errors to fields by name. Save the confirmed address to the cart or order query only after the server accepts it.

## 89: How do you decide the polling interval for live data and back off when the tab is hidden?

Pick the interval from how fast the data changes and how many clients poll it. TanStack Query's `refetchInterval` can take a function that returns `false` when the tab is hidden, using `document.visibilityState`, so background tabs stop requesting. Add a longer interval after errors, so a failing server gets fewer requests.

```javascript
useQuery({
  queryKey: ["metrics"],
  queryFn: fetchMetrics,
  refetchInterval: () =>
    document.visibilityState === "visible" ? 5000 : false,
});
```

## 90: What is the difference between refetchInterval polling and a push channel?

Polling asks the server for updates on a timer, so it wastes requests when nothing changed and reacts late when something does. A push channel, such as WebSocket or SSE, sends updates only when the server has them. Push is better for frequent or time-sensitive changes. Polling is simpler, works through firewalls and proxies, and suits data that changes slowly.

## 91: How do you use Suspense with server state in React?

Use `useSuspenseQuery` from TanStack Query, which throws a promise while loading so a `Suspense` boundary can show a fallback. The data is always defined in the component, which removes loading branches. Wrap the boundary close to the component, and pair it with an error boundary, because `useSuspenseQuery` throws errors up the tree.

## 92: How do you debug a store update that causes too many re-renders?

Start with React DevTools' profiler and "why did this render" output. Check each selector: a selector that returns a new object or array every call is the most common cause. Look for context values created inline, and for components that subscribe to the whole store. Move the subscription down to the leaf that reads the value, then confirm the renders drop.

## 93: How do you debug a query that does not refetch after a mutation?

Compare the query key used by the query with the key used in the invalidation. A key that includes an extra filter or a different ID will not match, and `invalidateQueries` will do nothing visible. Check that the mutation's `onSuccess` or `onSettled` runs, and check `staleTime` in case the query is still fresh and a refetch is not triggered until the data is needed again.

## 94: How do you use the TanStack Query devtools and Redux DevTools to find cache problems?

The TanStack Query devtools show each query key, its status, its data and its freshness, so you can see whether a key is stale, fetching or inactive. Redux DevTools shows every action and state diff, which helps when a slice gets a wrong value. Use the query view to find keys that should match, and the action log to confirm when a write happened.

## 95: How do you handle authentication state and token refresh across queries?

Keep the signed-in user in a small client store, and let the HTTP layer attach the token. When a request returns 401, run one shared refresh call and queue other requests until it finishes, so several queries do not refresh the token at once. If the refresh fails, clear the user store and the query cache, then redirect to sign-in.

## 96: How do you organize feature folders for stores, queries and components?

Group files by feature: components, hooks, query keys, API calls and store slices in one folder such as `features/orders/`. Export a small public surface from an index file, and keep internal helpers private. This makes ownership clear and lets a feature be moved or deleted without searching the whole app.

## 97: How do you use context to inject a store instance per component tree?

Create the store with a factory, put the instance in a context through a provider, and read it with a hook that throws if it is missing. Each provider call creates its own store, so two editors on one page keep separate state. Pair the factory with `useStore` from Zustand, which reads the context and applies a selector.

```javascript
const EditorStoreContext = createContext(null);

export function EditorProvider({ children }) {
  const [store] = useState(() => createEditorStore());
  return (
    <EditorStoreContext.Provider value={store}>
      {children}
    </EditorStoreContext.Provider>
  );
}
```

## 98: How do you use a signals library for fine-grained UI updates?

Create a signal for each value that changes often, such as a cursor position or a playback time. Read the signal's `.value` in the JSX where it is shown, and the library updates only that text node or attribute. This avoids re-running the component for each change. Keep signals out of data that needs to be serialized, and read them through the library's hooks or components so React and the signal stay in sync.

## 99: Why should you avoid storing non-serializable values in Redux?

Redux expects state and actions to be plain data, so they can be logged, replayed and saved. Classes, Promises, functions and DOM nodes break time-travel debugging and persistence. Redux Toolkit warns in development when a non-serializable value appears in the store. Keep such values in refs, or in a separate module that the store does not hold.

## 100: How do you handle concurrent edits from the same user in two open forms?

Track a version or an updated-at field from the server on each record, and send it with every save. The server rejects a write whose version is older, and the form shows a conflict message with the latest data. Do not silently overwrite the second form's changes, and do not refetch on focus in a way that erases what the user is typing.

# Advanced Questions (101-150)

## 101: Design the state layer for a collaborative document editor.

Split the state into three layers. The document content is shared and changes constantly, so it lives in a CRDT or operational-transform model, with the editor reading and writing through it. Presence (cursors, selections, who is online) is ephemeral and lives in a separate store that is never persisted. Document metadata such as title and permissions is server state in a query cache. Local UI state such as toolbar and panel visibility stays in components or a small store. Each layer has a different sync rule, so mixing them in one store makes updates hard to reason about.

## 102: Design the state layer for an e-commerce shopping cart that works offline.

The cart is client state that must survive reloads and offline use, so persist it to IndexedDB or localStorage with a version number. Each add or remove is applied locally at once and appended to a sync queue. When the network returns, the queue is sent in order, with an idempotency key per operation. The server returns authoritative prices and stock, and the client replaces its line items and shows any changes such as a price update or an out-of-stock item.

## 103: Design the state layer for a live operations dashboard with thousands of updating metrics.

Stream updates over one WebSocket and batch them, for example into one flush per animation frame. Store metrics in a normalized map keyed by metric ID, and let each widget subscribe to its own key through selectors or atoms, so an update re-renders only the widgets that show it. Keep historical series in a separate cache that is refreshed on a timer. Throttle the chart redraws, and drop the stream's oldest points once a retention limit is reached.

## 104: Design a client cache for a social feed with infinite scroll and real-time likes.

Use an infinite query keyed by the feed type, with pages stored in order. Normalize posts by ID in a separate cache so a like updates the post wherever it appears, including on a profile page that uses the same post. The like button uses an optimistic update with rollback. Real-time like counts come from a socket that writes to the post entity. Pages and posts have separate lifetimes, so a page refresh does not discard a post the user has just liked.

## 105: How would you design a state layer that survives a WebSocket disconnect and reconnect?

Track the connection status as its own state, with values such as connecting, open and closed. Use exponential backoff for reconnects with jitter, so many clients do not reconnect at once. On reconnect, send the last sequence number or timestamp and ask the server for missed events. If the gap is too large, invalidate the affected queries and refetch. Show the status in the UI, and do not mark data as live while the socket is closed.

## 106: How do you reconcile optimistic local state with a conflicting server version?

Keep the local change as a pending operation rather than a final value. When the server responds with a different version, decide the rule by field type: for simple fields, the server's value can win and the user is told; for text, a merge may be needed. Show the difference rather than silently changing what the user typed. After resolution, drop the pending operation and set the cache to the server's version.

## 107: How do you design conflict resolution with CRDTs or operational transforms in the client state?

A CRDT such as Yjs or Automerge gives each replica a merge function that always converges, so writes can happen offline and sync later. Operational transform needs a central server to order and rewrite operations. In the client, the CRDT document is the source of truth for the shared content, and the React state is a derived view updated on change events. Avoid storing a second copy of the document in a store, since it will drift from the CRDT.

## 108: What are the failure modes of a client cache that serves stale data for too long?

Users act on old prices, old stock or old permissions. A stale permission can let a user see a page they can no longer access, and a stale balance can allow an overdraft attempt that the server rejects with a confusing error. Mitigate with shorter stale times for sensitive data, invalidation after writes that affect it, and server-side checks on every write. The cache should never be the only guard for security or money.

## 109: How do you design a cache eviction strategy for a long-running single page app?

Set `gcTime` for queries by how often they are reused. Remove entries for resources the user has left, such as a closed detail page, after a short delay. Cap the number of stored pages in an infinite query with a maximum, and trim older pages as the user scrolls away. Track memory with the browser's performance tools during long sessions, because a cache that grows without limit causes slowdowns that appear only after hours.

## 110: How do you bound memory usage when a store keeps a large normalized dataset?

Load only the rows the user can see, and page in the rest. Keep entities in a normalized map, but drop entities that no view references, using reference counts or a sweep. Store large binary or text payloads outside the store, in IndexedDB or a Blob, and keep only their keys in state. Measure heap size with a long-session test before shipping.

## 111: How do you partition a client store for a large app?

Split the store by feature domain, so each domain owns its slice, actions and selectors. Cross-domain reads go through a public selector, not through another domain's internal shape. Use a registration step for lazily loaded features so their state is added when the route loads, as `combineSlices` in Redux Toolkit 2 does. Partitioning keeps code ownership clear and limits the blast radius of a change.

## 112: How does React's concurrent rendering change how state updates are scheduled?

With concurrent features, React can start a render, pause it, and throw it away if a more urgent update arrives. Updates can be marked as transitions, which lets urgent input stay responsive while slow work continues. This means render functions must be pure, because they may run more than once. For external stores, the library must read state in a way that stays consistent across these pauses.

## 113: What is tearing, and why does concurrent rendering make external stores vulnerable to it?

Tearing happens when different parts of the UI show different values of the same store during one render. It can happen when a store changes while a concurrent render is paused and components read the value at different times. `useSyncExternalStore` prevents it by reading the store during render in a consistent way, and by re-rendering synchronously if the value changed mid-render. Libraries such as Zustand and Redux rely on this hook for that reason.

## 114: What are the internals of a selector-based subscription in Zustand?

Each hook call registers a listener with the store through a subscribe function. When `setState` runs, the store calls each listener, which computes its selector against the new state. If the result is the same by `Object.is`, or by the equality function you pass, the listener does nothing. Otherwise the hook asks React to re-render through `useSyncExternalStore`. Selector cost therefore runs on every store update, so keep selectors cheap.

## 115: How does Jotai's dependency graph decide which atoms to recompute?

Each derived atom records which atoms it read the last time it ran. When a source atom changes, Jotai marks the dependent derived atoms as needing recomputation, and only those re-evaluate when read or subscribed. Components subscribe to atoms, so only the components reading a changed derived value update. A derived atom that reads a value conditionally tracks only the branch it took, which is one reason conditional reads are fine in Jotai.

## 116: How does TanStack Query deduplicate requests and share in-flight promises?

The QueryClient keeps one query object per key. When a second component asks for the same key while a request is running, both attach to the same promise and get the same result. The query object also holds the observers that subscribe to it. When the last observer leaves, the query waits for `gcTime` before removing the entry. This is why two components with the same key cause one network call.

## 117: How does RTK Query track subscriptions and remove unused cache entries?

Each hook call adds a subscription for the endpoint and argument pair, and removing the component removes it. The middleware keeps a count of subscriptions per entry. When the count reaches zero, RTK Query waits for `keepUnusedDataFor` seconds and then removes the entry. Teams often miss that the same argument must be used to read the cache, because a different argument creates a different entry.

## 118: How does Redux middleware ordering affect side effects and rollbacks?

Middleware runs in the order they are added, and each one can see or stop an action before the reducer runs. If a logging middleware is placed after a rollback middleware, the log may miss actions that were cancelled. Listener middleware runs after the reducer, so it sees the new state. Place the middleware that cancels or transforms actions first, and keep side effects in listeners that read the final state.

## 119: How do you design undo and redo over a store with optimistic updates?

Record each user action as a command with an inverse, not as full snapshots of state. Snapshots work for small state but waste memory and break when the server changed the same data. Undo should send a new write that reverses the change, so it goes through the same validation as any other edit. Clear the undo history when the server reports a conflict, since the inverse may no longer be valid.

## 120: How do you handle a server that returns a 409 conflict after an optimistic write?

Treat 409 as a signal that the local view is out of date. Roll back the optimistic value, refetch the record, and show the user the current version with their pending change, so they can reapply it. Do not retry the same write automatically, because it will conflict again. Log the conflict, since frequent conflicts point to a model or UI problem.

## 121: What are the security risks of storing auth tokens in client state?

Any script on the page can read values in localStorage or in a store that is persisted there, so a single cross-site scripting bug can steal the token. A refresh token in client storage is especially risky. Prefer HttpOnly, Secure, SameSite cookies for session tokens, and keep access tokens in memory only. Persisting the token to storage should be a deliberate decision with a documented threat model.

## 122: What must never go into client-side storage, and why?

Do not store passwords, payment card numbers, full personal records that the user does not need on this device, or server-only secrets such as API keys. Anything in storage can be read by scripts, copied from a shared computer, or kept after a user has signed out. Store only the minimum needed for the next session, and tie it to a key the server can revoke.

## 123: How do you protect a client cache against cross-user data leaks on logout?

Clear the query cache with `queryClient.clear()`, reset every store slice to its initial state, and remove persisted keys that hold user data. Do this before redirecting to sign-in, and also when the user ID in the token changes. Include the user ID in query keys for sensitive data, so a stale entry from another session can never be read by mistake.

## 124: How do you guard against prototype pollution or injection when hydrating state from storage or the URL?

Parse stored and URL data with a schema validator such as Zod, and accept only the keys the app expects. Do not merge untrusted objects into a store with `Object.assign` or deep merge helpers that copy keys like `__proto__` or `constructor`. Escape values before rendering them, and treat URL values as strings until they are validated.

## 125: How do you version a persisted schema and migrate old data safely?

Store a version number with the persisted state. On load, run a migration function for each version step, and fall back to defaults when the data cannot be migrated. Validate the result with the same schema the store uses. Test each migration with a saved fixture from the previous release, so a real user's data is not the first test.

## 126: How do you design cross-tab sync that avoids feedback loops and lost writes?

Tag every change with its origin tab ID and a monotonic version. A tab applies incoming changes only when their version is newer than its own, and it does not rebroadcast what it received. Writes go to the server first or to a shared lock, such as the Web Locks API, so two tabs cannot both write the same record at once. Without these rules, two tabs can echo each other forever or overwrite each other's edits.

## 127: How do you design an SSR state transfer that does not leak per-request data across users?

Create every store and QueryClient inside the request handler, never at module scope. Serialize only the data the page needs, and escape it before inlining it in the HTML, for example by replacing `<` with its Unicode escape, so a value cannot close the script tag. Make sure user-specific data is not cached in a shared CDN response. Test with two sequential requests that use different users.

## 128: How do you handle streaming SSR and Suspense boundaries with query data?

With streaming, the server sends HTML in chunks as data arrives. Prefetch the data a shell needs, and let each Suspense boundary fetch its own data and stream when it is ready. Dehydrate the query cache for the parts that finished, and pass it in a `HydrationBoundary` near each boundary. Watch for waterfalls, where a child fetch waits for a parent fetch, and fix them by prefetching in parallel.

## 129: How do you measure re-render cost in a production app?

Use the React Profiler API in a staging build or sample a small share of real sessions, and record render durations with the component name and the commit phase. Track long tasks with the Performance Observer, since a state update that blocks the main thread shows up there. Compare the numbers before and after a change, and watch the percentiles, not only the average, because a rare slow render is what users notice.

## 130: How do you set performance budgets for state updates in a large app?

Set limits such as a maximum number of renders for a key screen on a single user action, or a maximum time for a store update to reach the UI. Check them in automated tests with the React Profiler or with render counters in a test harness. Record the budget in the repo next to the code it covers, so a change that exceeds it fails review rather than surfacing months later.

## 131: How do you design the rollout of a migration from a global store to server-first state?

Move one resource at a time behind a feature flag, starting with read-only screens that are easy to compare. Run the old and new paths side by side in a shadow mode for a sample of users, and compare the data they return. Keep a switch that returns to the old path without a deploy. Remove the old code only after the metrics and error rates match for a full release cycle.

## 132: Design a state layer for a multi-tenant admin app with role-based views.

The tenant ID and the user's roles are part of every query key, so one tenant's data is never returned for another. Permissions are fetched from the server and cached with a short stale time, and the UI checks them through a single selector such as `can(action, resource)`. Clear all caches on tenant switch. The server enforces every permission on every write, and the client only hides what the user cannot do.

## 133: How do you choose between a state machine and a store for a checkout flow?

Use a state machine when the flow has defined steps with guards, such as payment must succeed before the order is confirmed, and when illegal transitions are a real risk. Use a store for the data the steps share, such as the cart and the address. The machine decides which step is active, and the store holds the values. Mixing both is normal: the machine's context can reference store selectors or receive values as input.

## 134: How do you design XState actors that own async work and cancel it on exit?

Use `fromPromise` or `fromCallback` actors for each async step, and invoke them from the state that needs them. When the machine leaves that state, the invoked actor is stopped, and its promise or subscription is cancelled. Pass an `AbortSignal` into `fromPromise` where the API supports it. This removes the need for manual cancel flags, which are a common source of stale results.

## 135: How do you model an upload queue with retries and cancellation as state?

Each upload is an item with a status: queued, uploading, succeeded, failed or cancelled. Keep the items in a normalized store, and run a small scheduler that starts uploads up to a concurrency limit. Retries move a failed item back to queued with a delay and an attempt count. Cancellation aborts the request and sets the status, so the scheduler never restarts it.

## 136: How do you handle clock skew and timestamps in optimistic and real-time state?

Do not decide which change is newer by comparing client and server clocks, because they can differ by minutes. Use server-issued versions or sequence numbers, or a hybrid logical clock if the system needs ordering across clients. Store timestamps as UTC from the server, and show relative times with the server's time as the reference when it is available.

## 137: How do you design a state layer that works offline first with a sync queue?

Keep a local database as the source for the UI, such as IndexedDB through a wrapper. Every user change writes locally at once and adds an operation to an outbox. A sync worker drains the outbox when online, retries with backoff, and marks operations done only after the server confirms them. Pull changes from the server with a cursor, and merge them with pending local operations using the same conflict rules as the rest of the app.

## 138: What are the failure modes of a refetch storm after reconnect, and how do you prevent it?

When the network comes back, every query that is stale refetches at once, and a large app can send hundreds of requests and overload the API. Spread the requests with a small random delay or a concurrency limit, and refetch only queries that are visible or mounted. Prefer one sync endpoint that returns changes since a cursor over many separate refetches.

## 139: How do you observe state in production: logging, tracing and error boundaries?

Log errors from queries and mutations with the query key and the error code, but never the response body if it contains personal data. Add a trace ID to requests, so a slow page can be linked to its API calls. Wrap major features in error boundaries that reset the affected store slice or query when a render fails, so one broken widget does not blank the page. Alert on rising error rates for specific keys.

## 140: How do you handle partial failures when a mutation touches several entities?

Decide whether the change must be all-or-nothing. If it must, use a server transaction and roll back the whole optimistic change on any failure. If partial success is acceptable, the server returns the status of each item, and the client updates the cache for each one: applying the successes and marking the failures with an error and a retry action. Invalidate the related lists in both cases.

## 141: How do you design a cache key strategy that avoids collisions across locales and permissions?

Include every input that changes the response in the key: locale, currency, tenant, user role and the filters. A key that omits the locale can show French copy to an English user from the same cache. Keep the keys in one factory so they stay consistent. Document which fields the server uses to vary responses, and make sure the server's cache headers match the key design.

## 142: How do you decide the boundary between the backend API shape and the client state shape?

The API should be shaped for the consumers that need it, while the client shape should be shaped for the screens and the updates the client performs. Map the API response into the client shape at one boundary, such as in the query function or in an adapter. Keep the mapping in one place, so a backend field change touches one file. Avoid leaking raw backend quirks into components.

## 143: How do you design a feature flag system that reads from the state layer?

Load flags once as server state with a long stale time, and expose them through a selector or a hook that returns a typed value. Use a default value so the app works if the request fails. Keep flags out of persisted state, since a stale flag can keep a broken feature on for a user. Evaluate flags per user or tenant on the server when security or billing depends on them.

## 144: How do you design a notification and toast system as state?

Model notifications as a queue of items with an ID, a type, a message and an expiry. Add items through an action, and remove them on timeout or on user dismissal. Keep the queue in a small client store, not in component state, so any part of the app can add a message. Do not persist notifications, and cap the queue length so a loop of errors cannot fill the screen.

## 145: How do you test race conditions in state updates?

Write tests that start two operations in a specific order and control when each response returns. Use deferred promises or a mock server that holds responses, then resolve the second before the first. Assert that the final state matches the latest intent. Run these tests with fake timers for debounce and retry logic, so they stay fast and repeatable.

## 146: What are the trade-offs of putting business rules in the client state layer?

Client rules make the UI fast, because it can show the total or the eligibility without a round trip. The cost is that the same rule exists in two places, and they can disagree. The client must never be the only enforcer of a rule that affects money, access or data integrity. Keep rules that can be computed on the client as pure functions, shared with tests, and make the server authoritative.

## 147: How do you design a state layer for a mobile web app with flaky networks?

Assume requests fail often. Show cached data first and mark it as possibly stale. Queue writes locally and send them when the connection returns. Use short timeouts with retries for reads, and keep long requests cancellable. Make the UI show the status of each pending write, so the user knows what has been saved. Test the app with network throttling and with requests that drop mid-flight.

## 148: How do you run several micro-frontends that share state?

Share as little as possible. Give each micro-frontend its own store and query cache, and share through explicit events or a small shared contract, such as a published session object or a message bus with typed events. Do not share a single store instance across independently deployed bundles, because two versions of the library can break hooks and context. Version the shared contract, and keep it backward compatible.

## 149: Walk through a design review for a new real-time collaborative feature. What do you check?

Start with the state map: which state is server data, which is shared live data, which is local, and who owns each one. Check the sync model: how updates arrive, how conflicts are resolved, and what happens on disconnect. Check failure paths, such as a rejected write or a duplicate event, and the performance cost of each update at expected scale. Check security, including what a client can read and write, and check the migration and test plan. Confirm there is a way to turn the feature off without a deploy.

## 150: What would you do if the state library you chose became unmaintained?

Start by checking how far the library is actually used and how its maintainers respond to bugs and security reports. Keep the library behind a thin adapter for the parts the app calls, so a replacement changes one layer rather than every component. Make a plan for a gradual move to another library, following the same steps as any migration, and do not rewrite everything at once. Keep the state shape plain, so the data can move without a conversion project.
