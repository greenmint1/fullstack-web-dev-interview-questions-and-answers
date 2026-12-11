# tRPC Interview Questions and Answers

_Last updated: December 11, 2026_

150 tRPC interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers target tRPC v11 (the `@trpc/server` and `@trpc/client` 11.x packages) and use the TanStack Query integration (`@trpc/tanstack-react-query`) for React. The classic `@trpc/react-query` hooks are mentioned only where readers will still meet them in older code.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is tRPC?](#1-what-is-trpc)
- [2: How is tRPC different from REST?](#2-how-is-trpc-different-from-rest)
- [3: What problem does tRPC solve for full stack TypeScript teams?](#3-what-problem-does-trpc-solve-for-full-stack-typescript-teams)
- [4: Which packages make up tRPC v11?](#4-which-packages-make-up-trpc-v11)
- [5: What does initTRPC do?](#5-what-does-inittrpc-do)
- [6: How do you create a router?](#6-how-do-you-create-a-router)
- [7: What is a procedure?](#7-what-is-a-procedure)
- [8: What is the difference between a query and a mutation?](#8-what-is-the-difference-between-a-query-and-a-mutation)
- [9: How do you define a query procedure?](#9-how-do-you-define-a-query-procedure)
- [10: How do you define a mutation procedure?](#10-how-do-you-define-a-mutation-procedure)
- [11: How do you add input validation with Zod?](#11-how-do-you-add-input-validation-with-zod)
- [12: What is Standard Schema in tRPC?](#12-what-is-standard-schema-in-trpc)
- [13: How do you define an output schema?](#13-how-do-you-define-an-output-schema)
- [14: What is the context in tRPC?](#14-what-is-the-context-in-trpc)
- [15: How do you create the context?](#15-how-do-you-create-the-context)
- [16: How do you use the context inside a procedure?](#16-how-do-you-use-the-context-inside-a-procedure)
- [17: How do you export the AppRouter type to the client?](#17-how-do-you-export-the-approuter-type-to-the-client)
- [18: How do you create a client with createTRPCClient?](#18-how-do-you-create-a-client-with-createtrpcclient)
- [19: What does httpBatchLink do?](#19-what-does-httpbatchlink-do)
- [20: How do you call a query and a mutation from the client?](#20-how-do-you-call-a-query-and-a-mutation-from-the-client)
- [21: Why are queries called with .query and mutations with .mutate on the client?](#21-why-are-queries-called-with-query-and-mutations-with-mutate-on-the-client)
- [22: How do you throw an error from a procedure?](#22-how-do-you-throw-an-error-from-a-procedure)
- [23: Which error codes does TRPCError support?](#23-which-error-codes-does-trpcerror-support)
- [24: How do you handle a tRPC error on the client?](#24-how-do-you-handle-a-trpc-error-on-the-client)
- [25: What is a nested router?](#25-what-is-a-nested-router)
- [26: How do you run a tRPC server with the standalone adapter?](#26-how-do-you-run-a-trpc-server-with-the-standalone-adapter)
- [27: How do you mount tRPC in an Express app?](#27-how-do-you-mount-trpc-in-an-express-app)
- [28: What is the fetch adapter?](#28-what-is-the-fetch-adapter)
- [29: How do you use the fetch adapter in a Next.js App Router route?](#29-how-do-you-use-the-fetch-adapter-in-a-nextjs-app-router-route)
- [30: How do you mount tRPC in Fastify?](#30-how-do-you-mount-trpc-in-fastify)
- [31: What URL does a query call use over HTTP?](#31-what-url-does-a-query-call-use-over-http)
- [32: What is a transformer?](#32-what-is-a-transformer)
- [33: How do you use superjson as a transformer?](#33-how-do-you-use-superjson-as-a-transformer)
- [34: What does inferRouterInputs do?](#34-what-does-inferrouterinputs-do)
- [35: What does inferRouterOutputs do?](#35-what-does-inferrouteroutputs-do)
- [36: How do you define a middleware?](#36-how-do-you-define-a-middleware)
- [37: How do you attach a middleware to procedures?](#37-how-do-you-attach-a-middleware-to-procedures)
- [38: What is a protected procedure?](#38-what-is-a-protected-procedure)
- [39: What is a subscription?](#39-what-is-a-subscription)
- [40: How do you define a subscription?](#40-how-do-you-define-a-subscription)
- [41: What is createCallerFactory?](#41-what-is-createcallerfactory)
- [42: Why would you use a server-side caller instead of an HTTP call?](#42-why-would-you-use-a-server-side-caller-instead-of-an-http-call)
- [43: What packages do you install for React with TanStack Query?](#43-what-packages-do-you-install-for-react-with-tanstack-query)
- [44: What does createTRPCContext return?](#44-what-does-createtrpccontext-return)
- [45: How do you run a query in a React component with the TanStack integration?](#45-how-do-you-run-a-query-in-a-react-component-with-the-tanstack-integration)
- [46: How do you run a mutation in React with the TanStack integration?](#46-how-do-you-run-a-mutation-in-react-with-the-tanstack-integration)
- [47: What is createTRPCOptionsProxy?](#47-what-is-createtrpcoptionsproxy)
- [48: What is the classic @trpc/react-query integration?](#48-what-is-the-classic-trpcreact-query-integration)
- [49: How do you invalidate cached queries after a mutation?](#49-how-do-you-invalidate-cached-queries-after-a-mutation)
- [50: What happens to the types when you change a procedure's input on the server?](#50-what-happens-to-the-types-when-you-change-a-procedures-input-on-the-server)

### Moderate Questions (51-100)

- [51: How do you create the context per request in the standalone adapter?](#51-how-do-you-create-the-context-per-request-in-the-standalone-adapter)
- [52: How do you read headers and cookies in the context?](#52-how-do-you-read-headers-and-cookies-in-the-context)
- [53: How do you authenticate a user in the context?](#53-how-do-you-authenticate-a-user-in-the-context)
- [54: How do you extend the context in a middleware?](#54-how-do-you-extend-the-context-in-a-middleware)
- [55: How do you build a role-based procedure on top of a protected procedure?](#55-how-do-you-build-a-role-based-procedure-on-top-of-a-protected-procedure)
- [56: How do you reuse procedure builders?](#56-how-do-you-reuse-procedure-builders)
- [57: Should middleware check the procedure's input?](#57-should-middleware-check-the-procedures-input)
- [58: How do you format errors with errorFormatter?](#58-how-do-you-format-errors-with-errorformatter)
- [59: How do you hide internal error details in production?](#59-how-do-you-hide-internal-error-details-in-production)
- [60: How does the client know which procedure failed in a batch?](#60-how-does-the-client-know-which-procedure-failed-in-a-batch)
- [61: What does maxURLLength do on httpBatchLink?](#61-what-does-maxurllength-do-on-httpbatchlink)
- [62: When do you use httpBatchStreamLink?](#62-when-do-you-use-httpbatchstreamlink)
- [63: What is httpSubscriptionLink for?](#63-what-is-httpsubscriptionlink-for)
- [64: How do you send subscriptions and normal calls through different links?](#64-how-do-you-send-subscriptions-and-normal-calls-through-different-links)
- [65: What does loggerLink do?](#65-what-does-loggerlink-do)
- [66: How do you send headers with each request?](#66-how-do-you-send-headers-with-each-request)
- [67: How do you use a custom fetch with the HTTP links?](#67-how-do-you-use-a-custom-fetch-with-the-http-links)
- [68: How do you send cookies to a tRPC API on another origin?](#68-how-do-you-send-cookies-to-a-trpc-api-on-another-origin)
- [69: How do you return a Date from a procedure with superjson?](#69-how-do-you-return-a-date-from-a-procedure-with-superjson)
- [70: Do you have to use the same transformer on the client and server?](#70-do-you-have-to-use-the-same-transformer-on-the-client-and-server)
- [71: How do you do an optimistic update with a tRPC mutation?](#71-how-do-you-do-an-optimistic-update-with-a-trpc-mutation)
- [72: How do you invalidate every query for one router?](#72-how-do-you-invalidate-every-query-for-one-router)
- [73: How do you use an infinite query with a cursor?](#73-how-do-you-use-an-infinite-query-with-a-cursor)
- [74: How do you make a query depend on another value?](#74-how-do-you-make-a-query-depend-on-another-value)
- [75: How do you prefetch data on the server in Next.js?](#75-how-do-you-prefetch-data-on-the-server-in-nextjs)
- [76: How do you upload a file with tRPC?](#76-how-do-you-upload-a-file-with-trpc)
- [77: How do you send FormData to a tRPC mutation?](#77-how-do-you-send-formdata-to-a-trpc-mutation)
- [78: How do you call tRPC procedures from a Next.js server component?](#78-how-do-you-call-trpc-procedures-from-a-nextjs-server-component)
- [79: Where should a caller get its context in a server component?](#79-where-should-a-caller-get-its-context-in-a-server-component)
- [80: How do you test procedures with a caller?](#80-how-do-you-test-procedures-with-a-caller)
- [81: How do you mock the database in a tRPC test?](#81-how-do-you-mock-the-database-in-a-trpc-test)
- [82: How do you test an unauthorized call?](#82-how-do-you-test-an-unauthorized-call)
- [83: How do you share one router across a monorepo?](#83-how-do-you-share-one-router-across-a-monorepo)
- [84: How do you organize routers in a larger app?](#84-how-do-you-organize-routers-in-a-larger-app)
- [85: How do you set up a WebSocket server for subscriptions?](#85-how-do-you-set-up-a-websocket-server-for-subscriptions)
- [86: What is the difference between SSE and WebSockets for subscriptions?](#86-what-is-the-difference-between-sse-and-websockets-for-subscriptions)
- [87: What does tracked() do?](#87-what-does-tracked-do)
- [88: How does the client reconnect a subscription?](#88-how-does-the-client-reconnect-a-subscription)
- [89: How does tRPC map error codes to HTTP status codes?](#89-how-does-trpc-map-error-codes-to-http-status-codes)
- [90: How do you add timing or request logging with middleware?](#90-how-do-you-add-timing-or-request-logging-with-middleware)
- [91: How do you use the onError option in the adapters?](#91-how-do-you-use-the-onerror-option-in-the-adapters)
- [92: How do you handle CORS with the fetch adapter?](#92-how-do-you-handle-cors-with-the-fetch-adapter)
- [93: How do you use the Next.js Pages Router with tRPC?](#93-how-do-you-use-the-nextjs-pages-router-with-trpc)
- [94: How do you use fetchRequestHandler with responseMeta?](#94-how-do-you-use-fetchrequesthandler-with-responsemeta)
- [95: How do you use z.coerce for query string values?](#95-how-do-you-use-zcoerce-for-query-string-values)
- [96: How do you refine an input schema with cross field rules?](#96-how-do-you-refine-an-input-schema-with-cross-field-rules)
- [97: How do you share validation schemas with a React form?](#97-how-do-you-share-validation-schemas-with-a-react-form)
- [98: How do you return a paginated list with a cursor?](#98-how-do-you-return-a-paginated-list-with-a-cursor)
- [99: How do you handle HTTP caching for queries?](#99-how-do-you-handle-http-caching-for-queries)
- [100: How does TanStack Query caching interact with tRPC queries?](#100-how-does-tanstack-query-caching-interact-with-trpc-queries)

### Advanced Questions (101-150)

- [101: How does a procedure call run through the middleware chain?](#101-how-does-a-procedure-call-run-through-the-middleware-chain)
- [102: How does tRPC infer the client types from the server?](#102-how-does-trpc-infer-the-client-types-from-the-server)
- [103: Why does tRPC avoid code generation?](#103-why-does-trpc-avoid-code-generation)
- [104: How does httpBatchStreamLink differ from httpBatchLink internally?](#104-how-does-httpbatchstreamlink-differ-from-httpbatchlink-internally)
- [105: What does backpressure mean for subscriptions?](#105-what-does-backpressure-mean-for-subscriptions)
- [106: How do you cancel an in-flight query?](#106-how-do-you-cancel-an-in-flight-query)
- [107: How do you implement a resumable subscription?](#107-how-do-you-implement-a-resumable-subscription)
- [108: How do you scale subscriptions across several server instances?](#108-how-do-you-scale-subscriptions-across-several-server-instances)
- [109: How do you use Redis pub/sub with a tRPC subscription?](#109-how-do-you-use-redis-pubsub-with-a-trpc-subscription)
- [110: How do you add rate limiting to procedures?](#110-how-do-you-add-rate-limiting-to-procedures)
- [111: Are tRPC mutations protected against CSRF?](#111-are-trpc-mutations-protected-against-csrf)
- [112: What security problems are common in tRPC APIs?](#112-what-security-problems-are-common-in-trpc-apis)
- [113: How do you prevent insecure direct object references?](#113-how-do-you-prevent-insecure-direct-object-references)
- [114: How do you avoid leaking fields with output validation?](#114-how-do-you-avoid-leaking-fields-with-output-validation)
- [115: How do you version a tRPC API?](#115-how-do-you-version-a-trpc-api)
- [116: How do you handle breaking changes when older clients are still running?](#116-how-do-you-handle-breaking-changes-when-older-clients-are-still-running)
- [117: How do you keep the client bundle small?](#117-how-do-you-keep-the-client-bundle-small)
- [118: When does batching hurt performance?](#118-when-does-batching-hurt-performance)
- [119: How do you avoid N+1 queries inside procedures?](#119-how-do-you-avoid-n1-queries-inside-procedures)
- [120: How do you measure procedure latency?](#120-how-do-you-measure-procedure-latency)
- [121: How do GET queries help with caching at the edge?](#121-how-do-get-queries-help-with-caching-at-the-edge)
- [122: What is the difference between server caching and client caching in tRPC?](#122-what-is-the-difference-between-server-caching-and-client-caching-in-trpc)
- [123: How do you cache a procedure's result on the server?](#123-how-do-you-cache-a-procedures-result-on-the-server)
- [124: How do server components and tRPC work together?](#124-how-do-server-components-and-trpc-work-together)
- [125: What can and cannot run in a server component with tRPC?](#125-what-can-and-cannot-run-in-a-server-component-with-trpc)
- [126: How does superjson handle values that JSON cannot represent?](#126-how-does-superjson-handle-values-that-json-cannot-represent)
- [127: How do you write a custom transformer?](#127-how-do-you-write-a-custom-transformer)
- [128: Why does a transformer apply to input and output separately?](#128-why-does-a-transformer-apply-to-input-and-output-separately)
- [129: How do you compare tRPC with GraphQL?](#129-how-do-you-compare-trpc-with-graphql)
- [130: How do you compare tRPC with REST?](#130-how-do-you-compare-trpc-with-rest)
- [131: How do you compare tRPC with OpenAPI and generated SDKs?](#131-how-do-you-compare-trpc-with-openapi-and-generated-sdks)
- [132: How does tRPC compare with oRPC?](#132-how-does-trpc-compare-with-orpc)
- [133: When is tRPC a poor fit?](#133-when-is-trpc-a-poor-fit)
- [134: How do you organize a monorepo that uses tRPC?](#134-how-do-you-organize-a-monorepo-that-uses-trpc)
- [135: How do you test a subscription?](#135-how-do-you-test-a-subscription)
- [136: How do you run integration tests against a real HTTP server?](#136-how-do-you-run-integration-tests-against-a-real-http-server)
- [137: How do you map Zod validation errors to form fields?](#137-how-do-you-map-zod-validation-errors-to-form-fields)
- [138: How do you preserve the cause of an error without leaking it?](#138-how-do-you-preserve-the-cause-of-an-error-without-leaking-it)
- [139: How do you detect a tRPC error on the client?](#139-how-do-you-detect-a-trpc-error-on-the-client)
- [140: How do you infer the input and output of a single procedure?](#140-how-do-you-infer-the-input-and-output-of-a-single-procedure)
- [141: Why can a large router make TypeScript slow?](#141-why-can-a-large-router-make-typescript-slow)
- [142: How do middlewares pass data to the resolver?](#142-how-do-middlewares-pass-data-to-the-resolver)
- [143: Can a middleware stop the chain early?](#143-can-a-middleware-stop-the-chain-early)
- [144: How do you write a custom adapter?](#144-how-do-you-write-a-custom-adapter)
- [145: How do you set a cookie from a procedure in the App Router?](#145-how-do-you-set-a-cookie-from-a-procedure-in-the-app-router)
- [146: How do you structure a large application with shared middleware?](#146-how-do-you-structure-a-large-application-with-shared-middleware)
- [147: How do you migrate a tRPC v10 app to v11?](#147-how-do-you-migrate-a-trpc-v10-app-to-v11)
- [148: How do you handle network failures and retries?](#148-how-do-you-handle-network-failures-and-retries)
- [149: How would you design a real time chat with tRPC?](#149-how-would-you-design-a-real-time-chat-with-trpc)
- [150: How would you design a multi tenant API with tRPC?](#150-how-would-you-design-a-multi-tenant-api-with-trpc)

---

# Easy Questions (1-50)

## 1: What is tRPC?

tRPC is a TypeScript library for building type-safe APIs between a server and a client written in TypeScript. You define procedures on the server, and the client gets their input and output types without any code generation step. It is an RPC style framework: the client calls a function such as `trpc.user.byId.query({ id })` instead of building URLs by hand.

## 2: How is tRPC different from REST?

REST exposes resources at URLs and relies on HTTP verbs and a schema such as OpenAPI to describe them. tRPC exposes typed procedures and the types flow directly from the server code to the client. You do not need a separate schema document or a generated SDK, but tRPC works best when both sides are TypeScript and share a repository or a package.

## 3: What problem does tRPC solve for full stack TypeScript teams?

Teams that write a backend and a frontend in TypeScript often write the same request and response types twice, then keep them in sync by hand. tRPC removes that duplication. When a server procedure changes its input or output, the client code fails to compile until it is updated, so mismatches show up before runtime.

## 4: Which packages make up tRPC v11?

The main packages are `@trpc/server` for defining routers and procedures, and `@trpc/client` for creating a client with links. For React you install `@trpc/tanstack-react-query` together with `@tanstack/react-query`. The older `@trpc/react-query` package is the classic integration and is no longer the recommended React path.

```bash
npm install @trpc/server @trpc/client zod
npm install @trpc/tanstack-react-query @tanstack/react-query   # React clients
```

## 5: What does initTRPC do?

`initTRPC` is the entry point on the server. You call `initTRPC.create()` once, optionally passing options such as a transformer or an error formatter, and you can pass a context type with `initTRPC.context<Context>()`. The returned object exposes `router`, `procedure`, `middleware` and `createCallerFactory`, which you use to build the rest of the API.

```ts
import { initTRPC } from "@trpc/server";

const t = initTRPC.create();

export const router = t.router;
export const publicProcedure = t.procedure;
```

## 6: How do you create a router?

A router is created with `t.router()`, which takes an object whose keys are procedure names and whose values are procedures or nested routers. The router is the unit that the adapters and the caller accept.

```ts
import { initTRPC } from "@trpc/server";

const t = initTRPC.create();

export const appRouter = t.router({
  ping: t.procedure.query(() => "pong"),
});

export type AppRouter = typeof appRouter;
```

## 7: What is a procedure?

A procedure is a single remote function in a router. It is built from `t.procedure` by adding an optional input validator, an optional output validator, optional middleware, and a final call to `.query()`, `.mutation()` or `.subscription()`. The final call takes a resolver function that receives `input`, `ctx` and other options.

## 8: What is the difference between a query and a mutation?

A query reads data and should have no side effects, so it is sent as an HTTP GET request by default and its results can be cached. A mutation changes data, so it is sent as a POST request. The split is a convention that makes caching and retries predictable, and TanStack Query uses it to decide what to cache.

## 9: How do you define a query procedure?

Call `.query()` at the end of the procedure chain. The resolver returns the data, and it can be synchronous or return a Promise.

```ts
export const userRouter = t.router({
  byId: t.procedure
    .input(z.object({ id: z.string() }))
    .query(async ({ input }) => {
      return db.user.findUnique({ where: { id: input.id } });
    }),
});
```

## 10: How do you define a mutation procedure?

Call `.mutation()` instead of `.query()`. The resolver has the same shape, but it is expected to change state.

```ts
export const postRouter = t.router({
  create: t.procedure
    .input(z.object({ title: z.string().min(1), body: z.string() }))
    .mutation(async ({ input }) => {
      return db.post.create({ data: input });
    }),
});
```

## 11: How do you add input validation with Zod?

Pass a Zod schema to `.input()`. tRPC parses the incoming value with the schema before your resolver runs. If the value is invalid, tRPC rejects the call with a `BAD_REQUEST` error, and `input` in the resolver is typed as the parsed output of the schema.

```ts
import { z } from "zod";

const createUser = t.procedure
  .input(z.object({ email: z.email(), age: z.number().int().min(13) }))
  .mutation(({ input }) => {
    // input.email and input.age are typed and already validated
    return { id: crypto.randomUUID(), ...input };
  });
```

## 12: What is Standard Schema in tRPC?

Standard Schema is a shared interface that many validation libraries implement, including Zod, Valibot, ArkType and others. In tRPC v11, `.input()` and `.output()` accept any schema that implements Standard Schema, so you are not limited to Zod. Zod is still the most common choice in examples.

## 13: How do you define an output schema?

Call `.output()` before the resolver. The resolver's return value is parsed with the schema, which both validates the response and strips any fields that the schema does not list. This is useful for stopping password hashes or internal fields from leaving the server by accident.

```ts
const getUser = t.procedure
  .input(z.object({ id: z.string() }))
  .output(z.object({ id: z.string(), name: z.string() }))
  .query(({ input }) => db.user.findUniqueOrThrow({ where: { id: input.id } }));
```

## 14: What is the context in tRPC?

The context is an object created once per request and passed to every procedure as `ctx`. It is the place for values that depend on the request, such as the database client, the current user, or request headers. You define its type through `initTRPC.context<Context>()`.

## 15: How do you create the context?

Write a `createContext` function that receives request-level options and returns an object. The adapter calls it for every request and passes the result into the procedures. The function is usually placed in its own file so it can be imported by the adapter and by tests.

```ts
// server/context.ts
export async function createContext({ req }: { req: Request }) {
  const token = req.headers.get("authorization")?.replace("Bearer ", "");
  const user = token ? await verifyToken(token) : null;
  return { db, user };
}

export type Context = Awaited<ReturnType<typeof createContext>>;
```

## 16: How do you use the context inside a procedure?

The resolver receives the context on the `ctx` property. You can read any value you put into it, and the types come from the context type you declared.

```ts
const me = t.procedure.query(({ ctx }) => {
  return ctx.user; // typed from createContext
});
```

## 17: How do you export the AppRouter type to the client?

Export the type of the root router with `typeof`. The client imports only the type, so the server code is not bundled into the browser build.

```ts
// server/routers/index.ts
export const appRouter = t.router({/* ... */});
export type AppRouter = typeof appRouter;
```

```ts
// client/trpc.ts
import type { AppRouter } from "../server/routers";
```

## 18: How do you create a client with createTRPCClient?

Call `createTRPCClient` with a `links` array. The router type is passed through `routerType<AppRouter>()` so the client knows the shape of the API. The client exposes the procedures as nested properties that match the router.

```ts
import { createTRPCClient, httpBatchLink, routerType } from "@trpc/client";
import type { AppRouter } from "../server/routers";

export const trpcClient = createTRPCClient({
  router: routerType<AppRouter>(),
  links: [httpBatchLink({ url: "http://localhost:3000/trpc" })],
});
```

## 19: What does httpBatchLink do?

`httpBatchLink` is the most common link. It sends HTTP requests to the server URL, and it combines several calls made in the same tick into one HTTP request. This reduces the number of round trips when a page calls many procedures at once.

## 20: How do you call a query and a mutation from the client?

Queries and mutations are plain async methods on the client. You pass the input as the first argument, and the result is the output of the resolver.

```ts
const user = await trpcClient.user.byId.query({ id: "42" });
const post = await trpcClient.post.create.mutate({
  title: "Hello",
  body: "...",
});
```

## 21: Why are queries called with .query and mutations with .mutate on the client?

The server declares a procedure as a query or a mutation, but the client chooses the method name to match the HTTP semantics. On the client, `.query()` sends a GET request and `.mutate()` sends a POST request. The names are explicit so readers can tell at a glance whether a call changes data.

## 22: How do you throw an error from a procedure?

Throw a `TRPCError` with a `code` and a message. tRPC converts it into a response with the matching HTTP status and a JSON body that the client can read.

```ts
import { TRPCError } from "@trpc/server";

const getPost = t.procedure
  .input(z.object({ id: z.string() }))
  .query(async ({ input }) => {
    const post = await db.post.findUnique({ where: { id: input.id } });
    if (!post) {
      throw new TRPCError({ code: "NOT_FOUND", message: "Post not found" });
    }
    return post;
  });
```

## 23: Which error codes does TRPCError support?

The codes follow the names used by tRPC's HTTP mapping, such as `BAD_REQUEST`, `UNAUTHORIZED`, `FORBIDDEN`, `NOT_FOUND`, `CONFLICT`, `TOO_MANY_REQUESTS`, `INTERNAL_SERVER_ERROR` and `TIMEOUT`. Each code maps to a standard HTTP status. Pick the code that describes the failure for the caller, not the implementation detail.

## 24: How do you handle a tRPC error on the client?

Catch the error and check whether it is a `TRPCClientError`. The `data` property holds the error code and any formatted data sent by the server.

```ts
import { TRPCClientError } from "@trpc/client";

try {
  await trpcClient.post.byId.query({ id: "missing" });
} catch (err) {
  if (err instanceof TRPCClientError && err.data?.code === "NOT_FOUND") {
    // show a not found message
  }
  throw err;
}
```

## 25: What is a nested router?

A nested router is a router placed inside another router as a property. Nesting groups related procedures by feature and gives the client a clear path such as `trpc.user.byId`. Nested routers can be defined in separate files and then combined in the root router.

```ts
export const appRouter = t.router({
  user: userRouter,
  post: postRouter,
});
```

## 26: How do you run a tRPC server with the standalone adapter?

The standalone adapter starts a plain Node.js HTTP server with no framework. It is useful for small APIs, demos and tests.

```ts
import { createHTTPServer } from "@trpc/server/adapters/standalone";
import { appRouter } from "./routers";
import { createContext } from "./context";

createHTTPServer({
  router: appRouter,
  createContext,
}).listen(3000);
```

## 27: How do you mount tRPC in an Express app?

Use `createExpressMiddleware` from the Express adapter and mount it on the path you want tRPC to use. The path in the client URL must match the mount point.

```ts
import express from "express";
import * as trpcExpress from "@trpc/server/adapters/express";
import { appRouter } from "./routers";
import { createContext } from "./context";

const app = express();

app.use(
  "/trpc",
  trpcExpress.createExpressMiddleware({ router: appRouter, createContext }),
);

app.listen(3000);
```

## 28: What is the fetch adapter?

The fetch adapter, `fetchRequestHandler` from `@trpc/server/adapters/fetch`, works with the standard Web `Request` and `Response` objects. Because of that, it runs on Next.js App Router route handlers, Deno, Bun, Cloudflare Workers and any runtime that supports the Fetch API.

## 29: How do you use the fetch adapter in a Next.js App Router route?

Create a route handler at `app/api/trpc/[trpc]/route.ts` and export the same function as both `GET` and `POST`. The `endpoint` must match the path of the route.

```ts
// app/api/trpc/[trpc]/route.ts
import { fetchRequestHandler } from "@trpc/server/adapters/fetch";
import { appRouter } from "@/server/routers";
import { createContext } from "@/server/context";

const handler = (req: Request) =>
  fetchRequestHandler({
    endpoint: "/api/trpc",
    req,
    router: appRouter,
    createContext: () => createContext({ req }),
  });

export { handler as GET, handler as POST };
```

## 30: How do you mount tRPC in Fastify?

Register `fastifyTRPCPlugin` from `@trpc/server/adapters/fastify` with a prefix and the `trpcOptions` that hold the router and the context factory.

```ts
import Fastify from "fastify";
import { fastifyTRPCPlugin } from "@trpc/server/adapters/fastify";
import { appRouter } from "./routers";
import { createContext } from "./context";

const fastify = Fastify();

await fastify.register(fastifyTRPCPlugin, {
  prefix: "/trpc",
  trpcOptions: { router: appRouter, createContext },
});

await fastify.listen({ port: 3000 });
```

## 31: What URL does a query call use over HTTP?

A procedure is served at the adapter's base path followed by the procedure path, for example `/trpc/user.byId`. Query inputs go into the `input` query string parameter as JSON, and mutations send their input as the JSON body of a POST request. The exact batch format depends on the link, so the client library is the usual way to call the API.

## 32: What is a transformer?

A transformer converts values that JSON cannot represent, such as `Date`, `Map`, `Set`, `BigInt` and `undefined`, into a serializable form and back. Both the server and the client must use the same transformer. Without one, a `Date` sent from the server arrives on the client as a string.

## 33: How do you use superjson as a transformer?

Install `superjson` and pass it to `initTRPC.create()` on the server. Pass the same value to each link on the client, because in v11 the transformer is configured on both sides.

```ts
// server
import superjson from "superjson";
const t = initTRPC.create({ transformer: superjson });
```

```ts
// client
import superjson from "superjson";
httpBatchLink({ url: "/api/trpc", transformer: superjson });
```

## 34: What does inferRouterInputs do?

`inferRouterInputs` takes a router type and returns an object that maps each procedure to the type of its input. It is useful when a form or a helper function needs the input type of a procedure without calling it.

```ts
import type { inferRouterInputs } from "@trpc/server";
import type { AppRouter } from "./routers";

export type RouterInputs = inferRouterInputs<AppRouter>;
type CreatePostInput = RouterInputs["post"]["create"];
```

## 35: What does inferRouterOutputs do?

`inferRouterOutputs` is the counterpart of `inferRouterInputs`. It returns the output type of every procedure, so UI code can type props that hold API data.

```ts
import type { inferRouterOutputs } from "@trpc/server";
import type { AppRouter } from "./routers";

export type RouterOutputs = inferRouterOutputs<AppRouter>;
type User = RouterOutputs["user"]["byId"];
```

## 36: How do you define a middleware?

Create a middleware with `t.middleware()`. The function receives `ctx`, `next`, `input` and other options. It must call `next()` to continue, and it can pass an extended context to the next step through `next({ ctx: ... })`.

```ts
const logger = t.middleware(async ({ path, type, next }) => {
  const start = Date.now();
  const result = await next();
  console.log(`${type} ${path} took ${Date.now() - start}ms`);
  return result;
});
```

## 37: How do you attach a middleware to procedures?

Call `.use()` on a procedure. Middleware runs in the order it is added, before the resolver. You can attach a middleware to a single procedure or to a base procedure that every endpoint then shares.

```ts
const loggedProcedure = t.procedure.use(logger);

export const appRouter = t.router({
  ping: loggedProcedure.query(() => "pong"),
});
```

## 38: What is a protected procedure?

A protected procedure is a base procedure that only runs for signed-in users. It is built with a middleware that checks `ctx.user` and throws `UNAUTHORIZED` when the user is missing. Every endpoint that needs a login uses this base procedure, so the check is written once.

```ts
const isAuthed = t.middleware(({ ctx, next }) => {
  if (!ctx.user) {
    throw new TRPCError({ code: "UNAUTHORIZED" });
  }
  return next({ ctx: { user: ctx.user } });
});

export const protectedProcedure = t.procedure.use(isAuthed);
```

## 39: What is a subscription?

A subscription is a procedure that keeps a connection open and sends the server's values to the client over time. It is defined with `.subscription()` and usually returns an async generator. It suits live updates such as chat messages or notifications.

## 40: How do you define a subscription?

Write the resolver as an async generator function and `yield` each value. The generator runs until the client unsubscribes or the connection closes. Use an `AbortSignal` from the options to stop any work tied to the subscription.

```ts
import { EventEmitter, on } from "node:events";

const ee = new EventEmitter();

export const chatRouter = t.router({
  onMessage: t.procedure
    .input(z.object({ roomId: z.string() }))
    .subscription(async function* ({ input, signal }) {
      for await (const [msg] of on(ee, `room:${input.roomId}`, { signal })) {
        yield msg;
      }
    }),
});
```

## 41: What is createCallerFactory?

`createCallerFactory` builds a function that creates a server-side caller for a router. The caller lets you run procedures directly in the same process, without HTTP. It is used in tests, background jobs, and server components.

```ts
const createCaller = t.createCallerFactory(appRouter);
const caller = createCaller({ db, user: null });

const post = await caller.post.byId({ id: "1" });
```

## 42: Why would you use a server-side caller instead of an HTTP call?

A caller skips the network, serialization and HTTP layer, so it is faster and easier to test. It also runs the same validation and middleware as a real request. Use it when code already runs on the server and does not need an HTTP round trip.

## 43: What packages do you install for React with TanStack Query?

Install `@trpc/tanstack-react-query` and `@tanstack/react-query`, then wrap the app in a `QueryClientProvider` and a `TRPCProvider`. The provider is created with `createTRPCContext`, which returns the provider and two hooks.

```bash
npm install @trpc/tanstack-react-query @tanstack/react-query
```

## 44: What does createTRPCContext return?

`createTRPCContext` returns `TRPCProvider`, `useTRPC` and `useTRPCClient`. You place `TRPCProvider` above the components that call procedures. `useTRPC` gives access to the procedure factories, and `useTRPCClient` gives the raw client for imperative calls.

```tsx
// utils/trpc.ts
import { createTRPCContext } from "@trpc/tanstack-react-query";
import type { AppRouter } from "../server/routers";

export const { TRPCProvider, useTRPC, useTRPCClient } =
  createTRPCContext<AppRouter>();
```

## 45: How do you run a query in a React component with the TanStack integration?

Call `useTRPC()` to get the factories, then pass `trpc.<procedure>.queryOptions(input)` to TanStack's `useQuery`. The integration returns plain TanStack options, so every TanStack option such as `enabled`, `staleTime` and `select` works as usual.

```tsx
import { useQuery } from "@tanstack/react-query";
import { useTRPC } from "../utils/trpc";

function UserName({ id }: { id: string }) {
  const trpc = useTRPC();
  const { data, isPending } = useQuery(trpc.user.byId.queryOptions({ id }));

  if (isPending) return <p>Loading</p>;
  return <p>{data?.name}</p>;
}
```

## 46: How do you run a mutation in React with the TanStack integration?

Pass `trpc.<procedure>.mutationOptions()` to TanStack's `useMutation`. The mutation object then exposes `mutate`, `mutateAsync` and the usual status flags.

```tsx
import { useMutation } from "@tanstack/react-query";

const trpc = useTRPC();
const createPost = useMutation(trpc.post.create.mutationOptions());

createPost.mutate({ title: "Hello", body: "First post" });
```

## 47: What is createTRPCOptionsProxy?

`createTRPCOptionsProxy` creates a proxy that gives the same `queryOptions` and `mutationOptions` factories without React context. It is handy in a single page app with one shared client, and in server code that prefetches data. You pass it the tRPC client and the `QueryClient`.

```ts
import { createTRPCOptionsProxy } from "@trpc/tanstack-react-query";

export const trpc = createTRPCOptionsProxy({
  client: trpcClient,
  queryClient,
});

// later, anywhere
useQuery(trpc.user.byId.queryOptions({ id: "1" }));
```

## 48: What is the classic @trpc/react-query integration?

It is the older React integration that exposes hooks such as `trpc.user.byId.useQuery()` and `trpc.useUtils()`. The TanStack Query integration replaces it. Code that uses the classic hooks still works in v11, but new projects should use `@trpc/tanstack-react-query`.

## 49: How do you invalidate cached queries after a mutation?

Use TanStack's `queryClient.invalidateQueries()` with a filter from the tRPC proxy. `pathFilter()` matches every query under a router, and `queryFilter()` matches a single procedure and its input.

```tsx
const queryClient = useQueryClient();
const trpc = useTRPC();

const createPost = useMutation(
  trpc.post.create.mutationOptions({
    onSuccess: () => queryClient.invalidateQueries(trpc.post.pathFilter()),
  }),
);
```

## 50: What happens to the types when you change a procedure's input on the server?

The client types are derived from the server's `AppRouter` type, so every call site that passes the old input shape stops compiling. This lets the TypeScript compiler find every caller of a changed procedure. Runtime validation still runs on the server, so a bad value sent from outside the typed client is rejected with `BAD_REQUEST`.

# Moderate Questions (51-100)

## 51: How do you create the context per request in the standalone adapter?

Pass a `createContext` function to `createHTTPServer`. The function receives the Node.js request and response objects, and it runs once for each HTTP request. Keep it cheap, because every request waits for it.

```ts
createHTTPServer({
  router: appRouter,
  createContext: ({ req, res }) => ({
    user: null as null | { id: string },
    ip: req.socket.remoteAddress,
  }),
}).listen(3000);
```

## 52: How do you read headers and cookies in the context?

In the fetch adapter, the context factory gets the `Request`, so you read headers with `req.headers.get()`. Parse cookies with a small helper or a library. In Express and the standalone adapter, the request is a Node.js `IncomingMessage`, so you read `req.headers.cookie` instead.

```ts
export async function createContext({ req }: { req: Request }) {
  const cookie = req.headers.get("cookie") ?? "";
  const sessionId = parseCookie(cookie).session;
  const user = sessionId ? await sessions.get(sessionId) : null;
  return { user };
}
```

## 53: How do you authenticate a user in the context?

Verify the credential once inside `createContext`, then store the user, or `null`, on the context. Procedures should read the result instead of checking the token again. Keep the check in the context and enforce access rules in middleware, so public endpoints still work when no user is present.

## 54: How do you extend the context in a middleware?

Call `next({ ctx: { ... } })` to add or replace properties for the rest of the chain. TypeScript narrows the type, so after an authentication middleware `ctx.user` is no longer nullable.

```ts
const isAuthed = t.middleware(({ ctx, next }) => {
  if (!ctx.user) throw new TRPCError({ code: "UNAUTHORIZED" });
  return next({ ctx: { user: ctx.user } }); // user is now non-null
});
```

## 55: How do you build a role-based procedure on top of a protected procedure?

Chain a second middleware onto the protected procedure. The second middleware reads the user that the first one narrowed, checks the role, and throws `FORBIDDEN` if the check fails.

```ts
const isAdmin = t.middleware(({ ctx, next }) => {
  if (ctx.user.role !== "admin") throw new TRPCError({ code: "FORBIDDEN" });
  return next();
});

export const adminProcedure = protectedProcedure.use(isAdmin);
```

## 56: How do you reuse procedure builders?

Create a base procedure once and export it, then build each endpoint from it. Because `.use()` returns a new procedure builder, the base is never changed, so one base can serve many variants.

```ts
export const publicProcedure = t.procedure;
export const protectedProcedure = t.procedure.use(isAuthed);
export const adminProcedure = protectedProcedure.use(isAdmin);
```

## 57: Should middleware check the procedure's input?

Input validators belong to each procedure, so a shared middleware usually should not depend on one procedure's input shape. Keep input validation in `.input()`, and put checks that need the parsed input, such as ownership of a specific resource, in the resolver or a helper it calls. Middleware is best for checks that apply to many endpoints, such as authentication, roles and logging.

## 58: How do you format errors with errorFormatter?

Pass an `errorFormatter` to `initTRPC.create()`. It receives the default `shape` and the original `error`, and it returns the shape that the client receives. Use it to add fields such as Zod issues, and to remove internal details.

```ts
import { ZodError } from "zod";

const t = initTRPC.create({
  errorFormatter({ shape, error }) {
    return {
      ...shape,
      data: {
        ...shape.data,
        zodError:
          error.cause instanceof ZodError ? error.cause.flatten() : null,
      },
    };
  },
});
```

## 59: How do you hide internal error details in production?

Only send a message to the client for errors you raised on purpose. Unexpected errors should become `INTERNAL_SERVER_ERROR` with a generic message, and the stack trace should stay in the server log. You can do this in the error formatter by checking `error.code` and `process.env.NODE_ENV`.

## 60: How does the client know which procedure failed in a batch?

Each procedure in a batch has its own result inside the batched response. If one call throws, only its promise rejects, and the other calls in the same batch still resolve. This is why error handling belongs next to each call, not around the whole batch.

## 61: What does maxURLLength do on httpBatchLink?

`maxURLLength` sets the longest URL that a batched GET request may use. When the combined query string would be longer, the link splits the batch into more requests. Set it when a proxy or CDN rejects long URLs, and keep it below the limit of the server.

## 62: When do you use httpBatchStreamLink?

`httpBatchStreamLink` sends the same batched request, but the server streams each result as soon as it is ready instead of waiting for all of them. Use it when a page calls one slow procedure and several fast ones, so the fast results appear sooner. Check that your hosting platform does not buffer streamed responses.

## 63: What is httpSubscriptionLink for?

`httpSubscriptionLink` opens a server-sent events (SSE) connection for subscription procedures. It is a one-way stream from server to client, which works over plain HTTP and passes through most proxies. Queries and mutations still use a batch link.

## 64: How do you send subscriptions and normal calls through different links?

Use `splitLink`. It takes a `condition` function that receives each operation and chooses between two links. The subscription link handles subscriptions, and the batch link handles everything else.

```ts
import {
  createTRPCClient,
  httpBatchLink,
  httpSubscriptionLink,
  splitLink,
} from "@trpc/client";

const trpcClient = createTRPCClient({
  router: routerType<AppRouter>(),
  links: [
    splitLink({
      condition: (op) => op.type === "subscription",
      true: httpSubscriptionLink({ url: "/api/trpc" }),
      false: httpBatchLink({ url: "/api/trpc" }),
    }),
  ],
});
```

## 65: What does loggerLink do?

`loggerLink` prints each request and response to the console, including the path, the duration, and the result or error. It is useful during development, and it can be placed before other links in the array. Disable it or filter it in production, because it logs input values.

```ts
import { loggerLink, httpBatchLink } from "@trpc/client";

links: [
  loggerLink({
    enabled: (op) =>
      process.env.NODE_ENV === "development" || op.direction === "down",
  }),
  httpBatchLink({ url: "/api/trpc" }),
];
```

## 66: How do you send headers with each request?

Pass a `headers` option to the HTTP link. It can be an object or a function that returns headers, and the function form runs on every request, so it picks up the latest token.

```ts
httpBatchLink({
  url: "/api/trpc",
  headers() {
    return { authorization: `Bearer ${getToken()}` };
  },
});
```

## 67: How do you use a custom fetch with the HTTP links?

Pass a `fetch` option to the link. Use this to add credentials, set a timeout, or use a runtime's fetch implementation in tests. The function must have the same signature as the global `fetch`.

```ts
httpBatchLink({
  url: "/api/trpc",
  fetch(input, init) {
    return fetch(input, { ...init, credentials: "include" });
  },
});
```

## 68: How do you send cookies to a tRPC API on another origin?

Use `credentials: 'include'` in the custom fetch, and make sure the server returns `Access-Control-Allow-Credentials: true` and a specific origin instead of `*`. The cookie must also have the right `SameSite` and `Secure` settings for the cross origin request.

## 69: How do you return a Date from a procedure with superjson?

Return the `Date` as is. superjson serializes it on the server and rebuilds the `Date` on the client, so the type stays `Date` on both sides and no manual conversion is needed.

```ts
const getEvent = t.procedure.query(() => ({
  id: "1",
  startsAt: new Date("2026-12-24T10:00:00Z"),
}));
// on the client, data.startsAt is a Date
```

## 70: Do you have to use the same transformer on the client and server?

Yes. If the server uses superjson and the client does not, the client receives a plain object where a `Date` should be, and the types lie about that. Keep the transformer setup in one shared file that both the server and the client import, so the two cannot drift.

## 71: How do you do an optimistic update with a tRPC mutation?

Use the `onMutate` hook of `mutationOptions`. Cancel in-flight queries, save the previous value, write the new value into the cache, and roll back in `onError`. Invalidate the query in `onSettled` so the cache matches the server.

```tsx
const trpc = useTRPC();
const queryClient = useQueryClient();
const key = trpc.todo.list.queryKey();

const toggle = useMutation(
  trpc.todo.toggle.mutationOptions({
    onMutate: async (vars) => {
      await queryClient.cancelQueries({ queryKey: key });
      const prev = queryClient.getQueryData(key);
      queryClient.setQueryData(key, (old) =>
        old?.map((t) => (t.id === vars.id ? { ...t, done: !t.done } : t)),
      );
      return { prev };
    },
    onError: (_err, _vars, ctx) => queryClient.setQueryData(key, ctx?.prev),
    onSettled: () => queryClient.invalidateQueries({ queryKey: key }),
  }),
);
```

## 72: How do you invalidate every query for one router?

Use `pathFilter()` on the router's proxy with `invalidateQueries`. This refreshes every query under that router, such as all `post.*` queries after a post is saved. Use `queryFilter()` on a single procedure when only one query needs a refresh.

```ts
queryClient.invalidateQueries(trpc.post.pathFilter());
queryClient.invalidateQueries(trpc.post.byId.queryFilter());
```

## 73: How do you use an infinite query with a cursor?

Define the procedure with a `cursor` input and return a `nextCursor`. On the client, call `infiniteQueryOptions` from the proxy and provide `getNextPageParam` from the response.

```ts
// server
export const feed = t.procedure
  .input(z.object({ cursor: z.string().nullish() }))
  .query(async ({ input }) => {
    // loadPosts is an app helper that returns up to 20 posts after the cursor
    const items = await loadPosts({ after: input.cursor ?? null, limit: 20 });
    return { items, nextCursor: items.at(-1)?.id ?? null };
  });
```

```tsx
// client
const feed = useInfiniteQuery(
  trpc.feed.infiniteQueryOptions(
    {},
    { getNextPageParam: (page) => page.nextCursor },
  ),
);
```

## 74: How do you make a query depend on another value?

Use the `enabled` option of TanStack's `useQuery`. Pass the input you have, and set `enabled` to `false` until the value exists, so the procedure is not called with an empty input.

```tsx
const { data } = useQuery({
  ...trpc.user.byId.queryOptions({ id: userId ?? "" }),
  enabled: Boolean(userId),
});
```

## 75: How do you prefetch data on the server in Next.js?

Create a `QueryClient` on the server for each request, call `prefetchQuery` with the procedure's options, then pass the cache to the browser with `dehydrate` and `HydrationBoundary` from TanStack Query. The page renders with data already in the cache.

```tsx
// app/posts/page.tsx
import {
  dehydrate,
  HydrationBoundary,
  QueryClient,
} from "@tanstack/react-query";

export default async function Page() {
  const queryClient = new QueryClient();
  await queryClient.prefetchQuery(trpc.post.list.queryOptions());

  return (
    <HydrationBoundary state={dehydrate(queryClient)}>
      <PostList />
    </HydrationBoundary>
  );
}
```

## 76: How do you upload a file with tRPC?

tRPC sends JSON, so it does not stream binary bodies by itself. The usual options are to send the file as base64 inside the input for small files, or to upload the file to object storage with a presigned URL and send only the key through tRPC. For large files, a normal REST route with `FormData` is simpler.

## 77: How do you send FormData to a tRPC mutation?

A tRPC mutation expects JSON input, so a `FormData` object does not fit the procedure input directly. Convert the form fields to a plain object on the client, and validate that object on the server with Zod. For file parts, use the presigned URL approach from the previous question.

## 78: How do you call tRPC procedures from a Next.js server component?

Create a server-side caller with `createCallerFactory` and call the procedures directly, without HTTP. Build the caller from the same context you use in route handlers, passing the request's user or session.

```tsx
// app/dashboard/page.tsx
import { t } from "@/server/trpc";
import { appRouter } from "@/server/routers";
import { createContext } from "@/server/context";

const createCaller = t.createCallerFactory(appRouter);

export default async function Dashboard() {
  const caller = createCaller(await createContext());
  const stats = await caller.stats.summary();
  return <pre>{JSON.stringify(stats)}</pre>;
}
```

## 79: Where should a caller get its context in a server component?

Build the context from the same helpers the HTTP handler uses, such as reading cookies from `next/headers`. Sharing the function keeps authentication identical for both paths. A caller created with a hand-written context can skip checks that the HTTP path enforces, so avoid that.

## 80: How do you test procedures with a caller?

Create a caller with a test context, then call procedures and assert on the results. Tests run quickly because there is no HTTP server, and they check the same validation and middleware as production.

```ts
import { describe, it, expect } from "vitest";

const caller = t.createCallerFactory(appRouter)({
  db: testDb,
  user: { id: "u1", role: "admin" },
});

describe("post.create", () => {
  it("stores a post", async () => {
    const post = await caller.post.create({ title: "Hi", body: "x" });
    expect(post.title).toBe("Hi");
  });
});
```

## 81: How do you mock the database in a tRPC test?

Pass a fake or in-memory database through the context, the same way production passes the real client. This keeps the procedure code unchanged. Avoid mocking the tRPC functions themselves, because that skips the validation and middleware you want to test.

## 82: How do you test an unauthorized call?

Create a caller with `user: null` and call a protected procedure. Expect the promise to reject with a `TRPCError` whose code is `UNAUTHORIZED`. This checks the middleware without needing a real session.

```ts
await expect(
  anonCaller.post.create({ title: "x", body: "y" }),
).rejects.toMatchObject({ code: "UNAUTHORIZED" });
```

## 83: How do you share one router across a monorepo?

Put the routers in a package, such as `packages/api`, and export `AppRouter` from its entry file. The backend app and the frontend app both depend on the package. The frontend imports only the type, so the server code stays out of the browser bundle.

```json
// apps/web/package.json
{ "dependencies": { "@acme/api": "workspace:*" } }
```

## 84: How do you organize routers in a larger app?

Group routers by feature, such as `user`, `post` and `billing`, each in its own file. Export one router per feature, and combine them in a root router file. This keeps each feature small, and the client path mirrors the folder structure.

```ts
// server/routers/index.ts
export const appRouter = t.router({
  user: userRouter,
  post: postRouter,
  billing: billingRouter,
});
```

## 85: How do you set up a WebSocket server for subscriptions?

Create a `WebSocketServer` from the `ws` package and pass it to `applyWSSHandler` from `@trpc/server/adapters/ws`. The client then uses `wsLink` with `createWSClient` from `@trpc/client`.

```ts
import { WebSocketServer } from "ws";
import { applyWSSHandler } from "@trpc/server/adapters/ws";

const wss = new WebSocketServer({ port: 3001 });
applyWSSHandler({ wss, router: appRouter, createContext });
```

```ts
import { createWSClient, wsLink } from "@trpc/client";

const wsClient = createWSClient({ url: "ws://localhost:3001" });
const link = wsLink({ client: wsClient });
```

## 86: What is the difference between SSE and WebSockets for subscriptions?

Server-sent events (SSE) are one-way, use plain HTTP, and reconnect on their own. WebSockets are two-way and need an upgrade handshake, so they often need special proxy setup. For tRPC subscriptions where the client only listens, `httpSubscriptionLink` over SSE is the simpler default, and WebSockets fit when the connection also carries client messages.

## 87: What does tracked() do?

`tracked()` attaches an ID to each value a subscription yields. If the connection drops, the client reconnects and sends the last ID it received, so the server can resume from that point instead of resending everything. The procedure reads the ID from its input.

```ts
import { tracked } from "@trpc/server";

const onMessage = t.procedure
  .input(z.object({ roomId: z.string(), lastEventId: z.string().nullish() }))
  .subscription(async function* ({ input }) {
    for (const msg of await loadMessagesAfter(
      input.roomId,
      input.lastEventId,
    )) {
      yield tracked(msg.id, msg);
    }
  });
```

## 88: How does the client reconnect a subscription?

The subscription link reconnects after a network error and retries the subscription. When the procedure uses `tracked()`, the client sends the last tracked ID so the server can resume. Without `tracked()`, the client receives only new values after reconnecting, so messages sent during the gap are lost.

## 89: How does tRPC map error codes to HTTP status codes?

Each `TRPCError` code maps to a standard HTTP status. For example, `BAD_REQUEST` returns 400, `UNAUTHORIZED` returns 401, `FORBIDDEN` returns 403, `NOT_FOUND` returns 404, and `INTERNAL_SERVER_ERROR` returns 500. Clients should read the `code` in the body, because some errors share a status.

## 90: How do you add timing or request logging with middleware?

Write a middleware that records the start time, awaits `next()`, and logs the path, type and duration. Put it on the base procedure so every endpoint gets it. Log errors from the result as well, since `next()` returns a result object with an error field rather than throwing.

## 91: How do you use the onError option in the adapters?

Adapters accept an `onError` callback that runs when a procedure throws. It receives the error, the path and the request context, and it is the right place to send errors to a monitoring tool. Keep it fast, because it runs in the request path.

```ts
createHTTPServer({
  router: appRouter,
  createContext,
  onError({ error, path }) {
    console.error(`tRPC error on ${path}:`, error);
  },
}).listen(3000);
```

## 92: How do you handle CORS with the fetch adapter?

The fetch adapter returns a `Response`, so CORS headers are your responsibility. Add `Access-Control-Allow-Origin`, the allowed methods and headers, and handle `OPTIONS` preflight requests in the route handler. Your framework's CORS middleware is usually the simpler option when it exists.

## 93: How do you use the Next.js Pages Router with tRPC?

Use `createNextApiHandler` from `@trpc/server/adapters/next`. Export it as the default handler of a file in `pages/api/trpc/[trpc].ts`. The Pages Router handler receives Node.js request and response objects, so the context function reads them from there.

```ts
// pages/api/trpc/[trpc].ts
import { createNextApiHandler } from "@trpc/server/adapters/next";
import { appRouter } from "@/server/routers";

export default createNextApiHandler({
  router: appRouter,
  createContext: ({ req }) => ({ user: getUserFromRequest(req) }),
});
```

## 94: How do you use fetchRequestHandler with responseMeta?

`responseMeta` lets a procedure or middleware change the HTTP response, for example to set a `Cache-Control` header or a cookie. Pass a `responseMeta` function to the adapter that returns headers and a status for the response. Use it sparingly, since the values are shared by every procedure in the batch.

```ts
fetchRequestHandler({
  endpoint: "/api/trpc",
  req,
  router: appRouter,
  createContext: () => createContext({ req }),
  responseMeta() {
    return { headers: new Headers({ "cache-control": "private, max-age=0" }) };
  },
});
```

## 95: How do you use z.coerce for query string values?

Query string values arrive as strings, so a `z.number()` input rejects `"5"`. Use `z.coerce.number()` to convert the value before validation. Coerce only fields that really come from the URL, because coercion also turns an empty string into `0` for numbers.

```ts
const list = t.procedure
  .input(z.object({ page: z.coerce.number().int().min(1).default(1) }))
  .query(({ input }) => loadPage(input.page));
```

## 96: How do you refine an input schema with cross field rules?

Use `.refine()` on the Zod object, or `.superRefine()` when you need to add issues to specific fields. Keep the rule in the input schema so both the server and the typed client see the same contract.

```ts
const range = z
  .object({ from: z.date(), to: z.date() })
  .refine((v) => v.from <= v.to, {
    message: "from must be before to",
    path: ["to"],
  });
```

## 97: How do you share validation schemas with a React form?

Put the Zod schema in a shared package and import it in both the procedure and the form. The form library, such as React Hook Form, validates with the same schema, so the client and the server reject the same input. The procedure still validates, because a client can be bypassed.

## 98: How do you return a paginated list with a cursor?

Accept an optional `cursor` and a `limit` in the input, fetch one extra row, and return that extra row's ID as `nextCursor`. The client sends the cursor back to get the next page. Cursor pagination stays fast on large tables, where offset pagination slows down.

## 99: How do you handle HTTP caching for queries?

Queries are sent as GET requests, so a CDN or browser can cache them when the response has a `Cache-Control` header. Set it in `responseMeta` for public data, and use `private` for per user data. Mutations are POST requests and are not cached by default.

## 100: How does TanStack Query caching interact with tRPC queries?

TanStack Query caches each query by its key, which the tRPC integration builds from the path and input. `staleTime` controls how long data counts as fresh, and `gcTime` controls how long unused data stays in memory. The server does not know about these settings, so the client decides how often to refetch.

# Advanced Questions (101-150)

## 101: How does a procedure call run through the middleware chain?

When a request arrives, tRPC resolves the procedure, then runs its middleware in the order they were added. Each middleware calls `next()` to pass control to the next one, and the resolver runs at the end of the chain. The result travels back up the chain, so each middleware can inspect or change it on the way out.

## 102: How does tRPC infer the client types from the server?

The client type is built from the type of the root router, which records each procedure's input and output types. Because `AppRouter` is a `typeof` value, the types are computed at compile time with no runtime code. The client maps the nested router shape to nested properties and attaches the right input and output to each one.

## 103: Why does tRPC avoid code generation?

Code generation adds a build step and a generated file that can go stale. tRPC uses TypeScript's own type system, so the types are always derived from the current source. The trade-off is that the server and client must both be TypeScript and must be able to see the same type, which works best in a monorepo.

## 104: How does httpBatchStreamLink differ from httpBatchLink internally?

`httpBatchLink` waits for every batched response before it resolves any promise. `httpBatchStreamLink` reads a streamed response and resolves each promise when its part arrives. The request and the batching are the same, but the server writes results incrementally, so the client can update the UI sooner.

## 105: What does backpressure mean for subscriptions?

Backpressure is the case where the server produces values faster than the client consumes them. An async generator naturally waits for the consumer, because the next `yield` runs only when the previous value is taken. Be careful when you push values into a buffer or an event emitter outside the generator, since an unbounded buffer grows without limit.

## 106: How do you cancel an in-flight query?

TanStack Query passes an `AbortSignal` into the query function when a query is cancelled or unmounted, and the tRPC integration forwards it to the link. On the server, the procedure receives a `signal` in its options. Pass that signal to database calls and `fetch` so the work stops when the client goes away.

```ts
.query(async ({ input, signal }) => {
  const res = await fetch(`https://api.example.com/items/${input.id}`, { signal });
  return res.json();
});
```

## 107: How do you implement a resumable subscription?

Attach an ID to each yielded value with `tracked()`, and store that ID on the client. When the subscription reconnects, send the last ID in the input, and have the server replay the values that came after it. The server must keep the messages in a store that can be read by ID, such as a database table or a log, because an in memory emitter cannot replay past events.

## 108: How do you scale subscriptions across several server instances?

A plain `EventEmitter` only reaches subscribers connected to the same process. To fan out to every instance, publish events to a shared broker such as Redis pub/sub or NATS, and have each instance subscribe to the broker and forward the events to its own subscribers. The procedure then listens to the broker instead of a local emitter.

## 109: How do you use Redis pub/sub with a tRPC subscription?

Create a dedicated subscriber connection, because a Redis client in subscribe mode cannot run other commands. Inside the subscription, subscribe to a channel, yield each message, and unsubscribe when the `signal` aborts.

```ts
import { createClient } from "redis";

const sub = createClient({ url: process.env.REDIS_URL });
await sub.connect();

export const liveRouter = t.router({
  onRoom: t.procedure
    .input(z.object({ roomId: z.string() }))
    .subscription(async function* ({ input, signal }) {
      const queue: string[] = [];
      let wake: (() => void) | null = null;
      const listener = (msg: string) => {
        queue.push(msg);
        wake?.();
      };
      await sub.subscribe(`room:${input.roomId}`, listener);
      try {
        while (!signal?.aborted) {
          if (queue.length === 0) await new Promise<void>((r) => (wake = r));
          while (queue.length) yield JSON.parse(queue.shift()!);
        }
      } finally {
        await sub.unsubscribe(`room:${input.roomId}`, listener);
      }
    }),
});
```

## 110: How do you add rate limiting to procedures?

Write a middleware that counts requests per key, such as the user ID or the IP address, and throws `TOO_MANY_REQUESTS` when the limit is reached. Store the counters in a shared store such as Redis so every server instance uses the same count. Apply it to expensive or sensitive procedures, such as login and password reset, rather than everything.

## 111: Are tRPC mutations protected against CSRF?

Mutations use POST requests with a JSON body, and the server parses that body as JSON only when the content type is correct. A cross site form cannot send `application/json` without a CORS preflight, so the usual attacks are blocked. If you use cookies, still set `SameSite` on the session cookie, and avoid allowing any origin with credentials.

## 112: What security problems are common in tRPC APIs?

The most common problems are missing authorization checks, where a procedure is public by mistake, and insecure direct object references, where a user can read another user's record by changing an ID. Other issues include returning internal fields such as password hashes, trusting client-supplied roles, and leaking stack traces in error messages. Use a protected base procedure by default, and check ownership in each resolver.

## 113: How do you prevent insecure direct object references?

Never trust an ID from the input alone. Load the resource with a query that also filters by the current user, such as `where: { id, ownerId: ctx.user.id }`, and throw `NOT_FOUND` when nothing matches. Returning `NOT_FOUND` instead of `FORBIDDEN` avoids confirming that the record exists.

```ts
const getNote = protectedProcedure
  .input(z.object({ id: z.string() }))
  .query(async ({ ctx, input }) => {
    const note = await db.note.findFirst({
      where: { id: input.id, ownerId: ctx.user.id },
    });
    if (!note) throw new TRPCError({ code: "NOT_FOUND" });
    return note;
  });
```

## 114: How do you avoid leaking fields with output validation?

Add `.output()` with a schema that lists only the fields the client may see. Zod strips unknown keys, so a password hash or internal flag returned by the database query never reaches the response. This is a safety net, not a replacement for selecting the right columns in the query.

## 115: How do you version a tRPC API?

Because the client and server share types, versioning is usually done by deploying the client and server together. For public or third party clients that cannot update at the same time, mount a second router under a new path, such as `/trpc/v2`, and keep the old one until the clients have moved. Adding optional fields and new procedures is safe, while removing or renaming fields is a breaking change.

## 116: How do you handle breaking changes when older clients are still running?

Make the server accept both the old and the new input shape for a transition period, using a union schema or a default for the new field. Log which clients still send the old shape, and remove the old branch after usage drops to zero. This works better than a version number when the clients are mobile apps that update slowly.

## 117: How do you keep the client bundle small?

Import only the `AppRouter` type with `import type`, so the server code is erased at build time. Avoid importing runtime values from the server package into client components, since that pulls in database clients and other server dependencies. Check the bundle with your bundler's analysis tool after adding a new import.

## 118: When does batching hurt performance?

Batching combines calls into one request, so one slow procedure can delay the whole batch when a non batched response would have been faster. Very large batches can also exceed URL length limits on GET requests. In those cases, use `maxURLLength`, split the page's calls into groups, or use the streaming link so fast results arrive first.

## 119: How do you avoid N+1 queries inside procedures?

When a list procedure loads related records one by one, the database receives many small queries. Load the related records in one query, with an `IN` clause or an ORM include, or use a batching helper such as DataLoader inside the request. The batching happens inside one request, so it does not depend on the client's batching.

## 120: How do you measure procedure latency?

Add a timing middleware on the base procedure. It records the time before and after `next()` and sends the duration to a metrics system such as OpenTelemetry or a log pipeline, tagged with the procedure path. Track percentiles, not averages, since a few slow calls hide behind a good mean.

## 121: How do GET queries help with caching at the edge?

A query sent as GET can be cached by a CDN when the response has public `Cache-Control` headers and the URL is the same for the same input. Because the input is part of the URL, different inputs get different cache entries. Mutations are POST requests and bypass these caches, so invalidation after a write has to happen at the origin or in the client.

## 122: What is the difference between server caching and client caching in tRPC?

Client caching is handled by TanStack Query, which keeps the results in memory and decides when to refetch. Server caching happens in the procedure or in a shared store such as Redis, and it reduces database load for every client. The two work together: the server cache limits database work, and `staleTime` limits how often each browser asks the server.

## 123: How do you cache a procedure's result on the server?

Wrap the expensive call in a cache lookup keyed by the procedure name and input, and store the result with a time to live. Use a shared store for multiple instances, and include the user ID in the key for per user data. Invalidate the key when a mutation changes the underlying data.

## 124: How do server components and tRPC work together?

A server component can call the procedures through a caller, so the data is fetched during rendering without HTTP. Client components still use the React hooks, so the data needs to be handed to them. The usual pattern is to prefetch into a `QueryClient` on the server, then wrap the client component in a `HydrationBoundary` so the hook reads the cached value.

## 125: What can and cannot run in a server component with tRPC?

A server component can create a caller and call procedures, and it can read the request's cookies from `next/headers`. It cannot use React hooks such as `useTRPC` or `useQuery`, and it cannot hold state or respond to user events. Client components need the `TRPCProvider` and the TanStack `QueryClientProvider`, which must be in a client component file.

## 126: How does superjson handle values that JSON cannot represent?

superjson adds a small metadata object next to the JSON value that records the original type, such as `Date`, `Map`, `Set`, `BigInt`, `undefined` or `RegExp`. The receiving side uses that metadata to rebuild the value. This keeps the wire format readable, and plain JSON values stay unchanged.

## 127: How do you write a custom transformer?

A transformer is an object with `serialize` and `deserialize` functions. Serialize turns a value into a JSON safe form, and deserialize turns it back. Both sides must use the same pair, so put it in a shared module.

```ts
const money = {
  serialize: (v: { cents: number }) => v.cents,
  deserialize: (cents: number) => ({ cents }),
};

const t = initTRPC.create({ transformer: { input: money, output: money } });
```

## 128: Why does a transformer apply to input and output separately?

Input and output travel in opposite directions, and some transformers only make sense in one direction. Splitting them into `input` and `output` lets the server deserialize requests and serialize responses with different rules. The client mirrors this by using the same pair in reverse.

## 129: How do you compare tRPC with GraphQL?

GraphQL has a schema language, a query language, and a single endpoint that lets the client choose fields. tRPC has no separate schema language, and each procedure returns a fixed shape. GraphQL fits public APIs with many client types, while tRPC fits a TypeScript app where the team owns both sides and wants the least setup.

## 130: How do you compare tRPC with REST?

REST is language neutral, uses standard HTTP caching and tooling, and works with any client. tRPC is TypeScript only, uses its own URL and batching format, and gives end to end types without a schema file. Choose REST for public or cross language APIs, and tRPC for internal APIs inside a TypeScript codebase.

## 131: How do you compare tRPC with OpenAPI and generated SDKs?

OpenAPI describes an API in a spec file that tools use to generate clients in many languages and create docs. tRPC keeps the contract in TypeScript code, so there is no spec to maintain, but the clients must be TypeScript. OpenAPI wins when external developers consume the API, and tRPC wins on developer speed inside one codebase.

## 132: How does tRPC compare with oRPC?

oRPC is another TypeScript RPC library that also aims for end to end types. Compare the two on the features you need, such as OpenAPI output, the adapters you run on, and the React data layer, and check each project's current docs before choosing. tRPC has the larger ecosystem and a tight integration with TanStack Query.

## 133: When is tRPC a poor fit?

tRPC is a poor fit when clients are not TypeScript, when many third parties need a stable public API, or when you need HTTP caching semantics that REST gives for free across a CDN. It also fits less well for APIs that need a generic query language. In those cases a REST or GraphQL API is the better default.

## 134: How do you organize a monorepo that uses tRPC?

Create a shared package for the routers and the `AppRouter` type, and depend on it from the backend and the frontend. Keep the context factory in the backend and the React setup in the frontend, so the shared package stays free of server and browser specific code. TypeScript project references or the workspace setup of your package manager keep the type checks fast.

## 135: How do you test a subscription?

Create a caller and iterate the async generator directly, or run a real server and connect a client. With a caller, the subscription returns an async iterable, so `for await` reads the values and a `break` or an aborted signal ends the test. Emit a value from the event source in the test and check that the iterator yields it.

## 136: How do you run integration tests against a real HTTP server?

Start the standalone server on port `0`, read the port from the server's address, and point a real client at it. This checks the adapter, the batching and the serialization in addition to the procedures. Close the server in the test teardown so the port is released.

## 137: How do you map Zod validation errors to form fields?

The error formatter can add the Zod issues to the error shape, keyed by the field path. On the client, read those issues from `error.data` and show each message next to its field. Keep the message text on the server so it stays consistent across clients.

## 138: How do you preserve the cause of an error without leaking it?

Pass the original error as `cause` when you create a `TRPCError`, so server logs keep the full chain. The error formatter decides what the client sees, so omit the `cause` and stack trace from the shape in production. Log the cause in `onError` or a logging middleware.

```ts
throw new TRPCError({
  code: "INTERNAL_SERVER_ERROR",
  message: "Could not save the order",
  cause: err,
});
```

## 139: How do you detect a tRPC error on the client?

Use `instanceof TRPCClientError` from `@trpc/client`. Then read `error.data?.code` to decide what to show. Check the code, not the message text, since messages can change between releases.

## 140: How do you infer the input and output of a single procedure?

Use `inferProcedureInput` and `inferProcedureOutput` from `@trpc/server`. They take a procedure type and return its input and output, so a helper can be typed without repeating the schema.

```ts
import type { inferProcedureInput, inferProcedureOutput } from "@trpc/server";

type CreatePostInput = inferProcedureInput<typeof appRouter.post.create>;
type Post = inferProcedureOutput<typeof appRouter.post.create>;
```

## 141: Why can a large router make TypeScript slow?

The root router type includes every procedure's input and output, so a very large router with complex Zod schemas makes the compiler do more work. The editor may slow down, and in rare cases the compiler reports a depth limit. Split large schemas into named constants, split routers into feature files, and avoid unnecessary generic wrapping.

## 142: How do middlewares pass data to the resolver?

Each middleware can call `next({ ctx: { ... } })` to add properties to the context for the rest of the chain. The resolver receives the final context, with every addition typed. Use this for data that many procedures need, such as the loaded user or a tenant record.

## 143: Can a middleware stop the chain early?

Yes. A middleware can return an error by throwing a `TRPCError`, and the chain stops there without running the resolver. It can also return early with a result when it has the answer from a cache, without calling `next()`. Be careful with early returns, because the resolver and the logging middleware after it are skipped.

## 144: How do you write a custom adapter?

An adapter takes a request, finds the procedure path and input, calls the router with a caller or the internal handler, and writes the result back to the response. Most teams do not need this, because the standalone, Express, Fastify, Next.js and fetch adapters cover common runtimes. Reuse an existing adapter where you can, and copy its structure if you must write one.

## 145: How do you set a cookie from a procedure in the App Router?

Procedures do not get the Next.js response object directly. Use the `responseMeta` option of the fetch adapter to add headers, or call `cookies().set()` from `next/headers` in a Server Action or a route handler that wraps the procedure. Setting cookies from a query is also a smell, because queries should not change state.

## 146: How do you structure a large application with shared middleware?

Create one `initTRPC` instance in a shared file, define the base procedures there, and export them. Feature routers import the base procedures and do not create their own `t` object. This keeps the middleware order consistent and makes the auth rules easy to audit.

## 147: How do you migrate a tRPC v10 app to v11?

Upgrade the packages together, then move the transformer setting so the client links and the server both use it. Replace `@trpc/next` with the adapter for your framework, and move from the classic React hooks to `@trpc/tanstack-react-query` when you are ready. Check the official migration guide, because some option names changed.

## 148: How do you handle network failures and retries?

TanStack Query retries failed queries by default, and you can control that with the `retry` option on each query or in the query client defaults. Mutations are not retried by default because they change data. Only enable mutation retries for operations that are safe to repeat, such as idempotent updates with a key.

## 149: How would you design a real time chat with tRPC?

Use a mutation to send a message, which writes it to the database and publishes an event to a shared broker. Use a subscription for the room, which uses `tracked()` for the message ID and replays missed messages from the database after a reconnect. Authenticate the subscription in the context, check room membership in the procedure, and scale the broker across instances.

## 150: How would you design a multi tenant API with tRPC?

Resolve the tenant in `createContext` from a subdomain, a header or the user's session, and store the tenant ID on the context. Build a protected base procedure that checks both the user and the tenant membership, then scope every database query by the tenant ID. Add tests that call a procedure as a user from another tenant and expect `NOT_FOUND`.
