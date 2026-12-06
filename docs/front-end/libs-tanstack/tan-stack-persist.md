# TanStack Persist Interview Questions and Answers

_Last updated: December 6, 2026_

This file has 120 interview questions and answers about TanStack Persist: 40 easy, 40 moderate and 40 advanced. The answers follow the source code on the `main` branch of the TanStack/persist repository, which has the core package and the React adapter (both at version 0.1.1 in their `package.json` files). The project is early. The README says v0, and many docs pages still say "Coming soon", so some answers point out where the docs and the code do not match.

## Table of Contents

- [Easy Questions (1-40)](#easy-questions-1-40)
- [Moderate Questions (41-80)](#moderate-questions-41-80)
- [Advanced Questions (81-120)](#advanced-questions-81-120)

### Easy Questions (1-40)

- [1: What is TanStack Persist?](#1-what-is-tanstack-persist)
- [2: What packages make up TanStack Persist?](#2-what-packages-make-up-tanstack-persist)
- [3: What does the core package contain?](#3-what-does-the-core-package-contain)
- [4: What is a persister?](#4-what-is-a-persister)
- [5: How do you install the React adapter?](#5-how-do-you-install-the-react-adapter)
- [6: What is localStorage?](#6-what-is-localstorage)
- [7: What is sessionStorage?](#7-what-is-sessionstorage)
- [8: How do the local and session hooks differ?](#8-how-do-the-local-and-session-hooks-differ)
- [9: What does useLocalStorageState return?](#9-what-does-uselocalstoragestate-return)
- [10: What arguments does useLocalStorageState take?](#10-what-arguments-does-uselocalstoragestate-take)
- [11: What is the initial value used for?](#11-what-is-the-initial-value-used-for)
- [12: What does useSessionStorageState take and return?](#12-what-does-usesessionstoragestate-take-and-return)
- [13: Does the storage hold plain strings?](#13-does-the-storage-hold-plain-strings)
- [14: What does the saved value look like?](#14-what-does-the-saved-value-look-like)
- [15: What is the timestamp field for?](#15-what-is-the-timestamp-field-for)
- [16: What is StoragePersister?](#16-what-is-storagepersister)
- [17: What is the only required option for StoragePersister?](#17-what-is-the-only-required-option-for-storagepersister)
- [18: Which storage does StoragePersister use by default?](#18-which-storage-does-storagepersister-use-by-default)
- [19: What happens when the storage is null?](#19-what-happens-when-the-storage-is-null)
- [20: What does saveState do?](#20-what-does-savestate-do)
- [21: What does loadState return when nothing is stored?](#21-what-does-loadstate-return-when-nothing-is-stored)
- [22: What does clearState do?](#22-what-does-clearstate-do)
- [23: What is the buster option?](#23-what-is-the-buster-option)
- [24: What is the maxAge option?](#24-what-is-the-maxage-option)
- [25: What is the key option used for?](#25-what-is-the-key-option-used-for)
- [26: What is the select option?](#26-what-is-the-select-option)
- [27: What is the serializer option?](#27-what-is-the-serializer-option)
- [28: What is the deserializer option?](#28-what-is-the-deserializer-option)
- [29: What is the defaultState option for?](#29-what-is-the-defaultstate-option-for)
- [30: How is useStoragePersister different from useLocalStorageState?](#30-how-is-usestoragepersister-different-from-uselocalstoragestate)
- [31: What does useStoragePersister return?](#31-what-does-usestoragepersister-return)
- [32: What is the Persister base class?](#32-what-is-the-persister-base-class)
- [33: What is the AsyncPersister class?](#33-what-is-the-asyncpersister-class)
- [34: What does replaceEqualDeep do?](#34-what-does-replaceequaldeep-do)
- [35: What does shallowEqualObjects check?](#35-what-does-shallowequalobjects-check)
- [36: What does isPlainObject check?](#36-what-does-isplainobject-check)
- [37: What does parseFunctionOrValue do?](#37-what-does-parsefunctionorvalue-do)
- [38: Which import paths does the core package support?](#38-which-import-paths-does-the-core-package-support)
- [39: Which Node.js version does the package need?](#39-which-nodejs-version-does-the-package-need)
- [40: Which React version does the adapter support?](#40-which-react-version-does-the-adapter-support)

### Moderate Questions (41-80)

- [41: How do you store a list of items with useLocalStorageState?](#41-how-do-you-store-a-list-of-items-with-uselocalstoragestate)
- [42: How do you pass options to a hook?](#42-how-do-you-pass-options-to-a-hook)
- [43: How do you save only part of an object?](#43-how-do-you-save-only-part-of-an-object)
- [44: How do you reset saved data when your state shape changes?](#44-how-do-you-reset-saved-data-when-your-state-shape-changes)
- [45: How does maxAge expire stored data?](#45-how-does-maxage-expire-stored-data)
- [46: When does onLoadState run, and what does it receive?](#46-when-does-onloadstate-run-and-what-does-it-receive)
- [47: What does onSaveStateError receive?](#47-what-does-onsavestateerror-receive)
- [48: What happens when localStorage is full?](#48-what-happens-when-localstorage-is-full)
- [49: How do you store Date values?](#49-how-do-you-store-date-values)
- [50: How do you use SuperJSON with the persister?](#50-how-do-you-use-superjson-with-the-persister)
- [51: What does setOptions do?](#51-what-does-setoptions-do)
- [52: What happens when two hooks use the same key?](#52-what-happens-when-two-hooks-use-the-same-key)
- [53: How do you clear persisted state on logout?](#53-how-do-you-clear-persisted-state-on-logout)
- [54: How does clearState(true) work?](#54-how-does-clearstatetrue-work)
- [55: How do you use StoragePersister outside React?](#55-how-do-you-use-storagepersister-outside-react)
- [56: Is the hook safe for server-side rendering?](#56-is-the-hook-safe-for-server-side-rendering)
- [57: Why does the hook load the value inside useEffect?](#57-why-does-the-hook-load-the-value-inside-useeffect)
- [58: What does the flicker look like, and how do you reduce it?](#58-what-does-the-flicker-look-like-and-how-do-you-reduce-it)
- [59: How do you test StoragePersister with a fake storage?](#59-how-do-you-test-storagepersister-with-a-fake-storage)
- [60: What does loadState return for an expired value?](#60-what-does-loadstate-return-for-an-expired-value)
- [61: What happens when the stored text is not valid JSON?](#61-what-happens-when-the-stored-text-is-not-valid-json)
- [62: How do you use the React adapter's re-exports?](#62-how-do-you-use-the-react-adapters-re-exports)
- [63: Does the hook sync the value across tabs?](#63-does-the-hook-sync-the-value-across-tabs)
- [64: How do you subscribe to storage changes from other tabs?](#64-how-do-you-subscribe-to-storage-changes-from-other-tabs)
- [65: What does a storage event contain?](#65-what-does-a-storage-event-contain)
- [66: Why does the tab that wrote the value not get the storage event?](#66-why-does-the-tab-that-wrote-the-value-not-get-the-storage-event)
- [67: Is the persister stable between renders?](#67-is-the-persister-stable-between-renders)
- [68: Why does the hook keep calling setOptions on every render?](#68-why-does-the-hook-keep-calling-setoptions-on-every-render)
- [69: What is the risk of storing tokens in localStorage?](#69-what-is-the-risk-of-storing-tokens-in-localstorage)
- [70: How do you keep loading or error flags out of storage?](#70-how-do-you-keep-loading-or-error-flags-out-of-storage)
- [71: How do buster and maxAge work together?](#71-how-do-buster-and-maxage-work-together)
- [72: Why does a Set or Map come back as an empty object?](#72-why-does-a-set-or-map-come-back-as-an-empty-object)
- [73: When is replaceEqualDeep useful with persisted state?](#73-when-is-replaceequaldeep-useful-with-persisted-state)
- [74: When would you use shallowEqualObjects?](#74-when-would-you-use-shallowequalobjects)
- [75: Why does isPlainArray check the key count?](#75-why-does-isplainarray-check-the-key-count)
- [76: How do you write a custom persister?](#76-how-do-you-write-a-custom-persister)
- [77: Why are the base class members declared as arrow functions?](#77-why-are-the-base-class-members-declared-as-arrow-functions)
- [78: How does parseFunctionOrValue help with setters?](#78-how-does-parsefunctionorvalue-help-with-setters)
- [79: What does isFunction check?](#79-what-does-isfunction-check)
- [80: How do the TState and TSelected type parameters work?](#80-how-do-the-tstate-and-tselected-type-parameters-work)

### Advanced Questions (81-120)

- [81: Why does AsyncPersister not work well with real async storage?](#81-why-does-asyncpersister-not-work-well-with-real-async-storage)
- [82: How would you build an IndexedDB persister on top of these classes?](#82-how-would-you-build-an-indexeddb-persister-on-top-of-these-classes)
- [83: What are the costs of synchronous storage?](#83-what-are-the-costs-of-synchronous-storage)
- [84: When do the hooks write to storage?](#84-when-do-the-hooks-write-to-storage)
- [85: What does the save effect do on the first render?](#85-what-does-the-save-effect-do-on-the-first-render)
- [86: How do React StrictMode double effects affect the hooks?](#86-how-do-react-strictmode-double-effects-affect-the-hooks)
- [87: How does the deserializer interact with buster and maxAge?](#87-how-does-the-deserializer-interact-with-buster-and-maxage)
- [88: How would you migrate old data instead of clearing it?](#88-how-would-you-migrate-old-data-instead-of-clearing-it)
- [89: Why can a select option break the loaded state?](#89-why-can-a-select-option-break-the-loaded-state)
- [90: How do you merge saved data with defaults safely?](#90-how-do-you-merge-saved-data-with-defaults-safely)
- [91: Why does the storage event handler only call loadState?](#91-why-does-the-storage-event-handler-only-call-loadstate)
- [92: How does maxAge behave when the client clock is wrong?](#92-how-does-maxage-behave-when-the-client-clock-is-wrong)
- [93: What can go wrong when storage is blocked by the browser?](#93-what-can-go-wrong-when-storage-is-blocked-by-the-browser)
- [94: How does TanStack Persist compare with the zustand persist middleware?](#94-how-does-tanstack-persist-compare-with-the-zustand-persist-middleware)
- [95: How does TanStack Persist compare with redux-persist?](#95-how-does-tanstack-persist-compare-with-redux-persist)
- [96: Does TanStack Persist connect to TanStack Store or TanStack DB?](#96-does-tanstack-persist-connect-to-tanstack-store-or-tanstack-db)
- [97: Why does the repo description mention collections?](#97-why-does-the-repo-description-mention-collections)
- [98: What is the history of the package names?](#98-what-is-the-history-of-the-package-names)
- [99: Why do the docs show debounce examples?](#99-why-do-the-docs-show-debounce-examples)
- [100: What is the state of the public docs site?](#100-what-is-the-state-of-the-public-docs-site)
- [101: How were the reference pages made?](#101-how-were-the-reference-pages-made)
- [102: How is the code tested today?](#102-how-is-the-code-tested-today)
- [103: How would you test the storage event path?](#103-how-would-you-test-the-storage-event-path)
- [104: Why does the handler compare storageArea with the options?](#104-why-does-the-handler-compare-storagearea-with-the-options)
- [105: What are the security risks of the deserializer?](#105-what-are-the-security-risks-of-the-deserializer)
- [106: Why should you validate loaded state?](#106-why-should-you-validate-loaded-state)
- [107: How would you handle a full storage with a fallback?](#107-how-would-you-handle-a-full-storage-with-a-fallback)
- [108: What happens to a value without a timestamp?](#108-what-happens-to-a-value-without-a-timestamp)
- [109: How does the save cost grow with the state size?](#109-how-does-the-save-cost-grow-with-the-state-size)
- [110: Why does saveState catch all errors?](#110-why-does-savestate-catch-all-errors)
- [111: Why does an expired value return undefined and not the default?](#111-why-does-an-expired-value-return-undefined-and-not-the-default)
- [112: Why does the hook omit storage from its options?](#112-why-does-the-hook-omit-storage-from-its-options)
- [113: How do two tabs handle a write at the same time?](#113-how-do-two-tabs-handle-a-write-at-the-same-time)
- [114: How do you sync tabs without echo loops?](#114-how-do-you-sync-tabs-without-echo-loops)
- [115: How do you build a sync hook that is safe to use in many components?](#115-how-do-you-build-a-sync-hook-that-is-safe-to-use-in-many-components)
- [116: How would you persist a checkout draft that expires after 30 minutes?](#116-how-would-you-persist-a-checkout-draft-that-expires-after-30-minutes)
- [117: How would you reset user settings after a new release?](#117-how-would-you-reset-user-settings-after-a-new-release)
- [118: How does this work in a server-rendered app?](#118-how-does-this-work-in-a-server-rendered-app)
- [119: Can you use TanStack Persist inside a web worker?](#119-can-you-use-tanstack-persist-inside-a-web-worker)
- [120: Would you use TanStack Persist in production today?](#120-would-you-use-tanstack-persist-in-production-today)

---

# Easy Questions (1-40)

## 1: What is TanStack Persist?

It is a set of utilities and React hooks for saving state to browser storage and loading it again later. The repo description says it persists stores, state and collections to other storages. Today the code covers plain state saved to `localStorage` or `sessionStorage`, plus a base class for async storage. It is part of the TanStack family, but it is still at version 0.1.1.

## 2: What packages make up TanStack Persist?

There are two packages. `@tanstack/persist` is the core package with no framework dependency. `@tanstack/react-persist` is the React adapter, and it re-exports everything from the core package. The docs say to install only one of them, depending on whether you use React.

## 3: What does the core package contain?

It has the `Persister` and `AsyncPersister` base classes, the `StoragePersister` class, the `replaceEqualDeep` and `shallowEqualObjects` helpers, a few small utility functions, and the shared types. The package exports one entry point per area, such as `@tanstack/persist/storage-persister` and `@tanstack/persist/compare`.

## 4: What is a persister?

A persister is an object that knows how to read and write one piece of state for one storage key. It has three methods: `loadState`, `saveState` and `clearState`. The idea is that the rest of your code does not need to know which storage is used underneath.

## 5: How do you install the React adapter?

The README and the docs say to run `npm install @tanstack/react-persist`. As of December 2026, that package name is not on the npm registry. The only package with a matching description is the older `@tanstack/persister` at version 0.1.1, which was published from the TanStack/pacer repository. Check the registry before you give this as the install command.

## 6: What is localStorage?

It is a browser storage API that keeps string values under string keys. The data stays after the browser closes and is shared by every tab on the same origin. Its reads and writes are synchronous, and browsers usually allow a few megabytes per origin.

## 7: What is sessionStorage?

It has the same API as `localStorage`. The difference is the lifetime: the data lasts only as long as the tab. Another tab on the same origin cannot see it.

## 8: How do the local and session hooks differ?

`useLocalStorageState` writes to `localStorage` and `useSessionStorageState` writes to `sessionStorage`. Both take the same arguments and return the same tuple. The only difference is which browser storage they use.

## 9: What does useLocalStorageState return?

It returns a readonly tuple with the current value and a setter, the same shape as `useState`. The setter accepts a new value or an updater function. Each change is written to storage after the render.

```tsx
import { useLocalStorageState } from "@tanstack/react-persist";

export function ThemeToggle() {
  const [theme, setTheme] = useLocalStorageState("theme", "light");

  return (
    <button onClick={() => setTheme(theme === "light" ? "dark" : "light")}>
      Theme: {theme}
    </button>
  );
}
```

## 10: What arguments does useLocalStorageState take?

It takes a storage key, an initial value and an optional options object. The options type leaves out `key` and `storage`, because the hook sets both itself. You can still pass options such as `buster`, `maxAge`, `select` and the callbacks.

## 11: What is the initial value used for?

It is the first value the component sees, and it is the fallback when nothing is stored. The hook loads the saved value after mount with `persister.loadState() ?? initialValue`. So if the storage is empty or the saved value is expired, the component gets your initial value.

## 12: What does useSessionStorageState take and return?

It takes the same arguments as `useLocalStorageState` and returns the same tuple. Use it for state that should reset when the user closes the tab, such as a multi-step form that should not carry over to a new visit.

## 13: Does the storage hold plain strings?

Yes. The Web Storage API only accepts strings. The persister turns the state into a string with a serializer. By default the serializer is `JSON.stringify`, and the deserializer is `JSON.parse`.

## 14: What does the saved value look like?

It is a JSON object with three fields: `buster`, `state` and `timestamp`. The `state` field holds your data, after the `select` option has run. The `timestamp` field is the time of the save in milliseconds, and `buster` is the version string if you set one.

```ts
// Roughly what ends up in localStorage under the key "counter"
JSON.stringify({
  buster: "v2",
  state: { count: 3 },
  timestamp: Date.now(),
});
// '{"buster":"v2","state":{"count":3},"timestamp":1765000000000}'
```

## 15: What is the timestamp field for?

It records when the state was saved. The `maxAge` option uses it to decide whether the stored state has expired. If the timestamp is missing, the value counts as not expired.

## 16: What is StoragePersister?

It is a class that saves state to a `Storage` object and loads it back. It extends the `Persister` base class. You create it with an options object, and then call `saveState`, `loadState` or `clearState` on it. The React hooks use this class behind the scenes.

## 17: What is the only required option for StoragePersister?

The `key` option is the only required one. It is the storage key the value is saved under. Every other option, such as `storage`, `buster` and `maxAge`, has a default or is optional.

## 18: Which storage does StoragePersister use by default?

If the code runs in a browser, the default is `window.localStorage`. If there is no `window`, as in Node.js or a web worker, the default is `null`.

## 19: What happens when the storage is null?

Nothing breaks, but nothing is saved either. The code uses optional chaining on the storage object, so writes do nothing and `loadState` returns `undefined`. This is how the hooks behave during server rendering.

## 20: What does saveState do?

It runs the `select` option if you set one, serializes the result with the `buster` and a timestamp, and writes it under the key. After a successful write it calls `onSaveState`. If the write throws, the error is logged and `onSaveStateError` runs instead.

## 21: What does loadState return when nothing is stored?

It returns `undefined`. It does not throw and it does not return the default state. The hooks then fall back to the initial value.

## 22: What does clearState do?

By default it removes the key from storage. If you call `clearState(true)`, it saves the `defaultState` option instead. If you did not set `defaultState`, the saved value has no state in it.

## 23: What is the buster option?

It is a version string. If you set `buster`, a stored value with a different buster is treated as invalid. The library removes that value from storage and `loadState` returns `undefined`. Change the buster when the shape of your state changes, so old data is ignored.

## 24: What is the maxAge option?

It is the age limit for stored state, in milliseconds. When `loadState` reads a value older than `maxAge`, it removes the value from storage and returns `undefined`. For example, `maxAge: 60 * 60 * 1000` keeps the data for one hour.

## 25: What is the key option used for?

It is the name of the storage entry. Two persisters with the same key share one entry, so the last write wins. Pick names that include a feature name or a version, such as `cart:v1`, to avoid collisions.

## 26: What is the select option?

It is a function that picks the part of the state to save. It runs before the value is written, and `loadState` returns only that part. Use it to keep out data you do not want in storage, such as temporary flags.

## 27: What is the serializer option?

It replaces `JSON.stringify` as the function that turns the saved object into a string. It gets the full `{ buster, state, timestamp }` object, not just your state. Pair it with a matching `deserializer`.

## 28: What is the deserializer option?

It replaces `JSON.parse` as the function that reads the stored string. It must return an object with the same shape that the serializer wrote: `buster`, `state` and `timestamp`.

## 29: What is the defaultState option for?

It is the value that `clearState(true)` saves. Use it when you want a reset to write known values, instead of removing the entry.

## 30: How is useStoragePersister different from useLocalStorageState?

`useLocalStorageState` gives you a value and a setter, and it handles the loading and saving for you. `useStoragePersister` gives you a `StoragePersister` object, and you call its methods yourself. Use the second one when you need to clear, load or subscribe at specific times.

## 31: What does useStoragePersister return?

It returns a `StoragePersister` instance. The instance is created once, on the first render, with `useState`. On every render the hook calls `setOptions` with the latest options, so the callbacks you pass always see current values.

## 32: What is the Persister base class?

It is an abstract class. Its constructor takes a key and stores it as a public readonly property. A subclass must provide `loadState`, `saveState` and `clearState`. The base class does not do any storage work by itself.

## 33: What is the AsyncPersister class?

It is an abstract base class with the same shape as `Persister`. It is meant for storage that works asynchronously, such as IndexedDB. Read the moderate and advanced answers on its limits before you use it.

## 34: What does replaceEqualDeep do?

It compares two values deeply. If they are equal, it returns the first value. If they are not, it builds a new value and reuses every child that is equal to the old one. This is called structural sharing, and it keeps object references stable when nothing changed.

## 35: What does shallowEqualObjects check?

It checks that two objects have the same number of keys and that each key has the same value, using `===`. It does not look inside nested objects. Use it when the values are flat.

## 36: What does isPlainObject check?

It checks whether a value is a plain object, like one written as `{}`. It returns `false` for class instances, dates, maps and objects with a custom prototype. The code is copied from the `is-plain-object` package.

## 37: What does parseFunctionOrValue do?

If you pass a function, it calls the function with the extra arguments and returns the result. If you pass a plain value, it returns that value. This is the same idea as the updater form of `setState`.

```ts
import { parseFunctionOrValue } from "@tanstack/persist/utils";

parseFunctionOrValue(5); // 5
parseFunctionOrValue((n: number) => n + 1, 5); // 6
```

## 38: Which import paths does the core package support?

The `package.json` exports map includes `.`, `./async-persister`, `./compare`, `./persister`, `./storage-persister`, `./types`, `./utils` and `./package.json`. The root entry re-exports every module, so `import { StoragePersister } from '@tanstack/persist'` also works.

## 39: Which Node.js version does the package need?

The `engines` field in the core `package.json` says Node.js 18 or newer. The package is also marked `sideEffects: false`, so bundlers can drop unused code.

## 40: Which React version does the adapter support?

The adapter lists `react` and `react-dom` as peer dependencies with version 16.8 or newer. The installation docs say the same thing. Hooks came in React 16.8, so that is the lowest version that works.

# Moderate Questions (41-80)

## 41: How do you store a list of items with useLocalStorageState?

Pass a default array as the initial value. The hook saves the array after each change, so the list survives a reload. Use the updater form of the setter when the next value depends on the previous one.

```tsx
import { useLocalStorageState } from "@tanstack/react-persist";

export function Favorites() {
  const [ids, setIds] = useLocalStorageState<string[]>("favorites", []);

  const add = (id: string) => setIds((prev) => [...prev, id]);

  return <button onClick={() => add("post-42")}>Saved: {ids.length}</button>;
}
```

## 42: How do you pass options to a hook?

Pass them as the third argument. You can set `buster`, `maxAge`, `select`, `serializer`, `deserializer`, `defaultState` and the `on*` callbacks. You cannot set `key` or `storage` there, because the types remove them.

## 43: How do you save only part of an object?

Use the `select` option. The function returns the fields you want to keep, and the rest stays in memory only. This is useful for skipping loading flags or cached data.

```ts
import { StoragePersister } from "@tanstack/persist/storage-persister";

type Cart = { items: string[]; loading: boolean };

const cartPersister = new StoragePersister<Cart, Pick<Cart, "items">>({
  key: "cart",
  select: (cart) => ({ items: cart.items }),
});

cartPersister.saveState({ items: ["book"], loading: true });
// Only { items: ['book'] } is written to storage
```

## 44: How do you reset saved data when your state shape changes?

Change the `buster` value. For example, move from `'v1'` to `'v2'`. When the app reads the old value, the buster does not match, so the library removes it and returns `undefined`. The app then starts from the initial value.

## 45: How does maxAge expire stored data?

On each `loadState`, the library compares `Date.now()` with the saved timestamp. If the difference is larger than `maxAge`, it removes the value and returns `undefined`. The check only runs when the state is loaded, so an old entry stays in storage until someone reads it.

## 46: When does onLoadState run, and what does it receive?

It runs after `loadState` reads a value successfully. It gets the loaded state and the persister instance. It does not run when the storage is empty or the value is expired.

```ts
const persister = new StoragePersister<{ count: number }>({
  key: "counter",
  onLoadState: (state, p) => {
    console.log(`Loaded ${p.key}`, state);
  },
});
```

## 47: What does onSaveStateError receive?

It receives the error and the persister instance. The library catches the error before it reaches your code, so this callback is the right place to tell the user that the data was not saved. It also logs the error with `console.error`.

```ts
const persister = new StoragePersister<{ draft: string }>({
  key: "draft",
  onSaveStateError: (error, p) => {
    console.warn(`Could not save ${p.key}`, error);
  },
});
```

## 48: What happens when localStorage is full?

The write throws a quota error. The library catches it, logs it, and calls `onSaveStateError`. Your app keeps running, but the newest state is not stored. Fix it by saving less data with `select`, or by moving large data to another storage.

## 49: How do you store Date values?

`JSON.stringify` turns a `Date` into an ISO string, and `JSON.parse` leaves it as a string. To get a `Date` back, change the value in the deserializer. Keep the same `buster` and timestamp shape.

```ts
import { StoragePersister } from "@tanstack/persist/storage-persister";

type Draft = { savedAt: Date };

const draftPersister = new StoragePersister<Draft>({
  key: "draft",
  deserializer: (raw) => {
    const parsed = JSON.parse(raw);
    return {
      ...parsed,
      state: parsed.state && { savedAt: new Date(parsed.state.savedAt) },
    };
  },
});
```

## 50: How do you use SuperJSON with the persister?

Pass SuperJSON's `stringify` as the serializer and its `parse` as the deserializer. SuperJSON keeps types such as `Date`, `Map` and `Set`. The source comments suggest it for that reason. Install the `superjson` package first, since this repo does not include it.

```ts
import SuperJSON from "superjson";
import { StoragePersister } from "@tanstack/persist/storage-persister";

const persister = new StoragePersister<{ seen: Set<string> }>({
  key: "seen",
  serializer: (data) => SuperJSON.stringify(data),
  deserializer: (raw) => SuperJSON.parse(raw),
});
```

## 51: What does setOptions do?

It merges new options into the persister's current options. The hooks call it on every render, so the callbacks and `maxAge` always use the newest values. You can call it yourself when a setting changes outside React.

## 52: What happens when two hooks use the same key?

Both hooks read the same entry, and both write to it. The last write wins. The hooks do not coordinate with each other, so the two components can show different values until the next reload. Use unique keys for each piece of state.

## 53: How do you clear persisted state on logout?

If you use `useStoragePersister`, call `persister.clearState()`. If you use `useLocalStorageState`, the hook does not expose a way to clear storage. Call `localStorage.removeItem(key)` yourself, and then reset the component state. Setting the value to the initial value writes it back to storage, so do not do that when you want a clean slate.

## 54: How does clearState(true) work?

It saves whatever you passed as `defaultState`. This keeps the entry in storage, so the next load returns that default and not `undefined`. Use it when the app should always find a value.

```ts
const persister = new StoragePersister({
  key: "settings",
  defaultState: { theme: "light" },
});

persister.clearState(true);
persister.loadState(); // { theme: 'light' }
```

## 55: How do you use StoragePersister outside React?

Create the instance, then call its methods where you need them. This works in plain scripts and in tests. In Node.js, pass a storage object yourself, because `window.localStorage` is not there.

```js
import { StoragePersister } from "@tanstack/persist/storage-persister";

const persister = new StoragePersister({
  key: "settings",
  storage: window.localStorage,
});

persister.saveState({ theme: "dark" });
```

## 56: Is the hook safe for server-side rendering?

The hooks check for `window` before they touch storage, so the server does not crash. The server render uses the initial value, because storage is empty there. On the client, the value loads after mount. That means the first paint can show the initial value, and a later update shows the saved one.

## 57: Why does the hook load the value inside useEffect?

Storage exists only in the browser, and the server output must match the first client render. Reading storage during render would give different output on the server and the client. Loading in an effect avoids that mismatch, at the cost of one render with the initial value.

## 58: What does the flicker look like, and how do you reduce it?

The user may see the initial value for a moment before the saved value replaces it. To reduce this, keep the initial value close to the saved one, or hide the element until the value is loaded. You can use a flag in your own state for the second option.

## 59: How do you test StoragePersister with a fake storage?

Give the persister an object with the three methods it uses. A `Map` is enough. The repo's own tests use the same approach with mock functions.

```js
import { StoragePersister } from "@tanstack/persist/storage-persister";

function fakeStorage() {
  const data = new Map();
  return {
    getItem: (key) => data.get(key) ?? null,
    setItem: (key, value) => data.set(key, String(value)),
    removeItem: (key) => data.delete(key),
  };
}

const persister = new StoragePersister({ key: "test", storage: fakeStorage() });
persister.saveState({ count: 2 });
console.log(persister.loadState()); // { count: 2 }
```

## 60: What does loadState return for an expired value?

It returns `undefined`, and it removes the entry from storage. The function does this before it reads the state, so `onLoadState` does not run. Your code sees the same result as an empty storage.

## 61: What happens when the stored text is not valid JSON?

The `deserializer` throws. The library logs the error, calls `onLoadStateError`, and returns `undefined`. It does not remove the bad entry, so the same error happens on every load until a save overwrites it. Clear the key yourself if you want it gone.

## 62: How do you use the React adapter's re-exports?

The adapter re-exports the core package, so one import can get both the hooks and the core classes. Example: `import { StoragePersister, useLocalStorageState } from '@tanstack/react-persist'`. You do not need to install the core package as well.

## 63: Does the hook sync the value across tabs?

Not in the current source. The JSDoc for `useLocalStorageState` says it syncs across tabs, but the hook never calls `subscribeToStorage`. The core class has the subscribe methods, so you can wire the sync yourself. The next answers show how.

## 64: How do you subscribe to storage changes from other tabs?

Call `subscribeToStorage` when the component mounts, and `unsubscribeFromStorage` on cleanup. Use `onLoadState` to put the new value into your state, because the storage event handler only calls `loadState` and does not return anything to React.

```tsx
import { useEffect, useState } from "react";
import { useStoragePersister } from "@tanstack/react-persist";

export function useSyncedCount() {
  const [count, setCount] = useState(0);

  const persister = useStoragePersister<{ count: number }>({
    key: "counter",
    defaultState: { count: 0 },
    onLoadState: (state) => {
      if (state) setCount(state.count);
    },
  });

  useEffect(() => {
    persister.loadState();
    persister.subscribeToStorage();
    return () => persister.unsubscribeFromStorage();
  }, [persister]);

  const update = (next: number) => {
    setCount(next);
    persister.saveState({ count: next });
  };

  return [count, update] as const;
}
```

## 65: What does a storage event contain?

It has the `key`, the `oldValue`, the `newValue` and the `storageArea`. Browsers fire it in every other same-origin document after a write, but not in the tab that made the change. The handler in this library checks the key, the new value and the storage area before it loads.

## 66: Why does the tab that wrote the value not get the storage event?

That is how the Web Storage spec works. The event goes to other windows, tabs and frames on the same origin. The source comment says the same thing. If your tab needs the new value, set it yourself, as in the sync example.

## 67: Is the persister stable between renders?

Yes. `useStoragePersister` creates it once with a lazy `useState` initializer, and it returns the same instance on later renders. You can put it in an effect dependency list without causing a loop.

## 68: Why does the hook keep calling setOptions on every render?

The first render uses the options you passed then. Later renders may pass new callbacks or a new `maxAge`, and the persister needs the newest values. The call is cheap, because it only merges a few fields into an object.

## 69: What is the risk of storing tokens in localStorage?

Any script that runs on your page can read `localStorage`. A cross-site scripting bug can therefore expose the token. Keep auth tokens in HTTP-only cookies, and use `select` to keep tokens out of the persisted state.

## 70: How do you keep loading or error flags out of storage?

Use the `select` option to return only the fields that should survive a reload. Flags such as `loading` or `error` are reset on each load anyway, so there is no reason to save them.

## 71: How do buster and maxAge work together?

They check different things. `buster` rejects data written with an older app version. `maxAge` rejects data that is too old, even if the version matches. Use both when a value should expire and also be replaced after a release.

```ts
const persister = new StoragePersister<{ step: number }>({
  key: "checkout",
  buster: "v3",
  maxAge: 30 * 60 * 1000, // 30 minutes
});
```

## 72: Why does a Set or Map come back as an empty object?

`JSON.stringify` does not handle `Set` or `Map`. It writes them as `{}`, so the data is lost. Convert them to arrays before saving, or use a serializer that understands them, such as SuperJSON.

## 73: When is replaceEqualDeep useful with persisted state?

It helps when you load data that looks the same as what you already have. Passing the old and new values to `replaceEqualDeep` keeps the old references when nothing changed. Components that use `memo` or dependency lists then skip work they do not need.

```ts
import { replaceEqualDeep } from "@tanstack/persist/compare";

const prev = { user: { id: 1 }, tags: ["a"] };
const next = { user: { id: 1 }, tags: ["a"] };

replaceEqualDeep(prev, next) === prev; // true
```

## 74: When would you use shallowEqualObjects?

Use it to decide whether a flat object changed before you write it to storage. If the keys and values match, you can skip the save. It does not look at nested values, so it is wrong for nested state.

```ts
import { shallowEqualObjects } from "@tanstack/persist/compare";

shallowEqualObjects({ a: 1, b: 2 }, { a: 1, b: 2 }); // true
shallowEqualObjects({ a: 1 }, { a: 1, b: { c: 2 } }); // false
```

## 75: Why does isPlainArray check the key count?

`isPlainArray` checks `Array.isArray`, and then it compares `value.length` with `Object.keys(value).length`. An array with extra named properties or holes fails the check. The function is used by `replaceEqualDeep` to decide when to walk an array.

## 76: How do you write a custom persister?

Extend `Persister` and implement the three methods as arrow function properties, as the base class expects. The example below keeps the state in memory. A real version would call your own storage in the same places.

```ts
import { Persister } from "@tanstack/persist/persister";

class MemoryPersister<TState> extends Persister<TState> {
  private value: TState | undefined = undefined;

  loadState = () => this.value;

  saveState = (state: TState) => {
    this.value = state;
  };

  clearState = () => {
    this.value = undefined;
  };
}

const counter = new MemoryPersister<{ count: number }>("counter");
counter.saveState({ count: 1 });
counter.loadState(); // { count: 1 }
```

## 77: Why are the base class members declared as arrow functions?

The base classes declare `loadState`, `saveState` and `clearState` as abstract properties that hold functions, not as methods. A subclass that writes them as normal methods may not match the declared type. Using arrow properties also keeps `this` bound when a method is passed as a callback.

## 78: How does parseFunctionOrValue help with setters?

It lets a caller pass either a new value or a function that computes the new value from the old one. The helper calls the function and returns the result, so your code only needs one branch. This mirrors how `useState` setters accept updaters.

## 79: What does isFunction check?

It returns `true` when `typeof value === 'function'`. The helper is a type guard, so TypeScript narrows the value after the check. `parseFunctionOrValue` uses it internally.

## 80: How do the TState and TSelected type parameters work?

`TState` is the full shape of your state. `TSelected` is the shape that gets saved and loaded, and it must be a partial of `TState`. It defaults to `TState`. The hooks return a union of the two types, which can be awkward. Question 89 shows a case where a partial saved value causes trouble.

# Advanced Questions (81-120)

## 81: Why does AsyncPersister not work well with real async storage?

Its types are synchronous. `loadState` returns `TSelected | undefined` and `saveState` returns `void`, so a Promise does not fit the declared types. To use an async backend, keep a sync in-memory copy for reads and write to the backend in the background. Then report the write errors yourself.

## 82: How would you build an IndexedDB persister on top of these classes?

Load the data into memory once at startup, because IndexedDB is async and `loadState` is sync. Keep `loadState` and `saveState` reading and writing that memory copy. Send each save to IndexedDB in the background, and log the failures. Hydrate the cache before you render the app, so the first sync read is correct.

## 83: What are the costs of synchronous storage?

Each `localStorage` call blocks the main thread, and large values also cost time in `JSON.stringify` and `JSON.parse`. Saving a large object after every keystroke can make typing feel slow. Keep the persisted part small with `select`, and save less often when the state changes quickly.

## 84: When do the hooks write to storage?

The save effect runs after each render where the state changed. That means one write per change, and no batching across several quick updates. The library has no debounce. If you need one, wrap the setter yourself, or save from an event handler where you can control the timing.

## 85: What does the save effect do on the first render?

The hook has two effects. The load effect queues `setState` with the stored value, and the save effect runs in the same commit with the initial value. Reading the source, that means the storage can get the initial value before the stored value is applied, and the next render then saves the loaded value again. I did not run this, so test it on a page with a saved value before you rely on it.

## 86: How do React StrictMode double effects affect the hooks?

In development, StrictMode runs the mount effects, cleans them up, and runs them again. If the save effect writes the initial value during the first run, the second load can read that value instead of the saved one. Test this with a saved value in a StrictMode app. This is an open question from reading the code, not a verified bug.

## 87: How does the deserializer interact with buster and maxAge?

The checks use the parsed object returned by the deserializer, not the raw string. If the deserializer throws, the library catches it and returns `undefined` without removing the entry. A deserializer that returns a different `buster` can change which data counts as valid, so keep that logic in one place.

## 88: How would you migrate old data instead of clearing it?

Use the deserializer to convert the old shape into the new one, and return the new buster. The library then accepts the converted value. Save the result after the first successful load, so the stored data uses the new shape.

```ts
import { StoragePersister } from "@tanstack/persist/storage-persister";

type Settings = { theme: "light" | "dark" };

const settingsPersister = new StoragePersister<Settings>({
  key: "settings",
  buster: "v2",
  deserializer: (raw) => {
    const parsed = JSON.parse(raw);
    if (parsed.buster === "v1") {
      return {
        buster: "v2",
        timestamp: parsed.timestamp,
        state: { theme: parsed.state.dark ? "dark" : "light" },
      };
    }
    return parsed;
  },
});
```

## 89: Why can a select option break the loaded state?

The hook loads with `persister.loadState() ?? initialValue`. If `select` saved only some fields, the loaded value has only those fields, and it replaces the whole initial value. Missing fields become `undefined` in the component. Merge the loaded value with the defaults in your own code, or in a custom deserializer.

```ts
const [settings] = useLocalStorageState(
  "settings",
  {
    theme: "light",
    fontSize: 16,
  },
  {
    select: (s) => ({ theme: s.theme }),
  },
);
// After a reload, settings.fontSize is undefined.
```

## 90: How do you merge saved data with defaults safely?

Merge the loaded object over the defaults with a spread. Put defaults first and the loaded fields second. Validate the loaded value with a schema, because the stored text can be changed by other code or by the user.

```ts
const defaults = { theme: "light", fontSize: 16 };
const loaded = { theme: "dark" }; // partial value from storage

const settings = { ...defaults, ...loaded };
// { theme: 'dark', fontSize: 16 }
```

## 91: Why does the storage event handler only call loadState?

The handler is written for the persister, not for React. It reads the new value, runs your `onLoadState` callback, and returns nothing to the caller. The React state is your job, so pass a callback that updates it. The hooks do not do that for you.

## 92: How does maxAge behave when the client clock is wrong?

The timestamp comes from the device clock when the value is saved. If the user moves the clock back, old data can look fresh. If the clock moves forward, data expires early. Use `maxAge` for convenience, not for security decisions.

## 93: What can go wrong when storage is blocked by the browser?

Some browsers throw when code reads `window.localStorage` in a blocked mode. The default options object reads it when the module loads, so an import can fail in that case. The hooks read it during render. Wrap the access in a try and fall back to `null` if you need to support those users.

```ts
function safeLocalStorage(): Storage | null {
  try {
    return window.localStorage;
  } catch {
    return null;
  }
}
```

## 94: How does TanStack Persist compare with the zustand persist middleware?

Zustand's `persist` middleware is built into the store, so the store saves itself. TanStack Persist is a separate object. Your code decides when to save and load, and the library does not know about your store. The zustand notes in this repo cover the store side.

## 95: How does TanStack Persist compare with redux-persist?

redux-persist connects to a Redux store and manages a rehydration step for you. TanStack Persist is smaller. It gives you a storage wrapper and two hooks, and you decide how the state moves in and out. Choose redux-persist when you already need its store integration.

## 96: Does TanStack Persist connect to TanStack Store or TanStack DB?

Not in the current source. The core code has no imports from either package. The repo description mentions stores and collections, so this is likely the goal, but the code only handles plain state. Treat that as a roadmap item, not as a feature.

## 97: Why does the repo description mention collections?

The description says "stores/state/collections". The current source only persists a single state value per key. Collections, such as TanStack DB collections, would need their own persisters and a way to save many records. Do not promise that to a team until the code exists.

## 98: What is the history of the package names?

The packages started in the TanStack/persister repo, with version 0.1.0 and the note that TanStack Persist was created. In May 2026, the repo was renamed to TanStack/persist, and the old URL now redirects. The npm packages still use the old names, and the older `@tanstack/persister` package came from the TanStack/pacer repo. Check the package names before you copy an install command.

## 99: Why do the docs show debounce examples?

Some docs pages were copied from the TanStack Pacer docs. The React adapter page shows `useDebouncedValue` imported from `@tanstack/react-persist`, but that hook is not in this repo's source. The quick start page also describes rate limiting and queuing. A candidate should say that these are copy mistakes, not persist features.

## 100: What is the state of the public docs site?

As of December 2026, `tanstack.com/persist` has no docs pages. The docs in the repo are a mix of "Coming soon" pages and generated reference pages. The reference pages list the classes and options, so they are the most reliable part of the docs. Verify behavior in the source when they disagree.

## 101: How were the reference pages made?

They look generated from the TypeScript doc comments. Each entry has a "Defined in" link to a source line, and the signatures match the exported types. Because they are generated, they can lag behind the code, and they can carry comments from other projects.

## 102: How is the code tested today?

The core package has tests for `StoragePersister` and for `compare`. The `StoragePersister` tests cover loading, a missing value, save errors, the callbacks, `buster`, `maxAge` and a custom serializer. The React package has no test folder, so the hooks and the storage event path are not covered.

## 103: How would you test the storage event path?

Use a DOM test environment such as jsdom or happy-dom. Create a `StorageEvent` with the same storage object that the persister uses, because the handler ignores events from other storage areas. Then dispatch it on `window`.

```ts
const storage = window.localStorage;
const seen: unknown[] = [];
const persister = new StoragePersister<{ count: number }>({
  key: "counter",
  storage,
  onLoadState: (state) => seen.push(state),
});

persister.subscribeToStorage();

// Another tab would have written this value already, so write it here first.
const newValue = JSON.stringify({ state: { count: 5 }, timestamp: Date.now() });
storage.setItem("counter", newValue);

window.dispatchEvent(
  new StorageEvent("storage", {
    key: "counter",
    newValue,
    storageArea: storage,
  }),
);
// seen now holds { count: 5 }
```

The handler reads the stored value with `loadState`, not the event's `newValue`, so the test must write the value to storage first.

## 104: Why does the handler compare storageArea with the options?

Several storages can share one origin, such as `localStorage` and `sessionStorage`. The handler wants to react only to the storage that this persister uses. Without the check, a write to `sessionStorage` with the same key would trigger a load.

## 105: What are the security risks of the deserializer?

`JSON.parse` does not run code, so it is safe in that sense. A custom deserializer that uses `eval` or `new Function` would be unsafe, because the stored text can be changed by other scripts. Do not add any code execution to the parse step.

## 106: Why should you validate loaded state?

Anything in `localStorage` can be edited by the user, by a browser extension, or by an old version of your app. A value with the right key can have the wrong shape. Check the fields and their types before the UI uses them, for example with a schema library such as Zod.

## 107: How would you handle a full storage with a fallback?

In `onSaveStateError`, save a smaller version of the state, such as only the latest items. You can also clear old entries from other keys. Tell the user when the data could not be saved, because a silent failure looks like data loss later.

## 108: What happens to a value without a timestamp?

The `maxAge` check passes when `timestamp` is missing or zero, because the code reads `!parsed.timestamp` as "not expired". A value written by hand or by an old tool never expires. Check for a timestamp in your own code if expiry matters.

## 109: How does the save cost grow with the state size?

Each save runs `JSON.stringify` on the full selected state, and the browser then copies the string into storage. A large state makes each save more expensive, even when only one field changed. Keep the selected state small, and split large data into separate keys.

## 110: Why does saveState catch all errors?

The write can fail for a full quota, a serializer error or a blocked storage. The library catches these so that a failed save does not stop the app. The catch is also why you need `onSaveStateError` to learn about failures.

## 111: Why does an expired value return undefined and not the default?

The library does not know your default in `loadState`, unless you use `defaultState` with `clearState(true)`. It returns `undefined` for "nothing usable". The hook then uses its own initial value. Keep the default in one place, so the hook and the persister agree.

## 112: Why does the hook omit storage from its options?

The hook chooses the storage from its name. `useLocalStorageState` uses `localStorage` and `useSessionStorageState` uses `sessionStorage`. Removing `storage` from the options type keeps that choice fixed. For a custom storage, use `StoragePersister` directly.

## 113: How do two tabs handle a write at the same time?

Both tabs write their own state, and the last write wins. The storage event tells each tab about the other tab's write after the fact, so there is no lock or merge. If the data needs merging, add a version or a timestamp to your own state and compare them on load.

## 114: How do you sync tabs without echo loops?

When a tab receives a new value, it sets its own state, and that state triggers a save. The save writes the same value back, and the other tabs get a storage event again. Avoid this by comparing the new value with the current one, or by using `replaceEqualDeep` before setting state, so an equal value does not cause another write.

## 115: How do you build a sync hook that is safe to use in many components?

Create one persister per key, and subscribe once per component. Unsubscribe in the cleanup. Pass a callback that compares the new value with the state before it sets anything. Use unique keys, so two components do not fight over one entry.

## 116: How would you persist a checkout draft that expires after 30 minutes?

Use `maxAge` set to 30 minutes, and `select` to keep only shipping details and the cart. Leave out payment data completely. Use `sessionStorage` if the draft should end with the tab. Pair the setup with a server-side check, since the client clock can be changed.

## 117: How would you reset user settings after a new release?

Change the `buster` string in the release. Old settings will be ignored, and the app will use its defaults. If the settings can be converted, use a deserializer to migrate them instead, as shown in the migration answer.

## 118: How does this work in a server-rendered app?

The server does not have storage, so the hooks render the initial value. The client loads the saved value in an effect after mount. Design the first render so that it looks right without the saved value. Test the page with JavaScript disabled to see what the server output shows.

## 119: Can you use TanStack Persist inside a web worker?

Workers do not have `window`, so the default storage is `null` and nothing is saved. Workers can use the same class, but you have to pass a storage object that works there. Storage APIs that run in workers, such as IndexedDB, need an async persister design.

## 120: Would you use TanStack Persist in production today?

It is at version 0.1.1, the README says v0, the docs are incomplete, and the install path needs checking. I would use it only for small, low-risk state, after I had tested the storage event path and the StrictMode behavior. For a production app that needs a stable API, I would choose a mature library with a published migration path, and keep the persister logic behind a small interface so it can be swapped.
