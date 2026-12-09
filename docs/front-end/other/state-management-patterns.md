# State Management Patterns Interview Questions and Answers

_Last updated: December 9, 2026_

150 interview questions with answers about state management, split into three levels: 50 easy, 50 moderate and 50 advanced. The topic is mostly framework-agnostic, covering local, global, server and URL state, stores, signals, atoms, state machines and immutability. The examples use JavaScript and TypeScript with React, Vue, Angular and a few libraries (Redux Toolkit, Zustand, Pinia, TanStack Query, Jotai, XState and Immer) at their current major versions.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is state in a front end app?](#1-what-is-state-in-a-front-end-app)
- [2: What is the difference between state and props?](#2-what-is-the-difference-between-state-and-props)
- [3: What is local state?](#3-what-is-local-state)
- [4: What is global state?](#4-what-is-global-state)
- [5: What is server state?](#5-what-is-server-state)
- [6: What is URL state?](#6-what-is-url-state)
- [7: What is form state and why is it often kept separate?](#7-what-is-form-state-and-why-is-it-often-kept-separate)
- [8: What is the difference between UI state and domain state?](#8-what-is-the-difference-between-ui-state-and-domain-state)
- [9: What does lifting state up mean?](#9-what-does-lifting-state-up-mean)
- [10: What is prop drilling?](#10-what-is-prop-drilling)
- [11: How does React Context help with state sharing?](#11-how-does-react-context-help-with-state-sharing)
- [12: What is a store?](#12-what-is-a-store)
- [13: What is the Flux pattern?](#13-what-is-the-flux-pattern)
- [14: What is Redux and what are its three principles?](#14-what-is-redux-and-what-are-its-three-principles)
- [15: What is an action in Redux?](#15-what-is-an-action-in-redux)
- [16: What is a reducer?](#16-what-is-a-reducer)
- [17: Why must reducers be pure?](#17-why-must-reducers-be-pure)
- [18: What does dispatch do?](#18-what-does-dispatch-do)
- [19: What is a selector?](#19-what-is-a-selector)
- [20: How do you create a store with Redux Toolkit?](#20-how-do-you-create-a-store-with-redux-toolkit)
- [21: What is createSlice?](#21-what-is-createslice)
- [22: Why can you write mutating code inside a createSlice reducer?](#22-why-can-you-write-mutating-code-inside-a-createslice-reducer)
- [23: What is Zustand and how do you create a store?](#23-what-is-zustand-and-how-do-you-create-a-store)
- [24: What is Pinia?](#24-what-is-pinia)
- [25: What is Vuex and how does it compare with Pinia?](#25-what-is-vuex-and-how-does-it-compare-with-pinia)
- [26: What is a signal?](#26-what-is-a-signal)
- [27: How is a signal different from a plain variable?](#27-how-is-a-signal-different-from-a-plain-variable)
- [28: What is reactive state?](#28-what-is-reactive-state)
- [29: What is immutability and why does it matter?](#29-what-is-immutability-and-why-does-it-matter)
- [30: What does it mean to mutate state?](#30-what-does-it-mean-to-mutate-state)
- [31: What is the difference between a shallow copy and a deep copy?](#31-what-is-the-difference-between-a-shallow-copy-and-a-deep-copy)
- [32: What is structuredClone?](#32-what-is-structuredclone)
- [33: How do you update a nested object without mutating it?](#33-how-do-you-update-a-nested-object-without-mutating-it)
- [34: What is derived state?](#34-what-is-derived-state)
- [35: What is a computed value?](#35-what-is-a-computed-value)
- [36: What is a single source of truth?](#36-what-is-a-single-source-of-truth)
- [37: What is normalized state?](#37-what-is-normalized-state)
- [38: What is a state machine?](#38-what-is-a-state-machine)
- [39: Why is a set of boolean flags a problem?](#39-why-is-a-set-of-boolean-flags-a-problem)
- [40: What is persisted state?](#40-what-is-persisted-state)
- [41: What is the difference between localStorage and sessionStorage?](#41-what-is-the-difference-between-localstorage-and-sessionstorage)
- [42: What does the useState hook do?](#42-what-does-the-usestate-hook-do)
- [43: How is useReducer different from useState?](#43-how-is-usereducer-different-from-usestate)
- [44: What is a subscription in a store?](#44-what-is-a-subscription-in-a-store)
- [45: What is the observer pattern?](#45-what-is-the-observer-pattern)
- [46: What is a side effect in state management?](#46-what-is-a-side-effect-in-state-management)
- [47: What is a thunk in Redux?](#47-what-is-a-thunk-in-redux)
- [48: What is Redux middleware?](#48-what-is-redux-middleware)
- [49: What is a stale value?](#49-what-is-a-stale-value)
- [50: What is the difference between client state and server state in practice?](#50-what-is-the-difference-between-client-state-and-server-state-in-practice)

### Moderate Questions (51-100)

- [51: How does a Redux middleware chain work?](#51-how-does-a-redux-middleware-chain-work)
- [52: What does createAsyncThunk do?](#52-what-does-createasyncthunk-do)
- [53: What is RTK Query?](#53-what-is-rtk-query)
- [54: How do you define an endpoint with RTK Query?](#54-how-do-you-define-an-endpoint-with-rtk-query)
- [55: What is TanStack Query and what does useQuery do?](#55-what-is-tanstack-query-and-what-does-usequery-do)
- [56: What is a query key and why does it matter?](#56-what-is-a-query-key-and-why-does-it-matter)
- [57: What does stale-while-revalidate mean?](#57-what-does-stale-while-revalidate-mean)
- [58: What is the difference between staleTime and gcTime in TanStack Query?](#58-what-is-the-difference-between-staletime-and-gctime-in-tanstack-query)
- [59: How does SWR work?](#59-how-does-swr-work)
- [60: What is an optimistic update?](#60-what-is-an-optimistic-update)
- [61: How do you roll back an optimistic update in TanStack Query?](#61-how-do-you-roll-back-an-optimistic-update-in-tanstack-query)
- [62: What is query invalidation?](#62-what-is-query-invalidation)
- [63: Should server data be stored in Redux or in a server cache library?](#63-should-server-data-be-stored-in-redux-or-in-a-server-cache-library)
- [64: What is Jotai and what is an atom?](#64-what-is-jotai-and-what-is-an-atom)
- [65: How do derived atoms work in Jotai?](#65-how-do-derived-atoms-work-in-jotai)
- [66: How does Jotai differ from Zustand?](#66-how-does-jotai-differ-from-zustand)
- [67: What is Valtio and how does its proxy model work?](#67-what-is-valtio-and-how-does-its-proxy-model-work)
- [68: What is MobX?](#68-what-is-mobx)
- [69: How do you avoid unnecessary re-renders when reading a Zustand store?](#69-how-do-you-avoid-unnecessary-re-renders-when-reading-a-zustand-store)
- [70: How does useSyncExternalStore connect React to an external store?](#70-how-does-usesyncexternalstore-connect-react-to-an-external-store)
- [71: Why must getSnapshot return a stable value?](#71-why-must-getsnapshot-return-a-stable-value)
- [72: What is an XState state machine?](#72-what-is-an-xstate-state-machine)
- [73: What are guards and actions in XState?](#73-what-are-guards-and-actions-in-xstate)
- [74: How would you model a multi-step checkout with a state machine?](#74-how-would-you-model-a-multi-step-checkout-with-a-state-machine)
- [75: What is Immer and what does produce do?](#75-what-is-immer-and-what-does-produce-do)
- [76: What is the difference between an Immer draft and the final result?](#76-what-is-the-difference-between-an-immer-draft-and-the-final-result)
- [77: What is normalization and what is the shape of a normalized store?](#77-what-is-normalization-and-what-is-the-shape-of-a-normalized-store)
- [78: How does createEntityAdapter help with normalized state?](#78-how-does-createentityadapter-help-with-normalized-state)
- [79: Why store filters, sort order and page number in the URL?](#79-why-store-filters-sort-order-and-page-number-in-the-url)
- [80: How do you read and update query parameters in React Router?](#80-how-do-you-read-and-update-query-parameters-in-react-router)
- [81: How do you avoid race conditions when a request depends on state?](#81-how-do-you-avoid-race-conditions-when-a-request-depends-on-state)
- [82: What is the stale closure problem in React state updates?](#82-what-is-the-stale-closure-problem-in-react-state-updates)
- [83: Why does the functional form of a setter matter for batched updates?](#83-why-does-the-functional-form-of-a-setter-matter-for-batched-updates)
- [84: How do you share state between sibling components without a library?](#84-how-do-you-share-state-between-sibling-components-without-a-library)
- [85: How does Vue's reactive() share state between components?](#85-how-does-vues-reactive-share-state-between-components)
- [86: What is the main caveat of reactive() in Vue?](#86-what-is-the-main-caveat-of-reactive-in-vue)
- [87: How does Angular service-based state work with BehaviorSubject?](#87-how-does-angular-service-based-state-work-with-behaviorsubject)
- [88: How does Angular state work with signals in a service?](#88-how-does-angular-state-work-with-signals-in-a-service)
- [89: What is the difference between a Subject and a ReplaySubject?](#89-what-is-the-difference-between-a-subject-and-a-replaysubject)
- [90: What is a Svelte store?](#90-what-is-a-svelte-store)
- [91: How do you test a reducer?](#91-how-do-you-test-a-reducer)
- [92: How do you test a Zustand store outside React?](#92-how-do-you-test-a-zustand-store-outside-react)
- [93: How do you persist Zustand state to localStorage?](#93-how-do-you-persist-zustand-state-to-localstorage)
- [94: What is state hydration in server-side rendering?](#94-what-is-state-hydration-in-server-side-rendering)
- [95: What is the risk of a global store on the server?](#95-what-is-the-risk-of-a-global-store-on-the-server)
- [96: What does Redux DevTools offer?](#96-what-does-redux-devtools-offer)
- [97: How do you log state changes in a store?](#97-how-do-you-log-state-changes-in-a-store)
- [98: How do you choose between useState, useReducer, Context and a store?](#98-how-do-you-choose-between-usestate-usereducer-context-and-a-store)
- [99: What is the problem with Context for frequently changing values?](#99-what-is-the-problem-with-context-for-frequently-changing-values)
- [100: How do you represent loading, error and success without flags?](#100-how-do-you-represent-loading-error-and-success-without-flags)

### Advanced Questions (101-150)

- [101: How do signals track dependencies?](#101-how-do-signals-track-dependencies)
- [102: What is a glitch in reactive code and how do signal libraries avoid it?](#102-what-is-a-glitch-in-reactive-code-and-how-do-signal-libraries-avoid-it)
- [103: How does a signal decide whether a value changed?](#103-how-does-a-signal-decide-whether-a-value-changed)
- [104: How does Angular's effect differ from computed?](#104-how-does-angulars-effect-differ-from-computed)
- [105: What does untracked do in Angular?](#105-what-does-untracked-do-in-angular)
- [106: What is the TC39 signals proposal?](#106-what-is-the-tc39-signals-proposal)
- [107: How does Preact signals update the DOM without re-rendering components?](#107-how-does-preact-signals-update-the-dom-without-re-rendering-components)
- [108: How would you build a minimal store with subscribe and getState?](#108-how-would-you-build-a-minimal-store-with-subscribe-and-getstate)
- [109: Why does useSyncExternalStore need getSnapshot to be consistent?](#109-why-does-usesyncexternalstore-need-getsnapshot-to-be-consistent)
- [110: What is tearing and how do external stores avoid it?](#110-what-is-tearing-and-how-do-external-stores-avoid-it)
- [111: How do startTransition and state updates interact?](#111-how-do-starttransition-and-state-updates-interact)
- [112: How do Redux subscribers get notified and batched?](#112-how-do-redux-subscribers-get-notified-and-batched)
- [113: What is event sourcing and how does it relate to reducers?](#113-what-is-event-sourcing-and-how-does-it-relate-to-reducers)
- [114: How would you implement undo and redo for a form?](#114-how-would-you-implement-undo-and-redo-for-a-form)
- [115: How do Immer patches help with undo?](#115-how-do-immer-patches-help-with-undo)
- [116: How do you design cache keys for server state?](#116-how-do-you-design-cache-keys-for-server-state)
- [117: How does invalidation by prefix work in TanStack Query?](#117-how-does-invalidation-by-prefix-work-in-tanstack-query)
- [118: How does normalized caching differ from a document cache?](#118-how-does-normalized-caching-differ-from-a-document-cache)
- [119: What is a conflict in offline-first state?](#119-what-is-a-conflict-in-offline-first-state)
- [120: How would you queue mutations while offline?](#120-how-would-you-queue-mutations-while-offline)
- [121: What are CRDTs and where do they fit in front end state?](#121-what-are-crdts-and-where-do-they-fit-in-front-end-state)
- [122: How do CRDTs differ from last write wins?](#122-how-do-crdts-differ-from-last-write-wins)
- [123: How do you avoid memory leaks from subscriptions?](#123-how-do-you-avoid-memory-leaks-from-subscriptions)
- [124: How do you split state across micro frontends?](#124-how-do-you-split-state-across-micro-frontends)
- [125: How do you add reducers later in Redux Toolkit?](#125-how-do-you-add-reducers-later-in-redux-toolkit)
- [126: Why do selectors need memoization and when does memoization break?](#126-why-do-selectors-need-memoization-and-when-does-memoization-break)
- [127: Why should large data stay out of global state?](#127-why-should-large-data-stay-out-of-global-state)
- [128: Why are non-serializable values a problem in Redux state?](#128-why-are-non-serializable-values-a-problem-in-redux-state)
- [129: How should you store auth tokens in a client app?](#129-how-should-you-store-auth-tokens-in-a-client-app)
- [130: How do you clear state on logout?](#130-how-do-you-clear-state-on-logout)
- [131: How do you handle two mutations that change the same entity?](#131-how-do-you-handle-two-mutations-that-change-the-same-entity)
- [132: What are impossible states and how do state machines prevent them?](#132-what-are-impossible-states-and-how-do-state-machines-prevent-them)
- [133: How would you design the state for a live dashboard fed by a WebSocket?](#133-how-would-you-design-the-state-for-a-live-dashboard-fed-by-a-websocket)
- [134: How would you design state for search-as-you-type?](#134-how-would-you-design-state-for-search-as-you-type)
- [135: How would you share a shopping cart across browser tabs?](#135-how-would-you-share-a-shopping-cart-across-browser-tabs)
- [136: How would you migrate from Redux to Zustand in a large app?](#136-how-would-you-migrate-from-redux-to-zustand-in-a-large-app)
- [137: How would you keep a long multi-step form state across a page refresh?](#137-how-would-you-keep-a-long-multi-step-form-state-across-a-page-refresh)
- [138: When should a notification count live in a global store instead of a server cache?](#138-when-should-a-notification-count-live-in-a-global-store-instead-of-a-server-cache)
- [139: How does Angular change detection work with signals?](#139-how-does-angular-change-detection-work-with-signals)
- [140: What are the caveats of Vue's reactivity system?](#140-what-are-the-caveats-of-vues-reactivity-system)
- [141: Why does mutating a store object in React not re-render the component?](#141-why-does-mutating-a-store-object-in-react-not-re-render-the-component)
- [142: How does NgRx Signals help with state in Angular?](#142-how-does-ngrx-signals-help-with-state-in-angular)
- [143: How do you handle derived state that depends on several stores?](#143-how-do-you-handle-derived-state-that-depends-on-several-stores)
- [144: What are the trade-offs of one global store versus many small atoms?](#144-what-are-the-trade-offs-of-one-global-store-versus-many-small-atoms)
- [145: How do listener middleware and sagas differ from thunks?](#145-how-do-listener-middleware-and-sagas-differ-from-thunks)
- [146: How do you test race conditions in state code?](#146-how-do-you-test-race-conditions-in-state-code)
- [147: How does a vanilla store become a React hook in Zustand?](#147-how-does-a-vanilla-store-become-a-react-hook-in-zustand)
- [148: How do you version and migrate persisted state?](#148-how-do-you-version-and-migrate-persisted-state)
- [149: How do you monitor state errors in production?](#149-how-do-you-monitor-state-errors-in-production)
- [150: How do you decide when an app needs a state library at all?](#150-how-do-you-decide-when-an-app-needs-a-state-library-at-all)

---

# Easy Questions (1-50)

## 1: What is state in a front end app?

State is any data that can change over time and affects what the user sees or does. Examples include the current user, a list of cart items, whether a menu is open, or the text in an input. When state changes, the UI should update to match it.

## 2: What is the difference between state and props?

Props are values passed into a component from its parent, and the component should treat them as read-only. State is data a component owns and can change. In React, `useState` creates state, while props come from the parent through attributes.

```jsx
function Badge({ count }) {
  // count is a prop: the parent owns it
  const [open, setOpen] = useState(false); // open is state: this component owns it
  return <button onClick={() => setOpen(!open)}>{count}</button>;
}
```

## 3: What is local state?

Local state belongs to one component and is not shared with others. Examples are whether a dropdown is open or the value of a text field before it is submitted. Keeping state local is the simplest choice, so start there and move state up only when another component needs it.

## 4: What is global state?

Global state is data that many parts of the app need, such as the logged in user, the theme, or the shopping cart. It lives outside a single component, usually in a store that any component can read from. Global state adds some overhead, so use it only for data that is truly shared.

## 5: What is server state?

Server state is data that lives on a server and is only copied into the browser. Examples are a list of orders or a product's details. It has its own problems, such as caching, staleness, retries and background refresh, which are different from plain client state.

## 6: What is URL state?

URL state is state stored in the address bar, such as the path, the query string and the hash. Filters, sort order, the current page and the selected tab are good candidates. Because the URL can be shared and bookmarked, users keep their view when they reload or send a link.

## 7: What is form state and why is it often kept separate?

Form state covers the values a user types, the validation errors, which fields were touched, and whether the form is submitting. It is often kept separate from the rest of the app because it is short-lived and only matters while the form is on screen. Form libraries such as React Hook Form or Angular's reactive forms handle this well.

## 8: What is the difference between UI state and domain state?

UI state describes how the interface looks at the moment, such as an open modal, a selected row or a loading spinner. Domain state describes the business data, such as customers, invoices or products. Keeping the two apart makes it clearer which data can be reloaded from the server and which cannot.

## 9: What does lifting state up mean?

Lifting state up means moving state from a child component to the closest common parent. The parent then passes the value and an update function down as props. This keeps a single source of truth when two sibling components need the same data.

## 10: What is prop drilling?

Prop drilling is passing data through several layers of components that do not use it, only so a deeper component can receive it. It makes the code harder to change because each middle component has to know about props it does not need. Context, stores or composition can reduce prop drilling.

## 11: How does React Context help with state sharing?

Context lets a provider component make a value available to any descendant without passing props at each level. A component reads the value with `useContext`. Context is good for values that change rarely, such as the theme or the current user, but it re-renders every consumer when the value changes.

```jsx
import { createContext, useContext, useState } from "react";

const ThemeContext = createContext("light");

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState("light");
  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

export function useTheme() {
  return useContext(ThemeContext);
}
```

## 12: What is a store?

A store is an object that holds application state and gives controlled ways to read and change it. Components read values from the store and call functions to update it. Stores make state changes easier to trace because every change goes through one place.

## 13: What is the Flux pattern?

Flux is an architecture from Facebook that describes one-way data flow. A view sends an action, a dispatcher passes it to stores, the stores update, and the views re-render from the new state. Redux is the best known implementation of the ideas in Flux.

## 14: What is Redux and what are its three principles?

Redux is a library for storing app state in one place. Its three principles are a single source of truth (one store), state is read only (changes happen through actions), and changes are made with pure functions called reducers. Redux Toolkit is the official way to write Redux today.

## 15: What is an action in Redux?

An action is a plain object with a `type` string and an optional payload. It describes what happened, not how state should change. Components send actions with `dispatch`, and reducers decide how to respond.

```js
const addItem = { type: "cart/itemAdded", payload: { id: "sku-42", qty: 1 } };
```

## 16: What is a reducer?

A reducer is a function that takes the current state and an action, and returns the next state. It should not change its inputs or call APIs. Given the same inputs, a reducer always returns the same output.

```js
function cartReducer(state = { items: [] }, action) {
  switch (action.type) {
    case "cart/itemAdded":
      return { ...state, items: [...state.items, action.payload] };
    default:
      return state;
  }
}
```

## 17: Why must reducers be pure?

Pure reducers make state changes predictable, easy to test, and easy to replay for debugging. Redux relies on reference checks to see if something changed, so a reducer that mutates an object in place can cause missed updates. Side effects like network calls belong in middleware or in separate code.

## 18: What does dispatch do?

`dispatch` sends an action to the store. The store runs the reducers with the current state and the action, saves the new state, and notifies subscribers. Components usually do not call reducers directly.

## 19: What is a selector?

A selector is a function that reads a specific piece of data from state. Selectors keep components from knowing the shape of the state tree. They also give one place to change if the state shape changes.

```js
export const selectCartCount = (state) => state.cart.items.length;
```

## 20: How do you create a store with Redux Toolkit?

You call `configureStore` with a `reducer` option that maps slice names to reducers. It sets up Redux DevTools and the default middleware (including thunk) for you. You then pass the store to React with the `Provider` component from `react-redux`.

```js
import { configureStore } from "@reduxjs/toolkit";
import cartReducer from "./cartSlice";

export const store = configureStore({
  reducer: { cart: cartReducer },
});
```

## 21: What is createSlice?

`createSlice` creates a reducer and its action creators from one object. You give it a name, an initial state and reducer functions, and it generates action types like `cart/itemAdded`. It is the standard way to write Redux logic in Redux Toolkit.

```js
import { createSlice } from "@reduxjs/toolkit";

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
export default cartSlice.reducer;
```

## 22: Why can you write mutating code inside a createSlice reducer?

Redux Toolkit uses Immer under the hood. Inside a reducer, the `state` argument is a draft, and Immer turns the changes you make into a new immutable state object. You can write `state.items.push(...)`, but you must not both mutate the draft and return a new value.

## 23: What is Zustand and how do you create a store?

Zustand is a small state library that uses a function to create a store with state and actions. Components subscribe to the parts of the store they read with a selector. It needs no provider in most cases.

```js
import { create } from "zustand";

export const useCartStore = create((set) => ({
  items: [],
  addItem: (item) => set((state) => ({ items: [...state.items, item] })),
}));

// In a component:
// const count = useCartStore((state) => state.items.length);
```

## 24: What is Pinia?

Pinia is the official state management library for Vue. A store is created with `defineStore` and holds state, getters and actions. It works with the Vue DevTools and supports TypeScript well.

```js
import { defineStore } from "pinia";

export const useCartStore = defineStore("cart", {
  state: () => ({ items: [] }),
  getters: {
    count: (state) => state.items.length,
  },
  actions: {
    addItem(item) {
      this.items.push(item);
    },
  },
});
```

## 25: What is Vuex and how does it compare with Pinia?

Vuex was the official Vue store before Pinia. It uses one store with mutations, actions and getters, and mutations must be synchronous. Vue's team now recommends Pinia for new projects, since it needs less boilerplate and has no mutations.

## 26: What is a signal?

A signal is a reactive value. When you read it inside a computation or effect, the system remembers that dependency. When you write to it, only the code that depends on it updates. Signals are used in Angular, Solid, Preact and Vue's `ref`.

```js
// Using the Preact signals package
import { signal, computed } from "@preact/signals";

const count = signal(1);
const double = computed(() => count.value * 2);
count.value = 5; // double.value is now 10
```

## 27: How is a signal different from a plain variable?

A plain variable does not tell anyone when it changes. A signal keeps track of who reads it and notifies those readers on each change. This is how the UI knows what to update without re-running the whole component.

## 28: What is reactive state?

Reactive state is state where changes automatically update everything that depends on it. In Vue, `reactive` and `ref` create reactive values using proxies and dependency tracking. In MobX, observables do the same job.

## 29: What is immutability and why does it matter?

Immutability means you never change an existing object or array. You create a new one with the changes. Immutable updates make it easy to detect changes by comparing references, and they make it safe to share state between parts of the app.

## 30: What does it mean to mutate state?

Mutating state means changing an object or array that is already stored, for example `user.name = 'Ana'` or `items.push(item)`. The change happens in place, so the old reference shows the new data. Many libraries cannot detect this kind of change, so the UI may not update.

## 31: What is the difference between a shallow copy and a deep copy?

A shallow copy copies only the top level of an object, so nested objects are still shared. A deep copy copies every level. The object spread syntax makes a shallow copy.

```js
const original = { user: { name: "Ana" }, theme: "dark" };
const shallow = { ...original };
shallow.user.name = "Ben"; // original.user.name is also 'Ben'

const deep = structuredClone(original);
deep.user.name = "Cem"; // original is not changed
```

## 32: What is structuredClone?

`structuredClone` is a built-in global function that makes a deep copy of most JavaScript values, including Maps, Sets and Dates. It cannot copy functions, DOM nodes or class instances with methods, which lose their prototypes. It is available in all modern browsers and in Node.js.

## 33: How do you update a nested object without mutating it?

You copy each level along the path to the value you change, and keep the rest of the object as it was. This is often called a spread update. For deep updates, many teams use a library such as Immer instead, since nested spreads get hard to read.

```js
function setUserName(state, name) {
  return { ...state, user: { ...state.user, name } };
}
```

## 34: What is derived state?

Derived state is data calculated from other state, such as a total price from a list of items. You should compute it when you need it instead of storing a copy. Storing derived values creates two sources of truth that can drift apart.

## 35: What is a computed value?

A computed value is a value that is calculated from signals or other reactive values and updates when they change. It is cached until one of its inputs changes. Examples are `computed` in Angular and Vue, and `useMemo` in React for a similar but manual cache.

## 36: What is a single source of truth?

A single source of truth means each piece of data is stored in one place, and other places read from it instead of keeping their own copy. This prevents bugs where two copies show different values. Derived values and references to shared data help follow this rule.

## 37: What is normalized state?

Normalized state stores each entity once, in a lookup table keyed by id, and keeps lists as arrays of ids. For example, `users.byId` and `users.allIds`. Updating a user then means changing one object, and every screen that shows that user updates.

## 38: What is a state machine?

A state machine is a model where an object is in exactly one state at a time, and it moves to another state only through defined events. For example, a request can be `idle`, `loading`, `success` or `error`. This prevents impossible combinations of values.

## 39: Why is a set of boolean flags a problem?

Flags like `isLoading`, `isError` and `hasData` can combine in ways that make no sense, such as loading and error at the same time. Each new flag doubles the number of possible combinations, and most of them are invalid. A single status value avoids this problem.

```js
// Hard to reason about
const state = { isLoading: true, isError: true, data: null };

// Only one status at a time
const request = { status: "loading", data: null, error: null };
```

## 40: What is persisted state?

Persisted state is state saved in browser storage so it survives a page reload. Examples are a theme choice or a draft of a form. Only save data that is safe to keep on the client, and never store secrets like access tokens in plain localStorage.

## 41: What is the difference between localStorage and sessionStorage?

`localStorage` keeps data until it is cleared, and it is shared by all tabs on the same origin. `sessionStorage` keeps data only for one tab's session and is cleared when the tab closes. Both store strings only, so objects must be converted with `JSON.stringify` and `JSON.parse`.

## 42: What does the useState hook do?

`useState` gives a component a state value and a setter function. Calling the setter with a new value makes React re-render the component with that value. The setter can also take a function that receives the previous state.

```jsx
const [count, setCount] = useState(0);
setCount((previous) => previous + 1);
```

## 43: How is useReducer different from useState?

`useReducer` manages state through a reducer function and dispatched actions, instead of direct setter calls. It is a good fit when the next state depends on several related values or when many event types change the same state. The reducer logic is also easy to test on its own.

```jsx
function reducer(state, action) {
  switch (action.type) {
    case "incremented":
      return { count: state.count + 1 };
    default:
      throw new Error(`Unknown action: ${action.type}`);
  }
}

const [state, dispatch] = useReducer(reducer, { count: 0 });
```

## 44: What is a subscription in a store?

A subscription is a function that a consumer registers with a store to be called whenever the state changes. It usually returns an unsubscribe function, which should be called when the consumer goes away. React, Vue and Angular bindings use subscriptions behind the scenes.

## 45: What is the observer pattern?

The observer pattern is a design where a subject keeps a list of observers and notifies them when its state changes. Event emitters, DOM event listeners and store subscriptions all follow this idea. It decouples the code that changes data from the code that reacts to it.

## 46: What is a side effect in state management?

A side effect is work that goes beyond computing the next state, such as fetching data, writing to localStorage or starting a timer. Side effects belong outside reducers and computed values. Common places for them are event handlers, effects, middleware or async actions.

## 47: What is a thunk in Redux?

A thunk is a function that returns another function instead of a plain action. Redux Thunk middleware runs the inner function with `dispatch` and `getState`, which lets you do async work. Redux Toolkit includes the thunk middleware by default.

```js
const fetchCart = () => async (dispatch, getState) => {
  dispatch({ type: "cart/loading" });
  const response = await fetch("/api/cart");
  const data = await response.json();
  dispatch({ type: "cart/loaded", payload: data });
};
```

## 48: What is Redux middleware?

Middleware sits between dispatching an action and the reducer receiving it. It can log actions, run side effects, cancel actions or dispatch new ones. Middleware is added with the `middleware` option of `configureStore`.

## 49: What is a stale value?

A stale value is data that is no longer the latest version, often because a cache was not refreshed or a closure captured an old variable. Stale values cause bugs where the UI shows old numbers after a change. Fresh data comes from re-reading the store or refetching the server data.

## 50: What is the difference between client state and server state in practice?

Client state is owned by the browser, such as a sidebar that is open, and you can change it freely. Server state is owned by a backend, so the browser holds a copy that may be out of date. Server state needs caching, refetching and error handling, so teams often use a library like TanStack Query for it.

# Moderate Questions (51-100)

## 51: How does a Redux middleware chain work?

Each middleware gets `next` and `action` and decides what to pass on. Calling `next(action)` moves the action to the next middleware, and the last one calls the reducer. Middleware runs in the order it is listed, and the action passes through each one before the store updates.

```js
const logger = (store) => (next) => (action) => {
  console.log("dispatching", action.type);
  const result = next(action);
  console.log("next state", store.getState());
  return result;
};
```

## 52: What does createAsyncThunk do?

`createAsyncThunk` builds an async action creator that dispatches `pending`, `fulfilled` and `rejected` actions for you. The payload creator you pass returns a promise, and the result becomes the `fulfilled` payload. Errors become the `rejected` action, so reducers can track loading and error states without extra code.

```js
import { createAsyncThunk, createSlice } from "@reduxjs/toolkit";

export const fetchOrders = createAsyncThunk("orders/fetch", async (userId) => {
  const response = await fetch(`/api/users/${userId}/orders`);
  if (!response.ok) throw new Error("Request failed");
  return response.json();
});

const ordersSlice = createSlice({
  name: "orders",
  initialState: { items: [], status: "idle" },
  reducers: {},
  extraReducers: (builder) => {
    builder
      .addCase(fetchOrders.pending, (state) => {
        state.status = "loading";
      })
      .addCase(fetchOrders.fulfilled, (state, action) => {
        state.status = "success";
        state.items = action.payload;
      })
      .addCase(fetchOrders.rejected, (state) => {
        state.status = "error";
      });
  },
});
```

## 53: What is RTK Query?

RTK Query is a data fetching and caching tool included in Redux Toolkit. You define an API with `createApi`, and it generates hooks that fetch, cache and refetch data. It stores server data in the Redux store, and it handles cache invalidation through tags.

## 54: How do you define an endpoint with RTK Query?

You pass a `baseQuery` (usually `fetchBaseQuery`) to `createApi` and describe endpoints with `builder.query` for reads or `builder.mutation` for writes. RTK Query exports a hook for each endpoint, such as `useGetProductsQuery`.

```js
import { createApi, fetchBaseQuery } from "@reduxjs/toolkit/query/react";

export const productsApi = createApi({
  reducerPath: "productsApi",
  baseQuery: fetchBaseQuery({ baseUrl: "/api" }),
  tagTypes: ["Product"],
  endpoints: (builder) => ({
    getProducts: builder.query({
      query: () => "products",
      providesTags: ["Product"],
    }),
    addProduct: builder.mutation({
      query: (body) => ({ url: "products", method: "POST", body }),
      invalidatesTags: ["Product"],
    }),
  }),
});

export const { useGetProductsQuery, useAddProductMutation } = productsApi;
```

## 55: What is TanStack Query and what does useQuery do?

TanStack Query is a library for server state. `useQuery` takes a `queryKey` and a `queryFn`, and it returns the data along with loading and error states. It caches results by key and shares them across components that use the same key.

```jsx
import { useQuery } from "@tanstack/react-query";

function Orders({ userId }) {
  const { data, isPending, isError } = useQuery({
    queryKey: ["orders", userId],
    queryFn: () => fetch(`/api/users/${userId}/orders`).then((r) => r.json()),
  });

  if (isPending) return <p>Loading</p>;
  if (isError) return <p>Something went wrong</p>;
  return (
    <ul>
      {data.map((o) => (
        <li key={o.id}>{o.id}</li>
      ))}
    </ul>
  );
}
```

## 56: What is a query key and why does it matter?

A query key is an array that identifies cached data. Queries with the same key share one cache entry, so changing the key loads different data. Including every value the fetch depends on, such as a user id or a filter, keeps the cache correct.

## 57: What does stale-while-revalidate mean?

Stale-while-revalidate returns cached data right away, even if it is out of date, and fetches a fresh copy in the background. When the new data arrives, the UI updates. SWR and TanStack Query both use this approach by default, with settings for how long data counts as fresh.

## 58: What is the difference between staleTime and gcTime in TanStack Query?

`staleTime` is how long fetched data counts as fresh. Fresh data is not refetched on mount or focus. `gcTime` (formerly `cacheTime`) is how long unused data stays in memory after no component is using it.

## 59: How does SWR work?

SWR (from the name stale-while-revalidate) is a hook library by Vercel. You pass a key and a fetcher function, and `useSWR` returns `data`, `error` and `isLoading`. It revalidates on focus and reconnect by default, and it can be called from many components with the same key.

```jsx
import useSWR from "swr";

const fetcher = (url) => fetch(url).then((r) => r.json());

function Profile() {
  const { data, error, isLoading } = useSWR("/api/me", fetcher);
  if (isLoading) return <p>Loading</p>;
  if (error) return <p>Failed</p>;
  return <p>{data.name}</p>;
}
```

## 60: What is an optimistic update?

An optimistic update changes the UI right away, before the server confirms the change. If the request fails, the app rolls back to the previous value. This makes the app feel fast, and it is common for likes, toggles and simple edits.

## 61: How do you roll back an optimistic update in TanStack Query?

You use the mutation's `onMutate` hook to cancel outgoing queries, save the previous data, and write the new value into the cache. If the mutation fails, `onError` restores the saved data. `onSettled` refetches so the cache matches the server.

```js
const toggleLike = useMutation({
  mutationFn: (id) => fetch(`/api/posts/${id}/like`, { method: "POST" }),
  onMutate: async (id) => {
    await queryClient.cancelQueries({ queryKey: ["posts"] });
    const previous = queryClient.getQueryData(["posts"]);
    queryClient.setQueryData(["posts"], (old) =>
      old.map((p) => (p.id === id ? { ...p, liked: !p.liked } : p)),
    );
    return { previous };
  },
  onError: (_error, _id, context) => {
    queryClient.setQueryData(["posts"], context.previous);
  },
  onSettled: () => queryClient.invalidateQueries({ queryKey: ["posts"] }),
});
```

## 62: What is query invalidation?

Invalidation marks cached data as stale so the library refetches it the next time it is needed, or right away if it is on screen. You do this after a change that affects the cached data, such as creating an order. In TanStack Query the call is `queryClient.invalidateQueries({ queryKey })`.

## 63: Should server data be stored in Redux or in a server cache library?

Server cache libraries like TanStack Query or RTK Query handle caching, refetching and loading states for you, so they are usually the better choice for data from an API. Redux is still useful for client state that many parts of the app change. Copying server data into a global store by hand tends to create stale data and more code.

## 64: What is Jotai and what is an atom?

Jotai is a state library built around atoms. An atom is a small piece of state that components can read and write on their own. Components only re-render when the atoms they read change.

```jsx
import { atom, useAtom } from "jotai";

const countAtom = atom(0);

function Counter() {
  const [count, setCount] = useAtom(countAtom);
  return <button onClick={() => setCount((c) => c + 1)}>{count}</button>;
}
```

## 65: How do derived atoms work in Jotai?

A derived atom is created with a read function that receives `get`. Calling `get` on another atom reads its value and registers a dependency. Jotai recalculates the derived atom when a dependency changes.

```js
const countAtom = atom(1);
const doubleAtom = atom((get) => get(countAtom) * 2);
```

## 66: How does Jotai differ from Zustand?

Zustand uses one store with named slices of state, and components select parts of it. Jotai splits state into many atoms that are composed together. Jotai suits fine-grained state with lots of derived values, while Zustand suits a shared store with actions.

## 67: What is Valtio and how does its proxy model work?

Valtio wraps a plain JavaScript object in a `proxy`, and you change it by assigning properties directly. The `useSnapshot` hook gives components an immutable snapshot, and components re-render only when the properties they read change. The API feels like mutable JavaScript, but the library tracks the changes.

## 68: What is MobX?

MobX is a library that makes observable objects and computed values from plain data. When an observable changes, MobX re-runs the reactions and observer components that depend on it. With React, you wrap components in `observer` from `mobx-react-lite`.

## 69: How do you avoid unnecessary re-renders when reading a Zustand store?

Use a selector so the component reads only the value it needs. The store compares the selected value with the last one, and the component re-renders only when that value changes. If the selector returns a new object or array each time, wrap it with `useShallow`.

```js
import { useShallow } from "zustand/react/shallow";

const { items, total } = useCartStore(
  useShallow((state) => ({ items: state.items, total: state.total })),
);
```

## 70: How does useSyncExternalStore connect React to an external store?

`useSyncExternalStore(subscribe, getSnapshot)` lets a component read a value from a store outside React. React calls `subscribe` to listen for changes, and it calls `getSnapshot` to read the current value. Libraries like Redux and Zustand use it to stay correct during concurrent rendering.

```jsx
import { useSyncExternalStore } from "react";

function useOnlineStatus() {
  return useSyncExternalStore(
    (callback) => {
      window.addEventListener("online", callback);
      window.addEventListener("offline", callback);
      return () => {
        window.removeEventListener("online", callback);
        window.removeEventListener("offline", callback);
      };
    },
    () => navigator.onLine,
  );
}
```

## 71: Why must getSnapshot return a stable value?

React compares the value from `getSnapshot` with the previous one using `Object.is`. If it returns a new object on each call, React thinks the store changed and asks again, which can cause an infinite loop. Return the same reference until the data really changes.

## 72: What is an XState state machine?

XState is a library for state machines and statecharts. You define states, the events that move between them, and optional guards and actions. A machine is run by an actor created with `createActor`.

```js
import { createActor, createMachine } from "xstate";

const fetchMachine = createMachine({
  id: "fetch",
  initial: "idle",
  states: {
    idle: { on: { FETCH: "loading" } },
    loading: {
      on: { RESOLVE: "success", REJECT: "error" },
    },
    success: {},
    error: { on: { FETCH: "loading" } },
  },
});

const actor = createActor(fetchMachine).start();
actor.send({ type: "FETCH" });
console.log(actor.getSnapshot().value); // 'loading'
```

## 73: What are guards and actions in XState?

A guard is a condition that must be true before a transition can happen. An action is code that runs during a transition, such as updating context or logging. In XState v5 you define them with `setup`, which also gives TypeScript types for events and context.

## 74: How would you model a multi-step checkout with a state machine?

Each step (cart, shipping, payment, review, done) becomes a state, and the Next and Back buttons send events. Guards can block moving on until a step is valid, and the machine makes sure you cannot reach payment before shipping. Storing the data in the machine's context keeps the steps in sync.

## 75: What is Immer and what does produce do?

Immer is a library that lets you write code that looks like mutation, but produces a new immutable value. `produce(base, recipe)` gives the recipe a draft, and it returns the new state with only the changed parts replaced. Unchanged parts keep their references.

```js
import { produce } from "immer";

const base = { user: { name: "Ana", tags: [] }, theme: "dark" };
const next = produce(base, (draft) => {
  draft.user.name = "Ben";
});

console.log(base.user.name); // 'Ana'
console.log(next.theme === base.theme); // true, unchanged parts are shared
```

## 76: What is the difference between an Immer draft and the final result?

A draft is a proxy that records changes to the original data. The final result is a new object, and Immer freezes it in development. Do not keep a reference to the draft after `produce` returns, and do not return a new value while also mutating the draft.

## 77: What is normalization and what is the shape of a normalized store?

Normalization stores each entity once in a map keyed by id, and stores relations as ids. A normalized store for articles and authors might look like `{ articles: { byId: {...}, allIds: [...] }, authors: { byId: {...}, allIds: [...] } }`. A change to an author then shows up everywhere that author is used.

## 78: How does createEntityAdapter help with normalized state?

`createEntityAdapter` builds the state shape (`ids` and `entities`) and provides ready-made reducers and selectors such as `setAll`, `upsertOne`, `removeOne`, `selectAll` and `selectById`. It works inside `createSlice` with the `adapter.setAll` and similar helpers.

```js
import { createEntityAdapter, createSlice } from "@reduxjs/toolkit";

const usersAdapter = createEntityAdapter();

const usersSlice = createSlice({
  name: "users",
  initialState: usersAdapter.getInitialState(),
  reducers: {
    userReceived: usersAdapter.upsertOne,
  },
});

export const usersSelectors = usersAdapter.getSelectors((state) => state.users);
```

## 79: Why store filters, sort order and page number in the URL?

URL state can be shared, bookmarked and restored after a reload. It also works with the browser's back and forward buttons. Users expect a filtered list to stay filtered when they come back to it, so the URL is often the right home for these values.

## 80: How do you read and update query parameters in React Router?

The `useSearchParams` hook returns a `URLSearchParams` object and a setter. You read values with `get` and write new ones with the setter, which updates the URL and re-renders the page. Vue Router and Angular's Router do the same job with `route.query` and `queryParams`.

```jsx
import { useSearchParams } from "react-router";

function ProductFilter() {
  const [searchParams, setSearchParams] = useSearchParams();
  const sort = searchParams.get("sort") ?? "newest";

  return (
    <select
      value={sort}
      onChange={(e) => setSearchParams({ sort: e.target.value })}
    >
      <option value="newest">Newest</option>
      <option value="price">Price</option>
    </select>
  );
}
```

## 81: How do you avoid race conditions when a request depends on state?

When a newer request starts, older responses can arrive later and overwrite newer data. Use `AbortController` to cancel the older request, or ignore responses that do not match the latest request. Server cache libraries handle this for you by keying the request on its inputs.

```js
let controller;

export async function search(term) {
  controller?.abort();
  controller = new AbortController();
  const response = await fetch(`/api/search?q=${encodeURIComponent(term)}`, {
    signal: controller.signal,
  });
  return response.json();
}
```

## 82: What is the stale closure problem in React state updates?

A function that reads state captures the value from the render where it was created. If you call it many times before the next render, it sees the old value. Using the functional form of the setter, such as `setCount((c) => c + 1)`, reads the latest value from React.

## 83: Why does the functional form of a setter matter for batched updates?

React can batch several updates into one render. With `setCount(count + 1)` called three times in one handler, every call uses the same old `count`, so the count goes up by one. With `setCount((c) => c + 1)` each call builds on the last, so the total is three.

## 84: How do you share state between sibling components without a library?

Lift the state into the nearest common parent and pass it down through props, or move it into a module-level store, or use Context. A module-level store is simple but is shared across every render of the app, so it can leak state between server requests when rendering on the server.

## 85: How does Vue's reactive() share state between components?

A plain object wrapped in `reactive` in a separate module can be imported by many components, and they all read and write the same data. The state is shared as long as the module is loaded once. It is a light option for small apps, but Pinia adds devtools, testing and SSR support.

```js
// store/cart.js
import { reactive } from "vue";

export const cart = reactive({ items: [] });

// In any component:
// import { cart } from '@/store/cart';
// cart.items.push(item);
```

## 86: What is the main caveat of reactive() in Vue?

Destructuring a reactive object loses its reactivity, because the destructured values are copied as plain values. Use `toRefs` or `storeToRefs` (for Pinia stores) to keep them reactive. Also, replacing the whole object with a new one breaks the link, so assign properties instead.

## 87: How does Angular service-based state work with BehaviorSubject?

A service holds a `BehaviorSubject` that stores the current value, and it exposes an observable with `asObservable()`. Components subscribe to it, and the subject emits a new value on each change. A `BehaviorSubject` gives the latest value to new subscribers right away, which `Subject` does not.

```ts
import { BehaviorSubject } from "rxjs";
import { Injectable } from "@angular/core";

@Injectable({ providedIn: "root" })
export class CartService {
  private itemsSubject = new BehaviorSubject<string[]>([]);
  readonly items$ = this.itemsSubject.asObservable();

  add(item: string) {
    this.itemsSubject.next([...this.itemsSubject.value, item]);
  }
}
```

## 88: How does Angular state work with signals in a service?

A service can hold a private `signal` and expose it as a read-only signal with `asReadonly()`. Components read it in templates, and `computed` can derive values from it. Angular updates only the parts of the view that depend on a changed signal.

```ts
import { Injectable, computed, signal } from "@angular/core";

@Injectable({ providedIn: "root" })
export class CartStore {
  private readonly _items = signal<string[]>([]);
  readonly items = this._items.asReadonly();
  readonly count = computed(() => this._items().length);

  add(item: string) {
    this._items.update((items) => [...items, item]);
  }
}
```

## 89: What is the difference between a Subject and a ReplaySubject?

A `Subject` sends each value only to subscribers who are already listening. A `ReplaySubject(n)` stores the last n values and sends them to new subscribers. Use a replay subject when a late subscriber needs recent history.

## 90: What is a Svelte store?

A Svelte store is an object with a `subscribe` method that holds a value. `writable` creates a store you can set and update, and `derived` creates one from other stores. Svelte components read them with the `$` prefix, and Svelte 5 also offers runes such as `$state` for many cases.

## 91: How do you test a reducer?

Call the reducer directly with a state and an action, then check the returned state. Because reducers are pure, no mocks are needed. Test the initial state too, and check that the original state object was not changed.

```js
import { describe, expect, it } from "vitest";
import cartReducer, { itemAdded } from "./cartSlice";

it("adds an item without changing the old state", () => {
  const before = { items: [] };
  const after = cartReducer(before, itemAdded({ id: "sku-1" }));

  expect(after.items).toHaveLength(1);
  expect(before.items).toHaveLength(0);
});
```

## 92: How do you test a Zustand store outside React?

Zustand stores are plain functions, so you can call `getState()` and actions directly. Reset the store between tests by setting its state back to the initial values, otherwise one test can affect the next.

```js
import { beforeEach, expect, it } from "vitest";
import { useCartStore } from "./cartStore";

beforeEach(() => {
  useCartStore.setState({ items: [] });
});

it("adds an item", () => {
  useCartStore.getState().addItem({ id: "sku-1" });
  expect(useCartStore.getState().items).toHaveLength(1);
});
```

## 93: How do you persist Zustand state to localStorage?

Wrap the store creator with the `persist` middleware from `zustand/middleware` and give it a storage name. Zustand saves the state under that key and reads it back on startup. Use the `partialize` option to save only the fields that should survive a reload.

```js
import { create } from "zustand";
import { persist } from "zustand/middleware";

export const useSettings = create(
  persist(
    (set) => ({
      theme: "light",
      token: "",
      setTheme: (theme) => set({ theme }),
    }),
    {
      name: "settings",
      partialize: (state) => ({ theme: state.theme }),
    },
  ),
);
```

## 94: What is state hydration in server-side rendering?

Hydration means the server sends the initial state with the HTML, and the browser loads that state before it attaches event handlers. If the server and client states differ, React or Vue shows a hydration mismatch. Pass the state from the server into the store on the client so both sides render the same markup.

## 95: What is the risk of a global store on the server?

A store created at module level on the server is shared by every request, so one user's data can appear in another user's page. Create the store per request, or use a store factory and pass it through context. This is a common security bug in SSR apps.

## 96: What does Redux DevTools offer?

Redux DevTools shows every dispatched action, the state before and after each one, and a diff of what changed. It can replay actions, which is called time travel debugging. `configureStore` connects to it automatically in development.

## 97: How do you log state changes in a store?

Use middleware in Redux or a `subscribe` call in other stores to print the action and new state. Keep logging in development only, and never log tokens, passwords or personal data. Browser DevTools and framework devtools (React DevTools, Vue DevTools) are often enough for quick checks.

## 98: How do you choose between useState, useReducer, Context and a store?

Start with `useState` for local values. Use `useReducer` when one component has several related updates. Use Context for values that many components read and that rarely change, such as the theme. Use a store when state changes often, is read in many places, or needs its own actions and tooling.

## 99: What is the problem with Context for frequently changing values?

Every component that calls `useContext` re-renders when the context value changes, even if it only reads one field. If the value changes many times per second, such as a mouse position, the whole subtree re-renders. A store with selectors avoids this because each component subscribes to its own slice.

## 100: How do you represent loading, error and success without flags?

Use one status field with a discriminated union in TypeScript, so each state has only the fields it needs. The type checker then stops you from reading data before it exists. This is the same idea as a state machine, applied to a single request.

```ts
type Request<T> =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: T }
  | { status: "error"; error: Error };

function render(state: Request<string[]>) {
  switch (state.status) {
    case "success":
      return state.data.join(", ");
    case "error":
      return state.error.message;
    default:
      return "Loading or not started";
  }
}
```

# Advanced Questions (101-150)

## 101: How do signals track dependencies?

When a computed value or effect runs, it reads signals, and the runtime records each read as a dependency. When a signal changes, it marks its dependents as possibly stale. Dependents then recalculate only when someone reads them, which is a push-pull design: writes push a notification, and reads pull the fresh value.

## 102: What is a glitch in reactive code and how do signal libraries avoid it?

A glitch happens when a derived value is computed from a mix of new and old inputs, so it briefly shows a wrong value. For example, if `a` and `b` both feed `c`, and an update changes `a` first, `c` could be computed with the new `a` and old `b`. Signal libraries avoid this by marking the graph first and computing each node once, in dependency order.

## 103: How does a signal decide whether a value changed?

Most signal libraries use `Object.is` to compare the old and new values, so writing the same primitive does nothing. Objects are compared by reference, so writing a new object always counts as a change. Angular's `signal` accepts a custom `equal` function for cases like comparing the content of two arrays.

```ts
import { signal } from "@angular/core";

const ids = signal<number[]>([1, 2], {
  equal: (a, b) => a.length === b.length && a.every((v, i) => v === b[i]),
});
```

## 104: How does Angular's effect differ from computed?

A `computed` is a pure derived value that returns a result and has no side effects. An `effect` runs a function for its side effects, such as logging or updating a DOM element outside Angular, and it does not return a value. Writing to signals inside an effect is allowed in recent Angular versions but should be used carefully, because it can cause extra change detection work or loops.

## 105: What does untracked do in Angular?

Reading a signal inside `untracked` runs the code without adding a dependency. This is useful inside an `effect` when you need a value but do not want the effect to re-run when it changes.

```ts
import { effect, signal, untracked } from "@angular/core";

const userId = signal(1);
const theme = signal("dark");

effect(() => {
  const id = userId(); // re-runs when userId changes
  const currentTheme = untracked(theme); // does not re-run when theme changes
  console.log(id, currentTheme);
});
```

## 106: What is the TC39 signals proposal?

The TC39 signals proposal aims to add a shared signal primitive to the JavaScript language, so libraries like Angular, Preact and Solid could interoperate. It was still a proposal at the time of writing, so check the TC39 proposals repository for the current stage before you describe it as available in the language.

## 107: How does Preact signals update the DOM without re-rendering components?

When you put a signal in JSX, Preact updates the matching text or attribute directly, without running the component function again. This skips the virtual DOM diff for that binding. The component only re-renders when it reads a signal's value inside its own render body.

## 108: How would you build a minimal store with subscribe and getState?

A store keeps the state in a closure, returns `getState`, `setState` and `subscribe`, and calls each listener after a change. Libraries like Zustand are built this way, and you can write the core in about twenty lines. The key detail is that `subscribe` returns an unsubscribe function.

```js
export function createStore(initialState) {
  let state = initialState;
  const listeners = new Set();

  return {
    getState: () => state,
    setState(update) {
      const next = typeof update === "function" ? update(state) : update;
      state = { ...state, ...next };
      listeners.forEach((listener) => listener(state));
    },
    subscribe(listener) {
      listeners.add(listener);
      return () => listeners.delete(listener);
    },
  };
}
```

## 109: Why does useSyncExternalStore need getSnapshot to be consistent?

React may call `getSnapshot` several times during a render, and it compares the results to detect changes. If the values are not consistent for the same store state, React may render an inconsistent UI or loop forever. The value must be a pure read of the store that returns the same reference until the store changes.

## 110: What is tearing and how do external stores avoid it?

Tearing is when different parts of one UI show different versions of the same store during a concurrent render. React can pause a render partway through, and the store might change before the render finishes. `useSyncExternalStore` avoids this by checking the snapshot after rendering and re-rendering synchronously if it changed.

## 111: How do startTransition and state updates interact?

Updates wrapped in `startTransition` are marked as non-urgent, so React can keep the current UI responsive while it prepares the new view. Typing should stay urgent, while a filter over a large list can be a transition. Transitions can be interrupted, so do not use them for updates that must show right away.

```jsx
import { startTransition, useState } from "react";

function Search({ items }) {
  const [query, setQuery] = useState("");
  const [filtered, setFiltered] = useState(items);

  function onChange(e) {
    setQuery(e.target.value); // urgent: the input updates right away
    startTransition(() => {
      setFiltered(items.filter((item) => item.includes(e.target.value)));
    });
  }

  return <input value={query} onChange={onChange} />;
}
```

## 112: How do Redux subscribers get notified and batched?

Redux calls every subscriber after each dispatch. React-Redux v8 and later connects each `useSelector` call through `useSyncExternalStore`, so a component re-renders only when its selected value changes. React also batches the state updates that happen in the same event, so several dispatches in one click usually produce one render.

## 113: What is event sourcing and how does it relate to reducers?

Event sourcing stores a list of events as the source of truth, and the current state is the result of applying those events in order. A reducer is the same function shape: state plus an event returns new state. Replaying the event log rebuilds state, which is useful for audit trails and undo.

## 114: How would you implement undo and redo for a form?

Keep a stack of past states and a stack of future states. On each change, push the current state to the past stack and clear the future stack. Undo moves the top of the past stack to the present, and redo does the reverse. Store only the changed fields when the state is large, using patches.

## 115: How do Immer patches help with undo?

Immer can record patches with `enablePatches` and `produceWithPatches`. A patch describes a single change, and an inverse patch can undo it. Storing patches uses less memory than storing full copies of the state.

```js
import { enablePatches, produceWithPatches } from "immer";

enablePatches();

const [next, patches, inversePatches] = produceWithPatches(base, (draft) => {
  draft.items.push("new item");
});
// Apply inversePatches with applyPatches() to undo the change
```

## 116: How do you design cache keys for server state?

A cache key should include every input that changes the response, such as an id, a filter, a page number and the user id. Use a stable structure, like an array with the resource name first, so you can invalidate all related keys with one prefix. Keys that leave out an input cause one user's data to show for another.

## 117: How does invalidation by prefix work in TanStack Query?

`invalidateQueries({ queryKey: ['orders'] })` matches every key that starts with `'orders'`, including `['orders', 42]` and `['orders', 'list', { status: 'open' }]`. This lets a mutation refresh every related list and detail view. Use `exact: true` when you want to match only one key.

## 118: How does normalized caching differ from a document cache?

A document cache stores each query's result as a separate blob, so the same entity can appear in many blobs and go out of date. A normalized cache, like Apollo Client's `InMemoryCache` or urql's Graph Cache, stores each entity once by its id and links the results to it. An update to one entity then updates every query that uses it.

## 119: What is a conflict in offline-first state?

A conflict happens when the same record changes on two devices, or on the device and the server, while offline. Each change is valid on its own, but they cannot both be kept. You must pick a rule, such as last write wins, server wins, field-level merge, or asking the user.

## 120: How would you queue mutations while offline?

Save each mutation with its id, timestamp and payload in IndexedDB before you try to send it. Send them in order when the network returns, remove each one after the server confirms it, and retry the failed ones with a backoff. Use an idempotency key so a retry does not create a duplicate order.

```js
async function sendPending(queue, send) {
  for (const mutation of queue.items()) {
    try {
      await send(mutation); // include mutation.id as an Idempotency-Key header
      await queue.remove(mutation.id);
    } catch {
      break; // stop and try again later
    }
  }
}
```

## 121: What are CRDTs and where do they fit in front end state?

A CRDT (conflict-free replicated data type) is a data structure that merges concurrent changes without a central coordinator, and every replica reaches the same result. Libraries such as Yjs and Automerge use them for collaborative text and documents. They are useful when many users edit the same data at once and conflicts must merge rather than be rejected.

## 122: How do CRDTs differ from last write wins?

Last write wins keeps the change with the latest timestamp and throws away the others, so some edits are lost. A CRDT keeps all concurrent changes by merging them according to rules built into the type, such as keeping both inserted characters. The trade-off is more memory and a more complex data model.

## 123: How do you avoid memory leaks from subscriptions?

Every subscription should be removed when the component or service goes away. In React, return the unsubscribe function from `useEffect`. In Angular, use `takeUntilDestroyed` or the `async` pipe, and in Vue, call the stop function or use `onUnmounted`.

```jsx
import { useEffect } from "react";

function Clock({ store }) {
  useEffect(() => {
    const unsubscribe = store.subscribe(() => {});
    return () => unsubscribe(); // runs on unmount
  }, [store]);
  return null;
}
```

## 124: How do you split state across micro frontends?

Each micro frontend owns its own state, and the shell shares only a small set of values, such as the user session, the locale and the theme. Share them through a published contract, such as a custom event or a small shared package with a fixed API. Avoid sharing one global store, since teams then depend on each other's state shapes.

## 125: How do you add reducers later in Redux Toolkit?

Code-split features can add their own slices when they load. Redux Toolkit 2 provides `combineSlices`, and a slice can be injected into the root reducer with `slice.injectInto`. This keeps the initial bundle small while the store still has every slice once the feature loads.

## 126: Why do selectors need memoization and when does memoization break?

A selector that builds a new array or object on every call makes components re-render even when the data is the same. `createSelector` from Reselect caches the result when its inputs stay the same. Memoization breaks when the input objects are new each time, such as when a store returns a new object on every update, so the cache never hits.

```js
import { createSelector } from "reselect";

const selectItems = (state) => state.cart.items;
export const selectTotal = createSelector(selectItems, (items) =>
  items.reduce((sum, item) => sum + item.price, 0),
);
```

## 127: Why should large data stay out of global state?

Putting many large objects into a global store makes every update more expensive and makes it harder to know what changed. Keep big lists in a server cache, and store only the ids or the view state in the global store. For very large lists, pair this with windowing, which renders only the visible rows.

## 128: Why are non-serializable values a problem in Redux state?

Redux Toolkit checks in development that actions and state contain only plain data. Non-serializable values such as class instances, promises and functions break time travel, persistence and DevTools. Keep those values in a separate place, or store their serializable id instead.

## 129: How should you store auth tokens in a client app?

Plain localStorage is readable by any script on the page, so an XSS bug can steal the token. A safer option is an httpOnly, Secure, SameSite cookie set by the server, which JavaScript cannot read. Keep tokens out of the global store, and avoid putting them in persisted state.

## 130: How do you clear state on logout?

Reset every store that holds user data, clear the server cache, and remove persisted keys from storage. Redux users often use a root reducer that returns the initial state on a logout action. Forgetting one store can show the previous user's data to the next user.

```js
const rootReducer = (state, action) => {
  if (action.type === "auth/loggedOut") {
    state = undefined; // each slice falls back to its initial state
  }
  return appReducer(state, action);
};
```

## 131: How do you handle two mutations that change the same entity?

If both mutations are sent, the server may apply them in an unexpected order. Use a version number or `updatedAt` value, and reject writes that are based on an old version, which is called optimistic concurrency. The client then refetches and asks the user to merge the change.

## 132: What are impossible states and how do state machines prevent them?

An impossible state is a combination of values the app should never reach, like a form that is both submitting and showing a success message. A state machine limits the app to a set of valid states, and each event can move only to the states it allows. This makes it much harder to write code that reaches an invalid combination.

## 133: How would you design the state for a live dashboard fed by a WebSocket?

Keep the latest value of each metric in a normalized store keyed by metric id, and update it when a message arrives. Throttle or batch updates so the UI does not re-render for every message. Keep the initial data in a server cache, and let the socket patch that cache so the two stay in step.

## 134: How would you design state for search-as-you-type?

Keep the raw input text in local state, and debounce the value before it becomes a query key. Use the query key in a server cache library so repeated terms reuse cached results. Cancel or ignore responses for older queries, and store the final search term in the URL so the search can be shared.

## 135: How would you share a shopping cart across browser tabs?

Use the `storage` event on `window` or a `BroadcastChannel` to announce changes to other tabs. Each tab updates its store when a message arrives. Store the source of truth in localStorage or IndexedDB, and send only the new state or a patch, so tabs do not loop by sending the same message back.

```js
const channel = new BroadcastChannel("cart");

export function publishCart(items) {
  channel.postMessage({ type: "cart/updated", items });
}

channel.onmessage = (event) => {
  if (event.data.type === "cart/updated") {
    useCartStore.setState({ items: event.data.items });
  }
};
```

## 136: How would you migrate from Redux to Zustand in a large app?

Move one feature at a time and let both stores run side by side. Start with the leaf features that have the fewest dependencies, and keep the public hooks the same so components do not change. Move server data to a server cache library first, since that often removes most of the Redux code.

## 137: How would you keep a long multi-step form state across a page refresh?

Store the form values with a persist step that saves to sessionStorage or IndexedDB, keyed by the form id. Save only the values the user typed, not the validation results. Clear the saved draft after a successful submit, and check the saved version so an old draft does not break a newer form.

## 138: When should a notification count live in a global store instead of a server cache?

If the count comes from the server and changes on its own, a server cache with polling or a socket keeps it up to date, and it is the natural owner. A global store is better when the count is also changed locally and immediately, such as marking a notification as read. Pick one owner, and use the other only to read from it.

## 139: How does Angular change detection work with signals?

When a template reads a signal, Angular marks that view for update when the signal changes, so it does not need to check the whole tree. In zoneless apps, signal changes are the main way Angular knows to update. Components with `ChangeDetectionStrategy.OnPush` benefit most, because only views with changed inputs or signals run their checks.

## 140: What are the caveats of Vue's reactivity system?

Vue 3 tracks reads and writes through a Proxy, so adding new properties is detected, unlike Vue 2. The main pitfalls are destructuring, which copies values out and loses reactivity, and replacing the whole reactive object, which breaks any code that holds the old reference. Also, `ref` values need `.value` in script code, but not in templates.

## 141: Why does mutating a store object in React not re-render the component?

React decides whether to re-render by checking if the value a component read is a new reference. If you mutate the same object and keep its reference, the component sees the same value and skips the update. Create a new object or use a library that handles the update for you.

## 142: How does NgRx Signals help with state in Angular?

`@ngrx/signals` offers `signalStore`, which holds state as signals with computed values and methods that update it. It is built on Angular signals, so templates and effects react to changes without RxJS. It suits feature state, and teams that already use NgRx often keep the older store and effects for complex async flows.

## 143: How do you handle derived state that depends on several stores?

Derive the value in a selector or computed that reads from each store, rather than copying the data into a third store. This keeps one source of truth for each piece of data. Avoid cycles where store A updates store B and B updates A, since they can loop or give inconsistent results.

## 144: What are the trade-offs of one global store versus many small atoms?

A single store is easy to inspect and has one place for actions and devtools, but every change flows through a shared object. Many atoms give fine-grained updates and natural composition, but the dependency graph can be hard to follow, and devtools may need extra setup. Most apps use a mix, with a few shared stores and many local atoms.

## 145: How do listener middleware and sagas differ from thunks?

Thunks run async logic inside the action creator, and they are simple for request and response flows. RTK's `createListenerMiddleware` runs a function after matching actions, which suits side effects that react to many events. Sagas, from redux-saga, use generators to cancel, race and retry tasks, which is more powerful but harder to read.

```js
import { createListenerMiddleware } from "@reduxjs/toolkit";
import { itemAdded } from "./cartSlice";

export const listener = createListenerMiddleware();

listener.startListening({
  actionCreator: itemAdded,
  effect: async (action, listenerApi) => {
    await fetch("/api/analytics", {
      method: "POST",
      body: JSON.stringify(action.payload),
      signal: listenerApi.signal,
    });
  },
});
```

## 146: How do you test race conditions in state code?

Use a fake fetch or a controlled promise that you resolve in a set order, such as resolving the second request before the first. Assert that the final state matches the latest request. Testing with real timers and random delays makes these tests flaky, so control the order yourself.

## 147: How does a vanilla store become a React hook in Zustand?

Zustand's core `createStore` from `zustand/vanilla` holds the state and listeners. The React binding wraps it with `useSyncExternalStore`, so the hook reads a selected slice of the store. This split lets the same store work in React, in plain JavaScript and in tests.

## 148: How do you version and migrate persisted state?

Store a version number with the persisted data, and run a migration function when the saved version is older than the current one. Drop or transform fields that changed, and fall back to defaults if the data is invalid. Without this, a new app version can crash when it reads old data from localStorage.

```js
import { create } from "zustand";
import { persist } from "zustand/middleware";

export const useSettings = create(
  persist(() => ({ theme: "light", density: "comfortable" }), {
    name: "settings",
    version: 2,
    migrate: (persisted, version) => {
      if (version < 2) {
        return { ...persisted, density: "comfortable" };
      }
      return persisted;
    },
  }),
);
```

## 149: How do you monitor state errors in production?

Catch errors in reducers, middleware and async actions, and send them to an error tracker with enough context to reproduce them. Strip personal data and tokens from actions and state before logging them. Error boundaries in React and the `ErrorHandler` in Angular catch render errors, while async code needs its own handling.

## 150: How do you decide when an app needs a state library at all?

Start with the simplest tool that works: local state, then props or Context, then URL state, then a server cache for remote data. Add a store only when several distant parts of the app share changing data, or when the logic needs explicit actions and tracing. A library adds cost, so the team should be able to name the problem it solves.
