# Browser JavaScript Exception Handling Interview Questions and Answers

_Last updated: December 6, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target modern browsers and current ECMAScript, and they cover how exceptions work as a language feature. Error reporting, monitoring and network errors are covered in the [Browser JavaScript Error Handling](browser-javascript-error-handling.md) file.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is an exception in JavaScript?](#1-what-is-an-exception-in-javascript)
- [2: What does a throw statement do to the code after it?](#2-what-does-a-throw-statement-do-to-the-code-after-it)
- [3: Does creating an Error object stop the program?](#3-does-creating-an-error-object-stop-the-program)
- [4: Is there a difference between Error("x") and new Error("x")?](#4-is-there-a-difference-between-errorx-and-new-errorx)
- [5: Does a catch block run when nothing was thrown?](#5-does-a-catch-block-run-when-nothing-was-thrown)
- [6: Does code after a try statement run once the catch block ends?](#6-does-code-after-a-try-statement-run-once-the-catch-block-ends)
- [7: Can you use a variable declared in a try block inside the catch block?](#7-can-you-use-a-variable-declared-in-a-try-block-inside-the-catch-block)
- [8: Can a try statement have more than one catch block?](#8-can-a-try-statement-have-more-than-one-catch-block)
- [9: Are try with catch and try with finally both valid on their own?](#9-are-try-with-catch-and-try-with-finally-both-valid-on-their-own)
- [10: Can you use throw as an expression?](#10-can-you-use-throw-as-an-expression)
- [11: What happens if you throw inside a catch block?](#11-what-happens-if-you-throw-inside-a-catch-block)
- [12: What happens to a loop when an exception leaves its body?](#12-what-happens-to-a-loop-when-an-exception-leaves-its-body)
- [13: Does a finally block run when break leaves a try block?](#13-does-a-finally-block-run-when-break-leaves-a-try-block)
- [14: Does a return inside try skip the catch block?](#14-does-a-return-inside-try-skip-the-catch-block)
- [15: Does JavaScript have checked exceptions like Java?](#15-does-javascript-have-checked-exceptions-like-java)
- [16: What does catch receive when you throw null or a number?](#16-what-does-catch-receive-when-you-throw-null-or-a-number)
- [17: Does catch receive the same object that was thrown?](#17-does-catch-receive-the-same-object-that-was-thrown)
- [18: What does String(error) return?](#18-what-does-stringerror-return)
- [19: Why does JSON.stringify(error) return an empty object?](#19-why-does-jsonstringifyerror-return-an-empty-object)
- [20: Why does a syntax error stop a whole script before any of it runs?](#20-why-does-a-syntax-error-stop-a-whole-script-before-any-of-it-runs)
- [21: Do parseInt and Number throw on bad input?](#21-do-parseint-and-number-throw-on-bad-input)
- [22: What does new URL throw for an invalid string?](#22-what-does-new-url-throw-for-an-invalid-string)
- [23: What is the call stack, and how does it relate to exceptions?](#23-what-is-the-call-stack-and-how-does-it-relate-to-exceptions)
- [24: Does a try around a function call catch errors thrown inside that function?](#24-does-a-try-around-a-function-call-catch-errors-thrown-inside-that-function)
- [25: Does an error in one script tag stop the other script tags?](#25-does-an-error-in-one-script-tag-stop-the-other-script-tags)
- [26: Does an error thrown in a setInterval callback stop the interval?](#26-does-an-error-thrown-in-a-setinterval-callback-stop-the-interval)
- [27: What is the difference between an error the engine throws and one you throw yourself?](#27-what-is-the-difference-between-an-error-the-engine-throws-and-one-you-throw-yourself)
- [28: Does a try block stop at the first error it meets?](#28-does-a-try-block-stop-at-the-first-error-it-meets)
- [29: What does throw with no expression do?](#29-what-does-throw-with-no-expression-do)
- [30: What is a guard clause?](#30-what-is-a-guard-clause)
- [31: Which properties of an Error object are its own properties?](#31-which-properties-of-an-error-object-are-its-own-properties)
- [32: Can a catch parameter be destructured?](#32-can-a-catch-parameter-be-destructured)
- [33: What happens to a function's local variables when it throws?](#33-what-happens-to-a-functions-local-variables-when-it-throws)
- [34: What does it mean to unwind the stack?](#34-what-does-it-mean-to-unwind-the-stack)
- [35: What does typeof return for an Error object?](#35-what-does-typeof-return-for-an-error-object)
- [36: Does each loop iteration get its own try and catch?](#36-does-each-loop-iteration-get-its-own-try-and-catch)
- [37: Where is the stack trace captured, at creation or at throw?](#37-where-is-the-stack-trace-captured-at-creation-or-at-throw)
- [38: Can a constructor throw, and what does the caller get?](#38-can-a-constructor-throw-and-what-does-the-caller-get)
- [39: What does new Error with an object as message produce?](#39-what-does-new-error-with-an-object-as-message-produce)
- [40: What does exception safety mean?](#40-what-does-exception-safety-mean)
- [41: Why is using exceptions for normal control flow a bad idea?](#41-why-is-using-exceptions-for-normal-control-flow-a-bad-idea)
- [42: Do you need a try block around code that cannot throw?](#42-do-you-need-a-try-block-around-code-that-cannot-throw)
- [43: Does typeof on an undeclared variable throw?](#43-does-typeof-on-an-undeclared-variable-throw)
- [44: Is a return value lost when a function throws?](#44-is-a-return-value-lost-when-a-function-throws)
- [45: Can you throw a Symbol or a function?](#45-can-you-throw-a-symbol-or-a-function)
- [46: What does catch do with the error from JSON.stringify on a circular object?](#46-what-does-catch-do-with-the-error-from-jsonstringify-on-a-circular-object)
- [47: Can a finally block access the thrown error?](#47-can-a-finally-block-access-the-thrown-error)
- [48: Does a thrown error change the values of variables changed in the try block?](#48-does-a-thrown-error-change-the-values-of-variables-changed-in-the-try-block)
- [49: Can a function defined inside a catch block use the error variable?](#49-can-a-function-defined-inside-a-catch-block-use-the-error-variable)
- [50: What is a try block for, in practice?](#50-what-is-a-try-block-for-in-practice)

### Moderate Questions (51-100)

- [51: Why does a return in finally hide an exception from try?](#51-why-does-a-return-in-finally-hide-an-exception-from-try)
- [52: What happens when finally throws while an earlier error is pending?](#52-what-happens-when-finally-throws-while-an-earlier-error-is-pending)
- [53: What does break inside finally do to a thrown error?](#53-what-does-break-inside-finally-do-to-a-thrown-error)
- [54: What does continue inside finally do in a loop?](#54-what-does-continue-inside-finally-do-in-a-loop)
- [55: What does the outer catch see when an inner catch throws?](#55-what-does-the-outer-catch-see-when-an-inner-catch-throws)
- [56: Does throw err keep the original stack when you rethrow?](#56-does-throw-err-keep-the-original-stack-when-you-rethrow)
- [57: Why does catch, log and rethrow create duplicate logs?](#57-why-does-catch-log-and-rethrow-create-duplicate-logs)
- [58: What is Pokemon exception handling and why is it harmful?](#58-what-is-pokemon-exception-handling-and-why-is-it-harmful)
- [59: Why is an empty catch block a bad idea?](#59-why-is-an-empty-catch-block-a-bad-idea)
- [60: Should you catch errors you cannot handle?](#60-should-you-catch-errors-you-cannot-handle)
- [61: How do you check an error by name instead of by message text?](#61-how-do-you-check-an-error-by-name-instead-of-by-message-text)
- [62: Why is error.code a better signal than error.message?](#62-why-is-errorcode-a-better-signal-than-errormessage)
- [63: Why are numeric DOMException codes deprecated?](#63-why-are-numeric-domexception-codes-deprecated)
- [64: Where should you translate a low level error into a domain error?](#64-where-should-you-translate-a-low-level-error-into-a-domain-error)
- [65: How do you make a function exception safe when it updates state in several steps?](#65-how-do-you-make-a-function-exception-safe-when-it-updates-state-in-several-steps)
- [66: What is a rollback pattern?](#66-what-is-a-rollback-pattern)
- [67: How do you release a flag or lock when a function throws midway?](#67-how-do-you-release-a-flag-or-lock-when-a-function-throws-midway)
- [68: What is the difference between the basic and strong exception guarantees?](#68-what-is-the-difference-between-the-basic-and-strong-exception-guarantees)
- [69: What happens when a getter throws while you read a property?](#69-what-happens-when-a-getter-throws-while-you-read-a-property)
- [70: What happens when a setter throws during an assignment?](#70-what-happens-when-a-setter-throws-during-an-assignment)
- [71: What happens when a Proxy set trap returns false in strict mode?](#71-what-happens-when-a-proxy-set-trap-returns-false-in-strict-mode)
- [72: What happens when a derived class uses this before super()?](#72-what-happens-when-a-derived-class-uses-this-before-super)
- [73: What happens when a class field initializer throws?](#73-what-happens-when-a-class-field-initializer-throws)
- [74: What happens when a sort comparator throws?](#74-what-happens-when-a-sort-comparator-throws)
- [75: Does a throw in a map callback stop the whole map?](#75-does-a-throw-in-a-map-callback-stop-the-whole-map)
- [76: Can you break out of forEach with an exception, and should you?](#76-can-you-break-out-of-foreach-with-an-exception-and-should-you)
- [77: What happens when a JSON.parse reviver throws?](#77-what-happens-when-a-jsonparse-reviver-throws)
- [78: What does gen.throw() do?](#78-what-does-genthrow-do)
- [79: Can a generator catch an error passed in by gen.throw()?](#79-can-a-generator-catch-an-error-passed-in-by-genthrow)
- [80: Does for...of call return() when the loop body throws?](#80-does-forof-call-return-when-the-loop-body-throws)
- [81: What happens if return() throws after a break in for...of?](#81-what-happens-if-return-throws-after-a-break-in-forof)
- [82: What happens if the loop body throws and return() also throws?](#82-what-happens-if-the-loop-body-throws-and-return-also-throws)
- [83: Does a throw in a then callback skip later then callbacks?](#83-does-a-throw-in-a-then-callback-skip-later-then-callbacks)
- [84: Does a throw in a queueMicrotask callback stop other microtasks?](#84-does-a-throw-in-a-queuemicrotask-callback-stop-other-microtasks)
- [85: Why does return promise inside try not catch, while return await does?](#85-why-does-return-promise-inside-try-not-catch-while-return-await-does)
- [86: Does the callback passed to Promise.finally replace the value?](#86-does-the-callback-passed-to-promisefinally-replace-the-value)
- [87: What does a try around an un-awaited async call catch?](#87-what-does-a-try-around-an-un-awaited-async-call-catch)
- [88: What happens when top-level await rejects in a module?](#88-what-happens-when-top-level-await-rejects-in-a-module)
- [89: Why does a failing static import stop the whole module graph?](#89-why-does-a-failing-static-import-stop-the-whole-module-graph)
- [90: What error happens when a module imports a name that is not exported?](#90-what-error-happens-when-a-module-imports-a-name-that-is-not-exported)
- [91: How do you normalize an unknown caught value before reading message?](#91-how-do-you-normalize-an-unknown-caught-value-before-reading-message)
- [92: Should you throw plain objects instead of Error objects?](#92-should-you-throw-plain-objects-instead-of-error-objects)
- [93: What is an assertion, and when should it throw?](#93-what-is-an-assertion-and-when-should-it-throw)
- [94: What is the difference between a guard clause and an assertion?](#94-what-is-the-difference-between-a-guard-clause-and-an-assertion)
- [95: What happens when a catch handler in a promise chain returns a value?](#95-what-happens-when-a-catch-handler-in-a-promise-chain-returns-a-value)
- [96: Should a function return null or throw when a lookup finds nothing?](#96-should-a-function-return-null-or-throw-when-a-lookup-finds-nothing)
- [97: What does a catch that only calls console.log change for the caller?](#97-what-does-a-catch-that-only-calls-consolelog-change-for-the-caller)
- [98: Why should you guard property reads inside a catch block?](#98-why-should-you-guard-property-reads-inside-a-catch-block)
- [99: How do you find swallowed exceptions in a codebase?](#99-how-do-you-find-swallowed-exceptions-in-a-codebase)
- [100: How do you handle an error thrown by a library you do not control?](#100-how-do-you-handle-an-error-thrown-by-a-library-you-do-not-control)

### Advanced Questions (101-150)

- [101: How does V8 find the catch handler for a thrown error?](#101-how-does-v8-find-the-catch-handler-for-a-thrown-error)
- [102: Does try/catch still slow down code in modern V8?](#102-does-trycatch-still-slow-down-code-in-modern-v8)
- [103: Is throwing a plain object cheaper than throwing an Error?](#103-is-throwing-a-plain-object-cheaper-than-throwing-an-error)
- [104: When does V8 format the error.stack string?](#104-when-does-v8-format-the-errorstack-string)
- [105: What is Error.prepareStackTrace and why is it V8-specific?](#105-what-is-errorpreparestacktrace-and-why-is-it-v8-specific)
- [106: Why do async stack traces show only part of the await chain?](#106-why-do-async-stack-traces-show-only-part-of-the-await-chain)
- [107: How do you make DevTools pause on caught exceptions?](#107-how-do-you-make-devtools-pause-on-caught-exceptions)
- [108: How do you keep DevTools from pausing inside third-party code?](#108-how-do-you-keep-devtools-from-pausing-inside-third-party-code)
- [109: How do you test that a function throws with Jest or Vitest toThrow?](#109-how-do-you-test-that-a-function-throws-with-jest-or-vitest-tothrow)
- [110: What is the difference between toThrow and rejects.toThrow?](#110-what-is-the-difference-between-tothrow-and-rejectstothrow)
- [111: Why does expect(fn).toThrow need a function and not the call result?](#111-why-does-expectfntothrow-need-a-function-and-not-the-call-result)
- [112: How do you write a test that fails when no error is thrown?](#112-how-do-you-write-a-test-that-fails-when-no-error-is-thrown)
- [113: Should a public library method throw for invalid input or return a default?](#113-should-a-public-library-method-throw-for-invalid-input-or-return-a-default)
- [114: How do you document what a function throws?](#114-how-do-you-document-what-a-function-throws)
- [115: How do you structure an error hierarchy that survives library updates?](#115-how-do-you-structure-an-error-hierarchy-that-survives-library-updates)
- [116: Why does a function-style subclass of Error have no stack?](#116-why-does-a-function-style-subclass-of-error-have-no-stack)
- [117: How can a symbol brand check identify errors across realms?](#117-how-can-a-symbol-brand-check-identify-errors-across-realms)
- [118: How does Symbol.hasInstance let a class accept foreign errors?](#118-how-does-symbolhasinstance-let-a-class-accept-foreign-errors)
- [119: What exception-safety guarantee should a Map update plus server call give?](#119-what-exception-safety-guarantee-should-a-map-update-plus-server-call-give)
- [120: How do you order a server call and local cache writes so failures leave no stale state?](#120-how-do-you-order-a-server-call-and-local-cache-writes-so-failures-leave-no-stale-state)
- [121: What happens when a generator's finally yields during return?](#121-what-happens-when-a-generators-finally-yields-during-return)
- [122: Does a break in for await run the async generator's finally with await?](#122-does-a-break-in-for-await-run-the-async-generators-finally-with-await)
- [123: How does an error from an async iterator's next() reach the loop?](#123-how-does-an-error-from-an-async-iterators-next-reach-the-loop)
- [124: How do you cancel an async iterator when the consumer stops early?](#124-how-do-you-cancel-an-async-iterator-when-the-consumer-stops-early)
- [125: What happens to requestAnimationFrame loops after a callback throws?](#125-what-happens-to-requestanimationframe-loops-after-a-callback-throws)
- [126: What happens when a MutationObserver callback throws?](#126-what-happens-when-a-mutationobserver-callback-throws)
- [127: Why does .catch miss a synchronous throw from a callback-based API?](#127-why-does-catch-miss-a-synchronous-throw-from-a-callback-based-api)
- [128: Which DOM method throws HierarchyRequestError, and when?](#128-which-dom-method-throws-hierarchyrequesterror-and-when)
- [129: What does querySelector throw for an invalid selector?](#129-what-does-queryselector-throw-for-an-invalid-selector)
- [130: When does customElements.define throw NotSupportedError?](#130-when-does-customelementsdefine-throw-notsupportederror)
- [131: What error does history.pushState throw for a cross-origin URL?](#131-what-error-does-historypushstate-throw-for-a-cross-origin-url)
- [132: What does localStorage throw in a sandboxed iframe?](#132-what-does-localstorage-throw-in-a-sandboxed-iframe)
- [133: What errors does WebAssembly raise in the browser?](#133-what-errors-does-webassembly-raise-in-the-browser)
- [134: Why do you need an error logging design that avoids a loop?](#134-why-do-you-need-an-error-logging-design-that-avoids-a-loop)
- [135: What happens if the error reporting code itself throws?](#135-what-happens-if-the-error-reporting-code-itself-throws)
- [136: How do you design cancellation as an error without logging it as a failure?](#136-how-do-you-design-cancellation-as-an-error-without-logging-it-as-a-failure)
- [137: What is a fault-injection test for error paths?](#137-what-is-a-fault-injection-test-for-error-paths)
- [138: How do you test exception safety of a function that updates state?](#138-how-do-you-test-exception-safety-of-a-function-that-updates-state)
- [139: What is the difference between recoverable errors and programmer errors in design?](#139-what-is-the-difference-between-recoverable-errors-and-programmer-errors-in-design)
- [140: How do you design exception handling for code that runs untrusted plugins?](#140-how-do-you-design-exception-handling-for-code-that-runs-untrusted-plugins)
- [141: How do you design cleanup order when several resources are opened in one function?](#141-how-do-you-design-cleanup-order-when-several-resources-are-opened-in-one-function)
- [142: Why can a finally block not run in a browser?](#142-why-can-a-finally-block-not-run-in-a-browser)
- [143: An async save loop stops with no message. How do you find the exception?](#143-an-async-save-loop-stops-with-no-message-how-do-you-find-the-exception)
- [144: How do you design a checkout flow so a failed payment does not leave half an order?](#144-how-do-you-design-a-checkout-flow-so-a-failed-payment-does-not-leave-half-an-order)
- [145: How should a streaming parser report a bad record without stopping the stream?](#145-how-should-a-streaming-parser-report-a-bad-record-without-stopping-the-stream)
- [146: How do you keep a long-lived listener from throwing after its component is gone?](#146-how-do-you-keep-a-long-lived-listener-from-throwing-after-its-component-is-gone)
- [147: How do you handle errors in a debounced or throttled function?](#147-how-do-you-handle-errors-in-a-debounced-or-throttled-function)
- [148: When is it right to let an exception crash the page?](#148-when-is-it-right-to-let-an-exception-crash-the-page)
- [149: How would you review another team's error handling in a pull request?](#149-how-would-you-review-another-teams-error-handling-in-a-pull-request)
- [150: How would you explain exceptions to a new developer in one review?](#150-how-would-you-explain-exceptions-to-a-new-developer-in-one-review)

---

# Easy Questions (1-50)

## 1: What is an exception in JavaScript?

An exception is a signal that normal execution cannot continue. When code throws, the engine stops running the current statements and looks for the nearest `catch` block up the call stack. If none exists, the error is uncaught and the script reports it. Exceptions are the language's built-in way to leave a deep call without returning step by step.

## 2: What does a throw statement do to the code after it?

It stops the current block at once. Nothing after the `throw` in that block runs, and the same happens in every function that is still waiting on the call stack, until a `catch` takes over.

```js
function check(n) {
  throw new Error("stop");
  console.log("never printed");
}

try {
  check(1);
} catch (err) {
  console.log(err.message); // stop
}
```

## 3: Does creating an Error object stop the program?

No. `new Error('x')` only creates an object. The program keeps running until that object is thrown. Many people write `new Error()` in a variable and forget the `throw`, so nothing happens.

## 4: Is there a difference between Error("x") and new Error("x")?

No. When `Error` is called as a function, it creates and returns a new error object, just like `new Error("x")`. Use `new` by convention so the code reads clearly.

## 5: Does a catch block run when nothing was thrown?

No. The `catch` block runs only when something inside the `try` block throws. If the `try` block finishes normally, the `catch` block is skipped and the `finally` block (if there is one) still runs.

## 6: Does code after a try statement run once the catch block ends?

Yes. If the `catch` block finishes without throwing or returning, the program continues with the statement after the whole `try` statement. The exception has been handled, and the function does not get it back.

## 7: Can you use a variable declared in a try block inside the catch block?

No. Variables declared with `let` or `const` inside the `try` block exist only inside that block. The `catch` block cannot see them. If you need a value in both places, declare the variable before the `try`.

```js
let file;
try {
  file = openFile();
} catch (err) {
  console.log("failed, file is", file); // undefined
}
```

## 8: Can a try statement have more than one catch block?

No. A `try` statement has at most one `catch` block. To handle different error types, put an `if` or `instanceof` check inside that one `catch` block, and rethrow the errors you do not know how to handle.

## 9: Are try with catch and try with finally both valid on their own?

Yes. A `try` must be followed by a `catch`, a `finally`, or both. `try { } catch (e) { }` and `try { } finally { }` are both valid. A `try` with neither is a syntax error.

## 10: Can you use throw as an expression?

No. `throw` is a statement, so it cannot appear where a value is expected. Code like `const x = a ?? throw new Error()` is a syntax error. Write a normal `if` check, or put the throw in a small helper function that you call inside the expression.

```js
function fail(message) {
  throw new Error(message);
}

const name = user.name ?? fail("name is missing");
```

## 11: What happens if you throw inside a catch block?

The new error leaves the `catch` block and travels up the call stack. It does not go back into the same `try`. This is a common way to wrap an error, but the original error is lost unless you pass it along, for example with the `cause` option.

## 12: What happens to a loop when an exception leaves its body?

The loop stops right away. The rest of the loop body and any remaining iterations are skipped. If the throw happens inside a `try` inside the loop, the loop keeps going after the `catch`.

## 13: Does a finally block run when break leaves a try block?

Yes. A `finally` block runs when control leaves the `try` block by any route: a normal end, `return`, `throw`, `break` or `continue`. This is why `finally` is the right place for cleanup that must always happen.

```js
for (const n of [1, 2, 3]) {
  try {
    if (n === 2) break;
  } finally {
    console.log("cleanup", n); // cleanup 1, cleanup 2
  }
}
```

## 14: Does a return inside try skip the catch block?

Yes, if the `return` runs without an error. The function returns the value and the `catch` block is not entered, because nothing was thrown. The `finally` block still runs before the function returns.

## 15: Does JavaScript have checked exceptions like Java?

No. A function in JavaScript does not declare the errors it may throw, and the compiler does not check that callers handle them. Any code can throw any value at any time. This is why the docs for a function, or a TypeScript type, need to say what can go wrong.

## 16: What does catch receive when you throw null or a number?

It receives exactly that value. `throw null` gives `null` in the `catch` parameter, and `throw 42` gives `42`. Because of this, a `catch` block should not assume the value has a `message` property. Check the type first.

```js
try {
  throw null;
} catch (value) {
  console.log(value); // null
}
```

## 17: Does catch receive the same object that was thrown?

Yes. JavaScript passes the same object reference, not a copy. If you throw an object and change it later in the `catch` block, the change is visible to anyone else who holds that reference.

## 18: What does String(error) return?

For an `Error` object, `String(error)` calls its `toString` method, which returns the name, a colon, a space, and the message. So `String(new TypeError('bad'))` returns `"TypeError: bad"`. This is handy for simple logs, but it does not include the stack.

## 19: Why does JSON.stringify(error) return an empty object?

The `message` and `stack` properties are own properties that are not enumerable. `JSON.stringify` only copies enumerable own properties, so it skips them. The result is `"{}"` unless the error has extra enumerable fields, such as `code`.

```js
const err = new Error("disk full");
err.code = "ENOSPC";
console.log(JSON.stringify(err)); // {"code":"ENOSPC"}
```

To send an error as JSON, copy `name`, `message` and `stack` into a plain object yourself.

## 20: Why does a syntax error stop a whole script before any of it runs?

The engine parses the whole script before it runs the first line. If the parser finds a syntax error anywhere, the script never starts. So a typo on line 200 stops lines 1 to 199 from running. A syntax error is not a runtime exception, and no `try` in the same script can catch it.

## 21: Do parseInt and Number throw on bad input?

No. `parseInt('abc')` returns `NaN`, and `Number('abc')` also returns `NaN`. These functions signal bad input by value, not by throwing. Check with `Number.isNaN` after the call. `JSON.parse` and `new URL` behave differently: they throw on bad input.

## 22: What does new URL throw for an invalid string?

It throws a `TypeError` with the message "Invalid URL". The constructor needs an absolute URL unless you pass a base as the second argument. Wrap the call in `try` if the string comes from user input.

```js
function parseUrl(text) {
  try {
    return new URL(text);
  } catch (err) {
    return null;
  }
}

parseUrl("nope"); // null
```

## 23: What is the call stack, and how does it relate to exceptions?

The call stack is the list of function calls that are still running, with the newest on top. When an exception is thrown, the engine removes frames from the top one by one until it finds a `catch`. This removal is called unwinding the stack.

## 24: Does a try around a function call catch errors thrown inside that function?

Yes, for synchronous code. If `doWork()` throws anywhere inside its own body, or in any function it calls, the exception travels back up to the `try` around `doWork()`. This is not true for callbacks that run later, such as those passed to `setTimeout`.

## 25: Does an error in one script tag stop the other script tags?

No. Each classic script runs on its own, so an uncaught error in one `<script>` is reported and the browser goes on with the next script tag. The error does not stop the rest of the page, but any code that depended on the failed script will not have its functions defined.

## 26: Does an error thrown in a setInterval callback stop the interval?

No. The interval keeps firing. The error is reported as uncaught, but the timer is still scheduled. If you want the timer to stop, call `clearInterval` inside the callback before you throw, or wrap the work in `try`.

## 27: What is the difference between an error the engine throws and one you throw yourself?

Engine errors come from the runtime, for example a `TypeError` when you call `undefined`, or a `ReferenceError` for a name that does not exist. Your own errors come from `throw` statements in your code. Both travel the same way through `try` and `catch`, so your handlers should treat them the same way, unless you need to tell them apart by type or code.

## 28: Does a try block stop at the first error it meets?

Yes. As soon as one statement throws, the rest of the `try` block is skipped. Statements before the error have already run, so their side effects remain. The `catch` block then runs, and the lines after the error inside `try` never run.

## 29: What does throw with no expression do?

It is a syntax error. The `throw` keyword must be followed by an expression on the same line, so `throw;` does not parse. This is a parse-time error, so the whole script fails, not only that line.

## 30: What is a guard clause?

A guard clause is an early check at the top of a function that exits or throws when the input is wrong. It keeps the main logic flat and avoids deep nesting. A short example is `if (!user) throw new Error('user is required');` at the start of the function.

## 31: Which properties of an Error object are its own properties?

In V8 and most browsers, `message` and `stack` are own properties of each error object, and `cause` is an own property when you pass the option. The `name` property is not an own property. It comes from `Error.prototype` and is shared by all errors of that type. Check with `Object.getOwnPropertyNames(new Error('m'))`, which returns `['stack', 'message']` in Node.

## 32: Can a catch parameter be destructured?

Yes. Since ES2019, the parameter of a `catch` block is a binding pattern, so you can write `catch ({ message })`. The parameter must still be an object, or destructuring throws a `TypeError`. Destructuring a thrown `null` fails for this reason.

## 33: What happens to a function's local variables when it throws?

They stop being used by that function's code. The frame is removed, so plain local variables are gone. A local variable that a closure still references stays alive for as long as the closure exists, and the garbage collector reclaims the rest later.

## 34: What does it mean to unwind the stack?

Unwinding means the engine pops call frames until it finds a handler, which is a `catch` block or a `finally` block. Each `finally` on the way runs before its frame is removed. If no handler is found, the error reaches the top of the stack and is reported as uncaught.

## 35: What does typeof return for an Error object?

It returns `"object"`. An error is an ordinary object whose prototype chain includes `Error.prototype`. `typeof` cannot tell you whether a value is an error, so use `instanceof Error` or a stronger check.

## 36: Does each loop iteration get its own try and catch?

Yes. The `try` and `catch` statements run again on each pass through the loop. If an iteration throws and the `catch` handles it, the loop moves on to the next item. If the `catch` rethrows, the loop stops.

## 37: Where is the stack trace captured, at creation or at throw?

It is captured when the error object is created, not when it is thrown. So `const err = new Error('x')` in one function and `throw err` in another gives a stack that points to the line where `new Error` ran. Create the error where the problem happens.

## 38: Can a constructor throw, and what does the caller get?

Yes. If a constructor throws, `new` throws the same error to the caller, and no object is returned. The partly built object is discarded. The caller can wrap the `new` call in `try` as usual.

```js
class Config {
  constructor(text) {
    if (!text) throw new TypeError("text is required");
    this.text = text;
  }
}

try {
  new Config("");
} catch (err) {
  console.log(err.name); // TypeError
}
```

## 39: What does new Error with an object as message produce?

The message is converted to a string. `new Error({ a: 1 }).message` is `"[object Object]"`. Pass a string, or build the text yourself with `JSON.stringify` if you need the data in the message.

## 40: What does exception safety mean?

Exception safety describes what state a function leaves behind when it throws. A function is exception safe if the program stays in a valid state, with no half-finished updates, when an error escapes. The details are in the advanced questions, but the basic goal is simple: a failed call should not leave the data broken.

## 41: Why is using exceptions for normal control flow a bad idea?

Throwing is slower than returning a value, and it hides the path the code takes. Readers have to search for the `catch` to learn where control goes. Use exceptions for real failures, and use return values, `if` checks, or `undefined` for expected cases such as "not found".

## 42: Do you need a try block around code that cannot throw?

No. A `try` around simple code that cannot throw adds noise and can hide later changes that do throw. Put `try` around the calls that really can fail, such as parsing, network calls or storage access, and keep it as small as possible.

## 43: Does typeof on an undeclared variable throw?

No. `typeof someUndeclaredName` returns `"undefined"` without a `ReferenceError`. That is a special rule for `typeof` on plain names. The rule does not apply to a `let` variable that is still in its temporal dead zone, which still throws.

## 44: Is a return value lost when a function throws?

Yes. A function that throws never reaches its `return` statement, so the caller receives the error and no value. If a `finally` block returns a value, that changes the outcome, which is covered in the moderate questions.

## 45: Can you throw a Symbol or a function?

Yes. `throw` accepts any value, including symbols and functions. A `catch` block receives it unchanged. Doing this is rarely useful, because tools for logging and monitoring expect objects with a `message` or `stack`.

## 46: What does catch do with the error from JSON.stringify on a circular object?

The error is a `TypeError` with a message such as "Converting circular structure to JSON". You can catch it like any other error. A common fix is to remove or replace the circular references before you serialize, rather than catching the error and sending nothing.

## 47: Can a finally block access the thrown error?

No. A `finally` block has no parameter, so it cannot read the error that is in flight. To use the error in cleanup code, write a `catch` that captures it, do the work there, and rethrow. Otherwise the error is still thrown after `finally` finishes.

## 48: Does a thrown error change the values of variables changed in the try block?

Yes. Changes made before the `throw` stay in place. JavaScript does not roll back assignments when an exception happens. If a function changes three things and throws after the second one, only the first two changes remain.

## 49: Can a function defined inside a catch block use the error variable?

Yes. The `catch` parameter is a normal binding, so a callback or closure created inside the `catch` block keeps a reference to it. This is useful when you schedule a retry or a log call that needs the error later. The closure keeps the error object alive until the closure is no longer used.

```js
try {
  JSON.parse("{");
} catch (err) {
  setTimeout(() => console.log("later:", err.name), 1000);
}
```

## 50: What is a try block for, in practice?

A `try` block marks code where failure is expected, so you can recover, clean up or report the problem. Use it around parsing, I/O, network calls and third-party code. Keep the block small, handle the error close to where you know what to do, and let other errors travel up.

# Moderate Questions (51-100)

## 51: Why does a return in finally hide an exception from try?

A `return` inside `finally` ends the function before the pending exception can leave it. The exception is discarded, and the caller gets the returned value as if nothing failed. This is one of the most common reasons errors go missing in real code.

```js
function load() {
  try {
    throw new Error("network down");
  } finally {
    return "default";
  }
}

console.log(load()); // default, the error is gone
```

ESLint has the rule `no-unsafe-finally` for this case.

## 52: What happens when finally throws while an earlier error is pending?

The new error replaces the old one. The original exception is dropped, and only the error from `finally` continues to travel up. This makes the real cause hard to find, so keep `finally` blocks free of code that can throw, or wrap their risky calls in their own `try`.

```js
try {
  try {
    throw new Error("first");
  } finally {
    throw new Error("second");
  }
} catch (err) {
  console.log(err.message); // second
}
```

## 53: What does break inside finally do to a thrown error?

It cancels the throw. A `break` that leaves a `finally` block ends the pending exception, and the loop continues after it. Like `return`, this swallows errors silently.

```js
for (const n of [1, 2]) {
  try {
    throw new Error("item " + n);
  } finally {
    break;
  }
}
console.log("loop ended with no error");
```

## 54: What does continue inside finally do in a loop?

It has the same effect as `break` for the error. The exception is discarded, and the loop moves on to the next iteration. Code that uses `continue` in `finally` looks like it handles every item, but some items may have failed without any trace.

## 55: What does the outer catch see when an inner catch throws?

It sees the error thrown by the inner `catch`. The original error is no longer in flight, because the inner `catch` already handled it. The outer `catch` receives the new error, so keep the original as `cause` if the outer code needs it.

```js
try {
  try {
    JSON.parse("{");
  } catch (err) {
    throw new TypeError("config is invalid", { cause: err });
  }
} catch (outer) {
  console.log(outer.message, "<-", outer.cause.name);
}
```

## 56: Does throw err keep the original stack when you rethrow?

Yes. Throwing the same error object again keeps its `stack` property, because the stack was captured when the object was created. A new `Error` created inside the `catch` block gets a new stack that points to the rethrow, not to the original failure.

## 57: Why does catch, log and rethrow create duplicate logs?

If each layer logs the error and then rethrows it, the same failure shows up many times in the logs, once per layer. The error reporting service then counts it as several problems. Log at the point where you handle the error, or at the top level, and let the other layers rethrow silently.

## 58: What is Pokemon exception handling and why is it harmful?

Pokemon exception handling means catching every error with a broad `catch` because you want to "catch them all". The code keeps running after a bug, and the real failure is hidden. It can also catch errors you did not expect, such as a `TypeError` from a typo, and treat them as normal conditions. Catch only the errors you can handle.

## 59: Why is an empty catch block a bad idea?

An empty `catch` removes the error without a trace. The caller sees success, the data may be wrong, and nobody can see that anything failed. If you really want to ignore one error type, add a comment that says why, and check the error type first so other errors still surface.

```js
try {
  localStorage.removeItem("draft");
} catch (err) {
  // Storage is blocked in some private windows. The draft is not needed.
}
```

## 60: Should you catch errors you cannot handle?

No. If the current code has no useful recovery, let the error travel up to a layer that does. A `catch` that only hides the error or wraps it without a reason makes the code harder to debug. Catch where you can retry, return a fallback, show a message, or add context.

## 61: How do you check an error by name instead of by message text?

Compare `error.name` or a `code` property, because messages change between browsers and versions and may be translated. Checking the message is fragile, and it breaks when a library rewords its text.

```js
try {
  await fetch(url);
} catch (err) {
  if (err.name === "AbortError") return; // the user cancelled
  throw err;
}
```

Remember that `name` can be changed by any code, so use it for known types from trusted APIs.

## 62: Why is error.code a better signal than error.message?

A `code` is a stable value that libraries define on purpose, such as `ERR_INVALID_ARG_TYPE` in Node. The message is for people and can change in any release. If a library does not provide a code, look for the `name` first, and use the message only as a last resort.

## 63: Why are numeric DOMException codes deprecated?

Old DOM specs gave each `DOMException` a numeric `code`, such as `8` for `NotFoundError`. The numbers are hard to read and most new APIs do not define one. Compare `err.name` instead, for example `err.name === 'NotFoundError'`. The old constants still exist, but the spec marks the numeric codes as legacy.

## 64: Where should you translate a low level error into a domain error?

At the boundary between layers, such as the code that talks to the network or to storage. The low-level code throws a `TypeError` or a `DOMException`, and the boundary converts it to a type your app understands, like `CartSaveError`. Keep the original as `cause`, so logs still have the full story.

## 65: How do you make a function exception safe when it updates state in several steps?

Do the risky work first, and change shared state last. Compute the new values in local variables, and only assign them once every step has passed. If a step fails, the state is still the old state. This is simpler and cheaper than undoing changes after an error.

```js
function applyPrices(cart, newPrices) {
  const totals = computeTotals(newPrices); // may throw, state not touched yet
  cart.prices = newPrices;
  cart.totals = totals;
}
```

## 66: What is a rollback pattern?

A rollback saves the old state before a change, and restores it if a later step throws. It is useful when the change cannot be ordered so that risky work runs first, for example when you must update the UI before the server confirms.

```js
async function renameItem(item, name) {
  const previous = item.name;
  item.name = name;
  try {
    await api.saveName(item.id, name);
  } catch (err) {
    item.name = previous;
    throw err;
  }
}
```

## 67: How do you release a flag or lock when a function throws midway?

Set the flag before the risky work, and clear it in a `finally` block. The `finally` runs on success, on error and on `return`, so the flag always resets. Without it, one failure leaves the page stuck in a "loading" state.

```js
let busy = false;

async function refresh() {
  if (busy) return;
  busy = true;
  try {
    await loadData();
  } finally {
    busy = false;
  }
}
```

## 68: What is the difference between the basic and strong exception guarantees?

The basic guarantee means that after an exception, nothing leaks and the object is still valid, but its values may have changed. The strong guarantee means the operation either fully succeeds or leaves the state exactly as it was. Most browser code aims for the strong guarantee on user-visible state, because partial updates are hard to explain to users.

## 69: What happens when a getter throws while you read a property?

The error comes out of the property read expression. The code that reads `obj.value` sees the exception, as if the read were a function call. This can surprise people who expect a property read to be safe, so keep getters simple and avoid I/O in them.

```js
const user = {
  get fullName() {
    throw new Error("name not loaded");
  },
};

try {
  console.log(user.fullName);
} catch (err) {
  console.log(err.message); // name not loaded
}
```

## 70: What happens when a setter throws during an assignment?

The assignment expression throws. The value is not stored, and the error reaches the code that did the assignment. Validation in setters is a common and good use of this, but remember that the caller has to catch it.

## 71: What happens when a Proxy set trap returns false in strict mode?

The assignment throws a `TypeError`. In strict mode, a trap that returns a falsy value counts as a failure, and the engine reports it. In sloppy mode the assignment silently does nothing. Code in ES modules and classes is strict, so check the trap return value there.

```js
"use strict";
const locked = new Proxy(
  {},
  {
    set() {
      return false;
    },
  },
);
try {
  locked.name = "x";
} catch (err) {
  console.log(err.name); // TypeError
}
```

## 72: What happens when a derived class uses this before super()?

It throws a `ReferenceError` with a message about calling `super`. A derived class constructor must call `super()` before it touches `this`. Put any setup after `super()` in the constructor, and do not read `this` in field initializers that run earlier.

## 73: What happens when a class field initializer throws?

The `new` call throws, and no instance is returned. Field initializers run during construction, so a failing initializer is the same as a failing constructor. Keep initializers cheap and move risky work into a method that the caller can wrap in `try`.

## 74: What happens when a sort comparator throws?

The exception leaves `sort`, and the caller receives it. The spec does not say how far the sort got before the throw, so the array can be partly reordered, and you should not rely on its state. Copy the array with `[...items].sort(...)` if the original must stay intact.

## 75: Does a throw in a map callback stop the whole map?

Yes. `map` stops at the first throw, and no array is returned. The items that were already mapped are discarded, because `map` never finishes. If each item may fail on its own, catch the error inside the callback and return a marker value.

```js
const results = items.map((item) => {
  try {
    return { ok: true, value: parse(item) };
  } catch (err) {
    return { ok: false, error: err };
  }
});
```

## 76: Can you break out of forEach with an exception, and should you?

You can, since the throw leaves `forEach` at once. But using an exception for an early exit is hard to read and mixes control flow with errors. Use a `for...of` loop with `break`, or `some` and `find`, which are made for early exits.

## 77: What happens when a JSON.parse reviver throws?

The reviver is called for each value while `JSON.parse` builds the result. If it throws, the error leaves `JSON.parse`, and you get no partial object. Callers that use a reviver to check data should expect two kinds of failure: a `SyntaxError` for bad JSON and whatever the reviver throws.

```js
try {
  JSON.parse('{"age": 5}', (key, value) => {
    if (key === "age" && value < 18) throw new RangeError("too young");
    return value;
  });
} catch (err) {
  console.log(err.name); // RangeError
}
```

## 78: What does gen.throw() do?

It resumes a paused generator by throwing an error at the `yield` where it stopped. If the generator has a `try` around that `yield`, the `catch` can handle the error. If not, the error leaves `gen.throw()` and the generator is finished.

## 79: Can a generator catch an error passed in by gen.throw()?

Yes, if the `yield` is inside a `try` block with a `catch`. The generator can then run its recovery code and yield again, and `gen.throw()` returns that next result. The example below yields a recovered value after the injected error.

```js
function* worker() {
  try {
    yield "working";
  } catch (err) {
    yield "recovered from " + err.message;
  }
}

const it = worker();
it.next();
console.log(it.throw(new Error("lost")).value); // recovered from lost
```

## 80: Does for...of call return() when the loop body throws?

Yes. When the body throws, the loop closes the iterator by calling its `return()` method, if it has one. This lets generators run their `finally` blocks. The loop then rethrows the original error.

## 81: What happens if return() throws after a break in for...of?

The error from `return()` is thrown from the loop, because there is no other pending error. A `break` completes normally, so the iterator close error replaces it. You see it at the point of the loop, not inside the body.

## 82: What happens if the loop body throws and return() also throws?

The original error from the body wins. When the loop is already leaving because of a throw, errors from closing the iterator are ignored. This means a failing cleanup can hide the real cause, so make `return()` methods safe to call.

## 83: Does a throw in a then callback skip later then callbacks?

It skips the `then` callbacks that only handle success, and the promise becomes rejected. The next `catch` or the second argument of a later `then` receives the error. A later `then` with only a success callback is also skipped, so the rejection moves down the chain until a handler takes it.

## 84: Does a throw in a queueMicrotask callback stop other microtasks?

No, not in the browser. The error is reported as uncaught, and the remaining microtasks still run. Node.js handles this differently: an uncaught error in a microtask ends the process by default. Do not rely on the browser behavior for code that also runs on the server.

## 85: Why does return promise inside try not catch, while return await does?

`return promise` in an `async` function hands the promise to the caller, so the `try` block finishes at once and its `catch` is not used. `return await promise` waits inside the `try`, so a rejection is caught there.

```js
async function fetchUser() {
  try {
    return await fetch("/api/user").then((r) => r.json());
  } catch (err) {
    return null;
  }
}
```

## 86: Does the callback passed to Promise.finally replace the value?

Yes, if the callback throws or returns a rejected promise. The error replaces the original value or rejection. If the callback returns a normal value, the original result passes through unchanged.

## 87: What does a try around an un-awaited async call catch?

Nothing from the async part. The `async` function runs until its first `await`, then returns a promise, so the `try` block finishes normally. A later rejection goes to the promise, not to your `catch`. Add `await` or handle the promise with `.catch`.

## 88: What happens when top-level await rejects in a module?

The module fails to evaluate. The error is thrown from the module's top level, and modules that import it do not run their code. The browser reports the error, and the importing page does not get the module's exports.

## 89: Why does a failing static import stop the whole module graph?

Static imports are linked and evaluated before the importing module's code runs. If any module in the graph fails to load or evaluate, the whole graph fails, and none of the modules that depend on it run. The `try` in your code cannot help, because the failure happens before your code starts.

## 90: What error happens when a module imports a name that is not exported?

It is a `SyntaxError` raised while the module is linked, before any code runs. The message says the module does not provide an export with that name. A typo in an import name therefore stops the module from loading, the same way a syntax error does.

## 91: How do you normalize an unknown caught value before reading message?

Check its type first, then build a small object with a message and a stack. Some values, such as `null` or a plain string, have no `message`, so reading it directly can throw a second error.

```js
function toError(value) {
  if (value instanceof Error) return value;
  if (typeof value === "string") return new Error(value);
  return new Error("Unknown error: " + String(value));
}
```

## 92: Should you throw plain objects instead of Error objects?

Usually not. A plain object has no stack, and many tools expect `message` and `stack` on thrown values. A plain object is fine when you need a small, typed value in your own code, such as `{ kind: 'validation', fields }`, as long as the code that catches it knows the shape.

## 93: What is an assertion, and when should it throw?

An assertion checks something that must be true if the code is correct, such as an internal invariant. It throws when the check fails, which tells you the code has a bug. Use a guard clause for bad input from callers, and an assertion for states the code should never reach.

```js
function assert(condition, message) {
  if (!condition) throw new Error("Assertion failed: " + message);
}

assert(items.length > 0, "items must not be empty after load");
```

## 94: What is the difference between a guard clause and an assertion?

A guard clause protects against bad input from the outside, such as a missing argument or a user mistake. An assertion checks an internal rule that should always hold. Guard clauses usually throw a clear error with the bad value, while assertions are often removed in production builds or kept only in development.

## 95: What happens when a catch handler in a promise chain returns a value?

The chain recovers. The returned value becomes the result of the `catch`, and the next `then` runs with it. This is useful for fallback values, but it also means a broken request can quietly look like a normal result to the code after it.

## 96: Should a function return null or throw when a lookup finds nothing?

Return `null` or `undefined` when a miss is a normal result, such as a cache lookup. Throw when the caller asked for something that must exist, such as a required record in a page that cannot render without it. Name the function to show which choice it makes, for example `find` returns null and `get` throws.

## 97: What does a catch that only calls console.log change for the caller?

The caller gets a normal return and believes the work succeeded. The error is visible in the console, but the code that depends on the result keeps running with missing or stale data. If the caller needs to know, rethrow or return an error value.

## 98: Why should you guard property reads inside a catch block?

The value you catch may not be an `Error`, or it may be an error without the property you read. Reading `err.response.status` when `response` is missing throws a second `TypeError` inside the `catch`, and that error replaces the one you meant to handle. Use optional chaining, for example `err?.response?.status`.

## 99: How do you find swallowed exceptions in a codebase?

Search for `catch (` blocks and read the bodies. Look for empty blocks, blocks that only log, and `finally` blocks that contain `return`, `break` or `continue`. ESLint rules such as `no-empty` and `no-unsafe-finally` catch some of these, and code review can catch the rest.

## 100: How do you handle an error thrown by a library you do not control?

Wrap the call at your own boundary, and convert the error into the types your app uses. Check the library's documentation for the errors it throws, and test that your wrapper turns them into clear messages. Do not spread `try` blocks around the whole app for this, because that hides which call failed.

# Advanced Questions (101-150)

## 101: How does V8 find the catch handler for a thrown error?

V8 keeps a handler table for each compiled function. When an exception is thrown, the runtime looks up the current frame's table for a `try` range that covers the current position. If it finds none, it pops the frame and repeats the search in the caller. The lookup is done only when a throw happens, so code with no throws pays nothing for the table.

## 102: Does try/catch still slow down code in modern V8?

Not in a way you will notice in normal code. Older engines could not optimize functions with `try` blocks, but modern V8 optimizes them with TurboFan. The real cost is in throwing: creating an `Error` captures a stack and unwinding walks frames. Measure before you move a `try` out of a hot loop.

## 103: Is throwing a plain object cheaper than throwing an Error?

Yes, a little. `new Error()` captures a stack trace when it is created, and a plain object does not. The difference is only visible in code that throws thousands of times per second. For most apps, the readability and stack value of an `Error` are worth the cost.

## 104: When does V8 format the error.stack string?

V8 records the raw call frames when the error is created. It builds the `stack` string the first time something reads `error.stack`. This is why reading `stack` on an error you never print costs little, and why an error created in a hot loop costs more than one you never look at.

## 105: What is Error.prepareStackTrace and why is it V8-specific?

It is a V8 hook, and Node and Chrome read it, that lets code format the stack itself. It receives the raw frames and returns a string or any value. It is not in the ECMAScript standard, and Firefox and Safari do not use it, so libraries that depend on it need a fallback.

## 106: Why do async stack traces show only part of the await chain?

When an async function resumes after `await`, the normal call stack is empty, so the trace would only show the resume point. V8 adds "async" frames by following the chain of awaiting async functions. Callbacks, timers and other non-await links are not followed, so the trace can stop early.

## 107: How do you make DevTools pause on caught exceptions?

In the Sources panel, open the breakpoints section and turn on "Pause on caught exceptions". The debugger then stops at any `throw`, even one inside a `try` block. This is useful for finding swallowed errors, but it stops often, so turn it on only while you investigate.

## 108: How do you keep DevTools from pausing inside third-party code?

Add the script to the ignore list. In Chrome, right-click the file in the call stack or the source tree and choose the ignore option. Ignored scripts are skipped when DevTools pauses on exceptions, so you see the pause in your own code.

## 109: How do you test that a function throws with Jest or Vitest toThrow?

Pass a function to `expect`, so the test framework can call it inside a try block and check what it threw.

```js
test("rejects an empty name", () => {
  expect(() => createUser("")).toThrow(TypeError);
  expect(() => createUser("")).toThrow("name is required");
});
```

The argument can be an error class, a message substring, or a regular expression.

## 110: What is the difference between toThrow and rejects.toThrow?

`toThrow` checks a synchronous function that throws. `rejects.toThrow` checks a promise that rejects, and you must `await` or return the assertion, or the test passes before the check runs.

```js
test("fails when the server is down", async () => {
  await expect(loadUser(1)).rejects.toThrow("network");
});
```

## 111: Why does expect(fn).toThrow need a function and not the call result?

If you write `expect(createUser(''))`, the call runs first and throws before `expect` gets a chance to catch it, so the test fails with the error. Wrapping the call in an arrow function delays it until `toThrow` runs it inside its own try block.

## 112: How do you write a test that fails when no error is thrown?

Use `expect.assertions(n)` at the top of an async test, or put a `fail` call after the code under test. Without this, a missing error can pass silently when the test only has `catch` code.

```js
test("throws on bad input", async () => {
  expect.assertions(1);
  try {
    await parseConfig("");
  } catch (err) {
    expect(err.name).toBe("SyntaxError");
  }
});
```

## 113: Should a public library method throw for invalid input or return a default?

Throw for input the caller clearly got wrong, such as a missing required option, because a default hides the mistake. Return a default for optional settings where a sensible value exists. Document which one happens, and keep it the same across the whole API so callers can learn one pattern.

## 114: How do you document what a function throws?

Use a `@throws` tag in JSDoc, and name the error type and the condition. TypeScript does not track thrown types, so the docs are the only contract. Keep the list short, and mention only the errors a caller should handle or expect.

```js
/**
 * @param {string} id
 * @throws {RangeError} when id is empty
 * @throws {TypeError} when id is not a string
 */
function getItem(id) {
  /* ... */
}
```

## 115: How do you structure an error hierarchy that survives library updates?

Give each public error class a stable `name` and a `code`, and keep the base class in the public API. Add new subclasses rather than changing the meaning of old ones. Callers can then check the base class for "any error from this library" and the code for a specific case.

## 116: Why does a function-style subclass of Error have no stack?

Calling `Error.call(this)` creates a new error object and returns it, but does not change `this`. So the object you built has the prototype you set, but no `stack` or `message` from the call. Use `class MyError extends Error`, or copy the values yourself and call `Error.captureStackTrace(this, MyError)` where it exists.

## 117: How can a symbol brand check identify errors across realms?

Put a shared symbol on the error objects your library creates, and check for that symbol instead of `instanceof`. The symbol is the same in every realm if it comes from `Symbol.for`. This works for errors from iframes and other realms that never inherit from your class.

```js
const BRAND = Symbol.for("my-lib.error");

class LibError extends Error {
  constructor(message) {
    super(message);
    this[BRAND] = true;
  }
}

const isLibError = (value) => value != null && value[BRAND] === true;
```

## 118: How does Symbol.hasInstance let a class accept foreign errors?

`Symbol.hasInstance` lets a class define its own `instanceof` check. You can make `LibError[Symbol.hasInstance]` return true for objects with the brand symbol. This keeps `err instanceof LibError` working across realms, but it changes a language rule, so use it only for a library that owns the class.

## 119: What exception-safety guarantee should a Map update plus server call give?

Aim for the strong guarantee: either the server save and the Map update both happen, or neither does. Start the server call first, and update the Map only after it succeeds. If you update the Map first for a fast UI, keep the old value and restore it on failure, so the UI matches the server.

## 120: How do you order a server call and local cache writes so failures leave no stale state?

Write to the server first, then to the cache, and treat the cache as a copy of confirmed data. If the cache write fails after the server accepted the change, the next read from the server fixes it. If the cache is written first, a failed server call leaves wrong data that the app keeps showing.

## 121: What happens when a generator's finally yields during return?

The `return()` call does not finish the generator. The `yield` inside `finally` pauses it, so `return()` gives back `{ value, done: false }`. A later `next()` continues the `finally` block, and the generator finishes only after it has run out of work.

```js
function* g() {
  try {
    yield 1;
  } finally {
    yield "from finally";
  }
}

const it = g();
it.next();
console.log(it.return(5)); // { value: 'from finally', done: false }
console.log(it.next()); // { value: 5, done: true }
```

## 122: Does a break in for await run the async generator's finally with await?

Yes. The loop calls the iterator's `return()` and waits for it, so an `await` inside `finally` finishes before the code after the loop runs. This is safe to use for cleanup such as closing a file or a connection.

## 123: How does an error from an async iterator's next() reach the loop?

The promise returned by `next()` rejects, and `for await` turns that into a throw at the loop. The loop does not call `return()` in that case, because the iterator has already failed. If the body throws, the loop does call `return()`.

## 124: How do you cancel an async iterator when the consumer stops early?

Use `break` or a `return` inside the loop, which closes the iterator and runs its `finally`. For work that the iterator starts outside its own code, pass an `AbortSignal` into the generator, and check `signal.aborted` between `yield`s, so the work stops even when the consumer waits.

## 125: What happens to requestAnimationFrame loops after a callback throws?

The error is reported, and the frame loop stops only if the callback had not already requested the next frame. A common pattern requests the next frame first, so one bad frame does not end the animation. Use this order when the loop must keep running.

```js
function tick(time) {
  requestAnimationFrame(tick);
  update(time); // if this throws, the next frame is already requested
}
requestAnimationFrame(tick);
```

## 126: What happens when a MutationObserver callback throws?

The exception is reported as uncaught, and the observer stays connected, so later mutations still trigger the callback. The records that caused the failing call are not delivered again. Put a `try` inside the callback when one bad record should not hide the rest of the batch.

## 127: Why does .catch miss a synchronous throw from a callback-based API?

A promise chain can only catch errors that become rejections. If `api.load(url, callback)` throws before it returns, the exception leaves the call expression, and `.catch` is never attached. Wrap the call in `new Promise` or use `Promise.try` where it is available, so the sync throw becomes a rejection.

```js
function loadAsync(url) {
  return new Promise((resolve, reject) => {
    api.load(url, (err, data) => (err ? reject(err) : resolve(data)));
  });
}
```

## 128: Which DOM method throws HierarchyRequestError, and when?

`appendChild`, `insertBefore` and `replaceChild` throw it when the insert would break the tree rules. A common case is putting a node inside its own descendant, or adding a `Document` where it is not allowed. Check the parent and child before you insert, or catch the `DOMException` and report the bad structure.

## 129: What does querySelector throw for an invalid selector?

It throws a `DOMException` with the name `SyntaxError`. This happens for selectors that the parser cannot read, such as a stray bracket. If the selector comes from data, wrap the call in `try` and fall back to a safe value.

```js
function safeQuery(selector) {
  try {
    return document.querySelector(selector);
  } catch (err) {
    if (err.name === "SyntaxError") return null;
    throw err;
  }
}
```

## 130: When does customElements.define throw NotSupportedError?

It throws when the name is already registered, or when the same class is defined under another name. The name must also contain a hyphen, and that rule raises a `SyntaxError` instead. Guard repeated module loads with `customElements.get(name)` before you define the element.

## 131: What error does history.pushState throw for a cross-origin URL?

A `SecurityError` `DOMException`. The URL passed to `pushState` must have the same origin as the current page. Use relative paths in your app to avoid this, and handle the case where a link points to another site.

## 132: What does localStorage throw in a sandboxed iframe?

Reading the `localStorage` property throws a `SecurityError` when the iframe has an opaque origin, which happens in a sandbox without `allow-same-origin`. Some privacy modes also throw on `setItem`. Access the property inside `try`, and fall back to an in-memory store.

## 133: What errors does WebAssembly raise in the browser?

It uses three error classes: `WebAssembly.CompileError` for bad module bytes, `WebAssembly.LinkError` for bad imports, and `WebAssembly.RuntimeError` for traps during execution, such as an `unreachable` instruction or a division by zero. Catch them by class, and remember that a trap does not always leave the module reusable.

## 134: Why do you need an error logging design that avoids a loop?

If the code that reports an error fails, and its failure reports again, the page can send the same error forever. Put a guard in the reporter, such as a flag that stops reentry, and drop reports that happen while another report is running.

```js
let reporting = false;

function report(err) {
  if (reporting) return;
  reporting = true;
  try {
    send(err);
  } finally {
    reporting = false;
  }
}
```

## 135: What happens if the error reporting code itself throws?

The error from the reporter is not sent anywhere, and the original error may be lost. Wrap the reporter's own work in `try`, and give it a last-resort path such as `console.error`. Error reporting code should be the simplest code in the app, and it should never throw on purpose.

## 136: How do you design cancellation as an error without logging it as a failure?

Use a named error such as `AbortError` for cancellation, and have the top-level handler check the name and skip logging. This keeps cancellation visible in the code flow without showing it as a bug in the monitoring tool. Make the check in one place, not in each `catch`.

## 137: What is a fault-injection test for error paths?

It forces a dependency to fail on purpose, such as a `fetch` that rejects or a `setItem` that throws, and checks that the code does what you planned. This tests paths that normal tests never run. In the browser, you can replace a function with a stub that throws in the test setup.

## 138: How do you test exception safety of a function that updates state?

Make the state before the call, make the call fail at each step in turn with fault injection, and then check that the state equals the old state or the new state, never a mix. Run this for each step that can throw, so a missed step does not hide a partial update.

## 139: What is the difference between recoverable errors and programmer errors in design?

A recoverable error comes from the world, such as a network failure or a full disk, and the app should show a message or retry. A programmer error is a bug, such as calling a method with the wrong type. Handle the first kind near the failure, and let the second kind reach the top so you see it and fix it.

## 140: How do you design exception handling for code that runs untrusted plugins?

Run each plugin call in its own `try`, so one plugin cannot stop the host. Give each plugin a time limit and a clear error type for its failures. Do not trust errors from a plugin to be `Error` objects, because they can throw anything, and normalize them before logging.

## 141: How do you design cleanup order when several resources are opened in one function?

Release resources in the reverse order you opened them, and put each release in the `finally` that matches its open step. This keeps a later failure from leaking an earlier resource. Keep each step in its own `try` if one release can throw, so the others still run.

```js
async function copyFile(src, dest) {
  const reader = await openReader(src);
  try {
    const writer = await openWriter(dest);
    try {
      await pipe(reader, writer);
    } finally {
      await writer.close();
    }
  } finally {
    await reader.close();
  }
}
```

## 142: Why can a finally block not run in a browser?

Several cases stop it. The page can be closed or unloaded before the code gets to `finally`, a tab can be discarded by the browser, or an infinite loop can block the thread. For cleanup that must happen on page close, use the `pagehide` event or write state early, since `finally` is not a guarantee in those cases.

## 143: An async save loop stops with no message. How do you find the exception?

First check for an unhandled rejection in the console, because the loop may be awaiting a promise that rejected without a handler. Then find the `catch` or `.catch` on the loop, and check whether it swallows errors. Adding a log at the top of the loop, and a breakpoint with "pause on caught exceptions" on, usually shows the failing call.

## 144: How do you design a checkout flow so a failed payment does not leave half an order?

Treat the order as a set of steps with a clear order: reserve stock, take payment, then confirm the order. If a later step fails, undo the earlier steps in reverse order, or mark the order as failed so a retry can finish it. Record each step's result, so the user sees the real state after a reload.

## 145: How should a streaming parser report a bad record without stopping the stream?

Catch the error for each record, and emit an error event or value that includes the record's position. Keep reading the next record, so one bad line does not stop the whole stream. Stop only when the format itself is broken, because later records cannot be trusted.

## 146: How do you keep a long-lived listener from throwing after its component is gone?

Remove the listener when the component is torn down, and check a flag in the callback if removal can happen after the call has started. A listener that still runs after teardown often throws on missing DOM nodes, and that error is hard to link to the cause.

## 147: How do you handle errors in a debounced or throttled function?

The wrapper runs the real function later, from a timer, so the caller's `try` does not see the error. Catch the error inside the wrapper, and send it to a handler you pass in, or return a promise that rejects for the caller. Without this, errors from debounced saves are lost.

## 148: When is it right to let an exception crash the page?

When the page is in a state it cannot recover from, such as a corrupt data structure that other code will misread. In that case, a visible failure is better than wrong results. Most app code should recover or report, but a few invariant failures should stop the work on purpose.

## 149: How would you review another team's error handling in a pull request?

Search the diff for empty `catch` blocks, `return` or `break` inside `finally`, and catches that only log. Check that each `catch` either recovers, adds context with `cause`, or rethrows. Then check that cleanup is in `finally`, and that tests cover at least one failing path.

## 150: How would you explain exceptions to a new developer in one review?

Say that an exception is a control path that skips normal code until a `catch` takes over, and that the catch must either fix the problem or pass it on. Point to `finally` for cleanup and to `cause` for context. Then show one real example from the codebase where a swallowed error caused a bug, so the rule has a reason behind it.
