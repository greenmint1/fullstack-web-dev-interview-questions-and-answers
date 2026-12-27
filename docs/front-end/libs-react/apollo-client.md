# Apollo Client Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions about Apollo Client for React: 50 easy, 50 moderate and 50 advanced. The answers target Apollo Client 4 (the `@apollo/client` 4.x packages), where React hooks and components are imported from `@apollo/client/react` and the core client is framework-agnostic. Code examples use JavaScript and JSX.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Apollo Client?](#1-what-is-apollo-client)
- [2: What does the GraphQL server give Apollo Client that a REST client does not?](#2-what-does-the-graphql-server-give-apollo-client-that-a-rest-client-does-not)
- [3: How do you install Apollo Client for React?](#3-how-do-you-install-apollo-client-for-react)
- [4: What does the ApolloClient class do?](#4-what-does-the-apolloclient-class-do)
- [5: How do you give Apollo Client to a React app?](#5-how-do-you-give-apollo-client-to-a-react-app)
- [6: How do you run a query in a React component?](#6-how-do-you-run-a-query-in-a-react-component)
- [7: What is the gql function?](#7-what-is-the-gql-function)
- [8: What does the loading value from useQuery mean?](#8-what-does-the-loading-value-from-usequery-mean)
- [9: What is the error value from useQuery?](#9-what-is-the-error-value-from-usequery)
- [10: How do you pass variables to a query?](#10-how-do-you-pass-variables-to-a-query)
- [11: What does the optional chaining on data do in the examples?](#11-what-does-the-optional-chaining-on-data-do-in-the-examples)
- [12: How do you run a mutation?](#12-how-do-you-run-a-mutation)
- [13: What is the difference between a query and a mutation in Apollo Client?](#13-what-is-the-difference-between-a-query-and-a-mutation-in-apollo-client)
- [14: What is the cache in Apollo Client?](#14-what-is-the-cache-in-apollo-client)
- [15: Which cache class does Apollo Client use by default?](#15-which-cache-class-does-apollo-client-use-by-default)
- [16: What is normalization in the Apollo cache?](#16-what-is-normalization-in-the-apollo-cache)
- [17: How does the cache know which objects have an ID?](#17-how-does-the-cache-know-which-objects-have-an-id)
- [18: Why does Apollo Client add the typename field to queries?](#18-why-does-apollo-client-add-the-typename-field-to-queries)
- [19: What does the fetchPolicy option do?](#19-what-does-the-fetchpolicy-option-do)
- [20: When would you use cache-and-network?](#20-when-would-you-use-cache-and-network)
- [21: What does network-only do?](#21-what-does-network-only-do)
- [22: What does the skip option do in useQuery?](#22-what-does-the-skip-option-do-in-usequery)
- [23: What is useLazyQuery used for?](#23-what-is-uselazyquery-used-for)
- [24: What does the refetch function do?](#24-what-does-the-refetch-function-do)
- [25: What does the variables object look like in a mutation?](#25-what-does-the-variables-object-look-like-in-a-mutation)
- [26: What is the onCompleted option in useMutation?](#26-what-is-the-oncompleted-option-in-usemutation)
- [27: What is the onError option in useMutation?](#27-what-is-the-onerror-option-in-usemutation)
- [28: How do you show the result of a mutation in the UI?](#28-how-do-you-show-the-result-of-a-mutation-in-the-ui)
- [29: What does the __typename field look like in a result?](#29-what-does-the-__typename-field-look-like-in-a-result)
- [30: What does the networkStatus value tell you?](#30-what-does-the-networkstatus-value-tell-you)
- [31: How do you poll data on an interval?](#31-how-do-you-poll-data-on-an-interval)
- [32: What is an ApolloLink?](#32-what-is-an-apollolink)
- [33: What does HttpLink do?](#33-what-does-httplink-do)
- [34: How do you send an authorization header with each request?](#34-how-do-you-send-an-authorization-header-with-each-request)
- [35: How do you combine links?](#35-how-do-you-combine-links)
- [36: What is the query document?](#36-what-is-the-query-document)
- [37: What does the operation name do?](#37-what-does-the-operation-name-do)
- [38: Can you use fragments with Apollo Client?](#38-can-you-use-fragments-with-apollo-client)
- [39: What is the Apollo Client Devtools?](#39-what-is-the-apollo-client-devtools)
- [40: What is the difference between data and previousData in useQuery?](#40-what-is-the-difference-between-data-and-previousdata-in-usequery)
- [41: How do you read data from the cache without a query?](#41-how-do-you-read-data-from-the-cache-without-a-query)
- [42: How do you write data into the cache directly?](#42-how-do-you-write-data-into-the-cache-directly)
- [43: What does cache.evict do?](#43-what-does-cacheevict-do)
- [44: What is the difference between client.query and the useQuery hook?](#44-what-is-the-difference-between-clientquery-and-the-usequery-hook)
- [45: What does client.mutate do?](#45-what-does-clientmutate-do)
- [46: How do you clear the cache when a user logs out?](#46-how-do-you-clear-the-cache-when-a-user-logs-out)
- [47: What does the errorPolicy option do?](#47-what-does-the-errorpolicy-option-do)
- [48: What is the default error policy in Apollo Client?](#48-what-is-the-default-error-policy-in-apollo-client)
- [49: How do you load the next page of a list?](#49-how-do-you-load-the-next-page-of-a-list)
- [50: Why do React components using Apollo hooks need to be inside ApolloProvider?](#50-why-do-react-components-using-apollo-hooks-need-to-be-inside-apolloprovider)

### Moderate Questions (51-100)

- [51: What is a type policy in InMemoryCache?](#51-what-is-a-type-policy-in-inmemorycache)
- [52: How do you use a different field as the cache ID?](#52-how-do-you-use-a-different-field-as-the-cache-id)
- [53: How do you stop a type from being stored as a separate object?](#53-how-do-you-stop-a-type-from-being-stored-as-a-separate-object)
- [54: What does a field policy do?](#54-what-does-a-field-policy-do)
- [55: How do you compute a value from other cached fields?](#55-how-do-you-compute-a-value-from-other-cached-fields)
- [56: What does keyArgs do in a field policy?](#56-what-does-keyargs-do-in-a-field-policy)
- [57: How do you merge pages of a list in the cache?](#57-how-do-you-merge-pages-of-a-list-in-the-cache)
- [58: What is offsetLimitPagination?](#58-what-is-offsetlimitpagination)
- [59: What is relayStylePagination?](#59-what-is-relaystylepagination)
- [60: What does fetchMore do with the result?](#60-what-does-fetchmore-do-with-the-result)
- [61: How do you update a cached object after a mutation without refetching?](#61-how-do-you-update-a-cached-object-after-a-mutation-without-refetching)
- [62: When should you use the update function in useMutation?](#62-when-should-you-use-the-update-function-in-usemutation)
- [63: How do you add a new item to a list in the cache after a mutation?](#63-how-do-you-add-a-new-item-to-a-list-in-the-cache-after-a-mutation)
- [64: What does cache.modify do?](#64-what-does-cachemodify-do)
- [65: What is refetchQueries in useMutation?](#65-what-is-refetchqueries-in-usemutation)
- [66: What does awaitRefetchQueries do?](#66-what-does-awaitrefetchqueries-do)
- [67: What is optimisticResponse?](#67-what-is-optimisticresponse)
- [68: Why must an optimistic response include __typename and id?](#68-why-must-an-optimistic-response-include-__typename-and-id)
- [69: How do you update a query that has its own variables after a mutation?](#69-how-do-you-update-a-query-that-has-its-own-variables-after-a-mutation)
- [70: What is the difference between cache.readQuery and cache.readFragment?](#70-what-is-the-difference-between-cachereadquery-and-cachereadfragment)
- [71: What does useFragment do?](#71-what-does-usefragment-do)
- [72: How do you subscribe to real-time data?](#72-how-do-you-subscribe-to-real-time-data)
- [73: How do you set up WebSocket subscriptions with Apollo Client?](#73-how-do-you-set-up-websocket-subscriptions-with-apollo-client)
- [74: What does ApolloLink.split do?](#74-what-does-apollolinksplit-do)
- [75: What is subscribeToMore?](#75-what-is-subscribetomore)
- [76: How do you store local UI state in Apollo Client?](#76-how-do-you-store-local-ui-state-in-apollo-client)
- [77: What does the @client directive do?](#77-what-does-the-client-directive-do)
- [78: When should you not use Apollo Client for local state?](#78-when-should-you-not-use-apollo-client-for-local-state)
- [79: What is a CombinedGraphQLErrors error?](#79-what-is-a-combinedgraphqlerrors-error)
- [80: What is a ServerError in Apollo Client 4?](#80-what-is-a-servererror-in-apollo-client-4)
- [81: Why did ApolloError go away in Apollo Client 4?](#81-why-did-apolloerror-go-away-in-apollo-client-4)
- [82: How do you handle a 401 response in a global way?](#82-how-do-you-handle-a-401-response-in-a-global-way)
- [83: How do you retry failed requests?](#83-how-do-you-retry-failed-requests)
- [84: What is BatchHttpLink?](#84-what-is-batchhttplink)
- [85: How do you type useQuery with TypeScript?](#85-how-do-you-type-usequery-with-typescript)
- [86: What is GraphQL Code Generator used for with Apollo Client?](#86-what-is-graphql-code-generator-used-for-with-apollo-client)
- [87: How do you test a component that uses useQuery?](#87-how-do-you-test-a-component-that-uses-usequery)
- [88: What is a common mistake with MockedProvider?](#88-what-is-a-common-mistake-with-mockedprovider)
- [89: What is useSuspenseQuery?](#89-what-is-usesuspensequery)
- [90: When should you choose useSuspenseQuery over useQuery?](#90-when-should-you-choose-usesuspensequery-over-usequery)
- [91: What is skipToken?](#91-what-is-skiptoken)
- [92: How do you start and stop polling in a component?](#92-how-do-you-start-and-stop-polling-in-a-component)
- [93: What does nextFetchPolicy do?](#93-what-does-nextfetchpolicy-do)
- [94: How do you change the variables of a query while keeping the old data visible?](#94-how-do-you-change-the-variables-of-a-query-while-keeping-the-old-data-visible)
- [95: How do you avoid race conditions when a search input changes quickly?](#95-how-do-you-avoid-race-conditions-when-a-search-input-changes-quickly)
- [96: What does the default options object on ApolloClient do?](#96-what-does-the-default-options-object-on-apolloclient-do)
- [97: How do you persist the Apollo cache across page reloads?](#97-how-do-you-persist-the-apollo-cache-across-page-reloads)
- [98: What does cache.identify do?](#98-what-does-cacheidentify-do)
- [99: What is deduplication in Apollo Client?](#99-what-is-deduplication-in-apollo-client)
- [100: How do you use persisted queries?](#100-how-do-you-use-persisted-queries)

### Advanced Questions (101-150)

- [101: How does a query result flow through Apollo Client from start to finish?](#101-how-does-a-query-result-flow-through-apollo-client-from-start-to-finish)
- [102: What is an ObservableQuery?](#102-what-is-an-observablequery)
- [103: How does the cache decide if a query is complete?](#103-how-does-the-cache-decide-if-a-query-is-complete)
- [104: What does returnPartialData do?](#104-what-does-returnpartialdata-do)
- [105: How do read functions interact with the cache's result caching?](#105-how-do-read-functions-interact-with-the-caches-result-caching)
- [106: What does the merge function have to be careful about?](#106-what-does-the-merge-function-have-to-be-careful-about)
- [107: How does cache garbage collection work?](#107-how-does-cache-garbage-collection-work)
- [108: What is the difference between cache.evict and cache.gc?](#108-what-is-the-difference-between-cacheevict-and-cachegc)
- [109: How do you handle a cache that grows too large in a long session?](#109-how-do-you-handle-a-cache-that-grows-too-large-in-a-long-session)
- [110: How does the dataState value help with partial and streamed results?](#110-how-does-the-datastate-value-help-with-partial-and-streamed-results)
- [111: What is @defer and how does Apollo Client handle it?](#111-what-is-defer-and-how-does-apollo-client-handle-it)
- [112: How do you cancel an in-flight request when a component unmounts?](#112-how-do-you-cancel-an-in-flight-request-when-a-component-unmounts)
- [113: Why does StrictMode cause a double subscription problem with manual observers?](#113-why-does-strictmode-cause-a-double-subscription-problem-with-manual-observers)
- [114: How do you swap the link chain at runtime?](#114-how-do-you-swap-the-link-chain-at-runtime)
- [115: How does a custom link pass a request and read the response?](#115-how-does-a-custom-link-pass-a-request-and-read-the-response)
- [116: How do you use Apollo Client with Next.js server rendering?](#116-how-do-you-use-apollo-client-with-nextjs-server-rendering)
- [117: What is the risk of a single shared Apollo Client on the server?](#117-what-is-the-risk-of-a-single-shared-apollo-client-on-the-server)
- [118: How do you prefetch data for a server-rendered page?](#118-how-do-you-prefetch-data-for-a-server-rendered-page)
- [119: How does the cache handle union and interface types?](#119-how-does-the-cache-handle-union-and-interface-types)
- [120: What is the difference between fragment matching and possibleTypes?](#120-what-is-the-difference-between-fragment-matching-and-possibletypes)
- [121: How do you handle partial errors with some fields missing?](#121-how-do-you-handle-partial-errors-with-some-fields-missing)
- [122: How does Apollo Client handle file uploads?](#122-how-does-apollo-client-handle-file-uploads)
- [123: How does client.refetchQueries differ from the refetchQueries option?](#123-how-does-clientrefetchqueries-differ-from-the-refetchqueries-option)
- [124: What is the purpose of cache.batch?](#124-what-is-the-purpose-of-cachebatch)
- [125: How do you keep a field out of reactive updates?](#125-how-do-you-keep-a-field-out-of-reactive-updates)
- [126: How do you design a mutation so the cache stays correct?](#126-how-do-you-design-a-mutation-so-the-cache-stays-correct)
- [127: What is the risk of optimistic updates when the server rejects a change?](#127-what-is-the-risk-of-optimistic-updates-when-the-server-rejects-a-change)
- [128: How do you handle the case where a mutation succeeds on the server but the response is lost?](#128-how-do-you-handle-the-case-where-a-mutation-succeeds-on-the-server-but-the-response-is-lost)
- [129: How do you set up a token refresh that does not break in-flight requests?](#129-how-do-you-set-up-a-token-refresh-that-does-not-break-in-flight-requests)
- [130: How do you keep the auth token out of the cache?](#130-how-do-you-keep-the-auth-token-out-of-the-cache)
- [131: How do you protect a GraphQL server from expensive queries sent by a client?](#131-how-do-you-protect-a-graphql-server-from-expensive-queries-sent-by-a-client)
- [132: What is the role of the InMemoryCache result caching for performance?](#132-what-is-the-role-of-the-inmemorycache-result-caching-for-performance)
- [133: How do you avoid unnecessary re-renders with useQuery?](#133-how-do-you-avoid-unnecessary-re-renders-with-usequery)
- [134: What is the difference between useQuery and watchQuery with fetchPolicy cache-only?](#134-what-is-the-difference-between-usequery-and-watchquery-with-fetchpolicy-cache-only)
- [135: How does the fetchPolicy standby option help?](#135-how-does-the-fetchpolicy-standby-option-help)
- [136: How do you handle the case where two queries write different fields to the same object?](#136-how-do-you-handle-the-case-where-two-queries-write-different-fields-to-the-same-object)
- [137: How do you design a field with arguments in the cache?](#137-how-do-you-design-a-field-with-arguments-in-the-cache)
- [138: What is the problem with storing non-normalized lists in the cache?](#138-what-is-the-problem-with-storing-non-normalized-lists-in-the-cache)
- [139: How do you handle schema changes that remove a field from a cached type?](#139-how-do-you-handle-schema-changes-that-remove-a-field-from-a-cached-type)
- [140: How do you test optimistic updates?](#140-how-do-you-test-optimistic-updates)
- [141: How do you test a component that uses useSuspenseQuery?](#141-how-do-you-test-a-component-that-uses-usesuspensequery)
- [142: How do you run multiple Apollo clients in one app?](#142-how-do-you-run-multiple-apollo-clients-in-one-app)
- [143: How do you handle a GraphQL server that sends the same object with different IDs in different responses?](#143-how-do-you-handle-a-graphql-server-that-sends-the-same-object-with-different-ids-in-different-responses)
- [144: What does the Apollo client do when two operations use the same name?](#144-what-does-the-apollo-client-do-when-two-operations-use-the-same-name)
- [145: How do you stop a query from running on every render?](#145-how-do-you-stop-a-query-from-running-on-every-render)
- [146: What is a good way to organize Apollo Client code in a large React app?](#146-what-is-a-good-way-to-organize-apollo-client-code-in-a-large-react-app)
- [147: How do you migrate from Apollo Client 3 to Apollo Client 4?](#147-how-do-you-migrate-from-apollo-client-3-to-apollo-client-4)
- [148: What should you check when Apollo Client sends the same query many times?](#148-what-should-you-check-when-apollo-client-sends-the-same-query-many-times)
- [149: How do you handle partial failures in a batched request?](#149-how-do-you-handle-partial-failures-in-a-batched-request)
- [150: When would you choose not to use Apollo Client for a GraphQL app?](#150-when-would-you-choose-not-to-use-apollo-client-for-a-graphql-app)

---

# Easy Questions (1-50)

## 1: What is Apollo Client?

Apollo Client is a GraphQL client for JavaScript apps. It sends GraphQL queries and mutations to a server, stores the results in a normalized cache, and gives your UI the data and loading state. In React apps it is used with a set of hooks such as `useQuery` and `useMutation`.

## 2: What does the GraphQL server give Apollo Client that a REST client does not?

GraphQL lets the client ask for exactly the fields it needs in one request. Apollo Client sends those queries, reads the response shape, and uses the query document to know which fields to cache. This means the client can update many components from one response without writing custom code for each endpoint.

## 3: How do you install Apollo Client for React?

Install the client package and the `graphql` package, which Apollo Client uses to parse queries. Apollo Client 4 also needs RxJS as a peer dependency.

```bash
npm install @apollo/client graphql rxjs
```

## 4: What does the ApolloClient class do?

`ApolloClient` is the central object. It holds the cache, the link chain that sends requests, and default options. You create one instance for your app and pass it to the React tree.

```js
import { ApolloClient, InMemoryCache, HttpLink } from "@apollo/client";

const client = new ApolloClient({
  link: new HttpLink({ uri: "https://example.com/graphql" }),
  cache: new InMemoryCache(),
});
```

## 5: How do you give Apollo Client to a React app?

Wrap the root of the app in `ApolloProvider`. Import it from `@apollo/client/react` in Apollo Client 4. Every hook below the provider uses that client.

```jsx
import { ApolloProvider } from "@apollo/client/react";
import { client } from "./apollo-client";

export function App() {
  return (
    <ApolloProvider client={client}>
      <Page />
    </ApolloProvider>
  );
}
```

## 6: How do you run a query in a React component?

Use the `useQuery` hook from `@apollo/client/react`. Pass the query document made with `gql`. The hook returns `data`, `loading` and `error`.

```jsx
import { gql } from "@apollo/client";
import { useQuery } from "@apollo/client/react";

const GET_BOOKS = gql`
  query GetBooks {
    books {
      id
      title
    }
  }
`;

export function BookList() {
  const { data, loading, error } = useQuery(GET_BOOKS);

  if (loading) return <p>Loading...</p>;
  if (error) return <p>Something went wrong.</p>;

  return (
    <ul>
      {data.books.map((book) => (
        <li key={book.id}>{book.title}</li>
      ))}
    </ul>
  );
}
```

## 7: What is the gql function?

`gql` is a template tag that parses a GraphQL query string into a document object. Apollo Client needs that parsed document to send the request and to read the result. Writing the query as a plain string does not work with the hooks.

## 8: What does the loading value from useQuery mean?

`loading` is `true` while the first request for that query is in flight, and it is `false` once the result or an error arrives. Use it to show a placeholder. When you refetch later, `loading` can stay false while `networkStatus` changes, so check `networkStatus` if you need to tell a refetch apart from the first load.

## 9: What is the error value from useQuery?

`error` holds the error when the request fails. It can contain GraphQL errors returned by the server, or network errors if the request never got a usable response. With the default error policy, `data` is not set when there are GraphQL errors.

## 10: How do you pass variables to a query?

Declare the variables in the query with a `$` prefix and pass a `variables` object to the hook. Apollo Client sends the variables as a separate JSON field, not as text inside the query string.

```jsx
const GET_BOOK = gql`
  query GetBook($id: ID!) {
    book(id: $id) {
      id
      title
    }
  }
`;

function BookDetail({ id }) {
  const { data } = useQuery(GET_BOOK, { variables: { id } });
  return <h1>{data?.book.title}</h1>;
}
```

## 11: What does the optional chaining on data do in the examples?

The first render usually has no data yet, so `data` is `undefined`. Writing `data?.book.title` avoids a crash before the result arrives. Many developers combine this with the `loading` check.

## 12: How do you run a mutation?

Use `useMutation`. It returns a tuple: a function that runs the mutation and an object with `loading`, `error` and `data`. The function does not run on render, only when you call it.

```jsx
import { useMutation } from "@apollo/client/react";

const ADD_BOOK = gql`
  mutation AddBook($title: String!) {
    addBook(title: $title) {
      id
      title
    }
  }
`;

function AddBookForm() {
  const [addBook, { loading }] = useMutation(ADD_BOOK);

  return (
    <button
      disabled={loading}
      onClick={() => addBook({ variables: { title: "New book" } })}
    >
      Add book
    </button>
  );
}
```

## 13: What is the difference between a query and a mutation in Apollo Client?

A query reads data and runs automatically when a component mounts with `useQuery`. A mutation changes data on the server and runs only when you call the function returned by `useMutation`. Mutations usually also update the cache, either by returning the changed object or by using the `update` option.

## 14: What is the cache in Apollo Client?

The cache is an in-memory store of query results. When a response arrives, Apollo Client saves the objects in the cache. The next time a query needs the same data, the cache can answer it without a network request, depending on the fetch policy.

## 15: Which cache class does Apollo Client use by default?

`InMemoryCache` is the standard cache. You create it with `new InMemoryCache()` and pass it to the `ApolloClient` constructor under the `cache` option. The cache is required for the client to work.

## 16: What is normalization in the Apollo cache?

Normalization means the cache stores each object once, under a key built from its type name and ID, such as `Book:1`. Query results point to those objects by reference. When one object changes in a mutation response, every query that uses it updates on its own.

## 17: How does the cache know which objects have an ID?

By default, the cache looks for an `id` or `_id` field on each object and combines it with the `__typename` field to make the key. If an object uses a different field name, you set `keyFields` in `typePolicies`. The `__typename` field is added to queries automatically by Apollo Client.

## 18: Why does Apollo Client add the typename field to queries?

The cache needs `__typename` to tell object types apart and to build the normalized key. The `addTypename` option of `InMemoryCache` is on by default, so the client adds the field to your queries. You should not turn it off unless you have a special reason.

## 19: What does the fetchPolicy option do?

`fetchPolicy` controls whether a query reads from the cache, the network, or both. The default is `cache-first`, which reads from the cache when the data is there and goes to the network otherwise. Other values include `cache-and-network`, `network-only`, `cache-only`, and `no-cache`.

## 20: When would you use cache-and-network?

Use `cache-and-network` when you want to show cached data right away and also refresh it from the server. The component renders the cached result first, then updates when the network response arrives. It suits lists or dashboards where stale data is fine for a moment.

## 21: What does network-only do?

`network-only` always sends a request to the server and does not use the cache as the first answer. The response is still written to the cache afterwards. Use it when the data must be fresh on every visit.

## 22: What does the skip option do in useQuery?

`skip: true` tells `useQuery` not to run the query yet. The hook returns `loading` as false and `data` as `undefined`. A common use is to wait until a value is ready, such as a user ID from a login state.

```jsx
const { data } = useQuery(GET_PROFILE, {
  variables: { id: userId },
  skip: !userId,
});
```

## 23: What is useLazyQuery used for?

`useLazyQuery` runs a query only when you call it, for example after a button click or a form submit. It returns a tuple of a function and a result object. It is useful when the query should not run on mount.

```jsx
import { useLazyQuery } from "@apollo/client/react";

function Search() {
  const [runSearch, { data, loading }] = useLazyQuery(SEARCH_BOOKS);

  return (
    <>
      <button onClick={() => runSearch({ variables: { term: "react" } })}>
        Search
      </button>
      {loading && <p>Searching...</p>}
      {data && <p>Found {data.searchBooks.length} books</p>}
    </>
  );
}
```

## 24: What does the refetch function do?

`refetch` runs the same query again with the current variables, or with new variables if you pass them. It returns a promise with the result. It is useful after an action that changes data outside Apollo, such as a file upload.

## 25: What does the variables object look like in a mutation?

It has the same shape as in a query: the keys match the `$variable` names in the mutation. Apollo Client sends the values as JSON with the request, so you can pass strings, numbers, booleans, arrays and objects that match the input types.

## 26: What is the onCompleted option in useMutation?

`onCompleted` is a callback that runs after the mutation succeeds. It receives the mutation result data. Use it to show a message, close a dialog or navigate to another page.

## 27: What is the onError option in useMutation?

`onError` runs when the mutation fails. It receives the error object. You can use it to show an error message near the form. Without it, the error still appears in the `error` value returned by the hook.

## 28: How do you show the result of a mutation in the UI?

Return the object you changed in the mutation response with the fields the UI needs. Apollo Client updates the cached object, and every component that reads that object re-renders. This often means you do not need to write extra code to update the screen.

## 29: What does the __typename field look like in a result?

It is a string such as `"Book"` or `"Author"` that names the type of an object. You can ask for it in a query, and Apollo Client adds it for you in most cases. Use it to tell union or interface members apart in your UI.

## 30: What does the networkStatus value tell you?

`networkStatus` is a number that describes the state of a query, such as ready, loading, refetching, fetching more or polling. Apollo Client exports an enum called `NetworkStatus` for the values. It is more detailed than the `loading` flag.

## 31: How do you poll data on an interval?

Use the `pollInterval` option in `useQuery` with a number of milliseconds. Apollo Client sends the query again on that schedule. Set it to `0` or remove it to stop polling.

```jsx
const { data } = useQuery(GET_ORDERS, { pollInterval: 5000 });
```

## 32: What is an ApolloLink?

An `ApolloLink` is a piece of code that handles a GraphQL operation on its way to the server. Links run in a chain. Each link can change the request, add headers, handle errors or read the response. `HttpLink` is the link that sends the request over HTTP.

## 33: What does HttpLink do?

`HttpLink` sends GraphQL operations to a URL with `fetch`. Set the endpoint with the `uri` option. You can also pass `headers` and `credentials` options to send cookies or extra headers.

```js
const link = new HttpLink({
  uri: "https://example.com/graphql",
  credentials: "include",
});
```

## 34: How do you send an authorization header with each request?

Create a custom link that adds the header to `operation.setContext`. Each link gets the operation and a `forward` function that passes the request on. Call `forward(operation)` at the end.

```js
import { ApolloLink } from "@apollo/client";

const authLink = new ApolloLink((operation, forward) => {
  const token = localStorage.getItem("token");
  operation.setContext(({ headers = {} }) => ({
    headers: {
      ...headers,
      authorization: token ? `Bearer ${token}` : "",
    },
  }));
  return forward(operation);
});
```

## 35: How do you combine links?

Use `ApolloLink.from` with an array of links. The order matters because the first link in the array runs first. The last link should normally be the terminating link, such as `HttpLink`.

```js
const link = ApolloLink.from([authLink, new HttpLink({ uri: "/graphql" })]);
```

## 36: What is the query document?

It is the parsed GraphQL query, created by `gql`. It describes the operation name, the variables, and the fields you want. Apollo Client uses it to build the request and to know which fields to store in the cache.

## 37: What does the operation name do?

The operation name is the word after `query` or `mutation`, such as `GetBooks`. It is sent with the request and shows up in server logs and in the Apollo Client Devtools. Naming each operation makes debugging easier.

## 38: Can you use fragments with Apollo Client?

Yes. A fragment groups fields for one type so you can reuse them in many queries. Apollo Client supports named fragments and spreads them in `gql` strings. A component can also use `useFragment` to read a fragment from the cache.

```js
const BOOK_FIELDS = gql`
  fragment BookFields on Book {
    id
    title
  }
`;

const GET_BOOKS = gql`
  query GetBooks {
    books {
      ...BookFields
    }
  }
  ${BOOK_FIELDS}
`;
```

## 39: What is the Apollo Client Devtools?

It is a browser extension for Chrome and Firefox that lets you see the cache, the active queries and the mutations. It helps you check whether a query returned the data you expected and whether the cache has the right objects. Use it in development only.

## 40: What is the difference between data and previousData in useQuery?

`data` is the latest result for the current variables. `previousData` holds the last result before a variables change. It is useful for keeping the old UI on screen while new data loads, so the page does not flash empty.

## 41: How do you read data from the cache without a query?

Use `client.readQuery` or `cache.readQuery` with the same query document and variables. It returns the cached data or `null` when the cache does not have all the fields. It does not send a network request.

```js
const data = client.readQuery({
  query: GET_BOOKS,
});
```

## 42: How do you write data into the cache directly?

Use `cache.writeQuery` with a query and the data object. The cache stores the data as if it came from the server. This is useful for seeding the cache or for updating a list after a change that did not come from Apollo.

## 43: What does cache.evict do?

`cache.evict` removes an object or a field from the cache. Call `cache.gc()` after evicting to remove objects that nothing references any more. Queries that need the removed data will fetch it from the network again.

## 44: What is the difference between client.query and the useQuery hook?

`useQuery` is for React components. It subscribes to updates and re-renders when the data changes. `client.query` is a one-time call that returns a promise. It is useful outside components, such as in a route loader or in a utility function.

## 45: What does client.mutate do?

`client.mutate` runs a mutation directly on the client and returns a promise with the result. Use it in code that is not a React component. Components usually use `useMutation` instead.

## 46: How do you clear the cache when a user logs out?

Call `client.clearStore()` to empty the cache without refetching anything. Call `client.resetStore()` to empty the cache and then refetch the queries that are still active, which is only useful when you keep those screens mounted. Also clear any tokens you store.

## 47: What does the errorPolicy option do?

`errorPolicy` decides what happens when the server returns GraphQL errors together with some data. The default, `none`, sets `error` and leaves `data` empty. The value `all` keeps both the partial data and the error, and `ignore` hides the error and keeps the data.

## 48: What is the default error policy in Apollo Client?

The default is `none`. If the response has any GraphQL error, Apollo Client treats the whole result as failed. Set `errorPolicy: "all"` on a query when a partly working page is better than an error page.

## 49: How do you load the next page of a list?

Call `fetchMore` from the result of `useQuery`, passing the variables for the next page, such as a cursor or an offset. The new items need to be merged with the existing list, which is done with a type policy in the cache. Show a button or a spinner while `fetchMore` is running. This is covered in more detail in the moderate section.

## 50: Why do React components using Apollo hooks need to be inside ApolloProvider?

The hooks read the client from React context. If there is no provider above the component, `useQuery` throws an error that says no client was found. Put `ApolloProvider` near the root of the app, above any component that uses Apollo.

# Moderate Questions (51-100)

## 51: What is a type policy in InMemoryCache?

A type policy is a setting for one GraphQL type that changes how the cache stores or reads it. You define them in the `typePolicies` option of `InMemoryCache`. Common uses are choosing the key fields, merging list results and reading computed fields.

```js
const cache = new InMemoryCache({
  typePolicies: {
    Book: {
      keyFields: ["isbn"],
    },
  },
});
```

## 52: How do you use a different field as the cache ID?

Set `keyFields` for that type in `typePolicies`. The value is an array of field names. The cache uses those values, together with the type name, to build the key. This is needed when an object has no `id` field or when its ID is not unique across types.

## 53: How do you stop a type from being stored as a separate object?

Set `keyFields: false` for the type. The cache then stores it inside its parent object and does not give it a normalized key. This suits small value objects such as an address or a money amount.

## 54: What does a field policy do?

A field policy changes how one field is read or written. You set it under `fields` inside a type policy. It can have a `read` function that computes a value from other fields, and a `merge` function that controls how new data combines with stored data.

## 55: How do you compute a value from other cached fields?

Add a `read` function in a field policy. The function receives the stored value and options that include the cache. Return the computed value, for example a full name built from first and last name.

```js
const cache = new InMemoryCache({
  typePolicies: {
    User: {
      fields: {
        fullName: {
          read(_, { readField }) {
            return `${readField("firstName")} ${readField("lastName")}`;
          },
        },
      },
    },
  },
});
```

## 56: What does keyArgs do in a field policy?

`keyArgs` tells the cache which arguments of a field make it a different result. For example, a `books` field with a `category` argument and a `page` argument can use only `["category"]` as its key args. Then pages of the same category share one cache entry, and the merge function combines them.

## 57: How do you merge pages of a list in the cache?

Write a `merge` function in the field policy for the list. The function gets the existing list and the incoming list and returns the combined array. Pair it with `keyArgs` so the cache treats the list as one entry.

```js
const cache = new InMemoryCache({
  typePolicies: {
    Query: {
      fields: {
        books: {
          keyArgs: ["category"],
          merge(existing = [], incoming, { args }) {
            const offset = args?.offset ?? 0;
            const merged = existing.slice();
            for (let i = 0; i < incoming.length; i++) {
              merged[offset + i] = incoming[i];
            }
            return merged;
          },
        },
      },
    },
  },
});
```

## 58: What is offsetLimitPagination?

It is a helper from `@apollo/client/utilities` that builds the `keyArgs` and `merge` functions for offset and limit paging. You add it to a field policy so you do not have to write the merge logic yourself. It works best for lists that use simple offsets.

## 59: What is relayStylePagination?

It is a helper from `@apollo/client/utilities` for connections that follow the Relay cursor spec, with `edges`, `pageInfo` and `endCursor` fields. It merges the edges from each page in order. Use it with `fetchMore` and the `after` cursor argument.

## 60: What does fetchMore do with the result?

`fetchMore` sends a query with new variables and writes the result into the cache. Because the field policy merges the new items with the old ones, the existing `useQuery` result updates with the longer list. You do not need to set `data` yourself.

```jsx
const { data, fetchMore } = useQuery(GET_BOOKS, {
  variables: { category: "tech", offset: 0, limit: 10 },
});

function loadMore() {
  fetchMore({
    variables: { offset: data.books.length },
  });
}
```

## 61: How do you update a cached object after a mutation without refetching?

Return the changed object from the mutation with the same ID and the new fields. Apollo Client writes it into the cache and updates every query that uses it. This is the simplest approach, and it needs the mutation to return the `id` and `__typename`.

## 62: When should you use the update function in useMutation?

Use `update` when the mutation result does not contain enough data to fix the cache, for example when you add a new item to a list. The function receives the cache and the result. You use `cache.modify` or `cache.writeQuery` inside it to add the new item.

## 63: How do you add a new item to a list in the cache after a mutation?

Use `cache.modify` in the `update` option. Target the list field on `ROOT_QUERY` and add a reference to the new object. Use `cache.writeFragment` or the mutation result to store the new object first.

```jsx
const [addBook] = useMutation(ADD_BOOK, {
  update(cache, { data }) {
    cache.modify({
      fields: {
        books(existing = []) {
          const newRef = cache.writeFragment({
            data: data.addBook,
            fragment: gql`
              fragment NewBook on Book {
                id
                title
              }
            `,
          });
          return [...existing, newRef];
        },
      },
    });
  },
});
```

## 64: What does cache.modify do?

`cache.modify` changes the stored value of one or more fields on one object. You pass the object ID and a map of field names to functions. Each function gets the current value and returns the new one. Use `DELETE` to remove a field value from the cache.

## 65: What is refetchQueries in useMutation?

`refetchQueries` runs one or more queries again after the mutation finishes. You can pass query documents, operation names or a function. It is simple, but it sends extra network requests, so use it when updating the cache is hard.

```jsx
const [deleteBook] = useMutation(DELETE_BOOK, {
  refetchQueries: [{ query: GET_BOOKS }],
  awaitRefetchQueries: true,
});
```

## 66: What does awaitRefetchQueries do?

When it is `true`, the mutation promise waits until the refetched queries finish before it resolves. This helps when the next step needs the new data, such as closing a dialog only after the list has refreshed.

## 67: What is optimisticResponse?

`optimisticResponse` is a fake result that Apollo Client writes into the cache before the server replies. The UI updates right away, and when the real response arrives, the cache is replaced with it. If the mutation fails, the optimistic change is removed.

```jsx
const [toggleLike] = useMutation(TOGGLE_LIKE, {
  variables: { id: post.id },
  optimisticResponse: {
    toggleLike: {
      __typename: "Post",
      id: post.id,
      liked: !post.liked,
    },
  },
});
```

## 68: Why must an optimistic response include __typename and id?

The cache uses those two fields to find the object it should update. Without them, the cache cannot match the fake result to the real object, so the UI will not change. The shape must also match the mutation's selection set.

## 69: How do you update a query that has its own variables after a mutation?

Use `cache.readQuery` and `cache.writeQuery` with the same query and the same variables the query used. Read the data, change it, and write it back. Make sure the variables match exactly, or the cache will write to a different entry.

## 70: What is the difference between cache.readQuery and cache.readFragment?

`readQuery` reads a full query result, and it returns `null` if any field is missing. `readFragment` reads only the fields in one fragment for one object, given its cache ID. Fragments are better for shared UI pieces because they need fewer fields to be in the cache.

## 71: What does useFragment do?

`useFragment` is a hook that reads a fragment for an object that a parent gave you. It returns the fields and updates when the cache changes. It helps a child component get its data without a query of its own.

```jsx
import { useFragment } from "@apollo/client/react";

const BOOK_CARD = gql`
  fragment BookCard on Book {
    id
    title
    author
  }
`;

function BookCard({ book }) {
  const { data } = useFragment({ fragment: BOOK_CARD, from: book });
  return (
    <p>
      {data.title} by {data.author}
    </p>
  );
}
```

## 72: How do you subscribe to real-time data?

Use `useSubscription` with a subscription document. The server pushes updates over a transport, usually WebSockets. Apollo Client sends each event to the hook, and the hook returns the latest `data`. Subscriptions need a link that supports them, which is not the plain `HttpLink`.

## 73: How do you set up WebSocket subscriptions with Apollo Client?

Create a `GraphQLWsLink` with a client from the `graphql-ws` package. Use `ApolloLink.split` to send subscription operations to the WebSocket link and everything else to `HttpLink`.

```js
import { ApolloLink, HttpLink } from "@apollo/client";
import { getMainDefinition } from "@apollo/client/utilities";
import { GraphQLWsLink } from "@apollo/client/link/subscriptions";
import { createClient } from "graphql-ws";

const httpLink = new HttpLink({ uri: "/graphql" });
const wsLink = new GraphQLWsLink(
  createClient({ url: "ws://localhost:4000/graphql" }),
);

const link = ApolloLink.split(
  ({ query }) => {
    const def = getMainDefinition(query);
    return (
      def.kind === "OperationDefinition" && def.operation === "subscription"
    );
  },
  wsLink,
  httpLink,
);
```

## 74: What does ApolloLink.split do?

It picks one of two links for each operation. You give it a test function that returns true or false, the link for true, and the link for false. It is the usual way to send subscriptions over WebSockets and queries over HTTP.

## 75: What is subscribeToMore?

`subscribeToMore` is a method on the result of `useQuery`. It opens a subscription that updates the cached query result when events arrive. It is useful when a query already exists and you want live changes added to it.

## 76: How do you store local UI state in Apollo Client?

You can use reactive variables made with `makeVar`. A reactive variable holds a value, and any query that reads it updates when it changes. You can also add client-only fields to the cache with type policies and mark them with the `@client` directive in a query.

```js
import { makeVar, InMemoryCache } from "@apollo/client";

export const cartOpenVar = makeVar(false);

export const cache = new InMemoryCache({
  typePolicies: {
    Query: {
      fields: {
        isCartOpen: {
          read() {
            return cartOpenVar();
          },
        },
      },
    },
  },
});
```

## 77: What does the @client directive do?

It tells Apollo Client to resolve a field locally instead of sending it to the server. The field must be defined in the cache, usually with a type policy or a local resolver. Use it when local state lives in the same query as server data.

## 78: When should you not use Apollo Client for local state?

When the state is only used in one component or one form, plain React state is simpler. Apollo Client is best for state that is shared across many components or that must stay in sync with server data. Using it for every small value adds code for no gain.

## 79: What is a CombinedGraphQLErrors error?

In Apollo Client 4, GraphQL errors from the server are wrapped in a `CombinedGraphQLErrors` object. It holds the array of errors from the response in its `errors` property. Check it with the static `is` method, for example `CombinedGraphQLErrors.is(error)`, rather than with `instanceof` on a generic class.

## 80: What is a ServerError in Apollo Client 4?

`ServerError` is the error for an HTTP response that is not a usable GraphQL response, such as a 500 status with a plain text body. You check it with `ServerError.is(error)`. The error includes the status code, so you can show a message that fits the case.

## 81: Why did ApolloError go away in Apollo Client 4?

Apollo Client 4 split the one `ApolloError` class into more specific error types, so each kind of failure can be checked on its own. Code that used `error.graphQLErrors` or `error.networkError` needs to move to the new error classes. The migration codemod covers many of these changes.

## 82: How do you handle a 401 response in a global way?

Create an error link that looks at the server response and at the error. When the status is 401, clear the session or refresh the token, then retry the operation or send the user to the login page. Doing this in one link keeps the logic out of every component.

## 83: How do you retry failed requests?

Add a retry link from the Apollo link packages. It resends the operation a set number of times with a delay between tries. Only retry operations that are safe to repeat, such as queries, and be careful with mutations that create data.

## 84: What is BatchHttpLink?

`BatchHttpLink` groups operations that run close together into one HTTP request. The server gets an array of operations and returns an array of results. It reduces the number of requests but needs server support for batching.

## 85: How do you type useQuery with TypeScript?

Pass the data and variable types as generics: `useQuery<GetBooksData, GetBooksVars>(GET_BOOKS, { variables })`. Most teams generate these types from the schema with GraphQL Code Generator, so the types stay in sync with the server.

## 86: What is GraphQL Code Generator used for with Apollo Client?

It reads the GraphQL schema and your query documents, then writes TypeScript types for each operation. It can also generate typed hooks. This stops mismatches between a query and the data the component reads, and it catches changed fields at build time.

## 87: How do you test a component that uses useQuery?

Use `MockedProvider` from `@apollo/client/testing/react`. Give it a list of mocks, each with a request (the query and variables) and a result. Render the component inside it and check what shows up after the mocked data arrives.

```jsx
import { MockedProvider } from "@apollo/client/testing/react";

const mocks = [
  {
    request: { query: GET_BOOKS },
    result: {
      data: { books: [{ id: "1", __typename: "Book", title: "Dune" }] },
    },
  },
];

render(
  <MockedProvider mocks={mocks}>
    <BookList />
  </MockedProvider>,
);
```

## 88: What is a common mistake with MockedProvider?

The mock request must match the query and variables the component sends. If the component adds a variable or changes the field list, the mock does not match and the test gets an error about a missing mock. Also include `__typename` in mock results, or the cache will not store them correctly.

## 89: What is useSuspenseQuery?

`useSuspenseQuery` is a hook that works with React Suspense. It suspends the component while the data loads, so you do not check `loading`. The `data` value is always defined when the component renders, and you handle errors with an error boundary.

```jsx
import { Suspense } from "react";
import { useSuspenseQuery } from "@apollo/client/react";

function Books() {
  const { data } = useSuspenseQuery(GET_BOOKS);
  return (
    <ul>
      {data.books.map((b) => (
        <li key={b.id}>{b.title}</li>
      ))}
    </ul>
  );
}

export function Page() {
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <Books />
    </Suspense>
  );
}
```

## 90: When should you choose useSuspenseQuery over useQuery?

Choose it when your app already uses Suspense, for example with streaming or route-level loading. It keeps the components simpler because they only render the loaded state. Use `useQuery` when you need the `loading` flag inside the component or when the UI must stay on screen while data loads.

## 91: What is skipToken?

`skipToken` is a value you pass in place of the query document to skip a query in a type-safe way. It is supported by `useQuery` in Apollo Client 4.0.9 and later. TypeScript then knows the data is defined when the query runs.

```jsx
import { skipToken, useQuery } from "@apollo/client/react";

const { data } = useQuery(
  GET_PROFILE,
  userId ? { variables: { id: userId } } : skipToken,
);
```

## 92: How do you start and stop polling in a component?

Call `startPolling(ms)` and `stopPolling()` on the result object from `useQuery`. This is useful when polling should start after a user action instead of on mount. The `pollInterval` option works for the simpler case.

## 93: What does nextFetchPolicy do?

It sets the fetch policy that a query uses after its first run. For example, `fetchPolicy: "network-only"` with `nextFetchPolicy: "cache-first"` makes the first call go to the server and later re-renders read from the cache. It avoids repeated network calls that a component does not need.

## 94: How do you change the variables of a query while keeping the old data visible?

Change the variables in the hook call. Use `previousData` to keep the last result on screen while the new result loads. Show a small loading indicator, so users know the data is updating.

## 95: How do you avoid race conditions when a search input changes quickly?

Debounce the variable change so the query runs after the user stops typing. Apollo Client also ignores results from older requests for the same query, so the UI shows the latest result. Debouncing still cuts down on requests.

## 96: What does the default options object on ApolloClient do?

`defaultOptions` sets default values for `watchQuery`, `query` and `mutate`. For example, you can set a default `errorPolicy` or `fetchPolicy` for all queries. Individual hook options still override these defaults.

## 97: How do you persist the Apollo cache across page reloads?

Call `cache.extract()` to get a plain object of the cache, save it to `localStorage` or another store, and later pass it to `new InMemoryCache().restore(saved)`. Community packages can handle this for you, but the core API is enough for simple cases. Clear the saved copy when the user logs out.

## 98: What does cache.identify do?

It returns the cache ID for an object, such as `Book:1`, based on its type and key fields. You use it with `cache.evict`, `cache.modify` and `cache.writeFragment` to point at one object. It returns `undefined` if the object has no key fields.

## 99: What is deduplication in Apollo Client?

Deduplication means that when the same query with the same variables runs twice at the same time, Apollo Client sends only one network request. Both callers get the same result. It is on by default through the `queryDeduplication` option of `ApolloClient`.

## 100: How do you use persisted queries?

Persisted queries let the client send a hash of a query instead of the full text. The server keeps a map of hashes to queries, so the request is smaller and the server can allow only known queries. Apollo Client supports this through its persisted queries link, which adds the hash to each request and falls back to the full query when the server does not know the hash yet.

# Advanced Questions (101-150)

## 101: How does a query result flow through Apollo Client from start to finish?

The hook calls `client.watchQuery`, which creates an `ObservableQuery`. The cache is checked first according to the fetch policy. If the network is needed, the request goes through the link chain, the response is written into the cache through the type and field policies, and the cache broadcasts the change to every watcher. The hook then re-renders with the new result.

## 102: What is an ObservableQuery?

It is the object behind a watched query. It holds the current result, the variables, and the methods `refetch`, `fetchMore`, `subscribeToMore` and the polling methods. Hooks wrap it, but you can use it directly outside React with `client.watchQuery` and subscribe with `.subscribe`.

## 103: How does the cache decide if a query is complete?

It walks the query document against the normalized store. If every requested field is there, the result is complete. If some fields are missing, the cache returns nothing for a `cache-first` read and sends a request. `returnPartialData` can change this so partial data is shown while the rest loads.

## 104: What does returnPartialData do?

When it is `true`, `useQuery` can return the fields the cache already has, even if other fields are missing. The result is marked as partial while the network request fills in the rest. Use it for detail views that already have a list item and only need the extra fields loaded.

## 105: How do read functions interact with the cache's result caching?

Apollo Client caches the results of read functions by their inputs. A read function that returns a new object every time can cause extra renders. Return the same object when the inputs have not changed, or use the `canonizeResults` option for list results, which makes equal arrays and objects keep the same identity.

## 106: What does the merge function have to be careful about?

It must not change the existing or incoming objects in place. It should return a new value. The function also has to handle `undefined` for the existing value, which happens the first time a field is written. A merge that mutates the input can produce stale UI because the cache cannot tell that anything changed.

## 107: How does cache garbage collection work?

Objects that no query or reference points to are unreachable. `cache.gc()` removes them, and Apollo Client also runs it at some points after results are written. Retained objects are those reachable from `ROOT_QUERY` or `ROOT_MUTATION` and from other retained objects. Use `cache.retain` when you need to keep an object that nothing else refers to.

## 108: What is the difference between cache.evict and cache.gc?

`evict` removes a specific object or field right away. It does not remove objects that other parts of the cache still point to by reference, unless you also evict those references. `gc` removes every object that nothing points to. Use `evict` for a known item and `gc` for cleanup after a set of changes.

## 109: How do you handle a cache that grows too large in a long session?

Add `keyArgs` to paginated fields so pages of the same list share one entry, and evict data that is no longer shown. Use `cache.gc()` after large changes. Also avoid storing large blobs or raw JSON in the cache, since they make every write slower.

## 110: How does the dataState value help with partial and streamed results?

When a result is still arriving in parts, as with `@defer` or `@stream`, the hook reports that the data is not complete yet. Check the result's `dataState` value, or the `loading` flag for the deferred parts, when the UI should show a placeholder until those parts arrive. Confirm the exact field names in the current docs before you use them.

## 111: What is @defer and how does Apollo Client handle it?

`@defer` marks a fragment that the server may send later, after the rest of the response. Apollo Client supports this incremental delivery. The first chunk arrives with the main fields, and later chunks fill in the deferred parts. Each chunk is merged into the cache as it arrives.

## 112: How do you cancel an in-flight request when a component unmounts?

Apollo Client stops the observer when the component unmounts, but the underlying `fetch` can keep running. To abort the network request, pass an `AbortSignal` through the fetch options that `HttpLink` hands to `fetch`, and call `abort()` on the matching `AbortController` when the component goes away. Note that aborting an in-flight query also turns it into an error result, so handle that case in the UI.

## 113: Why does StrictMode cause a double subscription problem with manual observers?

React StrictMode mounts, unmounts and mounts again in development. If a component subscribes to an observable in `useEffect` without a clean-up function, each mount adds a subscriber. Always return an `unsubscribe` in the effect, or use the hooks, which handle this for you.

## 114: How do you swap the link chain at runtime?

Call `client.setLink(newLink)`. The client uses the new chain for later operations. This is useful after login, when the auth header or the endpoint changes. In-flight requests continue on the old chain, so plan for that.

## 115: How does a custom link pass a request and read the response?

A link function receives `operation` and `forward`. It can change the operation context before calling `forward(operation)`. It can also use `.map` on the returned observable to inspect or change each result. Always return the observable from `forward` so the chain keeps working.

```js
const loggingLink = new ApolloLink((operation, forward) => {
  const start = Date.now();
  return forward(operation).map((result) => {
    console.log(operation.operationName, Date.now() - start, "ms");
    return result;
  });
});
```

## 116: How do you use Apollo Client with Next.js server rendering?

Create a new client for each request on the server, so one user's cache never leaks into another user's page. In the App Router, the official integration package wraps the client with a provider that works with server components and streaming. On the client, keep one shared instance.

## 117: What is the risk of a single shared Apollo Client on the server?

The cache is in memory, so data from one request would be visible to the next request. It can also include one user's auth token. A fresh client per request avoids this, which is why server setup code usually creates a new instance inside the request handler.

## 118: How do you prefetch data for a server-rendered page?

On the server, run the queries before rendering, then send the cache to the browser with `cache.extract()` in a script tag. The browser client restores it with `cache.restore()`. The first render then has the data and does not need another request.

## 119: How does the cache handle union and interface types?

The cache needs to know which types a union or interface can be. You list them in the `possibleTypes` option of `InMemoryCache`. Without it, fragments on the concrete types may not match the stored objects, and some fields come back missing.

```js
const cache = new InMemoryCache({
  possibleTypes: {
    SearchResult: ["Book", "Author"],
  },
});
```

## 120: What is the difference between fragment matching and possibleTypes?

Fragment matching decides if a fragment on an abstract type applies to a stored object. Apollo Client needs `possibleTypes` to answer that for unions and interfaces. If you skip it, the cache may warn about fragments it cannot match and return incomplete data.

## 121: How do you handle partial errors with some fields missing?

Set `errorPolicy: "all"` so the result has both `data` and `errors`. Fields that failed are `null` in `data`, and the error shows which fields failed. Render the good parts and show a message for the rest instead of blanking the whole page.

## 122: How does Apollo Client handle file uploads?

Apollo Client does not include a file upload transport by default. You can send a multipart request with a link that follows the GraphQL multipart request spec, and the server reads each file as a separate part. Mutations with files should use the same link, not a plain JSON body.

## 123: How does client.refetchQueries differ from the refetchQueries option?

The option on `useMutation` runs after one mutation. `client.refetchQueries` is a method you call at any time, for example after a background job finishes. It takes the same kinds of arguments, such as query names or active queries.

## 124: What is the purpose of cache.batch?

`cache.batch` groups several cache writes into one update. Watchers are notified once at the end, which reduces re-renders for large changes. Use it in `update` functions or other places where you change many objects.

## 125: How do you keep a field out of reactive updates?

Use the `@nonreactive` directive on the field in a query. The query still reads the field, but changes to that field do not cause the component to re-render. This helps with large fields that the component does not display on every update.

## 126: How do you design a mutation so the cache stays correct?

Ask the server to return every object the mutation changes, with its `id` and `__typename`, and the fields the UI reads. Also return the parent list or count when a mutation adds or removes items, or handle that in `update`. A mutation that returns only a status string leaves the cache stale.

## 127: What is the risk of optimistic updates when the server rejects a change?

The optimistic layer is removed, so the UI returns to the server state. If the user did several optimistic actions, the rollback has to handle each one in order. Keep optimistic responses close to what the server will send, or the UI will flicker when the real result replaces it.

## 128: How do you handle the case where a mutation succeeds on the server but the response is lost?

The client sees a network error, but the change was saved. The safest fix is to refetch the affected queries, so the UI shows what the server really has. For create actions, you can also send a client-generated ID so a retry does not create a duplicate.

## 129: How do you set up a token refresh that does not break in-flight requests?

Use a link that checks the token before forwarding. If a request returns 401, the error link refreshes the token once and retries the operation. Use a single shared refresh promise, so ten failing requests do not all refresh the token at the same time.

## 130: How do you keep the auth token out of the cache?

The token belongs in the link layer or in a store that is separate from Apollo Client. Do not add it to query variables or to the cache. This keeps it out of the normalized data and out of the devtools view, and it prevents it from being saved by a cache persistence step.

## 131: How do you protect a GraphQL server from expensive queries sent by a client?

That is a server job, and the client cannot fix it. The server can set query depth and complexity limits, use persisted queries to allow only known operations, and apply rate limits. The client can help by avoiding unbounded lists and by using pagination.

## 132: What is the role of the InMemoryCache result caching for performance?

The cache keeps the output of read and merge functions, and it reuses results when the input has not changed. Components that get the same object identity do not re-render. A bad read function that returns new objects defeats this, so keep read functions pure.

## 133: How do you avoid unnecessary re-renders with useQuery?

Select only the fields you need in the query, since a change to any requested field re-renders the component. Split large components so each one reads its own fragment with `useFragment`. Use `@nonreactive` for fields that do not affect the UI.

## 134: What is the difference between useQuery and watchQuery with fetchPolicy cache-only?

`cache-only` reads from the cache and never sends a request. If the data is missing, it returns no data. It is useful for reading shared state that another query has already fetched. `watchQuery` is the underlying API, and the hook is a React wrapper around it.

## 135: How does the fetchPolicy standby option help?

`standby` keeps the query watched but stops it from fetching. The result stays up to date from cache changes, but the network is not used. It is useful when a query should be idle but still react to cache updates from another part of the app.

## 136: How do you handle the case where two queries write different fields to the same object?

The cache merges fields by name on the same normalized object. Each query adds its own fields, and both appear in the cache. If two queries use the same field with different arguments, the field needs `keyArgs` or a separate type policy so the cache keeps them apart.

## 137: How do you design a field with arguments in the cache?

Each combination of arguments is stored under its own key, such as `books({"category":"tech"})`. This is the default and works for most cases. Use `keyArgs` to share one entry across arguments that do not change the data, such as a page number, while the merge function handles the combining.

## 138: What is the problem with storing non-normalized lists in the cache?

A list without IDs cannot be updated item by item. If a list has no keys, the cache treats the whole list as one value, and an update replaces all of it. Give items an ID, or set `keyFields: false` on the type if it is a value object that should live inside its parent.

## 139: How do you handle schema changes that remove a field from a cached type?

When the server removes a field, old cached objects may still have it. Reads of queries that ask for the field will be incomplete until the query is refetched. Deploy the client change first, or use `cache.evict` for the old field during a migration step.

## 140: How do you test optimistic updates?

Use `MockedProvider` with a mutation mock and check that the UI shows the optimistic value before the mock result arrives. Then check the final UI after the result. Also test the error path, so you can see the rollback happens.

## 141: How do you test a component that uses useSuspenseQuery?

Render it inside a `Suspense` boundary with `MockedProvider`, then wait for the content. Check that the fallback shows first and the loaded data shows after. Add an error boundary test for the failure case.

## 142: How do you run multiple Apollo clients in one app?

Create each client with its own cache and link, and give each one its own `ApolloProvider` in the part of the tree that needs it. Hooks read the nearest provider, so a section of the app can use a different endpoint. Keep the caches separate, or data from one API could collide with data from another.

## 143: How do you handle a GraphQL server that sends the same object with different IDs in different responses?

The cache treats each ID as a separate object, so the same real item can appear twice. Fix this on the server by returning a stable ID, or give the type a `keyFields` setting that matches what makes it unique. The client cannot know that two IDs point to the same item unless the schema says so.

## 144: What does the Apollo client do when two operations use the same name?

The operation name is used by devtools, persisted query maps and the refetch by name feature. Two operations with the same name can confuse those tools, and refetch by name may pick the wrong query. Give each operation a unique name.

## 145: How do you stop a query from running on every render?

Make sure the options object and the variables object are stable. Passing a new object with the same values is fine, because the hook compares the values. The real problem is usually a variables value that changes each render, such as a new `Date` object or a random ID. Move those to state or memoize them.

## 146: What is a good way to organize Apollo Client code in a large React app?

Keep the client setup in one module that creates the cache, the links and the client. Put the operations next to the components that use them, and use fragments for each component's data needs. Generate types from the schema, and keep cache policies in one place that matches the server schema.

## 147: How do you migrate from Apollo Client 3 to Apollo Client 4?

Update the packages and the `graphql` and `rxjs` peer dependencies. Move React hooks, `ApolloProvider` and testing helpers to their `@apollo/client/react` and `@apollo/client/testing/react` entry points. Replace `ApolloError` handling with the new error classes, and move link helpers such as `from` and `split` to static `ApolloLink` methods. The official codemod does part of this, and the rest needs manual changes.

## 148: What should you check when Apollo Client sends the same query many times?

Check whether the component re-renders with a new options object, which can trigger a new watch. Check the fetch policy, since `network-only` and `cache-and-network` send requests on each mount. Check whether the variables change on each render. The Apollo Client Devtools shows the active queries and helps find the cause.

## 149: How do you handle partial failures in a batched request?

With `BatchHttpLink`, each operation in the batch has its own result, so one failure does not fail the rest. The server must return results in the same order as the operations. If the whole batch fails, every operation gets the same error, and you should handle that in the error link.

## 150: When would you choose not to use Apollo Client for a GraphQL app?

When the app only sends a few queries to one API, a small fetch helper can be enough and adds no cache. When the app needs a different state model, such as an offline sync engine with its own storage, a dedicated tool may fit better. Apollo Client is a good fit when the cache, the hooks and the normalized data model bring real value to the UI.
