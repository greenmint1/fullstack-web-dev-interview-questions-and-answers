# Node.js Error Handling Interview Questions and Answers

_Last updated: December 6, 2026_

This file has 150 questions about error handling in Node.js: 50 easy, 50 moderate and 50 advanced. The answers target Node.js 26, the current LTS line. Examples use ES modules and the `node:` prefix for built-in modules unless they show a CommonJS detail.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is the difference between an operational error and a programmer error?](#1-what-is-the-difference-between-an-operational-error-and-a-programmer-error)
- [2: What is an error-first callback?](#2-what-is-an-error-first-callback)
- [3: Why should you return after handling an error in a callback?](#3-why-should-you-return-after-handling-an-error-in-a-callback)
- [4: What is the code property on a Node.js error?](#4-what-is-the-code-property-on-a-nodejs-error)
- [5: What does the ENOENT error mean?](#5-what-does-the-enoent-error-mean)
- [6: When do you see EADDRINUSE?](#6-when-do-you-see-eaddrinuse)
- [7: What does ECONNRESET mean?](#7-what-does-econnreset-mean)
- [8: What does ECONNREFUSED mean?](#8-what-does-econnrefused-mean)
- [9: How do you catch a synchronous error in Node.js?](#9-how-do-you-catch-a-synchronous-error-in-nodejs)
- [10: Why doesn't try and catch catch an error from a callback?](#10-why-doesnt-try-and-catch-catch-an-error-from-a-callback)
- [11: How do you handle a failed promise with async and await?](#11-how-do-you-handle-a-failed-promise-with-async-and-await)
- [12: What happens when a promise rejects and nothing handles it?](#12-what-happens-when-a-promise-rejects-and-nothing-handles-it)
- [13: What is the difference between an uncaught exception and an unhandled rejection?](#13-what-is-the-difference-between-an-uncaught-exception-and-an-unhandled-rejection)
- [14: What is the stack property of an error?](#14-what-is-the-stack-property-of-an-error)
- [15: How do you make a custom error class?](#15-how-do-you-make-a-custom-error-class)
- [16: What does String(err) return for an error?](#16-what-does-stringerr-return-for-an-error)
- [17: Why is it a bad idea to throw a plain string?](#17-why-is-it-a-bad-idea-to-throw-a-plain-string)
- [18: What is the process exit event used for?](#18-what-is-the-process-exit-event-used-for)
- [19: What is process.exitCode?](#19-what-is-processexitcode)
- [20: How is process.exit different from process.exitCode?](#20-how-is-processexit-different-from-processexitcode)
- [21: What do exit codes 0 and 1 mean?](#21-what-do-exit-codes-0-and-1-mean)
- [22: What happens when an EventEmitter emits 'error' with no listener?](#22-what-happens-when-an-eventemitter-emits-error-with-no-listener)
- [23: What is process.emitWarning used for?](#23-what-is-processemitwarning-used-for)
- [24: What is the difference between throwing an error and returning one?](#24-what-is-the-difference-between-throwing-an-error-and-returning-one)
- [25: What is ERR_INVALID_ARG_TYPE?](#25-what-is-err_invalid_arg_type)
- [26: What do the error codes that start with ERR_ mean in general?](#26-what-do-the-error-codes-that-start-with-err_-mean-in-general)
- [27: What are errno, syscall and path on a file system error?](#27-what-are-errno-syscall-and-path-on-a-file-system-error)
- [28: What does fs.promises.readFile do when the file is missing?](#28-what-does-fspromisesreadfile-do-when-the-file-is-missing)
- [29: What is util.promisify?](#29-what-is-utilpromisify)
- [30: What is node:assert used for?](#30-what-is-nodeassert-used-for)
- [31: How do you test that a function throws in node:test?](#31-how-do-you-test-that-a-function-throws-in-nodetest)
- [32: What kind of error does JSON.parse throw on bad input?](#32-what-kind-of-error-does-jsonparse-throw-on-bad-input)
- [33: What do TypeError and RangeError mean in Node.js?](#33-what-do-typeerror-and-rangeerror-mean-in-nodejs)
- [34: Why should you use console.error for errors?](#34-why-should-you-use-consoleerror-for-errors)
- [35: What does console.log(err) print?](#35-what-does-consolelogerr-print)
- [36: What does Express do with an error thrown in a route by default?](#36-what-does-express-do-with-an-error-thrown-in-a-route-by-default)
- [37: What is the signature of Express error middleware?](#37-what-is-the-signature-of-express-error-middleware)
- [38: How do you pass an error to Express from a route?](#38-how-do-you-pass-an-error-to-express-from-a-route)
- [39: What do SIGINT and SIGTERM mean?](#39-what-do-sigint-and-sigterm-mean)
- [40: How do you catch SIGTERM in a Node.js app?](#40-how-do-you-catch-sigterm-in-a-nodejs-app)
- [41: What is an AbortSignal?](#41-what-is-an-abortsignal)
- [42: What does Promise.any reject with?](#42-what-does-promiseany-reject-with)
- [43: What is error.cause?](#43-what-is-errorcause)
- [44: What happens when a readable stream emits an error?](#44-what-happens-when-a-readable-stream-emits-an-error)
- [45: Why should you not send stack traces to API clients?](#45-why-should-you-not-send-stack-traces-to-api-clients)
- [46: What happens when code in a setTimeout callback throws?](#46-what-happens-when-code-in-a-settimeout-callback-throws)
- [47: What is the default behavior of the Express 4 router for an async handler that rejects?](#47-what-is-the-default-behavior-of-the-express-4-router-for-an-async-handler-that-rejects)
- [48: How do you read the status code of an error from a library?](#48-how-do-you-read-the-status-code-of-an-error-from-a-library)
- [49: What is the main purpose of a try and finally block?](#49-what-is-the-main-purpose-of-a-try-and-finally-block)
- [50: What is the uncaughtException event?](#50-what-is-the-uncaughtexception-event)

### Moderate Questions (51-100)

- [51: How should you use the uncaughtException event?](#51-how-should-you-use-the-uncaughtexception-event)
- [52: How do you listen for unhandled promise rejections?](#52-how-do-you-listen-for-unhandled-promise-rejections)
- [53: What is uncaughtExceptionMonitor for?](#53-what-is-uncaughtexceptionmonitor-for)
- [54: What are the modes of the --unhandled-rejections flag?](#54-what-are-the-modes-of-the---unhandled-rejections-flag)
- [55: What is events.errorMonitor?](#55-what-is-eventserrormonitor)
- [56: What does the captureRejections option do?](#56-what-does-the-capturerejections-option-do)
- [57: What happens when you use events.once and the emitter fires an error?](#57-what-happens-when-you-use-eventsonce-and-the-emitter-fires-an-error)
- [58: Why is stream.pipe not enough for error handling?](#58-why-is-streampipe-not-enough-for-error-handling)
- [59: How do you use stream pipeline with async and await?](#59-how-do-you-use-stream-pipeline-with-async-and-await)
- [60: What is stream finished used for?](#60-what-is-stream-finished-used-for)
- [61: How do you fail a stream on purpose?](#61-how-do-you-fail-a-stream-on-purpose)
- [62: What is ERR_STREAM_PREMATURE_CLOSE?](#62-what-is-err_stream_premature_close)
- [63: How do you handle an error that happens while you write to a file with fs/promises?](#63-how-do-you-handle-an-error-that-happens-while-you-write-to-a-file-with-fspromises)
- [64: What is EMFILE and how do you avoid it?](#64-what-is-emfile-and-how-do-you-avoid-it)
- [65: How do you detect that a child process failed to start?](#65-how-do-you-detect-that-a-child-process-failed-to-start)
- [66: How does a promisified execFile report a failure?](#66-how-does-a-promisified-execfile-report-a-failure)
- [67: How do you stop a child process from an AbortSignal?](#67-how-do-you-stop-a-child-process-from-an-abortsignal)
- [68: How are errors reported from a worker thread?](#68-how-are-errors-reported-from-a-worker-thread)
- [69: What happens to a custom error property when it crosses a worker boundary?](#69-what-happens-to-a-custom-error-property-when-it-crosses-a-worker-boundary)
- [70: How do you handle EADDRINUSE on an http server?](#70-how-do-you-handle-eaddrinuse-on-an-http-server)
- [71: What is the clientError event on an http server?](#71-what-is-the-clienterror-event-on-an-http-server)
- [72: What is ERR_HTTP_HEADERS_SENT?](#72-what-is-err_http_headers_sent)
- [73: What should you do when an error happens after streaming has started?](#73-what-should-you-do-when-an-error-happens-after-streaming-has-started)
- [74: What does fetch throw when the server cannot be reached?](#74-what-does-fetch-throw-when-the-server-cannot-be-reached)
- [75: Does fetch reject when the server returns a 500 status?](#75-does-fetch-reject-when-the-server-returns-a-500-status)
- [76: What does AbortSignal.timeout do when the time runs out?](#76-what-does-abortsignaltimeout-do-when-the-time-runs-out)
- [77: What error does timers/promises throw when its signal aborts?](#77-what-error-does-timerspromises-throw-when-its-signal-aborts)
- [78: How do you retry with exponential backoff?](#78-how-do-you-retry-with-exponential-backoff)
- [79: Which errors should you retry?](#79-which-errors-should-you-retry)
- [80: Why do retries need idempotency keys?](#80-why-do-retries-need-idempotency-keys)
- [81: What is a circuit breaker?](#81-what-is-a-circuit-breaker)
- [82: How do you add a timeout to any promise?](#82-how-do-you-add-a-timeout-to-any-promise)
- [83: How do you build a custom error class that carries an HTTP status?](#83-how-do-you-build-a-custom-error-class-that-carries-an-http-status)
- [84: How do you map errors to HTTP responses?](#84-how-do-you-map-errors-to-http-responses)
- [85: How do you keep stack traces out of production responses?](#85-how-do-you-keep-stack-traces-out-of-production-responses)
- [86: How does Express 5 treat async route handlers that throw?](#86-how-does-express-5-treat-async-route-handlers-that-throw)
- [87: Where should the Express error middleware go?](#87-where-should-the-express-error-middleware-go)
- [88: What is the difference between next(err) and throw in Express middleware?](#88-what-is-the-difference-between-nexterr-and-throw-in-express-middleware)
- [89: How do you set an error handler in Fastify?](#89-how-do-you-set-an-error-handler-in-fastify)
- [90: What does express.json do with a body that is not valid JSON?](#90-what-does-expressjson-do-with-a-body-that-is-not-valid-json)
- [91: How do you detect a unique constraint violation from pg?](#91-how-do-you-detect-a-unique-constraint-violation-from-pg)
- [92: What happens when a database connection drops while the app is idle?](#92-what-happens-when-a-database-connection-drops-while-the-app-is-idle)
- [93: How do you log an error with pino?](#93-how-do-you-log-an-error-with-pino)
- [94: Why are structured logs better than plain text for errors?](#94-why-are-structured-logs-better-than-plain-text-for-errors)
- [95: How do you add a request ID to every error log?](#95-how-do-you-add-a-request-id-to-every-error-log)
- [96: Why does a custom error call Error.captureStackTrace?](#96-why-does-a-custom-error-call-errorcapturestacktrace)
- [97: How do you print the cause chain of an error?](#97-how-do-you-print-the-cause-chain-of-an-error)
- [98: What does util.inspect do with errors?](#98-what-does-utilinspect-do-with-errors)
- [99: What does --enable-source-maps do?](#99-what-does---enable-source-maps-do)
- [100: How do you send an error to Sentry from Node.js?](#100-how-do-you-send-an-error-to-sentry-from-nodejs)

### Advanced Questions (101-150)

- [101: How do you shut down an HTTP server gracefully on SIGTERM?](#101-how-do-you-shut-down-an-http-server-gracefully-on-sigterm)
- [102: Why does the order of shutdown steps matter?](#102-why-does-the-order-of-shutdown-steps-matter)
- [103: Why do production Node.js services prefer crash and restart over trying to recover?](#103-why-do-production-nodejs-services-prefer-crash-and-restart-over-trying-to-recover)
- [104: How do exit codes interact with systemd, Docker or Kubernetes?](#104-how-do-exit-codes-interact-with-systemd-docker-or-kubernetes)
- [105: Why was the domain module deprecated, and what replaces it?](#105-why-was-the-domain-module-deprecated-and-what-replaces-it)
- [106: What are the pitfalls of AsyncLocalStorage for error context?](#106-what-are-the-pitfalls-of-asynclocalstorage-for-error-context)
- [107: How do you serialize a chain of causes for a log pipeline?](#107-how-do-you-serialize-a-chain-of-causes-for-a-log-pipeline)
- [108: When should you use AggregateError instead of a list of errors?](#108-when-should-you-use-aggregateerror-instead-of-a-list-of-errors)
- [109: What does Error.stackTraceLimit control?](#109-what-does-errorstacktracelimit-control)
- [110: How expensive is it to create an Error in a hot code path?](#110-how-expensive-is-it-to-create-an-error-in-a-hot-code-path)
- [111: Is try and catch slow in V8?](#111-is-try-and-catch-slow-in-v8)
- [112: What does --abort-on-uncaught-exception do?](#112-what-does---abort-on-uncaught-exception-do)
- [113: What is a diagnostic report, and how do you create one?](#113-what-is-a-diagnostic-report-and-how-do-you-create-one)
- [114: How do you diagnose a heap out of memory crash?](#114-how-do-you-diagnose-a-heap-out-of-memory-crash)
- [115: How can error handling cause a memory leak?](#115-how-can-error-handling-cause-a-memory-leak)
- [116: How does a for await loop clean up when the body throws?](#116-how-does-a-for-await-loop-clean-up-when-the-body-throws)
- [117: What happens when a listener throws in the middle of emit?](#117-what-happens-when-a-listener-throws-in-the-middle-of-emit)
- [118: How do you propagate an error from an event emitter in a pipeline of services?](#118-how-do-you-propagate-an-error-from-an-event-emitter-in-a-pipeline-of-services)
- [119: What do process.emitWarning deprecation codes like DEP0005 mean?](#119-what-do-processemitwarning-deprecation-codes-like-dep0005-mean)
- [120: How do you filter or log process warnings?](#120-how-do-you-filter-or-log-process-warnings)
- [121: How do you test that a promise rejects with the right error?](#121-how-do-you-test-that-a-promise-rejects-with-the-right-error)
- [122: Why is a RegExp in assert.throws weaker than an object check?](#122-why-is-a-regexp-in-assertthrows-weaker-than-an-object-check)
- [123: How do you cancel a retry loop that is waiting on a backoff timer?](#123-how-do-you-cancel-a-retry-loop-that-is-waiting-on-a-backoff-timer)
- [124: How do you combine several cancel sources into one signal?](#124-how-do-you-combine-several-cancel-sources-into-one-signal)
- [125: How do you pass a cancel into a child process and an HTTP call together?](#125-how-do-you-pass-a-cancel-into-a-child-process-and-an-http-call-together)
- [126: What happens to error objects sent between worker threads?](#126-what-happens-to-error-objects-sent-between-worker-threads)
- [127: What does the messageerror event on a Worker mean?](#127-what-does-the-messageerror-event-on-a-worker-mean)
- [128: How do you handle a crashed worker in the cluster module?](#128-how-do-you-handle-a-crashed-worker-in-the-cluster-module)
- [129: What should you do when a client aborts a streaming request?](#129-what-should-you-do-when-a-client-aborts-a-streaming-request)
- [130: How do you limit the size of a request body and what error do you return?](#130-how-do-you-limit-the-size-of-a-request-body-and-what-error-do-you-return)
- [131: How do you handle an upstream ECONNRESET on a keep-alive connection?](#131-how-do-you-handle-an-upstream-econnreset-on-a-keep-alive-connection)
- [132: Design a circuit breaker for an HTTP dependency.](#132-design-a-circuit-breaker-for-an-http-dependency)
- [133: How do you handle messages that keep failing in a queue consumer?](#133-how-do-you-handle-messages-that-keep-failing-in-a-queue-consumer)
- [134: How do you handle partial failures in a batch of async calls?](#134-how-do-you-handle-partial-failures-in-a-batch-of-async-calls)
- [135: Why does pipeline destroy all streams on error?](#135-why-does-pipeline-destroy-all-streams-on-error)
- [136: How do you roll back a database transaction when an error happens?](#136-how-do-you-roll-back-a-database-transaction-when-an-error-happens)
- [137: How should errors cross a service boundary?](#137-how-should-errors-cross-a-service-boundary)
- [138: How do you keep sensitive data out of error messages?](#138-how-do-you-keep-sensitive-data-out-of-error-messages)
- [139: Why can a rejected promise inside setInterval crash the process?](#139-why-can-a-rejected-promise-inside-setinterval-crash-the-process)
- [140: What runs in the process exit event that you should not rely on?](#140-what-runs-in-the-process-exit-event-that-you-should-not-rely-on)
- [141: How do you test error handling in a Node.js service?](#141-how-do-you-test-error-handling-in-a-nodejs-service)
- [142: How should you tag errors for monitoring?](#142-how-should-you-tag-errors-for-monitoring)
- [143: How do monitoring tools group the same error?](#143-how-do-monitoring-tools-group-the-same-error)
- [144: How does an error thrown from a native addon reach JavaScript?](#144-how-does-an-error-thrown-from-a-native-addon-reach-javascript)
- [145: How do you avoid EMFILE when you process many files or sockets?](#145-how-do-you-avoid-emfile-when-you-process-many-files-or-sockets)
- [146: A service's memory grows slowly after many errors. How do you investigate?](#146-a-services-memory-grows-slowly-after-many-errors-how-do-you-investigate)
- [147: Intermittent ECONNRESET from an upstream service. What do you check?](#147-intermittent-econnreset-from-an-upstream-service-what-do-you-check)
- [148: A route starts a background job without awaiting it, and sometimes the process exits. What is wrong?](#148-a-route-starts-a-background-job-without-awaiting-it-and-sometimes-the-process-exits-what-is-wrong)
- [149: How do you deploy a new version without dropping requests during shutdown?](#149-how-do-you-deploy-a-new-version-without-dropping-requests-during-shutdown)
- [150: How would you design error handling for a new Node.js API?](#150-how-would-you-design-error-handling-for-a-new-nodejs-api)

---

# Easy Questions (1-50)

## 1: What is the difference between an operational error and a programmer error?

An operational error is a problem that can happen in a working program, such as a missing file, a refused network connection, a timeout or a full disk. Your code should expect these and handle them. A programmer error is a bug, such as reading a property of `undefined` or passing a number where a string is needed. You fix these in the code. Retrying or catching them and carrying on usually hides the bug.

## 2: What is an error-first callback?

It is the callback style used by most of the older Node.js APIs. The callback gets the error as its first argument, and the result as the second. When nothing went wrong, the first argument is `null`.

```js
import { readFile } from "node:fs";

readFile("config.json", "utf8", (err, data) => {
  if (err) {
    console.error("Could not read config:", err.message);
    return;
  }
  console.log(data.length);
});
```

## 3: Why should you return after handling an error in a callback?

Without `return`, the code after the `if (err)` block still runs with `data` set to `undefined`. That often causes a second error that hides the first one. A `return` makes the callback stop at the error.

## 4: What is the code property on a Node.js error?

Many errors from Node.js have a `code` string, such as `'ENOENT'` or `'ERR_INVALID_ARG_TYPE'`. It is more reliable than the message text, which can change between versions. Check `err.code` when you need to decide what to do.

```js
if (err.code === "ENOENT") {
  // the file does not exist, so create a default one
}
```

## 5: What does the ENOENT error mean?

ENOENT means "no such file or directory". It comes from file system calls such as `fs.readFile` when the path does not exist. The error has `path` and `syscall` properties that tell you which path and call failed.

## 6: When do you see EADDRINUSE?

You see EADDRINUSE when a server calls `listen` on a port that another process already uses. The `server` object emits an `'error'` event with this code. Catch it with a listener on the server if you want to try another port or print a clear message.

## 7: What does ECONNRESET mean?

ECONNRESET means the other side closed the connection in a rough way, usually because it crashed or dropped the socket. You may see it from HTTP clients, database drivers or a server that a client has disconnected from. It is often a retry candidate if the request is safe to send again.

## 8: What does ECONNREFUSED mean?

ECONNREFUSED means nothing was listening at the address and port you tried to connect to. Common causes are a database that is not running or a wrong port in the configuration. Node reports it as an error from the socket or from `fetch`, where it appears in `err.cause`.

## 9: How do you catch a synchronous error in Node.js?

Wrap the code in `try` and `catch`. This works for code that throws right away, such as `JSON.parse` on bad input.

```js
try {
  const config = JSON.parse(rawText);
  console.log(config.port);
} catch (err) {
  console.error("Bad JSON:", err.message);
}
```

## 10: Why doesn't try and catch catch an error from a callback?

The callback runs later, after the `try` block has already finished. The error is thrown in a different turn of the event loop, so the `catch` is no longer on the call stack. Handle errors inside the callback, or use promises and `async` and `await`.

## 11: How do you handle a failed promise with async and await?

Put the `await` inside a `try` block. If the promise rejects, the error is thrown at the `await` line and the `catch` runs.

```js
import { readFile } from "node:fs/promises";

async function loadConfig() {
  try {
    return await readFile("config.json", "utf8");
  } catch (err) {
    if (err.code === "ENOENT") return "{}";
    throw err;
  }
}
```

## 12: What happens when a promise rejects and nothing handles it?

Node.js emits an `'unhandledRejection'` event. Since Node.js 15, the default mode is to throw, so the rejection becomes an uncaught exception and the process exits with an error. You can change this with the `--unhandled-rejections` flag, but the safer choice is to handle every rejection.

## 13: What is the difference between an uncaught exception and an unhandled rejection?

An uncaught exception is a thrown error that nothing catches, such as a `throw` inside a `setTimeout` callback. An unhandled rejection is a promise that rejected with no `.catch` or `await` around it. Both reach a process-level event: `'uncaughtException'` or `'unhandledRejection'`.

## 14: What is the stack property of an error?

`err.stack` is a string that shows where the error was created, with one line for each function call. It starts with the error name and message. The stack is useful in logs, but you should not send it to the client.

## 15: How do you make a custom error class?

Extend `Error` and set `name` so logs show the right type. Pass a message to `super`, and add any extra fields you need.

```js
class NotFoundError extends Error {
  constructor(message) {
    super(message);
    this.name = "NotFoundError";
    this.status = 404;
  }
}

throw new NotFoundError("User 42 was not found");
```

## 16: What does String(err) return for an error?

It returns the name and message joined by a colon, such as `Error: something failed`. It does not include the stack. Use `err.stack` or a logger when you need the full trace.

## 17: Why is it a bad idea to throw a plain string?

A string has no stack trace, no `code` and no `name`. Code that checks `err.message` or `err.code` will get `undefined`. Throw an `Error` object or a subclass of it.

## 18: What is the process exit event used for?

The `'exit'` event on `process` runs when the process is about to exit, after the event loop has stopped. Only synchronous code can run in this handler, because the process will exit as soon as the listeners return. Use it for final synchronous cleanup or a last log line.

## 19: What is process.exitCode?

It is the exit code Node.js uses when the process ends normally. Set `process.exitCode = 1` to signal a failure without stopping the process right away. The process still finishes its pending work before it exits.

## 20: How is process.exit different from process.exitCode?

`process.exit(code)` ends the process right away. Pending timers, open sockets and queued writes can be lost. Setting `process.exitCode` lets Node.js exit after the work is done, so it is the better choice for command line tools.

## 21: What do exit codes 0 and 1 mean?

Exit code 0 means success. Exit code 1 is the general failure code Node.js uses for an uncaught exception or an unhandled rejection. Scripts and process managers read these codes to decide if a run failed.

## 22: What happens when an EventEmitter emits 'error' with no listener?

Node.js throws the error. If the error is not an `Error` object, Node throws an `ERR_UNHANDLED_ERROR` error instead. An uncaught throw from an event emitter crashes the process unless someone catches it. Always add an `'error'` listener to emitters that can fail.

## 23: What is process.emitWarning used for?

It prints a warning to standard error without stopping the program. Use it for problems that are not errors yet, such as using an old option. You can pass a `code` and a `type` to make the warning easy to filter.

```js
process.emitWarning("The cache is almost full", {
  code: "CACHE_WARN",
  type: "Warning",
});
```

## 24: What is the difference between throwing an error and returning one?

Throwing stops the current function and sends the error up the call stack until something catches it. Returning an error value keeps control flow normal, so the caller has to check it. Node.js APIs use `throw` for bad arguments and `callback(err)` or a rejected promise for runtime failures.

## 25: What is ERR_INVALID_ARG_TYPE?

It is a Node.js error code for a function that got an argument with the wrong type. The `ERR_` prefix is used for errors that Node.js itself creates. They are usually `TypeError` or `RangeError` objects with a stable `code`.

## 26: What do the error codes that start with ERR_ mean in general?

They are stable codes that Node.js uses for its own errors, such as `ERR_INVALID_URL` or `ERR_HTTP_HEADERS_SENT`. You can check them in code. Node.js lists them in the errors section of its documentation.

## 27: What are errno, syscall and path on a file system error?

`errno` is the numeric system error code, which is negative on Linux and macOS (`-2` for ENOENT). `syscall` is the system call that failed, such as `open`. `path` is the file path used in the call. All three appear on errors from `fs` functions.

## 28: What does fs.promises.readFile do when the file is missing?

It rejects with an error whose `code` is `'ENOENT'`. The promise does not resolve with `undefined`. Use `try` and `catch` with `await` to handle the case.

## 29: What is util.promisify?

It turns a function that uses error-first callbacks into one that returns a promise. The promise rejects when the callback gets an error. Many core functions already have promise versions in `node:fs/promises`, so you may not need it.

```js
import { promisify } from "node:util";
import { readFile } from "node:fs";

const readFileAsync = promisify(readFile);
const text = await readFileAsync("notes.txt", "utf8");
```

## 30: What is node:assert used for?

It is the built-in assertion module. When a check fails, it throws an `AssertionError` with `code` set to `'ERR_ASSERTION'`. It is used in tests and in code that checks invariants.

## 31: How do you test that a function throws in node:test?

Use `assert.throws` for synchronous code and `assert.rejects` for async code. Both accept an expected error object or a validation function to check the message or code.

```js
import { test } from "node:test";
import assert from "node:assert/strict";

test("bad JSON throws a SyntaxError", () => {
  assert.throws(() => JSON.parse("{"), SyntaxError);
});
```

## 32: What kind of error does JSON.parse throw on bad input?

It throws a `SyntaxError`. The message describes the position of the bad character. Wrap the call in `try` and `catch` when the input comes from a request or a file.

## 33: What do TypeError and RangeError mean in Node.js?

A `TypeError` means a value has the wrong type for the operation, such as calling a method on `undefined`. A `RangeError` means a number is outside the allowed range, such as a buffer size below zero. Node.js uses both for its own argument checks.

## 34: Why should you use console.error for errors?

`console.error` writes to standard error, which is separate from standard output. Log tools and shell redirects can tell the two streams apart. It also keeps the output of a command clean when the output is piped to another program.

## 35: What does console.log(err) print?

It prints the error's stack, plus any extra own properties such as `code`. It also prints the `cause` if the error has one. This is handy for quick debugging, but a structured logger is better in production.

## 36: What does Express do with an error thrown in a route by default?

Express's built-in handler sends a 500 response. It writes the stack trace into the response only when `NODE_ENV` is not `production`. You can replace it with your own error middleware.

## 37: What is the signature of Express error middleware?

It is a function with four arguments: `(err, req, res, next)`. Express only treats it as error middleware when it has all four parameters, even if you do not use `next`. Register it after your routes.

```js
app.use((err, req, res, next) => {
  res.status(err.status ?? 500).json({ message: "Something went wrong" });
});
```

## 38: How do you pass an error to Express from a route?

Call `next(err)` in the route, or throw inside a synchronous handler. Express 5 also forwards errors from async handlers that reject. Express then skips the normal routes and runs the error middleware.

## 39: What do SIGINT and SIGTERM mean?

SIGINT is sent when a user presses Ctrl+C in a terminal. SIGTERM is the normal request to stop, sent by a process manager, a container runtime or a deploy script. Node.js exits on both signals unless you add a listener.

## 40: How do you catch SIGTERM in a Node.js app?

Add a listener with `process.on('SIGTERM', handler)`. In the handler, stop accepting new work and close resources, then exit. Without the listener, the process stops right away.

## 41: What is an AbortSignal?

An `AbortSignal` is an object that says whether an operation should stop. You get one from an `AbortController`. Many Node.js APIs, such as `fetch` and `timers/promises`, accept a `signal` option and reject with an `AbortError` when it fires.

## 42: What does Promise.any reject with?

It rejects with an `AggregateError` when every promise rejects. The `errors` property holds the list of individual errors. Use `Promise.allSettled` if you need the result of each promise, not just the errors.

## 43: What is error.cause?

It is an optional property you set with `new Error(message, { cause })`. It stores the error that caused this one, so you can wrap a low-level error with more context and keep the original. Logs and `util.inspect` show it.

```js
try {
  await db.query(sql);
} catch (err) {
  throw new Error("Could not save the order", { cause: err });
}
```

## 44: What happens when a readable stream emits an error?

The stream is destroyed after the error is emitted. It sends the `'error'` event and then `'close'`. If no `'error'` listener is attached, the error is thrown and the process can crash.

## 45: Why should you not send stack traces to API clients?

A stack trace shows file paths, library versions and internal function names. An attacker can use that to find weak spots. Send a short message and an error code to the client, and log the full stack on the server.

## 46: What happens when code in a setTimeout callback throws?

The error is not caught by the code that called `setTimeout`. It becomes an uncaught exception and the process exits unless there is a `'uncaughtException'` listener. Wrap the body of the callback in `try` and `catch` when it can fail.

## 47: What is the default behavior of the Express 4 router for an async handler that rejects?

Express 4 does not catch rejected promises. The rejection becomes an unhandled rejection, so the request hangs and the process may exit. Wrap the handler with `.catch(next)` or use Express 5.

## 48: How do you read the status code of an error from a library?

Many HTTP and body-parsing libraries set `err.status` or `err.statusCode`. Express's JSON parser sets `status` to 400 for bad JSON. Check these properties in your error middleware before you fall back to 500.

## 49: What is the main purpose of a try and finally block?

`finally` runs whether or not an error was thrown. It is the place to release a lock, close a file or put a connection back in a pool. The error still goes up the stack after `finally` runs.

```js
const handle = await openFile();
try {
  await handle.write("data");
} finally {
  await handle.close();
}
```

## 50: What is the uncaughtException event?

It is a `process` event that runs when an error is thrown and nothing catches it. A listener can log the error, but the process keeps running after the listener returns, which can leave it in a bad state. Most teams log the error and exit.

# Moderate Questions (51-100)

## 51: How should you use the uncaughtException event?

Use it to log the error with as much context as you can, then close what you can and exit with a non-zero code. Do not keep serving requests after it fires. The process may hold broken state, and a process manager will start a clean copy.

```js
process.on("uncaughtException", (err, origin) => {
  logger.fatal({ err, origin }, "Uncaught exception, exiting");
  process.exit(1);
});
```

## 52: How do you listen for unhandled promise rejections?

Attach a listener to `'unhandledRejection'`. Its arguments are `reason` and `promise`. Log them and decide whether to exit. A listener stops the default throw behavior, so the process keeps running unless you exit yourself.

## 53: What is uncaughtExceptionMonitor for?

It runs before the `'uncaughtException'` listeners and does not stop the crash. Use it to report errors to a monitoring service when you already have a separate handler. If you add an `'uncaughtException'` listener, the process will not crash on its own.

## 54: What are the modes of the --unhandled-rejections flag?

The modes are `throw`, `strict`, `warn`, `none` and `warn-with-error-code`. The default is `throw`, which raises the rejection as an uncaught exception. `warn` prints a warning and keeps running. `warn-with-error-code` also sets the exit code to 1, and `none` silences the warning.

## 55: What is events.errorMonitor?

It is a symbol you can use as an event name. A listener on `errorMonitor` gets every `'error'` event from that emitter, and it does not count as an error handler. The emitter still throws if no real `'error'` listener exists. Use it to log errors without changing how they are handled.

```js
import { EventEmitter, errorMonitor } from "node:events";

const emitter = new EventEmitter();
emitter.on(errorMonitor, (err) => logger.error({ err }));
```

## 56: What does the captureRejections option do?

When it is on, an async listener on an event emitter that rejects sends the rejection to the emitter's `'error'` event. Without it, the rejection is an unhandled rejection. You turn it on per emitter with `new EventEmitter({ captureRejections: true })`, or for all emitters with `EventEmitter.captureRejections = true`.

## 57: What happens when you use events.once and the emitter fires an error?

`events.once(emitter, 'ready')` returns a promise that resolves on the `'ready'` event. If the emitter emits `'error'` before that, the promise rejects with the error. This makes waiting for a server or a connection safe from hanging.

```js
import { once } from "node:events";

const server = app.listen(3000);
await once(server, "listening");
```

## 58: Why is stream.pipe not enough for error handling?

`pipe` does not forward errors from one stream to the next. If the reader fails, the writer stays open and the source keeps sending data, which can leak file handles. Use `stream.pipeline` instead, which destroys every stream when one of them fails.

## 59: How do you use stream pipeline with async and await?

Use `pipeline` from `node:stream/promises`. It returns a promise that rejects if any stream in the chain fails. It also cleans up all the streams.

```js
import { createReadStream, createWriteStream } from "node:fs";
import { createGzip } from "node:zlib";
import { pipeline } from "node:stream/promises";

try {
  await pipeline(
    createReadStream("big.log"),
    createGzip(),
    createWriteStream("big.log.gz"),
  );
} catch (err) {
  console.error("Compression failed:", err.message);
}
```

## 60: What is stream finished used for?

`finished` tells you when a stream has ended, failed or closed. It calls back, or resolves its promise from `node:stream/promises`, with an error if the stream failed. You use it when you need to wait for a stream that you did not build with `pipeline`.

## 61: How do you fail a stream on purpose?

Call `stream.destroy(err)` with the error. The stream emits `'error'` with that error, then `'close'`. Any `pipeline` that uses the stream rejects with the same error.

## 62: What is ERR_STREAM_PREMATURE_CLOSE?

It is the error `pipeline` and `finished` report when a stream closes before it has finished its work. A common cause is a client that disconnects during a download. Treat it as a normal case that you log at a low level, not a server crash.

## 63: How do you handle an error that happens while you write to a file with fs/promises?

Wrap the call in `try` and `catch`, and check `err.code`. Common codes are `EACCES` for permission problems, `EEXIST` when a file already exists and `ENOSPC` when the disk is full. Only handle the codes you know how to recover from.

## 64: What is EMFILE and how do you avoid it?

EMFILE means the process has too many open file descriptors. It often happens when you open thousands of files at once in a loop. Limit how many operations run at the same time, for example with a small queue or a concurrency helper.

## 65: How do you detect that a child process failed to start?

Listen for the `'error'` event on the `ChildProcess` returned by `spawn`. It fires when the command does not exist (`ENOENT`) or the process could not be started. A non-zero exit code is reported on the `'exit'` event instead.

```js
import { spawn } from "node:child_process";

const child = spawn("no-such-command");
child.on("error", (err) => console.error("Could not start:", err.code));
child.on("exit", (code) => console.log("Exited with", code));
```

## 66: How does a promisified execFile report a failure?

It rejects with an error that has the exit `code`, plus `stdout`, `stderr`, `killed` and `signal` properties. A non-zero exit code is a rejection, not a resolved result. Read `stderr` to see what the command printed.

## 67: How do you stop a child process from an AbortSignal?

Pass `signal` in the options of `spawn` or `execFile`. When the signal aborts, Node.js kills the child and emits an error whose `name` is `'AbortError'`. Check for that name so you do not treat a cancel as a crash.

## 68: How are errors reported from a worker thread?

An uncaught error inside a worker stops that worker and emits an `'error'` event on the `Worker` object in the main thread. The `'exit'` event follows with the exit code. Always listen to `'error'` on workers, or the main thread can crash.

```js
import { Worker } from "node:worker_threads";

const worker = new Worker(new URL("./job.js", import.meta.url));
worker.on("error", (err) => console.error("Worker failed:", err));
worker.on("exit", (code) => console.log("Worker exit code", code));
```

## 69: What happens to a custom error property when it crosses a worker boundary?

Errors are copied with the structured clone algorithm, so the message and stack survive. Extra properties on a custom class may be lost, and the prototype is not kept. Put the data you need in plain fields, such as `code` or `details`, before you post the error back.

## 70: How do you handle EADDRINUSE on an http server?

Listen for the `'error'` event on the server before you call `listen`. Check `err.code === 'EADDRINUSE'` and then print a clear message or choose another port. Without a listener the process throws the error.

```js
server.on("error", (err) => {
  if (err.code === "EADDRINUSE") {
    console.error(`Port ${port} is busy`);
    process.exit(1);
  }
  throw err;
});
```

## 71: What is the clientError event on an http server?

It fires when a client sends a request that cannot be parsed, or when the socket has an error before a request is complete. If you do not listen, Node.js closes the socket. You can listen and write a short `400 Bad Request` response before you destroy the socket.

```js
server.on("clientError", (err, socket) => {
  socket.end("HTTP/1.1 400 Bad Request\r\n\r\n");
});
```

## 72: What is ERR_HTTP_HEADERS_SENT?

It is thrown when code tries to set a header, or write a status code, after the response headers have already been sent. This happens when you call `res.send` or `res.end` twice, or when an error handler runs after streaming started. Check `res.headersSent` before you try to send an error response.

## 73: What should you do when an error happens after streaming has started?

The status code and headers are already sent, so you cannot change them to a 500. Log the error and end the response, or destroy the socket with `res.destroy()` so the client sees that the body is incomplete. Sending a JSON error body would corrupt the output.

## 74: What does fetch throw when the server cannot be reached?

It rejects with a `TypeError` whose message is `fetch failed`. The real reason is in `err.cause`, such as an object with `code: 'ECONNREFUSED'`. Read `err.cause` when you want to decide whether to retry.

```js
try {
  await fetch("https://api.example.com/items");
} catch (err) {
  console.error(err.message, err.cause?.code);
}
```

## 75: Does fetch reject when the server returns a 500 status?

No. `fetch` only rejects for network failures, bad URLs and aborts. An HTTP error status still resolves, so check `response.ok` or `response.status` yourself. A response with a `4xx` or `5xx` status is not an exception.

## 76: What does AbortSignal.timeout do when the time runs out?

It returns a signal that aborts after the given number of milliseconds. The error the signal carries has the name `'TimeoutError'`, not `'AbortError'`. Use it with `fetch` to put a limit on how long a request can take.

```js
const res = await fetch(url, { signal: AbortSignal.timeout(5000) });
```

## 77: What error does timers/promises throw when its signal aborts?

It rejects with an `AbortError`, which has `code` set to `'ABORT_ERR'`. Use `try` and `catch` and check `err.name === 'AbortError'` to tell a cancel from a real failure.

```js
import { setTimeout as sleep } from "node:timers/promises";

try {
  await sleep(10_000, null, { signal });
} catch (err) {
  if (err.name !== "AbortError") throw err;
}
```

## 78: How do you retry with exponential backoff?

Wait a short time after the first failure, then double the wait after each failed attempt. Stop after a fixed number of tries. Add a random jitter so many clients do not retry at the same time.

```js
import { setTimeout as sleep } from "node:timers/promises";

async function withRetry(fn, attempts = 4) {
  for (let i = 0; i < attempts; i++) {
    try {
      return await fn();
    } catch (err) {
      if (i === attempts - 1) throw err;
      const wait = 2 ** i * 200 + Math.random() * 100;
      await sleep(wait);
    }
  }
}
```

## 79: Which errors should you retry?

Retry errors that may pass on their own, such as `ECONNRESET`, `ETIMEDOUT`, `EAI_AGAIN` and HTTP `429`, `502`, `503` and `504`. Do not retry `400`, `401`, `403` or `404`, because the same request will fail the same way. Retrying those only adds load.

## 80: Why do retries need idempotency keys?

If a POST request reached the server but the response was lost, a retry can create a second order or charge. An idempotency key is a unique value the client sends with the request. The server stores the result for that key and returns it on repeats, so the action happens once.

## 81: What is a circuit breaker?

It is a wrapper around a remote call that stops sending requests after many failures in a row. While it is open, calls fail fast with an error, so the remote service has time to recover. After a cooldown, it lets a trial request through and closes again if that succeeds.

## 82: How do you add a timeout to any promise?

Race the promise against a timer that rejects. Clear the timer when the original promise settles, so the process does not stay alive for no reason. Use this for work that does not accept an `AbortSignal`.

```js
function withTimeout(promise, ms) {
  let timer;
  const timeout = new Promise((_, reject) => {
    timer = setTimeout(() => reject(new Error("Timed out")), ms);
  });
  return Promise.race([promise, timeout]).finally(() => clearTimeout(timer));
}
```

## 83: How do you build a custom error class that carries an HTTP status?

Give the class a `status` and a stable `code` field, and extend `Error`. Your error middleware reads these fields to build the response. Use `Error.captureStackTrace` in the constructor so the stack starts at the place that created the error.

```js
class AppError extends Error {
  constructor(message, { status = 500, code = "INTERNAL" } = {}) {
    super(message);
    this.name = "AppError";
    this.status = status;
    this.code = code;
    Error.captureStackTrace(this, this.constructor);
  }
}
```

## 84: How do you map errors to HTTP responses?

In one error middleware, check your own error classes first, then known library errors, and send everything else as a 500. Keep a table from error code to status. Return the same JSON shape for every error so clients have one format to parse.

## 85: How do you keep stack traces out of production responses?

Do not include `err.stack` in the body of any response. Only send the message you chose for the client, plus a request ID that matches the log. If you use Express, check `NODE_ENV` in a development-only branch, not the other way around.

## 86: How does Express 5 treat async route handlers that throw?

Express 5 catches a rejected promise from an async handler and passes it to `next`. You can write `async (req, res) => { ... }` and throw normally. In Express 4 you needed a wrapper or `.catch(next)` for this.

## 87: Where should the Express error middleware go?

After all the routes and other middleware. Express runs middleware in the order it was added, so an error middleware placed before a route will never see that route's errors. Keep one error handler at the end of the app.

## 88: What is the difference between next(err) and throw in Express middleware?

In a synchronous middleware, both work. In an async function, a `throw` becomes a rejected promise, which Express 5 handles. `next(err)` always works, including in callbacks that Express does not wrap. Use `next(err)` inside callbacks such as event listeners.

## 89: How do you set an error handler in Fastify?

Call `fastify.setErrorHandler` with a function that takes `(error, request, reply)`. Set the status with `reply.code` and return the body. Fastify errors that have a `statusCode` property are sent with that status automatically.

```js
app.setErrorHandler((error, request, reply) => {
  const status = error.statusCode ?? 500;
  reply
    .code(status)
    .send({ message: status === 500 ? "Server error" : error.message });
});
```

## 90: What does express.json do with a body that is not valid JSON?

It calls `next` with an error whose `status` is `400` and whose `type` is `'entity.parse.failed'`. If you have no error middleware, Express sends a 400 response. You can use the `type` to return a clear message.

## 91: How do you detect a unique constraint violation from pg?

The `pg` driver puts the PostgreSQL error code on `err.code`. A unique violation has the code `'23505'`. Map it to a `409 Conflict` response, and let other database errors fall through to the 500 handler.

```js
try {
  await pool.query("INSERT INTO users (email) VALUES ($1)", [email]);
} catch (err) {
  if (err.code === "23505")
    throw new AppError("Email already used", { status: 409 });
  throw err;
}
```

## 92: What happens when a database connection drops while the app is idle?

A `pg` pool emits an `'error'` event on the pool when an idle client fails. If you do not listen for it, the process can crash. Add `pool.on('error', ...)` to log the error, and the pool will create a new client for the next query.

## 93: How do you log an error with pino?

Pass the error under the `err` key, so pino uses its serializer to write the type, message and stack as fields. Put the message as the second argument.

```js
import pino from "pino";

const logger = pino();

try {
  await chargeCard(order);
} catch (err) {
  logger.error({ err, orderId: order.id }, "Payment failed");
}
```

## 94: Why are structured logs better than plain text for errors?

Each log line is a JSON object with fixed fields, such as `level`, `code`, `requestId` and `err`. A log tool can filter by those fields and count errors by code. Plain text needs a regular expression for every query.

## 95: How do you add a request ID to every error log?

Use `AsyncLocalStorage` from `node:async_hooks`. Store the request ID in a middleware with `als.run`, then read it in the logger with `getStore()`. Every async call that starts inside the request can read the same value.

```js
import { AsyncLocalStorage } from "node:async_hooks";

export const requestContext = new AsyncLocalStorage();

app.use((req, res, next) => {
  requestContext.run({ requestId: crypto.randomUUID() }, next);
});
```

## 96: Why does a custom error call Error.captureStackTrace?

It removes the constructor frames from the top of the stack, so the trace starts where the error was made. The method also lets you choose which frames to skip. Most custom error classes call `Error.captureStackTrace(this, this.constructor)` in the constructor.

## 97: How do you print the cause chain of an error?

Walk `err.cause` in a loop and print each message. Node.js `util.inspect` also shows the causes, but a loop lets you format them for your own logs.

```js
function causeChain(err) {
  const lines = [];
  for (let e = err; e; e = e.cause) {
    lines.push(`${e.name}: ${e.message}`);
  }
  return lines;
}
```

## 98: What does util.inspect do with errors?

It formats an error with its stack, its extra properties and its `cause`. You can pass `depth` to limit how deep it goes into nested objects. Use it when you need a readable string for a log line that is not JSON.

## 99: What does --enable-source-maps do?

It makes stack traces point to the original source file and line, not the compiled output. This helps when you run TypeScript or a bundled build in production. Turn it on with `node --enable-source-maps app.js`.

## 100: How do you send an error to Sentry from Node.js?

Call `Sentry.init` once at startup with your DSN, then call `Sentry.captureException(err)` in your catch blocks. Add context with `Sentry.setTag` or `Sentry.setContext`. Most Sentry integrations also catch uncaught errors and unhandled rejections for you.

# Advanced Questions (101-150)

## 101: How do you shut down an HTTP server gracefully on SIGTERM?

Stop accepting new connections, let in-flight requests finish, then close the databases and exit. `server.close` stops the listener. Since Node.js 19, `server.close` also closes idle keep-alive connections, and `server.closeAllConnections` drops the rest. Put a timeout on the whole shutdown so a stuck request cannot block the exit.

```js
import { createServer } from "node:http";

const server = createServer(app);
server.listen(3000);

async function shutdown() {
  const forceExit = setTimeout(() => process.exit(1), 10_000);
  forceExit.unref();
  await new Promise((resolve) => server.close(resolve));
  await db.end();
  process.exit(0);
}

process.on("SIGTERM", shutdown);
process.on("SIGINT", shutdown);
```

## 102: Why does the order of shutdown steps matter?

Close the entry points first, such as the HTTP server and queue consumers, so no new work arrives. Then wait for work in progress. Only after that should you close the database pool and other shared resources. Closing the pool first makes in-flight requests fail with errors that look like real bugs.

## 103: Why do production Node.js services prefer crash and restart over trying to recover?

After an uncaught exception, the process state is not known to be good. Objects may be half updated, and listeners may be in a broken state. A process manager or container runtime starts a fresh copy, which is cheap and predictable. The app should log the error, close what it can and exit.

## 104: How do exit codes interact with systemd, Docker or Kubernetes?

These tools restart a process based on its exit status and their restart policy. A non-zero exit code counts as a failure and can trigger a restart or a crash loop back-off. Use `0` for a clean stop, such as on SIGTERM after a successful shutdown, and a non-zero code for a fatal error.

## 105: Why was the domain module deprecated, and what replaces it?

Domains tried to catch errors from async work by attaching a handler to a group of callbacks. They were hard to reason about and missed errors in some cases. Node.js recommends `AsyncLocalStorage` for context and explicit error handling with promises and `'error'` events for failures.

## 106: What are the pitfalls of AsyncLocalStorage for error context?

The store follows the async call chain that started inside `run`. A listener that was attached outside of the `run` call, or a connection pool that reuses a socket created in another request, may see the wrong store. Keep the store small, and do not rely on it for security decisions without testing the path.

## 107: How do you serialize a chain of causes for a log pipeline?

Walk `err.cause` and store each link as a plain object with `name`, `message`, `code` and a short stack. Do not store the raw `Error` objects, since many log serializers do not copy the `cause` field. Stop the loop at a fixed depth so a cycle in the chain cannot hang the logger.

## 108: When should you use AggregateError instead of a list of errors?

Use an `AggregateError` when a single operation failed for many reasons and the caller needs to see all of them. `Promise.any` already creates one. For a batch job where some items may fail, `Promise.allSettled` is often a better choice, because it keeps the results and the errors together in order.

## 109: What does Error.stackTraceLimit control?

It sets how many stack frames V8 records for each new error. The default is 10. Raising it helps when the origin is deep in a call chain, but it costs memory and time. You can set it at startup with `node --stack-trace-limit=50 app.js` or in code with `Error.stackTraceLimit = 50`.

## 110: How expensive is it to create an Error in a hot code path?

Creating an error captures the stack, which costs time and memory even when nothing reads it. A loop that throws and catches thousands of errors per second can slow down a service. Return result objects or sentinel values for expected outcomes, and keep `throw` for real failures.

## 111: Is try and catch slow in V8?

No. A `try` block that does not throw costs almost nothing in modern V8. The cost comes from throwing, which creates an error object and captures a stack trace. Measure with a benchmark before you rewrite code to avoid `try`.

## 112: What does --abort-on-uncaught-exception do?

It makes Node.js call `abort` when an uncaught exception happens, instead of exiting with code 1. The operating system then writes a core dump if core dumps are enabled. Use it on a staging copy to get a dump of the state at the crash, since it stops the process hard.

## 113: What is a diagnostic report, and how do you create one?

A diagnostic report is a JSON file that holds the stack, the heap summary, the libuv handles and the environment at the time of a fault. Turn it on with `--report-on-fatalerror` so one is written when Node.js crashes. You can also call `process.report.writeReport()` from code to dump the state for a hang.

## 114: How do you diagnose a heap out of memory crash?

The process aborts with `FATAL ERROR: ... JavaScript heap out of memory`. Check whether the heap limit is too low for the work, and raise it with `--max-old-space-size` in megabytes if the app needs more. If the heap grows over time, take heap snapshots and look for objects that should have been freed, such as listeners or cached errors.

## 115: How can error handling cause a memory leak?

A promise that never settles keeps everything it references alive, such as the request and its body. Adding an `'error'` or `'data'` listener per request without removing it grows the listener list. Error objects that store big request data in their fields also keep that data alive while the error is referenced in a cache or queue.

## 116: How does a for await loop clean up when the body throws?

When the loop body throws, the loop calls `return()` on the async iterator. That runs the iterator's `finally` blocks and releases its resources, such as a file handle or a database cursor. A `break` does the same. Write cleanup in `finally` inside the generator, not after the loop.

```js
import { open } from "node:fs/promises";

async function* lines(path) {
  const handle = await open(path);
  try {
    for await (const line of handle.readLines()) {
      yield line;
    }
  } finally {
    await handle.close();
  }
}
```

## 117: What happens when a listener throws in the middle of emit?

`emit` calls the listeners in order, and an exception stops the loop. The listeners after the throwing one do not run for that event, and the exception goes to the caller of `emit`. Make each listener catch its own failures, or use `captureRejections` for async listeners.

## 118: How do you propagate an error from an event emitter in a pipeline of services?

Emit an `'error'` event on the emitter, and let one listener at the top of the pipeline decide what to do. Attach an error listener to every emitter in the chain before it can fail. Make sure the handler closes the resources of the failed step, so the other steps stop.

## 119: What do process.emitWarning deprecation codes like DEP0005 mean?

Node.js assigns a `DEP` code to each deprecated API. A deprecation warning tells you the API will change or be removed. Run `node --throw-deprecation` in CI to turn these warnings into errors, so you find them before an upgrade. Use `--no-deprecation` only as a temporary fix.

## 120: How do you filter or log process warnings?

Listen to the `'warning'` event on `process`. Each warning has `name`, `message` and `code`. You can drop noisy warnings or send the rest to your logger instead of stderr.

```js
process.on("warning", (warning) => {
  if (warning.name === "DeprecationWarning") return;
  logger.warn({ name: warning.name, code: warning.code }, warning.message);
});
```

## 121: How do you test that a promise rejects with the right error?

Use `assert.rejects` with a validation object or a function that checks the fields. Match the `code` and the `message` you expect, so the test fails when a different error is thrown. Returning or awaiting the assertion is required, or the test passes before the check runs.

```js
import { test } from "node:test";
import assert from "node:assert/strict";

test("missing user rejects with NotFoundError", async () => {
  await assert.rejects(getUser("nope"), { name: "NotFoundError", status: 404 });
});
```

## 122: Why is a RegExp in assert.throws weaker than an object check?

A RegExp only matches the message text, so a change in the wording can pass or break the test for the wrong reason. An object check compares named fields such as `code` and `name`, which are part of the contract. Prefer the object form for errors that your code creates on purpose.

## 123: How do you cancel a retry loop that is waiting on a backoff timer?

Pass an `AbortSignal` to the timer from `timers/promises`. When the signal fires, the sleep rejects with an `AbortError`, and the loop stops without another attempt. Check `signal.aborted` at the top of each attempt as well.

## 124: How do you combine several cancel sources into one signal?

Use `AbortSignal.any([signalA, signalB])`, which is available since Node.js 20.3. It aborts when any of the input signals aborts, and it passes the reason along. Pass the combined signal to `fetch`, `spawn` and the timers so one cancel stops all the work.

```js
const signal = AbortSignal.any([request.signal, AbortSignal.timeout(3000)]);

const res = await fetch(url, { signal });
```

## 125: How do you pass a cancel into a child process and an HTTP call together?

Create one signal per request and pass it to both `execFile` and `fetch`. Both APIs reject with an `AbortError` when it fires, so one catch block can handle both. Keep the child process limited with `timeout` too, in case the signal is not wired up.

## 126: What happens to error objects sent between worker threads?

They are copied by the structured clone algorithm, so `message`, `name`, `stack` and `cause` may survive, but custom fields and prototype methods do not. Send a plain object with a `code` and a message, and rebuild the error on the other side. This keeps the contract clear and avoids class mismatches.

## 127: What does the messageerror event on a Worker mean?

It fires when a message from the worker cannot be deserialized, for example because it holds a value that cannot be cloned, such as a function. The message is dropped. Listen for it so the failure is logged and not silent.

## 128: How do you handle a crashed worker in the cluster module?

Listen for the `'exit'` event on `cluster`, which gives the dead worker and the exit code. Fork a replacement worker, but add a delay or a crash counter so one bad request cannot cause a fork storm. Log every exit with its code and signal.

```js
import cluster from "node:cluster";

cluster.on("exit", (worker, code, signal) => {
  logger.error({ pid: worker.process.pid, code, signal }, "Worker died");
  cluster.fork();
});
```

## 129: What should you do when a client aborts a streaming request?

The request emits `'aborted'` or `'close'` before the response is complete. Stop the upstream work, such as a database cursor or a second fetch, and release the resources. Do not write more data to the response, since the socket is gone.

## 130: How do you limit the size of a request body and what error do you return?

Set the `limit` option on the body parser, for example `express.json({ limit: '100kb' })`. When a body is larger, Express passes an error with `status` `413` and the type `'entity.too.large'`. Map that to a 413 response in your error handler.

## 131: How do you handle an upstream ECONNRESET on a keep-alive connection?

A pooled socket may have been closed by the server while it was idle, so the next request fails with `ECONNRESET`. Retry the request once on a new connection when the method is safe to repeat. Lower the keep-alive timeout on your client so it drops idle sockets before the server does.

## 132: Design a circuit breaker for an HTTP dependency.

Track the recent failure count and a state: closed, open or half-open. In closed state, pass calls through and count failures. When the count passes a threshold, open the breaker and fail calls at once with a clear error. After a cooldown, allow one trial call; close the breaker on success or reopen it on failure.

## 133: How do you handle messages that keep failing in a queue consumer?

Count the attempts for each message. After a fixed number of retries with backoff, move the message to a dead-letter queue and log it with its ID. Do not ack or drop it silently, and do not retry forever, because one bad message can block the queue.

## 134: How do you handle partial failures in a batch of async calls?

Use `Promise.allSettled` so one failure does not cancel the rest. Sort the results into successes and failures, retry only the failed items, and return a clear summary. Use `Promise.all` only when every item must succeed.

## 135: Why does pipeline destroy all streams on error?

If one stream fails, the others would wait for data that never comes, or keep a file or socket open. `pipeline` calls `destroy` on every stream in the chain, so each one releases its resources. Errors from the destroy step are attached to the first error, not lost.

## 136: How do you roll back a database transaction when an error happens?

Start the transaction on one client, run the queries on that client, and call `ROLLBACK` in the `catch` block. Release the client in `finally`, so the pool gets it back even if the rollback fails. Do not run the queries on the pool directly inside a transaction.

```js
const client = await pool.connect();
try {
  await client.query("BEGIN");
  await client.query(
    "UPDATE accounts SET balance = balance - 10 WHERE id = $1",
    [1],
  );
  await client.query("COMMIT");
} catch (err) {
  await client.query("ROLLBACK");
  throw err;
} finally {
  client.release();
}
```

## 137: How should errors cross a service boundary?

Define a small, stable error contract, such as an error code, a message for the caller and a request ID. Map internal errors to that contract at the edge of the service. Do not pass stack traces, SQL or internal class names to other services.

## 138: How do you keep sensitive data out of error messages?

Do not put tokens, passwords, full SQL or file contents into the message. Redact the fields before you log them, with a list of keys to drop. Check the messages from third-party libraries, since some of them include the request URL or the query.

## 139: Why can a rejected promise inside setInterval crash the process?

An interval callback is not awaited by anything, so its rejection has no handler and becomes an unhandled rejection. Wrap the body in `try` and `catch`, and log the error inside the callback. Otherwise one failed tick can exit the process.

## 140: What runs in the process exit event that you should not rely on?

Asynchronous work does not run in the `'exit'` handler. Timers, promises and socket writes are dropped once the event loop stops. Use the handler only for synchronous logging or cleanup, and do your async cleanup in the shutdown function before you call `process.exit`.

## 141: How do you test error handling in a Node.js service?

Inject failures on purpose. Mock `fetch` or the database client to reject with a `code` such as `ECONNRESET`, and check that the retry, the response and the log line are right. Also test the shutdown path by sending `SIGTERM` to a child process in the test.

## 142: How should you tag errors for monitoring?

Group by a stable code and the route or operation name, not by the message text. Messages with IDs or timestamps create a new group for every event, which makes alerts useless. Keep the error rate per code so a spike in one type shows up quickly.

## 143: How do monitoring tools group the same error?

Most tools build a fingerprint from the error type and the top frames of the stack. Two calls to the same line with different messages end up in one group. If you want a different grouping, set a custom fingerprint from the `code` and the operation name.

## 144: How does an error thrown from a native addon reach JavaScript?

Native code that uses N-API throws a JavaScript error object, which you can catch with `try` or a promise rejection like any other error. Check whether the addon sets a `code` field on its errors, since the native layer may not give you a stack for every failure. Read the addon's documentation for its error codes.

## 145: How do you avoid EMFILE when you process many files or sockets?

Use a concurrency limit, such as a queue that runs a fixed number of tasks at once. Close each file or socket in a `finally` block so it is returned even when the work fails. Check `ulimit -n` on the host if the limit seems low for your load.

## 146: A service's memory grows slowly after many errors. How do you investigate?

Look for growth in the number of listeners with `emitter.listenerCount` and in the number of pending promises. Take two heap snapshots a few minutes apart under load and compare them. Check whether error objects keep request data alive in a cache, a queue or a closure.

## 147: Intermittent ECONNRESET from an upstream service. What do you check?

Check the keep-alive settings on both sides and the idle timeout of the upstream load balancer. Look at whether the failing calls reuse pooled sockets. Add a retry for idempotent calls, and set a shorter idle timeout in the client than the upstream uses.

## 148: A route starts a background job without awaiting it, and sometimes the process exits. What is wrong?

The background promise has no handler, so any failure becomes an unhandled rejection and crashes the process. Attach a `.catch` that logs the error, or track the job in a queue with its own error handling. Do not let fire-and-forget work share the request's error path.

```js
app.post("/export", (req, res) => {
  runExport(req.body).catch((err) => logger.error({ err }, "Export failed"));
  res.status(202).end();
});
```

## 149: How do you deploy a new version without dropping requests during shutdown?

Mark the instance as not ready first, so the load balancer stops sending new traffic. Then send `SIGTERM`, close the server and wait for in-flight requests with a timeout. Start the new instance only after the old one has drained.

## 150: How would you design error handling for a new Node.js API?

Split errors into operational and programmer errors. Use custom error classes with stable codes and HTTP statuses, and one error middleware that maps them to a fixed response shape. Log every error with a request ID through a structured logger, add retries only for safe, transient failures, and handle `SIGTERM`, `unhandledRejection` and `uncaughtException` by logging, draining and exiting. Monitor error rates by code so you find the real problems quickly.
