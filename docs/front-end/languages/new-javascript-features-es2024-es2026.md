# New JavaScript Features (ES2024 to ES2026) Interview Questions and Answers

_Last updated: December 9, 2026_

This file covers the JavaScript features added in ECMAScript 2024, 2025 and 2026. It has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers use modern JavaScript and Node.js 22 or newer where a runtime example is needed. Where a proposal was still in progress at the time of checking, the answer says so.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What does ECMAScript mean, and how does it relate to JavaScript?](#1-what-does-ecmascript-mean-and-how-does-it-relate-to-javascript)
- [2: How does the TC39 process move a feature into the language?](#2-how-does-the-tc39-process-move-a-feature-into-the-language)
- [3: What is the ES2024 edition?](#3-what-is-the-es2024-edition)
- [4: What does Object.groupBy do?](#4-what-does-objectgroupby-do)
- [5: How is Map.groupBy different from Object.groupBy?](#5-how-is-mapgroupby-different-from-objectgroupby)
- [6: Why was Object.groupBy added when people already used reduce to group items?](#6-why-was-objectgroupby-added-when-people-already-used-reduce-to-group-items)
- [7: What does Promise.withResolvers return?](#7-what-does-promisewithresolvers-return)
- [8: When would you use Promise.withResolvers instead of new Promise?](#8-when-would-you-use-promisewithresolvers-instead-of-new-promise)
- [9: What is a resizable ArrayBuffer?](#9-what-is-a-resizable-arraybuffer)
- [10: What is the difference between resize and transfer on an ArrayBuffer?](#10-what-is-the-difference-between-resize-and-transfer-on-an-arraybuffer)
- [11: What is Atomics.waitAsync used for?](#11-what-is-atomicswaitasync-used-for)
- [12: What does the v flag do in regular expressions?](#12-what-does-the-v-flag-do-in-regular-expressions)
- [13: What are well-formed Unicode strings?](#13-what-are-well-formed-unicode-strings)
- [14: Why do lone surrogates matter?](#14-why-do-lone-surrogates-matter)
- [15: What does Atomics.waitAsync return?](#15-what-does-atomicswaitasync-return)
- [16: What is the ES2025 edition?](#16-what-is-the-es2025-edition)
- [17: What is an iterator helper?](#17-what-is-an-iterator-helper)
- [18: Do iterator helpers work on arrays?](#18-do-iterator-helpers-work-on-arrays)
- [19: What are the new Set methods?](#19-what-are-the-new-set-methods)
- [20: What does Promise.try do?](#20-what-does-promisetry-do)
- [21: What is RegExp.escape for?](#21-what-is-regexpescape-for)
- [22: What are regular expression modifiers?](#22-what-are-regular-expression-modifiers)
- [23: What are duplicate named capture groups?](#23-what-are-duplicate-named-capture-groups)
- [24: What are import attributes?](#24-what-are-import-attributes)
- [25: What is a JSON module?](#25-what-is-a-json-module)
- [26: What is Float16Array?](#26-what-is-float16array)
- [27: What is the ES2026 edition, and which features does it include?](#27-what-is-the-es2026-edition-and-which-features-does-it-include)
- [28: What does Array.fromAsync do?](#28-what-does-arrayfromasync-do)
- [29: What does Math.sumPrecise do?](#29-what-does-mathsumprecise-do)
- [30: What does Error.isError do?](#30-what-does-erroriserror-do)
- [31: What does Uint8Array base64 support add?](#31-what-does-uint8array-base64-support-add)
- [32: What is Iterator.concat?](#32-what-is-iteratorconcat)
- [33: What is JSON.parse source text access?](#33-what-is-jsonparse-source-text-access)
- [34: What is Upsert in the ES2026 list?](#34-what-is-upsert-in-the-es2026-list)
- [35: What is the difference between a stage 4 proposal and a shipped feature?](#35-what-is-the-difference-between-a-stage-4-proposal-and-a-shipped-feature)
- [36: What is the Temporal proposal?](#36-what-is-the-temporal-proposal)
- [37: What is the problem with the old Date object?](#37-what-is-the-problem-with-the-old-date-object)
- [38: What is the Intl era and monthCode proposal?](#38-what-is-the-intl-era-and-monthcode-proposal)
- [39: What does the JSON modules feature need on the server?](#39-what-does-the-json-modules-feature-need-on-the-server)
- [40: What is the proto key problem in older code, and does ES2024 fix it?](#40-what-is-the-proto-key-problem-in-older-code-and-does-es2024-fix-it)
- [41: What browsers support Object.groupBy?](#41-what-browsers-support-objectgroupby)
- [42: What browsers support Promise.withResolvers?](#42-what-browsers-support-promisewithresolvers)
- [43: What is the difference between a stage and an edition?](#43-what-is-the-difference-between-a-stage-and-an-edition)
- [44: How often does a new ECMAScript edition come out?](#44-how-often-does-a-new-ecmascript-edition-come-out)
- [45: What are the new Set methods' browser versions?](#45-what-are-the-new-set-methods-browser-versions)
- [46: How do you check at runtime if an ES2024 method exists?](#46-how-do-you-check-at-runtime-if-an-es2024-method-exists)
- [47: What does the ES2024 well-formed strings feature replace?](#47-what-does-the-es2024-well-formed-strings-feature-replace)
- [48: What does ArrayBuffer.prototype.transfer do?](#48-what-does-arraybufferprototypetransfer-do)
- [49: What happens to typed arrays when a resizable buffer shrinks?](#49-what-happens-to-typed-arrays-when-a-resizable-buffer-shrinks)
- [50: Why is the v flag useful for matching emoji?](#50-why-is-the-v-flag-useful-for-matching-emoji)

### Moderate Questions (51-100)

- [51: How do you group a list of orders by status and count each group?](#51-how-do-you-group-a-list-of-orders-by-status-and-count-each-group)
- [52: Why does Object.groupBy return an object with no prototype?](#52-why-does-objectgroupby-return-an-object-with-no-prototype)
- [53: When should you choose Map.groupBy over Object.groupBy?](#53-when-should-you-choose-mapgroupby-over-objectgroupby)
- [54: How do you convert the result of Map.groupBy to an object?](#54-how-do-you-convert-the-result-of-mapgroupby-to-an-object)
- [55: How would you use Promise.withResolvers to build a simple request queue?](#55-how-would-you-use-promisewithresolvers-to-build-a-simple-request-queue)
- [56: What is a common mistake when you store resolve from Promise.withResolvers?](#56-what-is-a-common-mistake-when-you-store-resolve-from-promisewithresolvers)
- [57: How do you use a resizable ArrayBuffer to store a growing log in memory?](#57-how-do-you-use-a-resizable-arraybuffer-to-store-a-growing-log-in-memory)
- [58: What should you check before calling resize on an ArrayBuffer?](#58-what-should-you-check-before-calling-resize-on-an-arraybuffer)
- [59: What is the performance difference between resize and creating a new buffer?](#59-what-is-the-performance-difference-between-resize-and-creating-a-new-buffer)
- [60: How do you safely share a resizable buffer between a worker and the main thread?](#60-how-do-you-safely-share-a-resizable-buffer-between-a-worker-and-the-main-thread)
- [61: How do you use Atomics.waitAsync to wait for a flag?](#61-how-do-you-use-atomicswaitasync-to-wait-for-a-flag)
- [62: What happens if the value has changed before waitAsync runs?](#62-what-happens-if-the-value-has-changed-before-waitasync-runs)
- [63: How do you use the v flag to match a set of Unicode letters without some letters?](#63-how-do-you-use-the-v-flag-to-match-a-set-of-unicode-letters-without-some-letters)
- [64: What is the difference between the u flag and the v flag?](#64-what-is-the-difference-between-the-u-flag-and-the-v-flag)
- [65: What is a potential problem with the v flag in character classes?](#65-what-is-a-potential-problem-with-the-v-flag-in-character-classes)
- [66: How do you check whether a string contains a lone surrogate before sending it over the network?](#66-how-do-you-check-whether-a-string-contains-a-lone-surrogate-before-sending-it-over-the-network)
- [67: When would you use toWellFormed instead of rejecting the input?](#67-when-would-you-use-towellformed-instead-of-rejecting-the-input)
- [68: How do you use the iterator helpers with a large file read line by line?](#68-how-do-you-use-the-iterator-helpers-with-a-large-file-read-line-by-line)
- [69: What is the difference between the iterator helper map and Array map?](#69-what-is-the-difference-between-the-iterator-helper-map-and-array-map)
- [70: Are iterator helpers lazy when used with take?](#70-are-iterator-helpers-lazy-when-used-with-take)
- [71: How do you use Iterator.from in ES2025?](#71-how-do-you-use-iteratorfrom-in-es2025)
- [72: Is an iterator helper chain reusable?](#72-is-an-iterator-helper-chain-reusable)
- [73: How do you use Set.prototype.difference to find items to delete?](#73-how-do-you-use-setprototypedifference-to-find-items-to-delete)
- [74: Do the new Set methods work with plain arrays?](#74-do-the-new-set-methods-work-with-plain-arrays)
- [75: What is the difference between symmetricDifference and difference?](#75-what-is-the-difference-between-symmetricdifference-and-difference)
- [76: How do you use Promise.try in a function that may be sync or async?](#76-how-do-you-use-promisetry-in-a-function-that-may-be-sync-or-async)
- [77: How is Promise.try different from calling an async function?](#77-how-is-promisetry-different-from-calling-an-async-function)
- [78: Can Promise.try pass arguments to the function?](#78-can-promisetry-pass-arguments-to-the-function)
- [79: How do you escape user input before using it in a regular expression?](#79-how-do-you-escape-user-input-before-using-it-in-a-regular-expression)
- [80: Does RegExp.escape handle every special character?](#80-does-regexpescape-handle-every-special-character)
- [81: How do you use a regex modifier to make one part of a pattern case-insensitive?](#81-how-do-you-use-a-regex-modifier-to-make-one-part-of-a-pattern-case-insensitive)
- [82: Can you turn off the m flag inside a group with a modifier?](#82-can-you-turn-off-the-m-flag-inside-a-group-with-a-modifier)
- [83: What is a good use case for duplicate named groups?](#83-what-is-a-good-use-case-for-duplicate-named-groups)
- [84: What happens to a duplicate group name that did not match?](#84-what-happens-to-a-duplicate-group-name-that-did-not-match)
- [85: How do you use import attributes with dynamic import?](#85-how-do-you-use-import-attributes-with-dynamic-import)
- [86: Why do JSON modules need an attribute?](#86-why-do-json-modules-need-an-attribute)
- [87: What is the default export of a JSON module?](#87-what-is-the-default-export-of-a-json-module)
- [88: How do you configure a bundler for JSON imports with attributes?](#88-how-do-you-configure-a-bundler-for-json-imports-with-attributes)
- [89: Where do you use Float16Array in a real project?](#89-where-do-you-use-float16array-in-a-real-project)
- [90: How do you convert a number to float16 precision?](#90-how-do-you-convert-a-number-to-float16-precision)
- [91: How do you read a float16 value from a DataView?](#91-how-do-you-read-a-float16-value-from-a-dataview)
- [92: How do you add a timeout to a promise created with withResolvers?](#92-how-do-you-add-a-timeout-to-a-promise-created-with-withresolvers)
- [93: What is the benefit of Object.groupBy over an array of Maps for grouping JSON data?](#93-what-is-the-benefit-of-objectgroupby-over-an-array-of-maps-for-grouping-json-data)
- [94: How do you group items and sort the groups in one pass?](#94-how-do-you-group-items-and-sort-the-groups-in-one-pass)
- [95: What does a trailing comma inside an iterator helper callback do?](#95-what-does-a-trailing-comma-inside-an-iterator-helper-callback-do)
- [96: How do you test code that uses the new Set methods in an older Node.js version?](#96-how-do-you-test-code-that-uses-the-new-set-methods-in-an-older-nodejs-version)
- [97: What is the risk of using a polyfill for Array.fromAsync?](#97-what-is-the-risk-of-using-a-polyfill-for-arrayfromasync)
- [98: How do you run Array.fromAsync with a limit on concurrency?](#98-how-do-you-run-arrayfromasync-with-a-limit-on-concurrency)
- [99: What is a practical way to compare Math.sumPrecise with normal summing in a test?](#99-what-is-a-practical-way-to-compare-mathsumprecise-with-normal-summing-in-a-test)
- [100: When would you choose base64 methods on Uint8Array over Buffer?](#100-when-would-you-choose-base64-methods-on-uint8array-over-buffer)

### Advanced Questions (101-150)

- [101: Why does Object.groupBy return a null-prototype object?](#101-why-does-objectgroupby-return-a-null-prototype-object)
- [102: What does the spec say about the order of groups from Object.groupBy?](#102-what-does-the-spec-say-about-the-order-of-groups-from-objectgroupby)
- [103: How would you group a stream of items without holding all of them in memory?](#103-how-would-you-group-a-stream-of-items-without-holding-all-of-them-in-memory)
- [104: How does Promise.withResolvers differ from the deferred pattern in older libraries?](#104-how-does-promisewithresolvers-differ-from-the-deferred-pattern-in-older-libraries)
- [105: What is the main risk of resolving a promise from outside the executor?](#105-what-is-the-main-risk-of-resolving-a-promise-from-outside-the-executor)
- [106: How does the resizable ArrayBuffer interact with Atomics?](#106-how-does-the-resizable-arraybuffer-interact-with-atomics)
- [107: What is the difference between resize and transfer for memory use?](#107-what-is-the-difference-between-resize-and-transfer-for-memory-use)
- [108: How do you safely hand a resizable ArrayBuffer to a worker?](#108-how-do-you-safely-hand-a-resizable-arraybuffer-to-a-worker)
- [109: How does Atomics.waitAsync work with the event loop?](#109-how-does-atomicswaitasync-work-with-the-event-loop)
- [110: Why does Atomics.waitAsync need cross-origin isolation in browsers?](#110-why-does-atomicswaitasync-need-cross-origin-isolation-in-browsers)
- [111: How does the v flag change the matching engine?](#111-how-does-the-v-flag-change-the-matching-engine)
- [112: Can a regex with the v flag cause catastrophic backtracking?](#112-can-a-regex-with-the-v-flag-cause-catastrophic-backtracking)
- [113: What does the well-formed string check cost?](#113-what-does-the-well-formed-string-check-cost)
- [114: Why is toWellFormed a copy and not an in-place change?](#114-why-is-towellformed-a-copy-and-not-an-in-place-change)
- [115: How do iterator helpers handle return and throw?](#115-how-do-iterator-helpers-handle-return-and-throw)
- [116: What happens when you put an async iterator in an iterator helper?](#116-what-happens-when-you-put-an-async-iterator-in-an-iterator-helper)
- [117: How do the iterator helpers compare to streams in Node.js?](#117-how-do-the-iterator-helpers-compare-to-streams-in-nodejs)
- [118: What is the performance trade-off of iterator helpers over arrays?](#118-what-is-the-performance-trade-off-of-iterator-helpers-over-arrays)
- [119: How do Set methods handle set-like arguments with a broken size?](#119-how-do-set-methods-handle-set-like-arguments-with-a-broken-size)
- [120: Why do the Set methods use set-like objects instead of only sets?](#120-why-do-the-set-methods-use-set-like-objects-instead-of-only-sets)
- [121: What is the complexity of Set.prototype.intersection?](#121-what-is-the-complexity-of-setprototypeintersection)
- [122: How does Promise.try help with error boundaries in layered code?](#122-how-does-promisetry-help-with-error-boundaries-in-layered-code)
- [123: Does Promise.try change how stack traces look?](#123-does-promisetry-change-how-stack-traces-look)
- [124: How does RegExp.escape handle Unicode and special whitespace?](#124-how-does-regexpescape-handle-unicode-and-special-whitespace)
- [125: Why can RegExp.escape not be used for replacement strings?](#125-why-can-regexpescape-not-be-used-for-replacement-strings)
- [126: How do regex modifiers affect catastrophic backtracking?](#126-how-do-regex-modifiers-affect-catastrophic-backtracking)
- [127: What is the security risk of building regular expressions from user input?](#127-what-is-the-security-risk-of-building-regular-expressions-from-user-input)
- [128: How do duplicate named groups interact with the replace method?](#128-how-do-duplicate-named-groups-interact-with-the-replace-method)
- [129: How does JSON source text access help with large integers?](#129-how-does-json-source-text-access-help-with-large-integers)
- [130: What is a risk of using the reviver source text in untrusted input?](#130-what-is-a-risk-of-using-the-reviver-source-text-in-untrusted-input)
- [131: How do you import a JSON module from a package with exports fields?](#131-how-do-you-import-a-json-module-from-a-package-with-exports-fields)
- [132: How does the import attribute affect caching?](#132-how-does-the-import-attribute-affect-caching)
- [133: What does import attributes validation do for security?](#133-what-does-import-attributes-validation-do-for-security)
- [134: Why is Float16Array useful for machine learning and not for general math?](#134-why-is-float16array-useful-for-machine-learning-and-not-for-general-math)
- [135: How does Math.f16round handle values out of range?](#135-how-does-mathf16round-handle-values-out-of-range)
- [136: How do you compare the float16 result with the float32 result in a test?](#136-how-do-you-compare-the-float16-result-with-the-float32-result-in-a-test)
- [137: What does the TC39 stage 3 requirement mean for a feature in practice?](#137-what-does-the-tc39-stage-3-requirement-mean-for-a-feature-in-practice)
- [138: What does a feature need to reach stage 4?](#138-what-does-a-feature-need-to-reach-stage-4)
- [139: What is test262 and why does it matter for new features?](#139-what-is-test262-and-why-does-it-matter-for-new-features)
- [140: How do you check if a feature is shipped in your target browsers?](#140-how-do-you-check-if-a-feature-is-shipped-in-your-target-browsers)
- [141: How do you decide which new features to use in a library that supports older browsers?](#141-how-do-you-decide-which-new-features-to-use-in-a-library-that-supports-older-browsers)
- [142: Can a polyfill fully replace a native ES2024 method?](#142-can-a-polyfill-fully-replace-a-native-es2024-method)
- [143: How do you handle a breaking change in a stage 3 feature used in a library?](#143-how-do-you-handle-a-breaking-change-in-a-stage-3-feature-used-in-a-library)
- [144: Why do some ES2025 features require a runtime flag in Node.js older versions?](#144-why-do-some-es2025-features-require-a-runtime-flag-in-nodejs-older-versions)
- [145: How do you test a project that uses ES2026 features across Node.js versions?](#145-how-do-you-test-a-project-that-uses-es2026-features-across-nodejs-versions)
- [146: How would you migrate a codebase from Date to Temporal?](#146-how-would-you-migrate-a-codebase-from-date-to-temporal)
- [147: How does the TC39 process affect the choice of a feature for a long-lived project?](#147-how-does-the-tc39-process-affect-the-choice-of-a-feature-for-a-long-lived-project)
- [148: What is the difference between an ECMAScript edition and the features in an engine?](#148-what-is-the-difference-between-an-ecmascript-edition-and-the-features-in-an-engine)
- [149: How do you describe the TC39 stages in a design review?](#149-how-do-you-describe-the-tc39-stages-in-a-design-review)
- [150: Which ES2024 to ES2026 features would you use first in a new Node.js project, and why?](#150-which-es2024-to-es2026-features-would-you-use-first-in-a-new-nodejs-project-and-why)

---

# Easy Questions (1-50)

## 1: What does ECMAScript mean, and how does it relate to JavaScript?

ECMAScript is the language standard that JavaScript follows. The standard is written and maintained by TC39, a committee inside Ecma International. JavaScript is the most common implementation of that standard, and browsers and Node.js run it. When people say "ES2024" or "ES2025," they mean the yearly edition of the standard that includes the features approved that year.

## 2: How does the TC39 process move a feature into the language?

A proposal moves through five stages, from stage 0 to stage 4. Stage 0 is an idea. Stage 1 means the problem and approach are being explored. Stage 2 means the design is drafted and the committee expects to include it. Stage 3 means the spec text is written and implementers are testing it. Stage 4 means the feature is ready and will be included in the next yearly edition. A feature needs to reach stage 4 before it appears in an ECMAScript edition.

## 3: What is the ES2024 edition?

ES2024 is the edition approved in 2024. It added several features, including `Object.groupBy`, `Map.groupBy`, `Promise.withResolvers`, resizable `ArrayBuffer`, `Atomics.waitAsync`, the `v` flag for regular expressions, and well-formed Unicode strings. It also added a few smaller items such as `ArrayBuffer.prototype.transfer`.

## 4: What does Object.groupBy do?

`Object.groupBy` takes an iterable and a callback. It runs the callback on each item, and it returns a plain object where each key holds an array of the items that produced that key.

```js
const people = [
  { name: "Ana", team: "web" },
  { name: "Ben", team: "api" },
  { name: "Cara", team: "web" },
];

const byTeam = Object.groupBy(people, (person) => person.team);

console.log(byTeam.web.length); // 2
console.log(byTeam.api[0].name); // "Ben"
```

## 5: How is Map.groupBy different from Object.groupBy?

`Map.groupBy` works the same way, but it returns a `Map` instead of a plain object. The keys can be any value, not only strings and symbols. This matters when the key is an object, a number you want to keep as a number, or a value that should not be turned into a string.

```js
const grouped = Map.groupBy([1, 2, 3, 4], (n) =>
  n % 2 === 0 ? "even" : "odd",
);

console.log(grouped.get("odd")); // [1, 3]
```

## 6: Why was Object.groupBy added when people already used reduce to group items?

Grouping with `reduce` is short to write but easy to get wrong, and it is slower to read. `Object.groupBy` gives one clear call with a clear name. It also avoids the repeated check for "does this key exist yet" that most hand-written groupings need.

## 7: What does Promise.withResolvers return?

`Promise.withResolvers()` returns an object with three properties: `promise`, `resolve` and `reject`. It saves you from writing the `new Promise` constructor when you need to resolve the promise later from outside the callback.

```js
const { promise, resolve } = Promise.withResolvers();

setTimeout(() => resolve("done"), 100);

const value = await promise; // "done"
```

## 8: When would you use Promise.withResolvers instead of new Promise?

Use it when the code that settles the promise lives in a different place from the code that creates it. For example, you might store `resolve` in a queue, or pass `reject` to an event listener. Before this method, you had to assign outer variables inside the constructor callback, which made the flow harder to follow.

## 9: What is a resizable ArrayBuffer?

A resizable `ArrayBuffer` can change its length after it is created, up to a maximum length you set. You create one by passing `maxByteLength` in the options object. A typed array created on top of it without an explicit length tracks the buffer, so it grows and shrinks with the buffer.

```js
const buffer = new ArrayBuffer(8, { maxByteLength: 16 });
console.log(buffer.resizable); // true

buffer.resize(12);
console.log(buffer.byteLength); // 12
```

## 10: What is the difference between resize and transfer on an ArrayBuffer?

`resize` changes the length of a resizable buffer in place. `transfer` moves the data to a new buffer and detaches the old one, so the old buffer's length becomes 0. `transfer` is useful when you need to hand a buffer to another part of the code and make sure the old reference cannot be used anymore.

## 11: What is Atomics.waitAsync used for?

`Atomics.waitAsync` lets a thread wait for a value in a shared memory location to change, without blocking the thread. It returns an object that holds a promise. This is useful on the main thread of a browser, where `Atomics.wait` is not allowed to block. It only works with `SharedArrayBuffer`, so the page needs cross-origin isolation.

## 12: What does the v flag do in regular expressions?

The `v` flag is an upgrade of the `u` flag. It turns on Unicode mode and adds set notation inside character classes. You can subtract one class from another with `--`, take the overlap with `&&`, and nest classes. It also lets you match Unicode properties of strings, such as emoji sequences, with `\p{RGI_Emoji}`.

```js
const digitsWithoutZero = /[\p{Decimal_Number}--[0]]/v;

console.log(digitsWithoutZero.test("5")); // true
console.log(digitsWithoutZero.test("0")); // false
```

## 13: What are well-formed Unicode strings?

A string can contain a lone surrogate, which is half of a UTF-16 surrogate pair with no matching half. Such strings cannot be encoded as valid UTF-8. The `String.prototype.isWellFormed` and `toWellFormed` methods let you check for lone surrogates and replace them with the Unicode replacement character.

```js
const broken = "abc\uD800";

console.log(broken.isWellFormed()); // false
console.log(broken.toWellFormed()); // "abc�"
```

## 14: Why do lone surrogates matter?

Many APIs, such as `TextEncoder` and some network layers, cannot send a lone surrogate. Without a check, the data may be changed or the call may throw. `isWellFormed` lets you validate input early, and `toWellFormed` lets you clean it up before sending it.

## 15: What does Atomics.waitAsync return?

It returns an object with a `value` property. If the wait cannot happen at all, `async` is false and `value` is a string such as `"not-equal"` or `"timed-out"`. If the wait starts, `async` is true and `value` is a promise that resolves with `"ok"`, `"not-equal"` or `"timed-out"`.

## 16: What is the ES2025 edition?

ES2025 is the edition approved in 2025. It added iterator helpers, the new `Set` methods such as `union` and `intersection`, `Promise.try`, `RegExp.escape`, regular expression modifiers, duplicate named capture groups, import attributes, JSON modules, and the `Float16Array` type.

## 17: What is an iterator helper?

Iterator helpers are methods on the `Iterator` global, such as `map`, `filter`, `take`, `drop`, `flatMap`, `reduce`, `toArray`, `forEach`, `some`, `every` and `find`. They work on any iterator, including generators, and they process one item at a time. Nothing is copied into an array until you ask for one.

```js
function* numbers() {
  let n = 1;
  while (true) yield n++;
}

const firstEvenSquares = numbers()
  .filter((n) => n % 2 === 0)
  .map((n) => n * n)
  .take(3)
  .toArray();

console.log(firstEvenSquares); // [4, 16, 36]
```

## 18: Do iterator helpers work on arrays?

No. Arrays are iterable, but they are not iterators. You need to call `values()` or use the array's iterator first, for example `[1, 2, 3].values().map((n) => n * 2)`. Calling `.map` directly on an array still uses `Array.prototype.map`, which returns a new array right away.

## 19: What are the new Set methods?

The ES2025 `Set` methods are `union`, `intersection`, `difference`, `symmetricDifference`, `isSubsetOf`, `isSupersetOf` and `isDisjointFrom`. They take any set-like object, which means an object with `size`, `has` and `keys` methods. Before these existed, you had to write loops to do the same work.

```js
const a = new Set([1, 2, 3]);
const b = new Set([2, 3, 4]);

console.log(a.union(b)); // Set {1, 2, 3, 4}
console.log(a.intersection(b)); // Set {2, 3}
console.log(a.isSubsetOf(b)); // false
```

## 20: What does Promise.try do?

`Promise.try` runs a function and always returns a promise. If the function returns a value, the promise resolves with it. If the function throws, the promise rejects. It works for functions that may be synchronous or asynchronous, so you can handle both cases the same way.

```js
const result = await Promise.try(() => JSON.parse("{bad json"));
// The promise rejects with a SyntaxError, and the catch block handles it.
```

## 21: What is RegExp.escape for?

`RegExp.escape` takes a string and returns it with all regular expression special characters escaped. You use it when a user types text that you want to search for literally. Before this method, people wrote their own replace call with a long pattern, which was easy to get wrong.

```js
const userInput = "price (USD) $5.00";
const pattern = new RegExp(RegExp.escape(userInput));

console.log(pattern.test("The price (USD) $5.00 today")); // true
```

## 22: What are regular expression modifiers?

Modifiers let you turn on or turn off flags like `i`, `m` and `s` for only part of a pattern, using the syntax `(?i:...)` or `(?-i:...)`. This is useful when you want case-insensitive matching in one section of a larger pattern without changing the whole expression.

```js
const re = /hello (?i:world)/;

console.log(re.test("hello world")); // true
console.log(re.test("hello WORLD")); // true
console.log(re.test("HELLO world")); // false
```

## 23: What are duplicate named capture groups?

In ES2025 you can use the same group name more than once, as long as the groups are in different alternatives of a `|`. Only the group that matched has a value. This lets you write one pattern for two formats that name the same field differently.

```js
const re = /(?<year>\d{4})-\d{2}|\d{2}\/(?<year>\d{4})/;

console.log("2026-12".match(re).groups.year); // "2026"
console.log("12/2026".match(re).groups.year); // "2026"
```

## 24: What are import attributes?

Import attributes let you add extra information to an import, such as the expected module type. You write them after the module specifier with the `with` keyword. The most common attribute is `type`, and it is used for JSON modules.

```js
import config from "./config.json" with { type: "json" };

console.log(config.port);
```

## 25: What is a JSON module?

A JSON module is a JSON file that you import like any other module. You must add `with { type: "json" }` to the import, so the runtime knows to parse it as JSON and not as JavaScript. The value you get is the parsed JSON object.

## 26: What is Float16Array?

`Float16Array` is a typed array that stores 16-bit floating point numbers. It uses less memory than `Float32Array`, which helps with machine learning and graphics data where the exact precision is less important. `Math.f16round` rounds a number to the nearest value that a 16-bit float can store, and `DataView` has `getFloat16` and `setFloat16` methods.

## 27: What is the ES2026 edition, and which features does it include?

The ES2026 edition is approved in 2026. When this file was checked against the TC39 finished proposals list, the ES2026 items were Array.fromAsync, Math.sumPrecise, Error.isError, Iterator.concat (listed under Iterator Sequencing), base64 and hex methods on Uint8Array, JSON.parse source text access, and Upsert. The exact list may still change before the edition is published, so check the ECMA-262 spec for the final result.

## 28: What does Array.fromAsync do?

`Array.fromAsync` creates an array from an async iterable or from an iterable that contains promises. It returns a promise that resolves to the array. You can use it instead of writing a `for await` loop and pushing each item into an array.

```js
async function* readLines() {
  yield "one";
  yield "two";
}

const lines = await Array.fromAsync(readLines());
console.log(lines); // ["one", "two"]
```

## 29: What does Math.sumPrecise do?

`Math.sumPrecise` adds up all the numbers in an iterable with more accuracy than a normal loop. A normal loop can lose precision when it adds very large and very small numbers in turn. `Math.sumPrecise` avoids most of that error. It is useful for finance and scientific code where small rounding errors add up.

```js
console.log([1e20, 1, -1e20].reduce((a, b) => a + b, 0)); // 0
console.log(Math.sumPrecise([1e20, 1, -1e20])); // 1
```

## 30: What does Error.isError do?

`Error.isError` returns true when a value is a real error object, meaning it was created with an `Error` constructor or one of its subclasses. It works across realms, such as iframes or workers, where `instanceof Error` can return false. This makes it safer for error handling code that receives values from other places.

## 31: What does Uint8Array base64 support add?

Uint8Array gains methods to convert to and from base64 and hex text. `Uint8Array.fromBase64` and `Uint8Array.fromHex` create a byte array from a string. `toBase64` and `toHex` turn the bytes back into a string. Before this, you needed `Buffer` in Node.js or a manual `btoa` and `atob` workflow in the browser.

## 32: What is Iterator.concat?

`Iterator.concat` takes several iterables and returns one iterator that yields the values from each one in order. It is a shorter way to join sequences without writing a generator function by hand.

```js
const joined = Iterator.concat([1, 2], new Set([3, 4]));

console.log(joined.toArray()); // [1, 2, 3, 4]
```

## 33: What is JSON.parse source text access?

When you pass a reviver function to `JSON.parse`, the function now gets a third argument called `context`. For primitive values, `context.source` holds the exact text from the original JSON. This is useful when a number is too big to store exactly in a JavaScript number, because you can read the raw digits and keep them as a string or a BigInt.

## 34: What is Upsert in the ES2026 list?

Upsert is a proposal for map methods that insert a value only when the key is missing, and otherwise return the value that is already there. It removes the common pattern of checking `has` and then calling `set`. The exact method names were still part of the final review at the time this file was written, so check the proposal page before you quote the API in an interview.

## 35: What is the difference between a stage 4 proposal and a shipped feature?

A stage 4 proposal is approved by TC39 and will be included in the next ECMAScript edition. A shipped feature is one that a browser or runtime has implemented. There can be a gap of months between the two. A developer can use a stage 4 feature once engines support it, and tools such as Babel can help until then.

## 36: What is the Temporal proposal?

Temporal is a new date and time API. It fixes many problems with the old `Date` object, such as confusing months that start at 0 and time zone bugs. Temporal has separate types for dates, times, time zones, and durations, such as `Temporal.PlainDate` and `Temporal.ZonedDateTime`. At the time of checking, sources disagreed on the edition: some said Temporal reached stage 4 in March 2026 and some placed it in the next edition. Confirm the status on the TC39 proposals page before you claim a year.

## 37: What is the problem with the old Date object?

`Date` has several problems. Months are zero-based, so January is 0. Parsing strings is inconsistent across browsers. Time zone handling is limited, and mutating a `Date` changes the same object. Temporal is designed to avoid these issues by using immutable objects with clear types.

## 38: What is the Intl era and monthCode proposal?

It adds `era` and `monthCode` options to Intl date formatting, so you can handle calendars where months and eras do not match the Gregorian calendar. It is closely related to Temporal, because both deal with non-Gregorian calendars. Check the proposal status before you rely on it.

## 39: What does the JSON modules feature need on the server?

Node.js 22 and newer support JSON modules with `import data from "./data.json" with { type: "json" };` in ES modules. Older examples use `assert { type: "json" }`, which was an earlier syntax that Node.js removed. If a project still uses `assert`, it should move to `with`.

## 40: What is the proto key problem in older code, and does ES2024 fix it?

The proto key is a special property name that controls the prototype chain. ES2024 did not add a new feature for it. Code that uses plain objects as dictionaries should use `Object.create(null)` or a `Map`, so keys like the proto key do not change the prototype.

## 41: What browsers support Object.groupBy?

Object.groupBy shipped in Chrome 117, Edge 117, Firefox 119 and Safari 17.4. Node.js added it in version 21. Map.groupBy is in the same engines, but check MDN for the exact versions. For older browsers, a polyfill or a transpiler can help, but check the MDN compatibility table before shipping it.

## 42: What browsers support Promise.withResolvers?

Promise.withResolvers shipped in Chrome 119, Firefox 121 and Safari 17.4. Node.js added it in version 22. It is widely available now, so you can use it in most modern projects without a polyfill.

## 43: What is the difference between a stage and an edition?

A stage describes where a feature is in the proposal process, from 0 to 4. An edition is a yearly release of the ECMAScript standard, such as ES2024 or ES2025. A feature belongs to an edition only after it reaches stage 4 and the edition is approved.

## 44: How often does a new ECMAScript edition come out?

Ecma International publishes a new edition every year, usually in June. Every feature that reached stage 4 by the cutoff date for that year is included. This is why the edition numbers match the year.

## 45: What are the new Set methods' browser versions?

The Set methods shipped in Chrome and Edge 122 and in Node.js 22. Firefox and Safari added them in later releases. Check the MDN compatibility table for the exact versions before you rely on them in older browsers.

## 46: How do you check at runtime if an ES2024 method exists?

Check the method with `typeof` before you call it. This is useful in code that might run on older engines.

```js
if (typeof Object.groupBy === "function") {
  console.log(Object.groupBy([1, 2, 3], (n) => (n % 2 ? "odd" : "even")));
} else {
  console.log("Object.groupBy is not available");
}
```

## 47: What does the ES2024 well-formed strings feature replace?

It replaces custom code that looked for lone surrogates with a regular expression or a loop. Before this feature, developers often wrote their own function to scan each character code. Now `isWellFormed` and `toWellFormed` do that work with a clear name.

## 48: What does ArrayBuffer.prototype.transfer do?

`transfer` creates a new `ArrayBuffer` with the same data and detaches the old one. You can pass a new length to resize the copy at the same time. This is a fast way to move data between parts of the code without copying every byte twice.

```js
const original = new ArrayBuffer(4);
const moved = original.transfer(8);

console.log(original.detached); // true
console.log(moved.byteLength); // 8
```

## 49: What happens to typed arrays when a resizable buffer shrinks?

A typed array that is not length-tracking keeps its original length. If the buffer shrinks below that length, the typed array becomes out of bounds, and reading from it returns `undefined`. A length-tracking typed array adjusts its length to fit the buffer.

## 50: Why is the v flag useful for matching emoji?

Emoji such as flags and family sequences are made of several code points. The `v` flag with `\p{RGI_Emoji}` matches the full sequence as one unit. Without `v`, you would need a long and fragile pattern to match these sequences.

```js
const emoji = /^\p{RGI_Emoji}$/v;

console.log(emoji.test("👍")); // true
console.log(emoji.test("👨‍👩‍👧")); // true
```

---

# Moderate Questions (51-100)

## 51: How do you group a list of orders by status and count each group?

Use `Object.groupBy` to make the groups, then map the keys to counts. This works well for dashboards and reports where the result is shown as a plain object.

```js
const orders = [
  { id: 1, status: "paid" },
  { id: 2, status: "refunded" },
  { id: 3, status: "paid" },
];

const groups = Object.groupBy(orders, (order) => order.status);
const counts = Object.fromEntries(
  Object.entries(groups).map(([status, items]) => [status, items.length]),
);

console.log(counts); // { paid: 2, refunded: 1 }
```

## 52: Why does Object.groupBy return an object with no prototype?

The object returned by `Object.groupBy` has a `null` prototype. This means it has no inherited methods such as `hasOwnProperty` or `toString`. A group key like `"toString"` is safe to use. Use `Object.hasOwn(groups, key)` to check for a key, not `groups.hasOwnProperty(key)`.

## 53: When should you choose Map.groupBy over Object.groupBy?

Choose `Map.groupBy` when the keys are not strings, such as objects, dates, or numbers that must stay numbers. It also keeps the insertion order of keys, which is easy to rely on. Object keys are sorted in a special way for integer-like strings, so `Object.groupBy` can change the order you expect.

## 54: How do you convert the result of Map.groupBy to an object?

Use `Object.fromEntries` only when all keys are strings or symbols. If the keys are objects, the conversion will turn them into strings and lose information, so keep the `Map`.

```js
const byYear = Map.groupBy(
  [new Date("2025-01-01"), new Date("2026-05-01")],
  (d) => d.getFullYear(),
);

console.log(byYear.get(2026).length); // 1
```

## 55: How would you use Promise.withResolvers to build a simple request queue?

Create a promise for each queued item and store its `resolve` and `reject` functions. A worker later calls those functions when the work finishes. This keeps the caller's promise and the worker code separate.

```js
const queue = [];

function enqueue(task) {
  const { promise, resolve, reject } = Promise.withResolvers();
  queue.push({ task, resolve, reject });
  return promise;
}

async function runNext() {
  const item = queue.shift();
  if (!item) return;
  try {
    item.resolve(await item.task());
  } catch (error) {
    item.reject(error);
  }
}
```

## 56: What is a common mistake when you store resolve from Promise.withResolvers?

The most common mistake is calling `resolve` more than once. Only the first call counts, and later calls are ignored without any error. This can hide bugs. Track whether the promise is already settled if your flow can call it from several places.

## 57: How do you use a resizable ArrayBuffer to store a growing log in memory?

Create the buffer with a maximum size, then call `resize` when you need more room. Use a length-tracking view so that reads see the new length.

```js
const maxSize = 1024;
const buffer = new ArrayBuffer(0, { maxByteLength: maxSize });
const bytes = new Uint8Array(buffer);

function append(chunk) {
  const start = buffer.byteLength;
  const next = start + chunk.length;
  if (next > maxSize) throw new RangeError("Log is full");
  buffer.resize(next);
  bytes.set(chunk, start);
}

append(new Uint8Array([72, 105]));
console.log(bytes.length); // 2
```

## 58: What should you check before calling resize on an ArrayBuffer?

Check `buffer.resizable` first, because a fixed-size buffer throws when you call `resize`. Check that the new size is not larger than `maxByteLength`. A `RangeError` is thrown if it is.

## 59: What is the performance difference between resize and creating a new buffer?

`resize` is usually cheaper, because the engine can keep the same memory block when it has room. Creating a new buffer and copying the data each time costs more. This is the reason resizable buffers exist for growing data such as network streams.

## 60: How do you safely share a resizable buffer between a worker and the main thread?

A resizable buffer that is not shared can be sent to a worker by transferring it. For shared memory, use a `SharedArrayBuffer` with `growable` set, and use `Atomics` to coordinate reads and writes. Only one side should change the length, or the code becomes hard to reason about.

## 61: How do you use Atomics.waitAsync to wait for a flag?

Create an `Int32Array` on a `SharedArrayBuffer`. Call `Atomics.waitAsync` with the expected value. When another thread calls `Atomics.notify`, the promise resolves.

```js
const shared = new Int32Array(new SharedArrayBuffer(4));

const result = Atomics.waitAsync(shared, 0, 0);

if (result.async) {
  // Another thread will call Atomics.notify(shared, 0) to wake this up.
  const status = await result.value; // "ok" when notified
  console.log(status);
}
```

## 62: What happens if the value has changed before waitAsync runs?

If the value at that index is not equal to the expected value, `waitAsync` does not wait. It returns `{ async: false, value: "not-equal" }` right away. Your code should check `async` before it awaits `value`.

## 63: How do you use the v flag to match a set of Unicode letters without some letters?

Use a class with `--` to subtract. This example matches Greek letters but not the capital letters.

```js
const greekLowercase = /[\p{Script=Greek}--\p{Uppercase}]/v;

console.log(greekLowercase.test("α")); // true
console.log(greekLowercase.test("Ω")); // false
```

## 64: What is the difference between the u flag and the v flag?

The `u` flag turns on Unicode mode, so `.` matches a full code point and Unicode escapes work. The `v` flag does everything `u` does and also allows set operations inside character classes and matching properties of strings. Use `v` for new code when your runtime supports it.

## 65: What is a potential problem with the v flag in character classes?

Some characters must be escaped in a `v` class because the syntax treats them as operators. Characters such as `(`, `)`, `[`, `]`, `{`, `}`, `/`, `-`, `|` and the double characters `&&` and `--` have special meaning. A pattern that works with `u` can throw a `SyntaxError` with `v`.

```js
// Throws in v mode because a single "(" must be escaped
// new RegExp("[(]", "v");

// Escaped version works
const re = /[\(\)]/v;
console.log(re.test("(")); // true
```

## 66: How do you check whether a string contains a lone surrogate before sending it over the network?

Call `isWellFormed` and reject or clean the string when it returns `false`. This is a fast check, and it runs before the data reaches an encoder that might fail.

```js
function assertWellFormed(text) {
  if (!text.isWellFormed()) {
    throw new TypeError("Text contains a lone surrogate");
  }
  return text;
}
```

## 67: When would you use toWellFormed instead of rejecting the input?

Use `toWellFormed` when the data is from a user or an external feed and losing a broken character is acceptable. The replacement character `�` is shown in the place of each lone surrogate. Log or count these replacements if you need to track bad input.

## 68: How do you use the iterator helpers with a large file read line by line?

Make the file reader an iterator, then use `filter` and `take` to process only the lines you need. The file is read as you go, so memory use stays low.

```js
function* lines(text) {
  yield* text.split("\n");
}

const errors = lines("ok\nerror: disk\nok\nerror: net")
  .filter((line) => line.startsWith("error"))
  .take(1)
  .toArray();

console.log(errors); // ["error: disk"]
```

## 69: What is the difference between the iterator helper map and Array map?

`Array.prototype.map` makes a full new array right away. The iterator helper `map` returns a new iterator, and the callback runs only when a later step pulls values from it. This is lazy, so it can stop early and save work.

## 70: Are iterator helpers lazy when used with take?

Yes. `take(n)` stops pulling values after `n` items. The source iterator is not read past that point. This is useful with infinite generators.

## 71: How do you use Iterator.from in ES2025?

`Iterator.from` turns an iterable or an iterator-like object into a full iterator that has the helper methods. Use it when a library gives you an object that is iterable but does not have `map` or `filter`.

```js
const fromSet = Iterator.from(new Set(["a", "b"])).map((s) => s.toUpperCase());

console.log(fromSet.toArray()); // ["A", "B"]
```

## 72: Is an iterator helper chain reusable?

No. An iterator can be consumed only once. After you call `toArray` on a chain, you cannot read it again. Create a new chain from a new iterable or generator when you need the same results a second time.

## 73: How do you use Set.prototype.difference to find items to delete?

Create a set of items in the new list and a set of items in the old list. Call `difference` to get the items that are in the old list only.

```js
const oldIds = new Set([1, 2, 3, 4]);
const newIds = new Set([2, 4, 5]);

const toDelete = oldIds.difference(newIds);

console.log([...toDelete]); // [1, 3]
```

## 74: Do the new Set methods work with plain arrays?

No, not directly. The arguments must be set-like, which means they have `size`, `has` and `keys` methods. A plain array does not have `has` with the right behavior, so wrap it in a `Set` first: `a.union(new Set(array))`.

## 75: What is the difference between symmetricDifference and difference?

`difference` returns the items in the first set that are not in the second. `symmetricDifference` returns items that are in exactly one of the two sets. Use `symmetricDifference` to find all changes between two lists in one step.

## 76: How do you use Promise.try in a function that may be sync or async?

Wrap the call with `Promise.try`, so that a synchronous throw turns into a rejected promise. The caller then always gets a promise, and one `catch` handles both cases.

```js
function loadConfig(loader) {
  return Promise.try(loader).catch((error) => {
    console.error("Config failed:", error.message);
    return {};
  });
}

loadConfig(() => JSON.parse("{")).then((config) => console.log(config));
```

## 77: How is Promise.try different from calling an async function?

An `async` function always returns a promise, so it behaves the same way. `Promise.try` is useful when you have an existing function that you do not want to change to `async`, or when you pass in a callback that may be either sync or async.

## 78: Can Promise.try pass arguments to the function?

Yes. Any extra arguments after the function are passed to it. This matches the way `Function.prototype.call` works.

```js
const sum = (a, b) => a + b;

Promise.try(sum, 2, 3).then((value) => console.log(value)); // 5
```

## 79: How do you escape user input before using it in a regular expression?

Use `RegExp.escape` on the input, then pass the result to `new RegExp` with the flags you need. This makes the input match as plain text.

```js
function highlight(text, term) {
  const pattern = new RegExp(RegExp.escape(term), "gi");
  return text.replace(pattern, (match) => `<mark>${match}</mark>`);
}

console.log(highlight("Use a.b or a+b", "a.b"));
// "Use <mark>a.b</mark> or a+b"
```

## 80: Does RegExp.escape handle every special character?

It escapes the characters that have a special meaning in a regular expression pattern. You do not need to escape each character yourself. It returns a string that you should use only as a pattern, not as a replacement string. Replacement strings have their own rules for `$`.

## 81: How do you use a regex modifier to make one part of a pattern case-insensitive?

Wrap that part in `(?i:...)`. The rest of the pattern keeps its normal rules. This is useful for matching a fixed keyword within a strict pattern.

```js
const code = /ID-(?i:abc)-\d+/;

console.log(code.test("ID-ABC-42")); // true
console.log(code.test("id-abc-42")); // false
```

## 82: Can you turn off the m flag inside a group with a modifier?

Yes. The syntax `(?-m:...)` turns off the `m` flag for the group. This lets you keep `^` and `$` as whole-string anchors inside a pattern that uses `m` in other places.

## 83: What is a good use case for duplicate named groups?

Duplicate names work well when you parse two formats that store the same field in different positions, such as a date written as `2026-12-09` or `09/12/2026`. You can read `groups.year` without checking which format matched.

## 84: What happens to a duplicate group name that did not match?

Its value is `undefined`. Only the matching alternative sets the group. Check the group that is defined in your code, or read the first value that is not `undefined`.

## 85: How do you use import attributes with dynamic import?

Pass an options object with a `with` property as the second argument to `import()`. This works the same way as the static syntax.

```js
const data = await import("./settings.json", { with: { type: "json" } });

console.log(data.default.theme);
```

## 86: Why do JSON modules need an attribute?

Without `type: "json"`, the runtime does not know whether the file should be parsed as JSON or as a JavaScript module. Browsers and Node.js reject the import if the attribute is missing. The attribute is a safety step, so a JSON file is never run as code.

## 87: What is the default export of a JSON module?

The default export is the parsed JSON value. For an object, you read properties from it directly. There are no named exports in a JSON module.

## 88: How do you configure a bundler for JSON imports with attributes?

Recent versions of common bundlers such as esbuild and Vite accept the `with` syntax. Check the version you use and its docs, since support changes over time. If an older tool does not support the attribute, you can switch to `require` in CommonJS code or use a build step that copies the JSON file.

## 89: Where do you use Float16Array in a real project?

Float16Array is useful for machine learning models that store weights in half precision, and for graphics code that sends many values to the GPU. Use it to reduce memory use when you can accept less precision. For normal math in JavaScript, keep using `Float64Array` or regular numbers.

## 90: How do you convert a number to float16 precision?

Use `Math.f16round` to round a number to the nearest value that a 16-bit float can store. The result is still a JavaScript number, so you can store it in any array.

```js
console.log(Math.f16round(1.337)); // 1.3369140625
```

## 91: How do you read a float16 value from a DataView?

Use `getFloat16` with an offset. Pass `true` as the second argument to read little-endian data. Use `setFloat16` to write a value.

```js
const view = new DataView(new ArrayBuffer(2));
view.setFloat16(0, 1.5, true);

console.log(view.getFloat16(0, true)); // 1.5
```

## 92: How do you add a timeout to a promise created with withResolvers?

Create the promise with `withResolvers`, then start a timer that calls `reject` after a delay. Clear the timer when `resolve` runs first.

```js
function withTimeout(ms) {
  const { promise, resolve, reject } = Promise.withResolvers();
  const timer = setTimeout(() => reject(new Error("Timed out")), ms);
  return {
    promise: promise.finally(() => clearTimeout(timer)),
    resolve,
    reject,
  };
}
```

## 93: What is the benefit of Object.groupBy over an array of Maps for grouping JSON data?

`Object.groupBy` returns plain objects, so the result can go straight to `JSON.stringify` without changes. A `Map` needs a conversion first, because `JSON.stringify` does not serialize a `Map`.

## 94: How do you group items and sort the groups in one pass?

Group first, then sort the keys of the result. `Object.groupBy` does not sort the keys for you, so use `Object.keys` and `sort` on the result when order matters.

```js
const groups = Object.groupBy(["pear", "apple", "fig"], (word) => word[0]);

for (const key of Object.keys(groups).sort()) {
  console.log(key, groups[key]);
}
```

## 95: What does a trailing comma inside an iterator helper callback do?

Nothing special. Trailing commas are valid in function calls and parameter lists. The rule is the same as in other JavaScript code, so you can format the chain for readability.

## 96: How do you test code that uses the new Set methods in an older Node.js version?

Use a small helper that does the same work with a loop, and fall back to it when the method is missing. Tests that run on the target version are more reliable than polyfills that may differ in edge cases.

```js
function union(a, b) {
  if (typeof a.union === "function") return a.union(b);
  return new Set([...a, ...b]);
}
```

## 97: What is the risk of using a polyfill for Array.fromAsync?

A polyfill may not match the spec in edge cases, such as how it handles rejected promises or how it stops when an error is thrown. Check the library against the spec tests, and load the polyfill only when the native method is missing.

## 98: How do you run Array.fromAsync with a limit on concurrency?

`Array.fromAsync` does not take a concurrency option. Use a loop with a small pool of promises, or use an async iterator that limits how many tasks run at once, and pass the result to `Array.fromAsync`.

## 99: What is a practical way to compare Math.sumPrecise with normal summing in a test?

Write a test with values that cause rounding errors, then compare the results. Use `Math.sumPrecise` in the test and check that the total is closer to the expected value.

```js
import assert from "node:assert/strict";

const values = [1e20, 1, -1e20];

assert.equal(
  [...values].reduce((a, b) => a + b, 0),
  0,
);
assert.equal(Math.sumPrecise(values), 1);
```

## 100: When would you choose base64 methods on Uint8Array over Buffer?

Use the `Uint8Array` methods when your code runs in both the browser and Node.js, because `Buffer` is only in Node.js. The built-in methods also avoid an extra dependency. Keep `Buffer` when you already use it heavily and only run on the server.

```js
const bytes = Uint8Array.fromBase64("SGVsbG8=");

console.log(new TextDecoder().decode(bytes)); // "Hello"
console.log(bytes.toBase64()); // "SGVsbG8="
```

---

# Advanced Questions (101-150)

## 101: Why does Object.groupBy return a null-prototype object?

Using a null prototype means the group keys never clash with inherited properties such as `constructor`, `toString` or the proto key. If the object had `Object.prototype`, a key like `"constructor"` would read an inherited function instead of an array. The null prototype makes the result a clean dictionary. The trade-off is that you cannot call `hasOwnProperty` on it, so use `Object.hasOwn`.

## 102: What does the spec say about the order of groups from Object.groupBy?

The keys keep the order in which they were first seen, but integer-like keys still come first in ascending order, because that is how plain objects work. For predictable order across all key types, use `Map.groupBy`.

## 103: How would you group a stream of items without holding all of them in memory?

`Object.groupBy` and `Map.groupBy` both need the whole input in memory, because they read the full iterable before they return. For a stream, keep a running `Map` of arrays and add items as they arrive, or flush groups to disk when they grow large. The built-in helpers are for finite data sets.

## 104: How does Promise.withResolvers differ from the deferred pattern in older libraries?

The deferred pattern was a helper function that returned an object with a promise and its resolvers. `Promise.withResolvers` does the same job with a standard method and the same result shape. Libraries that used a custom deferred can switch to the built-in, but they should check whether they rely on extra fields.

## 105: What is the main risk of resolving a promise from outside the executor?

If another part of the code calls `resolve` after the promise was already settled, the second call does nothing. If an error is thrown inside code that owns `reject` and the caller never awaits the promise, you get an unhandled rejection. Always attach a handler or make sure the promise is awaited.

## 106: How does the resizable ArrayBuffer interact with Atomics?

`SharedArrayBuffer` can be growable, which lets its length increase. Atomic operations on a growable shared buffer must check the current length before they read or write. A length change while another thread is reading can make a typed array out of bounds, so code must handle that case with bounds checks.

## 107: What is the difference between resize and transfer for memory use?

`resize` keeps the same buffer object, so existing references see the new length. The engine may reuse the same memory block. `transfer` detaches the old buffer, so the memory moves to a new object, and old references stop working. Choose `transfer` when you want to make sure only one owner exists at a time.

## 108: How do you safely hand a resizable ArrayBuffer to a worker?

Use `postMessage` with the buffer in the transfer list, or use a `SharedArrayBuffer` if both sides must read it at the same time. Transferring a resizable buffer keeps its `maxByteLength`, so the worker can continue to grow it within the same limit.

## 109: How does Atomics.waitAsync work with the event loop?

`waitAsync` does not block. It registers a waiter, and the runtime resolves the promise when another thread calls `Atomics.notify` or the timeout expires. The resolution happens as a task on the event loop, so the thread stays responsive. This is the reason it is allowed on the browser main thread, where `Atomics.wait` throws.

## 110: Why does Atomics.waitAsync need cross-origin isolation in browsers?

`SharedArrayBuffer` was restricted after speculative attacks such as Spectre showed that shared memory can be used to measure precise timing. Browsers allow `SharedArrayBuffer` only on pages that send the `Cross-Origin-Opener-Policy` and `Cross-Origin-Embedder-Policy` headers. Without those, `SharedArrayBuffer` is not defined, and `waitAsync` cannot run on shared memory.

## 111: How does the v flag change the matching engine?

The `v` flag changes the syntax of character classes so they can contain set operations and nested classes. The class is parsed into a set expression and evaluated as set algebra. Properties of strings, such as `\p{RGI_Emoji}`, can match sequences of several code points, so a pattern with them may do more work than a plain `u` pattern. Measure on real input if speed matters.

## 112: Can a regex with the v flag cause catastrophic backtracking?

It can, like any regex with nested quantifiers or many alternatives. Set operations do not add a new kind of backtracking by themselves, but a class that matches many strings can make the search space larger. Test patterns with long inputs and avoid nesting quantifiers around class matches.

## 113: What does the well-formed string check cost?

`isWellFormed` scans the string once. It is O(n) in the string length. Engines can use internal flags for strings that are known to be well formed, so repeated checks can be faster. Do not call it in a tight loop on the same large string without caching the result.

## 114: Why is toWellFormed a copy and not an in-place change?

JavaScript strings are immutable, so `toWellFormed` always returns a new string. If there are no lone surrogates, an engine can return the same string value, but your code should not depend on identity. Compare the results with `===` on the string value.

## 115: How do iterator helpers handle return and throw?

When a consumer stops early, such as after `take` reaches its limit, the helper calls `return` on the source iterator. This lets generators run their `finally` blocks and close files or sockets. If the callback throws, the helper also closes the source. You should not assume the source stays open after a helper chain ends.

## 116: What happens when you put an async iterator in an iterator helper?

Iterator helpers are for synchronous iterators. They do not await promises from an async iterator. For async sources, use `Array.fromAsync` or write a loop with `for await`. Mixing the two produces promises as values, not the resolved results.

## 117: How do the iterator helpers compare to streams in Node.js?

Iterator helpers process items one at a time with no backpressure beyond the consumer pulling items. Node.js streams have buffering, events, and flow control, which matter for I/O. For CPU-bound transforms over in-memory data, helpers are simpler. For network or disk I/O, streams or async iterators with `for await` are usually the better choice.

## 118: What is the performance trade-off of iterator helpers over arrays?

Each helper adds a small call per item, so a chain can be slower than one array pass for small inputs. For large or infinite inputs, the lazy evaluation saves memory and work. Measure the code on real data before you switch every array chain to iterator helpers.

## 119: How do Set methods handle set-like arguments with a broken size?

The spec reads `size` and checks that it is a number. If `size` is not a valid number, the method throws a `TypeError`. Also, the method calls `has` and `keys` on the argument, so a bad implementation can throw or return unexpected values. Validate untrusted set-like objects before you pass them in.

## 120: Why do the Set methods use set-like objects instead of only sets?

Using set-like objects lets you pass a `Map`'s keys or a custom object with `has` and `keys`. This avoids copying data into a new `Set` when you only need a check. It also means the methods can be used with objects from other libraries, as long as they follow the set-like shape.

## 121: What is the complexity of Set.prototype.intersection?

The spec does not fix a complexity for the operation. Engines commonly walk the smaller set and check membership in the larger one, which is fast when `has` is quick. Your code should not depend on a specific order of results.

## 122: How does Promise.try help with error boundaries in layered code?

If each layer wraps its callback with `Promise.try`, a synchronous error in any layer becomes a rejection that the caller handles with one `catch`. Without it, the sync throw may skip a `catch` chain or escape a `then` callback in a surprising way. This keeps error handling consistent across layers.

## 123: Does Promise.try change how stack traces look?

The stack trace of a sync error still points to the function where the error was thrown, so it stays useful. Do not wrap the error in a new object, because that can hide the original stack. Rethrow or pass along the same error object.

## 124: How does RegExp.escape handle Unicode and special whitespace?

`RegExp.escape` is meant for plain text that you put into a pattern. The output is a valid pattern for normal use. If you put the escaped text inside a character class or a `v` mode class, test the result with the flags you use, since those classes have extra reserved characters.

## 125: Why can RegExp.escape not be used for replacement strings?

Replacement strings use `$` patterns, such as `$1` and `$&`. `RegExp.escape` escapes pattern syntax, not replacement syntax. If you want literal text in a replacement, use a function as the replacement or escape `$` yourself.

## 126: How do regex modifiers affect catastrophic backtracking?

Modifiers change flags for one group. They do not change the shape of the pattern, so the backtracking risk is the same as it would be without them. The main risk is readability, so keep modifier groups short.

## 127: What is the security risk of building regular expressions from user input?

A user can supply a pattern with nested quantifiers, which can cause very slow matching. Using `RegExp.escape` turns the input into a literal pattern, which removes the risk for simple search. Still limit the input length and avoid compiling user-provided patterns when you do not need to.

## 128: How do duplicate named groups interact with the replace method?

`replace` passes named groups to a replacement function in the `groups` argument. With duplicate names, only the matched group has a value, and the function must handle `undefined` for the other names. Check each name before you use it.

## 129: How does JSON source text access help with large integers?

The `context.source` value holds the exact digits from the JSON text. A value such as `12345678901234567890` loses precision as a number. With the source text, you can store it as a BigInt or a string without losing digits. This is safe because the reviver receives the original text for primitive values.

## 130: What is a risk of using the reviver source text in untrusted input?

The source text is the raw input, so it can be large. Limit the input size before parsing. Also check the parsed value, because the reviver can return any value, and you should not trust the structure of untrusted JSON without validation.

## 131: How do you import a JSON module from a package with exports fields?

The package must list the JSON file in its `exports` map, and the importer must use the `with` attribute. A file that is not exported cannot be imported, even with the attribute. Check the `exports` field when a JSON import fails with a "not exported" error.

## 132: How does the import attribute affect caching?

The module cache uses the module URL and the attributes together. The same file imported as JavaScript and as JSON is two different module records. This prevents a JSON file from being run as code, and it means you cannot mix the two forms for one file in the same graph.

## 133: What does import attributes validation do for security?

The attribute tells the runtime the expected module type. If the file does not match, the import fails. This prevents a server from sending a script where a JSON file was expected, which helps limit code execution from data files. It is not a full sandbox, so treat JSON input as data and validate it.

## 134: Why is Float16Array useful for machine learning and not for general math?

Half precision saves memory and bandwidth. Machine learning models often accept that loss in weights and activations. For normal application math, the small range and precision of a 16-bit float can cause large errors. Use `Float16Array` only when the data format requires it.

## 135: How does Math.f16round handle values out of range?

Values that are too large become `Infinity`, and very small values become zero or subnormal numbers. `NaN` stays `NaN`. The rounding follows the IEEE 754 rules for half precision, which means it rounds to the nearest value, with ties going to the even digit.

## 136: How do you compare the float16 result with the float32 result in a test?

Compare the two values with a tolerance that matches the 16-bit precision. For a value of about 1, the step size is about 0.001. Check the error is within that step, and test edge cases such as `Infinity` and `NaN`.

## 137: What does the TC39 stage 3 requirement mean for a feature in practice?

At stage 3, the spec text is written, and the committee expects the feature to be accepted once implementations are tested. Browsers may ship it behind a flag or in a preview. The committee can still change the design at stage 3, so code that depends on it should be ready for a rename or a change in behavior.

## 138: What does a feature need to reach stage 4?

A stage 4 proposal has a complete spec text, test262 tests, and at least two implementations. The committee must agree that the proposal is ready. Once a proposal reaches stage 4, it is not expected to change in a backward-incompatible way.

## 139: What is test262 and why does it matter for new features?

test262 is the official conformance test suite for ECMAScript. A proposal usually includes tests in test262 before it reaches stage 4. Engines run these tests, so a feature that passes them behaves the same way across browsers and Node.js.

## 140: How do you check if a feature is shipped in your target browsers?

Check the MDN compatibility table for the feature, then check caniuse or the browser release notes for the exact version. Also use a tool such as the Babel preset or a feature detection test in your build. Keep the minimum browser versions in your project configuration, so the build tool knows what to transpile.

## 141: How do you decide which new features to use in a library that supports older browsers?

Use the feature detection pattern and a build step that transpiles or polyfills what the minimum browser lacks. Avoid features that cannot be polyfilled, such as syntax changes, unless the build tool handles them. Add a test in CI that runs the library on the lowest supported version.

## 142: Can a polyfill fully replace a native ES2024 method?

For many methods, a good polyfill behaves the same in normal use. Some edge cases still differ, such as property order, the exact error messages, or behavior with proxies. Use the native method when it exists, and use the polyfill only when it is missing.

## 143: How do you handle a breaking change in a stage 3 feature used in a library?

Pin the feature behind an internal wrapper, so the rest of the code calls your wrapper. When the proposal changes, you update one file. Remove the wrapper when the feature reaches stage 4 and is shipped in your targets.

## 144: Why do some ES2025 features require a runtime flag in Node.js older versions?

Node.js enables new features when the underlying V8 engine ships them. Some features are behind a flag in older releases. You can check the Node.js changelog or the `node --v8-options` output for the flag name. Upgrade to a current LTS release to avoid the flags.

## 145: How do you test a project that uses ES2026 features across Node.js versions?

Set the Node.js version in your CI matrix to the versions you support, and run the same tests on each one. Use the `engines` field in `package.json` to document the minimum version. Fail the build when a version does not have a feature your code uses.

## 146: How would you migrate a codebase from Date to Temporal?

Start with a wrapper module that converts Date values to Temporal types and back. Move business logic to Temporal in small steps, and test time zone handling with fixed inputs. Keep the old Date code until Temporal is shipped in every runtime you support, or until you have a polyfill that you trust.

## 147: How does the TC39 process affect the choice of a feature for a long-lived project?

Features that reached stage 4 are safe to plan for, because the committee will include them in an edition. Features at stage 2 or 3 may change or be removed. For long-lived code, wrap unstable features and remove the wrapper when the feature is final.

## 148: What is the difference between an ECMAScript edition and the features in an engine?

An edition is the written standard for a year. An engine can ship a feature before or after the edition is published. Some engines ship features early behind flags, and some ship them after the edition. The edition is the reference for what the standard requires, and the MDN compatibility table shows what engines provide.

## 149: How do you describe the TC39 stages in a design review?

Name the stage of each proposal you use, the year you expect it to be final, and the fallback if it changes. For example, say that a feature is stage 4 and shipped in Node.js 22, so it is safe to use. This makes the risk visible to the team.

## 150: Which ES2024 to ES2026 features would you use first in a new Node.js project, and why?

Start with features that are stage 4 and shipped in your Node.js target: `Object.groupBy`, `Promise.withResolvers`, the Set methods, iterator helpers, and `Array.fromAsync`. Use `Promise.try` when your runtime has it. Wait on Temporal until your runtime and tools support it well. Keep each choice behind a small wrapper if you support older versions.
