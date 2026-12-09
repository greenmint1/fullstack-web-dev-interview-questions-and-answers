# JavaScript Functional Programming Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions on functional programming in JavaScript: 50 easy, 50 moderate and 50 advanced. The answers target modern JavaScript (ES2023 and later, with ES2024 and ES2025 features marked where they apply) and current browsers and Node.js.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is functional programming?](#1-what-is-functional-programming)
- [2: What is a pure function?](#2-what-is-a-pure-function)
- [3: Why do pure functions make code easier to test?](#3-why-do-pure-functions-make-code-easier-to-test)
- [4: What is a side effect?](#4-what-is-a-side-effect)
- [5: What is immutability?](#5-what-is-immutability)
- [6: What is the difference between Object.freeze and const?](#6-what-is-the-difference-between-objectfreeze-and-const)
- [7: Is Object.freeze a deep freeze?](#7-is-objectfreeze-a-deep-freeze)
- [8: How do you add an item to an array without changing the original?](#8-how-do-you-add-an-item-to-an-array-without-changing-the-original)
- [9: How do you remove an item from an array without mutating it?](#9-how-do-you-remove-an-item-from-an-array-without-mutating-it)
- [10: What does map do?](#10-what-does-map-do)
- [11: What does filter do?](#11-what-does-filter-do)
- [12: What does reduce do?](#12-what-does-reduce-do)
- [13: What is a higher-order function?](#13-what-is-a-higher-order-function)
- [14: What is a callback function?](#14-what-is-a-callback-function)
- [15: What is a closure?](#15-what-is-a-closure)
- [16: What is a first-class function?](#16-what-is-a-first-class-function)
- [17: What does Array.prototype.toSorted do?](#17-what-does-arrayprototypetosorted-do)
- [18: What do toReversed and toSpliced do?](#18-what-do-toreversed-and-tospliced-do)
- [19: What does Array.prototype.with do?](#19-what-does-arrayprototypewith-do)
- [20: Why does the return value matter so much in functional code?](#20-why-does-the-return-value-matter-so-much-in-functional-code)
- [21: What is function composition?](#21-what-is-function-composition)
- [22: What is point-free style?](#22-what-is-point-free-style)
- [23: What is a function that returns a function?](#23-what-is-a-function-that-returns-a-function)
- [24: Does the spread operator make a deep copy?](#24-does-the-spread-operator-make-a-deep-copy)
- [25: How do you make a deep copy in modern JavaScript?](#25-how-do-you-make-a-deep-copy-in-modern-javascript)
- [26: What does Array.prototype.flat do?](#26-what-does-arrayprototypeflat-do)
- [27: What is the difference between forEach and map?](#27-what-is-the-difference-between-foreach-and-map)
- [28: Why is mutating an array inside forEach a problem?](#28-why-is-mutating-an-array-inside-foreach-a-problem)
- [29: What is a declarative style?](#29-what-is-a-declarative-style)
- [30: What does Array.prototype.find do?](#30-what-does-arrayprototypefind-do)
- [31: What does Array.prototype.some do, and how is it different from every?](#31-what-does-arrayprototypesome-do-and-how-is-it-different-from-every)
- [32: What is currying?](#32-what-is-currying)
- [33: What is partial application?](#33-what-is-partial-application)
- [34: What is the difference between currying and partial application?](#34-what-is-the-difference-between-currying-and-partial-application)
- [35: What does Function.prototype.bind do?](#35-what-does-functionprototypebind-do)
- [36: What is recursion?](#36-what-is-recursion)
- [37: What is a base case?](#37-what-is-a-base-case)
- [38: Why are deep recursive calls risky in JavaScript?](#38-why-are-deep-recursive-calls-risky-in-javascript)
- [39: What is a tail call?](#39-what-is-a-tail-call)
- [40: What is a pipeline in JavaScript?](#40-what-is-a-pipeline-in-javascript)
- [41: What does a simple pipe function look like?](#41-what-does-a-simple-pipe-function-look-like)
- [42: What is the difference between pipe and compose?](#42-what-is-the-difference-between-pipe-and-compose)
- [43: What is a predicate function?](#43-what-is-a-predicate-function)
- [44: What does Object.entries do and why is it useful in FP?](#44-what-does-objectentries-do-and-why-is-it-useful-in-fp)
- [45: What does Object.fromEntries do?](#45-what-does-objectfromentries-do)
- [46: What is a Map in JavaScript and why might you use it in FP code?](#46-what-is-a-map-in-javascript-and-why-might-you-use-it-in-fp-code)
- [47: What does Object.groupBy do?](#47-what-does-objectgroupby-do)
- [48: What is an identity function?](#48-what-is-an-identity-function)
- [49: What is a constant function?](#49-what-is-a-constant-function)
- [50: Why do many developers prefer arrow functions in FP code?](#50-why-do-many-developers-prefer-arrow-functions-in-fp-code)

### Moderate Questions (51-100)

- [51: How do you write a compose helper that works with any number of functions?](#51-how-do-you-write-a-compose-helper-that-works-with-any-number-of-functions)
- [52: What are the limits of a simple pipe helper?](#52-what-are-the-limits-of-a-simple-pipe-helper)
- [53: How does a curry helper work in general?](#53-how-does-a-curry-helper-work-in-general)
- [54: What is a problem with fn.length in a curry helper?](#54-what-is-a-problem-with-fnlength-in-a-curry-helper)
- [55: How does Ramda's curry differ from a simple curry helper?](#55-how-does-ramdas-curry-differ-from-a-simple-curry-helper)
- [56: Why do functional libraries put the data argument last?](#56-why-do-functional-libraries-put-the-data-argument-last)
- [57: What is a functor in JavaScript terms?](#57-what-is-a-functor-in-javascript-terms)
- [58: Show a simple functor.](#58-show-a-simple-functor)
- [59: What is a monad in JavaScript terms?](#59-what-is-a-monad-in-javascript-terms)
- [60: Why does flatMap matter when using a Box that returns a Box?](#60-why-does-flatmap-matter-when-using-a-box-that-returns-a-box)
- [61: What is a Maybe type?](#61-what-is-a-maybe-type)
- [62: How do you write a simple Maybe in JavaScript?](#62-how-do-you-write-a-simple-maybe-in-javascript)
- [63: What is an Either type?](#63-what-is-an-either-type)
- [64: How is Either different from throwing an error?](#64-how-is-either-different-from-throwing-an-error)
- [65: How do you use optional chaining and nullish coalescing as a simple Maybe?](#65-how-do-you-use-optional-chaining-and-nullish-coalescing-as-a-simple-maybe)
- [66: What is a limitation of optional chaining compared to a Maybe type?](#66-what-is-a-limitation-of-optional-chaining-compared-to-a-maybe-type)
- [67: What does it mean to make a function total?](#67-what-does-it-mean-to-make-a-function-total)
- [68: What is a referentially transparent expression?](#68-what-is-a-referentially-transparent-expression)
- [69: What is memoization?](#69-what-is-memoization)
- [70: What are the limits of the simple memoize helper?](#70-what-are-the-limits-of-the-simple-memoize-helper)
- [71: How do you memoize a function with several arguments?](#71-how-do-you-memoize-a-function-with-several-arguments)
- [72: What is a debounce function?](#72-what-is-a-debounce-function)
- [73: What is a throttle function?](#73-what-is-a-throttle-function)
- [74: How do you avoid mutating an object when updating a nested property?](#74-how-do-you-avoid-mutating-an-object-when-updating-a-nested-property)
- [75: Why does this nested update pattern get tedious, and what helps?](#75-why-does-this-nested-update-pattern-get-tedious-and-what-helps)
- [76: What is Immer and how does it fit into FP-style React state?](#76-what-is-immer-and-how-does-it-fit-into-fp-style-react-state)
- [77: What is structural sharing?](#77-what-is-structural-sharing)
- [78: How does reduce replace a loop that builds an object?](#78-how-does-reduce-replace-a-loop-that-builds-an-object)
- [79: Why can reduce with spread be slow on large arrays?](#79-why-can-reduce-with-spread-be-slow-on-large-arrays)
- [80: What is a transducer?](#80-what-is-a-transducer)
- [81: What are iterator helpers and how do they relate to FP?](#81-what-are-iterator-helpers-and-how-do-they-relate-to-fp)
- [82: What is a generator and how does it help with FP?](#82-what-is-a-generator-and-how-does-it-help-with-fp)
- [83: What is a side effect boundary?](#83-what-is-a-side-effect-boundary)
- [84: How do you test a function that has a side effect in it?](#84-how-do-you-test-a-function-that-has-a-side-effect-in-it)
- [85: What are the functional ways to handle async work in JavaScript?](#85-what-are-the-functional-ways-to-handle-async-work-in-javascript)
- [86: Why should map not return a Promise without awaiting it?](#86-why-should-map-not-return-a-promise-without-awaiting-it)
- [87: How does Promise.all differ from running Promises one after another?](#87-how-does-promiseall-differ-from-running-promises-one-after-another)
- [88: What does Object.freeze do to an array?](#88-what-does-objectfreeze-do-to-an-array)
- [89: Why is a frozen array still useful with non-mutating methods?](#89-why-is-a-frozen-array-still-useful-with-non-mutating-methods)
- [90: How do you check that a function is pure in a test?](#90-how-do-you-check-that-a-function-is-pure-in-a-test)
- [91: What is property-based testing?](#91-what-is-property-based-testing)
- [92: What is a point-free pipeline with Ramda?](#92-what-is-a-point-free-pipeline-with-ramda)
- [93: What is the downside of point-free style?](#93-what-is-the-downside-of-point-free-style)
- [94: What is the difference between a reducer and a pure reducer in React?](#94-what-is-the-difference-between-a-reducer-and-a-pure-reducer-in-react)
- [95: How do you write a reducer that does not mutate the state?](#95-how-do-you-write-a-reducer-that-does-not-mutate-the-state)
- [96: What is the difference between useMemo and memoize?](#96-what-is-the-difference-between-usememo-and-memoize)
- [97: Should you wrap every component callback in useCallback to follow FP style?](#97-should-you-wrap-every-component-callback-in-usecallback-to-follow-fp-style)
- [98: How do you write a custom hook in a functional style?](#98-how-do-you-write-a-custom-hook-in-a-functional-style)
- [99: What is a lens in FP?](#99-what-is-a-lens-in-fp)
- [100: How do you decide whether a function should be pure?](#100-how-do-you-decide-whether-a-function-should-be-pure)

### Advanced Questions (101-150)

- [101: How does a generic curry helper decide when to stop collecting arguments?](#101-how-does-a-generic-curry-helper-decide-when-to-stop-collecting-arguments)
- [102: What is the problem with currying variadic functions?](#102-what-is-the-problem-with-currying-variadic-functions)
- [103: How does a pipe implemented with reduce differ from one implemented as a loop?](#103-how-does-a-pipe-implemented-with-reduce-differ-from-one-implemented-as-a-loop)
- [104: How do you make a pipeline that short-circuits on an error?](#104-how-do-you-make-a-pipeline-that-short-circuits-on-an-error)
- [105: How does Haskell-style type safety compare with JavaScript FP libraries?](#105-how-does-haskell-style-type-safety-compare-with-javascript-fp-libraries)
- [106: What is a discriminated union and how does it help FP code in TypeScript?](#106-what-is-a-discriminated-union-and-how-does-it-help-fp-code-in-typescript)
- [107: What is the fp-ts Option type, and is fp-ts still a good choice?](#107-what-is-the-fp-ts-option-type-and-is-fp-ts-still-a-good-choice)
- [108: How does a Monad differ from a Promise in practice?](#108-how-does-a-monad-differ-from-a-promise-in-practice)
- [109: What is the trampoline technique?](#109-what-is-the-trampoline-technique)
- [110: Why is the trampoline example above safe for big inputs?](#110-why-is-the-trampoline-example-above-safe-for-big-inputs)
- [111: How do you write a lazy sequence without generators?](#111-how-do-you-write-a-lazy-sequence-without-generators)
- [112: What is the cost of a long chain of map calls on a big array?](#112-what-is-the-cost-of-a-long-chain-of-map-calls-on-a-big-array)
- [113: What is the difference between an eager and a lazy pipeline in terms of memory?](#113-what-is-the-difference-between-an-eager-and-a-lazy-pipeline-in-terms-of-memory)
- [114: How does structural sharing work in a persistent data structure?](#114-how-does-structural-sharing-work-in-a-persistent-data-structure)
- [115: Why is the spread-based update slow for big objects, and what helps?](#115-why-is-the-spread-based-update-slow-for-big-objects-and-what-helps)
- [116: How do React and immutable data work together for rendering?](#116-how-do-react-and-immutable-data-work-together-for-rendering)
- [117: How does React.memo interact with immutable props?](#117-how-does-reactmemo-interact-with-immutable-props)
- [118: What is the risk of an unstable callback reference in a React child?](#118-what-is-the-risk-of-an-unstable-callback-reference-in-a-react-child)
- [119: What is the Redux approach to immutable state?](#119-what-is-the-redux-approach-to-immutable-state)
- [120: How do you test a reducer in isolation?](#120-how-do-you-test-a-reducer-in-isolation)
- [121: How do you design an API for a functional library?](#121-how-do-you-design-an-api-for-a-functional-library)
- [122: How do you handle errors in a functional library without throwing?](#122-how-do-you-handle-errors-in-a-functional-library-without-throwing)
- [123: What is the trade-off of wrapping every value in a monad?](#123-what-is-the-trade-off-of-wrapping-every-value-in-a-monad)
- [124: How does a memoized function behave with object arguments?](#124-how-does-a-memoized-function-behave-with-object-arguments)
- [125: What is a weakness of WeakMap for memoization?](#125-what-is-a-weakness-of-weakmap-for-memoization)
- [126: How do closures cause memory leaks in FP-style code?](#126-how-do-closures-cause-memory-leaks-in-fp-style-code)
- [127: How does a closure in a loop capture variables?](#127-how-does-a-closure-in-a-loop-capture-variables)
- [128: How would you implement a memoized recursive function that does not blow the stack for large inputs?](#128-how-would-you-implement-a-memoized-recursive-function-that-does-not-blow-the-stack-for-large-inputs)
- [129: What is the difference between tail-recursive style and an iterative loop in JavaScript?](#129-what-is-the-difference-between-tail-recursive-style-and-an-iterative-loop-in-javascript)
- [130: What is a free monad, and is it useful in JavaScript?](#130-what-is-a-free-monad-and-is-it-useful-in-javascript)
- [131: How do effect systems help with side effects?](#131-how-do-effect-systems-help-with-side-effects)
- [132: How do you inject dependencies into a pure function style?](#132-how-do-you-inject-dependencies-into-a-pure-function-style)
- [133: How do you handle time in pure code?](#133-how-do-you-handle-time-in-pure-code)
- [134: How do you handle randomness in pure code?](#134-how-do-you-handle-randomness-in-pure-code)
- [135: What is a Reader monad in FP terms?](#135-what-is-a-reader-monad-in-fp-terms)
- [136: How do generators support lazy FP pipelines in async code?](#136-how-do-generators-support-lazy-fp-pipelines-in-async-code)
- [137: What is the cost of making every function pure with copying in a hot loop?](#137-what-is-the-cost-of-making-every-function-pure-with-copying-in-a-hot-loop)
- [138: What is local mutation and why is it acceptable in pure functions?](#138-what-is-local-mutation-and-why-is-it-acceptable-in-pure-functions)
- [139: How do you design a deeply immutable config object for a large app?](#139-how-do-you-design-a-deeply-immutable-config-object-for-a-large-app)
- [140: How does immutability affect garbage collection?](#140-how-does-immutability-affect-garbage-collection)
- [141: How do you migrate a mutable codebase to FP style without a rewrite?](#141-how-do-you-migrate-a-mutable-codebase-to-fp-style-without-a-rewrite)
- [142: How do you compare the cost of a native array pipeline with a library pipeline?](#142-how-do-you-compare-the-cost-of-a-native-array-pipeline-with-a-library-pipeline)
- [143: How do you handle optional values across many layers without Maybe?](#143-how-do-you-handle-optional-values-across-many-layers-without-maybe)
- [144: How does TypeScript help with currying and composition?](#144-how-does-typescript-help-with-currying-and-composition)
- [145: What is a common mistake with type inference in long pipes?](#145-what-is-a-common-mistake-with-type-inference-in-long-pipes)
- [146: How would you design a data pipeline that processes a stream of events in a functional way?](#146-how-would-you-design-a-data-pipeline-that-processes-a-stream-of-events-in-a-functional-way)
- [147: What is idempotence and why does it matter for FP-style workflows?](#147-what-is-idempotence-and-why-does-it-matter-for-fp-style-workflows)
- [148: How do you test an FP pipeline end to end?](#148-how-do-you-test-an-fp-pipeline-end-to-end)
- [149: What is a scenario where FP style is a bad fit in JavaScript?](#149-what-is-a-scenario-where-fp-style-is-a-bad-fit-in-javascript)
- [150: How would you explain the value of FP to a team that writes mostly imperative code?](#150-how-would-you-explain-the-value-of-fp-to-a-team-that-writes-mostly-imperative-code)

---

# Easy Questions (1-50)

## 1: What is functional programming?

Functional programming is a style where you build programs from functions that take inputs and return outputs, with as few side effects as possible. You avoid changing shared state and prefer values that do not change after they are created. JavaScript supports this style because functions are first-class values, so you can pass them around, store them and return them like any other value.

## 2: What is a pure function?

A pure function always returns the same output for the same input, and it does not change anything outside itself. It does not read or write global variables, does not change its arguments, and does not do I/O such as logging or network calls.

```javascript
// Pure: the result depends only on the arguments
const add = (a, b) => a + b;

// Impure: the result depends on a value outside the function
let taxRate = 0.2;
const priceWithTax = (price) => price * (1 + taxRate);
```

## 3: Why do pure functions make code easier to test?

A pure function needs no setup beyond its arguments. You call it with input and check the output, with no mocks, no global state to reset and no database to start. The same call always gives the same result, so tests stay stable.

## 4: What is a side effect?

A side effect is anything a function does besides returning a value. Examples are changing a variable outside the function, writing to the DOM, sending an HTTP request, writing to a file or printing to the console. Side effects are not wrong, but functional code tries to keep them in a few clear places.

## 5: What is immutability?

Immutability means a value cannot be changed after it is created. Instead of changing an object or array, you create a new one with the change applied. In JavaScript, primitive values such as numbers and strings are already immutable, but objects and arrays are mutable unless you use a technique to stop changes.

## 6: What is the difference between Object.freeze and const?

The const keyword stops you from reassigning the variable name. It does not stop you from changing the contents of an object or array. Object.freeze makes the object itself read-only at the top level, so you cannot add, remove or change its direct properties.

```javascript
const user = Object.freeze({ name: "Ana" });
user.name = "Ben"; // ignored in sloppy mode, throws a TypeError in strict mode
```

## 7: Is Object.freeze a deep freeze?

No. Object.freeze only freezes the first level. Nested objects stay mutable. To freeze everything, you need to freeze each nested object as well, or use a library or a recursive helper.

## 8: How do you add an item to an array without changing the original?

Use the spread syntax to create a new array with the extra item. The original array stays the same.

```javascript
const items = ["a", "b"];
const withC = [...items, "c"];
// items is still ['a', 'b']
```

## 9: How do you remove an item from an array without mutating it?

Use filter to keep the items you want. filter returns a new array and leaves the original alone.

```javascript
const items = [1, 2, 3, 4];
const withoutTwo = items.filter((n) => n !== 2);
// items is still [1, 2, 3, 4]
```

## 10: What does map do?

map calls a function on each item in an array and returns a new array with the results. The original array does not change, and the new array has the same length as the original.

```javascript
const prices = [10, 20, 30];
const withTax = prices.map((p) => p * 1.2);
// [12, 24, 36]
```

## 11: What does filter do?

filter calls a test function on each item and returns a new array with the items where the test returns a truthy value.

```javascript
const ages = [12, 25, 17, 40];
const adults = ages.filter((age) => age >= 18);
// [25, 40]
```

## 12: What does reduce do?

reduce walks through an array and combines all items into one value. It takes a reducer function and an optional starting value. The reducer gets the accumulated value and the current item, and returns the new accumulated value.

```javascript
const total = [1, 2, 3, 4].reduce((sum, n) => sum + n, 0);
// 10
```

## 13: What is a higher-order function?

A higher-order function either takes a function as an argument, returns a function, or both. Array methods like map, filter and reduce are higher-order functions because they take callbacks.

## 14: What is a callback function?

A callback is a function you pass to another function so that the other function can call it later or on each item. Array methods such as forEach, map and filter all accept callbacks.

## 15: What is a closure?

A closure is a function that remembers the variables from the scope where it was created, even after that outer function has returned.

```javascript
function makeCounter() {
  let count = 0;
  return () => {
    count += 1;
    return count;
  };
}

const next = makeCounter();
next(); // 1
next(); // 2
```

## 16: What is a first-class function?

A first-class function is a function that you can treat like any other value. You can assign it to a variable, pass it as an argument, return it from another function and store it in an object or array.

## 17: What does Array.prototype.toSorted do?

toSorted, added in ES2023, returns a new sorted array and leaves the original array unchanged. The older sort method sorts the array in place and returns the same array.

```javascript
const nums = [3, 1, 2];
const sorted = nums.toSorted((a, b) => a - b);
// sorted is [1, 2, 3], nums is still [3, 1, 2]
```

## 18: What do toReversed and toSpliced do?

They are the non-mutating versions of reverse and splice. toReversed returns a reversed copy, and toSpliced returns a copy with items removed or inserted. Both were added in ES2023.

```javascript
const letters = ["a", "b", "c"];
letters.toReversed(); // ['c', 'b', 'a']
letters.toSpliced(1, 1, "x"); // ['a', 'x', 'c']
letters; // ['a', 'b', 'c']
```

## 19: What does Array.prototype.with do?

with returns a copy of the array with one item replaced at a given index. It is the non-mutating version of assigning to an index. It was added in ES2023.

```javascript
const list = ["a", "b", "c"];
const updated = list.with(1, "B");
// ['a', 'B', 'c']
```

## 20: Why does the return value matter so much in functional code?

In functional code, the return value is the main way a function communicates. A pure function passes all its results back through the return value, so you can follow the data from the arguments to the result without looking at anything else.

## 21: What is function composition?

Function composition means combining two or more functions so that the output of one becomes the input of the next. The result is a new function. You can write it by hand or with a helper such as compose or pipe.

```javascript
const double = (n) => n * 2;
const addOne = (n) => n + 1;

const doubleThenAdd = (n) => addOne(double(n));
doubleThenAdd(5); // 11
```

## 22: What is point-free style?

Point-free style means defining a function without naming its arguments. You build it by combining other functions. The name comes from the idea of not mentioning the "points" (the arguments).

```javascript
// With names
const getNames = (users) => users.map((user) => user.name);

// Point-free: the function is built from the map call
const getName = (user) => user.name;
const getNamesPointFree = (users) => users.map(getName);
```

## 23: What is a function that returns a function?

It is a higher-order function that builds and returns a new function. The returned function often uses values from the outer call, which makes it a closure.

```javascript
const multiplyBy = (factor) => (n) => n * factor;
const triple = multiplyBy(3);
triple(4); // 12
```

## 24: Does the spread operator make a deep copy?

No. The spread operator makes a shallow copy. The new object or array has new top-level containers, but nested objects are still shared with the original. If you change a nested object in the copy, the original changes too.

## 25: How do you make a deep copy in modern JavaScript?

Use structuredClone, which is available in browsers and Node.js. It copies nested objects, arrays, Maps, Sets and Dates. It does not copy functions, and it does not keep class prototypes.

```javascript
const original = { profile: { tags: ["a"] } };
const copy = structuredClone(original);
copy.profile.tags.push("b");
// original.profile.tags is still ['a']
```

## 26: What does Array.prototype.flat do?

flat takes a nested array and flattens it by the depth you give it. The default depth is 1. flatMap is map followed by flat with depth 1, and it is handy when your callback returns an array for each item.

```javascript
[1, [2, [3]]].flat(); // [1, 2, [3]]
[1, [2, [3]]].flat(Infinity); // [1, 2, 3]
["a b", "c"].flatMap((s) => s.split(" ")); // ['a', 'b', 'c']
```

## 27: What is the difference between forEach and map?

forEach runs a function on each item for its side effects and returns undefined. map runs a function on each item and returns a new array of the results. In functional code, prefer map when you want values, and avoid forEach for building data.

## 28: Why is mutating an array inside forEach a problem?

It mixes data changes into a loop that looks like it only reads data. It also makes it harder to see where the array changes. Use map, filter or reduce to build a new array instead.

## 29: What is a declarative style?

In a declarative style you say what result you want, such as "the names of all adult users". In an imperative style you say each step to get there, such as "create a loop, check age, push name". Array methods like map and filter make code more declarative.

## 30: What does Array.prototype.find do?

find returns the first item where the test function returns true. If no item matches, it returns undefined. It stops as soon as it finds a match.

```javascript
const users = [{ id: 1 }, { id: 2 }];
users.find((u) => u.id === 2); // { id: 2 }
```

## 31: What does Array.prototype.some do, and how is it different from every?

some returns true if at least one item passes the test. every returns true only if all items pass. Both stop early when they know the answer.

```javascript
[1, 2, 3].some((n) => n > 2); // true
[1, 2, 3].every((n) => n > 2); // false
```

## 32: What is currying?

Currying turns a function that takes several arguments into a chain of functions that each take one argument. Each call returns a new function until all arguments are given.

```javascript
const add = (a) => (b) => a + b;
const addFive = add(5);
addFive(3); // 8
```

## 33: What is partial application?

Partial application means fixing some arguments of a function now and leaving the rest for later. The result is a new function that needs fewer arguments.

```javascript
const greet = (greeting, name) => `${greeting}, ${name}`;
const sayHello = (name) => greet("Hello", name);
sayHello("Mia"); // 'Hello, Mia'
```

## 34: What is the difference between currying and partial application?

Currying always produces functions that take one argument at a time. Partial application fixes some arguments of a function with any number of arguments. In practice they are often used together, and many people use the terms loosely.

## 35: What does Function.prototype.bind do?

bind returns a new function with a fixed this value and, optionally, some fixed leading arguments. It is a simple form of partial application.

```javascript
function multiply(a, b) {
  return a * b;
}
const double = multiply.bind(null, 2);
double(7); // 14
```

## 36: What is recursion?

Recursion is when a function calls itself to solve a smaller version of the same problem. Every recursive function needs a base case that stops the calls, and each call should move closer to that base case.

```javascript
const factorial = (n) => (n <= 1 ? 1 : n * factorial(n - 1));
factorial(5); // 120
```

## 37: What is a base case?

The base case is the condition where a recursive function stops calling itself and returns a plain value. Without it, the function keeps calling itself until the call stack runs out and JavaScript throws a RangeError.

## 38: Why are deep recursive calls risky in JavaScript?

Each call adds a frame to the call stack, and the stack has a limit. Very deep recursion can throw a "Maximum call stack size exceeded" error. For large inputs, use a loop or an iterative version of the algorithm.

## 39: What is a tail call?

A tail call is a function call that is the last thing a function does before returning. Some languages optimize tail calls to reuse the same stack frame. The JavaScript spec includes proper tail calls, but only Safari implements them, so you should not rely on them in code that runs in other browsers or in Node.js.

## 40: What is a pipeline in JavaScript?

A pipeline is a sequence of steps where each step takes the output of the previous step. In code, you often write it as a chain of method calls or as a call to a pipe helper. The data flows from left to right.

## 41: What does a simple pipe function look like?

pipe takes a list of functions and returns a new function. When you call it, the first function runs with the argument, and each next function runs with the previous result.

```javascript
const pipe =
  (...fns) =>
  (value) =>
    fns.reduce((acc, fn) => fn(acc), value);

const process = pipe(
  (s) => s.trim(),
  (s) => s.toUpperCase(),
);
process("  hi  "); // 'HI'
```

## 42: What is the difference between pipe and compose?

pipe runs functions from left to right. compose runs them from right to left, which matches the mathematical notation f(g(x)). Both give the same result if you reverse the order of the functions.

## 43: What is a predicate function?

A predicate is a function that returns true or false. Filter callbacks and find callbacks are predicates. Naming them with words like isActive or hasItems makes code easier to read.

## 44: What does Object.entries do and why is it useful in FP?

Object.entries returns an array of [key, value] pairs for an object's own enumerable string keys. You can then use map, filter and reduce on the pairs, and Object.fromEntries turns the pairs back into an object.

```javascript
const prices = { apple: 1, pear: 2 };
const doubled = Object.fromEntries(
  Object.entries(prices).map(([key, value]) => [key, value * 2]),
);
// { apple: 2, pear: 4 }
```

## 45: What does Object.fromEntries do?

It takes an iterable of [key, value] pairs and builds a plain object. It is the reverse of Object.entries, and it is useful after you transform a set of pairs.

## 46: What is a Map in JavaScript and why might you use it in FP code?

A Map stores key-value pairs where the keys can be any value, not only strings. Creating a new Map with the changes you need is a clean way to avoid mutating shared data. Maps also keep insertion order.

## 47: What does Object.groupBy do?

Object.groupBy, added in ES2024, takes an iterable and a function that returns a key for each item. It returns an object where each key maps to an array of the matching items. Map.groupBy does the same but returns a Map, which lets you use keys that are not strings.

```javascript
const people = [
  { name: "Ana", team: "red" },
  { name: "Ben", team: "blue" },
  { name: "Cy", team: "red" },
];
const byTeam = Object.groupBy(people, (p) => p.team);
// { red: [Ana, Cy], blue: [Ben] }
```

## 48: What is an identity function?

An identity function returns its argument without changing it. It is useful as a default value in a pipeline or as a placeholder where a function is required.

```javascript
const identity = (x) => x;
```

## 49: What is a constant function?

A constant function always returns the same value, whatever arguments you give it. It can be a default callback or a simple stub in tests.

```javascript
const alwaysTrue = () => true;
```

## 50: Why do many developers prefer arrow functions in FP code?

Arrow functions are short and do not create their own this value, so they fit well in pipelines and callbacks. Their implicit return makes one-line transformations easy to read. They are not required for FP, but they keep code compact.

---

# Moderate Questions (51-100)

## 51: How do you write a compose helper that works with any number of functions?

compose runs functions from right to left. You can write it with reduceRight. Keep the first function's arguments flexible so the first step can take more than one argument.

```javascript
const compose =
  (...fns) =>
  (value) =>
    fns.reduceRight((acc, fn) => fn(acc), value);

const shout = compose(
  (s) => s + "!",
  (s) => s.toUpperCase(),
);
shout("hi"); // 'HI!'
```

## 52: What are the limits of a simple pipe helper?

A basic pipe takes one value and passes it along. It does not handle async functions, so a step that returns a Promise passes the Promise to the next step. It also does not check types, and it does not stop early when a step fails. For async flows, you need an async pipe that awaits each step.

```javascript
const pipeAsync =
  (...fns) =>
  (value) =>
    fns.reduce(async (acc, fn) => fn(await acc), value);
```

## 53: How does a curry helper work in general?

A generic curry helper checks how many arguments it has received. If that is enough, it calls the original function. If not, it returns a new function that waits for the rest. The helper uses fn.length to know how many arguments the original function expects.

```javascript
const curry = (fn) => {
  const curried = (...args) =>
    args.length >= fn.length
      ? fn(...args)
      : (...more) => curried(...args, ...more);
  return curried;
};

const sum3 = curry((a, b, c) => a + b + c);
sum3(1)(2)(3); // 6
sum3(1, 2)(3); // 6
```

## 54: What is a problem with fn.length in a curry helper?

fn.length counts only the parameters before the first one with a default value or a rest parameter. A function written as (a, b = 2) has a length of 1. Also, functions wrapped by other helpers can lose their original length. Explicit arity or a library helper avoids these surprises.

## 55: How does Ramda's curry differ from a simple curry helper?

Ramda's curry supports placeholders. You can pass R.__ in place of an argument to skip it, so you can fill arguments in any order. Ramda's curry also works with the functions it provides, which are curried by default.

```javascript
import * as R from "ramda";

const half = R.divide(R.__, 2);
half(10); // 5
```

## 56: Why do functional libraries put the data argument last?

In libraries like Ramda, the function's options come first and the data comes last. That order lets you partially apply the options and use the result as a step in a pipeline. The data is the value that changes from step to step, so it goes last.

```javascript
import * as R from "ramda";

const getActiveNames = R.pipe(
  R.filter(R.propEq(true, "active")),
  R.map(R.prop("name")),
);
```

## 57: What is a functor in JavaScript terms?

A functor is a container with a map method that applies a function to the value inside and returns a new container of the same kind. Arrays are functors because map applies a function to each item. Promises are close to functors because then transforms the resolved value.

## 58: Show a simple functor.

This example wraps a value in a box. map runs a function on the value and returns a new box. The original box is not changed.

```javascript
class Box {
  constructor(value) {
    this.value = value;
  }
  map(fn) {
    return new Box(fn(this.value));
  }
}

new Box(4).map((n) => n + 1).map((n) => n * 2).value; // 10
```

## 59: What is a monad in JavaScript terms?

A monad is a container with a way to wrap a value (often called of or unit), a map method, and a flatMap (or bind) method. flatMap runs a function that returns a new container and flattens the result, so you do not get a container inside a container. Promises act like monads because then flattens nested Promises.

## 60: Why does flatMap matter when using a Box that returns a Box?

If map is used with a function that returns a Box, you end up with a Box inside a Box. flatMap avoids this by unwrapping the inner Box before returning it. This lets you chain steps that may each return a new container.

```javascript
class Box {
  constructor(value) {
    this.value = value;
  }
  map(fn) {
    return new Box(fn(this.value));
  }
  flatMap(fn) {
    return fn(this.value);
  }
}

const half = (n) => new Box(n / 2);
new Box(8).flatMap(half).flatMap(half).value; // 2
```

## 61: What is a Maybe type?

Maybe is a container that holds either a value (Just) or nothing (Nothing). Instead of checking for null or undefined at every step, you map over the Maybe and the function runs only when a value is present. It makes missing data explicit in the type of the result.

## 62: How do you write a simple Maybe in JavaScript?

This version uses two classes, Just and Nothing. map runs only on Just. Nothing ignores the function and returns itself.

```javascript
class Just {
  constructor(value) {
    this.value = value;
  }
  map(fn) {
    return Maybe.of(fn(this.value));
  }
  getOrElse() {
    return this.value;
  }
}

class Nothing {
  map() {
    return this;
  }
  getOrElse(fallback) {
    return fallback;
  }
}

const Maybe = {
  of: (value) => (value == null ? new Nothing() : new Just(value)),
};

Maybe.of({ city: "Oslo" })
  .map((u) => u.city)
  .getOrElse("unknown"); // 'Oslo'
Maybe.of(null)
  .map((u) => u.city)
  .getOrElse("unknown"); // 'unknown'
```

## 63: What is an Either type?

Either holds one of two values. By convention, Left holds an error and Right holds a success value. map runs only on Right, so an error passes through the chain unchanged. Either is useful when you want the reason for a failure, while Maybe only says that something is missing.

## 64: How is Either different from throwing an error?

Throwing jumps out of the normal flow and can be caught far away from the code that caused it. Either returns the error as a value, so the caller must handle both cases. This keeps the error in the data flow and makes the control flow easier to follow.

## 65: How do you use optional chaining and nullish coalescing as a simple Maybe?

Optional chaining (?.) stops and returns undefined when a value is null or undefined. The nullish coalescing operator (??) gives a fallback for null or undefined. Together they cover many simple Maybe cases without a container.

```javascript
const city = user?.address?.city ?? "unknown";
```

## 66: What is a limitation of optional chaining compared to a Maybe type?

Optional chaining returns undefined, so the fallback is chosen only at the end. You can lose track of where the value went missing. A Maybe keeps the "no value" state inside the chain and lets you decide the fallback later, but it adds a container and more code.

## 67: What does it mean to make a function total?

A total function returns a result for every valid input. A partial function fails or returns undefined for some inputs. Making a function total often means returning a Maybe or Either instead of undefined or an exception, so the caller must handle the missing case.

## 68: What is a referentially transparent expression?

An expression is referentially transparent when you can replace it with its value without changing the program's behavior. Pure function calls are referentially transparent. This is why pure code is easier to reason about and to optimize.

## 69: What is memoization?

Memoization caches the result of a function for a given set of arguments. The next time the function is called with the same arguments, it returns the cached result. It works well with pure functions, because the same input always gives the same output.

```javascript
const memoize = (fn) => {
  const cache = new Map();
  return (arg) => {
    if (!cache.has(arg)) {
      cache.set(arg, fn(arg));
    }
    return cache.get(arg);
  };
};
```

## 70: What are the limits of the simple memoize helper?

The helper only works with one argument, because the Map key is the argument itself. Objects as keys are compared by reference, so two equal objects produce two cache entries. The cache also grows without limit, so long-running code may need an LRU cache or a size limit.

## 71: How do you memoize a function with several arguments?

You can serialize the arguments into a string key, for example with JSON.stringify. That works for simple values. For complex values, you need a custom key function. Keep the key function simple, because a slow key defeats the purpose of the cache.

```javascript
const memoizeMany = (fn) => {
  const cache = new Map();
  return (...args) => {
    const key = JSON.stringify(args);
    if (!cache.has(key)) {
      cache.set(key, fn(...args));
    }
    return cache.get(key);
  };
};
```

## 72: What is a debounce function?

Debounce delays a function call until a certain time has passed since the last call. It is common for search boxes and window resize handlers. It uses a timer and a closure to keep the timer ID between calls.

```javascript
const debounce = (fn, wait) => {
  let timer;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), wait);
  };
};
```

## 73: What is a throttle function?

Throttle runs a function at most once in a given time window, no matter how many times it is called. A throttled scroll handler runs at a steady rate, while a debounced one waits until scrolling stops.

## 74: How do you avoid mutating an object when updating a nested property?

Copy each object along the path to the property, and replace only the changed part. The unchanged branches keep their old references.

```javascript
const state = { user: { name: "Ana", settings: { theme: "light" } } };

const next = {
  ...state,
  user: {
    ...state.user,
    settings: { ...state.user.settings, theme: "dark" },
  },
};
```

## 75: Why does this nested update pattern get tedious, and what helps?

Deep updates take many nested spreads, and each level is easy to get wrong. Helpers such as Ramda's assocPath, Immer's produce or a small set function can apply the change for you. Immer lets you write code that looks like mutation while it returns a new object.

## 76: What is Immer and how does it fit into FP-style React state?

Immer is a library with a produce function. You pass it the current state and a function that changes a draft copy. Immer returns a new state and keeps the old one unchanged, using structural sharing for the parts that did not change. React's state updates need new references, so Immer works well with useState and reducers.

```javascript
import { produce } from "immer";

const next = produce(state, (draft) => {
  draft.user.settings.theme = "dark";
});
```

## 77: What is structural sharing?

Structural sharing means a new version of a data structure reuses the unchanged parts of the old one. Only the path to the changed value is copied. This makes immutable updates cheap in time and memory, and libraries such as Immer and Immutable.js use it.

## 78: How does reduce replace a loop that builds an object?

You start with an empty object as the accumulator and add a key on each step. Return a new object each time to keep the step pure. For large inputs, spreading a growing object is slow, so a Map or a plain mutation inside a local, private variable may be a better choice.

```javascript
const countBy = (items, key) =>
  items.reduce(
    (acc, item) => ({ ...acc, [item[key]]: (acc[item[key]] ?? 0) + 1 }),
    {},
  );
```

## 79: Why can reduce with spread be slow on large arrays?

Each spread copies all the existing keys, so the total work grows with the square of the number of items. For a few hundred items, it does not matter. For tens of thousands, it becomes noticeable. A local mutable object inside the function, which is never shared, keeps the result pure from the outside.

## 80: What is a transducer?

A transducer is a way to build one combined transformation from several steps like map and filter, so the data is walked only once. Ramda provides them through R.transduce and R.into. Native arrays create an intermediate array for each step, while transducers avoid that.

## 81: What are iterator helpers and how do they relate to FP?

Iterator helpers, added in ES2025, add methods such as map, filter, take and reduce to iterators. They are lazy: work happens only when you pull a value. They let you chain steps over large or infinite sequences without creating arrays in between.

```javascript
function* naturals() {
  let n = 1;
  while (true) yield n++;
}

naturals()
  .filter((n) => n % 2 === 0)
  .map((n) => n * n)
  .take(3)
  .toArray();
// [4, 16, 36]
```

## 82: What is a generator and how does it help with FP?

A generator is a function that can pause and resume, and it returns an iterator. Generators produce values one at a time, which is useful for lazy sequences and for turning stateful loops into a pull-based flow. They make it easy to write infinite sequences.

## 83: What is a side effect boundary?

A side effect boundary is a place in the code where pure logic meets the outside world, such as a database call or a DOM update. The idea is to keep most of the code pure and push side effects to the edges. This makes the core logic easy to test and the effects easy to find.

## 84: How do you test a function that has a side effect in it?

Split the function. Move the calculation into a pure function and keep the effect in a thin wrapper. Test the pure function with plain inputs. Test the wrapper with a mock or a fake, but keep it small.

```javascript
// Pure part: easy to test
const buildGreeting = (user) => `Hello, ${user.name}`;

// Effect part: thin wrapper
const greetUser = (user) => console.log(buildGreeting(user));
```

## 85: What are the functional ways to handle async work in JavaScript?

Promises and async/await are the usual tools. You can keep the code functional by returning Promises from pure functions and chaining them with then or by awaiting them in a pipeline. Avoid changing shared variables inside callbacks, and pass data along the chain instead.

## 86: Why should map not return a Promise without awaiting it?

If the callback is async, map returns an array of Promises, not values. Use Promise.all to wait for them all: await Promise.all(items.map(fetchItem)). Without it, the next step receives Promises, and errors may go unhandled.

## 87: How does Promise.all differ from running Promises one after another?

Promise.all starts all the work at once and resolves when every Promise resolves, or rejects as soon as one rejects. Running them one after another with a loop and await waits for each one before starting the next. Use Promise.all when the calls do not depend on each other.

## 88: What does Object.freeze do to an array?

It stops adding, removing and changing items by index, and it stops changing the length. Array methods that mutate, such as push and sort, throw a TypeError in strict mode because the array cannot change. Non-mutating methods such as map and toSorted still work.

## 89: Why is a frozen array still useful with non-mutating methods?

You can pass a frozen array to a function and know it will not change. Non-mutating methods create new arrays, so they keep working. This is a simple way to protect shared data from accidental changes.

## 90: How do you check that a function is pure in a test?

Call it twice with the same input and check that the results are equal. Pass a frozen input and check that it does not throw. Check that the function does not use globals or the time. Property-based testing with a library such as fast-check can check many random inputs.

## 91: What is property-based testing?

Property-based testing checks that a rule holds for many generated inputs. For example, sorting twice gives the same result as sorting once. Libraries such as fast-check generate inputs and try to find a counterexample. It suits pure functions well.

## 92: What is a point-free pipeline with Ramda?

Ramda's R.pipe and R.map let you build a pipeline without naming the data. The functions are curried, so each step waits for the data at the end.

```javascript
import * as R from "ramda";

const totalAdults = R.pipe(
  R.filter(R.propSatisfies(R.gte(R.__, 18), "age")),
  R.map(R.prop("price")),
  R.sum,
);
```

## 93: What is the downside of point-free style?

Point-free code can be hard to read when there are many steps or when the functions are complex. Naming a few intermediate values often makes the code clearer. Use point-free style when it makes the flow easier to see, not as a rule.

## 94: What is the difference between a reducer and a pure reducer in React?

A React reducer takes the current state and an action and returns the next state. It must be pure: the same state and action must give the same result, and the reducer must not mutate state. React may call a reducer twice in development to check this.

## 95: How do you write a reducer that does not mutate the state?

Return a new object or array for the parts that change. Use the spread operator or a helper, and handle each action type with a switch or a lookup object.

```javascript
function cartReducer(state, action) {
  switch (action.type) {
    case "add":
      return { ...state, items: [...state.items, action.item] };
    case "clear":
      return { ...state, items: [] };
    default:
      return state;
  }
}
```

## 96: What is the difference between useMemo and memoize?

useMemo is a React hook that caches a computed value between renders, based on a dependency list. A memoize helper caches a function's results across any calls. useMemo depends on React's render cycle, and the cache is tied to one component instance.

## 97: Should you wrap every component callback in useCallback to follow FP style?

No. useCallback and useMemo add their own cost, and they only help when a child component checks props by reference or when the value is expensive. Keep code pure and simple first. Add memoization after you measure a real problem.

## 98: How do you write a custom hook in a functional style?

A custom hook is a function that uses other hooks and returns a value. Keep the calculation part pure and pass in the data it needs. Avoid storing shared mutable values outside the hook. This keeps the hook predictable and easier to test.

## 99: What is a lens in FP?

A lens is a pair of functions, a getter and a setter, that focus on one part of a nested object. A lens lets you read and update a deep value without writing the nested spread by hand. Ramda provides lenses through R.lensProp, R.lensPath and R.over.

```javascript
import * as R from "ramda";

const nameLens = R.lensPath(["user", "name"]);
const updated = R.set(nameLens, "Ben", state);
```

## 100: How do you decide whether a function should be pure?

A function should be pure when its job is to calculate a value from its inputs, such as formatting, filtering or summing. It should not be pure when its job is to save, send, render or log something. The usual approach is to keep the logic pure and push the effects to a thin outer layer.

---

# Advanced Questions (101-150)

## 101: How does a generic curry helper decide when to stop collecting arguments?

It compares the number of collected arguments with the arity of the original function. The arity comes from fn.length. Once enough arguments are collected, it calls the function. Otherwise it returns a new function that waits for more arguments. Rest and default parameters change fn.length, so a helper that relies on it needs an explicit arity for those functions.

## 102: What is the problem with currying variadic functions?

A variadic function, such as Math.max, accepts any number of arguments. It has no fixed arity, so a curry helper cannot know when to call it. You need an explicit arity or a different API, such as passing an array.

## 103: How does a pipe implemented with reduce differ from one implemented as a loop?

They behave the same for synchronous functions. The reduce version creates a closure for each step by calling reduce, but the cost is small. A loop can be easier to step through in a debugger and can stop early with a return. Choose by readability for your team.

## 104: How do you make a pipeline that short-circuits on an error?

Use Either or a similar wrapper. Each step runs only on Right. When a step returns Left, the next steps skip and the Left flows to the end. This avoids try/catch in every step and keeps the error in the data.

```javascript
const chain = (value, ...steps) =>
  steps.reduce((acc, step) => (acc.isRight ? step(acc.value) : acc), value);
```

## 105: How does Haskell-style type safety compare with JavaScript FP libraries?

JavaScript does not check types at compile time. Libraries such as fp-ts add types for Option and Either and rely on TypeScript to check that you handle each case. TypeScript's union types and discriminated unions get you part of the way with less code. The result is safer code, but with more ceremony.

## 106: What is a discriminated union and how does it help FP code in TypeScript?

A discriminated union is a union of object types with a shared field, such as a tag. A switch on the tag narrows the type. Result types like { ok: true, value } or { ok: false, error } are an example. They model Either without a library.

```typescript
type Result<T, E> = { ok: true; value: T } | { ok: false; error: E };

function parseAge(input: string): Result<number, string> {
  const n = Number(input);
  return Number.isInteger(n) && n >= 0
    ? { ok: true, value: n }
    : { ok: false, error: "bad age" };
}
```

## 107: What is the fp-ts Option type, and is fp-ts still a good choice?

fp-ts provides Option, Either, pipe and many helpers for functional code in TypeScript. Check its current status on the project page before adopting it, and compare it with newer options such as Effect. The choice affects a whole codebase, so it is worth a short review.

## 108: How does a Monad differ from a Promise in practice?

Promises are eager: they start the work as soon as you create them. Monads like the Task type in fp-ts are lazy: they describe work that runs only when you call them. Lazy values make it easier to compose and retry work, but they add a step the team must learn.

## 109: What is the trampoline technique?

A trampoline turns recursive calls into a loop. Each recursive step returns a function (a thunk) that describes the next step, instead of calling itself. A loop keeps calling the thunks until it gets a plain value. This avoids stack overflow for deep recursion.

```javascript
const trampoline =
  (fn) =>
  (...args) => {
    let result = fn(...args);
    while (typeof result === "function") {
      result = result();
    }
    return result;
  };

// The step returns a thunk instead of calling itself
const sumStep = (n, acc = 0) => (n === 0 ? acc : () => sumStep(n - 1, acc + n));
const sumTo = trampoline(sumStep);
sumTo(100000); // 5000050000
```

## 110: Why is the trampoline example above safe for big inputs?

Each call to a thunk returns to the loop before the next step starts, so the call stack does not grow. The thunk closes over the values it needs, so the state moves forward through arguments. The cost is an extra function allocation per step.

## 111: How do you write a lazy sequence without generators?

You can write a small object with a next method that returns the next value on demand. Each transformation wraps the previous source and produces a new source. This is what generators and iterator helpers do for you.

## 112: What is the cost of a long chain of map calls on a big array?

Each map call creates a new array and walks the whole input. A chain of three maps does three passes and allocates two temporary arrays. For big data, a single reduce or a transducer combines the steps into one pass.

## 113: What is the difference between an eager and a lazy pipeline in terms of memory?

An eager pipeline creates a full array after each step, so peak memory grows with the largest intermediate array. A lazy pipeline processes one item at a time and holds only the current item. Lazy pipelines suit large or streaming inputs.

## 114: How does structural sharing work in a persistent data structure?

A persistent data structure, such as a tree with branching, copies only the nodes on the path to the changed value. The rest of the nodes are shared with the old version. Immutable.js and similar libraries use this idea to keep updates cheap.

## 115: Why is the spread-based update slow for big objects, and what helps?

Spread copies every own key of the object on each update. For big objects, this costs time and garbage collection. Persistent data structures or a copy-on-write approach keep the cost proportional to the change, not the total size.

## 116: How do React and immutable data work together for rendering?

React decides whether to re-render a component by comparing references, not deep values. When you create a new object or array with the changes, the reference changes and React sees the update. If you mutate an object in place, React may not re-render, so immutable updates are required.

## 117: How does React.memo interact with immutable props?

React.memo skips a re-render when props are equal by shallow comparison. Immutable updates keep the references of unchanged props, so memo works well. If a new object is created on every render, memo cannot skip the render.

## 118: What is the risk of an unstable callback reference in a React child?

A new function on each render makes a memoized child re-render, because its prop reference changed. useCallback keeps the reference stable when its dependencies do not change. Use it when the child is memoized or when the callback is a dependency of an effect.

## 119: What is the Redux approach to immutable state?

Redux reducers must be pure and return new state objects. Redux Toolkit uses Immer inside createSlice, so you can write code that looks like mutation. Immer produces the new state, and Redux compares references to detect changes.

## 120: How do you test a reducer in isolation?

Call the reducer with a state and an action, then compare the returned state with the expected value using deep equality. Because the reducer is pure, you do not need to mock the store. Test edge cases such as unknown action types and the initial state.

## 121: How do you design an API for a functional library?

Put data arguments last so functions can be partially applied, keep functions pure, return new values, and make missing values explicit with types. Avoid hidden global state, and keep names short but clear. Offer both curried and normal forms if the library is for both styles.

## 122: How do you handle errors in a functional library without throwing?

Return a Result or Either value from functions that can fail. Document which functions can fail and what the error looks like. Keep throw for programming mistakes, such as invalid arguments that should never happen, so the error is loud and rare.

## 123: What is the trade-off of wrapping every value in a monad?

Wrapping adds a layer for the reader and for the stack traces. Debugging is harder because the value is inside a container and each step runs later. Teams need time to learn the vocabulary. Benefits are safer chaining and explicit failure, which pay off in large code paths.

## 124: How does a memoized function behave with object arguments?

The default cache key uses the object reference, so two equal objects cause two cache entries. If you create the object on each call, the cache never hits. Pass stable references, use a key function based on the relevant fields, or use a WeakMap so entries go away when the object is garbage collected.

```javascript
const memoizeByObject = (fn) => {
  const cache = new WeakMap();
  return (obj) => {
    if (!cache.has(obj)) {
      cache.set(obj, fn(obj));
    }
    return cache.get(obj);
  };
};
```

## 125: What is a weakness of WeakMap for memoization?

WeakMap only accepts object keys, so you cannot use strings or numbers as keys. It also has no size or iteration, so you cannot inspect the cache or clear it on demand.

## 126: How do closures cause memory leaks in FP-style code?

A closure keeps every variable from its outer scope alive, even ones it does not use. If a long-lived closure captures a large array or a DOM node, that data stays in memory. Capture only the values you need, for example by passing them as arguments to a helper, and release listeners you no longer need.

## 127: How does a closure in a loop capture variables?

With var, all closures share one variable, so they all see its final value. With let or const in a for loop, each iteration gets its own binding, so each closure keeps its own value. Functional code avoids the problem by creating functions from a helper that takes the value as an argument.

## 128: How would you implement a memoized recursive function that does not blow the stack for large inputs?

Use an iterative loop with a cache, or convert the recursion to a trampoline. A memoized recursive Fibonacci can still hit the stack limit for large n, so an iterative version with two variables is safer and faster. Choose the approach based on how deep the recursion can go.

## 129: What is the difference between tail-recursive style and an iterative loop in JavaScript?

Both do the same work. A loop uses constant stack space. A recursive function uses stack frames for each call unless the engine optimizes tail calls, which only Safari does. For portable code, use a loop or a trampoline.

## 130: What is a free monad, and is it useful in JavaScript?

A free monad describes a program as a data structure of instructions and separates that description from the code that runs it. You write an interpreter to run the instructions in a real environment or a test environment. It is useful for testing and for complex workflows, but it adds a lot of code, so most JavaScript teams do not need it.

## 131: How do effect systems help with side effects?

An effect system tracks side effects in the type system or in a runtime value, so you can see which functions do I/O. Effect values describe work that runs later, and an interpreter runs them with the real services. This helps testing and makes dependencies explicit.

## 132: How do you inject dependencies into a pure function style?

Pass the dependencies as arguments, or partially apply them with a curried function. The outer function receives the database client or the clock, and returns the inner function that uses them. This keeps the inner logic pure and testable.

```javascript
const makeGetUser = (db) => async (id) => db.users.findById(id);
const getUser = makeGetUser(realDb);
```

## 133: How do you handle time in pure code?

Do not call Date.now or new Date inside the core logic. Pass the current time as an argument. This makes results repeatable in tests and avoids hidden inputs.

## 134: How do you handle randomness in pure code?

Pass a random number generator as an argument, or pass the random values in. A seeded generator makes tests repeatable. Keep Math.random in the outer layer only.

## 135: What is a Reader monad in FP terms?

A Reader wraps a function that takes an environment (configuration or services) and returns a value. Chaining Readers lets each step use the environment without passing it by hand. In JavaScript, you can get the same effect by passing an object of dependencies through curried functions.

## 136: How do generators support lazy FP pipelines in async code?

Async generators with for await...of let you process a stream of values as they arrive. Each step can filter or transform the stream, and values flow one at a time. Memory use stays low because you never hold the whole stream.

## 137: What is the cost of making every function pure with copying in a hot loop?

Copying data in a hot loop adds garbage collection pressure and can slow the code a lot. Profile first. Often you can keep the public API pure and use local mutation inside a function, where the mutation is never seen by callers.

## 138: What is local mutation and why is it acceptable in pure functions?

Local mutation means changing a variable that is created inside the function and never shared outside it. Callers cannot see the change, so the function is still pure from the outside. A loop that pushes into a new local array is one example.

## 139: How do you design a deeply immutable config object for a large app?

Build the config once with a deep freeze helper, or use a schema library that returns frozen values. Keep it in one module, export it as a constant, and do not put functions with side effects in it. Tests can use a separate config built from the same factory.

## 140: How does immutability affect garbage collection?

Immutable updates create new objects, so the engine must collect the old ones. Generational garbage collectors handle short-lived objects well, so most updates are cheap. Very large or frequent updates can still add pauses, so measure before optimizing.

## 141: How do you migrate a mutable codebase to FP style without a rewrite?

Start with the leaves: pure helpers and data transforms. Replace push and sort with spread, filter and toSorted in small changes. Add tests before each change. Move side effects to the edges one module at a time, so each step is small and easy to review.

## 142: How do you compare the cost of a native array pipeline with a library pipeline?

Measure with a benchmark on realistic data. Native methods are fast and need no dependency. A library adds a bundle cost and may add overhead per step, but gives helpers such as curry or lenses. Choose based on bundle size, team skill and measured speed.

## 143: How do you handle optional values across many layers without Maybe?

Decide at each boundary whether the value may be missing. Use optional chaining and nullish coalescing for simple cases. In typed code, return a union type that includes undefined, so TypeScript forces the caller to handle it. Keep Maybe for deep chains where the missing case should flow through many steps.

## 144: How does TypeScript help with currying and composition?

TypeScript can type curried functions with generic overloads and infer the output of pipe. Libraries like fp-ts and Ramda's types use this to check that each step's output matches the next step's input. Type errors then point to the exact step that is wrong.

## 145: What is a common mistake with type inference in long pipes?

Long pipes can give hard-to-read error messages, because TypeScript reports the error on the whole pipe call. Splitting the pipe into named steps with explicit types gives clearer errors and better editor hints.

## 146: How would you design a data pipeline that processes a stream of events in a functional way?

Use an async generator or a stream API. Each stage is a pure function that transforms one event, with side effects, such as writing to a database, at the final stage. Add backpressure so slow stages do not run out of memory. Keep each stage small so you can test it alone.

## 147: What is idempotence and why does it matter for FP-style workflows?

An operation is idempotent when running it twice gives the same result as running it once. Pure functions are idempotent by nature. Side effects, such as sending an email, need idempotency keys so retries do not repeat the effect.

## 148: How do you test an FP pipeline end to end?

Test each pure stage with unit tests and small inputs. Test the composition with a few realistic cases. For the effect layer, use integration tests against a real or containerized service. Keep the number of effect tests small, since the pure tests cover most of the logic.

## 149: What is a scenario where FP style is a bad fit in JavaScript?

Code that is heavily stateful and UI-driven, such as a canvas game loop or a text editor, often needs mutation for speed and clear state. Forcing pure functions there adds copying and makes the code harder to follow. Use FP where the data flow is clear and keep mutation local where it helps.

## 150: How would you explain the value of FP to a team that writes mostly imperative code?

Start with one benefit the team already feels, such as fewer bugs from shared state, or tests that need no mocks. Show a small refactor from a loop with mutation to a map and filter. Let the team choose where to apply FP, and keep side effects at the edges, so the code stays readable for everyone.
