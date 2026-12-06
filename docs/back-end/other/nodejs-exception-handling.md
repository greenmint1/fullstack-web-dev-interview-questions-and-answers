# Node.js Exception Handling Interview Questions and Answers

_Last updated: December 6, 2026_

This file has 150 questions on how exceptions work in Node.js: 50 easy, 50 moderate and 50 advanced. The answers target Node.js 26 LTS, and the behavior described was run and checked on Node.js 24 where noted. Error codes, process events, logging and HTTP error responses are covered in [Node.js Error Handling](nodejs-error-handling.md).

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What does the throw statement do?](#1-what-does-the-throw-statement-do)
- [2: What happens to the lines after a throw?](#2-what-happens-to-the-lines-after-a-throw)
- [3: Which blocks run when the try block finishes without an error?](#3-which-blocks-run-when-the-try-block-finishes-without-an-error)
- [4: Does finally run when the try block returns a value?](#4-does-finally-run-when-the-try-block-returns-a-value)
- [5: Can you leave out the variable in a catch clause?](#5-can-you-leave-out-the-variable-in-a-catch-clause)
- [6: Does a try block catch errors from functions it calls?](#6-does-a-try-block-catch-errors-from-functions-it-calls)
- [7: What is stack unwinding?](#7-what-is-stack-unwinding)
- [8: When do you get a SyntaxError?](#8-when-do-you-get-a-syntaxerror)
- [9: What does Node.js print when an error is not caught?](#9-what-does-nodejs-print-when-an-error-is-not-caught)
- [10: What happens when a catch block throws?](#10-what-happens-when-a-catch-block-throws)
- [11: What is a rethrow and when should you do it?](#11-what-is-a-rethrow-and-when-should-you-do-it)
- [12: Does throw err keep the original stack trace?](#12-does-throw-err-keep-the-original-stack-trace)
- [13: What is the call stack?](#13-what-is-the-call-stack)
- [14: What are the phases of the Node.js event loop?](#14-what-are-the-phases-of-the-nodejs-event-loop)
- [15: What is process.nextTick?](#15-what-is-processnexttick)
- [16: What is queueMicrotask?](#16-what-is-queuemicrotask)
- [17: What does setImmediate do?](#17-what-does-setimmediate-do)
- [18: Which runs first, setTimeout with 0 or setImmediate, in the main module?](#18-which-runs-first-settimeout-with-0-or-setimmediate-in-the-main-module)
- [19: Is the error caught after await the same object that was rejected?](#19-is-the-error-caught-after-await-the-same-object-that-was-rejected)
- [20: What does an async function do when its body throws?](#20-what-does-an-async-function-do-when-its-body-throws)
- [21: What does promise.catch return?](#21-what-does-promisecatch-return)
- [22: Does the second argument of then catch errors from the first handler?](#22-does-the-second-argument-of-then-catch-errors-from-the-first-handler)
- [23: What does Promise.all do when one promise rejects?](#23-what-does-promiseall-do-when-one-promise-rejects)
- [24: What does Promise.allSettled return?](#24-what-does-promiseallsettled-return)
- [25: What does promise.finally pass to its callback?](#25-what-does-promisefinally-pass-to-its-callback)
- [26: What is the difference between name and message on an Error?](#26-what-is-the-difference-between-name-and-message-on-an-error)
- [27: How do you check whether a value is an error with instanceof?](#27-how-do-you-check-whether-a-value-is-an-error-with-instanceof)
- [28: When do you get a ReferenceError?](#28-when-do-you-get-a-referenceerror)
- [29: What does gen.throw do to a generator?](#29-what-does-genthrow-do-to-a-generator)
- [30: What happens when a class constructor throws?](#30-what-happens-when-a-class-constructor-throws)
- [31: Can reading a property throw an error?](#31-can-reading-a-property-throw-an-error)
- [32: Does forEach stop when the callback throws?](#32-does-foreach-stop-when-the-callback-throws)
- [33: What does console.trace print?](#33-what-does-consoletrace-print)
- [34: What happens when you assign to a frozen object in an ES module?](#34-what-happens-when-you-assign-to-a-frozen-object-in-an-es-module)
- [35: What does console.assert do when the condition is false?](#35-what-does-consoleassert-do-when-the-condition-is-false)
- [36: What happens to a break inside try when there is a finally?](#36-what-happens-to-a-break-inside-try-when-there-is-a-finally)
- [37: What is Symbol.dispose?](#37-what-is-symboldispose)
- [38: What does the using keyword do?](#38-what-does-the-using-keyword-do)
- [39: What does JSON.stringify return for an Error?](#39-what-does-jsonstringify-return-for-an-error)
- [40: Should you use try and catch or .catch for promises?](#40-should-you-use-try-and-catch-or-catch-for-promises)
- [41: What is the difference between a runtime error and a logic error?](#41-what-is-the-difference-between-a-runtime-error-and-a-logic-error)
- [42: What does typeof return for an error object?](#42-what-does-typeof-return-for-an-error-object)
- [43: What happens when a Promise executor throws?](#43-what-happens-when-a-promise-executor-throws)
- [44: What does Promise.race do with a rejection?](#44-what-does-promiserace-do-with-a-rejection)
- [45: What happens if you use await in a CommonJS file at the top level?](#45-what-happens-if-you-use-await-in-a-commonjs-file-at-the-top-level)
- [46: What does a try block with only finally do with an error?](#46-what-does-a-try-block-with-only-finally-do-with-an-error)
- [47: How can you check a file for syntax errors without running it?](#47-how-can-you-check-a-file-for-syntax-errors-without-running-it)
- [48: What error does an infinite recursion produce?](#48-what-error-does-an-infinite-recursion-produce)
- [49: What happens when you throw null?](#49-what-happens-when-you-throw-null)
- [50: Does process.exit run pending finally blocks?](#50-does-processexit-run-pending-finally-blocks)

### Moderate Questions (51-100)

- [51: Does a return inside finally cancel a thrown error?](#51-does-a-return-inside-finally-cancel-a-thrown-error)
- [52: What happens when finally throws while another error is in flight?](#52-what-happens-when-finally-throws-while-another-error-is-in-flight)
- [53: Which catch runs when try blocks are nested?](#53-which-catch-runs-when-try-blocks-are-nested)
- [54: How do you retry an operation inside a try block?](#54-how-do-you-retry-an-operation-inside-a-try-block)
- [55: Why is returning null from a catch block risky?](#55-why-is-returning-null-from-a-catch-block-risky)
- [56: What does an empty catch block hide?](#56-what-does-an-empty-catch-block-hide)
- [57: How do you keep one failing listener from stopping the others?](#57-how-do-you-keep-one-failing-listener-from-stopping-the-others)
- [58: What happens when a readline line handler throws?](#58-what-happens-when-a-readline-line-handler-throws)
- [59: What is the difference between throwing in the transform method and calling the callback with an error?](#59-what-is-the-difference-between-throwing-in-the-transform-method-and-calling-the-callback-with-an-error)
- [60: What happens when an async generator passed to Readable.from throws?](#60-what-happens-when-an-async-generator-passed-to-readablefrom-throws)
- [61: What happens when a CommonJS module throws while it loads?](#61-what-happens-when-a-commonjs-module-throws-while-it-loads)
- [62: What happens when an ES module throws while it loads?](#62-what-happens-when-an-es-module-throws-while-it-loads)
- [63: What does require() throw for an ES module with top-level await?](#63-what-does-require-throw-for-an-es-module-with-top-level-await)
- [64: Why does instanceof fail for errors from a vm context?](#64-why-does-instanceof-fail-for-errors-from-a-vm-context)
- [65: What does util.types.isNativeError check?](#65-what-does-utiltypesisnativeerror-check)
- [66: What is Error.isError?](#66-what-is-erroriserror)
- [67: What does AbortSignal.throwIfAborted throw?](#67-what-does-abortsignalthrowifaborted-throw)
- [68: What is the reason property of an AbortSignal?](#68-what-is-the-reason-property-of-an-abortsignal)
- [69: How do you make a test mock throw an error in node:test?](#69-how-do-you-make-a-test-mock-throw-an-error-in-nodetest)
- [70: What fields does an AssertionError carry for a failed strictEqual?](#70-what-fields-does-an-assertionerror-carry-for-a-failed-strictequal)
- [71: What does assert.throws do with a function as the second argument?](#71-what-does-assertthrows-do-with-a-function-as-the-second-argument)
- [72: What happens when you use a null value with using?](#72-what-happens-when-you-use-a-null-value-with-using)
- [73: In what order does using release several resources?](#73-in-what-order-does-using-release-several-resources)
- [74: What is SuppressedError?](#74-what-is-suppressederror)
- [75: What is DisposableStack for?](#75-what-is-disposablestack-for)
- [76: How do await using and a database pool client work together?](#76-how-do-await-using-and-a-database-pool-client-work-together)
- [77: Where in an app should errors be logged?](#77-where-in-an-app-should-errors-be-logged)
- [78: How do you translate a low-level error into a domain error?](#78-how-do-you-translate-a-low-level-error-into-a-domain-error)
- [79: Should you check err.code or instanceof?](#79-should-you-check-errcode-or-instanceof)
- [80: What happens to later loop items when one await throws?](#80-what-happens-to-later-loop-items-when-one-await-throws)
- [81: Should you change the message of an error you catch?](#81-should-you-change-the-message-of-an-error-you-catch)
- [82: What happens when await is used in a finally block?](#82-what-happens-when-await-is-used-in-a-finally-block)
- [83: Why doesn't a try block around await inside Array.map stop the work?](#83-why-doesnt-a-try-block-around-await-inside-arraymap-stop-the-work)
- [84: Should errors be caught in each request handler or once globally?](#84-should-errors-be-caught-in-each-request-handler-or-once-globally)
- [85: What error does fetch throw when you abort it?](#85-what-error-does-fetch-throw-when-you-abort-it)
- [86: How do you make a function that returns a promise reject instead of throwing synchronously?](#86-how-do-you-make-a-function-that-returns-a-promise-reject-instead-of-throwing-synchronously)
- [87: What happens to a throw inside a process.nextTick callback?](#87-what-happens-to-a-throw-inside-a-processnexttick-callback)
- [88: What is the difference between a synchronous throw and a rejected promise?](#88-what-is-the-difference-between-a-synchronous-throw-and-a-rejected-promise)
- [89: What does Promise.try do with a function that throws?](#89-what-does-promisetry-do-with-a-function-that-throws)
- [90: What does a generator's finally do when the loop stops early?](#90-what-does-a-generators-finally-do-when-the-loop-stops-early)
- [91: Why doesn't try catch an error from return promise()?](#91-why-doesnt-try-catch-an-error-from-return-promise)
- [92: What happens when an async callback is passed to forEach?](#92-what-happens-when-an-async-callback-is-passed-to-foreach)
- [93: How should a command line tool handle top-level errors?](#93-how-should-a-command-line-tool-handle-top-level-errors)
- [94: Which fs helpers do not throw when a path is missing?](#94-which-fs-helpers-do-not-throw-when-a-path-is-missing)
- [95: Why is checking a file before you read it a race condition?](#95-why-is-checking-a-file-before-you-read-it-a-race-condition)
- [96: What is a good naming scheme for your own error codes?](#96-what-is-a-good-naming-scheme-for-your-own-error-codes)
- [97: Why is process.exit inside a catch block risky?](#97-why-is-processexit-inside-a-catch-block-risky)
- [98: How do you test that a stream pipeline rejects?](#98-how-do-you-test-that-a-stream-pipeline-rejects)
- [99: What happens to other tests when one node:test test throws?](#99-what-happens-to-other-tests-when-one-nodetest-test-throws)
- [100: Why should tests check the error code instead of the message?](#100-why-should-tests-check-the-error-code-instead-of-the-message)

### Advanced Questions (101-150)

- [101: What does Error.prepareStackTrace receive, and what can it return?](#101-what-does-errorpreparestacktrace-receive-and-what-can-it-return)
- [102: How do you read structured call sites with util.getCallSites?](#102-how-do-you-read-structured-call-sites-with-utilgetcallsites)
- [103: What do V8 zero-cost async stack traces add to an error?](#103-what-do-v8-zero-cost-async-stack-traces-add-to-an-error)
- [104: Where do async stack traces stop?](#104-where-do-async-stack-traces-stop)
- [105: How do you find the top-level await that breaks require(esm)?](#105-how-do-you-find-the-top-level-await-that-breaks-requireesm)
- [106: What does --trace-uncaught show?](#106-what-does---trace-uncaught-show)
- [107: How do you pause on exceptions in a debugger?](#107-how-do-you-pause-on-exceptions-in-a-debugger)
- [108: What error does vm report when a script runs too long?](#108-what-error-does-vm-report-when-a-script-runs-too-long)
- [109: How can you recognize your own errors across vm contexts or copies of a package?](#109-how-can-you-recognize-your-own-errors-across-vm-contexts-or-copies-of-a-package)
- [110: What happens when a listener on an EventTarget throws?](#110-what-happens-when-a-listener-on-an-eventtarget-throws)
- [111: What happens when a queueMicrotask callback throws?](#111-what-happens-when-a-queuemicrotask-callback-throws)
- [112: When does the rejectionHandled event fire?](#112-when-does-the-rejectionhandled-event-fire)
- [113: What does structuredClone do with an error?](#113-what-does-structuredclone-do-with-an-error)
- [114: What does the second argument of Error.captureStackTrace do?](#114-what-does-the-second-argument-of-errorcapturestacktrace-do)
- [115: What happens when a FinalizationRegistry callback throws?](#115-what-happens-when-a-finalizationregistry-callback-throws)
- [116: Why should finalizer callbacks never throw or do I/O?](#116-why-should-finalizer-callbacks-never-throw-or-do-io)
- [117: What does setUncaughtExceptionCaptureCallback change when an uncaughtException listener also exists?](#117-what-does-setuncaughtexceptioncapturecallback-change-when-an-uncaughtexception-listener-also-exists)
- [118: What happens when a diagnostics channel subscriber throws?](#118-what-happens-when-a-diagnostics-channel-subscriber-throws)
- [119: Why should diagnostics channel subscribers never throw?](#119-why-should-diagnostics-channel-subscribers-never-throw)
- [120: How do you make a constructor safe when it opens two resources?](#120-how-do-you-make-a-constructor-safe-when-it-opens-two-resources)
- [121: How does a SuppressedError chain look when three disposers fail?](#121-how-does-a-suppressederror-chain-look-when-three-disposers-fail)
- [122: What does await using do when the asyncDispose method rejects and the block succeeded?](#122-what-does-await-using-do-when-the-asyncdispose-method-rejects-and-the-block-succeeded)
- [123: When should a function return an error value instead of throwing?](#123-when-should-a-function-return-an-error-value-instead-of-throwing)
- [124: How do you write a small Result helper in JavaScript?](#124-how-do-you-write-a-small-result-helper-in-javascript)
- [125: What should a library document about its errors?](#125-what-should-a-library-document-about-its-errors)
- [126: How do you design an exception hierarchy for a library?](#126-how-do-you-design-an-exception-hierarchy-for-a-library)
- [127: What does useUnknownInCatchVariables do in TypeScript?](#127-what-does-useunknownincatchvariables-do-in-typescript)
- [128: How do you narrow an unknown value from a catch in TypeScript?](#128-how-do-you-narrow-an-unknown-value-from-a-catch-in-typescript)
- [129: What happens when a Proxy trap throws?](#129-what-happens-when-a-proxy-trap-throws)
- [130: How do you test an error path that uses a global such as fetch?](#130-how-do-you-test-an-error-path-that-uses-a-global-such-as-fetch)
- [131: How should a plugin host isolate errors from plugins?](#131-how-should-a-plugin-host-isolate-errors-from-plugins)
- [132: How do you keep a repeated error from flooding the logs?](#132-how-do-you-keep-a-repeated-error-from-flooding-the-logs)
- [133: A test passes on your machine, but CI shows no error for a failing path. What do you check?](#133-a-test-passes-on-your-machine-but-ci-shows-no-error-for-a-failing-path-what-do-you-check)
- [134: An HTTP response is 200, but the logs show an error. What do you check?](#134-an-http-response-is-200-but-the-logs-show-an-error-what-do-you-check)
- [135: An unhandled rejection shows up only under load. What do you check?](#135-an-unhandled-rejection-shows-up-only-under-load-what-do-you-check)
- [136: A CLI prints part of its output and exits with code 0. What is wrong?](#136-a-cli-prints-part-of-its-output-and-exits-with-code-0-what-is-wrong)
- [137: Two copies of a library each define ValidationError, and instanceof fails. Why?](#137-two-copies-of-a-library-each-define-validationerror-and-instanceof-fails-why)
- [138: How do you keep an error contract stable across package versions?](#138-how-do-you-keep-an-error-contract-stable-across-package-versions)
- [139: How do you wrap a callback API so its errors become typed errors?](#139-how-do-you-wrap-a-callback-api-so-its-errors-become-typed-errors)
- [140: How do you undo earlier steps when a later step fails across services?](#140-how-do-you-undo-earlier-steps-when-a-later-step-fails-across-services)
- [141: What can a finally block not guarantee?](#141-what-can-a-finally-block-not-guarantee)
- [142: Why does a CLI crash with EPIPE when its output is piped to head?](#142-why-does-a-cli-crash-with-epipe-when-its-output-is-piped-to-head)
- [143: How do you check that cleanup runs when a request handler throws?](#143-how-do-you-check-that-cleanup-runs-when-a-request-handler-throws)
- [144: What is wrong with an unawaited cleanup call inside a catch block?](#144-what-is-wrong-with-an-unawaited-cleanup-call-inside-a-catch-block)
- [145: What happens when a Writable's final() callback gets an error?](#145-what-happens-when-a-writables-final-callback-gets-an-error)
- [146: How do you handle errors in an event-driven state machine?](#146-how-do-you-handle-errors-in-an-event-driven-state-machine)
- [147: When should you use assert for invariants in production code?](#147-when-should-you-use-assert-for-invariants-in-production-code)
- [148: How do you handle errors from code created with new Function or eval?](#148-how-do-you-handle-errors-from-code-created-with-new-function-or-eval)
- [149: How do you design a parser that reports many syntax errors at once?](#149-how-do-you-design-a-parser-that-reports-many-syntax-errors-at-once)
- [150: What should you check when reviewing a pull request that adds a try and catch around a large block?](#150-what-should-you-check-when-reviewing-a-pull-request-that-adds-a-try-and-catch-around-a-large-block)

---

# Easy Questions (1-50)

## 1: What does the throw statement do?

`throw` stops the normal flow of the current function and starts unwinding the call stack. It can throw any value, but you should throw an `Error` object, because it carries a stack trace and a message. The nearest matching `catch` receives the thrown value.

```js
function parsePort(value) {
  const port = Number(value);
  if (!Number.isInteger(port)) {
    throw new Error(`Port must be a whole number, got ${value}`);
  }
  return port;
}
```

## 2: What happens to the lines after a throw?

They are skipped. Control jumps to the nearest `catch` or `finally` and the rest of the current block does not run.

```js
function run() {
  console.log("start");
  throw new Error("stop");
  console.log("never printed");
}

try {
  run();
} catch (err) {
  console.log("caught:", err.message);
}
// start
// caught: stop
```

## 3: Which blocks run when the try block finishes without an error?

Only the `try` block and then the `finally` block run. The `catch` block is skipped, because nothing was thrown. A `finally` block runs in both cases, so it is the place for work that must happen either way.

## 4: Does finally run when the try block returns a value?

Yes. The `finally` block runs before the function actually returns to its caller.

```js
function readConfig() {
  try {
    return "config";
  } finally {
    console.log("cleanup runs");
  }
}

console.log(readConfig());
// cleanup runs
// config
```

## 5: Can you leave out the variable in a catch clause?

Yes. Since ES2019 you can write `catch {}` without a parameter when you don't need the error. Only do this when you really want to ignore the error, and add a comment that says why.

```js
import { readFileSync } from "node:fs";

function readOptional(path) {
  try {
    return readFileSync(path, "utf8");
  } catch {
    // A missing optional file is fine, so use the default.
    return "";
  }
}
```

## 6: Does a try block catch errors from functions it calls?

Yes. A thrown error moves up through every function call on the stack until a matching `catch` is found. The `try` and the `throw` do not need to be in the same function.

```js
function parseJson(text) {
  return JSON.parse(text); // may throw a SyntaxError
}

try {
  parseJson("{bad");
} catch (err) {
  console.log(err.name); // SyntaxError
}
```

## 7: What is stack unwinding?

When an error is thrown, the engine leaves each function on the call stack, one by one. On the way out it runs any `finally` blocks it passes. Local variables in those functions are dropped. This continues until a `catch` is reached or the stack is empty.

## 8: When do you get a SyntaxError?

A SyntaxError happens when code cannot be parsed. Node.js reports it before any line of that file runs, so a `try` in the same file cannot catch it. You can catch one from code that is parsed at runtime, such as `JSON.parse`, `new Function` or a dynamic `import()` of a broken file.

## 9: What does Node.js print when an error is not caught?

Node.js prints the file name, the line of code with a caret under the failing spot, the error's stack trace, and the Node.js version. Then the process exits. Nothing after the throw runs, and no `catch` in your program handles it.

## 10: What happens when a catch block throws?

The new error leaves the `catch` block and moves up the stack. Any `finally` block still runs first. The original error is lost unless you attach it to the new one with the `cause` option.

```js
try {
  try {
    JSON.parse("{");
  } catch (err) {
    throw new Error("Could not load settings", { cause: err });
  }
} catch (err) {
  console.log(err.message); // Could not load settings
  console.log(err.cause.name); // SyntaxError
}
```

## 11: What is a rethrow and when should you do it?

A rethrow catches an error, does something with it such as logging or cleanup, and throws it again. Rethrow errors you cannot handle at that level. Don't catch an error only to throw it away.

```js
try {
  await saveOrder(order);
} catch (err) {
  console.error("saveOrder failed for order", order.id);
  throw err; // let the caller decide what to do
}
```

## 12: Does throw err keep the original stack trace?

Yes. The stack is recorded when the `Error` object is created, not when it is thrown. Rethrowing the same object keeps its stack. Creating a new error with a message and passing the old one as `cause` gives you a new stack that points to the wrapper, so keep both in mind when you read logs.

## 13: What is the call stack?

The call stack is a list of function frames that are currently running. Each call adds a frame and each return removes one. Node.js runs your JavaScript on one call stack at a time, so a long synchronous loop blocks everything else.

## 14: What are the phases of the Node.js event loop?

The event loop runs these phases in order: timers, pending callbacks, idle and prepare, poll, check, and close callbacks. Timer callbacks run in the timers phase, `setImmediate` callbacks run in the check phase, and most I/O callbacks run in the poll phase. Between each callback, Node.js also runs the `process.nextTick` queue and the promise microtask queue.

## 15: What is process.nextTick?

`process.nextTick` queues a function to run after the current JavaScript operation finishes and before the event loop moves on. It runs before promise callbacks in a CommonJS file. Use it sparingly, because a recursive `nextTick` can starve I/O.

## 16: What is queueMicrotask?

`queueMicrotask(fn)` adds a function to the same queue that promise callbacks use. It runs after the current code finishes and after the `nextTick` queue has been emptied.

```js
queueMicrotask(() => console.log("microtask"));
process.nextTick(() => console.log("nextTick"));
// nextTick
// microtask
```

## 17: What does setImmediate do?

`setImmediate` schedules a callback for the check phase of the event loop, right after I/O polling. If you call it from inside an I/O callback, it always runs before a `setTimeout(fn, 0)` scheduled from the same place.

## 18: Which runs first, setTimeout with 0 or setImmediate, in the main module?

The order is not guaranteed. It depends on how long the process took to start, so the result can change from run to run. Inside an I/O callback, `setImmediate` always runs first.

## 19: Is the error caught after await the same object that was rejected?

Yes. `await` rethrows the exact reason the promise was rejected with, not a copy. So identity checks and properties such as `code` and `cause` all work as they did when the error was created.

```js
const original = new Error("boom");

try {
  await Promise.reject(original);
} catch (err) {
  console.log(err === original); // true
}
```

## 20: What does an async function do when its body throws?

It does not throw to the caller. It returns a promise that rejects with the error. So a caller that forgets to `await` or `.catch` the result may leave the error unhandled.

## 21: What does promise.catch return?

It returns a new promise. If the handler returns a value, the new promise resolves with that value, so the chain continues. If the handler throws, the new promise rejects.

```js
const value = await Promise.reject(new Error("down")).catch(() => "fallback");
console.log(value); // fallback
```

## 22: Does the second argument of then catch errors from the first handler?

No. `promise.then(onOk, onFail)` calls `onFail` only when `promise` itself rejects. An error thrown inside `onOk` goes to the next `.catch` in the chain.

## 23: What does Promise.all do when one promise rejects?

`Promise.all` rejects with the first rejection it sees. The other promises keep running, but their results are ignored. Use `Promise.allSettled` when you need every outcome.

## 24: What does Promise.allSettled return?

It returns a promise that always resolves to an array. Each item is either `{ status: 'fulfilled', value }` or `{ status: 'rejected', reason }`. It never rejects by itself.

## 25: What does promise.finally pass to its callback?

Nothing. The callback runs whether the promise resolved or rejected, and the original value or reason passes through unchanged. If the `finally` callback throws, that new error replaces the original result.

```js
await Promise.resolve(42).finally(() => console.log("done"));
// done
```

## 26: What is the difference between name and message on an Error?

`name` is the type label, such as `Error`, `TypeError` or your own class name. `message` is the human-readable text. Node.js prints them as `name: message` in the stack trace.

```js
const err = new RangeError("Limit must be below 10");
console.log(err.name); // RangeError
console.log(err.message); // Limit must be below 10
```

## 27: How do you check whether a value is an error with instanceof?

Use `err instanceof Error`. It checks whether `Error.prototype` appears in the prototype chain of the value. Subclasses such as `TypeError` also pass this check.

```js
const err = new TypeError("bad type");
console.log(err instanceof Error); // true
```

## 28: When do you get a ReferenceError?

You get a ReferenceError when your code uses a name that was never declared, or reads a `let` or `const` variable before its line runs.

```js
try {
  console.log(total);
} catch (err) {
  console.log(err.name); // ReferenceError
}
```

## 29: What does gen.throw do to a generator?

`gen.throw(err)` resumes the generator and throws `err` at the `yield` where it stopped. The generator can catch it with `try` and `catch`. If it doesn't, the error comes back to the caller of `gen.throw`.

## 30: What happens when a class constructor throws?

The `new` expression throws, and no object is returned to the caller. The object may have been partly created, but nothing holds a reference to it, so it is garbage.

## 31: Can reading a property throw an error?

Yes. A getter can throw, and so can a Proxy trap. Reading a property of `null` or `undefined` also throws a TypeError. A plain data property never throws when you read it.

## 32: Does forEach stop when the callback throws?

Yes. The error leaves `forEach` at once, and the remaining items are not visited. `forEach` has no `break`, so use a `for...of` loop when you need to stop early on purpose.

## 33: What does console.trace print?

It prints the current stack trace to stderr, labeled as a trace. It does not throw, so the program keeps running. It is useful when you want to see how code got to a point without stopping.

```js
function save() {
  console.trace("save called");
}
save();
```

## 34: What happens when you assign to a frozen object in an ES module?

ES modules run in strict mode, so the assignment throws a TypeError. Scripts that are not in strict mode ignore the same assignment without an error.

```js
"use strict";
const config = Object.freeze({ port: 3000 });
try {
  config.port = 4000;
} catch (err) {
  console.log(err.name); // TypeError
}
```

## 35: What does console.assert do when the condition is false?

It prints a message to stderr and keeps running. It does not throw. Use `node:assert` when a failed check should stop the code.

## 36: What happens to a break inside try when there is a finally?

The `finally` block runs before the loop exits. The `break` does not skip it.

```js
for (const item of ["a", "b", "c"]) {
  try {
    if (item === "b") break;
    console.log(item);
  } finally {
    console.log("cleanup for", item);
  }
}
// a, cleanup for a, cleanup for b
```

## 37: What is Symbol.dispose?

`Symbol.dispose` is a well-known symbol. You give an object a method with this key to say how to release it, such as closing a file. Node.js 24 supports it, and the `using` keyword calls it when the block ends.

## 38: What does the using keyword do?

`using` declares a variable whose `[Symbol.dispose]()` method runs when the enclosing block exits, whether it exits normally or by a throw. It works like a safer `try` and `finally` for resources. Node.js 24 supports it.

```js
class TempFile {
  constructor(name) {
    this.name = name;
  }
  [Symbol.dispose]() {
    console.log("removed", this.name);
  }
}

{
  using tmp = new TempFile("a.txt");
  console.log("working with", tmp.name);
}
// working with a.txt
// removed a.txt
```

## 39: What does JSON.stringify return for an Error?

It returns `{}`, because `message` and `stack` are not enumerable properties. To log an error as JSON, copy the fields you need into a plain object.

```js
const err = new Error("disk full");
console.log(JSON.stringify(err)); // {}
console.log(JSON.stringify({ message: err.message })); // {"message":"disk full"}
```

## 40: Should you use try and catch or .catch for promises?

Use `try` and `catch` inside an `async` function, where `await` is used. Use `.catch` when you are working with a promise chain. Both handle the same rejections, so pick the one that matches the code around it.

## 41: What is the difference between a runtime error and a logic error?

A runtime error throws, so you can see it in a stack trace. A logic error does not throw at all. The code runs to the end and gives a wrong result, so you need tests or logs to find it.

## 42: What does typeof return for an error object?

It returns `'object'`, the same as for any other object. Don't use `typeof` to check for errors. Use `instanceof Error` or `util.types.isNativeError` instead.

```js
console.log(typeof new Error("x")); // object
```

## 43: What happens when a Promise executor throws?

If the function you pass to `new Promise` throws before it resolves, the promise rejects with that error. The throw does not go to the code that created the promise. Errors thrown later from callbacks inside the executor are not caught this way.

```js
const p = new Promise(() => {
  throw new Error("bad setup");
});
p.catch((err) => console.log(err.message)); // bad setup
```

## 44: What does Promise.race do with a rejection?

`Promise.race` settles with the first promise to settle, and that includes a rejection. So a fast failure wins over a slow success.

## 45: What happens if you use await in a CommonJS file at the top level?

Node.js reports a SyntaxError in a `.cjs` file, because top-level `await` is only allowed in ES modules. A `.js` file with no `"type"` field is treated as a module when it contains top-level `await`, so the code works there. You can also rename the file to `.mjs` or wrap the code in an async function.

## 46: What does a try block with only finally do with an error?

It runs the `finally` block and then lets the error keep moving up the stack. A `try` block with `finally` and no `catch` does not stop errors.

```js
function work() {
  try {
    throw new Error("still thrown");
  } finally {
    console.log("cleanup");
  }
}
```

## 47: How can you check a file for syntax errors without running it?

Run `node --check file.js`. Node.js parses the file, prints any SyntaxError and exits with code 1 if it finds one. It does not run the file, so top-level code and imports do not execute.

## 48: What error does an infinite recursion produce?

Node.js throws a RangeError with the message `Maximum call stack size exceeded`. You can catch it, but the fix is to stop the recursion, not to keep catching it.

```js
function loop() {
  return loop();
}

try {
  loop();
} catch (err) {
  console.log(err.name, err.message);
}
// RangeError Maximum call stack size exceeded
```

## 49: What happens when you throw null?

`catch` receives `null`. Code that reads `err.message` then throws a TypeError, because you cannot read a property of `null`. Throw an `Error` object so the catch block can always read it.

## 50: Does process.exit run pending finally blocks?

No. `process.exit()` ends the process at once, so any `finally` block that is still waiting on the stack does not run. Set `process.exitCode` and let the program end normally if you need cleanup to run.

```js
try {
  process.exit(0);
} finally {
  console.log("never printed");
}
```

# Moderate Questions (51-100)

## 51: Does a return inside finally cancel a thrown error?

Yes. A `return` in `finally` replaces whatever the `try` block was doing, including a throw. The error disappears and the function returns the value from `finally`. Most linters flag this for that reason.

```js
function quiet() {
  try {
    throw new Error("lost");
  } finally {
    return "ok";
  }
}

console.log(quiet()); // ok
```

## 52: What happens when finally throws while another error is in flight?

The new error from `finally` replaces the original one. The original error is not attached anywhere, so it is lost. Keep `finally` blocks small and make sure they cannot throw, or handle their errors inside them.

```js
try {
  try {
    throw new Error("first");
  } finally {
    throw new Error("from finally");
  }
} catch (err) {
  console.log(err.message); // from finally
}
```

## 53: Which catch runs when try blocks are nested?

The innermost `catch` that matches the error runs first. If that `catch` doesn't handle the error and throws again, the next outer `catch` gets the new error. Each `finally` on the way out runs in order, from the inside to the outside.

## 54: How do you retry an operation inside a try block?

Put the `try` inside a loop, and `break` when the work succeeds. Keep the attempt count and rethrow the last error once the limit is reached, so the caller sees the real failure.

```js
async function withRetry(fn, attempts = 3) {
  let lastError;
  for (let i = 1; i <= attempts; i++) {
    try {
      return await fn();
    } catch (err) {
      lastError = err;
    }
  }
  throw lastError;
}
```

## 55: Why is returning null from a catch block risky?

The caller can't tell a real "no result" from a failure. The database may be down, but the code acts as though the row does not exist. Return null only when a missing value is a normal result, and let real failures throw.

## 56: What does an empty catch block hide?

It hides every error, including bugs such as a typo in a variable name. The program keeps running in a state you did not plan for. If you really must ignore an error, name the expected error code, check for it, and rethrow anything else.

```js
import { rm } from "node:fs/promises";

try {
  await rm(tmpPath);
} catch (err) {
  if (err.code !== "ENOENT") throw err;
}
```

## 57: How do you keep one failing listener from stopping the others?

Wrap each listener in its own `try` and `catch`, so an error is logged and the loop of listeners keeps going. This only works for sync listeners. An async listener returns a rejected promise, so it needs its own `.catch` or the `captureRejections` option.

```js
import { EventEmitter } from "node:events";

function onSafe(emitter, event, listener) {
  emitter.on(event, (...args) => {
    try {
      listener(...args);
    } catch (err) {
      console.error(`${event} listener failed:`, err.message);
    }
  });
}

const bus = new EventEmitter();
onSafe(bus, "save", () => {
  throw new Error("second failed");
});
onSafe(bus, "save", () => console.log("third runs"));
bus.emit("save");
// save listener failed: second failed
// third runs
```

## 58: What happens when a readline line handler throws?

The `line` event is emitted from inside readline, and readline does not catch errors from listeners. The error becomes an uncaught exception, so the process stops unless you have a handler. Put a `try` and `catch` inside the listener if one bad line should not end the program.

## 59: What is the difference between throwing in the transform method and calling the callback with an error?

A throw inside `_transform` happens while `write()` is running, so the error reaches the code that called `write()` synchronously. Calling `callback(err)` makes the stream emit an `error` event instead. Use the callback for errors that happen during I/O, and a `try` around `write()` only when you need to.

```js
import { Transform } from "node:stream";

const upper = new Transform({
  transform(chunk, encoding, callback) {
    if (chunk.length === 0) return callback(new Error("empty chunk"));
    callback(null, chunk.toString().toUpperCase());
  },
});

upper.on("error", (err) => console.log("stream error:", err.message));
upper.write("");
// stream error: empty chunk
```

## 60: What happens when an async generator passed to Readable.from throws?

The readable is destroyed with that error. A `for await` loop over it rejects with the same error, and the `error` event is emitted on the stream. Put the `try` around the loop, not around the `Readable.from` call, because the generator runs later.

```js
import { Readable } from "node:stream";

const source = Readable.from(
  (async function* () {
    yield "a";
    throw new Error("generator failed");
  })(),
);

try {
  for await (const chunk of source) console.log("chunk", chunk);
} catch (err) {
  console.log("loop caught:", err.message, "destroyed:", source.destroyed);
}
// chunk a
// loop caught: generator failed destroyed: true
```

## 61: What happens when a CommonJS module throws while it loads?

`require` does not save the module in the cache when loading fails. The next `require` of the same path runs the file again. Side effects at the top of the file run each time until the file loads without an error.

## 62: What happens when an ES module throws while it loads?

The failure is saved with the module record. The next `import()` of the same URL rejects with the same error, and the module body does not run again. This is different from `require`, where the file runs again.

```js
// broken.mjs
console.log("body runs");
throw new Error("load failed");
```

```js
// main.mjs
for (let i = 0; i < 2; i++) {
  try {
    await import("./broken.mjs");
  } catch (err) {
    console.log("attempt", i, err.message);
  }
}
// body runs
// attempt 0 load failed
// attempt 1 load failed
```

## 63: What does require() throw for an ES module with top-level await?

It throws an error with the code `ERR_REQUIRE_ASYNC_MODULE`. The module can only be loaded with `import()`, because `require` is synchronous and cannot wait for the top-level `await`. The error message points to the `import()` fix.

## 64: Why does instanceof fail for errors from a vm context?

A `vm` context has its own set of built-in objects, such as its own `Error` and `Array`. An error created inside the context is an instance of that context's `Error`, not of the main context's `Error`. Check `err.name` or `util.types.isNativeError` instead.

```js
import vm from "node:vm";

const ctx = vm.createContext({});
const err = vm.runInContext('new TypeError("x")', ctx);
console.log(err instanceof TypeError); // false
console.log(err.name); // TypeError
```

## 65: What does util.types.isNativeError check?

It returns true when a value is a real built-in error object, including errors from another realm. A plain object with `name`, `message` and `stack` fields returns false. Use it when you need to know whether a value was really created as an error.

```js
import util from "node:util";

console.log(util.types.isNativeError(new Error("a"))); // true
console.log(util.types.isNativeError({ message: "x", stack: "y" })); // false
```

## 66: What is Error.isError?

`Error.isError(value)` is a static method that returns true when the value is an error object. It is available in Node.js 24, and it is meant to avoid the cross-realm problem of `instanceof`. Check the Node.js docs for your version before using it in a library that supports older releases.

## 67: What does AbortSignal.throwIfAborted throw?

It throws the signal's `reason` if the signal has been aborted. If no reason was given, the reason is an `AbortError` `DOMException`. If the signal is not aborted, the call does nothing.

```js
const controller = new AbortController();
controller.abort(new Error("user left"));

try {
  controller.signal.throwIfAborted();
} catch (err) {
  console.log(err.message); // user left
}
```

## 68: What is the reason property of an AbortSignal?

It is the value passed to `abort(reason)`. When you call `abort()` without an argument, Node.js sets the reason to a `DOMException` named `AbortError`. Code that cancels work can read the reason to tell a timeout from a user cancel.

## 69: How do you make a test mock throw an error in node:test?

Use `t.mock.fn` with an implementation that throws. Then check the error with `assert.throws` and check the call count with `fn.mock.callCount()`.

```js
import { test } from "node:test";
import assert from "node:assert/strict";

test("reports a database failure", (t) => {
  const query = t.mock.fn(() => {
    throw new Error("db down");
  });

  assert.throws(() => query(), { message: "db down" });
  assert.strictEqual(query.mock.callCount(), 1);
});
```

## 70: What fields does an AssertionError carry for a failed strictEqual?

It has `code` set to `ERR_ASSERTION`, `actual` and `expected` set to the two values, and `operator` set to `strictEqual`. `generatedMessage` is `true` when Node.js wrote the message, and `false` when you passed your own. Use these fields in a test report or in a custom error handler instead of parsing the text.

```js
import assert from "node:assert/strict";

try {
  assert.strictEqual(1, 2);
} catch (err) {
  console.log(err.code, err.actual, err.expected, err.operator);
  // ERR_ASSERTION 1 2 strictEqual
}
```

## 71: What does assert.throws do with a function as the second argument?

It calls your function with the error. If the function returns `true`, the check passes. If it returns anything else, or throws, the assertion fails. Use this form when you need to compare several fields of the error at once.

```js
import assert from "node:assert/strict";

assert.throws(
  () => {
    throw new Error("abc");
  },
  (err) => err.message === "abc",
);
```

## 72: What happens when you use a null value with using?

Nothing. `using` accepts `null` and `undefined`, and the disposal step is skipped for them. This lets you write code that uses an optional resource without an extra `if` check.

```js
function run(handle) {
  using lock = handle; // handle may be null
  return "done";
}

console.log(run(null)); // done
```

## 73: In what order does using release several resources?

It releases them in reverse order of declaration. The resource declared last is disposed first, so resources that depend on earlier ones are closed before the things they depend on.

```js
class Step {
  constructor(name) {
    this.name = name;
  }
  [Symbol.dispose]() {
    console.log("release", this.name);
  }
}

{
  using db = new Step("db");
  using cache = new Step("cache");
}
// release cache
// release db
```

## 74: What is SuppressedError?

`SuppressedError` is the error that `using` throws when both the block and a disposal step fail. Its `error` property holds the error from the latest disposal, and its `suppressed` property holds the error that was already in flight. Node.js 24 supports it.

```js
class Bad {
  [Symbol.dispose]() {
    throw new Error("close failed");
  }
}

try {
  using res = new Bad();
  throw new Error("query failed");
} catch (err) {
  console.log(err.name); // SuppressedError
  console.log(err.error.message); // close failed
  console.log(err.suppressed.message); // query failed
}
```

## 75: What is DisposableStack for?

A `DisposableStack` collects cleanup steps while your code runs, then runs them in reverse order when the stack is disposed. Use `defer` for a plain function, and `use` for an object with a dispose method. It is useful when the number of resources is not known until runtime.

```js
{
  using stack = new DisposableStack();
  stack.defer(() => console.log("close log file"));
  stack.defer(() => console.log("close socket"));
  console.log("working");
}
// working
// close socket
// close log file
```

## 76: How do await using and a database pool client work together?

`await using` calls the object's `[Symbol.asyncDispose]()` method and waits for it before the block continues. Use it to return a pooled client to the pool even when a query throws. This replaces a manual `try` and `finally` around each client.

```js
class PooledClient {
  constructor(client) {
    this.client = client;
  }
  async query(sql, params) {
    return this.client.query(sql, params);
  }
  async [Symbol.asyncDispose]() {
    this.client.release();
  }
}

async function getUser(pool, id) {
  await using db = new PooledClient(await pool.connect());
  const { rows } = await db.query("select * from users where id = $1", [id]);
  return rows[0];
}
```

## 77: Where in an app should errors be logged?

Log an error once, at the place where it is handled or where it leaves the process. If every layer logs and rethrows, one failure shows up many times in the logs. Lower layers should add context and rethrow, and the top-level handler logs.

## 78: How do you translate a low-level error into a domain error?

Catch the low-level error at the layer boundary, create an error with a name that fits your domain, and pass the original as `cause`. The caller then works with your error type, and the original details stay in the log.

```js
class OrderNotSaved extends Error {
  constructor(orderId, options) {
    super(`Order ${orderId} was not saved`, options);
    this.name = "OrderNotSaved";
  }
}

async function saveOrder(db, order) {
  try {
    await db.insert("orders", order);
  } catch (err) {
    throw new OrderNotSaved(order.id, { cause: err });
  }
}
```

## 79: Should you check err.code or instanceof?

Use `instanceof` to check the kind of an error your own code created. Use `err.code` for errors from Node.js and drivers, because many of them share the same class, such as `Error` or `SystemError`, and only the code tells them apart.

```js
import { readFile } from "node:fs/promises";

try {
  await readFile("settings.json", "utf8");
} catch (err) {
  if (err.code === "ENOENT") {
    console.log("no settings file");
  } else {
    throw err;
  }
}
```

## 80: What happens to later loop items when one await throws?

The loop stops at that item. The remaining items never run, and the error goes up to the caller. Catch the error inside the loop if you want to keep going, or use `Promise.allSettled` when the items can run in parallel.

## 81: Should you change the message of an error you catch?

Avoid it. Changing `err.message` of an error from a library hides the original text from anyone who reads the log later. Wrap the error with a new message and pass the original as `cause`, so both messages are kept.

## 82: What happens when await is used in a finally block?

The `finally` block waits for the awaited promise before the function finishes. If that awaited promise rejects, its error replaces the original error. Keep cleanup in `finally` short, and catch errors from the cleanup itself.

```js
async function run(conn) {
  try {
    return await conn.query("select 1");
  } finally {
    await conn.close(); // if close() rejects, its error wins
  }
}
```

## 83: Why doesn't a try block around await inside Array.map stop the work?

`map` calls the function for every item and collects the returned promises. The `await` inside each callback only waits for that callback's promise, and the `try` in one callback does not affect the others. Use `Promise.all` or `Promise.allSettled` on the array to wait for all of them.

## 84: Should errors be caught in each request handler or once globally?

Both. Catch expected errors inside the handler and turn them into a specific response, such as a 404. Let unexpected errors reach one global error handler, which logs them and returns a generic 500 response.

## 85: What error does fetch throw when you abort it?

It rejects with an `AbortError`, which is a `DOMException` with `name` set to `AbortError`. Check `err.name === 'AbortError'` to tell a cancel from a network failure, because both can be seen as failed requests.

```js
const controller = new AbortController();
controller.abort();

try {
  await fetch("https://example.com", { signal: controller.signal });
} catch (err) {
  console.log(err.name); // AbortError
}
```

## 86: How do you make a function that returns a promise reject instead of throwing synchronously?

Make the function `async`. An `async` function turns any throw in its body into a rejected promise, so callers can handle every failure with one `.catch` or `try` around `await`. For a plain function, wrap the body in `Promise.resolve().then(...)`.

## 87: What happens to a throw inside a process.nextTick callback?

It is an uncaught exception, not a rejected promise. A `.catch` on a promise in the same file does not handle it, and the process stops. Wrap the body of the `nextTick` callback in a `try` if the code can fail.

## 88: What is the difference between a synchronous throw and a rejected promise?

A synchronous throw happens right away in the caller's code, so a `try` around the call catches it. A rejected promise only reports the failure later, through `await` or `.catch`. A function that mixes both forces callers to handle two styles, so make it consistent.

## 89: What does Promise.try do with a function that throws?

`Promise.try(fn)` calls `fn` right away and returns a promise. If `fn` throws, the promise rejects instead of the throw reaching the caller. It works for functions that may be sync or async, so one `.catch` handles both. Node.js 24 has it.

```js
function readSetting(name) {
  if (!process.env[name]) throw new Error(`${name} is not set`);
  return process.env[name];
}

const value = await Promise.try(() => readSetting("API_KEY")).catch((err) => {
  console.error(err.message);
  return "default";
});
```

## 90: What does a generator's finally do when the loop stops early?

When a consumer stops iterating early with `break`, `return` or a throw, the generator's `return` method runs and any `finally` block in the generator runs. That gives the generator a chance to close files or connections.

```js
function* lines() {
  try {
    yield "one";
    yield "two";
  } finally {
    console.log("file closed");
  }
}

for (const line of lines()) {
  console.log(line);
  break;
}
// one
// file closed
```

## 91: Why doesn't try catch an error from return promise()?

Without `await`, the `return` hands the promise to the caller, and the `try` block exits before the promise rejects. The error then passes through without being caught. Write `return await promise` inside the `try` so the rejection is handled there.

```js
async function loadUser(id) {
  try {
    return await fetchUser(id); // without await, the catch below would not run
  } catch (err) {
    return null;
  }
}
```

## 92: What happens when an async callback is passed to forEach?

`forEach` does not wait for the promises that the callback returns. A rejection from one of them is not caught by a `try` around the `forEach` call, and it shows up as an unhandled rejection. Use `for...of` with `await`, or `Promise.all` with `map`.

## 93: How should a command line tool handle top-level errors?

Put the main logic in one function, and call it with a single `catch` at the bottom. The catch prints a short message for expected errors, sets `process.exitCode` to 1, and keeps the stack trace for unexpected ones. This keeps the output clean for users and still shows bugs.

```js
async function main() {
  // run the tool here
}

main().catch((err) => {
  console.error(err.message);
  if (process.env.DEBUG) console.error(err.stack);
  process.exitCode = 1;
});
```

## 94: Which fs helpers do not throw when a path is missing?

`fs.rm` with `{ force: true }` ignores a missing path, and `fs.existsSync` returns `false` instead of throwing. Calls such as `fs.stat` still throw `ENOENT`, so pick the helper based on whether a missing path is an error for your code.

## 95: Why is checking a file before you read it a race condition?

The file can be deleted or changed between the check and the read. This is a time-of-check to time-of-use problem. Skip the check and handle the `ENOENT` error from the read itself.

```js
import { readFile } from "node:fs/promises";

async function readSafe(path) {
  try {
    return await readFile(path, "utf8");
  } catch (err) {
    if (err.code === "ENOENT") return null;
    throw err;
  }
}
```

## 96: What is a good naming scheme for your own error codes?

Give each code a prefix for your app, such as `BILLING_CARD_DECLINED`, and keep the codes stable. Clients and dashboards match on the code, so renaming it breaks them. Keep the human message separate, since it may change.

## 97: Why is process.exit inside a catch block risky?

`process.exit` ends the process at once. Pending `finally` blocks do not run, and output that is still queued may be lost, especially when stdout is a pipe. Set `process.exitCode` and let the program end on its own, or wait for the output to flush first.

## 98: How do you test that a stream pipeline rejects?

Use `await assert.rejects(pipeline(...), expectedError)` in a `node:test` test. The test fails if the pipeline completes without an error, and the check passes only when the right error comes out.

```js
import { test } from "node:test";
import assert from "node:assert/strict";
import { Readable, Writable } from "node:stream";
import { pipeline } from "node:stream/promises";

test("pipeline rejects when a stage fails", async () => {
  const failing = new Writable({
    write(chunk, enc, cb) {
      cb(new Error("disk full"));
    },
  });

  await assert.rejects(pipeline(Readable.from(["data"]), failing), {
    message: "disk full",
  });
});
```

## 99: What happens to other tests when one node:test test throws?

Only that test fails. Node.js reports it as not ok, records the error, and runs the next tests. The run exits with code 1 when any test failed, so CI still fails.

## 100: Why should tests check the error code instead of the message?

Messages are text, and people change them for wording or translation. A test that matches the exact message breaks on a harmless edit. Check `err.code`, `err.name` or the class instead, and keep a message check only for a message that users must see.

# Advanced Questions (101-150)

## 101: What does Error.prepareStackTrace receive, and what can it return?

V8 calls `Error.prepareStackTrace(error, callSites)` when the `stack` property is first read. `callSites` is an array of objects with methods such as `getFunctionName()`, `getFileName()` and `getLineNumber()`. The value you return becomes the `stack` string, so you can build a custom format. Restore the old function when you are done, because it is global.

```js
const original = Error.prepareStackTrace;
Error.prepareStackTrace = (err, callSites) =>
  callSites.map((site) => site.getFunctionName() ?? "<anonymous>").join(" <- ");

function inner() {
  return new Error("demo").stack;
}

console.log(inner()); // inner <- ...
Error.prepareStackTrace = original;
```

## 102: How do you read structured call sites with util.getCallSites?

`util.getCallSites()` returns an array of plain objects with fields such as `functionName`, `scriptName`, `lineNumber` and `column`. It gives you the caller's location without building an `Error` and parsing its text. It is useful for logging where a helper was called from. It is available in Node.js 24, and older lines may not have it.

```js
import util from "node:util";

function whereAmI() {
  const [site] = util.getCallSites();
  return `${site.functionName} at ${site.scriptName}:${site.lineNumber}`;
}

console.log(whereAmI());
```

## 103: What do V8 zero-cost async stack traces add to an error?

When an `async` function awaits another `async` function, the stack of an error includes the awaiting frames as `at async name`. You get the logical call chain even though the real stack is gone after each `await`. This is on by default and does not cost anything until an error is actually created.

```js
async function inner() {
  await null;
  throw new Error("deep");
}

async function outer() {
  await inner();
}

outer().catch((err) => console.log(err.stack));
// Error: deep
//     at inner (...)
//     at async outer (...)
```

## 104: Where do async stack traces stop?

They stop at any boundary that is not an `await` on an `async` function. A callback from `setTimeout`, an event listener, `process.nextTick`, or a plain `.then` callback starts a new stack, so the awaiting frames above it are lost. Disable the feature with `--no-async-stack-traces` only when you need to compare outputs, not as a fix.

## 105: How do you find the top-level await that breaks require(esm)?

Run the program with `--experimental-print-required-tla`. Node.js then prints the module chain that leads to the top-level `await`, so you can see which file to change. Without the flag you only see the error code `ERR_REQUIRE_ASYNC_MODULE`. Fix it by using `import()` in the caller or by removing the top-level `await`.

## 106: What does --trace-uncaught show?

It prints the stack trace from the point where an exception was thrown, even if a later handler catches it. This is helpful when a `catch` swallows an error or when you want to see where a throw came from during an uncaught crash. It adds output, so use it while debugging, not in production.

```bash
node --trace-uncaught app.mjs
```

## 107: How do you pause on exceptions in a debugger?

Start the program with `node --inspect-brk app.mjs` and open the inspector in Chrome DevTools or your editor. Turn on "Pause on exceptions" in the Breakpoints panel. Choose "Caught exceptions" as well when you want to stop at a `throw` that a `try` will handle.

## 108: What error does vm report when a script runs too long?

It throws an error with the code `ERR_SCRIPT_EXECUTION_TIMEOUT` when the `timeout` option is reached. The message reads `Script execution timed out after 20ms` for a 20 ms limit. The timeout only interrupts the script that runs inside the vm call, and it does not stop asynchronous work that the script started.

```js
import vm from "node:vm";

try {
  vm.runInNewContext("while (true) {}", {}, { timeout: 20 });
} catch (err) {
  console.log(err.code); // ERR_SCRIPT_EXECUTION_TIMEOUT
}
```

## 109: How can you recognize your own errors across vm contexts or copies of a package?

Use a marker that is shared by all realms, such as a symbol from `Symbol.for`. `Symbol.for` uses a global registry, so the same key gives the same symbol in every vm context and in every copy of your package. Put the marker on the class prototype, and check for it instead of `instanceof`.

```js
import vm from "node:vm";

const APP_ERROR = Symbol.for("app.error");

class AppError extends Error {
  get [APP_ERROR]() {
    return true;
  }
}

const ctx = vm.createContext({ Symbol });
const fromContext = vm.runInContext('Symbol.for("app.error")', ctx);
console.log(fromContext === APP_ERROR); // true
console.log(new AppError("x")[APP_ERROR]); // true
```

## 110: What happens when a listener on an EventTarget throws?

The error is not thrown to the code that calls `dispatchEvent`. Node.js rethrows it on the next tick as an uncaught exception, so the process stops unless something handles it. The other listeners still run, and `dispatchEvent` returns normally.

```js
const target = new EventTarget();
target.addEventListener("ping", () => {
  throw new Error("listener failed");
});
target.addEventListener("ping", () => console.log("second listener runs"));

console.log(target.dispatchEvent(new Event("ping")));
// second listener runs
// true
// then the process crashes with: listener failed
```

## 111: What happens when a queueMicrotask callback throws?

The throw is not turned into a rejected promise. It becomes an uncaught exception, so you need a `process.on('uncaughtException')` handler or a `try` inside the callback. A promise created by `.then` in the same file does not catch it.

## 112: When does the rejectionHandled event fire?

It fires after a promise was rejected with no handler, `unhandledRejection` already reported it, and a handler was attached later. Use it to remove an earlier alert when a late `catch` deals with the error. It is a signal, so don't use it to decide if the process should keep running.

```js
const p = Promise.reject(new Error("late"));

process.on("unhandledRejection", () => console.log("unhandledRejection"));
process.on("rejectionHandled", () => console.log("rejectionHandled"));

setTimeout(() => p.catch(() => {}), 10);
// unhandledRejection
// rejectionHandled
```

## 113: What does structuredClone do with an error?

It copies the `name`, `message`, `stack` and `cause` fields of an error, and the copy is an `Error` instance. Other own properties, such as a custom `code` field, are not kept. Clone errors only when you need a copy across a boundary, and put the extra fields in `cause` or in a plain object.

```js
const err = new Error("failed", { cause: new TypeError("inner") });
err.code = "E_FAIL";

const copy = structuredClone(err);
console.log(copy instanceof Error, copy.message, copy.cause.message); // true failed inner
console.log(copy.code); // undefined
```

## 114: What does the second argument of Error.captureStackTrace do?

It hides every frame above and including that function from the stack. Pass the function that you want to hide, usually the factory or helper that built the error. This keeps the stack focused on the caller that made the mistake.

```js
function inner() {
  const holder = {};
  Error.captureStackTrace(holder, inner);
  return holder.stack.split("\n")[1].trim();
}

function outer() {
  return inner();
}

console.log(outer()); // at outer (...)
```

## 115: What happens when a FinalizationRegistry callback throws?

Node.js treats it as an uncaught exception. The callback runs at an unpredictable time, outside any code that you wrote, so there is no `try` around it. The process crashes unless an `uncaughtException` handler is set.

## 116: Why should finalizer callbacks never throw or do I/O?

Finalizers run after garbage collection, at a time you cannot predict, and they may not run at all before the process exits. A throw becomes an uncaught exception at a random point in the program. Keep the callback to a small cleanup step, such as releasing a handle, and log through a queue that the main code drains.

## 117: What does setUncaughtExceptionCaptureCallback change when an uncaughtException listener also exists?

When a capture callback is set, Node.js calls it instead of the `uncaughtException` listeners. In a quick test, the capture callback ran and the `uncaughtException` listener did not, and the process kept running. Use the capture callback for a narrow purpose, and remove it when the program no longer needs it.

## 118: What happens when a diagnostics channel subscriber throws?

`publish()` does not throw the error back to the code that published the message. Node.js reports the error as an uncaught exception on the next tick. The other subscribers still run, and the process crashes if nothing handles the error.

## 119: Why should diagnostics channel subscribers never throw?

Subscribers are observers. They run inside a library's code path, and their errors are reported as uncaught exceptions that have nothing to do with the request being served. Wrap the body of a subscriber in a `try` and log the failure.

```js
import dc from "node:diagnostics_channel";

const channel = dc.channel("app:request");

channel.subscribe((message) => {
  try {
    metrics.record(message);
  } catch (err) {
    console.error("metrics subscriber failed", err);
  }
});
```

## 120: How do you make a constructor safe when it opens two resources?

If the second resource fails, the first one must be closed. Use a `DisposableStack` in the constructor. Register each resource with `use`, then move the stack's cleanup into the object with `move()` once the constructor has finished. If the constructor throws before that, the stack is disposed.

```js
import { openDb, openCache } from "./clients.mjs";

class Service {
  #cleanup;

  constructor(url) {
    const stack = new DisposableStack();
    try {
      this.db = stack.use(openDb(url));
      this.cache = stack.use(openCache());
      this.#cleanup = stack.move();
    } finally {
      stack.dispose(); // no-op after move(), closes both if the constructor threw
    }
  }

  close() {
    this.#cleanup.dispose();
  }
}
```

## 121: How does a SuppressedError chain look when three disposers fail?

Disposers run in reverse order. The first failure is the one from the last resource, and each later failure wraps the earlier one. The outer error's `error` property holds the most recent failure, and its `suppressed` property holds the previous `SuppressedError`. Read the chain to see every failure.

```js
class Failing {
  constructor(name) {
    this.name = name;
  }
  [Symbol.dispose]() {
    throw new Error(`fail ${this.name}`);
  }
}

try {
  using a = new Failing("a");
  using b = new Failing("b");
  using c = new Failing("c");
} catch (err) {
  console.log(err.error.message); // fail a
  console.log(err.suppressed.error.message); // fail b
  console.log(err.suppressed.suppressed.message); // fail c
}
```

## 122: What does await using do when the asyncDispose method rejects and the block succeeded?

The rejection is thrown as is, not wrapped in a `SuppressedError`. A `SuppressedError` appears only when the block also threw. So check for a `SuppressedError` only when you expect both failures.

## 123: When should a function return an error value instead of throwing?

Return a value when the failure is a normal outcome that the caller must handle every time, such as parsing user input or looking up an optional record. Throw when the failure is unexpected, such as a broken database connection or a bug. Mixing the two is fine, but make the choice clear in the function name and its docs.

## 124: How do you write a small Result helper in JavaScript?

Return an object that is either `ok` with a value, or not ok with an error. Callers check `ok` before they use the value. This makes the failure path visible in the code, and it doesn't stop the flow the way a throw does.

```js
export const ok = (value) => ({ ok: true, value });
export const fail = (error) => ({ ok: false, error });

export function parsePort(text) {
  const port = Number(text);
  if (!Number.isInteger(port) || port < 1) {
    return fail(new RangeError(`Bad port: ${text}`));
  }
  return ok(port);
}

const result = parsePort("80x");
if (result.ok) console.log(result.value);
else console.error(result.error.message);
```

## 125: What should a library document about its errors?

List the error classes or codes that each public function can throw, and say which ones are expected. Document when a function returns a value for a failure and when it throws. Users can then write precise `catch` blocks, and you can change internal details without breaking them.

## 126: How do you design an exception hierarchy for a library?

Create one base class for the library, then subclasses for the failure groups that callers handle differently. Give each class a stable `code`. Callers check the base class to catch everything from the library, and check the `code` to choose a response.

```js
export class LibError extends Error {
  constructor(message, { code, cause } = {}) {
    super(message, { cause });
    this.name = new.target.name;
    this.code = code ?? "LIB_ERROR";
  }
}

export class NotFoundError extends LibError {
  constructor(id, options) {
    super(`Item ${id} was not found`, { code: "ITEM_NOT_FOUND", ...options });
  }
}
```

## 127: What does useUnknownInCatchVariables do in TypeScript?

It makes the type of a `catch` variable `unknown` instead of `any`. This is part of `strict` mode since TypeScript 4.4. The compiler then forces you to check the value before you read `message` or `code`, so you can't assume every thrown value is an `Error`.

## 128: How do you narrow an unknown value from a catch in TypeScript?

Check with `instanceof Error` or with a type guard, and then read the fields you need. Keep the narrowing small, so the rest of the function works with a known shape.

```ts
function errorCode(value: unknown): string | undefined {
  if (
    value instanceof Error &&
    "code" in value &&
    typeof value.code === "string"
  ) {
    return value.code;
  }
  return undefined;
}

try {
  await doWork();
} catch (err) {
  console.log(errorCode(err) ?? "unknown failure");
}
```

## 129: What happens when a Proxy trap throws?

The error leaves the property access or operation that triggered the trap, such as a read of `proxy.name`. Code that reads the property sees the exception, so a trap should throw only for a clear reason. A trap that returns a value breaking a Proxy invariant causes a TypeError, even if your code did not throw.

## 130: How do you test an error path that uses a global such as fetch?

Use `t.mock.method` on `globalThis` inside the test. Its implementation can throw, and Node.js restores the original function when the test ends. Then assert the rejection with `assert.rejects`.

```js
import { test } from "node:test";
import assert from "node:assert/strict";

test("reports a network failure", async (t) => {
  t.mock.method(globalThis, "fetch", async () => {
    throw new TypeError("fetch failed");
  });

  await assert.rejects(fetch("https://example.com"), { name: "TypeError" });
});
```

## 131: How should a plugin host isolate errors from plugins?

Call each plugin inside its own `try` and `catch`, log the failure with the plugin name, and continue with the next plugin. Set a timeout for each plugin call so one slow plugin cannot block the rest. Don't let a plugin error stop the host unless the plugin is required for correct output.

## 132: How do you keep a repeated error from flooding the logs?

Group errors by a key, such as the error code and the route, and log the first occurrence along with a count. Emit a summary every few seconds or after a fixed number of repeats. This keeps the log readable and makes a spike easy to see.

## 133: A test passes on your machine, but CI shows no error for a failing path. What do you check?

Check that the test actually reaches the failing code. Look for a missing `await` on an `assert.rejects` or on the function under test, so the test ends before the error happens. Then check for `catch` blocks that log nothing and return a default.

## 134: An HTTP response is 200, but the logs show an error. What do you check?

Look for code that sends the response before the work that failed. A common cause is a handler that calls `res.end()` or `res.json()` and then runs a background step that throws. Move the response after the awaited work, or log the background error with its request ID.

## 135: An unhandled rejection shows up only under load. What do you check?

Look for promises that are created but not awaited, such as those inside a loop or a `Promise.all` that rejects early. Under load, more of these are in flight at the same time, so the failure appears more often. Add a `.catch` to each background promise, and run the same load in a test to confirm the fix.

## 136: A CLI prints part of its output and exits with code 0. What is wrong?

The pipeline or the async step that failed was not awaited, so the script finished before the error was seen. Await the whole pipeline and set `process.exitCode = 1` in the `catch`. Also check that the output stream's errors are handled, because a closed pipe can end the write early.

## 137: Two copies of a library each define ValidationError, and instanceof fails. Why?

Two copies of the package are loaded, each with its own class. An error from one copy is not an instance of the other copy's class, even though the name is the same. Fix the duplicate install, for example with a single version in the lockfile, or check a shared code or marker instead of `instanceof`.

## 138: How do you keep an error contract stable across package versions?

Keep the `code` values and the class names fixed once they are public. Add new codes when you need them, and mark old ones as deprecated in the docs. Treat the message text as free to change, because callers should not depend on it.

## 139: How do you wrap a callback API so its errors become typed errors?

Create a promise, call the callback API inside it, and reject with your own error type with the original error as `cause`. Callers then get the same error shape as the rest of your code.

```js
import { readFile } from "node:fs";

class ConfigReadError extends Error {
  constructor(path, options) {
    super(`Could not read config at ${path}`, options);
    this.name = "ConfigReadError";
  }
}

export function readConfig(path) {
  return new Promise((resolve, reject) => {
    readFile(path, "utf8", (err, text) => {
      if (err) return reject(new ConfigReadError(path, { cause: err }));
      resolve(text);
    });
  });
}
```

## 140: How do you undo earlier steps when a later step fails across services?

Use a compensation step for each completed action, and run them in reverse order when a later step fails. Keep each compensation idempotent, because it may run more than once after a retry. Log any compensation that fails, since the system is then in a state that needs a person to fix it.

## 141: What can a finally block not guarantee?

A `finally` block does not run when the process is killed with SIGKILL, when the machine loses power, or when `process.exit()` is called. It also does not run for work that is still waiting in another thread. Use it for cleanup inside the process, and use an external check, such as a lease with a timeout, for anything that must always happen.

## 142: Why does a CLI crash with EPIPE when its output is piped to head?

`head` closes the pipe after the first lines. The next write to `process.stdout` fails with `EPIPE`, which is emitted as an `error` event on the stream. With no listener, the error is thrown as an uncaught exception. Add a `process.stdout.on('error', ...)` handler that exits quietly when the code is `EPIPE`.

```js
process.stdout.on("error", (err) => {
  if (err.code === "EPIPE") process.exit(0);
  throw err;
});
```

## 143: How do you check that cleanup runs when a request handler throws?

Write a test that makes the dependency throw, then check that the cleanup was called. Use `t.after` for a cleanup that belongs to the test, or assert on a mock. Check the cleanup on the error path as well as the success path.

```js
import { test, mock } from "node:test";
import assert from "node:assert/strict";

async function handle(conn) {
  try {
    return await conn.query("select 1");
  } finally {
    conn.close();
  }
}

test("closes the connection when the query fails", async () => {
  const close = mock.fn();
  const conn = {
    query: async () => {
      throw new Error("query failed");
    },
    close,
  };

  await assert.rejects(handle(conn), { message: "query failed" });
  assert.strictEqual(close.mock.callCount(), 1);
});
```

## 144: What is wrong with an unawaited cleanup call inside a catch block?

If the cleanup returns a promise and nobody awaits it, its rejection is unhandled. The `catch` also finishes before the cleanup is done, so the caller may act on a half-closed resource. Await the cleanup, and wrap it in its own `try` if its failure should not replace the original error.

## 145: What happens when a Writable's final() callback gets an error?

The stream emits an `error` event, and `finish` does not fire. Code that waits for `finish` must listen for `error` too, or use `stream/promises` `finished` or `pipeline`, which reject. Without an `error` listener, the event is thrown.

```js
import { Writable } from "node:stream";

const writer = new Writable({
  write(chunk, encoding, callback) {
    callback();
  },
  final(callback) {
    callback(new Error("flush failed"));
  },
});

writer.on("error", (err) => console.log("error event:", err.message));
writer.end("data");
// error event: flush failed
```

## 146: How do you handle errors in an event-driven state machine?

Make each transition a small function that either succeeds or throws. Keep the current state in one place, and only change it after the transition works. Route unexpected events to a single error state, so the machine never ends up in a state that no transition expects.

## 147: When should you use assert for invariants in production code?

Use `node:assert` for a condition that must hold if the code is correct, such as an index being in range after a check. The `AssertionError` shows what was expected and what was seen. Don't use assertions for input from users, because that needs a normal error with a clear message.

## 148: How do you handle errors from code created with new Function or eval?

Both throw a `SyntaxError` at the point of creation for bad syntax, and the errors from the code they run show up at runtime. Wrap the call in `try` and `catch`. Avoid running untrusted strings this way at all, because the code runs with your process's full access.

```js
try {
  const fn = new Function("a", "return a +");
  fn(1);
} catch (err) {
  console.log(err.name); // SyntaxError
}
```

## 149: How do you design a parser that reports many syntax errors at once?

Keep parsing after an error where that is safe, and collect each error with its position. At the end, throw one `AggregateError` with all of them, or return a list. Callers can then show every problem in one run, which is more useful than stopping at the first mistake.

```js
function checkLines(lines) {
  const errors = [];
  lines.forEach((line, index) => {
    if (!line.includes("=")) {
      errors.push(new SyntaxError(`Line ${index + 1}: missing '='`));
    }
  });
  if (errors.length > 0) {
    throw new AggregateError(errors, `${errors.length} syntax errors found`);
  }
}
```

## 150: What should you check when reviewing a pull request that adds a try and catch around a large block?

Check what the catch handles, and whether it can hide errors it doesn't understand. Look for swallowed errors, a catch that returns a default for a real failure, and a missing rethrow. Make sure the try covers only the call that can fail, and that cleanup is in a finally or a `using` declaration.
