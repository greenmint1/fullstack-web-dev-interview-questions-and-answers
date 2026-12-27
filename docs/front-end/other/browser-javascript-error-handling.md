# Browser JavaScript Error Handling Interview Questions and Answers

_Last updated: December 6, 2026_

This file has 150 questions and answers about error handling in browser JavaScript: 50 easy, 50 moderate and 50 advanced. It targets modern browsers (Chrome, Edge, Firefox and Safari) and ES2025-era JavaScript. Where an API is new or missing in some browsers, the answer says so.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is an Error object in JavaScript?](#1-what-is-an-error-object-in-javascript)
- [2: How do you throw an error?](#2-how-do-you-throw-an-error)
- [3: What does a try/catch block do?](#3-what-does-a-trycatch-block-do)
- [4: When does the finally block run?](#4-when-does-the-finally-block-run)
- [5: What is the name property of an error?](#5-what-is-the-name-property-of-an-error)
- [6: What is the message property of an error?](#6-what-is-the-message-property-of-an-error)
- [7: What is error.stack?](#7-what-is-errorstack)
- [8: What is a ReferenceError?](#8-what-is-a-referenceerror)
- [9: What is a TypeError?](#9-what-is-a-typeerror)
- [10: What causes a RangeError?](#10-what-causes-a-rangeerror)
- [11: What causes a SyntaxError at runtime?](#11-what-causes-a-syntaxerror-at-runtime)
- [12: What is an EvalError?](#12-what-is-an-evalerror)
- [13: What is a URIError?](#13-what-is-a-urierror)
- [14: What is an AggregateError?](#14-what-is-an-aggregateerror)
- [15: What is SuppressedError?](#15-what-is-suppressederror)
- [16: What is optional catch binding?](#16-what-is-optional-catch-binding)
- [17: Does a try/catch around setTimeout catch errors in the callback?](#17-does-a-trycatch-around-settimeout-catch-errors-in-the-callback)
- [18: What is an uncaught exception in the browser?](#18-what-is-an-uncaught-exception-in-the-browser)
- [19: What does window.onerror receive?](#19-what-does-windowonerror-receive)
- [20: What does "Uncaught (in promise)" mean in the console?](#20-what-does-uncaught-in-promise-mean-in-the-console)
- [21: What is the unhandledrejection event?](#21-what-is-the-unhandledrejection-event)
- [22: What happens when you throw a string?](#22-what-happens-when-you-throw-a-string)
- [23: What is the difference between throwing an error and returning an error object?](#23-what-is-the-difference-between-throwing-an-error-and-returning-an-error-object)
- [24: How do you check the type of an error?](#24-how-do-you-check-the-type-of-an-error)
- [25: What does an async function do when it throws?](#25-what-does-an-async-function-do-when-it-throws)
- [26: What does Promise.reject do?](#26-what-does-promisereject-do)
- [27: How do you catch an error from an await?](#27-how-do-you-catch-an-error-from-an-await)
- [28: Does fetch reject when the server returns a 404?](#28-does-fetch-reject-when-the-server-returns-a-404)
- [29: What does response.ok mean?](#29-what-does-responseok-mean)
- [30: What error does fetch throw on a network failure?](#30-what-error-does-fetch-throw-on-a-network-failure)
- [31: What happens when response.json() gets an HTML page?](#31-what-happens-when-responsejson-gets-an-html-page)
- [32: How do you handle a JSON.parse error?](#32-how-do-you-handle-a-jsonparse-error)
- [33: What is a DOMException?](#33-what-is-a-domexception)
- [34: What is AbortController used for?](#34-what-is-abortcontroller-used-for)
- [35: What error does an aborted fetch throw?](#35-what-error-does-an-aborted-fetch-throw)
- [36: What is console.error used for?](#36-what-is-consoleerror-used-for)
- [37: What does console.assert do?](#37-what-does-consoleassert-do)
- [38: How do you know when an image fails to load?](#38-how-do-you-know-when-an-image-fails-to-load)
- [39: What is a Script error. message?](#39-what-is-a-script-error-message)
- [40: What is reportError()?](#40-what-is-reporterror)
- [41: What is an error boundary in React?](#41-what-is-an-error-boundary-in-react)
- [42: What does the Maximum call stack size exceeded error mean?](#42-what-does-the-maximum-call-stack-size-exceeded-error-mean)
- [43: What error does structuredClone throw for functions?](#43-what-error-does-structuredclone-throw-for-functions)
- [44: What is QuotaExceededError?](#44-what-is-quotaexceedederror)
- [45: Does an error in one event listener stop the other listeners?](#45-does-an-error-in-one-event-listener-stop-the-other-listeners)
- [46: What does Error.cause do?](#46-what-does-errorcause-do)
- [47: What does a finally block with a return do?](#47-what-does-a-finally-block-with-a-return-do)
- [48: What is a source map?](#48-what-is-a-source-map)
- [49: What is a global error handler?](#49-what-is-a-global-error-handler)
- [50: What is the difference between an error and a rejection?](#50-what-is-the-difference-between-an-error-and-a-rejection)

### Moderate Questions (51-100)

- [51: How do you create a custom error class?](#51-how-do-you-create-a-custom-error-class)
- [52: Why should a custom error set this.name?](#52-why-should-a-custom-error-set-thisname)
- [53: How do you chain errors with cause?](#53-how-do-you-chain-errors-with-cause)
- [54: How do you read error.cause safely?](#54-how-do-you-read-errorcause-safely)
- [55: Does return in finally override a return in try?](#55-does-return-in-finally-override-a-return-in-try)
- [56: What happens with try and finally but no catch?](#56-what-happens-with-try-and-finally-but-no-catch)
- [57: Why rethrow an error?](#57-why-rethrow-an-error)
- [58: What is the difference between catching and handling an error?](#58-what-is-the-difference-between-catching-and-handling-an-error)
- [59: Should every line be wrapped in try/catch?](#59-should-every-line-be-wrapped-in-trycatch)
- [60: How does Promise.all fail?](#60-how-does-promiseall-fail)
- [61: What does Promise.allSettled return?](#61-what-does-promiseallsettled-return)
- [62: When do you use Promise.any, and what does it reject with?](#62-when-do-you-use-promiseany-and-what-does-it-reject-with)
- [63: How does Promise.race handle errors?](#63-how-does-promiserace-handle-errors)
- [64: What is Promise.try?](#64-what-is-promisetry)
- [65: How is .catch different from try/catch with await?](#65-how-is-catch-different-from-trycatch-with-await)
- [66: How do you suppress the default console message for a rejection?](#66-how-do-you-suppress-the-default-console-message-for-a-rejection)
- [67: What does the rejectionhandled event mean?](#67-what-does-the-rejectionhandled-event-mean)
- [68: What is the difference between window.onerror and addEventListener('error')?](#68-what-is-the-difference-between-windowonerror-and-addeventlistenererror)
- [69: Why can the error argument be null in an error handler?](#69-why-can-the-error-argument-be-null-in-an-error-handler)
- [70: How do you catch a script that fails to load from a CDN?](#70-how-do-you-catch-a-script-that-fails-to-load-from-a-cdn)
- [71: What does the crossorigin attribute do for errors?](#71-what-does-the-crossorigin-attribute-do-for-errors)
- [72: How do you tell a network failure from a server error with fetch?](#72-how-do-you-tell-a-network-failure-from-a-server-error-with-fetch)
- [73: How do you set a timeout for fetch?](#73-how-do-you-set-a-timeout-for-fetch)
- [74: How do you tell a timeout from a user cancel?](#74-how-do-you-tell-a-timeout-from-a-user-cancel)
- [75: What does AbortSignal.any do?](#75-what-does-abortsignalany-do)
- [76: How do you retry a failed request with exponential backoff?](#76-how-do-you-retry-a-failed-request-with-exponential-backoff)
- [77: Which errors should you retry?](#77-which-errors-should-you-retry)
- [78: How do you read a Retry-After header?](#78-how-do-you-read-a-retry-after-header)
- [79: What is a client-side circuit breaker?](#79-what-is-a-client-side-circuit-breaker)
- [80: How do you show errors in the UI for data loading?](#80-how-do-you-show-errors-in-the-ui-for-data-loading)
- [81: What is the difference between a validation error and an exception?](#81-what-is-the-difference-between-a-validation-error-and-an-exception)
- [82: What is the Result pattern?](#82-what-is-the-result-pattern)
- [83: Do errors thrown in an event listener reach dispatchEvent?](#83-do-errors-thrown-in-an-event-listener-reach-dispatchevent)
- [84: Why does a try/catch around dispatchEvent not catch listener errors?](#84-why-does-a-trycatch-around-dispatchevent-not-catch-listener-errors)
- [85: How do you handle errors in a Web Worker on the main thread?](#85-how-do-you-handle-errors-in-a-web-worker-on-the-main-thread)
- [86: What is the messageerror event on a worker?](#86-what-is-the-messageerror-event-on-a-worker)
- [87: How should a worker report errors to the main thread?](#87-how-should-a-worker-report-errors-to-the-main-thread)
- [88: How do you catch errors from an iframe?](#88-how-do-you-catch-errors-from-an-iframe)
- [89: What error does postMessage throw?](#89-what-error-does-postmessage-throw)
- [90: Does a service worker install fail when a promise rejects?](#90-does-a-service-worker-install-fail-when-a-promise-rejects)
- [91: What happens when a service worker fetch handler throws?](#91-what-happens-when-a-service-worker-fetch-handler-throws)
- [92: How do you handle localStorage quota errors in practice?](#92-how-do-you-handle-localstorage-quota-errors-in-practice)
- [93: What does console.assert do, and how is it different from throw?](#93-what-does-consoleassert-do-and-how-is-it-different-from-throw)
- [94: When should you use reportError instead of throwing?](#94-when-should-you-use-reporterror-instead-of-throwing)
- [95: How do you listen for CSP violations?](#95-how-do-you-listen-for-csp-violations)
- [96: What can a React error boundary catch, and what can it not catch?](#96-what-can-a-react-error-boundary-catch-and-what-can-it-not-catch)
- [97: How do Vue and Angular handle uncaught errors?](#97-how-do-vue-and-angular-handle-uncaught-errors)
- [98: What should user-facing error messages say?](#98-what-should-user-facing-error-messages-say)
- [99: How do you safely show error text from a server?](#99-how-do-you-safely-show-error-text-from-a-server)
- [100: How do you debug a caught exception that you do not expect?](#100-how-do-you-debug-a-caught-exception-that-you-do-not-expect)

### Advanced Questions (101-150)

- [101: What does Error.captureStackTrace do, and why should you guard it?](#101-what-does-errorcapturestacktrace-do-and-why-should-you-guard-it)
- [102: What does Error.isError check, and why not use instanceof?](#102-what-does-erroriserror-check-and-why-not-use-instanceof)
- [103: How do source maps help with production stack traces?](#103-how-do-source-maps-help-with-production-stack-traces)
- [104: How should source maps be handled in production?](#104-how-should-source-maps-be-handled-in-production)
- [105: What should an error monitoring SDK send with each event?](#105-what-should-an-error-monitoring-sdk-send-with-each-event)
- [106: How do you group repeated errors into one issue?](#106-how-do-you-group-repeated-errors-into-one-issue)
- [107: Why sample error reports?](#107-why-sample-error-reports)
- [108: What is the Reporting API?](#108-what-is-the-reporting-api)
- [109: How does ReportingObserver work in the page?](#109-how-does-reportingobserver-work-in-the-page)
- [110: How do you design a client-side circuit breaker?](#110-how-do-you-design-a-client-side-circuit-breaker)
- [111: What are the risks of retrying a non-idempotent request?](#111-what-are-the-risks-of-retrying-a-non-idempotent-request)
- [112: How do you add jitter to retries and why?](#112-how-do-you-add-jitter-to-retries-and-why)
- [113: How does AbortSignal.any help with cleanup?](#113-how-does-abortsignalany-help-with-cleanup)
- [114: Why does a fetch rejection carry signal.reason?](#114-why-does-a-fetch-rejection-carry-signalreason)
- [115: What is the race between cancelling and finishing async work?](#115-what-is-the-race-between-cancelling-and-finishing-async-work)
- [116: How does explicit resource management work with using?](#116-how-does-explicit-resource-management-work-with-using)
- [117: How does await using differ from using?](#117-how-does-await-using-differ-from-using)
- [118: What is SuppressedError used for in practice?](#118-what-is-suppressederror-used-for-in-practice)
- [119: What happens to a generator when it is closed early?](#119-what-happens-to-a-generator-when-it-is-closed-early)
- [120: How do errors work in async iterators?](#120-how-do-errors-work-in-async-iterators)
- [121: How do you report an error in a ReadableStream?](#121-how-do-you-report-an-error-in-a-readablestream)
- [122: How do errors move through pipeTo?](#122-how-do-errors-move-through-pipeto)
- [123: What is a stack overflow, and how does Firefox report it?](#123-what-is-a-stack-overflow-and-how-does-firefox-report-it)
- [124: Can you catch an out-of-memory failure in JavaScript?](#124-can-you-catch-an-out-of-memory-failure-in-javascript)
- [125: What is the cost of creating errors and throwing them?](#125-what-is-the-cost-of-creating-errors-and-throwing-them)
- [126: What is Error.stackTraceLimit?](#126-what-is-errorstacktracelimit)
- [127: When does unhandledrejection fire, and why can it be late?](#127-when-does-unhandledrejection-fire-and-why-can-it-be-late)
- [128: Why can a global error handler miss some errors?](#128-why-can-a-global-error-handler-miss-some-errors)
- [129: What happens when a service worker fetch handler fails?](#129-what-happens-when-a-service-worker-fetch-handler-fails)
- [130: How do you handle a failed dynamic import?](#130-how-do-you-handle-a-failed-dynamic-import)
- [131: How do you deal with a flood of "Script error." reports?](#131-how-do-you-deal-with-a-flood-of-script-error-reports)
- [132: How do you handle errors from a response body that fails after headers arrive?](#132-how-do-you-handle-errors-from-a-response-body-that-fails-after-headers-arrive)
- [133: How do you test error paths in browser code?](#133-how-do-you-test-error-paths-in-browser-code)
- [134: How do you test unhandled rejections?](#134-how-do-you-test-unhandled-rejections)
- [135: How do you avoid leaking details through error messages?](#135-how-do-you-avoid-leaking-details-through-error-messages)
- [136: How do you keep old async responses from overwriting new data?](#136-how-do-you-keep-old-async-responses-from-overwriting-new-data)
- [137: How do you roll back optimistic updates after an error?](#137-how-do-you-roll-back-optimistic-updates-after-an-error)
- [138: How do IndexedDB request errors work?](#138-how-do-indexeddb-request-errors-work)
- [139: What happens if a Promise executor throws?](#139-what-happens-if-a-promise-executor-throws)
- [140: What happens if a then getter throws?](#140-what-happens-if-a-then-getter-throws)
- [141: Why do errors from iframes fail instanceof checks?](#141-why-do-errors-from-iframes-fail-instanceof-checks)
- [142: How do errors in finally blocks of async functions behave?](#142-how-do-errors-in-finally-blocks-of-async-functions-behave)
- [143: How do you design error codes for a client and server?](#143-how-do-you-design-error-codes-for-a-client-and-server)
- [144: How do you handle hydration errors in server-rendered apps?](#144-how-do-you-handle-hydration-errors-in-server-rendered-apps)
- [145: How do you degrade gracefully when a feature fails?](#145-how-do-you-degrade-gracefully-when-a-feature-fails)
- [146: How do you handle an error that happens after a navigation?](#146-how-do-you-handle-an-error-that-happens-after-a-navigation)
- [147: How do you diagnose a blank page after a deploy?](#147-how-do-you-diagnose-a-blank-page-after-a-deploy)
- [148: How do you handle errors in the global error event from a third-party script?](#148-how-do-you-handle-errors-in-the-global-error-event-from-a-third-party-script)
- [149: How do you investigate a spike of TypeError reports after a release?](#149-how-do-you-investigate-a-spike-of-typeerror-reports-after-a-release)
- [150: How would you design error handling for a complex single page app?](#150-how-would-you-design-error-handling-for-a-complex-single-page-app)

---

# Easy Questions (1-50)

## 1: What is an Error object in JavaScript?

An Error object is a built-in object that describes something that went wrong. It has a message, a name and a stack. You create one with `new Error(message)`, and you throw it with the `throw` keyword. Errors are regular objects, so you can add your own properties to them.

## 2: How do you throw an error?

Use the `throw` statement followed by an Error object. Execution stops at the throw point and moves to the nearest matching `catch`. If nothing catches it, the error is uncaught and the browser reports it in the console.

```js
function divide(a, b) {
  if (b === 0) {
    throw new Error("Cannot divide by zero");
  }
  return a / b;
}
```

## 3: What does a try/catch block do?

The `try` block runs code that might fail. If anything in it throws, control jumps to the `catch` block, and the catch receives the thrown value. If the try block finishes without an error, the catch block is skipped.

```js
try {
  const data = JSON.parse(text);
  console.log(data);
} catch (error) {
  console.error("Invalid JSON", error);
}
```

## 4: When does the finally block run?

The `finally` block runs after the try block, and after the catch block if there is one. It runs when the try block returns, throws, or finishes normally. Use it for cleanup, such as hiding a loading spinner.

## 5: What is the name property of an error?

The `name` property is a short string that says what kind of error it is, such as `'TypeError'` or `'RangeError'`. For a plain `new Error()`, the name is `'Error'`. Code often checks `error.name` to decide how to handle a failure.

## 6: What is the message property of an error?

The `message` property is the text that describes the problem. It is meant for developers reading logs. Do not show it to end users as is, because it can be technical or reveal internal details. Also, message text can change between browser versions, so do not match on it in code.

## 7: What is error.stack?

The `stack` property is a string that lists the function calls active when the error was created, with file names and line numbers. It is not part of the standard, but all major browsers support it. The exact format differs between browsers, so parse it with care.

## 8: What is a ReferenceError?

A ReferenceError happens when code uses a variable that does not exist in the current scope, or reads a `let` or `const` variable before it is initialized.

```js
console.log(total); // ReferenceError: total is not defined
```

## 9: What is a TypeError?

A TypeError happens when a value is not the type that an operation needs. Common cases are reading a property of `null` or `undefined`, and calling something that is not a function.

```js
const user = null;
console.log(user.name); // TypeError: Cannot read properties of null
```

## 10: What causes a RangeError?

A RangeError happens when a value is outside the allowed range. Examples are a negative array length, a `toFixed` digit count above 100, and a call stack that grows too deep.

```js
new Array(-1); // RangeError: Invalid array length
(1).toFixed(101); // RangeError
```

## 11: What causes a SyntaxError at runtime?

A SyntaxError from the parser happens when the code text is invalid, and the script does not run at all. At runtime, a SyntaxError is also thrown by functions that parse text, such as `JSON.parse` and `new Function`. For example, `JSON.parse('{bad')` throws a SyntaxError that you can catch.

## 12: What is an EvalError?

An EvalError was meant for problems with the global `eval` function. Modern engines do not throw it, so you will almost never see one. It exists for compatibility, and you should not rely on it in new code.

## 13: What is a URIError?

A URIError happens when a URI encoding or decoding function gets malformed input. The usual case is `decodeURIComponent` with a bad percent sequence.

```js
decodeURIComponent("%E0%A4%A"); // URIError: URI malformed
```

## 14: What is an AggregateError?

An AggregateError holds several errors in one object. It is the error that `Promise.any` rejects with when every promise rejects. The individual errors are in its `errors` array.

```js
try {
  await Promise.any([
    Promise.reject(new Error("a")),
    Promise.reject(new Error("b")),
  ]);
} catch (error) {
  console.log(error.name); // 'AggregateError'
  console.log(error.errors.length); // 2
}
```

## 15: What is SuppressedError?

SuppressedError is part of explicit resource management. It appears when a `using` resource throws during cleanup while another error is already pending. It keeps both errors: the new one in `error` and the earlier one in `suppressed`. Support is recent, so check the compatibility table before you use it.

## 16: What is optional catch binding?

You can write `catch {` without a variable name when you do not need the error. This is useful when you only care that something failed, such as a fallback for `JSON.parse`. It has been supported in all modern browsers since 2019.

```js
try {
  return JSON.parse(raw);
} catch {
  return null;
}
```

## 17: Does a try/catch around setTimeout catch errors in the callback?

No. The callback runs later, after the try block has already finished. An error thrown in the callback is uncaught. To handle it, put the try/catch inside the callback itself.

```js
setTimeout(() => {
  try {
    riskyWork();
  } catch (error) {
    console.error(error);
  }
}, 1000);
```

## 18: What is an uncaught exception in the browser?

An uncaught exception is an error that no try/catch or promise handler caught. The browser prints it in the console as `Uncaught Error: ...`. It also fires an `error` event on the window, which you can listen for to log it.

## 19: What does window.onerror receive?

It is called with five arguments: the message, the script URL, the line number, the column number and the Error object. The Error object can be `null` for some errors, so check for it before you read its properties.

## 20: What does "Uncaught (in promise)" mean in the console?

It means a Promise was rejected and no `catch` handler or `await` try/catch dealt with the rejection. The reason for the rejection is printed after the message. The fix is to add a `.catch()` to the chain, or to wrap the `await` in a try/catch.

## 21: What is the unhandledrejection event?

It is an event that fires on `window` when a promise is rejected and no handler is attached by the time the microtask queue is empty. The rejection reason is in `event.reason`. You can use it to log rejections that you missed.

```js
window.addEventListener("unhandledrejection", (event) => {
  console.error("Unhandled rejection:", event.reason);
});
```

## 22: What happens when you throw a string?

JavaScript lets you throw any value, so `throw 'oops'` works. The catch block then gets the string. A string or object has no stack trace, and many tools expect an Error object. Always throw an Error object.

## 23: What is the difference between throwing an error and returning an error object?

A throw stops the normal flow and jumps to a catch, so callers cannot ignore it by accident. A returned error object is just a value, and the caller must check it. Use throw for unexpected problems, and return values only when failure is a normal result.

## 24: How do you check the type of an error?

Use `instanceof` with the error class, such as `error instanceof TypeError`. This works for errors from the same window. Errors from another iframe or worker belong to a different realm, so `instanceof` can fail there. Checking `error.name` is a common workaround.

## 25: What does an async function do when it throws?

An async function never throws to its caller directly. If the body throws, the function returns a promise that rejects with that error. The caller handles it with `await` inside a try/catch, or with `.catch()`.

```js
async function load() {
  throw new Error("failed");
}

load().catch((error) => console.error(error.message));
```

## 26: What does Promise.reject do?

`Promise.reject(reason)` returns a promise that is already rejected with the given reason. It is useful in tests and in code that must return a promise on an error path. If nothing handles that promise, it shows up as an unhandled rejection.

## 27: How do you catch an error from an await?

Wrap the await in a try/catch. The rejection of the awaited promise becomes a thrown error at the await line. This makes async code read like sync code.

```js
async function getUser(id) {
  try {
    const response = await fetch(`/api/users/${id}`);
    return await response.json();
  } catch (error) {
    console.error("Could not load user", error);
    return null;
  }
}
```

## 28: Does fetch reject when the server returns a 404?

No. `fetch` only rejects on network failures or when the request is aborted. A 404 or 500 response resolves normally, and you must check `response.ok` or `response.status` yourself.

## 29: What does response.ok mean?

`response.ok` is `true` when the HTTP status is in the 200 to 299 range. It is `false` for every other status, including redirects that were not followed.

```js
const response = await fetch("/api/items");
if (!response.ok) {
  throw new Error(`Request failed with status ${response.status}`);
}
```

## 30: What error does fetch throw on a network failure?

It throws a TypeError. The message text differs by browser, for example "Failed to fetch" in Chrome and "NetworkError when attempting to fetch resource" in Firefox. Do not match on the text. Check that the error is a TypeError, and treat it as a connection problem.

## 31: What happens when response.json() gets an HTML page?

`response.json()` rejects with a SyntaxError, because the body is not valid JSON. This often happens when a proxy or login page returns HTML. Check the `Content-Type` header, or catch the SyntaxError and show a generic message.

## 32: How do you handle a JSON.parse error?

Wrap `JSON.parse` in a try/catch. It throws a SyntaxError for invalid input. Return a default value or show an error message, depending on whether the data is required.

## 33: What is a DOMException?

A DOMException is an error that browser APIs throw, such as `fetch` aborts or `localStorage` quota problems. It has a `name` property, such as `'AbortError'` or `'QuotaExceededError'`, and a message. Checking the `name` is the simplest way to tell them apart.

## 34: What is AbortController used for?

An AbortController cancels async work such as a fetch. You call `controller.abort()`, and the signal sent to `fetch` makes the request reject. Pass `controller.signal` in the options object.

```js
const controller = new AbortController();
const response = await fetch("/api/search", { signal: controller.signal });
```

## 35: What error does an aborted fetch throw?

It rejects with a DOMException whose `name` is `'AbortError'`. Check for this name so you can ignore cancellations, which are normal. Other errors should still be shown or logged.

```js
try {
  await fetch(url, { signal });
} catch (error) {
  if (error.name === "AbortError") return;
  throw error;
}
```

## 36: What is console.error used for?

`console.error` writes an error message to the console, usually in red. It does not stop the program or throw. Use it to record problems you handled, or to report something unexpected that you do not want to throw.

## 37: What does console.assert do?

`console.assert(condition, message)` prints the message when the condition is false. It does not throw, and the code keeps running. It is useful for checks during development.

```js
console.assert(items.length > 0, "items should not be empty");
```

## 38: How do you know when an image fails to load?

Set an `onerror` handler on the img element, or add an `error` event listener. The image `error` event does not bubble, so you cannot listen for it on a parent element in the normal way. Use the capture phase on window or the element itself.

```js
const img = document.querySelector("img.avatar");
img.addEventListener("error", () => {
  img.src = "/images/default-avatar.png";
});
```

## 39: What is a Script error. message?

It is a generic message that browsers show when a cross-origin script throws an error and the page cannot read the details. The browser hides the message, file name and line for security. Adding the `crossorigin` attribute and proper CORS headers lets you see the details.

## 40: What is reportError()?

`reportError(error)` is a global function that reports an error as if it were uncaught. It fires an `error` event on window and prints the error to the console, but it does not stop the current code. Use it when you catch an error that you cannot handle, but still want it reported.

```js
try {
  startFeature();
} catch (error) {
  reportError(error);
}
```

## 41: What is an error boundary in React?

An error boundary is a component that catches render errors in its child components and shows a fallback UI instead of a blank page. In React, it is a class component with `componentDidCatch` or `static getDerivedStateFromError`. Function components cannot be error boundaries yet, so people usually use a library such as `react-error-boundary`.

## 42: What does the Maximum call stack size exceeded error mean?

It is a RangeError that happens when recursion goes too deep, so the call stack runs out of space. It usually means a function calls itself without a proper stop condition, or the recursion is simply too deep for the input. Fix the base case, or change the recursion into a loop.

```js
function sumTo(n) {
  let total = 0;
  for (let i = 1; i <= n; i++) total += i; // no recursion, so no stack growth
  return total;
}
```

## 43: What error does structuredClone throw for functions?

It throws a DOMException named `DataCloneError`. The clone algorithm cannot copy functions, DOM nodes or some other objects. Remove the function from the object before you clone it.

```js
structuredClone({ run() {} }); // DataCloneError
```

## 44: What is QuotaExceededError?

It is a DOMException that `localStorage.setItem` throws when the storage space for the site is full. Catch it, and tell the user the data was not saved. You can also remove old keys and try again.

```js
try {
  localStorage.setItem("draft", text);
} catch (error) {
  if (error.name === "QuotaExceededError") {
    console.warn("Storage is full");
  }
}
```

## 45: Does an error in one event listener stop the other listeners?

No. The browser calls each listener in turn, and an exception in one listener is reported as an uncaught error. The other listeners still run. The error does not reach the code that called `dispatchEvent`.

## 46: What does Error.cause do?

`cause` is an optional property that lets you attach the lower level error that caused the current error. You pass it in the options object as the second argument. It is standard in ES2022.

```js
try {
  await fetch("/api/orders");
} catch (error) {
  throw new Error("Could not load orders", { cause: error });
}
```

## 47: What does a finally block with a return do?

A `return` inside `finally` replaces whatever the try or catch did. If the try block returned a value or threw an error, the `finally` return wins and the error is lost. Avoid it, because it hides failures.

## 48: What is a source map?

A source map is a file that links minified or bundled code back to the original source. It lets error stack traces show the real file names and lines. Browsers read it from the `//# sourceMappingURL` comment at the end of the bundled file.

## 49: What is a global error handler?

It is a listener on `window` for the `error` event, or a handler for `unhandledrejection`. It catches the errors that were not caught elsewhere. Use it for logging, not for hiding bugs, because the page may be in a bad state after an uncaught error.

## 50: What is the difference between an error and a rejection?

An error is a thrown exception. A rejection is a promise that failed. In async code, a thrown error inside an async function becomes a rejection. Both can be handled with try/catch or `.catch()`, but unhandled rejections and uncaught errors are reported through different events.

# Moderate Questions (51-100)

## 51: How do you create a custom error class?

Extend the built-in Error class and call `super` with the message. Set `this.name` so logs show your class name. Pass `options` through to `super` if you want to support `cause`.

```js
class ValidationError extends Error {
  constructor(message, options) {
    super(message, options);
    this.name = "ValidationError";
  }
}

throw new ValidationError("Email is required");
```

## 52: Why should a custom error set this.name?

Without it, `name` is inherited as `'Error'`, so the console and logs show a generic name. Setting it makes errors easy to filter, and makes `error.name` checks work. Some teams use a constant in each class, but the assignment in the constructor is the common pattern.

## 53: How do you chain errors with cause?

Catch the low level error, then throw a new error with the original as `cause`. This keeps the first error's details and adds context for the caller. The stack of the cause is still available through `error.cause`.

```js
async function loadProfile(id) {
  try {
    const res = await fetch(`/api/profile/${id}`);
    return await res.json();
  } catch (error) {
    throw new Error(`Could not load profile ${id}`, { cause: error });
  }
}
```

## 54: How do you read error.cause safely?

`cause` is `undefined` when it was not set, so you can read it without a check. Walk the chain with a loop if you need every level. Stop when `cause` is missing, and guard against cycles if the chain comes from unknown code.

```js
function rootCause(error) {
  let current = error;
  while (current.cause) current = current.cause;
  return current;
}
```

## 55: Does return in finally override a return in try?

Yes. The `finally` block runs before the function returns, and a `return` in it replaces the earlier result.

```js
function test() {
  try {
    return "try";
  } finally {
    return "finally";
  }
}
test(); // 'finally'
```

## 56: What happens with try and finally but no catch?

The error is not caught, so it keeps going up the call stack after the finally block runs. This is useful when you only need cleanup, such as closing a file handle or resetting UI state. The error is still reported as uncaught.

## 57: Why rethrow an error?

A catch block can handle part of the problem, for example by adding context or logging, and then rethrow for the caller to decide what to do. Rethrow the same error object, or wrap it with `cause`. Do not swallow errors you cannot handle.

```js
try {
  await saveDraft(text);
} catch (error) {
  console.warn("Draft save failed", error);
  throw error;
}
```

## 58: What is the difference between catching and handling an error?

Catching is the syntax that stops the error from moving up. Handling is what you do next, such as showing a message, retrying, or logging. A catch that only logs and returns nothing can hide bugs, so decide what the caller should see.

## 59: Should every line be wrapped in try/catch?

No. Wrap the places where you know something can fail, such as network calls, parsing, and storage access. Wrapping every line makes code hard to read and tends to hide bugs. Let programmer errors reach the global handler.

## 60: How does Promise.all fail?

`Promise.all` rejects as soon as one of the promises rejects, with that first reason. The other promises keep running, and their results or errors are ignored. If you need all results, including the failed ones, use `Promise.allSettled`.

## 61: What does Promise.allSettled return?

It waits for every promise, then resolves with an array of result objects. Each object has a `status` of `'fulfilled'` with a `value`, or `'rejected'` with a `reason`. It never rejects itself.

```js
const results = await Promise.allSettled([loadUser(), loadPosts()]);
const failed = results.filter((r) => r.status === "rejected");
```

## 62: When do you use Promise.any, and what does it reject with?

Use `Promise.any` when you need the first success, such as trying several mirror servers. It resolves with the first fulfilled value. If all promises reject, it rejects with an AggregateError whose `errors` array lists every reason.

## 63: How does Promise.race handle errors?

`Promise.race` settles with whichever promise settles first, and that includes a rejection. A fast failure wins over a slow success. Use it for timeouts, but remember that the losing promises are not cancelled.

## 64: What is Promise.try?

`Promise.try(fn, ...args)` calls `fn` and returns a promise for its result. If `fn` throws synchronously, the promise rejects instead of the error escaping. It is useful when a function might throw or return a promise, and you want one error path. Baseline support arrived in early 2025, so check the compatibility table for older browsers.

```js
const data = await Promise.try(() => JSON.parse(text));
```

## 65: How is .catch different from try/catch with await?

Both handle rejections. The `.catch()` form attaches to a single promise chain and returns a new promise. The try/catch form reads like sync code and also catches sync errors that happen before the first await. Pick the one that keeps the code easiest to read in that function.

## 66: How do you suppress the default console message for a rejection?

Call `event.preventDefault()` inside the `unhandledrejection` listener. This stops the browser from printing the "Uncaught (in promise)" message. Only do this after you have logged or reported the reason yourself.

```js
window.addEventListener("unhandledrejection", (event) => {
  reportToService(event.reason);
  event.preventDefault();
});
```

## 67: What does the rejectionhandled event mean?

It fires on window when a promise that was rejected, and already reported as unhandled, gets a handler later. The earlier report was a false alarm in that case. You can use it to remove a warning you showed to the user.

## 68: What is the difference between window.onerror and addEventListener('error')?

Both receive uncaught errors on window. `window.onerror` is a single slot, so assigning it again replaces the old handler. `addEventListener` lets many listeners run, and it also receives resource load errors when you use the capture phase. Prefer `addEventListener`.

## 69: Why can the error argument be null in an error handler?

Some errors have no Error object, for example a cross-origin script error or a resource load failure. In those cases `event.error` or the fifth argument of `onerror` is `null`. Read `event.message` and `event.filename` as a fallback.

## 70: How do you catch a script that fails to load from a CDN?

Add an `error` listener on the script element, or use `window` in the capture phase. A script load failure does not throw, and it fires an `error` event on the element. Log the URL, then load a local fallback if one exists.

```js
const script = document.createElement("script");
script.src = "https://cdn.example.com/lib.js";
script.onerror = () => {
  console.error("CDN script failed", script.src);
};
document.head.append(script);
```

## 71: What does the crossorigin attribute do for errors?

It asks the browser to fetch the script in CORS mode, so the error details can be read. Without it, the browser hides the details and reports `Script error.`. The server must also send an `Access-Control-Allow-Origin` header that matches your page.

```html
<script src="https://cdn.example.com/lib.js" crossorigin="anonymous"></script>
```

## 72: How do you tell a network failure from a server error with fetch?

A network failure rejects with a TypeError, so the `await fetch()` line throws. A server error resolves with a response where `response.ok` is `false`. Handle both paths, because retry rules and user messages are often different.

## 73: How do you set a timeout for fetch?

Use `AbortSignal.timeout(ms)`. It returns a signal that aborts after the given time, and the fetch rejects with a DOMException named `TimeoutError`. This is simpler than setting up a timer and calling `abort()` yourself.

```js
const response = await fetch("/api/report", {
  signal: AbortSignal.timeout(5000),
});
```

## 74: How do you tell a timeout from a user cancel?

Check `error.name`. A timeout from `AbortSignal.timeout` has the name `'TimeoutError'`, and a cancel from `controller.abort()` has the name `'AbortError'`. Show a "try again" message for timeouts, and do nothing for user cancels.

## 75: What does AbortSignal.any do?

`AbortSignal.any(signals)` returns a signal that aborts when any of the input signals aborts. It is useful when a request should stop for a user cancel or a timeout, whichever comes first.

```js
const signal = AbortSignal.any([
  userController.signal,
  AbortSignal.timeout(8000),
]);
await fetch("/api/search", { signal });
```

## 76: How do you retry a failed request with exponential backoff?

Retry in a loop, and wait longer after each failure. Double the delay each time and add a random jitter so many clients do not retry at the same moment. Stop after a fixed number of attempts.

```js
async function fetchWithRetry(url, attempts = 4) {
  for (let i = 0; i < attempts; i++) {
    try {
      const res = await fetch(url);
      if (res.status >= 500 || res.status === 429)
        throw new Error(`HTTP ${res.status}`);
      return res;
    } catch (error) {
      if (i === attempts - 1) throw error;
      const delay = 2 ** i * 500 + Math.random() * 200;
      await new Promise((resolve) => setTimeout(resolve, delay));
    }
  }
}
```

## 77: Which errors should you retry?

Retry errors that may pass on their own: network failures, timeouts, 429 Too Many Requests, and 5xx server errors. Do not retry 4xx errors such as 400 or 403, because the same request will fail again. Retrying a POST can duplicate work, so only do it when the server supports idempotency keys.

## 78: How do you read a Retry-After header?

When the server sends `Retry-After` with a 429 or 503, wait at least that long before the next attempt. The value is either a number of seconds or an HTTP date. Use it in place of your own backoff delay.

```js
const retryAfter = Number(response.headers.get("Retry-After"));
const waitMs = Number.isNaN(retryAfter) ? 1000 : retryAfter * 1000;
```

## 79: What is a client-side circuit breaker?

It is a small object that stops calling a failing service for a while. After a set number of failures, it opens and returns an error right away. After a cool-down period, it lets one request through to test the service. This protects the server and makes the UI fail fast.

## 80: How do you show errors in the UI for data loading?

Keep three states for each data view: loading, error, and success. In the error state, show a short message and a retry button. Keep the old data on screen if you have it, so the page does not go blank after a failed refresh.

## 81: What is the difference between a validation error and an exception?

A validation error is an expected result, such as an empty form field or a bad email address. You show it next to the field, and the code keeps running. An exception means something unexpected happened, such as a bug or a broken API response. Keep these separate so user input problems do not show up as crashes.

## 82: What is the Result pattern?

The Result pattern returns an object that says success or failure, instead of throwing. For example, `{ ok: true, value }` or `{ ok: false, error }`. The caller must check the flag, which makes failure paths visible. It works well for expected failures, but it is not a standard API.

```js
function parseAge(text) {
  const age = Number(text);
  if (!Number.isInteger(age) || age < 0) {
    return { ok: false, error: "Age must be a whole number" };
  }
  return { ok: true, value: age };
}
```

## 83: Do errors thrown in an event listener reach dispatchEvent?

No. When a listener throws, the browser reports the error as uncaught. The code that called `dispatchEvent` gets a `true` or `false` result, and it does not see the exception. To handle it, add a try/catch in the listener.

## 84: Why does a try/catch around dispatchEvent not catch listener errors?

Because `dispatchEvent` runs each listener on its own, outside the calling code's stack. The exception stops at the listener boundary and goes to the global error handler. Put the try/catch inside the listener, or listen for the `error` event on window.

## 85: How do you handle errors in a Web Worker on the main thread?

Set `worker.onerror` or add an `error` listener. It fires when an uncaught error happens inside the worker, and the event has `message`, `filename` and `lineno`. Call `event.preventDefault()` if you handle it, so the error is not also reported on the main page.

```js
const worker = new Worker("/workers/parser.js");
worker.addEventListener("error", (event) => {
  event.preventDefault();
  console.error("Worker failed", event.message);
});
```

## 86: What is the messageerror event on a worker?

`messageerror` fires when a message arrives but cannot be turned back into a JavaScript value. This happens when the data cannot be deserialized. It is not the same as an error thrown by worker code, so listen for it separately.

## 87: How should a worker report errors to the main thread?

Catch errors inside the worker and post a plain object with a `type` and a `message` field. Do not post Error objects with custom properties, because only the standard fields survive the structured clone. The main thread then decides how to log or show the failure.

```js
// worker.js
self.onmessage = (event) => {
  try {
    self.postMessage({ type: "result", value: parse(event.data) });
  } catch (error) {
    self.postMessage({ type: "error", message: error.message });
  }
};
```

## 88: How do you catch errors from an iframe?

Errors in an iframe are reported to the iframe's own window, not the parent. If the iframe is the same origin, you can add an `error` listener to `iframe.contentWindow`. For a cross-origin iframe, you cannot read its errors, so use `postMessage` for the frame to report them.

## 89: What error does postMessage throw?

When the message contains something that cannot be cloned, such as a function, `postMessage` throws a DOMException named `DataCloneError`. Send plain data only. Check the message object before you send it.

## 90: Does a service worker install fail when a promise rejects?

Yes. In the `install` event, `event.waitUntil(promise)` keeps the install going until the promise settles. If the promise rejects, the install fails, and the old worker stays active. Keep the work in `waitUntil` small and handle the errors you expect.

```js
self.addEventListener("install", (event) => {
  event.waitUntil(
    caches.open("static-v1").then((cache) => cache.addAll(["/index.html"])),
  );
});
```

## 91: What happens when a service worker fetch handler throws?

If the handler throws or the promise passed to `respondWith` rejects, the browser treats it as a network error. The page sees a failed fetch, not your app's error. Return a fallback response, such as a cached page or a 503, to give a clean result.

## 92: How do you handle localStorage quota errors in practice?

Wrap `setItem` in a try/catch and check for `QuotaExceededError`. When the quota is full, remove the oldest or least important keys, then retry once. If that fails, tell the user and keep the data in memory.

## 93: What does console.assert do, and how is it different from throw?

`console.assert` prints a message when a condition is false, and the code keeps running. `throw` stops the code and jumps to a handler. Use assert for checks you want to see during development, and throw when the code cannot continue safely.

## 94: When should you use reportError instead of throwing?

Use `reportError` when the current code must keep running, such as inside a loop or a callback that handles many items. It sends the error to the global error handler and the console. Throwing would stop the whole loop.

## 95: How do you listen for CSP violations?

Listen for the `securitypolicyviolation` event on `document`. The event has fields such as `violatedDirective`, `blockedURI` and `sourceFile`. Use it to log blocked scripts or styles, and then fix the policy or the code that broke it.

```js
document.addEventListener("securitypolicyviolation", (event) => {
  console.warn("CSP blocked", event.violatedDirective, event.blockedURI);
});
```

## 96: What can a React error boundary catch, and what can it not catch?

It catches errors thrown while rendering, in lifecycle methods, and in constructors of its child components. It does not catch errors in event handlers, timers, promises, or code that runs after rendering. Handle those with try/catch and set an error state that the component can render.

## 97: How do Vue and Angular handle uncaught errors?

Vue lets you set `app.config.errorHandler(err, instance, info)` for errors in components and watchers. Angular uses an `ErrorHandler` class that you can replace by providing your own in the root injector. Both give you one place to log, and both still need local handling for user-facing messages.

## 98: What should user-facing error messages say?

Say what happened in plain words and what the user can do next, such as "We could not save your changes. Try again." Do not show stack traces, status codes or internal names. Keep the technical details in the logs with a request ID the user can quote to support.

## 99: How do you safely show error text from a server?

Treat it as plain text. Use `textContent` or a framework's text binding, not `innerHTML`. Otherwise a message that contains HTML or script can cause a cross-site scripting bug.

```js
const message = document.querySelector("#status");
message.textContent = body.error; // not innerHTML
```

## 100: How do you debug a caught exception that you do not expect?

Open DevTools, go to the Sources panel, and turn on "Pause on caught exceptions". The debugger then stops at the throw line, even when a try/catch handles it. Compare the call stack with what the catch block expects, and check the thrown value. Turn the option off afterward, because it can be noisy.

# Advanced Questions (101-150)

## 101: What does Error.captureStackTrace do, and why should you guard it?

`Error.captureStackTrace(object, constructorOpt)` started as a V8 feature that attaches a `stack` property to any object. It is used in custom error classes to hide the constructor frames from the stack. It is not part of the ECMAScript standard: Safari added it in 17.2 and Firefox only in 138, so older browsers lack it. Guard the call and let the default stack be used when it is missing.

```js
class HttpError extends Error {
  constructor(status, message) {
    super(message);
    this.name = "HttpError";
    this.status = status;
    if (Error.captureStackTrace) {
      Error.captureStackTrace(this, HttpError);
    }
  }
}
```

## 102: What does Error.isError check, and why not use instanceof?

`Error.isError(value)` returns `true` when the value is a real Error object, meaning it was created by an Error constructor or a subclass. It works across realms, such as iframes and workers, where `instanceof` fails. It also avoids false positives from plain objects that have `name` and `message` fields. Browser support is recent, and MDN marks it as not Baseline, so check the table before you rely on it.

```js
Error.isError(new TypeError("x")); // true
Error.isError({ name: "TypeError", message: "x" }); // false
```

## 103: How do source maps help with production stack traces?

The minified stack trace points to line and column numbers in a single bundled file. The source map translates those positions to the original file and line. Error tools use the map to show readable traces, but the map must match the exact build that produced the error.

## 104: How should source maps be handled in production?

Generate them at build time and upload them privately to your error tool, such as Sentry or a similar service. Do not publish them on the public site unless you accept that users can read your source. Tag each upload with the same release ID your app sends with each error, so the right map is used.

## 105: What should an error monitoring SDK send with each event?

Send the error name, message, stack, release version, environment, URL path, and browser details. Add a short list of breadcrumbs, such as recent clicks and requests, to show what happened first. Do not send passwords, tokens, form values, or full query strings with personal data. Strip or hash user identifiers unless you have a legal basis to store them.

## 106: How do you group repeated errors into one issue?

Monitoring tools build a fingerprint from the error type, the top stack frames, and the message template. Messages that include IDs or timestamps should be normalized first, so the same bug does not split into thousands of issues. You can also add a custom fingerprint in the SDK when the default grouping is wrong.

## 107: Why sample error reports?

A bug in a loop can send millions of identical events, which costs money and hides other problems. Sampling sends only a share of events, but you should always send the first events for each new issue. Use a higher rate for rare errors and a lower rate for noisy ones.

## 108: What is the Reporting API?

The Reporting API lets the browser send reports about problems, such as deprecations, interventions, and CSP violations, to a URL you choose. The server defines endpoints with the `Reporting-Endpoints` response header. The browser then sends reports in the background, even when the page code cannot run.

```http
Reporting-Endpoints: csp="https://reports.example.com/csp"
Content-Security-Policy: default-src 'self'; report-to csp
```

## 109: How does ReportingObserver work in the page?

`ReportingObserver` lets page code read the reports that the browser creates. Create it with a callback and a list of `types`, such as `'deprecation'`, and call `observe()`. Set `buffered: true` to receive reports that were made before the observer was created.

```js
const observer = new ReportingObserver(
  (reports) => {
    for (const report of reports) {
      console.warn(report.type, report.body);
    }
  },
  { types: ["deprecation"], buffered: true },
);
observer.observe();
```

## 110: How do you design a client-side circuit breaker?

Track failures in a window of time. When failures pass a threshold, move to the open state and fail calls right away with a clear error. After a cool-down, allow one probe request. Close the circuit after the probe succeeds, and open it again if the probe fails. Keep the state per endpoint, not global, so one bad route does not block the rest of the app.

## 111: What are the risks of retrying a non-idempotent request?

A retry can run the same action twice, such as charging a card or creating an order. The first request may have succeeded even though the client got a timeout. Use an idempotency key that the server stores, and only retry when the server confirms that the key is supported.

## 112: How do you add jitter to retries and why?

Jitter means adding a random amount to each delay. Without it, many clients that failed together retry together, which can overload the server again. A common approach is "full jitter", where the delay is a random number between zero and the exponential backoff value.

## 113: How does AbortSignal.any help with cleanup?

Combining a user cancel signal with a timeout signal means one request can stop for either reason. The fetch rejects with the reason from the signal that aborted first. Check `signal.reason` to decide if the failure is a timeout, a navigation, or a cancel.

## 114: Why does a fetch rejection carry signal.reason?

When you call `controller.abort(reason)`, the reason is passed to the fetch as the rejection value. This lets the caller tell a timeout from a user cancel without guessing. If you do not pass a reason, the browser uses a default `AbortError` DOMException.

```js
const controller = new AbortController();
controller.abort(new Error("User left the page"));
```

## 115: What is the race between cancelling and finishing async work?

A request can finish just before `abort()` runs, so the response arrives after you decided to ignore it. The code that handles the response must check whether the signal was aborted, or whether the request is still the latest one. Otherwise an old response can overwrite newer data.

## 116: How does explicit resource management work with using?

A `using` declaration binds a value that has a `[Symbol.dispose]()` method. When the block ends, even because of an error, the browser calls that method in reverse order. This gives deterministic cleanup for things like locks or temporary handles. Browser support is recent, so check the compatibility table before relying on it. The engine must also provide `Symbol.dispose`, which may need a polyfill in older environments.

```js
class Lock {
  constructor(name) {
    this.name = name;
    console.log("lock", name);
  }
  [Symbol.dispose]() {
    console.log("unlock", this.name);
  }
}

function work() {
  using lock = new Lock("db");
  throw new Error("failed inside");
} // unlock runs even though work() threw
```

## 117: How does await using differ from using?

`await using` works with `[Symbol.asyncDispose]()`, which can return a promise. The block waits for that cleanup before it continues or throws. Use it for async resources, such as a database connection or a stream that needs a flush.

## 118: What is SuppressedError used for in practice?

It appears when a disposal method throws while the block was already throwing. The new error becomes the `error` property, and the original error is kept in `suppressed`. Without it, the first error would be lost. Read both when you log the failure, because the disposal error is often the real cause.

## 119: What happens to a generator when it is closed early?

When a `for...of` loop breaks early, the iterator's `return()` method is called. A generator runs its `finally` blocks at that point, so cleanup happens. If you call `gen.throw(error)`, the error is thrown at the paused `yield`, and the generator can catch it there.

```js
function* lines() {
  const file = openFile();
  try {
    yield* file.lines();
  } finally {
    file.close();
  }
}
```

## 120: How do errors work in async iterators?

`for await...of` calls the iterator's `return()` method when the loop breaks or throws, so cleanup runs. If the async generator throws, the loop throws at the `for await` line. Wrap the loop in try/catch, and keep the cleanup in a `finally` inside the generator.

## 121: How do you report an error in a ReadableStream?

Call `controller.error(reason)` inside the source. Any pending `reader.read()` rejects with that reason, and the stream is closed for further reads. Use the same pattern in a `TransformStream`, and check the reason when you read the stream.

```js
const stream = new ReadableStream({
  pull(controller) {
    controller.error(new Error("Network dropped"));
  },
});
```

## 122: How do errors move through pipeTo?

`pipeTo` returns a promise that rejects when the source or the destination errors. An error in the source aborts the destination, and an error in the destination cancels the source. Pass `signal` in the options to stop the pipe on purpose.

## 123: What is a stack overflow, and how does Firefox report it?

Chrome and Edge throw a RangeError with the message "Maximum call stack size exceeded". Firefox throws an InternalError with the message "too much recursion". Both come from the engine's stack limit, so write your error check with the `name` in mind, or check the type of error you expect in your environment.

## 124: Can you catch an out-of-memory failure in JavaScript?

Usually not. When a page runs out of memory, the browser kills the tab or shows a "Aw, Snap" style page, and no catch block runs. The best defense is to avoid large allocations, stream big data, and clean up listeners and timers. Monitor memory on the client when you can.

## 125: What is the cost of creating errors and throwing them?

Creating an Error captures a stack trace, which costs time. Throwing and catching in a hot loop can slow code down a lot. Use return values for expected outcomes that happen often, and keep throws for real exceptions. Measure before you change code, because the cost depends on stack depth.

## 126: What is Error.stackTraceLimit?

It is a V8 property that sets how many frames a stack trace keeps, with a default of 10 in Chrome. Raising it helps with deep call stacks, but it adds cost to every error. Set it during debugging, and do not change it in normal production code.

## 127: When does unhandledrejection fire, and why can it be late?

It fires after the microtask queue is empty and the event loop has moved on. A rejection with a handler added in a later task will look unhandled at first. That is why `rejectionhandled` exists, and why you should attach handlers before the rejection can happen.

## 128: Why can a global error handler miss some errors?

Scripts from another origin hide their details, errors in iframes go to their own window, and some browser extensions run in isolated worlds. Errors thrown before your handler is registered are also missed. Register the handler as early as possible in the page, usually in the first script.

## 129: What happens when a service worker fetch handler fails?

If `respondWith` gets a rejected promise, the page sees a network error, and the request does not reach the server. A common pattern is to catch the failure in the handler and return a cached copy or an offline page. Log the failure in the worker, because the page cannot see your code's error.

## 130: How do you handle a failed dynamic import?

A failed `import()` rejects with a TypeError such as "Failed to fetch dynamically imported module". This often happens after a deploy, when the old chunk file no longer exists. Catch it, then reload the page once to get the new HTML and chunk names.

```js
async function loadEditor() {
  try {
    return await import("./editor.js");
  } catch (error) {
    if (!sessionStorage.getItem("reloaded")) {
      sessionStorage.setItem("reloaded", "1");
      location.reload();
    }
    throw error;
  }
}
```

## 131: How do you deal with a flood of "Script error." reports?

First check that the scripts load from another origin with `crossorigin` and CORS headers, so the details are visible. If the details are still missing, group these reports as one issue, and mark them as low detail. Compare the spike with recent deploys and CDN changes.

## 132: How do you handle errors from a response body that fails after headers arrive?

`fetch` resolves as soon as headers arrive, so the body can still fail later. Reading `response.json()` or a stream can reject after the status was 200. Wrap body reads in the same try/catch as the fetch, and handle the failure as a network error.

## 133: How do you test error paths in browser code?

Mock the dependency to reject, then assert the UI state. In Vitest or Jest, use `await expect(promise).rejects.toThrow(TypeError)` for async code. For timers, use fake timers so the backoff runs instantly. Test the user message and the logged value, not only that an error was thrown.

```js
it("shows an error when the API fails", async () => {
  vi.spyOn(globalThis, "fetch").mockRejectedValue(
    new TypeError("Failed to fetch"),
  );
  await expect(loadItems()).rejects.toThrow("Failed to fetch");
});
```

## 134: How do you test unhandled rejections?

Test the handler function directly, and pass it a fake event with a `reason` field. Running a real unhandled rejection inside a test runner is flaky, because the runner may catch it first. Keep the logic in a named function so it is easy to call.

## 135: How do you avoid leaking details through error messages?

Show generic text to users, and keep the full detail in logs on the server. Do not return SQL errors, file paths, or stack traces from the API. On the client, do not place raw server messages into the DOM as HTML, because that can enable script injection.

## 136: How do you keep old async responses from overwriting new data?

Track the latest request, and ignore a response that is not the latest. Abort the previous request with its own `AbortController`, and check that the signal was not aborted before writing state. This avoids the race where a slow first search shows up after a fast second one.

```js
let controller;
async function search(term) {
  controller?.abort();
  controller = new AbortController();
  try {
    const res = await fetch(`/api/search?q=${encodeURIComponent(term)}`, {
      signal: controller.signal,
    });
    render(await res.json());
  } catch (error) {
    if (error.name !== "AbortError") showError(error);
  }
}
```

## 137: How do you roll back optimistic updates after an error?

Save the previous state before the change, apply the change at once, then restore the saved state if the request fails. Show a short message that says the change was undone. Keep the rollback local to the item that changed, so other changes stay.

## 138: How do IndexedDB request errors work?

Each IndexedDB request fires an `error` event on the request, and errors bubble to the transaction and then the database. A failed request aborts the transaction unless you call `event.preventDefault()` in the request's error handler. Read `request.error` for the DOMException, and handle quota and version errors separately.

## 139: What happens if a Promise executor throws?

The promise rejects with the thrown error. The executor is the function passed to `new Promise`. If the executor throws after it has already called `resolve`, the promise stays resolved and the error is ignored. Keep throwing code before the resolve call, or wrap the body in a try block.

```js
const value = new Promise((resolve) => {
  resolve(1);
  throw new Error("ignored");
});
```

## 140: What happens if a then getter throws?

If an object's `then` property is a getter that throws, the promise machinery rejects with that error when it checks for a thenable. This can surprise you when you return a plain object that looks like a promise. Avoid getters named `then`, and wrap odd library objects before returning them.

## 141: Why do errors from iframes fail instanceof checks?

Each iframe has its own set of built-in constructors, so an `Error` from one frame is not an `instanceof Error` in another. Use `Error.isError` where it exists, or compare `error.name` and check for a `message` field. This matters when a child frame reports errors to a parent page.

## 142: How do errors in finally blocks of async functions behave?

If the `finally` block awaits something that rejects, that new rejection replaces the original error. The caller then sees the cleanup failure and not the real problem. Catch errors inside cleanup code, or log them, so the first error is kept.

## 143: How do you design error codes for a client and server?

Return a stable `code` string along with a human message, such as `'INVALID_EMAIL'` or `'RATE_LIMITED'`. The client switches on the code, and the message can change without breaking the UI. Keep the list of codes in one shared file, and document them as part of the API contract.

## 144: How do you handle hydration errors in server-rendered apps?

A hydration mismatch means the server HTML and the client render differ. React 19 reports these through the `onRecoverableError` option of `hydrateRoot`, and it re-renders the client part. Treat them as bugs to fix, because they cause flicker and lost state, even when the page still works.

## 145: How do you degrade gracefully when a feature fails?

Wrap the optional part in its own error boundary or try/catch, and render the rest of the page as normal. Show a small notice in place of the failed widget. Core flows, such as checkout or login, should fail loudly, while extras like recommendations can fail quietly.

## 146: How do you handle an error that happens after a navigation?

A request that started on one page may fail after the user moved to another route. Check whether the page or route is still active before you show an error or redirect. Otherwise the user sees a message about content that is no longer on screen.

## 147: How do you diagnose a blank page after a deploy?

Open the console and look for the first uncaught error, which is usually the cause. Check whether a chunk or module failed to load, because the old HTML may point at deleted files. Use source maps to read the stack, then check the release ID the error came from.

## 148: How do you handle errors in the global error event from a third-party script?

Third-party scripts can throw errors that are not yours. Record the file name from the event, and filter those reports into a separate group. Load the scripts with `async` or `defer` so a failure does not block your code, and set a timeout so a slow vendor does not hang the page.

## 149: How do you investigate a spike of TypeError reports after a release?

Group the reports by message, URL, and browser, and find the top stack frame. Compare the first event time with the release time. Reproduce with the same browser and data, and check whether a new code path reads a field that the API now sends as null.

## 150: How would you design error handling for a complex single page app?

Use one global logger for unexpected errors, plus local handlers for expected failures. Give each data request a loading, error and success state, with retries for network and 5xx errors. Put error boundaries around independent widgets, send only safe details to monitoring, and test the failure paths, not only the happy path.
