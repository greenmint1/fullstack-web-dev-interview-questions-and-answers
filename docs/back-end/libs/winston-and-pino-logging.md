# Winston and Pino Logging Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about logging in Node.js with Winston and Pino: 50 easy, 50 moderate and 50 advanced. The answers target Winston 3.19.0 and Pino 10.x (10.4.0 was the latest Pino release when this file was written). Code examples use JavaScript and Node.js with `require`.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Winston?](#1-what-is-winston)
- [2: What is Pino?](#2-what-is-pino)
- [3: How do you install Winston and Pino?](#3-how-do-you-install-winston-and-pino)
- [4: What is a log level?](#4-what-is-a-log-level)
- [5: What are the default log levels in Winston?](#5-what-are-the-default-log-levels-in-winston)
- [6: What are the default log levels in Pino?](#6-what-are-the-default-log-levels-in-pino)
- [7: How do you create a basic logger with Winston?](#7-how-do-you-create-a-basic-logger-with-winston)
- [8: How do you create a basic logger with Pino?](#8-how-do-you-create-a-basic-logger-with-pino)
- [9: What does Pino print by default?](#9-what-does-pino-print-by-default)
- [10: What is a transport in Winston?](#10-what-is-a-transport-in-winston)
- [11: What is a transport in Pino?](#11-what-is-a-transport-in-pino)
- [12: What does the level option do in Winston?](#12-what-does-the-level-option-do-in-winston)
- [13: What does the level option do in Pino?](#13-what-does-the-level-option-do-in-pino)
- [14: How do you log an object with Winston?](#14-how-do-you-log-an-object-with-winston)
- [15: How do you log an object with Pino?](#15-how-do-you-log-an-object-with-pino)
- [16: Why does the order of arguments differ between Winston and Pino?](#16-why-does-the-order-of-arguments-differ-between-winston-and-pino)
- [17: What is the format option in Winston?](#17-what-is-the-format-option-in-winston)
- [18: How do you print logs as JSON with Winston?](#18-how-do-you-print-logs-as-json-with-winston)
- [19: How do you add a timestamp in Winston?](#19-how-do-you-add-a-timestamp-in-winston)
- [20: What is the defaultMeta option in Winston?](#20-what-is-the-defaultmeta-option-in-winston)
- [21: How do you write logs to a file with Winston?](#21-how-do-you-write-logs-to-a-file-with-winston)
- [22: How do you write logs to a file with Pino?](#22-how-do-you-write-logs-to-a-file-with-pino)
- [23: What is a child logger?](#23-what-is-a-child-logger)
- [24: How do you make a child logger in Winston?](#24-how-do-you-make-a-child-logger-in-winston)
- [25: How do you make a child logger in Pino?](#25-how-do-you-make-a-child-logger-in-pino)
- [26: How do you change the log level of a Winston logger at runtime?](#26-how-do-you-change-the-log-level-of-a-winston-logger-at-runtime)
- [27: How do you change the log level of a Pino logger at runtime?](#27-how-do-you-change-the-log-level-of-a-pino-logger-at-runtime)
- [28: Why would you check a level before building an expensive message?](#28-why-would-you-check-a-level-before-building-an-expensive-message)
- [29: What is the silent level in Pino?](#29-what-is-the-silent-level-in-pino)
- [30: How do you log an error with Winston?](#30-how-do-you-log-an-error-with-winston)
- [31: How do you log an error with Pino?](#31-how-do-you-log-an-error-with-pino)
- [32: What is a serializer in Pino?](#32-what-is-a-serializer-in-pino)
- [33: What is the message field in each library?](#33-what-is-the-message-field-in-each-library)
- [34: What is printf in Winston?](#34-what-is-printf-in-winston)
- [35: What is winston.format.simple used for?](#35-what-is-winstonformatsimple-used-for)
- [36: What is winston.format.colorize used for?](#36-what-is-winstonformatcolorize-used-for)
- [37: How do you use pino-pretty?](#37-how-do-you-use-pino-pretty)
- [38: Should you use pino-pretty in production?](#38-should-you-use-pino-pretty-in-production)
- [39: What is the default output stream for Pino?](#39-what-is-the-default-output-stream-for-pino)
- [40: What does the silent option do on a Winston transport?](#40-what-does-the-silent-option-do-on-a-winston-transport)
- [41: What does logger.end or logger.close do in Winston?](#41-what-does-loggerend-or-loggerclose-do-in-winston)
- [42: How do you remove a transport from a Winston logger?](#42-how-do-you-remove-a-transport-from-a-winston-logger)
- [43: What is the stream method on a Winston logger?](#43-what-is-the-stream-method-on-a-winston-logger)
- [44: What is a timer in Winston?](#44-what-is-a-timer-in-winston)
- [45: What does flush do in Pino?](#45-what-does-flush-do-in-pino)
- [46: Why can you lose logs when the process exits?](#46-why-can-you-lose-logs-when-the-process-exits)
- [47: What is the base option in Pino?](#47-what-is-the-base-option-in-pino)
- [48: How do you add a service name to every log line in Pino?](#48-how-do-you-add-a-service-name-to-every-log-line-in-pino)
- [49: How do you set a custom timestamp format in Pino?](#49-how-do-you-set-a-custom-timestamp-format-in-pino)
- [50: What is pino-http?](#50-what-is-pino-http)

### Moderate Questions (51-100)

- [51: How do you set the log level from an environment variable?](#51-how-do-you-set-the-log-level-from-an-environment-variable)
- [52: How do you send Winston logs to both the console and a file?](#52-how-do-you-send-winston-logs-to-both-the-console-and-a-file)
- [53: How do you send Pino logs to both stdout and a file?](#53-how-do-you-send-pino-logs-to-both-stdout-and-a-file)
- [54: Why does Pino run transports in a worker thread?](#54-why-does-pino-run-transports-in-a-worker-thread)
- [55: What is the difference between pino.transport and pino.destination?](#55-what-is-the-difference-between-pinotransport-and-pinodestination)
- [56: How do you know when a Pino transport is ready?](#56-how-do-you-know-when-a-pino-transport-is-ready)
- [57: How do you handle uncaught exceptions with Winston?](#57-how-do-you-handle-uncaught-exceptions-with-winston)
- [58: How do you handle unhandled promise rejections with Winston?](#58-how-do-you-handle-unhandled-promise-rejections-with-winston)
- [59: How do you log unhandled errors with Pino?](#59-how-do-you-log-unhandled-errors-with-pino)
- [60: How do you hide secrets in Pino output?](#60-how-do-you-hide-secrets-in-pino-output)
- [61: How do you choose the replacement text for redacted fields in Pino?](#61-how-do-you-choose-the-replacement-text-for-redacted-fields-in-pino)
- [62: How do you hide secrets in Winston?](#62-how-do-you-hide-secrets-in-winston)
- [63: What is the customLogLevel option in pino-http?](#63-what-is-the-customloglevel-option-in-pino-http)
- [64: How do you give each request an ID with pino-http?](#64-how-do-you-give-each-request-an-id-with-pino-http)
- [65: How do you write logs from a route handler with pino-http?](#65-how-do-you-write-logs-from-a-route-handler-with-pino-http)
- [66: How do you turn off the automatic request log lines in pino-http?](#66-how-do-you-turn-off-the-automatic-request-log-lines-in-pino-http)
- [67: How do you add fields to every log line for the current request in Pino?](#67-how-do-you-add-fields-to-every-log-line-for-the-current-request-in-pino)
- [68: How do you add a custom log level in Pino?](#68-how-do-you-add-a-custom-log-level-in-pino)
- [69: How do you change the name of the level field in Pino output?](#69-how-do-you-change-the-name-of-the-level-field-in-pino-output)
- [70: How do you rename the message key in Pino?](#70-how-do-you-rename-the-message-key-in-pino)
- [71: How do you add a field to every Winston log entry for one module?](#71-how-do-you-add-a-field-to-every-winston-log-entry-for-one-module)
- [72: What is the defaultMeta option used for in Winston?](#72-what-is-the-defaultmeta-option-used-for-in-winston)
- [73: How do you log the duration of an HTTP request in Winston?](#73-how-do-you-log-the-duration-of-an-http-request-in-winston)
- [74: Why should you use JSON logs in production?](#74-why-should-you-use-json-logs-in-production)
- [75: How do you avoid logging the same error twice?](#75-how-do-you-avoid-logging-the-same-error-twice)
- [76: How do you write Winston logs as one line of text for local use?](#76-how-do-you-write-winston-logs-as-one-line-of-text-for-local-use)
- [77: How do you choose Winston's format by environment?](#77-how-do-you-choose-winstons-format-by-environment)
- [78: How do you use winston.format.splat?](#78-how-do-you-use-winstonformatsplat)
- [79: What does winston.format.errors do?](#79-what-does-winstonformaterrors-do)
- [80: How do you rotate log files in Winston?](#80-how-do-you-rotate-log-files-in-winston)
- [81: What does the File transport maxsize option do?](#81-what-does-the-file-transport-maxsize-option-do)
- [82: How do you rotate log files in Pino?](#82-how-do-you-rotate-log-files-in-pino)
- [83: Why do many teams log to stdout instead of a file in containers?](#83-why-do-many-teams-log-to-stdout-instead-of-a-file-in-containers)
- [84: How do you send Winston logs to an HTTP endpoint?](#84-how-do-you-send-winston-logs-to-an-http-endpoint)
- [85: How do you send Pino logs to a remote service?](#85-how-do-you-send-pino-logs-to-a-remote-service)
- [86: How do you keep logs from one request together across services?](#86-how-do-you-keep-logs-from-one-request-together-across-services)
- [87: What is a correlation ID?](#87-what-is-a-correlation-id)
- [88: How does logging interact with OpenTelemetry?](#88-how-does-logging-interact-with-opentelemetry)
- [89: How do you test code that writes logs?](#89-how-do-you-test-code-that-writes-logs)
- [90: How do you check logs in a unit test with Winston?](#90-how-do-you-check-logs-in-a-unit-test-with-winston)
- [91: What is the difference between logger.info and logger.log in Winston?](#91-what-is-the-difference-between-loggerinfo-and-loggerlog-in-winston)
- [92: How do you choose the level for a message that comes from a variable in Pino?](#92-how-do-you-choose-the-level-for-a-message-that-comes-from-a-variable-in-pino)
- [93: Should you pass a full request object to a logger?](#93-should-you-pass-a-full-request-object-to-a-logger)
- [94: How do you log a user ID without logging the email address?](#94-how-do-you-log-a-user-id-without-logging-the-email-address)
- [95: What is log sampling?](#95-what-is-log-sampling)
- [96: How do you reduce the cost of debug logs in production?](#96-how-do-you-reduce-the-cost-of-debug-logs-in-production)
- [97: How do you flush Winston logs before a process exits?](#97-how-do-you-flush-winston-logs-before-a-process-exits)
- [98: How do you shut down a Pino logger cleanly?](#98-how-do-you-shut-down-a-pino-logger-cleanly)
- [99: What does pino.final do?](#99-what-does-pinofinal-do)
- [100: What are the most common logging mistakes in Node.js apps?](#100-what-are-the-most-common-logging-mistakes-in-nodejs-apps)

### Advanced Questions (101-150)

- [101: Why is Pino usually faster than Winston?](#101-why-is-pino-usually-faster-than-winston)
- [102: What is logform, and how does it relate to Winston?](#102-what-is-logform-and-how-does-it-relate-to-winston)
- [103: What does the info object look like in Winston?](#103-what-does-the-info-object-look-like-in-winston)
- [104: How do you write a custom transport for Winston?](#104-how-do-you-write-a-custom-transport-for-winston)
- [105: Why does a Winston transport error need an error listener?](#105-why-does-a-winston-transport-error-need-an-error-listener)
- [106: What happens when a Pino transport worker crashes?](#106-what-happens-when-a-pino-transport-worker-crashes)
- [107: What does sync mean in Pino destinations?](#107-what-does-sync-mean-in-pino-destinations)
- [108: How does Pino handle a slow destination?](#108-how-does-pino-handle-a-slow-destination)
- [109: What is fast-redact?](#109-what-is-fast-redact)
- [110: Why does redaction cost money in a hot path?](#110-why-does-redaction-cost-money-in-a-hot-path)
- [111: How does Pino handle objects with circular references?](#111-how-does-pino-handle-objects-with-circular-references)
- [112: What are the risks of logging an object with a getter that throws?](#112-what-are-the-risks-of-logging-an-object-with-a-getter-that-throws)
- [113: How do you prevent log injection?](#113-how-do-you-prevent-log-injection)
- [114: How do you keep PII out of logs at scale?](#114-how-do-you-keep-pii-out-of-logs-at-scale)
- [115: What is the difference between a logger and a log pipeline?](#115-what-is-the-difference-between-a-logger-and-a-log-pipeline)
- [116: How do you run a log shipper next to a Node.js app?](#116-how-do-you-run-a-log-shipper-next-to-a-nodejs-app)
- [117: How do you keep log volume under control in a busy service?](#117-how-do-you-keep-log-volume-under-control-in-a-busy-service)
- [118: How do you skip request log lines for some routes in pino-http?](#118-how-do-you-skip-request-log-lines-for-some-routes-in-pino-http)
- [119: How do you change the log level for one route or one user without a restart?](#119-how-do-you-change-the-log-level-for-one-route-or-one-user-without-a-restart)
- [120: How do you log a request body safely with pino-http?](#120-how-do-you-log-a-request-body-safely-with-pino-http)
- [121: How does a child logger affect performance?](#121-how-does-a-child-logger-affect-performance)
- [122: How do you pass a logger through a Node.js app without globals?](#122-how-do-you-pass-a-logger-through-a-nodejs-app-without-globals)
- [123: How do you handle logs in a cluster or with several worker processes?](#123-how-do-you-handle-logs-in-a-cluster-or-with-several-worker-processes)
- [124: How do you log errors that have a cause chain?](#124-how-do-you-log-errors-that-have-a-cause-chain)
- [125: What is the risk of logging inside a hot loop?](#125-what-is-the-risk-of-logging-inside-a-hot-loop)
- [126: When would you pick Winston over Pino?](#126-when-would-you-pick-winston-over-pino)
- [127: When would you pick Pino over Winston?](#127-when-would-you-pick-pino-over-winston)
- [128: Can you use both libraries in one app?](#128-can-you-use-both-libraries-in-one-app)
- [129: How do you migrate from Winston to Pino?](#129-how-do-you-migrate-from-winston-to-pino)
- [130: What do you check when you change the log format of a running service?](#130-what-do-you-check-when-you-change-the-log-format-of-a-running-service)
- [131: How do you set a logging standard for a team?](#131-how-do-you-set-a-logging-standard-for-a-team)
- [132: What fields should every production log line have?](#132-what-fields-should-every-production-log-line-have)
- [133: How do you version your log format?](#133-how-do-you-version-your-log-format)
- [134: How do you test that redaction works?](#134-how-do-you-test-that-redaction-works)
- [135: How do you handle logging in a serverless function?](#135-how-do-you-handle-logging-in-a-serverless-function)
- [136: What is a problem with logging in a function that freezes after the response?](#136-what-is-a-problem-with-logging-in-a-function-that-freezes-after-the-response)
- [137: How do you keep log lines from many services in one search?](#137-how-do-you-keep-log-lines-from-many-services-in-one-search)
- [138: How would you design logging for a service that handles payments?](#138-how-would-you-design-logging-for-a-service-that-handles-payments)
- [139: How would you debug a service that logs too little?](#139-how-would-you-debug-a-service-that-logs-too-little)
- [140: How would you debug a service that logs too much?](#140-how-would-you-debug-a-service-that-logs-too-much)
- [141: How do you handle a log transport that goes down during an outage?](#141-how-do-you-handle-a-log-transport-that-goes-down-during-an-outage)
- [142: Why should the logger never block request handling?](#142-why-should-the-logger-never-block-request-handling)
- [143: What is the trade-off between sync and async logging?](#143-what-is-the-trade-off-between-sync-and-async-logging)
- [144: How do you log with the highest safety on a hard crash?](#144-how-do-you-log-with-the-highest-safety-on-a-hard-crash)
- [145: How do you monitor the logger itself?](#145-how-do-you-monitor-the-logger-itself)
- [146: How do you handle logs for a Node.js worker thread?](#146-how-do-you-handle-logs-for-a-nodejs-worker-thread)
- [147: What should you check before you upgrade Pino or Winston to a new major version?](#147-what-should-you-check-before-you-upgrade-pino-or-winston-to-a-new-major-version)
- [148: How do you evaluate a logging library for a new project?](#148-how-do-you-evaluate-a-logging-library-for-a-new-project)
- [149: What would you do if your service logs a secret by mistake?](#149-what-would-you-do-if-your-service-logs-a-secret-by-mistake)
- [150: How would you explain Winston and Pino to a new developer?](#150-how-would-you-explain-winston-and-pino-to-a-new-developer)

---

# Easy Questions (1-50)

## 1: What is Winston?

Winston is a logging library for Node.js. It takes log messages from your code and sends them to one or more places, such as the console, a file or a remote service. It is one of the most widely used logging libraries in the Node.js world, and it has been in active use since version 3.

## 2: What is Pino?

Pino is a fast logging library for Node.js. It writes logs as JSON lines by default, and it is built to add as little work as possible to your app. Pino is often chosen for APIs and services where logging speed and low CPU use matter.

## 3: How do you install Winston and Pino?

Run `npm install winston` for Winston and `npm install pino` for Pino. Each package is installed from npm like any other dependency.

```bash
npm install winston
npm install pino
```

## 4: What is a log level?

A log level tells you how important a message is. Levels let you turn down noise in production and still see the messages that matter. Common levels are error, warn, info, debug and trace, from most severe to least severe.

## 5: What are the default log levels in Winston?

Winston uses npm-style levels by default: error (0), warn (1), info (2), http (3), verbose (4), debug (5) and silly (6). A lower number is more severe. The default level for a logger is `info`.

## 6: What are the default log levels in Pino?

Pino uses these levels: fatal (60), error (50), warn (40), info (30), debug (20) and trace (10). There is also a `silent` setting that turns logging off. The default level is `info`.

## 7: How do you create a basic logger with Winston?

Call `winston.createLogger` and pass the options you need, such as a level and a list of transports. The example below writes info and higher messages to the console.

```javascript
const winston = require("winston");

const logger = winston.createLogger({
  level: "info",
  transports: [new winston.transports.Console()],
});

logger.info("Server started");
```

## 8: How do you create a basic logger with Pino?

Call the `pino` function. It returns a logger object. By default, Pino writes JSON to standard output.

```javascript
const pino = require("pino");

const logger = pino({ level: "info" });

logger.info("Server started");
```

## 9: What does Pino print by default?

Pino prints one JSON object per line. Each line has fields such as `level` (as a number), `time` (a Unix timestamp in milliseconds), `pid`, `hostname`, `msg` and any extra fields you pass in.

## 10: What is a transport in Winston?

A transport is a destination for log messages. Winston has built-in transports such as `Console`, `File`, `Http` and `Stream`. You can add more than one transport to the same logger, so each message can go to several places.

## 11: What is a transport in Pino?

In Pino, a transport is a separate piece of code that receives log lines and does something with them, such as pretty printing or sending them to a service. Pino runs transports in a worker thread so that the main app thread stays fast.

## 12: What does the level option do in Winston?

The `level` option sets the lowest level the logger will write. For example, with `level: 'info'`, info, warn and error messages are written, but debug messages are skipped.

## 13: What does the level option do in Pino?

The `level` option has the same job in Pino. Messages below the set level are skipped. You can also change the level at runtime, for example with `logger.level = 'debug'`.

## 14: How do you log an object with Winston?

Pass a message string first and then an object with extra fields. Winston merges those fields into the log entry.

```javascript
logger.info("User signed in", { userId: 42, ip: "10.0.0.5" });
```

## 15: How do you log an object with Pino?

Pass the object first and the message second. Pino puts the fields of the object at the top level of the JSON line.

```javascript
logger.info({ userId: 42, ip: "10.0.0.5" }, "User signed in");
```

## 16: Why does the order of arguments differ between Winston and Pino?

Winston takes the message first and the metadata second. Pino takes the object first and the message second. This is a common source of bugs when people move code from one library to the other, so check the order when you switch.

## 17: What is the format option in Winston?

The `format` option controls how each log entry looks before it reaches the transports. You build a format with `winston.format` helpers, such as `json`, `simple`, `timestamp` and `printf`, and join them with `winston.format.combine`.

## 18: How do you print logs as JSON with Winston?

Set the logger format to `winston.format.json()`. Combine it with `timestamp` if you want a time on each entry.

```javascript
const logger = winston.createLogger({
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.json(),
  ),
  transports: [new winston.transports.Console()],
});
```

## 19: How do you add a timestamp in Winston?

Add `winston.format.timestamp()` to the format chain. It adds a `timestamp` field to each entry. You can pass `{ format: 'YYYY-MM-DD HH:mm:ss' }` to set the layout of the time string.

## 20: What is the defaultMeta option in Winston?

`defaultMeta` is an object that Winston adds to every log entry from that logger. A common use is a service name, such as `{ service: 'checkout-api' }`. It saves you from passing the same fields on every call.

## 21: How do you write logs to a file with Winston?

Add a `File` transport and give it a `filename`. You can also set a `level` on the transport so that only some messages go to that file.

```javascript
const logger = winston.createLogger({
  level: "info",
  transports: [
    new winston.transports.File({ filename: "logs/error.log", level: "error" }),
    new winston.transports.File({ filename: "logs/combined.log" }),
  ],
});
```

## 22: How do you write logs to a file with Pino?

Use `pino.destination` with a file path, or use the `pino/file` transport. `pino.destination` runs in the main thread, and `pino/file` runs in a worker thread.

```javascript
const pino = require("pino");

const logger = pino(pino.destination("./logs/app.log"));
```

## 23: What is a child logger?

A child logger adds fixed fields to every message it writes, on top of the parent logger's settings. It is useful for things like a request ID or a module name. Both libraries support child loggers.

## 24: How do you make a child logger in Winston?

Call `logger.child` with an object of fields. The child writes to the same transports as the parent and adds the fields to each entry.

```javascript
const requestLogger = logger.child({ requestId: "abc-123" });
requestLogger.info("Payment started");
```

## 25: How do you make a child logger in Pino?

Call `logger.child` with an object of bindings. Pino writes those bindings on each line the child logs.

```javascript
const dbLogger = logger.child({ module: "db" });
dbLogger.info("Connected");
```

## 26: How do you change the log level of a Winston logger at runtime?

Set the `level` property on the logger, for example `logger.level = 'debug';`. Winston checks the level for each call, so the change takes effect right away.

## 27: How do you change the log level of a Pino logger at runtime?

Set the `level` property on the logger, for example `logger.level = 'debug';`. Pino also lets you check a level before you build a message with `logger.isLevelEnabled('debug')`.

## 28: Why would you check a level before building an expensive message?

If building a message costs time, for example by serializing a large object, you can skip that work when the level is off. In Pino, use `if (logger.isLevelEnabled('debug')) { ... }`. In Winston, compare `logger.level` with the level you need in your own code.

## 29: What is the silent level in Pino?

Setting `level: 'silent'` turns off all logging. This is useful in tests where you do not want log output in the test results.

## 30: How do you log an error with Winston?

Pass the error to `logger.error`. If you want the stack trace in the output, add `winston.format.errors({ stack: true })` to the format chain before the JSON or printf format.

```javascript
const logger = winston.createLogger({
  format: winston.format.combine(
    winston.format.errors({ stack: true }),
    winston.format.json(),
  ),
  transports: [new winston.transports.Console()],
});

logger.error(new Error("Database is down"));
```

## 31: How do you log an error with Pino?

Put the error in an `err` field and add a message. Pino has a built-in serializer for the `err` key, so the name, message and stack are written as fields.

```javascript
try {
  throw new Error("Database is down");
} catch (err) {
  logger.error({ err }, "Could not load user");
}
```

## 32: What is a serializer in Pino?

A serializer is a function that turns a value into a plain object before Pino writes it. Pino includes serializers for `err`, `req` and `res`. You can add your own under the `serializers` option, for example to log only the user ID of a user object.

## 33: What is the message field in each library?

Winston stores the text of the log entry in a `message` field. Pino writes the text under `msg` in its JSON output. In Winston the message is the first argument; in Pino it is the last argument when you also pass an object.

## 34: What is printf in Winston?

`winston.format.printf` lets you write your own text layout. You pass a function that gets the log info object and returns a string.

```javascript
const logger = winston.createLogger({
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.printf(({ timestamp, level, message }) => {
      return `${timestamp} [${level}] ${message}`;
    }),
  ),
  transports: [new winston.transports.Console()],
});
```

## 35: What is winston.format.simple used for?

`winston.format.simple` prints a short text line like `info: message key=value`. It is useful for quick local output, but most production setups use JSON.

## 36: What is winston.format.colorize used for?

It adds color codes to the level in the output. It is useful when you read logs in a terminal. Use it for local development, and leave it out of production logs that go to a log collector.

## 37: How do you use pino-pretty?

`pino-pretty` is a separate package that formats Pino JSON as readable text. It is meant for local development. You can use it as a transport or pipe the app output into it.

```bash
node app.js | npx pino-pretty
```

## 38: Should you use pino-pretty in production?

No. Pretty printing costs CPU and makes logs harder for log tools to parse. Send raw JSON to stdout in production and let your log platform handle the display.

## 39: What is the default output stream for Pino?

Pino writes to standard output (stdout) by default. You can change this by passing a destination, such as a file or a stream.

## 40: What does the silent option do on a Winston transport?

Every Winston transport accepts a `silent` option. When it is `true`, the transport ignores all messages. This is a simple way to turn one destination off without removing it from the logger.

## 41: What does logger.end or logger.close do in Winston?

A Winston logger is a Node.js stream, so `logger.end()` ends it and no more messages are accepted. `logger.close()` cleans up the transports. Call one of them before the process exits if you need every message to be written first.

## 42: How do you remove a transport from a Winston logger?

Use `logger.remove(transport)` to remove one transport. You can also call `logger.clear()` to remove all transports. You can add a new one with `logger.add(transport)`.

## 43: What is the stream method on a Winston logger?

`logger.stream()` returns a readable stream of log entries. Other code can read from it, for example to send logs to a socket. It is less common than transports.

## 44: What is a timer in Winston?

Winston has `logger.startTimer()`. It returns an object with a `done()` method. When you call `done()`, Winston logs the time between the two calls.

```javascript
const timer = logger.startTimer();
// ... do some work
timer.done({ message: "Import finished" });
```

## 45: What does flush do in Pino?

`logger.flush()` writes out any log lines that are still waiting in the buffer. Call it before the process exits when you use an asynchronous destination, so you do not lose the last lines.

## 46: Why can you lose logs when the process exits?

If the logger writes asynchronously, lines may still be in a buffer when your code calls `process.exit()`. Use `logger.flush()` or wait for a transport to be ready before you exit. Pino's `pino.final` helper is also built for this case.

## 47: What is the base option in Pino?

The `base` option sets fields that appear on every log line. The default value includes `pid` and `hostname`. You can set `base: null` to remove those fields, or set your own object, such as `{ service: 'orders' }`.

## 48: How do you add a service name to every log line in Pino?

Pass it in the `base` option. The example below adds a `service` field to every line.

```javascript
const logger = pino({
  base: { service: "orders" },
});
```

## 49: How do you set a custom timestamp format in Pino?

Pass the `timestamp` option. Use `pino.stdTimeFunctions.isoTime` to write an ISO 8601 string instead of the default Unix time in milliseconds.

```javascript
const logger = pino({
  timestamp: pino.stdTimeFunctions.isoTime,
});
```

## 50: What is pino-http?

`pino-http` is a middleware for Express and other Node.js HTTP frameworks. It writes one log line for each request, with the method, URL, status code and response time. It also attaches a child logger to each request as `req.log`.

# Moderate Questions (51-100)

## 51: How do you set the log level from an environment variable?

Read `process.env.LOG_LEVEL` when you create the logger and fall back to a default. This lets you change the level per environment without code changes.

```javascript
const pino = require("pino");

const logger = pino({
  level: process.env.LOG_LEVEL || "info",
});
```

## 52: How do you send Winston logs to both the console and a file?

Add both transports to the `transports` array. Each message goes to every transport whose level allows it.

```javascript
const logger = winston.createLogger({
  level: "info",
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.json(),
  ),
  transports: [
    new winston.transports.Console(),
    new winston.transports.File({ filename: "logs/app.log" }),
  ],
});
```

## 53: How do you send Pino logs to both stdout and a file?

Use `pino.transport` with a `targets` array. Each target has its own `target`, `options` and `level`. Use `destination: 1` to write to stdout.

```javascript
const pino = require("pino");

const logger = pino({
  level: "debug",
  transport: {
    targets: [
      { target: "pino/file", level: "info", options: { destination: 1 } },
      {
        target: "pino/file",
        level: "error",
        options: { destination: "./logs/error.log", mkdir: true },
      },
    ],
  },
});
```

## 54: Why does Pino run transports in a worker thread?

Transports can do slow work, such as network calls or file formatting. Running them in a worker thread keeps that work off the main thread, so your request handlers are not blocked. Pino passes log lines to the worker through a shared buffer.

## 55: What is the difference between pino.transport and pino.destination?

`pino.transport` starts a transport in a worker thread and can use packages such as `pino-pretty`. `pino.destination` returns a stream that runs in the main thread and writes to a file or a file descriptor. Use `pino.destination` for simple, fast file output, and `pino.transport` when you need a transport package.

## 56: How do you know when a Pino transport is ready?

A transport starts up asynchronously. The stream that `pino.transport` returns emits a `ready` event once the worker has started. If you exit the process before it is ready, early log lines can be lost, so wait for that event in short-lived scripts and tests.

## 57: How do you handle uncaught exceptions with Winston?

Set `handleExceptions: true` on a transport, or pass `exceptionHandlers` to the logger. Winston then writes uncaught exceptions to those transports before the process exits.

```javascript
const logger = winston.createLogger({
  transports: [
    new winston.transports.Console(),
    new winston.transports.File({
      filename: "logs/exceptions.log",
      handleExceptions: true,
    }),
  ],
});
```

## 58: How do you handle unhandled promise rejections with Winston?

Set `handleRejections: true` on a transport, or pass `rejectionHandlers` to the logger. This works like exception handling but for rejected promises that have no `catch`.

## 59: How do you log unhandled errors with Pino?

Pino does not install global handlers for you. Add listeners for `uncaughtException` and `unhandledRejection` yourself, log the error with `logger.fatal`, and flush the logger before you exit.

```javascript
process.on("uncaughtException", (err) => {
  logger.fatal({ err }, "Uncaught exception");
  logger.flush();
  process.exit(1);
});
```

## 60: How do you hide secrets in Pino output?

Use the `redact` option. Pass a list of paths to the fields you want to hide. Pino replaces the values with `[Redacted]` by default.

```javascript
const logger = pino({
  redact: ["req.headers.authorization", "password", "user.creditCard"],
});

logger.info({ password: "hunter2" }, "Login attempt");
// The password field is written as [Redacted]
```

## 61: How do you choose the replacement text for redacted fields in Pino?

Use the object form of `redact` and set `censor`. You can also set `remove: true` to drop the field from the output completely.

```javascript
const logger = pino({
  redact: {
    paths: ["password", "req.headers.cookie"],
    censor: "***",
  },
});
```

## 62: How do you hide secrets in Winston?

Winston has no built-in redact option. You write a custom format that looks at `info` and replaces the sensitive values before the other formats run.

```javascript
const redactSecrets = winston.format((info) => {
  if (info.password) {
    info.password = "[REDACTED]";
  }
  return info;
});

const logger = winston.createLogger({
  format: winston.format.combine(redactSecrets(), winston.format.json()),
  transports: [new winston.transports.Console()],
});
```

## 63: What is the customLogLevel option in pino-http?

`customLogLevel` is a function that picks the level for each request log line from the status code and the error. For example, you can log 5xx responses as `error` and 4xx responses as `warn`.

```javascript
const pinoHttp = require("pino-http");

app.use(
  pinoHttp({
    logger,
    customLogLevel(req, res, err) {
      if (err || res.statusCode >= 500) return "error";
      if (res.statusCode >= 400) return "warn";
      return "info";
    },
  }),
);
```

## 64: How do you give each request an ID with pino-http?

Use the `genReqId` option. It receives the request and response, and it returns the ID you want. Return the value from the incoming header when it exists, and create a new UUID when it does not.

```javascript
const { randomUUID } = require("node:crypto");

app.use(
  pinoHttp({
    logger,
    genReqId(req, res) {
      const existing = req.headers["x-request-id"];
      if (existing) return existing;
      const id = randomUUID();
      res.setHeader("x-request-id", id);
      return id;
    },
  }),
);
```

## 65: How do you write logs from a route handler with pino-http?

Use `req.log` inside the handler. It is a child logger that already has the request ID and the request details. Do not use the top-level logger in handlers, because the lines would not carry the request ID.

```javascript
app.get("/orders/:id", (req, res) => {
  req.log.info({ orderId: req.params.id }, "Loading order");
  res.json({ ok: true });
});
```

## 66: How do you turn off the automatic request log lines in pino-http?

Set `autoLogging: false`. The middleware still attaches `req.log`, but it does not write a line for each request. Use this when you log requests in another place.

## 67: How do you add fields to every log line for the current request in Pino?

Use the `mixin` option together with `AsyncLocalStorage` from `node:async_hooks`. `mixin` runs on each log call and returns extra fields. Read the request store there and return the request ID.

```javascript
const { AsyncLocalStorage } = require("node:async_hooks");

const als = new AsyncLocalStorage();

const logger = pino({
  mixin() {
    const store = als.getStore();
    return store ? { requestId: store.requestId } : {};
  },
});
```

## 68: How do you add a custom log level in Pino?

Use the `customLevels` option to give a name a number. Then call the method with that name. Pick numbers that fit between the built-in levels.

```javascript
const logger = pino({
  customLevels: { audit: 35 },
});

logger.audit({ userId: 7 }, "Role changed");
```

## 69: How do you change the name of the level field in Pino output?

Use the `formatters.level` option. It receives the level label and the number, and it returns an object. Return `{ level: label }` to write the label as a string instead of a number.

```javascript
const logger = pino({
  formatters: {
    level(label) {
      return { level: label };
    },
  },
});
```

## 70: How do you rename the message key in Pino?

Set the `messageKey` option. For example, `messageKey: 'message'` writes the text under `message` instead of `msg`. Use this when your log platform expects a different field name.

## 71: How do you add a field to every Winston log entry for one module?

Use `logger.child` with the module name. The child logger adds that field to each entry. This is the Winston version of a Pino child logger.

```javascript
const paymentsLog = logger.child({ module: "payments" });
paymentsLog.info("Charge created");
```

## 72: What is the defaultMeta option used for in Winston?

`defaultMeta` adds fixed fields to every log entry from that logger without creating a child. It is a good place for the service name and the environment. Use `child` when you need different fields in different parts of the code.

## 73: How do you log the duration of an HTTP request in Winston?

Start a timer when the request begins and log the time when it ends. You can use `logger.startTimer()` or read `process.hrtime.bigint()` and compute the difference. Log the status code and the path with the duration.

## 74: Why should you use JSON logs in production?

JSON gives each field a name and a type, so log tools can filter and search on any field. Text lines need parsing rules that break when the format changes. Both Winston and Pino can write JSON with a few options.

## 75: How do you avoid logging the same error twice?

Log an error once at the place where you handle it, not in every function it passes through. Rethrowing and logging at each layer creates duplicate lines. Pass the error object with the context to one log call.

## 76: How do you write Winston logs as one line of text for local use?

Combine `timestamp`, `colorize` and `printf` in the format. This gives a readable line in the terminal, and you can switch to the JSON format in production with a single change.

```javascript
const devFormat = winston.format.combine(
  winston.format.colorize(),
  winston.format.timestamp(),
  winston.format.printf(({ timestamp, level, message, ...rest }) => {
    const extra = Object.keys(rest).length ? JSON.stringify(rest) : "";
    return `${timestamp} ${level}: ${message} ${extra}`.trim();
  }),
);
```

## 77: How do you choose Winston's format by environment?

Read `process.env.NODE_ENV` and pick the format. For example, use the text format when `NODE_ENV` is `development` and the JSON format for everything else. Keep the choice in one module so the rest of the code does not care.

## 78: How do you use winston.format.splat?

`splat` lets you use printf-style placeholders in the message, such as `%s` or `%d`. Winston 3 no longer does this by default, so you need to add `winston.format.splat()` to the format chain.

```javascript
const logger = winston.createLogger({
  format: winston.format.combine(winston.format.splat(), winston.format.json()),
  transports: [new winston.transports.Console()],
});

logger.info("User %s logged in from %s", "ana", "10.0.0.5");
```

## 79: What does winston.format.errors do?

It takes an `Error` object and copies its message and stack into the log entry. Without it, an error object may appear as an empty object in the output. Add `{ stack: true }` to keep the stack trace.

## 80: How do you rotate log files in Winston?

Winston's `File` transport can cap a file size with `maxsize` and keep a set number of files with `maxFiles`. For daily rotation, most teams use the community package `winston-daily-rotate-file`, which is a separate install.

## 81: What does the File transport maxsize option do?

When the file reaches `maxsize` bytes, Winston starts a new file. With `maxFiles`, it removes the oldest file once the limit is reached. Set both to keep disk use under control.

```javascript
new winston.transports.File({
  filename: "logs/app.log",
  maxsize: 5 * 1024 * 1024,
  maxFiles: 5,
});
```

## 82: How do you rotate log files in Pino?

Pino does not rotate files by itself. Run a separate tool such as `logrotate` on the host, or use a rotating transport package from npm. In containers, most teams skip files and write to stdout, then let the platform handle storage.

## 83: Why do many teams log to stdout instead of a file in containers?

Container platforms such as Kubernetes and Docker collect stdout and stderr for you. A file inside a container is lost when the container restarts, and it needs its own rotation. Stdout keeps the setup simple.

## 84: How do you send Winston logs to an HTTP endpoint?

Use the `Http` transport. Pass the host, port, path and whether to use SSL. The transport sends each log entry as a POST request to that address.

```javascript
new winston.transports.Http({
  host: "logs.example.internal",
  port: 8080,
  path: "/ingest",
  ssl: true,
});
```

## 85: How do you send Pino logs to a remote service?

You can write a transport that forwards each line, or use an existing transport package for your log service. Many services also accept stdout, so a sidecar or agent can read the JSON lines and forward them. Check the transport package's docs for its options.

## 86: How do you keep logs from one request together across services?

Pass a request ID in a header, such as `x-request-id`, and log it on every line. Forward the same header on outgoing calls. Then you can search by that ID across all services.

## 87: What is a correlation ID?

A correlation ID is a value that ties together all the log lines for one piece of work, such as one user request or one job. It is often a UUID created at the edge of the system. Logging it on every line makes tracing easier.

## 88: How does logging interact with OpenTelemetry?

OpenTelemetry can attach the trace ID and span ID to log lines so you can link logs to traces. You add those IDs with a Winston format or a Pino `mixin`. Check the current instrumentation package docs for the exact setup.

## 89: How do you test code that writes logs?

Set the level to `silent` in tests so the output does not clutter the test runner. If a test checks logs, inject the logger as an argument or a module and replace it with a fake that records calls.

## 90: How do you check logs in a unit test with Winston?

Add a custom transport that keeps the entries in an array, and check that array in the test. You can also pass a small fake object with the methods your code calls, instead of the real logger.

## 91: What is the difference between logger.info and logger.log in Winston?

`logger.info('text')` is a shortcut for `logger.log('info', 'text')`. Use `logger.log` when the level comes from a variable. You can also pass an object, such as `logger.log({ level: 'info', message: 'text' })`.

## 92: How do you choose the level for a message that comes from a variable in Pino?

Call the level method by name, such as `logger[level](...)`, but only after you check that the name is one of the levels you allow. Do not pass a name from user input straight into that call. `logger.level` is the threshold for the whole logger and is a different thing.

## 93: Should you pass a full request object to a logger?

No. A request object holds headers, cookies and body data that can contain secrets and personal data. Use a serializer that picks only the fields you need, such as the method, URL and ID.

## 94: How do you log a user ID without logging the email address?

Log the user ID field only, and do not pass the whole user object. If you must include an email address, hash it or redact it with the `redact` option in Pino or a custom format in Winston.

## 95: What is log sampling?

Sampling means you write only a share of messages, such as one in ten debug lines, to lower the cost of logs. Winston and Pino do not sample by default. You add the logic in your own code or in the log pipeline.

## 96: How do you reduce the cost of debug logs in production?

Set the production level to `info` or `warn` and turn on debug logging only when you need it. You can also sample debug lines, or change the level at runtime for one service with an admin endpoint.

## 97: How do you flush Winston logs before a process exits?

Call `logger.end()` and wait for the `finish` event on the logger, or call `logger.close()` and wait for the transports to close. Do this in a shutdown handler for `SIGTERM` so the last messages are written.

## 98: How do you shut down a Pino logger cleanly?

Call `logger.flush()` in the shutdown handler, and wait for the process to exit. When you use `pino.final`, its callback gets a logger that you can use to write the last lines, and it runs on exit and error events.

## 99: What does pino.final do?

`pino.final(logger, handler)` adds listeners for process exit and error events. It gives your handler a logger to write final lines, such as "server stopping". Use it when you want those lines to be written before the process ends.

## 100: What are the most common logging mistakes in Node.js apps?

Common mistakes include logging secrets, logging full request bodies, using `console.log` in some files and a logger in others, forgetting to flush a transport, using debug level in production, and logging the same error at every layer. Fix these by using one logger module, one format per environment and a redaction plan.

# Advanced Questions (101-150)

## 101: Why is Pino usually faster than Winston?

Pino does less work per log call. It writes JSON directly, uses a fast serializer for the object, and moves transport work to a worker thread. Winston builds each entry as a Node.js object and passes it through a chain of formats and streams, which adds overhead. The gap depends on your app, so measure your own workload before you decide.

## 102: What is logform, and how does it relate to Winston?

logform is the package that provides Winston's format system. Each format receives an `info` object and returns a new or changed one. `winston.format.*` comes from logform, and custom formats follow the same contract.

## 103: What does the info object look like in Winston?

It is a plain object with at least `level` and `message`. It can have other fields from metadata and from `defaultMeta`. Winston also stores the level under a symbol key, so formats can read the level without relying on the string field alone.

## 104: How do you write a custom transport for Winston?

Extend `winston-transport` and implement a `log(info, callback)` method. Call `this.emit('logged', info)` after the write and call `callback()` when done. Do not forget the callback, or the logger will wait forever.

```javascript
const Transport = require("winston-transport");

class ArrayTransport extends Transport {
  constructor(opts = {}) {
    super(opts);
    this.entries = [];
  }

  log(info, callback) {
    this.entries.push(info);
    this.emit("logged", info);
    callback();
  }
}
```

## 105: Why does a Winston transport error need an error listener?

A transport is a stream, and an `error` event on a stream with no listener throws. This can crash the process. Attach `transport.on('error', ...)` for file and network transports, so one failed write does not stop the app.

## 106: What happens when a Pino transport worker crashes?

The worker runs in its own thread, so a crash there can stop the transport and lose lines that were still queued. Listen for errors on the transport stream, and plan for restarts in your process manager. Keep transport code small and tested, because it runs outside the main request flow.

## 107: What does sync mean in Pino destinations?

With `sync: true`, each write blocks until the data is handed to the OS. This avoids lost lines when the process exits suddenly, but it makes each log call slower. Asynchronous writes are faster and need `flush` or `pino.final` on shutdown.

## 108: How does Pino handle a slow destination?

Pino writes through a buffer. When the buffer fills up with an asynchronous destination, the write may be dropped or delayed depending on the stream and its settings. In practice, slow disk or network output is the cause, so keep the destination fast and watch for dropped lines.

## 109: What is fast-redact?

`fast-redact` is the package Pino uses to build its redact function. It compiles the redaction paths into a function once, so the cost per log call is low. Wildcards and nested paths are supported.

## 110: Why does redaction cost money in a hot path?

Each log call with redaction runs the redact function on the object. Long path lists and large objects add work. Keep the redact list short and log only the fields you need, so the cost stays small.

## 111: How does Pino handle objects with circular references?

Pino does not throw on circular objects, so one bad object does not crash the log call. You still should not log large object graphs, because the output gets big and hard to read.

## 112: What are the risks of logging an object with a getter that throws?

The serializer may call the getter during logging, and the error can break the log call. Serialize the object yourself with a function that picks plain fields before you log it, so the logger never touches the risky getter.

## 113: How do you prevent log injection?

Log values can contain newline characters, which can fake extra log lines in plain text logs. JSON output escapes newlines, which solves this for most setups. Also avoid building log messages with string concatenation from user input, and pass user data as fields instead.

## 114: How do you keep PII out of logs at scale?

Use a shared logger module with a redact list that covers the common fields, such as passwords, tokens and card numbers. Add tests that check the redact list. Review logs in a staging environment, and add a rule to your log pipeline that drops matching fields as a second layer.

## 115: What is the difference between a logger and a log pipeline?

The logger runs in your process and turns events into lines. A log pipeline is the set of tools that collect, parse, route, store and search those lines. Winston and Pino only cover the first part. Tools such as Fluent Bit or Vector cover the second part.

## 116: How do you run a log shipper next to a Node.js app?

Your app writes JSON lines to stdout or a file. A shipper such as Fluent Bit reads those lines and sends them to a store. The app does not need network code for logging, and a slow store does not block the app's request path.

## 117: How do you keep log volume under control in a busy service?

Use `info` or `warn` in production, sample high-volume success logs, and skip logging full bodies. Turn off request lines for noisy routes, such as health checks, with pino-http's `autoLogging` option. Set retention rules in the store so old data is removed on a schedule.

## 118: How do you skip request log lines for some routes in pino-http?

Pass `autoLogging` as an object with an `ignore` function. The function gets the request, and when it returns `true`, pino-http writes no automatic line for that request. Health checks are the usual example.

```javascript
app.use(
  pinoHttp({
    logger,
    autoLogging: {
      ignore: (req) => req.url === "/health",
    },
  }),
);
```

## 119: How do you change the log level for one route or one user without a restart?

Read a per-request flag, such as a header or a user role, and create a child logger with a different level in the middleware. Another option is an admin endpoint that sets the level on the root logger. Protect the endpoint, because it can expose data.

## 120: How do you log a request body safely with pino-http?

Do not log the body by default. Use a serializer that copies only the safe fields, and redact the password and token fields. Limit the size of the body that you log, so large uploads do not fill your storage.

## 121: How does a child logger affect performance?

Creating a child logger is cheap in Pino, because the child reuses the parent's settings and adds its bindings. Creating one per request is a common pattern. Avoid creating a child on every log call inside a tight loop, since it adds allocation work.

## 122: How do you pass a logger through a Node.js app without globals?

Create the logger in one module and pass it in through function arguments or a dependency container. Each module can take a child logger with its own name. This keeps tests simple, because you can pass a silent logger.

## 123: How do you handle logs in a cluster or with several worker processes?

Each process writes its own lines, so keep the process ID or worker ID in the fields. Pino adds `pid` by default. In Winston, add `process.pid` in `defaultMeta`. Your log store then groups lines by process.

## 124: How do you log errors that have a cause chain?

Node.js errors can have a `cause` property. Check whether your Pino version's `err` serializer writes the cause. If it does not, log `err.cause` as its own field. In Winston, the built-in `errors` format may not include the cause, so add it with a custom format or log it as a separate field.

## 125: What is the risk of logging inside a hot loop?

Each log call costs time and adds output. Inside a loop that runs many times per request, this can slow the service and fill storage. Log a summary after the loop, or sample the lines, instead of one line per item.

## 126: When would you pick Winston over Pino?

Pick Winston when you need many transport types built in, a format pipeline that you change often, or when your team already has Winston code and formats that work. Winston is also a good fit when speed of logging is not the main concern. Pino is the better choice for high-volume services where log cost and latency matter most.

## 127: When would you pick Pino over Winston?

Pick Pino for APIs and services that log a lot, when you want JSON lines with little overhead, and when you use pino-http for request logs. Pino also fits well in container setups where logs go to stdout and a shipper reads them.

## 128: Can you use both libraries in one app?

You can, but it is usually a bad idea. Two logging libraries mean two formats, two sets of levels and two places to configure redaction. If you must mix them during a migration, bridge them at one point in the code and plan to remove the old one.

## 129: How do you migrate from Winston to Pino?

Map the levels, since Winston uses numbers from 0 to 6 and Pino uses 10 to 60. Change the argument order, since Winston takes the message first and Pino takes the object first. Replace the transports with Pino transports or stdout. Move formats into Pino's `formatters`, `timestamp` and `messageKey` options, and rebuild redaction with the `redact` option.

## 130: What do you check when you change the log format of a running service?

Check the log store and dashboards. Field names, types and the time format often change. Alerts that match a field name or a level string can stop working. Run both formats side by side for a short time, and update the dashboards before you switch.

## 131: How do you set a logging standard for a team?

Write a short guide that covers the library, the required fields, the level rules, the redaction list and the JSON format. Put the logger in a shared module. Add a lint rule that bans `console.log` in app code, and review log output in code review.

## 132: What fields should every production log line have?

A timestamp, a level, a message, a service name, an environment name, a version, and a request or correlation ID when the line is part of a request. Keep field names the same across services so one query works everywhere.

## 133: How do you version your log format?

Add a field such as `logVersion` or use the service version as a field. When you change field names or types, bump the version. This lets your log pipeline handle old and new lines during a rollout.

## 134: How do you test that redaction works?

Write a test that logs an object with known secret values and checks that the output does not contain them. Run the test on every redact path in your list. Add the test to CI, so a change to the list cannot remove a path without failing the build.

## 135: How do you handle logging in a serverless function?

Log to stdout in JSON. Use `pino` with a level from the environment. Flush the logger before the function returns, since the runtime may freeze the process after the response. Avoid file transports, because the file system is temporary.

## 136: What is a problem with logging in a function that freezes after the response?

The runtime can stop the process as soon as the handler returns. If the logger has buffered lines, those lines can be lost or written late. Call `flush` before returning, or use a synchronous destination for the last lines.

## 137: How do you keep log lines from many services in one search?

Use the same field names, the same time format and the same level names in every service. Add a service name and an environment field. Send the output to one log store, and use the correlation ID to join lines across services.

## 138: How would you design logging for a service that handles payments?

Log each payment event with a payment ID, an amount, a currency and a status. Never log card numbers, tokens or full customer records. Redact fields that may slip in, such as `cardNumber` and `authorization`. Keep the audit trail in a separate store with a longer retention policy and strict access control.

## 139: How would you debug a service that logs too little?

Check the level in the running process, since an environment variable may still set `warn`. Confirm that the transport is working and that lines are reaching the store. Add a temporary debug line with a request ID to see the path the code takes. Turn on debug logs for one service or one route, not the whole fleet.

## 140: How would you debug a service that logs too much?

Find the top sources of lines with a query on the logger name or module field. Move the noisy lines to `debug`, sample them, or remove them. Check for loops that log on every item, and log a summary instead.

## 141: How do you handle a log transport that goes down during an outage?

Keep the app running and let the transport fail without stopping the request path. Use a buffer with a size limit, and drop the oldest lines when the buffer is full. Alert on dropped line counts, so the team knows logs are missing.

## 142: Why should the logger never block request handling?

A blocked logger slows every request that logs. This is a common cause of latency spikes during an outage of a log service. Use an asynchronous destination, a bounded buffer and a shipper that runs outside the app.

## 143: What is the trade-off between sync and async logging?

Sync logging is simpler and loses fewer lines when a process crashes, but it can block the event loop when the output is slow. Async logging keeps the event loop free but can lose buffered lines on a hard crash. For most web services, async with a flush on shutdown is the usual choice.

## 144: How do you log with the highest safety on a hard crash?

Write each line with a synchronous destination, or write the crash reason with `fs.writeSync` to a file before the process ends. Use `process.on('exit')` for the last synchronous message. Keep this code short, because the process is already in a bad state.

## 145: How do you monitor the logger itself?

Count lines per level and per service, measure the time spent in log calls, and alert when a service stops sending lines. A sudden drop in lines can mean the logger is broken, and a sudden rise can mean an error loop.

## 146: How do you handle logs for a Node.js worker thread?

Each worker thread has its own logger instance, since the Pino logger is not shared across threads. Pass the worker name in the fields. If you need one destination for all threads, send lines to the main thread or to stdout and let the shipper collect them.

## 147: What should you check before you upgrade Pino or Winston to a new major version?

Read the upgrade notes for changed defaults, removed options and new Node.js version requirements. Run the test suite and check the output format in a staging environment. Pay special attention to redaction, level names and the transport setup, since those are the areas most likely to change.

## 148: How do you evaluate a logging library for a new project?

Check the maintenance status, the release history, the transport options, the support for your log store and the performance under your load. Test redaction and error output. Choose the one that your team can read and operate, not only the one with the best benchmark.

## 149: What would you do if your service logs a secret by mistake?

Rotate the secret first, since the logs may already be copied. Remove or purge the affected lines from the log store as your policy allows. Add the field to the redact list, add a test, and find the code that logged it. Write a short incident note for the team.

## 150: How would you explain Winston and Pino to a new developer?

Winston is a flexible logger with many transports and a format system that you build with `winston.format`. Pino is a fast JSON logger that does less work per call, runs transports in worker threads, and has built-in request logging through pino-http. Both can log to the console, a file or a remote service. Pick one, set up one shared logger module, and write the same fields and levels in every service.
