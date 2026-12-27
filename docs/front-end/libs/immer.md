# Immer Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about Immer: 50 easy, 50 moderate and 50 advanced. The answers target Immer 11 (the 11.2.x line at the time of writing), and they call out where the API changed from version 10.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Immer?](#1-what-is-immer)
- [2: Why would you want immutable state in the first place?](#2-why-would-you-want-immutable-state-in-the-first-place)
- [3: How do you update a nested object without mutating it, using only plain JavaScript?](#3-how-do-you-update-a-nested-object-without-mutating-it-using-only-plain-javascript)
- [4: What is the main function in Immer?](#4-what-is-the-main-function-in-immer)
- [5: How do you install Immer?](#5-how-do-you-install-immer)
- [6: How do you import produce in Immer 10 and later?](#6-how-do-you-import-produce-in-immer-10-and-later)
- [7: What does produce return when the recipe does not change anything?](#7-what-does-produce-return-when-the-recipe-does-not-change-anything)
- [8: What is a draft in Immer?](#8-what-is-a-draft-in-immer)
- [9: Can you return a new value from a recipe instead of changing the draft?](#9-can-you-return-a-new-value-from-a-recipe-instead-of-changing-the-draft)
- [10: How do you make a recipe return undefined as the new state?](#10-how-do-you-make-a-recipe-return-undefined-as-the-new-state)
- [11: What is structural sharing?](#11-what-is-structural-sharing)
- [12: Does produce deep clone the whole state?](#12-does-produce-deep-clone-the-whole-state)
- [13: Which kinds of values can Immer draft?](#13-which-kinds-of-values-can-immer-draft)
- [14: What does the isDraftable function do?](#14-what-does-the-isdraftable-function-do)
- [15: What does the isDraft function do?](#15-what-does-the-isdraft-function-do)
- [16: What is auto freezing in Immer?](#16-what-is-auto-freezing-in-immer)
- [17: How do you turn auto freezing off?](#17-how-do-you-turn-auto-freezing-off)
- [18: How do you add items to an array inside produce?](#18-how-do-you-add-items-to-an-array-inside-produce)
- [19: How do you remove an item from an array inside produce?](#19-how-do-you-remove-an-item-from-an-array-inside-produce)
- [20: How do you delete a property with Immer?](#20-how-do-you-delete-a-property-with-immer)
- [21: Can you use async code inside a recipe?](#21-can-you-use-async-code-inside-a-recipe)
- [22: What is the curried form of produce?](#22-what-is-the-curried-form-of-produce)
- [23: Can you pass an initial state to the curried produce?](#23-can-you-pass-an-initial-state-to-the-curried-produce)
- [24: How does Immer work with Redux?](#24-how-does-immer-work-with-redux)
- [25: How does Immer work with React state?](#25-how-does-immer-work-with-react-state)
- [26: What happens if you mutate the base state inside produce?](#26-what-happens-if-you-mutate-the-base-state-inside-produce)
- [27: What does the original function do?](#27-what-does-the-original-function-do)
- [28: What does the current function do?](#28-what-does-the-current-function-do)
- [29: What is the freeze function in Immer?](#29-what-is-the-freeze-function-in-immer)
- [30: What is the Draft type in TypeScript?](#30-what-is-the-draft-type-in-typescript)
- [31: What is the Immutable type in Immer?](#31-what-is-the-immutable-type-in-immer)
- [32: What is the difference between Draft and Immutable in TypeScript?](#32-what-is-the-difference-between-draft-and-immutable-in-typescript)
- [33: Why would you need castDraft?](#33-why-would-you-need-castdraft)
- [34: How do you use Map with Immer?](#34-how-do-you-use-map-with-immer)
- [35: How do you use Set with Immer?](#35-how-do-you-use-set-with-immer)
- [36: What happens if you use a Map inside produce without calling enableMapSet?](#36-what-happens-if-you-use-a-map-inside-produce-without-calling-enablemapset)
- [37: Why does Immer have plugins?](#37-why-does-immer-have-plugins)
- [38: What does enablePatches do?](#38-what-does-enablepatches-do)
- [39: What does produceWithPatches return?](#39-what-does-producewithpatches-return)
- [40: What is a patch in Immer?](#40-what-is-a-patch-in-immer)
- [41: What does applyPatches do?](#41-what-does-applypatches-do)
- [42: How do you use Immer for undo?](#42-how-do-you-use-immer-for-undo)
- [43: Does Immer work with classes?](#43-does-immer-work-with-classes)
- [44: Does Immer change how you read state?](#44-does-immer-change-how-you-read-state)
- [45: What happens if you keep a reference to a draft after produce ends?](#45-what-happens-if-you-keep-a-reference-to-a-draft-after-produce-ends)
- [46: Is Immer faster than copying with spread?](#46-is-immer-faster-than-copying-with-spread)
- [47: What is the Immer package size like?](#47-what-is-the-immer-package-size-like)
- [48: Which browsers does Immer support?](#48-which-browsers-does-immer-support)
- [49: Can Immer be used without React or Redux?](#49-can-immer-be-used-without-react-or-redux)
- [50: What is one common mistake beginners make with Immer?](#50-what-is-one-common-mistake-beginners-make-with-immer)

### Moderate Questions (51-100)

- [51: How do you update one object in an array of objects by its id?](#51-how-do-you-update-one-object-in-an-array-of-objects-by-its-id)
- [52: How do you insert an item at a given index with produce?](#52-how-do-you-insert-an-item-at-a-given-index-with-produce)
- [53: How do you use produce with the useState setter in React?](#53-how-do-you-use-produce-with-the-usestate-setter-in-react)
- [54: What is use-immer?](#54-what-is-use-immer)
- [55: How do you update a nested field that may not exist yet?](#55-how-do-you-update-a-nested-field-that-may-not-exist-yet)
- [56: How do you store Date values in state with Immer?](#56-how-do-you-store-date-values-in-state-with-immer)
- [57: How do you make a class instance work with Immer?](#57-how-do-you-make-a-class-instance-work-with-immer)
- [58: How do you structure a reducer that handles many action types with produce?](#58-how-do-you-structure-a-reducer-that-handles-many-action-types-with-produce)
- [59: How do you type a recipe for a discriminated union in TypeScript?](#59-how-do-you-type-a-recipe-for-a-discriminated-union-in-typescript)
- [60: How do you stop a recipe early?](#60-how-do-you-stop-a-recipe-early)
- [61: What happens when a recipe throws an error?](#61-what-happens-when-a-recipe-throws-an-error)
- [62: Can you call produce inside another produce recipe?](#62-can-you-call-produce-inside-another-produce-recipe)
- [63: How do you use Set drafts in TypeScript?](#63-how-do-you-use-set-drafts-in-typescript)
- [64: How do you update an object stored as a Map value?](#64-how-do-you-update-an-object-stored-as-a-map-value)
- [65: How do you test a reducer that uses produce?](#65-how-do-you-test-a-reducer-that-uses-produce)
- [66: How can produceWithPatches help you send only changes to a server?](#66-how-can-producewithpatches-help-you-send-only-changes-to-a-server)
- [67: What are the operations in a patch?](#67-what-are-the-operations-in-a-patch)
- [68: How do you filter an array inside produce?](#68-how-do-you-filter-an-array-inside-produce)
- [69: Can you sort an array inside produce?](#69-can-you-sort-an-array-inside-produce)
- [70: Why does produce return the same object when you assign a value?](#70-why-does-produce-return-the-same-object-when-you-assign-a-value)
- [71: How do you change a key whose name is in a variable?](#71-how-do-you-change-a-key-whose-name-is-in-a-variable)
- [72: How do you avoid extra re-renders in React when using Immer?](#72-how-do-you-avoid-extra-re-renders-in-react-when-using-immer)
- [73: Is it slow to call produce many times in a loop?](#73-is-it-slow-to-call-produce-many-times-in-a-loop)
- [74: How do you batch several updates from an async response?](#74-how-do-you-batch-several-updates-from-an-async-response)
- [75: How does Zustand relate to Immer?](#75-how-does-zustand-relate-to-immer)
- [76: How do you update a list of nested objects with a deep change?](#76-how-do-you-update-a-list-of-nested-objects-with-a-deep-change)
- [77: How do you write a helper that sets a value at a path given as an array?](#77-how-do-you-write-a-helper-that-sets-a-value-at-a-path-given-as-an-array)
- [78: What is the difference between produce and createDraft with finishDraft?](#78-what-is-the-difference-between-produce-and-createdraft-with-finishdraft)
- [79: Show a short example of createDraft and finishDraft.](#79-show-a-short-example-of-createdraft-and-finishdraft)
- [80: Should you use createDraft or produce in most code?](#80-should-you-use-createdraft-or-produce-in-most-code)
- [81: How do you use Immer in unit test fixtures?](#81-how-do-you-use-immer-in-unit-test-fixtures)
- [82: How do you update every item that matches a condition?](#82-how-do-you-update-every-item-that-matches-a-condition)
- [83: How do you merge two objects deeply inside produce?](#83-how-do-you-merge-two-objects-deeply-inside-produce)
- [84: How do you remove a key from a Map inside produce?](#84-how-do-you-remove-a-key-from-a-map-inside-produce)
- [85: How do you reset state to its initial value in a reducer?](#85-how-do-you-reset-state-to-its-initial-value-in-a-reducer)
- [86: How does Immer treat null and undefined values?](#86-how-does-immer-treat-null-and-undefined-values)
- [87: Can you assign a draft to another place in the state?](#87-can-you-assign-a-draft-to-another-place-in-the-state)
- [88: What does the error "Cannot assign to read only property" usually mean with Immer?](#88-what-does-the-error-cannot-assign-to-read-only-property-usually-mean-with-immer)
- [89: What does the error "Cannot perform get on a proxy that has been revoked" mean?](#89-what-does-the-error-cannot-perform-get-on-a-proxy-that-has-been-revoked-mean)
- [90: How do you write a generic update helper in TypeScript?](#90-how-do-you-write-a-generic-update-helper-in-typescript)
- [91: Why do you get a TypeScript error when you assign to a readonly field?](#91-why-do-you-get-a-typescript-error-when-you-assign-to-a-readonly-field)
- [92: How do you use Immer with a Redux Toolkit slice?](#92-how-do-you-use-immer-with-a-redux-toolkit-slice)
- [93: What is the difference between returning a value and changing the draft?](#93-what-is-the-difference-between-returning-a-value-and-changing-the-draft)
- [94: What does Immer do when you assign a value that contains drafts from another produce call?](#94-what-does-immer-do-when-you-assign-a-value-that-contains-drafts-from-another-produce-call)
- [95: What does current do when you need a snapshot to log?](#95-what-does-current-do-when-you-need-a-snapshot-to-log)
- [96: How do you handle a list of ids that map to objects in a normalized state?](#96-how-do-you-handle-a-list-of-ids-that-map-to-objects-in-a-normalized-state)
- [97: How do you make a recipe readable when it gets long?](#97-how-do-you-make-a-recipe-readable-when-it-gets-long)
- [98: Can Immer handle very large arrays?](#98-can-immer-handle-very-large-arrays)
- [99: How do you decide the type of a recipe parameter when it is optional?](#99-how-do-you-decide-the-type-of-a-recipe-parameter-when-it-is-optional)
- [100: What changes do you need when you upgrade from Immer 9 to Immer 10 or later?](#100-what-changes-do-you-need-when-you-upgrade-from-immer-9-to-immer-10-or-later)

### Advanced Questions (101-150)

- [101: How does a draft work internally?](#101-how-does-a-draft-work-internally)
- [102: What is copy-on-write in Immer?](#102-what-is-copy-on-write-in-immer)
- [103: What happens during finalization?](#103-what-happens-during-finalization)
- [104: What did the Immer 11.0 release change in finalization?](#104-what-did-the-immer-110-release-change-in-finalization)
- [105: Why does Immer revoke proxies after produce ends?](#105-why-does-immer-revoke-proxies-after-produce-ends)
- [106: How much does reading a deep path in a draft cost?](#106-how-much-does-reading-a-deep-path-in-a-draft-cost)
- [107: Why is it better to read from the base state for read-only work inside a large recipe?](#107-why-is-it-better-to-read-from-the-base-state-for-read-only-work-inside-a-large-recipe)
- [108: How does structural sharing interact with memoized selectors?](#108-how-does-structural-sharing-interact-with-memoized-selectors)
- [109: What are the trade-offs of auto freezing?](#109-what-are-the-trade-offs-of-auto-freezing)
- [110: Why might you turn off auto freezing in a hot path?](#110-why-might-you-turn-off-auto-freezing-in-a-hot-path)
- [111: How does immerable interact with class prototypes?](#111-how-does-immerable-interact-with-class-prototypes)
- [112: Does Immer support cyclic object graphs?](#112-does-immer-support-cyclic-object-graphs)
- [113: Can produce take a frozen base object?](#113-can-produce-take-a-frozen-base-object)
- [114: How are inverse patches built?](#114-how-are-inverse-patches-built)
- [115: Why does the order of patches matter when you replay them on an array?](#115-why-does-the-order-of-patches-matter-when-you-replay-them-on-an-array)
- [116: How do you send only some patches to the server?](#116-how-do-you-send-only-some-patches-to-the-server)
- [117: What security risks come with applying patches from a client?](#117-what-security-risks-come-with-applying-patches-from-a-client)
- [118: Can you pass drafts to a Web Worker?](#118-can-you-pass-drafts-to-a-web-worker)
- [119: Does Immer work with server-side rendering?](#119-does-immer-work-with-server-side-rendering)
- [120: How does Immer fit with React concurrent rendering?](#120-how-does-immer-fit-with-react-concurrent-rendering)
- [121: How does Immer compare to Immutable.js?](#121-how-does-immer-compare-to-immutablejs)
- [122: Why would a team choose plain objects instead of persistent structures?](#122-why-would-a-team-choose-plain-objects-instead-of-persistent-structures)
- [123: What does the enableArrayMethods plugin do?](#123-what-does-the-enablearraymethods-plugin-do)
- [124: What did the Immer 11.2.14 fix change, and what should you watch for?](#124-what-did-the-immer-11214-fix-change-and-what-should-you-watch-for)
- [125: When should you write manual copies instead of using produce in a hot loop?](#125-when-should-you-write-manual-copies-instead-of-using-produce-in-a-hot-loop)
- [126: How do you profile Immer-heavy code?](#126-how-do-you-profile-immer-heavy-code)
- [127: What is the memory cost of keeping old states?](#127-what-is-the-memory-cost-of-keeping-old-states)
- [128: How would you use Immer patches for real-time collaboration?](#128-how-would-you-use-immer-patches-for-real-time-collaboration)
- [129: How would you build optimistic updates with rollback?](#129-how-would-you-build-optimistic-updates-with-rollback)
- [130: How would you build undo and redo with branches?](#130-how-would-you-build-undo-and-redo-with-branches)
- [131: How would you handle a large virtualized list with frequent updates?](#131-how-would-you-handle-a-large-virtualized-list-with-frequent-updates)
- [132: How would you detect accidental mutations in a Redux app that uses Immer?](#132-how-would-you-detect-accidental-mutations-in-a-redux-app-that-uses-immer)
- [133: What happens to object key order after deletes and re-adds?](#133-what-happens-to-object-key-order-after-deletes-and-re-adds)
- [134: How do getters on state objects behave with Immer?](#134-how-do-getters-on-state-objects-behave-with-immer)
- [135: How do frozen values from other libraries behave inside state?](#135-how-do-frozen-values-from-other-libraries-behave-inside-state)
- [136: Is Immer compatible with TypeScript's strict null checks?](#136-is-immer-compatible-with-typescripts-strict-null-checks)
- [137: What TypeScript issues come up with recursive types?](#137-what-typescript-issues-come-up-with-recursive-types)
- [138: How do you type a curried produce function?](#138-how-do-you-type-a-curried-produce-function)
- [139: Why might two copies of Immer in one app break isDraft checks?](#139-why-might-two-copies-of-immer-in-one-app-break-isdraft-checks)
- [140: How do you migrate code that used enableAllPlugins to explicit plugins?](#140-how-do-you-migrate-code-that-used-enableallplugins-to-explicit-plugins)
- [141: How would you decide between a deep state tree and a normalized one when using Immer?](#141-how-would-you-decide-between-a-deep-state-tree-and-a-normalized-one-when-using-immer)
- [142: How would you test that a reducer never mutates its input?](#142-how-would-you-test-that-a-reducer-never-mutates-its-input)
- [143: How would you check that Immer's output matches a manual update?](#143-how-would-you-check-that-immers-output-matches-a-manual-update)
- [144: How do you handle a change that Immer does not track, such as a write to a non-draftable object?](#144-how-do-you-handle-a-change-that-immer-does-not-track-such-as-a-write-to-a-non-draftable-object)
- [145: Why can changes to the draft not appear in the result?](#145-why-can-changes-to-the-draft-not-appear-in-the-result)
- [146: What kinds of bugs come from holding on to a draft in an async callback?](#146-what-kinds-of-bugs-come-from-holding-on-to-a-draft-in-an-async-callback)
- [147: How do you structure an app so Immer state stays easy to reason about?](#147-how-do-you-structure-an-app-so-immer-state-stays-easy-to-reason-about)
- [148: How do you guard against prototype pollution when you write keys from user input?](#148-how-do-you-guard-against-prototype-pollution-when-you-write-keys-from-user-input)
- [149: How would you choose between Immer, plain spread and Immutable.js for a new project?](#149-how-would-you-choose-between-immer-plain-spread-and-immutablejs-for-a-new-project)
- [150: Walk through how you would debug a slow update in an Immer-based app.](#150-walk-through-how-you-would-debug-a-slow-update-in-an-immer-based-app)

---

# Easy Questions (1-50)

## 1: What is Immer?

Immer is a small JavaScript library for working with immutable state. You write code that looks like normal mutation, such as `draft.count += 1`, and Immer turns those changes into a new object without touching the original. It is most often used for reducers, React state and any other place where you want to avoid changing objects in place.

## 2: Why would you want immutable state in the first place?

When state never changes in place, it is easy to see when something changed. You can compare references with `===`, React and other libraries can skip work when nothing changed, and undo or history features are simpler. Mutating shared objects by accident is also a common source of bugs that are hard to trace.

## 3: How do you update a nested object without mutating it, using only plain JavaScript?

You copy every level of the path you change with the spread operator:

```javascript
const state = { user: { name: "Ana", address: { city: "Tbilisi" } } };

const next = {
  ...state,
  user: {
    ...state.user,
    address: { ...state.user.address, city: "Batumi" },
  },
};
```

This works, but it gets long and easy to get wrong as the nesting grows. Immer exists to remove that boilerplate.

## 4: What is the main function in Immer?

The main function is `produce`. It takes a base state and a recipe function. The recipe receives a draft, which is a proxy of the base state. Any change you make to the draft is recorded, and `produce` returns a new state with those changes applied.

```javascript
import { produce } from "immer";

const base = { count: 0, items: [] };

const next = produce(base, (draft) => {
  draft.count += 1;
  draft.items.push("first");
});

console.log(base.count); // 0
console.log(next.count); // 1
```

## 5: How do you install Immer?

Install it from npm with `npm install immer`. It ships with its own type definitions, so there is no separate `@types` package to add for TypeScript.

## 6: How do you import produce in Immer 10 and later?

Use a named import. Immer 10 removed the default export, so `import produce from "immer"` no longer works.

```javascript
import { produce } from "immer";
```

## 7: What does produce return when the recipe does not change anything?

It returns the original base object, the same reference. Immer only creates a new object when something actually changed. You can rely on this when you check whether state changed with `===`.

```javascript
import { produce } from "immer";

const base = { a: 1 };
const next = produce(base, (draft) => {
  draft.a = 1; // same value, so nothing changes
});

console.log(next === base); // true
```

## 8: What is a draft in Immer?

A draft is a stand-in for your state that you can change freely inside the recipe. Immer tracks every write to it. You never change the base state directly, and the draft only exists while the recipe is running.

## 9: Can you return a new value from a recipe instead of changing the draft?

Yes. If the recipe returns a value, Immer uses that value as the next state. You must not also modify the draft in the same recipe, because Immer cannot know which result you want, and it throws an error.

```javascript
import { produce } from "immer";

const next = produce({ count: 1 }, () => {
  return { count: 100 };
});

console.log(next); // { count: 100 }
```

## 10: How do you make a recipe return undefined as the new state?

Return the `nothing` export from Immer. A plain `return undefined` means "use the draft", so it does not set the state to `undefined`.

```javascript
import { produce, nothing } from "immer";

const next = produce({ id: 7 }, () => nothing);

console.log(next); // undefined
```

## 11: What is structural sharing?

Structural sharing means that the new state reuses the parts of the old state that did not change. If you update only `user.name`, the new object has a new `user` object, but other branches like `settings` are the same references as before. This keeps updates cheap in memory and makes change detection fast.

## 12: Does produce deep clone the whole state?

No. Immer copies only the objects along the paths you changed. Everything else is shared with the base state. This is why `produce` is fast even for large state trees.

## 13: Which kinds of values can Immer draft?

By default, Immer drafts plain objects, arrays, and objects created with `Object.create(null)`. It also drafts `Map` and `Set` after you call `enableMapSet()`. Other values, such as class instances, `Date` objects or typed arrays, are not drafted, so you need to replace them with new values.

## 14: What does the isDraftable function do?

`isDraftable(value)` returns `true` when Immer can create a draft from the value. It is useful when you write helpers that handle mixed data, because you can check first and decide what to do with values Immer cannot draft.

## 15: What does the isDraft function do?

`isDraft(value)` returns `true` when the value is a draft created by Immer. You will use it mostly in debugging or in helper functions that accept either a draft or a plain object.

## 16: What is auto freezing in Immer?

Auto freezing means that Immer calls `Object.freeze` on the new state it produces, so accidental mutations of that state throw an error in strict mode. Immer enables this by default, so bugs where code changes state outside of `produce` show up early.

## 17: How do you turn auto freezing off?

Call `setAutoFreeze(false)` once at startup. You can turn it back on with `setAutoFreeze(true)`. Many teams keep it on in development and tests, and only turn it off when they have a measured performance problem.

```javascript
import { setAutoFreeze } from "immer";

setAutoFreeze(false);
```

## 18: How do you add items to an array inside produce?

Use the normal array methods on the draft, such as `push`, `splice`, or index assignment. The draft behaves like an array, so you do not need `concat` or spread.

```javascript
import { produce } from "immer";

const next = produce({ todos: ["write"] }, (draft) => {
  draft.todos.push("test");
});

console.log(next.todos); // ["write", "test"]
```

## 19: How do you remove an item from an array inside produce?

Use `splice` on the draft, or use `filter` and assign the result. Both work because Immer tracks the changes.

```javascript
import { produce } from "immer";

const next = produce({ todos: ["a", "b", "c"] }, (draft) => {
  const index = draft.todos.indexOf("b");
  if (index !== -1) draft.todos.splice(index, 1);
});

console.log(next.todos); // ["a", "c"]
```

## 20: How do you delete a property with Immer?

Use the `delete` operator on the draft. Immer records the removal and the new object will not have that key.

```javascript
import { produce } from "immer";

const next = produce({ name: "Ana", draft: true }, (draft) => {
  delete draft.draft;
});

console.log(next); // { name: "Ana" }
```

## 21: Can you use async code inside a recipe?

No. The recipe must be synchronous. Immer needs the draft to be complete when `produce` returns. Do any async work before or after `produce`, then apply the result in a separate call.

## 22: What is the curried form of produce?

If you call `produce` with only a recipe, it returns a new function that takes the base state. This is handy when you want a reusable update function, for example in a `map` call or as a reducer.

```javascript
import { produce } from "immer";

const rename = produce((draft, name) => {
  draft.name = name;
});

const next = rename({ name: "Ana" }, "Nino");
console.log(next.name); // "Nino"
```

## 23: Can you pass an initial state to the curried produce?

Yes. If you call `produce(recipe, initialState)`, the returned function uses `initialState` when it is called with no base value. This is useful for reducers that start with `undefined` state.

```javascript
import { produce } from "immer";

const reducer = produce(
  (draft, action) => {
    if (action.type === "inc") draft.count += 1;
  },
  { count: 0 },
);

console.log(reducer(undefined, { type: "inc" })); // { count: 1 }
```

## 24: How does Immer work with Redux?

Redux Toolkit uses Immer inside `createSlice` and `createReducer`, so reducers can mutate the state argument directly. Immer produces the new state behind the scenes. If you write reducers by hand with plain Redux, you can wrap the reducer body in `produce` yourself.

## 25: How does Immer work with React state?

Immer is not tied to React, but it fits well with `useState` and `useReducer`. You can write the setter as `setState(produce((draft) => { ... }))`, and React gets a new object reference when something changed. React then re-renders as usual.

## 26: What happens if you mutate the base state inside produce?

You should not do it. The recipe works on the draft, so changing the base object directly skips Immer's tracking. The change can show up in the result or not, and it is a common source of confusing bugs. Always change the draft.

## 27: What does the original function do?

`original(draft)` returns the base object that the draft was created from. It only works on drafts. It is useful when you need to compare the current draft with its starting value inside a recipe.

## 28: What does the current function do?

`current(draft)` returns a snapshot of the draft as it is at that moment, including changes made so far. Unlike `original`, it reflects your edits. It is mostly used for logging or for passing a plain copy to code that should not see the draft.

## 29: What is the freeze function in Immer?

`freeze(value, deep)` freezes an object with `Object.freeze`. Pass `true` as the second argument to freeze nested objects too. Use it when you create plain state yourself and want it to stay read only, outside of `produce`.

## 30: What is the Draft type in TypeScript?

`Draft<T>` is the type of a draft for a value of type `T`. You use it to type the first argument of a recipe. Writable properties are kept, so the recipe can assign to them.

```typescript
import { produce, type Draft } from "immer";

interface Todo {
  title: string;
  done: boolean;
}

const toggle = (todos: Todo[], index: number) =>
  produce(todos, (draft: Draft<Todo[]>) => {
    draft[index].done = !draft[index].done;
  });
```

## 31: What is the Immutable type in Immer?

`Immutable<T>` is the reverse of `Draft<T>`. It describes a deeply read-only version of `T`. It is useful when you want the compiler to stop code from changing state that comes from outside.

## 32: What is the difference between Draft and Immutable in TypeScript?

`Draft<T>` removes `readonly` so you can write inside a recipe. `Immutable<T>` adds `readonly` at every level so you can only read. Use `Draft` inside recipes and `Immutable` for function signatures that should not change their input.

## 33: Why would you need castDraft?

Sometimes a type from another library is readonly, and the recipe needs to write to it. `castDraft(value)` tells TypeScript to treat the value as a draft type. It does not change the runtime behavior, so use it only when you know the write is safe.

## 34: How do you use Map with Immer?

Call `enableMapSet()` once at startup. After that, you can call `set`, `delete`, and `clear` on a Map draft, and Immer will produce a new Map.

```javascript
import { produce, enableMapSet } from "immer";

enableMapSet();

const base = new Map([["a", 1]]);
const next = produce(base, (draft) => {
  draft.set("b", 2);
});

console.log(next.get("b")); // 2
```

## 35: How do you use Set with Immer?

Call `enableMapSet()` at startup, the same as for Map. Then you can call `add` and `delete` on a Set draft inside the recipe.

```javascript
import { produce, enableMapSet } from "immer";

enableMapSet();

const next = produce(new Set(["a"]), (draft) => {
  draft.add("b");
});

console.log([...next]); // ["a", "b"]
```

## 36: What happens if you use a Map inside produce without calling enableMapSet?

Immer throws an error that tells you to enable the Map and Set plugin. The error appears when the draft is created, so it is easy to spot in development. You only need to call `enableMapSet()` once in the app's entry file.

## 37: Why does Immer have plugins?

Immer keeps its core small. Features that not every app needs, like Map and Set support or patches, are loaded only when you enable them. This keeps the default bundle size down for apps that only use plain objects and arrays.

## 38: What does enablePatches do?

`enablePatches()` turns on the patch feature. You need it before you use `produceWithPatches` or `applyPatches`. Patches describe the changes as a list of operations, which is useful for undo, sync and network updates.

## 39: What does produceWithPatches return?

It returns an array with three items: the next state, a list of forward patches, and a list of inverse patches. You must call `enablePatches()` first.

```javascript
import { produce, produceWithPatches, enablePatches } from "immer";

enablePatches();

const [next, patches, inversePatches] = produceWithPatches(
  { count: 0 },
  (draft) => {
    draft.count = 5;
  },
);

console.log(patches); // [{ op: "replace", path: ["count"], value: 5 }]
```

## 40: What is a patch in Immer?

A patch is an object with three parts: `op`, `path`, and `value` (for `add` and `replace`). The `path` is an array of keys that leads to the changed value. Patches are plain data, so you can send them over the network or store them.

## 41: What does applyPatches do?

`applyPatches(base, patches)` takes a base state and a list of patches and returns the new state. It is the way to replay changes that were recorded earlier, for example on another client.

## 42: How do you use Immer for undo?

Record the inverse patches from `produceWithPatches` in a stack. When the user presses undo, call `applyPatches` with the last inverse patch list. This is a common pattern for editors and form tools.

## 43: Does Immer work with classes?

Class instances are not drafted by default, so changes to their fields inside a recipe do not work as expected. The usual fix is to keep state as plain objects, and to build class instances outside the state when you need them.

## 44: Does Immer change how you read state?

No. Reading state works the same as before. You read from the draft inside the recipe, and you read from the returned state outside of it. The only new rule is that you must not hold onto a draft after the recipe finishes.

## 45: What happens if you keep a reference to a draft after produce ends?

The draft is revoked when the recipe finishes, so reading or writing it later throws an error. Copy the values you need inside the recipe, or return a new value from it.

## 46: Is Immer faster than copying with spread?

For small updates the two are close, and for very small state the spread version may be simpler. Immer is more useful as the nesting grows, because you do not write each copy by hand. Structural sharing keeps the cost of unchanged branches low in both cases.

## 47: What is the Immer package size like?

Immer is small, around a few kilobytes when minified and compressed. The core stays small because plugins such as Map and Set support are loaded only when you enable them.

## 48: Which browsers does Immer support?

Immer uses Proxies, so it supports all modern browsers and Node.js versions that have Proxy support. Check the Immer documentation for the current minimum versions, because they change between major releases.

## 49: Can Immer be used without React or Redux?

Yes. `produce` is a plain function. You can use it in any JavaScript code that needs to update objects without mutating them, such as a utility module, a server handler or a test helper.

## 50: What is one common mistake beginners make with Immer?

A common mistake is to change the draft and also return a new object from the same recipe. Immer throws an error for that. Pick one: either change the draft, or return a new value.

# Moderate Questions (51-100)

## 51: How do you update one object in an array of objects by its id?

Find the item on the draft and change it. Because `find` returns the draft proxy for that item, assigning to its fields records the change.

```javascript
import { produce } from "immer";

const state = {
  todos: [
    { id: 1, done: false },
    { id: 2, done: false },
  ],
};

const next = produce(state, (draft) => {
  const todo = draft.todos.find((t) => t.id === 2);
  if (todo) todo.done = true;
});

console.log(next.todos[1].done); // true
console.log(next.todos[0] === state.todos[0]); // true, the untouched item is shared
```

## 52: How do you insert an item at a given index with produce?

Use `splice` on the draft array. The first argument is the index, the second is the number of items to delete (0 here), and the rest are the items to insert.

```javascript
import { produce } from "immer";

const next = produce({ list: ["a", "c"] }, (draft) => {
  draft.list.splice(1, 0, "b");
});

console.log(next.list); // ["a", "b", "c"]
```

## 53: How do you use produce with the useState setter in React?

Pass a function to the setter and wrap the body in `produce`. The setter receives the latest state, so you do not need to read it from the closure.

```javascript
import { useState } from "react";
import { produce } from "immer";

function Counter() {
  const [state, setState] = useState({ count: 0, history: [] });

  function increment() {
    setState((prev) =>
      produce(prev, (draft) => {
        draft.count += 1;
        draft.history.push(draft.count);
      }),
    );
  }

  return <button onClick={increment}>{state.count}</button>;
}
```

## 54: What is use-immer?

`use-immer` is a community package that gives you a `useImmer` hook. It works like `useState`, but the setter takes a recipe. It is a thin wrapper, so you can also write the same thing with `useState` and `produce` directly. It is not part of Immer itself.

## 55: How do you update a nested field that may not exist yet?

Create the missing object on the draft first, then write to it. Immer lets you assign new plain objects, so you can build the branch in one step.

```javascript
import { produce } from "immer";

const next = produce({ profile: undefined }, (draft) => {
  draft.profile ??= {};
  draft.profile.email = "ana@example.com";
});

console.log(next.profile.email); // "ana@example.com"
```

## 56: How do you store Date values in state with Immer?

`Date` objects are not draftable, so you cannot change their internal time in a recipe. Replace the whole value instead of calling `setTime` on it. Alternatively, store the timestamp as a number or an ISO string, which is also easier to serialize.

```javascript
import { produce } from "immer";

const next = produce({ due: new Date("2026-01-01") }, (draft) => {
  draft.due = new Date("2026-02-01");
});
```

## 57: How do you make a class instance work with Immer?

Mark the class as draftable with the `immerable` symbol. Add `[immerable] = true` as a class field, and Immer will create drafts of its instances. Without it, Immer treats instances as plain values.

```javascript
import { produce, immerable } from "immer";

class Point {
  [immerable] = true;

  constructor(x, y) {
    this.x = x;
    this.y = y;
  }
}

const base = { origin: new Point(0, 0) };
const next = produce(base, (draft) => {
  draft.origin.x = 5;
});

console.log(next.origin instanceof Point); // true
```

## 58: How do you structure a reducer that handles many action types with produce?

Wrap the whole reducer in one `produce` call, and use a `switch` or a lookup table inside the recipe. You can also write a separate recipe per case and call each one from the switch. Keep the recipe short and move the logic for big cases into helper functions that take the draft.

## 59: How do you type a recipe for a discriminated union in TypeScript?

Narrow on the discriminant inside the recipe. The draft keeps the union shape, so the `switch` works the same as it does with plain values.

```typescript
import { produce, type Draft } from "immer";

type Action = { type: "rename"; name: string } | { type: "clear" };

interface State {
  name: string;
}

function reducer(state: State, action: Action): State {
  return produce(state, (draft: Draft<State>) => {
    switch (action.type) {
      case "rename":
        draft.name = action.name;
        break;
      case "clear":
        draft.name = "";
        break;
    }
  });
}
```

## 60: How do you stop a recipe early?

Use a plain `return` to leave the recipe function. Changes made before the `return` are kept, because the draft is still used for the result. If you want to keep the state exactly as it was, return before making any changes.

## 61: What happens when a recipe throws an error?

The error bubbles out of `produce`, and no new state is returned. The base state is not changed, because Immer never writes to it. You can catch the error around the `produce` call, the same as any other function call.

## 62: Can you call produce inside another produce recipe?

Yes, but it is rarely needed. A nested call works on the draft you pass to it. The usual pattern is to call a helper function with the draft, and let the outer `produce` handle all of the changes at once.

## 63: How do you use Set drafts in TypeScript?

Type the draft with `Draft<T>` as usual. Methods such as `add` and `delete` are available on the draft, and Immer produces a new Set when the recipe ends. You still need `enableMapSet()` at startup.

```typescript
import { produce, enableMapSet, type Draft } from "immer";

enableMapSet();

const tags = new Set<string>(["a"]);

const next = produce(tags, (draft: Draft<Set<string>>) => {
  draft.add("b");
});
```

## 64: How do you update an object stored as a Map value?

Get the value from the Map draft and change it. Because `get` returns a draft for object values, you can write to its fields directly.

```javascript
import { produce, enableMapSet } from "immer";

enableMapSet();

const base = new Map([["ana", { score: 1 }]]);

const next = produce(base, (draft) => {
  draft.get("ana").score += 10;
});

console.log(next.get("ana").score); // 11
```

## 65: How do you test a reducer that uses produce?

Call the reducer with a known state and an action, then check the returned value. Check that the base object was not changed, which proves the reducer did not mutate its input. Freezing the input in the test makes a mutation throw.

```javascript
import { test, expect } from "vitest";
import { produce } from "immer";

const reducer = produce((draft, action) => {
  if (action.type === "inc") draft.count += 1;
});

test("increments without mutating the input", () => {
  const input = Object.freeze({ count: 0 });
  const output = reducer(input, { type: "inc" });
  expect(output.count).toBe(1);
  expect(input.count).toBe(0);
});
```

## 66: How can produceWithPatches help you send only changes to a server?

Send the patches instead of the full state. The server applies them to its copy with `applyPatches`. This keeps requests small when the state is large, but the server and client must agree on the base version, or the paths will point at the wrong data.

## 67: What are the operations in a patch?

Immer patches use three operations: `add`, `remove`, and `replace`. `add` inserts a key or an array index, `remove` deletes one, and `replace` sets an existing value. Each patch has an `op`, a `path` array, and a `value` when the operation needs one.

## 68: How do you filter an array inside produce?

Assign the filtered result to the array property. The filtered array holds drafts for the kept items, and Immer finalizes them correctly.

```javascript
import { produce } from "immer";

const next = produce({ items: [{ done: true }, { done: false }] }, (draft) => {
  draft.items = draft.items.filter((item) => !item.done);
});

console.log(next.items.length); // 1
```

## 69: Can you sort an array inside produce?

Yes. Call `sort` on the draft array. Immer records the moved items, so the result is in the new order. Sorting a large array creates many changes, so consider sorting a copy and assigning it once if the array is big.

```javascript
import { produce } from "immer";

const next = produce({ nums: [3, 1, 2] }, (draft) => {
  draft.nums.sort((a, b) => a - b);
});

console.log(next.nums); // [1, 2, 3]
```

## 70: Why does produce return the same object when you assign a value?

Immer compares the new value with the old one. If they are the same, there is no change, so Immer keeps the base object. This is the reason `===` checks work well with Immer.

## 71: How do you change a key whose name is in a variable?

Use bracket notation on the draft, the same as on a plain object.

```javascript
import { produce } from "immer";

function setField(state, field, value) {
  return produce(state, (draft) => {
    draft[field] = value;
  });
}

console.log(setField({ a: 1 }, "b", 2)); // { a: 1, b: 2 }
```

## 72: How do you avoid extra re-renders in React when using Immer?

Immer keeps unchanged branches as the same references, so `React.memo` and selectors can skip work. Put state in smaller pieces, select only the slice a component uses, and memoize the selector. Do not create new objects in the render path just to read state.

## 73: Is it slow to call produce many times in a loop?

Each call creates a root draft and tracks changes, so many small calls cost more than one call. Put the loop inside one recipe. Immer then creates the copies once for all changes.

```javascript
import { produce } from "immer";

// Slower: one produce per item
// items.forEach((id) => { state = produce(state, (d) => { d.done[id] = true; }); });

// Faster: one produce for all items
const next = produce({ done: {} }, (draft) => {
  for (const id of [1, 2, 3]) {
    draft.done[id] = true;
  }
});
```

## 74: How do you batch several updates from an async response?

Fetch the data first, outside of `produce`, then apply the whole response in one recipe. Never call `await` inside the recipe, because the recipe must finish synchronously.

## 75: How does Zustand relate to Immer?

Zustand has an Immer middleware, so `set` can take a recipe that mutates the draft. The idea is the same as Redux Toolkit: you write changes in place and get immutable updates. Check the Zustand docs for the import path in your version.

## 76: How do you update a list of nested objects with a deep change?

Walk the path on the draft, and change the last field. Immer copies each level that changed, so only the path to the changed field is new.

```javascript
import { produce } from "immer";

const state = {
  board: { columns: [{ cards: [{ title: "A" }] }] },
};

const next = produce(state, (draft) => {
  draft.board.columns[0].cards[0].title = "B";
});

console.log(next.board.columns[0].cards[0].title); // "B"
console.log(next.board.columns[0] !== state.board.columns[0]); // true
```

## 77: How do you write a helper that sets a value at a path given as an array?

Walk the path on the draft, creating objects where needed, then assign the value at the last key. Pass the helper a draft from `produce`.

```javascript
import { produce } from "immer";

function setAt(draft, path, value) {
  let node = draft;
  for (const key of path.slice(0, -1)) {
    node[key] ??= {};
    node = node[key];
  }
  node[path[path.length - 1]] = value;
}

const next = produce({}, (draft) => {
  setAt(draft, ["settings", "theme"], "dark");
});

console.log(next.settings.theme); // "dark"
```

## 78: What is the difference between produce and createDraft with finishDraft?

`produce` runs your recipe and returns the result in one call. `createDraft(base)` returns a draft you control by hand, and `finishDraft(draft)` returns the new state. Use the manual pair when the changes come from several steps that you cannot put in one function.

## 79: Show a short example of createDraft and finishDraft.

```javascript
import { createDraft, finishDraft } from "immer";

const draft = createDraft({ count: 0 });
draft.count += 1;
draft.count += 1;

const next = finishDraft(draft);
console.log(next.count); // 2
```

## 80: Should you use createDraft or produce in most code?

Use `produce` most of the time. It is simpler and it cleans up the draft for you, even when the recipe throws. Use `createDraft` only when the lifetime of the changes does not match one function call.

## 81: How do you use Immer in unit test fixtures?

Build the base fixture once, then use `produce` to make variants for each test. This keeps the shared fixture unchanged, so one test cannot break another.

```javascript
import { produce } from "immer";

const baseUser = { id: 1, name: "Ana", roles: ["user"] };

const admin = produce(baseUser, (draft) => {
  draft.roles.push("admin");
});

console.log(baseUser.roles); // ["user"]
console.log(admin.roles); // ["user", "admin"]
```

## 82: How do you update every item that matches a condition?

Loop over the draft array and change the matching items. Using `forEach` or a `for...of` loop works, because each item in the loop is a draft.

```javascript
import { produce } from "immer";

const next = produce({ tasks: [{ late: true }, { late: false }] }, (draft) => {
  for (const task of draft.tasks) {
    if (task.late) task.priority = "high";
  }
});

console.log(next.tasks[0].priority); // "high"
```

## 83: How do you merge two objects deeply inside produce?

Write a small recursive helper that walks the source object and assigns each key to the draft. Immer does not ship a deep merge. For simple cases, `Object.assign` on the draft does a shallow merge.

## 84: How do you remove a key from a Map inside produce?

Call `delete` on the Map draft with the key. This requires `enableMapSet()` at startup.

```javascript
import { produce, enableMapSet } from "immer";

enableMapSet();

const next = produce(
  new Map([
    ["a", 1],
    ["b", 2],
  ]),
  (draft) => {
    draft.delete("a");
  },
);

console.log([...next.keys()]); // ["b"]
```

## 85: How do you reset state to its initial value in a reducer?

Return the initial state from the recipe. Returning a new value is allowed as long as you do not also change the draft in that recipe.

```javascript
import { produce } from "immer";

const initialState = { count: 0 };

const reducer = produce((draft, action) => {
  if (action.type === "reset") return initialState;
  draft.count += action.amount;
});
```

## 86: How does Immer treat null and undefined values?

They are not draftable, so they behave like any other plain value. Assigning `null` or `undefined` to a field replaces the old value. Use `undefined` to model a missing value, and check for it with `??` or `!== undefined` in your code.

## 87: Can you assign a draft to another place in the state?

Yes. Immer resolves the draft to its final value when `produce` ends, so moving an object from one place to another works. Be careful that you do not create two places pointing at the same object in a way that confuses your own logic.

## 88: What does the error "Cannot assign to read only property" usually mean with Immer?

Code outside `produce` changed a frozen object. Immer freezes the state it returns, so direct writes to that state throw in strict mode. Move the write into a recipe, or create a copy with `produce` first.

## 89: What does the error "Cannot perform get on a proxy that has been revoked" mean?

You are using a draft after its recipe finished. Immer revokes drafts when `produce` ends. This often happens when a draft is saved in a variable or passed to a callback that runs later. Copy the values you need inside the recipe.

## 90: How do you write a generic update helper in TypeScript?

Type the helper with a generic and `Draft<T>`, and pass the recipe through. Keep the return type as `T`.

```typescript
import { produce, type Draft } from "immer";

function update<T>(state: T, recipe: (draft: Draft<T>) => void): T {
  return produce(state, recipe);
}

interface Settings {
  theme: string;
  fontSize: number;
}

const settings: Settings = { theme: "light", fontSize: 14 };
const next = update(settings, (draft) => {
  draft.fontSize += 2;
});
```

## 91: Why do you get a TypeScript error when you assign to a readonly field?

The type of the base state has a `readonly` field, and `produce` uses the base type in the recipe. Use `Draft<T>` in the recipe signature, which removes `readonly` at every level, or fix the type so the field is not readonly.

## 92: How do you use Immer with a Redux Toolkit slice?

You do not call `produce` yourself. Write `createSlice` reducers that change `state` directly. Redux Toolkit wraps each reducer with Immer, so the result is a new state without extra code.

```javascript
import { createSlice } from "@reduxjs/toolkit";

const counterSlice = createSlice({
  name: "counter",
  initialState: { value: 0 },
  reducers: {
    increment(state) {
      state.value += 1;
    },
  },
});

export const { increment } = counterSlice.actions;
export default counterSlice.reducer;
```

## 93: What is the difference between returning a value and changing the draft?

Changing the draft lets Immer build the new state from your edits, and unchanged parts stay shared with the base. Returning a value replaces the whole state with that value. Use changes for most updates, and use a return value for resets or when you build the state from scratch.

## 94: What does Immer do when you assign a value that contains drafts from another produce call?

Avoid this. A draft from one call is revoked after that call ends, so the value you assign is unusable in a later call. Store plain values only. Copy the data with `current` if you must pass a snapshot between calls.

## 95: What does current do when you need a snapshot to log?

Pass the draft to `current` and log the result. It gives a plain object with the changes so far, so logging it will not show a proxy.

```javascript
import { produce, current } from "immer";

produce({ n: 1 }, (draft) => {
  draft.n = 2;
  console.log(current(draft)); // { n: 2 }
});
```

## 96: How do you handle a list of ids that map to objects in a normalized state?

Keep a map from id to object and a list of ids. Update the object in the map, and keep the list separate. Updates touch only one entry, and the other entries keep their references.

```javascript
import { produce } from "immer";

const state = {
  byId: { 1: { title: "A" }, 2: { title: "B" } },
  allIds: [1, 2],
};

const next = produce(state, (draft) => {
  draft.byId[2].title = "B2";
});

console.log(next.byId[1] === state.byId[1]); // true
```

## 97: How do you make a recipe readable when it gets long?

Move each step into a function that takes the draft, and call those functions from the recipe. Name them after the action they perform. This keeps the recipe short and lets you test each helper alone.

## 98: Can Immer handle very large arrays?

Yes. Immer copies the array once per `produce` call, and each changed item adds its own copy along the path. For thousands of items, keep the work in one recipe, and avoid many separate `produce` calls over the same array. If updates are frequent and target single items, consider a structure keyed by id.

## 99: How do you decide the type of a recipe parameter when it is optional?

Give the base state a type, and let TypeScript infer the draft type from the curried function or from the base. Write the recipe with an explicit `Draft<T>` only when inference fails, such as in a generic helper.

## 100: What changes do you need when you upgrade from Immer 9 to Immer 10 or later?

Switch to the named import `import { produce } from "immer"`, because the default export was removed. Remove calls to `enableAllPlugins`, and enable only the plugins you use, such as `enablePatches()` and `enableMapSet()`. Run your test suite, since behavior around some edge cases changed.

# Advanced Questions (101-150)

## 101: How does a draft work internally?

A draft is a Proxy around a small internal state object. That state holds the base value, a lazily created copy, a flag for whether the node was assigned to, and a link to its parent. Reads go through the proxy traps and return child drafts only when you access them. Writes are recorded on the copy, so the base is never touched.

## 102: What is copy-on-write in Immer?

Immer does not copy anything when a draft is created. It makes a shallow copy of a node the first time you write to it. Nodes that are only read stay as the original objects, and nodes you never reach stay shared in the result.

## 103: What happens during finalization?

When `produce` ends, Immer walks the drafts that were changed and replaces each draft with its final value. Unchanged drafts are replaced with their base objects. After that, it revokes the proxies and freezes the result if auto freezing is on.

## 104: What did the Immer 11.0 release change in finalization?

Immer 11.0 rewrote the finalization step to use callbacks instead of a full tree traversal. Immer's release notes describe this as a performance improvement. Code that depends on the internal order of finalization should not rely on the old traversal.

## 105: Why does Immer revoke proxies after produce ends?

A revoked proxy throws when used. This stops code from writing to a draft after the recipe is done, which would otherwise change data that is already part of the result. Revocation also helps garbage collection, because the proxies no longer hold references to the base data.

## 106: How much does reading a deep path in a draft cost?

Each level on the path creates a child draft the first time it is read, and the child is cached. The cost grows with the depth of the path you touch, not with the size of the whole state. For hot paths that only read data, read from the base state outside the recipe.

## 107: Why is it better to read from the base state for read-only work inside a large recipe?

Each draft read creates a proxy, and that adds work even when nothing changes. Reading from the base object avoids the proxy work. Use draft reads only for values you need to write, or to compare with new values in the same recipe.

## 108: How does structural sharing interact with memoized selectors?

Unchanged branches keep their references, so a selector that reads them returns the same value and skips work. Libraries like reselect depend on this. A selector that builds a new array or object on each call will still return new references, so it should be memoized.

## 109: What are the trade-offs of auto freezing?

Auto freezing catches mutations early, which helps during development. It also adds a small cost to each produce, because every new object is frozen. Some teams keep it on everywhere, and others turn it off in hot code paths after they measure a real cost.

## 110: Why might you turn off auto freezing in a hot path?

If you update large state many times per second, freezing each new object can show up in profiles. Turn off auto freezing only for that path, measure the difference, and keep it on for the rest of the app. Make sure no code mutates state outside `produce` after you turn it off.

## 111: How does immerable interact with class prototypes?

`immerable` is a symbol that Immer checks when it decides whether a value is draftable. It is read from the object or its prototype, so a class that sets `[immerable] = true` makes all of its instances draftable. Immer creates the copies with the same prototype, so the instances keep their class.

## 112: Does Immer support cyclic object graphs?

Immer is designed for tree-shaped state. Its copy and finalize steps assume that each object appears in one place, so keep state free of cycles. Store links between records by id, and resolve them with selectors.

## 113: Can produce take a frozen base object?

Yes. The base is never written to, because Immer writes to copies. A frozen base is a common case when state comes from a previous `produce` call with auto freezing on.

## 114: How are inverse patches built?

`produceWithPatches` records the operation that would undo each change, using the old values from the base. `applyPatches` with the inverse list on the next state gives back the base. The inverse list is built as the recipe runs, so each entry is tied to the state before its change.

## 115: Why does the order of patches matter when you replay them on an array?

Each `add` or `remove` on an array shifts the indices of later items. If you apply patches in a different order, the paths point at the wrong items. Always replay patches in the order they were recorded, and make sure the base state matches the one they were built from.

## 116: How do you send only some patches to the server?

Filter the patch list by the path prefix you care about, then send the filtered list. Be careful with array patches, because later patches may depend on earlier ones that you removed. A safer design is to send all patches for one document and let the server decide what to store.

## 117: What security risks come with applying patches from a client?

Patches from untrusted clients can set any path, including keys such as the proto key or constructor. Check the paths against an allow list, reject unknown operations, and validate the values against a schema before you call `applyPatches`. Treat the patch list as untrusted input.

## 118: Can you pass drafts to a Web Worker?

No. Drafts are proxies, and they cannot be cloned. Send plain data with `current` or after `produce` finishes. The worker can then run its own `produce` calls on the data it receives.

## 119: Does Immer work with server-side rendering?

Yes, but keep state per request. Module-level state that is shared between requests can leak data from one user to another. Create the store inside each request, and do not rely on freezing to protect shared objects between requests, because the freeze only affects the objects that Immer creates.

## 120: How does Immer fit with React concurrent rendering?

Immer creates new references only for the parts that change, and it never mutates the previous state. This is the property that concurrent rendering relies on, because React can discard a render without leaving the state changed. The recipe itself should be pure, so it returns the same result if React runs it again.

## 121: How does Immer compare to Immutable.js?

Immutable.js uses its own persistent data structures, such as hash array mapped tries, and exposes its own API. Immer uses plain objects and arrays, and it keeps the normal JavaScript syntax inside the recipe. Plain objects work better with JSON, other libraries and developer tools, while Immutable.js can be faster for very large collections with many updates.

## 122: Why would a team choose plain objects instead of persistent structures?

Plain objects serialize with `JSON.stringify`, work with every library that expects plain data, and need no conversion at the boundaries of the app. The team keeps the familiar syntax, and Immer handles the immutability. Persistent structures are a better fit when you need very large collections with many updates and can accept the conversion cost.

## 123: What does the enableArrayMethods plugin do?

Immer 11.1 added an optional plugin, `enableArrayMethods()`, that changes how array methods work on drafts so that they operate on the underlying array. Read the Immer docs before enabling it, because it changes behavior that code may depend on. Test your array updates after turning it on.

## 124: What did the Immer 11.2.14 fix change, and what should you watch for?

The finalize walk in the 11.0 rewrite ignored the strict iteration setting and always used strict iteration. The fix restores the configured behavior. The release also warns that mutating the result of `current()` can change objects that are still part of the original state when that state is not frozen. Treat `current()` results as read-only, or copy the parts you plan to change.

## 125: When should you write manual copies instead of using produce in a hot loop?

If you process a very large array where each step creates one small object, a plain loop that builds a new array can be faster than a recipe. Measure both. Use manual copies only in profiled hot code, and keep `produce` everywhere else for correctness and readability.

## 126: How do you profile Immer-heavy code?

Use the browser or Node.js profiler and look for time spent in `produce` and the finalize step. Check how many `produce` calls run per user action, and whether one recipe could do the work of several. Compare results with auto freezing on and off to see its cost.

## 127: What is the memory cost of keeping old states?

Old states keep their unchanged branches alive as long as something references them. Structural sharing keeps this cost low, but a history stack of full states can still grow. Store patches for history when the state is large, and keep only a few full snapshots.

## 128: How would you use Immer patches for real-time collaboration?

Each client applies its own changes locally with `produce`, and sends the patches to the server. The server applies them in order, then sends the result to other clients. Patches do not solve conflicts by themselves, so for concurrent edits to the same field you still need a rule, such as last write wins, or a CRDT or operational transform library.

## 129: How would you build optimistic updates with rollback?

Apply the change with `produceWithPatches` and keep the inverse patches. If the server rejects the change, apply the inverse patches to the current state. If other changes came in between, the inverse may not fit, so reload the state from the server in that case.

## 130: How would you build undo and redo with branches?

Keep a tree of states, not a single stack. Each node stores the patches that reach it from its parent, plus the inverse patches. Undo follows the parent link, and redo follows the child that was last visited. This avoids losing a branch when the user undoes and then makes a new change.

## 131: How would you handle a large virtualized list with frequent updates?

Keep the items in a map keyed by id, and update only the affected item. Memoize each row with its own props, and make sure the row receives the item object, not the whole list. This way Immer creates a new object for one row, and the rest of the list does not re-render.

## 132: How would you detect accidental mutations in a Redux app that uses Immer?

Use a dev-only middleware such as `redux-immutable-state-invariant` in development builds. It checks that the state is not changed between dispatches. Immer already catches many cases through freezing, but the middleware can catch mutations of objects that are not frozen.

## 133: What happens to object key order after deletes and re-adds?

A deleted key that is added again moves to the end of the object's key order, because JavaScript keeps insertion order for string keys. Code that depends on key order should use an array of keys, or a Map, instead of relying on the object.

## 134: How do getters on state objects behave with Immer?

Getters are a poor fit for state. A getter runs on the draft, and it may read values that are not the final ones. Keep state as plain data, and move derived values into selectors that run on the finished state.

## 135: How do frozen values from other libraries behave inside state?

They work fine. Immer does not write to the base, so a frozen object from another library can sit in the state and be read. To change it, Immer makes a copy through the draft, and the original stays frozen.

## 136: Is Immer compatible with TypeScript's strict null checks?

Yes. Type the draft with `Draft<T>` and handle `undefined` in the recipe with checks, like any other optional value. Narrow the type before you write to a field that might be missing.

## 137: What TypeScript issues come up with recursive types?

Very deep or recursive types can make `Draft<T>` and `Immutable<T>` slow for the compiler, and error messages can get long. Keep recursive state types simple where possible, and check the compile time after you add a deep type. Use explicit types for the top level of the state to make errors easier to read.

## 138: How do you type a curried produce function?

Give the recipe parameters a type, and let TypeScript infer the result from the base. The curried form returns a function that takes the base state and any extra arguments the recipe declares.

```typescript
import { produce, type Draft } from "immer";

interface Counter {
  count: number;
}

const add = produce((draft: Draft<Counter>, amount: number) => {
  draft.count += amount;
});

const next = add({ count: 1 }, 2);
console.log(next.count); // 3
```

## 139: Why might two copies of Immer in one app break isDraft checks?

Each copy of Immer has its own draft symbol and its own plugin state. A draft from one copy is not recognized by another, and features like Map support may only be enabled in one copy. Use one version of Immer in the whole app, and check with `npm ls immer` when you see strange errors.

## 140: How do you migrate code that used enableAllPlugins to explicit plugins?

Find each `enableAllPlugins` call, and replace it with the plugins the code uses. Search for `produceWithPatches` and `applyPatches` to add `enablePatches`, and search for Map and Set usage to add `enableMapSet`. Run the test suite after each change, because a missing plugin usually fails only when the code path runs.

## 141: How would you decide between a deep state tree and a normalized one when using Immer?

Use a normalized shape when many components share the same entities, or when updates target one entity at a time. Use nested state when the data is naturally a tree, and updates usually replace whole sections. Immer makes both shapes easy to write, so the choice is about update patterns and rendering cost.

## 142: How would you test that a reducer never mutates its input?

Deep freeze the input in the test, or use `Object.freeze` on each level, and run the reducer. Any direct write throws in strict mode. You can also deep clone the input, run the reducer, and check that the clone still equals the original.

## 143: How would you check that Immer's output matches a manual update?

Write a manual copy version of the same update with spread syntax, and compare it with the Immer result in a test using a deep equality check. This catches mistakes in recipes that do the wrong thing, such as writing to the wrong branch.

## 144: How do you handle a change that Immer does not track, such as a write to a non-draftable object?

Replace the whole non-draftable value with a new one. For example, to change a `Date`, assign a new `Date`. For custom classes that are not draftable, either make them draftable with `immerable` or store plain data.

## 145: Why can changes to the draft not appear in the result?

Common causes are changing the base instead of the draft, returning a new value from the recipe, or reading from `current` and expecting a write to show up there. Another cause is reading a field from a copy you made before the change. Check that you write to the draft, and that the recipe does not return a value that replaces it.

## 146: What kinds of bugs come from holding on to a draft in an async callback?

The callback runs after the recipe ends, so the draft is already revoked. Reading it throws, and writing to it does nothing useful. Copy the data you need inside the recipe, or pass plain values to the callback.

## 147: How do you structure an app so Immer state stays easy to reason about?

Keep state as plain data, put update logic in recipes or in small helper functions, and keep derived values in selectors. Put each feature in its own slice of state, and keep only one copy of Immer in the app. Freeze state in development, and test each reducer on its own.

## 148: How do you guard against prototype pollution when you write keys from user input?

Do not write arbitrary user keys onto state objects. Check each key against an allow list, or store the user data in a Map, which does not give keys special meaning. Reject the proto key and the constructor key before you write, because assigning them to a plain object can change the prototype.

## 149: How would you choose between Immer, plain spread and Immutable.js for a new project?

Use plain spread for a few shallow updates where the code stays readable. Use Immer when nested updates are common, when reducers need clear syntax, or when the team already uses Redux Toolkit. Use Immutable.js when the data needs persistent collections with heavy updates and the team accepts its API and conversion cost.

## 150: Walk through how you would debug a slow update in an Immer-based app.

Start by measuring how many `produce` calls run for one user action, and check whether they could be one call. Profile the recipe and the finalize step, and look for large arrays copied on each change. Check whether selectors recompute too often, and memoize them. Only after that, consider turning off auto freezing in the hot path, and measure again to confirm the gain.
