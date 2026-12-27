# Firebase and Firestore Interview Questions and Answers

_Last updated: December 9, 2026_

This is a list of 150 Firebase and Firestore interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced. The code uses the modular Web SDK (v9 and later, imported from `firebase/app`, `firebase/firestore` and `firebase/auth`), the `firebase-admin` package for Node.js (v14), the Cloud Functions for Firebase v2 API, and the Firestore security rules language.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Firebase?](#1-what-is-firebase)
- [2: What is Cloud Firestore?](#2-what-is-cloud-firestore)
- [3: How is Firestore different from the Realtime Database?](#3-how-is-firestore-different-from-the-realtime-database)
- [4: What are collections, documents and subcollections?](#4-what-are-collections-documents-and-subcollections)
- [5: How are document IDs created?](#5-how-are-document-ids-created)
- [6: How do you start Firebase in a web app with the modular SDK?](#6-how-do-you-start-firebase-in-a-web-app-with-the-modular-sdk)
- [7: What is the modular SDK and how is it different from the namespaced SDK?](#7-what-is-the-modular-sdk-and-how-is-it-different-from-the-namespaced-sdk)
- [8: How do you add a document with an auto-generated ID?](#8-how-do-you-add-a-document-with-an-auto-generated-id)
- [9: How do you write a document with a specific ID?](#9-how-do-you-write-a-document-with-a-specific-id)
- [10: How do you read one document?](#10-how-do-you-read-one-document)
- [11: How do you read all documents in a collection?](#11-how-do-you-read-all-documents-in-a-collection)
- [12: What is the difference between a DocumentSnapshot and a QuerySnapshot?](#12-what-is-the-difference-between-a-documentsnapshot-and-a-querysnapshot)
- [13: How do you update some fields of a document?](#13-how-do-you-update-some-fields-of-a-document)
- [14: What is the difference between setDoc with merge and updateDoc?](#14-what-is-the-difference-between-setdoc-with-merge-and-updatedoc)
- [15: How do you delete a document?](#15-how-do-you-delete-a-document)
- [16: Which data types does Firestore support?](#16-which-data-types-does-firestore-support)
- [17: How do you store the current time in Firestore?](#17-how-do-you-store-the-current-time-in-firestore)
- [18: What is a document reference?](#18-what-is-a-document-reference)
- [19: How do you filter documents?](#19-how-do-you-filter-documents)
- [20: How do you sort and limit query results?](#20-how-do-you-sort-and-limit-query-results)
- [21: Which operators can you use in a where clause?](#21-which-operators-can-you-use-in-a-where-clause)
- [22: What is a composite index?](#22-what-is-a-composite-index)
- [23: Does Firestore support full text search?](#23-does-firestore-support-full-text-search)
- [24: How do you listen for realtime changes?](#24-how-do-you-listen-for-realtime-changes)
- [25: Why should you unsubscribe from a listener?](#25-why-should-you-unsubscribe-from-a-listener)
- [26: What is the difference between getDoc and onSnapshot?](#26-what-is-the-difference-between-getdoc-and-onsnapshot)
- [27: What is a write batch?](#27-what-is-a-write-batch)
- [28: What is a transaction?](#28-what-is-a-transaction)
- [29: How do you increment a number without reading it first?](#29-how-do-you-increment-a-number-without-reading-it-first)
- [30: How do you add or remove items from an array field?](#30-how-do-you-add-or-remove-items-from-an-array-field)
- [31: How do you remove a single field from a document?](#31-how-do-you-remove-a-single-field-from-a-document)
- [32: What is Firebase Authentication?](#32-what-is-firebase-authentication)
- [33: How do you create a user with email and password?](#33-how-do-you-create-a-user-with-email-and-password)
- [34: How do you know who is signed in?](#34-how-do-you-know-who-is-signed-in)
- [35: What is the Firebase Emulator Suite?](#35-what-is-the-firebase-emulator-suite)
- [36: How do you connect the app to the Firestore emulator?](#36-how-do-you-connect-the-app-to-the-firestore-emulator)
- [37: What are Firestore security rules?](#37-what-are-firestore-security-rules)
- [38: What does a basic rule file look like?](#38-what-does-a-basic-rule-file-look-like)
- [39: What is test mode in Firestore?](#39-what-is-test-mode-in-firestore)
- [40: What is the Firebase Admin SDK?](#40-what-is-the-firebase-admin-sdk)
- [41: How do you use the Admin SDK in Node.js to write a document?](#41-how-do-you-use-the-admin-sdk-in-nodejs-to-write-a-document)
- [42: What is the difference between the client SDK and the Admin SDK?](#42-what-is-the-difference-between-the-client-sdk-and-the-admin-sdk)
- [43: How do you keep data available offline on the web?](#43-how-do-you-keep-data-available-offline-on-the-web)
- [44: What is a document path?](#44-what-is-a-document-path)
- [45: How do you count documents in a query?](#45-how-do-you-count-documents-in-a-query)
- [46: How do you load the next page of results?](#46-how-do-you-load-the-next-page-of-results)
- [47: What is Firebase Hosting?](#47-what-is-firebase-hosting)
- [48: What is the Firebase CLI used for?](#48-what-is-the-firebase-cli-used-for)
- [49: What is Cloud Storage for Firebase?](#49-what-is-cloud-storage-for-firebase)
- [50: How does Firestore billing work?](#50-how-does-firestore-billing-work)

### Moderate Questions (51-100)

- [51: How do you model a one-to-many relation in Firestore?](#51-how-do-you-model-a-one-to-many-relation-in-firestore)
- [52: When should you denormalize data in Firestore?](#52-when-should-you-denormalize-data-in-firestore)
- [53: How do you do a join-style query in Firestore?](#53-how-do-you-do-a-join-style-query-in-firestore)
- [54: What is a collection group query?](#54-what-is-a-collection-group-query)
- [55: What is the rule for range filters on more than one field?](#55-what-is-the-rule-for-range-filters-on-more-than-one-field)
- [56: How do you write an OR query?](#56-how-do-you-write-an-or-query)
- [57: How do you update a nested field without replacing the whole map?](#57-how-do-you-update-a-nested-field-without-replacing-the-whole-map)
- [58: What does metadata.hasPendingWrites tell you?](#58-what-does-metadatahaspendingwrites-tell-you)
- [59: What does includeMetadataChanges do?](#59-what-does-includemetadatachanges-do)
- [60: How do offline writes work?](#60-how-do-offline-writes-work)
- [61: How do you attach a type to your documents?](#61-how-do-you-attach-a-type-to-your-documents)
- [62: How do you run a read and then a write atomically?](#62-how-do-you-run-a-read-and-then-a-write-atomically)
- [63: What are the limits of a transaction?](#63-what-are-the-limits-of-a-transaction)
- [64: How do you set custom claims for a user in the Admin SDK?](#64-how-do-you-set-custom-claims-for-a-user-in-the-admin-sdk)
- [65: How do you verify a Firebase ID token on a server?](#65-how-do-you-verify-a-firebase-id-token-on-a-server)
- [66: How do you write an Express middleware that requires a signed-in user?](#66-how-do-you-write-an-express-middleware-that-requires-a-signed-in-user)
- [67: Why does the Admin SDK need no credentials on Google Cloud?](#67-why-does-the-admin-sdk-need-no-credentials-on-google-cloud)
- [68: How do you write a Cloud Function that runs when a document is created?](#68-how-do-you-write-a-cloud-function-that-runs-when-a-document-is-created)
- [69: What is the difference between onDocumentWritten and onDocumentUpdated?](#69-what-is-the-difference-between-ondocumentwritten-and-ondocumentupdated)
- [70: How do you avoid an infinite loop in a Firestore trigger?](#70-how-do-you-avoid-an-infinite-loop-in-a-firestore-trigger)
- [71: How does a Cloud Function get the document path?](#71-how-does-a-cloud-function-get-the-document-path)
- [72: What happens when a trigger fails?](#72-what-happens-when-a-trigger-fails)
- [73: How do you deploy only Firestore rules and indexes?](#73-how-do-you-deploy-only-firestore-rules-and-indexes)
- [74: How do you make a rule that only the owner can read and write, and only with valid data?](#74-how-do-you-make-a-rule-that-only-the-owner-can-read-and-write-and-only-with-valid-data)
- [75: What is the difference between resource and request.resource in rules?](#75-what-is-the-difference-between-resource-and-requestresource-in-rules)
- [76: How do you allow updates that only change certain fields?](#76-how-do-you-allow-updates-that-only-change-certain-fields)
- [77: How do you check a role stored in another document inside a rule?](#77-how-do-you-check-a-role-stored-in-another-document-inside-a-rule)
- [78: What are the limits on get and exists calls in rules?](#78-what-are-the-limits-on-get-and-exists-calls-in-rules)
- [79: Do security rules filter query results?](#79-do-security-rules-filter-query-results)
- [80: How do you test security rules?](#80-how-do-you-test-security-rules)
- [81: How do you paginate by offset and why is it costly?](#81-how-do-you-paginate-by-offset-and-why-is-it-costly)
- [82: How do you handle a snapshot listener that reads too many documents?](#82-how-do-you-handle-a-snapshot-listener-that-reads-too-many-documents)
- [83: Why does a document listener sometimes fire with no visible change?](#83-why-does-a-document-listener-sometimes-fire-with-no-visible-change)
- [84: What is a hotspot in Firestore?](#84-what-is-a-hotspot-in-firestore)
- [85: How do you avoid a counter hotspot?](#85-how-do-you-avoid-a-counter-hotspot)
- [86: How do you make a username unique?](#86-how-do-you-make-a-username-unique)
- [87: How do you upload a file and save its URL in Firestore?](#87-how-do-you-upload-a-file-and-save-its-url-in-firestore)
- [88: How do you handle Firestore errors in code?](#88-how-do-you-handle-firestore-errors-in-code)
- [89: How do you set up multi-tab offline persistence?](#89-how-do-you-set-up-multi-tab-offline-persistence)
- [90: How do you order a feed by creation time and page through it?](#90-how-do-you-order-a-feed-by-creation-time-and-page-through-it)
- [91: How do you bulk import data with the Admin SDK?](#91-how-do-you-bulk-import-data-with-the-admin-sdk)
- [92: How do you delete a whole collection?](#92-how-do-you-delete-a-whole-collection)
- [93: How do you sign in with Google in a web app?](#93-how-do-you-sign-in-with-google-in-a-web-app)
- [94: How do you use Firebase Auth with Firestore rules?](#94-how-do-you-use-firebase-auth-with-firestore-rules)
- [95: How do you check that a user verified their email in rules?](#95-how-do-you-check-that-a-user-verified-their-email-in-rules)
- [96: How do you convert a Firestore Timestamp to a JavaScript Date?](#96-how-do-you-convert-a-firestore-timestamp-to-a-javascript-date)
- [97: How do you store the same time value for a sort key and a display?](#97-how-do-you-store-the-same-time-value-for-a-sort-key-and-a-display)
- [98: How do you connect a Firestore emulator from the Admin SDK?](#98-how-do-you-connect-a-firestore-emulator-from-the-admin-sdk)
- [99: How do you test a Cloud Function locally?](#99-how-do-you-test-a-cloud-function-locally)
- [100: How do you check a field only when it exists in an update?](#100-how-do-you-check-a-field-only-when-it-exists-in-an-update)

### Advanced Questions (101-150)

- [101: How do Firestore indexes work internally?](#101-how-do-firestore-indexes-work-internally)
- [102: How do you turn off indexing for a field you never query?](#102-how-do-you-turn-off-indexing-for-a-field-you-never-query)
- [103: How do you deploy indexes from source control?](#103-how-do-you-deploy-indexes-from-source-control)
- [104: What consistency model does Firestore offer?](#104-what-consistency-model-does-firestore-offer)
- [105: How does the local cache support latency compensation?](#105-how-does-the-local-cache-support-latency-compensation)
- [106: What happens to a listener when the network drops?](#106-what-happens-to-a-listener-when-the-network-drops)
- [107: What are the document size and nesting limits?](#107-what-are-the-document-size-and-nesting-limits)
- [108: How do you avoid hotspots when writing at a high rate?](#108-how-do-you-avoid-hotspots-when-writing-at-a-high-rate)
- [109: How does a transaction handle conflicts?](#109-how-does-a-transaction-handle-conflicts)
- [110: How do you design a system that needs a counter with a very high write rate?](#110-how-do-you-design-a-system-that-needs-a-counter-with-a-very-high-write-rate)
- [111: How do you add a time-to-live (TTL) for documents?](#111-how-do-you-add-a-time-to-live-ttl-for-documents)
- [112: How do you migrate a document schema without downtime?](#112-how-do-you-migrate-a-document-schema-without-downtime)
- [113: How do you back up Firestore data?](#113-how-do-you-back-up-firestore-data)
- [114: How do you choose a database location?](#114-how-do-you-choose-a-database-location)
- [115: How do you implement full text search with Firestore as the source of truth?](#115-how-do-you-implement-full-text-search-with-firestore-as-the-source-of-truth)
- [116: How does vector search work in Firestore?](#116-how-does-vector-search-work-in-firestore)
- [117: How do you use App Check with Firestore?](#117-how-do-you-use-app-check-with-firestore)
- [118: How does rule-based rate limiting work?](#118-how-does-rule-based-rate-limiting-work)
- [119: How does a token refresh affect rules after you change custom claims?](#119-how-does-a-token-refresh-affect-rules-after-you-change-custom-claims)
- [120: How do you revoke a user's access right away?](#120-how-do-you-revoke-a-users-access-right-away)
- [121: How do you use session cookies with server-rendered pages?](#121-how-do-you-use-session-cookies-with-server-rendered-pages)
- [122: How would you design a social feed: fan-out on write or on read?](#122-how-would-you-design-a-social-feed-fan-out-on-write-or-on-read)
- [123: How would you design a multi-tenant app in Firestore?](#123-how-would-you-design-a-multi-tenant-app-in-firestore)
- [124: How would you store likes so that many users can like a post at once?](#124-how-would-you-store-likes-so-that-many-users-can-like-a-post-at-once)
- [125: How do you make a checkout flow safe with inventory?](#125-how-do-you-make-a-checkout-flow-safe-with-inventory)
- [126: How do you handle a Cloud Function that must run once per event?](#126-how-do-you-handle-a-cloud-function-that-must-run-once-per-event)
- [127: How does the Cloud Functions cold start affect Firestore use?](#127-how-does-the-cloud-functions-cold-start-affect-firestore-use)
- [128: What is the difference between Cloud Functions v1 and v2?](#128-what-is-the-difference-between-cloud-functions-v1-and-v2)
- [129: How do you keep cost low on a read-heavy app?](#129-how-do-you-keep-cost-low-on-a-read-heavy-app)
- [130: What usually causes a sudden spike in read cost?](#130-what-usually-causes-a-sudden-spike-in-read-cost)
- [131: How do you monitor Firestore in production?](#131-how-do-you-monitor-firestore-in-production)
- [132: How does a rules file get checked before deployment?](#132-how-does-a-rules-file-get-checked-before-deployment)
- [133: What is a common mistake with rules and list queries?](#133-what-is-a-common-mistake-with-rules-and-list-queries)
- [134: How do you handle a schema change in rules and clients at the same time?](#134-how-do-you-handle-a-schema-change-in-rules-and-clients-at-the-same-time)
- [135: How do you prevent data leaks through the client SDK?](#135-how-do-you-prevent-data-leaks-through-the-client-sdk)
- [136: How do you work with a document that may get large over time?](#136-how-do-you-work-with-a-document-that-may-get-large-over-time)
- [137: How would you design real-time chat in Firestore?](#137-how-would-you-design-real-time-chat-in-firestore)
- [138: How do you handle network partitions with transactions?](#138-how-do-you-handle-network-partitions-with-transactions)
- [139: How do you migrate from the Realtime Database to Firestore?](#139-how-do-you-migrate-from-the-realtime-database-to-firestore)
- [140: How do you handle a field with a very large array?](#140-how-do-you-handle-a-field-with-a-very-large-array)
- [141: How do you run a Firestore query on the server with more control than the client?](#141-how-do-you-run-a-firestore-query-on-the-server-with-more-control-than-the-client)
- [142: What happens when you sort by a field that some documents do not have?](#142-what-happens-when-you-sort-by-a-field-that-some-documents-do-not-have)
- [143: How do you check the database state in a test without the rules?](#143-how-do-you-check-the-database-state-in-a-test-without-the-rules)
- [144: How do you reduce the size of a client bundle that uses Firebase?](#144-how-do-you-reduce-the-size-of-a-client-bundle-that-uses-firebase)
- [145: How do you use Firebase with server-side rendering in a framework such as Next.js?](#145-how-do-you-use-firebase-with-server-side-rendering-in-a-framework-such-as-nextjs)
- [146: What is the role of security rules when you also use Cloud Functions?](#146-what-is-the-role-of-security-rules-when-you-also-use-cloud-functions)
- [147: How do you handle partial failures in a multi-document write?](#147-how-do-you-handle-partial-failures-in-a-multi-document-write)
- [148: How do you choose between a batch and a transaction?](#148-how-do-you-choose-between-a-batch-and-a-transaction)
- [149: What are the common causes of a permission denied error in production but not in the emulator?](#149-what-are-the-common-causes-of-a-permission-denied-error-in-production-but-not-in-the-emulator)
- [150: How would you design an order system that scales and stays consistent?](#150-how-would-you-design-an-order-system-that-scales-and-stays-consistent)

---

# Easy Questions (1-50)

## 1: What is Firebase?

Firebase is a platform from Google for building web and mobile apps. It gives you a hosted database, user sign-in, file storage, hosting, push messaging, serverless functions and analytics, so you do not have to run your own backend for these parts. Most of its products are used through client SDKs in the app, with optional server code through the Admin SDK and Cloud Functions.

## 2: What is Cloud Firestore?

Cloud Firestore is a NoSQL document database in Firebase. Data is stored as documents inside collections. It syncs data in realtime to clients, works offline on web and mobile, and scales automatically without you managing servers.

## 3: How is Firestore different from the Realtime Database?

Both are Firebase databases, but they store data differently. The Realtime Database stores one large JSON tree, while Firestore stores documents in collections that can be queried with filters, ordering and compound conditions. Firestore also has a more flexible query model and its own security rules and indexes. For new projects, Firestore is the usual choice.

## 4: What are collections, documents and subcollections?

A document is a record made of fields and values, such as `{ name: 'Ana', age: 31 }`. A collection is a group of documents. A subcollection is a collection that sits under a document, for example `users/abc/orders`. Collections hold only documents, and documents can hold subcollections.

## 5: How are document IDs created?

You can pick the ID yourself, for example a user ID from Firebase Auth, or let Firestore generate a random ID with `addDoc`. Generated IDs are random strings that are spread well across the database. Using a custom ID is useful when you need to find the document later without a query.

## 6: How do you start Firebase in a web app with the modular SDK?

You import the functions you need and call `initializeApp` once with your project config.

```javascript
import { initializeApp } from "firebase/app";
import { getFirestore } from "firebase/firestore";

const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "your-project.firebaseapp.com",
  projectId: "your-project",
  appId: "YOUR_APP_ID",
};

const app = initializeApp(firebaseConfig);
const db = getFirestore(app);
```

The config values are not secret. Access is controlled by security rules and Auth, not by hiding the config.

## 7: What is the modular SDK and how is it different from the namespaced SDK?

The modular SDK (v9 and later) lets you import only the functions you use, such as `getDoc` or `onSnapshot`, so bundlers can remove the rest. The older namespaced style uses calls like `firebase.firestore().collection('users').get()`. The namespaced API still works, but new code should use the modular API.

## 8: How do you add a document with an auto-generated ID?

Use `addDoc` with a collection reference. It returns a reference to the new document, and the ID is in `ref.id`.

```javascript
import { collection, addDoc, serverTimestamp } from "firebase/firestore";

const ref = await addDoc(collection(db, "posts"), {
  title: "Hello",
  createdAt: serverTimestamp(),
});
console.log(ref.id);
```

## 9: How do you write a document with a specific ID?

Use `setDoc` with a document reference. If the document already exists, `setDoc` replaces all its fields.

```javascript
import { doc, setDoc } from "firebase/firestore";

await setDoc(doc(db, "users", "user-123"), { name: "Ana", plan: "free" });
```

## 10: How do you read one document?

Use `getDoc` with a document reference. The result is a snapshot. Check `exists()` before you read `data()`, because `data()` returns `undefined` for a missing document.

```javascript
import { doc, getDoc } from "firebase/firestore";

const snap = await getDoc(doc(db, "users", "user-123"));
if (snap.exists()) {
  console.log(snap.id, snap.data());
} else {
  console.log("No such user");
}
```

## 11: How do you read all documents in a collection?

Use `getDocs` with a collection reference or a query. It returns a `QuerySnapshot`, and you loop over `snap.docs`.

```javascript
import { collection, getDocs } from "firebase/firestore";

const snap = await getDocs(collection(db, "posts"));
const posts = snap.docs.map((d) => ({ id: d.id, ...d.data() }));
```

## 12: What is the difference between a DocumentSnapshot and a QuerySnapshot?

A `DocumentSnapshot` holds one document, which you get from `getDoc` or from a document listener. A `QuerySnapshot` holds a list of documents from a query or a collection, which you get from `getDocs` or a query listener. Its `docs` array has one `QueryDocumentSnapshot` for each match.

## 13: How do you update some fields of a document?

Use `updateDoc`. It changes only the fields you pass. It fails with a `not-found` error if the document does not exist, so it will not create a new one.

```javascript
import { doc, updateDoc, serverTimestamp } from "firebase/firestore";

await updateDoc(doc(db, "users", "user-123"), {
  plan: "pro",
  updatedAt: serverTimestamp(),
});
```

## 14: What is the difference between setDoc with merge and updateDoc?

`setDoc` with `{ merge: true }` writes the fields you pass and keeps the other fields. It also creates the document if it does not exist. `updateDoc` only changes existing documents and fails when the document is missing. Use `merge` when you want an upsert, and `updateDoc` when a missing document should be an error.

## 15: How do you delete a document?

Use `deleteDoc` with a document reference. Deleting a document does not delete its subcollections. You have to delete those separately.

```javascript
import { doc, deleteDoc } from "firebase/firestore";

await deleteDoc(doc(db, "posts", "post-1"));
```

## 16: Which data types does Firestore support?

Firestore supports strings, numbers (integers and doubles), booleans, null, timestamps, geo points, byte arrays, references to other documents, arrays, and maps (nested objects). A single document can be up to 1 MiB in size.

## 17: How do you store the current time in Firestore?

Use `serverTimestamp()` in a write. Firestore sets the value on the server, so the clock on the user's device does not matter. You can also store a client time with `Timestamp.now()` or `Timestamp.fromDate(date)`, but those depend on the device clock.

## 18: What is a document reference?

A `DocumentReference` points to a document path and does not hold its data. You create one with `doc(db, 'users', 'user-123')`. A `CollectionReference` works the same way for collections and is created with `collection(db, 'users')`. Reading data requires a call such as `getDoc`.

## 19: How do you filter documents?

Use `query` with one or more `where` clauses. Each clause has a field, an operator and a value.

```javascript
import { collection, query, where, getDocs } from "firebase/firestore";

const q = query(collection(db, "posts"), where("published", "==", true));
const snap = await getDocs(q);
```

## 20: How do you sort and limit query results?

Add `orderBy` to sort and `limit` to cap the number of results.

```javascript
import { collection, query, orderBy, limit, getDocs } from "firebase/firestore";

const q = query(
  collection(db, "posts"),
  orderBy("createdAt", "desc"),
  limit(10),
);
const snap = await getDocs(q);
```

## 21: Which operators can you use in a where clause?

The main operators are `==`, `!=`, `<`, `<=`, `>`, `>=`, `array-contains`, `array-contains-any`, `in` and `not-in`. The `in` and `not-in` operators accept an array of up to 30 values. Firestore does not support "contains" for plain strings, so text search needs another tool.

## 22: What is a composite index?

A composite index covers a query that uses filters on more than one field, or a filter plus an `orderBy` on a different field. Firestore creates single-field indexes for you automatically. When a query needs a composite index and it does not exist, the query fails and the error message includes a link to create it.

## 23: Does Firestore support full text search?

Not in a way that matches words inside a string. A `where` clause on a string only does an exact or range match. For real text search, people usually add a search service such as Algolia, Typesense or Elasticsearch, and keep it in sync with Firestore using a Cloud Function.

## 24: How do you listen for realtime changes?

Use `onSnapshot` with a document or query. The callback runs once with the current data and again each time the data changes. It returns an unsubscribe function.

```javascript
import { doc, onSnapshot } from "firebase/firestore";

const unsubscribe = onSnapshot(doc(db, "users", "user-123"), (snap) => {
  console.log("Latest data:", snap.data());
});
```

## 25: Why should you unsubscribe from a listener?

A listener keeps a connection open and keeps reading documents as they change. This uses memory and billed reads. Call the function that `onSnapshot` returns when the component or screen is destroyed.

## 26: What is the difference between getDoc and onSnapshot?

`getDoc` reads the document once and returns a promise. `onSnapshot` keeps the connection open and calls your callback on every change. Use `getDoc` for data that is loaded once, and `onSnapshot` for data that must stay current.

## 27: What is a write batch?

A write batch groups several writes so they are applied together or not at all. You create it with `writeBatch(db)`, add operations, and then call `commit()`. A batch can hold up to 500 operations.

```javascript
import { writeBatch, doc } from "firebase/firestore";

const batch = writeBatch(db);
batch.set(doc(db, "users", "a"), { name: "A" });
batch.update(doc(db, "users", "b"), { active: false });
batch.delete(doc(db, "users", "c"));
await batch.commit();
```

## 28: What is a transaction?

A transaction reads one or more documents and writes based on those values, and it retries if another client changes the same documents first. Use `runTransaction` for this. Batches cannot read data, so a transaction is the right tool when a write depends on a read.

## 29: How do you increment a number without reading it first?

Use `increment` from `firebase/firestore`. The server adds the value to the current number, so two clients incrementing at the same time do not overwrite each other.

```javascript
import { doc, updateDoc, increment } from "firebase/firestore";

await updateDoc(doc(db, "posts", "post-1"), { likes: increment(1) });
```

## 30: How do you add or remove items from an array field?

Use `arrayUnion` to add values that are not already in the array, and `arrayRemove` to remove values.

```javascript
import { doc, updateDoc, arrayUnion, arrayRemove } from "firebase/firestore";

const ref = doc(db, "users", "user-123");
await updateDoc(ref, { tags: arrayUnion("vip") });
await updateDoc(ref, { tags: arrayRemove("trial") });
```

## 31: How do you remove a single field from a document?

Use `deleteField()` as the value in `updateDoc`. Setting a field to `null` keeps the field with a null value, so it is not the same thing.

## 32: What is Firebase Authentication?

Firebase Authentication is a service that signs users in and manages their accounts. It supports email and password, phone numbers, and social providers such as Google, and it gives each user a unique ID (`uid`). Firestore and Storage rules can check that ID to decide who can read or write.

## 33: How do you create a user with email and password?

Use `createUserWithEmailAndPassword` from `firebase/auth`. To sign in an existing user, use `signInWithEmailAndPassword`.

```javascript
import { getAuth, createUserWithEmailAndPassword } from "firebase/auth";

const auth = getAuth(app);
const cred = await createUserWithEmailAndPassword(
  auth,
  "ana@example.com",
  "a-strong-password",
);
console.log(cred.user.uid);
```

## 34: How do you know who is signed in?

Read `auth.currentUser`, or subscribe with `onAuthStateChanged`. The callback runs when the app starts and each time someone signs in or out. Reading `currentUser` right after the page loads can give `null` before Firebase has restored the session, so `onAuthStateChanged` is the safer choice.

```javascript
import { onAuthStateChanged } from "firebase/auth";

onAuthStateChanged(auth, (user) => {
  console.log(user ? user.uid : "Signed out");
});
```

## 35: What is the Firebase Emulator Suite?

The Emulator Suite runs Firestore, Auth, Functions, Storage and other services on your machine. You can test data, rules and functions without touching production data or paying for usage. You start it with `firebase emulators:start` after you install the Firebase CLI.

## 36: How do you connect the app to the Firestore emulator?

Call `connectFirestoreEmulator` once, right after you get the Firestore instance.

```javascript
import { connectFirestoreEmulator } from "firebase/firestore";

connectFirestoreEmulator(db, "127.0.0.1", 8080);
```

## 37: What are Firestore security rules?

Security rules are a set of checks that run on the Firestore servers. They decide whether a read or a write is allowed. Rules are written in a small language and deployed with the Firebase CLI. Client apps never bypass them, so rules are the main protection for data read directly from the browser.

## 38: What does a basic rule file look like?

This rule lets a signed-in user read and write only their own profile document.

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

## 39: What is test mode in Firestore?

When you create a database in test mode, the rules allow all reads and writes for 30 days. It is only meant for early development. Before the 30 days end, you should replace the rules with real ones, because anyone with your project ID can then read and write the data.

## 40: What is the Firebase Admin SDK?

The Admin SDK (`firebase-admin` for Node.js) runs on a trusted server. It can read and write Firestore, manage users in Auth, send messages and verify tokens. It uses service account credentials and skips security rules, so you must keep it off the client.

## 41: How do you use the Admin SDK in Node.js to write a document?

Initialize the app once, then use `getFirestore` from `firebase-admin/firestore`.

```javascript
import { initializeApp } from "firebase-admin/app";
import { getFirestore, FieldValue } from "firebase-admin/firestore";

initializeApp();
const db = getFirestore();

await db.collection("orders").doc("order-1").set({
  total: 42,
  createdAt: FieldValue.serverTimestamp(),
});
```

## 42: What is the difference between the client SDK and the Admin SDK?

The client SDK runs in the browser or mobile app as the signed-in user, and security rules apply to every call. The Admin SDK runs on a server with full access to the project and ignores rules. Use the client SDK for user-facing reads and writes, and the Admin SDK for background jobs, imports and privileged actions.

## 43: How do you keep data available offline on the web?

Use `initializeFirestore` with `persistentLocalCache` instead of `getFirestore`. Reads come from the local cache when the device is offline, and writes are queued and sent when the connection returns. The older `enableIndexedDbPersistence` function is deprecated.

```javascript
import { initializeFirestore, persistentLocalCache } from "firebase/firestore";

const db = initializeFirestore(app, {
  localCache: persistentLocalCache(),
});
```

## 44: What is a document path?

A document path is the full location of a document, such as `users/user-123` or `users/user-123/orders/order-9`. It always has an even number of segments, because a document is always at the end of a collection. A collection path has an odd number of segments.

## 45: How do you count documents in a query?

Use `getCountFromServer` with the query. It returns the count without downloading every document. Billing is based on the index entries that are counted, at about one read for every 1,000 entries, not one read per document.

```javascript
import { collection, getCountFromServer } from "firebase/firestore";

const snap = await getCountFromServer(collection(db, "posts"));
console.log(snap.data().count);
```

## 46: How do you load the next page of results?

Use a cursor. Keep the last document of the current page and pass it to `startAfter` in the next query.

```javascript
import {
  collection,
  query,
  orderBy,
  limit,
  startAfter,
  getDocs,
} from "firebase/firestore";

// lastVisibleDoc is the last QueryDocumentSnapshot from the previous page
const q = query(
  collection(db, "posts"),
  orderBy("createdAt", "desc"),
  startAfter(lastVisibleDoc),
  limit(20),
);
const snap = await getDocs(q);
const nextLastVisibleDoc = snap.docs[snap.docs.length - 1];
```

## 47: What is Firebase Hosting?

Firebase Hosting serves static files and single-page apps over a global CDN with HTTPS. You deploy with `firebase deploy --only hosting`. It can also route some paths to Cloud Functions or Cloud Run.

## 48: What is the Firebase CLI used for?

The Firebase CLI handles project tasks from the terminal. You use it to log in, initialize a project, deploy hosting, rules, indexes and functions, and run the emulators.

## 49: What is Cloud Storage for Firebase?

Cloud Storage for Firebase stores files such as images and videos in a Google Cloud bucket. Client SDKs upload and download files, and Storage rules control access in a similar way to Firestore rules.

## 50: How does Firestore billing work?

Firestore charges for document reads, writes and deletes, for the amount of data stored, and for network egress. A query that returns 20 documents costs 20 reads, and each listener update also counts as a read. Keeping queries small, using `limit`, and unsubscribing from unused listeners are the main ways to control cost.

# Moderate Questions (51-100)

## 51: How do you model a one-to-many relation in Firestore?

You have three common options. You can store a subcollection under the parent, such as `users/{id}/orders`, which works well when children are many and grow without limit. You can store an array of IDs on the parent, which only works for a small, bounded list. You can store a reference field on each child, such as `orderId` in each order document, which lets you query children by parent. Pick the option that matches how you read the data.

## 52: When should you denormalize data in Firestore?

Denormalize when the same data must be shown together on one screen and reading it through several documents would cost too many reads. For example, you can copy the author's name and avatar into each post. The cost is that you must update every copy when the source changes, so keep copies small and update them with a batch or a Cloud Function.

## 53: How do you do a join-style query in Firestore?

Firestore has no joins. You run one query for the parent documents, then read the related documents by ID, or you store the data you need on the child documents so one query is enough. Reading many documents one by one can be slow, so batch the reads with `Promise.all` or design the model so the screen needs one query.

## 54: What is a collection group query?

A collection group query reads all collections with the same name, no matter where they sit in the tree. For example, you can read every `comments` subcollection across all posts at once. It is useful for lists such as "all comments by one user", but it needs an index that covers the collection group.

```javascript
import { collectionGroup, query, where, getDocs } from "firebase/firestore";

const q = query(
  collectionGroup(db, "comments"),
  where("authorId", "==", "user-123"),
);
const snap = await getDocs(q);
```

## 55: What is the rule for range filters on more than one field?

A query can use range filters (`<`, `<=`, `>`, `>=`) on only one field. The first `orderBy` must be on that same field. If you need ranges on two fields, you have to split the query or change the data model.

## 56: How do you write an OR query?

Use the `or` and `and` helpers from `firebase/firestore`. They combine filter clauses inside `query`.

```javascript
import { collection, query, where, or, getDocs } from "firebase/firestore";

const q = query(
  collection(db, "tasks"),
  or(where("status", "==", "open"), where("priority", "==", "high")),
);
const snap = await getDocs(q);
```

## 57: How do you update a nested field without replacing the whole map?

Use dot notation in `updateDoc`. The field path is a string, so only that nested value changes.

```javascript
import { doc, updateDoc } from "firebase/firestore";

await updateDoc(doc(db, "users", "user-123"), {
  "address.city": "Tbilisi",
  "settings.theme": "dark",
});
```

## 58: What does metadata.hasPendingWrites tell you?

Each snapshot has a `metadata` object. When `hasPendingWrites` is `true`, the data includes local writes that the server has not confirmed yet. You can use it to show a "saving" state in the UI. The `fromCache` flag tells you whether the snapshot came from the local cache.

```javascript
import { doc, onSnapshot } from "firebase/firestore";

onSnapshot(doc(db, "posts", "post-1"), (snap) => {
  const saving = snap.metadata.hasPendingWrites;
  console.log(saving ? "Saving..." : "Saved");
});
```

## 59: What does includeMetadataChanges do?

By default, a listener fires only when the data changes. If you pass `{ includeMetadataChanges: true }`, it also fires when only the metadata changes, such as when a pending write is confirmed by the server. Use it when your UI needs to know that a save has finished.

## 60: How do offline writes work?

When the device is offline, Firestore accepts writes locally and queues them. Local listeners see the new data right away, with `hasPendingWrites` set to `true`. When the connection returns, the queued writes are sent to the server in order. If the server rejects a write, for example because the rules deny it, the local change is rolled back.

## 61: How do you attach a type to your documents?

Use `withConverter` to add a converter object that turns data into your class or object shape when you read it and back into plain data when you write it.

```javascript
import { collection, getDocs } from "firebase/firestore";

const postConverter = {
  toFirestore(post) {
    return { title: post.title, published: post.published };
  },
  fromFirestore(snapshot, options) {
    const data = snapshot.data(options);
    return { id: snapshot.id, title: data.title, published: data.published };
  },
};

const snap = await getDocs(
  collection(db, "posts").withConverter(postConverter),
);
```

## 62: How do you run a read and then a write atomically?

Use `runTransaction`. Do all reads with `transaction.get` before any writes, then call `transaction.update` or `transaction.set`. The callback can run more than once if there is a conflict, so it must not have side effects outside the transaction.

```javascript
import { doc, runTransaction } from "firebase/firestore";

await runTransaction(db, async (transaction) => {
  const ref = doc(db, "counters", "orders");
  const snap = await transaction.get(ref);
  const next = (snap.exists() ? snap.data().count : 0) + 1;
  transaction.set(ref, { count: next });
  return next;
});
```

## 63: What are the limits of a transaction?

A transaction has a time limit (about 270 seconds) and a maximum number of writes (500 in one transaction). Keep the work small, and do not call the network from inside the callback. A transaction that reads many documents may also be slow, so read only what you need.

## 64: How do you set custom claims for a user in the Admin SDK?

Use `setCustomUserClaims` from `firebase-admin/auth`. The claims are added to the user's ID token the next time it is refreshed, so the client must call `getIdToken(true)` to see them right away.

```javascript
import { getAuth } from "firebase-admin/auth";

await getAuth().setCustomUserClaims("user-123", { role: "admin" });
```

```javascript
import { getAuth } from "firebase/auth";

await getAuth().currentUser.getIdToken(true);
```

## 65: How do you verify a Firebase ID token on a server?

Get the token from the `Authorization` header and call `verifyIdToken`. It checks the signature and expiry and returns the decoded claims, including `uid`.

```javascript
import { getAuth } from "firebase-admin/auth";

const decoded = await getAuth().verifyIdToken(idToken);
console.log(decoded.uid, decoded.role);
```

## 66: How do you write an Express middleware that requires a signed-in user?

Read the bearer token, verify it, and attach the decoded user to the request. Return 401 when the token is missing or invalid.

```javascript
import { getAuth } from "firebase-admin/auth";

export async function requireUser(req, res, next) {
  const header = req.headers.authorization || "";
  const token = header.startsWith("Bearer ") ? header.slice(7) : null;
  if (!token) return res.status(401).json({ error: "Missing token" });

  try {
    req.user = await getAuth().verifyIdToken(token);
    next();
  } catch {
    res.status(401).json({ error: "Invalid token" });
  }
}
```

## 67: Why does the Admin SDK need no credentials on Google Cloud?

On Cloud Run, Cloud Functions and other Google Cloud services, the Admin SDK finds the default service account automatically. A plain `initializeApp()` call works there. On your own machine or another host, you have to set `GOOGLE_APPLICATION_CREDENTIALS` to a service account key file, or use the Firebase emulators.

## 68: How do you write a Cloud Function that runs when a document is created?

Use the v2 Firestore trigger from `firebase-functions/v2/firestore`. The event object gives you the new data and the wildcard parts of the path.

```javascript
import { onDocumentCreated } from "firebase-functions/v2/firestore";
import { initializeApp } from "firebase-admin/app";

initializeApp();

export const onUserCreated = onDocumentCreated("users/{userId}", (event) => {
  const data = event.data.data();
  console.log("New user", event.params.userId, data.email);
});
```

## 69: What is the difference between onDocumentWritten and onDocumentUpdated?

`onDocumentWritten` runs on any create, update or delete. `onDocumentUpdated` runs only on updates. `onDocumentCreated` and `onDocumentDeleted` run on their own events. In `onDocumentWritten`, `event.data.before` and `event.data.after` hold the old and new snapshots, and either one can be missing.

## 70: How do you avoid an infinite loop in a Firestore trigger?

A trigger that writes to the same document it watches can run again forever. Check whether the change you need is already there before you write, or compare `before` and `after` so the function ignores changes it made itself. Writing to a different document or field is another way to break the loop.

```javascript
import { onDocumentWritten } from "firebase-functions/v2/firestore";
import { getFirestore } from "firebase-admin/firestore";

export const updateTotals = onDocumentWritten(
  "orders/{orderId}",
  async (event) => {
    const after = event.data.after;
    if (!after.exists) return;
    if (after.data().totalCents !== undefined) return;

    await after.ref.update({ totalCents: 0 });
  },
);
```

## 71: How does a Cloud Function get the document path?

The path pattern uses wildcards in braces, such as `'users/{userId}'`. The matched values are in `event.params`. A document snapshot also has `ref`, which you can use to update the same document from inside the function.

## 72: What happens when a trigger fails?

Firestore triggers in Cloud Functions are event driven and run at least once. If the function throws an error, the event can be retried, so the function must handle the same event more than once. Use the event ID to skip work that was already done, and write idempotent updates.

## 73: How do you deploy only Firestore rules and indexes?

Use the Firebase CLI with the `--only` flag. This sends the files without touching hosting or functions.

```javascript
firebase deploy --only firestore:rules,firestore:indexes
```

## 74: How do you make a rule that only the owner can read and write, and only with valid data?

Check the user ID and validate the fields in `request.resource.data`. This example allows only a string `name` of up to 50 characters.

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /profiles/{userId} {
      allow read: if request.auth != null;
      allow create, update: if request.auth != null
        && request.auth.uid == userId
        && request.resource.data.name is string
        && request.resource.data.name.size() <= 50;
      allow delete: if false;
    }
  }
}
```

## 75: What is the difference between resource and request.resource in rules?

`resource.data` is the data already stored in the document, and it is only set for reads, updates and deletes. `request.resource.data` is the data the request would write. In an update, you can compare the two to check which fields changed.

## 76: How do you allow updates that only change certain fields?

Use `diff` and `affectedKeys` on the request data. This rule lets a user change only `displayName` and `bio`.

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow update: if request.auth.uid == userId
        && request.resource.data.diff(resource.data).affectedKeys()
             .hasOnly(['displayName', 'bio']);
    }
  }
}
```

## 77: How do you check a role stored in another document inside a rule?

Use `get` or `exists` to read another document. This example allows admins, who have a document in the `admins` collection.

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /reports/{reportId} {
      allow read: if exists(/databases/$(database)/documents/admins/$(request.auth.uid));
    }
  }
}
```

## 78: What are the limits on get and exists calls in rules?

Each request can make only a small number of `get` and `exists` calls to other documents, and the limit is ten distinct documents per request. Calls to the same document are cached within one request. Custom claims in the Auth token are a faster way to check roles, because they need no extra read.

## 79: Do security rules filter query results?

No. Rules do not filter data. A query must be allowed by the rules as a whole, so a query for all documents is rejected if the rules allow only some of them. Your query must include conditions that match the rule, for example `where('ownerId', '==', uid)` when the rule checks the owner.

```javascript
import { collection, query, where, getDocs } from "firebase/firestore";

const q = query(
  collection(db, "notes"),
  where("ownerId", "==", auth.currentUser.uid),
);
const snap = await getDocs(q);
```

## 80: How do you test security rules?

Use the emulator with the `@firebase/rules-unit-testing` package. It lets you run the test as an unauthenticated user, as a signed-in user, or with rules turned off for setup, and then check that each read or write is allowed or denied.

## 81: How do you paginate by offset and why is it costly?

Offset pagination uses `limit` with `offset`. The client SDK has no offset helper, so the usual method is a cursor with `startAfter`, which reads only the next page. The Admin SDK has `offset()`, but it still reads and bills every skipped document.

## 82: How do you handle a snapshot listener that reads too many documents?

Add a `limit` to the query and load more on demand. Also check that the listener is not created again on every render, because each new listener reads the full result again. Use one listener per screen and remove it when the screen closes.

## 83: Why does a document listener sometimes fire with no visible change?

It can fire when the server confirms a pending write, if `includeMetadataChanges` is on, or when the connection reconnects and the data is checked again. Compare the old and new data in your UI code before you re-render, and do not assume each callback means the data changed.

## 84: What is a hotspot in Firestore?

A hotspot happens when many writes go to the same document or a small range of documents, so the database cannot spread the load. Writes to one document are limited to about one per second on a sustained basis. A common cause is a counter stored in one document.

## 85: How do you avoid a counter hotspot?

Use a distributed counter. Split the count into several shard documents, write each increment to a random shard, and sum the shards when you read. The number of shards decides how many writes per second you can handle.

```javascript
import {
  doc,
  setDoc,
  increment,
  collection,
  getDocs,
} from "firebase/firestore";

const SHARDS = 10;

export async function incrementLikes(postId) {
  const shard = Math.floor(Math.random() * SHARDS);
  const ref = doc(db, "posts", postId, "likeShards", String(shard));
  await setDoc(ref, { count: increment(1) }, { merge: true });
}

export async function totalLikes(postId) {
  const snap = await getDocs(collection(db, "posts", postId, "likeShards"));
  return snap.docs.reduce((sum, d) => sum + d.data().count, 0);
}
```

## 86: How do you make a username unique?

Use the username as the document ID in a transaction. Read the document, and if it exists, throw an error. Otherwise create it. A transaction prevents two users from taking the same name at the same time.

```javascript
import { doc, runTransaction } from "firebase/firestore";

export async function claimUsername(uid, username) {
  const ref = doc(db, "usernames", username.toLowerCase());
  await runTransaction(db, async (tx) => {
    const snap = await tx.get(ref);
    if (snap.exists()) throw new Error("Username taken");
    tx.set(ref, { uid });
  });
}
```

## 87: How do you upload a file and save its URL in Firestore?

Upload the file with Cloud Storage, get the download URL, and save the URL in a Firestore document. The two steps are separate, so handle a failure in the second step by removing the file or retrying the save.

```javascript
import { getStorage, ref, uploadBytes, getDownloadURL } from "firebase/storage";
import { doc, updateDoc } from "firebase/firestore";

const storage = getStorage(app);
const fileRef = ref(storage, `avatars/${uid}.jpg`);
await uploadBytes(fileRef, file);
const url = await getDownloadURL(fileRef);
await updateDoc(doc(db, "users", uid), { avatarUrl: url });
```

## 88: How do you handle Firestore errors in code?

Errors from the SDK have a `code` field, such as `permission-denied`, `not-found`, `unavailable` and `resource-exhausted`. Check the code to show a clear message or retry. Retry only the errors that can change, such as `unavailable`.

```javascript
try {
  await addDoc(collection(db, "posts"), data);
} catch (err) {
  if (err.code === "permission-denied") {
    showMessage("You do not have access to write this post.");
  } else {
    throw err;
  }
}
```

## 89: How do you set up multi-tab offline persistence?

Pass `persistentMultipleTabManager` to `persistentLocalCache`. Without it, only one browser tab can use the local cache at a time, and other tabs get an error.

```javascript
import {
  initializeFirestore,
  persistentLocalCache,
  persistentMultipleTabManager,
} from "firebase/firestore";

const db = initializeFirestore(app, {
  localCache: persistentLocalCache({
    tabManager: persistentMultipleTabManager(),
  }),
});
```

## 90: How do you order a feed by creation time and page through it?

Sort by a timestamp field in descending order, limit the page size, and use the last document as a cursor for the next page. Store the timestamp with `serverTimestamp()` so the order matches the server time.

```javascript
import {
  collection,
  query,
  orderBy,
  limit,
  startAfter,
  getDocs,
} from "firebase/firestore";

export async function loadFeedPage(lastDoc) {
  const constraints = [orderBy("createdAt", "desc"), limit(20)];
  if (lastDoc) constraints.push(startAfter(lastDoc));
  const snap = await getDocs(query(collection(db, "posts"), ...constraints));
  return { posts: snap.docs, lastDoc: snap.docs[snap.docs.length - 1] };
}
```

## 91: How do you bulk import data with the Admin SDK?

Use `db.bulkWriter()`. It sends writes in parallel, retries failed writes and limits the rate, so you do not have to manage batches of 500 yourself.

```javascript
import { getFirestore } from "firebase-admin/firestore";

const db = getFirestore();
const writer = db.bulkWriter();

for (const item of items) {
  writer.set(db.collection("products").doc(item.sku), item);
}

await writer.close();
```

## 92: How do you delete a whole collection?

Firestore has no single call to delete a collection from the client. Use `recursiveDelete` from the Admin SDK, which deletes a document, its subcollections and the documents below them. From the command line, the `firebase-tools` CLI has a `firestore:delete` command that takes a `--recursive` flag.

```javascript
import { getFirestore } from "firebase-admin/firestore";

await getFirestore().recursiveDelete(getFirestore().collection("logs"));
```

## 93: How do you sign in with Google in a web app?

Use `signInWithPopup` with a `GoogleAuthProvider`. The provider must be enabled in the Firebase console first.

```javascript
import { getAuth, signInWithPopup, GoogleAuthProvider } from "firebase/auth";

const auth = getAuth(app);
const provider = new GoogleAuthProvider();
const result = await signInWithPopup(auth, provider);
console.log(result.user.displayName);
```

## 94: How do you use Firebase Auth with Firestore rules?

Rules read `request.auth` on the server. Its `uid` matches the document owner field, and `request.auth.token` holds the custom claims and sign-in provider. Because the token is sent with every request, the rules can check the user without an extra read.

## 95: How do you check that a user verified their email in rules?

Check `request.auth.token.email_verified`. It is `true` only after the user clicks the verification link.

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /posts/{postId} {
      allow create: if request.auth != null
        && request.auth.token.email_verified == true;
    }
  }
}
```

## 96: How do you convert a Firestore Timestamp to a JavaScript Date?

Call `toDate()` on the timestamp. Call `toMillis()` when you need a number for sorting or math.

```javascript
const created = snap.data().createdAt.toDate();
console.log(created.toISOString());
```

## 97: How do you store the same time value for a sort key and a display?

Store one `serverTimestamp` field and read it back as a `Timestamp`. Convert it to a `Date` only when you show it, so the stored value stays the same for sorting and for filtering with `where`.

## 98: How do you connect a Firestore emulator from the Admin SDK?

Set the `FIRESTORE_EMULATOR_HOST` environment variable before you call `getFirestore`. The Admin SDK then talks to the emulator instead of production.

```javascript
process.env.FIRESTORE_EMULATOR_HOST = "127.0.0.1:8080";
```

## 99: How do you test a Cloud Function locally?

Start the emulators with `firebase emulators:start --only functions,firestore`. Write a document in the emulator UI or with a script, and check the function logs and the emulated data. This avoids deploying a function just to test a trigger.

## 100: How do you check a field only when it exists in an update?

Check with the `in` operator before you read the field. Reading `resource.data.field` when the field is missing makes the rule fail, so guard it first with `'field' in resource.data`, as in this example that only allows the update when `done` already exists and is set to a boolean.

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /tasks/{taskId} {
      allow update: if 'done' in resource.data
        && request.resource.data.done is bool;
    }
  }
}
```

# Advanced Questions (101-150)

## 101: How do Firestore indexes work internally?

Firestore keeps a sorted index for every field, and for each composite index it keeps a sorted list of the values in the chosen field order. A query reads a range from one index, so its cost depends on the number of matching index entries, not on the size of the collection. Indexes make reads fast but add to write cost, because each write updates every index that covers the changed fields.

## 102: How do you turn off indexing for a field you never query?

Use a field override in `firestore.indexes.json`. Setting the field to no index saves write cost and storage for large fields you only read by document ID, such as a long text body.

```javascript
{
  "fieldOverrides": [
    {
      "collectionGroup": "posts",
      "fieldPath": "body",
      "indexes": []
    }
  ]
}
```

## 103: How do you deploy indexes from source control?

Keep the index definitions in `firestore.indexes.json`, and deploy them with the CLI. Firestore builds new indexes in the background, so queries that need them fail until the build finishes.

```javascript
firebase deploy --only firestore:indexes
```

## 104: What consistency model does Firestore offer?

Reads and writes to a single document are strongly consistent, and queries return results that match a consistent snapshot of the database. Listeners see writes in the order the server commits them. Writes made in one transaction or batch become visible together.

## 105: How does the local cache support latency compensation?

When your app writes, the local cache applies the change right away and fires listeners with `hasPendingWrites` set to `true`. The server result comes later and replaces the local estimate. This makes the UI feel fast, but it means a listener can briefly show data the server will later reject.

## 106: What happens to a listener when the network drops?

The SDK keeps the listener and marks results as coming from the cache. When the connection returns, it reconnects using a resume token, so it only receives the changes it missed rather than the full result set. This is why reconnects cost less than a new query.

## 107: What are the document size and nesting limits?

A document can be up to 1 MiB, including field names and index overhead. Maps can nest up to 20 levels deep. If you need to store larger data, such as a video or a long log, put it in Cloud Storage and keep only the path in Firestore.

## 108: How do you avoid hotspots when writing at a high rate?

Spread writes across many documents. Avoid sequential IDs and timestamps as the first part of the document key, because they send all writes to one range. For a new collection that must grow quickly, follow the 500/50/5 rule: start near 500 operations per second and add about 50 percent more every five minutes.

## 109: How does a transaction handle conflicts?

Firestore uses optimistic concurrency for transactions. Each read records the version of the document, and the commit fails if another write changed that version first. The SDK then reruns your callback. Keep the callback short, and do not change data outside it, because it can run several times.

## 110: How do you design a system that needs a counter with a very high write rate?

Use distributed counters with many shard documents, as described earlier, and combine them in a scheduled Cloud Function that writes a total every minute. Clients read the total, which may be a little behind. This trades exact live counts for a design that scales to many writes per second.

## 111: How do you add a time-to-live (TTL) for documents?

Use a TTL policy on a timestamp field. You set the policy on a collection group, and Firestore deletes documents after the time in the field passes. Deletion is not instant, so do not rely on it for exact times. Read queries can still return expired documents until they are removed.

## 112: How do you migrate a document schema without downtime?

Add a `schemaVersion` field to each document. Read code handles every version it supports, and writes use the newest version. A background job or a Cloud Function upgrades old documents in batches. Remove the old read path only after the job has finished.

## 113: How do you back up Firestore data?

Use the managed export with the gcloud CLI, which writes the data to a Cloud Storage bucket, and import it later with the matching import command. Point-in-time recovery can also restore a database to a time in the recent past, up to seven days. Test the restore process before you need it.

```javascript
gcloud firestore export gs://your-backup-bucket/2026-12-09
```

## 114: How do you choose a database location?

The location is set when you create the database and cannot be changed. Multi-region locations keep data available across regions and cost more. A regional location is cheaper and lower latency for one area. Pick the location close to most users, and the same region as your Cloud Functions to reduce latency.

## 115: How do you implement full text search with Firestore as the source of truth?

Keep Firestore as the source and copy the searchable fields to a search index such as Algolia, Typesense or Elasticsearch. A Cloud Function runs on each write and updates the index, and it must handle deletes and retries. Searches go to the search service, and the app reads the full document from Firestore by ID.

## 116: How does vector search work in Firestore?

Store embeddings as vector fields and run a `findNearest` query with a distance measure, such as cosine. Vector queries need a vector index, similar to a composite index. This allows similarity search in the same database as the rest of the app, but you still need to choose the embedding model and the number of results to return.

## 117: How do you use App Check with Firestore?

App Check checks that requests come from your real app and not from a script or a copy. Enable App Check for Firestore, and turn on enforcement so requests without a valid token are rejected. App Check reduces abuse of your backend, but it does not replace security rules, because a user can still sign in and send bad data.

## 118: How does rule-based rate limiting work?

Rules can compare `request.time` with a stored timestamp, for example the last write time in the user's document. A write is allowed only if enough time has passed. This is simple, but it adds a read to the rule, and it only works for writes that the client sends directly.

## 119: How does a token refresh affect rules after you change custom claims?

Rules see the claims from the ID token the client sends. After the Admin SDK changes a claim, the client still has the old token until it refreshes. Call `getIdToken(true)` to force a refresh, or wait for the normal one-hour refresh. Revoked users should also be blocked on the server, because the old token stays valid until it expires.

## 120: How do you revoke a user's access right away?

Call `revokeRefreshTokens` in the Admin SDK. This stops new ID tokens from being issued, but the current ID token stays valid until it expires, which is up to one hour. For sensitive actions, check the user state on the server with `verifyIdToken(token, true)`, which also checks revocation.

```javascript
import { getAuth } from "firebase-admin/auth";

await getAuth().revokeRefreshTokens("user-123");
const decoded = await getAuth().verifyIdToken(idToken, true);
```

## 121: How do you use session cookies with server-rendered pages?

Exchange a fresh ID token for a session cookie with `createSessionCookie`. The cookie is set as an HTTP-only cookie and checked with `verifySessionCookie` on each request. The maximum length is two weeks, and it can be revoked with `revokeRefreshTokens`.

```javascript
import { getAuth } from "firebase-admin/auth";

const expiresIn = 60 * 60 * 24 * 5 * 1000;
const cookie = await getAuth().createSessionCookie(idToken, { expiresIn });
// set cookie as an HTTP-only, Secure cookie in the response
```

## 122: How would you design a social feed: fan-out on write or on read?

Fan-out on write copies each new post into every follower's feed. Reads are cheap, but a user with millions of followers makes a very large write. Fan-out on read builds the feed at read time by querying each followed user. Writes are cheap, but reads are slow and costly. Most systems mix the two: fan out for normal users and read on demand for accounts with huge follower counts.

## 123: How would you design a multi-tenant app in Firestore?

Put each tenant's data under a tenant document, such as `tenants/{tenantId}/projects/{projectId}`, and store the tenant ID as a custom claim on each user. Rules check that the user's claim matches the tenant in the path. This keeps data separate, and it means one rule covers all tenants.

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /tenants/{tenantId}/projects/{projectId} {
      allow read, write: if request.auth.token.tenantId == tenantId;
    }
  }
}
```

## 124: How would you store likes so that many users can like a post at once?

Store one document per like, keyed by `{postId}_{userId}`. This prevents double likes because the ID is unique, and each write touches its own document. The total count comes from a distributed counter or a Cloud Function that keeps a count document up to date.

## 125: How do you make a checkout flow safe with inventory?

Run the stock check and the order write in one transaction, so two buyers cannot take the last item. Read the product's stock, check it, decrease it, and create the order in the same callback. Use the Admin SDK on the server, not the client, so the price and stock checks cannot be changed by the browser.

```javascript
import { getFirestore } from "firebase-admin/firestore";

export async function placeOrder(productId, qty, userId) {
  const db = getFirestore();
  const productRef = db.collection("products").doc(productId);

  return db.runTransaction(async (tx) => {
    const product = await tx.get(productRef);
    if (!product.exists || product.data().stock < qty) {
      throw new Error("Out of stock");
    }
    tx.update(productRef, { stock: product.data().stock - qty });
    const orderRef = db.collection("orders").doc();
    tx.set(orderRef, { productId, qty, userId, status: "placed" });
    return orderRef.id;
  });
}
```

## 126: How do you handle a Cloud Function that must run once per event?

Triggers can run more than once, so record the event ID in a document inside the same transaction that does the work. If the ID already exists, skip the work. This makes the function idempotent, and it protects against double charges or double emails.

## 127: How does the Cloud Functions cold start affect Firestore use?

A cold start runs the module code again. Create the Admin SDK app and the Firestore client once at the top of the module, not inside the handler, so warm instances reuse them. Set a minimum instance count if the function must answer quickly.

```javascript
import { onRequest } from "firebase-functions/v2/https";
import { initializeApp } from "firebase-admin/app";
import { getFirestore } from "firebase-admin/firestore";

initializeApp();
const db = getFirestore();

export const api = onRequest(async (req, res) => {
  const snap = await db.collection("settings").doc("global").get();
  res.json(snap.data());
});
```

## 128: What is the difference between Cloud Functions v1 and v2?

Version 2 is built on Cloud Run and Eventarc. It supports more concurrency per instance, longer timeouts and more trigger options, and it is the version to use for new code. Version 1 is still supported but is not where new features go. The import paths differ, so check which version each function uses.

## 129: How do you keep cost low on a read-heavy app?

Cache data on the client and the server, use listeners only for data that must stay live, and add `limit` to every list. Denormalize small fields to avoid extra reads, and use counters instead of counting documents. Check the usage dashboard to find the queries that cost the most.

## 130: What usually causes a sudden spike in read cost?

A common cause is a listener on a large collection that is created again on each render or each reconnect. Another is a query without a limit that runs in a loop, or a listener in a component that never unmounts. Check the usage page and add logs to see which queries run most often.

## 131: How do you monitor Firestore in production?

Use the Firestore usage and metrics pages in the Firebase console, and Cloud Monitoring for latency, error rates and document reads. Create alerts for high error rates or unusual read counts. Logging in Cloud Functions and the Admin SDK adds detail for failed writes and retries.

## 132: How does a rules file get checked before deployment?

The Firebase CLI checks the syntax of rules when you deploy them, and it stops the deploy if the file is invalid. Rules are not checked against your data, so a valid file can still block a feature. Test rules with the emulator and unit tests before deploying to production.

## 133: What is a common mistake with rules and list queries?

A rule such as `allow read: if request.auth != null` allows reads of every document, but a query has to match the rule. A client that lists the whole collection gets a permission error if the rule needs an owner filter. Either add the filter in the query or restrict the rule to what the client should read.

## 134: How do you handle a schema change in rules and clients at the same time?

Deploy the new rules to accept both the old and new shapes first, then deploy the client, then tighten the rules. Rules that only allow the new shape can break old app versions still in use. Plan for users who do not update their app quickly.

## 135: How do you prevent data leaks through the client SDK?

Lock down read rules to fields and documents the user owns, and avoid putting private data in documents that any signed-in user can read. Keep secrets such as API keys for third-party services in the server or in Secret Manager, not in Firestore documents. Remember that anything the client can read, the user can read.

## 136: How do you work with a document that may get large over time?

Split the data. Keep a small parent document with the fields you show in lists, and move the large or growing data to a subcollection, such as messages in a chat room. This keeps reads of the parent cheap and avoids the 1 MiB limit.

## 137: How would you design real-time chat in Firestore?

Use a `rooms/{roomId}/messages` subcollection, order messages by `createdAt`, and listen with a query that has a `limit`. Load older messages with a cursor when the user scrolls up. Store the last message and unread counts on the room document so the room list does not need to read each message.

## 138: How do you handle network partitions with transactions?

A transaction can fail when the network drops. The SDK retries it when it can, but if the connection is lost before commit, the outcome is not known to the client. Use a unique client-generated ID on the write so you can check for it later, and design the action so a second try is safe.

## 139: How do you migrate from the Realtime Database to Firestore?

Plan the new data model first, because Firestore data is not a JSON tree. Export the Realtime Database data, transform it into documents, and import it with the Admin SDK. Run both systems side by side while you move the clients, and switch reads and writes once the data matches.

## 140: How do you handle a field with a very large array?

A large array makes the document bigger, and the document can be at most 1 MiB. Each change to the array also rewrites the whole field. Move large lists to a subcollection, with one document per item. This makes adds and removes cheap and lets you page through the list.

## 141: How do you run a Firestore query on the server with more control than the client?

Use the Admin SDK query methods. It supports `offset`, `select` to return only some fields, and the same `where` and `orderBy` clauses. Because it skips rules, add your own checks in the server code before you run the query.

```javascript
import { getFirestore } from "firebase-admin/firestore";

const snap = await getFirestore()
  .collection("posts")
  .where("published", "==", true)
  .select("title", "createdAt")
  .orderBy("createdAt", "desc")
  .limit(10)
  .get();
```

## 142: What happens when you sort by a field that some documents do not have?

Documents that do not have the field are left out of the query results. This can hide data without an error. Add the field to every document, or use a default value, if you need every document in the list.

## 143: How do you check the database state in a test without the rules?

Use the rules unit testing helper with an admin context, which skips the rules for setup. Then use an unauthenticated or user context for the checks you care about. This lets you set up data in a known state and test each rule in isolation.

## 144: How do you reduce the size of a client bundle that uses Firebase?

Import only the functions you use from each module, such as `firebase/firestore` and `firebase/auth`, and avoid the namespaced `firebase` import. Load rarely used features, such as analytics or messaging, with dynamic `import()` after the first render.

## 145: How do you use Firebase with server-side rendering in a framework such as Next.js?

Use the client SDK in client components and the Admin SDK in server code only. On the server, verify the session cookie or ID token before you read private data. Do not pass the Admin SDK instance or secret values to the browser, and avoid reading Firestore on every request when a cache can serve the page.

## 146: What is the role of security rules when you also use Cloud Functions?

Cloud Functions with the Admin SDK skip rules, so the function must enforce the same checks itself. Rules still guard the client path. Keep the logic in one shared module, and have the function check the caller's ID token and the document data before it writes.

## 147: How do you handle partial failures in a multi-document write?

Use a batch or a transaction for writes that must succeed together. If you cannot use one, write in an order that leaves the data usable after a failure, and add a repair job that finds and fixes orphaned documents. Log each step with an ID so a retry can skip work already done.

## 148: How do you choose between a batch and a transaction?

Use a batch when the writes do not depend on reading data. Use a transaction when a write depends on a value you read, such as a stock check or a username check. A transaction is slower because it may retry, so use a batch when you can.

## 149: What are the common causes of a permission denied error in production but not in the emulator?

Rules in production may differ from the file you tested, the client may not be signed in, the custom claim may not be in the token yet, or the query may not match the rule. Compare the deployed rules, the token claims and the query.

## 150: How would you design an order system that scales and stays consistent?

Use a Cloud Function or the Admin SDK for every money or stock change, and run stock and order writes in one transaction. Store orders in a top-level collection with a `userId` field, index them for each query the app needs, and keep status changes as a log in a subcollection. Use idempotency keys on the create call, shard counters for high-traffic totals, and send events through a trigger that updates search and email. Check the design with load tests before launch.
