# Jotai Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about Jotai: 50 easy, 50 moderate and 50 advanced. The answers target Jotai 3.1.0, the latest release on npm, with notes where v2 behaves differently or where an API has moved. Code examples use JavaScript and JSX, with TypeScript only where the type matters.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Jotai?](#1-what-is-jotai)
- [2: What is an atom in Jotai?](#2-what-is-an-atom-in-jotai)
- [3: How do you create a primitive atom?](#3-how-do-you-create-a-primitive-atom)
- [4: How do you read an atom in a React component?](#4-how-do-you-read-an-atom-in-a-react-component)
- [5: How do you update an atom in a React component?](#5-how-do-you-update-an-atom-in-a-react-component)
- [6: What does useAtom return?](#6-what-does-useatom-return)
- [7: When should you pick useAtomValue or useSetAtom over useAtom?](#7-when-should-you-pick-useatomvalue-or-usesetatom-over-useatom)
- [8: Does Jotai need a Provider?](#8-does-jotai-need-a-provider)
- [9: What does the Provider component do?](#9-what-does-the-provider-component-do)
- [10: How do you give a Provider an existing store?](#10-how-do-you-give-a-provider-an-existing-store)
- [11: What is a derived atom?](#11-what-is-a-derived-atom)
- [12: Can a derived atom be written to?](#12-can-a-derived-atom-be-written-to)
- [13: What is a read-only atom?](#13-what-is-a-read-only-atom)
- [14: What is a write-only atom?](#14-what-is-a-write-only-atom)
- [15: How do you write a custom write function?](#15-how-do-you-write-a-custom-write-function)
- [16: What is the difference between get and set inside a write function?](#16-what-is-the-difference-between-get-and-set-inside-a-write-function)
- [17: Can a setter accept a function like React useState does?](#17-can-a-setter-accept-a-function-like-react-usestate-does)
- [18: How does Jotai decide whether to re-render a component?](#18-how-does-jotai-decide-whether-to-re-render-a-component)
- [19: Why does updating an object atom with a mutated object not re-render?](#19-why-does-updating-an-object-atom-with-a-mutated-object-not-re-render)
- [20: How is Jotai different from React useState?](#20-how-is-jotai-different-from-react-usestate)
- [21: How is Jotai different from Redux?](#21-how-is-jotai-different-from-redux)
- [22: How is Jotai different from Zustand?](#22-how-is-jotai-different-from-zustand)
- [23: What is the main benefit of atoms over one big store?](#23-what-is-the-main-benefit-of-atoms-over-one-big-store)
- [24: Do you need to define atoms inside a component?](#24-do-you-need-to-define-atoms-inside-a-component)
- [25: How do you add a debug label to an atom?](#25-how-do-you-add-a-debug-label-to-an-atom)
- [26: How do you read and write atoms in a component without subscribing to them?](#26-how-do-you-read-and-write-atoms-in-a-component-without-subscribing-to-them)
- [27: What is getDefaultStore?](#27-what-is-getdefaultstore)
- [28: How do you run code when an atom changes outside React?](#28-how-do-you-run-code-when-an-atom-changes-outside-react)
- [29: What is atomWithStorage?](#29-what-is-atomwithstorage)
- [30: How do you store an atom value in sessionStorage instead of localStorage?](#30-how-do-you-store-an-atom-value-in-sessionstorage-instead-of-localstorage)
- [31: What is atomWithReset?](#31-what-is-atomwithreset)
- [32: How do you make an atom load data asynchronously?](#32-how-do-you-make-an-atom-load-data-asynchronously)
- [33: What happens when a component reads an async atom?](#33-what-happens-when-a-component-reads-an-async-atom)
- [34: Why does an async atom need a Suspense boundary?](#34-why-does-an-async-atom-need-a-suspense-boundary)
- [35: How do you bind an input to an atom?](#35-how-do-you-bind-an-input-to-an-atom)
- [36: How do you toggle a boolean atom?](#36-how-do-you-toggle-a-boolean-atom)
- [37: How do you filter a list with a derived atom?](#37-how-do-you-filter-a-list-with-a-derived-atom)
- [38: How do you type an atom in TypeScript?](#38-how-do-you-type-an-atom-in-typescript)
- [39: Why does a derived atom not update when nothing reads it?](#39-why-does-a-derived-atom-not-update-when-nothing-reads-it)
- [40: What happens if you set an atom to the same value it already has?](#40-what-happens-if-you-set-an-atom-to-the-same-value-it-already-has)
- [41: How do you store a function inside an atom?](#41-how-do-you-store-a-function-inside-an-atom)
- [42: How do you install Jotai?](#42-how-do-you-install-jotai)
- [43: Which React version does Jotai 3 need?](#43-which-react-version-does-jotai-3-need)
- [44: Can atoms be used outside React components?](#44-can-atoms-be-used-outside-react-components)
- [45: Can two components share the same atom?](#45-can-two-components-share-the-same-atom)
- [46: Do Jotai atoms need a unique key?](#46-do-jotai-atoms-need-a-unique-key)
- [47: Where do you keep atom definitions in a project?](#47-where-do-you-keep-atom-definitions-in-a-project)
- [48: How do you use Jotai in a Next.js app?](#48-how-do-you-use-jotai-in-a-nextjs-app)
- [49: Do you need useMemo or useCallback when you use Jotai?](#49-do-you-need-usememo-or-usecallback-when-you-use-jotai)
- [50: What is the basic workflow for adding state with Jotai?](#50-what-is-the-basic-workflow-for-adding-state-with-jotai)

### Moderate Questions (51-100)

- [51: What does splitAtom do?](#51-what-does-splitatom-do)
- [52: What is selectAtom and when do you use it?](#52-what-is-selectatom-and-when-do-you-use-it)
- [53: How do you use selectAtom with a custom equality check?](#53-how-do-you-use-selectatom-with-a-custom-equality-check)
- [54: What does unwrap do?](#54-what-does-unwrap-do)
- [55: How do you show a loading state with unwrap?](#55-how-do-you-show-a-loading-state-with-unwrap)
- [56: How do errors from async atoms reach the UI?](#56-how-do-errors-from-async-atoms-reach-the-ui)
- [57: What is atomWithDefault?](#57-what-is-atomwithdefault)
- [58: What is atomWithReducer?](#58-what-is-atomwithreducer)
- [59: What is onMount and how do you use it?](#59-what-is-onmount-and-how-do-you-use-it)
- [60: What argument does onMount receive?](#60-what-argument-does-onmount-receive)
- [61: How do you pass initial values into a Provider?](#61-how-do-you-pass-initial-values-into-a-provider)
- [62: Why would you hydrate atoms on the server?](#62-why-would-you-hydrate-atoms-on-the-server)
- [63: How do you write a test that uses atoms?](#63-how-do-you-write-a-test-that-uses-atoms)
- [64: How do you test a derived atom without rendering?](#64-how-do-you-test-a-derived-atom-without-rendering)
- [65: How do you cancel an async read when a dependency changes?](#65-how-do-you-cancel-an-async-read-when-a-dependency-changes)
- [66: Why do async derived atoms need care with stale results?](#66-why-do-async-derived-atoms-need-care-with-stale-results)
- [67: How do you write an async write function?](#67-how-do-you-write-an-async-write-function)
- [68: How do you prevent a slow response from overwriting a newer one?](#68-how-do-you-prevent-a-slow-response-from-overwriting-a-newer-one)
- [69: How do you reset a form atom to its initial values?](#69-how-do-you-reset-a-form-atom-to-its-initial-values)
- [70: Should related values be one object atom or many primitive atoms?](#70-should-related-values-be-one-object-atom-or-many-primitive-atoms)
- [71: How do you add an item to an array atom?](#71-how-do-you-add-an-item-to-an-array-atom)
- [72: How do you remove an item from an array atom?](#72-how-do-you-remove-an-item-from-an-array-atom)
- [73: How do you update one item in an array atom?](#73-how-do-you-update-one-item-in-an-array-atom)
- [74: How do you persist state in localStorage and handle a default when the saved value is missing?](#74-how-do-you-persist-state-in-localstorage-and-handle-a-default-when-the-saved-value-is-missing)
- [75: What does the getOnInit option of atomWithStorage do?](#75-what-does-the-getoninit-option-of-atomwithstorage-do)
- [76: Why can storage-backed atoms cause hydration mismatches in SSR?](#76-why-can-storage-backed-atoms-cause-hydration-mismatches-in-ssr)
- [77: How do you sync state with the URL hash?](#77-how-do-you-sync-state-with-the-url-hash)
- [78: How do you use atoms for a widget that can appear several times on a page?](#78-how-do-you-use-atoms-for-a-widget-that-can-appear-several-times-on-a-page)
- [79: What is the difference between Jotai and React context for shared state?](#79-what-is-the-difference-between-jotai-and-react-context-for-shared-state)
- [80: How do you avoid re-renders when a derived atom returns a new object each time?](#80-how-do-you-avoid-re-renders-when-a-derived-atom-returns-a-new-object-each-time)
- [81: How do you make a writable derived atom that converts units?](#81-how-do-you-make-a-writable-derived-atom-that-converts-units)
- [82: How do you make an atom factory that creates atoms by id without atomFamily?](#82-how-do-you-make-an-atom-factory-that-creates-atoms-by-id-without-atomfamily)
- [83: Why was atomFamily removed from jotai/utils in v3?](#83-why-was-atomfamily-removed-from-jotaiutils-in-v3)
- [84: What replaced the loadable helper in Jotai v3?](#84-what-replaced-the-loadable-helper-in-jotai-v3)
- [85: What replaced useReducerAtom in v3?](#85-what-replaced-usereduceratom-in-v3)
- [86: How do you run effects when a component mounts, without an atom?](#86-how-do-you-run-effects-when-a-component-mounts-without-an-atom)
- [87: How do you combine a derived atom with an action that writes two atoms?](#87-how-do-you-combine-a-derived-atom-with-an-action-that-writes-two-atoms)
- [88: Can a write function read an atom that is async?](#88-can-a-write-function-read-an-atom-that-is-async)
- [89: Can you call useAtom with a different atom on each render?](#89-can-you-call-useatom-with-a-different-atom-on-each-render)
- [90: Why does a component render with the old value after a write in the same event handler?](#90-why-does-a-component-render-with-the-old-value-after-a-write-in-the-same-event-handler)
- [91: How do you check that an atom updates correctly in the browser during development?](#91-how-do-you-check-that-an-atom-updates-correctly-in-the-browser-during-development)
- [92: What are the common ways to structure a feature with Jotai?](#92-what-are-the-common-ways-to-structure-a-feature-with-jotai)
- [93: When is Jotai a poor fit?](#93-when-is-jotai-a-poor-fit)
- [94: How do you use Jotai with TanStack Query?](#94-how-do-you-use-jotai-with-tanstack-query)
- [95: What is a common mistake when reading atoms in an event handler?](#95-what-is-a-common-mistake-when-reading-atoms-in-an-event-handler)
- [96: How do you pass an atom to a child component?](#96-how-do-you-pass-an-atom-to-a-child-component)
- [97: How do you write a plain hook that wraps an atom?](#97-how-do-you-write-a-plain-hook-that-wraps-an-atom)
- [98: How do you read the current value of an atom in a React effect without subscribing?](#98-how-do-you-read-the-current-value-of-an-atom-in-a-react-effect-without-subscribing)
- [99: What happens if a write function sets the atom it is reading from?](#99-what-happens-if-a-write-function-sets-the-atom-it-is-reading-from)
- [100: What is a good rule for deciding when to add a new atom?](#100-what-is-a-good-rule-for-deciding-when-to-add-a-new-atom)

### Advanced Questions (101-150)

- [101: How is Jotai's store organized internally?](#101-how-is-jotais-store-organized-internally)
- [102: How does Jotai track dependencies of a derived atom?](#102-how-does-jotai-track-dependencies-of-a-derived-atom)
- [103: Why does Jotai recalculate derived atoms lazily?](#103-why-does-jotai-recalculate-derived-atoms-lazily)
- [104: How does Jotai decide whether a derived atom has changed?](#104-how-does-jotai-decide-whether-a-derived-atom-has-changed)
- [105: What does useAtomValueRaw do, and when do you use it?](#105-what-does-useatomvalueraw-do-and-when-do-you-use-it)
- [106: What does useAtomValueRawSync do?](#106-what-does-useatomvaluerawsync-do)
- [107: How does useAtomValue use React use() in Jotai v3?](#107-how-does-useatomvalue-use-react-use-in-jotai-v3)
- [108: What changed about mount timing for useAtomValue in v3?](#108-what-changed-about-mount-timing-for-useatomvalue-in-v3)
- [109: How do the v2 and v3 timing changes affect tests?](#109-how-do-the-v2-and-v3-timing-changes-affect-tests)
- [110: How does Jotai avoid tearing in concurrent rendering?](#110-how-does-jotai-avoid-tearing-in-concurrent-rendering)
- [111: What is the risk of creating atoms dynamically in a Map?](#111-what-is-the-risk-of-creating-atoms-dynamically-in-a-map)
- [112: Why can an async write function read stale values?](#112-why-can-an-async-write-function-read-stale-values)
- [113: How do you handle race conditions between two async writes?](#113-how-do-you-handle-race-conditions-between-two-async-writes)
- [114: How do you retry a failed async atom?](#114-how-do-you-retry-a-failed-async-atom)
- [115: Why do atoms that depend on each other in a cycle cause problems?](#115-why-do-atoms-that-depend-on-each-other-in-a-cycle-cause-problems)
- [116: How do deep derivation chains affect performance?](#116-how-do-deep-derivation-chains-affect-performance)
- [117: How do you avoid a render loop when an onMount setter updates an atom that a component writes?](#117-how-do-you-avoid-a-render-loop-when-an-onmount-setter-updates-an-atom-that-a-component-writes)
- [118: How do you set up a per-request store in Next.js server rendering?](#118-how-do-you-set-up-a-per-request-store-in-nextjs-server-rendering)
- [119: Why is the default store unsafe for user-specific data on the server?](#119-why-is-the-default-store-unsafe-for-user-specific-data-on-the-server)
- [120: How does a client component receive the server store state?](#120-how-does-a-client-component-receive-the-server-store-state)
- [121: Is it safe to store an auth token in an atomWithStorage atom?](#121-is-it-safe-to-store-an-auth-token-in-an-atomwithstorage-atom)
- [122: What should you avoid storing in persisted atoms?](#122-what-should-you-avoid-storing-in-persisted-atoms)
- [123: How do you migrate imports for atomFamily from v2 to v3?](#123-how-do-you-migrate-imports-for-atomfamily-from-v2-to-v3)
- [124: What replaced the setSelf option in v3?](#124-what-replaced-the-setself-option-in-v3)
- [125: What replaced the delay option of useAtomValue in v3?](#125-what-replaced-the-delay-option-of-useatomvalue-in-v3)
- [126: What are the minimum requirements for Jotai v3?](#126-what-are-the-minimum-requirements-for-jotai-v3)
- [127: What does ESM only mean for Jotai v3?](#127-what-does-esm-only-mean-for-jotai-v3)
- [128: What does Jotai v3 expect from process.env.NODE_ENV?](#128-what-does-jotai-v3-expect-from-processenvnode_env)
- [129: Where did the jotai/babel plugins go in v3?](#129-where-did-the-jotaibabel-plugins-go-in-v3)
- [130: What is freezeAtom and why use it?](#130-what-is-freezeatom-and-why-use-it)
- [131: How do you test an async atom?](#131-how-do-you-test-an-async-atom)
- [132: How do you test a write-only atom with side effects?](#132-how-do-you-test-a-write-only-atom-with-side-effects)
- [133: What is atomWithLazy?](#133-what-is-atomwithlazy)
- [134: What is atomWithObservable?](#134-what-is-atomwithobservable)
- [135: How do atoms sync across browser tabs?](#135-how-do-atoms-sync-across-browser-tabs)
- [136: How do you choose between Jotai and a state machine library?](#136-how-do-you-choose-between-jotai-and-a-state-machine-library)
- [137: How do you structure a large form with many fields?](#137-how-do-you-structure-a-large-form-with-many-fields)
- [138: How do you handle a multi-step wizard that spans several routes?](#138-how-do-you-handle-a-multi-step-wizard-that-spans-several-routes)
- [139: What does a derived atom that writes to another atom look like, and when is it a bad idea?](#139-what-does-a-derived-atom-that-writes-to-another-atom-look-like-and-when-is-it-a-bad-idea)
- [140: How does Jotai compare with signals libraries such as Preact Signals?](#140-how-does-jotai-compare-with-signals-libraries-such-as-preact-signals)
- [141: Can two stores share the same atom object?](#141-can-two-stores-share-the-same-atom-object)
- [142: How do you keep bundle size small with Jotai?](#142-how-do-you-keep-bundle-size-small-with-jotai)
- [143: How do you debug why a component re-rendered?](#143-how-do-you-debug-why-a-component-re-rendered)
- [144: How do you expose a stable API from a feature module?](#144-how-do-you-expose-a-stable-api-from-a-feature-module)
- [145: What is the main risk of a derived atom with an expensive read function?](#145-what-is-the-main-risk-of-a-derived-atom-with-an-expensive-read-function)
- [146: How do you handle errors from a write function?](#146-how-do-you-handle-errors-from-a-write-function)
- [147: How do you think about Jotai in a design review?](#147-how-do-you-think-about-jotai-in-a-design-review)
- [148: What are the trade-offs of many small atoms?](#148-what-are-the-trade-offs-of-many-small-atoms)
- [149: How would you design a shopping cart with Jotai?](#149-how-would-you-design-a-shopping-cart-with-jotai)
- [150: How would you explain Jotai's model to a team that knows Redux?](#150-how-would-you-explain-jotais-model-to-a-team-that-knows-redux)

---

# Easy Questions (1-50)

## 1: What is Jotai?

Jotai is a state management library for React. It models state as small units called atoms. Each atom holds one piece of state, and components subscribe only to the atoms they read. When an atom changes, only the components that use it re-render. Jotai is a bottom-up approach: you build larger state out of small atoms instead of putting everything into one store object.

## 2: What is an atom in Jotai?

An atom is a value that Jotai keeps in a store. You create one with the `atom` function. The atom object itself does not hold the value. It is a key that tells the store where to find the value.

```js
import { atom } from "jotai";

const countAtom = atom(0);
```

## 3: How do you create a primitive atom?

Call `atom` with the initial value. The returned atom is a primitive atom. It can be read and written.

```js
import { atom } from "jotai";

const nameAtom = atom("Guest");
const todosAtom = atom([]);
```

## 4: How do you read an atom in a React component?

Use `useAtomValue` if the component only needs the value. It returns the current value and re-renders the component when the value changes.

```jsx
import { atom, useAtomValue } from "jotai";

const countAtom = atom(0);

function CountLabel() {
  const count = useAtomValue(countAtom);
  return <p>Count: {count}</p>;
}
```

## 5: How do you update an atom in a React component?

Use `useSetAtom` to get a setter. The setter does not read the value, so the component does not re-render when the atom changes.

```jsx
import { atom, useSetAtom } from "jotai";

const countAtom = atom(0);

function IncrementButton() {
  const setCount = useSetAtom(countAtom);
  return <button onClick={() => setCount((c) => c + 1)}>Add one</button>;
}
```

## 6: What does useAtom return?

`useAtom` returns a pair, like `useState`. The first item is the current value and the second is the setter. Use it when a component both reads and writes the same atom.

```jsx
import { atom, useAtom } from "jotai";

const countAtom = atom(0);

function Counter() {
  const [count, setCount] = useAtom(countAtom);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

## 7: When should you pick useAtomValue or useSetAtom over useAtom?

Pick the narrowest hook that fits. A component that only displays a value should use `useAtomValue`. A component that only triggers changes should use `useSetAtom`. This keeps the component from re-rendering when it does not need to. A button that only writes to an atom is a good example, because it never re-renders when the atom changes.

## 8: Does Jotai need a Provider?

No. Jotai has a default store that is created when the module loads, so atoms work in any app without a Provider. A Provider is useful when you want a separate store for a part of the tree, for example one store per test or one store per server request.

```jsx
import { Provider } from "jotai";

export default function App() {
  return (
    <Provider>
      <Page />
    </Provider>
  );
}
```

## 9: What does the Provider component do?

`Provider` creates a new store for the components below it. Atoms read inside that subtree keep their values in that store and do not share values with the default store or with other providers. Two sibling providers each get their own copy of every atom.

## 10: How do you give a Provider an existing store?

Pass a store to the `store` prop. This is common in tests, where you want to create the store yourself and check its values.

```jsx
import { createStore, Provider } from "jotai";

const store = createStore();

export function AppWithStore({ children }) {
  return <Provider store={store}>{children}</Provider>;
}
```

## 11: What is a derived atom?

A derived atom computes its value from other atoms. You pass a read function to `atom`. The read function gets a `get` function that returns the value of another atom. Jotai tracks which atoms were read and recalculates the derived value when any of them change.

```js
import { atom } from "jotai";

const priceAtom = atom(10);
const quantityAtom = atom(2);
const totalAtom = atom((get) => get(priceAtom) * get(quantityAtom));
```

## 12: Can a derived atom be written to?

Not by default. A derived atom created with only a read function is read-only. To make it writable, pass a write function as the second argument to `atom`.

## 13: What is a read-only atom?

A read-only atom is an atom with a read function and no write function. It has no setter, so the only thing a component can do with it is read it. Use it for computed values such as a total, a filtered list or a formatted date.

## 14: What is a write-only atom?

A write-only atom has a write function and no value of its own. It is useful for actions, such as resetting a form or sending a request. Components use it with `useSetAtom` and never read a value from it.

```js
import { atom } from "jotai";

const countAtom = atom(0);
export const resetCountAtom = atom(null, (get, set) => set(countAtom, 0));
```

## 15: How do you write a custom write function?

Pass a second argument to `atom`. The function receives `get`, `set` and the argument that the caller passes to the setter. Use `get` to read atoms and `set` to update them.

```js
import { atom } from "jotai";

const countAtom = atom(0);
export const incrementByAtom = atom(null, (get, set, amount) => {
  set(countAtom, get(countAtom) + amount);
});
```

Components call it with `const incrementBy = useSetAtom(incrementByAtom)` and then `incrementBy(5)`.

## 16: What is the difference between get and set inside a write function?

`get` reads the current value of an atom. `set` writes a new value to an atom. Inside a write function, `get` always returns the latest value, so you can read and write in the same function without stale data.

## 17: Can a setter accept a function like React useState does?

Yes, for primitive atoms. The setter accepts either a new value or a function that receives the previous value and returns the new one.

```jsx
setCount((prev) => prev + 1);
```

## 18: How does Jotai decide whether to re-render a component?

Jotai compares the old and new atom values with `Object.is`. If they are the same, subscribers do not re-render. Setting an object to a new object with the same content still counts as a change, because the reference is different.

## 19: Why does updating an object atom with a mutated object not re-render?

Because the reference did not change. `Object.is` sees the same object and skips the update. Create a new object or array instead of changing the existing one.

```js
// Wrong: the reference stays the same
set(userAtom, (user) => {
  user.name = "Ana";
  return user;
});

// Right: a new object
set(userAtom, (user) => ({ ...user, name: "Ana" }));
```

## 20: How is Jotai different from React useState?

`useState` keeps state inside one component and passes it down with props. Jotai keeps state outside the component tree, in a store. Any component can read or write an atom, without the state having to pass through a common parent.

## 21: How is Jotai different from Redux?

Redux uses one store with a single state object, reducers and actions. Jotai has no single state object. State is split into many atoms, and there are no reducers or action types by default. Components re-render based on the atoms they read, not on a selector applied to a big object.

## 22: How is Jotai different from Zustand?

Both libraries are small and avoid boilerplate. Zustand has one store with a state object and selectors. Jotai has many small atoms, and derived atoms compute values from other atoms. Jotai is often a better fit when the state needs many independent pieces, or when the state is shared across parts of the tree with a Provider.

## 23: What is the main benefit of atoms over one big store?

Components subscribe to small pieces of state, so updates touch fewer components. Atoms also compose well. You can build derived atoms from smaller ones, and each piece can be tested on its own.

## 24: Do you need to define atoms inside a component?

No. Define atoms at the top level of a module. An atom created inside a component runs again on every render, so each render gets a new atom and the value is lost. Module-level atoms are created once and shared.

```jsx
// Wrong: a new atom on every render
function Bad() {
  const countAtom = atom(0);
  const [count] = useAtom(countAtom);
  return <p>{count}</p>;
}
```

## 25: How do you add a debug label to an atom?

Set the `debugLabel` property. Labels show up in React DevTools and in logs, which makes it easier to find atoms when debugging.

```js
import { atom } from "jotai";

const themeAtom = atom("light");
themeAtom.debugLabel = "themeAtom";
```

## 26: How do you read and write atoms in a component without subscribing to them?

Use `useStore` to get the store, then call `store.get` and `store.set`. These calls do not subscribe the component, so it does not re-render when the value changes. This is useful in event handlers when you only need the current value once.

```jsx
import { atom, useStore } from "jotai";

const countAtom = atom(0);

function LogButton() {
  const store = useStore();
  return <button onClick={() => console.log(store.get(countAtom))}>Log</button>;
}
```

## 27: What is getDefaultStore?

`getDefaultStore` returns the store that Jotai uses when there is no Provider. You can use it outside React, for example in a plain script or a utility module, to read and write atoms.

```js
import { atom, getDefaultStore } from "jotai";

const countAtom = atom(0);
const store = getDefaultStore();

store.set(countAtom, 5);
console.log(store.get(countAtom)); // 5
```

## 28: How do you run code when an atom changes outside React?

Use `store.sub` with the atom and a callback. It returns an unsubscribe function, which you call when you no longer need the callback.

```js
const unsubscribe = store.sub(countAtom, () => {
  console.log("count is now", store.get(countAtom));
});

// later
unsubscribe();
```

## 29: What is atomWithStorage?

`atomWithStorage` is a helper from `jotai/utils`. It creates an atom whose value is saved to storage and read back on load. By default it uses `localStorage` and saves values as JSON.

```js
import { atomWithStorage } from "jotai/utils";

export const themeAtom = atomWithStorage("theme", "light");
```

## 30: How do you store an atom value in sessionStorage instead of localStorage?

Pass a storage object as the third argument. Build it with `createJSONStorage`, which takes a function that returns the storage.

```js
import { atomWithStorage, createJSONStorage } from "jotai/utils";

const sessionStorage = createJSONStorage(() => window.sessionStorage);

export const draftAtom = atomWithStorage("draft", "", sessionStorage);
```

## 31: What is atomWithReset?

`atomWithReset` is a helper from `jotai/utils`. It creates a writable atom that can go back to its initial value. Write the special `RESET` value to it to restore the original.

```jsx
import { atomWithReset, RESET } from "jotai/utils";
import { useSetAtom } from "jotai";

const filterAtom = atomWithReset("");

function ClearFilter() {
  const setFilter = useSetAtom(filterAtom);
  return <button onClick={() => setFilter(RESET)}>Clear</button>;
}
```

## 32: How do you make an atom load data asynchronously?

Pass an async read function to `atom`. The function returns a promise, and the atom's value is the resolved result.

```js
import { atom } from "jotai";

export const userAtom = atom(async () => {
  const response = await fetch("/api/user");
  return response.json();
});
```

## 33: What happens when a component reads an async atom?

`useAtomValue` suspends the component until the promise resolves. React then renders the component with the resolved value. While it waits, React shows the nearest `Suspense` fallback.

```jsx
import { Suspense } from "react";
import { useAtomValue } from "jotai";

function UserName() {
  const user = useAtomValue(userAtom);
  return <p>{user.name}</p>;
}

export function Profile() {
  return (
    <Suspense fallback={<p>Loading</p>}>
      <UserName />
    </Suspense>
  );
}
```

## 34: Why does an async atom need a Suspense boundary?

React needs a `Suspense` boundary above a suspended component so it knows what to show while the promise is pending. Wrap any component that reads an async atom in `Suspense`, or place one boundary high in the tree that covers all of them. If you do not want to suspend, use the `unwrap` helper (covered later in this file).

## 35: How do you bind an input to an atom?

Read the value with `useAtom` and pass the setter to the input's `onChange` handler. The input stays in sync with the atom, and any other component that reads the atom sees the same text.

```jsx
import { atom, useAtom } from "jotai";

const searchAtom = atom("");

export function SearchBox() {
  const [search, setSearch] = useAtom(searchAtom);
  return <input value={search} onChange={(e) => setSearch(e.target.value)} />;
}
```

## 36: How do you toggle a boolean atom?

Pass a function to the setter that flips the previous value. Using a function avoids reading the value in the component.

```jsx
import { atom, useAtom } from "jotai";

const menuOpenAtom = atom(false);

export function MenuToggle() {
  const [open, setOpen] = useAtom(menuOpenAtom);
  return (
    <button onClick={() => setOpen((o) => !o)}>
      {open ? "Close" : "Open"}
    </button>
  );
}
```

## 37: How do you filter a list with a derived atom?

Create a primitive atom for the list and another for the search text. A derived atom reads both and returns the filtered list. Components that show the filtered list read only the derived atom.

```js
import { atom } from "jotai";

export const itemsAtom = atom(["apple", "banana", "cherry"]);
export const queryAtom = atom("");

export const visibleItemsAtom = atom((get) => {
  const query = get(queryAtom).toLowerCase();
  return get(itemsAtom).filter((item) => item.includes(query));
});
```

## 38: How do you type an atom in TypeScript?

Pass a type argument to `atom`, or let TypeScript infer the type from the initial value. Use an explicit type when the initial value does not show the full type, such as a union or a `null` start value.

```ts
import { atom } from "jotai";

type User = { id: number; name: string };

export const userAtom = atom<User | null>(null);
```

## 39: Why does a derived atom not update when nothing reads it?

Jotai computes derived atoms lazily. If no component or store subscription reads a derived atom, Jotai does not recalculate it. When something reads it again, Jotai checks whether its dependencies changed and recalculates only if needed.

## 40: What happens if you set an atom to the same value it already has?

Jotai compares the new value with the current one using `Object.is`. If they match, the store does not notify subscribers, so no component re-renders.

## 41: How do you store a function inside an atom?

Be careful with function values. Jotai treats a function passed to `atom` as a read function, and a function passed to a setter as an updater. To keep a function as plain data, wrap it in an object.

```js
import { atom } from "jotai";

// atom(() => ...) would create a derived atom, not a stored function
export const handlerAtom = atom({ run: () => console.log("clicked") });

// in a component: const handler = useAtomValue(handlerAtom); handler.run()
```

## 42: How do you install Jotai?

Install it from npm with `npm install jotai`. The core package works with React and other frameworks. Utilities such as `atomWithStorage` come from the `jotai/utils` entry point, which is part of the same package.

## 43: Which React version does Jotai 3 need?

Jotai 3 needs React 18 or later. It also needs TypeScript 5.5 or later when you use TypeScript. Jotai 2 supported React 17, so check the requirements before you upgrade.

## 44: Can atoms be used outside React components?

Yes. An atom is just a key, so you can read and write it with a store from anywhere. Use `getDefaultStore` or `createStore` to get a store and call `store.get` and `store.set`. This is useful in utilities, tests and background code.

## 45: Can two components share the same atom?

Yes. Every component that reads the same atom in the same store gets the same value. When one component writes to the atom, the other components re-render with the new value. This is how Jotai replaces prop drilling and shared context.

## 46: Do Jotai atoms need a unique key?

No. You do not give atoms keys. The atom object itself is the identity, so two atoms with the same initial value are still separate atoms. Store them in a module and import them where needed.

## 47: Where do you keep atom definitions in a project?

Keep them in their own modules, such as `src/state/atoms.js` or next to the feature that uses them. Export each atom from the module and import it in the components that need it. This keeps the same atom object in one place, so all imports share the same state.

## 48: How do you use Jotai in a Next.js app?

Jotai works in client components. Add `'use client'` at the top of a file that uses hooks such as `useAtom`. Create a Provider in a client component, and place it in the layout only if you need a separate store for a part of the page. In the App Router, the default store is shared by all requests on the server, so avoid writing user-specific data to it on the server.

## 49: Do you need useMemo or useCallback when you use Jotai?

Usually not for atom values or setters. Setters returned by `useSetAtom` are stable, and components re-render when the atoms they read change, not because of prop identity. You can still use `React.memo` on expensive components that receive props from parents.

## 50: What is the basic workflow for adding state with Jotai?

Create an atom at module scope with `atom(initialValue)`. Read it with `useAtomValue` if the component only displays it, or with `useAtom` if it also updates it. Use `useSetAtom` for components that only write. Add a derived atom when you need a value computed from other atoms.

# Moderate Questions (51-100)

## 51: What does splitAtom do?

`splitAtom` is a helper from `jotai/utils`. It takes an atom that holds an array and returns an atom that holds an array of atoms, one per item. Each item atom reads and writes its own element. This lets a list component re-render only the row that changed.

```jsx
import { atom, useAtom, useAtomValue } from "jotai";
import { splitAtom } from "jotai/utils";

const todosAtom = atom([{ id: 1, text: "Write tests", done: false }]);
const todoAtomsAtom = splitAtom(todosAtom);

function TodoRow({ itemAtom }) {
  const [todo, setTodo] = useAtom(itemAtom);
  return (
    <label>
      <input
        type="checkbox"
        checked={todo.done}
        onChange={() => setTodo({ ...todo, done: !todo.done })}
      />
      {todo.text}
    </label>
  );
}

export function TodoList() {
  const todoAtoms = useAtomValue(todoAtomsAtom);
  return todoAtoms.map((itemAtom) => (
    <TodoRow key={`${itemAtom}`} itemAtom={itemAtom} />
  ));
}
```

## 52: What is selectAtom and when do you use it?

`selectAtom` is a helper from `jotai/utils`. It creates a derived atom that returns part of another atom's value. Use it when a component needs one field of a large object, so it does not re-render when other fields change. You can pass an equality function as the third argument to control when the result counts as changed.

```js
import { selectAtom } from "jotai/utils";

export const userNameAtom = selectAtom(userAtom, (user) => user.name);
```

## 53: How do you use selectAtom with a custom equality check?

Pass a function that receives the previous and next selected values and returns `true` when they are equal. This is useful when the selector creates a new array or object on each call.

```js
import { selectAtom } from "jotai/utils";

export const activeIdsAtom = selectAtom(
  itemsAtom,
  (items) => items.filter((item) => item.active).map((item) => item.id),
  (prev, next) =>
    prev.length === next.length && prev.every((id, i) => id === next[i]),
);
```

## 54: What does unwrap do?

`unwrap` is a helper from `jotai/utils`. It takes an async atom and returns a synchronous atom. While the promise is pending, the new atom returns a fallback value, or the previous resolved value if you pass a function that receives it. Components that read it do not suspend.

```js
import { unwrap } from "jotai/utils";

export const userSyncAtom = unwrap(userAtom, (prev) => prev ?? null);
```

## 55: How do you show a loading state with unwrap?

Pass a fallback to `unwrap`, then check for it in the component. Because the atom never suspends, the component can show a spinner directly.

```jsx
import { useAtomValue } from "jotai";
import { unwrap } from "jotai/utils";

const userOrNullAtom = unwrap(userAtom, () => null);

export function Greeting() {
  const user = useAtomValue(userOrNullAtom);
  if (user === null) return <p>Loading</p>;
  return <p>Hello, {user.name}</p>;
}
```

## 56: How do errors from async atoms reach the UI?

When an async atom's promise rejects, reading the atom throws the error. In a component that uses `useAtomValue`, the error goes to the nearest React error boundary. If you used `unwrap`, reading the unwrapped atom also throws, so an error boundary still catches it.

## 57: What is atomWithDefault?

`atomWithDefault` is a helper from `jotai/utils`. It creates a writable atom whose default value comes from a read function. Until someone writes a value, the atom follows the default. After a write, it keeps the written value.

```js
import { atom } from "jotai";
import { atomWithDefault } from "jotai/utils";

const baseUrlAtom = atom("https://example.com");
export const apiUrlAtom = atomWithDefault((get) => get(baseUrlAtom) + "/api");
```

## 58: What is atomWithReducer?

`atomWithReducer` is a helper from `jotai/utils`. It creates an atom that changes through a reducer function, similar to `useReducer`. You dispatch an action with the setter, and the reducer returns the next state.

```jsx
import { atomWithReducer } from "jotai/utils";
import { useAtom } from "jotai";

const countAtom = atomWithReducer(0, (count, action) => {
  if (action.type === "inc") return count + 1;
  if (action.type === "reset") return 0;
  return count;
});

function Counter() {
  const [count, dispatch] = useAtom(countAtom);
  return (
    <>
      <p>{count}</p>
      <button onClick={() => dispatch({ type: "inc" })}>Add</button>
    </>
  );
}
```

## 59: What is onMount and how do you use it?

`onMount` is a property you set on an atom. It runs when the first component (or store subscription) mounts the atom. Use it to start a side effect, such as listening to a window event. Return a cleanup function, and Jotai calls it when the atom unmounts.

```js
import { atom } from "jotai";

export const windowWidthAtom = atom(window.innerWidth);

windowWidthAtom.onMount = (setWidth) => {
  const onResize = () => setWidth(window.innerWidth);
  window.addEventListener("resize", onResize);
  return () => window.removeEventListener("resize", onResize);
};
```

## 60: What argument does onMount receive?

It receives a `setAtom` function. Call it to update the atom's value from the side effect, for example when a value comes from a subscription. It does not need a store, because the setter is bound to the store that mounted the atom.

## 61: How do you pass initial values into a Provider?

Use `useHydrateAtoms` from `jotai/utils` inside the Provider. It sets atom values once, before the children read them. Pass a Map or a list of `[atom, value]` pairs.

```jsx
import { useHydrateAtoms } from "jotai/utils";
import { countAtom } from "./atoms";

function HydrateAtoms({ initialCount, children }) {
  useHydrateAtoms(new Map([[countAtom, initialCount]]));
  return children;
}
```

## 62: Why would you hydrate atoms on the server?

When the server renders a page, it may know values such as the logged-in user or a theme. Hydrating those atoms during the first render keeps the server HTML and the first client render in sync. Without it, the client may show default values and then flicker to the real ones.

## 63: How do you write a test that uses atoms?

Create a store with `createStore`, set the values the test needs with `store.set`, and pass the store to a `Provider`. Each test gets a fresh store, so values do not leak between tests.

```jsx
import { createStore, Provider } from "jotai";
import { render, screen } from "@testing-library/react";

test("shows the count", () => {
  const store = createStore();
  store.set(countAtom, 3);
  render(
    <Provider store={store}>
      <CountLabel />
    </Provider>,
  );
  expect(screen.getByText("Count: 3")).toBeTruthy();
});
```

## 64: How do you test a derived atom without rendering?

Use a store. Call `store.get` on the derived atom after setting its dependencies with `store.set`. No React code is needed.

```js
import { createStore } from "jotai";

const store = createStore();
store.set(priceAtom, 10);
store.set(quantityAtom, 3);
console.log(store.get(totalAtom)); // 30
```

## 65: How do you cancel an async read when a dependency changes?

Use the `signal` value that Jotai passes to the read function. Jotai aborts the signal when the atom recalculates, so pass it to `fetch` to cancel the old request.

```js
import { atom } from "jotai";

const searchTermAtom = atom("");

export const resultsAtom = atom(async (get, { signal }) => {
  const term = get(searchTermAtom);
  const response = await fetch(`/api/search?q=${encodeURIComponent(term)}`, {
    signal,
  });
  return response.json();
});
```

## 66: Why do async derived atoms need care with stale results?

If a dependency changes while a request is running, the old request may finish later and return stale data. Using `signal` cancels the old fetch. Without it, you can check the latest value after the `await` and ignore the response if it no longer matches.

## 67: How do you write an async write function?

Make the write function `async`, await the work, and call `set` after each step. Use `get` after the `await` to read the latest value, since other code may have changed the atom while you waited.

```js
import { atom } from "jotai";

export const nameAtom = atom("");
export const savingAtom = atom(false);

export const saveNameAtom = atom(null, async (get, set, name) => {
  set(savingAtom, true);
  await fetch("/api/name", { method: "PUT", body: JSON.stringify({ name }) });
  set(nameAtom, name);
  set(savingAtom, false);
});
```

## 68: How do you prevent a slow response from overwriting a newer one?

Keep a request id in an atom and check it after the `await`. Only the latest request writes its result. Using `signal` in an async read has the same effect, because the old request is cancelled.

## 69: How do you reset a form atom to its initial values?

Use `atomWithReset` for each field and write `RESET` to each one in a write-only atom, or to a group of them. Components then show the initial values again without any extra state.

## 70: Should related values be one object atom or many primitive atoms?

It depends on how they change. If the fields always change together, one object atom is simpler. If components read different fields, separate primitive atoms avoid extra re-renders, because components only subscribe to what they read. You can also use `selectAtom` on one object atom to subscribe to a single field.

## 71: How do you add an item to an array atom?

Create a new array with the spread operator and return it from a function setter. Jotai needs a new reference to notify subscribers, so do not call `push` on the existing array.

```jsx
setTodos((todos) => [...todos, { id: Date.now(), text, done: false }]);
```

## 72: How do you remove an item from an array atom?

Filter the array to a new array and set it. The filtered array has a new reference, so subscribers update.

```jsx
setTodos((todos) => todos.filter((todo) => todo.id !== id));
```

## 73: How do you update one item in an array atom?

Map over the array and return a new object for the matching item. Keep the other items as they are, so their references stay the same.

```jsx
setTodos((todos) =>
  todos.map((todo) => (todo.id === id ? { ...todo, done: !todo.done } : todo)),
);
```

## 74: How do you persist state in localStorage and handle a default when the saved value is missing?

Pass the default as the second argument to `atomWithStorage`. If the key is missing or invalid, Jotai uses the default. Keep the stored shape stable, and change the key when the shape changes, so old data does not break the app.

```js
import { atomWithStorage } from "jotai/utils";

export const settingsAtom = atomWithStorage("settings:v2", {
  compact: false,
  pageSize: 20,
});
```

## 75: What does the getOnInit option of atomWithStorage do?

With `getOnInit: true`, the atom reads the storage value when it is created, instead of waiting until the first mount. This can avoid a flash of the default value on the first render in the browser. It matters most when the app reads the atom before mounting, so treat it as a tuning option and check the behavior on your app.

```js
import { atomWithStorage, createJSONStorage } from "jotai/utils";

export const themeAtom = atomWithStorage(
  "theme",
  "light",
  createJSONStorage(() => localStorage),
  { getOnInit: true },
);
```

## 76: Why can storage-backed atoms cause hydration mismatches in SSR?

On the server there is no `localStorage`, so the server renders the default value. The browser then reads the saved value during hydration and renders something different, which React reports as a mismatch. A common fix is to render the default until the component mounts, or to avoid reading storage during the first render.

## 77: How do you sync state with the URL hash?

Use `atomWithHash` from `jotai/utils`. It stores the atom value in the URL hash and updates the hash when the atom changes. Use it for shareable state such as a selected tab or a filter.

```js
import { atomWithHash } from "jotai/utils";

export const tabAtom = atomWithHash("tab", "overview");
```

## 78: How do you use atoms for a widget that can appear several times on a page?

Wrap each instance in its own `Provider`. Each Provider gets its own store, so each widget keeps separate values for the same atoms.

```jsx
import { Provider } from "jotai";

export function Page() {
  return (
    <>
      <Provider>
        <Counter />
      </Provider>
      <Provider>
        <Counter />
      </Provider>
    </>
  );
}
```

## 79: What is the difference between Jotai and React context for shared state?

Context re-renders every consumer when its value changes, even if a consumer only used part of the value. Jotai subscribes each component to the atoms it reads, so only the affected components re-render. Context is still fine for values that rarely change, such as a theme object that is set once.

## 80: How do you avoid re-renders when a derived atom returns a new object each time?

Derived atoms that build new objects or arrays produce a new reference on each recalculation, so subscribers re-render. Use `selectAtom` with a custom equality function, or split the value into primitive atoms, so the subscriber only sees changes that matter.

## 81: How do you make a writable derived atom that converts units?

Give `atom` a read function and a write function. The read function converts the base value, and the write function converts the new value back and sets the base atom.

```js
import { atom } from "jotai";

export const celsiusAtom = atom(0);

export const fahrenheitAtom = atom(
  (get) => (get(celsiusAtom) * 9) / 5 + 32,
  (get, set, value) => set(celsiusAtom, ((value - 32) * 5) / 9),
);
```

## 82: How do you make an atom factory that creates atoms by id without atomFamily?

Keep a Map of atoms and return the same atom for the same id. This works in both v2 and v3, and it needs no extra package.

```js
import { atom } from "jotai";

const userAtoms = new Map();

export function getUserAtom(id) {
  if (!userAtoms.has(id)) {
    userAtoms.set(id, atom(null));
  }
  return userAtoms.get(id);
}
```

## 83: Why was atomFamily removed from jotai/utils in v3?

In v3 the package moved `atomFamily` to a separate package named `jotai-family`, so the core package stays small. The API is still there, but you install `jotai-family` and import from it. Install it with `npm install jotai-family` and update the import path.

## 84: What replaced the loadable helper in Jotai v3?

The `loadable` helper was removed from `jotai/utils`. Use `unwrap` instead. If you need the old `{ state, data, error }` shape, write a small wrapper in your project, built on `unwrap` and a try and catch in a derived atom.

## 85: What replaced useReducerAtom in v3?

`useReducerAtom` was removed from `jotai/utils` and `jotai/react/utils`. For reducer behavior on an atom, use `atomWithReducer`. If you need the hook exactly as before, copy the recipe from the Jotai docs into your project.

## 86: How do you run effects when a component mounts, without an atom?

Use `useEffect` in the component. Use `onMount` when the effect belongs to the atom and should run once, no matter how many components read it. Use `useEffect` when the effect depends on the component's own props or lifecycle.

## 87: How do you combine a derived atom with an action that writes two atoms?

Write one write-only atom that calls `set` for both atoms. Components call the action with `useSetAtom`, and the two updates run together, so readers see a consistent state.

```js
import { atom } from "jotai";

export const logoutAtom = atom(null, (get, set) => {
  set(userAtom, null);
  set(cartAtom, []);
});
```

## 88: Can a write function read an atom that is async?

Yes. Inside an async write function, call `await get(asyncAtom)`. The `get` call returns the atom's promise, and the `await` gives you the resolved value. If the promise rejects, the `await` throws, so wrap it in try and catch when you need to handle the error.

## 89: Can you call useAtom with a different atom on each render?

Avoid it. Hooks should use a stable atom, so pass the same atom object on every render. If the atom depends on props, memoize it with `useMemo` or read it from a Map keyed by the prop value.

## 90: Why does a component render with the old value after a write in the same event handler?

`store.get` and `useAtomValue` read from the store, and React renders the new value on the next render. Inside the same handler, the value in your local variables is still the old one. Use the value you just wrote if you need it right away, or read it again from the store.

## 91: How do you check that an atom updates correctly in the browser during development?

Use React DevTools to inspect components, and set `debugLabel` on atoms so they are easy to find. Add console logs with `store.sub` for a short time while you debug. Remove the logs before you ship.

## 92: What are the common ways to structure a feature with Jotai?

Put the atoms for a feature in one module, along with its derived atoms and action atoms. Export the atoms that other features need, and keep the rest private. Components import from that module, so the feature's state is easy to find and test.

## 93: When is Jotai a poor fit?

Jotai is a weak fit when you need strict event sourcing, time travel debugging, or a single serializable state tree for the whole app. It is also less suited when your state comes from one server source that is already managed by a data library, such as TanStack Query. In those cases, keep server data in the query library and use atoms for UI state.

## 94: How do you use Jotai with TanStack Query?

Keep server data in TanStack Query, and use Jotai for UI state, such as the selected item or a filter. The two libraries work side by side: components read query results with the query hooks and read UI state with Jotai hooks. Check the current docs of each library for the exact API, since the integration details change between versions.

## 95: What is a common mistake when reading atoms in an event handler?

Using `useAtomValue` in the handler is wrong, because hooks can only be called during render. Use `useStore` and call `store.get` in the handler, or use a write-only atom that reads the value with `get`.

## 96: How do you pass an atom to a child component?

Pass the atom object as a prop, and let the child call `useAtom` or `useAtomValue` with it. This lets the child read or write the state without the parent knowing how it is used.

```jsx
function Child({ countAtom }) {
  const [count, setCount] = useAtom(countAtom);
  return <button onClick={() => setCount((c) => c + 1)}>{count}</button>;
}
```

## 97: How do you write a plain hook that wraps an atom?

Return the value and setter from a custom hook. This hides the atom from the caller and gives a clear API.

```js
import { useAtom } from "jotai";

export function useTheme() {
  const [theme, setTheme] = useAtom(themeAtom);
  const toggle = () => setTheme((t) => (t === "light" ? "dark" : "light"));
  return { theme, toggle, setTheme };
}
```

## 98: How do you read the current value of an atom in a React effect without subscribing?

Use `useStore` and call `store.get` inside the effect. The effect runs once, and it does not re-run when the atom changes, because the component does not subscribe to it.

## 99: What happens if a write function sets the atom it is reading from?

Jotai does not stop you, but it can create a loop when a subscriber sets the same atom again on each change. Read and write different atoms when you can, and check that each write changes the value only when needed.

## 100: What is a good rule for deciding when to add a new atom?

Add an atom when a value is shared by components that do not share a parent, or when several components need to update it independently. Keep values local with `useState` when only one component uses them and no other component needs to read them.

# Advanced Questions (101-150)

## 101: How is Jotai's store organized internally?

The store keeps a value for each atom it has seen, along with the atoms each derived atom depends on and the listeners that want to hear about changes. An atom object is only a key. Jotai keeps the per-atom state in the store and not in the atom object, which is why the same atom can hold different values in different stores.

## 102: How does Jotai track dependencies of a derived atom?

Jotai records each atom that the read function reads with `get`. The dependency list is rebuilt each time the read function runs. If a branch stops calling `get` for some atom, that atom is no longer a dependency. Conditional reads are therefore supported, and they keep the dependency graph small.

```js
import { atom } from "jotai";

export const modeAtom = atom("simple");
export const detailAtom = atom("secret");

export const shownAtom = atom((get) =>
  get(modeAtom) === "simple" ? "summary" : get(detailAtom),
);
```

## 103: Why does Jotai recalculate derived atoms lazily?

Recalculating every derived atom on each change would waste work on values nobody reads. Jotai marks dependents as possibly stale and checks them only when a subscriber or a `store.get` call needs the value. Subscribed atoms are recomputed as part of the update so listeners see the new value.

## 104: How does Jotai decide whether a derived atom has changed?

After a dependency changes, Jotai recalculates the derived atom and compares the new value with the old one using `Object.is`. If the value is the same, dependents of the derived atom are not notified. A derived atom that returns a new object on every run always reports a change, which is a common cause of extra renders.

## 105: What does useAtomValueRaw do, and when do you use it?

`useAtomValueRaw` reads an atom like `useAtomValue`, but it never suspends. For an async atom it returns the promise itself, and you decide how to handle the pending and resolved states. Use it in code that cannot suspend, or where you want to control the loading UI in detail. It is available in Jotai v3.

## 106: What does useAtomValueRawSync do?

It is built on `useSyncExternalStore`, which React provides for reading external stores. It never tears, meaning two components in the same render cannot see different values of the same atom, but it does not take part in concurrent rendering in the same way. Use it for state that must be consistent within one render, such as a value shown in several places at once. Check the Jotai docs for the current trade-offs before you choose it.

## 107: How does useAtomValue use React use() in Jotai v3?

On React 19, `useAtomValue` calls React's `use()` on promises from async atoms, so the component suspends until they resolve. On React 18, it falls back to the older behavior. You do not need to change code to get this, but knowing it helps when you debug suspense boundaries.

## 108: What changed about mount timing for useAtomValue in v3?

In v2, `useAtomValue` always re-rendered once after mounting, even when nothing changed. This was a way to catch updates that happened between the first render and the subscription, such as a value set in a child's `useEffect`. In v3, the hook checks the value when it subscribes and re-renders only if the value changed. Those updates are still caught, and there is no extra render when nothing changed.

## 109: How do the v2 and v3 timing changes affect tests?

Tests that count renders may see one fewer render in v3. Tests that depend on the extra render after mount may need an explicit wait, or an assertion on the final value instead of the render count. Check your test assertions after upgrading.

## 110: How does Jotai avoid tearing in concurrent rendering?

Tearing happens when a render reads a store value that changes partway through the render, so different components show different values. Jotai's hooks use React's subscription and render mechanisms so that a single render reads consistent values where possible. If you need a strict guarantee within one render, use `useAtomValueRawSync`.

## 111: What is the risk of creating atoms dynamically in a Map?

A Map keeps every atom forever, even after the components that used them unmount. For a small, bounded set of ids this is fine. For an unbounded set, such as one atom per search query, the memory grows over time. Use a bounded cache, remove entries you no longer need, or key the atoms by a WeakMap when the key is an object.

## 112: Why can an async write function read stale values?

Code that runs before an `await` sees the values from when it started. After the `await`, other writes may have changed the state. Call `get` again after the `await` to read the latest value, and compare with a request id if the order of responses matters.

## 113: How do you handle race conditions between two async writes?

Give each write a version number held in its own atom. Before writing the result, check that the version still matches the latest one. If it does not, ignore the result. This keeps the last request, not the slowest request, as the final state.

```js
import { atom } from "jotai";

const requestIdAtom = atom(0);
export const itemAtom = atom(null);

export const loadAtom = atom(null, async (get, set, id) => {
  const current = get(requestIdAtom) + 1;
  set(requestIdAtom, current);
  const data = await fetch(`/api/items/${id}`).then((r) => r.json());
  if (get(requestIdAtom) === current) set(itemAtom, data);
});
```

## 114: How do you retry a failed async atom?

Make the async read depend on a refresh counter. When the user clicks retry, increment the counter. Jotai recalculates the atom because one of its dependencies changed.

```js
import { atom } from "jotai";

export const refreshAtom = atom(0);
export const dataAtom = atom(async (get) => {
  get(refreshAtom);
  const res = await fetch("/api/data");
  if (!res.ok) throw new Error("Request failed");
  return res.json();
});
```

## 115: Why do atoms that depend on each other in a cycle cause problems?

A derived atom that reads itself, directly or through other atoms, has no stable value to compute. Jotai may throw or loop, and the behavior is hard to debug. Break the cycle by moving shared data into a separate primitive atom that both sides read.

## 116: How do deep derivation chains affect performance?

Each derived atom in a chain may be recalculated when its dependency changes. Long chains with expensive steps add up. Keep expensive work in a single derived atom, split large objects into primitive atoms, and use `selectAtom` so that subscribers do not recalculate for changes they do not use.

## 117: How do you avoid a render loop when an onMount setter updates an atom that a component writes?

Make sure the side effect only runs when the external value changes, and that the component does not write the value back in response. A common loop is a `useEffect` that sets an atom, and the atom change causes the effect to run again. Remove the effect dependency, or compare with the current value before writing.

## 118: How do you set up a per-request store in Next.js server rendering?

Create a store per request with `createStore`, and pass it to a `Provider` in the server tree. Hydrate initial values with `useHydrateAtoms` or pass the store state along to the client. The default store is shared by everything in the server process, so one user's data could leak into another user's response if you write to it on the server.

## 119: Why is the default store unsafe for user-specific data on the server?

The default store lives for the lifetime of the server process. Every request that writes to a shared atom changes the value for later requests as well. Use a new store per request, or do not write user-specific values to atoms on the server at all.

## 120: How does a client component receive the server store state?

The server component passes serialized initial values as props to a client component. That component calls `useHydrateAtoms` during its first render, before its children read the atoms. The values must be serializable, so pass plain data and not functions or class instances.

## 121: Is it safe to store an auth token in an atomWithStorage atom?

Not for sensitive credentials. The value is saved to `localStorage`, which any script on the page can read. An XSS bug can expose it. Keep session tokens in httpOnly cookies that the browser sends with requests, and use atoms only for non-sensitive UI state.

## 122: What should you avoid storing in persisted atoms?

Avoid secrets, personal data you do not need, and large data sets that slow down startup. Store only small, versioned UI preferences such as a theme or a page size, and keep the storage key versioned so you can migrate the stored shape later.

## 123: How do you migrate imports for atomFamily from v2 to v3?

Remove `atomFamily` from the `jotai/utils` import and install the `jotai-family` package. Then import it from that package. The change is mostly in the import line, since the package is meant to be a drop-in replacement. Run your tests afterward to confirm the atoms behave the same way.

```js
// v2
import { atomFamily } from "jotai/utils";

// v3
// npm install jotai-family
import { atomFamily } from "jotai-family";
```

## 124: What replaced the setSelf option in v3?

The `setSelf` option was removed from the read function. There is no direct replacement. Depending on the case, use `onMount` for side effects that set the atom, or the `jotai-effect` package for effects that react to atom changes.

## 125: What replaced the delay option of useAtomValue in v3?

The `delay` option was removed from `useAtom` and `useAtomValue`. Write a small custom hook that subscribes with `store.sub`, and set the state with a `setTimeout` inside the callback. This keeps the delay in your code, where you can test it.

## 126: What are the minimum requirements for Jotai v3?

Jotai v3 needs React 18 or later, TypeScript 5.5 or later for typed projects, and Node.js 22.12.0 or later. Check these before you upgrade, because older runtimes will fail or need a different setup.

## 127: What does ESM only mean for Jotai v3?

Jotai v3 no longer ships CommonJS, UMD or SystemJS builds. Modern bundlers handle the ESM build without changes. In Node.js, the supported versions can still load the package from CommonJS code with `require()`, but the package itself is an ES module.

## 128: What does Jotai v3 expect from process.env.NODE_ENV?

The published files read `process.env.NODE_ENV` directly to skip development checks in production. Bundlers replace it by default. If you load Jotai in the browser with import maps and no bundler, define it yourself, for example with `globalThis.process ??= { env: { NODE_ENV: 'production' } }`.

## 129: Where did the jotai/babel plugins go in v3?

The plugins moved to the `jotai-babel` package. Install it and change the plugin path in your Babel config, for example from `jotai/babel/plugin-react-refresh` to `jotai-babel/plugin-react-refresh`.

## 130: What is freezeAtom and why use it?

`freezeAtom` is a helper from `jotai/utils` that freezes the value an atom holds with `Object.freeze`, so code that mutates it throws in strict mode. It helps catch accidental mutation of shared state. In v3, it replaces `freezeAtomCreator`, which was removed. Wrap the atom when you create it, for example `freezeAtom(atom({ count: 0 }))`.

## 131: How do you test an async atom?

Create a store, read the atom with `store.get`, and await the returned promise. Then assert the resolved value. For UI tests, render inside a `Provider` with the test store and use `findBy` queries, which wait for the Suspense boundary to resolve.

```js
import { createStore } from "jotai";

test("loads the user", async () => {
  const store = createStore();
  const user = await store.get(userAtom);
  expect(user.name).toBeDefined();
});
```

## 132: How do you test a write-only atom with side effects?

Create a store, call `store.set` with the write-only atom and its argument, then check the store values or the mocked dependencies. Write-only atoms have no value, so assert on the atoms they change or on calls to the mocked services.

## 133: What is atomWithLazy?

`atomWithLazy` is a helper from `jotai/utils`. It creates an atom whose initial value is computed the first time the atom is read, not when the module loads. Use it for an expensive or environment-dependent initial value, such as a value that reads `window`.

## 134: What is atomWithObservable?

`atomWithObservable` is a helper from `jotai/utils`. It connects an observable stream to an atom, so the atom updates when the stream emits. Use it to bridge an existing event stream into Jotai. Check the Jotai docs for the observable interface it expects before you use it.

## 135: How do atoms sync across browser tabs?

`atomWithStorage` listens for changes to its storage key from other tabs, so an update made in one tab reaches the others. For this to work, the atom must use `localStorage`, since `sessionStorage` is per tab. Check the current storage docs for the exact behavior before you depend on it.

## 136: How do you choose between Jotai and a state machine library?

Use a state machine when the valid transitions matter most, such as a checkout flow that can only move through certain steps. Use Jotai for many independent pieces of UI state. A machine can also sit beside Jotai, with the current state in one atom.

## 137: How do you structure a large form with many fields?

Keep each field in its own primitive atom or use `splitAtom` for a list of fields. Use `selectAtom` for validation summaries, so only the components that show the summary re-render. Use `atomWithReset` so the form can go back to its defaults in one write.

## 138: How do you handle a multi-step wizard that spans several routes?

Put the wizard's state in atoms defined in one module. Persist the state with `atomWithStorage` if a user can reload in the middle. Use a write-only atom to move between steps, and check the current step in each route before it renders.

## 139: What does a derived atom that writes to another atom look like, and when is it a bad idea?

A writable derived atom can forward a write to another atom. It is useful for converting values, such as units. It becomes hard to follow when the write function has side effects or touches many atoms, because the change is hidden behind a plain-looking setter. Use an explicit write-only atom for actions with side effects.

## 140: How does Jotai compare with signals libraries such as Preact Signals?

Both track dependencies automatically and update only what changed. Jotai atoms are values in a store with React hooks for subscription, and they support multiple stores and Providers. Signals usually have a simpler model with less setup. Choose based on how your team works with React and whether you need separate stores per subtree.

## 141: Can two stores share the same atom object?

Yes. The atom object is only a key, so two stores can use the same atom and keep different values. This is how a Provider can give each subtree its own copy of the same atoms.

## 142: How do you keep bundle size small with Jotai?

Import only what you use from `jotai/utils`, and avoid importing from the whole package when a subpath is enough. Remove unused helpers and atoms. The core package is small, so most size comes from the utility functions you import.

## 143: How do you debug why a component re-rendered?

Check which atoms the component reads with `useAtomValue` or `useAtom`. A component re-renders when one of those atoms changes. Use `debugLabel` on the atoms, and log changes with `store.sub` during debugging. If a component reads an atom that changes often, consider `selectAtom` or splitting the atom.

## 144: How do you expose a stable API from a feature module?

Export a small set of atoms and action atoms, and hide the internal atoms. Components only import the public atoms and actions. This makes it possible to change the internal shape of the state without touching the components.

## 145: What is the main risk of a derived atom with an expensive read function?

It recalculates whenever a dependency changes, even if the component only needed a small part of the result. Expensive work runs on every change, and it can block rendering. Move the expensive part into a memoized helper, split the work into smaller atoms, or use `selectAtom` with an equality function.

## 146: How do you handle errors from a write function?

Wrap the body in try and catch, then set an error atom with the message so the UI can show it. Let the error propagate only when the caller needs to handle it. Keep the error state in its own atom so it can be cleared on the next action.

```js
import { atom } from "jotai";

export const errorAtom = atom(null);
export const submitAtom = atom(null, async (get, set, payload) => {
  try {
    await fetch("/api/submit", {
      method: "POST",
      body: JSON.stringify(payload),
    });
    set(errorAtom, null);
  } catch (err) {
    set(errorAtom, err.message);
  }
});
```

## 147: How do you think about Jotai in a design review?

Ask which state is shared, which state is local, which state must persist, and which state belongs to the server. Map each to a primitive atom, a derived atom, a persisted atom, or a query library. Then check that the atoms are at module scope and that components subscribe only to what they read.

## 148: What are the trade-offs of many small atoms?

Many small atoms give precise re-renders and easy composition. The cost is more objects to track, more names to keep consistent, and a dependency graph that is harder to follow for newcomers. Group related atoms in a module, and use a short naming pattern so the graph is easy to read.

## 149: How would you design a shopping cart with Jotai?

Store the items in a primitive atom, and use `splitAtom` if rows need separate updates. Derive the total and item count with read-only atoms. Put add, remove and checkout logic in write-only atoms, and persist the cart with `atomWithStorage` using a versioned key. Keep the price and stock checks on the server, since client state can be edited.

## 150: How would you explain Jotai's model to a team that knows Redux?

Redux has one state tree, reducers and actions. Jotai has many atoms, each with a value in a store, and derived atoms that compute from other atoms. Components subscribe to the atoms they read, so updates touch fewer components. Write functions play the role of actions, and `atomWithReducer` covers reducer-style updates when you want them.
