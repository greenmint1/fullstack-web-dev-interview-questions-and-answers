# Browser Storage (Cookies, localStorage, IndexedDB) Interview Questions and Answers

_Last updated: December 9, 2026_

150 browser storage interview questions with answers: 50 easy, 50 moderate and 50 advanced. The answers cover cookies, `localStorage`, `sessionStorage`, IndexedDB and the related APIs as they work in current browsers. Where Chrome, Firefox and Safari behave differently, the answer says so.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is browser storage?](#1-what-is-browser-storage)
- [2: What are the main ways to store data in a browser?](#2-what-are-the-main-ways-to-store-data-in-a-browser)
- [3: What is a cookie?](#3-what-is-a-cookie)
- [4: How do you set a cookie with JavaScript?](#4-how-do-you-set-a-cookie-with-javascript)
- [5: Why is document.cookie hard to work with?](#5-why-is-documentcookie-hard-to-work-with)
- [6: What do the Expires and Max-Age attributes do?](#6-what-do-the-expires-and-max-age-attributes-do)
- [7: What is the Path attribute on a cookie?](#7-what-is-the-path-attribute-on-a-cookie)
- [8: What does the Domain attribute do?](#8-what-does-the-domain-attribute-do)
- [9: What does the Secure attribute do?](#9-what-does-the-secure-attribute-do)
- [10: What does the HttpOnly attribute do?](#10-what-does-the-httponly-attribute-do)
- [11: What is the SameSite attribute?](#11-what-is-the-samesite-attribute)
- [12: How do you delete a cookie?](#12-how-do-you-delete-a-cookie)
- [13: What is localStorage?](#13-what-is-localstorage)
- [14: What is sessionStorage and how is it different from localStorage?](#14-what-is-sessionstorage-and-how-is-it-different-from-localstorage)
- [15: How do you save an object in localStorage?](#15-how-do-you-save-an-object-in-localstorage)
- [16: How much data can localStorage hold?](#16-how-much-data-can-localstorage-hold)
- [17: Is localStorage data sent to the server?](#17-is-localstorage-data-sent-to-the-server)
- [18: Is localStorage asynchronous?](#18-is-localstorage-asynchronous)
- [19: What is the storage event?](#19-what-is-the-storage-event)
- [20: What is IndexedDB?](#20-what-is-indexeddb)
- [21: How is IndexedDB different from localStorage in terms of data types?](#21-how-is-indexeddb-different-from-localstorage-in-terms-of-data-types)
- [22: How do you open an IndexedDB database?](#22-how-do-you-open-an-indexeddb-database)
- [23: What is an object store in IndexedDB?](#23-what-is-an-object-store-in-indexeddb)
- [24: What is a transaction in IndexedDB?](#24-what-is-a-transaction-in-indexeddb)
- [25: What is the Cache API?](#25-what-is-the-cache-api)
- [26: What is the size limit of a cookie?](#26-what-is-the-size-limit-of-a-cookie)
- [27: What is the difference between a first-party and a third-party cookie?](#27-what-is-the-difference-between-a-first-party-and-a-third-party-cookie)
- [28: Which requests send cookies?](#28-which-requests-send-cookies)
- [29: What is the difference between Max-Age and Expires if you set both?](#29-what-is-the-difference-between-max-age-and-expires-if-you-set-both)
- [30: How do you read a cookie value in JavaScript?](#30-how-do-you-read-a-cookie-value-in-javascript)
- [31: What is the Cookie Store API?](#31-what-is-the-cookie-store-api)
- [32: How do you set a cookie with the Cookie Store API?](#32-how-do-you-set-a-cookie-with-the-cookie-store-api)
- [33: How do you delete a cookie with the Cookie Store API?](#33-how-do-you-delete-a-cookie-with-the-cookie-store-api)
- [34: What is the lifetime of sessionStorage?](#34-what-is-the-lifetime-of-sessionstorage)
- [35: Are localStorage keys and values always strings?](#35-are-localstorage-keys-and-values-always-strings)
- [36: How do you remove an item or all items from localStorage?](#36-how-do-you-remove-an-item-or-all-items-from-localstorage)
- [37: Does localStorage share its data across tabs?](#37-does-localstorage-share-its-data-across-tabs)
- [38: What are valid IndexedDB keys?](#38-what-are-valid-indexeddb-keys)
- [39: What is an index in IndexedDB?](#39-what-is-an-index-in-indexeddb)
- [40: What is the difference between add and put in IndexedDB?](#40-what-is-the-difference-between-add-and-put-in-indexeddb)
- [41: How do you read all records from an object store?](#41-how-do-you-read-all-records-from-an-object-store)
- [42: What is the origin of a storage area?](#42-what-is-the-origin-of-a-storage-area)
- [43: What does SameSite Lax do for links from other sites?](#43-what-does-samesite-lax-do-for-links-from-other-sites)
- [44: What is navigator.storage.estimate?](#44-what-is-navigatorstorageestimate)
- [45: Can a Web Worker use localStorage?](#45-can-a-web-worker-use-localstorage)
- [46: What is a session cookie?](#46-what-is-a-session-cookie)
- [47: How can a server set a cookie?](#47-how-can-a-server-set-a-cookie)
- [48: What is the difference between localStorage and a cookie for storing a login state?](#48-what-is-the-difference-between-localstorage-and-a-cookie-for-storing-a-login-state)
- [49: Can cookies store binary data?](#49-can-cookies-store-binary-data)
- [50: What should you tell a user about browser storage?](#50-what-should-you-tell-a-user-about-browser-storage)

### Moderate Questions (51-100)

- [51: Why do session cookies need protection against cross-site request forgery (CSRF)?](#51-why-do-session-cookies-need-protection-against-cross-site-request-forgery-csrf)
- [52: What do the __Host- and __Secure- cookie name prefixes do?](#52-what-do-the-__host--and-__secure--cookie-name-prefixes-do)
- [53: What is the Partitioned cookie attribute?](#53-what-is-the-partitioned-cookie-attribute)
- [54: How do you keep a user logged in securely with cookies?](#54-how-do-you-keep-a-user-logged-in-securely-with-cookies)
- [55: Should you store a JWT in localStorage or in a cookie?](#55-should-you-store-a-jwt-in-localstorage-or-in-a-cookie)
- [56: What is the storage event's oldValue and newValue?](#56-what-is-the-storage-events-oldvalue-and-newvalue)
- [57: How does IndexedDB handle versions and schema changes?](#57-how-does-indexeddb-handle-versions-and-schema-changes)
- [58: What do the blocked and versionchange events on IndexedDB do?](#58-what-do-the-blocked-and-versionchange-events-on-indexeddb-do)
- [59: How do you use the idb wrapper library?](#59-how-do-you-use-the-idb-wrapper-library)
- [60: What is the common mistake with transactions and await?](#60-what-is-the-common-mistake-with-transactions-and-await)
- [61: What is a cursor in IndexedDB?](#61-what-is-a-cursor-in-indexeddb)
- [62: What are IDBKeyRange values used for?](#62-what-are-idbkeyrange-values-used-for)
- [63: What is a multiEntry index?](#63-what-is-a-multientry-index)
- [64: What is a unique index and what happens when the value repeats?](#64-what-is-a-unique-index-and-what-happens-when-the-value-repeats)
- [65: How do you store a Blob or a File in IndexedDB?](#65-how-do-you-store-a-blob-or-a-file-in-indexeddb)
- [66: How do you check the amount of data in an object store?](#66-how-do-you-check-the-amount-of-data-in-an-object-store)
- [67: What is navigator.storage.persist?](#67-what-is-navigatorstoragepersist)
- [68: How does a browser decide which storage to delete when disk space is low?](#68-how-does-a-browser-decide-which-storage-to-delete-when-disk-space-is-low)
- [69: How does Safari limit script-written storage?](#69-how-does-safari-limit-script-written-storage)
- [70: What is a storage partition?](#70-what-is-a-storage-partition)
- [71: What is the Storage Access API?](#71-what-is-the-storage-access-api)
- [72: How do you clear all site data for a user?](#72-how-do-you-clear-all-site-data-for-a-user)
- [73: What does Clear-Site-Data do?](#73-what-does-clear-site-data-do)
- [74: How do you deal with IndexedDB deleteDatabase being blocked?](#74-how-do-you-deal-with-indexeddb-deletedatabase-being-blocked)
- [75: What is the Origin Private File System?](#75-what-is-the-origin-private-file-system)
- [76: What is createSyncAccessHandle used for?](#76-what-is-createsyncaccesshandle-used-for)
- [77: How does the Cache API differ from the HTTP cache?](#77-how-does-the-cache-api-differ-from-the-http-cache)
- [78: How do you use the Cache API in a service worker?](#78-how-do-you-use-the-cache-api-in-a-service-worker)
- [79: What is the stale-while-revalidate pattern for caches?](#79-what-is-the-stale-while-revalidate-pattern-for-caches)
- [80: How do you store data for offline use in a web app?](#80-how-do-you-store-data-for-offline-use-in-a-web-app)
- [81: What is an outbox pattern in offline apps?](#81-what-is-an-outbox-pattern-in-offline-apps)
- [82: How do you sync data when the connection comes back?](#82-how-do-you-sync-data-when-the-connection-comes-back)
- [83: How do you handle a QuotaExceededError when saving data?](#83-how-do-you-handle-a-quotaexceedederror-when-saving-data)
- [84: How do you test code that uses localStorage?](#84-how-do-you-test-code-that-uses-localstorage)
- [85: How do you make localStorage access safe when it may be blocked?](#85-how-do-you-make-localstorage-access-safe-when-it-may-be-blocked)
- [86: How do you migrate from localStorage to IndexedDB?](#86-how-do-you-migrate-from-localstorage-to-indexeddb)
- [87: How do you use IndexedDB in a Web Worker?](#87-how-do-you-use-indexeddb-in-a-web-worker)
- [88: What is the BroadcastChannel API used for with storage?](#88-what-is-the-broadcastchannel-api-used-for-with-storage)
- [89: What are Web Locks used for with browser storage?](#89-what-are-web-locks-used-for-with-browser-storage)
- [90: How do you encrypt data stored in the browser?](#90-how-do-you-encrypt-data-stored-in-the-browser)
- [91: Can you store a CryptoKey in IndexedDB?](#91-can-you-store-a-cryptokey-in-indexeddb)
- [92: What is a good way to store user preferences?](#92-what-is-a-good-way-to-store-user-preferences)
- [93: How do cookies affect caching and CDN behavior?](#93-how-do-cookies-affect-caching-and-cdn-behavior)
- [94: What is a cookie banner and how does it relate to storage?](#94-what-is-a-cookie-banner-and-how-does-it-relate-to-storage)
- [95: How do you check that storage is not written before consent?](#95-how-do-you-check-that-storage-is-not-written-before-consent)
- [96: What is the difference between a persistent cookie and a session cookie for security?](#96-what-is-the-difference-between-a-persistent-cookie-and-a-session-cookie-for-security)
- [97: What is cookie tossing?](#97-what-is-cookie-tossing)
- [98: How do you handle IndexedDB errors in a transaction?](#98-how-do-you-handle-indexeddb-errors-in-a-transaction)
- [99: What does durability mean for IndexedDB transactions?](#99-what-does-durability-mean-for-indexeddb-transactions)
- [100: How should you choose between localStorage, sessionStorage, cookies and IndexedDB?](#100-how-should-you-choose-between-localstorage-sessionstorage-cookies-and-indexeddb)

### Advanced Questions (101-150)

- [101: How does the browser store localStorage on disk?](#101-how-does-the-browser-store-localstorage-on-disk)
- [102: Why can localStorage writes cause jank during page load?](#102-why-can-localstorage-writes-cause-jank-during-page-load)
- [103: How does IndexedDB store data internally in Chromium?](#103-how-does-indexeddb-store-data-internally-in-chromium)
- [104: How do IndexedDB transactions handle concurrency?](#104-how-do-indexeddb-transactions-handle-concurrency)
- [105: How do you insert a large number of records quickly in IndexedDB?](#105-how-do-you-insert-a-large-number-of-records-quickly-in-indexeddb)
- [106: What is the cost of structured clone for IndexedDB and postMessage?](#106-what-is-the-cost-of-structured-clone-for-indexeddb-and-postmessage)
- [107: What is the difference between a transferable and a cloned value?](#107-what-is-the-difference-between-a-transferable-and-a-cloned-value)
- [108: How do you measure how much space your app uses?](#108-how-do-you-measure-how-much-space-your-app-uses)
- [109: How do you make an IndexedDB schema migration safe in production?](#109-how-do-you-make-an-indexeddb-schema-migration-safe-in-production)
- [110: What happens to a versionchange transaction if the upgrade throws?](#110-what-happens-to-a-versionchange-transaction-if-the-upgrade-throws)
- [111: How do you handle a schema change where a unique index is added to existing data?](#111-how-do-you-handle-a-schema-change-where-a-unique-index-is-added-to-existing-data)
- [112: How do you implement a cache with expiry in IndexedDB?](#112-how-do-you-implement-a-cache-with-expiry-in-indexeddb)
- [113: What is the risk of storing an access token in IndexedDB or localStorage?](#113-what-is-the-risk-of-storing-an-access-token-in-indexeddb-or-localstorage)
- [114: How does a Content Security Policy relate to storage security?](#114-how-does-a-content-security-policy-relate-to-storage-security)
- [115: What is the risk of shared hosting on the same origin?](#115-what-is-the-risk-of-shared-hosting-on-the-same-origin)
- [116: How do cookies interact with the Public Suffix List?](#116-how-do-cookies-interact-with-the-public-suffix-list)
- [117: How does cookie ordering work when names collide?](#117-how-does-cookie-ordering-work-when-names-collide)
- [118: What is cookie tossing and how does a server defend against it?](#118-what-is-cookie-tossing-and-how-does-a-server-defend-against-it)
- [119: How do you handle the session fixation attack with cookies?](#119-how-do-you-handle-the-session-fixation-attack-with-cookies)
- [120: What is the security risk of a non-HttpOnly cookie that holds an authentication token?](#120-what-is-the-security-risk-of-a-non-httponly-cookie-that-holds-an-authentication-token)
- [121: How do you design an offline-first notes app with IndexedDB?](#121-how-do-you-design-an-offline-first-notes-app-with-indexeddb)
- [122: How do you resolve conflicts between offline edits?](#122-how-do-you-resolve-conflicts-between-offline-edits)
- [123: What is the design trade-off between one database per user and one shared database?](#123-what-is-the-design-trade-off-between-one-database-per-user-and-one-shared-database)
- [124: How do you make sure a user's logout clears local data reliably?](#124-how-do-you-make-sure-a-users-logout-clears-local-data-reliably)
- [125: How do you store large media for an offline player?](#125-how-do-you-store-large-media-for-an-offline-player)
- [126: How do Blob URLs and object URLs affect memory?](#126-how-do-blob-urls-and-object-urls-affect-memory)
- [127: How does the browser handle storage under the bfcache?](#127-how-does-the-browser-handle-storage-under-the-bfcache)
- [128: Why should you avoid the unload event for storage writes?](#128-why-should-you-avoid-the-unload-event-for-storage-writes)
- [129: How do you write to IndexedDB before a page closes?](#129-how-do-you-write-to-indexeddb-before-a-page-closes)
- [130: How do you handle IndexedDB in a multi-tab app to avoid lost updates?](#130-how-do-you-handle-indexeddb-in-a-multi-tab-app-to-avoid-lost-updates)
- [131: Why do you need to think about cross-tab writes with localStorage?](#131-why-do-you-need-to-think-about-cross-tab-writes-with-localstorage)
- [132: How does the Storage Access API work with partitioned storage?](#132-how-does-the-storage-access-api-work-with-partitioned-storage)
- [133: How do you test storage behavior across browsers?](#133-how-do-you-test-storage-behavior-across-browsers)
- [134: How do you keep IndexedDB data working when the schema changes in a service worker?](#134-how-do-you-keep-indexeddb-data-working-when-the-schema-changes-in-a-service-worker)
- [135: How does storage affect the security of a PWA?](#135-how-does-storage-affect-the-security-of-a-pwa)
- [136: What is the cost of reading localStorage on every render in a React app?](#136-what-is-the-cost-of-reading-localstorage-on-every-render-in-a-react-app)
- [137: How do you design a storage layer that can be swapped or tested?](#137-how-do-you-design-a-storage-layer-that-can-be-swapped-or-tested)
- [138: What is the difference between a persistent origin and a best-effort origin?](#138-what-is-the-difference-between-a-persistent-origin-and-a-best-effort-origin)
- [139: How do browsers handle storage quota across origins?](#139-how-do-browsers-handle-storage-quota-across-origins)
- [140: What does the Private Browsing mode mean for storage?](#140-what-does-the-private-browsing-mode-mean-for-storage)
- [141: How do you migrate cookie-based sessions to a token-based design without breaking users?](#141-how-do-you-migrate-cookie-based-sessions-to-a-token-based-design-without-breaking-users)
- [142: What is the design for a refresh token stored in a cookie?](#142-what-is-the-design-for-a-refresh-token-stored-in-a-cookie)
- [143: How do you use the Storage Buckets API?](#143-how-do-you-use-the-storage-buckets-api)
- [144: How do you handle clock skew for expiry stored in the browser?](#144-how-do-you-handle-clock-skew-for-expiry-stored-in-the-browser)
- [145: Why can a service worker's cache and the page's IndexedDB disagree?](#145-why-can-a-service-workers-cache-and-the-pages-indexeddb-disagree)
- [146: How do you debug storage problems in production?](#146-how-do-you-debug-storage-problems-in-production)
- [147: What is a good way to handle data that must not be lost when the user clears site data?](#147-what-is-a-good-way-to-handle-data-that-must-not-be-lost-when-the-user-clears-site-data)
- [148: How do you scope a cookie to one part of an app?](#148-how-do-you-scope-a-cookie-to-one-part-of-an-app)
- [149: Design question: how would you add a "remember me" login to a website?](#149-design-question-how-would-you-add-a-remember-me-login-to-a-website)
- [150: Design question: how would you build a notes app that works offline and syncs across devices?](#150-design-question-how-would-you-build-a-notes-app-that-works-offline-and-syncs-across-devices)

---

# Easy Questions (1-50)

## 1: What is browser storage?

Browser storage is data that a web page saves on the user's device so it can use it later. Pages use it to remember settings, keep a login, cache data or work offline. The data is tied to an origin, which is the combination of scheme, host and port, so one site cannot read another site's storage directly.

## 2: What are the main ways to store data in a browser?

The most common options are cookies, `localStorage`, `sessionStorage`, IndexedDB, the Cache API and the Origin Private File System (OPFS). Each one fits a different job. Cookies are small and sent to the server with requests. `localStorage` and `sessionStorage` hold small amounts of string data on the client. IndexedDB holds large structured data. The Cache API stores HTTP responses, usually for service workers. OPFS gives a fast private file system for an origin.

## 3: What is a cookie?

A cookie is a small piece of data, usually a name and a value, that the browser stores for a domain. The browser sends matching cookies back to the server with each request. Servers often use cookies to track a logged-in session. A cookie can be set by the server with a `Set-Cookie` response header or by JavaScript.

## 4: How do you set a cookie with JavaScript?

You assign a string to `document.cookie`. The string holds the name and value, followed by optional attributes separated by semicolons.

```js
document.cookie = "theme=dark; Path=/; Max-Age=3600; SameSite=Lax; Secure";
```

The browser does not replace all cookies when you assign to `document.cookie`. It adds or updates only the cookie with that name, path and domain.

## 5: Why is document.cookie hard to work with?

Reading `document.cookie` returns every cookie for the page as one string, such as `a=1; b=two`. You have to split and decode it yourself. You also cannot set or read `HttpOnly` cookies from JavaScript, which is good for security but means the cookie is invisible to scripts. For new code, the Cookie Store API is easier to use, and it is covered later in this file.

## 6: What do the Expires and Max-Age attributes do?

Both control how long a cookie lives. `Expires` takes a date in HTTP date format, and `Max-Age` takes a number of seconds from now. If both are set, `Max-Age` wins. A cookie without either attribute is a session cookie, and the browser normally deletes it when the browser session ends. Modern browsers can restore session cookies after a restart, so do not depend on the exact behavior.

## 7: What is the Path attribute on a cookie?

`Path` limits the cookie to a URL path prefix. For example, `Path=/admin` makes the cookie available only under `/admin`. If you leave it out, the default path is the directory of the page that set the cookie, which often is not what you want. Most apps set `Path=/` so the cookie is sent everywhere on the site.

## 8: What does the Domain attribute do?

`Domain` lets a cookie be shared with subdomains. Setting `Domain=example.com` makes the cookie available to `example.com` and to `app.example.com`, `api.example.com` and so on. If you leave `Domain` out, the cookie is limited to the exact host that set it. Setting a broad domain also means every subdomain can read and overwrite the cookie, so use it with care.

## 9: What does the Secure attribute do?

A cookie with `Secure` is sent only over HTTPS. Browsers also do not let an insecure HTTP page set a `Secure` cookie. Every production site should mark session cookies as `Secure`. Browsers also treat `localhost` as a special case in some situations, so check the behavior in your local setup.

## 10: What does the HttpOnly attribute do?

`HttpOnly` hides the cookie from JavaScript. `document.cookie` does not return it, and scripts cannot read it. The browser still sends it with requests. This protects session cookies from being stolen if an attacker manages to run a script on the page through cross-site scripting (XSS). It does not stop an attacker from using the session while the page is open.

## 11: What is the SameSite attribute?

`SameSite` tells the browser when to send a cookie on cross-site requests. It accepts three values:

- `Strict`: the cookie is sent only for requests that start from the same site.
- `Lax`: the cookie is sent on same-site requests and on top-level navigations with safe methods, such as a user clicking a link to your site.
- `None`: the cookie is sent on all requests, including cross-site ones. A cookie with `SameSite=None` must also have `Secure`.

If a cookie has no `SameSite` attribute, Chrome and Edge treat it as `Lax` by default. Firefox and Safari have their own rules for cross-site cookies, so set `SameSite` explicitly and do not rely on the default.

## 12: How do you delete a cookie?

Set the cookie again with the same name, path and domain, and make its expiry date in the past or its `Max-Age` zero. The browser then removes it.

```js
document.cookie = "theme=; Path=/; Max-Age=0";
```

If the cookie was set with a `Domain` or was set by the server with `HttpOnly`, you must delete it using the same attributes, or from the server.

## 13: What is localStorage?

`localStorage` is a key-value store that belongs to an origin. Data stays after the tab closes and after the browser restarts, until the page or the user removes it. It stores only strings, so you convert objects with `JSON.stringify` and `JSON.parse`. It is also synchronous, so reads and writes block the main thread.

## 14: What is sessionStorage and how is it different from localStorage?

`sessionStorage` has the same API as `localStorage`, but its data lives only as long as one tab. Each tab gets its own copy, and the data is removed when the tab closes. `localStorage` is shared by all tabs and windows of the same origin, and it persists until someone clears it.

## 15: How do you save an object in localStorage?

Convert the object to a JSON string when you write and parse it when you read. Handle the case where the key does not exist or the stored text is not valid JSON.

```js
function saveSettings(settings) {
  localStorage.setItem("settings", JSON.stringify(settings));
}

function loadSettings() {
  const raw = localStorage.getItem("settings");
  if (raw === null) return {};
  try {
    return JSON.parse(raw);
  } catch {
    return {};
  }
}
```

## 16: How much data can localStorage hold?

Most desktop and mobile browsers allow about 5 MB per origin for `localStorage`. The limit counts characters in keys and values. The exact number varies by browser, so do not hard-code it. If you write past the limit, `setItem` throws a `QuotaExceededError` (the name may differ slightly across browsers), so your code should catch it.

## 17: Is localStorage data sent to the server?

No. Unlike cookies, the browser never attaches `localStorage` data to HTTP requests. Your JavaScript has to read it and send it yourself, for example in a request body or header. This is one reason some apps keep auth tokens in `localStorage`, and it is also one of the trade-offs of that choice.

## 18: Is localStorage asynchronous?

No. `localStorage.getItem` and `setItem` are synchronous. They block the main thread until they finish. Small reads are fast, but large values or many writes in a loop can make the page feel slow. For big or frequent operations, use IndexedDB, which is asynchronous.

## 19: What is the storage event?

The browser fires a `storage` event on `window` in other same-origin tabs and windows when `localStorage` changes. The tab that made the change does not receive the event. Use it to keep several tabs in sync, such as signing out everywhere when one tab logs out.

```js
window.addEventListener("storage", (event) => {
  if (event.key === "session" && event.newValue === null) {
    location.href = "/login";
  }
});
```

## 20: What is IndexedDB?

IndexedDB is a built-in, asynchronous database in the browser. It stores structured data as objects in object stores, supports indexes and transactions, and holds far more data than `localStorage`. It is available in the main thread and in Web Workers and service workers. Most apps use it through a small wrapper library, because the raw API uses many callbacks.

## 21: How is IndexedDB different from localStorage in terms of data types?

`localStorage` stores only strings. IndexedDB stores values using the structured clone algorithm, so it can hold objects, arrays, `Date`, `Map`, `Set`, typed arrays, `Blob` and `File` values. Functions and DOM nodes cannot be stored. Keys have their own rules: they must be strings, numbers, `Date` objects, binary data or arrays, and booleans are not valid keys.

## 22: How do you open an IndexedDB database?

Call `indexedDB.open` with a name and a version number. The `upgradeneeded` event fires when the database is new or the version is higher than the stored one. Create your object stores and indexes inside that event.

```js
const request = indexedDB.open("notes-app", 1);

request.onupgradeneeded = (event) => {
  const db = request.result;
  db.createObjectStore("notes", { keyPath: "id" });
};

request.onsuccess = () => {
  const db = request.result;
  console.log("Opened", db.name, "version", db.version);
};

request.onerror = () => console.error(request.error);
```

## 23: What is an object store in IndexedDB?

An object store is the IndexedDB version of a table. It holds records, and each record has a key. You create it with `db.createObjectStore(name, options)`. You can set `keyPath` to use a property of each object as its key, or `autoIncrement: true` to let the database generate numeric keys.

## 24: What is a transaction in IndexedDB?

A transaction groups reads and writes on one or more object stores. It is either `readonly` or `readwrite`. The database commits a transaction automatically after all its requests finish and no new ones are queued. If an error happens, the whole transaction is rolled back. Create transactions with `db.transaction(storeNames, mode)`.

## 25: What is the Cache API?

The Cache API stores pairs of `Request` and `Response` objects in named caches. It is mostly used by service workers to make an app work offline. You open a cache with `caches.open(name)` and call `put`, `match` or `delete` on it. It is not the same as the browser's HTTP cache, and it is not used for general app data.

## 26: What is the size limit of a cookie?

A cookie can be about 4 KB in total, counting the name, value and attributes. Browsers also limit how many cookies a single domain can have, and they remove the oldest ones when the limit is reached. Large data should not go in cookies, because every request to the domain sends all matching cookies, which adds to request size.

## 27: What is the difference between a first-party and a third-party cookie?

A first-party cookie belongs to the site the user is visiting in the address bar. A third-party cookie is set by a different site, usually inside an iframe or an embedded script, such as an ad or a chat widget. Browsers treat third-party cookies with more suspicion, and Safari and Firefox block them by default. Chrome still allows them by default as of late 2026, but users can change that setting.

## 28: Which requests send cookies?

The browser attaches cookies to any request whose URL matches the cookie's domain and path, subject to `SameSite` and `Secure` rules. That includes page loads, images, scripts, `fetch` and `XMLHttpRequest` calls. For a `fetch` call to another origin, the browser sends cookies only if you set `credentials: 'include'`, and the server must allow the request with the right CORS headers.

## 29: What is the difference between Max-Age and Expires if you set both?

`Max-Age` takes precedence over `Expires` in every modern browser. Use one of them only, so the behavior is easy to read. Most developers choose `Max-Age` because it is relative and avoids clock and time zone mistakes.

## 30: How do you read a cookie value in JavaScript?

Split `document.cookie` on `; `, then split each pair on the first `=`. Decode values that were encoded with `encodeURIComponent`. Helper libraries do this for you, but the code below shows the idea.

```js
function getCookie(name) {
  const pair = document.cookie
    .split("; ")
    .find((item) => item.startsWith(name + "="));
  if (!pair) return null;
  return decodeURIComponent(pair.slice(name.length + 1));
}
```

## 31: What is the Cookie Store API?

The Cookie Store API is a promise-based set of methods on `window.cookieStore` and `self.cookieStore` in service workers. It has `get`, `getAll`, `set`, `delete` and a `change` event. It is easier to use than `document.cookie`, and it runs asynchronously. Chromium-based browsers, Firefox and Safari now support it, but check the support tables for the exact versions you need.

## 32: How do you set a cookie with the Cookie Store API?

Call `cookieStore.set` with an object. The `expires` value is a timestamp in milliseconds. The promise resolves when the cookie is written.

```js
await cookieStore.set({
  name: "theme",
  value: "dark",
  path: "/",
  expires: Date.now() + 7 * 24 * 60 * 60 * 1000,
  sameSite: "lax",
});

const cookie = await cookieStore.get("theme");
console.log(cookie?.value); // 'dark'
```

## 33: How do you delete a cookie with the Cookie Store API?

Call `cookieStore.delete(name)`. Pass a `path` or `domain` as an object if the cookie was set with one, for example `cookieStore.delete({ name: 'theme', path: '/' })`.

## 34: What is the lifetime of sessionStorage?

`sessionStorage` lasts for as long as the tab stays open. Closing the tab removes the data. Refreshing the page keeps it. Each tab has its own copy, so two tabs open on the same site do not share `sessionStorage`. It is useful for wizard steps or form state that should not outlive the tab.

## 35: Are localStorage keys and values always strings?

Yes. `setItem` converts the key and value to strings. If you store the number `42`, you read back `'42'`. If you store `null`, you get the string `'null'`. Always parse the value into the type you need after reading it.

## 36: How do you remove an item or all items from localStorage?

Use `localStorage.removeItem(key)` to remove one key, and `localStorage.clear()` to remove everything for the origin. `clear` also removes data that other scripts on the same origin stored, so avoid it unless you own the whole origin.

## 37: Does localStorage share its data across tabs?

Yes. All tabs and windows of the same origin share one `localStorage`. A write in one tab is visible to the others right away. The other tabs get a `storage` event, which helps keep their UI in sync. `sessionStorage` is not shared this way.

## 38: What are valid IndexedDB keys?

A valid key is a number (not `NaN`), a string, a `Date` object with a valid time, binary data such as an `ArrayBuffer` or typed array, or an array of valid keys. Booleans, `null`, `undefined` and objects are not valid keys. Keys are sorted in a fixed order, which makes range queries work.

## 39: What is an index in IndexedDB?

An index lets you look up records by a property other than the primary key. You create it on an object store with `store.createIndex(name, keyPath, options)`, usually inside `onupgradeneeded`.

```js
const store = db.createObjectStore("notes", { keyPath: "id" });
store.createIndex("byTitle", "title", { unique: false });
```

Then you query it with `store.index('byTitle').getAll('Shopping list')`.

## 40: What is the difference between add and put in IndexedDB?

`add` inserts a new record and fails with a `ConstraintError` if the key already exists. `put` inserts the record or replaces the existing one with the same key. Use `put` for updates and upserts, and use `add` when a duplicate key should be an error.

## 41: How do you read all records from an object store?

Start a transaction, get the store and call `getAll`. The result is delivered through a request's `onsuccess` event or, in a wrapper library, through a promise.

```js
const tx = db.transaction("notes", "readonly");
const request = tx.objectStore("notes").getAll();
request.onsuccess = () => console.log(request.result);
```

Be careful with large stores. `getAll` loads every record into memory, so use a cursor or a key range for big data.

## 42: What is the origin of a storage area?

An origin is the scheme, host and port of a URL. `https://app.example.com` and `https://example.com` are different origins, so they have separate `localStorage` and IndexedDB. `https://example.com:8443` is also a different origin from `https://example.com`. Storage is isolated by origin, which is the main protection between sites.

## 43: What does SameSite Lax do for links from other sites?

With `SameSite=Lax`, a cookie is sent when the user follows a plain link from another site to your site, because that is a top-level navigation with a safe method like `GET`. The cookie is not sent for cross-site `POST` forms, iframes or background `fetch` calls. This blocks most cross-site request forgery attacks while keeping normal links working.

## 44: What is navigator.storage.estimate?

`navigator.storage.estimate()` returns a promise with `usage` and `quota` values in bytes for the current origin. The numbers show how much storage the origin uses across IndexedDB, the Cache API, OPFS and other site data. The browser can change the quota at any time, so treat it as an estimate.

```js
const { usage, quota } = await navigator.storage.estimate();
console.log(`${Math.round((usage / quota) * 100)}% of quota used`);
```

## 45: Can a Web Worker use localStorage?

No. `localStorage` and `sessionStorage` are only available on `window` in the main thread. Web Workers and service workers do not have them. IndexedDB, the Cache API and OPFS are available in workers, so use those when you need storage inside a worker.

## 46: What is a session cookie?

A session cookie has no `Expires` or `Max-Age` attribute. The browser keeps it while the browser session runs and removes it when the session ends. Many login systems use session cookies, but they often also set a server-side expiry so a stolen cookie does not stay valid forever.

## 47: How can a server set a cookie?

The server sends a `Set-Cookie` header in its response. Each cookie gets its own header line. The browser stores the cookie and sends it on later matching requests.

```http
Set-Cookie: sid=abc123; Path=/; HttpOnly; Secure; SameSite=Lax; Max-Age=86400
```

Most web frameworks have helpers that build this header for you, such as `res.cookie` in Express.

## 48: What is the difference between localStorage and a cookie for storing a login state?

A cookie is sent with each matching request, so the server can read it and check the session. It can be marked `HttpOnly`, which keeps scripts from reading it. `localStorage` is never sent automatically, and any script on the page can read it. For session state, cookies with `HttpOnly` and `Secure` are usually the safer choice.

## 49: Can cookies store binary data?

Cookies store text only. Binary data must be encoded first, usually as Base64 or URL-safe encoding. Because of the size limit, keep cookie values small, and store large binary data in IndexedDB or on the server.

## 50: What should you tell a user about browser storage?

Tell them what you store, why you store it and how long it lasts. Non-essential cookies and similar storage, such as analytics or ad tracking, need the user's consent in many countries under laws like GDPR and the ePrivacy Directive. Essential storage, such as a login session or the items in a cart, usually does not need consent, but check your local rules.

# Moderate Questions (51-100)

## 51: Why do session cookies need protection against cross-site request forgery (CSRF)?

A browser sends cookies automatically, so a malicious page can make the user's browser send a request to your site with the user's cookie attached. This is CSRF. The usual defenses are `SameSite=Lax` or `Strict` cookies, a CSRF token checked on the server for state-changing requests, and checking the `Origin` or `Sec-Fetch-Site` headers. Use more than one defense for sensitive actions.

## 52: What do the __Host- and __Secure- cookie name prefixes do?

Browsers enforce extra rules for cookies whose names start with these prefixes. A `__Secure-` cookie must be set with the `Secure` attribute. A `__Host-` cookie must also have `Secure`, must have `Path=/`, and must not have a `Domain` attribute. The rules stop a subdomain from overwriting your cookie, which is called cookie tossing. Use `__Host-` for session cookies when you can.

```http
Set-Cookie: __Host-sid=abc123; Path=/; Secure; HttpOnly; SameSite=Lax
```

## 53: What is the Partitioned cookie attribute?

`Partitioned` is part of the CHIPS (Cookies Having Independent Partitioned State) proposal. A partitioned cookie is stored separately for each top-level site that embeds it. For example, a chat widget embedded on two different sites gets two separate cookies. This lets embedded third-party content keep state without being able to track the user across sites. A partitioned cookie must also be `Secure`.

```http
Set-Cookie: widget=42; Secure; Path=/; SameSite=None; Partitioned
```

## 54: How do you keep a user logged in securely with cookies?

Set a random session ID in a cookie with `HttpOnly`, `Secure`, `SameSite=Lax` and a `__Host-` name when possible. Store the session data on the server, keyed by that ID. Rotate the session ID after login so an old ID cannot be used to take over the session. Set both an idle timeout and an absolute timeout on the server. Delete the server-side session on logout, because clearing the cookie on the client alone does not revoke it.

## 55: Should you store a JWT in localStorage or in a cookie?

Each choice has trade-offs. A token in `localStorage` is easy to use from JavaScript and works across APIs on different domains, but any XSS bug on the page can read it. A token in an `HttpOnly` cookie is hidden from scripts, but it is sent automatically, so you need CSRF protection, and it is tied to the cookie's domain. For most first-party web apps, an `HttpOnly`, `Secure`, `SameSite` cookie is the safer default. Whatever you choose, keep tokens short-lived and rotate refresh tokens.

## 56: What is the storage event's oldValue and newValue?

`event.oldValue` holds the value before the change, and `event.newValue` holds the value after it. `event.newValue` is `null` when the key was removed or `clear()` was called. `event.key` is `null` after `clear()`. The event also includes `event.storageArea`, which tells you whether the change was in `localStorage` or `sessionStorage`. The `storage` event does not fire for `sessionStorage` changes in other tabs, so `sessionStorage` changes are never seen by other tabs.

## 57: How does IndexedDB handle versions and schema changes?

Each database has an integer version. When you open it with a higher version than the stored one, the `upgradeneeded` event fires, and you change the schema there. The upgrade runs inside a special `versionchange` transaction. You should write upgrades step by step, checking `event.oldVersion` before each change, so users who skip versions still get every migration.

```js
const request = indexedDB.open("app", 3);

request.onupgradeneeded = (event) => {
  const db = request.result;
  const tx = request.transaction;
  if (event.oldVersion < 1) {
    db.createObjectStore("notes", { keyPath: "id" });
  }
  if (event.oldVersion < 2) {
    tx.objectStore("notes").createIndex("byTitle", "title");
  }
  if (event.oldVersion < 3) {
    db.createObjectStore("tags", { keyPath: "name" });
  }
};
```

## 58: What do the blocked and versionchange events on IndexedDB do?

An old open connection can block an upgrade to a new version. When that happens, `indexedDB.open` fires a `blocked` event on the request. The old connection should listen to `versionchange` on the database object and close itself, which lets the upgrade continue. Without this, the new version waits until every other tab closes.

```js
db.onversionchange = () => {
  db.close();
  console.warn(
    "Database was upgraded in another tab. Reload to use the new version.",
  );
};
```

## 59: How do you use the idb wrapper library?

The `idb` package, written by Jake Archibald, is a small wrapper that turns the IndexedDB request API into promises. It keeps the same concepts, so you still need to know about transactions. Here is a short example.

```js
import { openDB } from "idb";

const db = await openDB("notes-app", 1, {
  upgrade(db) {
    db.createObjectStore("notes", { keyPath: "id" });
  },
});

await db.put("notes", { id: 1, title: "Shopping list" });
const note = await db.get("notes", 1);
```

## 60: What is the common mistake with transactions and await?

If you `await` something that is not an IndexedDB request inside a transaction, such as a `fetch` call or a timer, the transaction can close before your next request. The error is usually `TransactionInactiveError`. Do all the IndexedDB work in one transaction, and do network calls before you open it.

```js
// Wrong: fetch() ends the transaction
const tx = db.transaction("notes", "readwrite");
const note = await tx.objectStore("notes").get(1);
const extra = await fetch("/api/extra"); // transaction may close here
await tx.objectStore("notes").put({ ...note, extra });

// Right: fetch first, then one short transaction
const extra2 = await fetch("/api/extra").then((r) => r.json());
const tx2 = db.transaction("notes", "readwrite");
const note2 = await tx2.objectStore("notes").get(1);
await tx2.objectStore("notes").put({ ...note2, extra2 });
await tx2.done;
```

## 61: What is a cursor in IndexedDB?

A cursor walks through records one at a time, so you do not load everything into memory. You open it with `store.openCursor(range, direction)` and call `cursor.continue()` to move to the next record. Each step fires a request, so the transaction stays open while you walk the cursor.

```js
const tx = db.transaction("notes", "readonly");
let cursor = await tx.objectStore("notes").openCursor();
while (cursor) {
  console.log(cursor.key, cursor.value.title);
  cursor = await cursor.continue();
}
```

This is the `idb` wrapper style. With the raw API you handle `onsuccess` and call `cursor.continue()` inside it.

## 62: What are IDBKeyRange values used for?

`IDBKeyRange` describes a range of keys for `get`, `getAll`, `openCursor` and `count`. `IDBKeyRange.only(key)` matches one key, `lowerBound(x)` and `upperBound(y)` match one side, and `bound(x, y)` matches a range. You can mark either end as excluded.

```js
const range = IDBKeyRange.bound(10, 20, false, true); // 10 <= key < 20
const items = await db.getAll("orders", range);
```

## 63: What is a multiEntry index?

A `multiEntry` index creates one index entry for each item in an array property. If a note has `tags: ['work', 'urgent']`, you can find that note with either tag. Set it when you create the index.

```js
store.createIndex("byTag", "tags", { multiEntry: true });
const workNotes = await db.getAllFromIndex("notes", "byTag", "work");
```

## 64: What is a unique index and what happens when the value repeats?

A `unique` index rejects any record whose indexed value already exists. The write fails with a `ConstraintError`, and the transaction aborts unless you handle the error. Use it for fields such as an email address that must not repeat. Remember that records with no value for the indexed property are not added to the index at all.

## 65: How do you store a Blob or a File in IndexedDB?

IndexedDB can store `Blob` and `File` objects directly, because they are structured-cloneable. You store the file as a property of a record. Reading it back returns a `Blob` you can use with `URL.createObjectURL`, which is useful for offline images or uploaded files.

```js
await db.put("photos", { id: "p1", name: "cat.jpg", data: fileInput.files[0] });
const photo = await db.get("photos", "p1");
const url = URL.createObjectURL(photo.data);
```

Remember to call `URL.revokeObjectURL(url)` when you no longer need the URL.

## 66: How do you check the amount of data in an object store?

Call `store.count()` for the number of records, or `store.count(range)` for a range. You do not need to read the data. For the size in bytes, use `navigator.storage.estimate()`, which covers the whole origin.

## 67: What is navigator.storage.persist?

`navigator.storage.persist()` asks the browser to mark the origin's storage as persistent. Persistent data is not removed automatically when the browser runs low on disk space, but the user can still clear it. It returns a promise that resolves to `true` or `false`. Browsers decide based on engagement, permissions, and their own rules, so the request may be denied. Check the result with `navigator.storage.persisted()`.

```js
if (navigator.storage?.persist) {
  const granted = await navigator.storage.persist();
  console.log(
    granted ? "Storage is persistent" : "Storage may be cleared under pressure",
  );
}
```

## 68: How does a browser decide which storage to delete when disk space is low?

Browsers evict data from origins that are not persistent, usually the least recently used ones first. They keep an origin's data for a period after it was last used, and the exact rules differ between browsers. Data stored with `navigator.storage.persist()` is treated as higher priority. This is why a browser cache is not reliable as the only copy of user data. Keep a server copy or a way to sync.

## 69: How does Safari limit script-written storage?

Safari caps script-writable storage, such as `localStorage`, IndexedDB and the Cache API, when the user does not interact with the site for seven days. After that period, Safari can delete the data. Sites added to the Home Screen as web apps are treated differently. The rule means you should not rely on client-side storage as the only copy of data that matters on Safari, and you should be ready to recover it from the server.

## 70: What is a storage partition?

Browsers now partition site storage by the top-level site as well as the origin. An iframe from `tracker.example` embedded on two different sites gets two separate sets of cookies, `localStorage` and IndexedDB. This is called double keying or storage partitioning. It makes cross-site tracking harder. Your code will see a different storage area when it runs as a third-party iframe than when it runs as a top-level page.

## 71: What is the Storage Access API?

The Storage Access API lets an embedded third-party iframe ask for access to its unpartitioned cookies. The iframe calls `document.hasStorageAccess()` to check and `document.requestStorageAccess()` to ask. Browsers usually need a user gesture or a permission prompt before they grant access. Use it for embeds such as login widgets that must work across sites.

```js
const hasAccess = await document.hasStorageAccess();
if (!hasAccess) {
  try {
    await document.requestStorageAccess();
  } catch {
    // user or browser said no; use a fallback flow
  }
}
```

## 72: How do you clear all site data for a user?

Remove the user's local data yourself when they log out. Clear `localStorage` with `localStorage.clear()`, delete known IndexedDB databases with `indexedDB.deleteDatabase(name)`, delete cache names with `caches.delete(name)`, and expire cookies with the server or the Cookie Store API. You cannot wipe all storage for an origin from page JavaScript. Delete what you created, and if you need a full wipe, send the `Clear-Site-Data` header from the server.

```http
Clear-Site-Data: "cache", "cookies", "storage"
```

## 73: What does Clear-Site-Data do?

The `Clear-Site-Data` response header tells the browser to clear data for the origin. Supported values include `"cache"`, `"cookies"`, `"storage"` (which covers `localStorage`, `sessionStorage`, IndexedDB and similar), `"executionContexts"` and `"*"`. Support differs between browsers, so test it in each browser you target. It is useful on logout, but do not make it the only cleanup step.

## 74: How do you deal with IndexedDB deleteDatabase being blocked?

`indexedDB.deleteDatabase` also fires `blocked` if another connection is open. The fix is the same as for upgrades: the other connections need to close after their `versionchange` event. Make sure your code handles `onblocked` by showing a message, and make sure every open connection closes when the page unloads or the database is upgraded.

## 75: What is the Origin Private File System?

The Origin Private File System (OPFS) is a file system that belongs to an origin and is not visible to the user in their normal file browser. You get the root with `navigator.storage.getDirectory()`. It supports files and folders, and it is faster than IndexedDB for large files and some write patterns, especially inside a Web Worker. Use it when you need file-like access, such as a SQLite database in the browser.

```js
const root = await navigator.storage.getDirectory();
const file = await root.getFileHandle("draft.txt", { create: true });
const writable = await file.createWritable();
await writable.write("Hello");
await writable.close();
```

## 76: What is createSyncAccessHandle used for?

`FileSystemSyncAccessHandle` is available only in a dedicated Web Worker. You get it from a file handle with `createSyncAccessHandle()`, and it lets you read and write the file synchronously. It locks the file while it is open, so only one handle can be open per file. It is the fastest way to write to OPFS and is used by many in-browser databases.

## 77: How does the Cache API differ from the HTTP cache?

The HTTP cache is managed by the browser based on response headers such as `Cache-Control` and `ETag`, and your code cannot control it directly. The Cache API is a storage you write to from JavaScript. You decide what goes in, when it is read, and when it is removed. Service workers use the Cache API to serve assets and API responses when the network is down.

## 78: How do you use the Cache API in a service worker?

Use `caches.open` to get a named cache, `cache.addAll` to store a list of URLs during install, and `caches.match` in a `fetch` handler to answer requests from the cache. Remove old caches during `activate`, so one version of the app does not read another version's files.

```js
const CACHE = "app-v2";

self.addEventListener("install", (event) => {
  event.waitUntil(
    caches
      .open(CACHE)
      .then((cache) => cache.addAll(["/", "/app.js", "/app.css"])),
  );
});

self.addEventListener("fetch", (event) => {
  event.respondWith(
    caches.match(event.request).then((hit) => hit || fetch(event.request)),
  );
});
```

## 79: What is the stale-while-revalidate pattern for caches?

The app returns the cached response right away, then fetches a fresh copy in the background and saves it for next time. The user sees fast results, and the cache catches up. You can write it with the Cache API and a fetch handler in a service worker. It suits content that can be a little old, such as a news feed, but not data where stale values can cause errors.

## 80: How do you store data for offline use in a web app?

Use IndexedDB for records, the Cache API or the service worker for app files, and a queue for changes made offline. When the device is back online, send the queued changes to the server in order, mark them done, and handle failures. Show the user whether data is saved locally or on the server. Test the flow by setting the browser to offline in developer tools.

## 81: What is an outbox pattern in offline apps?

An outbox is a store in IndexedDB that holds changes not yet sent to the server. Each change is added in the same transaction as the local update, so the two never disagree. A background sync or a reconnect handler reads the outbox in order and deletes each entry after the server confirms it. The pattern keeps local edits safe even if the page closes midway.

## 82: How do you sync data when the connection comes back?

Use the Background Sync API from a service worker where it is supported, or listen to the `online` event on `window`. Support for Background Sync is limited in Safari and Firefox, so keep a fallback that flushes the outbox when the app loads or when `online` fires. Use idempotent requests, such as sending a client-generated ID, so a retry does not create duplicates.

## 83: How do you handle a QuotaExceededError when saving data?

Catch the error, tell the user what happened, and offer a way to free space or export data. Do not keep retrying the same write in a loop. For IndexedDB, the error appears on the request or transaction, so handle `onerror` or wrap the call in `try`. Keep a fallback path, such as holding the data in memory and warning the user.

```js
try {
  localStorage.setItem("draft", bigString);
} catch (error) {
  if (error.name === "QuotaExceededError") {
    showMessage("Storage is full. Your draft is only kept for this session.");
  } else {
    throw error;
  }
}
```

## 84: How do you test code that uses localStorage?

In unit tests, you can mock `localStorage` with a plain object that implements `getItem`, `setItem`, `removeItem` and `clear`. In browser tests, Playwright and Cypress let you set storage before the page loads and read it afterward. Reset storage between tests so one test does not affect another. Test the failure paths too, such as invalid JSON or a full quota.

## 85: How do you make localStorage access safe when it may be blocked?

Some browser settings and privacy modes throw when code touches `localStorage`. Accessing `window.localStorage` itself can throw a `SecurityError`. Wrap the first access in `try` and fall back to in-memory storage if it fails. Many libraries do this check for you.

```js
function storageAvailable() {
  try {
    const key = "__test__";
    window.localStorage.setItem(key, key);
    window.localStorage.removeItem(key);
    return true;
  } catch {
    return false;
  }
}
```

## 86: How do you migrate from localStorage to IndexedDB?

Read the old data once when the app starts, write it to IndexedDB in a single transaction, and then mark the migration as done. Only remove the `localStorage` keys after the IndexedDB write succeeds. Keep the migration code for a few releases so users who skipped updates still get their data. Log failures so you can find data that did not move.

## 87: How do you use IndexedDB in a Web Worker?

IndexedDB works in workers, so you can open the same database from a worker and the main thread. This keeps heavy reads and writes off the UI thread. Pass data to the worker with `postMessage`, and let the worker do the database calls. The same versioning and transaction rules apply in the worker.

## 88: What is the BroadcastChannel API used for with storage?

`BroadcastChannel` sends messages between tabs, windows and workers of the same origin. It is a good fit when you want to tell other tabs that IndexedDB data changed, because `storage` events only cover `localStorage`. Pair it with a version number in your data so tabs can reload or refresh their view.

```js
const channel = new BroadcastChannel("notes");
channel.postMessage({ type: "changed", id: 7 });

channel.onmessage = (event) => {
  if (event.data.type === "changed") refreshNote(event.data.id);
};
```

## 89: What are Web Locks used for with browser storage?

The Web Locks API (`navigator.locks`) lets code take a named lock across tabs and workers of the same origin. Use it to make sure only one tab runs a migration, sync or write process at a time. Hold the lock with `navigator.locks.request(name, callback)`, and the lock is released when the callback's promise settles.

## 90: How do you encrypt data stored in the browser?

Use the Web Crypto API (`crypto.subtle`) with AES-GCM for the data. Generate a key with `crypto.subtle.generateKey` and mark it non-extractable, then store the `CryptoKey` object in IndexedDB, because `CryptoKey` values are structured-cloneable. The key is then hard for scripts to export. This protects against someone copying the raw database files, but not against code running on the page, which can still use the key.

## 91: Can you store a CryptoKey in IndexedDB?

Yes. `CryptoKey` objects can be stored with the structured clone algorithm, and a non-extractable key stays non-extractable after it is loaded. This is a common way to keep a key for encrypted local data without exposing its raw bytes to JavaScript. Use `extractable: false` when you generate the key.

## 92: What is a good way to store user preferences?

Use `localStorage` for small, simple settings such as theme or language, and read them early in page load to avoid a flash of the wrong theme. For settings that need to be sent to the server or used in a service worker, store them in a cookie or IndexedDB. Keep the data small and give every key a clear name with a prefix, such as `app:theme`, to avoid collisions.

## 93: How do cookies affect caching and CDN behavior?

Cookies sent with a request can change the response, so a shared cache or CDN can serve the wrong content if the cache key ignores them. Set `Cache-Control: private` on responses that depend on the user's cookies, or configure the CDN to vary on the specific cookie. Avoid setting cookies on static asset responses, because a cookie on a cached response can be sent to the wrong user.

## 94: What is a cookie banner and how does it relate to storage?

A cookie banner is the UI that asks the user to accept or reject non-essential storage. The banner should not set analytics or marketing cookies until the user agrees. Also, do not block the page with the banner, and make rejecting as easy as accepting. The consent choice itself is usually stored in a cookie or `localStorage`, which is allowed as essential storage.

## 95: How do you check that storage is not written before consent?

Load tracking scripts only after consent, and gate every `localStorage` and cookie write behind a consent check. Audit the code paths and third-party tags, because a script can set cookies without you noticing. The browser DevTools Application panel shows cookies and storage, so compare it before and after the user accepts.

## 96: What is the difference between a persistent cookie and a session cookie for security?

A persistent cookie stays on the device until it expires, so a stolen device or a shared computer can keep the session alive. A session cookie ends when the browser session ends. For banking or admin apps, use short session cookies with idle timeouts. For "remember me" features, use a separate long-lived token with its own rotation and revocation, not the main session cookie.

## 97: What is cookie tossing?

Cookie tossing is an attack where a subdomain, such as one controlled by an attacker, sets a cookie that the main site then reads. If the attacker sets a cookie for the parent domain, the browser can send it to the real site, and the real site may accept it as its own. The `__Host-` prefix and host-only cookies (no `Domain` attribute) are the main defenses.

## 98: How do you handle IndexedDB errors in a transaction?

An error in a request makes the request fire `error`, and the event bubbles to the transaction, which then fires `error` and aborts. You can call `event.preventDefault()` in a request's error handler to keep the transaction alive, but only do this when you have a plan for the failed record. Listen on `tx.onabort` and `tx.oncomplete` to know the final result, because the request events alone do not say whether the whole transaction committed.

## 99: What does durability mean for IndexedDB transactions?

Durability describes how strongly the browser must write a transaction to disk before reporting it as done. The `durability` option on `db.transaction` accepts `default`, `strict` and `relaxed`. `strict` waits for the data to reach disk, and `relaxed` can report success sooner for faster writes. Use `relaxed` only for data you can recreate, such as a cache, and keep `strict` for important user data.

```js
const tx = db.transaction("notes", "readwrite", { durability: "strict" });
```

## 100: How should you choose between localStorage, sessionStorage, cookies and IndexedDB?

Pick the smallest tool that does the job. Use cookies for data the server needs on each request, such as a session ID, and mark them `HttpOnly` when scripts do not need them. Use `localStorage` for small client-only settings. Use `sessionStorage` for tab-specific state. Use IndexedDB for large or structured data, offline data and anything with queries or indexes. Use the Cache API for network responses and OPFS for file-like data.

# Advanced Questions (101-150)

## 101: How does the browser store localStorage on disk?

Chromium keeps `localStorage` for each origin in a LevelDB database under the browser profile, and Firefox and Safari use their own storage backends. The page never sees these files. The important details for developers are that writes are asynchronously persisted in the background, the in-memory copy is what your synchronous `getItem` call reads, and the data is shared by all tabs of the origin in the same profile. Do not rely on the exact file layout, because it changes between versions.

## 102: Why can localStorage writes cause jank during page load?

Browsers load `localStorage` for an origin into memory the first time a page from that origin touches it, and that load can block the first synchronous access. A large value, such as several megabytes of JSON, makes the first `getItem` slow, and every `setItem` call also serializes and copies the whole string. Keep the data small, split it into keys, and avoid reading it in the critical rendering path.

## 103: How does IndexedDB store data internally in Chromium?

Chromium stores IndexedDB data in LevelDB, with a key layout that encodes the origin, database, object store, index and the record key. Each transaction writes its changes as a batch. Reads and writes are scheduled in the backend, and the browser uses locks so conflicting transactions run in order. Developers do not see these internals, but they explain why very many small records are slower than a few larger ones, and why each transaction has a fixed overhead.

## 104: How do IndexedDB transactions handle concurrency?

Transactions on overlapping object stores run in the order they were created when at least one of them is `readwrite`. Readonly transactions on the same stores can run in parallel. Transactions that do not share a store can run in parallel too. Because of this, a long-running `readwrite` transaction blocks other writers on the same store. Keep write transactions short and split large jobs into batches.

## 105: How do you insert a large number of records quickly in IndexedDB?

Put many records in one `readwrite` transaction and do not `await` anything that is not an IndexedDB request inside it. Use `put` in a loop and avoid one transaction per record. For very large imports, split the data into chunks of a few thousand records, run each chunk in its own transaction, and yield to the event loop between chunks so the UI stays responsive.

```js
async function importRecords(db, records, chunkSize = 2000) {
  for (let i = 0; i < records.length; i += chunkSize) {
    const tx = db.transaction("items", "readwrite");
    const store = tx.objectStore("items");
    for (const record of records.slice(i, i + chunkSize)) {
      store.put(record);
    }
    // With the idb wrapper, tx.done resolves when the transaction commits.
    await tx.done;
  }
}
```

## 106: What is the cost of structured clone for IndexedDB and postMessage?

Every value written to IndexedDB, or sent through `postMessage`, is copied with the structured clone algorithm. That copy costs CPU time and memory, roughly in proportion to the size and depth of the object. `ArrayBuffer` values can be transferred instead of cloned when you use the transfer list in `postMessage`, which moves ownership and avoids the copy. For IndexedDB writes, you cannot transfer, so keep stored objects compact.

## 107: What is the difference between a transferable and a cloned value?

A cloned value is copied, and both sides keep their own copy. A transferred value, such as an `ArrayBuffer`, `MessagePort` or `ImageBitmap`, moves to the receiver and is detached on the sender, so the sender can no longer use it. Transfers are much faster for large binary data. They are used with `postMessage(message, [buffer])`.

## 108: How do you measure how much space your app uses?

Use `navigator.storage.estimate()` to get the origin's total `usage` and `quota`. To split usage by category, the Storage Manager and the browser DevTools Application panel show IndexedDB, Cache Storage, localStorage and others. In code, you can estimate the size of `localStorage` by adding the length of each key and value in characters, then multiplying by the bytes per character for your encoding. Keep the numbers as estimates.

## 109: How do you make an IndexedDB schema migration safe in production?

Plan the upgrade as a series of steps, never a single jump. Open the new version with `upgradeneeded`, and inside it check `oldVersion` before each step. Handle `blocked` and `versionchange` in every tab so old connections close. Write data migrations as separate steps after the schema change, in small transactions, and keep a version marker in the data so a half-finished migration can resume. Test every upgrade path from each shipped version to the latest.

## 110: What happens to a versionchange transaction if the upgrade throws?

If an exception is thrown in `upgradeneeded`, or the upgrade transaction aborts, the database stays at its old version, and the open request fires `error`. The schema changes made in that transaction are rolled back. Handle the error in `request.onerror`, and tell the user the app could not start. Do not reopen with the same version in a loop, because it will fail the same way.

## 111: How do you handle a schema change where a unique index is added to existing data?

Creating a `unique` index on a store that already has duplicate values fails during the upgrade, and the upgrade is rolled back. Instead, add a plain index first, then run a cleanup in the next version that finds and fixes duplicates, then make the index unique in a later version. Each step should be its own version so a failure is easy to diagnose.

## 112: How do you implement a cache with expiry in IndexedDB?

Store an `expiresAt` timestamp with each record, and add an index on it. On read, check the value and delete it if it has expired. Run a background cleanup that uses a cursor on the `expiresAt` index with a key range up to now, and delete in batches. This keeps the cleanup cheap, because it reads only the expired records.

```js
const range = IDBKeyRange.upperBound(Date.now());
const tx = db.transaction("cache", "readwrite");
let cursor = await tx.objectStore("cache").index("byExpiry").openCursor(range);
while (cursor) {
  cursor.delete();
  cursor = await cursor.continue();
}
await tx.done;
```

## 113: What is the risk of storing an access token in IndexedDB or localStorage?

Any script that runs on the origin can read the token, including code from third-party libraries that have been compromised. A Content Security Policy (CSP) lowers the risk by blocking inline scripts and unknown script sources, but it does not remove it. Use short token lifetimes, bind tokens to the client where possible, avoid putting refresh tokens in JavaScript-readable storage, and keep third-party script use small.

## 114: How does a Content Security Policy relate to storage security?

CSP restricts which scripts, styles and connections a page may use. Because `localStorage` and IndexedDB are readable by any script on the origin, a CSP that blocks injected scripts reduces the chance that an XSS bug can read stored data. A strict policy with nonces or hashes and `script-src 'self'` is a practical baseline. CSP does not protect against code that is allowed by the policy.

## 115: What is the risk of shared hosting on the same origin?

Two apps on one origin, such as user-uploaded pages served from `example.com/users/alice`, share `localStorage`, IndexedDB, cookies and the Cache API. A script in one app can read the other's data. Separate untrusted user content onto its own registrable domain, such as a dedicated domain for user pages, so the browser's origin isolation does the work for you.

## 116: How do cookies interact with the Public Suffix List?

The Public Suffix List (PSL) lists domains like `co.uk` or `github.io` where users register subdomains. Browsers refuse to let a cookie's `Domain` attribute be a public suffix, so a page on `alice.github.io` cannot set a cookie for all of `github.io`. The PSL is how browsers decide where the site boundary lies. This matters for shared hosting and for cookie isolation between tenants.

## 117: How does cookie ordering work when names collide?

Several cookies can have the same name if they have different paths or domains. When the browser sends them, it puts cookies with more specific paths first, and among equal paths, it puts the ones created earlier first. A server that reads the first value by name can pick the wrong one. Use unique names, the `__Host-` prefix or a single cookie that holds the data, to avoid this ambiguity.

## 118: What is cookie tossing and how does a server defend against it?

Cookie tossing is the case where an attacker controlled subdomain sets a cookie that shadows the real one. The server defends by using `__Host-` cookies, which cannot be set with a `Domain` attribute, and by checking that the session ID maps to a real session. It can also reject requests where a session cookie is present more than once. Do not trust a cookie value only because it arrived.

## 119: How do you handle the session fixation attack with cookies?

In a session fixation attack, the attacker sets a known session ID in the victim's browser, then waits for the victim to log in with it. The fix is to issue a new session ID at login and invalidate the old one. Do not accept a session ID that the user supplied in the URL or in a cookie before login, and rotate on any change of privilege.

## 120: What is the security risk of a non-HttpOnly cookie that holds an authentication token?

Any script that runs on the page can read the cookie with `document.cookie`, so an XSS bug turns into account takeover. The fix is `HttpOnly`, which keeps the cookie out of scripts. The trade-off is that the app cannot read the token, so the server must issue any token the page needs in a response body, which then has its own storage risks.

## 121: How do you design an offline-first notes app with IndexedDB?

Store notes in IndexedDB with a client-generated ID, a `updatedAt` value and a `dirty` flag. Each edit is written to the local store and to an outbox in the same transaction. A sync worker sends outbox entries to the server, which returns the server version of each record. The client updates local state with the server response and clears the dirty flag. Pull changes from the server using a cursor or a sync token so the app fetches only new data.

## 122: How do you resolve conflicts between offline edits?

Pick a rule and apply it everywhere. Last write wins is simple, but it silently drops edits. Field-level merges keep changes to different fields. For text, you may need operational transforms or a CRDT library such as Yjs or Automerge. Give records a version number, and have the server reject updates based on an old version. Show the user a conflict when the data cannot be merged safely.

## 123: What is the design trade-off between one database per user and one shared database?

One database per user keeps data separate, makes deletion and export simple, and avoids cross-user bugs. But each database has its own open cost and versioning. One shared database with a `userId` index is easier to upgrade and to query across users, but it is easy to leak data if a query forgets the filter. For a single-user app in the browser, one database per origin is usually enough.

## 124: How do you make sure a user's logout clears local data reliably?

Make logout a sequence: revoke the server session first, then close all IndexedDB connections, then delete the databases and caches the app created, clear `localStorage` keys owned by the app, and expire cookies. Use `BroadcastChannel` to tell other tabs to close and reload. Handle `blocked` on `deleteDatabase` and retry after the other tabs close. Test logout across two tabs, since one tab left open can keep the data alive.

## 125: How do you store large media for an offline player?

Store the media files as `Blob` values in IndexedDB or as files in OPFS, keyed by ID, and keep metadata in a separate store so the library list loads fast. Fetch the media in ranges when the server supports them, and write each chunk as it arrives. Track the total size with `navigator.storage.estimate()`, call `navigator.storage.persist()` before a big download, and let the user choose which items to keep offline.

## 126: How do Blob URLs and object URLs affect memory?

`URL.createObjectURL(blob)` creates a URL that points to the blob in memory, and the browser keeps the data until the URL is revoked. Calling `URL.revokeObjectURL(url)` releases it. In a long-running app that loads many images from IndexedDB, forgetting to revoke URLs grows memory use. Revoke each URL when its element is removed or its image has loaded.

## 127: How does the browser handle storage under the bfcache?

The back-forward cache (bfcache) keeps a whole page in memory after the user navigates away, so it can restore the page instantly. Some browsers have excluded pages with open IndexedDB connections or `unload` handlers from bfcache, and the rules change between versions. Close connections on `pagehide` and do not use `unload` for important cleanup. This keeps the page eligible for fast back navigation.

## 128: Why should you avoid the unload event for storage writes?

The `unload` event is unreliable. Browsers may skip it, especially on mobile, and it blocks bfcache in some browsers. Use `visibilitychange` with `document.visibilityState === 'hidden'`, or `pagehide`, to save state. Synchronous `localStorage` writes work there. Asynchronous IndexedDB writes may not finish, so keep important data saved before the user can leave the page.

## 129: How do you write to IndexedDB before a page closes?

Save changes as they happen, with each edit in its own transaction, so a crash or closed tab loses at most the last edit. On `pagehide`, flush any pending batched writes and call `tx.commit()` if you used the explicit commit method. Do not depend on long async work completing after the event. Use `navigator.sendBeacon` to send anything that must reach the server.

## 130: How do you handle IndexedDB in a multi-tab app to avoid lost updates?

Each tab can read a record, change it and write it back, so two tabs can overwrite each other. Do the read and write in one `readwrite` transaction so the browser serializes them. For larger changes, add a version field and check it before the write, or use Web Locks to make one tab own a resource at a time.

## 131: Why do you need to think about cross-tab writes with localStorage?

`localStorage` writes are atomic per key, but a read-modify-write sequence across two tabs is not. Tab A reads a list, tab B reads the same list, and then both write back, which loses one change. Use a unique key per item, keep a per-tab write queue, or use Web Locks around the update.

## 132: How does the Storage Access API work with partitioned storage?

An embedded frame gets partitioned storage by default. Calling `requestStorageAccess()` lets the frame use its unpartitioned storage, which is the storage it would have if it were a first-party frame on its own site. Browsers require a user gesture or a prompt, and they may grant access for a limited time. The API is important for login widgets and payment frames that need the user's session from the other site.

## 133: How do you test storage behavior across browsers?

Run the same tests in Chromium, Firefox and WebKit using Playwright. Test partitioned storage, third-party iframes, private browsing windows and quota errors. Clear storage between tests with a fresh browser context. Check the Safari seven-day rule with a manual test or a unit test that stubs the timer. Test service worker behavior with the browser's own tooling, since headless browsers can differ from real ones.

## 134: How do you keep IndexedDB data working when the schema changes in a service worker?

A service worker and an open page can use different versions of your code at the same time. If the service worker opens the database at a newer version than the page expects, the page's open connection blocks the upgrade. Coordinate upgrades: the page handles `versionchange` and closes, then reloads. Keep the old code paths working for one version so an old tab still functions.

## 135: How does storage affect the security of a PWA?

A progressive web app keeps data in the same storage types as a website, but it is installed and often used offline, so data can last longer. Protect stored data with origin isolation, CSP, `HttpOnly` cookies for sessions and encryption for sensitive records. Clear sensitive data on logout, and consider a device lock or re-authentication for highly sensitive apps. Do not assume data is safe because the device is trusted.

## 136: What is the cost of reading localStorage on every render in a React app?

Reading `localStorage` in a render function runs a synchronous read every time the component renders. The read is usually fast, but parsing JSON on every render adds up. Read once when the app starts, store the result in state or a store, and write to `localStorage` in an effect or event handler. Subscribe to the `storage` event for cross-tab updates instead of polling.

## 137: How do you design a storage layer that can be swapped or tested?

Hide storage behind an interface with methods such as `get`, `set`, `delete` and `list`. Provide one implementation for `localStorage`, one for IndexedDB and one in-memory version for tests. Make every method async, even for `localStorage`, so callers do not change when the backend changes. Keep serialization and versioning in the layer, not in the calling code.

```js
class KeyValueStore {
  constructor(backend) {
    this.backend = backend;
  }
  async get(key) {
    const raw = await this.backend.get(key);
    return raw === undefined ? null : JSON.parse(raw);
  }
  async set(key, value) {
    await this.backend.set(key, JSON.stringify(value));
  }
}
```

## 138: What is the difference between a persistent origin and a best-effort origin?

Best-effort storage can be cleared by the browser when disk space is low. Persistent storage is kept unless the user clears it, and the user can see it in the browser settings. Most origins are best-effort by default. Requesting persistence is a hint that the browser can refuse, so the app must still work when storage is cleared.

## 139: How do browsers handle storage quota across origins?

The browser computes a quota for each origin based on the free disk space and its own rules, and the total for all origins is shared. A large origin can push other origins out of the pool when space is tight. The quota is not fixed, so an app can see its quota shrink. Check `navigator.storage.estimate()` before large writes and handle the error when a write fails.

## 140: What does the Private Browsing mode mean for storage?

In private or incognito windows, browsers keep storage in memory or in a temporary profile, and they delete it when the window closes. Older Safari private modes had a zero quota for IndexedDB, which made writes fail. Your app should handle failure at startup and fall back to memory, and should not assume private data will be there on the next visit.

## 141: How do you migrate cookie-based sessions to a token-based design without breaking users?

Run both systems at once for a period. Accept the old cookie session and the new token, issue the new token on each login, and move clients over when they reload or refresh their token. Set a deadline and remove the old cookie path after most clients have migrated. Monitor the number of requests still using the old path, so you know when to switch it off.

## 142: What is the design for a refresh token stored in a cookie?

The access token is short-lived and sent in the `Authorization` header from memory. The refresh token is in an `HttpOnly`, `Secure` cookie with `SameSite=Strict` and a path limited to the refresh endpoint, such as `Path=/auth/refresh`. The server rotates the refresh token on each use and detects reuse of an old token, which signals theft. Revoke the whole token family when reuse is found.

## 143: How do you use the Storage Buckets API?

The Storage Buckets API lets an origin create named buckets with their own quota, durability and eviction settings. Chromium-based browsers support it, so check the current support tables before using it. Buckets help you keep critical data separate from caches that the browser may clear. Use it only when you need separate quotas, and keep a fallback for browsers without it.

## 144: How do you handle clock skew for expiry stored in the browser?

Do not trust the client's clock for security decisions. A user can change the system time, and devices drift. Store expiry as a timestamp for convenience, but have the server check the real expiry. For cache expiry in the browser, accept that a wrong clock only affects freshness, not safety, and keep a generous cleanup window.

## 145: Why can a service worker's cache and the page's IndexedDB disagree?

The service worker can serve an old cached response while the page reads newer data from IndexedDB, or the reverse. Versioned cache names and a version field in each stored record help you tell which copy is newer. Show a banner when the app detects that the cache version is older than the server's, and let the user refresh.

## 146: How do you debug storage problems in production?

Log storage errors with their `error.name`, not just the message, and include the browser, version and whether the user is in private mode. Track `navigator.storage.estimate()` and `persisted()` results. Use a `try` around the first access to `localStorage`, and record the outcome. Build a small diagnostic page that shows the state of each store and lets the user export it.

## 147: What is a good way to handle data that must not be lost when the user clears site data?

Keep a server copy as the source of truth and sync local data to it. Local storage is a cache of the server's data. Where the server cannot hold the data, such as a fully offline app, ask the user to export a backup and tell them clearly how to restore it. Requesting persistent storage helps but does not guarantee the data is kept.

## 148: How do you scope a cookie to one part of an app?

Set the `Path` attribute to the part of the app that needs the cookie, such as `Path=/billing`. Keep the cookie name specific, and avoid a `Domain` attribute unless subdomains need the cookie. Remember that `Path` is not a security boundary. A script on any page of the same origin can open an iframe for a different path, and that iframe can read `document.cookie` for cookies that are not `HttpOnly`. Use `HttpOnly` for anything sensitive.

## 149: Design question: how would you add a "remember me" login to a website?

Use a long-lived token stored as a cookie with `HttpOnly`, `Secure`, `SameSite=Lax` and a `__Host-` name. Store only a hash of the token on the server, with the user ID, creation time, last used time and a device label. Rotate the token on each use. Let the user list and revoke remembered devices. Keep the normal session short, and require a fresh login before sensitive actions such as changing a password.

## 150: Design question: how would you build a notes app that works offline and syncs across devices?

Use IndexedDB for notes and an outbox for pending changes, and a service worker with the Cache API for the app shell. Give each note a client-generated ID and a version number, and sync with a delta endpoint that returns changes since the last sync token. Resolve conflicts with a clear rule, and show the user when a merge is needed. Use `navigator.storage.persist()` and keep the server as the long-term copy. Test the flow offline, after a crash, after a logout and with two tabs open at once.
