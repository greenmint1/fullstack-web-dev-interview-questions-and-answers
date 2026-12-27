# TanStack Store Interview Questions and Answers

_Last updated: December 6, 2026_

This file has 120 questions: 40 easy, 40 moderate and 40 advanced. The answers target @tanstack/store 0.11.3 and @tanstack/react-store 0.11.4, the latest versions on npm. The API covers atoms, stores, batching, async atoms and the React hooks.

## Table of Contents

- [Easy Questions (1-40)](#easy-questions-1-40)
- [Moderate Questions (41-80)](#moderate-questions-41-80)
- [Advanced Questions (81-120)](#advanced-questions-81-120)

### Easy Questions (1-40)

- [1: What is TanStack Store?](#1-what-is-tanstack-store)
- [2: What problem does TanStack Store solve?](#2-what-problem-does-tanstack-store-solve)
- [3: Which packages make up TanStack Store?](#3-which-packages-make-up-tanstack-store)
- [4: How do you install TanStack Store for a React app?](#4-how-do-you-install-tanstack-store-for-a-react-app)
- [5: What does framework-agnostic mean for TanStack Store?](#5-what-does-framework-agnostic-mean-for-tanstack-store)
- [6: How do you create a writable store?](#6-how-do-you-create-a-writable-store)
- [7: What does createStore return when you pass a plain value?](#7-what-does-createstore-return-when-you-pass-a-plain-value)
- [8: How do you read the current state from a store?](#8-how-do-you-read-the-current-state-from-a-store)
- [9: How do you update state in a store?](#9-how-do-you-update-state-in-a-store)
- [10: Can setState take a plain object instead of a function?](#10-can-setstate-take-a-plain-object-instead-of-a-function)
- [11: Why should setState return a new object instead of changing the old one?](#11-why-should-setstate-return-a-new-object-instead-of-changing-the-old-one)
- [12: Does setState notify subscribers when the new value is the same reference?](#12-does-setstate-notify-subscribers-when-the-new-value-is-the-same-reference)
- [13: What is an atom in TanStack Store?](#13-what-is-an-atom-in-tanstack-store)
- [14: How do you create a writable atom?](#14-how-do-you-create-a-writable-atom)
- [15: How do you update an atom?](#15-how-do-you-update-an-atom)
- [16: What is the difference between a store and an atom?](#16-what-is-the-difference-between-a-store-and-an-atom)
- [17: How do you subscribe to changes in a store?](#17-how-do-you-subscribe-to-changes-in-a-store)
- [18: Does subscribe call the listener right away?](#18-does-subscribe-call-the-listener-right-away)
- [19: How do you stop a subscription?](#19-how-do-you-stop-a-subscription)
- [20: What does a subscribe listener receive?](#20-what-does-a-subscribe-listener-receive)
- [21: What is a derived value in TanStack Store?](#21-what-is-a-derived-value-in-tanstack-store)
- [22: Can you set a derived atom directly?](#22-can-you-set-a-derived-atom-directly)
- [23: How does a derived atom know what to recompute?](#23-how-does-a-derived-atom-know-what-to-recompute)
- [24: When is a derived atom calculated?](#24-when-is-a-derived-atom-calculated)
- [25: What does createStore return when you pass a function?](#25-what-does-createstore-return-when-you-pass-a-function)
- [26: How do you read a slice of state in React?](#26-how-do-you-read-a-slice-of-state-in-react)
- [27: What does useSelector return if you leave out the selector?](#27-what-does-useselector-return-if-you-leave-out-the-selector)
- [28: What does useAtom return?](#28-what-does-useatom-return)
- [29: What does useCreateStore do?](#29-what-does-usecreatestore-do)
- [30: What does useCreateAtom do?](#30-what-does-usecreateatom-do)
- [31: How is a store shared with the whole app?](#31-how-is-a-store-shared-with-the-whole-app)
- [32: What is the useStore hook?](#32-what-is-the-usestore-hook)
- [33: What does the React adapter need from React?](#33-what-does-the-react-adapter-need-from-react)
- [34: What does batch do?](#34-what-does-batch-do)
- [35: What is an action in TanStack Store?](#35-what-is-an-action-in-tanstack-store)
- [36: How do you define actions on a store?](#36-how-do-you-define-actions-on-a-store)
- [37: Why can you destructure setState from the store?](#37-why-can-you-destructure-setstate-from-the-store)
- [38: What does the second type parameter of Store mean?](#38-what-does-the-second-type-parameter-of-store-mean)
- [39: Which framework adapters does the README list?](#39-which-framework-adapters-does-the-readme-list)
- [40: Where is TanStack Store used in the TanStack ecosystem?](#40-where-is-tanstack-store-used-in-the-tanstack-ecosystem)

### Moderate Questions (41-80)

- [41: How do you run several updates so subscribers run only once?](#41-how-do-you-run-several-updates-so-subscribers-run-only-once)
- [42: What does flush do?](#42-what-does-flush-do)
- [43: How do you share a store between React components?](#43-how-do-you-share-a-store-between-react-components)
- [44: How does createStoreContext help?](#44-how-does-createstorecontext-help)
- [45: What happens if you call useStoreContext outside its provider?](#45-what-happens-if-you-call-usestorecontext-outside-its-provider)
- [46: How do you stop a component from re-rendering on every store change?](#46-how-do-you-stop-a-component-from-re-rendering-on-every-store-change)
- [47: How do you compare selected objects by their fields instead of their reference?](#47-how-do-you-compare-selected-objects-by-their-fields-instead-of-their-reference)
- [48: What does the shallow helper do?](#48-what-does-the-shallow-helper-do)
- [49: What is compareDeep and when should you avoid it?](#49-what-is-comparedeep-and-when-should-you-avoid-it)
- [50: How do you use a custom equality check for an atom?](#50-how-do-you-use-a-custom-equality-check-for-an-atom)
- [51: How do you load async data into a store?](#51-how-do-you-load-async-data-into-a-store)
- [52: What states does createAsyncAtom report?](#52-what-states-does-createasyncatom-report)
- [53: How do you show loading and error states in React for an async atom?](#53-how-do-you-show-loading-and-error-states-in-react-for-an-async-atom)
- [54: When does createAsyncAtom start the request?](#54-when-does-createasyncatom-start-the-request)
- [55: How do you run a side effect when state changes?](#55-how-do-you-run-a-side-effect-when-state-changes)
- [56: How do you subscribe to a store inside a React component?](#56-how-do-you-subscribe-to-a-store-inside-a-react-component)
- [57: Why must you unsubscribe when a component unmounts?](#57-why-must-you-unsubscribe-when-a-component-unmounts)
- [58: Can subscribe take an object instead of a function?](#58-can-subscribe-take-an-object-instead-of-a-function)
- [59: Does the error handler in subscribe ever run?](#59-does-the-error-handler-in-subscribe-ever-run)
- [60: How do you test a store without React?](#60-how-do-you-test-a-store-without-react)
- [61: How do you reset a store to its starting values?](#61-how-do-you-reset-a-store-to-its-starting-values)
- [62: How do you keep nested state immutable?](#62-how-do-you-keep-nested-state-immutable)
- [63: How do you type a store in TypeScript?](#63-how-do-you-type-a-store-in-typescript)
- [64: How do you type a store that has actions?](#64-how-do-you-type-a-store-that-has-actions)
- [65: Can a derived atom depend on another derived atom?](#65-can-a-derived-atom-depend-on-another-derived-atom)
- [66: How does a derived atom record its dependencies?](#66-how-does-a-derived-atom-record-its-dependencies)
- [67: How do you read a value without subscribing to it?](#67-how-do-you-read-a-value-without-subscribing-to-it)
- [68: Can useSelector read a store and an atom in the same component?](#68-can-useselector-read-a-store-and-an-atom-in-the-same-component)
- [69: How do you render a long list from a store with less work?](#69-how-do-you-render-a-long-list-from-a-store-with-less-work)
- [70: How do you combine two stores into one derived value?](#70-how-do-you-combine-two-stores-into-one-derived-value)
- [71: What happens to subscriptions when a store is no longer needed?](#71-what-happens-to-subscriptions-when-a-store-is-no-longer-needed)
- [72: Why should a derived getter be pure?](#72-why-should-a-derived-getter-be-pure)
- [73: How do you update state from a React event handler?](#73-how-do-you-update-state-from-a-react-event-handler)
- [74: How do you choose between React state and a store?](#74-how-do-you-choose-between-react-state-and-a-store)
- [75: How do you migrate from useStore to useSelector?](#75-how-do-you-migrate-from-usestore-to-useselector)
- [76: What does react-store add on top of the core package?](#76-what-does-react-store-add-on-top-of-the-core-package)
- [77: How do you store data from a server response in a store?](#77-how-do-you-store-data-from-a-server-response-in-a-store)
- [78: What are the advantages of putting logic in actions?](#78-what-are-the-advantages-of-putting-logic-in-actions)
- [79: How do you get a store's initial value from local storage?](#79-how-do-you-get-a-stores-initial-value-from-local-storage)
- [80: How do you save state to local storage on every change?](#80-how-do-you-save-state-to-local-storage-on-every-change)

### Advanced Questions (81-120)

- [81: How does TanStack Store decide whether to notify subscribers?](#81-how-does-tanstack-store-decide-whether-to-notify-subscribers)
- [82: How does dependency tracking work internally?](#82-how-does-dependency-tracking-work-internally)
- [83: Why does batch use a depth counter?](#83-why-does-batch-use-a-depth-counter)
- [84: What happens if a subscriber writes state while the queue is flushing?](#84-what-happens-if-a-subscriber-writes-state-while-the-queue-is-flushing)
- [85: What does unsubscribe do internally?](#85-what-does-unsubscribe-do-internally)
- [86: How do derived atoms avoid returning stale values?](#86-how-do-derived-atoms-avoid-returning-stale-values)
- [87: What does each subscribe call cost?](#87-what-does-each-subscribe-call-cost)
- [88: How would you design a store for a large list?](#88-how-would-you-design-a-store-for-a-large-list)
- [89: What happens to an async atom if the component unmounts before the promise resolves?](#89-what-happens-to-an-async-atom-if-the-component-unmounts-before-the-promise-resolves)
- [90: Can createAsyncAtom cancel a request?](#90-can-createasyncatom-cancel-a-request)
- [91: What breaks if you mutate state in place?](#91-what-breaks-if-you-mutate-state-in-place)
- [92: How do you select an array without re-rendering on every store change?](#92-how-do-you-select-an-array-without-re-rendering-on-every-store-change)
- [93: How does the React adapter stay in sync with the store during rendering?](#93-how-does-the-react-adapter-stay-in-sync-with-the-store-during-rendering)
- [94: How do you avoid re-rendering a large form on every keystroke?](#94-how-do-you-avoid-re-rendering-a-large-form-on-every-keystroke)
- [95: Why should you avoid a module-level store on the server?](#95-why-should-you-avoid-a-module-level-store-on-the-server)
- [96: How do you test a derived atom?](#96-how-do-you-test-a-derived-atom)
- [97: What is the best way to test a component that uses a store?](#97-what-is-the-best-way-to-test-a-component-that-uses-a-store)
- [98: How is TanStack Store different from Redux?](#98-how-is-tanstack-store-different-from-redux)
- [99: How is TanStack Store different from Zustand?](#99-how-is-tanstack-store-different-from-zustand)
- [100: When should you not use TanStack Store?](#100-when-should-you-not-use-tanstack-store)
- [101: Why can't you pass a compare option to createStore?](#101-why-cant-you-pass-a-compare-option-to-createstore)
- [102: Why does Store bind its methods in the constructor?](#102-why-does-store-bind-its-methods-in-the-constructor)
- [103: How do ReadonlyStore and Store differ in types?](#103-how-do-readonlystore-and-store-differ-in-types)
- [104: How does toObserver fit into subscribe?](#104-how-does-toobserver-fit-into-subscribe)
- [105: How does useCreateStore keep the same store across renders?](#105-how-does-usecreatestore-keep-the-same-store-across-renders)
- [106: How do you implement an optimistic update?](#106-how-do-you-implement-an-optimistic-update)
- [107: How do you debug which update changed a value?](#107-how-do-you-debug-which-update-changed-a-value)
- [108: How do you handle a value that changes many times per second?](#108-how-do-you-handle-a-value-that-changes-many-times-per-second)
- [109: How do you hydrate a store from server-rendered data?](#109-how-do-you-hydrate-a-store-from-server-rendered-data)
- [110: How do you organize stores in a large app?](#110-how-do-you-organize-stores-in-a-large-app)
- [111: Can you call actions outside React?](#111-can-you-call-actions-outside-react)
- [112: Why keep derived getters free of side effects?](#112-why-keep-derived-getters-free-of-side-effects)
- [113: How do you make an expensive derived value cheaper?](#113-how-do-you-make-an-expensive-derived-value-cheaper)
- [114: How do you handle a derived value that reads many atoms?](#114-how-do-you-handle-a-derived-value-that-reads-many-atoms)
- [115: How is state shared between atoms and stores?](#115-how-is-state-shared-between-atoms-and-stores)
- [116: Why does the subscribe listener get the value and not the atom?](#116-why-does-the-subscribe-listener-get-the-value-and-not-the-atom)
- [117: How do you handle errors in async atoms?](#117-how-do-you-handle-errors-in-async-atoms)
- [118: How does a React component decide when to re-render?](#118-how-does-a-react-component-decide-when-to-re-render)
- [119: How would you structure state for a multi-step wizard?](#119-how-would-you-structure-state-for-a-multi-step-wizard)
- [120: What versions does this file target, and how would you check them?](#120-what-versions-does-this-file-target-and-how-would-you-check-them)

---

# Easy Questions (1-40)

## 1: What is TanStack Store?

TanStack Store is an immutable, reactive data store. It holds state, lets you update it, and tells subscribers when the state changes. The project describes itself as the core of the TanStack ecosystem, and it is mostly used inside other TanStack libraries for their internal state.

## 2: What problem does TanStack Store solve?

It gives you a small, typed place to keep state that several parts of an app need. Components and plain code can read the state, update it, and react to changes without passing props through many layers. It stays small and does not depend on any UI framework.

## 3: Which packages make up TanStack Store?

The core package is `@tanstack/store`. It has no UI code and works in any JavaScript runtime. The React adapter is `@tanstack/react-store`, and it builds on the core package. The README lists adapters for other frameworks too, but this file covers the core and React.

## 4: How do you install TanStack Store for a React app?

Install both packages. The React adapter depends on the core package, so you can install them together.

```bash
npm install @tanstack/store @tanstack/react-store
```

## 5: What does framework-agnostic mean for TanStack Store?

It means the core store does not know about React, Vue or any other UI library. You can use it in Node.js, in a plain browser script, or in a UI app. An adapter for a framework connects the store to that framework's rendering.

## 6: How do you create a writable store?

Call `createStore` with an initial value. The result is a `Store` instance with `state`, `get()`, `setState()` and `subscribe()`.

```ts
import { createStore } from "@tanstack/store";

const counterStore = createStore({ count: 0 });
```

## 7: What does createStore return when you pass a plain value?

It returns a `Store`, which can be written to. A store is a wrapper around one atom. The atom holds the value, and the store adds methods to read and update it.

## 8: How do you read the current state from a store?

Use the `state` getter or the `get()` method. Both return the same current value.

```ts
console.log(counterStore.state.count);
console.log(counterStore.get().count);
```

## 9: How do you update state in a store?

Call `setState` with an updater function. The function gets the previous state and returns the new state. Return a new object instead of changing the old one.

```ts
counterStore.setState((prev) => ({ ...prev, count: prev.count + 1 }));
```

## 10: Can setState take a plain object instead of a function?

No. In the current API, `setState` only takes an updater function with the type `(prev: T) => T`. To change one field, spread the previous state and set the field.

## 11: Why should setState return a new object instead of changing the old one?

The store checks for changes with `Object.is`. If you change the same object in place, the reference stays the same, so the store thinks nothing changed. Subscribers and components will not update.

## 12: Does setState notify subscribers when the new value is the same reference?

No. If the new value is the same as the old one by `Object.is`, the store skips the notification. You can use the `compare` option on atoms to change this rule.

## 13: What is an atom in TanStack Store?

An atom is the smallest unit of state. It holds one value and lets you read it, set it and subscribe to it. A store is built on top of an atom.

## 14: How do you create a writable atom?

Call `createAtom` with an initial value. The result has a `set` method and the same read methods as a store.

```ts
import { createAtom } from "@tanstack/store";

const countAtom = createAtom(0);
```

## 15: How do you update an atom?

Call `set` with a new value, or with a function that gets the previous value.

```ts
countAtom.set(5);
countAtom.set((prev) => prev + 1);
```

## 16: What is the difference between a store and an atom?

A store gives you `setState` and optional actions, and it is the usual choice for grouped state such as an object with several fields. An atom gives you `set`, and it is the usual choice for a single value such as a number or a string. Under the hood, a store wraps one atom.

## 17: How do you subscribe to changes in a store?

Call `subscribe` with a listener function. It returns an object with an `unsubscribe` method. The listener gets the new value each time it changes.

```ts
const subscription = counterStore.subscribe((value) => {
  console.log("count is", value.count);
});
```

## 18: Does subscribe call the listener right away?

No. The listener runs only after a later change. If you need the current value on start, read `state` yourself and then subscribe.

## 19: How do you stop a subscription?

Call `unsubscribe()` on the object that `subscribe` returned. The listener will not run again after that.

```ts
subscription.unsubscribe();
```

## 20: What does a subscribe listener receive?

It receives the new value of the store or atom. For a store, that is the full state object. For an atom, it is the value itself.

## 21: What is a derived value in TanStack Store?

A derived value is computed from other state. You create it by passing a function to `createAtom` or `createStore`. The function reads the other atoms or stores, and the result updates when they change.

```ts
const countAtom = createAtom(0);
const doubleAtom = createAtom(() => countAtom.get() * 2);
```

## 22: Can you set a derived atom directly?

No. An atom created from a function is a `ReadonlyAtom`. It has no `set` method. Change the source atoms, and the derived value updates on its own.

## 23: How does a derived atom know what to recompute?

While the function runs, every `get()` call on another atom is recorded as a dependency. When one of those dependencies changes, the derived atom is marked as stale. The next read recalculates it.

## 24: When is a derived atom calculated?

It is calculated when it is read, not when it is created. Until someone reads it, the function does not run.

## 25: What does createStore return when you pass a function?

It returns a `ReadonlyStore`. This store has `state`, `get()` and `subscribe()`, but no `setState` and no `actions`. It is the store version of a derived value.

## 26: How do you read a slice of state in React?

Use the `useSelector` hook. Pass the store and a selector function. The component re-renders only when the selected value changes.

```tsx
import { useSelector } from "@tanstack/react-store";

function Counter() {
  const count = useSelector(counterStore, (state) => state.count);
  return <p>{count}</p>;
}
```

## 27: What does useSelector return if you leave out the selector?

It returns the whole value of the store or atom. Leaving out the selector is fine for atoms with one simple value, such as a number.

```tsx
const count = useSelector(countAtom);
```

## 28: What does useAtom return?

It returns a tuple with the current value and the atom's `set` function. It is a short way to read and write a writable atom in one component.

```tsx
const [count, setCount] = useAtom(countAtom);
```

## 29: What does useCreateStore do?

It creates a store for one component instance. The store is created once for the lifetime of the component, so it keeps its state across re-renders. Use it when the state belongs to one component and not to the whole app.

```tsx
import { useCreateStore } from "@tanstack/react-store";

function Form() {
  const formStore = useCreateStore({ name: "" });
  // ...
}
```

## 30: What does useCreateAtom do?

It is the atom version of `useCreateStore`. It creates an atom once for each component instance. Pass a value to get a writable atom, or a function to get a derived atom.

```tsx
const countAtom = useCreateAtom(0);
```

## 31: How is a store shared with the whole app?

Create it at module level in its own file, then import it where you need it. Every import gets the same instance. This is the usual way to share state across components.

```ts
// stores/cart.ts
import { createStore } from "@tanstack/store";

export const cartStore = createStore({ items: [] as string[] });
```

## 32: What is the useStore hook?

It is an older name for `useSelector`. The package marks it as deprecated. New code should call `useSelector` with the same arguments.

## 33: What does the React adapter need from React?

The peer dependency for `react` covers React 16.8 through 19. The adapter also depends on `use-sync-external-store`, which connects the store to React's rendering.

## 34: What does batch do?

It groups several updates together. Subscribers run after the outermost batch ends, not after each write. Use it when one action changes several values.

```ts
import { batch } from "@tanstack/store";

batch(() => {
  counterStore.setState((s) => ({ ...s, count: s.count + 1 }));
  counterStore.setState((s) => ({ ...s, count: s.count + 1 }));
});
```

## 35: What is an action in TanStack Store?

An action is a named function that updates the store. Actions keep update logic out of components. You define them when you create the store, and you call them through `store.actions`.

## 36: How do you define actions on a store?

Pass a factory function as the second argument to `createStore`. The factory gets `setState` and `get`, and it returns an object of action functions.

```ts
import { createStore } from "@tanstack/store";

const counterStore = createStore({ count: 0 }, ({ setState }) => ({
  increment: () => setState((s) => ({ ...s, count: s.count + 1 })),
  reset: () => setState(() => ({ count: 0 })),
}));

counterStore.actions.increment();
```

## 37: Why can you destructure setState from the store?

The store binds `setState`, `get` and `subscribe` in its constructor. That means `const { setState } = store` still works, because the function keeps its `this`. The action factory uses this to write short action functions.

## 38: What does the second type parameter of Store mean?

The second type parameter, often named `TActions`, is the type of the actions object. TypeScript uses it to type `store.actions`. The first type parameter is the state type.

## 39: Which framework adapters does the README list?

The README lists adapters for React, Solid, Vue, Angular, Svelte, Lit and Octane. Check each adapter's package name in its own docs before you install it.

## 40: Where is TanStack Store used in the TanStack ecosystem?

Other TanStack libraries use it for their internal state. It is built to be framework-agnostic, so each library can share the same core and only add a small adapter for each UI framework.

---

# Moderate Questions (41-80)

## 41: How do you run several updates so subscribers run only once?

Wrap the updates in `batch`. The store queues the notifications and sends them when the outermost batch ends. This is useful when one user action changes several fields.

## 42: What does flush do?

It sends the queued notifications right away. Most code does not need it, because updates and `batch` already flush. Calling `flush` inside a batch does nothing, because the batch flushes when it ends.

## 43: How do you share a store between React components?

You have two options. Import a module-level store in each component, or pass the store down with `createStoreContext`. Module-level stores are simpler. Context is better when each part of the app needs its own copy.

## 44: How does createStoreContext help?

It creates a `StoreProvider` and a `useStoreContext` hook. You put a bundle of stores or atoms in the provider's `value`, and any child can read them without prop drilling.

```tsx
import { createStoreContext } from "@tanstack/react-store";
import type { Atom, Store } from "@tanstack/store";

type AppStores = {
  countAtom: Atom<number>;
  totalsStore: Store<{ count: number }>;
};

export const { StoreProvider, useStoreContext } =
  createStoreContext<AppStores>();
```

## 45: What happens if you call useStoreContext outside its provider?

It throws an error. The hook only works inside the matching `StoreProvider`. Check the provider wraps the component tree.

## 46: How do you stop a component from re-rendering on every store change?

Use `useSelector` with a selector that returns only the value the component needs. The component re-renders only when that selected value changes.

```tsx
const isOpen = useSelector(uiStore, (state) => state.isOpen);
```

## 47: How do you compare selected objects by their fields instead of their reference?

Pass `compareShallow` as the `compare` option. Selectors that return a new object on each call would otherwise cause re-renders every time.

```tsx
import { compareShallow } from "@tanstack/store";
import { useSelector } from "@tanstack/react-store";

const summary = useSelector(
  todosStore,
  (s) => ({ count: s.items.length, label: s.label }),
  { compare: compareShallow },
);
```

## 48: What does the shallow helper do?

`shallow(objA, objB)` checks whether two objects have the same top-level fields. It only looks one level deep, so nested objects are compared by reference. It is handy when you write your own equality logic.

## 49: What is compareDeep and when should you avoid it?

`compareDeep` compares nested objects by their contents. It is more work than a shallow check, so use it only when the data is small or nested. For large state, select smaller pieces instead.

## 50: How do you use a custom equality check for an atom?

Pass a `compare` function in the options argument of `createAtom`. The function gets the previous and next values and returns `true` when they are equal.

```ts
const pointAtom = createAtom(
  { x: 0, y: 0 },
  { compare: (a, b) => a.x === b.x && a.y === b.y },
);
```

## 51: How do you load async data into a store?

Use `createAsyncAtom`. Pass a function that returns a promise. The atom holds an object with a `status` field that changes from `pending` to `done` or `error`.

```ts
import { createAsyncAtom } from "@tanstack/store";

const userAtom = createAsyncAtom(() =>
  fetch("/api/user").then((res) => res.json()),
);
```

## 52: What states does createAsyncAtom report?

It reports three states. `pending` has no other fields. `done` has a `data` field with the result. `error` has an `error` field with the reason it failed.

## 53: How do you show loading and error states in React for an async atom?

Read the atom with `useSelector`, then check `status` before you use `data`. TypeScript narrows the type after each check.

```tsx
function User() {
  const state = useSelector(userAtom);

  if (state.status === "pending") return <p>Loading</p>;
  if (state.status === "error") return <p>Could not load the user</p>;
  return <p>{state.data.name}</p>;
}
```

## 54: When does createAsyncAtom start the request?

It starts when someone first reads the atom. Creating the atom does not send the request. Later reads use the same result.

## 55: How do you run a side effect when state changes?

Call `subscribe` and do the work inside the listener. TanStack Store has no separate effect function in the current package, so subscriptions do this job.

```ts
const unsubscribe = cartStore.subscribe((cart) => {
  console.log("cart now has", cart.items.length, "items");
});
```

## 56: How do you subscribe to a store inside a React component?

Use `useEffect` to call `subscribe`. Return the unsubscribe function from the effect, so React runs it when the component unmounts.

```tsx
useEffect(() => {
  const subscription = cartStore.subscribe((cart) => {
    document.title = `Cart: ${cart.items.length}`;
  });
  return () => subscription.unsubscribe();
}, []);
```

## 57: Why must you unsubscribe when a component unmounts?

If you skip it, the listener keeps running after the component is gone. That wastes work and can update state for a component that no longer exists.

## 58: Can subscribe take an object instead of a function?

Yes. Pass an observer object with `next`, `error` and `complete` fields. A function is a shortcut for the `next` field.

```ts
cartStore.subscribe({
  next: (cart) => console.log(cart.items.length),
});
```

## 59: Does the error handler in subscribe ever run?

No. The core subscribe code only calls `next`. Errors from your listener are not sent to the `error` field. Put your own try and catch inside the listener if you need error handling.

## 60: How do you test a store without React?

Create the store in the test, call its actions or `setState`, and read `state`. The store has no UI dependency, so no renderer is needed.

```ts
import { test, expect } from "vitest";
import { createStore } from "@tanstack/store";

test("increment adds one", () => {
  const store = createStore({ count: 0 }, ({ setState }) => ({
    increment: () => setState((s) => ({ ...s, count: s.count + 1 })),
  }));
  store.actions.increment();
  expect(store.state.count).toBe(1);
});
```

## 61: How do you reset a store to its starting values?

Keep the initial value in a constant. Then call `setState` with an updater that returns that constant. Copy it if it contains objects, so later changes do not touch the constant.

```ts
const initial = { count: 0 };
const counterStore = createStore(initial);

counterStore.setState(() => ({ ...initial }));
```

## 62: How do you keep nested state immutable?

Spread each level you change. Replace the parent object with a new one that holds a new child object.

```ts
userStore.setState((s) => ({
  ...s,
  profile: { ...s.profile, name: "Ana" },
}));
```

## 63: How do you type a store in TypeScript?

Pass the state type as a generic, or let TypeScript infer it from the initial value. Typing the store explicitly is useful when the initial value is `null` or an empty array.

```ts
type Cart = { items: string[] };
const cartStore = createStore<Cart>({ items: [] });
```

## 64: How do you type a store that has actions?

Give `createStore` the state type and the actions type. The actions factory returns functions that match the actions type. Then `store.actions` has full types.

## 65: Can a derived atom depend on another derived atom?

Yes. Read the other derived atom inside the function with `get()`. The chain updates from the source atom through each step.

```ts
const countAtom = createAtom(2);
const doubleAtom = createAtom(() => countAtom.get() * 2);
const quadAtom = createAtom(() => doubleAtom.get() * 2);
```

## 66: How does a derived atom record its dependencies?

Each `get()` call inside the derived function registers that atom as a dependency. The list is rebuilt every time the function runs, so a dependency that is no longer read is dropped.

## 67: How do you read a value without subscribing to it?

Call `get()` or read `state` outside React rendering, such as in an event handler or a test. Reading does not subscribe. Only `subscribe`, `useSelector` and similar hooks listen for changes.

## 68: Can useSelector read a store and an atom in the same component?

Yes. Both sources have `get()` and `subscribe()`, which is all `useSelector` needs. Pass a store or an atom in each call.

```tsx
const count = useSelector(countAtom);
const label = useSelector(labelStore, (s) => s.text);
```

## 69: How do you render a long list from a store with less work?

Store the list as ids and a map of items. Each row selects only its own item, so one change re-renders one row. Keep the list selector small.

```tsx
const ids = useSelector(listStore, (s) => s.ids);
```

## 70: How do you combine two stores into one derived value?

Create a read-only store or atom with a function that reads both sources. The function runs again when either source changes.

```ts
const totalStore = createStore(
  () => cartStore.state.items.length + wishlistStore.state.items.length,
);
```

## 71: What happens to subscriptions when a store is no longer needed?

Call `unsubscribe` on each one. The store does not track which listeners are still needed, so cleanup is your job.

## 72: Why should a derived getter be pure?

A derived getter should only read state and return a value. If it writes to other state, updates can run in unexpected order and bugs are hard to trace. Put writes in actions.

## 73: How do you update state from a React event handler?

Call the store's `setState` or an action. The store notifies the components that select the changed value.

```tsx
<button onClick={() => counterStore.actions.increment()}>Add</button>
```

## 74: How do you choose between React state and a store?

Use React state for values only one component needs, such as an input's open state. Use a store when several distant components need the same value, or when logic should live outside React.

## 75: How do you migrate from useStore to useSelector?

Rename the import and the call. The arguments are the same: the source, then an optional selector. Then remove the deprecated import.

```tsx
// before
const count = useStore(counterStore, (s) => s.count);
// after
const count = useSelector(counterStore, (s) => s.count);
```

## 76: What does react-store add on top of the core package?

It adds hooks that connect the core store to React. These include `useSelector`, `useAtom`, `useCreateStore`, `useCreateAtom` and `createStoreContext`. The core package has no React code.

## 77: How do you store data from a server response in a store?

Create the store with the data you got, or call `setState` when it arrives. If the same data is used in many places, keep it in one store and read it from there.

```ts
const userStore = createStore(serverUser);
```

## 78: What are the advantages of putting logic in actions?

Actions keep the update rules in one place. Tests can call them without rendering a component, and components stay simple. You can also reuse the same action in different screens.

## 79: How do you get a store's initial value from local storage?

Read the value when the module loads, parse it, and use it as the initial state. Fall back to a default when nothing is saved or the value is not valid JSON.

```ts
const saved = localStorage.getItem("cart");
const cartStore = createStore(saved ? JSON.parse(saved) : { items: [] });
```

## 80: How do you save state to local storage on every change?

Subscribe to the store and write the state as JSON. This keeps the saved copy in step with the store.

```ts
cartStore.subscribe((cart) => {
  localStorage.setItem("cart", JSON.stringify(cart));
});
```

---

# Advanced Questions (81-120)

## 81: How does TanStack Store decide whether to notify subscribers?

Each atom compares the old and new value. By default it uses `Object.is`. If they are equal, the atom does not change and nothing is queued. You can replace this check with the `compare` option in `createAtom`.

## 82: How does dependency tracking work internally?

When a derived getter runs, the atom is set as the active subscriber. Each `get()` call links the read atom to that subscriber. The links form a small graph. When an atom changes, the store marks the linked subscribers as possibly stale and queues the effects that need to run.

## 83: Why does batch use a depth counter?

Batches can be nested. Each `batch` call adds one to the depth and removes one at the end. Only the outermost batch, when the depth returns to zero, calls `flush`. So inner batches do not send notifications early.

## 84: What happens if a subscriber writes state while the queue is flushing?

The flush loop keeps going while there are queued effects. A write made by a listener adds more work to the queue, and the same flush handles it. This is why a chain of listeners that write state finishes in one pass, but it can loop forever if two listeners keep changing each other.

## 85: What does unsubscribe do internally?

It stops the internal effect. The effect's flags are cleared, and its dependency links are removed. That way the atom no longer keeps a reference to the listener's effect.

## 86: How do derived atoms avoid returning stale values?

They keep dirty flags. When a dependency changes, the derived atom is marked dirty. On the next `get()`, the store checks the dependencies, and it recalculates only if a dependency really changed. Cached values are returned otherwise.

## 87: What does each subscribe call cost?

Each subscription creates an internal effect with its own dependency links. Creating and removing many subscriptions in a render loop wastes work and can leak if you forget to unsubscribe. Subscribe once and share the value when you can.

## 88: How would you design a store for a large list?

Keep the data normalized: a map of items keyed by id, plus an array of ids. Put each piece of state in the smallest atom or store that needs it. Update many items inside one `batch`, and let each row select only its own item.

## 89: What happens to an async atom if the component unmounts before the promise resolves?

The promise still finishes. The atom's internal callback updates its state, and it notifies anything still subscribed. The request itself is not cancelled, because the function passed to `createAsyncAtom` takes no arguments and has no abort signal.

## 90: Can createAsyncAtom cancel a request?

Not through its own API. The getter receives no arguments, so there is no signal to pass to `fetch`. If you need cancellation, create the request yourself with an `AbortController` in your own code and keep the cancel call outside the atom.

## 91: What breaks if you mutate state in place?

Subscribers and selectors compare by reference. An in-place change keeps the same reference, so `Object.is` reports no change. Components do not re-render, and derived values do not recalculate. Always return a new object from `setState`.

## 92: How do you select an array without re-rendering on every store change?

Return the array from a selector that is stable between changes, and pass `compareShallow` so that arrays with the same items are treated as equal. Also avoid building the array inside the selector if the source already has it.

```tsx
const ids = useSelector(listStore, (s) => s.ids, { compare: compareShallow });
```

## 93: How does the React adapter stay in sync with the store during rendering?

The adapter depends on `use-sync-external-store`. That library is the standard way to read an external store from React during rendering and subscribe to its changes, which helps React show one consistent value across components.

## 94: How do you avoid re-rendering a large form on every keystroke?

Give each field its own atom, and let each input select only its own atom. A keystroke then updates one atom, and only that input re-renders. Use a form-level atom only for values that the whole form needs, such as validity.

## 95: Why should you avoid a module-level store on the server?

On a server, a module-level store is shared by every request. One user's data could end up in another user's response. Create the store per request, and pass it down with `createStoreContext`.

## 96: How do you test a derived atom?

Create the source atom, read the derived atom with `get()`, change the source with `set`, and read again. The test checks the new value without rendering anything.

```ts
const countAtom = createAtom(1);
const doubleAtom = createAtom(() => countAtom.get() * 2);

countAtom.set(4);
console.log(doubleAtom.get()); // 8
```

## 97: What is the best way to test a component that uses a store?

Wrap the component in the matching `StoreProvider` with a fresh store for each test. Each test then starts from known values, and no state leaks between tests.

## 98: How is TanStack Store different from Redux?

Redux has one global store, reducers and dispatched actions. TanStack Store uses small atoms and stores, and it updates state with direct functions. It has less ceremony, and it is framework-agnostic at its core.

## 99: How is TanStack Store different from Zustand?

Both are small stores with React hooks. TanStack Store splits state into atoms and stores, supports derived atoms and async atoms, and is designed as a base for other TanStack libraries. Compare the APIs and bundle sizes for your own project before you choose.

## 100: When should you not use TanStack Store?

Do not use it for server data that needs caching, retries and refetching. TanStack Query is built for that job. Also skip it when local component state with `useState` is enough.

## 101: Why can't you pass a compare option to createStore?

`createStore` only takes the initial value and optional actions. The `compare` option belongs to atoms, through `createAtom` and `useCreateAtom`. If a store needs custom equality, keep the field in a separate atom.

## 102: Why does Store bind its methods in the constructor?

Binding lets you pass `setState`, `get` and `subscribe` as plain functions, such as event handlers or callbacks, without losing the store instance. The constructor binds them once for each store.

## 103: How do ReadonlyStore and Store differ in types?

`ReadonlyStore` leaves out `setState` and `actions`. That lets the type system block writes in code that only needs to read. Use it when you return a derived store to other modules.

## 104: How does toObserver fit into subscribe?

`subscribe` accepts either a function or an observer object. `toObserver` turns the function into an observer with a `next` field. This keeps one code path inside the store.

## 105: How does useCreateStore keep the same store across renders?

It creates the store once when the component mounts, then returns the same instance on each render. If the store is created inside a plain component body, a new store would appear on every render, so always use the hook.

## 106: How do you implement an optimistic update?

Update the store first, then call the server. If the request fails, set the state back to the saved copy. Keep the saved copy in a local variable before the first write.

```ts
async function rename(name) {
  const previous = profileStore.state;
  profileStore.setState((s) => ({ ...s, name }));
  try {
    await fetch("/api/profile", {
      method: "PUT",
      body: JSON.stringify({ name }),
    });
  } catch {
    profileStore.setState(() => previous);
  }
}
```

## 107: How do you debug which update changed a value?

Subscribe to the store and log the new value with a timestamp. Put a `console.trace` call inside the action that changes the value. The trace shows the exact call that wrote the state.

## 108: How do you handle a value that changes many times per second?

Write it in a `batch` when several updates land together. For input that changes quickly, such as a drag or a scroll, throttle the writes in your own code or with a helper from TanStack Pacer, so the store is not updated on every event.

## 109: How do you hydrate a store from server-rendered data?

Pass the server data to `createStoreContext` through the `StoreProvider` value, or create the store with the server value. The client then starts with the same state the server rendered, which avoids a mismatch.

```tsx
<StoreProvider value={{ userStore: createStore(serverUser) }}>
  <App />
</StoreProvider>
```

## 110: How do you organize stores in a large app?

Group stores by feature, such as `cart`, `auth` and `ui`. Keep each store and its actions in one file. Share only the stores that several features need, and keep the rest private to their feature folder.

## 111: Can you call actions outside React?

Yes. Actions are plain functions on `store.actions`. They work in event listeners, background jobs and tests. They do not depend on React rendering.

## 112: Why keep derived getters free of side effects?

A derived value can run at any time it is read, and the store decides when that is. A side effect inside the getter, such as a fetch, may run more often than you expect. Put side effects in subscriptions or actions instead.

## 113: How do you make an expensive derived value cheaper?

Read only the source values you need. Move the expensive work to a smaller derived atom with its own `compare` option. Then the larger value is recalculated only when the result really changes.

## 114: How do you handle a derived value that reads many atoms?

Split it into several smaller derived atoms. Each small atom reads fewer sources, so it changes less often. The final value then combines the small atoms.

## 115: How is state shared between atoms and stores?

They are the same kind of object underneath. A store wraps an atom, and both support `get`, `subscribe` and `useSelector`. You can pass either one to a hook, and you can mix them in a single component.

## 116: Why does the subscribe listener get the value and not the atom?

The listener receives the value, which is what it needs to react to a change. Writes still go through the store's `setState` or the atom's `set`, usually inside an action.

## 117: How do you handle errors in async atoms?

Check for `status === 'error'` in the UI and show a message. The error value is whatever the promise rejected with. Wrap the fetch call so that failed responses, such as a 404, throw an error that you can show.

```ts
const userAtom = createAsyncAtom(async () => {
  const res = await fetch("/api/user");
  if (!res.ok) throw new Error(`Request failed with ${res.status}`);
  return res.json();
});
```

## 118: How does a React component decide when to re-render?

It re-renders when the selected value is not equal to the previous one, using the `compare` option if you pass one. Without a `compare` option, the check is `Object.is`. If the selector returns a new object each time, the component re-renders on every store change unless you pass a compare function.

## 119: How would you structure state for a multi-step wizard?

Keep the wizard data in one store, and put each step's validation in a derived atom. The steps read the store, and the final submit action reads the whole store. Save the current step in the store too, so a refresh or a back button can restore it.

## 120: What versions does this file target, and how would you check them?

It targets `@tanstack/store` 0.11.3 and `@tanstack/react-store` 0.11.4. Check the latest version with `npm view @tanstack/store version` and read the package's `dist` type files. Those files list the current exports, such as `createAtom`, `batch` and `useSelector`.
