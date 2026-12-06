# TanStack DB Interview Questions and Answers

_Last updated: December 6, 2026_

This file has 120 questions and answers: 40 easy, 40 moderate and 40 advanced. The answers target @tanstack/db 1.0.0-rc.1.7, the 1.0 release candidate line published in December 2026, with the React adapter @tanstack/react-db and the query and Electric collection packages.

## Table of Contents

- [Easy Questions (1-40)](#easy-questions-1-40)
- [Moderate Questions (41-80)](#moderate-questions-41-80)
- [Advanced Questions (81-120)](#advanced-questions-81-120)

### Easy Questions (1-40)

- [1: What is TanStack DB?](#1-what-is-tanstack-db)
- [2: What problem does TanStack DB solve?](#2-what-problem-does-tanstack-db-solve)
- [3: What is a collection?](#3-what-is-a-collection)
- [4: How do you create a collection that loads data with TanStack Query?](#4-how-do-you-create-a-collection-that-loads-data-with-tanstack-query)
- [5: What does getKey do?](#5-what-does-getkey-do)
- [6: What is a live query?](#6-what-is-a-live-query)
- [7: How do you read a live query in React?](#7-how-do-you-read-a-live-query-in-react)
- [8: Which clauses can a live query use?](#8-which-clauses-can-a-live-query-use)
- [9: How do you filter rows in a live query?](#9-how-do-you-filter-rows-in-a-live-query)
- [10: How do you make a live query into its own collection?](#10-how-do-you-make-a-live-query-into-its-own-collection)
- [11: How do you insert a row?](#11-how-do-you-insert-a-row)
- [12: How do you update a row?](#12-how-do-you-update-a-row)
- [13: How do you delete a row?](#13-how-do-you-delete-a-row)
- [14: What is an optimistic mutation?](#14-what-is-an-optimistic-mutation)
- [15: What does the optimistic option do?](#15-what-does-the-optimistic-option-do)
- [16: What is a transaction in TanStack DB?](#16-what-is-a-transaction-in-tanstack-db)
- [17: What states can a transaction be in?](#17-what-states-can-a-transaction-be-in)
- [18: How do you wait for a transaction to finish?](#18-how-do-you-wait-for-a-transaction-to-finish)
- [19: What is a sync engine in this context?](#19-what-is-a-sync-engine-in-this-context)
- [20: What is ElectricSQL and how does it connect to TanStack DB?](#20-what-is-electricsql-and-how-does-it-connect-to-tanstack-db)
- [21: What is the query collection?](#21-what-is-the-query-collection)
- [22: Which framework adapters exist?](#22-which-framework-adapters-exist)
- [23: What is the status of a collection?](#23-what-is-the-status-of-a-collection)
- [24: What does preload do?](#24-what-does-preload-do)
- [25: How is TanStack DB related to TanStack Query?](#25-how-is-tanstack-db-related-to-tanstack-query)
- [26: Do you need a schema?](#26-do-you-need-a-schema)
- [27: Where is the data stored?](#27-where-is-the-data-stored)
- [28: What is the eager sync mode?](#28-what-is-the-eager-sync-mode)
- [29: What is the on-demand sync mode?](#29-what-is-the-on-demand-sync-mode)
- [30: What is the difference between useQuery and useLiveQuery?](#30-what-is-the-difference-between-usequery-and-uselivequery)
- [31: Can a live query join two collections?](#31-can-a-live-query-join-two-collections)
- [32: How do you sort and limit results?](#32-how-do-you-sort-and-limit-results)
- [33: How do you check if a live query is still loading?](#33-how-do-you-check-if-a-live-query-is-still-loading)
- [34: How do you install TanStack DB for React?](#34-how-do-you-install-tanstack-db-for-react)
- [35: What happens when a server write fails?](#35-what-happens-when-a-server-write-fails)
- [36: What does an update handler receive?](#36-what-does-an-update-handler-receive)
- [37: Why should a handler wait for the server?](#37-why-should-a-handler-wait-for-the-server)
- [38: What is the relationship between collection keys and server ids?](#38-what-is-the-relationship-between-collection-keys-and-server-ids)
- [39: Is TanStack DB ready for production?](#39-is-tanstack-db-ready-for-production)
- [40: What is one common mistake new users make?](#40-what-is-one-common-mistake-new-users-make)

### Moderate Questions (41-80)

- [41: How do you save inserts to the server with a query collection?](#41-how-do-you-save-inserts-to-the-server-with-a-query-collection)
- [42: Why must a query collection handler refetch before it returns?](#42-why-must-a-query-collection-handler-refetch-before-it-returns)
- [43: How do you handle updates and deletes in the same collection?](#43-how-do-you-handle-updates-and-deletes-in-the-same-collection)
- [44: How do you pass a schema to a collection?](#44-how-do-you-pass-a-schema-to-a-collection)
- [45: What does the select option do in queryCollectionOptions?](#45-what-does-the-select-option-do-in-querycollectionoptions)
- [46: How does an Electric collection get its data?](#46-how-does-an-electric-collection-get-its-data)
- [47: How do you wait for the server to confirm an Electric write?](#47-how-do-you-wait-for-the-server-to-confirm-an-electric-write)
- [48: What is awaitMatch used for?](#48-what-is-awaitmatch-used-for)
- [49: How do you create an optimistic action?](#49-how-do-you-create-an-optimistic-action)
- [50: When would you use an optimistic action instead of insert or update?](#50-when-would-you-use-an-optimistic-action-instead-of-insert-or-update)
- [51: What is createTransaction?](#51-what-is-createtransaction)
- [52: What does autoCommit do?](#52-what-does-autocommit-do)
- [53: Do collection handlers run for writes inside tx.mutate?](#53-do-collection-handlers-run-for-writes-inside-txmutate)
- [54: How do you add an index to a collection?](#54-how-do-you-add-an-index-to-a-collection)
- [55: What index types exist?](#55-what-index-types-exist)
- [56: What does autoIndex do in createLiveQueryCollection?](#56-what-does-autoindex-do-in-createlivequerycollection)
- [57: How do you group rows and filter the groups?](#57-how-do-you-group-rows-and-filter-the-groups)
- [58: How do you use a live query with a dynamic value, like a search term?](#58-how-do-you-use-a-live-query-with-a-dynamic-value-like-a-search-term)
- [59: What is useLiveSuspenseQuery?](#59-what-is-uselivesuspensequery)
- [60: How do you handle a sync error in a component?](#60-how-do-you-handle-a-sync-error-in-a-component)
- [61: How do you retry a failed write?](#61-how-do-you-retry-a-failed-write)
- [62: How do you show a saving indicator for each row?](#62-how-do-you-show-a-saving-indicator-for-each-row)
- [63: What happens if a handler throws an error?](#63-what-happens-if-a-handler-throws-an-error)
- [64: How do you use two collections in one transaction?](#64-how-do-you-use-two-collections-in-one-transaction)
- [65: What is the difference between a live query and a plain filter in a component?](#65-what-is-the-difference-between-a-live-query-and-a-plain-filter-in-a-component)
- [66: Do components re-render when any row changes?](#66-do-components-re-render-when-any-row-changes)
- [67: How do you use TanStack DB with server-side rendering?](#67-how-do-you-use-tanstack-db-with-server-side-rendering)
- [68: How do you test code that uses a collection?](#68-how-do-you-test-code-that-uses-a-collection)
- [69: What does a custom sync function look like?](#69-what-does-a-custom-sync-function-look-like)
- [70: What is truncate in the sync API?](#70-what-is-truncate-in-the-sync-api)
- [71: What does invalidateLoadedSubsets do?](#71-what-does-invalidateloadedsubsets-do)
- [72: What does reportError do in a sync config?](#72-what-does-reporterror-do-in-a-sync-config)
- [73: How do you remove an item without the server knowing?](#73-how-do-you-remove-an-item-without-the-server-knowing)
- [74: How do you attach metadata to a write?](#74-how-do-you-attach-metadata-to-a-write)
- [75: How do you handle typed rows with TypeScript?](#75-how-do-you-handle-typed-rows-with-typescript)
- [76: How do you paginate a live query?](#76-how-do-you-paginate-a-live-query)
- [77: Why should sort keys be unique?](#77-why-should-sort-keys-be-unique)
- [78: How do you compare TanStack DB with TanStack Query alone?](#78-how-do-you-compare-tanstack-db-with-tanstack-query-alone)
- [79: How do you compare TanStack DB with Redux Toolkit or Zustand?](#79-how-do-you-compare-tanstack-db-with-redux-toolkit-or-zustand)
- [80: How do you debug a live query that shows stale data?](#80-how-do-you-debug-a-live-query-that-shows-stale-data)

### Advanced Questions (81-120)

- [81: How do live queries update without rerunning the whole query?](#81-how-do-live-queries-update-without-rerunning-the-whole-query)
- [82: What is the optimistic inner loop and outer loop?](#82-what-is-the-optimistic-inner-loop-and-outer-loop)
- [83: How does TanStack DB reconcile optimistic state with the server echo?](#83-how-does-tanstack-db-reconcile-optimistic-state-with-the-server-echo)
- [84: Why do sync writes use begin and commit?](#84-why-do-sync-writes-use-begin-and-commit)
- [85: What does markReady mean for a sync source?](#85-what-does-markready-mean-for-a-sync-source)
- [86: How does on-demand loading handle joins?](#86-how-does-on-demand-loading-handle-joins)
- [87: How should you size collections in memory?](#87-how-should-you-size-collections-in-memory)
- [88: What is the trade-off between BasicIndex and BTreeIndex?](#88-what-is-the-trade-off-between-basicindex-and-btreeindex)
- [89: What is ReverseIndex used for?](#89-what-is-reverseindex-used-for)
- [90: How do you keep several tabs in sync?](#90-how-do-you-keep-several-tabs-in-sync)
- [91: What are the risks of offline writes?](#91-what-are-the-risks-of-offline-writes)
- [92: How do offline transactions fit in?](#92-how-do-offline-transactions-fit-in)
- [93: Why must server writes be idempotent?](#93-why-must-server-writes-be-idempotent)
- [94: How do you handle partial sync failures?](#94-how-do-you-handle-partial-sync-failures)
- [95: What does crashed status mean?](#95-what-does-crashed-status-mean)
- [96: How does the Electric collection avoid sending duplicate rows?](#96-how-does-the-electric-collection-avoid-sending-duplicate-rows)
- [97: What is the risk of trusting the client schema?](#97-what-is-the-risk-of-trusting-the-client-schema)
- [98: How do Electric shapes handle auth?](#98-how-do-electric-shapes-handle-auth)
- [99: How do you avoid stale closures in onUpdate handlers?](#99-how-do-you-avoid-stale-closures-in-onupdate-handlers)
- [100: How does TanStack DB work with React concurrent rendering?](#100-how-does-tanstack-db-work-with-react-concurrent-rendering)
- [101: Walk through the life of one optimistic insert.](#101-walk-through-the-life-of-one-optimistic-insert)
- [102: Design a todo app that works offline. What do you pick?](#102-design-a-todo-app-that-works-offline-what-do-you-pick)
- [103: Design a chat view with live updates. How do you use TanStack DB?](#103-design-a-chat-view-with-live-updates-how-do-you-use-tanstack-db)
- [104: Design a dashboard that reads a large table. What do you check?](#104-design-a-dashboard-that-reads-a-large-table-what-do-you-check)
- [105: How do you handle a conflict when two users edit the same row?](#105-how-do-you-handle-a-conflict-when-two-users-edit-the-same-row)
- [106: What is the cost of sending one write per keystroke?](#106-what-is-the-cost-of-sending-one-write-per-keystroke)
- [107: How does TanStack DB compare to a normalized client cache?](#107-how-does-tanstack-db-compare-to-a-normalized-client-cache)
- [108: What are the limits of the current release candidate line?](#108-what-are-the-limits-of-the-current-release-candidate-line)
- [109: How do you migrate from the dependency-array hook form?](#109-how-do-you-migrate-from-the-dependency-array-hook-form)
- [110: How do you handle schema changes on the server?](#110-how-do-you-handle-schema-changes-on-the-server)
- [111: How do you keep the local data small on a long-lived page?](#111-how-do-you-keep-the-local-data-small-on-a-long-lived-page)
- [112: How do you avoid rendering the whole list on every change?](#112-how-do-you-avoid-rendering-the-whole-list-on-every-change)
- [113: How would you test an optimistic update that fails?](#113-how-would-you-test-an-optimistic-update-that-fails)
- [114: What is a good way to expose TanStack DB to other teams?](#114-what-is-a-good-way-to-expose-tanstack-db-to-other-teams)
- [115: When should you not use TanStack DB?](#115-when-should-you-not-use-tanstack-db)
- [116: How do you handle a sync source that sends bad rows?](#116-how-do-you-handle-a-sync-source-that-sends-bad-rows)
- [117: How do you handle very large initial loads?](#117-how-do-you-handle-very-large-initial-loads)
- [118: How do you decide the right key for a collection?](#118-how-do-you-decide-the-right-key-for-a-collection)
- [119: What would you check before shipping a TanStack DB feature?](#119-what-would-you-check-before-shipping-a-tanstack-db-feature)
- [120: How would you explain TanStack DB to a senior developer in one minute?](#120-how-would-you-explain-tanstack-db-to-a-senior-developer-in-one-minute)

---

# Easy Questions (1-40)

## 1: What is TanStack DB?

TanStack DB is a client-side reactive data store for JavaScript apps. It keeps typed sets of data in memory, called collections, and lets you query them with live queries that update when the data changes. It also handles optimistic writes, so the UI reacts right away while the server saves the change. It is part of the TanStack family and is built to work with TanStack Query and sync engines such as ElectricSQL.

## 2: What problem does TanStack DB solve?

Most apps fetch data per screen, cache it, and then write their own code to keep views in sync after each change. That gets messy as the app grows. TanStack DB gives you one place for the data, so several views can read the same rows and see updates at once. It also keeps writes fast for the user, since changes show up before the server replies.

## 3: What is a collection?

A collection is a typed set of objects that share a key. You create one with `createCollection`, and you tell it where the data comes from, such as an API fetch, a sync engine, or the result of a live query. Each item in a collection has a unique key that the collection uses to find, update and delete it.

## 4: How do you create a collection that loads data with TanStack Query?

Use `queryCollectionOptions` from `@tanstack/query-db-collection` and pass the result to `createCollection`. The query function fetches the list, and `getKey` tells the collection how to find each item.

```js
import { QueryClient } from "@tanstack/query-core";
import { createCollection } from "@tanstack/db";
import { queryCollectionOptions } from "@tanstack/query-db-collection";

const queryClient = new QueryClient();

export const todosCollection = createCollection(
  queryCollectionOptions({
    queryKey: ["todos"],
    queryFn: async () => {
      const res = await fetch("/api/todos");
      return res.json();
    },
    queryClient,
    getKey: (item) => item.id,
  }),
);
```

## 5: What does getKey do?

`getKey` returns the unique key for one item. The collection uses that key for lookups, updates, deletes and for matching server data to local data. If two items return the same key, one overwrites the other. Pick a stable id from your data, not an array index, because indexes change when rows are sorted or removed.

## 6: What is a live query?

A live query is a query over one or more collections that stays up to date. When a source row changes, the query result changes too, and any component reading it re-renders. You write live queries with the query builder, for example `q.from({ todo: todosCollection })`. The result is also a collection, so you can query it again.

## 7: How do you read a live query in React?

Use the `useLiveQuery` hook from `@tanstack/react-db`. It takes a query function and returns the current data along with status flags.

```jsx
import { useLiveQuery } from "@tanstack/react-db";
import { todosCollection } from "./collections";

export function TodoList() {
  const { data, isLoading } = useLiveQuery((q) =>
    q.from({ todo: todosCollection }),
  );

  if (isLoading) return <p>Loading...</p>;

  return (
    <ul>
      {data.map((todo) => (
        <li key={todo.id}>{todo.text}</li>
      ))}
    </ul>
  );
}
```

## 8: Which clauses can a live query use?

The main clauses are `from`, `where`, `select`, `join` (with `leftJoin`, `rightJoin`, `innerJoin` and `fullJoin` variants), `groupBy`, `having`, `orderBy`, `limit`, `offset` and `distinct`. There are also helpers such as `findOne` and `toArray` for shaping the result. Check the live queries guide for the full list, because the set is still growing in the release candidate line.

## 9: How do you filter rows in a live query?

Add a `where` clause. The callback receives the aliased sources and returns a condition built with helpers from `@tanstack/db`.

```js
import { eq } from "@tanstack/db";

const openTodos = createLiveQueryCollection((q) =>
  q
    .from({ todo: todosCollection })
    .where(({ todo }) => eq(todo.completed, false)),
);
```

## 10: How do you make a live query into its own collection?

Call `createLiveQueryCollection` with a query function. The result is a collection, so other components and queries can use it like any other source.

```js
import { createLiveQueryCollection } from "@tanstack/db";

const openTodos = createLiveQueryCollection((q) =>
  q.from({ todo: todosCollection }),
);
```

## 11: How do you insert a row?

Call `insert` on the collection with the new item. The row shows up in every live query right away, before the server confirms it. The call returns a transaction object you can watch.

```js
todosCollection.insert({
  id: crypto.randomUUID(),
  text: "Buy milk",
  completed: false,
});
```

## 12: How do you update a row?

Call `update` with the key, and then a function that changes a draft copy of the item. The collection applies the change to the local state at once.

```js
todosCollection.update(todo.id, (draft) => {
  draft.completed = true;
});
```

## 13: How do you delete a row?

Call `delete` with the key of the item. The row leaves the collection and every live query that included it updates.

```js
todosCollection.delete(todo.id);
```

## 14: What is an optimistic mutation?

An optimistic mutation changes local state first and sends the change to the server in the background. The UI does not wait for the network. If the server call fails, the change is rolled back and the UI returns to the last known good state. In TanStack DB, insert, update and delete are optimistic by default.

## 15: What does the optimistic option do?

Every write method accepts an options object with an `optimistic` flag. It defaults to `true`. Set it to `false` when the local change should wait for the server, for example when the server adds an id or a computed field that the UI needs.

## 16: What is a transaction in TanStack DB?

A transaction groups one or more writes and tracks them as a unit. Each call to `insert`, `update` or `delete` returns a transaction. The transaction passes its changes to the collection's handler, such as `onUpdate`, which saves them on the server.

## 17: What states can a transaction be in?

A transaction moves from `pending` to `persisting` and then ends in `completed` or `failed`. A failed transaction rolls back its optimistic changes. Note that `completed` only means the server confirmed the change if your handler waited for the backend response or a sync event.

## 18: How do you wait for a transaction to finish?

Call `tx.when('settled')`. It resolves when the transaction completes and rejects when it fails. Use this to show a saving spinner, or to show an error message and let the user retry.

## 19: What is a sync engine in this context?

A sync engine keeps a collection in step with a server. It loads the first batch of data, then streams later changes into the collection. TanStack DB includes a sync API that a sync engine uses to write data in, and there are ready-made packages for ElectricSQL, RxDB, PowerSync and TrailBase.

## 20: What is ElectricSQL and how does it connect to TanStack DB?

ElectricSQL is a sync engine that streams Postgres data to clients as shapes. The `@tanstack/electric-db-collection` package turns an Electric shape into a TanStack DB collection with `electricCollectionOptions`. You then use the same live queries and mutations you would use with any other collection.

## 21: What is the query collection?

The query collection is a collection backed by TanStack Query. It uses a query key and a query function to load data, so TanStack Query's cache and fetch rules apply to it. Its package is `@tanstack/query-db-collection`. It is the easiest way to add TanStack DB to an app that already uses TanStack Query.

## 22: Which framework adapters exist?

There are adapters for React (`@tanstack/react-db`), Solid (`@tanstack/solid-db`), Svelte (`@tanstack/svelte-db`) and Vue (`@tanstack/vue-db`). The core package, `@tanstack/db`, does not depend on any framework. You can use it in plain JavaScript or in a Node script.

## 23: What is the status of a collection?

A collection reports one of five statuses: `idle`, `loading`, `ready`, `error` or `crashed`. `loading` means the first load is in progress. `ready` means the initial load finished. `error` and `crashed` mean something went wrong, and you should show a message or retry.

## 24: What does preload do?

`collection.preload()` starts loading a collection and returns a promise that resolves when it is ready. Call it before a page opens, for example in a route loader, so the first render has data. It does not change the data itself.

## 25: How is TanStack DB related to TanStack Query?

TanStack DB extends the ideas of TanStack Query. Query handles fetching and caching of server responses. DB adds collections, live queries and optimistic writes on top of that. You can use both together, and the query collection is the bridge between them.

## 26: Do you need a schema?

No. A schema is optional. TanStack DB accepts any Standard Schema validator, such as Zod, so you can check and type your rows. If you pass a schema, the types of your collection and live queries come from it.

## 27: Where is the data stored?

By default, the data lives in memory in the browser tab. When the page reloads, the collection loads again from its source. To keep data between visits or to work offline, you add a persistence layer, such as the browser SQLite persistence package or an offline transaction package.

## 28: What is the eager sync mode?

Eager is the default sync mode. The collection loads all of its data when it starts. This is simple and works well for small or medium data sets that the user will read often.

## 29: What is the on-demand sync mode?

In on-demand mode, the collection loads only the rows that a live query asks for. This saves memory and network use for large data sets. The trade-off is that a query might wait for a load the first time it runs.

## 30: What is the difference between useQuery and useLiveQuery?

`useQuery` from TanStack Query runs one fetch and returns the result. `useLiveQuery` subscribes to one or more collections and returns a new result each time a source row changes. You do not need to refetch to see changes from local writes.

## 31: Can a live query join two collections?

Yes. Use `join` with `leftJoin`, `rightJoin`, `innerJoin` or `fullJoin`. Each join takes an alias and a condition that links the rows. Joins between collections update as either side changes.

## 32: How do you sort and limit results?

Add `orderBy` to sort and `limit` to keep only the first rows. You can also use `offset` to skip rows, which is handy for simple pagination.

```js
const latest = createLiveQueryCollection((q) =>
  q
    .from({ todo: todosCollection })
    .orderBy(({ todo }) => todo.createdAt, "desc")
    .limit(20),
);
```

## 33: How do you check if a live query is still loading?

The `useLiveQuery` result has an `isLoading` flag and an `isReady` flag. Use `isLoading` to show a placeholder and `isReady` to know when the first full result has arrived.

## 34: How do you install TanStack DB for React?

Install the core package and the React adapter. If you fetch data through TanStack Query, add the query collection package too.

```bash
npm install @tanstack/db @tanstack/react-db
npm install @tanstack/query-db-collection @tanstack/query-core
```

## 35: What happens when a server write fails?

The transaction moves to `failed`, and TanStack DB rolls back the optimistic change. The row returns to its previous value, and the UI updates without a page reload. It does not retry on its own, so you decide how to handle the error in your handler or UI.

## 36: What does an update handler receive?

The `onUpdate` handler receives an object with the transaction. The transaction lists the changes made in that write. Your handler sends those changes to the server, and it should wait for the server to answer before it returns.

## 37: Why should a handler wait for the server?

If the handler returns early, the transaction can be marked `completed` before the server saved anything. Then a later error can leave the UI and the server out of step. Await the request, or await a sync event that confirms the change, before you return.

## 38: What is the relationship between collection keys and server ids?

The key you pass to `getKey` should match the id the server uses. When they match, the sync engine can match server updates to local rows. If the server creates the id, use `optimistic: false` for the insert, or give the row a temporary id and map it after the server replies.

## 39: Is TanStack DB ready for production?

The packages are on a 1.0 release candidate line, published in early December 2026. The README badge still says alpha. The docs call the work a migration to the 1.0 release candidate. Check the release notes and pin your versions before you use it in a production app.

## 40: What is one common mistake new users make?

A common mistake is to call `useLiveQuery` with a query that changes over time but to leave out a stable `queryKey`. Dependency-array forms were removed in the 1.0 release candidate, so a dynamic query needs an explicit key. Another mistake is to forget that a collection's data is in memory and gone after a reload.

# Moderate Questions (41-80)

## 41: How do you save inserts to the server with a query collection?

Pass an `onInsert` handler to `queryCollectionOptions`. Send the new item to the API, then refetch the query so the collection matches the server.

```js
import { queryCollectionOptions } from "@tanstack/query-db-collection";

const todosCollection = createCollection(
  queryCollectionOptions({
    queryKey: ["todos"],
    queryFn: fetchTodos,
    queryClient,
    getKey: (item) => item.id,
    onInsert: async ({ transaction }) => {
      const newItem = transaction.mutations[0].modified;
      await fetch("/api/todos", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(newItem),
      });
      await todosCollection.utils.refetch();
    },
  }),
);
```

## 42: Why must a query collection handler refetch before it returns?

The query collection trusts the query result as the source of truth. If the handler returns before the refetch finishes, the optimistic row can disappear or flicker. An explicit refetch or a confirmed write makes the server state the final state.

## 43: How do you handle updates and deletes in the same collection?

Use `onUpdate` and `onDelete` in the same options object. Each handler receives the transaction, and each mutation in it has the key and the changed values. Send the request for each kind of change, then confirm the result with a refetch or a confirmed write.

## 44: How do you pass a schema to a collection?

Pass a Standard Schema validator as the `schema` option. Zod is a common choice. Rows that do not match the schema are rejected, and the inferred type gives you typed rows in your queries.

## 45: What does the select option do in queryCollectionOptions?

The `select` option transforms the response from the query function before the rows enter the collection. Use it when the API wraps the list in an object, for example `{ items: [...] }`. This keeps the transform in one place, not in each component.

## 46: How does an Electric collection get its data?

`electricCollectionOptions` takes `shapeOptions`, which holds the Electric URL and the table params. The collection subscribes to that shape and writes each change into the local store. You do not write fetch code for the data itself.

```js
import { createCollection } from "@tanstack/db";
import { electricCollectionOptions } from "@tanstack/electric-db-collection";

export const todosCollection = createCollection(
  electricCollectionOptions({
    shapeOptions: {
      url: "/api/electric/v1/shape",
      params: { table: "todos" },
    },
    getKey: (item) => item.id,
  }),
);
```

## 47: How do you wait for the server to confirm an Electric write?

Electric collections expose `utils.awaitTxId(txid)`. Your server returns the transaction id of the write. The handler waits until that id arrives through the shape, then returns. This keeps the optimistic row in place until the server state has come back.

## 48: What is awaitMatch used for?

`utils.awaitMatch` waits until a row that matches a function shows up through the sync stream. Use it when you do not get a transaction id back from the server, for example when the server creates the row and you know its content but not its id.

## 49: How do you create an optimistic action?

Use `createOptimisticAction`. You pass an `onMutate` function that makes the local change, and a `mutationFn` that sends the change to the server. The result is a function you call with the variables. It returns a transaction.

```js
import { createOptimisticAction } from "@tanstack/db";

const toggleTodo = createOptimisticAction({
  onMutate: ({ id }) => {
    todosCollection.update(id, (draft) => {
      draft.completed = !draft.completed;
    });
  },
  mutationFn: async ({ id }) => {
    await fetch(`/api/todos/${id}/toggle`, { method: "POST" });
    await todosCollection.utils.refetch();
  },
});

toggleTodo({ id: "t1" });
```

## 50: When would you use an optimistic action instead of insert or update?

Use an action when one user step changes several things, or when the change needs a custom server call that is not a plain insert, update or delete. The action wraps the whole step in one transaction. The docs say actions are committed right away, so you do not need to call commit yourself.

## 51: What is createTransaction?

`createTransaction` builds a transaction by hand. You give it a `mutationFn` that saves the changes, and then you call `mutate` with a callback that makes the local writes. Use it when you need full control over when the changes are sent.

## 52: What does autoCommit do?

`autoCommit` is true by default. When it is true, the transaction commits after the mutate callback runs. Set it to false when you want to batch several `mutate` calls and call `commit` yourself.

## 53: Do collection handlers run for writes inside tx.mutate?

No. Inside a `tx.mutate` callback, the collection's `onInsert`, `onUpdate` and `onDelete` handlers do not run. The transaction's `mutationFn` is responsible for saving the changes. Mixing the two patterns is a common source of missing server calls.

## 54: How do you add an index to a collection?

Call `createIndex` with a function that returns the field to index. Pass an `indexType` if you need a range index.

```js
import { BTreeIndex } from "@tanstack/db";

todosCollection.createIndex((row) => row.dueDate, {
  indexType: BTreeIndex,
});
```

## 55: What index types exist?

The docs list `BasicIndex`, `BTreeIndex` and `ReverseIndex`. A basic index is fine for equality lookups. A B-tree index helps with range checks and sorted reads. Check the collections guide for the exact trade-offs before you pick one.

## 56: What does autoIndex do in createLiveQueryCollection?

`autoIndex` lets the live query create indexes for the fields it filters and joins on. Set it to `'eager'` to create them when the query starts. You can also set `defaultIndexType` to choose the index type used for these automatic indexes.

## 57: How do you group rows and filter the groups?

Use `groupBy` to group rows by one or more fields. Use `having` to keep only the groups that match a condition. This is the same idea as SQL `GROUP BY` and `HAVING`.

## 58: How do you use a live query with a dynamic value, like a search term?

Build the query inside a function that takes the value, and pass a `queryKey` that includes the value. Dependency arrays are not supported in the 1.0 release candidate line, so the key tells the hook when the query changed.

```jsx
import { useLiveQuery } from "@tanstack/react-db";
import { eq } from "@tanstack/db";

export function Search({ userId }) {
  const { data } = useLiveQuery({
    query: (q) =>
      q
        .from({ todo: todosCollection })
        .where(({ todo }) => eq(todo.userId, userId)),
    queryKey: ["todos-by-user", userId],
  });
  return <p>{data.length} todos</p>;
}
```

## 59: What is useLiveSuspenseQuery?

`useLiveSuspenseQuery` works like `useLiveQuery`, but it suspends while the data loads. Wrap it in a React Suspense boundary. Use it when your app already handles loading with Suspense and you do not want to check loading flags in each component.

## 60: How do you handle a sync error in a component?

The `useLiveQuery` result has flags such as `isSyncError`, `isLoadingError` and `isCrashed`, plus a `health` value. Check these flags to show an error message or a retry button. Do not assume an empty array means there is no data, because the error can be the reason it is empty.

## 61: How do you retry a failed write?

TanStack DB does not retry failed transactions by itself. Keep the failed transaction in your UI state, and call your mutation again when the user clicks retry. For network blips, put retry logic inside your `mutationFn` or handler, and only throw when the retries run out.

## 62: How do you show a saving indicator for each row?

Hold the transaction returned by the write. Its state moves through `pending` and `persisting`. Pass the state to the row component, and show a small spinner while it is not `completed`. Clear the indicator when `tx.when('settled')` resolves.

## 63: What happens if a handler throws an error?

The transaction fails, and the optimistic change is rolled back. The error reaches the code that is waiting on `tx.when('settled')`. Throw only when the server really rejected the change. For a retry, catch the error inside the handler first.

## 64: How do you use two collections in one transaction?

Use `createTransaction` and call `tx.mutate` with writes to both collections. The transaction sends all the changes through one `mutationFn`. This keeps the local state consistent while the changes are pending, but the server call still decides whether the batch is saved.

## 65: What is the difference between a live query and a plain filter in a component?

A plain filter, such as `todos.filter(...)` in render, runs every time the component renders and does not know when the source data changes. A live query keeps its own result and updates only the affected rows. This makes large lists cheaper and keeps several components in step.

## 66: Do components re-render when any row changes?

Not when the query is narrow. A live query only emits a new result when rows in its result change. A component that reads a small query does not re-render for changes to rows outside that query. Still, a query that returns the full collection will update on any change to it.

## 67: How do you use TanStack DB with server-side rendering?

Create collections only in the browser, or behind a check for `typeof window`. Server output should not depend on client data that is not loaded yet. Preload the data on the server in a route loader if you want HTML with rows in it, and then hand the data to the client collection.

## 68: How do you test code that uses a collection?

Create the collection with a fake sync function in tests, so you control when data arrives. The sync config has `begin`, `write`, `commit` and `markReady`. Call `markReady` after you write the first batch, and then assert on the live query result.

## 69: What does a custom sync function look like?

The sync config receives a `collection` and functions to write rows into it. You call `begin`, then `write` for each change, then `commit`, and finally `markReady` once the first load is done. Return a cleanup function so the sync stops when the collection is removed.

```js
import { createCollection } from "@tanstack/db";

const notesCollection = createCollection({
  getKey: (note) => note.id,
  sync: {
    sync: ({ begin, write, commit, markReady }) => {
      begin();
      write({
        type: "insert",
        key: "1",
        value: { id: "1", text: "First note" },
      });
      commit();
      markReady();
    },
  },
});
```

## 70: What is truncate in the sync API?

`truncate` clears all rows in the collection before new data is written. Use it when the sync source sends a full reset, for example after a server snapshot is replaced. You can pass `markReady` to it to also mark the collection as loaded.

## 71: What does invalidateLoadedSubsets do?

In on-demand mode, the collection keeps track of which subsets it has loaded. `invalidateLoadedSubsets` tells it that those subsets may be stale, so the next query loads them again. Call it after a change on the server that affects data the collection already has.

## 72: What does reportError do in a sync config?

`reportError` tells the collection that the sync hit a problem but may still recover. The collection can show a health warning while it keeps the current data. Use `fail` for errors that stop the sync.

## 73: How do you remove an item without the server knowing?

Use a local-only collection. The package exports `localOnlyCollectionOptions` for data that never goes to a server. This suits UI state such as drafts or selections. Keep such data in its own collection, so it does not mix with server rows.

## 74: How do you attach metadata to a write?

Every write method takes an options object with a `metadata` field. Your handler can read the metadata from the transaction. Use it for things like a user id, a reason for the change, or a request id that the server needs but the row does not store.

## 75: How do you handle typed rows with TypeScript?

Give your schema a Standard Schema validator, such as Zod, and let TypeScript infer the row type. Then the collection, the live query result and the handler arguments all get the same type. Avoid writing row types by hand in each file, because they drift from the schema.

## 76: How do you paginate a live query?

Use `orderBy` with a stable sort key, then `limit` and `offset`. Store the page number or the last key in your route or component state. Keep the sort key unique, or rows with the same value can jump between pages.

## 77: Why should sort keys be unique?

Rows that share a sort value have no fixed order. When the data changes, those rows can swap places between pages or between renders. Add the key as a second sort field, so the order is always the same.

## 78: How do you compare TanStack DB with TanStack Query alone?

TanStack Query is strong at fetching and caching one response. TanStack DB handles many related sets of data, live views over them, and writes that update the view before the server replies. If your screens mostly show one response each, Query may be enough. If many screens share and change the same data, DB fits better.

## 79: How do you compare TanStack DB with Redux Toolkit or Zustand?

Redux Toolkit and Zustand store state that your code sets by hand. TanStack DB stores collections that come from sync sources and changes through optimistic writes. You write fewer reducers and selectors, but you must think about keys and handlers. Pick the tool that fits how the data arrives: local UI state suits Zustand, server data with sync suits DB.

## 80: How do you debug a live query that shows stale data?

Check the collection status first. If it is `loading`, the data has not arrived yet. Then check the handler, because a write that never completes can keep a row in the optimistic state. Finally, log the transaction states and the rows in the source collection to find where the data stops.

# Advanced Questions (81-120)

## 81: How do live queries update without rerunning the whole query?

The docs describe an incremental engine. When a source row changes, the engine works out which output rows change and passes only those changes on. It does not rerun the full query over every row. That is why a single row update in a large sorted collection can be cheap. The docs quote sub-millisecond updates in their own benchmarks, so measure your own data before you rely on that number.

## 82: What is the optimistic inner loop and outer loop?

The docs describe two loops. The inner loop applies a write to local state at once, so the UI responds fast. The outer loop sends the write to the server, waits for the sync to bring back the confirmed state, and then settles the transaction. Keep the two loops in mind when you debug a row that looks right on screen but is not saved yet.

## 83: How does TanStack DB reconcile optimistic state with the server echo?

When the server confirms a change, the sync stream sends back the same row. The collection compares it with the pending optimistic change and drops the local copy once the server state is in place. If the sync sends something different, the server state wins. Design your server to return the final row shape, so the echo matches the optimistic row.

## 84: Why do sync writes use begin and commit?

`begin` opens a batch and `commit` closes it. The collection applies all the writes between them at once. The docs say begin and commit calls are applied in order, so a sync source must not interleave two batches. Batching keeps the live queries from emitting a partial update.

## 85: What does markReady mean for a sync source?

`markReady` tells the collection that the first load is complete. Until then, the status is `loading`, and `preload()` waits. If a sync fails before it is ready, the status becomes `error` and `preload()` rejects. Call `markReady` only after the initial snapshot has been fully written.

## 86: How does on-demand loading handle joins?

In on-demand mode, a join needs the rows from both sides. The collection loads the subsets that the query asks for, and the join runs over what is loaded. If one side is only partly loaded, the result can be incomplete until the missing subset arrives. Design joins so the loaded subsets cover the rows the screen needs.

## 87: How should you size collections in memory?

Each collection holds its rows in JavaScript objects, plus any indexes. A large collection with many indexes uses more memory and more time on writes. Use on-demand sync for data that is only partly needed, and add indexes only on the fields your live queries filter and join on.

## 88: What is the trade-off between BasicIndex and BTreeIndex?

A basic index is simpler and smaller, and the docs say it suits read-heavy work. A B-tree index is the better choice for write-heavy work on large collections, because it keeps sorted order that range queries can use. Measure both on your real data, because the write cost depends on how often rows change.

## 89: What is ReverseIndex used for?

The package exports `ReverseIndex` as one of its index types. Check the collections guide for the case it targets before you use it. Start with `BasicIndex` or `BTreeIndex` unless you know you need it.

## 90: How do you keep several tabs in sync?

The in-memory collection lives in one tab only. To share data across tabs, use a persistence layer that writes to shared storage, such as the browser SQLite persistence package, and let each tab read from it. Each tab still has its own live queries, but the rows come from the shared store.

## 91: What are the risks of offline writes?

A write made offline waits in a queue until the network returns. The server may have changed the row in the meantime, so the write can conflict. Plan a conflict rule for each entity, such as last write wins or a version check on the server. Show the user when a write is still pending.

## 92: How do offline transactions fit in?

The offline transactions package stores pending writes and replays them when the connection returns. It uses the same transaction model as the core package. Use it when a write must survive a page reload or a closed tab, and make sure your server handles replays safely.

## 93: Why must server writes be idempotent?

A network retry can send the same write twice. If the server applies the change twice, you can get duplicate rows or double counts. Give each write a client-made id, and let the server ignore a second write with the same id. This is what makes retries safe.

## 94: How do you handle partial sync failures?

Use `reportError` for problems that can heal, and `fail` for problems that stop the sync. Use `reportHealthy` to clear a warning once data flows again. The live query flags, such as `health` and `isSyncError`, reflect these states, so the UI can show a partial-data warning.

## 95: What does crashed status mean?

`crashed` is a separate status from `error`, and the hook exposes it as `isCrashed`. Treat it as a hard failure. Log the cause, show the user a clear message, and recreate or reload the collection after the cause is fixed. Do not show crashed data as if it were fresh.

## 96: How does the Electric collection avoid sending duplicate rows?

The shape stream sends each row change with a transaction id. The collection uses the key and the id to apply each change once. Your handler can await `awaitTxId` to know when the change has come through the stream, which makes the state consistent.

## 97: What is the risk of trusting the client schema?

The schema runs in the browser, so anyone can change it. Never let the client schema decide who can see or write a row. The server must check permissions on every write and on every shape or API call. Use the schema for types and early feedback, not for security.

## 98: How do Electric shapes handle auth?

Shape requests go to a URL that you control. Put your auth check in front of the Electric proxy, and return only the rows the user may read. The client only sends the table and the filter params, so the server decides what is allowed.

## 99: How do you avoid stale closures in onUpdate handlers?

Read the values you need from `transaction.mutations`, not from variables captured when the collection was created. The transaction holds the values for that write. This prevents a handler from sending an old value after the user changed the row again.

## 100: How does TanStack DB work with React concurrent rendering?

The `useLiveQuery` hook subscribes to collection changes and gives React the latest result. React can pause or retry a render, so the hook must not depend on side effects during render. Keep writes out of render. Put them in event handlers or effects, and let the hook update the view.

## 101: Walk through the life of one optimistic insert.

The component calls `insert` on a collection. The collection writes the row into local state, so every live query that matches it emits a change, and the UI updates. The transaction moves to `persisting` and the `onInsert` handler sends the row to the server. When the handler resolves, the transaction is `completed`, and the sync stream brings back the confirmed row. If the handler throws, the transaction is `failed` and the local row is removed.

## 102: Design a todo app that works offline. What do you pick?

Use the on-demand or eager mode based on list size, and persist the collections to browser storage so a reload does not lose data. Use the offline transactions package to queue writes while the network is down. Give each todo a client-made id and make the server ignore repeats. Show a pending badge on rows that have not been confirmed.

## 103: Design a chat view with live updates. How do you use TanStack DB?

Put messages in a collection keyed by message id, and sync it from a shape or a query with a stable sort on the timestamp and id. Use a live query with `orderBy` and `limit` for the visible window. Send new messages with `insert`, so they show up before the server confirms them. Use `awaitTxId` in the handler if you need to know the server saved the message.

## 104: Design a dashboard that reads a large table. What do you check?

Use on-demand mode, so only the rows for the current filters load. Add indexes on the filter and sort fields. Keep the live query narrow, with `select` for only the columns the chart needs. Watch memory use, because a dashboard that keeps many subsets loaded can grow over a long session.

## 105: How do you handle a conflict when two users edit the same row?

TanStack DB does not decide the merge rule for you. Your server must pick one. A common pattern is a version number on each row. The write sends the version it read, and the server rejects the write if the version changed. The handler then throws, the local change rolls back, and the UI shows the server version.

## 106: What is the cost of sending one write per keystroke?

Each write creates a transaction, a handler call and a server request, so typing quickly can flood the server. Batch the writes with a short debounce, or use `createTransaction` with `autoCommit` set to false, so several changes go out as one request. Balance the delay against how fresh the server state must be.

## 107: How does TanStack DB compare to a normalized client cache?

A normalized cache, such as the ones in some GraphQL clients, stores each entity once and links references. TanStack DB also keeps entities once, but it adds live queries and transactions on top. The query layer is the main difference, since a normalized cache usually needs you to rebuild views by hand.

## 108: What are the limits of the current release candidate line?

The packages are pre-1.0 and the README badge says alpha. APIs may still change, and some features are young. Pin exact versions, read the changelog before each upgrade, and test sync and persistence paths in your own app. Keep the data layer behind a small module, so a rename is a one-file fix.

## 109: How do you migrate from the dependency-array hook form?

The docs say the dependency-array form was removed in the 1.0 release candidate. Move each dynamic query to the config form with an explicit `queryKey`. Put the values that change into the key. Then remove the dependency array and test that the result updates when those values change.

## 110: How do you handle schema changes on the server?

When a field is added or renamed, update the server first, then the schema on the client, and then the queries. Keep old fields optional for a while, so old clients still parse rows. Plan the rollout, because a client with a stale schema may reject new rows.

## 111: How do you keep the local data small on a long-lived page?

Use on-demand sync, so rows load only for the views that need them. Delete the rows you no longer need when the user leaves a view, and keep the live queries for that view narrow. Measure the heap in the browser dev tools, because the right limit depends on the data size and the device.

## 112: How do you avoid rendering the whole list on every change?

Use a live query with a narrow `where` and a `limit`, then virtualize the list in the UI. Each component should read only the rows it shows. Pass the row key to child components, so React can skip rows that did not change.

## 113: How would you test an optimistic update that fails?

Write a test that makes the handler throw. Then assert that the row returns to its old value and that `tx.when('settled')` rejects. Also test the error message the user sees. Run the test with a fake server, so you can control the timing.

## 114: What is a good way to expose TanStack DB to other teams?

Create a small module that exports the collections and the common live queries. Hide raw handlers behind actions, such as `toggleTodo`, so callers do not need to know the write rules. Document the keys and the sync mode for each collection. This keeps the data rules in one place.

## 115: When should you not use TanStack DB?

Skip it for small apps with one fetch per page, where TanStack Query is enough. Skip it for pure UI state that never comes from a server, unless you want local-only collections. Also skip it if your team cannot take on the pre-1.0 risk, or if your data sources do not fit a collection model.

## 116: How do you handle a sync source that sends bad rows?

Validate each row with the schema before it goes into the collection, or use the schema option so the collection rejects bad rows. Log the rejected rows, and report an error with `reportError` if the problem is ongoing. Do not write bad rows to the collection to get past a sync error, because the live queries will show them.

## 117: How do you handle very large initial loads?

Use on-demand mode, or split the first load into pages. Preload only what the first screen needs. Show a loading state with `isLoading`, and let the rest of the data arrive in the background. This keeps the first render fast.

## 118: How do you decide the right key for a collection?

Use an id that the server owns and never reuses. Make sure it is unique across the whole collection, not just one page. If the server has no stable id, create one on the server, and do not rely on array position or a name that can change.

## 119: What would you check before shipping a TanStack DB feature?

Check the pinned versions, the handler error paths, and the retry behavior. Check that the server checks permissions on every write. Check the status flags in the UI, and test offline and reload cases. Finally, check the memory use on a large data set.

## 120: How would you explain TanStack DB to a senior developer in one minute?

TanStack DB keeps the client data in typed collections and gives you live queries over them. Writes change the local state at once and go to the server through handlers or actions. Sync engines fill the collections and keep them up to date. It is a good fit when many screens share and change the same data, and it is still a pre-1.0 release, so pin versions and test the sync path.
