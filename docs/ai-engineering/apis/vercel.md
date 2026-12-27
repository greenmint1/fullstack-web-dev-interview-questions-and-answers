# Vercel Interview Questions and Answers

_Last updated: December 9, 2026_

150 Vercel interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers follow the Vercel platform as documented in December 2026, including Fluid compute, Global Config (formerly Edge Config), Vercel Queues and Workflows (both in beta), Vercel Sandbox and AI Gateway. Code examples are in JavaScript and TypeScript, and framework examples use the Next.js App Router unless noted.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Vercel?](#1-what-is-vercel)
- [2: What is the difference between a project and a deployment on Vercel?](#2-what-is-the-difference-between-a-project-and-a-deployment-on-vercel)
- [3: What is a preview deployment?](#3-what-is-a-preview-deployment)
- [4: What makes a deployment a production deployment?](#4-what-makes-a-deployment-a-production-deployment)
- [5: How does the Git integration trigger a deployment?](#5-how-does-the-git-integration-trigger-a-deployment)
- [6: What does the CLI deploy command do by default?](#6-what-does-the-cli-deploy-command-do-by-default)
- [7: What does vercel link do?](#7-what-does-vercel-link-do)
- [8: What is vercel.json used for?](#8-what-is-verceljson-used-for)
- [9: What is vercel.ts?](#9-what-is-vercelts)
- [10: Where does the build run?](#10-where-does-the-build-run)
- [11: What is the Root Directory setting?](#11-what-is-the-root-directory-setting)
- [12: What is an environment variable scope in Vercel?](#12-what-is-an-environment-variable-scope-in-vercel)
- [13: How do you read environment variables in a Node.js function?](#13-how-do-you-read-environment-variables-in-a-nodejs-function)
- [14: Why are NEXT_PUBLIC variables visible in the browser?](#14-why-are-next_public-variables-visible-in-the-browser)
- [15: How do you pull environment variables to your machine?](#15-how-do-you-pull-environment-variables-to-your-machine)
- [16: Do you need to redeploy after you change an environment variable?](#16-do-you-need-to-redeploy-after-you-change-an-environment-variable)
- [17: What is the Development environment in Vercel?](#17-what-is-the-development-environment-in-vercel)
- [18: What is a custom domain?](#18-what-is-a-custom-domain)
- [19: How does Vercel handle HTTPS for a custom domain?](#19-how-does-vercel-handle-https-for-a-custom-domain)
- [20: How do apex domains and subdomains differ in DNS setup?](#20-how-do-apex-domains-and-subdomains-differ-in-dns-setup)
- [21: What is a Vercel Function?](#21-what-is-a-vercel-function)
- [22: How do you write a basic API route without a framework?](#22-how-do-you-write-a-basic-api-route-without-a-framework)
- [23: What is the Node.js runtime on Vercel?](#23-what-is-the-nodejs-runtime-on-vercel)
- [24: What is the Edge runtime?](#24-what-is-the-edge-runtime)
- [25: What is Fluid compute?](#25-what-is-fluid-compute)
- [26: What is the default maximum duration of a function?](#26-what-is-the-default-maximum-duration-of-a-function)
- [27: How do you change the maximum duration of a Next.js route?](#27-how-do-you-change-the-maximum-duration-of-a-nextjs-route)
- [28: What can you write to inside a Vercel Function?](#28-what-can-you-write-to-inside-a-vercel-function)
- [29: What does the CDN do on Vercel?](#29-what-does-the-cdn-do-on-vercel)
- [30: What is a rewrite in vercel.json?](#30-what-is-a-rewrite-in-verceljson)
- [31: How is a redirect different from a rewrite?](#31-how-is-a-redirect-different-from-a-rewrite)
- [32: How do you add response headers in Vercel?](#32-how-do-you-add-response-headers-in-vercel)
- [33: What is Incremental Static Regeneration?](#33-what-is-incremental-static-regeneration)
- [34: How do you set the revalidation time for a Next.js page?](#34-how-do-you-set-the-revalidation-time-for-a-nextjs-page)
- [35: What is Routing Middleware?](#35-what-is-routing-middleware)
- [36: Does Routing Middleware run before or after the cache?](#36-does-routing-middleware-run-before-or-after-the-cache)
- [37: What is Vercel Blob?](#37-what-is-vercel-blob)
- [38: What is Global Config?](#38-what-is-global-config)
- [39: How do you define a cron job?](#39-how-do-you-define-a-cron-job)
- [40: What is a deploy hook?](#40-what-is-a-deploy-hook)
- [41: What is Deployment Protection?](#41-what-is-deployment-protection)
- [42: What is the Vercel Firewall?](#42-what-is-the-vercel-firewall)
- [43: What are runtime logs?](#43-what-are-runtime-logs)
- [44: What is Vercel Observability?](#44-what-is-vercel-observability)
- [45: What is the difference between a rollback and a promotion?](#45-what-is-the-difference-between-a-rollback-and-a-promotion)
- [46: What is Vercel AI Gateway?](#46-what-is-vercel-ai-gateway)
- [47: What is a model string in AI Gateway?](#47-what-is-a-model-string-in-ai-gateway)
- [48: How do you authenticate to AI Gateway?](#48-how-do-you-authenticate-to-ai-gateway)
- [49: What is Vercel Sandbox?](#49-what-is-vercel-sandbox)
- [50: What is Vercel Queues?](#50-what-is-vercel-queues)

### Moderate Questions (51-100)

- [51: How do you deploy several apps from one monorepo?](#51-how-do-you-deploy-several-apps-from-one-monorepo)
- [52: How does the Ignored Build Step setting work?](#52-how-does-the-ignored-build-step-setting-work)
- [53: How do you set maxDuration in vercel.ts?](#53-how-do-you-set-maxduration-in-vercelts)
- [54: How do you set function memory when Fluid compute is on?](#54-how-do-you-set-function-memory-when-fluid-compute-is-on)
- [55: How do you stream a response from a Node.js function?](#55-how-do-you-stream-a-response-from-a-nodejs-function)
- [56: Why can a streamed response still get cut off?](#56-why-can-a-streamed-response-still-get-cut-off)
- [57: What does waitUntil do?](#57-what-does-waituntil-do)
- [58: What happens to a waitUntil promise if the function times out?](#58-what-happens-to-a-waituntil-promise-if-the-function-times-out)
- [59: How do you use different environment variable values for a Git branch?](#59-how-do-you-use-different-environment-variable-values-for-a-git-branch)
- [60: How do you rotate a secret environment variable safely?](#60-how-do-you-rotate-a-secret-environment-variable-safely)
- [61: What is a sensitive environment variable?](#61-what-is-a-sensitive-environment-variable)
- [62: How do you upload files from a browser to Vercel Blob?](#62-how-do-you-upload-files-from-a-browser-to-vercel-blob)
- [63: What does the access option do in Vercel Blob?](#63-what-does-the-access-option-do-in-vercel-blob)
- [64: How do you read a Global Config value in a function?](#64-how-do-you-read-a-global-config-value-in-a-function)
- [65: How do you protect a cron endpoint?](#65-how-do-you-protect-a-cron-endpoint)
- [66: Can a cron job run twice or not at all?](#66-can-a-cron-job-run-twice-or-not-at-all)
- [67: What are the cron limits on the Hobby plan?](#67-what-are-the-cron-limits-on-the-hobby-plan)
- [68: How does a cron route know which schedule triggered it?](#68-how-does-a-cron-route-know-which-schedule-triggered-it)
- [69: How do you send a message to Vercel Queues?](#69-how-do-you-send-a-message-to-vercel-queues)
- [70: How do you connect a route to a Queues topic?](#70-how-do-you-connect-a-route-to-a-queues-topic)
- [71: How do you configure Routing Middleware in vercel.json?](#71-how-do-you-configure-routing-middleware-in-verceljson)
- [72: How do you read the visitor's country in Routing Middleware?](#72-how-do-you-read-the-visitors-country-in-routing-middleware)
- [73: When should you use static rules instead of Routing Middleware?](#73-when-should-you-use-static-rules-instead-of-routing-middleware)
- [74: What problem does skew protection solve?](#74-what-problem-does-skew-protection-solve)
- [75: How does a client tell Vercel which deployment it came from?](#75-how-does-a-client-tell-vercel-which-deployment-it-came-from)
- [76: What is a custom firewall rule?](#76-what-is-a-custom-firewall-rule)
- [77: When would you use IP blocks or attack mode?](#77-when-would-you-use-ip-blocks-or-attack-mode)
- [78: How does a rolling release differ from a normal production promotion?](#78-how-does-a-rolling-release-differ-from-a-normal-production-promotion)
- [79: How do you run a rolling release from the CLI?](#79-how-do-you-run-a-rolling-release-from-the-cli)
- [80: How do you roll back production from the CLI?](#80-how-do-you-roll-back-production-from-the-cli)
- [81: How do you check a deployment from the terminal?](#81-how-do-you-check-a-deployment-from-the-terminal)
- [82: How do you read runtime logs from the CLI?](#82-how-do-you-read-runtime-logs-from-the-cli)
- [83: What are drains?](#83-what-are-drains)
- [84: How do you add tracing to a Vercel Function?](#84-how-do-you-add-tracing-to-a-vercel-function)
- [85: How do you clear the cache from the CLI?](#85-how-do-you-clear-the-cache-from-the-cli)
- [86: How do you set Cache-Control so the CDN caches a response?](#86-how-do-you-set-cache-control-so-the-cdn-caches-a-response)
- [87: How does tag-based revalidation work in Next.js on Vercel?](#87-how-does-tag-based-revalidation-work-in-nextjs-on-vercel)
- [88: How do preview environment variables differ from production ones?](#88-how-do-preview-environment-variables-differ-from-production-ones)
- [89: How do you add a domain from the CLI?](#89-how-do-you-add-a-domain-from-the-cli)
- [90: How do you add a redirect from the CLI?](#90-how-do-you-add-a-redirect-from-the-cli)
- [91: How does BotID protect a route?](#91-how-does-botid-protect-a-route)
- [92: What does BotID cost?](#92-what-does-botid-cost)
- [93: How do you call a model through AI Gateway from a Vercel Function?](#93-how-do-you-call-a-model-through-ai-gateway-from-a-vercel-function)
- [94: How do AI Gateway budgets work?](#94-how-do-ai-gateway-budgets-work)
- [95: How does provider failover work in AI Gateway?](#95-how-does-provider-failover-work-in-ai-gateway)
- [96: What is BYOK in AI Gateway?](#96-what-is-byok-in-ai-gateway)
- [97: How do you run agent-generated code in Vercel Sandbox?](#97-how-do-you-run-agent-generated-code-in-vercel-sandbox)
- [98: What is the default timeout of a sandbox?](#98-what-is-the-default-timeout-of-a-sandbox)
- [99: What is a persistent sandbox?](#99-what-is-a-persistent-sandbox)
- [100: How do you handle an LLM call that runs longer than a function's limit?](#100-how-do-you-handle-an-llm-call-that-runs-longer-than-a-functions-limit)

### Advanced Questions (101-150)

- [101: How does Fluid compute change the way you handle shared state in a function?](#101-how-does-fluid-compute-change-the-way-you-handle-shared-state-in-a-function)
- [102: Can you rely on a module-level cache for correctness?](#102-can-you-rely-on-a-module-level-cache-for-correctness)
- [103: How does Active CPU billing affect an I/O-heavy route?](#103-how-does-active-cpu-billing-affect-an-io-heavy-route)
- [104: What happens to a function that nobody calls for a while?](#104-what-happens-to-a-function-that-nobody-calls-for-a-while)
- [105: How do regions and failover work for Node.js functions?](#105-how-do-regions-and-failover-work-for-nodejs-functions)
- [106: How should you pick a function region for a database-backed API?](#106-how-should-you-pick-a-function-region-for-a-database-backed-api)
- [107: What is the extended max duration beta?](#107-what-is-the-extended-max-duration-beta)
- [108: Why does an idle HTTP/1.1 connection matter for long functions?](#108-why-does-an-idle-http11-connection-matter-for-long-functions)
- [109: How does ISR interact with the CDN and function invocations?](#109-how-does-isr-interact-with-the-cdn-and-function-invocations)
- [110: How do you prevent a flood of regenerations after a cache expires?](#110-how-do-you-prevent-a-flood-of-regenerations-after-a-cache-expires)
- [111: How do you make an on-demand revalidation endpoint safe?](#111-how-do-you-make-an-on-demand-revalidation-endpoint-safe)
- [112: How does skew protection decide where a request goes?](#112-how-does-skew-protection-decide-where-a-request-goes)
- [113: How do rolling releases and skew protection work together?](#113-how-do-rolling-releases-and-skew-protection-work-together)
- [114: How would you ship a breaking database change without downtime on Vercel?](#114-how-would-you-ship-a-breaking-database-change-without-downtime-on-vercel)
- [115: How do you stop a cron job from running twice at the same time?](#115-how-do-you-stop-a-cron-job-from-running-twice-at-the-same-time)
- [116: How does Routing Middleware affect caching and cost?](#116-how-does-routing-middleware-affect-caching-and-cost)
- [117: Why use Global Config for feature flags instead of environment variables?](#117-why-use-global-config-for-feature-flags-instead-of-environment-variables)
- [118: When is Global Config the wrong store?](#118-when-is-global-config-the-wrong-store)
- [119: How do you handle a large file upload to Vercel Blob?](#119-how-do-you-handle-a-large-file-upload-to-vercel-blob)
- [120: How do you layer defenses for a public API?](#120-how-do-you-layer-defenses-for-a-public-api)
- [121: What is the risk of a WAF bypass rule for BotID?](#121-what-is-the-risk-of-a-waf-bypass-rule-for-botid)
- [122: How do you protect an expensive LLM endpoint from abuse?](#122-how-do-you-protect-an-expensive-llm-endpoint-from-abuse)
- [123: Are AI Gateway budgets hard limits?](#123-are-ai-gateway-budgets-hard-limits)
- [124: What can go wrong when AI Gateway fails over to another provider?](#124-what-can-go-wrong-when-ai-gateway-fails-over-to-another-provider)
- [125: How do you track AI spend per customer?](#125-how-do-you-track-ai-spend-per-customer)
- [126: How do sandbox network policies work?](#126-how-do-sandbox-network-policies-work)
- [127: How does Vercel Sandbox isolate untrusted code?](#127-how-does-vercel-sandbox-isolate-untrusted-code)
- [128: When should agent-generated code run in a sandbox instead of a function?](#128-when-should-agent-generated-code-run-in-a-sandbox-instead-of-a-function)
- [129: How do you choose between Cron, Queues, Workflows and Daemons?](#129-how-do-you-choose-between-cron-queues-workflows-and-daemons)
- [130: How do you write a durable multi-step AI job with Workflows?](#130-how-do-you-write-a-durable-multi-step-ai-job-with-workflows)
- [131: How do you handle duplicate messages from Queues?](#131-how-do-you-handle-duplicate-messages-from-queues)
- [132: When is fan-out with consumer groups useful?](#132-when-is-fan-out-with-consumer-groups-useful)
- [133: How do you trace one AI request across your function, the gateway and your database?](#133-how-do-you-trace-one-ai-request-across-your-function-the-gateway-and-your-database)
- [134: What should you consider before sending logs to a drain?](#134-what-should-you-consider-before-sending-logs-to-a-drain)
- [135: How do you run an A/B test with Global Config and Routing Middleware?](#135-how-do-you-run-an-ab-test-with-global-config-and-routing-middleware)
- [136: Why must you not put secrets in NEXT_PUBLIC variables or the build output?](#136-why-must-you-not-put-secrets-in-next_public-variables-or-the-build-output)
- [137: How does Instant Rollback affect the CRON_SECRET value?](#137-how-does-instant-rollback-affect-the-cron_secret-value)
- [138: Which deployments can you roll back to?](#138-which-deployments-can-you-roll-back-to)
- [139: What is the difference between promoting a preview and promoting a staged build?](#139-what-is-the-difference-between-promoting-a-preview-and-promoting-a-staged-build)
- [140: When would you define routes in vercel.ts instead of middleware?](#140-when-would-you-define-routes-in-vercelts-instead-of-middleware)
- [141: How do you layer timeouts for an upstream model call?](#141-how-do-you-layer-timeouts-for-an-upstream-model-call)
- [142: How do you manage database connections under Fluid compute?](#142-how-do-you-manage-database-connections-under-fluid-compute)
- [143: Can you run a WebSocket server on Vercel Functions?](#143-can-you-run-a-websocket-server-on-vercel-functions)
- [144: How do you let a function reach a private database?](#144-how-do-you-let-a-function-reach-a-private-database)
- [145: How do you run automated tests against a protected preview deployment?](#145-how-do-you-run-automated-tests-against-a-protected-preview-deployment)
- [146: How do you keep monorepo builds fast?](#146-how-do-you-keep-monorepo-builds-fast)
- [147: How does region choice affect a Workflow run?](#147-how-does-region-choice-affect-a-workflow-run)
- [148: A release doubled your error rate. What do you do?](#148-a-release-doubled-your-error-rate-what-do-you-do)
- [149: What changes when you move a long-running Node.js server to Vercel?](#149-what-changes-when-you-move-a-long-running-nodejs-server-to-vercel)
- [150: How would you design an AI agent product on Vercel?](#150-how-would-you-design-an-ai-agent-product-on-vercel)

---

# Easy Questions (1-50)

## 1: What is Vercel?

Vercel is a cloud platform for hosting web frontends, backend APIs and AI features. It builds your code from a Git repository or the CLI, publishes the result to a global CDN, and runs server code as Vercel Functions. Most teams use it with Next.js, but it also supports many other frameworks and plain Node.js projects.

## 2: What is the difference between a project and a deployment on Vercel?

A project is the container that holds your settings, environment variables, domains and Git connection for one app. A deployment is one immutable build of that project at a specific commit or upload. Each push or CLI deploy creates a new deployment, and the project decides which deployment serves traffic.

## 3: What is a preview deployment?

A preview deployment is a deployment that is not served on your production domain. Vercel creates one for each pushed branch or pull request by default, and gives it its own URL. Teams use previews to review changes and run tests before merging.

## 4: What makes a deployment a production deployment?

A deployment becomes production when it is built from the production branch, which is usually `main`, or when someone promotes it or deploys with `vercel --prod`. Production deployments serve your production domains and are the only ones that run cron jobs.

## 5: How does the Git integration trigger a deployment?

When you connect a repository, Vercel watches the Git provider for pushes. Each push to a branch creates a deployment for that branch, and a push to the production branch creates a production deployment. Vercel also posts a status check and a preview link back on the pull request.

## 6: What does the CLI deploy command do by default?

Running `vercel` in a linked project folder uploads the source, builds it on Vercel and creates a preview deployment. It prints the URL when the build finishes. Running `vercel --prod` creates a production deployment instead.

```bash
npm i -g vercel
vercel login
vercel link
vercel           # preview deployment
vercel --prod    # production deployment
```

## 7: What does vercel link do?

`vercel link` connects a local folder to an existing Vercel project. It writes a `.vercel` folder with the project ID and team ID, so later commands like `vercel env pull` and `vercel deploy` know which project to use. The `.vercel` folder should be ignored by Git.

## 8: What is vercel.json used for?

`vercel.json` is a static configuration file in the project root. You use it to set build commands, redirects, rewrites, headers, cron jobs, function settings and other routing rules. Vercel reads it at deploy time, so changes take effect after a new deployment.

## 9: What is vercel.ts?

`vercel.ts` is a TypeScript alternative to `vercel.json`. It exports a typed `config` object and runs at build time, so you can compute values, read environment variables or add route helpers. A project should use either `vercel.ts` or `vercel.json`, not both.

## 10: Where does the build run?

Vercel runs the build in its own build environment, not on your laptop. It installs dependencies, runs the build command, and uploads the output to the platform. For Vercel to build prebuilt output on your machine, you use `vercel build` and then `vercel deploy --prebuilt`.

## 11: What is the Root Directory setting?

The Root Directory tells Vercel which folder of the repository holds the app's `package.json`. You change it for monorepos or when the app lives in a subfolder such as `apps/web`. Vercel only builds and detects the framework inside that folder.

## 12: What is an environment variable scope in Vercel?

Each environment variable is assigned to one or more environments: Production, Preview and Development. A variable can also be limited to a specific Git branch in the Preview environment. This lets you use a test database for previews and a live database for production with the same variable name.

## 13: How do you read environment variables in a Node.js function?

Use `process.env`. Vercel injects the values that match the environment of the deployment when the function starts.

```js
export default function handler(request, response) {
  const dbUrl = process.env.DATABASE_URL;
  response.status(200).json({ configured: Boolean(dbUrl) });
}
```

## 14: Why are NEXT_PUBLIC variables visible in the browser?

Next.js inlines any variable whose name starts with `NEXT_PUBLIC_` into the client JavaScript at build time. Anyone who loads the page can read it. Keep secrets out of that prefix and read them only on the server.

## 15: How do you pull environment variables to your machine?

Run `vercel env pull`. It writes the variables for the development environment to `.env.local` by default. You can pass a file name, and you can pick another environment with `--environment`.

```bash
vercel env pull .env.local
vercel env pull .env.production.local --environment=production
```

## 16: Do you need to redeploy after you change an environment variable?

Yes. A deployment captures environment variable values when it is built, so a change affects only new deployments. To apply a change to the current production deployment, redeploy it. Teams often forget this step after they rotate a secret.

## 17: What is the Development environment in Vercel?

The Development environment holds variables for local work with `vercel dev` and for values pulled with `vercel env pull`. It is separate from Preview and Production, so local tests do not touch production data.

## 18: What is a custom domain?

A custom domain is your own domain, such as `example.com`, pointed at a Vercel project. You add it in the project's Domains settings or with the CLI, then set the DNS records that Vercel shows. Vercel then routes traffic for that domain to the production deployment.

## 19: How does Vercel handle HTTPS for a custom domain?

Vercel issues and renews TLS certificates for each domain automatically once DNS points to Vercel. You do not need to upload a certificate for a normal setup. HTTPS is on by default for every deployment URL as well.

## 20: How do apex domains and subdomains differ in DNS setup?

A subdomain such as `www.example.com` usually uses a CNAME record that points to the value Vercel shows. An apex domain such as `example.com` cannot use a CNAME at the root in standard DNS, so you add the A or ALIAS record that Vercel lists. Use the exact records shown in the dashboard, because they can change.

## 21: What is a Vercel Function?

A Vercel Function is server code that runs on demand when a request reaches a route. It can be an API route, a server-rendered page, or a route handler in a framework. Each function is bundled at build time and runs in a region you choose, with logs and metrics in the dashboard.

## 22: How do you write a basic API route without a framework?

Put a file in the `api` folder at the project root. Vercel detects it and creates a function from it.

```js
// api/hello.js
export default function handler(request, response) {
  response.status(200).json({ message: "Hello from Vercel" });
}
```

## 23: What is the Node.js runtime on Vercel?

The Node.js runtime runs your function on a Node.js version that you select in the project settings. It supports the full Node.js API, streaming responses and common npm packages. Most new server code on Vercel runs on this runtime.

## 24: What is the Edge runtime?

The Edge runtime runs code on V8 isolates close to the user with fast startup. It supports a smaller set of Web APIs than Node.js and has stricter limits. Node.js is the runtime that most server code uses today, and the Edge runtime fits cases where a very small, fast handler matters more than full Node.js support.

## 25: What is Fluid compute?

Fluid compute is Vercel's function execution model. A function instance can handle several requests at the same time, and it is reused across requests instead of being started for each one. It is on by default for new projects, and it changes how memory and duration are configured and billed.

## 26: What is the default maximum duration of a function?

With Fluid compute, the default maximum duration is 300 seconds (5 minutes) on Hobby, Pro and Enterprise. Pro and Enterprise can raise the maximum to 800 seconds in project settings or config. Longer durations are covered by an extended beta for specific runtimes.

## 27: How do you change the maximum duration of a Next.js route?

Export a `maxDuration` value from the route file. The value is in seconds and must stay within your plan's limit.

```ts
// app/api/summarize/route.ts
export const maxDuration = 60;

export async function POST(request: Request) {
  return Response.json({ ok: true });
}
```

## 28: What can you write to inside a Vercel Function?

The function filesystem is read-only, except for `/tmp`. You can use `/tmp` as scratch space up to 500 MB, but files there belong to one instance and disappear when the instance stops. Store durable data in a database, Blob or another storage service.

## 29: What does the CDN do on Vercel?

The Vercel CDN sits in front of your deployment. It serves static files from the edge, caches responses that have cache headers, and forwards other requests to your functions. Static assets are cached automatically, and your code can control caching for other responses with headers.

## 30: What is a rewrite in vercel.json?

A rewrite maps an incoming path to a different destination but keeps the URL the same for the visitor. The destination can be another path in your project or an external URL. Use rewrites to proxy an API or to serve a page at a friendly path.

```json
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "rewrites": [{ "source": "/blog/:slug", "destination": "/posts/:slug" }]
}
```

## 31: How is a redirect different from a rewrite?

A redirect sends the browser to a new URL with a status code such as 301 or 308, so the address bar changes. A rewrite happens on the server side and the visitor keeps the original URL. Use a redirect when the old URL should go away for good.

## 32: How do you add response headers in Vercel?

Use the `headers` property in `vercel.json` or `vercel.ts`. Each entry has a source pattern and a list of key and value pairs. This is useful for security headers and cache rules that apply to many routes.

## 33: What is Incremental Static Regeneration?

Incremental Static Regeneration, or ISR, lets a page be generated once and then refreshed in the background after a set time or on demand. Visitors get the cached page fast, and the next request after the timeout starts a rebuild. On Vercel, ISR is backed by the CDN and by functions that do the regeneration.

## 34: How do you set the revalidation time for a Next.js page?

Export a `revalidate` value in seconds from the route or page. After that many seconds, the next request can get a stale page while Vercel regenerates it in the background.

```ts
// app/products/page.tsx
export const revalidate = 300;

export default async function Page() {
  const res = await fetch('https://api.example.com/products');
  const products = await res.json();
  return <pre>{JSON.stringify(products, null, 2)}</pre>;
}
```

## 35: What is Routing Middleware?

Routing Middleware is code that runs before a request is matched to a file or cached response. It can read the request, then rewrite, redirect, add headers or continue. It runs on every matching request, so it is best for decisions that static rules cannot make.

## 36: Does Routing Middleware run before or after the cache?

It runs before the cache. That is why it works for personalizing content that is otherwise static, such as showing a different page to visitors in a test group. The trade-off is that it adds work to every matching request, so you should limit it with a matcher.

## 37: What is Vercel Blob?

Vercel Blob is object storage for files such as images, videos and user uploads. You store and read files with the `@vercel/blob` package, and each file gets a URL. Blob stores can be public or private, and access is controlled per file with the `access` option.

## 38: What is Global Config?

Global Config is a global key-value store for values you read often and change rarely, such as feature flags, A/B test settings, redirects and blocked IPs. It was previously called Edge Config, and the store itself did not change when it was renamed. Reads from your functions and middleware are usually very fast.

## 39: How do you define a cron job?

Add a `crons` entry in `vercel.json` or `vercel.ts`. Each entry has a `path` for the route to call and a `schedule` written as a cron expression. Vercel calls that route on the schedule, but only on production deployments.

```json
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "crons": [{ "path": "/api/cleanup", "schedule": "0 0 * * *" }]
}
```

## 40: What is a deploy hook?

A deploy hook is a unique URL that starts a new deployment when someone sends a request to it. A content management system can call it after an editor publishes a change, so the site rebuilds. You create hooks in the project's Git settings or with `vercel deploy-hooks create`.

## 41: What is Deployment Protection?

Deployment Protection restricts who can open preview deployments or other non-public URLs. Depending on the plan, it can require a Vercel login, a password or a trusted IP. It protects work in progress from being seen by people who only have the URL.

## 42: What is the Vercel Firewall?

The Vercel Firewall is a security layer in front of your deployments. It includes managed rulesets, custom rules written as conditions and actions, IP blocking, and an attack mode for active incidents. You can see its decisions in the Firewall tab of the project.

## 43: What are runtime logs?

Runtime logs are the messages your functions print with `console.log`, plus the request metadata Vercel records for each invocation. You can view them in the dashboard, filter them by path or status, and query them from the CLI with `vercel logs`.

## 44: What is Vercel Observability?

Observability is the set of dashboards for your project's traffic, function invocations, errors, latency and usage. It helps you see which routes are slow and which deployments caused an error spike. Some advanced insights need the paid Observability Plus add-on.

## 45: What is the difference between a rollback and a promotion?

A promotion makes an existing deployment the current production deployment, so its domains point to it. A rollback does the same thing for an older deployment that previously served production. Rollbacks are for undoing a bad release quickly without rebuilding.

## 46: What is Vercel AI Gateway?

AI Gateway is a hosted API that sends requests to AI model providers through one endpoint and one credential. It gives you request logs, spending controls, provider failover and a shared billing view. Your app can call it from Vercel or from any other host.

## 47: What is a model string in AI Gateway?

A model string has the form `provider/model`, for example `openai/` followed by the model name. Gateway uses the prefix to pick the provider and the rest to pick the model. Check the model list in the AI Gateway docs, because model names change often.

## 48: How do you authenticate to AI Gateway?

You can use an AI Gateway API key in the `AI_GATEWAY_API_KEY` environment variable. Code running on a Vercel deployment can also use OpenID Connect (OIDC) tokens, which avoid storing a long-lived key. Choose one method per environment and keep keys out of the browser.

## 49: What is Vercel Sandbox?

Vercel Sandbox runs untrusted or AI-generated code in an isolated Linux microVM. You create a sandbox from code with the `@vercel/sandbox` package, run commands inside it, read and write files, and stop it when you are done. It is meant for running code that you do not fully trust.

## 50: What is Vercel Queues?

Vercel Queues is a messaging service for background work. A producer sends a message to a topic, and a consumer function processes it, with automatic retries and at-least-once delivery. Queues is in beta and is the service that powers Vercel Workflows.

# Moderate Questions (51-100)

## 51: How do you deploy several apps from one monorepo?

Create one Vercel project per app and set each project's Root Directory to that app's folder, such as `apps/web` or `apps/docs`. Each project then builds only its own app and gets its own domains and environment variables. A shared package in the repo is built as part of each app's install and build.

## 52: How does the Ignored Build Step setting work?

The Ignored Build Step is a shell command in the project settings that runs before each build. If the command exits with code 0, Vercel skips the build for that commit. A common pattern is to check with `git diff` whether files that affect the app changed, so a docs-only commit does not build the web app.

## 53: How do you set maxDuration in vercel.ts?

Add a `functions` entry keyed by the path or glob of the function, and set `maxDuration` in seconds. The value must stay within your plan's limit.

```ts
// vercel.ts
import type { VercelConfig } from "@vercel/config/v1";

export const config: VercelConfig = {
  functions: {
    "app/api/summarize/route.ts": { maxDuration: 120 },
  },
};
```

## 54: How do you set function memory when Fluid compute is on?

With Fluid compute enabled, you set function memory in the Functions section of the project dashboard, not in `vercel.ts` or `vercel.json`. The config files do not accept a memory value in that mode. Use the config file for duration, regions and runtime, and the dashboard for memory.

## 55: How do you stream a response from a Node.js function?

Return a `Response` whose body is a `ReadableStream`. Vercel sends each chunk to the client as the function writes it. This is the pattern for streaming tokens from a model.

```ts
// app/api/stream/route.ts
export const maxDuration = 120;

export async function POST() {
  const encoder = new TextEncoder();
  const stream = new ReadableStream({
    async start(controller) {
      for (const word of ["Hello", " from", " a", " stream"]) {
        controller.enqueue(encoder.encode(word));
        await new Promise((resolve) => setTimeout(resolve, 200));
      }
      controller.close();
    },
  });

  return new Response(stream, {
    headers: { "Content-Type": "text/plain; charset=utf-8" },
  });
}
```

## 56: Why can a streamed response still get cut off?

Three things commonly end a stream early. The function can reach its maximum duration, the client can close the tab or lose its connection, and an idle HTTP/1.1 connection can be closed by a client or proxy when no bytes move for a while. For long model calls, raise `maxDuration`, handle client aborts, and send a small heartbeat chunk while you wait.

## 57: What does waitUntil do?

`waitUntil` from `@vercel/functions` lets you run a promise after the response has been sent. The function keeps running until that promise settles or the maximum duration is reached. Use it for logging, analytics or cache writes that should not delay the visitor.

```js
import { waitUntil } from "@vercel/functions";

export async function POST(request) {
  const body = await request.json();
  waitUntil(saveAuditEvent(body));
  return Response.json({ ok: true });
}

async function saveAuditEvent(event) {
  // write to a database or a queue here
}
```

## 58: What happens to a waitUntil promise if the function times out?

The promise shares the function's duration limit, so it counts against the same clock as the request. If the limit is reached first, Vercel cancels any unfinished `waitUntil` work. Design background work so that a partial run is safe, or move long jobs to Queues or Workflows.

## 59: How do you use different environment variable values for a Git branch?

In the Preview environment, you can assign a variable to one branch name, such as `staging`. Preview deployments from that branch receive the branch value, and other previews receive the general Preview value. This is useful for pointing a staging branch at a staging API.

## 60: How do you rotate a secret environment variable safely?

Add the new value, redeploy the production deployment, and confirm the new deployment works. Then remove the old value from any other system that uses it. If a cron job reads a secret from its environment, check the cron logs after the rotation to confirm the first run passes.

## 61: What is a sensitive environment variable?

A sensitive environment variable is one that Vercel stores so that its value cannot be read back in the dashboard or with `vercel env pull`. You can still use it in your code at runtime. Use it for API keys and database passwords, and record the value in your own secret manager, because you cannot view it again after you save it.

## 62: How do you upload files from a browser to Vercel Blob?

Avoid sending big files through your function body. Your server route creates a short-lived client token with `handleUpload`, the browser uploads directly to Blob with the `upload` helper from `@vercel/blob/client`, and your route gets a callback when the upload finishes. This keeps large uploads away from function size limits and runtime cost.

## 63: What does the access option do in Vercel Blob?

The `access` option tells Blob whether a file is `'public'` or `'private'`. Most Blob methods require it, and it must match the store's setting. A public file has a URL anyone can open, and a private file needs a server that reads it with the store's token.

## 64: How do you read a Global Config value in a function?

Install `@vercel/global-config`, set the `GLOBAL_CONFIG` environment variable to the store's connection string, and call `get` for one key, `getAll` for every key, or `has` to check whether a key exists. Reads are fast because the value is replicated near the function.

```ts
// api/flag.ts
import { get } from "@vercel/global-config";

export async function GET() {
  const enabled = await get("betaUiEnabled");
  return Response.json({ enabled });
}
```

## 65: How do you protect a cron endpoint?

Set a `CRON_SECRET` environment variable in the project. Vercel sends its value in the `Authorization` header as `Bearer <secret>` when it calls the cron route. Your handler compares the header with `process.env.CRON_SECRET` and returns 401 if they do not match.

```ts
// app/api/cron/route.ts
import type { NextRequest } from "next/server";

export function GET(request: NextRequest) {
  const authHeader = request.headers.get("authorization");
  if (
    !process.env.CRON_SECRET ||
    authHeader !== `Bearer ${process.env.CRON_SECRET}`
  ) {
    return new Response("Unauthorized", { status: 401 });
  }
  return Response.json({ success: true });
}
```

## 66: Can a cron job run twice or not at all?

Yes. Cron delivery is best effort, so an occasional scheduled run can be missed because of a network error, and another can be delivered more than once. Build cron jobs to be idempotent, for example by setting a status instead of adding to a counter, and reprocess everything since the last successful run.

## 67: What are the cron limits on the Hobby plan?

On Hobby, a cron job can run only once per day, and a deployment with a more frequent expression fails. Vercel can start a Hobby job at any time within the scheduled hour. Pro and Enterprise jobs run within the minute in the expression, such as 08:05 for `5 8 * * *`.

## 68: How does a cron route know which schedule triggered it?

Every cron request includes the `x-vercel-cron-schedule` header, which contains the expression that fired. This helps when two cron entries share one route and you want different work for each. Read the header in the handler and branch on its value.

## 69: How do you send a message to Vercel Queues?

Import `send` from `@vercel/queue` and call it with a topic name and a payload. The call returns a `messageId` that you can log for tracing. Consumers in the same topic receive the message later.

```js
import { send } from "@vercel/queue";

const { messageId } = await send("orders", {
  orderId: "order_123",
  status: "ready",
});

console.log("queued", messageId);
```

## 70: How do you connect a route to a Queues topic?

Use the `handleCallback` helper from `@vercel/queue` in the route, and tell Vercel that the route consumes the topic. The consumer is configured under the route's `experimentalTriggers` entry in `vercel.json`, because the feature is in beta.

```json
{
  "functions": {
    "app/api/queues/fulfill-order/route.ts": {
      "experimentalTriggers": [{ "type": "queue/v2beta", "topic": "orders" }]
    }
  }
}
```

## 71: How do you configure Routing Middleware in vercel.json?

Set the `proxy` property to an entrypoint file, and optionally add a `matcher` list so the middleware runs only for some paths. Without a matcher, the middleware runs on every request, including static files, which adds cost and latency.

```json
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "proxy": {
    "entrypoint": "proxy.ts",
    "matcher": ["/about/:path*", "/dashboard/:path*"]
  }
}
```

## 72: How do you read the visitor's country in Routing Middleware?

Import `geolocation` from `@vercel/functions` and read the `country` field from the request. Vercel also adds headers such as `x-vercel-ip-country` to each request.

```ts
// proxy.ts
import { geolocation, next } from "@vercel/functions";

export default function proxy(request: Request) {
  const { country } = geolocation(request);
  if (country === "SE") {
    return Response.redirect(new URL("/login", request.url));
  }
  return next();
}
```

## 73: When should you use static rules instead of Routing Middleware?

Use static rules in `vercel.json` for redirects, rewrites, headers and matches on headers, cookies or query strings. Those run on the CDN without invoking your code. Use middleware only when the decision needs real logic, such as checking a session token, calling an API or choosing an A/B bucket.

## 74: What problem does skew protection solve?

Skew happens when a browser loaded the old deployment, and its next request reaches a new deployment with different code, or the reverse. Skew protection tags each request with the deployment ID the client came from, so the platform sends those requests to the matching deployment. This prevents errors from mismatched client and server code during a release.

## 75: How does a client tell Vercel which deployment it came from?

With skew protection on, the platform attaches the deployment ID to requests in one of three ways: a `dpl` query parameter, an `x-deployment-id` header, or a `__vdpl` cookie. Frameworks such as Next.js do this for you. For a custom framework, check that `VERCEL_SKEW_PROTECTION_ENABLED` is `1` and append `VERCEL_DEPLOYMENT_ID` to each request.

## 76: What is a custom firewall rule?

A custom firewall rule matches requests by fields such as path, IP address, country, user agent or headers, and then applies an action to the matches. Actions include letting a request through, denying it or showing a challenge. Rules are useful for blocking a path that attackers probe, or for requiring a challenge on a sensitive route.

## 77: When would you use IP blocks or attack mode?

Use an IP block when one address or range keeps sending abusive traffic. Attack mode is a temporary setting that tightens the firewall for the whole project during an active incident. Both can be managed in the dashboard or with the CLI.

```bash
vercel firewall ip-blocks block 203.0.113.10
vercel firewall attack-mode enable
```

## 78: How does a rolling release differ from a normal production promotion?

A normal promotion moves all production traffic to the new deployment at once. A rolling release sends a share of traffic to the new deployment first, then increases that share in stages, so you can watch error rates before the rest of users move. It is available on Pro and Enterprise plans, and it works best with skew protection turned on.

## 79: How do you run a rolling release from the CLI?

Enable rolling releases with stages, start the release for a deployment, approve each stage, and complete the release when the new version is fully live. The stage numbers are the traffic percentages.

```bash
vercel rolling-release update --enable --advancement-type=manual-approval --stage=10 --stage=50
vercel rolling-release start --deployment=dpl_example
vercel rolling-release approve --deployment=dpl_example --currentStageIndex=0
vercel rolling-release complete --deployment=dpl_example
```

## 80: How do you roll back production from the CLI?

Run `vercel rollback` to return production to the previous deployment that served traffic, or pass a deployment URL to pick a specific one. Use `vercel promote` to move production to a deployment you chose, and `vercel rollback status` to check a rollback that is in progress. Rolling back changes which deployment serves traffic. It does not rebuild code or change environment variable values in the project settings.

## 81: How do you check a deployment from the terminal?

Run `vercel inspect` with the deployment URL. Add `--logs` to print build logs, or `--json` to see the function settings, such as each function's max duration. `--wait` blocks until the build finishes, which helps in a script.

## 82: How do you read runtime logs from the CLI?

Run `vercel logs` for the linked project, or pass `--deployment` with a deployment URL to see logs for one build. Logs show request paths, status codes and the `console` output from your functions. Use them to find which route failed after a deploy.

## 83: What are drains?

Drains forward logs, traces, Web Analytics events, Speed Insights metrics and audit logs to an HTTP endpoint or an Amazon S3 bucket. You use them to send Vercel data to your own log store or SIEM. You can create one with the CLI.

```bash
vercel drains create --name app-logs --type logs --url https://logs.example.com/drain
```

## 84: How do you add tracing to a Vercel Function?

Vercel can send OpenTelemetry traces from your functions to an application performance monitoring (APM) vendor. Enable tracing for the project, then inspect a request in the trace view of the dashboard or with the `vercel traces` command. Traces help you see time spent in the database and external API calls inside one request.

## 85: How do you clear the cache from the CLI?

Use `vercel cache purge` to clear the CDN or data cache, with `--type cdn` or `--type data`. To invalidate content tagged in your code, use `vercel cache invalidate --tag <name>`. Use the tag command when you want a targeted refresh, and the full purge only when you need to start over.

```bash
vercel cache purge --type cdn
vercel cache invalidate --tag products
```

## 86: How do you set Cache-Control so the CDN caches a response?

Send a `Cache-Control` header with `s-maxage` for the CDN lifetime. Add `stale-while-revalidate` to let the CDN serve the old copy while it fetches a new one. Browser caching uses `max-age` separately.

```js
// api/products.js
export default function handler(request, response) {
  response.setHeader(
    "Cache-Control",
    "public, s-maxage=60, stale-while-revalidate=300",
  );
  response.status(200).json({ items: [] });
}
```

## 87: How does tag-based revalidation work in Next.js on Vercel?

You tag cached data when you fetch it, then call the revalidate-by-tag function from a route handler, usually after a webhook from a content system. The next request for tagged content gets fresh data without waiting for a timer. Check the Next.js docs for your version, because the signature of tag revalidation has changed in recent releases.

## 88: How do preview environment variables differ from production ones?

Preview deployments read the Preview scope, and production deployments read the Production scope. If a variable is set only for Production, a preview build does not see it. Set both scopes when a preview needs the same key with a test value.

## 89: How do you add a domain from the CLI?

Run `vercel domains add` with the domain name and the project name to add it to a project. Use `vercel alias set` to point a domain at one deployment, and `vercel alias remove` to delete the alias. The DNS records still need to point at Vercel for the domain to work.

```bash
vercel domains add example.com my-project
vercel alias set my-project-abc123.vercel.app staging.example.com
```

## 90: How do you add a redirect from the CLI?

Run `vercel redirects add` with the old path, the new path and a status code. Use `vercel redirects list` to review them, and `vercel redirects import` to load many at once from a file. Redirects are static rules, so they run on the CDN without invoking your code.

```bash
vercel redirects add /old-pricing /pricing --status 301
```

## 91: How does BotID protect a route?

BotID runs an invisible client-side challenge in the browser, and the server calls `checkBotId()` on the request to read the result. The check tells you whether the caller looks like a human or a bot, and your route decides what to do. Use it on high-value routes such as signup, checkout and AI endpoints that cost money per call.

## 92: What does BotID cost?

Basic validation is free on every plan. Deep Analysis, which uses machine learning on client signals, is available on Pro for $1 per 1,000 `checkBotId()` calls that use it, and custom pricing applies on Enterprise. Requests that do not call `checkBotId()` are not charged.

## 93: How do you call a model through AI Gateway from a Vercel Function?

Use the AI SDK's `generateText` with a model string such as `provider/model-name`. On a Vercel deployment the gateway authenticates with OIDC, and elsewhere you set `AI_GATEWAY_API_KEY`. The code does not need the provider's own SDK or key.

```ts
import { generateText } from "ai";

const { text } = await generateText({
  model: "provider/model-name", // pick a model from the AI Gateway list
  prompt: "Summarize this support ticket in one sentence.",
});

console.log(text);
```

## 94: How do AI Gateway budgets work?

A budget caps spend for a team, project, API key or team member. When a budget is exceeded, the gateway rejects new requests in that scope with HTTP 402. Budgets count spend billed through Vercel's provider keys, and BYOK spend is metered separately, although a 402 still blocks BYOK requests in that scope.

## 95: How does provider failover work in AI Gateway?

You can list an ordered set of providers for a model, and the gateway tries them in order when one is unhealthy. You can also set model fallbacks that switch to another model when the first fails. Response metadata tells you which provider served the request, which matters for billing and for quality checks.

## 96: What is BYOK in AI Gateway?

Bring your own key lets you connect your own provider account, such as your own OpenAI or Anthropic key, so requests bill to that account. Gateway adds no markup to provider prices with BYOK. If a BYOK request fails, the gateway can fall back to Vercel's keys, which has its own fee.

## 97: How do you run agent-generated code in Vercel Sandbox?

Install `@vercel/sandbox`, create a sandbox with `Sandbox.create`, run the command, read the output and stop the sandbox. Use `networkPolicy: 'deny-all'` when the code should not reach the internet. The example below runs one command in a locked-down sandbox.

```ts
import { Sandbox } from "@vercel/sandbox";

const sandbox = await Sandbox.create({
  networkPolicy: "deny-all",
  timeout: 10 * 60 * 1000,
});

const result = await sandbox.runCommand("node", ["--version"]);
console.log(result.exitCode, await result.stdout());

await sandbox.stop();
```

## 98: What is the default timeout of a sandbox?

The `timeout` option is the session length in milliseconds, and its default is 5 minutes. A sandbox that reaches its timeout is stopped. Set a longer timeout for a long build, and stop the sandbox early when work finishes, because Active CPU and memory charges stop when it stops.

## 99: What is a persistent sandbox?

A persistent sandbox saves its filesystem state when it stops and resumes from that state the next time you use it. Persistence is on by default. A snapshot is a saved copy of a sandbox's state that you can start new sandboxes from, which skips repeated installs.

## 100: How do you handle an LLM call that runs longer than a function's limit?

Move the work out of the request. Use Vercel Workflows for multi-step work that must survive a timeout, or Queues for independent jobs, and have the client poll or receive a result later. If the user must wait for a streamed answer, raise `maxDuration` for that route, stream tokens early and send heartbeats.

# Advanced Questions (101-150)

## 101: How does Fluid compute change the way you handle shared state in a function?

With Fluid compute, one function instance can serve several requests at the same time, so module-level variables are shared by concurrent requests. A value that holds one user's data at module scope can leak into another user's request. Keep per-request data inside the handler, and treat module scope as read-only config or a connection pool.

## 102: Can you rely on a module-level cache for correctness?

No. Instances are reused, but Vercel can start, stop or archive them at any time, and each region can run several instances with separate memory. A module-level cache is fine for speeding up repeated reads, such as a parsed config file. Anything that must be consistent across requests belongs in a shared store like Redis, a database or Global Config.

## 103: How does Active CPU billing affect an I/O-heavy route?

Active CPU is billed while your code runs, and it pauses while the function waits on I/O such as a database query or a model API call. A route that mostly waits on an LLM provider therefore uses little active CPU. Provisioned memory is still billed while the instance runs, so a long idle wait is not free.

## 104: What happens to a function that nobody calls for a while?

Vercel archives functions that are not invoked: within 2 weeks for production deployments and within 3 days for preview deployments. The next invocation unarchives the function, and that first request can take at least a second longer than usual. This matters for rarely used admin routes that need fast responses.

## 105: How do regions and failover work for Node.js functions?

Each function runs in one region by default, which is `iad1`. You can change the region in the project settings or in config, and Pro and Enterprise plans can deploy to several regions. Failover to other regions is configured with `functionFailoverRegions`, which Enterprise plans can set per function.

## 106: How should you pick a function region for a database-backed API?

Put the function in the same region as the database or a read replica, because each round trip between regions adds latency. Measure the database latency from the candidate region before you choose. If your users are far from that region, a read cache at the edge can help without moving the database.

## 107: What is the extended max duration beta?

On Pro and Enterprise, specific functions on supported runtimes can run up to 1,800 seconds, which is 30 minutes. Supported runtimes include Node.js 22, 24 and 26, Bun 1.x and Python 3.12 to 3.14. Durations above 800 seconds must be set per function in code or `vercel.json`, not as a project default during the beta.

## 108: Why does an idle HTTP/1.1 connection matter for long functions?

HTTP/2 has protocol-level PING frames that keep an idle connection alive, but HTTP/1.1 does not. A client or a proxy can drop a connection that stays silent for too long, even while the function is still working. For long model calls over HTTP/1.1, send a heartbeat chunk or a progress event on a steady interval.

## 109: How does ISR interact with the CDN and function invocations?

The CDN serves the cached page, and when it is stale, Vercel can serve the old copy while it runs a regeneration in the background. Each regeneration is a function invocation, so it counts against duration and usage. Stale-while-revalidate keeps visitors fast, but a page that is never visited will not refresh until someone requests it.

## 110: How do you prevent a flood of regenerations after a cache expires?

Make the regeneration cheap. Cache upstream API results in the data cache, so one regeneration reads cached data instead of calling the upstream service every time. Use tags to refresh only the pages affected by a change, rather than letting every page on a short timer regenerate at once.

## 111: How do you make an on-demand revalidation endpoint safe?

Protect the endpoint with a shared secret or a signature from the sender, and reject requests that fail the check. Make the handler idempotent, so a retried webhook does not cause extra work. Revalidate by tag or path for the content that changed, not the whole site, and log each call for audit.

## 112: How does skew protection decide where a request goes?

When skew protection is on, the platform reads the deployment ID that the client sent and routes the request to that deployment, if it is still available. Cross-origin requests ignore the deployment ID by default, so a third-party domain does not pin traffic to an old version. Prebuilt deployments do not get a deployment ID at build time, so skew protection does not turn on for them.

## 113: How do rolling releases and skew protection work together?

A rolling release splits traffic between the old and new deployments. Skew protection keeps each user on the deployment that served their first page, so a single session does not mix old frontend code with new backend code. Backend changes must still be backward compatible while both versions run, because the rollout is not instant.

## 114: How would you ship a breaking database change without downtime on Vercel?

Use an expand and contract plan. First add the new column or table in a way the old code ignores, then deploy code that writes to both shapes, then backfill, then switch reads, and finally remove the old shape in a later release. Each step must work with the deployment that is still serving traffic, because skew and rolling releases mean old and new code can run at the same time.

## 115: How do you stop a cron job from running twice at the same time?

Take a lock at the start of the job, using a store such as Redis with a time-to-live, and exit if another run holds it. Release the lock in a `finally` block and keep the time-to-live longer than the job's normal runtime but shorter than the schedule interval. Combine the lock with idempotent work, because a lock alone does not handle missed or duplicated invocations.

## 116: How does Routing Middleware affect caching and cost?

Middleware runs before the cache, so every request that matches its path invokes it, even when the response would have come from the CDN. Limit the matcher to the paths that need logic, return fast for the rest, and prefer static rules where they are enough. Middleware cost grows with traffic, not with the number of cache misses.

## 117: Why use Global Config for feature flags instead of environment variables?

An environment variable is set at build time, so changing it requires a new deployment. Global Config changes propagate without a deploy, and a function reads the current value on its next request. The trade-off is that Global Config adds a read dependency, so you should keep its values small and cache-friendly.

## 118: When is Global Config the wrong store?

Global Config is built for small values that are read often and written rarely, such as flags, redirects and blocked IPs. It is the wrong place for user records, carts or large payloads that change on every request. Use a database or Blob for those, and keep Global Config for configuration that every request needs.

## 119: How do you handle a large file upload to Vercel Blob?

Upload directly from the browser with a short-lived client token that limits the file size with `maximumSizeInBytes`, so the file never passes through your function. For very large files, use multipart uploads, which split the file into parts, upload them in parallel and retry only the failed parts. Manual multipart uploads need each part to be at least 5 MB, except the last.

## 120: How do you layer defenses for a public API?

Combine several layers. Use Firewall rules and managed rulesets at the edge, BotID on the routes that cost money, authentication and per-user quotas in your code, and Deployment Protection for preview URLs. Each layer stops a different kind of abuse, so one layer alone is rarely enough.

## 121: What is the risk of a WAF bypass rule for BotID?

A bypass rule lets through traffic that BotID would otherwise flag as a bot. If the rule is broad, such as one that matches a whole path or a common user agent, it can remove the protection you wanted. Scope bypass rules tightly, and watch the BotID entries in the Firewall tab after you change them.

## 122: How do you protect an expensive LLM endpoint from abuse?

Require authentication, then check the caller with BotID before the model call. Enforce a per-user quota in your own store, cap the output tokens, and set a maximum duration on the route. Add an AI Gateway budget for the project or key, so an unexpected spike stops at a known limit.

## 123: Are AI Gateway budgets hard limits?

Budgets are soft caps. A request that is already in flight can finish after the limit is crossed, so the final spend can be a little over the budget. Once the budget is exceeded, new requests in that scope are rejected with HTTP 402. Use one budget per tenant or key if you need a tighter boundary.

## 124: What can go wrong when AI Gateway fails over to another provider?

A failover after a partial stream can produce a different answer than the first attempt, and a retried tool call can run twice. You also pay for the failed attempt in some cases. Choose fallbacks that accept the same inputs and behave similarly, and make tool calls idempotent before you enable failover.

## 125: How do you track AI spend per customer?

Use AI Gateway's custom reporting to query spend by user, tag or provider, and tag each request with the customer or tenant from your app. Keep the mapping in your own database, so you can show usage to customers and enforce quotas. Pricing for custom reporting is separate from the gateway's own pricing, so check it before you rely on it for billing.

## 126: How do sandbox network policies work?

A sandbox network policy controls outbound traffic. The default is `allow-all`, `deny-all` blocks outbound traffic, and an object form lets you name the hosts that are allowed. For agent code that only needs a package registry, allow that host and deny the rest, so a prompt injection cannot send data to an arbitrary server.

## 127: How does Vercel Sandbox isolate untrusted code?

Each sandbox runs in its own Firecracker microVM with a separate filesystem and network. Code inside one sandbox cannot read another sandbox's files or affect your production functions. This is stronger isolation than a shared function instance, which is why Vercel recommends a sandbox for code you did not write.

## 128: When should agent-generated code run in a sandbox instead of a function?

Use a sandbox when the code needs a full Linux environment, can run for minutes, installs packages, or must not share a process with your app. A function is better for short requests with a fixed handler, and it has a read-only filesystem. Sandboxes cost more for idle time, so stop them when the work finishes.

## 129: How do you choose between Cron, Queues, Workflows and Daemons?

Use Cron for work on a fixed schedule that is safe to repeat, and Queues for independent jobs that need retries and fan-out to several consumers. Use Workflows for multi-step jobs that must survive crashes, wait for hours or wait for an approval. Use Daemons for a long-running process that must stay up, such as a worker that holds a connection open.

## 130: How do you write a durable multi-step AI job with Workflows?

Mark the top-level function with `'use workflow'` and each unit of side-effecting work with `'use step'`. Vercel records the result of each step, so a retry after a crash skips the steps that already finished. Keep the workflow body deterministic, and put model calls, database writes and HTTP calls inside steps.

```ts
// app/workflows/summary.ts
export async function summaryWorkflow(ticketId: string) {
  "use workflow";

  const ticket = await loadTicket(ticketId);
  const summary = await summarizeTicket(ticket);
  await saveSummary(ticketId, summary);
  return summary;
}

async function loadTicket(ticketId: string) {
  "use step";
  return { id: ticketId, text: "Printer offline since Monday" };
}

async function summarizeTicket(ticket: { id: string; text: string }) {
  "use step";
  return `Ticket ${ticket.id}: ${ticket.text}`;
}

async function saveSummary(ticketId: string, summary: string) {
  "use step";
  console.log("saved", ticketId, summary);
}
```

## 131: How do you handle duplicate messages from Queues?

Queues delivers at least once, so the same message can arrive more than once after a retry or a deployment. Make the consumer idempotent by recording the message ID, or a business key such as the order ID, in your store before the side effect runs. Skip the work if the record already exists. Idempotency keys on publish also help drop repeated sends during the retention window.

## 132: When is fan-out with consumer groups useful?

When one event needs several independent reactions, such as sending an email, writing analytics and updating an audit log. Each consumer group receives its own copy of the messages, so a slow analytics pipeline does not delay the email. A new group can join later and replay the messages that are still retained.

## 133: How do you trace one AI request across your function, the gateway and your database?

Enable tracing so the function records spans, and keep the request ID in your logs and in the metadata you send with the model call. AI Gateway request logs show each routing attempt, provider, latency and token count, so you can match a slow span to a provider attempt. Put the same ID in the database query tags if your driver supports them.

## 134: What should you consider before sending logs to a drain?

Check what the drain sends, because logs can contain personal data, and confirm that the destination meets your retention and region rules. A drain adds traffic and cost on your side, and a slow or failing endpoint can build a backlog. Test with a small project first, and set up an alert on the destination's error rate.

## 135: How do you run an A/B test with Global Config and Routing Middleware?

Read the experiment settings from Global Config in the middleware, choose a bucket, and store that choice in a cookie so the visitor stays in the same group. Rewrite the request to the matching variant before the cache, so each variant is cached separately. Keep the cookie logic simple, because a bug in middleware affects every matched request.

## 136: Why must you not put secrets in NEXT_PUBLIC variables or the build output?

Any value that a build inlines is in the client bundle, and anyone can download and read it. Build output and build logs can also keep values that the build reads. Use runtime environment variables for secrets, and check the build logs for accidental prints. If a secret reached a build cache or a bundle, rotate it.

## 137: How does Instant Rollback affect the CRON_SECRET value?

Rollback restores the copy of `CRON_SECRET` that the target deployment captured at its build time. If you rotated the secret after that build, the rollback brings back the older value, and the handler on that deployment expects it. Redeploying an old commit does not restore an old secret, because a redeploy captures the current project settings.

## 138: Which deployments can you roll back to?

Only deployments that previously served production traffic are eligible for Instant Rollback. On Hobby, you can roll back only to the immediately previous deployment, while Pro and Enterprise can roll back to any eligible deployment. Your deployment retention policy decides how long older deployments stay available.

## 139: What is the difference between promoting a preview and promoting a staged build?

Promoting a preview to production rebuilds the deployment, so the new build captures your current environment variables. Promoting a staged production build does not rebuild, so it keeps its own captured values. Choose the staged route when you need the exact build that you tested, and the preview route when you need the latest settings.

## 140: When would you define routes in vercel.ts instead of middleware?

Use the `routes` helpers in `vercel.ts` for rewrites, redirects and headers that depend on static data, such as a header value or a path pattern. They run on the CDN and stay in version control. Use middleware when the decision needs code that changes per request, such as reading a cookie and calling a service.

## 141: How do you layer timeouts for an upstream model call?

Set `maxDuration` for the whole route, then set a shorter timeout on each upstream request, such as `AbortSignal.timeout(30000)` in a `fetch` call. The upstream timeout frees the function before the route limit, so a dead provider does not use up the whole duration. Surface a clear error to the client when the upstream timeout fires.

```js
const response = await fetch("https://api.example.com/generate", {
  method: "POST",
  body: JSON.stringify({ prompt: "hello" }),
  signal: AbortSignal.timeout(30_000),
});
```

## 142: How do you manage database connections under Fluid compute?

Create one connection pool at module scope and reuse it across requests in the same instance. Because one instance can serve several requests, size the pool for the concurrent requests that each instance handles, not for one request at a time. For large fan-out, use a connection pooler in front of the database.

## 143: Can you run a WebSocket server on Vercel Functions?

Functions are request-based and have a maximum duration, so a long-lived WebSocket server does not fit the function model. For real-time updates, use streamed responses or Server-Sent Events from a function with heartbeats, or run the socket server on a service built for that, such as a Daemon. Choose the approach based on how long each connection must stay open.

## 144: How do you let a function reach a private database?

Use Secure Compute for a dedicated network with static IP addresses, which lets you allowlist those IPs on the database firewall. Secure Compute can also connect through VPC peering or PrivateLink, depending on the setup. Extended duration functions can use this path too, although BYOC projects have limits on very long durations.

## 145: How do you run automated tests against a protected preview deployment?

Use a protection bypass secret that the test runner sends with each request, or use the CLI's `vercel curl`, which adds the bypass for you. Store the bypass secret in your CI secret store, and rotate it when people leave the team. Do not expose the secret to the browser or in client code.

## 146: How do you keep monorepo builds fast?

Use the Ignored Build Step to skip apps that did not change, and use a build cache such as Turborepo's remote cache to reuse outputs. Keep shared packages small, so changes to them rebuild only the apps that import them. Set each project's Root Directory and install command so the install step matches the workspace.

## 147: How does region choice affect a Workflow run?

A Workflow run is pinned to one region when it starts, and its state, queue dispatch and streams stay in that region. By default, the run uses the region of the function that started it. You can pass a region to `start()` to choose a different one, but the steps still run on functions deployed in the nearest region that serves the run.

## 148: A release doubled your error rate. What do you do?

Check the Observability dashboard and runtime logs to find the failing route and deployment. If a rolling release is in progress, do not approve the next stage, and if the new deployment is already fully live, run `vercel rollback` to the last good deployment. Then check the Firewall and drains for related events, fix the cause in a new commit, and write a short review of the incident with the timeline.

## 149: What changes when you move a long-running Node.js server to Vercel?

The filesystem is read-only apart from `/tmp`, so local file writes and uploads must go to Blob or a database. In-memory sessions and job queues no longer survive instance changes, so move them to a shared store. Long jobs need Workflows or Queues, scheduled work moves to Cron, and persistent sockets need a different host. Environment configuration moves from files to the project settings.

## 150: How would you design an AI agent product on Vercel?

Serve the web app from a Next.js project, and run the agent loop as a Workflow so each model call and tool call is a durable step. Route model calls through AI Gateway with a budget and a fallback order, and run any generated code in a sandbox with a deny-all network policy unless a host is allowed. Store files in Blob, keep feature flags in Global Config, protect the endpoints with BotID and the Firewall, and watch the whole system with Observability and drains.
