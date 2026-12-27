# TanStack Start Interview Questions and Answers

_Last updated: December 6, 2026_

This file has 120 questions and answers about TanStack Start: 40 easy, 40 moderate and 40 advanced. The answers target `@tanstack/react-start` (the React adapter, checked against the npm release 1.170.1) and the TanStack Router docs for Start. Examples use React and TypeScript. Some APIs are still changing, so check the official docs before you rely on a name in production.

## Table of Contents

- [Easy Questions (1-40)](#easy-questions-1-40)
- [Moderate Questions (41-80)](#moderate-questions-41-80)
- [Advanced Questions (81-120)](#advanced-questions-81-120)

### Easy Questions (1-40)

- [1: What is TanStack Start?](#1-what-is-tanstack-start)
- [2: How does TanStack Start relate to TanStack Router?](#2-how-does-tanstack-start-relate-to-tanstack-router)
- [3: What does server-side rendering (SSR) mean?](#3-what-does-server-side-rendering-ssr-mean)
- [4: What is hydration?](#4-what-is-hydration)
- [5: What is the difference between SSR and a client-only single page app?](#5-what-is-the-difference-between-ssr-and-a-client-only-single-page-app)
- [6: What are the main features of TanStack Start?](#6-what-are-the-main-features-of-tanstack-start)
- [7: What is a server function and how do you create one?](#7-what-is-a-server-function-and-how-do-you-create-one)
- [8: How do you call a server function from a route loader?](#8-how-do-you-call-a-server-function-from-a-route-loader)
- [9: How do you call a server function from a component?](#9-how-do-you-call-a-server-function-from-a-component)
- [10: What does the method option on createServerFn do?](#10-what-does-the-method-option-on-createserverfn-do)
- [11: How do you validate input in a server function?](#11-how-do-you-validate-input-in-a-server-function)
- [12: What does a caller pass to a server function?](#12-what-does-a-caller-pass-to-a-server-function)
- [13: What can a server function return?](#13-what-can-a-server-function-return)
- [14: How do you redirect from a server function?](#14-how-do-you-redirect-from-a-server-function)
- [15: How do you signal that a resource does not exist?](#15-how-do-you-signal-that-a-resource-does-not-exist)
- [16: What is a server route?](#16-what-is-a-server-route)
- [17: What is the difference between a server route and a server function?](#17-what-is-the-difference-between-a-server-route-and-a-server-function)
- [18: How do you define a GET handler on a server route?](#18-how-do-you-define-a-get-handler-on-a-server-route)
- [19: What is file-based routing in TanStack Start?](#19-what-is-file-based-routing-in-tanstack-start)
- [20: What is a route loader?](#20-what-is-a-route-loader)
- [21: What is the difference between loader and component in a route?](#21-what-is-the-difference-between-loader-and-component-in-a-route)
- [22: What is middleware in TanStack Start?](#22-what-is-middleware-in-tanstack-start)
- [23: What does next() do in middleware?](#23-what-does-next-do-in-middleware)
- [24: How do you read data that middleware added?](#24-how-do-you-read-data-that-middleware-added)
- [25: What is the difference between request middleware and function middleware?](#25-what-is-the-difference-between-request-middleware-and-function-middleware)
- [26: What does createIsomorphicFn do?](#26-what-does-createisomorphicfn-do)
- [27: What is the difference between createServerOnlyFn and createClientOnlyFn?](#27-what-is-the-difference-between-createserveronlyfn-and-createclientonlyfn)
- [28: What does ClientOnly do?](#28-what-does-clientonly-do)
- [29: What does useHydrated return?](#29-what-does-usehydrated-return)
- [30: Is everything in TanStack Start isomorphic?](#30-is-everything-in-tanstack-start-isomorphic)
- [31: What is the tanstackStart Vite plugin?](#31-what-is-the-tanstackstart-vite-plugin)
- [32: Do you need a custom server entry file?](#32-do-you-need-a-custom-server-entry-file)
- [33: What is the default fetch handler?](#33-what-is-the-default-fetch-handler)
- [34: What does createFileRoute do?](#34-what-does-createfileroute-do)
- [35: What does createRootRoute do?](#35-what-does-createrootroute-do)
- [36: What does Outlet do?](#36-what-does-outlet-do)
- [37: What does the server-only import marker do?](#37-what-does-the-server-only-import-marker-do)
- [38: What is the difference between a server function and a hand written REST API?](#38-what-is-the-difference-between-a-server-function-and-a-hand-written-rest-api)
- [39: Why should you never trust data sent to a server function?](#39-why-should-you-never-trust-data-sent-to-a-server-function)
- [40: How do you run a TanStack Start app during development?](#40-how-do-you-run-a-tanstack-start-app-during-development)

### Moderate Questions (41-80)

- [41: How do you accept form data in a POST server function?](#41-how-do-you-accept-form-data-in-a-post-server-function)
- [42: How do you use Zod with a server function validator?](#42-how-do-you-use-zod-with-a-server-function-validator)
- [43: How do you attach middleware to a server function?](#43-how-do-you-attach-middleware-to-a-server-function)
- [44: How do you attach middleware to a server route?](#44-how-do-you-attach-middleware-to-a-server-route)
- [45: How do you set up middleware for every request?](#45-how-do-you-set-up-middleware-for-every-request)
- [46: Why does a custom src/start.ts need CSRF protection added?](#46-why-does-a-custom-srcstartts-need-csrf-protection-added)
- [47: What is the order of global and function middleware?](#47-what-is-the-order-of-global-and-function-middleware)
- [48: How do you send data from the server to the client in middleware?](#48-how-do-you-send-data-from-the-server-to-the-client-in-middleware)
- [49: How does client context reach the server?](#49-how-does-client-context-reach-the-server)
- [50: How do you add an auth header to every server function call?](#50-how-do-you-add-an-auth-header-to-every-server-function-call)
- [51: What is a middleware factory?](#51-what-is-a-middleware-factory)
- [52: How do you check permissions in middleware?](#52-how-do-you-check-permissions-in-middleware)
- [53: How do you handle a mutation that changes data shown on the page?](#53-how-do-you-handle-a-mutation-that-changes-data-shown-on-the-page)
- [54: When should you use a server route for a webhook?](#54-when-should-you-use-a-server-route-for-a-webhook)
- [55: How do you use a custom server entry?](#55-how-do-you-use-a-custom-server-entry)
- [56: What does createServerEntry do?](#56-what-does-createserverentry-do)
- [57: When would you use createStartHandler?](#57-when-would-you-use-createstarthandler)
- [58: What does handleStartError do?](#58-what-does-handlestarterror-do)
- [59: How do you deploy a Start app with Nitro?](#59-how-do-you-deploy-a-start-app-with-nitro)
- [60: How do you deploy a Start app to Cloudflare Workers?](#60-how-do-you-deploy-a-start-app-to-cloudflare-workers)
- [61: How do you deploy a Start app to Netlify?](#61-how-do-you-deploy-a-start-app-to-netlify)
- [62: How do you run a Start app on Bun?](#62-how-do-you-run-a-start-app-on-bun)
- [63: Which bundlers does Start support?](#63-which-bundlers-does-start-support)
- [64: What are the React peer dependency ranges for the current release?](#64-what-are-the-react-peer-dependency-ranges-for-the-current-release)
- [65: How do you check that a loader runs on the server during SSR?](#65-how-do-you-check-that-a-loader-runs-on-the-server-during-ssr)
- [66: How do you avoid a hydration mismatch from a timestamp or random value?](#66-how-do-you-avoid-a-hydration-mismatch-from-a-timestamp-or-random-value)
- [67: How do you use a browser-only library in a Start component?](#67-how-do-you-use-a-browser-only-library-in-a-start-component)
- [68: How do you keep secrets out of the client bundle?](#68-how-do-you-keep-secrets-out-of-the-client-bundle)
- [69: What happens when a server function throws an error?](#69-what-happens-when-a-server-function-throws-an-error)
- [70: What happens when a server function returns a Response?](#70-what-happens-when-a-server-function-returns-a-response)
- [71: What does strict serialization check?](#71-what-does-strict-serialization-check)
- [72: When would you set strict to false?](#72-when-would-you-set-strict-to-false)
- [73: What is a server function ID?](#73-what-is-a-server-function-id)
- [74: How do you read route params in a loader?](#74-how-do-you-read-route-params-in-a-loader)
- [75: When would you pick client-only rendering over SSR?](#75-when-would-you-pick-client-only-rendering-over-ssr)
- [76: How do you share validation rules between client and server?](#76-how-do-you-share-validation-rules-between-client-and-server)
- [77: How do you test a server function?](#77-how-do-you-test-a-server-function)
- [78: How do you structure a Start project?](#78-how-do-you-structure-a-start-project)
- [79: What is the trade-off between a server function and an API call inside a loader?](#79-what-is-the-trade-off-between-a-server-function-and-an-api-call-inside-a-loader)
- [80: What should you move to a server function instead of keeping in the component?](#80-what-should-you-move-to-a-server-function-instead-of-keeping-in-the-component)

### Advanced Questions (81-120)

- [81: How does a loader behave differently during SSR and during client navigation?](#81-how-does-a-loader-behave-differently-during-ssr-and-during-client-navigation)
- [82: How does streaming SSR help the user?](#82-how-does-streaming-ssr-help-the-user)
- [83: How do Suspense and streaming work together?](#83-how-do-suspense-and-streaming-work-together)
- [84: How does a server function call travel over the network?](#84-how-does-a-server-function-call-travel-over-the-network)
- [85: Why do server function IDs matter?](#85-why-do-server-function-ids-matter)
- [86: How does Start protect server functions from CSRF attacks?](#86-how-does-start-protect-server-functions-from-csrf-attacks)
- [87: What is the risk of trusting context sent from the client?](#87-what-is-the-risk-of-trusting-context-sent-from-the-client)
- [88: How does middleware stop a request early?](#88-how-does-middleware-stop-a-request-early)
- [89: How would you design a middleware chain for auth, logging, and permissions?](#89-how-would-you-design-a-middleware-chain-for-auth-logging-and-permissions)
- [90: How do you type per-request data across the app?](#90-how-do-you-type-per-request-data-across-the-app)
- [91: How do uncaught errors appear to clients by default?](#91-how-do-uncaught-errors-appear-to-clients-by-default)
- [92: How would you add logging and metrics for every request?](#92-how-would-you-add-logging-and-metrics-for-every-request)
- [93: What are the trade-offs of a custom server entry?](#93-what-are-the-trade-offs-of-a-custom-server-entry)
- [94: What are the trade-offs between a Nitro preset and a custom server.ts?](#94-what-are-the-trade-offs-between-a-nitro-preset-and-a-custom-serverts)
- [95: Why does Cloudflare need the ssr environment?](#95-why-does-cloudflare-need-the-ssr-environment)
- [96: How do you handle a Cloudflare deploy that cannot find the entry?](#96-how-do-you-handle-a-cloudflare-deploy-that-cannot-find-the-entry)
- [97: How would you reduce repeated loader fetches on client navigation?](#97-how-would-you-reduce-repeated-loader-fetches-on-client-navigation)
- [98: When should data access live in a loader instead of a server function?](#98-when-should-data-access-live-in-a-loader-instead-of-a-server-function)
- [99: How does Start relate to React Server Components?](#99-how-does-start-relate-to-react-server-components)
- [100: What do you need to watch for when code is isomorphic by default?](#100-what-do-you-need-to-watch-for-when-code-is-isomorphic-by-default)
- [101: How do you migrate a client-only TanStack Router app to Start?](#101-how-do-you-migrate-a-client-only-tanstack-router-app-to-start)
- [102: What should you check when moving from a release candidate to the stable release?](#102-what-should-you-check-when-moving-from-a-release-candidate-to-the-stable-release)
- [103: How do you handle a page that shows a timestamp that differs on the server and the client?](#103-how-do-you-handle-a-page-that-shows-a-timestamp-that-differs-on-the-server-and-the-client)
- [104: A server function works in dev but fails in the production build. What do you check?](#104-a-server-function-works-in-dev-but-fails-in-the-production-build-what-do-you-check)
- [105: A server function returns a class instance and the client sees a broken object. What is wrong?](#105-a-server-function-returns-a-class-instance-and-the-client-sees-a-broken-object-what-is-wrong)
- [106: How do you build a webhook endpoint for a payment provider?](#106-how-do-you-build-a-webhook-endpoint-for-a-payment-provider)
- [107: How would you add rate limiting to a server function?](#107-how-would-you-add-rate-limiting-to-a-server-function)
- [108: How do you share auth checks between server functions and server routes?](#108-how-do-you-share-auth-checks-between-server-functions-and-server-routes)
- [109: How do you decide between SSR for every route and prerendering some routes?](#109-how-do-you-decide-between-ssr-for-every-route-and-prerendering-some-routes)
- [110: A loader flickers on every navigation. How do you diagnose it?](#110-a-loader-flickers-on-every-navigation-how-do-you-diagnose-it)
- [111: What does a server function call look like from the server side?](#111-what-does-a-server-function-call-look-like-from-the-server-side)
- [112: How do notFound errors work during SSR?](#112-how-do-notfound-errors-work-during-ssr)
- [113: What is the purpose of client side function middleware?](#113-what-is-the-purpose-of-client-side-function-middleware)
- [114: How would you add observability to a Start app?](#114-how-would-you-add-observability-to-a-start-app)
- [115: How would you version an API used by a mobile app?](#115-how-would-you-version-an-api-used-by-a-mobile-app)
- [116: Why does Start use Vite, and what does that mean for dev?](#116-why-does-start-use-vite-and-what-does-that-mean-for-dev)
- [117: How does Start compare to other full stack React frameworks?](#117-how-does-start-compare-to-other-full-stack-react-frameworks)
- [118: How do you decide where logic belongs: a loader, a server function, or a component?](#118-how-do-you-decide-where-logic-belongs-a-loader-a-server-function-or-a-component)
- [119: What should you check before you upgrade Start to a new minor version?](#119-what-should-you-check-before-you-upgrade-start-to-a-new-minor-version)
- [120: What is the main risk of a full stack framework like Start, and how do you manage it?](#120-what-is-the-main-risk-of-a-full-stack-framework-like-start-and-how-do-you-manage-it)

---

# Easy Questions (1-40)

## 1: What is TanStack Start?

TanStack Start is a full-stack React framework built on TanStack Router. It gives you full document server-side rendering (SSR), streaming, server functions, middleware, server routes, and builds for the client and the server. You write routes once, and Start handles the rendering on the server and the navigation in the browser.

## 2: How does TanStack Start relate to TanStack Router?

Start uses TanStack Router for all of its routing. Routes, loaders, params, and search params all come from Router. Start adds the server parts: SSR, server functions, middleware, and server routes. If you only need a client-side app, plain TanStack Router is enough. Start is the choice when you also need the server.

## 3: What does server-side rendering (SSR) mean?

With SSR, the server renders the HTML for a page before it sends it to the browser. The user sees content right away, and search engines get real HTML to read. After the page loads, React takes over in the browser. This step is called hydration.

## 4: What is hydration?

Hydration is the step where React attaches event handlers and state to HTML that the server already rendered. The client builds the same component tree and connects it to the existing DOM. If the server HTML and the first client render do not match, React reports a hydration mismatch. Keep the first render the same on both sides to avoid this.

## 5: What is the difference between SSR and a client-only single page app?

In a client-only app, the browser gets an empty HTML shell and then runs JavaScript to build the page. In an SSR app, the server sends finished HTML first. SSR usually gives a faster first paint and better SEO. It also adds server work for each request, so you need to plan for that.

## 6: What are the main features of TanStack Start?

The main features are:

- Full document SSR and streaming
- Server functions for type-safe calls from the client to the server
- Middleware for requests and server functions
- Server routes for plain HTTP endpoints
- Client and server builds from one codebase
- Deployment through Vite, Nitro, and several hosting plugins

## 7: What is a server function and how do you create one?

A server function is code that runs only on the server. The client calls it like a normal async function, and the call goes over the network. You create one with `createServerFn`:

```tsx
import { createServerFn } from "@tanstack/react-start";

export const getServerTime = createServerFn().handler(async () => {
  return new Date().toISOString();
});
```

## 8: How do you call a server function from a route loader?

Call the server function inside the loader. The loader can run on the server during SSR and in the browser during navigation. The server function works in both cases.

```tsx
import { createFileRoute } from "@tanstack/react-router";
import { getServerTime } from "../server/time";

export const Route = createFileRoute("/time")({
  loader: () => getServerTime(),
  component: TimePage,
});

function TimePage() {
  const time = Route.useLoaderData();
  return <p>{time}</p>;
}
```

## 9: How do you call a server function from a component?

Wrap the function with the `useServerFn` hook, then call the wrapper. The hook keeps the server function reference stable and handles the call for you.

```tsx
import { useServerFn } from "@tanstack/react-start";
import { getServerTime } from "../server/time";

function Clock() {
  const fetchTime = useServerFn(getServerTime);

  return <button onClick={() => fetchTime()}>Get time</button>;
}
```

## 10: What does the method option on createServerFn do?

The `method` option sets the HTTP method used for the call. The default is GET. Use `createServerFn({ method: 'POST' })` for calls that change data. POST also works with `FormData` input.

## 11: How do you validate input in a server function?

Chain `.validator()` before `.handler()`. The validator receives the `data` the caller sends and returns the checked value. A plain function works. A schema library such as Zod also works.

```tsx
import { createServerFn } from "@tanstack/react-start";

export const getPost = createServerFn()
  .validator((data: { id: string }) => data)
  .handler(async ({ data }) => {
    return { id: data.id };
  });
```

## 12: What does a caller pass to a server function?

A server function takes one `data` argument. The caller passes it as an object with a `data` key, for example `getPost({ data: { id: '42' } })`. The handler reads it from the `data` field of its argument.

## 13: What can a server function return?

A server function can return values that can be serialized, such as strings, numbers, plain objects, arrays, and dates. It can also return a `Response`. Functions and class instances are not allowed by default, because the value must travel over the network.

## 14: How do you redirect from a server function?

Throw `redirect()` from `@tanstack/react-router`. The redirect is handled on the client when the function is called from a route lifecycle or through `useServerFn()`. Do not send a `Location` header yourself.

```tsx
import { redirect } from "@tanstack/react-router";

throw redirect({ to: "/login" });
```

## 15: How do you signal that a resource does not exist?

Throw `notFound()` from `@tanstack/react-router`. Start handles the error and shows your not found UI. This is a clear way to tell the router that the record is missing.

## 16: What is a server route?

A server route is a plain HTTP endpoint defined in your `src/routes` folder, next to your page routes. It handles requests from outside your app, such as webhooks, mobile clients, or third party services. Each handler receives a `Request` and returns a `Response`.

## 17: What is the difference between a server route and a server function?

A server function is an internal call. Your own client code calls it, and Start handles serialization for you. A server route is a public HTTP endpoint with a URL. Use server functions for logic that only your app calls. Use server routes when another system needs a URL.

## 18: How do you define a GET handler on a server route?

Add a `server` property to `createFileRoute`, then add a `handlers` object that maps HTTP method names to functions.

```tsx
// src/routes/hello.ts
import { createFileRoute } from "@tanstack/react-router";

export const Route = createFileRoute("/hello")({
  server: {
    handlers: {
      GET: async () => new Response("Hello, World!"),
    },
  },
});
```

## 19: What is file-based routing in TanStack Start?

File-based routing maps files in `src/routes` to URL paths. For example, `routes/users.ts` maps to `/users`, and `routes/users/$id.ts` maps to `/users/$id`. The `$` prefix marks a dynamic segment. Only one file can map to a given path.

## 20: What is a route loader?

A loader is a function on a route that loads the data the route needs before it renders. It can run on the server during SSR and in the browser when the user navigates. Loaders are the usual place to call server functions for page data.

## 21: What is the difference between loader and component in a route?

The loader fetches data. The component renders the UI with that data. The router runs the loader first, then renders the component. Keep data loading out of the component body so the router can run it early and handle loading and error states for you.

## 22: What is middleware in TanStack Start?

Middleware is code that runs before your handler. It can check auth, log requests, add shared data, or stop a request early. Start has two kinds: request middleware for routes and requests, and function middleware for server functions.

## 23: What does next() do in middleware?

`next()` runs the rest of the middleware chain and then the handler. You must call it, or return early to stop the chain. You can pass `next({ context: { ... } })` to add values for later middleware and handlers.

## 24: How do you read data that middleware added?

Read it from the `context` argument in the next middleware or in the handler. The context is typed when the middleware adds it through `next({ context })`.

## 25: What is the difference between request middleware and function middleware?

Request middleware runs for normal requests, such as page requests and server routes. You create it with `createMiddleware()`. Function middleware runs only for server functions and has `.client()` and `.validator()` methods. You create it with `createMiddleware({ type: 'function' })`.

## 26: What does createIsomorphicFn do?

`createIsomorphicFn` makes one function that has different code for the server and the client. You add a `.server()` and a `.client()` implementation, and the call runs the one that matches the current environment. If an environment has no implementation, the call returns `undefined`.

```tsx
import { createIsomorphicFn } from "@tanstack/react-start";

const getEnv = createIsomorphicFn()
  .server(() => "server")
  .client(() => "client");
```

## 27: What is the difference between createServerOnlyFn and createClientOnlyFn?

`createServerOnlyFn` only works on the server. Calling it in the browser throws an error. `createClientOnlyFn` only works in the browser. Calling it on the server throws an error. Use them to mark code that depends on one environment, such as file system reads or browser APIs.

## 28: What does ClientOnly do?

`ClientOnly` renders its children only on the client, after hydration. It takes a `fallback` prop that shows on the server and during the first render. Use it for components that read browser-only values such as `window` or `localStorage`.

## 29: What does useHydrated return?

`useHydrated()` returns `false` during SSR and during the first client render. It returns `true` after hydration is done. Use it when a value differs between server and client, and you want to avoid a mismatch.

## 30: Is everything in TanStack Start isomorphic?

By default, yes. The docs say all code in Start is isomorphic by default. It runs and is bundled for both the server and the client, unless you restrict it. You restrict code with `createServerFn`, `createServerOnlyFn`, `createClientOnlyFn`, or the server-only and client-only import markers.

## 31: What is the tanstackStart Vite plugin?

`tanstackStart()` is the core Vite plugin for Start. You import it from `@tanstack/react-start/plugin/vite` and add it to your Vite config. The plugin builds the client and server bundles and sets up routing and server functions.

## 32: Do you need a custom server entry file?

No. Start has a built-in server entry. You only need `src/server.ts` when you want custom request handling, such as adding your own logging or error pages. Start finds `src/server.ts` on its own.

## 33: What is the default fetch handler?

The default export of the server entry has a `fetch` method. It follows the universal fetch format used by Cloudflare Workers and other WinterCG runtimes. It takes a `Request` and returns a `Response`. Uncaught errors become a JSON response with status 500.

## 34: What does createFileRoute do?

`createFileRoute` creates a route from a file in `src/routes`. You pass the route path and options such as `loader`, `component`, and `server`. The route path must match the file location.

## 35: What does createRootRoute do?

`createRootRoute` creates the root route, which wraps every other route in the app. Use it for the shared layout, the document shell, and global head tags. Child routes render inside the root through `Outlet`.

## 36: What does Outlet do?

`Outlet` renders the matching child route inside a parent route. Parent layouts use it to show the page content in the right place.

## 37: What does the server-only import marker do?

Importing `@tanstack/react-start/server-only` in a file marks it as server code. It is meant to stop client code from pulling that file into the browser bundle. Use it for files with secrets, database clients, or private keys. It is the option to reach for when a file cannot use the `.server` file name pattern.

## 38: What is the difference between a server function and a hand written REST API?

A server function is typed from end to end. The client calls it like a function, and TypeScript checks the input and output. A hand written REST API needs a URL, a fetch call, and manual types on both sides. Server functions reduce that work, but a REST API is still better for public clients.

## 39: Why should you never trust data sent to a server function?

The client can send anything. A server function runs on your server, so anyone can call it with any input. Validate the input with `.validator()`, check auth on the server, and check that the user may access the record. Shape checks alone do not prove the user is allowed to act.

## 40: How do you run a TanStack Start app during development?

Run the dev script from your project. It starts the Vite dev server, which serves the SSR app and reloads it when files change. Use the same commands your project template defines, since script names can differ between starters.

---

# Moderate Questions (41-80)

## 41: How do you accept form data in a POST server function?

Set `method: 'POST'` and let the validator accept `FormData`. The validator reads the fields and returns a checked object. The handler then uses that object.

```tsx
import { createServerFn } from "@tanstack/react-start";

export const createNote = createServerFn({ method: "POST" })
  .validator((data: FormData) => {
    const text = data.get("text");
    if (typeof text !== "string" || text.length === 0) {
      throw new Error("Text is required");
    }
    return { text };
  })
  .handler(async ({ data }) => {
    return { saved: data.text };
  });
```

## 42: How do you use Zod with a server function validator?

The validator accepts a function, and that function can call Zod. Parse the input with a Zod schema and return the parsed result. Keep the schema in a shared file so the client and the server use the same rules.

## 43: How do you attach middleware to a server function?

Call `.middleware([...])` before `.handler()`. The middleware runs before the handler in the order you list it. Use this for auth checks or logging that many server functions share.

```tsx
const fn = createServerFn()
  .middleware([loggingMiddleware])
  .handler(async () => "ok");
```

## 44: How do you attach middleware to a server route?

Add a `middleware` array inside the `server` property of `createFileRoute`. The array applies to every handler in that route file.

```tsx
export const Route = createFileRoute("/api/items")({
  server: {
    middleware: [loggingMiddleware],
    handlers: {
      GET: async () => Response.json([]),
    },
  },
});
```

## 45: How do you set up middleware for every request?

Create `src/start.ts` and export a `createStart` call. Pass a `requestMiddleware` array for every request and a `functionMiddleware` array for every server function. The file is not in the default template, so you create it yourself.

## 46: Why does a custom src/start.ts need CSRF protection added?

The docs say to add CSRF protection yourself when you define `src/start.ts`. Add `createCsrfMiddleware` in `requestMiddleware`. Set its `filter` so it only applies to server functions with `ctx.handlerType === 'serverFn'`.

## 47: What is the order of global and function middleware?

Global middleware runs first. Then the function middleware for the server function runs. Inside one chain, dependencies listed in `.middleware([...])` run before the middleware that declares them.

## 48: How do you send data from the server to the client in middleware?

On the server, call `next({ sendContext: { ... } })`. The client gets the data on `result.context` after it calls `next()` in its own client middleware. Do not put private data here, since the client can read it.

## 49: How does client context reach the server?

On the client, call `next({ sendContext: { ... } })`. Client context is not sent by default. The server must validate the value before it uses it. A shape check is not an access check, so confirm the user can use that value.

## 50: How do you add an auth header to every server function call?

Write function middleware with a `.client()` method. In it, call `next({ headers: { Authorization: ... } })`. Headers from several middleware merge, and headers passed at the call site win.

## 51: What is a middleware factory?

A middleware factory is a function that takes options and returns a middleware. It is useful for things like permission checks, where each use needs different values. Build the base middleware inside the factory and use `.middleware([authMiddleware])` to add shared checks.

## 52: How do you check permissions in middleware?

Read the session from a server-trusted source, such as a cookie validated on the server. Check the required permissions, and throw an error or return a redirect if the check fails. Never trust a role that the client sends in its request body.

## 53: How do you handle a mutation that changes data shown on the page?

Call the server function that writes the change. After it finishes, update the data the page shows. You can reload the route data or update local state. Pick one approach and keep the source of truth clear.

## 54: When should you use a server route for a webhook?

Use a server route when a third party needs a public URL to send requests to. Verify the webhook signature in middleware, then handle the event in the handler. Return a `Response` with the status the sender expects.

## 55: How do you use a custom server entry?

Create `src/server.ts`. Wrap your handler with `createServerEntry`, which gives you typed options. Your default export must provide a `fetch` method. Start detects the file on its own. For a different path, set `server.entry` in the bundler plugin.

## 56: What does createServerEntry do?

`createServerEntry` wraps your custom server entry object so TypeScript can infer the types for `fetch`. Your `fetch` receives the request and the Start options, then returns a `Response`. Wrap it so the types match what Start expects.

## 57: When would you use createStartHandler?

Use `createStartHandler` when you want to build a handler from a callback. Its handler rethrows uncaught errors, so you can catch them yourself. This is useful when you want your own logging or error response around the Start handler.

## 58: What does handleStartError do?

`handleStartError` is a helper for errors that reach your custom handler. You call it in a catch block after `createStartHandler` rethrows the error. It lets Start handle the error the usual way.

## 59: How do you deploy a Start app with Nitro?

Add the `nitro()` plugin from `nitro/vite` to your Vite config. Set `preset` if your host needs one. For example, `nitro({ preset: 'bun' })` targets Bun. Build with `vite build`, then start the output with `node .output/server/index.mjs`.

## 60: How do you deploy a Start app to Cloudflare Workers?

Add the Cloudflare Vite plugin from `@cloudflare/vite-plugin` with `viteEnvironment: { name: 'ssr' }`. In `wrangler.jsonc`, set `main` to `@tanstack/react-start/server-entry`. Then deploy with a script that runs the build and then `wrangler deploy`.

## 61: How do you deploy a Start app to Netlify?

Add the Netlify plugin from `@netlify/vite-plugin-tanstack-start` to your Vite config. You can deploy with `npx netlify deploy`. If you write a `netlify.toml` by hand, set `publish` to `dist/client`.

## 62: How do you run a Start app on Bun?

Use the Nitro `bun` preset, or write a `server.ts` file that serves the built output. The docs show `bun run build` followed by `bun run server.ts` for the custom path. Pick the preset when you want less custom code.

## 63: Which bundlers does Start support?

Start works with Vite and Rsbuild, according to the docs. The current npm release lists `vite` 8 or newer as a peer dependency. It also lists `@rsbuild/core` (^2.0.5) as a peer dependency for the Rsbuild path. Check the docs for your setup before you start.

## 64: What are the React peer dependency ranges for the current release?

The current release accepts React 18 or React 19 and React DOM 18 or 19. Check the package metadata before you upgrade React, because a version outside the range can cause install errors or runtime issues.

## 65: How do you check that a loader runs on the server during SSR?

Log something in the loader and load the page directly in a browser or with `curl`. The log shows in the server terminal. Navigate to the page from another route and the loader runs in the browser, so the log appears in the browser console instead.

## 66: How do you avoid a hydration mismatch from a timestamp or random value?

Do not render a value that changes between the server and the client on the first render. Use `ClientOnly` with a fallback, or read the value after `useHydrated()` returns `true`. A value from the server, passed through the loader, also keeps both sides the same.

## 67: How do you use a browser-only library in a Start component?

Wrap the component with `ClientOnly` so it renders only in the browser. Or import the library inside an effect, so it loads after mount. Either way, the server render does not touch browser globals.

## 68: How do you keep secrets out of the client bundle?

Keep secrets in files that only server code imports. Use the `.server` file name pattern or the `server-only` marker. Read secrets in a server function or a server route, and never return them in data that goes to the client.

## 69: What happens when a server function throws an error?

Start serializes the thrown error and sends it to the client. The caller gets a rejected promise. Catch it in the component or in the code that calls the function, and show a clear message to the user.

## 70: What happens when a server function returns a Response?

The caller gets that `Response` as the result. If the function throws a `Response`, the call rejects with it. Use this for file downloads or custom status codes. For a redirect, use `redirect()` instead of building a `Location` header.

## 71: What does strict serialization check?

By default, `strict: true` makes TypeScript check that validator input and handler output can be serialized. It stops you from returning functions or other values that cannot travel over the network. Keep it on unless you have a clear reason to turn it off.

## 72: When would you set strict to false?

Set it to false only when you know the values will still serialize at runtime. You can also relax only one side with `strict: { input: false }` or `strict: { output: false }`. The docs warn that you should keep the default unless you have a specific need.

## 73: What is a server function ID?

A server function ID is the name Start uses to find and call a server function over the network. Function IDs that contain characters such as `%`, `+`, or `:` still work now but trigger a deprecation warning. The next major version rejects them, so use plain names.

## 74: How do you read route params in a loader?

The loader receives an object with `params`. Use it to fetch the record for that route. For example, a route at `/posts/$postId` reads `params.postId` in its loader and passes it to a server function.

## 75: When would you pick client-only rendering over SSR?

Pick client-only rendering when the app lives behind a login and SEO does not matter. It can also be a good fit for an internal tool. SSR is better for public pages, search traffic, and faster first paint. You can mix both, depending on the route.

## 76: How do you share validation rules between client and server?

Put the schema in a shared file, such as `src/lib/schemas.ts`. Import it in the route component for form checks and in the server function validator for the final check. Both sides then use the same rules, and the server still checks the input.

## 77: How do you test a server function?

Move the logic into a plain function and test that function with your test runner. Mock the database or external API. Then test the server function with a small number of calls. This keeps most tests fast and easy to debug.

## 78: How do you structure a Start project?

Put pages and server routes in `src/routes`. Put server-only helpers in a folder such as `src/server` or use the `.server` file name pattern. Put shared types and schemas in a shared folder. Keep the layout simple, so other developers can find the code quickly.

## 79: What is the trade-off between a server function and an API call inside a loader?

A server function gives you typed calls with no URL to manage. An API call inside a loader is more flexible, and other clients can use the same endpoint. Choose the server function for internal app logic, and a server route when a URL must be public.

## 80: What should you move to a server function instead of keeping in the component?

Move code that needs secrets, database access, or server-only libraries into a server function. Keep UI state and pure display logic in the component. This keeps the server boundary clear and stops private code from reaching the browser.

---

# Advanced Questions (81-120)

## 81: How does a loader behave differently during SSR and during client navigation?

During SSR, the loader runs on the server before the HTML is sent. During client navigation, the same loader runs in the browser. Loaders are isomorphic, so they must work in both places. Put server-only work in a server function that the loader calls.

## 82: How does streaming SSR help the user?

With streaming, the server sends the HTML in parts as it becomes ready, instead of waiting for the full page. The browser can show the shell and early content sooner. Slow parts can arrive later. This helps most on pages with slow data.

## 83: How do Suspense and streaming work together?

Suspense marks the slow parts of the UI with a fallback. The server can send the rest of the page first and fill in the slow part when its data is ready. The fallback gives the user something to see while the wait continues.

## 84: How does a server function call travel over the network?

The client serializes the input and sends it to a generated endpoint on the server. The server runs the validator and the handler, then serializes the result or the error. The client deserializes the answer and resolves the promise. Only serializable values can cross this boundary.

## 85: Why do server function IDs matter?

The ID is how the client finds the right function on the server. If the ID changes between builds, an old client can call a function that no longer exists. Keep IDs to plain characters, because special characters such as `%`, `+`, and `:` trigger a deprecation warning now.

## 86: How does Start protect server functions from CSRF attacks?

Start's docs describe CSRF protection for server functions. If you define your own `src/start.ts`, the docs tell you to add `createCsrfMiddleware` yourself. Use the `filter` option to apply it to server functions with `ctx.handlerType === 'serverFn'`. This stops other sites from calling your functions with the user's cookies.

## 87: What is the risk of trusting context sent from the client?

The client can send any value, including a user ID or a role. Validate the shape, but also check the value on the server. Derive the session from a server-trusted source, such as a validated cookie. Shape checks are not authorization.

## 88: How does middleware stop a request early?

Middleware stops the chain when it returns without calling `next()`. It can also throw an error or a redirect. This is the right place for a failed auth check, because the handler never runs.

## 89: How would you design a middleware chain for auth, logging, and permissions?

Build a base auth middleware that reads the session. Build a logging middleware that depends on it. Build a permissions middleware factory that takes the required roles and depends on auth. Attach the chain with `.middleware([...])`. Each piece stays small and testable.

## 90: How do you type per-request data across the app?

Augment the `Register` interface from `@tanstack/react-router` with the `server.requestContext` type. Pass the runtime values through the `context` property of the options you give to `handler.fetch`. This gives typed request data to the server code without casts.

## 91: How do uncaught errors appear to clients by default?

The default fetch handler turns an uncaught error into a generic JSON response with status 500. The response does not show your stack trace. This is a safe default for production, and you can add your own error handling in a custom server entry.

## 92: How would you add logging and metrics for every request?

Create `src/start.ts` and add a global request middleware. Log the method, the path, and the duration there. Keep the middleware quick, since it runs for every request. Send heavy work to a queue or a background task.

## 93: What are the trade-offs of a custom server entry?

A custom entry gives you full control over the request flow, such as custom errors or extra headers. It also means you own more code and must keep it in sync with Start releases. Use the built-in entry first, and add a custom one only when you need it.

## 94: What are the trade-offs between a Nitro preset and a custom server.ts?

A Nitro preset is less code and matches the host's defaults. A custom `server.ts` gives you more control, but you maintain the startup code yourself. Pick the preset when your host supports it, and write custom code only for special needs.

## 95: Why does Cloudflare need the ssr environment?

The Cloudflare plugin must know which Vite environment runs the server code. Setting `viteEnvironment: { name: 'ssr' }` tells it that the SSR build is the Worker. Without this, the server bundle may not run on the Workers runtime.

## 96: How do you handle a Cloudflare deploy that cannot find the entry?

Check `wrangler.jsonc`. The `main` field should point to `@tanstack/react-start/server-entry`. Then check that the build step ran before `wrangler deploy`, since a missing build output can cause the same error.

## 97: How would you reduce repeated loader fetches on client navigation?

Keep the data the route needs in a cache with a clear freshness rule. Reuse cached data when the user goes back to a page. Only reload after a mutation or when the data is old. This avoids extra server calls and flicker.

## 98: When should data access live in a loader instead of a server function?

Use a loader when the data is needed to render the route, and the same code works on the server and in the browser. Use a server function when the code needs secrets or server-only libraries. Many routes use both: the loader calls a server function.

## 99: How does Start relate to React Server Components?

Start's docs say React Server Components are an experimental feature. The stable model is full document SSR with server functions and middleware. If your team needs RSC in production, check the current status first, because the API may change.

## 100: What do you need to watch for when code is isomorphic by default?

Code that a module imports at the top level can end up in the client bundle. Secrets, database clients, and server libraries must not reach the browser. Mark server-only files with the `.server` pattern or the `server-only` marker, and check the client bundle when you add a new dependency.

## 101: How do you migrate a client-only TanStack Router app to Start?

Add the Start Vite plugin and the server entry. Move data calls that need secrets to server functions. Keep your route files, since Start uses TanStack Router for routing. Test SSR pages first, then check that client-only browser code is wrapped in `ClientOnly` or the environment helpers.

## 102: What should you check when moving from a release candidate to the stable release?

The Start docs link to a migration guide for projects on a release candidate. Read it before you upgrade. Check the peer dependency range, the plugin names, and any changed API names. Run the app in dev and in a production build before you deploy.

## 103: How do you handle a page that shows a timestamp that differs on the server and the client?

The cause is a value that changes between the server render and the client render. Move the timestamp to the server and pass it through the loader, or render it after hydration with `useHydrated()` or `ClientOnly`. Check that no other value in the first render depends on the time or on random numbers.

## 104: A server function works in dev but fails in the production build. What do you check?

Check that the code does not use a dev-only value, such as a local file path or an env var that is set only in dev. Check that server-only modules are not imported by client code. Check the serialization, since strict checks can fail on values that work in dev. Read the build output and the server log.

## 105: A server function returns a class instance and the client sees a broken object. What is wrong?

The value must serialize to travel to the client. A class instance can lose its methods, and functions cannot be serialized at all. Return a plain object with the data the client needs. TypeScript's strict serialization check helps you catch this early.

## 106: How do you build a webhook endpoint for a payment provider?

Create a server route with a POST handler. Add middleware that reads the raw body and checks the provider's signature. Handle the event, store the result, and return a 200 response quickly. Process slow work later, so the provider does not retry.

## 107: How would you add rate limiting to a server function?

Write function middleware that reads a client key from a server-trusted source, such as the session or the IP address. Count the calls in a store that all servers share. Throw an error when the limit is reached. Keep the limit logic outside the handler, so you can reuse it on other functions.

## 108: How do you share auth checks between server functions and server routes?

Write the auth check as a middleware factory. Attach it to server functions with `.middleware([...])`, and to server routes with the `middleware` array in the `server` property. One source of truth keeps the rules the same on both paths.

## 109: How do you decide between SSR for every route and prerendering some routes?

Prerendering suits pages that do not change between requests, such as docs or marketing pages. SSR suits pages with per-user or fresh data. Mixing both keeps the server load low, but you must keep the prerendered pages up to date. Measure the cost before you choose.

## 110: A loader flickers on every navigation. How do you diagnose it?

Check whether the loader fetches data that is already on the page. Check the cache settings and whether the route reloads without a reason. Confirm the server function is not slow. Add a pending state for slow loads, and reuse data the user already has when it is still fresh.

## 111: What does a server function call look like from the server side?

Inside server code, you can call the function directly, but treat it as a normal async call. The serialization and network boundary apply only to calls from the client. Keep the input checks, since other server code can still send bad values.

## 112: How do notFound errors work during SSR?

A thrown `notFound()` tells the router the record does not exist. During SSR, the server renders the not found UI. On client navigation, the same error shows the not found UI in the browser.

## 113: What is the purpose of client side function middleware?

Client function middleware runs before the RPC call leaves the browser. Use it to add headers, attach client context with `sendContext`, or log the call. Do not put secrets in the client middleware, because the code ships to the browser.

## 114: How would you add observability to a Start app?

Use request middleware for request logs and timings. Use function middleware for server function timings and errors. Send the data to your logging or tracing service. Start with a few key metrics, such as error rate and latency, and add more later.

## 115: How would you version an API used by a mobile app?

Server functions are internal calls, so mobile apps should not depend on them. Use server routes with a versioned path, such as `/api/v1/...`. Keep old versions running until the old app versions are retired. Document each version, so the mobile team can plan upgrades.

## 116: Why does Start use Vite, and what does that mean for dev?

Vite gives Start fast dev reloads and a build step for both the client and the server. The dev server runs the SSR app with hot reload. The peer dependency on Vite means you must keep Vite and the Start plugin in a compatible range.

## 117: How does Start compare to other full stack React frameworks?

Start is built on TanStack Router, so routing, loaders, and search params are typed and consistent. Other frameworks may bring their own routing and data rules. Choose Start when you want the TanStack router and its typed APIs. Choose another framework when you need a feature it does not cover yet.

## 118: How do you decide where logic belongs: a loader, a server function, or a component?

Put data needed for rendering in a loader. Put secret or server-only work in a server function. Put UI state and display logic in the component. If the same logic is used in many places, move it into a shared module with no server-only imports.

## 119: What should you check before you upgrade Start to a new minor version?

Read the release notes and the migration guide. Check the peer dependency ranges for Vite and React. Look for deprecation warnings, such as server function IDs with special characters. Update the related TanStack packages together, and run a production build and a smoke test.

## 120: What is the main risk of a full stack framework like Start, and how do you manage it?

The main risk is that server and client code blur together. A private module can reach the browser, or a client input can reach a server action without a check. Manage it with clear file boundaries, server-only markers, validators on every input, and checks on every server call.
