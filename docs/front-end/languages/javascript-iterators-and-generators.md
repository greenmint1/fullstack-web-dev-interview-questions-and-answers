# JavaScript Iterators and Generators Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target modern JavaScript (ES2025 and later) and assume Node.js 22 or newer unless a question says otherwise. Iterator helpers and `Array.fromAsync` need Node.js 22 or newer, and `Iterator.concat` should be checked against your Node.js version before you use it.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is an iterator in JavaScript?](#1-what-is-an-iterator-in-javascript)
- [2: What is an iterable?](#2-what-is-an-iterable)
- [3: How does a for...of loop use the iteration protocol?](#3-how-does-a-forof-loop-use-the-iteration-protocol)
- [4: What does the done property mean in an iterator result?](#4-what-does-the-done-property-mean-in-an-iterator-result)
- [5: What is Symbol.iterator?](#5-what-is-symboliterator)
- [6: Which built-in types are iterable?](#6-which-built-in-types-are-iterable)
- [7: Why does for...of fail on a plain object, and how do you fix it?](#7-why-does-forof-fail-on-a-plain-object-and-how-do-you-fix-it)
- [8: What is a generator function?](#8-what-is-a-generator-function)
- [9: What happens when you call a generator function?](#9-what-happens-when-you-call-a-generator-function)
- [10: What does yield do?](#10-what-does-yield-do)
- [11: How do you read values from a generator?](#11-how-do-you-read-values-from-a-generator)
- [12: What does return do inside a generator?](#12-what-does-return-do-inside-a-generator)
- [13: Does for...of show the value from a generator's return statement?](#13-does-forof-show-the-value-from-a-generators-return-statement)
- [14: What is the difference between yield and return in a generator?](#14-what-is-the-difference-between-yield-and-return-in-a-generator)
- [15: Is a generator object iterable?](#15-is-a-generator-object-iterable)
- [16: How do spread and destructuring use iterators?](#16-how-do-spread-and-destructuring-use-iterators)
- [17: How do you write a range generator?](#17-how-do-you-write-a-range-generator)
- [18: How do you stop an infinite generator?](#18-how-do-you-stop-an-infinite-generator)
- [19: How does destructuring close an iterator?](#19-how-does-destructuring-close-an-iterator)
- [20: How do you turn an iterable into an array?](#20-how-do-you-turn-an-iterable-into-an-array)
- [21: What does iterating over a Map give you?](#21-what-does-iterating-over-a-map-give-you)
- [22: What do keys(), values() and entries() return on an array?](#22-what-do-keys-values-and-entries-return-on-an-array)
- [23: Can you reuse a generator after it finishes?](#23-can-you-reuse-a-generator-after-it-finishes)
- [24: What is the difference between an array and an iterator?](#24-what-is-the-difference-between-an-array-and-an-iterator)
- [25: How do you check whether a value is iterable?](#25-how-do-you-check-whether-a-value-is-iterable)
- [26: What is the global Iterator object?](#26-what-is-the-global-iterator-object)
- [27: What does Iterator.from do?](#27-what-does-iteratorfrom-do)
- [28: How does the map helper work?](#28-how-does-the-map-helper-work)
- [29: How does the filter helper work?](#29-how-does-the-filter-helper-work)
- [30: What does take do?](#30-what-does-take-do)
- [31: What does toArray do?](#31-what-does-toarray-do)
- [32: What is the difference between drop and take?](#32-what-is-the-difference-between-drop-and-take)
- [33: How do you define a generator method in a class?](#33-how-do-you-define-a-generator-method-in-a-class)
- [34: What are the three main methods on a generator object?](#34-what-are-the-three-main-methods-on-a-generator-object)
- [35: Can you pass a value into a generator with next?](#35-can-you-pass-a-value-into-a-generator-with-next)
- [36: How does yield* work in its simplest form?](#36-how-does-yield-work-in-its-simplest-form)
- [37: What is an async iterator?](#37-what-is-an-async-iterator)
- [38: What does for await...of do?](#38-what-does-for-awaitof-do)
- [39: What is an async generator?](#39-what-is-an-async-generator)
- [40: Can you use for await...of with a regular array?](#40-can-you-use-for-awaitof-with-a-regular-array)
- [41: Are Node.js readable streams async iterable?](#41-are-nodejs-readable-streams-async-iterable)
- [42: How do you read a file in chunks with for await?](#42-how-do-you-read-a-file-in-chunks-with-for-await)
- [43: What does calling next() on an async generator return?](#43-what-does-calling-next-on-an-async-generator-return)
- [44: Why does forEach not work with async callbacks?](#44-why-does-foreach-not-work-with-async-callbacks)
- [45: Why are generators useful for large data sets?](#45-why-are-generators-useful-for-large-data-sets)
- [46: Can a generator take parameters?](#46-can-a-generator-take-parameters)
- [47: What happens if the generator body throws an error?](#47-what-happens-if-the-generator-body-throws-an-error)
- [48: How do you write a generator method in an object literal?](#48-how-do-you-write-a-generator-method-in-an-object-literal)
- [49: How does spreading a string work?](#49-how-does-spreading-a-string-work)
- [50: When would you pick a generator over an array?](#50-when-would-you-pick-a-generator-over-an-array)

### Moderate Questions (51-100)

- [51: How does yield* delegate to another generator?](#51-how-does-yield-delegate-to-another-generator)
- [52: How do you send values into a running generator?](#52-how-do-you-send-values-into-a-running-generator)
- [53: What does generator.return(value) do?](#53-what-does-generatorreturnvalue-do)
- [54: What does generator.throw(error) do?](#54-what-does-generatorthrowerror-do)
- [55: How do you run cleanup when a consumer stops early?](#55-how-do-you-run-cleanup-when-a-consumer-stops-early)
- [56: How do you build paginated API data with an async generator?](#56-how-do-you-build-paginated-api-data-with-an-async-generator)
- [57: How do you build a lazy pipeline with generators?](#57-how-do-you-build-a-lazy-pipeline-with-generators)
- [58: What is the difference between eager and lazy evaluation here?](#58-what-is-the-difference-between-eager-and-lazy-evaluation-here)
- [59: How do you use the map and filter iterator helpers?](#59-how-do-you-use-the-map-and-filter-iterator-helpers)
- [60: How do take and drop work in a chain?](#60-how-do-take-and-drop-work-in-a-chain)
- [61: What does toArray do, and when should you avoid it?](#61-what-does-toarray-do-and-when-should-you-avoid-it)
- [62: What is Iterator.from for in practice?](#62-what-is-iteratorfrom-for-in-practice)
- [63: How does flatMap work on iterators?](#63-how-does-flatmap-work-on-iterators)
- [64: How do you make a custom class iterable?](#64-how-do-you-make-a-custom-class-iterable)
- [65: How can one object offer more than one iteration order?](#65-how-can-one-object-offer-more-than-one-iteration-order)
- [66: What is the difference between an iterable and an iterator when it comes to reuse?](#66-what-is-the-difference-between-an-iterable-and-an-iterator-when-it-comes-to-reuse)
- [67: How do you read a Node.js stream line by line?](#67-how-do-you-read-a-nodejs-stream-line-by-line)
- [68: What is Symbol.asyncIterator?](#68-what-is-symbolasynciterator)
- [69: What happens when for await...of meets an array of promises?](#69-what-happens-when-for-awaitof-meets-an-array-of-promises)
- [70: How do you write an async generator that also awaits?](#70-how-do-you-write-an-async-generator-that-also-awaits)
- [71: How do you get the first N results from an async generator?](#71-how-do-you-get-the-first-n-results-from-an-async-generator)
- [72: What does Array.fromAsync do?](#72-what-does-arrayfromasync-do)
- [73: How do you use Array.fromAsync with an async map function?](#73-how-do-you-use-arrayfromasync-with-an-async-map-function)
- [74: How do errors in a generator reach the consumer?](#74-how-do-errors-in-a-generator-reach-the-consumer)
- [75: How do you debug a generator that seems to loop forever?](#75-how-do-you-debug-a-generator-that-seems-to-loop-forever)
- [76: How do you process a list in fixed-size batches with a generator?](#76-how-do-you-process-a-list-in-fixed-size-batches-with-a-generator)
- [77: How do you limit concurrency when processing an async iterable?](#77-how-do-you-limit-concurrency-when-processing-an-async-iterable)
- [78: How does a generator pause and resume the calling code?](#78-how-does-a-generator-pause-and-resume-the-calling-code)
- [79: How do you write a generator that reads from two sources in turn?](#79-how-do-you-write-a-generator-that-reads-from-two-sources-in-turn)
- [80: How do you merge several async iterables into one?](#80-how-do-you-merge-several-async-iterables-into-one)
- [81: What does it mean that the Iterator helpers are lazy?](#81-what-does-it-mean-that-the-iterator-helpers-are-lazy)
- [82: Which Iterator helper methods are terminal?](#82-which-iterator-helper-methods-are-terminal)
- [83: How do reduce and find work on iterators?](#83-how-do-reduce-and-find-work-on-iterators)
- [84: What does some and every do on an iterator?](#84-what-does-some-and-every-do-on-an-iterator)
- [85: How do you use forEach with an iterator helper?](#85-how-do-you-use-foreach-with-an-iterator-helper)
- [86: How do you detect whether iterator helpers are available?](#86-how-do-you-detect-whether-iterator-helpers-are-available)
- [87: What is Iterator.concat, and what is its status?](#87-what-is-iteratorconcat-and-what-is-its-status)
- [88: How do you read a large CSV file and parse each row lazily?](#88-how-do-you-read-a-large-csv-file-and-parse-each-row-lazily)
- [89: How do you use readline's async iterator with a header row?](#89-how-do-you-use-readlines-async-iterator-with-a-header-row)
- [90: What is the advantage of using the events.on helper for async iteration?](#90-what-is-the-advantage-of-using-the-eventson-helper-for-async-iteration)
- [91: How do you cancel a for await loop?](#91-how-do-you-cancel-a-for-await-loop)
- [92: How does error handling differ between sync and async generators?](#92-how-does-error-handling-differ-between-sync-and-async-generators)
- [93: How do you wrap a callback API as an async iterable?](#93-how-do-you-wrap-a-callback-api-as-an-async-iterable)
- [94: What does Array.from do with a generator that has a map function?](#94-what-does-arrayfrom-do-with-a-generator-that-has-a-map-function)
- [95: How do you pass a generator into Promise.all?](#95-how-do-you-pass-a-generator-into-promiseall)
- [96: How do generators help with pagination of database results?](#96-how-do-generators-help-with-pagination-of-database-results)
- [97: What is a generator-based state machine?](#97-what-is-a-generator-based-state-machine)
- [98: What does Iterator.prototype.take do to the source iterator when it finishes?](#98-what-does-iteratorprototypetake-do-to-the-source-iterator-when-it-finishes)
- [99: Can you call next() on an iterator while it is already running?](#99-can-you-call-next-on-an-iterator-while-it-is-already-running)
- [100: What is a good rule for choosing between generator functions and async generators?](#100-what-is-a-good-rule-for-choosing-between-generator-functions-and-async-generators)

### Advanced Questions (101-150)

- [101: How does the iterator closing protocol work?](#101-how-does-the-iterator-closing-protocol-work)
- [102: What happens to return() when yield* is delegating?](#102-what-happens-to-return-when-yield-is-delegating)
- [103: How are generator objects implemented internally?](#103-how-are-generator-objects-implemented-internally)
- [104: What is the performance cost of generators?](#104-what-is-the-performance-cost-of-generators)
- [105: Why does take close its source iterator?](#105-why-does-take-close-its-source-iterator)
- [106: How do async iterators provide backpressure?](#106-how-do-async-iterators-provide-backpressure)
- [107: How do async iterators differ from Node.js streams in buffering?](#107-how-do-async-iterators-differ-from-nodejs-streams-in-buffering)
- [108: How do you stop an async pipeline when a client disconnects?](#108-how-do-you-stop-an-async-pipeline-when-a-client-disconnects)
- [109: What is the danger of yielding inside a finally block?](#109-what-is-the-danger-of-yielding-inside-a-finally-block)
- [110: Why can't you use await inside a sync generator?](#110-why-cant-you-use-await-inside-a-sync-generator)
- [111: What happens when a promise yielded by an async generator rejects?](#111-what-happens-when-a-promise-yielded-by-an-async-generator-rejects)
- [112: How do you write a tee function for iterators?](#112-how-do-you-write-a-tee-function-for-iterators)
- [113: Can a generator call next() on itself?](#113-can-a-generator-call-next-on-itself)
- [114: What does return() do when the generator is running?](#114-what-does-return-do-when-the-generator-is-running)
- [115: How do Node.js web streams work as async iterables?](#115-how-do-nodejs-web-streams-work-as-async-iterables)
- [116: How do recursive yield* calls behave with deep trees?](#116-how-do-recursive-yield-calls-behave-with-deep-trees)
- [117: What is the cost of spreading a huge iterable into a function call?](#117-what-is-the-cost-of-spreading-a-huge-iterable-into-a-function-call)
- [118: Why are generator functions not constructors?](#118-why-are-generator-functions-not-constructors)
- [119: How do you memoize the results of an iterator?](#119-how-do-you-memoize-the-results-of-an-iterator)
- [120: How do microtasks affect the order of async generator output?](#120-how-do-microtasks-affect-the-order-of-async-generator-output)
- [121: How would you process a 10 GB log file in constant memory?](#121-how-would-you-process-a-10-gb-log-file-in-constant-memory)
- [122: How do you build a streaming CSV pipeline with backpressure?](#122-how-do-you-build-a-streaming-csv-pipeline-with-backpressure)
- [123: How do you make a generator-based job queue resumable after a crash?](#123-how-do-you-make-a-generator-based-job-queue-resumable-after-a-crash)
- [124: Why do file handles leak in some for await loops, and how do you fix it?](#124-why-do-file-handles-leak-in-some-for-await-loops-and-how-do-you-fix-it)
- [125: How do you read the first value of several async iterators and then clean up the rest?](#125-how-do-you-read-the-first-value-of-several-async-iterators-and-then-clean-up-the-rest)
- [126: What does reduce do on an iterator with no initial value?](#126-what-does-reduce-do-on-an-iterator-with-no-initial-value)
- [127: How do you avoid running an iterator chain twice?](#127-how-do-you-avoid-running-an-iterator-chain-twice)
- [128: Why is Promise.all with a generator not a good fit for very large inputs?](#128-why-is-promiseall-with-a-generator-not-a-good-fit-for-very-large-inputs)
- [129: How does the spec treat return() on a generator that has not started?](#129-how-does-the-spec-treat-return-on-a-generator-that-has-not-started)
- [130: How do you write a custom iterator class with cleanup?](#130-how-do-you-write-a-custom-iterator-class-with-cleanup)
- [131: How do you test a generator?](#131-how-do-you-test-a-generator)
- [132: How would you build a rate-limited async generator?](#132-how-would-you-build-a-rate-limited-async-generator)
- [133: How do you merge async iterables by arrival order?](#133-how-do-you-merge-async-iterables-by-arrival-order)
- [134: How do you turn a Node.js stream pipeline into an async iterable?](#134-how-do-you-turn-a-nodejs-stream-pipeline-into-an-async-iterable)
- [135: How do you type generators in TypeScript?](#135-how-do-you-type-generators-in-typescript)
- [136: Do generators keep this and arguments from the call site?](#136-do-generators-keep-this-and-arguments-from-the-call-site)
- [137: How do you memoize a generator's results across calls?](#137-how-do-you-memoize-a-generators-results-across-calls)
- [138: How do you feed a generator into a worker pool with backpressure?](#138-how-do-you-feed-a-generator-into-a-worker-pool-with-backpressure)
- [139: How do errors move through nested generators that use yield*?](#139-how-do-errors-move-through-nested-generators-that-use-yield)
- [140: How does cleanup run when nested for...of loops break?](#140-how-does-cleanup-run-when-nested-forof-loops-break)
- [141: What happens when the consumer throws inside a for...of body?](#141-what-happens-when-the-consumer-throws-inside-a-forof-body)
- [142: What is the memory risk of holding a reference to an iterator?](#142-what-is-the-memory-risk-of-holding-a-reference-to-an-iterator)
- [143: How do you race two async iterators to get the first value, and why is cleanup needed?](#143-how-do-you-race-two-async-iterators-to-get-the-first-value-and-why-is-cleanup-needed)
- [144: How do Iterator helpers compare with array methods for performance?](#144-how-do-iterator-helpers-compare-with-array-methods-for-performance)
- [145: How do you build a lazy pipeline that can run on a worker thread?](#145-how-do-you-build-a-lazy-pipeline-that-can-run-on-a-worker-thread)
- [146: How does a generator differ from a closure-based iterator?](#146-how-does-a-generator-differ-from-a-closure-based-iterator)
- [147: How would you write a retry wrapper for an async generator?](#147-how-would-you-write-a-retry-wrapper-for-an-async-generator)
- [148: How do you paginate a cursor API with for await and handle rate limits?](#148-how-do-you-paginate-a-cursor-api-with-for-await-and-handle-rate-limits)
- [149: How do you yield items in batches of N from an async source?](#149-how-do-you-yield-items-in-batches-of-n-from-an-async-source)
- [150: What are common pitfalls with generators and async iterators in production?](#150-what-are-common-pitfalls-with-generators-and-async-iterators-in-production)

---

# Easy Questions (1-50)

## 1: What is an iterator in JavaScript?

An iterator is an object with a `next()` method. Each call to `next()` returns an object with two properties: `value` (the current item) and `done` (a boolean that is `true` when there are no more items).

```js
const iter = [10, 20][Symbol.iterator]();

console.log(iter.next()); // { value: 10, done: false }
console.log(iter.next()); // { value: 20, done: false }
console.log(iter.next()); // { value: undefined, done: true }
```

## 2: What is an iterable?

An iterable is an object that has a method at the `Symbol.iterator` key. That method returns an iterator. Arrays, strings, `Map`, `Set` and typed arrays are all iterable.

## 3: How does a for...of loop use the iteration protocol?

The loop calls `obj[Symbol.iterator]()` once to get an iterator. Then it calls `next()` again and again. It stops when a result has `done: true`, and it uses each `value` as the loop variable.

## 4: What does the done property mean in an iterator result?

`done` tells the consumer whether the iterator has finished. When it is `false`, `value` is a real item. When it is `true`, `value` is usually `undefined`, unless the iterator returns a final value on purpose (generators do this with `return`).

## 5: What is Symbol.iterator?

`Symbol.iterator` is a well-known symbol. When an object has a method under this key, the language treats the object as iterable. Spread, `for...of`, destructuring and `Array.from` all look for this method.

## 6: Which built-in types are iterable?

Arrays, strings, `Map`, `Set`, typed arrays and the `arguments` object are iterable. `WeakMap` and `WeakSet` are not, because their entries can be garbage collected at any time, so they cannot be listed. Plain objects are not iterable either.

## 7: Why does for...of fail on a plain object, and how do you fix it?

A plain object has no `Symbol.iterator` method, so `for...of` throws a `TypeError`. You can add one:

```js
const team = {
  members: ["Ana", "Ben"],
  [Symbol.iterator]() {
    return this.members[Symbol.iterator]();
  },
};

for (const name of team) {
  console.log(name); // Ana, then Ben
}
```

## 8: What is a generator function?

A generator function is declared with `function*`. Inside it you can use `yield` to pause and send out a value. Calling it does not run the body. It returns a generator object, which is both an iterator and an iterable.

```js
function* counter() {
  yield 1;
  yield 2;
  return 3;
}
```

## 9: What happens when you call a generator function?

Nothing in the body runs yet. The call returns a generator object in the "suspended at start" state. The code runs only when you call `next()` on that object.

## 10: What does yield do?

`yield` pauses the generator and gives a value to the caller. When `next()` is called again, the generator resumes right after the `yield`. Local variables keep their values across pauses.

## 11: How do you read values from a generator?

Call `next()` on the generator object, or loop over it with `for...of`. Each `next()` returns `{ value, done }`.

```js
function* greet() {
  yield "hello";
  yield "world";
}

const g = greet();
console.log(g.next().value); // 'hello'
console.log(g.next().value); // 'world'
console.log(g.next().done); // true
```

## 12: What does return do inside a generator?

`return` ends the generator. The result of that last `next()` call has `done: true` and `value` set to the returned value. Any later `next()` call returns `{ value: undefined, done: true }`.

## 13: Does for...of show the value from a generator's return statement?

No. `for...of` ignores the final return value. It only loops over the values produced by `yield`. If you need the return value, call `next()` yourself and read the last result.

## 14: What is the difference between yield and return in a generator?

`yield` pauses the generator and can be resumed later. `return` finishes the generator for good. A generator can `yield` many times but only returns once.

## 15: Is a generator object iterable?

Yes. Every generator object has a `Symbol.iterator` method that returns the generator itself. This is why you can use `for...of`, spread or destructuring on it.

## 16: How do spread and destructuring use iterators?

Spread (`[...iterable]`, `fn(...iterable)`) and array destructuring (`const [a, b] = iterable`) both call `Symbol.iterator`. Spread reads every item. Destructuring reads only as many items as the pattern needs.

```js
function* naturals() {
  let n = 1;
  while (true) yield n++;
}

const [first, second] = naturals();
console.log(first, second); // 1 2
```

## 17: How do you write a range generator?

Use a loop with `yield` inside:

```js
function* range(start, end, step = 1) {
  for (let i = start; i < end; i += step) {
    yield i;
  }
}

console.log([...range(0, 10, 3)]); // [0, 3, 6, 9]
```

## 18: How do you stop an infinite generator?

Use `break` in a `for...of` loop, or stop calling `next()`. When a `for...of` loop exits early with `break`, `return` or a thrown error, JavaScript calls the generator's `return()` method. That lets `finally` blocks run.

## 19: How does destructuring close an iterator?

If a destructuring pattern stops before the iterable is done, JavaScript calls the iterator's `return()` method if it exists. A generator runs its `finally` blocks in this case.

## 20: How do you turn an iterable into an array?

Use `Array.from(iterable)` or spread: `[...iterable]`. `Array.from` also accepts a map function as its second argument, so `Array.from(gen, fn)` maps each item while it collects them.

## 21: What does iterating over a Map give you?

By default, a `Map` yields `[key, value]` pairs as two-element arrays. Use `map.keys()` or `map.values()` to get only the keys or only the values.

```js
const prices = new Map([
  ["apple", 2],
  ["pear", 3],
]);

for (const [name, price] of prices) {
  console.log(name, price);
}
```

## 22: What do keys(), values() and entries() return on an array?

They return iterators, not arrays. `arr.keys()` yields the indexes, `arr.values()` yields the items, and `arr.entries()` yields `[index, item]` pairs. You can call `next()` on them directly.

## 23: Can you reuse a generator after it finishes?

No. Once a generator reaches `done: true`, it stays done. To loop again, call the generator function again to get a new generator object.

## 24: What is the difference between an array and an iterator?

An array is iterable, which means it can give you an iterator. It is not an iterator itself, because it has no `next()` method. Iterators are single-use, while arrays can be looped over many times.

## 25: How do you check whether a value is iterable?

Check whether the value has a function at `Symbol.iterator`. Strings pass this check too, so add a separate test if your code should skip them.

```js
function isIterable(value) {
  return value != null && typeof value[Symbol.iterator] === "function";
}

console.log(isIterable([1, 2])); // true
console.log(isIterable({})); // false
```

## 26: What is the global Iterator object?

`Iterator` is a global constructor added in ES2025. Its prototype holds the helper methods (`map`, `filter`, `take`, `drop`, `flatMap`, `reduce`, `toArray`, `forEach`, `some`, `every` and `find`). Every built-in iterator, such as the one from `array.values()`, inherits from it. Node.js 22 and later support it.

## 27: What does Iterator.from do?

`Iterator.from(value)` turns an iterable or an iterator-like object into a full iterator that has the helper methods. If the object already inherits from `Iterator.prototype`, it is returned as is.

```js
const plain = {
  i: 0,
  next() {
    return this.i < 3
      ? { value: this.i++, done: false }
      : { value: undefined, done: true };
  },
};

console.log(Iterator.from(plain).toArray()); // [0, 1, 2]
```

## 28: How does the map helper work?

`iterator.map(fn)` returns a new lazy iterator. Each item is passed through `fn` when it is requested, so no intermediate array is built.

```js
const doubled = [1, 2, 3].values().map((n) => n * 2);
console.log(doubled.next()); // { value: 2, done: false }
```

## 29: How does the filter helper work?

`iterator.filter(predicate)` returns a lazy iterator that keeps only the items where the predicate returns a truthy value.

```js
const evens = [1, 2, 3, 4].values().filter((n) => n % 2 === 0);
console.log(evens.toArray()); // [2, 4]
```

## 30: What does take do?

`take(n)` returns an iterator that yields at most `n` items, then finishes. It also closes the underlying iterator once it has taken enough, so it works well with infinite generators.

```js
function* naturals() {
  let n = 1;
  while (true) yield n++;
}

console.log(naturals().take(5).toArray()); // [1, 2, 3, 4, 5]
```

## 31: What does toArray do?

`toArray()` runs the iterator to the end and collects every value into a new array. Use it at the end of a helper chain when you need an array.

## 32: What is the difference between drop and take?

`take(n)` keeps the first `n` items and stops. `drop(n)` skips the first `n` items and yields the rest.

```js
console.log([10, 20, 30, 40].values().drop(2).toArray()); // [30, 40]
```

## 33: How do you define a generator method in a class?

Put an asterisk before the method name. The most common case is a method that makes the class iterable:

```js
class Playlist {
  constructor(songs) {
    this.songs = songs;
  }

  *[Symbol.iterator]() {
    yield* this.songs;
  }
}

for (const song of new Playlist(["intro", "outro"])) {
  console.log(song);
}
```

## 34: What are the three main methods on a generator object?

`next(value)` resumes the generator and returns the next result. `return(value)` ends the generator early and runs any `finally` blocks. `throw(error)` resumes the generator by throwing an error at the paused `yield`.

## 35: Can you pass a value into a generator with next?

Yes. The argument to `next(value)` becomes the result of the `yield` expression where the generator is paused. The first `next()` call ignores its argument because there is no paused `yield` yet.

```js
function* chat() {
  const name = yield "What is your name?";
  yield `Hello, ${name}`;
}

const c = chat();
console.log(c.next().value); // 'What is your name?'
console.log(c.next("Dana").value); // 'Hello, Dana'
```

## 36: How does yield* work in its simplest form?

`yield*` hands control to another iterable. Each value from that iterable is yielded by the outer generator, one at a time.

```js
function* letters() {
  yield* ["a", "b"];
  yield "c";
}

console.log([...letters()]); // ['a', 'b', 'c']
```

## 37: What is an async iterator?

An async iterator is an object with a `next()` method that returns a promise. That promise resolves to `{ value, done }`. An object is async iterable when it has a method at `Symbol.asyncIterator`.

## 38: What does for await...of do?

It loops over an async iterable. Each step awaits the `next()` promise, so you can write the loop body as if the values arrived one by one. It must be used inside an async function or at the top level of an ES module.

```js
async function main() {
  for await (const value of asyncNumbers()) {
    console.log(value);
  }
}
```

## 39: What is an async generator?

An async generator is declared with `async function*`. It can use both `await` and `yield`. Its `next()` method returns a promise.

```js
async function* ticks(count) {
  for (let i = 0; i < count; i++) {
    await new Promise((resolve) => setTimeout(resolve, 100));
    yield i;
  }
}
```

## 40: Can you use for await...of with a regular array?

Yes. `for await` also accepts sync iterables. It awaits each value in turn, so an array of promises is read one resolved value at a time.

```js
for await (const result of [Promise.resolve(1), 2]) {
  console.log(result); // 1, then 2
}
```

## 41: Are Node.js readable streams async iterable?

Yes. Readable streams in Node.js implement `Symbol.asyncIterator`, so you can read them with `for await...of`. Each chunk is one loop step.

## 42: How do you read a file in chunks with for await?

Create a read stream and loop over it:

```js
import { createReadStream } from "node:fs";

async function countBytes(path) {
  let total = 0;
  for await (const chunk of createReadStream(path)) {
    total += chunk.length;
  }
  return total;
}
```

## 43: What does calling next() on an async generator return?

A promise. The promise resolves to `{ value, done }` once the generator reaches the next `yield` or `return`. If the generator throws, the promise rejects.

## 44: Why does forEach not work with async callbacks?

`forEach` does not wait for the promises returned by its callback. The loop finishes before the async work does. Use `for...of` with `await` inside, or `for await...of` for async iterables, when the order and completion matter.

```js
for (const id of ids) {
  await saveUser(id); // runs one after another
}
```

## 45: Why are generators useful for large data sets?

They produce values one at a time, so you do not need to store every item in memory first. The producer runs only as far as the consumer asks. This makes them a good fit for files, paginated APIs and long sequences.

## 46: Can a generator take parameters?

Yes. Generator functions accept parameters like normal functions. The parameter values are bound when the generator object is created, and the body runs later when you call `next()`.

## 47: What happens if the generator body throws an error?

The error propagates out of the `next()` call that caused it. After that, the generator is finished, and later `next()` calls return `{ value: undefined, done: true }`.

## 48: How do you write a generator method in an object literal?

Use the same asterisk syntax as in a class:

```js
const tree = {
  label: "root",
  children: ["a", "b"],
  *[Symbol.iterator]() {
    yield this.label;
    yield* this.children;
  },
};

console.log([...tree]); // ['root', 'a', 'b']
```

## 49: How does spreading a string work?

Strings are iterated by code point, not by UTF-16 code unit. So an emoji counts as one item.

```js
console.log([..."a😀b"].length); // 3
console.log("a😀b".length); // 4
```

## 50: When would you pick a generator over an array?

Pick a generator when the data is large, unbounded, or expensive to produce, and you only need part of it. Pick an array when you need random access, several passes over the same data, or the length up front.

# Moderate Questions (51-100)

## 51: How does yield* delegate to another generator?

`yield*` forwards every `next()`, `throw()` and `return()` call to the inner generator. It also gives back the inner generator's final return value as the value of the `yield*` expression.

```js
function* inner() {
  yield "x";
  return "done";
}

function* outer() {
  const result = yield* inner();
  console.log(result); // 'done'
}

console.log([...outer()]); // logs 'done', returns ['x']
```

## 52: How do you send values into a running generator?

Pass an argument to `next(value)`. That value becomes the result of the paused `yield` expression. This is useful for two-way communication, such as a generator that accepts commands from its caller.

## 53: What does generator.return(value) do?

It ends the generator at its current pause point. The `finally` blocks in the generator run, and the call returns `{ value, done: true }` with the value you passed. Nothing after the paused `yield` runs.

## 54: What does generator.throw(error) do?

It resumes the generator and throws `error` at the paused `yield`. If the generator has a `try...catch` around that `yield`, the catch block can handle it. If not, the error comes back out of the `throw()` call and the generator is finished.

## 55: How do you run cleanup when a consumer stops early?

Put the cleanup in a `finally` block. When a consumer calls `return()`, breaks out of `for...of`, or throws, the `finally` block runs.

```js
function* readLines(handle) {
  try {
    for (const line of handle.lines) {
      yield line;
    }
  } finally {
    handle.close();
  }
}
```

## 56: How do you build paginated API data with an async generator?

Loop while a cursor exists, fetch a page, yield its items and move the cursor forward. The consumer decides how many pages to read.

```js
async function* allUsers(fetchPage) {
  let cursor = null;
  do {
    const { items, nextCursor } = await fetchPage(cursor);
    yield* items;
    cursor = nextCursor;
  } while (cursor);
}

for await (const user of allUsers(fetchPage)) {
  console.log(user.id);
}
```

## 57: How do you build a lazy pipeline with generators?

Write small generator functions that each take an iterable and yield transformed items. Chain them together. Nothing runs until the final consumer pulls a value.

```js
function* mapGen(source, fn) {
  for (const item of source) yield fn(item);
}

function* filterGen(source, pred) {
  for (const item of source) if (pred(item)) yield item;
}

const result = filterGen(
  mapGen([1, 2, 3, 4], (n) => n * 10),
  (n) => n > 15,
);
console.log([...result]); // [20, 30, 40]
```

## 58: What is the difference between eager and lazy evaluation here?

An array chain like `arr.map(...).filter(...)` runs each step over the whole array and builds an intermediate array after each step. A lazy chain processes one item through all the steps before it moves to the next item, and it stops as soon as the consumer has enough. The lazy version can also work on infinite sources.

## 59: How do you use the map and filter iterator helpers?

Call `.values()` on an array, or start from any iterator, then chain `.map()` and `.filter()`. They return iterators, so the work happens when you consume the result.

```js
const names = new Set(["ana", "ben", "cy"])
  .values()
  .filter((name) => name.length === 3)
  .map((name) => name.toUpperCase())
  .toArray();

console.log(names); // ['ANA', 'BEN', 'CY']
```

## 60: How do take and drop work in a chain?

Use them to cut a lazy sequence to a window. `drop(n)` skips items and `take(n)` limits how many are read after that. Only the items inside the window are computed.

```js
function* naturals() {
  let n = 1;
  while (true) yield n++;
}

console.log(naturals().drop(10).take(3).toArray()); // [11, 12, 13]
```

## 61: What does toArray do, and when should you avoid it?

`toArray()` reads the whole iterator and returns an array. Avoid it on infinite or very large sources, because it stores everything in memory. Use `take` first, or loop with `for...of` instead.

## 62: What is Iterator.from for in practice?

It wraps an object that follows the iterator protocol but does not inherit from `Iterator.prototype`, such as an iterator from an older library or a hand-written object. After wrapping, you can use the helper methods on it.

## 63: How does flatMap work on iterators?

`flatMap(fn)` calls `fn` for each item. The function returns an iterable, and the helper yields each of its items in order. It flattens one level.

```js
const words = ["hi there", "bye now"]
  .values()
  .flatMap((line) => line.split(" "))
  .toArray();

console.log(words); // ['hi', 'there', 'bye', 'now']
```

## 64: How do you make a custom class iterable?

Define a `[Symbol.iterator]` method. A generator method is the simplest form. It should yield the items the consumer should see, and it can yield from any internal collection.

## 65: How can one object offer more than one iteration order?

Add a regular method that returns an iterator with the order you want. Keep `Symbol.iterator` for the default order.

```js
class Grid {
  constructor(rows) {
    this.rows = rows;
  }

  *[Symbol.iterator]() {
    yield* this.rows.flat();
  }

  *byColumn() {
    const cols = this.rows[0].length;
    for (let c = 0; c < cols; c++) {
      for (const row of this.rows) yield row[c];
    }
  }
}
```

## 66: What is the difference between an iterable and an iterator when it comes to reuse?

An iterable can create a new iterator each time you loop over it, so an array can be read many times. An iterator is single-use: once it is done, it cannot be restarted. A generator object is both, so you can loop over it only once.

## 67: How do you read a Node.js stream line by line?

Use `readline` with a file stream, then loop with `for await`.

```js
import { createReadStream } from "node:fs";
import { createInterface } from "node:readline";

async function printLines(path) {
  const rl = createInterface({
    input: createReadStream(path),
    crlfDelay: Infinity,
  });

  for await (const line of rl) {
    console.log(line);
  }
}
```

## 68: What is Symbol.asyncIterator?

It is the well-known symbol for async iterables. When an object has a method under this key that returns an async iterator, `for await...of` can loop over it. Async generators get this method automatically.

## 69: What happens when for await...of meets an array of promises?

Each promise is awaited in order. If one promise rejects, the loop throws at that point and later promises are not awaited by the loop. They still run, though, because they were started when the array was created.

## 70: How do you write an async generator that also awaits?

Declare it with `async function*` and use `await` where you need it. Each `yield` produces a value to the consumer's pending `next()` promise.

```js
async function* fetchAll(urls) {
  for (const url of urls) {
    const res = await fetch(url);
    yield await res.json();
  }
}
```

## 71: How do you get the first N results from an async generator?

Use a loop with a counter and `break`. The `break` calls the generator's `return()`, so its cleanup runs.

```js
async function firstThree(source) {
  const out = [];
  for await (const item of source) {
    out.push(item);
    if (out.length === 3) break;
  }
  return out;
}
```

## 72: What does Array.fromAsync do?

`Array.fromAsync(iterable, mapFn)` collects an async or sync iterable into an array and returns a promise for it. If `mapFn` returns promises, they are awaited. It is the async version of `Array.from`. It is available in Node.js 22 and later.

## 73: How do you use Array.fromAsync with an async map function?

Pass an async function as the second argument. Each item is awaited, mapped, and collected in order.

```js
const sizes = await Array.fromAsync(urls, async (url) => {
  const res = await fetch(url, { method: "HEAD" });
  return Number(res.headers.get("content-length"));
});
```

## 74: How do errors in a generator reach the consumer?

An error thrown inside the generator body comes out of the `next()` call that resumed it. The generator is then finished. Wrap the loop in `try...catch` to handle it.

## 75: How do you debug a generator that seems to loop forever?

Put a limit on the consumer with `take(n)` or a counter, and log each value as it comes out. Check the loop condition inside the generator, because a `while (true)` loop with no exit will never reach `done: true`.

## 76: How do you process a list in fixed-size batches with a generator?

Collect items into a buffer and yield the buffer when it is full. Yield any leftover items at the end.

```js
function* batches(source, size) {
  let batch = [];
  for (const item of source) {
    batch.push(item);
    if (batch.length === size) {
      yield batch;
      batch = [];
    }
  }
  if (batch.length > 0) yield batch;
}

console.log([...batches(range(0, 5), 2)]); // [[0, 1], [2, 3], [4]]
```

## 77: How do you limit concurrency when processing an async iterable?

Keep a set of in-flight promises. Start new work only when the set has room, and wait for one to settle before you add the next.

```js
async function mapLimit(source, limit, fn) {
  const running = new Set();
  const results = [];

  for await (const item of source) {
    const p = fn(item).then((r) => {
      results.push(r);
      running.delete(p);
    });
    running.add(p);
    if (running.size >= limit) await Promise.race(running);
  }

  await Promise.all(running);
  return results;
}
```

Note that `results` is in completion order, not input order.

## 78: How does a generator pause and resume the calling code?

When the caller invokes `next()`, the generator runs until its next `yield` and then returns control. The caller stays in control until it asks for another value. This is cooperative: the generator never runs in the background.

## 79: How do you write a generator that reads from two sources in turn?

Use `yield*` twice, or loop over an array of sources. Each source is consumed fully before the next one starts.

```js
function* concatSources(...sources) {
  for (const source of sources) {
    yield* source;
  }
}

console.log([...concatSources([1, 2], new Set([3]), "ab")]);
// [1, 2, 3, 'a', 'b']
```

## 80: How do you merge several async iterables into one?

Race the next() promise of each iterator, yield whichever answers first, and then ask that iterator for its next value again. When an iterator finishes, drop it from the race.

```js
async function* merge(...iterables) {
  const iterators = iterables.map((it) => it[Symbol.asyncIterator]());
  const pending = new Map();

  iterators.forEach((it, i) =>
    pending.set(
      i,
      it.next().then((r) => ({ r, i })),
    ),
  );

  while (pending.size > 0) {
    const { r, i } = await Promise.race(pending.values());
    if (r.done) {
      pending.delete(i);
    } else {
      yield r.value;
      pending.set(
        i,
        iterators[i].next().then((next) => ({ r: next, i })),
      );
    }
  }
}
```

## 81: What does it mean that the Iterator helpers are lazy?

Calling `map`, `filter`, `take` or another helper does not read the source. It only creates a new iterator. Values are read when you call `next()` on the result, or when a terminal method such as `toArray`, `reduce` or `forEach` runs.

## 82: Which Iterator helper methods are terminal?

Terminal methods consume the iterator and return a non-iterator result. These include `toArray`, `forEach`, `reduce`, `some`, `every` and `find`. The chain methods (`map`, `filter`, `take`, `drop`, `flatMap`) return iterators.

## 83: How do reduce and find work on iterators?

`reduce(fn, initial)` folds the values into one result. It always reads the whole iterator, because the final answer depends on every value. `find(predicate)` is different: it stops at the first match and returns it, so it may read only a few values.

```js
const total = [1, 2, 3].values().reduce((sum, n) => sum + n, 0);
console.log(total); // 6
```

## 84: What does some and every do on an iterator?

`some(predicate)` returns `true` as soon as one value passes. `every(predicate)` returns `false` as soon as one value fails. Both short-circuit, so they do not read the rest of the source once the answer is known.

## 85: How do you use forEach with an iterator helper?

Call `forEach(fn)` at the end of a chain. It runs `fn` on each value and returns `undefined`. Use it for side effects such as logging or writing rows.

## 86: How do you detect whether iterator helpers are available?

Check that the global `Iterator` exists and that the helper is on its prototype:

```js
const hasHelpers =
  typeof Iterator === "function" &&
  typeof Iterator.prototype.map === "function";
```

## 87: What is Iterator.concat, and what is its status?

`Iterator.concat(...iterables)` returns one iterator that yields the values of each argument in order, like `yield*` in a generator. The proposal reached Stage 4 in late 2025, and browsers have started shipping it in 2026. Check the Node.js compatibility table before you rely on it in server code, because support can lag behind browsers.

## 88: How do you read a large CSV file and parse each row lazily?

Stream the file, split it into lines, and yield parsed rows. This keeps memory use flat no matter how big the file is.

```js
import { createReadStream } from "node:fs";
import { createInterface } from "node:readline";

async function* csvRows(path) {
  const rl = createInterface({
    input: createReadStream(path),
    crlfDelay: Infinity,
  });
  for await (const line of rl) {
    yield line.split(",");
  }
}
```

## 89: How do you use readline's async iterator with a header row?

Read the first row as the header and map the rest of the rows to objects. A flag or a separate `next()` call handles the first row.

```js
async function* csvObjects(path) {
  let header = null;
  for await (const row of csvRows(path)) {
    if (!header) {
      header = row;
      continue;
    }
    yield Object.fromEntries(header.map((key, i) => [key, row[i]]));
  }
}
```

## 90: What is the advantage of using the events.on helper for async iteration?

`events.on(emitter, eventName)` turns an event emitter into an async iterable. Each event becomes a loop step, and events are buffered until you read them. You can cancel it with an `AbortSignal`.

```js
import { on } from "node:events";

const ac = new AbortController();
for await (const [message] of on(emitter, "message", { signal: ac.signal })) {
  console.log(message);
}
```

## 91: How do you cancel a for await loop?

Use an `AbortSignal` in the source, such as `events.on` or a stream created with `signal`. Aborting makes the source throw an `AbortError` on the next read, which exits the loop.

## 92: How does error handling differ between sync and async generators?

In a sync generator, errors surface from `next()`. In an async generator, they reject the promise that `next()` returned. In both cases the consumer should catch them where it reads the values, using `try...catch` around the loop.

## 93: How do you wrap a callback API as an async iterable?

Write an async generator that waits on a promise for each callback call. Resolve the promise when the next value arrives.

```js
function fromCallback(subscribe) {
  return (async function* () {
    const queue = [];
    let wake = null;
    subscribe((value) => {
      queue.push(value);
      if (wake) wake();
    });
    while (true) {
      if (queue.length === 0) {
        await new Promise((resolve) => (wake = resolve));
        wake = null;
      }
      yield queue.shift();
    }
  })();
}
```

This sketch has no end condition. Real code needs a way to finish the loop.

## 94: What does Array.from do with a generator that has a map function?

`Array.from(gen, fn)` calls `fn(value, index)` for each value as it is pulled, and collects the results. It is the same as `[...gen].map(fn)` without the intermediate array.

## 95: How do you pass a generator into Promise.all?

`Promise.all` accepts any iterable of promises. A generator that yields promises works, but `Promise.all` reads all values first, so it does not give you backpressure. Use it for a bounded set of work only.

## 96: How do generators help with pagination of database results?

A generator can fetch the next page only when the consumer asks for more rows. Keep the cursor inside the generator, and stop when the page comes back empty. This avoids loading the whole table into memory.

## 97: What is a generator-based state machine?

The generator keeps the current state in local variables and uses `yield` to wait for the next input. Each `next(input)` call moves the machine to its next state.

```js
function* turnstile() {
  let locked = true;
  while (true) {
    const coin = yield locked ? "locked" : "open";
    if (coin) locked = false;
    else locked = true;
  }
}

const t = turnstile();
t.next(); // starts it
console.log(t.next("coin").value); // 'open'
```

## 98: What does Iterator.prototype.take do to the source iterator when it finishes?

After it yields the last allowed item, `take` closes the source by calling its `return()` method. This is what lets an infinite generator stop cleanly without an explicit `break`.

## 99: Can you call next() on an iterator while it is already running?

No. If a generator is executing and something calls its `next()` again from inside, JavaScript throws a `TypeError` because the generator is already running. This can happen with re-entrant code, such as a callback that calls back into the same generator.

## 100: What is a good rule for choosing between generator functions and async generators?

Use a plain generator when all the work is synchronous, such as parsing or computing values. Use an async generator when each step waits on I/O such as network calls, files or timers. Do not wrap sync work in an async generator just to make it look modern, because each `await` still adds a microtask.

# Advanced Questions (101-150)

## 101: How does the iterator closing protocol work?

When a consumer stops early, JavaScript calls the iterator's `return()` method if it has one. This happens on `break`, `return` from the enclosing function, a thrown error in the loop body, and early exits from destructuring. Generators run their `finally` blocks as part of this call. The protocol gives producers a chance to release files, sockets or locks.

## 102: What happens to return() when yield* is delegating?

`yield*` forwards `return()` to the inner iterator first. If the inner iterator has a `return()` method, it runs, and then the outer generator finishes. If the inner iterator has no `return()`, the outer generator just finishes.

## 103: How are generator objects implemented internally?

Each generator object is a state machine that holds a suspended execution context: the stack frame, local variables and the position of the paused `yield`. The states are "suspended start", "suspended yield", "executing" and "completed". Engines such as V8 keep this frame on the heap when the generator pauses, then restore it on the next `next()` call.

## 104: What is the performance cost of generators?

Each `next()` call creates a result object of the form `{ value, done }`, and resuming the frame has a small cost. For tight loops over small arrays, a plain `for` loop is faster. Generators win when they avoid building big arrays, or when they stop early. Measure with your own data before deciding.

## 105: Why does take close its source iterator?

The spec says the helper is done once it has yielded `n` values, and at that point it should release the source. Closing the source lets a generator with a `finally` run its cleanup, and it prevents infinite sources from staying open after the consumer is done.

## 106: How do async iterators provide backpressure?

The consumer pulls values one at a time. The producer runs only when `next()` is called, and it waits at each `await` or `yield` until the consumer is ready for the next value. Nothing is buffered in between, so a slow consumer slows the producer down.

## 107: How do async iterators differ from Node.js streams in buffering?

A readable stream has an internal buffer controlled by `highWaterMark`. It reads from the source ahead of the consumer until the buffer is full. An async generator has no buffer: it only does work when `next()` is called. Use a stream when you want buffering, and an async generator when you want pull-based control.

## 108: How do you stop an async pipeline when a client disconnects?

Create an `AbortController` for the request, pass its signal to every source (such as `events.on`, `fs.createReadStream` or a `fetch` call), and check `signal.aborted` inside the generator loop. Aborting makes the pending `next()` reject, which the consumer can catch.

## 109: What is the danger of yielding inside a finally block?

If the consumer calls `return()` while the generator is paused in a `finally` block, the generator yields again inside the cleanup. The `return()` call then returns `{ done: false }`, and the cleanup has not finished. Keep `yield` out of `finally` blocks, or handle the case explicitly.

## 110: Why can't you use await inside a sync generator?

`await` pauses the function and waits for a promise. A sync generator has no way to wait for a promise, because its `next()` must return a result object right away. Use `async function*` when you need `await`.

## 111: What happens when a promise yielded by an async generator rejects?

`yield` in an async generator awaits the value it yields. If that promise rejects, the generator throws at the `yield` point, so the error goes out through the pending `next()` promise. Code inside the generator can catch it with `try...catch`.

## 112: How do you write a tee function for iterators?

Keep one buffer per branch. When a branch needs a value it does not have, pull one from the source and push it into every other branch's buffer. Web streams also have `ReadableStream.tee()`, which does the same job for stream data.

```js
function tee(source, count) {
  const iterator = source[Symbol.iterator]();
  const buffers = Array.from({ length: count }, () => []);

  function* branch(buffer) {
    while (true) {
      if (buffer.length === 0) {
        const r = iterator.next();
        if (r.done) return;
        for (const b of buffers) b.push(r.value);
      }
      yield buffer.shift();
    }
  }

  return buffers.map(branch);
}
```

The buffers keep growing while one branch runs far ahead of the others, so this uses extra memory.

## 113: Can a generator call next() on itself?

No. A generator that is currently executing cannot be resumed. A call to `next()` from inside the generator throws a `TypeError` with a message about the generator already running.

## 114: What does return() do when the generator is running?

It also throws a `TypeError`. Calling `return()` or `throw()` on a running generator is not allowed, because the generator has to be paused to be resumed with those values.

## 115: How do Node.js web streams work as async iterables?

Node.js implements `ReadableStream` from the WHATWG streams spec. Its instances can be read with `for await...of`, and breaking out of the loop cancels the stream. This is useful when your code works with `fetch` response bodies.

```js
const res = await fetch("https://example.com/data.txt");
for await (const chunk of res.body) {
  console.log(chunk.byteLength);
}
```

## 116: How do recursive yield* calls behave with deep trees?

Each nested `yield*` adds a level of generator frames. Each value passes through every level between the leaf and the consumer, so a deep tree costs time proportional to depth per value. Very deep trees can also hit stack limits. An explicit stack in a loop avoids both problems.

```js
function* walk(root) {
  const stack = [root];
  while (stack.length > 0) {
    const node = stack.pop();
    yield node.value;
    for (let i = node.children.length - 1; i >= 0; i--) {
      stack.push(node.children[i]);
    }
  }
}
```

## 117: What is the cost of spreading a huge iterable into a function call?

Arguments are placed on the call stack, so a very large iterable can throw a `RangeError` for too many arguments. Use `Array.from` or a loop instead, or pass the iterable itself to a function that accepts one.

## 118: Why are generator functions not constructors?

Generator functions cannot be used with `new`. Calling one returns a generator object, not an instance of the function. Arrow functions also cannot be generators, because arrow syntax does not support `yield`.

## 119: How do you memoize the results of an iterator?

Wrap it so that each value is stored the first time it is read. Later consumers read from the stored list and only pull new values from the source when they reach the end of it.

```js
function memoizeIterable(source) {
  const iterator = source[Symbol.iterator]();
  const cache = [];
  let done = false;

  return {
    *[Symbol.iterator]() {
      let i = 0;
      while (true) {
        if (i < cache.length) {
          yield cache[i++];
        } else if (done) {
          return;
        } else {
          const r = iterator.next();
          if (r.done) done = true;
          else cache.push(r.value);
        }
      }
    },
  };
}
```

## 120: How do microtasks affect the order of async generator output?

Each `await` and each resolved `next()` promise queues microtasks. Two async generators that both await can interleave in an order you do not expect, so do not rely on timing between them. If the order matters, consume each source in sequence or add an explicit queue.

## 121: How would you process a 10 GB log file in constant memory?

Use a file read stream with `readline`, then process each line in an async generator. Filter and aggregate inside the loop, and write only the summary to memory or disk. Add an `AbortSignal` if the job should be cancellable.

```js
import { createReadStream } from "node:fs";
import { createInterface } from "node:readline";

const rl = createInterface({
  input: createReadStream("huge.log"),
  crlfDelay: Infinity,
});
const counts = new Map();
for await (const line of rl) {
  const level = line.split(" ")[2];
  counts.set(level, (counts.get(level) ?? 0) + 1);
}
```

## 122: How do you build a streaming CSV pipeline with backpressure?

Chain async generators: one reads lines, one parses rows, one transforms them, and one writes output. Each stage pulls from the previous one, so a slow writer slows the whole chain. The `stream/promises` `pipeline` function does the same job for Node.js streams, and it also cleans up when one stage fails.

## 123: How do you make a generator-based job queue resumable after a crash?

Generator locals are lost when the process dies. Save the progress in durable storage, such as a cursor, offset or last processed ID, after each item is done. On restart, create the generator with that starting point. Make each item's work idempotent, so a repeated item is safe.

## 124: Why do file handles leak in some for await loops, and how do you fix it?

A `break` or a thrown error inside `for await` destroys the stream through its async iterator, so the common loop pattern is safe. Leaks usually come from code that opens a stream, reads part of it by hand with `read()` or `once('data')`, and then returns early without calling `destroy()`. Wrap that code in `try...finally` and destroy the stream in the `finally` block, or use `stream/promises` `pipeline`, which cleans up every stage when one fails.

## 125: How do you read the first value of several async iterators and then clean up the rest?

Start one `next()` for each iterator, use `Promise.race` to get the first answer, then call `return()` on every other iterator. This is useful for "first source to respond wins" logic.

```js
async function firstOf(iterables) {
  const iterators = iterables.map((it) => it[Symbol.asyncIterator]());
  try {
    const { value } = await Promise.race(iterators.map((it) => it.next()));
    return value;
  } finally {
    await Promise.all(iterators.map((it) => it.return?.()));
  }
}
```

This sketch does not handle the case where the winner's `next()` returned `done: true`. Real code should check that before using `value`.

## 126: What does reduce do on an iterator with no initial value?

If you omit the initial value, `reduce` uses the first item as the starting accumulator. On an empty iterator, it throws a `TypeError`, so pass an initial value when the source may be empty.

## 127: How do you avoid running an iterator chain twice?

An iterator can be consumed only once. If you need two results from one chain, store the values with `toArray()` first, or use a custom tee. Calling a helper again on a finished iterator gives you an empty result with no error.

## 128: Why is Promise.all with a generator not a good fit for very large inputs?

`Promise.all` reads the whole iterable right away and starts every promise it gets. With a large or unbounded source, you get too many requests at once and an array of pending promises in memory. Use a concurrency limiter over a `for await` loop instead.

## 129: How does the spec treat return() on a generator that has not started?

The generator moves straight to the completed state. Its body never runs, so `finally` blocks inside the body do not run either. Cleanup only happens for generators that have reached at least one `yield`.

## 130: How do you write a custom iterator class with cleanup?

Give the class a `next()` method and a `return()` method. `return()` releases the resource, and it must return an object with `done: true`.

```js
class LineReader {
  #handle;

  constructor(handle) {
    this.#handle = handle;
  }

  next() {
    const line = this.#handle.readLine();
    return line === null
      ? { value: undefined, done: true }
      : { value: line, done: false };
  }

  return(value) {
    this.#handle.close();
    return { value, done: true };
  }

  [Symbol.iterator]() {
    return this;
  }
}
```

## 131: How do you test a generator?

Call `next()` yourself and check each `{ value, done }` result. Test the `return()` and `throw()` paths too, since cleanup code lives there. For async generators, use `await` on each `next()` call. Using `take(n)` or a loop with a limit keeps a broken generator from hanging the test.

## 132: How would you build a rate-limited async generator?

Track the time of the last request and wait before the next one when needed. The consumer's pace controls the rate, because the generator does not run until it is asked for a value.

```js
async function* rateLimited(items, perSecond) {
  const gap = 1000 / perSecond;
  let last = 0;
  for (const item of items) {
    const wait = last + gap - Date.now();
    if (wait > 0) await new Promise((r) => setTimeout(r, wait));
    last = Date.now();
    yield item;
  }
}
```

## 133: How do you merge async iterables by arrival order?

Use a race over the pending `next()` calls, as in the merge sketch from the moderate section. Each step yields whichever source answers first. If the order of the sources matters, use a fixed round robin instead.

## 134: How do you turn a Node.js stream pipeline into an async iterable?

Use `Readable.from` to wrap an async generator as a stream, then pipe it into other stream stages. You can also read any final stream with `for await`. Stream stages get the same cleanup when the loop ends.

```js
import { Readable } from "node:stream";

async function* numbers() {
  for (let i = 0; i < 3; i++) yield `${i}\n`;
}

for await (const chunk of Readable.from(numbers())) {
  process.stdout.write(chunk);
}
```

## 135: How do you type generators in TypeScript?

Use `Generator<Yield, Return, Next>` for sync generators and `AsyncGenerator<Yield, Return, Next>` for async ones. Use `Iterable<T>` and `AsyncIterable<T>` for parameters that only need to be looped over. These types are a compile-time check only, so they do not change how the code runs.

## 136: Do generators keep this and arguments from the call site?

A generator function gets `this` from the call, just like a normal function. The `arguments` object also works. The values are captured when the generator object is created, so changes after that do not affect the paused body.

## 137: How do you memoize a generator's results across calls?

Wrap the generator in a cache like the one from the earlier memoize question. Each new call to the wrapper reads from the cache first. This trades memory for speed, so cap the cache size if the source is large.

## 138: How do you feed a generator into a worker pool with backpressure?

Read the next input only when a worker is free. Keep the number of in-flight jobs equal to the number of workers, and push each result back to the caller in order. A `for await` loop over the input does the waiting for you.

## 139: How do errors move through nested generators that use yield*?

An error thrown in the innermost generator propagates out of the `yield*` expression in each outer generator, one level at a time. Each level's `finally` runs as the error passes through. The outermost consumer receives it from its `next()` call.

## 140: How does cleanup run when nested for...of loops break?

The inner loop closes its iterator first, then the outer loop closes its own. Cleanup runs from the innermost level outward. If the outer iterator's `return()` throws, that error replaces the one that caused the break, so keep cleanup code simple and safe.

## 141: What happens when the consumer throws inside a for...of body?

JavaScript calls the iterator's `return()` before the error leaves the loop. Generator `finally` blocks run in that call. If the cleanup itself throws, the cleanup error takes the place of the original one.

## 142: What is the memory risk of holding a reference to an iterator?

A paused generator keeps its locals alive. A large array or buffer referenced inside a suspended generator will not be garbage collected until the generator finishes or is dropped. Call `return()` on generators you stop early, or drop the reference when you no longer need them.

## 143: How do you race two async iterators to get the first value, and why is cleanup needed?

Start a `next()` on each one, take the first result, and then call `return()` on the iterator that did not win. Without that call, the loser keeps its resources open until it runs out.

## 144: How do Iterator helpers compare with array methods for performance?

Helpers avoid building intermediate arrays, so they save memory and let you stop early. Each element still passes through a function call per step, and the helper chain adds its own overhead. For small arrays with a few steps, `Array.prototype` methods are often just as fast. For long or lazy sources, the helpers are a better choice.

## 145: How do you build a lazy pipeline that can run on a worker thread?

Keep the source generator on the main thread and send batches to the worker with `postMessage`. Generators cannot be sent across threads, because their state lives in the engine that created them. Send plain data, and let the worker return results in batches.

## 146: How does a generator differ from a closure-based iterator?

A closure-based iterator keeps its state in variables captured by a `next()` function. A generator keeps the same kind of state in its paused frame, and the syntax is shorter. The generator also gives you `return()` and `throw()` for free, with `finally` support. With a closure, you have to write those methods yourself.

```js
function makeCounter(limit) {
  let i = 0;
  return {
    next() {
      return i < limit
        ? { value: i++, done: false }
        : { value: undefined, done: true };
    },
    [Symbol.iterator]() {
      return this;
    },
  };
}

function* counter(limit) {
  for (let i = 0; i < limit; i++) yield i;
}
```

## 147: How would you write a retry wrapper for an async generator?

Wrap the loop in a `try...catch`. On an error, wait and restart the source from the last successful cursor, so items already yielded are not sent twice. Limit the number of retries so a broken source does not loop forever.

```js
async function* withRetry(makeSource, retries = 3) {
  let cursor = null;
  let attempt = 0;
  while (true) {
    try {
      for await (const item of makeSource(cursor)) {
        cursor = item.id;
        yield item;
      }
      return;
    } catch (err) {
      if (++attempt > retries) throw err;
      await new Promise((r) => setTimeout(r, 2 ** attempt * 100));
    }
  }
}
```

Note: this sketch assumes each item has an `id` that can be used as a cursor.

## 148: How do you paginate a cursor API with for await and handle rate limits?

Write an async generator that fetches a page, yields its items, and moves the cursor. When the API returns HTTP 429, wait for the time in the `Retry-After` header and try the same page again. The consumer just uses `for await`, and it stays unaware of the retry logic.

## 149: How do you yield items in batches of N from an async source?

Collect items in a buffer and yield the buffer when it is full, as with the sync batch helper. Use `for await` on the source, and yield the final partial batch after the loop.

```js
async function* asyncBatches(source, size) {
  let batch = [];
  for await (const item of source) {
    batch.push(item);
    if (batch.length === size) {
      yield batch;
      batch = [];
    }
  }
  if (batch.length > 0) yield batch;
}
```

## 150: What are common pitfalls with generators and async iterators in production?

Forgetting to call `return()` or `break` on early exits, so cleanup never runs. Using `Promise.all` or `toArray()` on unbounded sources. Calling `forEach` with an async callback and expecting it to wait. Holding large buffers inside suspended generators. Reusing an iterator that is already done. Missing error handling around the loop. Leaving async work running after an abort because the signal was not passed to the source. Writing generators that never yield on some path, which can block the consumer forever.
