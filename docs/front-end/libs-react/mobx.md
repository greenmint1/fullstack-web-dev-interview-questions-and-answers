# MobX Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers: 50 easy, 50 moderate and 50 advanced. The answers target MobX 7 (the `mobx` 7.x line) and `mobx-react-lite` 5, which needs React 18 or later. Where an older MobX 6 API is still common in real projects, the answer says so.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is MobX?](#1-what-is-mobx)
- [2: What are the core ideas behind MobX?](#2-what-are-the-core-ideas-behind-mobx)
- [3: How do you install MobX and the React bindings?](#3-how-do-you-install-mobx-and-the-react-bindings)
- [4: How do you make a value observable?](#4-how-do-you-make-a-value-observable)
- [5: How do you make an observable object?](#5-how-do-you-make-an-observable-object)
- [6: How do arrays work in MobX?](#6-how-do-arrays-work-in-mobx)
- [7: What is an observable map?](#7-what-is-an-observable-map)
- [8: What is an observable set?](#8-what-is-an-observable-set)
- [9: What is a computed value?](#9-what-is-a-computed-value)
- [10: How do you create a computed value with computed?](#10-how-do-you-create-a-computed-value-with-computed)
- [11: What is an action in MobX?](#11-what-is-an-action-in-mobx)
- [12: Why should state changes go through actions?](#12-why-should-state-changes-go-through-actions)
- [13: What does autorun do?](#13-what-does-autorun-do)
- [14: What does reaction do?](#14-what-does-reaction-do)
- [15: What does when do?](#15-what-does-when-do)
- [16: What is the observer function?](#16-what-is-the-observer-function)
- [17: Do you need observer on every component that reads MobX state?](#17-do-you-need-observer-on-every-component-that-reads-mobx-state)
- [18: What is useLocalObservable?](#18-what-is-uselocalobservable)
- [19: What is the Observer component?](#19-what-is-the-observer-component)
- [20: What is makeObservable?](#20-what-is-makeobservable)
- [21: What is makeAutoObservable?](#21-what-is-makeautoobservable)
- [22: What is runInAction used for?](#22-what-is-runinaction-used-for)
- [23: What is strict mode in MobX?](#23-what-is-strict-mode-in-mobx)
- [24: What does toJS do?](#24-what-does-tojs-do)
- [25: How do you check whether a value is observable?](#25-how-do-you-check-whether-a-value-is-observable)
- [26: What is a derived value and why is it useful?](#26-what-is-a-derived-value-and-why-is-it-useful)
- [27: Can you change observable state outside an action?](#27-can-you-change-observable-state-outside-an-action)
- [28: How do you stop an autorun or reaction?](#28-how-do-you-stop-an-autorun-or-reaction)
- [29: What is the difference between an observable object and a plain object?](#29-what-is-the-difference-between-an-observable-object-and-a-plain-object)
- [30: Are new properties added to an observable object tracked?](#30-are-new-properties-added-to-an-observable-object-tracked)
- [31: What happens when you read an observable outside a reactive context?](#31-what-happens-when-you-read-an-observable-outside-a-reactive-context)
- [32: What is a computed value that depends on other computed values?](#32-what-is-a-computed-value-that-depends-on-other-computed-values)
- [33: How do you update an observable with a new object?](#33-how-do-you-update-an-observable-with-a-new-object)
- [34: What is observable.box used for?](#34-what-is-observablebox-used-for)
- [35: What is extendObservable?](#35-what-is-extendobservable)
- [36: How does MobX know which values a component depends on?](#36-how-does-mobx-know-which-values-a-component-depends-on)
- [37: Can you use observer with class components?](#37-can-you-use-observer-with-class-components)
- [38: What is a MobX store?](#38-what-is-a-mobx-store)
- [39: How do you pass a store to a component?](#39-how-do-you-pass-a-store-to-a-component)
- [40: What is the flow function?](#40-what-is-the-flow-function)
- [41: Why use flow instead of async and await?](#41-why-use-flow-instead-of-async-and-await)
- [42: How do you cancel a flow?](#42-how-do-you-cancel-a-flow)
- [43: What does observable.ref do?](#43-what-does-observableref-do)
- [44: What does observable.shallow do?](#44-what-does-observableshallow-do)
- [45: What is configure used for?](#45-what-is-configure-used-for)
- [46: What is the reaction function's first argument used for?](#46-what-is-the-reaction-functions-first-argument-used-for)
- [47: Does MobX work without React?](#47-does-mobx-work-without-react)
- [48: What does keepAlive do?](#48-what-does-keepalive-do)
- [49: How is MobX different from Redux?](#49-how-is-mobx-different-from-redux)
- [50: What is a common mistake beginners make with MobX?](#50-what-is-a-common-mistake-beginners-make-with-mobx)

### Moderate Questions (51-100)

- [51: How do you create a store and share it with a component tree?](#51-how-do-you-create-a-store-and-share-it-with-a-component-tree)
- [52: How do you use useLocalObservable with props?](#52-how-do-you-use-uselocalobservable-with-props)
- [53: How do you combine several stores?](#53-how-do-you-combine-several-stores)
- [54: Why would you pass root: false to makeAutoObservable?](#54-why-would-you-pass-root-false-to-makeautoobservable)
- [55: How do you handle async work inside a store with async and await?](#55-how-do-you-handle-async-work-inside-a-store-with-async-and-await)
- [56: What is flowResult for?](#56-what-is-flowresult-for)
- [57: How do you use a computed value that needs an argument?](#57-how-do-you-use-a-computed-value-that-needs-an-argument)
- [58: What are the options for reaction?](#58-what-are-the-options-for-reaction)
- [59: How does equals change when a reaction runs?](#59-how-does-equals-change-when-a-reaction-runs)
- [60: How do you wait for a condition with when as a promise?](#60-how-do-you-wait-for-a-condition-with-when-as-a-promise)
- [61: How do you clean up a reaction in React?](#61-how-do-you-clean-up-a-reaction-in-react)
- [62: Why does wrapping a component in observer not stop unnecessary renders?](#62-why-does-wrapping-a-component-in-observer-not-stop-unnecessary-renders)
- [63: What does untracked do?](#63-what-does-untracked-do)
- [64: What is the difference between a reaction on a single value and an autorun?](#64-what-is-the-difference-between-a-reaction-on-a-single-value-and-an-autorun)
- [65: How do you render an observable map in a React list?](#65-how-do-you-render-an-observable-map-in-a-react-list)
- [66: How do you use makeObservable with TypeScript?](#66-how-do-you-use-makeobservable-with-typescript)
- [67: What does override do in makeObservable?](#67-what-does-override-do-in-makeobservable)
- [68: Why can makeAutoObservable cause problems with inheritance?](#68-why-can-makeautoobservable-cause-problems-with-inheritance)
- [69: How do you bind a method so it keeps this?](#69-how-do-you-bind-a-method-so-it-keeps-this)
- [70: What does observable.deep do?](#70-what-does-observabledeep-do)
- [71: When should you use observable.ref or observableRef?](#71-when-should-you-use-observableref-or-observableref)
- [72: What is observable.struct or observableStruct?](#72-what-is-observablestruct-or-observablestruct)
- [73: How do you compute a value that returns a new object each time?](#73-how-do-you-compute-a-value-that-returns-a-new-object-each-time)
- [74: What does intercept do?](#74-what-does-intercept-do)
- [75: What does observe do?](#75-what-does-observe-do)
- [76: How do you observe changes to an array or map?](#76-how-do-you-observe-changes-to-an-array-or-map)
- [77: How do you use toJS to send data to a server?](#77-how-do-you-use-tojs-to-send-data-to-a-server)
- [78: How do you test a MobX store?](#78-how-do-you-test-a-mobx-store)
- [79: How do you test a component that uses an observer?](#79-how-do-you-test-a-component-that-uses-an-observer)
- [80: How do you use MobX with server-side rendering?](#80-how-do-you-use-mobx-with-server-side-rendering)
- [81: How do you send server state to the client after SSR?](#81-how-do-you-send-server-state-to-the-client-after-ssr)
- [82: What does onBecomeObserved do?](#82-what-does-onbecomeobserved-do)
- [83: How do you fetch data only when a component needs it?](#83-how-do-you-fetch-data-only-when-a-component-needs-it)
- [84: How do you cancel an outdated request in a store?](#84-how-do-you-cancel-an-outdated-request-in-a-store)
- [85: How do you handle errors in an async action?](#85-how-do-you-handle-errors-in-an-async-action)
- [86: How do you model form state with MobX?](#86-how-do-you-model-form-state-with-mobx)
- [87: How do you keep form validation in sync with input changes?](#87-how-do-you-keep-form-validation-in-sync-with-input-changes)
- [88: How do you implement undo and redo with MobX?](#88-how-do-you-implement-undo-and-redo-with-mobx)
- [89: What are the main ways to update a nested object without breaking observation?](#89-what-are-the-main-ways-to-update-a-nested-object-without-breaking-observation)
- [90: What happens if you replace an observable array with a new array?](#90-what-happens-if-you-replace-an-observable-array-with-a-new-array)
- [91: How do you make a list render only the changed item?](#91-how-do-you-make-a-list-render-only-the-changed-item)
- [92: What is the purpose of the Observer component inside a long component?](#92-what-is-the-purpose-of-the-observer-component-inside-a-long-component)
- [93: How do you use MobX with React Router?](#93-how-do-you-use-mobx-with-react-router)
- [94: How do you dispose all the reactions created by a store?](#94-how-do-you-dispose-all-the-reactions-created-by-a-store)
- [95: How do you debug why a component re-renders?](#95-how-do-you-debug-why-a-component-re-renders)
- [96: What does getDependencyTree return?](#96-what-does-getdependencytree-return)
- [97: How do you find a change that is not visible in the UI?](#97-how-do-you-find-a-change-that-is-not-visible-in-the-ui)
- [98: How do you use MobX with a global singleton store?](#98-how-do-you-use-mobx-with-a-global-singleton-store)
- [99: Is it safe to mutate observable state in a useEffect?](#99-is-it-safe-to-mutate-observable-state-in-a-useeffect)
- [100: What are the main trade-offs of MobX compared with other state libraries?](#100-what-are-the-main-trade-offs-of-mobx-compared-with-other-state-libraries)

### Advanced Questions (101-150)

- [101: How does MobX track dependencies internally?](#101-how-does-mobx-track-dependencies-internally)
- [102: What is the difference between an observable atom and an observable value?](#102-what-is-the-difference-between-an-observable-atom-and-an-observable-value)
- [103: How does MobX decide when to run reactions?](#103-how-does-mobx-decide-when-to-run-reactions)
- [104: What is a glitch in reactive systems, and does MobX avoid it?](#104-what-is-a-glitch-in-reactive-systems-and-does-mobx-avoid-it)
- [105: How does lazy evaluation of computed values work?](#105-how-does-lazy-evaluation-of-computed-values-work)
- [106: What happens when a computed value throws an error?](#106-what-happens-when-a-computed-value-throws-an-error)
- [107: What is a cycle in computed values and how does MobX react to it?](#107-what-is-a-cycle-in-computed-values-and-how-does-mobx-react-to-it)
- [108: How do transactions and actions differ?](#108-how-do-transactions-and-actions-differ)
- [109: Why are nested actions useful for performance?](#109-why-are-nested-actions-useful-for-performance)
- [110: What is the cost of making deep structures observable?](#110-what-is-the-cost-of-making-deep-structures-observable)
- [111: How do you structure a large store to keep updates small?](#111-how-do-you-structure-a-large-store-to-keep-updates-small)
- [112: How do you normalize data in a MobX store?](#112-how-do-you-normalize-data-in-a-mobx-store)
- [113: How do you handle memory leaks with MobX?](#113-how-do-you-handle-memory-leaks-with-mobx)
- [114: What does keepAlive change in memory and computation?](#114-what-does-keepalive-change-in-memory-and-computation)
- [115: How does observer work with React concurrent rendering?](#115-how-does-observer-work-with-react-concurrent-rendering)
- [116: Why should you avoid side effects in an observer render?](#116-why-should-you-avoid-side-effects-in-an-observer-render)
- [117: How do you make a store safe for concurrent React features?](#117-how-do-you-make-a-store-safe-for-concurrent-react-features)
- [118: How does MobX 7 differ in its runtime requirements from MobX 6?](#118-how-does-mobx-7-differ-in-its-runtime-requirements-from-mobx-6)
- [119: What changed with decorators in MobX 7?](#119-what-changed-with-decorators-in-mobx-7)
- [120: What did MobX 7 rename for observable and action modifiers?](#120-what-did-mobx-7-rename-for-observable-and-action-modifiers)
- [121: What did MobX 7 remove from the comparer and trace APIs?](#121-what-did-mobx-7-remove-from-the-comparer-and-trace-apis)
- [122: What changed in the React bindings for MobX 7 and mobx-react-lite 5?](#122-what-changed-in-the-react-bindings-for-mobx-7-and-mobx-react-lite-5)
- [123: What is the impact of the replace change in MobX 7.0.2?](#123-what-is-the-impact-of-the-replace-change-in-mobx-702)
- [124: How do you migrate a large app from MobX 5 to MobX 6?](#124-how-do-you-migrate-a-large-app-from-mobx-5-to-mobx-6)
- [125: What is the risk of upgrading MobX without updating mobx-react-lite?](#125-what-is-the-risk-of-upgrading-mobx-without-updating-mobx-react-lite)
- [126: How do you prevent state changes from outside your store?](#126-how-do-you-prevent-state-changes-from-outside-your-store)
- [127: How do you protect sensitive data in MobX stores?](#127-how-do-you-protect-sensitive-data-in-mobx-stores)
- [128: How do you handle optimistic updates with MobX?](#128-how-do-you-handle-optimistic-updates-with-mobx)
- [129: How do you handle concurrent requests for the same resource?](#129-how-do-you-handle-concurrent-requests-for-the-same-resource)
- [130: How do you design the boundary between MobX state and server data?](#130-how-do-you-design-the-boundary-between-mobx-state-and-server-data)
- [131: How does MobX compare with signals in other libraries?](#131-how-does-mobx-compare-with-signals-in-other-libraries)
- [132: How does spy help in production debugging?](#132-how-does-spy-help-in-production-debugging)
- [133: What is getObserverTree used for?](#133-what-is-getobservertree-used-for)
- [134: How do you measure the cost of a computed value?](#134-how-do-you-measure-the-cost-of-a-computed-value)
- [135: How do you avoid unnecessary work in large lists with computed values?](#135-how-do-you-avoid-unnecessary-work-in-large-lists-with-computed-values)
- [136: How does MobX handle equality for computed values?](#136-how-does-mobx-handle-equality-for-computed-values)
- [137: What is the purpose of the name option in MobX?](#137-what-is-the-purpose-of-the-name-option-in-mobx)
- [138: How do you handle time-based state, such as timers, in MobX?](#138-how-do-you-handle-time-based-state-such-as-timers-in-mobx)
- [139: How do you test reactive code deterministically?](#139-how-do-you-test-reactive-code-deterministically)
- [140: How do you test that a reaction runs the right number of times?](#140-how-do-you-test-that-a-reaction-runs-the-right-number-of-times)
- [141: How does MobX fit into a micro-frontend architecture?](#141-how-does-mobx-fit-into-a-micro-frontend-architecture)
- [142: What problems do duplicate MobX packages cause?](#142-what-problems-do-duplicate-mobx-packages-cause)
- [143: How do you use MobX in a Node.js server?](#143-how-do-you-use-mobx-in-a-nodejs-server)
- [144: How do you use MobX in React Native?](#144-how-do-you-use-mobx-in-react-native)
- [145: How do you design a store for undo, redo and collaboration?](#145-how-do-you-design-a-store-for-undo-redo-and-collaboration)
- [146: How do you handle a store that depends on a changing id from the URL?](#146-how-do-you-handle-a-store-that-depends-on-a-changing-id-from-the-url)
- [147: What are the security risks of putting data in observable objects?](#147-what-are-the-security-risks-of-putting-data-in-observable-objects)
- [148: When should you choose MobX over Redux Toolkit or Zustand?](#148-when-should-you-choose-mobx-over-redux-toolkit-or-zustand)
- [149: How would you structure a MobX app for a team of many developers?](#149-how-would-you-structure-a-mobx-app-for-a-team-of-many-developers)
- [150: Scenario: a page is slow when a user types in a search box with a large list. How do you fix it with MobX?](#150-scenario-a-page-is-slow-when-a-user-types-in-a-search-box-with-a-large-list-how-do-you-fix-it-with-mobx)

---

# Easy Questions (1-50)

## 1: What is MobX?

MobX is a state management library for JavaScript apps. You mark some data as observable, and MobX tracks which parts of your code read that data. When the data changes, only the code that depends on it runs again. It works with React, but it is not tied to React and can be used with plain JavaScript, Vue, Angular or Node.js.

## 2: What are the core ideas behind MobX?

MobX is built on three ideas: observable state, computed values and reactions. State is the data that changes. Computed values are derived from state and update automatically. Reactions are side effects, such as updating the UI or logging, that run when the state they read changes.

## 3: How do you install MobX and the React bindings?

Install the core package and the React binding package from npm:

```bash
npm install mobx mobx-react-lite
```

`mobx` contains the state system. `mobx-react-lite` contains the `observer` function and the `useLocalObservable` hook that connect MobX to function components.

## 4: How do you make a value observable?

Use `observable` to make a value observable. For a single value, you can use `observable.box`, which gives you `get()` and `set()` methods.

```js
import { observable } from "mobx";

const count = observable.box(0);

console.log(count.get()); // 0
count.set(1);
console.log(count.get()); // 1
```

## 5: How do you make an observable object?

Pass a plain object to `observable`. Every property becomes observable, and nested objects and arrays are converted too.

```js
import { observable } from "mobx";

const user = observable({
  name: "Ada",
  address: { city: "London" },
});

user.name = "Grace";
user.address.city = "Paris";
```

## 6: How do arrays work in MobX?

An array passed to `observable` becomes an observable array. Reading, adding, removing and changing items is tracked, so any code that reads the array updates when it changes. Methods like `push`, `pop`, `splice` and index assignment all work as you expect.

```js
import { observable } from "mobx";

const todos = observable(["buy milk"]);
todos.push("walk the dog");
todos.splice(0, 1);
```

## 7: What is an observable map?

`observable.map` creates a map where keys can be any type, and changes to keys and values are tracked. It is useful when keys are added or removed often, because plain object keys added later are not always tracked. You read values with `get`, write with `set`, and remove with `delete`.

```js
import { observable } from "mobx";

const scores = observable.map({ ada: 10 });
scores.set("grace", 12);
console.log(scores.get("grace")); // 12
scores.delete("ada");
```

## 8: What is an observable set?

`observable.set` creates a set that tracks its items. It works like a JavaScript `Set` with `add`, `has` and `delete`, and any code that calls `has` or reads its size will update when items change.

```js
import { observable } from "mobx";

const tags = observable.set(["js"]);
tags.add("mobx");
console.log(tags.has("mobx")); // true
```

## 9: What is a computed value?

A computed value is a value derived from observable state. You define it with a getter in a class or with `computed`. MobX caches the result and recalculates it only when one of the observables it read has changed. If nothing observes the computed value, MobX does not cache it, and each read calculates it again.

## 10: How do you create a computed value with computed?

Use `computed` with a function. Read the result like a normal value, using `get()` on the computed object.

```js
import { observable, computed } from "mobx";

const cart = observable({ items: [{ price: 5 }, { price: 7 }] });
const total = computed(() =>
  cart.items.reduce((sum, item) => sum + item.price, 0),
);

console.log(total.get()); // 12
```

## 11: What is an action in MobX?

An action is a function that changes observable state. MobX enforces that state is changed through actions by default, which makes changes easier to trace and lets MobX batch many changes into one update. You create one with `action` or by using `makeObservable` or `makeAutoObservable`.

## 12: Why should state changes go through actions?

When state changes inside an action, MobX waits until the action finishes before it runs the reactions that depend on that state. This batching means a function that sets five fields causes the UI to update once, not five times. It also gives you one clear place where state changes happen, which helps with debugging.

## 13: What does autorun do?

`autorun` runs a function right away and runs it again every time an observable it read changes. It returns a disposer function, which you call to stop the autorun.

```js
import { observable, autorun } from "mobx";

const name = observable.box("Ada");
const dispose = autorun(() => {
  console.log("Hello", name.get());
});

name.set("Grace"); // logs "Hello Grace"
dispose();
```

## 14: What does reaction do?

`reaction` takes two functions. The first one reads observables and returns a value. The second one runs only when the value returned by the first function changes. This is useful when you want to run a side effect in response to a specific change, and not on every run of the tracked code.

```js
import { observable, reaction } from "mobx";

const query = observable.box("");
const dispose = reaction(
  () => query.get(),
  (value) => console.log("search for", value),
);
```

## 15: What does when do?

`when` runs a side effect once, as soon as a condition becomes true. It returns a disposer, so you can cancel it before the condition is met. You can also await it as a promise when you pass only the condition.

```js
import { observable, when } from "mobx";

const ready = observable.box(false);
when(
  () => ready.get(),
  () => console.log("ready now"),
);
```

## 16: What is the observer function?

`observer` comes from `mobx-react-lite`. It wraps a React function component so that it re-renders when an observable value it reads changes. It also makes the component skip re-renders when its props have not changed, so you do not need to wrap it in `React.memo` yourself.

```jsx
import { observer } from "mobx-react-lite";

const Counter = observer(function Counter({ store }) {
  return <button onClick={() => store.increment()}>{store.count}</button>;
});
```

## 17: Do you need observer on every component that reads MobX state?

Yes, in most cases. A component that reads observable values and is not wrapped in `observer` will show stale data, because React does not know that it should re-render when the state changes. The rule of thumb is to wrap every component that reads observable state, and to keep the components that do not read state as plain React components.

## 18: What is useLocalObservable?

`useLocalObservable` is a hook from `mobx-react-lite`. It creates an observable object that lives as long as the component. It takes a function that returns the initial state and methods, and it makes them observable and actions.

```jsx
import { observer, useLocalObservable } from "mobx-react-lite";

const Timer = observer(() => {
  const state = useLocalObservable(() => ({
    seconds: 0,
    tick() {
      this.seconds += 1;
    },
  }));

  return <button onClick={state.tick}>{state.seconds}</button>;
});
```

## 19: What is the Observer component?

`Observer` is a component from `mobx-react-lite`. You put it around a small part of the JSX, and only that part re-renders when the observables inside it change. The rest of the component does not re-render. Its child is a function that returns JSX.

```jsx
import { Observer } from "mobx-react-lite";

function Header({ store }) {
  return (
    <header>
      <Observer>{() => <span>{store.userName}</span>}</Observer>
    </header>
  );
}
```

## 20: What is makeObservable?

`makeObservable` sets up the observable state of a class instance. You call it in the constructor and list each field and method with an annotation such as `observable`, `computed`, `action` or `flow`. It gives you full control over which members are observable.

```js
import { makeObservable, observable, computed, action } from "mobx";

class CartStore {
  items = [];

  constructor() {
    makeObservable(this, {
      items: observable,
      total: computed,
      add: action,
    });
  }

  get total() {
    return this.items.reduce((sum, item) => sum + item.price, 0);
  }

  add(item) {
    this.items.push(item);
  }
}
```

## 21: What is makeAutoObservable?

`makeAutoObservable` is a shorter way to set up a class or object. It makes every field observable, every getter computed and every method an action, with no annotations needed. Most projects use it for stores because it is less code to write.

```js
import { makeAutoObservable } from "mobx";

class TodoStore {
  todos = [];

  constructor() {
    makeAutoObservable(this);
  }

  add(title) {
    this.todos.push({ title, done: false });
  }

  get openCount() {
    return this.todos.filter((todo) => !todo.done).length;
  }
}
```

## 22: What is runInAction used for?

`runInAction` runs a block of code as a single action. You use it for state changes that do not happen inside an action method, such as code after an `await` in an async function. Without it, MobX in strict mode warns or throws because the state changed outside an action.

## 23: What is strict mode in MobX?

Strict mode means MobX checks that state is changed only inside actions. You set it with `configure({ enforceActions: ... })`. The default is `"observed"`, which warns only when you change state that some reaction is watching outside an action. The value `"always"` warns for every change outside an action.

```js
import { configure } from "mobx";

configure({ enforceActions: "always" });
```

## 24: What does toJS do?

`toJS` converts an observable value into a plain JavaScript object, array or map. Observable objects work with proxies, so `toJS` is useful when you need a copy that you can send to an API, store in local storage, or compare with `deep equal` without MobX internals.

```js
import { toJS } from "mobx";

const plain = toJS(store.todos);
localStorage.setItem("todos", JSON.stringify(plain));
```

## 25: How do you check whether a value is observable?

Use `isObservable` to check whether a value is an observable object, array, map, set or box. Use `isObservableProp` to check a single property of an object, and `isComputed` or `isAction` to check computed values and actions.

## 26: What is a derived value and why is it useful?

A derived value is anything that can be calculated from state, such as the total price of a cart or a filtered list. Keeping derived values as computed getters instead of separate state avoids copies that can get out of sync with the source data. MobX recalculates them when the source changes, so you always read the right value.

## 27: Can you change observable state outside an action?

You can, but in strict mode MobX warns about it, and it is a bad habit. Changes outside an action run one at a time, so reactions can run several times for one logical update. Wrap the change in an action method or in `runInAction`.

## 28: How do you stop an autorun or reaction?

Both `autorun` and `reaction` return a disposer function. Call it to stop the reaction from running again. In React, return the disposer from a `useEffect` cleanup so it stops when the component unmounts.

```jsx
import { useEffect } from "react";
import { autorun } from "mobx";

useEffect(() => autorun(() => console.log(store.count)), [store]);
```

## 29: What is the difference between an observable object and a plain object?

An observable object has its properties tracked, so reading or changing them can trigger updates. A plain object has no tracking, so changes to it do not notify MobX or React. Only observable objects can be the source of reactive updates.

## 30: Are new properties added to an observable object tracked?

In MobX 6 and later, objects created with `observable` use proxies, so new properties added later are tracked as well. For objects that you build in a class, it is still best to declare every field in the class, so the shape is clear and the fields exist from the start.

## 31: What happens when you read an observable outside a reactive context?

You get the current value, and MobX does not record a dependency. Only code that runs inside a reactive context, such as an `observer` render, `autorun`, `reaction` or a computed value, is tracked. Reading the value in a plain function or event handler simply returns the value.

## 32: What is a computed value that depends on other computed values?

You can use one computed value inside another. MobX builds a dependency graph and updates only the computed values that are affected. Each computed value in the chain is cached, so a long chain does not do extra work when a single source value changes.

## 33: How do you update an observable with a new object?

You can assign a new object to the observable property. Any reaction or component that reads that property will run again, and it will read the new object's fields. If the property is a class instance field, assign the whole new value in an action.

```js
store.user = { name: "Grace", role: "admin" };
```

## 34: What is observable.box used for?

`observable.box` holds a single observable value, such as a number or a string, that is not part of an object. You read it with `get()` and write it with `set()`. It is handy for small pieces of state, like a flag or a counter, that are not part of a larger store.

## 35: What is extendObservable?

`extendObservable` adds observable properties to an existing object. It is less common than `makeObservable` and `makeAutoObservable`, and it is mostly used for objects that come from outside your code. In new code, prefer the two `make` functions.

## 36: How does MobX know which values a component depends on?

When an observer component renders, MobX watches every observable it reads during that render. It records those reads as the component's dependencies. When one of them changes, MobX schedules the component to run again. The list of dependencies is rebuilt on every render, so it stays accurate if the component reads different values later.

## 37: Can you use observer with class components?

Yes. `mobx-react-lite` provides `observer` for function components, and the `mobx-react` package provides an observer for class components. In function components, which are the usual choice today, use the `observer` from `mobx-react-lite`.

## 38: What is a MobX store?

A store is a class or object that holds related state and the actions that change it. Stores often hold a list of items, a user session or form data. Components read the store and call its actions, so state logic stays out of the UI code.

## 39: How do you pass a store to a component?

The simplest way is to pass it as a prop. You can also create a React context that holds the store and read it with `useContext`, which avoids passing the store through many levels of components.

```jsx
import { createContext, useContext } from "react";

const StoreContext = createContext(null);

export function useStore() {
  return useContext(StoreContext);
}

export const StoreProvider = StoreContext.Provider;
```

## 40: What is the flow function?

`flow` wraps a generator function so that async code runs as an action. Inside the generator, you `yield` a promise, and MobX updates state safely after each yield. You get back a promise with a `cancel` method.

```js
import { flow, makeObservable, observable } from "mobx";

class UserStore {
  user = null;

  constructor() {
    makeObservable(this, { user: observable, load: flow });
  }

  *load(id) {
    const response = yield fetch(`/api/users/${id}`);
    this.user = yield response.json();
  }
}
```

## 41: Why use flow instead of async and await?

With plain `async` and `await`, each state change after an `await` must be wrapped in `runInAction`, or strict mode warns about it. `flow` makes each resumed step an action automatically. Both approaches are valid, and many projects use `async` with `runInAction` because it is more familiar.

## 42: How do you cancel a flow?

Calling `flow` returns a promise that has a `cancel` method. Calling `cancel` stops the generator at its current `yield`, so the code after it does not run. This is useful when a user leaves a page while a request is still in progress.

## 43: What does observable.ref do?

`observable.ref` makes only the reference observable. Assigning a new value triggers updates, but the value itself is not converted to an observable. In MobX 7 the same thing is written as `observableRef`.

## 44: What does observable.shallow do?

`observable.shallow` makes the top level of an array, map or object observable, but not the values inside it. In MobX 7 it is `observableShallow`.

## 45: What is configure used for?

`configure` sets global options for MobX, such as `enforceActions`. You call it once when your app starts, before you create stores. It applies to every store in the app.

## 46: What is the reaction function's first argument used for?

The first argument is the expression that MobX tracks. It should only read observables and return the value you care about. The second argument runs when that returned value changes, so it is a good place for side effects.

## 47: Does MobX work without React?

Yes. `mobx` is a standalone package. You can use `autorun`, `reaction` and computed values in plain JavaScript, in Node.js scripts and with other view libraries. The React binding is a separate package that you add only when you render with React.

## 48: What does keepAlive do?

`keepAlive` keeps a computed value subscribed to its source even when no reaction is watching it. By default, an unobserved computed value is recalculated on every read. With `keepAlive`, MobX keeps the cached value up to date, which can help when the computation is expensive. It is an advanced option, so use it carefully.

## 49: How is MobX different from Redux?

Redux keeps one immutable store and changes state by dispatching actions to reducers. MobX keeps mutable observable state and updates only what depends on a change. Redux is explicit about every change, and MobX requires less code. Both can work well, and the right choice depends on the team and the app.

## 50: What is a common mistake beginners make with MobX?

A common mistake is to forget to wrap a component in `observer`, so it does not update when state changes. Another is to change state outside an action, or to copy observable values into local state, which breaks the link to the source. Keep the source of truth in the store and read it from the component.

# Moderate Questions (51-100)

## 51: How do you create a store and share it with a component tree?

Create the store as a class instance, then put it in a React context. Every component below the provider can read it with a hook. This keeps one store per app or per page, and tests can give each test its own store.

```jsx
import { createContext, useContext } from "react";

const CartContext = createContext(null);

export function CartProvider({ store, children }) {
  return <CartContext.Provider value={store}>{children}</CartContext.Provider>;
}

export function useCart() {
  const store = useContext(CartContext);
  if (!store) throw new Error("useCart must be used inside CartProvider");
  return store;
}
```

## 52: How do you use useLocalObservable with props?

The initializer function of `useLocalObservable` runs once, so it does not see new props on later renders. To keep a field in sync with a prop, read the prop inside a reaction in `useEffect`, or pass the value to a method when you need it. Do not copy a prop into state once and expect it to update.

## 53: How do you combine several stores?

Create one store per feature, then create a root store that holds them. Each feature store takes a reference to the root if it needs data from the others. This keeps each store small and easy to test.

```js
import { makeAutoObservable } from "mobx";

class CartStore {
  items = [];

  constructor(root) {
    this.root = root;
    makeAutoObservable(this, { root: false });
  }

  get total() {
    return this.items.reduce((sum, item) => sum + item.price, 0);
  }
}
```

The `root: false` option tells MobX not to make the reference observable. Without it, MobX would try to track the whole root store.

## 54: Why would you pass root: false to makeAutoObservable?

The second argument of `makeAutoObservable` lets you override how each member is treated. Setting a member to `false` leaves it out of MobX. This is common for references to other stores, for services such as an API client, and for values that should never be tracked.

## 55: How do you handle async work inside a store with async and await?

Make the store methods actions with `makeAutoObservable`, and wrap every state change after an `await` in `runInAction`. Reading the state before the `await` is fine. The pattern keeps state changes visible to MobX and to strict mode.

```js
class ProductStore {
  products = [];
  loading = false;

  constructor() {
    makeAutoObservable(this);
  }

  async load() {
    this.loading = true;
    const response = await fetch("/api/products");
    const data = await response.json();
    runInAction(() => {
      this.products = data;
      this.loading = false;
    });
  }
}
```

Remember to import `runInAction` from `mobx` as well.

## 56: What is flowResult for?

`flowResult` is a TypeScript helper. It tells the type checker what a flow call returns, so when you call one flow from inside another flow or from typed code, the result has the right type. Plain JavaScript does not need it.

## 57: How do you use a computed value that needs an argument?

A computed value does not take arguments, because MobX caches it by its inputs. If you need a value for a specific id, make a method that returns the computed value, or write a plain method that reads the observables. Caching by argument is possible but needs a helper such as a `Map` of computed values, and it is usually not worth the extra code.

```js
class UserStore {
  users = new Map();

  constructor() {
    makeAutoObservable(this);
  }

  nameOf(id) {
    return this.users.get(id)?.name ?? "unknown";
  }
}
```

## 58: What are the options for reaction?

`reaction` accepts an options object with `fireImmediately`, which runs the effect once right away, and `delay`, which waits a number of milliseconds before the effect runs for a new value. It also accepts `equals`, which decides when two values count as the same, and `name`, which helps when you debug.

```js
reaction(
  () => store.query,
  (query) => search(query),
  { delay: 300, fireImmediately: true },
);
```

Use `delay` for a simple debounce on search input.

## 59: How does equals change when a reaction runs?

The `equals` option is a function that compares the old value and the new value. If it returns `true`, MobX treats them as equal and the effect does not run. The default is strict equality, so a new array with the same items still counts as a change. You can pass `compareStructural` from MobX 7 to compare by content.

```js
import { reaction, compareStructural } from "mobx";

reaction(() => ({ page: store.page, size: store.size }), load, {
  equals: compareStructural,
});
```

## 60: How do you wait for a condition with when as a promise?

If you call `when` with only a predicate, it returns a promise. The promise resolves when the predicate becomes true. This is handy in tests or in a flow that must wait for the store to finish loading.

## 61: How do you clean up a reaction in React?

Create the reaction in a `useEffect` and return its disposer, so React calls the disposer when the component unmounts or when the dependencies change. Creating a reaction during render leaks it, because nothing calls the disposer.

```jsx
useEffect(() => {
  const dispose = reaction(
    () => store.selectedId,
    (id) => store.loadDetails(id),
  );
  return dispose;
}, [store]);
```

## 62: Why does wrapping a component in observer not stop unnecessary renders?

`observer` makes a component re-render only when an observable it read changes. It does not stop a parent from re-rendering. If a parent passes new prop objects every time, the child still gets new props. You can wrap the child in `React.memo` or make sure parents pass stable values. `observer` already applies a shallow comparison to props.

## 63: What does untracked do?

`untracked` runs a function without recording any of the observables it reads. Use it inside a reaction or an `observer` render when you need a value once, such as a log message or a default, and do not want that read to cause a new run later.

## 64: What is the difference between a reaction on a single value and an autorun?

An `autorun` tracks everything it reads and runs whenever any of them changes, so it can run more often than you expect. A `reaction` tracks only the expression you give it and runs when the result changes. Use `reaction` when you need a clear trigger, and `autorun` when the side effect should follow everything the function reads.

## 65: How do you render an observable map in a React list?

Read the map's values in an `observer` component, for example with `Array.from(store.items.values())`, and give each row a stable key from the map key. When a value is set or deleted, the list updates. Keep the rows small so that one changed item does not re-render the whole list.

## 66: How do you use makeObservable with TypeScript?

With TypeScript, the annotation map needs the names of the fields and methods. You pass the class as the first argument and a map of annotations as the second. Use `override` for members that a subclass overrides, and `false` to skip a member.

```js
class Counter {
  count = 0;

  constructor() {
    makeObservable(this, {
      count: observable,
      increment: action,
    });
  }

  increment() {
    this.count += 1;
  }
}
```

## 67: What does override do in makeObservable?

When a subclass overrides an annotated method or getter, the subclass must mark it with `override`. Without the annotation, MobX may not wrap the new method, and the subclass version can break the action or computed behavior. The `override` annotation tells MobX to replace the parent's annotation.

## 68: Why can makeAutoObservable cause problems with inheritance?

`makeAutoObservable` works on the instance and its prototype chain, and it cannot be called from both the base class and the subclass in every case. The usual problem is a subclass that calls it again on members the base class already set up. Prefer `makeObservable` with explicit annotations in both the base class and the subclass, and use `override` for overridden members.

## 69: How do you bind a method so it keeps this?

Pass `autoBind: true` as the third argument of `makeAutoObservable` or `makeObservable`, or annotate the method with `actionBound` in MobX 7 (`action.bound` in MobX 6). A bound action is safe to pass as a callback, such as an `onClick` handler.

```js
makeAutoObservable(this, {}, { autoBind: true });
```

## 70: What does observable.deep do?

`observable.deep` is the default for `observable`. It converts nested plain objects, arrays and maps into observables recursively. In MobX 7 the same thing is written as `observableDeep`. You rarely write it yourself, but it helps to know it is the default behavior.

## 71: When should you use observable.ref or observableRef?

Use it for large values that you replace as a whole and never change in place, such as a parsed file or a response from an API that is immutable. Converting a big nested structure to observables costs time and memory, and `observableRef` skips the conversion. You must assign a new object each time, because mutating it will not notify MobX.

## 72: What is observable.struct or observableStruct?

It makes an observable value that compares by structure when you assign it. Assigning a new object with the same fields does not notify reactions. This is useful for small value objects, such as a coordinate pair, that are replaced often with equal values.

## 73: How do you compute a value that returns a new object each time?

A computed value compares its result with strict equality by default. If the function returns a new object every time, reactions run on every recalculation, even when the content is the same. Pass an `equals` option with `compareStructural` or a custom function, or return primitive values from the computed.

## 74: What does intercept do?

`intercept` lets you change or cancel a change before it happens. You give it an observable and a function. The function receives the change and returns the new change, or `null` to cancel it. It is useful for validation or for clamping values.

```js
import { observable, intercept } from "mobx";

const age = observable.box(0);
intercept(age, (change) => {
  if (change.newValue < 0) return null;
  return change;
});
```

## 75: What does observe do?

`observe` listens to changes on an observable and calls your listener with the change. It is lower level than `reaction` and sees each change, including the old and new values. It returns a disposer. Use it when you need the full change object, not just the new value.

## 76: How do you observe changes to an array or map?

You can use `observe` on an observable array or map, and it calls your listener with each change, such as an item added or removed. Components usually do not need this, because reading the array in an observer already updates the UI. It is useful for logging, syncing to another system, or undo features.

## 77: How do you use toJS to send data to a server?

Send the plain copy from `toJS` rather than the observable object. `JSON.stringify` also works with observables, but `toJS` gives you a clear plain value that does not carry MobX internals. This keeps the request body predictable.

```js
await fetch("/api/cart", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify(toJS(store.cart)),
});
```

## 78: How do you test a MobX store?

Create the store directly in the test, call its actions, and check its state and computed values. You do not need React for this. Use `when` or `reaction` to wait for asynchronous changes, and call the disposers in an `afterEach` so tests do not leak reactions.

## 79: How do you test a component that uses an observer?

Render the component with a fresh store instance from your testing library, then call a store action inside `act` and check the DOM. Because the store is plain JavaScript, you can also assign values before rendering. Keep each test's store separate so state does not leak between tests.

## 80: How do you use MobX with server-side rendering?

Call `enableStaticRendering(true)` from `mobx-react-lite` on the server. This stops observers from subscribing to changes during render, which is what you want on the server. Create a new store for each request, so one user's data never reaches another user.

```js
import { enableStaticRendering } from "mobx-react-lite";

enableStaticRendering(typeof window === "undefined");
```

## 81: How do you send server state to the client after SSR?

Serialize the store's state on the server with `toJS`, put it in the HTML as JSON, and create a store from that data on the client. The client then starts with the same state the server rendered. Be careful to escape the JSON so it is safe inside a script tag.

## 82: What does onBecomeObserved do?

`onBecomeObserved` runs a function when an observable or computed value gets its first observer, and `onBecomeUnobserved` runs when the last observer goes away. You can use them to start a subscription or a timer only when something needs the value. This is a good way to avoid work for data nobody is looking at.

```js
import { observable, onBecomeObserved, onBecomeUnobserved } from "mobx";

const clock = observable.box(Date.now());
let timer;
onBecomeObserved(clock, () => {
  timer = setInterval(() => clock.set(Date.now()), 1000);
});
onBecomeUnobserved(clock, () => clearInterval(timer));
```

## 83: How do you fetch data only when a component needs it?

Put the request in an action on the store, and call it from a `useEffect` when the component mounts. Combine it with an id or query from the store so that changes trigger a new load. Check for a cached result first, so the same request is not sent twice.

## 84: How do you cancel an outdated request in a store?

Use `flow` and keep the promise from the last call. When a new request starts, cancel the previous flow with its `cancel` method. This stops old responses from overwriting newer state.

## 85: How do you handle errors in an async action?

Wrap the awaited call in `try` and `catch`, and set an error field in an action. In a flow, wrap the `yield` in `try` and `catch` as well. Errors thrown inside a reaction or autorun are caught and logged by MobX, so an error you do not handle in the action can go unnoticed. Handle expected errors in the action itself.

## 86: How do you model form state with MobX?

Create a form store with observable fields for each input, an observable `errors` object, and computed getters such as `isValid`. Bind each input to the store's fields and call an action on change. Validation can run inside a computed or in a reaction that sets the error fields.

## 87: How do you keep form validation in sync with input changes?

Make the validation rules computed values that read the fields. Then `isValid` and each error message always match the current input without extra code. This is simpler than running validation in each change handler and storing the results.

## 88: How do you implement undo and redo with MobX?

Save a snapshot of the state after each action, using `toJS` on the data you care about. Keep the snapshots in an observable array with an index, and set the state back from a snapshot to undo. Ignore the changes you make while undoing so they do not create new history entries.

## 89: What are the main ways to update a nested object without breaking observation?

Assign the nested field directly, such as `store.user.address.city = "Paris"`. MobX tracks nested writes when the object is observable. If the object is marked `observable.ref`, assign a new object instead, because in-place changes are not tracked.

## 90: What happens if you replace an observable array with a new array?

Assigning a new array to the property notifies every reader of that property. Components that read items from the array will update, and reactions that depend on the array will run again. This is correct and easy, but in large lists it can cause more work than a targeted change such as `push`.

## 91: How do you make a list render only the changed item?

Keep each item as its own observable object, and render each item in its own `observer` component. When one item changes, only that item's component re-renders. The list component itself reads only the ids or the array length, not every field.

## 92: What is the purpose of the Observer component inside a long component?

When a large component reads a value that changes often, such as a timer or a drag position, the whole component would re-render each time. Wrap just that part in `Observer` so the rest of the component renders once. This is a simple way to keep fast updates small.

## 93: How do you use MobX with React Router?

Keep the URL state, such as the current id or the search query, in a store or read it from the router and pass it into the store. An `observer` component can read both the store and the router values. Avoid storing the whole router location object in MobX, and store only what your logic needs.

## 94: How do you dispose all the reactions created by a store?

Collect each disposer in an array inside the store, and add a `dispose` method that calls each one. Call `store.dispose()` when the store is no longer needed, such as when the user logs out or the page unmounts. Without this, reactions keep running and can keep memory alive.

```js
class SessionStore {
  disposers = [];

  start() {
    this.disposers.push(
      reaction(
        () => this.token,
        (token) => saveToken(token),
      ),
    );
  }

  dispose() {
    this.disposers.forEach((dispose) => dispose());
    this.disposers = [];
  }
}
```

## 95: How do you debug why a component re-renders?

Use the React DevTools profiler to see which components render, and use `getDependencyTree` from `mobx` to list the observables a derivation reads. You can also add `spy` to log every change in the app during development. These tools show the cause of many unexpected renders.

## 96: What does getDependencyTree return?

`getDependencyTree` takes a computed value or a reaction and returns a tree of the observables and computed values it depends on. It is a debugging aid, so use it in development only. It helps you find a computed value that reads more than you expected.

## 97: How do you find a change that is not visible in the UI?

Use `spy` to log every reaction, action and change, or `getObserverTree` to see who is observing a value. Looking at the event stream usually shows which action made the change and which reaction ran. This is faster than guessing from the UI.

## 98: How do you use MobX with a global singleton store?

A module-level store works fine in a small app, because the module runs once. In tests and server code, a shared singleton keeps state between requests or tests, so create a new instance where state must not be shared. Provide the store through a context to keep the dependency explicit.

## 99: Is it safe to mutate observable state in a useEffect?

It is safe when the mutation happens inside an action, because MobX runs the reactions after the action ends. Mutating observable state during render is not safe, because it can trigger updates while React is still rendering. Move any writes to an effect or an event handler.

## 100: What are the main trade-offs of MobX compared with other state libraries?

MobX requires less code and updates only what changed, which makes many UIs simple and fast. However, mutable state can be harder to trace than immutable updates, and debugging depends on understanding the dependency graph. Teams that want strict immutability, time travel debugging or a single explicit event log may prefer Redux Toolkit or another library.

# Advanced Questions (101-150)

## 101: How does MobX track dependencies internally?

When a derivation (a reaction, autorun, computed value or observer render) runs, MobX sets it as the current tracking context. Each observable read during that run records the derivation as an observer. When the run ends, MobX compares the new list of reads with the old one and removes links that are no longer used. This is why conditional reads work: the dependency list follows the code path that actually ran.

## 102: What is the difference between an observable atom and an observable value?

An atom is the lowest-level unit of tracking. It has no value of its own and only reports that it was read or changed. Observable values, such as boxes, properties and array items, are built on atoms and add the value and the change notification. You rarely use atoms directly, but they are the basis of the dependency graph.

## 103: How does MobX decide when to run reactions?

MobX runs reactions after the outermost action or transaction ends. While an action is running, changes mark the affected derivations as stale, and nothing is re-run yet. When the batch finishes, MobX re-runs the stale reactions in a stable order. This batching avoids partial states being seen by reactions.

## 104: What is a glitch in reactive systems, and does MobX avoid it?

A glitch is when a derived value is computed from a mix of old and new inputs, so it briefly shows a value that never should exist. MobX avoids glitches by marking dependents as stale in a first pass, then recomputing them in dependency order. A computed value is always evaluated against a consistent state of its sources.

## 105: How does lazy evaluation of computed values work?

A computed value that is observed is kept up to date by MobX, and it recomputes only when a source changes and someone reads it. An unobserved computed value is not cached by default, so each read recalculates it. This is why reading a computed value in a plain function can be slower than reading it in an observer.

## 106: What happens when a computed value throws an error?

MobX catches the error and stores it as the result of the computed value. When someone reads the computed value, MobX rethrows the error. This keeps the reactive graph consistent, but it also means you need to handle errors in the code that reads the computed value, or in the function itself.

## 107: What is a cycle in computed values and how does MobX react to it?

A cycle happens when a computed value reads itself, directly or through other computed values. MobX detects the cycle while it evaluates the graph and throws an error, so the loop does not run forever. The fix is to remove the cycle by making one of the values a plain function or by changing the data flow.

## 108: How do transactions and actions differ?

An action is a function that MobX wraps as a batch, and it also marks its changes for strict mode checks and debugging. `runInAction` is the same idea for a block of code, and `transaction` is a lower-level batch without the action label. Use actions for named changes that the rest of the app calls, and `runInAction` for one-off changes inside async code.

## 109: Why are nested actions useful for performance?

An action called inside another action does not run its reactions by itself. The reactions wait until the outermost action finishes. Calling several small actions from one event handler therefore causes one batch of updates. If you split a long operation into many actions, wrap the whole operation in a parent action so updates stay batched.

## 110: What is the cost of making deep structures observable?

Each nested object, array and map becomes a proxy with its own tracking data. Creating and reading a large deep structure costs memory and time. For data that is read in bulk but rarely changed, such as loaded records, it is better to use `observable.ref` or `observable.shallow` and replace the whole value when it changes.

## 111: How do you structure a large store to keep updates small?

Split data into many small observable objects, and read each one from the component that displays it. Store items by id in a map, and keep derived lists as computed values. Avoid one giant object that every component reads, because a change to any field then affects all the readers that touch the object.

## 112: How do you normalize data in a MobX store?

Store entities in maps keyed by id, and store relations as ids instead of nested objects. Computed values rebuild the view models that the UI needs. This matches how databases and Redux Toolkit store data, and it keeps updates to one entity local.

## 113: How do you handle memory leaks with MobX?

A leak happens when a reaction, autorun or observer keeps a reference to something after it should be gone. Dispose reactions in cleanup functions, and avoid storing component instances in stores. Watch for `onBecomeObserved` subscriptions that never get released, and use the React DevTools and the browser memory profiler to confirm the fix.

## 114: What does keepAlive change in memory and computation?

With `keepAlive`, a computed value stays subscribed to its sources even when nothing observes it. This keeps the cache warm and avoids recalculation, but it also keeps references to the sources alive. Use it for expensive, shared computed values, and avoid it for values that depend on large data that should be freed.

## 115: How does observer work with React concurrent rendering?

`observer` subscribes to MobX changes and asks React to re-render when a tracked value changes. React may start a render and throw it away in concurrent mode, so the render must not have side effects. Keep writes out of render, and use effects or event handlers for changes.

## 116: Why should you avoid side effects in an observer render?

Render can run more than once, and React can discard the output. A side effect in render, such as a network call or a state write, may run many times or at the wrong moment. MobX also tracks reads during render, so a write there can cause a loop of updates.

## 117: How do you make a store safe for concurrent React features?

Create the store once per root or per request, keep state changes in actions, and read state only through observers. Do not share mutable module state across requests on the server. Reading data in render is fine, but changes must follow the rules above.

## 118: How does MobX 7 differ in its runtime requirements from MobX 6?

MobX 7 requires native `Proxy` support and no longer includes the ES5 fallback. It supports only the Stage 3 decorator syntax. The `useProxies` option and the `proxy: false` option were removed, so code that relied on them must change. Check the official migration guide before upgrading a large app.

## 119: What changed with decorators in MobX 7?

MobX 7 supports Stage 3 decorators, which is the standard syntax in current JavaScript tooling. The older experimental decorator form that some Babel or TypeScript setups used is not supported. Many teams use `makeObservable` or `makeAutoObservable` instead of decorators, because they work the same way in every build setup.

## 120: What did MobX 7 rename for observable and action modifiers?

The dotted forms became named exports. `observable.ref` became `observableRef`, `observable.shallow` became `observableShallow`, `observable.deep` became `observableDeep`, `observable.struct` became `observableStruct`, `action.bound` became `actionBound`, and `flow.bound` became `flowBound`. The `computed.struct` form became `computedStruct`.

## 121: What did MobX 7 remove from the comparer and trace APIs?

The `comparer` namespace was replaced by named functions such as `compareIdentity`, `compareDefault`, `compareStructural` and `compareShallow`. The `trace` function was removed, and debugging now uses `spy`, `getDependencyTree`, `getObserverTree`, the MobX devtools, or a package such as `mobx-log`.

## 122: What changed in the React bindings for MobX 7 and mobx-react-lite 5?

`mobx-react-lite` 5 requires React 18 or later. The `observer`, `Observer`, `useLocalObservable` and `enableStaticRendering` exports remain. The `useLocalStore`, `useAsObservableSource` and `useObserver` helpers were removed, and `Provider` and `inject` belong to the older `mobx-react` package. Use `React.createContext` and `useLocalObservable` as replacements.

## 123: What is the impact of the replace change in MobX 7.0.2?

Earlier versions of `replace` on an observable map or set cleared every value and added them again. In MobX 7.0.2 this was changed, so the iteration order after a `replace` can differ from before. Code that depends on the order of items after a replace should not assume the old behavior.

## 124: How do you migrate a large app from MobX 5 to MobX 6?

MobX 6 changed how classes are made observable. The old decorator setup from MobX 4 and 5 was replaced, and classes now call `makeObservable` or `makeAutoObservable` in the constructor. Move each class to explicit annotations, check that every state change is in an action, and update `mobx-react` or `mobx-react-lite` to the matching version. Turn on strict mode with `enforceActions` to find code that changes state outside actions.

## 125: What is the risk of upgrading MobX without updating mobx-react-lite?

The React binding and the core library must agree on the API they expose and on how they subscribe to changes. A mismatch can cause missing re-renders, duplicate subscriptions, or errors at import time. Upgrade the two packages in the same change, and check the peer dependency on React.

## 126: How do you prevent state changes from outside your store?

Enable `enforceActions` with the `"always"` value, and expose only actions and computed values from the store. Keep the observable fields private by convention, or read them through getters. Code outside the store then has no safe way to write state except through the actions you designed.

## 127: How do you protect sensitive data in MobX stores?

Do not put secrets such as access tokens in observable state that a debugging tool or `toJS` could print. Keep secrets in memory only for as long as you need them, and clear them on logout. Remember that anything in the browser can be read by the user, so store only tokens that the server has already scoped and limited.

## 128: How do you handle optimistic updates with MobX?

Apply the change to the store immediately in an action, keep the old value, and send the request. If the request fails, set the state back to the saved value in another action. Use a flow or a token per request, so that a slow response for an old change does not undo a newer one.

## 129: How do you handle concurrent requests for the same resource?

Keep a map of in-flight promises keyed by the resource id, and return the existing promise if one is running. Clear the entry when the promise settles. This prevents duplicate requests and keeps the store consistent when several components ask for the same data.

## 130: How do you design the boundary between MobX state and server data?

Treat MobX as the client-side cache and view state, and keep the server as the source of truth. Store the response data, the loading flags and the error state in the store. When the server data changes, refresh the store instead of mixing local and server copies of the same fields.

## 131: How does MobX compare with signals in other libraries?

Signals and MobX both track which values a computation reads and update the dependents. MobX adds higher-level pieces such as actions, reactions and an object model with annotations. Signals are usually smaller and lower level, while MobX gives you a complete store pattern for larger apps.

## 132: How does spy help in production debugging?

`spy` gives you a stream of events about actions, reads and changes. It is most useful in development, because it can be verbose and it adds cost. For production, log only the high-level actions you care about, and keep the full `spy` stream for local debugging sessions.

## 133: What is getObserverTree used for?

`getObserverTree` returns the observers that depend on an observable or computed value, as a tree. It helps you see why a value is being kept alive or why a reaction runs. Use it with `getDependencyTree` to understand both directions of the graph.

## 134: How do you measure the cost of a computed value?

Use `performance.now()` around a read in a debug build, or add a counter inside the computed function and count how many times it runs. A computed value that runs more often than its inputs change usually means it is read outside a reactive context. Measuring the counter helps you decide whether `keepAlive` or a plain function is better.

## 135: How do you avoid unnecessary work in large lists with computed values?

Keep filters and sorts as computed values, so they run once per change rather than once per row. Pass only the item id to each row, and let each row read its own item. Avoid creating new objects in computed values that the rows read, because new objects cause extra updates.

## 136: How does MobX handle equality for computed values?

By default a computed value uses strict equality to decide whether its result changed, so a new object or array always counts as a change. The `equals` option on `computed` changes this, and `compareStructural` or `compareShallow` can compare by content. Choose the comparison that matches how the result is used.

## 137: What is the purpose of the name option in MobX?

The `name` option gives a label to a reaction, computed value or action. The label shows up in the `spy` output and in debugging tools, which makes complex graphs easier to read. It has no effect on behavior, so it is safe to add in production code.

## 138: How do you handle time-based state, such as timers, in MobX?

Store the current time in an observable, and update it from a timer that you start when someone observes the value. `onBecomeObserved` and `onBecomeUnobserved` are a good place for that, because the timer runs only while the value is in use. Stop the timer when the last observer leaves.

## 139: How do you test reactive code deterministically?

Replace timers and random values with injected dependencies, so tests can control them. Call actions directly and assert on the state, instead of relying on the UI. Use `when` with a promise to wait for asynchronous changes, and set timeouts in the test for any reaction that uses a `delay` option.

## 140: How do you test that a reaction runs the right number of times?

Count the calls in the effect function and assert on the count after each action. Because MobX batches updates inside an action, one action should cause one effect call. If the count is higher, check for state changes outside actions or for an `equals` option that is not what you expect.

## 141: How does MobX fit into a micro-frontend architecture?

Each micro-frontend can have its own store and its own MobX instance, but two copies of `mobx` in one page can break observer tracking. Share one copy of the library through a shared dependency, or pass state across boundaries through events or a shared store. Check the bundle output for duplicate packages.

## 142: What problems do duplicate MobX packages cause?

Each copy of `mobx` has its own global state for the tracking stack and the strict mode settings. An observable created by one copy will not be tracked by an observer from another copy, so components stop updating. Remove duplicate versions with your package manager, and make sure only one version is installed.

## 143: How do you use MobX in a Node.js server?

Create stores per request, or per connection for websockets, and dispose them when the request ends. Use `autorun` or `reaction` for side effects such as writing to a log or pushing to a cache. Do not keep a shared global store that mixes data from different users.

## 144: How do you use MobX in React Native?

MobX works in React Native the same way as in web React, using `observer` and the same store patterns. Make sure the MobX version supports the JavaScript engine and the Proxy requirement of MobX 7 on the target platform. Test the lifecycle of reactions with the app's navigation, because screens may stay mounted in the background.

## 145: How do you design a store for undo, redo and collaboration?

Record each action as an event with its arguments, so you can replay or reverse it. Keep the state as plain data that you can serialize with `toJS`. For collaboration, merge remote events through the same actions, so local and remote changes go through one code path.

## 146: How do you handle a store that depends on a changing id from the URL?

Keep the id as an observable field, and set it from an effect that reads the router. A reaction on the id triggers the load, and the store cancels any older request with a flow or a token. This keeps the store in sync with navigation without reading the router in every component.

## 147: What are the security risks of putting data in observable objects?

The data is still plain JavaScript in the browser, so anyone can read it in the console, and MobX does not add access control. Never treat a store field as a permission check. Enforce authorization on the server, and treat the client store as a view of data the user is allowed to see.

## 148: When should you choose MobX over Redux Toolkit or Zustand?

Choose MobX when the domain is object-heavy, has many derived values, and the team is comfortable with mutable state wrapped in actions. Redux Toolkit suits teams that want explicit actions, immutable updates and tooling such as time travel. Zustand suits small global stores with minimal setup. Each fits a different team and app size, so compare them on the actual code.

## 149: How would you structure a MobX app for a team of many developers?

Split the app into feature folders, and give each feature its own store, actions and tests. Put shared infrastructure such as the API client and the root store in a separate module. Define a few rules, such as which stores can read which, and enable strict mode so changes stay in actions.

## 150: Scenario: a page is slow when a user types in a search box with a large list. How do you fix it with MobX?

First, check that the list rows read only their own item, and that the list does not re-render on each keystroke. Put the search text in an observable and derive the filtered list with a computed value. Use a `reaction` with a `delay` option to run the search request after the user stops typing, and use `flow` or a request token to ignore old responses.
