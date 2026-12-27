# Offline-First and Sync (CRDTs) Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions about offline-first apps and data sync: 50 easy, 50 moderate and 50 advanced. It covers service workers, the Cache Storage API, IndexedDB, outbox queues, Background Sync, conflict resolution (last-write-wins, vector clocks, operational transformation and CRDTs), and the Yjs and Automerge libraries. Browser answers follow current APIs in modern Chromium, Firefox and Safari, and the notes call out where support differs.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is an offline-first app?](#1-what-is-an-offline-first-app)
- [2: How is offline-first different from offline-capable?](#2-how-is-offline-first-different-from-offline-capable)
- [3: What is local-first software?](#3-what-is-local-first-software)
- [4: What are the main parts of an offline-first web app?](#4-what-are-the-main-parts-of-an-offline-first-web-app)
- [5: How do you detect whether the browser is online?](#5-how-do-you-detect-whether-the-browser-is-online)
- [6: Why is navigator.onLine not enough to know the server is reachable?](#6-why-is-navigatoronline-not-enough-to-know-the-server-is-reachable)
- [7: What is a service worker?](#7-what-is-a-service-worker)
- [8: What are the stages of a service worker lifecycle?](#8-what-are-the-stages-of-a-service-worker-lifecycle)
- [9: How do you register a service worker?](#9-how-do-you-register-a-service-worker)
- [10: What is the Cache Storage API?](#10-what-is-the-cache-storage-api)
- [11: How do you serve files from cache with a fetch handler?](#11-how-do-you-serve-files-from-cache-with-a-fetch-handler)
- [12: What does event.respondWith do?](#12-what-does-eventrespondwith-do)
- [13: What is the difference between cache-first and network-first?](#13-what-is-the-difference-between-cache-first-and-network-first)
- [14: What is stale-while-revalidate?](#14-what-is-stale-while-revalidate)
- [15: What does self.skipWaiting do?](#15-what-does-selfskipwaiting-do)
- [16: What does clients.claim do?](#16-what-does-clientsclaim-do)
- [17: What is IndexedDB?](#17-what-is-indexeddb)
- [18: How do you open an IndexedDB database?](#18-how-do-you-open-an-indexeddb-database)
- [19: What is an object store and a key path in IndexedDB?](#19-what-is-an-object-store-and-a-key-path-in-indexeddb)
- [20: Why are IndexedDB transactions short-lived?](#20-why-are-indexeddb-transactions-short-lived)
- [21: How do you read and write IndexedDB with the idb library?](#21-how-do-you-read-and-write-indexeddb-with-the-idb-library)
- [22: Why is localStorage a poor fit for offline data?](#22-why-is-localstorage-a-poor-fit-for-offline-data)
- [23: How do you check how much storage your app can use?](#23-how-do-you-check-how-much-storage-your-app-can-use)
- [24: What is storage eviction and how do you reduce it?](#24-what-is-storage-eviction-and-how-do-you-reduce-it)
- [25: What is an app shell?](#25-what-is-an-app-shell)
- [26: What is an outbox or sync queue?](#26-what-is-an-outbox-or-sync-queue)
- [27: How do you store a sync queue in IndexedDB?](#27-how-do-you-store-a-sync-queue-in-indexeddb)
- [28: Why does a sync queue need idempotent operations?](#28-why-does-a-sync-queue-need-idempotent-operations)
- [29: What is the Background Sync API?](#29-what-is-the-background-sync-api)
- [30: How do you handle the sync event in a service worker?](#30-how-do-you-handle-the-sync-event-in-a-service-worker)
- [31: Which browsers support Background Sync?](#31-which-browsers-support-background-sync)
- [32: What is Periodic Background Sync?](#32-what-is-periodic-background-sync)
- [33: What is optimistic UI?](#33-what-is-optimistic-ui)
- [34: What is a conflict in offline sync?](#34-what-is-a-conflict-in-offline-sync)
- [35: What is last-write-wins (LWW)?](#35-what-is-last-write-wins-lww)
- [36: What is the main risk of last-write-wins?](#36-what-is-the-main-risk-of-last-write-wins)
- [37: Why are device clocks unreliable for ordering events?](#37-why-are-device-clocks-unreliable-for-ordering-events)
- [38: What is a Lamport timestamp?](#38-what-is-a-lamport-timestamp)
- [39: How does a version number or ETag help prevent lost updates?](#39-how-does-a-version-number-or-etag-help-prevent-lost-updates)
- [40: What is the difference between push and pull sync?](#40-what-is-the-difference-between-push-and-pull-sync)
- [41: Why send deltas instead of full documents?](#41-why-send-deltas-instead-of-full-documents)
- [42: What is a CRDT?](#42-what-is-a-crdt)
- [43: What are the two main families of CRDTs?](#43-what-are-the-two-main-families-of-crdts)
- [44: What properties must a CRDT merge function have?](#44-what-properties-must-a-crdt-merge-function-have)
- [45: What is a G-Counter?](#45-what-is-a-g-counter)
- [46: What is a PN-Counter?](#46-what-is-a-pn-counter)
- [47: What is a grow-only set?](#47-what-is-a-grow-only-set)
- [48: What is an LWW-Register CRDT?](#48-what-is-an-lww-register-crdt)
- [49: What is Yjs?](#49-what-is-yjs)
- [50: What is Automerge?](#50-what-is-automerge)

### Moderate Questions (51-100)

- [51: How does Yjs represent a document?](#51-how-does-yjs-represent-a-document)
- [52: How do you set values in a Y.Map?](#52-how-do-you-set-values-in-a-ymap)
- [53: How do you insert and delete text in Y.Text?](#53-how-do-you-insert-and-delete-text-in-ytext)
- [54: Why should you wrap Yjs edits in doc.transact?](#54-why-should-you-wrap-yjs-edits-in-doctransact)
- [55: How do you listen for changes in a Yjs document?](#55-how-do-you-listen-for-changes-in-a-yjs-document)
- [56: What is the origin argument in Yjs?](#56-what-is-the-origin-argument-in-yjs)
- [57: How do you compute a diff between two Yjs replicas?](#57-how-do-you-compute-a-diff-between-two-yjs-replicas)
- [58: How do you apply a remote update in Yjs?](#58-how-do-you-apply-a-remote-update-in-yjs)
- [59: How do you sync a Yjs document over WebSocket?](#59-how-do-you-sync-a-yjs-document-over-websocket)
- [60: How does Yjs persist a document in the browser?](#60-how-does-yjs-persist-a-document-in-the-browser)
- [61: How do you combine local storage and server sync in Yjs?](#61-how-do-you-combine-local-storage-and-server-sync-in-yjs)
- [62: What is Yjs awareness?](#62-what-is-yjs-awareness)
- [63: What is Y.UndoManager?](#63-what-is-yundomanager)
- [64: What happens when two users insert text at the same spot in Yjs?](#64-what-happens-when-two-users-insert-text-at-the-same-spot-in-yjs)
- [65: What are tombstones in Yjs?](#65-what-are-tombstones-in-yjs)
- [66: What is garbage collection in Yjs?](#66-what-is-garbage-collection-in-yjs)
- [67: What is Automerge's data model?](#67-what-is-automerges-data-model)
- [68: How do you make changes in Automerge?](#68-how-do-you-make-changes-in-automerge)
- [69: How do you merge two Automerge documents?](#69-how-do-you-merge-two-automerge-documents)
- [70: How do you save and load an Automerge document?](#70-how-do-you-save-and-load-an-automerge-document)
- [71: How does the Automerge sync protocol work?](#71-how-does-the-automerge-sync-protocol-work)
- [72: What is the difference between state-based and operation-based sync in these libraries?](#72-what-is-the-difference-between-state-based-and-operation-based-sync-in-these-libraries)
- [73: How do you choose between Yjs and Automerge?](#73-how-do-you-choose-between-yjs-and-automerge)
- [74: What is operational transformation (OT)?](#74-what-is-operational-transformation-ot)
- [75: Why is operational transformation hard to get right?](#75-why-is-operational-transformation-hard-to-get-right)
- [76: Where is operational transformation used?](#76-where-is-operational-transformation-used)
- [77: How do OT and CRDTs differ in their design?](#77-how-do-ot-and-crdts-differ-in-their-design)
- [78: What is a vector clock?](#78-what-is-a-vector-clock)
- [79: How do vector clocks detect concurrent edits?](#79-how-do-vector-clocks-detect-concurrent-edits)
- [80: How do you resolve conflicts on a field with a custom merge rule?](#80-how-do-you-resolve-conflicts-on-a-field-with-a-custom-merge-rule)
- [81: What is a three-way merge in offline sync?](#81-what-is-a-three-way-merge-in-offline-sync)
- [82: How do you handle a delete on one device and an edit on another?](#82-how-do-you-handle-a-delete-on-one-device-and-an-edit-on-another)
- [83: How do you handle unique values, such as usernames, while offline?](#83-how-do-you-handle-unique-values-such-as-usernames-while-offline)
- [84: What is a sync engine?](#84-what-is-a-sync-engine)
- [85: How does a sync engine differ from hand-built sync?](#85-how-does-a-sync-engine-differ-from-hand-built-sync)
- [86: How do mutation-based sync engines reconcile changes?](#86-how-do-mutation-based-sync-engines-reconcile-changes)
- [87: How do you version an outbox when the data schema changes?](#87-how-do-you-version-an-outbox-when-the-data-schema-changes)
- [88: How do you handle an expired session during sync?](#88-how-do-you-handle-an-expired-session-during-sync)
- [89: How do you retry sync with exponential backoff and jitter?](#89-how-do-you-retry-sync-with-exponential-backoff-and-jitter)
- [90: How do you batch outbox writes to the server?](#90-how-do-you-batch-outbox-writes-to-the-server)
- [91: How do you keep the local database from growing too large?](#91-how-do-you-keep-the-local-database-from-growing-too-large)
- [92: How do you run IndexedDB schema migrations on the client?](#92-how-do-you-run-indexeddb-schema-migrations-on-the-client)
- [93: How do you test offline behavior?](#93-how-do-you-test-offline-behavior)
- [94: How do you test sync conflicts?](#94-how-do-you-test-sync-conflicts)
- [95: How do you store large binary files for offline use?](#95-how-do-you-store-large-binary-files-for-offline-use)
- [96: What is the Origin Private File System?](#96-what-is-the-origin-private-file-system)
- [97: How do you encrypt local data in the browser?](#97-how-do-you-encrypt-local-data-in-the-browser)
- [98: What security risks come with offline sync?](#98-what-security-risks-come-with-offline-sync)
- [99: How do you show sync status to users?](#99-how-do-you-show-sync-status-to-users)
- [100: What are common mistakes when building offline-first apps?](#100-what-are-common-mistakes-when-building-offline-first-apps)

### Advanced Questions (101-150)

- [101: How do CRDTs guarantee that replicas converge?](#101-how-do-crdts-guarantee-that-replicas-converge)
- [102: Why do tombstones make CRDTs grow, and how do you limit it?](#102-why-do-tombstones-make-crdts-grow-and-how-do-you-limit-it)
- [103: How does Yjs order concurrent inserts?](#103-how-does-yjs-order-concurrent-inserts)
- [104: What does Yjs do with updates that arrive out of order?](#104-what-does-yjs-do-with-updates-that-arrive-out-of-order)
- [105: How does Automerge store its history?](#105-how-does-automerge-store-its-history)
- [106: How do you bound the size of an Automerge document's history?](#106-how-do-you-bound-the-size-of-an-automerge-documents-history)
- [107: How would you design a CRDT for a shopping cart?](#107-how-would-you-design-a-crdt-for-a-shopping-cart)
- [108: Why is an OR-Set better than a G-Set for removals?](#108-why-is-an-or-set-better-than-a-g-set-for-removals)
- [109: What is the difference between add-wins and remove-wins sets?](#109-what-is-the-difference-between-add-wins-and-remove-wins-sets)
- [110: How do you protect a CRDT system from malicious or buggy peers?](#110-how-do-you-protect-a-crdt-system-from-malicious-or-buggy-peers)
- [111: How do you handle access control with CRDTs?](#111-how-do-you-handle-access-control-with-crdts)
- [112: How do end-to-end encrypted sync systems work with CRDTs?](#112-how-do-end-to-end-encrypted-sync-systems-work-with-crdts)
- [113: How do you scale a Yjs room to many users?](#113-how-do-you-scale-a-yjs-room-to-many-users)
- [114: How do you handle very large Yjs documents?](#114-how-do-you-handle-very-large-yjs-documents)
- [115: What is a Yjs snapshot?](#115-what-is-a-yjs-snapshot)
- [116: How do you build a rich text editor on Yjs?](#116-how-do-you-build-a-rich-text-editor-on-yjs)
- [117: What is the cost of a CRDT for text compared with OT?](#117-what-is-the-cost-of-a-crdt-for-text-compared-with-ot)
- [118: How do you handle a long offline device that comes back with a huge backlog?](#118-how-do-you-handle-a-long-offline-device-that-comes-back-with-a-huge-backlog)
- [119: How do you avoid overwhelming the server on the first sync?](#119-how-do-you-avoid-overwhelming-the-server-on-the-first-sync)
- [120: How do you change a document's schema when it is a CRDT?](#120-how-do-you-change-a-documents-schema-when-it-is-a-crdt)
- [121: How do you migrate an Automerge document to a new shape?](#121-how-do-you-migrate-an-automerge-document-to-a-new-shape)
- [122: How do you keep a reordered list in order without conflicts?](#122-how-do-you-keep-a-reordered-list-in-order-without-conflicts)
- [123: What makes moving items inside a tree hard in a CRDT?](#123-what-makes-moving-items-inside-a-tree-hard-in-a-crdt)
- [124: How do you avoid a lost update in a last-write-wins counter?](#124-how-do-you-avoid-a-lost-update-in-a-last-write-wins-counter)
- [125: What are causal consistency and eventual consistency?](#125-what-are-causal-consistency-and-eventual-consistency)
- [126: How do you reason about the CAP trade-off for an offline app?](#126-how-do-you-reason-about-the-cap-trade-off-for-an-offline-app)
- [127: How do you make server-side replay of an outbox idempotent?](#127-how-do-you-make-server-side-replay-of-an-outbox-idempotent)
- [128: What is a lastMutationID, and how is it used?](#128-what-is-a-lastmutationid-and-how-is-it-used)
- [129: Why use server-assigned sequence numbers instead of client clocks for ordering?](#129-why-use-server-assigned-sequence-numbers-instead-of-client-clocks-for-ordering)
- [130: How do you debug two clients that show different data?](#130-how-do-you-debug-two-clients-that-show-different-data)
- [131: What are the Yjs update encoding formats?](#131-what-are-the-yjs-update-encoding-formats)
- [132: How do you keep the UI smooth when a device has a big sync backlog?](#132-how-do-you-keep-the-ui-smooth-when-a-device-has-a-big-sync-backlog)
- [133: How do service worker updates reach users in production?](#133-how-do-service-worker-updates-reach-users-in-production)
- [134: What are the risks of caching API responses in a service worker?](#134-what-are-the-risks-of-caching-api-responses-in-a-service-worker)
- [135: How do you version and clean up caches in a service worker?](#135-how-do-you-version-and-clean-up-caches-in-a-service-worker)
- [136: How do you choose between best-effort and persistent storage?](#136-how-do-you-choose-between-best-effort-and-persistent-storage)
- [137: How do you sync on Safari, which lacks Background Sync?](#137-how-do-you-sync-on-safari-which-lacks-background-sync)
- [138: How do you stop two tabs from sending the same outbox twice?](#138-how-do-you-stop-two-tabs-from-sending-the-same-outbox-twice)
- [139: How do you coordinate sync across tabs?](#139-how-do-you-coordinate-sync-across-tabs)
- [140: When would you choose a CRDT over a server-authoritative design with optimistic updates?](#140-when-would-you-choose-a-crdt-over-a-server-authoritative-design-with-optimistic-updates)
- [141: How do you sync only part of a large dataset to a device?](#141-how-do-you-sync-only-part-of-a-large-dataset-to-a-device)
- [142: How do you handle clock skew for server-assigned timestamps?](#142-how-do-you-handle-clock-skew-for-server-assigned-timestamps)
- [143: What makes merging rich text with formatting hard?](#143-what-makes-merging-rich-text-with-formatting-hard)
- [144: Which metrics show whether sync is healthy in production?](#144-which-metrics-show-whether-sync-is-healthy-in-production)
- [145: How do you handle permission revocation for an offline client?](#145-how-do-you-handle-permission-revocation-for-an-offline-client)
- [146: What do you do when automatic merge produces a result that is wrong for the business?](#146-what-do-you-do-when-automatic-merge-produces-a-result-that-is-wrong-for-the-business)
- [147: A user edits offline for a week, and the server schema changed in the meantime. What is your approach?](#147-a-user-edits-offline-for-a-week-and-the-server-schema-changed-in-the-meantime-what-is-your-approach)
- [148: Two users change a shared bank balance offline. An LWW register loses one change. How do you fix it?](#148-two-users-change-a-shared-bank-balance-offline-an-lww-register-loses-one-change-how-do-you-fix-it)
- [149: How do you test that a CRDT merge is correct?](#149-how-do-you-test-that-a-crdt-merge-is-correct)
- [150: When should you not build an offline-first app?](#150-when-should-you-not-build-an-offline-first-app)

---

# Easy Questions (1-50)

## 1: What is an offline-first app?

An offline-first app is built so the user can read and write data without a network connection. The local device is the first place data goes, and the server is a copy that gets updated when the device is online. The app keeps working when the network is slow or gone, and sync happens in the background.

## 2: How is offline-first different from offline-capable?

An offline-capable app usually adds a fallback, such as a cached page or a "you are offline" message, on top of a design that expects the network. An offline-first app starts from the opposite assumption: the network is optional, so the local data store and the write path are the main design, and sync is added on top.

## 3: What is local-first software?

Local-first software is a related idea where the user's copy of the data on their device is the primary copy. Users own their data, work is fast because reads and writes never wait for a server, and the app can sync with other devices or a server when it can. The term comes from a 2019 essay by Ink and Switch, a research lab that works on this area.

## 4: What are the main parts of an offline-first web app?

Most apps have four parts: a local store (usually IndexedDB), a way to cache the app's code and assets (a service worker and Cache Storage), an outbox or sync layer that sends local changes to the server, and a conflict strategy that decides what happens when two copies disagree. The server side needs endpoints that accept batches of changes and return the latest state.

## 5: How do you detect whether the browser is online?

Use `navigator.onLine` together with the `online` and `offline` window events:

```js
window.addEventListener("online", () => flushOutbox());
window.addEventListener("offline", () => showOfflineBanner());

if (navigator.onLine) {
  flushOutbox();
}
```

## 6: Why is navigator.onLine not enough to know the server is reachable?

`navigator.onLine` only tells you whether the device has a network interface that is connected. It can return true on a captive Wi-Fi portal, a VPN that drops packets, or a network with no internet route. Treat it as a hint. Real reachability comes from a failed or successful request to your own server, often a small health check endpoint.

## 7: What is a service worker?

A service worker is a script that runs in the background, separate from the page. It can intercept network requests from the pages it controls, handle push messages, and run sync tasks. It only runs on secure origins (HTTPS or localhost), and it has no access to the DOM.

## 8: What are the stages of a service worker lifecycle?

A service worker goes through registration, installation, waiting, and activation. The `install` event is where you usually pre-cache app files. After install, the new worker waits until no page is using the old worker, then the `activate` event runs and the new worker takes control. This waiting step is why users sometimes keep an old version until all tabs close.

## 9: How do you register a service worker?

Register it from your page code, and keep the file at the site root or set its scope explicitly:

```js
if ("serviceWorker" in navigator) {
  navigator.serviceWorker.register("/sw.js", { scope: "/" }).catch((err) => {
    console.error("Service worker registration failed", err);
  });
}
```

## 10: What is the Cache Storage API?

Cache Storage is a key-value store of HTTP request and response pairs, available to service workers and pages. You open a named cache with `caches.open(name)`, then use `put`, `match`, `delete`, and `keys` on it. It is separate from the HTTP cache the browser uses for normal page loads.

## 11: How do you serve files from cache with a fetch handler?

In the service worker, intercept `fetch` events and respond from the cache when there is a hit. Fall back to the network on a miss:

```js
self.addEventListener("fetch", (event) => {
  if (event.request.method !== "GET") return;

  event.respondWith(
    caches
      .match(event.request)
      .then((cached) => cached || fetch(event.request)),
  );
});
```

## 12: What does event.respondWith do?

`event.respondWith` takes a promise that resolves to a `Response`. The browser waits for that promise and uses the response as the result of the fetch. If you do not call `respondWith`, the request goes to the network as normal. Only one call per event is allowed.

## 13: What is the difference between cache-first and network-first?

Cache-first returns the cached copy when one exists and only goes to the network on a miss. It is fast and works offline, but users can see old content. Network-first tries the network and falls back to the cache when the request fails. It gives fresher data when online, but waits on a slow network. Pick cache-first for static assets with versioned file names, and network-first for data that changes often.

## 14: What is stale-while-revalidate?

Stale-while-revalidate returns the cached response right away, then fetches a fresh copy in the background and stores it for next time. The page gets fast responses, and the cache catches up over time. It fits content that can be a little old, such as an avatar or a product list. The fetch in the background is usually wrapped in `event.waitUntil` so the worker is not stopped too early.

## 15: What does self.skipWaiting do?

`self.skipWaiting()` lets a new service worker activate as soon as it installs, without waiting for old tabs to close. It is useful for fixing a broken worker quickly, but it can break a page that loaded assets from the old version. Many teams call it only after the user agrees to reload.

## 16: What does clients.claim do?

`clients.claim()` lets an active service worker take control of pages that are already open, without a reload. Call it inside the `activate` handler, usually together with `skipWaiting`. Without it, the first page load after install is not controlled by the worker.

## 17: What is IndexedDB?

IndexedDB is a browser database for structured data, including objects, arrays, dates, blobs, and files. It is asynchronous, supports indexes and transactions, and holds far more data than `localStorage`. It works in pages, workers, and service workers, which makes it the usual place to store offline data.

## 18: How do you open an IndexedDB database?

Call `indexedDB.open` with a name and a version number. Create stores inside the `upgradeneeded` handler, which runs when the version goes up:

```js
const request = indexedDB.open("app-db", 1);

request.onupgradeneeded = () => {
  const db = request.result;
  db.createObjectStore("todos", { keyPath: "id" });
};

request.onsuccess = () => {
  const db = request.result;
  console.log("Database ready", db.name, db.version);
};
```

## 19: What is an object store and a key path in IndexedDB?

An object store is a table of records. Each record needs a key. With a `keyPath` such as `'id'`, the key is read from a property of the stored object. You can also use `autoIncrement` so IndexedDB generates numeric keys. Indexes let you query by other properties, for example `createIndex('byDate', 'createdAt')`.

## 20: Why are IndexedDB transactions short-lived?

An IndexedDB transaction commits when there are no more pending requests and control returns to the event loop. If you await a network call inside a transaction, the transaction closes and the write fails. Fetch what you need first, then open the transaction and do the reads and writes in one go.

## 21: How do you read and write IndexedDB with the idb library?

The `idb` package is a small wrapper that turns IndexedDB requests into promises. It is maintained by Jake Archibald and is widely used:

```js
import { openDB } from "idb";

const db = await openDB("app-db", 1, {
  upgrade(database) {
    database.createObjectStore("todos", { keyPath: "id" });
  },
});

await db.put("todos", { id: "1", title: "Milk", done: false });
const todos = await db.getAll("todos");
```

## 22: Why is localStorage a poor fit for offline data?

`localStorage` is synchronous, so large reads and writes block the main thread. It stores only strings, so you must serialize every value. Its quota is small, usually around 5 MB per origin, and it has no indexes or transactions. It is fine for small settings, but not for a queue or a document cache.

## 23: How do you check how much storage your app can use?

Call `navigator.storage.estimate()`. It returns `usage` and `quota` in bytes. Use the numbers to warn users or to decide when to clear old cached data. The quota is shared across storage types for the origin, and the browser sets it based on free disk space, so the value is an estimate, not a fixed limit.

## 24: What is storage eviction and how do you reduce it?

By default, browsers can delete an origin's storage under pressure, which is called best-effort storage. Calling `navigator.storage.persist()` asks the browser to mark the storage as persistent. Chrome decides based on site engagement, Firefox asks the user, and Safari may still evict script-written data after a period without user activity. Persistence is a request, so do not assume the answer is yes.

## 25: What is an app shell?

The app shell is the small set of HTML, CSS, and JavaScript needed to render the UI frame. You cache it at install time, so the app opens instantly and shows its layout even offline. Data is then loaded from IndexedDB or the network and placed inside that shell.

## 26: What is an outbox or sync queue?

An outbox is a local table of changes the user made that the server has not confirmed yet. Each write goes into the local data store and into the outbox in the same transaction. A sync task reads the outbox in order, sends each change to the server, and removes it after the server accepts it. This keeps the user's changes safe across reloads and crashes.

## 27: How do you store a sync queue in IndexedDB?

Use a separate store with an auto-incrementing key, so the queue stays in the order the changes were made:

```js
import { openDB } from "idb";

const db = await openDB("app-db", 2, {
  upgrade(database) {
    database.createObjectStore("todos", { keyPath: "id" });
    database.createObjectStore("outbox", {
      keyPath: "seq",
      autoIncrement: true,
    });
  },
});

await db.add("outbox", {
  mutationId: crypto.randomUUID(),
  type: "todo.update",
  payload: { id: "1", done: true },
  createdAt: Date.now(),
});
```

## 28: Why does a sync queue need idempotent operations?

A request can reach the server and succeed, but the response can get lost on a bad network. The client then retries and sends the same change again. If each change has a client-generated ID, the server can record which IDs it has already applied and skip duplicates. Without this, a retry can create two tasks or add an amount twice.

## 29: What is the Background Sync API?

Background Sync lets a page ask the browser to fire a `sync` event in the service worker once the device has connectivity, even if the tab is closed. You register a tag from the page:

```js
const registration = await navigator.serviceWorker.ready;

if ("sync" in registration) {
  await registration.sync.register("flush-outbox");
}
```

## 30: How do you handle the sync event in a service worker?

Listen for the `sync` event, check the tag, and pass a promise to `event.waitUntil` so the browser keeps the worker alive while the work runs. The work usually reads the outbox from IndexedDB and posts each change to the server.

```js
self.addEventListener("sync", (event) => {
  if (event.tag === "flush-outbox") {
    event.waitUntil(flushOutbox());
  }
});
```

## 31: Which browsers support Background Sync?

The Background Sync API is available in Chromium-based browsers, including Chrome and Edge. Firefox and Safari do not support it at the time of writing. For those browsers, flush the outbox when the app starts, on `online` events, and when the page becomes visible again. Treat Background Sync as an extra, not the only way to sync.

## 32: What is Periodic Background Sync?

Periodic Background Sync lets an installed web app ask the browser to run a sync task at a rough interval, such as once a day. It is a Chromium feature that depends on site engagement and the user's settings, so the browser decides when it runs. It is useful for refreshing content, not for guaranteed delivery of user changes.

## 33: What is optimistic UI?

Optimistic UI updates the screen right away after the user acts, before the server confirms the change. If the server later rejects the change, the app rolls back the view or shows an error. This makes the app feel fast, and it is the normal pattern for offline writes, since the local store is updated first.

## 34: What is a conflict in offline sync?

A conflict happens when two copies of the same data change in different ways, and the system cannot apply both changes as they are. For example, two devices edit the same note while offline. Each device sends its change later, and the server has to decide what the final value should be.

## 35: What is last-write-wins (LWW)?

Last-write-wins keeps the value with the newest timestamp and drops the other write. It is simple and works well for fields that are set as a whole, such as a user's display name. It is often used as the default for records that do not need merging.

```js
function resolveLww(local, remote) {
  return local.updatedAt >= remote.updatedAt ? local : remote;
}
```

## 36: What is the main risk of last-write-wins?

LWW can silently lose data. If two users change different parts of the same record, one set of changes is dropped even though both were valid. It also depends on timestamps, so a device with a wrong clock can win every conflict. Use it for simple whole-value fields, and use a merge approach for lists or text.

## 37: Why are device clocks unreliable for ordering events?

Device clocks drift, can be set by hand, and can be far off on a phone that was offline for days. Two events on different devices cannot be ordered by wall clock time with certainty. Logical clocks, such as Lamport timestamps or vector clocks, track causality without depending on the time of day.

## 38: What is a Lamport timestamp?

A Lamport timestamp is a single counter per node. A node increments its counter for each local event. When it receives a message, it sets its counter to one more than the larger of its own counter and the counter in the message. The result gives a consistent order of causally related events, though it cannot tell whether two events were concurrent.

## 39: How does a version number or ETag help prevent lost updates?

The client sends the version it last saw, usually in an `If-Match` header or a `baseVersion` field. The server accepts the write only if its current version matches. If not, it returns a conflict status, such as 409 or 412, and the client has to fetch the latest data and reapply its change. This is optimistic concurrency control, and it works well for simple APIs.

```js
const res = await fetch(`/api/todos/${id}`, {
  method: "PATCH",
  headers: {
    "content-type": "application/json",
    "if-match": String(localVersion),
  },
  body: JSON.stringify({ done: true }),
});

if (res.status === 412) {
  // Refetch the row and decide what to do
}
```

## 40: What is the difference between push and pull sync?

Push sync sends local changes to the server as they happen, usually from the outbox. Pull sync asks the server for changes made since a known point, such as a cursor or a timestamp. Most offline apps need both: push to upload the user's work, and pull to receive changes from other devices.

## 41: Why send deltas instead of full documents?

A delta is only the change, not the whole record. Deltas use less bandwidth, reduce the chance of overwriting other people's work, and make it faster to sync on slow mobile networks. Full state transfers are simpler and useful for the first sync or for recovery, but they are costly when the document is large.

## 42: What is a CRDT?

A CRDT, or conflict-free replicated data type, is a data structure that can be copied to many replicas, changed on each one independently, and merged later with a guaranteed result. Every replica that has seen the same set of updates ends up with the same value. This removes the need for a central server to decide the winner.

## 43: What are the two main families of CRDTs?

State-based CRDTs (CvRDTs) send their full state, or a compact version of it, and merge states with a join function. Operation-based CRDTs (CmRDTs) send the operations and rely on the network to deliver each one with causal ordering. Many practical libraries use a delta-state version, which sends only the parts of the state that changed.

## 44: What properties must a CRDT merge function have?

For state-based CRDTs, the merge function must be commutative, associative, and idempotent. Commutative means the order of merging two states does not matter. Associative means grouping does not matter. Idempotent means merging the same state twice gives the same result. Together these mean replicas always converge, even if messages arrive late, out of order, or more than once.

## 45: What is a G-Counter?

A G-Counter is a grow-only counter. Each node keeps its own count in a map. The total is the sum of all node counts, and a merge takes the maximum count for each node. It can only increase, so it fits things like page views or likes if you do not need decrements.

```js
class GCounter {
  constructor(nodeId) {
    this.nodeId = nodeId;
    this.counts = {};
  }

  increment() {
    this.counts[this.nodeId] = (this.counts[this.nodeId] ?? 0) + 1;
  }

  value() {
    return Object.values(this.counts).reduce((sum, n) => sum + n, 0);
  }

  merge(other) {
    for (const [id, n] of Object.entries(other.counts)) {
      this.counts[id] = Math.max(this.counts[id] ?? 0, n);
    }
  }
}
```

## 46: What is a PN-Counter?

A PN-Counter combines two G-Counters, one for increments (P) and one for decrements (N). The value is the sum of P minus the sum of N. It supports both increments and decrements while keeping the merge rules, so it fits inventory counts or account balances when each change is a plain add or subtract.

## 47: What is a grow-only set?

A G-Set only supports adding items. Merging two sets is the union of their items, which is commutative, associative, and idempotent. Items can never be removed, so a G-Set fits tags or seen-message IDs where removal is not needed.

## 48: What is an LWW-Register CRDT?

An LWW-Register stores one value along with a timestamp and a node ID. The merge keeps the value with the larger timestamp, and uses the node ID to break ties. It is a CRDT because the merge rule is deterministic, so all replicas agree. It has the same weakness as last-write-wins: the newer write wins even when the change is not the one the user wanted.

## 49: What is Yjs?

Yjs is a JavaScript CRDT library for shared editing. It provides shared types such as maps, arrays, and text, and it syncs by exchanging binary updates. It is used in many collaborative editors and has providers for WebSocket, WebRTC, and IndexedDB storage.

## 50: What is Automerge?

Automerge is a JavaScript library, with a core written in Rust compiled to WebAssembly, that stores JSON-like documents as a history of changes. Each change is merged with changes from other copies, so two users can edit the same document offline and combine the results later. It has a binary save format and a built-in sync protocol.

# Moderate Questions (51-100)

## 51: How does Yjs represent a document?

A Yjs document is a `Y.Doc` that holds named shared types. The main types are `Y.Map` for keyed values, `Y.Array` for ordered lists, `Y.Text` for plain text with formatting, and `Y.XmlFragment` for tree-shaped rich text. You get a shared type by name from the doc, and the same name on every replica points to the same data.

```js
import * as Y from "yjs";

const doc = new Y.Doc();
const meta = doc.getMap("meta");
const todos = doc.getArray("todos");
const note = doc.getText("note");
```

## 52: How do you set values in a Y.Map?

Call `set` on the map. Values can be JSON-like objects or other shared types. Wrap several changes in `doc.transact` so they are applied as one update:

```js
const doc = new Y.Doc();
const meta = doc.getMap("meta");

doc.transact(() => {
  meta.set("title", "Groceries");
  meta.set("color", "green");
});

console.log(meta.get("title")); // 'Groceries'
```

## 53: How do you insert and delete text in Y.Text?

Use `insert(index, text)` and `delete(index, length)`. The index refers to the current state of the text on that replica:

```js
const note = doc.getText("note");

note.insert(0, "Hello world");
note.delete(6, 6);
note.insert(6, "there");

console.log(note.toString()); // 'Hello there'
```

## 54: Why should you wrap Yjs edits in doc.transact?

`doc.transact` groups every change inside the callback into one transaction. Observers and the `update` event fire once at the end, not once per change. That is faster and keeps the update size small. It also lets you pass an origin label for the whole batch.

## 55: How do you listen for changes in a Yjs document?

Use `doc.on('update', handler)` to get every binary update, which is what you send to other peers. Use `observe` or `observeDeep` on a shared type to get changes in readable form for your UI:

```js
doc.on("update", (update, origin) => {
  if (origin !== "remote") {
    sendToServer(update);
  }
});

doc.getArray("todos").observe((event) => {
  renderTodos(doc.getArray("todos").toJSON());
});
```

## 56: What is the origin argument in Yjs?

The origin is a label you pass to `doc.transact(fn, origin)`. It appears as the second argument of the `update` event and on the transaction in observers. You use it to skip echoing changes back to where they came from. For example, when you apply a server update, pass `'remote'` as the origin and skip that update in the send handler, so it is not sent back to the server.

## 57: How do you compute a diff between two Yjs replicas?

Each replica has a state vector, which is a compact summary of how many updates it has seen from each client. Ask the other side for its state vector, then encode only the missing updates:

```js
const remoteStateVector = await requestStateVectorFromPeer();
const diff = Y.encodeStateAsUpdate(doc, remoteStateVector);

sendToPeer(diff);
```

## 58: How do you apply a remote update in Yjs?

Call `Y.applyUpdate(doc, update, origin)` with the `Uint8Array` you received. Updates can arrive in any order and more than once, and Yjs handles both. If an update depends on a change you have not seen yet, Yjs keeps it pending until the missing change arrives.

```js
socket.on("update", (bytes) => {
  Y.applyUpdate(doc, new Uint8Array(bytes), "remote");
});
```

## 59: How do you sync a Yjs document over WebSocket?

Use the `WebsocketProvider` from the `y-websocket` package. It connects to a room name on your server, sends and receives updates, and reconnects after a drop:

```js
import * as Y from "yjs";
import { WebsocketProvider } from "y-websocket";

const doc = new Y.Doc();
const provider = new WebsocketProvider(
  "wss://example.com/yjs",
  "note-123",
  doc,
);

provider.on("status", ({ status }) => {
  console.log("Connection status:", status);
});
```

## 60: How does Yjs persist a document in the browser?

The `y-indexeddb` package stores updates in IndexedDB under a name you choose. On startup it loads the stored updates into the doc. Listen for the `synced` event to know when the local copy is ready to show:

```js
import * as Y from "yjs";
import { IndexeddbPersistence } from "y-indexeddb";

const doc = new Y.Doc();
const persistence = new IndexeddbPersistence("note-123", doc);

persistence.on("synced", () => {
  console.log("Loaded local copy", doc.getText("note").toString());
});
```

## 61: How do you combine local storage and server sync in Yjs?

Attach both providers to the same `Y.Doc`. The IndexedDB provider makes the document available offline and keeps it after a reload. The WebSocket provider exchanges updates with the server when the device is online. Yjs merges everything into the same document, so the order in which the providers catch up does not matter.

```js
const doc = new Y.Doc();
new IndexeddbPersistence("note-123", doc);
new WebsocketProvider("wss://example.com/yjs", "note-123", doc);
```

## 62: What is Yjs awareness?

Awareness is a separate, ephemeral channel for presence data, such as cursor positions, names, and colors. It is not stored in the document and it expires when a client disconnects. The `WebsocketProvider` exposes it as `provider.awareness`:

```js
provider.awareness.setLocalStateField("user", {
  name: "Ana",
  color: "#2563eb",
});

provider.awareness.on("change", () => {
  const peers = [...provider.awareness.getStates().values()];
  renderCursors(peers);
});
```

## 63: What is Y.UndoManager?

`Y.UndoManager` tracks changes made to one or more shared types and lets you undo and redo them. You can limit it to certain origins, so an undo only reverts your own edits and not changes from other users:

```js
const undoManager = new Y.UndoManager(todos, {
  trackedOrigins: new Set(["local"]),
});

doc.transact(() => todos.push([{ id: "2", title: "Eggs" }]), "local");

undoManager.undo();
```

## 64: What happens when two users insert text at the same spot in Yjs?

Yjs gives each character a unique ID made from the client ID and a clock. Inserts are placed relative to the IDs of neighboring characters, not raw positions. When two users type at the same spot, both inserts are kept, and every replica orders them the same way. Nothing is lost, although the final order can look different from what each user expected.

## 65: What are tombstones in Yjs?

A tombstone is a marker for a deleted item. Yjs does not remove deleted content right away, because other replicas may still refer to it, and removing it too early would break merges. Tombstones take space until garbage collection can drop the content safely.

## 66: What is garbage collection in Yjs?

Yjs can remove the content of deleted items and keep only a small structure for them. This keeps documents small over time. The `gc` option on `Y.Doc` controls it. You can turn it off, for example when you need the full history, but the document will grow.

```js
const doc = new Y.Doc({ gc: true });
```

## 67: What is Automerge's data model?

An Automerge document is a JSON-like tree of maps, lists, text, numbers, strings, booleans, and counters. Every change is recorded in a history, and each change has a hash that refers to the changes it came after. Replicas exchange changes, and the merged result is the same on every replica that has the same changes.

## 68: How do you make changes in Automerge?

Use `Automerge.change`. It takes the current document and a callback. Inside the callback you edit a draft, and Automerge returns a new document. Documents are immutable, so the old one stays valid:

```js
import * as Automerge from "@automerge/automerge";

let doc = Automerge.from({ tasks: [] });

doc = Automerge.change(doc, { message: "Add task" }, (draft) => {
  draft.tasks.push({ title: "Milk", done: false });
});

console.log(doc.tasks.length); // 1
```

## 69: How do you merge two Automerge documents?

Call `Automerge.merge(localDoc, remoteDoc)`. It returns a new document that contains the changes from both. Merging is safe to repeat, and the order of the two arguments does not change the result:

```js
const merged = Automerge.merge(localDoc, remoteDoc);
```

## 70: How do you save and load an Automerge document?

`Automerge.save` returns a compact `Uint8Array` with the full history. `Automerge.load` turns those bytes back into a document. Store the bytes in IndexedDB or send them to a server:

```js
const bytes = Automerge.save(doc);
await db.put("docs", { id: "tasks", bytes });

const record = await db.get("docs", "tasks");
const restored = Automerge.load(record.bytes);
```

## 71: How does the Automerge sync protocol work?

Each peer keeps a sync state for every other peer. A peer creates a message with `generateSyncMessage` that describes what it has and what it is missing. The other peer applies it with `receiveSyncMessage`, and the loop repeats until no message is needed. The protocol uses only the changes each side lacks, so it works over any transport. Check the current Automerge docs for the exact return values, since they changed between major versions.

## 72: What is the difference between state-based and operation-based sync in these libraries?

Yjs and Automerge both sync by sending changes. Yjs sends binary updates with a state vector to find the missing ones. Automerge sends change history with its sync protocol. Neither one needs a central server to order operations, so both fit peer-to-peer or server-relayed setups. The practical difference is in size and API style, not in whether the result converges.

## 73: How do you choose between Yjs and Automerge?

Yjs has a strong text editing story, a large set of editor bindings such as ProseMirror, Tiptap, and CodeMirror, and mature providers. Automerge has a clear JSON-like model with full history and a save format that is easy to inspect. Pick Yjs for collaborative editors. Pick Automerge when you want versioned JSON documents and history that is easy to query. Test both with your real data size, because performance depends on the workload.

## 74: What is operational transformation (OT)?

Operational transformation is a way to merge concurrent edits. Each edit is an operation, such as insert at position 5. When an operation arrives after other operations it did not know about, a transform function changes its position so it has the same effect. A central server usually orders the operations, which makes OT simpler to reason about for text.

## 75: Why is operational transformation hard to get right?

Transform functions must satisfy rules such as TP1 and TP2 for every pair of operations. Missing one case can make replicas diverge. Adding new operation types, such as moves or formatting, needs new transform functions for every combination. This is why many teams prefer CRDTs, where the merge rules are built into the data structure.

## 76: Where is operational transformation used?

OT is used in several collaborative editors and libraries, including ShareDB and Etherpad. Google Docs was built on OT, and it is a well-known example of the approach at scale. Many newer editors use CRDTs, but OT still has a large installed base and is a common topic in interviews.

## 77: How do OT and CRDTs differ in their design?

OT usually needs a central server that orders operations, and each client transforms incoming operations against its own pending ones. CRDTs embed the ordering rules in the data, so replicas can merge in any order without a server to decide. OT tends to need less metadata per character, while CRDTs work better when peers sync directly or go offline for long periods.

## 78: What is a vector clock?

A vector clock is a map from node ID to a counter. Each node increments its own entry for each local event. When a message is sent, it carries the vector. When received, each entry takes the maximum of the local and remote values, and the local node increments its own entry. It records causality, so you can tell whether one event came before another.

```js
function mergeClocks(a, b) {
  const merged = { ...a };
  for (const [node, count] of Object.entries(b)) {
    merged[node] = Math.max(merged[node] ?? 0, count);
  }
  return merged;
}
```

## 79: How do vector clocks detect concurrent edits?

Compare two vector clocks entry by entry. If every entry in A is less than or equal to the matching entry in B, A happened before B. If it is the other way round, B happened before A. If some entries are greater in A and some are greater in B, the two events are concurrent and need a conflict strategy.

```js
function compareClocks(a, b) {
  let aAhead = false;
  let bAhead = false;

  for (const node of new Set([...Object.keys(a), ...Object.keys(b)])) {
    const x = a[node] ?? 0;
    const y = b[node] ?? 0;
    if (x > y) aAhead = true;
    if (y > x) bAhead = true;
  }

  if (aAhead && bAhead) return "concurrent";
  if (aAhead) return "after";
  if (bAhead) return "before";
  return "equal";
}
```

## 80: How do you resolve conflicts on a field with a custom merge rule?

Pick a rule that fits the meaning of the field. A tag list can use union, a status can use a fixed priority order (for example, "archived" beats "active"), and a quantity can use a counter that adds up the deltas. Store the rule next to the field's schema so the client and the server apply the same logic.

## 81: What is a three-way merge in offline sync?

A three-way merge compares your local change, the remote change, and the common ancestor they both came from. The ancestor tells you what each side changed. If only one side changed a field, take that change. If both changed it, you have a real conflict. Git uses this approach, and it works well for structured records.

## 82: How do you handle a delete on one device and an edit on another?

This is a classic conflict. Options are delete-wins, edit-wins, or keeping a tombstone that holds the edit so the user can restore the item. A common approach is to keep the record as deleted with a tombstone timestamp, and to resurrect it only when the edit is newer than the delete. Whatever you pick, document it, because users notice when items reappear or vanish.

## 83: How do you handle unique values, such as usernames, while offline?

Offline clients cannot check uniqueness reliably, because another client may claim the same value at the same time. Let the server be the authority. The client can save the value locally with a "pending" status, then show an error if the server rejects it. For stronger guarantees, reserve the value on the server first, then allow the write.

## 84: What is a sync engine?

A sync engine is a library or service that handles local storage, change tracking, sync transport, and conflict handling for your app. Examples include Replicache, Zero, PowerSync, ElectricSQL, and Dexie Cloud. You describe your data and mutations, and the engine takes care of the outbox, retries, and reconciliation.

## 85: How does a sync engine differ from hand-built sync?

A hand-built sync layer needs your own outbox, retry logic, cursor tracking, schema migrations, and conflict code. A sync engine supplies these parts and tested defaults, at the cost of a dependency and some constraints on how you model data. Build your own when your needs are narrow or unusual. Use an engine when the sync logic would otherwise be the hardest part of the product.

## 86: How do mutation-based sync engines reconcile changes?

In designs like Replicache, the client runs mutations locally against its cache and sends the mutation name and arguments to the server. The server runs the same logic against the authoritative data and returns the result. The client then rebases any pending mutations on top of the server state. This keeps business logic in one place and keeps the local UI fast.

## 87: How do you version an outbox when the data schema changes?

Store a schema version with each outbox entry. When the app starts with a newer schema, run a migration that converts older entries to the new shape before sending them. If the migration cannot convert an entry, move it to a dead-letter store and show the user a message. Never silently drop queued changes.

## 88: How do you handle an expired session during sync?

Pause the outbox when the server returns 401. Refresh the token, then resume with the same queue. Do not drop the queue or clear local data, because the user may have hours of offline work. If the refresh fails, keep the data locally and ask the user to sign in again.

## 89: How do you retry sync with exponential backoff and jitter?

Double the wait after each failure, cap it at a maximum, and add random jitter so many clients do not retry at the same moment. Retry only on network errors and 5xx responses. Do not retry 4xx errors, because they will fail again the same way.

```js
function retryDelay(attempt) {
  const cap = 30000;
  const base = Math.min(cap, 500 * 2 ** attempt);
  return Math.random() * base;
}

async function sendWithRetry(item, attempt = 0) {
  const res = await fetch("/api/mutations", {
    method: "POST",
    headers: { "content-type": "application/json" },
    body: JSON.stringify(item),
  });

  if (res.ok) return;
  if (res.status >= 400 && res.status < 500)
    throw new Error(`Rejected: ${res.status}`);

  await new Promise((resolve) => setTimeout(resolve, retryDelay(attempt)));
  return sendWithRetry(item, attempt + 1);
}
```

## 90: How do you batch outbox writes to the server?

Send several queued changes in one request, up to a size or count limit. This reduces round trips, which matter on mobile. Keep the order of the batch, and let the server return which mutation IDs it applied, so the client removes only those from the outbox.

## 91: How do you keep the local database from growing too large?

Delete data the user no longer needs, such as old completed items or cached pages that have not been opened for a long time. Keep an eviction policy, for example least recently used, and never evict unsynced outbox entries or data that has pending changes. Check usage with `navigator.storage.estimate()` before a large download.

## 92: How do you run IndexedDB schema migrations on the client?

Bump the version number in `openDB` and write each step in the `upgrade` callback, based on the old version. Keep each step small and do not depend on data that a later step will change. Test an upgrade from every version you have shipped, not just from the latest one.

```js
import { openDB } from "idb";

const db = await openDB("app-db", 3, {
  upgrade(database, oldVersion, newVersion, transaction) {
    if (oldVersion < 1) {
      database.createObjectStore("todos", { keyPath: "id" });
    }
    if (oldVersion < 2) {
      database.createObjectStore("outbox", {
        keyPath: "seq",
        autoIncrement: true,
      });
    }
    if (oldVersion < 3) {
      transaction.objectStore("todos").createIndex("byUpdated", "updatedAt");
    }
  },
});
```

## 93: How do you test offline behavior?

Chrome DevTools has an Offline checkbox in the Network panel, which is fine for manual checks. For automated tests, Playwright can set `context.setOffline(true)` and bring the network back later. Test the full cycle: make changes offline, reload, go online, and check that the server has every change exactly once.

## 94: How do you test sync conflicts?

Create two replicas of the same document, make different changes to each one, then sync them in both orders and compare the results. Property-based tests are good for this, because they try many random sequences of edits and check that every replica ends in the same state.

## 95: How do you store large binary files for offline use?

Use Cache Storage for files that the service worker serves, and use IndexedDB or the Origin Private File System for files the app writes. Upload large files in chunks, record which chunks are done, and resume after a failure. Store only references to big files in the document itself, not the bytes.

## 96: What is the Origin Private File System?

The Origin Private File System (OPFS) is a file system that is private to an origin. You get the root with `navigator.storage.getDirectory()`. It has fast synchronous access in a dedicated worker through `createSyncAccessHandle`, which makes it useful for databases that run in the browser, such as SQLite builds that use it as storage.

```js
const root = await navigator.storage.getDirectory();
const file = await root.getFileHandle("notes.bin", { create: true });
const writable = await file.createWritable();
await writable.write(new Uint8Array([1, 2, 3]));
await writable.close();
```

## 97: How do you encrypt local data in the browser?

Use the Web Crypto API. AES-GCM is a standard choice for symmetric encryption. Generate a key with `crypto.subtle.generateKey` and store it as a non-extractable `CryptoKey`, which IndexedDB can hold. Be clear about the threat model: encryption at rest protects against someone reading the disk, but not against malicious code running in your page.

```js
const key = await crypto.subtle.generateKey(
  { name: "AES-GCM", length: 256 },
  false,
  ["encrypt", "decrypt"],
);

const iv = crypto.getRandomValues(new Uint8Array(12));
const data = new TextEncoder().encode("secret note");
const cipher = await crypto.subtle.encrypt({ name: "AES-GCM", iv }, key, data);
```

## 98: What security risks come with offline sync?

Any update the client sends can be forged, so the server must check every change against the user's permissions. Cached data can leak on shared devices after logout, so clear the caches and IndexedDB on sign-out. Scope each sync request to one user and one document, and never trust a client-sent user ID.

## 99: How do you show sync status to users?

Show a clear state for the outbox: synced, pending with a count, error with a retry button, and offline. Include the time of the last successful sync. Users trust the app more when they can see that their changes are saved on the device even while they wait for the network.

## 100: What are common mistakes when building offline-first apps?

Teams often assume the network is reliable, forget to test offline paths, and skip idempotency on the server. They also use `localStorage` for queues, store clocks as the only ordering key, and clear the cache on logout without checking outbox contents. Another common mistake is adding offline support late, when the data model already assumes a single online writer.

# Advanced Questions (101-150)

## 101: How do CRDTs guarantee that replicas converge?

Convergence comes from the merge rules. If the merge is commutative, associative, and idempotent, then replicas that have seen the same set of updates reach the same state, whatever order the updates arrived in. The rules must hold for every state the data can reach, so the proof usually checks each operation type against them. Testing random orders of the same updates is a practical way to catch broken rules.

## 102: Why do tombstones make CRDTs grow, and how do you limit it?

Deleted items remain as tombstones so that late updates can still be placed correctly. Over months, a document with heavy editing can carry far more deleted items than live ones. Limit growth with garbage collection that removes content but keeps structure, by taking snapshots and starting a new document from the current state, or by using a coordinator that knows when every replica has seen a given point. The last option needs care, because a device that has been offline for a long time can still need old data.

## 103: How does Yjs order concurrent inserts?

Yjs uses an algorithm called YATA. Each inserted item records its left and right origins, which are the items next to it when it was created. When concurrent inserts have the same origin, YATA uses client IDs as a tiebreaker to pick a consistent order. The rules guarantee the same order on every replica, even when items arrive out of sequence.

## 104: What does Yjs do with updates that arrive out of order?

Yjs stores items that cannot be integrated yet, because a causal dependency is missing, and applies them once the dependency arrives. It also keeps a pending update for the same reason. The app does not need to buffer or sort updates itself. You can check for pending data through the internal state, but most apps do not need to.

## 105: How does Automerge store its history?

Automerge stores each change as a block with a hash. Each block lists the hashes of the changes it depends on, so the history is a directed acyclic graph. Two replicas can compare heads, which are the latest change hashes, and send only the blocks the other side does not have. The content hashes also let peers verify that a change is what its author wrote.

## 106: How do you bound the size of an Automerge document's history?

The history cannot be dropped without losing the ability to merge with older copies. A common approach is to save a snapshot of the current state, start a new document from it, and retire old peers that still use the old history. For long-lived data, store the history in a separate log and keep the active document small. Measure the size with `Automerge.save` before you decide how often to compact.

## 107: How would you design a CRDT for a shopping cart?

Use an OR-Set for the set of items, where each add has a unique tag, so a remove only removes the adds it has seen. For quantities, use a PN-Counter per item, so concurrent increments and decrements add up. A cart built this way keeps every change from every device. Price changes and checkout are separate concerns and belong on the server, not in the CRDT.

## 108: Why is an OR-Set better than a G-Set for removals?

A G-Set cannot remove items. An OR-Set (observed-remove set) tags each add with a unique ID. A remove deletes only the tags it has seen. If a concurrent add happens on another device, its tag is new, so the item stays. This gives add-wins behavior: if one device removes an item while another adds it, the item stays.

## 109: What is the difference between add-wins and remove-wins sets?

In an add-wins set, a concurrent add and remove of the same item leave the item in the set. In a remove-wins set, the removal takes priority and the item is gone. Pick based on what users expect. For a shared to-do list, add-wins avoids losing a task someone just added. For a blocklist, remove-wins may be safer.

## 110: How do you protect a CRDT system from malicious or buggy peers?

A CRDT merge only checks that the data is well formed, not that the change is allowed. A malicious peer can send a valid update that deletes everything or fills the document with junk. The server should validate every update against the schema and the user's permissions before it accepts it, and it should limit the size and rate of updates. Peer-to-peer setups need signed updates and a way to revoke peers.

## 111: How do you handle access control with CRDTs?

Access control lives in the server, because the CRDT itself does not know who the user is. The server filters which documents a client can subscribe to, rejects updates from users without write access, and stops sending updates when access is revoked. Revoking access does not remove data from a device that already has it, so the client must clear its local copy when the server says access is gone.

## 112: How do end-to-end encrypted sync systems work with CRDTs?

The client encrypts each update before sending it, so the server only stores ciphertext and cannot read the document. Peers share a document key through a key exchange, and the server stores and relays encrypted blobs. The trade-off is that the server cannot validate or merge the content, so schema checks and access rules must happen on the client, and the server can only enforce rules on metadata.

## 113: How do you scale a Yjs room to many users?

Each document is a room, so scale by spreading rooms across servers. Run a sticky routing layer that sends every client for one room to the same process. Use a pub/sub layer such as Redis so updates reach clients connected to other processes. The `y-redis` project is one example of this design. Persist updates to a database for durability and load the document from storage on the first connection.

## 114: How do you handle very large Yjs documents?

Split the data into subdocuments, so each part can load and sync on its own. Keep awareness data small, because it is sent often. Use garbage collection, and move large blobs such as images out of the document into object storage, keeping only a reference. For very large text, consider a viewport-based approach that loads only the visible part.

## 115: What is a Yjs snapshot?

A snapshot is a compact description of the document state at a point in time, including which items were deleted by then. `Y.snapshot(doc)` captures the current snapshot, and `Y.createDocFromSnapshot(doc, snapshot)` builds a new document as it looked at that point. Snapshots need the document to keep deleted content, so the `gc` option must be off for them to restore content:

```js
const doc = new Y.Doc({ gc: false });
const text = doc.getText("note");

text.insert(0, "First draft");
const snapshot = Y.snapshot(doc);

text.insert(0, "Updated ");

const past = Y.createDocFromSnapshot(doc, snapshot);
console.log(past.getText("note").toString()); // 'First draft'
```

## 116: How do you build a rich text editor on Yjs?

Use an editor binding that maps the editor's document model to a Yjs type. `y-prosemirror` connects ProseMirror, and Tiptap ships a Collaboration extension built on the same idea. Both store the document as a `Y.XmlFragment`. Keep the editor schema the same on every client, because the binding maps nodes by name, and handle undo with the binding's undo manager, not a plain one.

## 117: What is the cost of a CRDT for text compared with OT?

A CRDT often stores an ID for each character, plus links to its neighbors. That metadata can be several times the size of the text itself, which uses more memory and network. OT usually stores only the operations, and the server holds the current text. The gap has narrowed as CRDT libraries added compression, but it is still a real cost to measure in your own app.

## 118: How do you handle a long offline device that comes back with a huge backlog?

Send the change in batches and use a state vector diff so the device sends only what the server lacks. Pull the server's snapshot first if the device is far behind, then apply the device's changes on top. Show progress to the user, and keep the UI usable while the sync runs in a worker or with yields between batches, so the page does not freeze.

## 119: How do you avoid overwhelming the server on the first sync?

Use a checkpoint. The server keeps a recent full state, and clients fetch that checkpoint and then ask for updates after it. This avoids replaying every change ever made. Rate limit the sync endpoint, and add jitter so thousands of clients coming online after an outage do not all sync at the same instant.

## 120: How do you change a document's schema when it is a CRDT?

Prefer additive changes. Add new fields with defaults, and keep old field names readable until every client has upgraded. Renames are hard because the old and new names are separate keys that both need merging. Store a schema version in the document, and have each client upgrade the data it touches. Never delete a field that older clients still write.

## 121: How do you migrate an Automerge document to a new shape?

Load the old document, then run `Automerge.change` with a migration function that writes the new fields and removes the old ones in one change. Every client that runs the same migration produces changes that merge cleanly, but two clients migrating at the same time may both write the new field, which a merge rule must handle. Use a schema version field and make the migration idempotent, so running it twice does no harm.

## 122: How do you keep a reordered list in order without conflicts?

Assign each item a fractional index, which is a string that sorts between its neighbors, such as `a0` between `a` and `a1`. Moving an item only changes its own index, so two users moving different items do not conflict. Two users moving the same item to the same spot may still get two indexes, so the app should tie-break by item ID. The `fractional-indexing` npm package implements the key math.

## 123: What makes moving items inside a tree hard in a CRDT?

A move can create a cycle, for example moving a folder into its own child. Each replica may detect the cycle at a different time, and naive merges can end up with items that are disconnected from the root. The Kleppmann tree move algorithm handles this by keeping a log of moves and undoing and redoing moves that would form cycles, so every replica agrees on the final tree.

## 124: How do you avoid a lost update in a last-write-wins counter?

A plain LWW register stores a whole value, so two concurrent increments that each read 5 and write 6 leave the count at 6, not 7. The fix is to model the change as an operation, not a value. Store the increment as a delta, or use a PN-Counter. The rule is: if the business meaning is "add one," do not store "the new total."

## 125: What are causal consistency and eventual consistency?

Eventual consistency means that replicas converge once they stop receiving updates, with no promise about what users see before that. Causal consistency adds a guarantee that if one event caused another, every replica sees the cause first. CRDTs typically give causal consistency for free, because each update carries its dependencies. Strong consistency means every read sees the latest write, which requires coordination that offline clients cannot always get.

## 126: How do you reason about the CAP trade-off for an offline app?

During a partition, a system must choose between consistency and availability. An offline-first client chooses availability: it accepts writes locally, and reconciles later. This means users can see stale data or write conflicting changes, so the design must include merge rules or user-facing resolution. Systems that need a single valid answer at all times, such as seat booking with fixed inventory, need the server to stay the authority for those writes.

## 127: How do you make server-side replay of an outbox idempotent?

Give each client a stable ID and a sequence number for each mutation. The server keeps a table of the last sequence it applied per client, and applies only the mutations with a higher number. The table and the mutation writes go in one database transaction, so a crash cannot apply a change without recording it. A repeated batch is then harmless.

```js
// Server side, pseudo-code for a SQL-backed endpoint
async function applyMutation(db, clientId, seq, mutate) {
  await db.transaction(async (tx) => {
    const row = await tx.getClientSeq(clientId);
    if (row && seq <= row.lastSeq) return;

    await mutate(tx);
    await tx.setClientSeq(clientId, seq);
  });
}
```

## 128: What is a lastMutationID, and how is it used?

It is the highest mutation ID the server has applied for a given client. Mutation-based sync engines store it with the client's data. When the client reconnects, it compares its pending mutations with the server's lastMutationID, drops those already applied, and replays the rest on top of the latest server state. It is the core of exactly-once behavior on top of at-least-once delivery.

## 129: Why use server-assigned sequence numbers instead of client clocks for ordering?

Client clocks can be wrong, and clients cannot agree on a single timeline. A server-assigned sequence number gives one total order for each document or partition, which makes replay, pagination, and cursors simple. The trade-off is that offline changes get their number only when they reach the server, so they arrive after newer writes and still need a merge rule.

## 130: How do you debug two clients that show different data?

First check that both clients have the same state vector, or the same set of mutation IDs, to see which updates are missing. Dump the updates each side has, and replay them into a fresh document to confirm the merge result. Look at the schema version and the outbox on each device, because a client on an old schema can write data the newer one misreads. Compare the server copy as well, since divergence is often a missing update, not a merge bug.

## 131: What are the Yjs update encoding formats?

Yjs has a v1 format and a v2 format. The v2 functions are `Y.encodeStateAsUpdateV2` and `Y.applyUpdateV2`. V2 is usually smaller, especially for documents with many clients, but both sides must use the same version. Check the docs of your provider before switching, because some providers still send v1 updates by default.

```js
const update = Y.encodeStateAsUpdateV2(doc);
Y.applyUpdateV2(otherDoc, update);
```

## 132: How do you keep the UI smooth when a device has a big sync backlog?

Process the backlog in small batches and yield to the browser between batches with `await new Promise(requestAnimationFrame)` or `setTimeout(0)`. Move parsing and encoding to a web worker, and compress payloads when they are large. Show a progress indicator, and do not block navigation or input while sync runs.

## 133: How do service worker updates reach users in production?

When a new service worker file is deployed, the browser installs it in the background and leaves it waiting while old pages are open. Your page can detect this through `registration.waiting` and show a "reload to update" prompt. When the user accepts, the page posts a message to the waiting worker, which calls `skipWaiting`, and then the page reloads. This avoids mixing old and new assets in one session.

```js
registration.addEventListener("updatefound", () => {
  const worker = registration.installing;
  worker.addEventListener("statechange", () => {
    if (worker.state === "installed" && navigator.serviceWorker.controller) {
      showUpdatePrompt();
    }
  });
});
```

## 134: What are the risks of caching API responses in a service worker?

Cached API data can include private information. On a shared computer, the next user may see the first user's data. Cache only public or non-sensitive responses, store user data under a user-specific key, and clear the caches and IndexedDB on sign-out. Set `Cache-Control: private` or `no-store` on sensitive endpoints, since some caching layers respect those headers.

## 135: How do you version and clean up caches in a service worker?

Put a version string in the cache name, such as `app-v12`. In the `activate` event, delete every cache whose name does not match the current version. Keep the list of precached files in the same build step, so the cache always matches the deployed app. Without cleanup, old caches grow and take the user's storage quota.

## 136: How do you choose between best-effort and persistent storage?

Best-effort storage is the default. The browser can delete it under pressure, which is fine for a cache that can be refetched. Persistent storage is for data the user cannot get back from the server, such as drafts that have never synced. Request persistence only for that data, and keep an outbox so a drop in persistence does not lose changes that have not been sent.

## 137: How do you sync on Safari, which lacks Background Sync?

Trigger the outbox flush on the page's `online` event, on app start, and on `visibilitychange` when the page becomes visible. Keep a timer while the app is open, and retry with backoff when a request fails. Accept that changes made while the app is closed may wait until the user opens it again, and tell the user that their changes are saved on the device.

## 138: How do you stop two tabs from sending the same outbox twice?

Use the Web Locks API. `navigator.locks.request('outbox-flush', async () => { ... })` runs one callback at a time for a given name, across all tabs of the origin. The second tab waits or skips the run. Pair this with idempotent server handling, since a lock can still be lost if a tab closes in the middle of a request.

```js
await navigator.locks.request(
  "outbox-flush",
  { ifAvailable: true },
  async (lock) => {
    if (!lock) return;
    await flushOutbox();
  },
);
```

## 139: How do you coordinate sync across tabs?

Use a `BroadcastChannel` to tell other tabs when data changes, so they refresh their views. Pick one tab, or a `SharedWorker`, to own the network connection and the outbox. Every other tab reads from IndexedDB and listens for messages. This avoids duplicate connections and keeps one copy of the sync logic running.

```js
const channel = new BroadcastChannel("app-sync");

channel.postMessage({ type: "todos-changed" });

channel.addEventListener("message", (event) => {
  if (event.data.type === "todos-changed") {
    reloadTodosFromDb();
  }
});
```

## 140: When would you choose a CRDT over a server-authoritative design with optimistic updates?

Choose a CRDT when users edit the same document for long offline periods, when collaborators edit at the same time in the same place, and when losing a merge is worse than a slightly odd result. Choose a server-authoritative design when the rules are strict, such as payments, inventory, or permissions, or when the data is mostly one user's. Many real apps use both: CRDTs for documents, and server validation for the rest.

## 141: How do you sync only part of a large dataset to a device?

Define shapes or subscriptions, such as "this user's open projects" or "rows matching this filter." The server sends only rows that match, and the client records which shapes it has. When the filter changes, the client asks for the new shape and reuses rows it already has. ElectricSQL and PowerSync both take this approach, with different query models.

## 142: How do you handle clock skew for server-assigned timestamps?

Always set `updatedAt` on the server, not the client, and use the server clock for ordering across users. Clients can store a local timestamp for display, but they should not use it to decide which write wins. If the server clock also drifts across nodes, use a monotonic source per node and accept small ordering differences for records written at the same time.

## 143: What makes merging rich text with formatting hard?

Formatting marks such as bold or links span ranges, and two users can apply overlapping marks or delete text inside a marked range. A simple merge can produce a mark that covers the wrong text or that never ends. Systems such as Peritext address this with rules for how marks grow when text is typed at their edges. Yjs stores formatting as attributes on text, which handles most cases, but edge cases remain for overlapping marks.

## 144: Which metrics show whether sync is healthy in production?

Track the age of the oldest outbox entry, the number of pending mutations per client, the rate of retries and 4xx and 5xx responses, the time from local write to server acknowledgment, and the count of conflicts resolved by each rule. Alert when the outbox age grows, because that means users are stuck. Track the size of the stored state per document as well, since it grows over time.

## 145: How do you handle permission revocation for an offline client?

The client cannot know it lost access until it reconnects. When the server rejects a request or the sync stream closes with an access error, the client should stop sending, clear the document from local storage, and show a clear message. Keep the outbox entries that cannot be sent in a separate, clearly marked area, so the user can export them if the business allows it.

## 146: What do you do when automatic merge produces a result that is wrong for the business?

A CRDT always gives a valid merged result, but the result may not match the user's intent. Show the user a conflict view when the merge touched a field that matters, such as a price or a status. Keep the losing value so it can be restored. Log the conflict so you can improve the merge rule later.

## 147: A user edits offline for a week, and the server schema changed in the meantime. What is your approach?

First, keep the local data and the outbox, and do not reset the app. On startup, detect the schema version of the outbox entries and run a migration that converts each entry into the new shape. Entries that cannot be converted go to a dead-letter store with the original data, and the user sees a message with a way to review them. Test this path with a real old version before release, since it is hard to fix once users have queued data.

## 148: Two users change a shared bank balance offline. An LWW register loses one change. How do you fix it?

Store the change as an operation, such as "debit 40" or "credit 25," and not as the new balance. Apply each operation on every replica and sum them, which is what a PN-Counter does. The server still validates each operation against the real balance before it is accepted, and rejected operations are reported to the user. This keeps both changes and makes the rule match the business meaning.

## 149: How do you test that a CRDT merge is correct?

Use property-based tests, for example with `fast-check`. Generate random sequences of operations on several replicas, merge them in random orders and with duplicates, and assert that every replica ends in the same state. Check the three merge properties directly: commutativity, associativity, and idempotence. Add fixed regression tests for each conflict you have seen in production.

## 150: When should you not build an offline-first app?

Skip offline-first when the data is mostly read-only, when every action needs a live check against the server, such as payment capture or seat booking, or when the team cannot support the extra sync and testing work. A simple online app with good error handling and a short retry is cheaper to build and maintain. Offline-first makes sense when users work away from reliable networks, or when fast local response is a core part of the product.
