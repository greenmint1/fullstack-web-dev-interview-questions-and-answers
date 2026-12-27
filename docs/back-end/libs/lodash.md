# Lodash Interview Questions and Answers

_Last updated: December 9, 2026_

150 Lodash interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers target Lodash 4.18.1, the latest version on npm at the time of writing, and they note where the 4.17.x line behaves differently. Examples use JavaScript and Node.js, with imports shown in CommonJS (`require`) or ES modules (`import`) as the question needs.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Lodash?](#1-what-is-lodash)
- [2: How do you install and import Lodash?](#2-how-do-you-install-and-import-lodash)
- [3: What does the Lodash get function do?](#3-what-does-the-lodash-get-function-do)
- [4: How do you give the get function a default value?](#4-how-do-you-give-the-get-function-a-default-value)
- [5: Can the get path include array indexes?](#5-can-the-get-path-include-array-indexes)
- [6: What does the Lodash set function do?](#6-what-does-the-lodash-set-function-do)
- [7: Does the set function create missing objects along the path?](#7-does-the-set-function-create-missing-objects-along-the-path)
- [8: What does the isEqual function compare?](#8-what-does-the-isequal-function-compare)
- [9: What does the isEmpty function check?](#9-what-does-the-isempty-function-check)
- [10: What does the chunk function do?](#10-what-does-the-chunk-function-do)
- [11: What does the uniq function do, and how is uniqBy different?](#11-what-does-the-uniq-function-do-and-how-is-uniqby-different)
- [12: What does the groupBy function return?](#12-what-does-the-groupby-function-return)
- [13: What does the keyBy function return, and what happens with duplicate keys?](#13-what-does-the-keyby-function-return-and-what-happens-with-duplicate-keys)
- [14: What does the pick function do?](#14-what-does-the-pick-function-do)
- [15: What does the omit function do?](#15-what-does-the-omit-function-do)
- [16: What is the difference between pick and pickBy?](#16-what-is-the-difference-between-pick-and-pickby)
- [17: What does the merge function do, and does it change the target?](#17-what-does-the-merge-function-do-and-does-it-change-the-target)
- [18: What does the cloneDeep function do?](#18-what-does-the-clonedeep-function-do)
- [19: How does a shallow copy differ from cloneDeep?](#19-how-does-a-shallow-copy-differ-from-clonedeep)
- [20: What does the debounce function do?](#20-what-does-the-debounce-function-do)
- [21: What does the throttle function do?](#21-what-does-the-throttle-function-do)
- [22: How do you cancel a debounced or throttled function?](#22-how-do-you-cancel-a-debounced-or-throttled-function)
- [23: What does the memoize function do?](#23-what-does-the-memoize-function-do)
- [24: What does the range function produce?](#24-what-does-the-range-function-produce)
- [25: What does the times function do?](#25-what-does-the-times-function-do)
- [26: What does mapValues do?](#26-what-does-mapvalues-do)
- [27: What does mapKeys do?](#27-what-does-mapkeys-do)
- [28: What does the has function check?](#28-what-does-the-has-function-check)
- [29: What does castArray do?](#29-what-does-castarray-do)
- [30: What does compact do?](#30-what-does-compact-do)
- [31: What is the difference between flatten and flattenDeep?](#31-what-is-the-difference-between-flatten-and-flattendeep)
- [32: What does zip do?](#32-what-does-zip-do)
- [33: What is the difference between sortBy and orderBy?](#33-what-is-the-difference-between-sortby-and-orderby)
- [34: What does countBy do?](#34-what-does-countby-do)
- [35: What does sumBy do?](#35-what-does-sumby-do)
- [36: What does find return?](#36-what-does-find-return)
- [37: What does the includes function do?](#37-what-does-the-includes-function-do)
- [38: What does isNil check?](#38-what-does-isnil-check)
- [39: What does isPlainObject check?](#39-what-does-isplainobject-check)
- [40: What does camelCase do?](#40-what-does-camelcase-do)
- [41: What does startCase do?](#41-what-does-startcase-do)
- [42: What does clamp do?](#42-what-does-clamp-do)
- [43: What does random do?](#43-what-does-random-do)
- [44: What does once do?](#44-what-does-once-do)
- [45: What does identity do?](#45-what-does-identity-do)
- [46: What does noop do?](#46-what-does-noop-do)
- [47: What does defaults do?](#47-what-does-defaults-do)
- [48: What do toPairs and fromPairs do?](#48-what-do-topairs-and-frompairs-do)
- [49: What does partition do?](#49-what-does-partition-do)
- [50: What does the flow function do at a basic level?](#50-what-does-the-flow-function-do-at-a-basic-level)

### Moderate Questions (51-100)

- [51: How do the leading and trailing options work in debounce?](#51-how-do-the-leading-and-trailing-options-work-in-debounce)
- [52: What is maxWait in debounce and throttle?](#52-what-is-maxwait-in-debounce-and-throttle)
- [53: When do you pick throttle over debounce?](#53-when-do-you-pick-throttle-over-debounce)
- [54: How do you run a debounced call right away?](#54-how-do-you-run-a-debounced-call-right-away)
- [55: Why do debounced functions in React need stable references?](#55-why-do-debounced-functions-in-react-need-stable-references)
- [56: What does a debounced function return?](#56-what-does-a-debounced-function-return)
- [57: How do you concatenate arrays during a deep merge?](#57-how-do-you-concatenate-arrays-during-a-deep-merge)
- [58: What is the difference between merge and defaultsDeep?](#58-what-is-the-difference-between-merge-and-defaultsdeep)
- [59: How does the mergeWith customizer decide the result?](#59-how-does-the-mergewith-customizer-decide-the-result)
- [60: How do you skip some values in cloneDeepWith?](#60-how-do-you-skip-some-values-in-clonedeepwith)
- [61: How does omitBy differ from omit?](#61-how-does-omitby-differ-from-omit)
- [62: How do you pick a nested property and keep its shape?](#62-how-do-you-pick-a-nested-property-and-keep-its-shape)
- [63: How do you group by a property name?](#63-how-do-you-group-by-a-property-name)
- [64: What are iteratee shorthands?](#64-what-are-iteratee-shorthands)
- [65: How do the property and matchesProperty helpers differ?](#65-how-do-the-property-and-matchesproperty-helpers-differ)
- [66: How do you write a chain with lodash?](#66-how-do-you-write-a-chain-with-lodash)
- [67: What is the difference between implicit and explicit chaining?](#67-what-is-the-difference-between-implicit-and-explicit-chaining)
- [68: What does tap do in a chain?](#68-what-does-tap-do-in-a-chain)
- [69: What does thru do in a chain?](#69-what-does-thru-do-in-a-chain)
- [70: How do you compose functions with flow?](#70-how-do-you-compose-functions-with-flow)
- [71: What is the difference between flow and flowRight?](#71-what-is-the-difference-between-flow-and-flowright)
- [72: How do partial and partialRight work?](#72-how-do-partial-and-partialright-work)
- [73: What does curry do?](#73-what-does-curry-do)
- [74: How do you use a resolver with memoize?](#74-how-do-you-use-a-resolver-with-memoize)
- [75: How do you replace the memoize cache?](#75-how-do-you-replace-the-memoize-cache)
- [76: How does the template function work, and what is the risk?](#76-how-does-the-template-function-work-and-what-is-the-risk)
- [77: How do you use attempt and isError?](#77-how-do-you-use-attempt-and-iserror)
- [78: What do zipObject and zipObjectDeep do?](#78-what-do-zipobject-and-zipobjectdeep-do)
- [79: How do you sort by several fields in different directions?](#79-how-do-you-sort-by-several-fields-in-different-directions)
- [80: How do sumBy and meanBy work with iteratees?](#80-how-do-sumby-and-meanby-work-with-iteratees)
- [81: How do the xxxBy set helpers work?](#81-how-do-the-xxxby-set-helpers-work)
- [82: How does findLast differ from find?](#82-how-does-findlast-differ-from-find)
- [83: How do you build a range with a step or in reverse?](#83-how-do-you-build-a-range-with-a-step-or-in-reverse)
- [84: What is the difference between invert and invertBy?](#84-what-is-the-difference-between-invert-and-invertby)
- [85: How do you read several paths at once with at?](#85-how-do-you-read-several-paths-at-once-with-at)
- [86: What does toPath do?](#86-what-does-topath-do)
- [87: When do you use escapeRegExp?](#87-when-do-you-use-escaperegexp)
- [88: How do you shorten text with truncate?](#88-how-do-you-shorten-text-with-truncate)
- [89: How does capitalize differ from startCase?](#89-how-does-capitalize-differ-from-startcase)
- [90: How do pad and padStart work?](#90-how-do-pad-and-padstart-work)
- [91: What does deburr do?](#91-what-does-deburr-do)
- [92: How do you compare values with a custom rule?](#92-how-do-you-compare-values-with-a-custom-rule)
- [93: What do isObject and isObjectLike check?](#93-what-do-isobject-and-isobjectlike-check)
- [94: How do you take a random sample or shuffle an array?](#94-how-do-you-take-a-random-sample-or-shuffle-an-array)
- [95: How do you use reduce with an object?](#95-how-do-you-use-reduce-with-an-object)
- [96: What does transform do?](#96-what-does-transform-do)
- [97: How do you combine flatMap and uniq?](#97-how-do-you-combine-flatmap-and-uniq)
- [98: How do you use Lodash with TypeScript?](#98-how-do-you-use-lodash-with-typescript)
- [99: How do you use debounce in a Node.js script?](#99-how-do-you-use-debounce-in-a-nodejs-script)
- [100: Why does isEqual sometimes return false for objects that look the same?](#100-why-does-isequal-sometimes-return-false-for-objects-that-look-the-same)

### Advanced Questions (101-150)

- [101: How is lodash/fp different from the main lodash build?](#101-how-is-lodashfp-different-from-the-main-lodash-build)
- [102: Why does lodash/fp limit iteratee arguments to one?](#102-why-does-lodashfp-limit-iteratee-arguments-to-one)
- [103: Why does fp.set take the path first?](#103-why-does-fpset-take-the-path-first)
- [104: How do you compose lodash/fp functions into a pipeline?](#104-how-do-you-compose-lodashfp-functions-into-a-pipeline)
- [105: What is lodash-es and why does tree shaking work with it?](#105-what-is-lodash-es-and-why-does-tree-shaking-work-with-it)
- [106: Why does importing from the main lodash package make bundles large?](#106-why-does-importing-from-the-main-lodash-package-make-bundles-large)
- [107: How does babel-plugin-lodash help?](#107-how-does-babel-plugin-lodash-help)
- [108: What does the sideEffects field do for tree shaking?](#108-what-does-the-sideeffects-field-do-for-tree-shaking)
- [109: How does lazy evaluation work in a lodash chain?](#109-how-does-lazy-evaluation-work-in-a-lodash-chain)
- [110: Which methods take part in lazy evaluation?](#110-which-methods-take-part-in-lazy-evaluation)
- [111: Why can a lazy chain surprise you with side effects?](#111-why-can-a-lazy-chain-surprise-you-with-side-effects)
- [112: How does debounce get its timing?](#112-how-does-debounce-get-its-timing)
- [113: How is throttle built on top of debounce?](#113-how-is-throttle-built-on-top-of-debounce)
- [114: How does cloneDeep handle circular references?](#114-how-does-clonedeep-handle-circular-references)
- [115: What can cloneDeep not copy correctly?](#115-what-can-clonedeep-not-copy-correctly)
- [116: What did CVE-2018-16487 and CVE-2019-10744 affect?](#116-what-did-cve-2018-16487-and-cve-2019-10744-affect)
- [117: How should you guard against prototype pollution in your own code?](#117-how-should-you-guard-against-prototype-pollution-in-your-own-code)
- [118: What was CVE-2020-8203 about?](#118-what-was-cve-2020-8203-about)
- [119: What was CVE-2021-23337 about?](#119-what-was-cve-2021-23337-about)
- [120: What is CVE-2025-13465?](#120-what-is-cve-2025-13465)
- [121: How do you check which lodash version your project uses?](#121-how-do-you-check-which-lodash-version-your-project-uses)
- [122: What is the memory risk with memoize?](#122-what-is-the-memory-risk-with-memoize)
- [123: How does isEqual handle circular structures?](#123-how-does-isequal-handle-circular-structures)
- [124: What is the performance cost of omit with deep paths?](#124-what-is-the-performance-cost-of-omit-with-deep-paths)
- [125: How does groupBy compare with Object.groupBy?](#125-how-does-groupby-compare-with-objectgroupby)
- [126: How does structuredClone compare with cloneDeep?](#126-how-does-structuredclone-compare-with-clonedeep)
- [127: What does Map.groupBy add over Object.groupBy?](#127-what-does-mapgroupby-add-over-objectgroupby)
- [128: How do you group items by a property without lodash?](#128-how-do-you-group-items-by-a-property-without-lodash)
- [129: How do native array methods replace the common lodash helpers?](#129-how-do-native-array-methods-replace-the-common-lodash-helpers)
- [130: How do you replace uniqBy with native code?](#130-how-do-you-replace-uniqby-with-native-code)
- [131: Can optional chaining replace _.get?](#131-can-optional-chaining-replace-_get)
- [132: Why keep debounce when native APIs exist?](#132-why-keep-debounce-when-native-apis-exist)
- [133: What is es-toolkit?](#133-what-is-es-toolkit)
- [134: What is Remeda?](#134-what-is-remeda)
- [135: How does Remeda differ from lodash/fp?](#135-how-does-remeda-differ-from-lodashfp)
- [136: How do you migrate a project away from Lodash?](#136-how-do-you-migrate-a-project-away-from-lodash)
- [137: How do you decide between native code, Lodash, and another library?](#137-how-do-you-decide-between-native-code-lodash-and-another-library)
- [138: How do you measure the cost of lodash in a bundle?](#138-how-do-you-measure-the-cost-of-lodash-in-a-bundle)
- [139: What is the cost of loading lodash in a Node.js server?](#139-what-is-the-cost-of-loading-lodash-in-a-nodejs-server)
- [140: How do you keep heavy lodash work off the main thread in a browser?](#140-how-do-you-keep-heavy-lodash-work-off-the-main-thread-in-a-browser)
- [141: Why does debounce in a React event handler sometimes use old state?](#141-why-does-debounce-in-a-react-event-handler-sometimes-use-old-state)
- [142: Why does a deep merge give surprising results for arrays?](#142-why-does-a-deep-merge-give-surprising-results-for-arrays)
- [143: Does groupBy keep the original order of the items?](#143-does-groupby-keep-the-original-order-of-the-items)
- [144: Why can cloneDeep be slow in a hot loop?](#144-why-can-clonedeep-be-slow-in-a-hot-loop)
- [145: Why can a memoized function return stale results for object arguments?](#145-why-can-a-memoized-function-return-stale-results-for-object-arguments)
- [146: How can a lazy chain surprise you in a library function?](#146-how-can-a-lazy-chain-surprise-you-in-a-library-function)
- [147: How would you choose a lodash version for a published package?](#147-how-would-you-choose-a-lodash-version-for-a-published-package)
- [148: How do you handle a lodash security advisory in a production app?](#148-how-do-you-handle-a-lodash-security-advisory-in-a-production-app)
- [149: When is lodash still a good choice in 2026?](#149-when-is-lodash-still-a-good-choice-in-2026)
- [150: How would you explain the trade-offs of Lodash in an interview?](#150-how-would-you-explain-the-trade-offs-of-lodash-in-an-interview)

---

# Easy Questions (1-50)

## 1: What is Lodash?

Lodash is a utility library for JavaScript that gives you helper functions for common data work. It covers arrays, objects, strings, functions, and type checks, so you do not have to write the same loops and guards again. Many of its functions cover edge cases that are easy to get wrong by hand, such as `null` values in a path or circular references in a copy.

## 2: How do you install and import Lodash?

Install it with `npm install lodash`. You can load the whole library or only the functions you need.

```javascript
// Whole library (CommonJS)
const _ = require("lodash");

// Whole library (ES modules)
import _ from "lodash";

// One function from the per-method build
const debounce = require("lodash/debounce");
```

## 3: What does the Lodash get function do?

`_.get(object, path, defaultValue)` reads a value from a nested object without throwing when a part of the path is missing. The path can be a dotted string or an array.

```javascript
const user = { profile: { address: { city: "Tbilisi" } } };

_.get(user, "profile.address.city"); // 'Tbilisi'
_.get(user, "profile.phone"); // undefined
_.get(user, ["profile", "address", "city"]); // 'Tbilisi'
```

## 4: How do you give the get function a default value?

Pass a third argument. Lodash returns it when the resolved value is `undefined`. It does not replace `null` or other falsy values, so check your data before you rely on it.

```javascript
_.get({ theme: null }, "theme", "light"); // null (not 'light')
_.get({}, "theme", "light"); // 'light'
```

## 5: Can the get path include array indexes?

Yes. Use bracket syntax in the string or put the index in the array form.

```javascript
const data = { items: [{ id: 7 }] };

_.get(data, "items[0].id"); // 7
_.get(data, ["items", "0", "id"]); // 7
```

## 6: What does the Lodash set function do?

`_.set(object, path, value)` writes a value at a nested path and changes the object you pass in. It returns that same object.

```javascript
const settings = {};
_.set(settings, "editor.fontSize", 14);
console.log(settings); // { editor: { fontSize: 14 } }
```

## 7: Does the set function create missing objects along the path?

Yes. If a part of the path does not exist, `_.set` creates it. If the next key is a number, it creates an array instead of an object.

```javascript
const obj = {};
_.set(obj, "list[2].name", "x");
console.log(obj.list.length); // 3
console.log(Array.isArray(obj.list)); // true
```

## 8: What does the isEqual function compare?

`_.isEqual(value, other)` does a deep comparison. It compares the contents of objects and arrays, handles `Date`, `RegExp`, `Map`, `Set`, and typed arrays, and treats `NaN` as equal to `NaN`. It does not compare functions by their code, so two different functions are not equal.

```javascript
_.isEqual({ a: [1, 2] }, { a: [1, 2] }); // true
_.isEqual(NaN, NaN); // true
_.isEqual(
  () => 1,
  () => 1,
); // false
```

## 9: What does the isEmpty function check?

`_.isEmpty(value)` returns `true` for `null`, `undefined`, `''`, empty arrays, empty objects with no own enumerable keys, empty `Map` and `Set`, and other empty collections. For numbers and booleans it returns `true` as well, because they have no contents to count.

```javascript
_.isEmpty([]); // true
_.isEmpty({ a: 1 }); // false
_.isEmpty(42); // true
```

## 10: What does the chunk function do?

`_.chunk(array, size)` splits an array into smaller arrays of the given size. The last chunk holds the remaining items, and it can be shorter than the others.

```javascript
_.chunk(["a", "b", "c", "d", "e"], 2);
// [['a', 'b'], ['c', 'd'], ['e']]
```

## 11: What does the uniq function do, and how is uniqBy different?

`_.uniq` removes duplicate primitive values and keeps the first occurrence. `_.uniqBy(array, iteratee)` removes duplicates based on the value that the iteratee returns for each item, which is useful for objects.

```javascript
_.uniq([1, 2, 1, 3]); // [1, 2, 3]

const users = [{ id: 1 }, { id: 1 }, { id: 2 }];
_.uniqBy(users, "id"); // [{ id: 1 }, { id: 2 }]
```

## 12: What does the groupBy function return?

`_.groupBy(collection, iteratee)` returns an object. Each key is the value the iteratee returned, and each value is an array of the items that share that key.

```javascript
_.groupBy(["one", "two", "three"], "length");
// { 3: ['one', 'two'], 5: ['three'] }
```

## 13: What does the keyBy function return, and what happens with duplicate keys?

`_.keyBy(collection, iteratee)` returns an object that maps each key to a single item. If two items produce the same key, the last one wins, so the earlier one is lost. Use `groupBy` when you need every item.

```javascript
const users = [
  { id: "a", name: "Nino" },
  { id: "a", name: "Luka" },
];
_.keyBy(users, "id"); // { a: { id: 'a', name: 'Luka' } }
```

## 14: What does the pick function do?

`_.pick(object, paths)` returns a new object that holds only the listed keys. Paths can be nested, and missing paths are skipped.

```javascript
const user = {
  id: 1,
  name: "Ana",
  password: "secret",
  address: { city: "Kutaisi", zip: "4600" },
};

_.pick(user, ["id", "name", "address.city"]);
// { id: 1, name: 'Ana', address: { city: 'Kutaisi' } }
```

## 15: What does the omit function do?

`_.omit(object, paths)` returns a new object without the listed keys. It does not change the original object. It also accepts nested paths.

```javascript
const user = { id: 1, password: "secret" };
_.omit(user, ["password"]); // { id: 1 }
console.log(user.password); // 'secret' (unchanged)
```

## 16: What is the difference between pick and pickBy?

`pick` takes a list of keys. `pickBy(object, predicate)` takes a function that receives each value and key, and keeps the entries where the function returns a truthy value.

```javascript
const prices = { apple: 3, pear: 0, plum: 5 };
_.pickBy(prices, (value) => value > 0); // { apple: 3, plum: 5 }
```

## 17: What does the merge function do, and does it change the target?

`_.merge(target, ...sources)` copies the properties of the sources into the target, recursively for nested objects. It changes the target and returns it. Arrays are merged by index, not concatenated, which surprises many people.

```javascript
const a = { list: [1, 2], nested: { x: 1 } };
_.merge(a, { list: [9], nested: { y: 2 } });
// { list: [9, 2], nested: { x: 1, y: 2 } }
```

## 18: What does the cloneDeep function do?

`_.cloneDeep(value)` makes a recursive copy of an object or array. The copy shares no nested objects with the original, and it handles circular references. It is slower than a shallow copy, so use it only when you need full independence.

```javascript
const original = { tags: ["a"], meta: { views: 3 } };
const copy = _.cloneDeep(original);

copy.meta.views = 10;
console.log(original.meta.views); // 3
```

## 19: How does a shallow copy differ from cloneDeep?

A shallow copy, such as `{ ...obj }` or `[...arr]`, copies only the top level. Nested objects are still shared between the copy and the original. `cloneDeep` copies every nested level.

```javascript
const a = { inner: { n: 1 } };
const shallow = { ...a };
shallow.inner.n = 2;
console.log(a.inner.n); // 2 (shared)
```

## 20: What does the debounce function do?

`_.debounce(func, wait, options)` returns a wrapped function that runs `func` only after calls stop for `wait` milliseconds. Each new call restarts the timer. It is a common fix for search boxes and window resize handlers.

```javascript
const search = _.debounce((text) => console.log("search", text), 300);

search("l");
search("lo");
search("lod"); // only this call runs, about 300 ms after the last one
```

## 21: What does the throttle function do?

`_.throttle(func, wait, options)` runs `func` at most once every `wait` milliseconds. Unlike debounce, it keeps running during a long stream of calls, which suits scroll and pointer move handlers.

```javascript
const onScroll = _.throttle(() => console.log("position", window.scrollY), 200);
window.addEventListener("scroll", onScroll);
```

## 22: How do you cancel a debounced or throttled function?

Both return a function with a `cancel` method. Calling `cancel()` drops the pending call. Call `flush()` to run the pending call right away.

```javascript
const save = _.debounce(() => console.log("saved"), 500);

save();
save.cancel(); // the pending call never runs
```

## 23: What does the memoize function do?

`_.memoize(func, resolver)` caches the results of a function. By default the first argument is the cache key, so a repeated call with the same first argument returns the stored result.

```javascript
const slowSquare = (n) => {
  console.log("computing", n);
  return n * n;
};

const fastSquare = _.memoize(slowSquare);
fastSquare(4); // computing 4, returns 16
fastSquare(4); // returns 16 from the cache
```

## 24: What does the range function produce?

`_.range(start, end, step)` returns an array of numbers. The end value is not included. With one argument, `range` starts at 0.

```javascript
_.range(4); // [0, 1, 2, 3]
_.range(1, 5); // [1, 2, 3, 4]
_.range(0, 10, 3); // [0, 3, 6, 9]
_.range(4, 0, -1); // [4, 3, 2, 1]
```

## 25: What does the times function do?

`_.times(n, iteratee)` calls the iteratee `n` times and collects the results in an array. The iteratee receives the index.

```javascript
_.times(3, (i) => `item-${i}`); // ['item-0', 'item-1', 'item-2']
```

## 26: What does mapValues do?

`_.mapValues(object, iteratee)` builds a new object with the same keys, where each value is the result of the iteratee. The iteratee receives the value, the key, and the object.

```javascript
_.mapValues({ a: 1, b: 2 }, (n) => n * 10); // { a: 10, b: 20 }
```

## 27: What does mapKeys do?

`_.mapKeys(object, iteratee)` builds a new object with the same values, where each key is the result of the iteratee.

```javascript
_.mapKeys({ firstName: "Nino" }, (value, key) => key.toLowerCase());
// { firstname: 'Nino' }
```

## 28: What does the has function check?

`_.has(object, path)` checks whether the object has the path as its own property. It does not look up the prototype chain, so inherited properties return `false`.

```javascript
_.has({ a: { b: 1 } }, "a.b"); // true
_.has(Object.create({ inherited: 1 }), "inherited"); // false
```

## 29: What does castArray do?

`_.castArray(value)` wraps a single value in an array. If the value is already an array, it returns the same array. With no arguments, it returns an empty array.

```javascript
_.castArray(1); // [1]
_.castArray([1, 2]); // [1, 2] (same array)
_.castArray(); // []
```

## 30: What does compact do?

`_.compact(array)` removes falsy values from an array. Falsy values are `false`, `null`, `0`, `''`, `undefined`, and `NaN`.

```javascript
_.compact([0, 1, false, 2, "", 3, null, NaN]); // [1, 2, 3]
```

## 31: What is the difference between flatten and flattenDeep?

`_.flatten` removes one level of nesting. `_.flattenDeep` removes all levels. Native `Array.prototype.flat` does the same work, with `flat(Infinity)` as the deep version.

```javascript
_.flatten([1, [2, [3]]]); // [1, 2, [3]]
_.flattenDeep([1, [2, [3]]]); // [1, 2, 3]
```

## 32: What does zip do?

`_.zip(...arrays)` groups the items at the same index from each array into a new array. If the arrays have different lengths, the missing spots become `undefined`.

```javascript
_.zip(["a", "b"], [1, 2, 3]);
// [['a', 1], ['b', 2], [undefined, 3]]
```

## 33: What is the difference between sortBy and orderBy?

`sortBy(collection, iteratees)` sorts in ascending order only. `orderBy(collection, iteratees, orders)` lets you choose `'asc'` or `'desc'` for each key. Both return a new array.

```javascript
const people = [
  { name: "Ana", age: 30 },
  { name: "Luka", age: 25 },
];

_.orderBy(people, ["age"], ["desc"]); // Ana first
```

## 34: What does countBy do?

`_.countBy(collection, iteratee)` returns an object that counts how many items produce each key.

```javascript
_.countBy(["one", "two", "three"], "length"); // { 3: 2, 5: 1 }
```

## 35: What does sumBy do?

`_.sumBy(collection, iteratee)` adds up the values that the iteratee returns for each item. It returns `0` for an empty collection.

```javascript
const cart = [{ price: 10 }, { price: 2.5 }];
_.sumBy(cart, "price"); // 12.5
```

## 36: What does find return?

`_.find(collection, predicate)` returns the first item that matches the predicate, or `undefined` when nothing matches. Use `_.findIndex` when you need the position.

```javascript
const users = [{ id: 1 }, { id: 2 }];
_.find(users, { id: 2 }); // { id: 2 }
_.findIndex(users, { id: 2 }); // 1
```

## 37: What does the includes function do?

`_.includes(collection, value)` checks whether a value is in an array, a string, or the values of an object. For strings it works like a substring check.

```javascript
_.includes([1, 2, 3], 2); // true
_.includes("lodash", "dash"); // true
_.includes({ a: 1, b: 2 }, 2); // true
```

## 38: What does isNil check?

`_.isNil(value)` returns `true` only for `null` and `undefined`. It does not treat `0`, `''`, or `false` as nil.

```javascript
_.isNil(null); // true
_.isNil(undefined); // true
_.isNil(0); // false
```

## 39: What does isPlainObject check?

`_.isPlainObject(value)` returns `true` for objects created with `{}`, `new Object()`, or `Object.create(null)`. It returns `false` for class instances, arrays, and functions.

```javascript
_.isPlainObject({}); // true
_.isPlainObject([]); // false
_.isPlainObject(new Date()); // false
```

## 40: What does camelCase do?

`_.camelCase(string)` splits a string into words and joins them in camel case. It handles spaces, dashes, underscores, and changes in letter case.

```javascript
_.camelCase("Foo Bar"); // 'fooBar'
_.camelCase("user-profile_id"); // 'userProfileId'
```

## 41: What does startCase do?

`_.startCase(string)` splits a string into words, capitalizes the first letter of each word, and joins them with spaces.

```javascript
_.startCase("--foo-bar--"); // 'Foo Bar'
_.startCase("userId"); // 'User Id'
```

## 42: What does clamp do?

`_.clamp(number, lower, upper)` returns the number limited to the range. If the number is below `lower`, it returns `lower`. If it is above `upper`, it returns `upper`.

```javascript
_.clamp(-10, -5, 5); // -5
_.clamp(3, -5, 5); // 3
_.clamp(12, -5, 5); // 5
```

## 43: What does random do?

`_.random(lower, upper, floating)` returns a random number between the two bounds. Without `floating`, it returns an integer when both bounds are integers. With `floating` set to `true`, it can return a decimal.

```javascript
_.random(1, 6); // an integer from 1 to 6
_.random(0, 1, true); // a decimal from 0 to 1
```

## 44: What does once do?

`_.once(func)` returns a function that calls `func` only on the first call. Later calls return the result of the first call.

```javascript
const init = _.once(() => {
  console.log("connecting");
  return 42;
});

init(); // logs 'connecting', returns 42
init(); // returns 42, no log
```

## 45: What does identity do?

`_.identity(value)` returns the value it gets. It is useful as a default function, for example when a helper accepts an optional transform.

```javascript
const items = [0, 1, 2];
_.filter(items, _.identity); // [1, 2]
```

## 46: What does noop do?

`_.noop` is a function that does nothing and returns `undefined`. Use it as a default callback so the caller does not need to check for `undefined` first.

```javascript
function run(task, onDone = _.noop) {
  task();
  onDone();
}
```

## 47: What does defaults do?

`_.defaults(object, ...sources)` copies properties from the sources into the object, but only for keys that are `undefined` on the object. It changes the object you pass in.

```javascript
const options = { retries: 3 };
_.defaults(options, { retries: 1, timeout: 500 });
// { retries: 3, timeout: 500 }
```

## 48: What do toPairs and fromPairs do?

`_.toPairs(object)` turns an object into an array of `[key, value]` pairs. `_.fromPairs(pairs)` does the reverse. Native `Object.entries` and `Object.fromEntries` do the same jobs.

```javascript
_.toPairs({ a: 1 }); // [['a', 1]]
_.fromPairs([["a", 1]]); // { a: 1 }
```

## 49: What does partition do?

`_.partition(collection, predicate)` returns two arrays. The first holds the items where the predicate is truthy, and the second holds the rest.

```javascript
_.partition([1, 2, 3, 4], (n) => n % 2 === 0);
// [[2, 4], [1, 3]]
```

## 50: What does the flow function do at a basic level?

`_.flow(...functions)` returns a new function that runs the given functions from left to right. The output of each function becomes the input of the next one.

```javascript
const shout = _.flow([_.trim, _.toUpper, (s) => s + "!"]);
shout("  hello "); // 'HELLO!'
```

# Moderate Questions (51-100)

## 51: How do the leading and trailing options work in debounce?

By default `debounce` calls the function on the trailing edge, after the wait time passes with no new calls. Set `leading: true` to call it right away on the first call, and `trailing: false` to skip the call at the end. Using both at once fires immediately and again after the quiet period, but only if there were extra calls in between.

```javascript
const log = _.debounce(() => console.log("fired"), 300, {
  leading: true,
  trailing: false,
});

log(); // fires now
log(); // ignored until 300 ms of quiet
```

## 52: What is maxWait in debounce and throttle?

`maxWait` sets the longest time a debounced function can wait before it must run, even when calls keep coming. It stops a debounced function from never running during constant input. `throttle` uses the same idea internally, with `maxWait` set to the wait time.

```javascript
const update = _.debounce(render, 100, { maxWait: 500 });
// Calls during a long typing burst still run at least every 500 ms
```

## 53: When do you pick throttle over debounce?

Pick debounce when you want one call after the user stops, such as a search request after typing. Pick throttle when you want regular updates during a continuous action, such as updating a progress indicator while scrolling. A throttled handler can run many times in one second, so keep its work small.

## 54: How do you run a debounced call right away?

Call `flush()`. It runs the pending call immediately and returns its result. Use it when the page is about to unload and you need the last save to happen now.

```javascript
const save = _.debounce(persist, 1000);

window.addEventListener("beforeunload", () => save.flush());
```

## 55: Why do debounced functions in React need stable references?

Each render can create a new debounced function, so the timer from the old one is not cleared. The fix is to create the debounced function once and keep it across renders with `useMemo` or `useRef`, then cancel it when the component unmounts.

```javascript
const onSearch = useMemo(
  () => _.debounce((text) => fetchResults(text), 300),
  [],
);

useEffect(() => () => onSearch.cancel(), [onSearch]);
```

## 56: What does a debounced function return?

It returns the result of the last time `func` actually ran, not the result of the current call. The first calls may return `undefined` because the function has not run yet. This matters when a caller expects a value back from each call.

## 57: How do you concatenate arrays during a deep merge?

`_.merge` replaces or merges arrays by index. Use `_.mergeWith` with a customizer that concatenates when both values are arrays.

```javascript
const concatArrays = (objValue, srcValue) => {
  if (Array.isArray(objValue)) {
    return objValue.concat(srcValue);
  }
  return undefined; // let merge handle it
};

const result = _.mergeWith({ tags: ["a"] }, { tags: ["b"] }, concatArrays);
// { tags: ['a', 'b'] }
```

## 58: What is the difference between merge and defaultsDeep?

`merge` copies source values over the target, so source values win. `defaultsDeep` fills in only the values that are `undefined` in the target, so the target values win. Use `defaultsDeep` for applying default config to user config.

```javascript
const defaults = { db: { host: "localhost", port: 5432 } };
const userConfig = { db: { host: "db.internal" } };

_.defaultsDeep(userConfig, defaults);
// { db: { host: 'db.internal', port: 5432 } }
```

## 59: How does the mergeWith customizer decide the result?

The customizer receives the target value, the source value, the key, and the objects. If it returns a value other than `undefined`, that value is used. If it returns `undefined`, lodash does the default merge for that key.

## 60: How do you skip some values in cloneDeepWith?

`_.cloneDeepWith(value, customizer)` calls the customizer for each value. Return the original value to keep the same reference. Return `undefined` to let lodash clone it normally.

```javascript
const connection = { url: "postgres://x", socket: new Socket() };

const copy = _.cloneDeepWith(connection, (value) => {
  if (value instanceof Socket) return value; // keep reference
});
```

Here `Socket` stands in for any class that should not be copied.

## 61: How does omitBy differ from omit?

`omit` takes a list of keys or paths. `omitBy(object, predicate)` takes a function that receives each value and key, and removes the entries where the function returns truthy. Use `omitBy` to drop all `null` or `undefined` values.

```javascript
_.omitBy({ a: 1, b: null, c: undefined }, _.isNil); // { a: 1 }
```

## 62: How do you pick a nested property and keep its shape?

`_.pick` keeps the nested path in the result, so `pick(obj, 'a.b')` returns `{ a: { b: ... } }`. This is useful for building small API payloads from larger records.

```javascript
const order = { id: 9, customer: { name: "Ana", email: "a@example.com" } };
_.pick(order, "customer.name"); // { customer: { name: 'Ana' } }
```

## 63: How do you group by a property name?

Pass the property name as a string, which lodash turns into a function that reads that property. This is shorthand for `item => item.role`.

```javascript
const users = [
  { name: "Ana", role: "admin" },
  { name: "Luka", role: "editor" },
  { name: "Nino", role: "admin" },
];

_.groupBy(users, "role");
// { admin: [{ name: 'Ana', ... }, { name: 'Nino', ... }], editor: [...] }
```

## 64: What are iteratee shorthands?

Lodash functions that take an iteratee accept three shorthands. A string reads a property (`'age'`), an object checks for matching properties (`{ active: true }`), and a two-item array checks one property against a value (`['role', 'admin']`). They work in `sortBy`, `uniqBy`, `groupBy`, `find`, and others.

```javascript
_.find(users, ["role", "admin"]); // first admin
_.find(users, { role: "editor" }); // first editor
```

## 65: How do the property and matchesProperty helpers differ?

`_.property(path)` returns a function that reads a value at the path. `_.matchesProperty(path, value)` returns a function that checks whether the value at the path equals the given value. Both are handy for passing to `filter`, `find`, or `sortBy`.

```javascript
const readName = _.property("name");
const isAdmin = _.matchesProperty("role", "admin");

users.filter(isAdmin).map(readName);
```

## 66: How do you write a chain with lodash?

Wrap the value with `_.chain`, call the methods you want, then finish with `.value()`. Each method returns a chain object until you call `.value()`.

```javascript
const names = _.chain(users)
  .filter({ role: "admin" })
  .map("name")
  .sortBy()
  .value();

// ['Ana', 'Nino']
```

## 67: What is the difference between implicit and explicit chaining?

Explicit chaining starts with `_.chain(value)` and needs `.value()` at the end. Implicit chaining starts with `_(value)`, and lodash unwraps the result when a method returns a plain value, such as `head` or `sum`. Explicit chaining is clearer when you want the same chain shape every time.

```javascript
_([3, 1, 2])
  .map((n) => n * 2)
  .head(); // 6 (implicit, no .value())
_.chain([3, 1, 2])
  .map((n) => n * 2)
  .head()
  .value(); // 6 (explicit)
```

## 68: What does tap do in a chain?

`_.tap(value, interceptor)` runs a function on the value in the middle of a chain and then returns the value unchanged. It is useful for logging or checking data without breaking the chain.

```javascript
_.chain([1, 2, 3])
  .map((n) => n * 2)
  .tap((items) => console.log("mapped", items))
  .sum()
  .value(); // 12
```

## 69: What does thru do in a chain?

`_.thru(value, interceptor)` passes the value to the interceptor and returns the interceptor's result. Use it to run a plain function as one step of a chain.

```javascript
_.chain("  hello  ")
  .trim()
  .thru((s) => s.toUpperCase() + "!")
  .value(); // 'HELLO!'
```

## 70: How do you compose functions with flow?

Pass the functions to `_.flow`. It returns a new function that runs them left to right. This is a clean way to build a data pipeline without a chain object.

```javascript
const normalizeEmail = _.flow([_.trim, _.toLower]);

normalizeEmail("  Ana@Example.COM "); // 'ana@example.com'
```

## 71: What is the difference between flow and flowRight?

`flow` runs functions from left to right. `_.flowRight` runs them from right to left, like function composition in math. Pick the one that reads better for your team and be consistent.

```javascript
const addOne = (n) => n + 1;
const double = (n) => n * 2;

_.flow([addOne, double])(3); // 8
_.flowRight([addOne, double])(3); // 7
```

## 72: How do partial and partialRight work?

`_.partial(func, ...args)` returns a function with some arguments already filled in. `_.partial.placeholder` (the lodash `_` placeholder) marks positions that the caller fills in later.

```javascript
const greet = (greeting, name) => `${greeting}, ${name}`;

const sayHello = _.partial(greet, "Hello");
sayHello("Nino"); // 'Hello, Nino'

const fillSecond = _.partial(greet, _.partial.placeholder, "Nino");
fillSecond("Hi"); // 'Hi, Nino'
```

## 73: What does curry do?

`_.curry(func, arity)` returns a function that collects arguments across calls until it has the number it needs. The arity defaults to the function's `length`, so default parameters and rest parameters can change the result.

```javascript
const add = _.curry((a, b, c) => a + b + c);

add(1)(2)(3); // 6
add(1, 2)(3); // 6
```

## 74: How do you use a resolver with memoize?

Pass a second function. It receives the same arguments as the original function and returns the cache key. Use it when the first argument is not a good key, such as when you need two arguments to form the key.

```javascript
const getPrice = _.memoize(
  (productId, currency) => fetchPrice(productId, currency),
  (productId, currency) => `${productId}:${currency}`,
);
```

Here `fetchPrice` stands in for your own lookup function.

## 75: How do you replace the memoize cache?

Lodash exposes the cache as `memoize.Cache`. Setting it to `WeakMap` before you create memoized functions lets cached entries go away when their object keys are no longer used elsewhere. The keys must be objects, so this only works for object arguments.

```javascript
_.memoize.Cache = WeakMap;

const describe = _.memoize((user) => `${user.name} (${user.role})`);
```

Change `memoize.Cache` before you create the memoized function, because the cache type is picked up when the function is created.

## 76: How does the template function work, and what is the risk?

`_.template(string, options)` compiles a string with placeholders into a function. `<%= %>` inserts an escaped value, `<%- %>` inserts raw HTML, and `<% %>` runs code. Never compile a template string that comes from users, because the `variable` option and the evaluate blocks run JavaScript. This is the root of the 2021 command injection issue.

```javascript
const greet = _.template("Hello, <%= name %>!");
greet({ name: "Nino" }); // 'Hello, Nino!'
```

## 77: How do you use attempt and isError?

`_.attempt(func, ...args)` calls the function and returns its result. If the function throws, it returns the error object instead of throwing. Use `_.isError` to check the result.

```javascript
const parsed = _.attempt(JSON.parse, "{bad json");

if (_.isError(parsed)) {
  console.log("could not parse:", parsed.message);
}
```

## 78: What do zipObject and zipObjectDeep do?

`_.zipObject(props, values)` builds an object from a list of keys and a list of values. `_.zipObjectDeep(paths, values)` does the same, but the keys can be paths, which creates nested objects. Older 4.17.x versions before 4.17.20 let the path set the proto key, so keep the lodash version current.

```javascript
_.zipObject(["a", "b"], [1, 2]); // { a: 1, b: 2 }
_.zipObjectDeep(["x.y", "x.z"], [1, 2]); // { x: { y: 1, z: 2 } }
```

## 79: How do you sort by several fields in different directions?

Pass arrays of iteratees and orders to `_.orderBy`. Each order applies to the matching iteratee.

```javascript
const people = [
  { name: "Ana", team: "blue", score: 8 },
  { name: "Luka", team: "blue", score: 9 },
  { name: "Nino", team: "red", score: 7 },
];

_.orderBy(people, ["team", "score"], ["asc", "desc"]);
// blue team first, higher score first inside each team
```

## 80: How do sumBy and meanBy work with iteratees?

Both accept a property name, a function, or a shorthand. `_.meanBy` divides the total by the count, and it returns `NaN` for an empty array.

```javascript
const orders = [{ total: 20 }, { total: 30 }];

_.sumBy(orders, "total"); // 50
_.meanBy(orders, (o) => o.total); // 25
```

## 81: How do the xxxBy set helpers work?

`_.differenceBy`, `_.intersectionBy`, `_.unionBy`, and `_.xorBy` take an iteratee as the last argument. The comparison uses the iteratee's result, so you can compare objects by one field.

```javascript
const oldIds = [{ id: 1 }, { id: 2 }];
const newIds = [{ id: 2 }, { id: 3 }];

_.differenceBy(newIds, oldIds, "id"); // [{ id: 3 }]
_.intersectionBy(newIds, oldIds, "id"); // [{ id: 2 }]
```

## 82: How does findLast differ from find?

`_.findLast` searches from the end of the collection and returns the last match. `_.findLastIndex` returns its index. Native `Array.prototype.findLast` does the same job in modern runtimes.

```javascript
_.findLast([1, 2, 3, 4], (n) => n % 2 === 1); // 3
```

## 83: How do you build a range with a step or in reverse?

Pass a step as the third argument. A negative step counts down, and the start and end values work the same way as before.

```javascript
_.range(0, 20, 5); // [0, 5, 10, 15]
_.range(5, 0, -2); // [5, 3, 1]
```

## 84: What is the difference between invert and invertBy?

`_.invert(object)` swaps keys and values. If two keys share a value, only the last key stays. `_.invertBy(object)` puts the keys in arrays, so no key is lost.

```javascript
_.invert({ a: 1, b: 2 }); // { 1: 'a', 2: 'b' }
_.invertBy({ a: 1, b: 1 }); // { 1: ['a', 'b'] }
```

## 85: How do you read several paths at once with at?

`_.at(object, paths)` returns an array of values at the listed paths, in the same order.

```javascript
const data = { a: [{ b: 2 }], c: 3 };
_.at(data, ["a[0].b", "c"]); // [2, 3]
```

## 86: What does toPath do?

`_.toPath(string)` splits a path string into an array of keys. Use it when you need to store or check the parts of a path yourself.

```javascript
_.toPath("a[0].b"); // ['a', '0', 'b']
```

## 87: When do you use escapeRegExp?

Use `_.escapeRegExp(string)` when user input becomes part of a regular expression. It escapes characters such as `.` and `*` so they match literally.

```javascript
const query = "price (usd)";
const pattern = new RegExp(_.escapeRegExp(query), "i");
pattern.test("Price (USD) list"); // true
```

## 88: How do you shorten text with truncate?

`_.truncate(string, options)` cuts the string to the length and adds an omission marker. The `separator` option cuts at the last matching word boundary.

```javascript
_.truncate("lodash helps with arrays", { length: 15 });
// 'lodash helps...'

_.truncate("lodash helps with arrays", { length: 15, separator: " " });
// 'lodash helps...'
```

## 89: How does capitalize differ from startCase?

`_.capitalize` uppercases the first letter and lowercases the rest of the string. It does not split words. `_.startCase` splits words and capitalizes each one.

```javascript
_.capitalize("FRED"); // 'Fred'
_.startCase("FRED smith"); // 'Fred Smith'
```

## 90: How do pad and padStart work?

`_.pad(string, length, chars)` adds characters to both sides to reach the length. `_.padStart` adds them to the start only, which suits numbers in tables. Native `String.prototype.padStart` covers the same case.

```javascript
_.padStart("7", 3, "0"); // '007'
_.pad("ab", 6, "-"); // '--ab--'
```

## 91: What does deburr do?

`_.deburr(string)` removes accents and similar marks from Latin letters. It is useful for search keys and slugs.

```javascript
_.deburr("déjà vu"); // 'deja vu'
```

## 92: How do you compare values with a custom rule?

Use `_.isEqualWith(value, other, customizer)`. The customizer returns `true` or `false` for values it handles, and `undefined` to let lodash compare them.

```javascript
const sameId = (a, b) => {
  if (a && b && "id" in a && "id" in b) {
    return a.id === b.id;
  }
  return undefined;
};

_.isEqualWith({ id: 1, name: "x" }, { id: 1, name: "y" }, sameId); // true
```

## 93: What do isObject and isObjectLike check?

`_.isObject(value)` returns `true` for anything that is an object in the JavaScript sense, including arrays and functions. `_.isObjectLike(value)` returns `true` for values that are non-null and have type `object`, so functions return `false`.

```javascript
_.isObject([]); // true
_.isObject(() => {}); // true
_.isObjectLike(() => {}); // false
```

## 94: How do you take a random sample or shuffle an array?

`_.sample(collection)` returns one random item. `_.sampleSize(collection, n)` returns `n` unique random items. `_.shuffle(collection)` returns a new shuffled array and leaves the original alone.

```javascript
_.sample(["a", "b", "c"]); // one of them
_.sampleSize([1, 2, 3, 4], 2); // two unique items
_.shuffle([1, 2, 3]); // a new array in random order
```

## 95: How do you use reduce with an object?

`_.reduce(collection, iteratee, accumulator)` works on objects too. The iteratee receives the accumulator, the value, and the key.

```javascript
const totals = { apples: 3, pears: 2 };

_.reduce(totals, (sum, count) => sum + count, 0); // 5
```

## 96: What does transform do?

`_.transform(object, iteratee, accumulator)` builds up a new object or array with mutations on the accumulator. It is a lower-level tool than `reduce`, and most code is clearer with `mapValues` or `reduce`.

```javascript
const scores = { ana: 8, luka: 9 };

_.transform(
  scores,
  (result, value, key) => {
    if (value >= 9) result[key] = "top";
  },
  {},
);
// { luka: 'top' }
```

## 97: How do you combine flatMap and uniq?

`_.flatMap` maps each item to an array and joins the results into one array. Pass that to `_.uniq` to remove repeated values.

```javascript
const orders = [{ items: ["pen", "pad"] }, { items: ["pen", "ink"] }];

_.uniq(_.flatMap(orders, "items")); // ['pen', 'pad', 'ink']
```

## 98: How do you use Lodash with TypeScript?

Install the type package with `npm install --save-dev @types/lodash`. The types match the full build, so `import { debounce } from 'lodash'` works with the same names. Make sure the types version matches the lodash version your project uses, or you may see types for functions that do not exist at runtime.

## 99: How do you use debounce in a Node.js script?

Debounce works in Node.js because it only uses timers. A common use is to batch file writes so that a burst of changes causes one write.

```javascript
const fs = require("node:fs");
const _ = require("lodash");

const writeConfig = _.debounce(
  (data) => {
    fs.writeFileSync("config.json", JSON.stringify(data));
  },
  500,
  { maxWait: 2000 },
);

writeConfig({ theme: "dark" });
writeConfig({ theme: "light" }); // only one write happens
```

Call `writeConfig.flush()` before the process exits, so the last pending write is not lost.

## 100: Why does isEqual sometimes return false for objects that look the same?

`isEqual` compares own enumerable properties and the constructor or prototype of each value. Two objects with the same keys and values are not equal if one is a class instance and the other is a plain object. Date objects compare by time value, so two dates for the same moment are equal.

```javascript
class Point {
  constructor(x) {
    this.x = x;
  }
}

_.isEqual(new Point(1), { x: 1 }); // false
```

# Advanced Questions (101-150)

## 101: How is lodash/fp different from the main lodash build?

`lodash/fp` is a version of lodash built for function composition. Its functions are curried, so you can pass the data last, and they never change their inputs. A function such as `fp.set` returns a copy of the object with the new value.

```javascript
const fp = require("lodash/fp");

const getCity = fp.get("address.city");
getCity({ address: { city: "Batumi" } }); // 'Batumi'

const addRole = fp.set("role", "admin");
addRole({ name: "Ana" }); // { name: 'Ana', role: 'admin' }
```

## 102: Why does lodash/fp limit iteratee arguments to one?

In the main build, `map` passes three arguments to its iteratee (value, index, collection), which causes bugs with functions like `parseInt`. `lodash/fp` caps iteratees to one argument, so `fp.map(parseInt)` behaves as you would expect.

```javascript
const fp = require("lodash/fp");

fp.map(parseInt, ["1", "2", "3"]); // [1, 2, 3]
// The main build returns [1, NaN, NaN] for the same call
```

## 103: Why does fp.set take the path first?

`lodash/fp` puts the data argument last so you can build partial functions. The order is `fp.set(path, value, object)`. Because each argument is passed in a fixed order, you can fill in the path and value first and pass the object later in a pipeline.

## 104: How do you compose lodash/fp functions into a pipeline?

Use `fp.flow` with curried functions. Each step takes one argument and returns a new value, so the pipeline stays readable and does not change its input.

```javascript
const fp = require("lodash/fp");

const activeAdminNames = fp.flow(
  fp.filter({ active: true, role: "admin" }),
  fp.map("name"),
  fp.sortBy(fp.identity),
);

activeAdminNames(users);
```

## 105: What is lodash-es and why does tree shaking work with it?

`lodash-es` is the lodash build with ES modules. Each function is an export, so a bundler can see which exports you use and drop the rest. Its `package.json` sets `"sideEffects": false`, which tells bundlers that importing a module does nothing else.

```javascript
import { debounce, cloneDeep } from "lodash-es";
```

## 106: Why does importing from the main lodash package make bundles large?

The main `lodash` package is a set of CommonJS modules, and the default entry loads the whole library. Bundlers can not safely remove unused parts of CommonJS code, so `import _ from 'lodash'` can add most of the library to the bundle. Use `lodash-es`, per-method imports such as `lodash/debounce`, or a plugin.

## 107: How does babel-plugin-lodash help?

`babel-plugin-lodash` rewrites `import { debounce } from 'lodash'` into an import of `lodash/debounce` at build time. You keep the familiar import syntax and get smaller bundles, with no change to your source code.

```json
{
  "plugins": ["lodash"]
}
```

The plugin is a Babel plugin, so the config above goes in a Babel config file. Use the setup that matches your bundler.

## 108: What does the sideEffects field do for tree shaking?

The `sideEffects` field in `package.json` tells the bundler which files can be removed when nothing imports their exports. Setting it to `false` says the package has no code that must run on import. If a package does have such code, such as polyfills, list those files in the array form instead.

## 109: How does lazy evaluation work in a lodash chain?

When a chain uses a lazy-capable method on an array, lodash does not run each step over the whole array. Instead it passes each item through all steps one at a time, and it stops once the result is complete. This means extra work is saved when you use `take` or `find` on large inputs.

```javascript
const big = _.range(1e6);

_.chain(big)
  .map((n) => n * 2)
  .filter((n) => n % 3 === 0)
  .take(3)
  .value(); // [0, 6, 12], without mapping all one million items
```

## 110: Which methods take part in lazy evaluation?

Lodash lazy evaluation applies to methods such as `map`, `filter`, `reject`, `take`, `takeWhile`, `drop`, and `dropWhile` when the chain starts with an array. Methods that need every item at once, such as `sortBy`, `reverse`, or `uniq`, end the lazy part and run on the full result. Read the lodash docs for the exact list in your version.

## 111: Why can a lazy chain surprise you with side effects?

Steps run per item, so the order of side effects can look different from what you expect. A `tap` or `map` call that logs will print one line per item in sequence, not one line per step. Also, if the chain is never finished with `value()`, nothing runs at all.

```javascript
_.chain([1, 2, 3])
  .map((n) => {
    console.log("map", n);
    return n;
  })
  .filter((n) => n > 1)
  .value();
// logs: map 1, map 2, map 3 (per item, interleaved with filter)
```

## 112: How does debounce get its timing?

Lodash debounce stores the time of the last call with `Date.now` and sets a timer with `setTimeout`. When the timer fires, it checks whether enough time has passed since the last call. If not, it sets the timer again for the rest of the wait time. This check lets the function avoid restarting timers on every call.

## 113: How is throttle built on top of debounce?

`throttle(func, wait, options)` calls `debounce(func, wait, { leading, trailing, maxWait: wait })`. The `maxWait` option forces a run at least once per wait period, which gives the throttle behavior. This is why throttle and debounce share the same cancel and flush methods.

## 114: How does cloneDeep handle circular references?

`cloneDeep` keeps a stack of the objects it has already copied. When it meets an object it has seen, it reuses the copy it made before. The result has the same circular shape as the input, so the copy does not loop forever.

```javascript
const node = { name: "root" };
node.self = node;

const copy = _.cloneDeep(node);
console.log(copy.self === copy); // true
```

## 115: What can cloneDeep not copy correctly?

Lodash copies plain objects, arrays, dates, regular expressions, maps, sets, and typed arrays. For functions and `WeakMap` values, nested copies keep the original reference, and a top-level function becomes `{}`. Private class fields (names with `#`) are not copied, because lodash can only read and write normal properties.

## 116: What did CVE-2018-16487 and CVE-2019-10744 affect?

CVE-2018-16487 affected `merge` and related deep-merge functions in older 4.17.x versions. Crafted input could add properties to `Object.prototype`, which is prototype pollution. The fix shipped in 4.17.11. CVE-2019-10744 was a similar issue in `defaultsDeep`, fixed in 4.17.12. Projects on current lodash are not exposed to these two, but the 2025 advisory below shows that new issues still appear.

## 117: How should you guard against prototype pollution in your own code?

Do not merge or set user-supplied objects into objects that matter, such as config or prototypes. Validate input keys and reject the proto key, the `constructor` key, and the `prototype` key. Use `Object.create(null)` for lookup maps. Keep lodash up to date, because the library's own guards depend on the version.

```javascript
const UNSAFE_KEYS = new Set(["__proto__", "constructor", "prototype"]);

function hasUnsafeKey(input) {
  return Object.keys(input).some((key) => UNSAFE_KEYS.has(key));
}
```

## 118: What was CVE-2020-8203 about?

CVE-2020-8203 affected `_.zipObjectDeep` in lodash versions before 4.17.20. Crafted paths could change `Object.prototype`. It is a prototype pollution issue, and the fix shipped in 4.17.20.

## 119: What was CVE-2021-23337 about?

CVE-2021-23337 is a command injection issue in `_.template`. When an attacker can control the `variable` option or parts of the template string, the compiled code can run arbitrary JavaScript. It is not a prototype pollution issue. Versions before 4.17.21 are affected, and 4.17.21 contains the fix.

## 120: What is CVE-2025-13465?

CVE-2025-13465 is a prototype pollution issue in `_.unset` and `_.omit` when they receive crafted paths. The main lodash package versions 4.0.0 through 4.17.22 are affected, and 4.17.23 was the first fixed release on the 4.17 line. A later advisory described the first fix as incomplete, so check current advisories before you pick a version.

## 121: How do you check which lodash version your project uses?

Run `npm ls lodash` to see every copy in the dependency tree. Several copies can exist when different packages depend on different versions. Run `npm audit` to see known advisories, and use `overrides` in `package.json` to force one version across the tree.

```json
{
  "overrides": {
    "lodash": "4.18.1"
  }
}
```

Test your app after you force a version, because a transitive package may expect a function that changed.

## 122: What is the memory risk with memoize?

The default cache is a `Map` that never removes entries. If the memoized function gets many unique arguments, such as object IDs or user input, the cache keeps growing. Use `memoize.Cache = WeakMap` for object keys, or write your own bounded cache with an eviction rule.

## 123: How does isEqual handle circular structures?

`isEqual` keeps a stack of the pairs it is comparing, so a cyclic structure can be compared without an infinite loop. Functions are compared by reference, not by their source code.

## 124: What is the performance cost of omit with deep paths?

`omit` builds a copy of the object, and for nested paths it may clone each parent on the path. On large objects inside a hot loop, this can cost more than building the object you want by hand. Measure with your real data, and use `pick` or a plain destructuring expression when you only need a few keys.

## 125: How does groupBy compare with Object.groupBy?

Lodash `groupBy` returns a normal object with a prototype, and its iteratee can be a shorthand string. `Object.groupBy(items, callback)` is part of ES2024 and returns an object with a `null` prototype, so keys like `toString` are safe. Native code is also faster in modern runtimes, so prefer it when your target supports it.

## 126: How does structuredClone compare with cloneDeep?

`structuredClone(value)` is a global function in Node.js 17 and later and in modern browsers. It handles circular references and common built-in types, like `Map`, `Set`, `Date`, and typed arrays. It throws on functions, and class instances come back as plain objects without their prototype.

```javascript
const copy = structuredClone({ when: new Date(0), tags: new Set(["a"]) });
```

Use `structuredClone` for plain data and fall back to `cloneDeep` when you need prototypes or custom copy rules.

## 127: What does Map.groupBy add over Object.groupBy?

`Object.groupBy(items, callback)` is part of ES2024 and is available in Node.js 21 and later and in current browsers. It returns an object with a `null` prototype, and its keys are always strings or symbols. `Map.groupBy` is its counterpart, and it returns a `Map`, so the keys can be any value, such as numbers, objects, or booleans.

```javascript
const byRole = Object.groupBy(users, (user) => user.role);
const byLength = Map.groupBy(words, (word) => word.length);
```

## 128: How do you group items by a property without lodash?

Write the callback with `reduce`, which works in any runtime. The result matches `_.groupBy(users, 'role')`.

```javascript
const byRole = users.reduce((groups, user) => {
  (groups[user.role] ??= []).push(user);
  return groups;
}, {});
```

## 129: How do native array methods replace the common lodash helpers?

Many helpers now have native equivalents. `Array.prototype.flat(Infinity)` replaces `flattenDeep`, `Array.prototype.includes` replaces `_.includes` for arrays, `Array.prototype.findLast` replaces `_.findLast`, and `Array.prototype.toSorted` (ES2023) replaces a sort that changes the original array. `Object.entries` and `Object.fromEntries` replace `toPairs` and `fromPairs`.

```javascript
const sorted = scores.toSorted((a, b) => b - a); // scores is not changed
```

## 130: How do you replace uniqBy with native code?

Use a `Map` keyed by the value you compare. The `Map` keeps the first item for each key, which matches `uniqBy`.

```javascript
function uniqByKey(items, getKey) {
  const seen = new Map();
  for (const item of items) {
    const key = getKey(item);
    if (!seen.has(key)) seen.set(key, item);
  }
  return [...seen.values()];
}

uniqByKey(users, (u) => u.id);
```

## 131: Can optional chaining replace _.get?

Often, yes. `user?.profile?.city` returns `undefined` when a part is `null` or `undefined`, which covers most uses of `_.get` without a default. The difference is that `_.get` also takes a path string at runtime, which is handy when the path comes from config. Optional chaining needs the path written in code.

```javascript
const city = user?.profile?.address?.city ?? "unknown";
```

## 132: Why keep debounce when native APIs exist?

No built-in function does the same job as `debounce` with a `maxWait` and a `flush` method. You can write your own with `setTimeout`, but edge cases like leading calls, cancel, and max wait take more code to get right. For a small app, a few lines of custom code are fine, and for shared code, a tested helper is safer.

## 133: What is es-toolkit?

es-toolkit is a modern utility library written in TypeScript. It covers many of the same jobs as lodash, with smaller bundles and a focus on ES modules. It also ships a `compat` entry point that aims to match lodash behavior, which eases migration. Check its docs for the list of functions that match lodash exactly.

## 134: What is Remeda?

Remeda is a TypeScript-first utility library. Its functions work in two styles: data-first (`R.map(list, fn)`) and data-last (`R.map(fn)` for use in `R.pipe`). Its types follow the data flow closely, so pipelines keep their input and output types. It is tree-shakable, so you import only the functions you use.

## 135: How does Remeda differ from lodash/fp?

Both support data-last functions for pipelines. Remeda is written for TypeScript and has a `pipe` function built around its own types, while `lodash/fp` is a JavaScript curried API from an older design. Remeda functions do not mutate input, and its naming follows its own rules, so check each function name rather than assuming a lodash name works the same way.

## 136: How do you migrate a project away from Lodash?

Start by measuring which functions you use, with a search or a bundle report. Replace functions with native code where it is clear, and move the rest to a shared alternative. Add an ESLint rule like `no-restricted-imports` to block new `lodash` imports, then migrate module by module with tests in place.

```javascript
// .eslintrc.js
module.exports = {
  rules: {
    "no-restricted-imports": [
      "error",
      { name: "lodash", message: "Use native code or es-toolkit." },
    ],
  },
};
```

## 137: How do you decide between native code, Lodash, and another library?

Use native code when the target runtime supports it and the code stays short. Keep Lodash when it already covers many helpers in the codebase and migration cost is high. Choose a smaller library when you need only a few functions and want typed APIs. Also consider the size of your published package, because a library that depends on lodash adds that cost to every user.

## 138: How do you measure the cost of lodash in a bundle?

Use your bundler's analyzer, such as `webpack-bundle-analyzer` or `rollup-plugin-visualizer`, and look for the lodash modules in the report. Compare the build with and without the change. Measure the real app build, because the size of a single function depends on what else the bundle imports.

## 139: What is the cost of loading lodash in a Node.js server?

The main `lodash` entry is one large CommonJS file, and Node.js parses it when you require it, which adds to cold start time for serverless functions. Per-method imports or `lodash-es` with a bundler reduce this cost. For a long-running server the cost is small, but it still adds to memory use.

## 140: How do you keep heavy lodash work off the main thread in a browser?

Move the work into a Web Worker, and send only the data the worker needs. Structured cloning copies the data when you send it, so large inputs cost time as well. Use transferable objects for large typed arrays when you can.

```javascript
const worker = new Worker("worker.js");
worker.postMessage({ rows: largeArray });
```

## 141: Why does debounce in a React event handler sometimes use old state?

A debounced function keeps the arguments and the closure from the render that created it. If the handler reads state from that render, it sees old values. Read the latest state through a ref, or pass the values as arguments to the debounced function.

```javascript
const latest = useRef(value);
latest.current = value;

const save = useMemo(() => _.debounce(() => persist(latest.current), 400), []);
```

## 142: Why does a deep merge give surprising results for arrays?

`merge` combines arrays by index, so a source array with fewer items leaves extra items from the target. A user config with `plugins: ['a']` merged over a default of `['x', 'y']` gives `['a', 'y']`. Use `mergeWith` to replace arrays, or `defaultsDeep` when defaults should only fill gaps.

```javascript
_.merge({ plugins: ["x", "y"] }, { plugins: ["a"] });
// { plugins: ['a', 'y'] }

_.mergeWith(
  { plugins: ["x", "y"] },
  { plugins: ["a"] },
  (objValue, srcValue) => (Array.isArray(srcValue) ? srcValue : undefined),
);
// { plugins: ['a'] }
```

## 143: Does groupBy keep the original order of the items?

Yes. The items in each group stay in the order they appeared in the input. The order of the keys in the result follows the first time each key appears. For objects with numeric-like keys, JavaScript puts those keys first in ascending order, which can change what you see when you print the result.

## 144: Why can cloneDeep be slow in a hot loop?

`cloneDeep` walks every nested value and keeps a stack for cycles, which costs time and memory for each call. Inside a tight loop this can dominate the run time. Clone once outside the loop, use a shallow copy when only the top level changes, or redesign the data so you do not copy it at all.

## 145: Why can a memoized function return stale results for object arguments?

The default cache key is the first argument, which is the object reference. If you mutate the object and pass it again, the cache returns the old result because the reference has not changed. Pass an immutable value, use a resolver that builds a key from the fields you care about, or do not memoize functions that read mutable objects.

## 146: How can a lazy chain surprise you in a library function?

A chain returns a value only when `value()` runs, so a function that builds a chain and returns it may give a caller an unfinished object. Also, side effects inside `map` run per item, so the order of effects can differ from a plain loop. Finish chains before you return them, and keep side effects out of chain steps.

## 147: How would you choose a lodash version for a published package?

Set the lodash range in `dependencies` with a caret, such as `^4.18.1`, so consumers can get security fixes. Avoid pinning old 4.17.x versions unless a consumer needs them. Run `npm audit` in CI, and document any functions your package relies on, because a consumer may have a different lodash version in their tree.

## 148: How do you handle a lodash security advisory in a production app?

Check whether your code calls the affected function with untrusted input. If it does, update the lodash version through your lockfile, using `overrides` if a transitive package pins an old version. Run the test suite, deploy, and record the advisory and the version change for the team.

## 149: When is lodash still a good choice in 2026?

Lodash remains a good choice for existing projects with many uses of its helpers and for code that needs the `fp` style. Its API is stable, and it is still maintained, so check the release history for the latest fixes before you pick a version. For new code, check native methods first, then consider a smaller library if you need only a few helpers.

## 150: How would you explain the trade-offs of Lodash in an interview?

Lodash fills gaps in older JavaScript with well-tested helpers, and its `fp` and chain styles still help in some codebases. The costs are bundle size from CommonJS imports, a history of prototype pollution and injection advisories, and overlap with modern native methods. A strong answer names the functions you use, shows how you would import them, and explains when you would switch to native code or a library such as es-toolkit or Remeda.
