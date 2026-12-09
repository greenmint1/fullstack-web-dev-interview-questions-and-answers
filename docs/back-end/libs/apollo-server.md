# Apollo Server Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about Apollo Server: 50 easy (1-50), 50 moderate (51-100) and 50 advanced (101-150). The answers target Apollo Server 5, which is the `@apollo/server` package on npm. Where Apollo Server 4 or older code differs, the answer says so.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Apollo Server?](#1-what-is-apollo-server)
- [2: How is Apollo Server different from Apollo Client?](#2-how-is-apollo-server-different-from-apollo-client)
- [3: How do you install Apollo Server 5?](#3-how-do-you-install-apollo-server-5)
- [4: What are typeDefs and resolvers?](#4-what-are-typedefs-and-resolvers)
- [5: How do you start a standalone Apollo Server 5 instance?](#5-how-do-you-start-a-standalone-apollo-server-5-instance)
- [6: What does startStandaloneServer return?](#6-what-does-startstandaloneserver-return)
- [7: What is a resolver?](#7-what-is-a-resolver)
- [8: What arguments does a resolver receive?](#8-what-arguments-does-a-resolver-receive)
- [9: What is the context in Apollo Server?](#9-what-is-the-context-in-apollo-server)
- [10: How do you add the request headers to the context?](#10-how-do-you-add-the-request-headers-to-the-context)
- [11: What is the difference between a Query and a Mutation?](#11-what-is-the-difference-between-a-query-and-a-mutation)
- [12: What is a Subscription?](#12-what-is-a-subscription)
- [13: What are the built-in scalar types in GraphQL?](#13-what-are-the-built-in-scalar-types-in-graphql)
- [14: What does the exclamation mark mean in a schema?](#14-what-does-the-exclamation-mark-mean-in-a-schema)
- [15: How do you define a field with an argument in SDL?](#15-how-do-you-define-a-field-with-an-argument-in-sdl)
- [16: What is Apollo Sandbox?](#16-what-is-apollo-sandbox)
- [17: What is introspection?](#17-what-is-introspection)
- [18: What is the difference between typeDefs with resolvers and the schema option?](#18-what-is-the-difference-between-typedefs-with-resolvers-and-the-schema-option)
- [19: How do you run a query on the server without starting HTTP?](#19-how-do-you-run-a-query-on-the-server-without-starting-http)
- [20: What is the response shape of Apollo Server?](#20-what-is-the-response-shape-of-apollo-server)
- [21: How do you throw an error with extra information?](#21-how-do-you-throw-an-error-with-extra-information)
- [22: What is the default port for the standalone server?](#22-what-is-the-default-port-for-the-standalone-server)
- [23: What is a plugin in Apollo Server?](#23-what-is-a-plugin-in-apollo-server)
- [24: Does Apollo Server support the GraphQL over HTTP GET method?](#24-does-apollo-server-support-the-graphql-over-http-get-method)
- [25: What is a default resolver?](#25-what-is-a-default-resolver)
- [26: What is the purpose of the #graphql comment in a template string?](#26-what-is-the-purpose-of-the-graphql-comment-in-a-template-string)
- [27: How do you add a field to an existing type in another file?](#27-how-do-you-add-a-field-to-an-existing-type-in-another-file)
- [28: What is the Express integration for Apollo Server 5?](#28-what-is-the-express-integration-for-apollo-server-5)
- [29: How do you mount Apollo Server on an Express app?](#29-how-do-you-mount-apollo-server-on-an-express-app)
- [30: Why must you call server.start before using expressMiddleware?](#30-why-must-you-call-serverstart-before-using-expressmiddleware)
- [31: Which HTTP body parser does Apollo Server 5 use?](#31-which-http-body-parser-does-apollo-server-5-use)
- [32: Is the apollo-server-express package still used in v5?](#32-is-the-apollo-server-express-package-still-used-in-v5)
- [33: What does the drain plugin do?](#33-what-does-the-drain-plugin-do)
- [34: How do you set the shutdown grace period in Apollo Server 5?](#34-how-do-you-set-the-shutdown-grace-period-in-apollo-server-5)
- [35: What Node.js version does Apollo Server 5 need?](#35-what-nodejs-version-does-apollo-server-5-need)
- [36: What is the default error status for variable errors in Apollo Server 5?](#36-what-is-the-default-error-status-for-variable-errors-in-apollo-server-5)
- [37: What is the difference between a GraphQL error and an HTTP error?](#37-what-is-the-difference-between-a-graphql-error-and-an-http-error)
- [38: How do you log each incoming operation name?](#38-how-do-you-log-each-incoming-operation-name)
- [39: How do you limit the size of request bodies?](#39-how-do-you-limit-the-size-of-request-bodies)
- [40: How do you set a custom response header?](#40-how-do-you-set-a-custom-response-header)
- [41: What is the difference between a resolver chain and a resolver map?](#41-what-is-the-difference-between-a-resolver-chain-and-a-resolver-map)
- [42: How do you read the name of the field being resolved?](#42-how-do-you-read-the-name-of-the-field-being-resolved)
- [43: What are enums in GraphQL?](#43-what-are-enums-in-graphql)
- [44: What is an input type?](#44-what-is-an-input-type)
- [45: What is the difference between type and input in SDL?](#45-what-is-the-difference-between-type-and-input-in-sdl)
- [46: How do you use an interface?](#46-how-do-you-use-an-interface)
- [47: What is a union type?](#47-what-is-a-union-type)
- [48: How do you run a server with the NODE_ENV variable?](#48-how-do-you-run-a-server-with-the-node_env-variable)
- [49: What happens when a resolver returns a Promise?](#49-what-happens-when-a-resolver-returns-a-promise)
- [50: How do you run Apollo Server with TypeScript types for resolvers?](#50-how-do-you-run-apollo-server-with-typescript-types-for-resolvers)

### Moderate Questions (51-100)

- [51: What is the N+1 problem in GraphQL?](#51-what-is-the-n1-problem-in-graphql)
- [52: How does DataLoader fix the N+1 problem?](#52-how-does-dataloader-fix-the-n1-problem)
- [53: How do you create a DataLoader?](#53-how-do-you-create-a-dataloader)
- [54: Why should you create DataLoaders per request?](#54-why-should-you-create-dataloaders-per-request)
- [55: How do you use a DataLoader in a resolver?](#55-how-do-you-use-a-dataloader-in-a-resolver)
- [56: How do you return a per-key error from a batch function?](#56-how-do-you-return-a-per-key-error-from-a-batch-function)
- [57: How do you change the error messages that clients receive?](#57-how-do-you-change-the-error-messages-that-clients-receive)
- [58: How do you hide stack traces in production?](#58-how-do-you-hide-stack-traces-in-production)
- [59: What are the common error codes in Apollo Server?](#59-what-are-the-common-error-codes-in-apollo-server)
- [60: Where should authentication happen?](#60-where-should-authentication-happen)
- [61: How do you write a helper that requires a logged-in user?](#61-how-do-you-write-a-helper-that-requires-a-logged-in-user)
- [62: How do you check roles in resolvers?](#62-how-do-you-check-roles-in-resolvers)
- [63: What is a schema directive?](#63-what-is-a-schema-directive)
- [64: What does the @cacheControl directive do?](#64-what-does-the-cachecontrol-directive-do)
- [65: How do you set a default maxAge for all fields?](#65-how-do-you-set-a-default-maxage-for-all-fields)
- [66: What does the scope argument of @cacheControl do?](#66-what-does-the-scope-argument-of-cachecontrol-do)
- [67: How is the effective max-age of a response calculated?](#67-how-is-the-effective-max-age-of-a-response-calculated)
- [68: What is the response cache plugin?](#68-what-is-the-response-cache-plugin)
- [69: Why would you use a sessionId with the response cache?](#69-why-would-you-use-a-sessionid-with-the-response-cache)
- [70: What is CSRF prevention in Apollo Server?](#70-what-is-csrf-prevention-in-apollo-server)
- [71: How do you configure CSRF prevention?](#71-how-do-you-configure-csrf-prevention)
- [72: When should you turn off CSRF prevention?](#72-when-should-you-turn-off-csrf-prevention)
- [73: What are persisted queries?](#73-what-are-persisted-queries)
- [74: How do you limit query depth?](#74-how-do-you-limit-query-depth)
- [75: Is query complexity different from depth?](#75-is-query-complexity-different-from-depth)
- [76: How do you turn off introspection?](#76-how-do-you-turn-off-introspection)
- [77: How do you set up CORS with the Express integration?](#77-how-do-you-set-up-cors-with-the-express-integration)
- [78: What is allowBatchedHttpRequests?](#78-what-is-allowbatchedhttprequests)
- [79: What does the executionDidStart hook do?](#79-what-does-the-executiondidstart-hook-do)
- [80: How do you time how long each resolver takes?](#80-how-do-you-time-how-long-each-resolver-takes)
- [81: What does the didEncounterErrors hook do?](#81-what-does-the-didencountererrors-hook-do)
- [82: How do you read an HTTP header inside a plugin?](#82-how-do-you-read-an-http-header-inside-a-plugin)
- [83: How do you set the logger for Apollo Server?](#83-how-do-you-set-the-logger-for-apollo-server)
- [84: How do you test a resolver with a context?](#84-how-do-you-test-a-resolver-with-a-context)
- [85: How do you test the Express route with HTTP?](#85-how-do-you-test-the-express-route-with-http)
- [86: What is the Relay connection pattern?](#86-what-is-the-relay-connection-pattern)
- [87: How do you make cursors for pagination?](#87-how-do-you-make-cursors-for-pagination)
- [88: What is the difference between offset and cursor pagination?](#88-what-is-the-difference-between-offset-and-cursor-pagination)
- [89: How do you handle file uploads with Apollo Server?](#89-how-do-you-handle-file-uploads-with-apollo-server)
- [90: How do you add a Date scalar?](#90-how-do-you-add-a-date-scalar)
- [91: How do you split resolvers across files?](#91-how-do-you-split-resolvers-across-files)
- [92: How do you use the production landing page plugin?](#92-how-do-you-use-the-production-landing-page-plugin)
- [93: How do you make a field optional for clients?](#93-how-do-you-make-a-field-optional-for-clients)
- [94: What happens when a non-null field fails inside a list?](#94-what-happens-when-a-non-null-field-fails-inside-a-list)
- [95: How do you deprecate a field?](#95-how-do-you-deprecate-a-field)
- [96: How do you combine many GraphQL resolvers with shared logic?](#96-how-do-you-combine-many-graphql-resolvers-with-shared-logic)
- [97: Does Apollo Server have a built-in query timeout?](#97-does-apollo-server-have-a-built-in-query-timeout)
- [98: How do you add subscriptions to Apollo Server 5?](#98-how-do-you-add-subscriptions-to-apollo-server-5)
- [99: How do you add a request ID to every log line?](#99-how-do-you-add-a-request-id-to-every-log-line)
- [100: What is a common mistake when using DataLoader in a mutation?](#100-what-is-a-common-mistake-when-using-dataloader-in-a-mutation)

### Advanced Questions (101-150)

- [101: What are the main phases of a GraphQL request in Apollo Server?](#101-what-are-the-main-phases-of-a-graphql-request-in-apollo-server)
- [102: Does Apollo Server cache parsed and validated documents?](#102-does-apollo-server-cache-parsed-and-validated-documents)
- [103: What is the order of plugin hooks?](#103-what-is-the-order-of-plugin-hooks)
- [104: How does HTTP batching change the request lifecycle?](#104-how-does-http-batching-change-the-request-lifecycle)
- [105: How does automatic persisted query (APQ) work?](#105-how-does-automatic-persisted-query-apq-work)
- [106: What is the difference between APQ and a persisted query allowlist?](#106-what-is-the-difference-between-apq-and-a-persisted-query-allowlist)
- [107: How do you set the cache backend for Apollo Server?](#107-how-do-you-set-the-cache-backend-for-apollo-server)
- [108: How do you run Apollo Server on several instances?](#108-how-do-you-run-apollo-server-on-several-instances)
- [109: How do you use Redis for the response cache?](#109-how-do-you-use-redis-for-the-response-cache)
- [110: What is the risk of caching a response that contains private data?](#110-what-is-the-risk-of-caching-a-response-that-contains-private-data)
- [111: What is the purpose of the @key directive in Federation?](#111-what-is-the-purpose-of-the-key-directive-in-federation)
- [112: How does a subgraph resolve an entity reference?](#112-how-does-a-subgraph-resolve-an-entity-reference)
- [113: What is buildSubgraphSchema?](#113-what-is-buildsubgraphschema)
- [114: Why do you need the @link import in a Federation 2 subgraph?](#114-why-do-you-need-the-link-import-in-a-federation-2-subgraph)
- [115: What is the @shareable directive?](#115-what-is-the-shareable-directive)
- [116: What is the difference between @override and @shareable?](#116-what-is-the-difference-between-override-and-shareable)
- [117: What does composition do in Federation?](#117-what-does-composition-do-in-federation)
- [118: What is Apollo Router?](#118-what-is-apollo-router)
- [119: How do you avoid N+1 queries across subgraphs?](#119-how-do-you-avoid-n1-queries-across-subgraphs)
- [120: How do you test a subgraph in isolation?](#120-how-do-you-test-a-subgraph-in-isolation)
- [121: How do you protect a GraphQL API from alias-based abuse?](#121-how-do-you-protect-a-graphql-api-from-alias-based-abuse)
- [122: What is a batching attack, and how do you stop it?](#122-what-is-a-batching-attack-and-how-do-you-stop-it)
- [123: How do you prevent field-level data leaks?](#123-how-do-you-prevent-field-level-data-leaks)
- [124: What can leak through error messages?](#124-what-can-leak-through-error-messages)
- [125: How do you protect the server from large or slow requests?](#125-how-do-you-protect-the-server-from-large-or-slow-requests)
- [126: How do you find N+1 queries in production?](#126-how-do-you-find-n1-queries-in-production)
- [127: How does Apollo Server handle a request that has a parse error?](#127-how-does-apollo-server-handle-a-request-that-has-a-parse-error)
- [128: What is the cost of the response cache plugin when the cache is cold?](#128-what-is-the-cost-of-the-response-cache-plugin-when-the-cache-is-cold)
- [129: How do you invalidate a cache entry after a mutation?](#129-how-do-you-invalidate-a-cache-entry-after-a-mutation)
- [130: What is the difference between the cache control hints and the response cache?](#130-what-is-the-difference-between-the-cache-control-hints-and-the-response-cache)
- [131: How do you decide the maxAge for a field?](#131-how-do-you-decide-the-maxage-for-a-field)
- [132: How do you move from Apollo Server 3 to Apollo Server 5?](#132-how-do-you-move-from-apollo-server-3-to-apollo-server-5)
- [133: What changed in Apollo Server 5 that might break existing clients?](#133-what-changed-in-apollo-server-5-that-might-break-existing-clients)
- [134: What happens when you run Apollo Server behind a proxy that changes the path?](#134-what-happens-when-you-run-apollo-server-behind-a-proxy-that-changes-the-path)
- [135: How do you add OpenTelemetry tracing?](#135-how-do-you-add-opentelemetry-tracing)
- [136: How do you collect usage metrics for operations?](#136-how-do-you-collect-usage-metrics-for-operations)
- [137: What is schema drift, and how do you prevent it?](#137-what-is-schema-drift-and-how-do-you-prevent-it)
- [138: How do you run schema checks in a pull request?](#138-how-do-you-run-schema-checks-in-a-pull-request)
- [139: How do you handle a breaking change in a public schema?](#139-how-do-you-handle-a-breaking-change-in-a-public-schema)
- [140: What is the default behavior when a resolver throws a plain Error?](#140-what-is-the-default-behavior-when-a-resolver-throws-a-plain-error)
- [141: How would you design a GraphQL API for a team of many clients?](#141-how-would-you-design-a-graphql-api-for-a-team-of-many-clients)
- [142: Scenario: a list query is slow after adding a nested field. What do you check?](#142-scenario-a-list-query-is-slow-after-adding-a-nested-field-what-do-you-check)
- [143: Scenario: a mutation succeeds but the next query returns old data. What is the likely cause?](#143-scenario-a-mutation-succeeds-but-the-next-query-returns-old-data-what-is-the-likely-cause)
- [144: Scenario: some users see another user's data after a deploy. What do you investigate first?](#144-scenario-some-users-see-another-users-data-after-a-deploy-what-do-you-investigate-first)
- [145: Scenario: a subgraph returns the wrong type for an entity. How do you debug it?](#145-scenario-a-subgraph-returns-the-wrong-type-for-an-entity-how-do-you-debug-it)
- [146: Scenario: the server uses too much memory under load. What do you check?](#146-scenario-the-server-uses-too-much-memory-under-load-what-do-you-check)
- [147: Scenario: clients report intermittent 400 errors. What do you check?](#147-scenario-clients-report-intermittent-400-errors-what-do-you-check)
- [148: How do you keep a large schema maintainable?](#148-how-do-you-keep-a-large-schema-maintainable)
- [149: When would you choose GraphQL over REST for a backend?](#149-when-would-you-choose-graphql-over-rest-for-a-backend)
- [150: What would you check before you put Apollo Server into production?](#150-what-would-you-check-before-you-put-apollo-server-into-production)

---

# Easy Questions (1-50)

## 1: What is Apollo Server?

Apollo Server is an open-source GraphQL server for Node.js. You give it a GraphQL schema and resolver functions, and it handles incoming GraphQL requests over HTTP. It parses and validates each operation, runs the resolvers, and returns a JSON response. It works with a built-in standalone HTTP server or with frameworks such as Express.

## 2: How is Apollo Server different from Apollo Client?

Apollo Server runs on the backend. It executes GraphQL queries against your schema and resolvers. Apollo Client runs in the browser or a mobile app. It sends queries to a GraphQL server, then caches and manages the results on the client. You can use one without the other, and many teams use both.

## 3: How do you install Apollo Server 5?

Install the server package and the `graphql` library, since Apollo Server uses `graphql` as a peer dependency.

```bash
npm install @apollo/server graphql
```

## 4: What are typeDefs and resolvers?

`typeDefs` is the schema written in GraphQL Schema Definition Language (SDL). `resolvers` is an object that holds the functions that fill in the data for each field.

```javascript
const typeDefs = `#graphql
  type Book {
    title: String!
    author: String
  }

  type Query {
    books: [Book!]!
  }
`;

const resolvers = {
  Query: {
    books: () => [{ title: "The Pragmatic Programmer", author: "Andrew Hunt" }],
  },
};
```

## 5: How do you start a standalone Apollo Server 5 instance?

Create an `ApolloServer` instance with the schema, then pass it to `startStandaloneServer`. The `listen` option sets the port.

```javascript
import { ApolloServer } from "@apollo/server";
import { startStandaloneServer } from "@apollo/server/standalone";

const server = new ApolloServer({ typeDefs, resolvers });

const { url } = await startStandaloneServer(server, {
  listen: { port: 4000 },
});

console.log(`Server ready at ${url}`);
```

## 6: What does startStandaloneServer return?

It returns a promise that resolves to an object with a `url` property. That is the address where the server is listening. The promise resolves after the HTTP server starts accepting requests.

## 7: What is a resolver?

A resolver is a function that returns the value for one field in the schema. When a client asks for a field, Apollo Server calls the matching resolver. If you do not write a resolver for a field, GraphQL uses a default resolver that reads the property with the same name from the parent object.

## 8: What arguments does a resolver receive?

A resolver receives four arguments in this order: `parent`, `args`, `contextValue` and `info`. `parent` is the value returned by the parent field. `args` holds the field arguments from the query. `contextValue` is the shared per-request object. `info` holds details about the query and the schema.

```javascript
const resolvers = {
  Query: {
    book: (parent, args, contextValue, info) => {
      return books.find((b) => b.id === args.id);
    },
  },
};
```

## 9: What is the context in Apollo Server?

The context is an object that is created for each request and passed to every resolver in that request. It is the usual place to put the current user, a database client or a data loader. In Apollo Server 4 and 5, you set it with the `context` option of `startStandaloneServer`, or with the `context` option of the Express middleware.

## 10: How do you add the request headers to the context?

Use the `context` function of `startStandaloneServer`. It receives `req` and `res`, so you can read the headers and return an object.

```javascript
const { url } = await startStandaloneServer(server, {
  listen: { port: 4000 },
  context: async ({ req }) => {
    const token = req.headers.authorization || "";
    return { token };
  },
});
```

## 11: What is the difference between a Query and a Mutation?

A Query reads data and should not change anything on the server. A Mutation changes data, such as creating or updating a record. The GraphQL spec says that the top-level fields of a Mutation run one after another, while the fields of a Query can run in parallel.

## 12: What is a Subscription?

A Subscription is the third root operation type. It lets a client receive updates from the server when data changes. Apollo Server does not handle WebSocket connections on its own in the standalone setup. You need to add a transport such as the `graphql-ws` library and a PubSub system to deliver the events.

## 13: What are the built-in scalar types in GraphQL?

The built-in scalars are `Int`, `Float`, `String`, `Boolean` and `ID`. You can define your own custom scalars, such as `DateTime`, but you also need to give them a parsing and serialization rule in the resolvers.

## 14: What does the exclamation mark mean in a schema?

The exclamation mark makes a field or type non-null. For example, `title: String!` means the field must return a string and cannot return `null`. `[Book!]!` means the list is never `null`, and each item in the list is never `null` either.

## 15: How do you define a field with an argument in SDL?

Put the argument list in parentheses after the field name, with its type.

```javascript
const typeDefs = `#graphql
  type Query {
    book(id: ID!): Book
  }

  type Book {
    id: ID!
    title: String!
  }
`;
```

## 16: What is Apollo Sandbox?

Apollo Sandbox is a web-based GraphQL explorer. Apollo Server shows it on its landing page during development, so you can run queries and browse the schema in the browser. You can change which landing page plugin is used, for example to turn it off in production.

## 17: What is introspection?

Introspection lets a client ask the server about its own schema. Tools such as Apollo Sandbox and GraphQL code generators use it to read the types and fields. Apollo Server leaves introspection on in development. Many teams turn it off in production so that outsiders cannot read the schema.

## 18: What is the difference between typeDefs with resolvers and the schema option?

With `typeDefs` and `resolvers`, Apollo Server builds the executable schema for you. With the `schema` option, you pass in a schema object that you built yourself, for example with `makeExecutableSchema` from `@graphql-tools/schema`, or with `buildSubgraphSchema` for Federation. You cannot use both options in the same constructor call.

## 19: How do you run a query on the server without starting HTTP?

Use `server.executeOperation`. It takes a request object with a `query` and optional `variables`, runs it through the same pipeline as an HTTP request, and returns the result. This is useful in unit tests.

```javascript
const response = await server.executeOperation({
  query: "{ books { title } }",
});

if (response.body.kind === "single") {
  console.log(response.body.singleResult.data);
}
```

## 20: What is the response shape of Apollo Server?

A GraphQL response has a `data` key with the results and an `errors` key when something went wrong. Both can be present at the same time when a field fails but others succeed. Apollo Server sends the response as JSON with HTTP status 200 for most GraphQL errors.

## 21: How do you throw an error with extra information?

Throw a `GraphQLError` from the `graphql` package and put custom data in the `extensions` object. The client receives the message and the extensions.

```javascript
import { GraphQLError } from "graphql";

const resolvers = {
  Query: {
    book: (_, { id }) => {
      const book = books.find((b) => b.id === id);
      if (!book) {
        throw new GraphQLError("Book not found", {
          extensions: { code: "NOT_FOUND" },
        });
      }
      return book;
    },
  },
};
```

## 22: What is the default port for the standalone server?

Apollo Server does not pick a port for you in `startStandaloneServer`. You pass it in the `listen` option, for example `listen: { port: 4000 }`. The examples in the docs commonly use 4000, but that is a convention, not a default.

## 23: What is a plugin in Apollo Server?

A plugin is an object that hooks into the request lifecycle. It can log timings, add headers, change errors or report metrics. You pass plugins in the `plugins` array of the constructor. Each plugin can return functions for events such as `requestDidStart` and `willSendResponse`.

## 24: Does Apollo Server support the GraphQL over HTTP GET method?

Yes. Queries can be sent as GET requests with the `query` and `variables` in the URL. Mutations must use POST. Apollo Server follows this rule and rejects a mutation sent with GET.

## 25: What is a default resolver?

A default resolver is the function that GraphQL uses when you do not define one for a field. It returns `parent[fieldName]`. So if the parent object has a `title` property, the `title` field works without a resolver.

## 26: What is the purpose of the #graphql comment in a template string?

The `#graphql` comment at the start of a template literal tells editor extensions to treat the string as GraphQL. It gives you syntax highlighting and linting. It has no effect on the server, because the string is plain JavaScript.

## 27: How do you add a field to an existing type in another file?

Use the `extend type` syntax. This is useful when you split the schema across several files.

```javascript
const userTypeDefs = `#graphql
  type User {
    id: ID!
    name: String!
  }
`;

const postTypeDefs = `#graphql
  extend type User {
    postCount: Int!
  }
`;
```

Note that the `extend` keyword only adds fields. It does not create a new type, so the base type must exist somewhere in the combined schema.

## 28: What is the Express integration for Apollo Server 5?

In Apollo Server 5, the Express integration is a separate package. For Express 5, install `@as-integrations/express5`. For Express 4, install `@as-integrations/express4`. The package exports an `expressMiddleware` function that you mount on a route.

## 29: How do you mount Apollo Server on an Express app?

Start the server first, then mount the middleware. You also need `express.json()` to parse request bodies, and the `cors` package if browsers call the API from another origin.

```javascript
import express from "express";
import cors from "cors";
import { ApolloServer } from "@apollo/server";
import { expressMiddleware } from "@as-integrations/express5";

const app = express();
const server = new ApolloServer({ typeDefs, resolvers });

await server.start();

app.use(
  "/graphql",
  cors(),
  express.json(),
  expressMiddleware(server, {
    context: async ({ req }) => ({ token: req.headers.authorization }),
  }),
);

app.listen(4000);
```

## 30: Why must you call server.start before using expressMiddleware?

The `start` method runs the startup steps of the server, such as checking the schema and running plugin startup hooks. The middleware needs the server to be started, and `expressMiddleware` throws an error if it is called before `start` has finished. The standalone helper calls `start` for you, but the Express path does not.

## 31: Which HTTP body parser does Apollo Server 5 use?

Apollo Server does not parse the body itself when you use the Express middleware. You add `express.json()` (or another JSON parser) to the route yourself. This is one of the changes from Apollo Server 3, where the old `apollo-server-express` package handled body parsing and CORS for you.

## 32: Is the apollo-server-express package still used in v5?

No. The `apollo-server-express` package belonged to Apollo Server 3 and earlier. Apollo Server 4 and 5 moved the framework integrations into separate packages, such as `@as-integrations/express5`. For a new project, install `@apollo/server` and the integration you need.

## 33: What does the drain plugin do?

`ApolloServerPluginDrainHttpServer` lets the server shut down in a clean way. When you stop the server, it stops accepting new connections and waits for active requests to finish, up to a grace period. You import it from `@apollo/server/plugin/drainHttpServer` and pass it the Node HTTP server.

## 34: How do you set the shutdown grace period in Apollo Server 5?

Set `stopGracePeriodMillis` on the drain plugin, not on the constructor. The constructor option from Apollo Server 3 was moved to the plugin in later versions.

```javascript
import http from "node:http";
import { ApolloServer } from "@apollo/server";
import { ApolloServerPluginDrainHttpServer } from "@apollo/server/plugin/drainHttpServer";

const httpServer = http.createServer();

const server = new ApolloServer({
  typeDefs,
  resolvers,
  plugins: [
    ApolloServerPluginDrainHttpServer({
      httpServer,
      stopGracePeriodMillis: 5000,
    }),
  ],
});
```

## 35: What Node.js version does Apollo Server 5 need?

Apollo Server 5 requires Node.js 20 or later. The project recommends a current LTS release. Older Node versions that are out of support, such as 14, 16 and 18, are not supported by Apollo Server 5.

## 36: What is the default error status for variable errors in Apollo Server 5?

In Apollo Server 5, the `status400ForVariableCoercionErrors` option defaults to `true`. When a variable has the wrong type, the server returns HTTP status 400 instead of 200. Apollo Server 4 returned 200 by default. Apollo has said that this option will be removed in a future major version.

## 37: What is the difference between a GraphQL error and an HTTP error?

A GraphQL error is listed in the `errors` array of a response that has HTTP status 200. It is about a field or an operation. An HTTP error is a status code such as 400, 403 or 500 that the HTTP layer sends, for example when the body is not valid JSON or a CSRF check fails.

## 38: How do you log each incoming operation name?

Write a plugin that uses the `requestDidStart` hook. The hook gets a request context with `request.operationName`. The example below logs the name of each operation.

```javascript
const loggingPlugin = {
  async requestDidStart(requestContext) {
    console.log("Operation:", requestContext.request.operationName);
  },
};

const server = new ApolloServer({
  typeDefs,
  resolvers,
  plugins: [loggingPlugin],
});
```

## 39: How do you limit the size of request bodies?

With the Express integration, the body is read by your JSON parser, so you set the limit there. `express.json()` accepts 100kb by default. Large GraphQL documents can be expensive to parse, so a smaller limit is often a good idea.

```javascript
app.use("/graphql", express.json({ limit: "50kb" }), expressMiddleware(server));
```

## 40: How do you set a custom response header?

Use a plugin with the `willSendResponse` hook. The hook gets a request context that has the HTTP response, so you can set headers on it before the response goes out. Apollo Server runs this hook for both successful and failed operations.

## 41: What is the difference between a resolver chain and a resolver map?

A resolver map is the object you pass as `resolvers`, with one key per type and one function per field. A resolver chain is what happens at run time: one field's resolver runs, and its return value becomes the `parent` for the fields below it. Each nested field runs its own resolver in that chain.

## 42: How do you read the name of the field being resolved?

The `info` argument has a `fieldName` property with the field name and a `parentType` property with the parent type object. You can use `info.fieldName` in a shared helper, for example to log which field was slow.

## 43: What are enums in GraphQL?

An enum is a fixed set of allowed values. You define it with the `enum` keyword in SDL. Clients send the enum name, and the resolver returns the matching value.

```javascript
const typeDefs = `#graphql
  enum Role {
    ADMIN
    EDITOR
    VIEWER
  }

  type User {
    name: String!
    role: Role!
  }
`;
```

## 44: What is an input type?

An input type is a type that you use for arguments, not output. You define it with the `input` keyword. It lets you pass a group of values in one argument, such as a create-book form.

## 45: What is the difference between type and input in SDL?

A `type` can be a return value, and its fields can have arguments. An `input` can only hold scalar fields, enums and other inputs. You cannot use an object type as an argument, so you need an `input` for that.

## 46: How do you use an interface?

An interface lists fields that several object types must share. An object type says it implements the interface with the `implements` keyword. Clients can then ask for the shared fields on the interface type.

## 47: What is a union type?

A union says that a field can return one of several object types. Clients must use inline fragments such as `... on Movie` to ask for fields that belong to one type. Union members do not have to share any fields.

## 48: How do you run a server with the NODE_ENV variable?

Apollo Server checks NODE_ENV in some defaults, such as the landing page and introspection. Set `NODE_ENV=production` when you start the app in production. Many teams also set the variable to `development` locally so the development tools stay on.

## 49: What happens when a resolver returns a Promise?

GraphQL waits for the Promise to settle and then uses the resolved value for the field. If the Promise rejects, the error is added to the `errors` array, and the field is set to `null` unless the field type is non-null. In that case, the error moves up to the parent field.

## 50: How do you run Apollo Server with TypeScript types for resolvers?

You can use the generated types from `graphql-codegen` or write the types by hand. Apollo Server accepts any resolver shape, so the types are a compile-time aid. The rest of the server works the same way in JavaScript and TypeScript.

# Moderate Questions (51-100)

## 51: What is the N+1 problem in GraphQL?

The N+1 problem happens when a list of N items each triggers a separate database call for a related field. For example, a query for 20 posts, each with an author, can make 1 call for the posts and 20 calls for the authors. GraphQL resolves fields one by one, so this pattern shows up often unless you batch the calls.

## 52: How does DataLoader fix the N+1 problem?

DataLoader collects all the keys that are requested during one tick of the event loop, then calls a batch function once with the whole list. Your batch function runs one query, such as `WHERE id IN (...)`, and returns the results in the same order as the keys. Each resolver still calls `load`, but the database sees one query.

## 53: How do you create a DataLoader?

Import the `dataloader` package and pass a batch function. The batch function must return a Promise for an array with the same length and order as the keys.

```javascript
import DataLoader from "dataloader";

function createAuthorLoader(db) {
  return new DataLoader(async (authorIds) => {
    const rows = await db.authors.findByIds(authorIds);
    const byId = new Map(rows.map((row) => [row.id, row]));
    return authorIds.map((id) => byId.get(id) ?? null);
  });
}
```

## 54: Why should you create DataLoaders per request?

A DataLoader caches results for the lifetime of the instance. If you share one instance across requests, one user can see cached data that belongs to another user, and the cache grows without limit. Create the loaders inside the context function so each request gets a fresh set.

## 55: How do you use a DataLoader in a resolver?

Read the loader from the context and call `load` with the key. The call returns a Promise for one item.

```javascript
const resolvers = {
  Post: {
    author: (post, _args, context) =>
      context.loaders.author.load(post.authorId),
  },
};
```

## 56: How do you return a per-key error from a batch function?

Put an `Error` instance in the result array at that key's position. DataLoader rejects only the `load` call for that key, and the other keys still resolve. This is better than throwing for the whole batch, which fails every key in it.

## 57: How do you change the error messages that clients receive?

Pass a `formatError` function to the constructor. It receives the formatted error that will be sent and the original error. Return a new object to change what the client sees.

```javascript
const server = new ApolloServer({
  typeDefs,
  resolvers,
  formatError: (formattedError, error) => {
    if (formattedError.extensions?.code === "INTERNAL_SERVER_ERROR") {
      return {
        message: "Something went wrong",
        extensions: { code: "INTERNAL_SERVER_ERROR" },
      };
    }
    return formattedError;
  },
});
```

## 58: How do you hide stack traces in production?

Stack traces are only sent when `includeStacktraceInErrorResponses` is true. Set it to `false` in production so that internal file paths and code details do not leak to clients. Log the full error on the server side instead.

## 59: What are the common error codes in Apollo Server?

Apollo Server uses codes in `extensions.code` to tell clients what kind of error happened. Common ones include `BAD_USER_INPUT`, `UNAUTHENTICATED`, `FORBIDDEN`, `INTERNAL_SERVER_ERROR`, `GRAPHQL_PARSE_FAILED` and `GRAPHQL_VALIDATION_FAILED`. Your own code can add more codes, such as `NOT_FOUND` or `RATE_LIMITED`.

## 60: Where should authentication happen?

Verify the token in the context function, once per request. Put the user object, or `null` for anonymous callers, into the context. Resolvers then read the user from the context instead of parsing headers again. Keep the check that a user may do something in the resolver or in a service layer.

## 61: How do you write a helper that requires a logged-in user?

Write a function that checks the context and throws an error with the `UNAUTHENTICATED` code. Call it at the start of each protected resolver.

```javascript
import { GraphQLError } from "graphql";

export function requireUser(context) {
  if (!context.user) {
    throw new GraphQLError("You must be logged in", {
      extensions: { code: "UNAUTHENTICATED" },
    });
  }
  return context.user;
}
```

## 62: How do you check roles in resolvers?

After the login check, compare the user's roles with what the field needs. Throw a `FORBIDDEN` error when the role is missing. For many fields, a small helper like `requireRole(context, 'ADMIN')` keeps the rule in one place.

## 63: What is a schema directive?

A schema directive is a custom directive, such as `@auth(requires: ADMIN)`, that you put on fields in SDL. It does nothing by itself. You need code that walks the schema and wraps the matching resolvers, for example with `mapSchema` from `@graphql-tools/utils`.

## 64: What does the @cacheControl directive do?

The `@cacheControl` directive tells Apollo Server how long a field's value can be cached. You set `maxAge` in seconds and optionally `scope`. Apollo Server uses these hints to set the `Cache-Control` header of the HTTP response. The directive has to be defined in your schema, or the server fails at startup.

## 65: How do you set a default maxAge for all fields?

Pass the cache control plugin with a `defaultMaxAge` value. Fields without their own `@cacheControl` hint then use that value. Fields with a hint of `maxAge: 0` are never cached.

```javascript
import { ApolloServerPluginCacheControl } from "@apollo/server/plugin/cacheControl";

const server = new ApolloServer({
  typeDefs,
  resolvers,
  plugins: [ApolloServerPluginCacheControl({ defaultMaxAge: 5 })],
});
```

## 66: What does the scope argument of @cacheControl do?

`scope` can be `PUBLIC` or `PRIVATE`. A `PRIVATE` field holds data for one user, so a shared cache such as a CDN must not store it. Use `PRIVATE` for fields that depend on the logged-in user.

## 67: How is the effective max-age of a response calculated?

The response max-age is the lowest `maxAge` among all the fields in the response. If any field in the response has `maxAge: 0`, the whole response is not cached. This is why one uncacheable field can stop the whole query from being cached.

## 68: What is the response cache plugin?

`@apollo/server-plugin-response-cache` caches the full response of a query. It is a different thing from the `Cache-Control` header hints. It stores the result in a cache, and it returns the cached result when the same query with the same variables comes in again.

## 69: Why would you use a sessionId with the response cache?

If two users send the same query, the cache key may be the same, so one user could get the other user's data. The plugin takes a `sessionId` function. It returns a value, such as the user ID, that is added to the cache key, so each user gets their own entry. Anonymous users can return `null`.

## 70: What is CSRF prevention in Apollo Server?

Cross-site request forgery prevention blocks a malicious website from sending a request to your GraphQL API with the visitor's cookies. Apollo Server enables it by default. A request passes the check when it sends a non-simple content type, such as `application/json`, or includes the `Apollo-Require-Preflight` header.

## 71: How do you configure CSRF prevention?

The `csrfPrevention` option takes a boolean or an object. Keep it enabled for browser clients. A client that sends a simple request, for example with `text/plain`, must add the `Apollo-Require-Preflight` header. Without that header, the server rejects the request.

## 72: When should you turn off CSRF prevention?

Turn it off only when the API has no cookie-based auth and you know that every client can send a non-simple request. A common case is a server that only accepts a bearer token in a header. Do not turn it off because a client is failing, because the failure usually means the client should send the required header.

## 73: What are persisted queries?

A persisted query is a query that the client sends as a hash instead of the full text. The server stores the query text by its hash. This makes requests smaller and lets you allow only known operations. Apollo Server supports automatic persisted queries (APQ), where the server caches what the client sends.

## 74: How do you limit query depth?

Add a validation rule to the `validationRules` option. The rule rejects operations that nest deeper than your limit. Many teams use the `graphql-depth-limit` package for this.

```javascript
import depthLimit from "graphql-depth-limit";

const server = new ApolloServer({
  typeDefs,
  resolvers,
  validationRules: [depthLimit(7)],
});
```

## 75: Is query complexity different from depth?

Yes. Depth counts how deep a query nests. Complexity gives each field a cost and adds up the costs, so a list of 100 items with nested fields costs more than a shallow field. Both are checks that run before execution, and both protect the server from expensive queries.

## 76: How do you turn off introspection?

Set the `introspection` option to `false` in the constructor. Clients then cannot read the schema with introspection queries. Many teams set it from an environment variable so development stays open.

```javascript
const server = new ApolloServer({
  typeDefs,
  resolvers,
  introspection: process.env.NODE_ENV !== "production",
});
```

## 77: How do you set up CORS with the Express integration?

Use the `cors` package as middleware on the GraphQL route. Pass an allowed origin list, not a wildcard, when cookies or credentials are involved. The order matters: put `cors()` before the body parser and the GraphQL middleware.

```javascript
import cors from "cors";

app.use(
  "/graphql",
  cors({ origin: ["https://app.example.com"], credentials: true }),
  express.json(),
  expressMiddleware(server),
);
```

## 78: What is allowBatchedHttpRequests?

It lets a client send an array of operations in one HTTP request. The server runs them and returns an array of results. The option is off by default in Apollo Server 4 and 5. Turn it on only when a client needs batching, because batched requests make rate limiting by request count less accurate.

## 79: What does the executionDidStart hook do?

It runs once per operation, after validation. It can return an object with `willResolveField`, which runs before each field resolver. You can use it to time field resolvers or log slow fields. It is a good place for measurements that need resolver-level detail.

## 80: How do you time how long each resolver takes?

Return a `willResolveField` callback from `executionDidStart`. The callback returns a function that runs after the resolver, so you can compare the times. Store the timing on the request context or send it to your metrics system.

```javascript
const timingPlugin = {
  async requestDidStart() {
    return {
      async executionDidStart() {
        return {
          willResolveField({ info }) {
            const start = performance.now();
            return () => {
              const ms = performance.now() - start;
              if (ms > 100)
                console.log(
                  `${info.parentType.name}.${info.fieldName} took ${ms} ms`,
                );
            };
          },
        };
      },
    };
  },
};
```

## 81: What does the didEncounterErrors hook do?

It runs when the server finds errors during parsing, validation or execution. You can use it to send errors to a log or an error tracker. It does not change the response, so use `formatError` if you need to change what the client sees.

## 82: How do you read an HTTP header inside a plugin?

Use `requestContext.request.http.headers`, which works like a `Headers` object. Call `get` with the header name in lowercase.

```javascript
const traceIdPlugin = {
  async requestDidStart({ request }) {
    const traceId = request.http?.headers.get("x-trace-id");
    console.log("trace", traceId);
  },
};
```

## 83: How do you set the logger for Apollo Server?

Pass a `logger` option that has `debug`, `info`, `warn` and `error` methods. Apollo Server uses it for its own messages. The default logger writes to the console, so a custom logger, such as one from pino, lets you send these messages to your normal log pipeline.

## 84: How do you test a resolver with a context?

Pass a `contextValue` option to `executeOperation`. This gives the resolvers the same shape of context that the real server builds. Use fake objects for the database and loaders, so the test does not need a real database.

```javascript
const response = await server.executeOperation(
  { query: "{ me { id name } }" },
  { contextValue: { user: { id: "1", name: "Ana" } } },
);
```

## 85: How do you test the Express route with HTTP?

Use `supertest` with the Express `app` object. Send a POST request with a JSON body that has a `query` field, then check `res.body.data` and `res.body.errors`. This tests the middleware, the CORS setup and the body parser together.

## 86: What is the Relay connection pattern?

It is a shape for paginated lists. A connection has `edges`, where each edge has a `node` and a `cursor`, plus a `pageInfo` object. `pageInfo` tells the client whether more pages exist and gives the cursors for the start and end. Clients use `first` and `after` to ask for the next page.

## 87: How do you make cursors for pagination?

A cursor should be an opaque string that the server can decode. A common way is to base64-encode the sort value and the ID of the last item. The server decodes the cursor and uses it in the next database query. Clients should not read or change the cursor.

## 88: What is the difference between offset and cursor pagination?

Offset pagination uses `skip` and `limit`. It is simple, but rows added or removed between pages can cause duplicates or gaps, and deep offsets are slow. Cursor pagination asks for rows after a known position, so it is stable and fast on large tables.

## 89: How do you handle file uploads with Apollo Server?

Apollo Server does not include a built-in file upload parser. A common approach is to have the client upload the file to object storage with a presigned URL, then send the storage key in a normal GraphQL mutation. This keeps large files out of the GraphQL server.

## 90: How do you add a Date scalar?

Use a package such as `graphql-scalars`, which has ready-made scalars like `DateTime`. Add its typeDefs to the schema and its resolvers to the resolver map. This is simpler and safer than writing the parse and serialize logic yourself.

## 91: How do you split resolvers across files?

Export a resolver object from each module, then merge them. The `mergeResolvers` function from `@graphql-tools/merge` combines the objects, including the fields that several files add to the same type. You can also use `mergeTypeDefs` for the schema strings.

## 92: How do you use the production landing page plugin?

Import the production default plugin from `@apollo/server/plugin/landingPage/default`. It shows a simple page with a link to Apollo Sandbox, and it does not load the full explorer. Use the local default plugin in development if you want the full explorer on localhost.

## 93: How do you make a field optional for clients?

Leave the type nullable, for example `bio: String`, and return `null` when the value is missing. The client can then ask for it without a risk of the whole object failing. Use a non-null type only when the server can always supply the value.

## 94: What happens when a non-null field fails inside a list?

The error moves up to the closest nullable parent. If the item type is non-null, the whole list becomes `null`. If the list item is nullable, only that item becomes `null`, and the rest of the list stays in the response.

## 95: How do you deprecate a field?

Add the `@deprecated` directive with a reason, for example `oldName: String @deprecated(reason: "Use newName")`. Clients see the deprecation in tools like Apollo Sandbox, and introspection returns it. The field still works, so you can remove it later after clients move on.

## 96: How do you combine many GraphQL resolvers with shared logic?

Put shared logic in functions that take the context, such as a service layer, and call them from the resolvers. Keep the resolvers thin. This keeps the business rules in one place, and it makes tests simpler because the service can be tested without GraphQL.

## 97: Does Apollo Server have a built-in query timeout?

No. Apollo Server does not stop a query after a fixed time by itself. Limit the work instead: use depth and complexity limits, set timeouts in your database and HTTP clients, and pass an abort signal from the context to long-running calls.

## 98: How do you add subscriptions to Apollo Server 5?

Apollo Server does not handle WebSockets in the standalone or Express setup. Create an HTTP server, attach a WebSocket server with the `ws` package, and use `graphql-ws` to serve the schema over it. Apollo Server still handles queries and mutations over HTTP on the same server.

## 99: How do you add a request ID to every log line?

Read the ID from a header or create one in the context function. Pass it to your logger in the context, then use it in each resolver and plugin. Some teams use `AsyncLocalStorage` from `node:async_hooks` so the ID is available without passing it through every function.

## 100: What is a common mistake when using DataLoader in a mutation?

Developers often read a value with a loader before the mutation changes it. The loader returns the cached value from earlier in the request. Call `loader.clear(key)` or `loader.clearAll()` after a write, or load the value again after the mutation finishes.

# Advanced Questions (101-150)

## 101: What are the main phases of a GraphQL request in Apollo Server?

Apollo Server handles each request in phases: it reads the HTTP body, parses the GraphQL document, validates it against the schema, runs the validation rules, and then executes the operation. The plugin hooks run around these steps, such as `didResolveOperation` after the operation is picked and `willSendResponse` before the response is sent.

## 102: Does Apollo Server cache parsed and validated documents?

Yes. Apollo Server keeps an LRU store of parsed and validated documents, so the same query text does not need to be parsed and validated again. This store is separate from the response cache. The store lives in memory for each server process, so it is not shared between instances.

## 103: What is the order of plugin hooks?

The `requestDidStart` hook runs first for each request. Inside it, hooks such as `parsingDidStart`, `validationDidStart`, `didResolveOperation` and `executionDidStart` run in the order of the request phases. `didEncounterErrors` runs when an error happens, and `willSendResponse` runs last, before the response goes out. The exact order can matter when two plugins change the same data.

## 104: How does HTTP batching change the request lifecycle?

With batching on, one HTTP request holds an array of operations. Apollo Server runs each operation through the same pipeline, and each one goes through the plugin hooks. The operations share the HTTP request, its headers and the context built from it. So do not store one operation's data on a shared object, because another operation in the same batch can read it.

## 105: How does automatic persisted query (APQ) work?

The client first sends a hash of the query, with no query text. If the server has the text cached under that hash, it runs the query. If not, it returns the `PersistedQueryNotFound` error, and the client sends the full text with the hash. The server then stores the text. This saves bandwidth, but it still lets the server accept unknown queries.

## 106: What is the difference between APQ and a persisted query allowlist?

APQ stores whatever query a client sends the first time, so any query can get in. An allowlist only runs operations that you have already registered during the build, and it rejects everything else. The allowlist is a stronger security control, because it blocks queries that you did not expect.

## 107: How do you set the cache backend for Apollo Server?

Pass a `cache` option. It takes an object with `get`, `set` and `delete` methods, and it can be an in-memory LRU cache or a shared store such as Redis. Apollo Server uses this cache for APQ and for other features that store data. Use a shared store when you run more than one server instance.

## 108: How do you run Apollo Server on several instances?

Each instance has its own memory, so in-memory caches and DataLoader caches are not shared. Use a shared cache for APQ and response caching, such as Redis, and keep the context per request. The servers can sit behind a normal load balancer, so you do not need sticky sessions unless you use WebSocket subscriptions.

## 109: How do you use Redis for the response cache?

Create a cache adapter for Redis, for example with the `keyv` package and its Redis store, then pass it to the `cache` option of Apollo Server. The response cache plugin then stores its entries there. Keep the cache key scoped by user or session when the response depends on who is asking.

## 110: What is the risk of caching a response that contains private data?

Another user can get the cached response, which leaks private data. Mark fields that depend on the user with `scope: PRIVATE`, and use a `sessionId` in the response cache. Also check that your CDN does not cache responses from the `/graphql` route unless you know every response is public.

## 111: What is the purpose of the @key directive in Federation?

The `@key` directive marks a type as an entity. It tells the router which fields identify one object, so another subgraph can ask for that object by its key. For example, `type User @key(fields: "id")` lets other subgraphs refer to a user by its ID.

## 112: How does a subgraph resolve an entity reference?

When the router needs fields from an entity that the subgraph owns, it sends a representation with the key fields. The subgraph's `__resolveReference` function loads the object from its data source and returns it. This function is part of the resolver map for that entity type.

```javascript
import { buildSubgraphSchema } from "@apollo/subgraph";

const resolvers = {
  User: {
    __resolveReference(ref, context) {
      return context.userService.findById(ref.id);
    },
  },
};

const schema = buildSubgraphSchema({ typeDefs, resolvers });
```

## 113: What is buildSubgraphSchema?

It is a helper from `@apollo/subgraph` that builds a schema for a Federation subgraph. It understands the Federation directives, such as `@key` and `@shareable`, and it adds the entity resolution code that the router needs. You pass the result to the `schema` option of `ApolloServer`.

## 114: Why do you need the @link import in a Federation 2 subgraph?

The `@link` directive tells the composition tool which Federation features the subgraph uses. Without it, directives such as `@key` or `@shareable` are not known to the composer. Add it at the top of the subgraph's typeDefs and list the directives in the `import` argument.

```javascript
const typeDefs = `#graphql
  extend schema
    @link(url: "https://specs.apollo.dev/federation/v2.0", import: ["@key", "@shareable"])

  type User @key(fields: "id") {
    id: ID!
    name: String! @shareable
  }
`;
```

## 115: What is the @shareable directive?

`@shareable` allows two or more subgraphs to resolve the same field. Without it, composition fails when two subgraphs define the same field on the same type. Use it only when both subgraphs return the same value, because the router may use either one.

## 116: What is the difference between @override and @shareable?

`@shareable` lets two subgraphs resolve one field at the same time. `@override` moves ownership of a field from one subgraph to another, so only the new owner resolves it. Use `@override` when you are moving a field and want a clean handoff.

## 117: What does composition do in Federation?

Composition takes the schemas from all subgraphs and builds one supergraph schema. It checks that the schemas can work together, for example that every shared field has a valid owner. The result is the supergraph schema that the router uses to plan queries. Tools such as `rover supergraph compose` run composition.

## 118: What is Apollo Router?

Apollo Router is a fast, Rust-based runtime that serves the supergraph schema. It receives client queries, plans which subgraphs to call, and merges the results. Most teams running Federation use the router in front of their Apollo Server subgraphs, instead of running the older JavaScript gateway library.

## 119: How do you avoid N+1 queries across subgraphs?

Use DataLoader inside each subgraph's `__resolveReference` function. The router sends a batch of representations in one request, so the subgraph can load all the entities in one query. Without a loader, each representation would hit the database by itself.

## 120: How do you test a subgraph in isolation?

Start the subgraph Apollo Server on its own and run `executeOperation` against its schema. Include the `_entities` query with representations to test entity resolution. For full tests, compose the supergraph from the real subgraph schemas and run the router in a test environment.

## 121: How do you protect a GraphQL API from alias-based abuse?

Aliases let a client ask for the same expensive field many times in one query. Protect against this with a complexity limit that counts each alias, or with a limit on the total number of fields. Rate limits per operation help too, but they do not see the cost inside one request.

## 122: What is a batching attack, and how do you stop it?

A client can send many operations in one HTTP request, which bypasses rate limits that count requests. If you do not need batching, leave `allowBatchedHttpRequests` off. If you do use it, cap the number of operations per batch and count each operation in your rate limiter.

## 123: How do you prevent field-level data leaks?

Check permissions in the resolver for each sensitive field, not only in the top-level query. A field can be reached through many paths, so the rule has to hold everywhere. Keep the rule in a service layer and call it from every resolver that returns the data.

## 124: What can leak through error messages?

Database errors can show table names, SQL text or internal IDs. Stack traces can show file paths and library versions. Use `formatError` to replace internal messages with generic text for `INTERNAL_SERVER_ERROR`, keep the full error in your logs, and set `includeStacktraceInErrorResponses` to `false`.

## 125: How do you protect the server from large or slow requests?

Limit the body size of the JSON parser, set depth and complexity limits, and cap batch sizes. Put timeouts on the database and on outgoing HTTP calls. Add a reverse proxy or load balancer timeout too, because Apollo Server cannot stop a stuck network call inside a resolver by itself.

## 126: How do you find N+1 queries in production?

Log the number of database calls per request, or use a tracing plugin such as OpenTelemetry instrumentation to see the spans. A request with many repeated spans for the same table is a sign of N+1. Fix the problem with DataLoader or with a join in the data layer.

## 127: How does Apollo Server handle a request that has a parse error?

The parser fails before validation or execution, so the server returns an error with the `GRAPHQL_PARSE_FAILED` code. No resolver runs. Plugin hooks such as `parsingDidStart` and `didEncounterErrors` still see the failure, which is useful for logging bad input.

## 128: What is the cost of the response cache plugin when the cache is cold?

On a cache miss, the plugin runs the operation normally and then writes the result to the cache. The write adds a small delay. Under heavy traffic, many misses for the same query can run the resolvers at the same time, so the cache does not always save work at the start.

## 129: How do you invalidate a cache entry after a mutation?

The response cache has no built-in tag system in the plugin itself. A common approach is to change a version key that the cache key depends on, such as a per-user or per-entity version number, and increment it in the mutation. Old entries then stop being used and expire by their TTL.

## 130: What is the difference between the cache control hints and the response cache?

Cache control hints set the `Cache-Control` header, so a browser, CDN or gateway can cache the response. The response cache plugin stores the result inside your server. You can use both, but the hints are only about what clients and proxies may keep.

## 131: How do you decide the maxAge for a field?

Pick the age based on how stale the data can be before users notice. Product prices may need a few seconds, while a static country list can use hours. Set maxAge on the type or field, not on the whole API, and use `maxAge: 0` for data that must always be fresh.

## 132: How do you move from Apollo Server 3 to Apollo Server 5?

Upgrade through Apollo Server 4 if you need to do it in steps, but the main work is replacing the framework wrapper. Use `startStandaloneServer` in place of `server.listen`, and use the `@as-integrations` package in place of `applyMiddleware`. Move the body parser, CORS and the `stopGracePeriodMillis` option. Check Node version, since version 5 needs Node 20 or later.

## 133: What changed in Apollo Server 5 that might break existing clients?

The variable coercion error status changed from 200 to 400 by default, so clients that check the status code may see different results. Check the Node version, the Express package names, and where the body parser and CORS are set. Test the error paths, since the error format can differ between versions.

## 134: What happens when you run Apollo Server behind a proxy that changes the path?

The middleware matches the path you mount it on. If the proxy strips a prefix, the mount path in Express must match the path after stripping, or requests get a 404. Check the `path` you use with `app.use` against the public URL that clients call.

## 135: How do you add OpenTelemetry tracing?

Start the OpenTelemetry SDK before you import the HTTP and Express libraries, so it can patch them. Add the HTTP instrumentation, and optionally a GraphQL instrumentation package. Traces then show the HTTP request, the operation and the resolver spans.

## 136: How do you collect usage metrics for operations?

Apollo GraphOS can receive operation metrics, with the operation name, the fields used and the timing of each operation. You connect the server with an API key and a graph reference through environment variables. Use this to see which fields are popular and which operations are slow.

## 137: What is schema drift, and how do you prevent it?

Schema drift is when the running server has a schema that differs from the one the team reviewed. Prevent it by checking the schema in CI. Use `rover subgraph check` or a schema diff tool against the registered schema before you deploy.

## 138: How do you run schema checks in a pull request?

Build the subgraph schema, then run a check command against the registry in CI. The check reports breaking changes, such as removed fields or changed types, based on real client usage when that data exists. Fail the build when a breaking change is not approved.

## 139: How do you handle a breaking change in a public schema?

Add the new field next to the old one, mark the old field with `@deprecated`, and update clients. Remove the old field only after usage shows that no client calls it. Document the change in the changelog so consumers know what to expect.

## 140: What is the default behavior when a resolver throws a plain Error?

Apollo Server wraps it in a GraphQL error with the code `INTERNAL_SERVER_ERROR`. The original message can still reach the client, so check what your `formatError` function and stack trace settings send in production. Throw `GraphQLError` with a clear code when the message is safe to show to clients.

## 141: How would you design a GraphQL API for a team of many clients?

Keep the schema shaped around the domain, not around one screen. Use clear names, enums for fixed values, and connections for lists. Add deprecation before removal, and track usage so you know what each client needs. Document the rules in the team's review process.

## 142: Scenario: a list query is slow after adding a nested field. What do you check?

First look at the resolver traces to see which field runs most often. Check whether the nested field uses a per-item database call. If it does, add a DataLoader or change the query to join the data. Then check cache hints and whether the field should be cached.

## 143: Scenario: a mutation succeeds but the next query returns old data. What is the likely cause?

Usually a cache is serving the old value. Check the response cache, the cache control hints, and any DataLoader that loaded the value before the mutation. Clear the loader or invalidate the cache key after the write, and confirm that the cache backend is shared by all instances.

## 144: Scenario: some users see another user's data after a deploy. What do you investigate first?

Check whether a DataLoader or a response cache is created once and shared across requests, or whether a cache key leaves out the user ID or session. Also check that the context function builds a new object for each request. This is a serious data leak, so fix it first and review logs for the affected requests.

## 145: Scenario: a subgraph returns the wrong type for an entity. How do you debug it?

Check that the `__resolveReference` function returns an object of the right type with the key fields. Look at the supergraph schema to confirm the key and the type names. Then run the subgraph alone with an `_entities` query to see the raw response.

## 146: Scenario: the server uses too much memory under load. What do you check?

Check the size of in-memory caches, such as the document store, DataLoader caches that are not cleared, and any custom caches in the context. Make sure DataLoaders are per request. Look at heap snapshots or memory metrics, and set limits on cache sizes.

## 147: Scenario: clients report intermittent 400 errors. What do you check?

Look at the error bodies first. A 400 can come from a bad JSON body, a variable with the wrong type, or a CSRF check failure. Check the content type and the `Apollo-Require-Preflight` header on the client side. If the change followed an upgrade to Apollo Server 5, check the variable coercion status change.

## 148: How do you keep a large schema maintainable?

Split the schema by domain, one file per type or feature, and merge the typeDefs and resolvers at startup. Use shared scalars and input types, and keep resolvers thin. Add a schema lint step in CI so naming and nullability rules are checked the same way for every change.

## 149: When would you choose GraphQL over REST for a backend?

Choose GraphQL when many clients need different shapes of the same data, when you want to reduce round trips, or when the schema is a good contract for a team. REST can be simpler for file transfer, simple CRUD, or public APIs with strong caching needs. Many teams use both, with GraphQL for the client-facing layer.

## 150: What would you check before you put Apollo Server into production?

Turn off introspection or limit it, set a production landing page, and make sure errors do not leak internal details. Add depth and complexity limits, body size limits, and CSRF prevention for cookie-based clients. Check per-request DataLoaders, cache scopes, Node version, graceful shutdown with the drain plugin, and logging with request IDs. Test the error paths and load test the slowest queries.
