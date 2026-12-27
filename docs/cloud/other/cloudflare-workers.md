# Cloudflare Workers Interview Questions and Answers

_Last updated: December 8, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target Wrangler 4 and the current Workers runtime. Config examples use `wrangler.jsonc` with a `compatibility_date` of `2026-12-01`, and code examples are JavaScript ES modules.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Cloudflare Workers?](#1-what-is-cloudflare-workers)
- [2: How is a Worker different from a traditional server?](#2-how-is-a-worker-different-from-a-traditional-server)
- [3: What is a V8 isolate and why does it matter for Workers?](#3-what-is-a-v8-isolate-and-why-does-it-matter-for-workers)
- [4: What does a minimal Worker look like?](#4-what-does-a-minimal-worker-look-like)
- [5: What are the three arguments passed to the fetch handler?](#5-what-are-the-three-arguments-passed-to-the-fetch-handler)
- [6: What is the env object?](#6-what-is-the-env-object)
- [7: What is ctx.waitUntil used for?](#7-what-is-ctxwaituntil-used-for)
- [8: What is Wrangler?](#8-what-is-wrangler)
- [9: How do you create a new Worker project?](#9-how-do-you-create-a-new-worker-project)
- [10: What is wrangler.jsonc?](#10-what-is-wranglerjsonc)
- [11: What is compatibility_date?](#11-what-is-compatibility_date)
- [12: What are compatibility_flags?](#12-what-are-compatibility_flags)
- [13: What does the nodejs_compat flag do?](#13-what-does-the-nodejs_compat-flag-do)
- [14: How do you run a Worker on your machine?](#14-how-do-you-run-a-worker-on-your-machine)
- [15: How do you deploy a Worker?](#15-how-do-you-deploy-a-worker)
- [16: How do you see live logs from a deployed Worker?](#16-how-do-you-see-live-logs-from-a-deployed-worker)
- [17: What are the ways to reach a Worker over HTTP?](#17-what-are-the-ways-to-reach-a-worker-over-http)
- [18: What is a Cron Trigger?](#18-what-is-a-cron-trigger)
- [19: How do you set plain environment variables?](#19-how-do-you-set-plain-environment-variables)
- [20: How do you store secrets?](#20-how-do-you-store-secrets)
- [21: What does wrangler types do?](#21-what-does-wrangler-types-do)
- [22: What is Workers KV?](#22-what-is-workers-kv)
- [23: How do you read and write a KV value?](#23-how-do-you-read-and-write-a-kv-value)
- [24: What is R2?](#24-what-is-r2)
- [25: How do you store and read an object in R2?](#25-how-do-you-store-and-read-an-object-in-r2)
- [26: What is D1?](#26-what-is-d1)
- [27: How do you query a D1 database?](#27-how-do-you-query-a-d1-database)
- [28: What are Durable Objects?](#28-what-are-durable-objects)
- [29: What is a Queue?](#29-what-is-a-queue)
- [30: How do you send a message to a queue?](#30-how-do-you-send-a-message-to-a-queue)
- [31: What is Workers AI?](#31-what-is-workers-ai)
- [32: What is Vectorize?](#32-what-is-vectorize)
- [33: What is Hyperdrive?](#33-what-is-hyperdrive)
- [34: What are Static Assets in Workers?](#34-what-are-static-assets-in-workers)
- [35: Which web standard APIs can I use in a Worker?](#35-which-web-standard-apis-can-i-use-in-a-worker)
- [36: How do you return JSON from a Worker?](#36-how-do-you-return-json-from-a-worker)
- [37: How do you read a JSON request body?](#37-how-do-you-read-a-json-request-body)
- [38: How do you read query string values?](#38-how-do-you-read-query-string-values)
- [39: What is a service binding?](#39-what-is-a-service-binding)
- [40: How do you call another Worker with a service binding?](#40-how-do-you-call-another-worker-with-a-service-binding)
- [41: What are the request limits on the free plan?](#41-what-are-the-request-limits-on-the-free-plan)
- [42: What are the CPU time limits on the Paid plan?](#42-what-are-the-cpu-time-limits-on-the-paid-plan)
- [43: What is the difference between Workers and Pages?](#43-what-is-the-difference-between-workers-and-pages)
- [44: How do you return a 404 response?](#44-how-do-you-return-a-404-response)
- [45: What is passThroughOnException?](#45-what-is-passthroughonexception)
- [46: What is a binding?](#46-what-is-a-binding)
- [47: What is the difference between a route and a custom domain?](#47-what-is-the-difference-between-a-route-and-a-custom-domain)
- [48: How do you handle different HTTP methods?](#48-how-do-you-handle-different-http-methods)
- [49: What is Hono and why do Workers developers use it?](#49-what-is-hono-and-why-do-workers-developers-use-it)
- [50: What does the observability setting do in the config?](#50-what-does-the-observability-setting-do-in-the-config)

### Moderate Questions (51-100)

- [51: How do you run code on a schedule with a Cron Trigger?](#51-how-do-you-run-code-on-a-schedule-with-a-cron-trigger)
- [52: How do you declare Cron Triggers in the config?](#52-how-do-you-declare-cron-triggers-in-the-config)
- [53: How does a Worker consume a queue?](#53-how-does-a-worker-consume-a-queue)
- [54: How do you bind a queue as a consumer?](#54-how-do-you-bind-a-queue-as-a-consumer)
- [55: What do max_batch_size and max_batch_timeout control?](#55-what-do-max_batch_size-and-max_batch_timeout-control)
- [56: What happens to a message that keeps failing?](#56-what-happens-to-a-message-that-keeps-failing)
- [57: How do you send many messages to a queue at once?](#57-how-do-you-send-many-messages-to-a-queue-at-once)
- [58: How consistent is Workers KV?](#58-how-consistent-is-workers-kv)
- [59: What is cacheTtl in KV reads?](#59-what-is-cachettl-in-kv-reads)
- [60: How do you list KV keys and store metadata?](#60-how-do-you-list-kv-keys-and-store-metadata)
- [61: How do you upload large files to R2?](#61-how-do-you-upload-large-files-to-r2)
- [62: How do you let a client download from R2 without making the bucket public?](#62-how-do-you-let-a-client-download-from-r2-without-making-the-bucket-public)
- [63: How do you run a D1 query with several statements atomically?](#63-how-do-you-run-a-d1-query-with-several-statements-atomically)
- [64: How do you manage D1 schema changes?](#64-how-do-you-manage-d1-schema-changes)
- [65: Why do D1 prepared statements use bind?](#65-why-do-d1-prepared-statements-use-bind)
- [66: When should you use a Durable Object instead of KV or D1?](#66-when-should-you-use-a-durable-object-instead-of-kv-or-d1)
- [67: How do you get a Durable Object instance from a Worker?](#67-how-do-you-get-a-durable-object-instance-from-a-worker)
- [68: How do you declare a Durable Object class with SQLite storage?](#68-how-do-you-declare-a-durable-object-class-with-sqlite-storage)
- [69: What does a Durable Object class look like?](#69-what-does-a-durable-object-class-look-like)
- [70: How do you run SQL inside a Durable Object?](#70-how-do-you-run-sql-inside-a-durable-object)
- [71: What are Durable Object alarms?](#71-what-are-durable-object-alarms)
- [72: What is blockConcurrencyWhile used for?](#72-what-is-blockconcurrencywhile-used-for)
- [73: How do WebSockets work with Durable Objects?](#73-how-do-websockets-work-with-durable-objects)
- [74: How do you handle a WebSocket in a plain Worker?](#74-how-do-you-handle-a-websocket-in-a-plain-worker)
- [75: What is a Workflow?](#75-what-is-a-workflow)
- [76: How do you write a Workflow with steps?](#76-how-do-you-write-a-workflow-with-steps)
- [77: How do you start a Workflow and check its status?](#77-how-do-you-start-a-workflow-and-check-its-status)
- [78: How do step retries work in a Workflow?](#78-how-do-step-retries-work-in-a-workflow)
- [79: How do service bindings differ from calling a public URL?](#79-how-do-service-bindings-differ-from-calling-a-public-url)
- [80: What are RPC methods between Workers?](#80-what-are-rpc-methods-between-workers)
- [81: How do you connect a Worker to Postgres with Hyperdrive?](#81-how-do-you-connect-a-worker-to-postgres-with-hyperdrive)
- [82: Which database drivers work with Hyperdrive?](#82-which-database-drivers-work-with-hyperdrive)
- [83: How do you call a Workers AI model?](#83-how-do-you-call-a-workers-ai-model)
- [84: How do you stream a Workers AI response?](#84-how-do-you-stream-a-workers-ai-response)
- [85: How do you store and search vectors with Vectorize?](#85-how-do-you-store-and-search-vectors-with-vectorize)
- [86: How do you build a semantic search with Workers AI and Vectorize?](#86-how-do-you-build-a-semantic-search-with-workers-ai-and-vectorize)
- [87: How do you serve a single-page app with Static Assets?](#87-how-do-you-serve-a-single-page-app-with-static-assets)
- [88: How do you send API paths to the Worker and everything else to assets?](#88-how-do-you-send-api-paths-to-the-worker-and-everything-else-to-assets)
- [89: How does a Worker fall back to an asset?](#89-how-does-a-worker-fall-back-to-an-asset)
- [90: What is Smart Placement and when should you enable it?](#90-what-is-smart-placement-and-when-should-you-enable-it)
- [91: How do you use the Cache API in a Worker?](#91-how-do-you-use-the-cache-api-in-a-worker)
- [92: How do you cache the result of a fetch to an origin?](#92-how-do-you-cache-the-result-of-a-fetch-to-an-origin)
- [93: How do you stream a large response without loading it into memory?](#93-how-do-you-stream-a-large-response-without-loading-it-into-memory)
- [94: What does ctx.waitUntil do for background work?](#94-what-does-ctxwaituntil-do-for-background-work)
- [95: How should errors be handled in a Worker?](#95-how-should-errors-be-handled-in-a-worker)
- [96: How do you see logs for a Worker in production?](#96-how-do-you-see-logs-for-a-worker-in-production)
- [97: How do you test a Worker with Vitest?](#97-how-do-you-test-a-worker-with-vitest)
- [98: How do you write a test that calls the fetch handler?](#98-how-do-you-write-a-test-that-calls-the-fetch-handler)
- [99: What is the difference between wrangler dev and wrangler dev --remote?](#99-what-is-the-difference-between-wrangler-dev-and-wrangler-dev---remote)
- [100: How do you define separate environments such as staging and production?](#100-how-do-you-define-separate-environments-such-as-staging-and-production)

### Advanced Questions (101-150)

- [101: How does a Worker run across many data centers without a region setting?](#101-how-does-a-worker-run-across-many-data-centers-without-a-region-setting)
- [102: Why are Workers cold starts so short?](#102-why-are-workers-cold-starts-so-short)
- [103: How do you keep global state safe in a Worker?](#103-how-do-you-keep-global-state-safe-in-a-worker)
- [104: What is the difference between CPU time and wall-clock time?](#104-what-is-the-difference-between-cpu-time-and-wall-clock-time)
- [105: What does Error 1102 mean?](#105-what-does-error-1102-mean)
- [106: What are subrequests and why do they matter?](#106-what-are-subrequests-and-why-do-they-matter)
- [107: How does a Durable Object guarantee consistency?](#107-how-does-a-durable-object-guarantee-consistency)
- [108: What are input and output gates in Durable Objects?](#108-what-are-input-and-output-gates-in-durable-objects)
- [109: How do you choose a Durable Object location?](#109-how-do-you-choose-a-durable-object-location)
- [110: What are the risks of putting all traffic on one Durable Object?](#110-what-are-the-risks-of-putting-all-traffic-on-one-durable-object)
- [111: What does WebSocket hibernation save?](#111-what-does-websocket-hibernation-save)
- [112: How consistent is KV across the network?](#112-how-consistent-is-kv-across-the-network)
- [113: What does D1 read replication with the Sessions API do?](#113-what-does-d1-read-replication-with-the-sessions-api-do)
- [114: Are Queues delivery guarantees exactly-once?](#114-are-queues-delivery-guarantees-exactly-once)
- [115: How do you make a queue consumer idempotent?](#115-how-do-you-make-a-queue-consumer-idempotent)
- [116: How does a Workflow survive a crash or a long wait?](#116-how-does-a-workflow-survive-a-crash-or-a-long-wait)
- [117: What rules must code inside a Workflow follow?](#117-what-rules-must-code-inside-a-workflow-follow)
- [118: How do you build a saga with Workflows?](#118-how-do-you-build-a-saga-with-workflows)
- [119: How does Hyperdrive caching work and what should you avoid caching?](#119-how-does-hyperdrive-caching-work-and-what-should-you-avoid-caching)
- [120: Why does connection pooling matter for Workers talking to Postgres?](#120-why-does-connection-pooling-matter-for-workers-talking-to-postgres)
- [121: How do you control AI costs and traffic in Workers AI?](#121-how-do-you-control-ai-costs-and-traffic-in-workers-ai)
- [122: What is special about Vectorize index settings?](#122-what-is-special-about-vectorize-index-settings)
- [123: How do you roll out a new Worker version gradually?](#123-how-do-you-roll-out-a-new-worker-version-gradually)
- [124: How do you roll back a bad deployment?](#124-how-do-you-roll-back-a-bad-deployment)
- [125: How do you deploy Workers from CI safely?](#125-how-do-you-deploy-workers-from-ci-safely)
- [126: What are the risks of putting secrets in vars?](#126-what-are-the-risks-of-putting-secrets-in-vars)
- [127: What does the request.cf object give you?](#127-what-does-the-requestcf-object-give-you)
- [128: How do you validate a JWT in a Worker?](#128-how-do-you-validate-a-jwt-in-a-worker)
- [129: How do you handle rate limiting at the edge?](#129-how-do-you-handle-rate-limiting-at-the-edge)
- [130: How do you handle many concurrent requests for the same expensive result?](#130-how-do-you-handle-many-concurrent-requests-for-the-same-expensive-result)
- [131: How do you make an API idempotent with a Durable Object?](#131-how-do-you-make-an-api-idempotent-with-a-durable-object)
- [132: What is Workers for Platforms?](#132-what-is-workers-for-platforms)
- [133: How do Tail Workers help with observability?](#133-how-do-tail-workers-help-with-observability)
- [134: How do you rename or delete a Durable Object class safely?](#134-how-do-you-rename-or-delete-a-durable-object-class-safely)
- [135: How should compatibility dates be rolled out?](#135-how-should-compatibility-dates-be-rolled-out)
- [136: What does nodejs_compat let you import, and what still does not work?](#136-what-does-nodejs_compat-let-you-import-and-what-still-does-not-work)
- [137: How do npm packages get bundled into a Worker?](#137-how-do-npm-packages-get-bundled-into-a-worker)
- [138: What causes a Worker to fail with Error 1101?](#138-what-causes-a-worker-to-fail-with-error-1101)
- [139: How do you handle large imports into D1?](#139-how-do-you-handle-large-imports-into-d1)
- [140: How should you shard data across Durable Objects?](#140-how-should-you-shard-data-across-durable-objects)
- [141: When would you choose one Durable Object per user over one per region?](#141-when-would-you-choose-one-durable-object-per-user-over-one-per-region)
- [142: How would you design an edge API that sits in front of a slow origin?](#142-how-would-you-design-an-edge-api-that-sits-in-front-of-a-slow-origin)
- [143: How would you handle CORS for a Worker API used from browsers?](#143-how-would-you-handle-cors-for-a-worker-api-used-from-browsers)
- [144: How does a Worker in front of an origin choose the cache key?](#144-how-does-a-worker-in-front-of-an-origin-choose-the-cache-key)
- [145: What is the trade-off between Workers and a container or VM for a long job?](#145-what-is-the-trade-off-between-workers-and-a-container-or-vm-for-a-long-job)
- [146: How would you design a nightly report with Cron, Queues and Workflows?](#146-how-would-you-design-a-nightly-report-with-cron-queues-and-workflows)
- [147: How would you build a live chat room on Workers?](#147-how-would-you-build-a-live-chat-room-on-workers)
- [148: How would you find the cause of a spike in CPU exceeded errors?](#148-how-would-you-find-the-cause-of-a-spike-in-cpu-exceeded-errors)
- [149: How would you choose between KV, D1, Durable Objects and R2 for a new feature?](#149-how-would-you-choose-between-kv-d1-durable-objects-and-r2-for-a-new-feature)
- [150: How do you control the cost of a high-traffic Worker?](#150-how-do-you-control-the-cost-of-a-high-traffic-worker)

---

# Easy Questions (1-50)

## 1: What is Cloudflare Workers?

Cloudflare Workers is a serverless platform that runs your JavaScript, TypeScript, Python or WebAssembly code on Cloudflare's global network. Your code runs in the data center closest to the user, so you do not pick a region or manage servers. You pay for requests and CPU time, not for idle servers.

## 2: How is a Worker different from a traditional server?

A traditional server is a long-running process on a machine you manage. A Worker is a short-lived handler that runs once per incoming event, such as an HTTP request, a queue batch or a cron tick. There is no process to start or keep alive, and the platform decides where and how many copies run.

## 3: What is a V8 isolate and why does it matter for Workers?

A Worker runs inside a V8 isolate, a lightweight sandbox that shares one V8 engine with other isolates. Creating an isolate takes a few milliseconds, which is much faster than booting a container or a virtual machine. That is the main reason Workers have very small cold starts and can run in hundreds of locations.

## 4: What does a minimal Worker look like?

A Worker is an ES module that exports a default object with a `fetch` method. The method receives the request, the bindings and an execution context, and returns a `Response`.

```javascript
export default {
  async fetch(request, env, ctx) {
    return new Response("Hello from a Worker");
  },
};
```

## 5: What are the three arguments passed to the fetch handler?

The first argument is the incoming `Request`, which uses the standard Fetch API. The second argument is `env`, an object that holds your bindings, variables and secrets. The third argument is `ctx`, the execution context, which gives you `waitUntil` and `passThroughOnException`.

## 6: What is the env object?

The `env` object is how your code reaches everything configured for the Worker. Each binding appears as a property on `env`, such as a KV namespace, an R2 bucket, a D1 database or a Durable Object namespace. Plain variables and secrets also appear there.

```javascript
export default {
  async fetch(request, env) {
    const value = await env.MY_KV.get("some-key");
    return new Response(value ?? "not found");
  },
};
```

## 7: What is ctx.waitUntil used for?

`ctx.waitUntil(promise)` tells the runtime to keep the Worker alive until the promise settles, even after the response has been sent. It is useful for logging, analytics or cache writes that should not delay the user. The promise does not affect the response the user gets.

## 8: What is Wrangler?

Wrangler is the official command line tool for Cloudflare Workers. It creates projects, runs a local dev server, deploys code, tails logs and manages resources such as KV namespaces, R2 buckets and D1 databases. The current major version is Wrangler 4, which you install as a dev dependency with `npm install --save-dev wrangler@4`.

## 9: How do you create a new Worker project?

You run the `create-cloudflare` tool, which scaffolds a project with a config file, a starter handler and the dev dependencies.

```bash
npm create cloudflare@latest my-worker
cd my-worker
npx wrangler dev
```

## 10: What is wrangler.jsonc?

`wrangler.jsonc` is the configuration file for a Worker. It holds the name, entry point, compatibility settings, bindings, routes and triggers. New projects use JSONC (JSON with comments) because some newer Wrangler features only work with a JSON config file. The older `wrangler.toml` format still works.

```jsonc
{
  "$schema": "node_modules/wrangler/config-schema.json",
  "name": "my-worker",
  "main": "src/index.js",
  "compatibility_date": "2026-12-01",
  "observability": { "enabled": true },
}
```

## 11: What is compatibility_date?

The `compatibility_date` pins the runtime behavior your Worker gets. Workers can change in ways that could break existing code, so each change is tied to a date. Your Worker only sees the changes dated on or before its `compatibility_date`, which lets you upgrade on your own schedule.

## 12: What are compatibility_flags?

`compatibility_flags` is a list of named switches that turn specific runtime features on or off. Flags let you opt into a feature without changing the date, or opt out of a default that came in with a newer date. For example, `"no_nodejs_compat"` turns off a default that the compatibility date would otherwise enable.

## 13: What does the nodejs_compat flag do?

The `nodejs_compat` flag enables the Workers Node.js compatibility layer. Modules such as `node:crypto`, `node:buffer` and `node:async_hooks` become available without bundling polyfills. For compatibility dates of `2026-08-04` or later, `nodejs_compat` and `nodejs_compat_v2` are on by default. Older dates must add the flag explicitly.

```jsonc
{
  "compatibility_date": "2026-01-15",
  "compatibility_flags": ["nodejs_compat"],
}
```

## 14: How do you run a Worker on your machine?

You run `wrangler dev`. It starts a local server that runs your Worker in a workerd runtime and simulates the bindings locally, so you can test without deploying.

```bash
npx wrangler dev
```

By default, KV, R2, D1 and other bindings use local simulated storage. Local state lives in a `.wrangler` folder in the project.

## 15: How do you deploy a Worker?

You run `wrangler deploy`. Wrangler bundles your code, uploads it and any static assets, applies the bindings and routes from your config, and makes the new version live.

```bash
npx wrangler deploy
```

## 16: How do you see live logs from a deployed Worker?

You run `wrangler tail`, which streams logs and exceptions from the deployed Worker to your terminal. You can filter by status or sampling rate with flags. Persistent logs are also available through the Workers Logs dashboard when observability is enabled.

```bash
npx wrangler tail my-worker --format pretty
```

## 17: What are the ways to reach a Worker over HTTP?

A Worker can run on a `workers.dev` subdomain that Cloudflare gives you, on a custom domain attached to the Worker, or on a route that matches URL patterns in a zone you own. Custom domains and routes are managed in your Wrangler config or the dashboard. The `workers.dev` URL is handy for testing but can be turned off for production.

## 18: What is a Cron Trigger?

A Cron Trigger runs your Worker on a schedule defined with a cron expression. The Worker must export a `scheduled` handler for the trigger to call. Cron Triggers do not need an HTTP request, so they are the standard way to run periodic jobs such as cache refreshes or report generation.

## 19: How do you set plain environment variables?

Non-secret values go in the `vars` object of your config. They are available on `env` at runtime.

```jsonc
{
  "vars": {
    "API_BASE_URL": "https://api.example.com",
    "FEATURE_FLAG": "on",
  },
}
```

```javascript
export default {
  async fetch(request, env) {
    return new Response(env.API_BASE_URL);
  },
};
```

## 20: How do you store secrets?

Secrets are encrypted values that are not written into your config file. You add them with Wrangler, and Wrangler prompts you for the value so it stays out of your shell history.

```bash
npx wrangler secret put STRIPE_KEY
```

Secrets are read from `env` the same way as variables. For local development, you put them in a `.dev.vars` file, which you must keep out of git.

## 21: What does wrangler types do?

`wrangler types` reads your config and generates a TypeScript declaration file that describes the `env` object, including every binding and variable. Re-run it after you change bindings so your editor and type checker stay correct. JavaScript projects can use the same file through JSDoc or a `jsconfig.json`.

## 22: What is Workers KV?

Workers KV is a global key-value store. It is built for read-heavy data such as configuration, feature flags or cached API responses. Values are replicated to Cloudflare's network and read fast from almost anywhere, but writes take time to spread out, so KV is eventually consistent.

## 23: How do you read and write a KV value?

You call `get` and `put` on the namespace binding. `get` can return the value as text, JSON, an ArrayBuffer or a stream.

```javascript
export default {
  async fetch(request, env) {
    await env.SETTINGS.put("theme", "dark", { expirationTtl: 3600 });
    const theme = await env.SETTINGS.get("theme");
    const config = await env.SETTINGS.get("config", "json");
    return Response.json({ theme, config });
  },
};
```

## 24: What is R2?

R2 is Cloudflare's object storage service. It stores files of any size, similar to Amazon S3, and it is S3-API compatible. A key benefit is that R2 charges no egress fees for data read from the bucket.

## 25: How do you store and read an object in R2?

You use the bucket binding, which has `put`, `get`, `head` and `delete` methods. Object bodies can be strings, ArrayBuffers, Blobs or streams.

```javascript
export default {
  async fetch(request, env) {
    const key = new URL(request.url).pathname.slice(1);

    if (request.method === "PUT") {
      await env.UPLOADS.put(key, request.body);
      return new Response("saved", { status: 201 });
    }

    const object = await env.UPLOADS.get(key);
    if (!object) return new Response("not found", { status: 404 });
    return new Response(object.body);
  },
};
```

## 26: What is D1?

D1 is Cloudflare's serverless SQL database, built on SQLite. You create a database, bind it to a Worker, and query it with SQL. It suits small to medium relational data, and each database has a maximum size set by the plan.

## 27: How do you query a D1 database?

You use `env.DB.prepare(sql).bind(...)`, then call `all`, `first` or `run` on the statement. Always pass user input through `bind` instead of building SQL strings.

```javascript
export default {
  async fetch(request, env) {
    const { results } = await env.DB.prepare(
      "SELECT id, name FROM users WHERE active = ?",
    )
      .bind(1)
      .all();
    return Response.json(results);
  },
};
```

## 28: What are Durable Objects?

Durable Objects are a type of Worker class that gives you one named, stateful instance at a time. All requests for the same object go to the same instance, which makes it a good place for coordination, such as a chat room, a counter or a game session. Each object has its own storage that persists across requests.

## 29: What is a Queue?

Cloudflare Queues is a message queue. A producer Worker sends messages, and a consumer Worker receives them in batches. Queues decouple slow or unreliable work from the request path, so the user gets a fast response while the work happens later.

## 30: How do you send a message to a queue?

You bind the queue as a producer and call `send` on the binding. The message body must be serializable, and each message has a size limit.

```jsonc
{
  "queues": {
    "producers": [{ "binding": "EMAIL_QUEUE", "queue": "email-jobs" }],
  },
}
```

```javascript
export default {
  async fetch(request, env) {
    await env.EMAIL_QUEUE.send({ to: "user@example.com", template: "welcome" });
    return new Response("queued", { status: 202 });
  },
};
```

## 31: What is Workers AI?

Workers AI lets your Worker run machine learning models that Cloudflare hosts on its GPU network. You bind it with the `ai` key and call `env.AI.run` with a model ID from the Cloudflare model catalog. You pay per usage, and you do not manage model servers.

## 32: What is Vectorize?

Vectorize is Cloudflare's vector database. You store embeddings, which are numeric arrays that represent the meaning of text or images, and then search for the vectors closest to a query vector. It is commonly used with Workers AI for semantic search and retrieval augmented generation (RAG).

## 33: What is Hyperdrive?

Hyperdrive is a service that speeds up access from Workers to an existing PostgreSQL or MySQL database. It keeps a connection pool close to the Worker, so each request does not open a new database connection. It can also cache popular read queries. You keep using your own database and driver.

## 34: What are Static Assets in Workers?

Static Assets lets a Worker serve files such as HTML, CSS, JavaScript and images from a folder, with the same deployment as the code. Files in the assets folder are uploaded at deploy time and served from Cloudflare's network. You can combine them with Worker code that runs for dynamic routes.

## 35: Which web standard APIs can I use in a Worker?

Workers use the web platform APIs you already know from browsers and modern runtimes. These include `Request`, `Response`, `Headers`, `URL`, `fetch`, `crypto.subtle`, `TextEncoder`, `ReadableStream`, `TransformStream` and `WebSocketPair`. Node.js APIs are available only through the Node.js compatibility layer.

## 36: How do you return JSON from a Worker?

`Response.json` creates a response with the right content type and serializes the value for you. Pass a status in the options when you need something other than 200.

```javascript
export default {
  async fetch(request) {
    return Response.json({ ok: true, time: Date.now() }, { status: 200 });
  },
};
```

## 37: How do you read a JSON request body?

You call `await request.json()`. The body can be read only once, so keep the parsed value if other code needs it. Check the method and the content type when your API accepts several formats.

```javascript
export default {
  async fetch(request) {
    if (request.method !== "POST") {
      return new Response("Method not allowed", { status: 405 });
    }
    const body = await request.json();
    return Response.json({ received: body.name ?? null });
  },
};
```

## 38: How do you read query string values?

You create a `URL` object from `request.url` and call `searchParams.get`. `get` returns `null` when the parameter is missing, so handle that case.

```javascript
export default {
  async fetch(request) {
    const url = new URL(request.url);
    const page = Number(url.searchParams.get("page") ?? "1");
    return Response.json({ page });
  },
};
```

## 39: What is a service binding?

A service binding lets one Worker call another Worker directly, without going through a public URL. You declare it in the config with a binding name and the target Worker name. Calls through a service binding stay inside Cloudflare's network and are faster than a public HTTP call.

## 40: How do you call another Worker with a service binding?

You call `fetch` on the binding, which behaves like the normal Fetch API but goes to the other Worker.

```jsonc
{
  "services": [{ "binding": "AUTH", "service": "auth-worker" }],
}
```

```javascript
export default {
  async fetch(request, env) {
    const check = await env.AUTH.fetch("https://auth/verify", {
      headers: { authorization: request.headers.get("authorization") ?? "" },
    });
    return new Response(check.status === 200 ? "allowed" : "denied", {
      status: check.status,
    });
  },
};
```

## 41: What are the request limits on the free plan?

The Workers Free plan allows 100,000 requests per day. Each request gets 10 ms of CPU time and up to 50 subrequests. Free plan limits are fixed, so you move to the Paid plan when you need more.

## 42: What are the CPU time limits on the Paid plan?

On the Paid plan, the default CPU time per HTTP request is 30 seconds, and you can raise it up to 5 minutes in the config. CPU time counts only the time your code runs. Time spent waiting on network calls does not count.

## 43: What is the difference between Workers and Pages?

Pages is a Cloudflare product for deploying websites and full-stack apps from a Git repository, with a build step and preview deployments for each branch. Workers is the general runtime for code that runs on each request or event. Pages apps now use the same Worker runtime, and Workers can serve static assets too, so the line between them keeps getting smaller.

## 44: How do you return a 404 response?

You return a `Response` with a 404 status. Your code decides what happens for paths it does not handle, so check the path and return the 404 yourself.

```javascript
export default {
  async fetch(request) {
    const { pathname } = new URL(request.url);
    if (pathname === "/") return new Response("home");
    return new Response("Not found", { status: 404 });
  },
};
```

## 45: What is passThroughOnException?

`ctx.passThroughOnException()` tells the runtime to forward the request to the origin server if your Worker throws an uncaught exception. This keeps the site working while your Worker has a bug. It works only when the Worker is on a route or custom domain in a zone that has an origin.

## 46: What is a binding?

A binding is a named connection from your Worker to a resource or another service. Examples are a KV namespace, an R2 bucket, a D1 database, a queue, a service, a Durable Object namespace or an AI model. You declare bindings in the config, and each one appears as a property on `env`.

## 47: What is the difference between a route and a custom domain?

A route matches a URL pattern on a zone you already own in Cloudflare, such as `example.com/api/*`, and sends matching requests to a Worker. A custom domain points a hostname such as `api.example.com` straight at a Worker, and Cloudflare creates the DNS record and certificate for you. Custom domains are usually simpler for new projects.

## 48: How do you handle different HTTP methods?

Check `request.method` and branch on it. A common pattern is a small router that maps method and path pairs to handler functions.

```javascript
export default {
  async fetch(request) {
    const { pathname } = new URL(request.url);

    if (request.method === "GET" && pathname === "/items") {
      return Response.json([{ id: 1 }]);
    }
    if (request.method === "POST" && pathname === "/items") {
      return Response.json({ created: true }, { status: 201 });
    }
    return new Response("Not found", { status: 404 });
  },
};
```

## 49: What is Hono and why do Workers developers use it?

Hono is a small web framework built on the Fetch API. It runs on Workers, Node.js, Deno and Bun with the same code. It gives you routing, middleware and typed request helpers, so you do not need to write a custom router. It is a good fit when you want a familiar Express-style API.

## 50: What does the observability setting do in the config?

The `observability` setting turns on Workers Logs for the Worker, which stores logs and invocation data that you can query in the dashboard. You can set `enabled` to true and tune `head_sampling_rate` to store only a share of requests. Without it, you still get `wrangler tail` for live logs.

```jsonc
{
  "observability": { "enabled": true, "head_sampling_rate": 0.5 },
}
```

# Moderate Questions (51-100)

## 51: How do you run code on a schedule with a Cron Trigger?

Export a `scheduled` handler next to `fetch`. The runtime calls it with a controller that has the cron expression and the scheduled time, plus the same `env` and `ctx` you get in `fetch`.

```javascript
export default {
  async scheduled(controller, env, ctx) {
    console.log("cron fired", controller.cron, controller.scheduledTime);
    ctx.waitUntil(refreshCache(env));
  },
};

async function refreshCache(env) {
  const res = await fetch("https://api.example.com/rates");
  await env.SETTINGS.put("rates", await res.text(), { expirationTtl: 3600 });
}
```

## 52: How do you declare Cron Triggers in the config?

List the cron expressions under `triggers.crons`. Each expression uses the standard five-field format, and UTC is the time zone.

```jsonc
{
  "triggers": {
    "crons": ["*/15 * * * *", "0 3 * * *"],
  },
}
```

## 53: How does a Worker consume a queue?

Export a `queue` handler. The runtime calls it with a batch of messages. Each message can be acknowledged or retried on its own, so one bad message does not force the whole batch to run again.

```javascript
export default {
  async queue(batch, env) {
    for (const message of batch.messages) {
      try {
        await sendEmail(env, message.body);
        message.ack();
      } catch (err) {
        message.retry({ delaySeconds: 30 });
      }
    }
  },
};

async function sendEmail(env, body) {
  // call your email provider here
}
```

## 54: How do you bind a queue as a consumer?

Add a `consumers` entry under `queues` in the config, with the queue name and batch settings. The consumer Worker is the one that exports the `queue` handler.

```jsonc
{
  "queues": {
    "consumers": [
      {
        "queue": "email-jobs",
        "max_batch_size": 10,
        "max_batch_timeout": 5,
        "max_retries": 5,
        "dead_letter_queue": "email-jobs-dlq",
      },
    ],
  },
}
```

## 55: What do max_batch_size and max_batch_timeout control?

`max_batch_size` is the most messages the runtime delivers in one call to the consumer. `max_batch_timeout` is how many seconds the runtime waits to fill a batch before it delivers a smaller one. Larger batches save invocations, but they add latency. The batch size is capped at 100 messages.

## 56: What happens to a message that keeps failing?

After `max_retries` attempts, the message goes to the dead letter queue if you configured one. Without a dead letter queue, the message is dropped after its retries run out. Check the dead letter queue regularly, because it holds the jobs that failed for reasons that need a human to look at.

## 57: How do you send many messages to a queue at once?

Use `sendBatch` on the producer binding. A batch holds up to 100 messages, and the total payload must stay within the batch size limit.

```javascript
export default {
  async fetch(request, env) {
    const users = await request.json();
    await env.EMAIL_QUEUE.sendBatch(
      users.map((user) => ({ body: { to: user.email } })),
    );
    return new Response("queued", { status: 202 });
  },
};
```

## 58: How consistent is Workers KV?

KV is eventually consistent. A write in one location can take up to about a minute to show up everywhere, and a location can keep returning an old value until its cache expires. KV is a poor choice for data that must be correct the moment it changes, such as counters or inventory.

## 59: What is cacheTtl in KV reads?

`cacheTtl` sets how long, in seconds, a location caches a value it read from KV. A higher value means fewer reads from the KV store, but changes take longer to show up at that location. The minimum is 30 seconds.

```javascript
const value = await env.SETTINGS.get("theme", { cacheTtl: 300 });
```

## 60: How do you list KV keys and store metadata?

`list` returns keys in pages. You can filter with a `prefix` and continue with a `cursor`. Metadata is a small JSON object stored with each key, and `list` returns it without reading the value.

```javascript
export default {
  async fetch(request, env) {
    const page = await env.SETTINGS.list({ prefix: "user:", limit: 100 });
    const keys = page.keys.map((k) => ({ name: k.name, meta: k.metadata }));
    return Response.json({
      keys,
      cursor: page.list_complete ? null : page.cursor,
    });
  },
};
```

## 61: How do you upload large files to R2?

Use multipart uploads for files that are large or arrive in pieces. You start an upload with `createMultipartUpload`, send parts with `uploadPart`, and finish with `complete`. Each part except the last one has a minimum size, so buffer chunks before you send them.

```javascript
export default {
  async fetch(request, env) {
    const upload = await env.UPLOADS.createMultipartUpload("videos/clip.mp4");
    const part = await upload.uploadPart(1, request.body);
    const object = await upload.complete([part]);
    return Response.json({ key: object.key });
  },
};
```

## 62: How do you let a client download from R2 without making the bucket public?

Use a presigned URL from the S3-compatible API, which gives the client a time-limited link. Alternatively, the Worker reads the object through the binding and returns it after its own authorization check. The second option costs Worker requests, while presigned URLs send the bytes straight from R2.

## 63: How do you run a D1 query with several statements atomically?

Use `env.DB.batch`. It runs the statements in one transaction, so either all of them succeed or none do.

```javascript
export default {
  async fetch(request, env) {
    const { from, to, amount } = await request.json();
    const results = await env.DB.batch([
      env.DB.prepare(
        "UPDATE accounts SET balance = balance - ? WHERE id = ?",
      ).bind(amount, from),
      env.DB.prepare(
        "UPDATE accounts SET balance = balance + ? WHERE id = ?",
      ).bind(amount, to),
    ]);
    return Response.json({ changes: results.map((r) => r.meta.changes) });
  },
};
```

## 64: How do you manage D1 schema changes?

Keep migration files in a `migrations` folder and use Wrangler's D1 migration commands. `wrangler d1 migrations create` makes a new numbered file, and `wrangler d1 migrations apply` runs the pending ones in order against local or remote databases. Each applied migration is tracked, so it runs once.

```bash
npx wrangler d1 migrations create my-db add_users_table
npx wrangler d1 migrations apply my-db --local
npx wrangler d1 migrations apply my-db --remote
```

## 65: Why do D1 prepared statements use bind?

`bind` sends the values separately from the SQL text, so the database treats them as data and not as SQL. This blocks SQL injection. Each statement has a limit on bound parameters, so very large `IN` lists need to be split up.

## 66: When should you use a Durable Object instead of KV or D1?

Use a Durable Object when you need one place to coordinate work for a single key, such as a chat room, a per-user rate limiter or a game match. Its single-threaded model means you do not need locks for that key. KV is for shared, mostly-read data, and D1 is for relational data that many Workers query.

## 67: How do you get a Durable Object instance from a Worker?

Get an ID from the namespace, then call `get` to get a stub for that instance. The stub is how you send requests to the object. Using `idFromName` gives the same object every time for the same name.

```javascript
export default {
  async fetch(request, env) {
    const name = new URL(request.url).searchParams.get("room") ?? "lobby";
    const id = env.ROOMS.idFromName(name);
    const stub = env.ROOMS.get(id);
    return stub.fetch(request);
  },
};
```

## 68: How do you declare a Durable Object class with SQLite storage?

Declare the binding in the config, then add a migration entry that lists the class under `new_sqlite_classes`. The migration tells the platform to create SQLite-backed storage for that class. Use a `tag` for each migration and add new ones when you change classes.

```jsonc
{
  "durable_objects": {
    "bindings": [{ "name": "COUNTERS", "class_name": "Counter" }],
  },
  "migrations": [{ "tag": "v1", "new_sqlite_classes": ["Counter"] }],
}
```

## 69: What does a Durable Object class look like?

A class extends `DurableObject` from `cloudflare:workers`. The constructor receives the state and the env. Methods you define can be called through RPC, and a `fetch` method handles plain HTTP.

```javascript
import { DurableObject } from "cloudflare:workers";

export class Counter extends DurableObject {
  async increment() {
    const current = (await this.ctx.storage.get("count")) ?? 0;
    const next = current + 1;
    await this.ctx.storage.put("count", next);
    return next;
  }
}

export default {
  async fetch(request, env) {
    const stub = env.COUNTERS.get(env.COUNTERS.idFromName("global"));
    const count = await stub.increment();
    return Response.json({ count });
  },
};
```

## 70: How do you run SQL inside a Durable Object?

With SQLite-backed objects, use `this.ctx.storage.sql.exec`. It returns a cursor you can iterate or convert to an array. Use bound values with `?` placeholders, the same as D1.

```javascript
import { DurableObject } from "cloudflare:workers";

export class Notes extends DurableObject {
  constructor(ctx, env) {
    super(ctx, env);
    this.ctx.storage.sql.exec(
      "CREATE TABLE IF NOT EXISTS notes (id INTEGER PRIMARY KEY, body TEXT)",
    );
  }

  add(body) {
    this.ctx.storage.sql.exec("INSERT INTO notes (body) VALUES (?)", body);
    return this.ctx.storage.sql.exec("SELECT COUNT(*) AS n FROM notes").one().n;
  }
}
```

## 71: What are Durable Object alarms?

An alarm lets an object wake itself up at a time you choose, even when no request is coming in. You set it with `this.ctx.storage.setAlarm(date)`, and the runtime calls the `alarm` method on the object. Alarms suit retries, expirations and delayed cleanup.

```javascript
import { DurableObject } from "cloudflare:workers";

export class Session extends DurableObject {
  async touch() {
    await this.ctx.storage.setAlarm(Date.now() + 30 * 60 * 1000);
  }

  async alarm() {
    await this.ctx.storage.deleteAll();
  }
}
```

## 72: What is blockConcurrencyWhile used for?

`blockConcurrencyWhile` runs an async function and stops other events from being delivered to the object until it finishes. The usual place for it is the constructor, where you load state or create tables before the first request is handled. Keep it short, because every request waits behind it.

## 73: How do WebSockets work with Durable Objects?

A Durable Object can accept WebSocket connections and hold them open for a chat room or a live board. Use the hibernation API, which lets the object leave memory while sockets stay connected, so you pay only when messages arrive. The object gets callbacks such as `webSocketMessage` and `webSocketClose`.

```javascript
import { DurableObject } from "cloudflare:workers";

export class Room extends DurableObject {
  async fetch(request) {
    const pair = new WebSocketPair();
    const [client, server] = Object.values(pair);
    this.ctx.acceptWebSocket(server);
    return new Response(null, { status: 101, webSocket: client });
  }

  webSocketMessage(ws, message) {
    for (const socket of this.ctx.getWebSockets()) {
      socket.send(message);
    }
  }

  webSocketClose(ws, code, reason, wasClean) {
    ws.close(code, reason);
  }
}
```

## 74: How do you handle a WebSocket in a plain Worker?

Create a `WebSocketPair`, return the client side in a `101` response, and handle the server side yourself with `accept`. Use this for simple cases where you do not need shared state across clients.

```javascript
export default {
  async fetch(request) {
    if (request.headers.get("Upgrade") !== "websocket") {
      return new Response("expected websocket", { status: 426 });
    }
    const pair = new WebSocketPair();
    const [client, server] = Object.values(pair);
    server.accept();
    server.addEventListener("message", (event) => {
      server.send(`echo: ${event.data}`);
    });
    return new Response(null, { status: 101, webSocket: client });
  },
};
```

## 75: What is a Workflow?

A Workflow is a durable, multi-step process that runs on Cloudflare. You write a class that extends `WorkflowEntrypoint`, and each step's result is saved, so the process can resume after failures or long waits. Workflows fit onboarding flows, approval chains and jobs that take minutes to days.

## 76: How do you write a Workflow with steps?

Define a `run` method that calls `step.do` for each unit of work. The callback's return value is stored, so a retry or restart does not run that step again.

```javascript
import { WorkflowEntrypoint } from "cloudflare:workers";

export class OnboardUser extends WorkflowEntrypoint {
  async run(event, step) {
    const user = await step.do("create account", async () => {
      return { id: event.payload.userId, email: event.payload.email };
    });

    await step.sleep("wait a day", "1 day");

    await step.do("send welcome email", async () => {
      await sendWelcome(user.email);
    });
  }
}

async function sendWelcome(email) {
  // call your email provider here
}
```

## 77: How do you start a Workflow and check its status?

You call `create` on the Workflow binding with the parameters, and it returns an instance. You can read the status from the instance later.

```javascript
export default {
  async fetch(request, env) {
    const { userId, email } = await request.json();
    const instance = await env.ONBOARD.create({
      params: { userId, email },
    });
    return Response.json({ id: instance.id, status: await instance.status() });
  },
};
```

## 78: How do step retries work in a Workflow?

`step.do` accepts a config object with a retry policy, which sets the number of attempts, the delay and the backoff. Each failed attempt runs the callback again, and the step fails for good only after the last attempt. Keep callbacks idempotent, because a step can run more than once if the process crashes after the side effect and before the result is saved.

```javascript
await step.do(
  "charge card",
  {
    retries: { limit: 5, delay: "10 seconds", backoff: "exponential" },
    timeout: "1 minute",
  },
  async () => {
    return await chargeCard(event.payload.orderId);
  },
);
```

## 79: How do service bindings differ from calling a public URL?

A service binding goes straight to the other Worker inside Cloudflare, so the call does not leave the network or pass through DNS and TLS. The other Worker does not need a public route at all. A public URL is still useful when other systems outside Cloudflare must call the service.

## 80: What are RPC methods between Workers?

A Worker can extend `WorkerEntrypoint` and expose named methods. Another Worker bound to it calls those methods directly with normal function syntax, and the arguments and return values are serialized for it. This is simpler than building a JSON API between two Workers.

```javascript
import { WorkerEntrypoint } from "cloudflare:workers";

export class Users extends WorkerEntrypoint {
  async getName(id) {
    const row = await this.env.DB.prepare("SELECT name FROM users WHERE id = ?")
      .bind(id)
      .first();
    return row?.name ?? null;
  }
}

export default Users;
```

```jsonc
{
  "services": [
    { "binding": "USERS", "service": "users-worker", "entrypoint": "Users" },
  ],
}
```

## 81: How do you connect a Worker to Postgres with Hyperdrive?

Bind Hyperdrive in the config, then read `env.HYPERDRIVE.connectionString` and pass it to your normal driver. Create the client per request, because Hyperdrive keeps the pool for you.

```javascript
import pg from "pg";

export default {
  async fetch(request, env) {
    const client = new pg.Client({
      connectionString: env.HYPERDRIVE.connectionString,
    });
    await client.connect();
    try {
      const { rows } = await client.query("SELECT now() AS time");
      return Response.json(rows[0]);
    } finally {
      await client.end();
    }
  },
};
```

## 82: Which database drivers work with Hyperdrive?

Hyperdrive works with any driver that can connect to PostgreSQL or MySQL over TCP, such as `pg`, `postgres.js`, `mysql2` and the ORMs built on them. With MySQL, `mysql2` needs `disableEval: true` in the connection options. Check the Hyperdrive docs for the current list of supported drivers.

## 83: How do you call a Workers AI model?

Bind AI with the `ai` key in the config, then call `env.AI.run` with a model ID and the input. The shape of the input and the output depends on the model type, so read the model's page in the catalog before you write the call.

```jsonc
{
  "ai": { "binding": "AI" },
}
```

```javascript
export default {
  async fetch(request, env) {
    const { question } = await request.json();
    const result = await env.AI.run("@cf/meta/llama-3.1-8b-instruct", {
      messages: [{ role: "user", content: question }],
    });
    return Response.json(result);
  },
};
```

## 84: How do you stream a Workers AI response?

Pass `stream: true` in the input. The result is a `ReadableStream` of server-sent events, which you can return directly to the client.

```javascript
export default {
  async fetch(request, env) {
    const { question } = await request.json();
    const stream = await env.AI.run("@cf/meta/llama-3.1-8b-instruct", {
      messages: [{ role: "user", content: question }],
      stream: true,
    });
    return new Response(stream, {
      headers: { "content-type": "text/event-stream" },
    });
  },
};
```

## 85: How do you store and search vectors with Vectorize?

Create an index with a fixed dimension size and a distance metric, then insert vectors with `upsert` and search with `query`. Each vector can carry an ID, values and metadata. The `topK` option sets how many results come back.

```bash
npx wrangler vectorize create product-index --dimensions=768 --metric=cosine
```

```javascript
export default {
  async fetch(request, env) {
    const { embedding } = await request.json();
    const matches = await env.VECTORIZE.query(embedding, {
      topK: 5,
      returnMetadata: "all",
    });
    return Response.json(matches.matches);
  },
};
```

## 86: How do you build a semantic search with Workers AI and Vectorize?

Embed the documents with a Workers AI embedding model, store the vectors in Vectorize with the document text as metadata, and embed each incoming query with the same model. Then search Vectorize with the query embedding. The dimension of the index must match the embedding model's output size.

```javascript
export default {
  async fetch(request, env) {
    const { text } = await request.json();
    const { data } = await env.AI.run("@cf/baai/bge-base-en-v1.5", {
      text: [text],
    });
    const matches = await env.VECTORIZE.query(data[0], {
      topK: 3,
      returnMetadata: "all",
    });
    return Response.json(matches.matches.map((m) => m.metadata));
  },
};
```

## 87: How do you serve a single-page app with Static Assets?

Point the `assets` block at the build folder and set `not_found_handling` to `single-page-application`. Requests for files that exist are served directly, and other paths return `index.html`, so client-side routing works.

```jsonc
{
  "main": "src/index.js",
  "assets": {
    "directory": "./dist",
    "not_found_handling": "single-page-application",
    "binding": "ASSETS",
  },
}
```

## 88: How do you send API paths to the Worker and everything else to assets?

Set `run_worker_first` to the paths the Worker must see first. Requests that match go to your code, and the rest are served from the assets folder.

```jsonc
{
  "assets": {
    "directory": "./dist",
    "binding": "ASSETS",
    "run_worker_first": ["/api/*"],
  },
}
```

## 89: How does a Worker fall back to an asset?

Call `env.ASSETS.fetch(request)` to return the static file that matches the request. This is useful when your code must set headers or check auth before the file is served.

```javascript
export default {
  async fetch(request, env) {
    const url = new URL(request.url);
    if (url.pathname.startsWith("/admin")) {
      const token = request.headers.get("authorization");
      if (token !== "Bearer expected-token") {
        return new Response("unauthorized", { status: 401 });
      }
    }
    return env.ASSETS.fetch(request);
  },
};
```

## 90: What is Smart Placement and when should you enable it?

Smart Placement lets Cloudflare run your Worker closer to its back-end services when that is faster than running near the user. You turn it on with `"placement": { "mode": "smart" }`. It helps when the Worker makes many calls to one database or API in a single region. It does not change where static assets are served from.

```jsonc
{
  "placement": { "mode": "smart" },
}
```

## 91: How do you use the Cache API in a Worker?

Use `caches.default`, which is the cache for the zone the Worker runs on. Call `match` to read and `put` to write, with a `Request` as the key. The response you store must have a `Cache-Control` header that allows caching.

```javascript
export default {
  async fetch(request, env, ctx) {
    const cache = caches.default;
    const cached = await cache.match(request);
    if (cached) return cached;

    const response = new Response("expensive result", {
      headers: { "cache-control": "public, max-age=300" },
    });
    ctx.waitUntil(cache.put(request, response.clone()));
    return response;
  },
};
```

## 92: How do you cache the result of a fetch to an origin?

Pass `cf: { cacheTtl }` or `cf: { cacheEverything: true }` in the `fetch` options. This tells Cloudflare's cache to store the origin response even if its headers would not normally allow it.

```javascript
export default {
  async fetch(request) {
    const origin = await fetch("https://origin.example.com/data.json", {
      cf: { cacheEverything: true, cacheTtl: 120 },
    });
    return origin;
  },
};
```

## 93: How do you stream a large response without loading it into memory?

Return the body stream instead of reading it. Workers can pipe a `ReadableStream` from an upstream response straight to the client, so the memory use stays small.

```javascript
export default {
  async fetch(request) {
    const upstream = await fetch("https://files.example.com/big.csv");
    return new Response(upstream.body, {
      headers: { "content-type": "text/csv" },
    });
  },
};
```

## 94: What does ctx.waitUntil do for background work?

Anything you start with `ctx.waitUntil` continues after the response is sent, and the runtime waits for it before it ends the invocation. Without it, unfinished promises can be cut off. Use it for logging, analytics and cache writes, and keep the user-facing work in the response path.

## 95: How should errors be handled in a Worker?

Wrap the risky parts in `try`/`catch`, return a clear status code, and log the details with `console.error`. An uncaught exception returns a 500-style error page and shows up as error code 1101 in the logs. Catching errors yourself lets you send a useful response instead.

```javascript
export default {
  async fetch(request, env) {
    try {
      const data = await env.DB.prepare("SELECT 1 AS ok").first();
      return Response.json(data);
    } catch (err) {
      console.error("db failed", err);
      return Response.json(
        { error: "temporarily unavailable" },
        { status: 503 },
      );
    }
  },
};
```

## 96: How do you see logs for a Worker in production?

Turn on observability in the config, which stores logs and invocation details in Workers Logs. You can then search and filter them in the dashboard. For a live stream, run `wrangler tail`. Use `console.log` with structured objects so the fields are easy to query.

## 97: How do you test a Worker with Vitest?

Use the Cloudflare Vite plugin for Vitest. Add the `cloudflareTest` plugin to the Vitest config and point it at your Wrangler config. Tests then run inside the Workers runtime with your real bindings, or with local stand-ins.

```javascript
import { defineConfig } from "vitest/config";
import { cloudflareTest } from "@cloudflare/vitest-plugin";

export default defineConfig({
  plugins: [
    cloudflareTest({
      wrangler: { configPath: "./wrangler.jsonc" },
    }),
  ],
});
```

## 98: How do you write a test that calls the fetch handler?

Import `exports` from `cloudflare:workers` and call `exports.default.fetch`, which invokes your handler directly. Build the request yourself and check the response.

```javascript
import { describe, it, expect } from "vitest";
import { exports } from "cloudflare:workers";

describe("GET /health", () => {
  it("returns ok", async () => {
    const res = await exports.default.fetch(
      new Request("https://example.com/health"),
    );
    expect(res.status).toBe(200);
    expect(await res.text()).toBe("ok");
  });
});
```

## 99: What is the difference between wrangler dev and wrangler dev --remote?

By default, `wrangler dev` runs locally and simulates bindings with local storage, which is fast and free. The `--remote` flag runs your code on Cloudflare's network and uses the real resources, such as your real KV namespace or AI models. Use the remote mode to check things the local simulation cannot show.

## 100: How do you define separate environments such as staging and production?

Add an `env` block to the config with overrides for each environment. Pass `--env` to Wrangler to choose one. Each environment can have its own name, routes, vars and bindings.

```jsonc
{
  "name": "my-api",
  "vars": { "LOG_LEVEL": "debug" },
  "env": {
    "production": {
      "name": "my-api-production",
      "vars": { "LOG_LEVEL": "info" },
      "routes": [
        { "pattern": "api.example.com/*", "zone_name": "example.com" },
      ],
    },
  },
}
```

```bash
npx wrangler deploy --env production
```

# Advanced Questions (101-150)

## 101: How does a Worker run across many data centers without a region setting?

Cloudflare uses Anycast, so one IP address is announced from many data centers. A user's request reaches the nearest one, and that data center runs your Worker in a fresh or warm isolate. Your code is deployed to every location in the network, so there is no region to choose. Placement features like Smart Placement change this only for requests that should run closer to a back end.

## 102: Why are Workers cold starts so short?

An isolate is a small V8 context, not an operating system process. Creating one takes milliseconds, and the platform keeps warm isolates for popular Workers. The startup budget is about one second, and the global scope runs once per isolate, so expensive setup at module load adds to that cold start. Move heavy work into lazy initialization.

## 103: How do you keep global state safe in a Worker?

Module-level variables are shared by all requests that run in the same isolate, and that can be many users at once. Never store per-request data in a global variable. Put request data in local variables, or pass it through function arguments. Use Durable Objects or storage when state must be shared on purpose.

```javascript
let lastUser = null; // shared across requests in this isolate: avoid

export default {
  async fetch(request) {
    const user = request.headers.get("x-user-id");
    const local = { user }; // per request: safe
    return Response.json(local);
  },
};
```

## 104: What is the difference between CPU time and wall-clock time?

CPU time is the time your code actively runs on the processor. Wall-clock time is the time from start to finish, which includes waiting for fetches, database calls and timers. Workers limit CPU time, not wall-clock time, so a Worker can wait a long time on I/O while staying within its limit. Heavy parsing, hashing or looping counts against CPU time.

## 105: What does Error 1102 mean?

Error 1102 means your Worker exceeded its CPU time limit. The limit is 10 ms on Free and 30 seconds by default on Paid, up to 5 minutes if you raise it. Fix the cause: move heavy computation into a queue consumer or Workflow step, reduce the work per request, or raise `limits.cpu_ms` when the work truly needs it.

```jsonc
{
  "limits": { "cpu_ms": 100 },
}
```

## 106: What are subrequests and why do they matter?

A subrequest is any outbound call a Worker makes, including `fetch` calls and calls to bindings such as KV, R2, D1 and AI. Each request has a cap, 50 on Free and 10,000 by default on Paid. Fan-out code that calls an API once per item can hit that cap, so batch calls or use one request that returns many items.

## 107: How does a Durable Object guarantee consistency?

Each object runs as a single logical thread, so only one event is handled at a time in the object. Storage operations inside an object are strongly consistent, and `transactionSync` gives you a synchronous transaction on SQLite storage. Two Workers calling the same object never see half-applied writes.

## 108: What are input and output gates in Durable Objects?

Input gates stop the object from starting a new event while a storage operation it depends on is still in flight. Output gates hold back the network responses until the writes they depend on are confirmed. Together they make the single-threaded object safe without you adding locks. Code that waits on `fetch` inside an object still lets other events in, so be careful with `await`s between reads and writes.

## 109: How do you choose a Durable Object location?

Pass a `locationHint` such as `"wnam"` or `"weur"` when you create the object. The platform places the object near that region when it is first created. Use it for objects that should sit near their users, such as a game room in one region. The hint applies only at creation time.

## 110: What are the risks of putting all traffic on one Durable Object?

One object handles events one at a time, so a single hot key becomes a bottleneck and a single point of latency. Shard the work across several objects, such as one per user or per bucket of IDs, and aggregate them when needed. A global counter that every request increments is the classic example to avoid.

## 111: What does WebSocket hibernation save?

With hibernation, the object is removed from memory while its WebSocket connections stay open at the edge. The runtime wakes the object only when a message arrives. This keeps the duration charge low for idle sessions, which matters for chat rooms and dashboards with many quiet connections.

## 112: How consistent is KV across the network?

KV uses eventual consistency. Writes reach the central store first and then replicate to edge caches, and reads can serve a cached value until it expires. Plan for stale reads for seconds to minutes. For data that needs strong guarantees, use D1 or a Durable Object.

## 113: What does D1 read replication with the Sessions API do?

D1 can serve reads from replicas close to the user. The Sessions API, through `env.DB.withSession()`, lets a request keep a bookmark so its reads never go back in time. After a write, the same session reads data at least as new as that write. Without a session, replicas can return older data.

```javascript
export default {
  async fetch(request, env) {
    const bookmark =
      request.headers.get("x-d1-bookmark") ?? "first-unconstrained";
    const session = env.DB.withSession(bookmark);
    const { results } = await session.prepare("SELECT * FROM orders").all();
    const response = Response.json(results);
    response.headers.set("x-d1-bookmark", session.getBookmark() ?? "");
    return response;
  },
};
```

## 114: Are Queues delivery guarantees exactly-once?

Queues delivers messages at least once. A message can be delivered more than once, for example after a retry or a timeout, so consumers must be idempotent. Store a processed key for each job, or make the side effect safe to repeat. Ordering is not guaranteed across batches.

## 115: How do you make a queue consumer idempotent?

Give each job a unique ID, and record that ID before or in the same transaction as the side effect. When a duplicate arrives, check the record and skip the work. For external APIs, pass the job ID as an idempotency key when the API supports it.

## 116: How does a Workflow survive a crash or a long wait?

Each step's return value is saved to durable storage when the step completes. When the Workflow resumes, completed steps return their saved results and do not run again. A `step.sleep` releases the compute, so waits of hours or days cost nothing while they run. Your code in `run` must be deterministic outside steps, because it replays from the top.

## 117: What rules must code inside a Workflow follow?

Put every side effect inside a `step.do` callback, and make each callback idempotent, since it can rerun after a failure. Keep the code between steps pure and deterministic, such as no reads of the current time or random values that change the control flow. Pass large data by ID rather than in the step result, because each step result has a size limit.

## 118: How do you build a saga with Workflows?

Run each forward action in its own `step.do`, and record a compensating action for it. If a later step fails after its retries, run the compensations in reverse order inside their own steps. This keeps the rollback durable, so it finishes even if the process restarts.

## 119: How does Hyperdrive caching work and what should you avoid caching?

Hyperdrive caches the results of popular read queries, and it serves the cached result for later matching queries. Writes are never cached. Caching is a good fit for reference data and product catalogs, and a poor fit for data that must be current, such as account balances. Check the Hyperdrive docs for the current cache controls.

## 120: Why does connection pooling matter for Workers talking to Postgres?

Workers can open many concurrent isolates, and each one could open its own database connection. A Postgres server has a low connection limit, so the database can run out. Hyperdrive keeps a pool at the edge, which lets many Worker invocations share a small set of database connections.

## 121: How do you control AI costs and traffic in Workers AI?

Choose the smallest model that meets the quality bar, cap the input and output sizes, and cache answers for repeated prompts. Routing calls through AI Gateway lets you log, rate limit and cache model requests. You pass the gateway in the run options, so you can change models and providers without changing the calling code.

## 122: What is special about Vectorize index settings?

The dimension and the distance metric are fixed when you create the index. If you change the embedding model to one with a different output size, you must create a new index and re-insert the vectors. Metadata filters work on fields you declare for the index, so plan metadata fields before you load data.

## 123: How do you roll out a new Worker version gradually?

Upload a version with `wrangler versions upload`, then deploy it with a traffic split using `wrangler versions deploy`. For example, send 10% of traffic to the new version and watch errors before you move to 100%. This is safer than an all-at-once deploy for large changes.

```bash
npx wrangler versions upload
npx wrangler versions deploy
```

## 124: How do you roll back a bad deployment?

Use `wrangler rollback` to go back to a previous version. Wrangler keeps recent versions, so the rollback is a fast switch and not a rebuild. Check the retention window in the docs, since old versions expire after a set number of days.

## 125: How do you deploy Workers from CI safely?

Run `wrangler deploy` from a CI job with an API token that has only the permissions the Worker needs. Store the token as a CI secret, not in the repository. Run tests and a dry-run build before deploy, and keep environment names separate, such as `--env staging` and `--env production`.

## 126: What are the risks of putting secrets in vars?

`vars` values are written in the config file, which usually lives in git and is visible to anyone with repository access. Secrets set with `wrangler secret put` are encrypted and not shown in the dashboard after you set them. Use `vars` only for non-sensitive settings.

## 127: What does the request.cf object give you?

`request.cf` holds details about the incoming connection that Cloudflare adds, such as the country, city, colo, ASN and TLS information. You can use it for geo-based routing or for bot checks. It is available on the request that enters the Worker, and it is not a standard Fetch API property.

## 128: How do you validate a JWT in a Worker?

Use `crypto.subtle` to verify the signature with the public key or shared secret. Check the `exp`, `nbf`, `iss` and `aud` claims yourself, because the signature alone does not prove the token is still valid. Pick the algorithm from a fixed allow list, never from the token header.

```javascript
export default {
  async fetch(request, env) {
    const token = request.headers.get("authorization")?.replace("Bearer ", "");
    if (!token) return new Response("unauthorized", { status: 401 });
    const claims = await verifyJwt(token, env.JWT_SECRET);
    return claims
      ? Response.json({ sub: claims.sub })
      : new Response("forbidden", { status: 403 });
  },
};

async function verifyJwt(token, secret) {
  const [header, payload, signature] = token.split(".");
  const key = await crypto.subtle.importKey(
    "raw",
    new TextEncoder().encode(secret),
    { name: "HMAC", hash: "SHA-256" },
    false,
    ["verify"],
  );
  const data = new TextEncoder().encode(`${header}.${payload}`);
  const sig = Uint8Array.from(
    atob(signature.replace(/-/g, "+").replace(/_/g, "/")),
    (c) => c.charCodeAt(0),
  );
  if (!(await crypto.subtle.verify("HMAC", key, sig, data))) return null;
  const claims = JSON.parse(
    atob(payload.replace(/-/g, "+").replace(/_/g, "/")),
  );
  if (claims.exp && claims.exp * 1000 < Date.now()) return null;
  return claims;
}
```

## 129: How do you handle rate limiting at the edge?

For a strict per-client limit, use a Durable Object keyed by the client ID, because one object can count requests without races. For loose limits where small errors are fine, KV is simpler but eventually consistent. Cloudflare also offers rate limiting rules at the zone level, which run before your Worker and cost less when you just need to block floods.

## 130: How do you handle many concurrent requests for the same expensive result?

This problem is called a cache stampede. A Durable Object can hold a promise for the in-flight result, so later requests wait for it instead of starting their own fetch. Once the result is stored in cache or KV, the object can clear its in-flight state. The object's single-threaded model makes this check-and-set safe.

## 131: How do you make an API idempotent with a Durable Object?

Store each idempotency key in the Durable Object's storage with the saved response. When a request arrives with a key you have already seen, return the saved response instead of running the action again. Expire old keys with an alarm, so storage does not grow forever.

## 132: What is Workers for Platforms?

Workers for Platforms lets a SaaS company run code from its customers in a dispatch namespace. A dispatcher Worker routes each request to the right customer script. Each customer script runs in its own isolate, and you can set limits and bindings per script.

## 133: How do Tail Workers help with observability?

A Tail Worker receives logs and exceptions from another Worker after it runs. You can use it to forward logs to a third-party tool, filter sensitive fields or count errors. The Tail Worker gets an array of events per invocation, so it is a good place to build custom alerting.

## 134: How do you rename or delete a Durable Object class safely?

Use migrations. A `renamed_classes` entry maps the old name to the new one, and a `deleted_classes` entry removes a class and its data. Be careful with deletes, because the data is gone for good. Test the migration in staging first, and keep the migration list in order.

```jsonc
{
  "migrations": [
    { "tag": "v1", "new_sqlite_classes": ["Counter"] },
    { "tag": "v2", "renamed_classes": [{ "from": "Counter", "to": "Tally" }] },
  ],
}
```

## 135: How should compatibility dates be rolled out?

Change `compatibility_date` in a separate commit from feature changes, deploy to staging, and run your tests. Read the compatibility changelog for the dates you skip, because each date can change runtime behavior. If a change breaks you, add a flag to turn just that feature off while you fix the code.

## 136: What does nodejs_compat let you import, and what still does not work?

With `nodejs_compat`, modules such as `node:crypto`, `node:buffer`, `node:path` and `node:stream` are available. Packages that expect a file system, a child process or raw sockets still fail, because Workers have no local disk and no shell. Check each package for the APIs it uses before you add it.

## 137: How do npm packages get bundled into a Worker?

Wrangler bundles your code and its dependencies with esbuild into one file, which is uploaded to Cloudflare. The Worker's size limit applies to the bundle, which is 64 MiB uncompressed on the current limits page. Packages with native binaries or dynamic `require` calls often fail to bundle, so check the package's build notes first.

## 138: What causes a Worker to fail with Error 1101?

Error 1101 means the Worker threw an uncaught exception. Common causes are a missing binding, a `JSON.parse` on bad input, a `null` property access or a rejected promise that nobody awaited. Use `wrangler tail` or Workers Logs to find the stack trace, then add a `try`/`catch` or a check where the input is trusted.

## 139: How do you handle large imports into D1?

Split the import into chunks, and send each chunk through `batch` or a queue consumer. Keep each transaction small, so a failed import is easy to retry. For a huge one-time import, a SQL dump file applied with Wrangler is often faster than writing rows from a Worker.

## 140: How should you shard data across Durable Objects?

Pick a key that spreads the load, such as a user ID or a tenant ID, and put the data for that key in its own object. Avoid one object for all data. Choose the shard key so that most requests touch one object, because cross-object calls add latency and failure points.

## 141: When would you choose one Durable Object per user over one per region?

Choose one per user when the data and the writes belong to one person, such as a shopping cart or a draft document. Each user gets a private, consistent state with no contention. Choose one per region when a small number of writers share the data, such as a room in a game server, and you want fewer objects to manage.

## 142: How would you design an edge API that sits in front of a slow origin?

Serve cacheable GET responses from the Cache API or KV, and fall back to the origin on a miss. Use `ctx.waitUntil` to refresh the cache without making the user wait. Set a short timeout on the origin fetch with `AbortSignal.timeout`, and return a stale copy when the origin is slow or down.

```javascript
export default {
  async fetch(request, env, ctx) {
    const cache = caches.default;
    const cached = await cache.match(request);
    try {
      const origin = await fetch(request, {
        signal: AbortSignal.timeout(2000),
      });
      ctx.waitUntil(cache.put(request, origin.clone()));
      return origin;
    } catch {
      return cached ?? new Response("origin unavailable", { status: 503 });
    }
  },
};
```

## 143: How would you handle CORS for a Worker API used from browsers?

Answer the `OPTIONS` preflight request with the allowed methods and headers, and add `Access-Control-Allow-Origin` to every response. Check the `Origin` header against an allow list rather than echoing any origin. Keep the credentials setting consistent with the allow list.

```javascript
const ALLOWED = new Set(["https://app.example.com"]);

export default {
  async fetch(request) {
    const origin = request.headers.get("origin");
    const headers = {
      "access-control-allow-origin": ALLOWED.has(origin) ? origin : "null",
      "access-control-allow-methods": "GET, POST, OPTIONS",
      "access-control-allow-headers": "content-type, authorization",
      vary: "origin",
    };
    if (request.method === "OPTIONS") return new Response(null, { headers });
    return Response.json({ ok: true }, { headers });
  },
};
```

## 144: How does a Worker in front of an origin choose the cache key?

The default cache key is the full URL. To improve the hit rate, drop tracking parameters or normalize headers before the cache lookup, using a custom key in the cache. Always include `Vary` headers for anything that changes the response, such as `Accept-Language`. A wrong key can serve one user's personalized page to another, so keep personal data out of cached responses.

## 145: What is the trade-off between Workers and a container or VM for a long job?

Workers are built for short, event-driven work with a small CPU budget. Long, CPU-heavy jobs such as video encoding or large model training do not fit. For those, use Queues plus Workflows to split the job into steps, or use Cloudflare Containers or an external service for the heavy part. Keep the Worker as the coordinator.

## 146: How would you design a nightly report with Cron, Queues and Workflows?

A Cron Trigger runs a small `scheduled` handler that enqueues one message per tenant. A queue consumer picks each message and starts a Workflow instance for the tenant. The Workflow loads data in steps, builds the report, stores it in R2 and emails a link. Each stage retries on its own, and one failed tenant does not block the others.

## 147: How would you build a live chat room on Workers?

Use one Durable Object per room. Clients open a WebSocket to a Worker that forwards the upgrade request to the room's object. The object uses hibernation to hold the sockets, stores recent messages in its SQLite storage, and broadcasts each new message to the connected sockets. Add an authentication check in the Worker before the upgrade.

## 148: How would you find the cause of a spike in CPU exceeded errors?

Check Workers Logs for the failing invocations and the time they started, then compare with recent deploys. Look at the code path that runs for those requests, such as large JSON parsing, a loop over a big list or heavy crypto. Measure with timing logs or the CPU time field in the logs, then move the heavy part into a queue or reduce its input size.

## 149: How would you choose between KV, D1, Durable Objects and R2 for a new feature?

Use R2 for large files and binary objects. Use KV for global, read-heavy settings where eventual consistency is acceptable. Use D1 for relational data that many requests query. Use a Durable Object when one writer must coordinate a single key with strong consistency. Mixing them is normal, for example D1 for records with files in R2.

## 150: How do you control the cost of a high-traffic Worker?

The Paid plan charges a flat monthly fee, then per million requests and per million CPU milliseconds beyond the included amounts. Keep CPU time per request low, cache responses at the edge, batch subrequests and avoid waiting on a database for every hit. Watch the usage graphs in the dashboard, and set budgets or alerts so a traffic spike does not surprise you.
