# htmx Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 htmx questions and answers: 50 easy, 50 moderate and 50 advanced. The answers target htmx 2.x, which is still the default `latest` release on npm. htmx 4.0 came out in August 2026 and is opt-in, so the answers point out 4.x differences where they matter.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is htmx?](#1-what-is-htmx)
- [2: How do you add htmx to a page?](#2-how-do-you-add-htmx-to-a-page)
- [3: How is htmx different from a single page app framework like React?](#3-how-is-htmx-different-from-a-single-page-app-framework-like-react)
- [4: What does hx-get do?](#4-what-does-hx-get-do)
- [5: What does hx-target do?](#5-what-does-hx-target-do)
- [6: What does hx-swap do?](#6-what-does-hx-swap-do)
- [7: What is the difference between innerHTML and outerHTML swaps?](#7-what-is-the-difference-between-innerhtml-and-outerhtml-swaps)
- [8: What are the default triggers for elements?](#8-what-are-the-default-triggers-for-elements)
- [9: What do hx-post, hx-put, hx-patch and hx-delete do?](#9-what-do-hx-post-hx-put-hx-patch-and-hx-delete-do)
- [10: When should you use GET and when should you use POST with htmx?](#10-when-should-you-use-get-and-when-should-you-use-post-with-htmx)
- [11: What does hx-push-url do?](#11-what-does-hx-push-url-do)
- [12: What does hx-confirm do?](#12-what-does-hx-confirm-do)
- [13: What do hx-indicator and the htmx-request class do?](#13-what-do-hx-indicator-and-the-htmx-request-class-do)
- [14: What does hx-boost do?](#14-what-does-hx-boost-do)
- [15: What does hx-select do?](#15-what-does-hx-select-do)
- [16: What does hx-include do?](#16-what-does-hx-include-do)
- [17: What does hx-vals do?](#17-what-does-hx-vals-do)
- [18: What does hx-headers do?](#18-what-does-hx-headers-do)
- [19: What is an out-of-band swap?](#19-what-is-an-out-of-band-swap)
- [20: What does hx-trigger with load and every do?](#20-what-does-hx-trigger-with-load-and-every-do)
- [21: What does the revealed trigger do?](#21-what-does-the-revealed-trigger-do)
- [22: What does hx-disable do?](#22-what-does-hx-disable-do)
- [23: What does hx-swap="none" do?](#23-what-does-hx-swapnone-do)
- [24: How do you run JavaScript when an htmx request finishes?](#24-how-do-you-run-javascript-when-an-htmx-request-finishes)
- [25: What does htmx.ajax do?](#25-what-does-htmxajax-do)
- [26: How does the server know that a request came from htmx?](#26-how-does-the-server-know-that-a-request-came-from-htmx)
- [27: What request headers does htmx send?](#27-what-request-headers-does-htmx-send)
- [28: Which response headers does htmx understand?](#28-which-response-headers-does-htmx-understand)
- [29: What is the difference between HX-Redirect and HX-Location?](#29-what-is-the-difference-between-hx-redirect-and-hx-location)
- [30: What does the HX-Trigger response header do?](#30-what-does-the-hx-trigger-response-header-do)
- [31: How do you use hx-swap modifiers like swap and settle?](#31-how-do-you-use-hx-swap-modifiers-like-swap-and-settle)
- [32: What does the hx-params attribute do?](#32-what-does-the-hx-params-attribute-do)
- [33: What does hx-encoding do?](#33-what-does-hx-encoding-do)
- [34: What is an htmx extension?](#34-what-is-an-htmx-extension)
- [35: How do you use the htmx-ext-json-enc extension on the server?](#35-how-do-you-use-the-htmx-ext-json-enc-extension-on-the-server)
- [36: Which Express middleware do you need to read htmx form posts?](#36-which-express-middleware-do-you-need-to-read-htmx-form-posts)
- [37: What does htmx.process do?](#37-what-does-htmxprocess-do)
- [38: What is the htmx:load event?](#38-what-is-the-htmxload-event)
- [39: What does the once modifier do in hx-trigger?](#39-what-does-the-once-modifier-do-in-hx-trigger)
- [40: What does the changed modifier do?](#40-what-does-the-changed-modifier-do)
- [41: How do you debounce a search input with hx-trigger?](#41-how-do-you-debounce-a-search-input-with-hx-trigger)
- [42: What does the throttle modifier do?](#42-what-does-the-throttle-modifier-do)
- [43: What does the from modifier do in hx-trigger?](#43-what-does-the-from-modifier-do-in-hx-trigger)
- [44: Does a button with hx-post send the values of the fields around it?](#44-does-a-button-with-hx-post-send-the-values-of-the-fields-around-it)
- [45: What is the hx-sync attribute at a basic level?](#45-what-is-the-hx-sync-attribute-at-a-basic-level)
- [46: How do you disable a button while its request runs?](#46-how-do-you-disable-a-button-while-its-request-runs)
- [47: What does hx-target="this" mean?](#47-what-does-hx-targetthis-mean)
- [48: What does closest do in hx-target?](#48-what-does-closest-do-in-hx-target)
- [49: What does the htmx-swapping class do?](#49-what-does-the-htmx-swapping-class-do)
- [50: What is the difference between hx-on and hx-trigger?](#50-what-is-the-difference-between-hx-on-and-hx-trigger)

### Moderate Questions (51-100)

- [51: How do you return a validation error from a form without losing the user's input?](#51-how-do-you-return-a-validation-error-from-a-form-without-losing-the-users-input)
- [52: How does htmx 2 handle 4xx and 5xx responses by default?](#52-how-does-htmx-2-handle-4xx-and-5xx-responses-by-default)
- [53: How do you configure responseHandling in htmx 2?](#53-how-do-you-configure-responsehandling-in-htmx-2)
- [54: How do you show a message when a request fails?](#54-how-do-you-show-a-message-when-a-request-fails)
- [55: How do you use the HX-Trigger response header to update another part of the page?](#55-how-do-you-use-the-hx-trigger-response-header-to-update-another-part-of-the-page)
- [56: What is the difference between HX-Trigger, HX-Trigger-After-Swap and HX-Trigger-After-Settle?](#56-what-is-the-difference-between-hx-trigger-hx-trigger-after-swap-and-hx-trigger-after-settle)
- [57: What do HX-Retarget and HX-Reswap do?](#57-what-do-hx-retarget-and-hx-reswap-do)
- [58: What does the HX-Refresh response header do?](#58-what-does-the-hx-refresh-response-header-do)
- [59: How do you change the browser URL from the server?](#59-how-do-you-change-the-browser-url-from-the-server)
- [60: How do you use the hx-push-url attribute with a partial page update?](#60-how-do-you-use-the-hx-push-url-attribute-with-a-partial-page-update)
- [61: What does the hx-select-oob attribute do?](#61-what-does-the-hx-select-oob-attribute-do)
- [62: How do you choose the swap order when a response has out-of-band elements?](#62-how-do-you-choose-the-swap-order-when-a-response-has-out-of-band-elements)
- [63: How do you swap a single item into a list with out-of-band syntax?](#63-how-do-you-swap-a-single-item-into-a-list-with-out-of-band-syntax)
- [64: How do you remove an element with htmx?](#64-how-do-you-remove-an-element-with-htmx)
- [65: How does hx-preserve keep an element's state across swaps?](#65-how-does-hx-preserve-keep-an-elements-state-across-swaps)
- [66: How do you add CSS transitions between old and new content?](#66-how-do-you-add-css-transitions-between-old-and-new-content)
- [67: What does hx-history do and when do you turn it off?](#67-what-does-hx-history-do-and-when-do-you-turn-it-off)
- [68: How big is the htmx history cache by default?](#68-how-big-is-the-htmx-history-cache-by-default)
- [69: How do you add a CSRF token to every htmx request?](#69-how-do-you-add-a-csrf-token-to-every-htmx-request)
- [70: Why would you use the json-enc extension instead of a normal form post?](#70-why-would-you-use-the-json-enc-extension-instead-of-a-normal-form-post)
- [71: How do you connect to server sent events with htmx?](#71-how-do-you-connect-to-server-sent-events-with-htmx)
- [72: How do you connect to WebSockets with htmx?](#72-how-do-you-connect-to-websockets-with-htmx)
- [73: What does the htmx:beforeSwap event let you do?](#73-what-does-the-htmxbeforeswap-event-let-you-do)
- [74: How do you handle a file upload with progress?](#74-how-do-you-handle-a-file-upload-with-progress)
- [75: How do you reset a form after a successful submit?](#75-how-do-you-reset-a-form-after-a-successful-submit)
- [76: How do you build click-to-edit inline editing with htmx?](#76-how-do-you-build-click-to-edit-inline-editing-with-htmx)
- [77: How do you build a dependent dropdown?](#77-how-do-you-build-a-dependent-dropdown)
- [78: How do you open a modal that is loaded from the server?](#78-how-do-you-open-a-modal-that-is-loaded-from-the-server)
- [79: How do you implement infinite scroll using a cursor?](#79-how-do-you-implement-infinite-scroll-using-a-cursor)
- [80: How do you handle session expiry during an htmx request?](#80-how-do-you-handle-session-expiry-during-an-htmx-request)
- [81: How do you test htmx endpoints in Node.js?](#81-how-do-you-test-htmx-endpoints-in-nodejs)
- [82: How does htmx work with a Content Security Policy?](#82-how-does-htmx-work-with-a-content-security-policy)
- [83: What is htmx.config and how do you change a setting?](#83-what-is-htmxconfig-and-how-do-you-change-a-setting)
- [84: What does htmx.config.selfRequestsOnly do?](#84-what-does-htmxconfigselfrequestsonly-do)
- [85: How do you debug htmx at runtime?](#85-how-do-you-debug-htmx-at-runtime)
- [86: How do you structure partial templates in a Node.js app?](#86-how-do-you-structure-partial-templates-in-a-nodejs-app)
- [87: How do you fire an htmx trigger from JavaScript?](#87-how-do-you-fire-an-htmx-trigger-from-javascript)
- [88: What does a 204 No Content response do in htmx?](#88-what-does-a-204-no-content-response-do-in-htmx)
- [89: How do you show an indicator in a different place from the button?](#89-how-do-you-show-an-indicator-in-a-different-place-from-the-button)
- [90: How do you set a timeout for htmx requests?](#90-how-do-you-set-a-timeout-for-htmx-requests)
- [91: How do you keep the scroll position when a swap happens?](#91-how-do-you-keep-the-scroll-position-when-a-swap-happens)
- [92: How do you use the View Transitions API with htmx?](#92-how-do-you-use-the-view-transitions-api-with-htmx)
- [93: How do you build tabs with htmx?](#93-how-do-you-build-tabs-with-htmx)
- [94: How do you build a multi-step form with htmx?](#94-how-do-you-build-a-multi-step-form-with-htmx)
- [95: How do you show progress for a long background job with htmx?](#95-how-do-you-show-progress-for-a-long-background-job-with-htmx)
- [96: How do you keep a sorted and paged table in sync with the URL?](#96-how-do-you-keep-a-sorted-and-paged-table-in-sync-with-the-url)
- [97: How do you use a JavaScript library that binds to DOM nodes after an htmx swap?](#97-how-do-you-use-a-javascript-library-that-binds-to-dom-nodes-after-an-htmx-swap)
- [98: What is the difference between htmx:afterSwap and htmx:afterSettle?](#98-what-is-the-difference-between-htmxafterswap-and-htmxaftersettle)
- [99: How do you keep focus on an input when a list is re-rendered?](#99-how-do-you-keep-focus-on-an-input-when-a-list-is-re-rendered)
- [100: How do you cancel an in-flight htmx request?](#100-how-do-you-cancel-an-in-flight-htmx-request)

### Advanced Questions (101-150)

- [101: Walk through the htmx request lifecycle for one click.](#101-walk-through-the-htmx-request-lifecycle-for-one-click)
- [102: Why does htmx have swap and settle delays?](#102-why-does-htmx-have-swap-and-settle-delays)
- [103: What changes in htmx 4 at the HTTP layer?](#103-what-changes-in-htmx-4-at-the-http-layer)
- [104: How does htmx 4 change out-of-band swap order?](#104-how-does-htmx-4-change-out-of-band-swap-order)
- [105: How does the morph swap work?](#105-how-does-the-morph-swap-work)
- [106: How do you design event names for loose coupling between components?](#106-how-do-you-design-event-names-for-loose-coupling-between-components)
- [107: How do you keep concurrent requests from overwriting each other?](#107-how-do-you-keep-concurrent-requests-from-overwriting-each-other)
- [108: How do you prevent XSS in htmx applications?](#108-how-do-you-prevent-xss-in-htmx-applications)
- [109: How do you protect htmx endpoints against CSRF?](#109-how-do-you-protect-htmx-endpoints-against-csrf)
- [110: Why does the Vary header matter for htmx responses?](#110-why-does-the-vary-header-matter-for-htmx-responses)
- [111: How do you stop sensitive content from staying in the history cache?](#111-how-do-you-stop-sensitive-content-from-staying-in-the-history-cache)
- [112: How do you organize htmx routes in a large Express app?](#112-how-do-you-organize-htmx-routes-in-a-large-express-app)
- [113: How do you stream content into the page with htmx?](#113-how-do-you-stream-content-into-the-page-with-htmx)
- [114: What are the trade-offs of htmx compared with a single page app?](#114-what-are-the-trade-offs-of-htmx-compared-with-a-single-page-app)
- [115: How do you write a custom htmx extension?](#115-how-do-you-write-a-custom-htmx-extension)
- [116: How does responseHandling choose a rule for a status code?](#116-how-does-responsehandling-choose-a-rule-for-a-status-code)
- [117: How do you avoid memory leaks in long running htmx pages?](#117-how-do-you-avoid-memory-leaks-in-long-running-htmx-pages)
- [118: How do you handle network errors and timeouts in htmx?](#118-how-do-you-handle-network-errors-and-timeouts-in-htmx)
- [119: How do you make htmx updates accessible to screen reader users?](#119-how-do-you-make-htmx-updates-accessible-to-screen-reader-users)
- [120: How do you build optimistic UI with htmx?](#120-how-do-you-build-optimistic-ui-with-htmx)
- [121: How do you push real time updates to many browser tabs from one Node.js server?](#121-how-do-you-push-real-time-updates-to-many-browser-tabs-from-one-nodejs-server)
- [122: How do credentials and CORS work for htmx requests to another origin?](#122-how-do-credentials-and-cors-work-for-htmx-requests-to-another-origin)
- [123: How does browser HTTP caching affect htmx GET requests?](#123-how-does-browser-http-caching-affect-htmx-get-requests)
- [124: How do you make htmx pages fast on the server side?](#124-how-do-you-make-htmx-pages-fast-on-the-server-side)
- [125: How do you use htmx next to a React island on the same page?](#125-how-do-you-use-htmx-next-to-a-react-island-on-the-same-page)
- [126: How do you test htmx behavior in a real browser?](#126-how-do-you-test-htmx-behavior-in-a-real-browser)
- [127: How does one endpoint serve both HTML fragments and JSON?](#127-how-does-one-endpoint-serve-both-html-fragments-and-json)
- [128: How do you make htmx form submits safe to retry?](#128-how-do-you-make-htmx-form-submits-safe-to-retry)
- [129: How do redirects after a POST work with htmx?](#129-how-do-redirects-after-a-post-work-with-htmx)
- [130: How do you use hx-boost safely in a large site?](#130-how-do-you-use-hx-boost-safely-in-a-large-site)
- [131: How do you handle a 500 error page inside a target?](#131-how-do-you-handle-a-500-error-page-inside-a-target)
- [132: How would you build a live shared task list with htmx?](#132-how-would-you-build-a-live-shared-task-list-with-htmx)
- [133: How would you build a dashboard with independent widgets?](#133-how-would-you-build-a-dashboard-with-independent-widgets)
- [134: How do you log out and clear htmx state?](#134-how-do-you-log-out-and-clear-htmx-state)
- [135: What are the security risks of hx-vals and hx-headers with user input?](#135-what-are-the-security-risks-of-hx-vals-and-hx-headers-with-user-input)
- [136: What are the risks of using the js: prefix in hx-vals?](#136-what-are-the-risks-of-using-the-js-prefix-in-hx-vals)
- [137: When should you use hx-get on a link instead of a normal link with hx-boost?](#137-when-should-you-use-hx-get-on-a-link-instead-of-a-normal-link-with-hx-boost)
- [138: How do you run many SSE connections in Node.js?](#138-how-do-you-run-many-sse-connections-in-nodejs)
- [139: What is the high level plan for migrating a site from htmx 2 to htmx 4?](#139-what-is-the-high-level-plan-for-migrating-a-site-from-htmx-2-to-htmx-4)
- [140: How do event names change in htmx 4?](#140-how-do-event-names-change-in-htmx-4)
- [141: What does the attribute inheritance change in htmx 4 mean for your code?](#141-what-does-the-attribute-inheritance-change-in-htmx-4-mean-for-your-code)
- [142: How do you replace hx-select-oob in htmx 4?](#142-how-do-you-replace-hx-select-oob-in-htmx-4)
- [143: When is a morph swap a bad choice?](#143-when-is-a-morph-swap-a-bad-choice)
- [144: What does the consume modifier do?](#144-what-does-the-consume-modifier-do)
- [145: How do you design a consistent error handling strategy across an htmx app?](#145-how-do-you-design-a-consistent-error-handling-strategy-across-an-htmx-app)
- [146: How do you cache rendered fragments on the server?](#146-how-do-you-cache-rendered-fragments-on-the-server)
- [147: How do you decide which fragment to return for each state?](#147-how-do-you-decide-which-fragment-to-return-for-each-state)
- [148: What happens to script tags inside an htmx response?](#148-what-happens-to-script-tags-inside-an-htmx-response)
- [149: What happens when an out-of-band swap has a duplicate id?](#149-what-happens-when-an-out-of-band-swap-has-a-duplicate-id)
- [150: How would you decide if htmx fits a new project?](#150-how-would-you-decide-if-htmx-fits-a-new-project)

---

# Easy Questions (1-50)

## 1: What is htmx?

htmx is a small JavaScript library that lets any HTML element send an HTTP request and put the response somewhere on the page. You add attributes such as `hx-get` or `hx-post` to normal HTML. The server returns HTML fragments instead of JSON, so most of the rendering stays on the server. It is one way to build interactive pages without writing a lot of client-side JavaScript.

## 2: How do you add htmx to a page?

Load it with a script tag, or install it from npm and bundle it. Pin the version in production so a new release does not change your page.

```html
<script src="https://unpkg.com/htmx.org@2"></script>
```

```bash
npm install htmx.org
```

## 3: How is htmx different from a single page app framework like React?

A single page app usually fetches JSON, keeps a copy of the data in the browser, and renders the screen with JavaScript. htmx sends a request, gets back HTML, and swaps that HTML into the page. The browser keeps less state, and there is often no build step. Both approaches can work, and the choice depends on how much client-side logic the app needs.

## 4: What does hx-get do?

`hx-get` makes a GET request to the given URL when the element's trigger fires, which is a click for most elements. The response is then swapped into the page. In the example, clicking the button loads `/clock` into the `div`.

```html
<button hx-get="/clock" hx-target="#clock">Show time</button>
<div id="clock"></div>
```

## 5: What does hx-target do?

`hx-target` picks the element that receives the response. If you leave it out, the element that made the request is the target. It accepts a CSS selector, and it also accepts `this`, `closest`, `find`, `next` and `previous` for relative lookups.

```html
<form hx-post="/todos" hx-target="#todo-list">
  <input name="title" />
  <button>Add</button>
</form>
<ul id="todo-list"></ul>
```

## 6: What does hx-swap do?

`hx-swap` decides how the response is put into the target. The default is `innerHTML`, which replaces the target's children. Other values include `outerHTML`, `beforebegin`, `afterbegin`, `beforeend`, `afterend`, `delete` and `none`.

## 7: What is the difference between innerHTML and outerHTML swaps?

`innerHTML` keeps the target element and replaces only what is inside it. `outerHTML` replaces the target element itself, including its tag and attributes. Use `outerHTML` when the response is a complete new element, such as a row that has changed state.

```html
<tr id="row-5" hx-target="this" hx-swap="outerHTML">
  <td>Ticket 5</td>
  <td><button hx-post="/tickets/5/close">Close</button></td>
</tr>
```

## 8: What are the default triggers for elements?

If you do not set `hx-trigger`, htmx uses a default event for each element. Buttons and links use `click`. Forms use `submit`. Inputs, selects and textareas use `change`. Any other element uses `click`. Set `hx-trigger` when you need a different event, such as `keyup` or `load`.

## 9: What do hx-post, hx-put, hx-patch and hx-delete do?

They send the request with the matching HTTP method. `hx-post` creates data, `hx-put` replaces a resource, `hx-patch` changes part of a resource and `hx-delete` removes one. The request method is the only difference, so the element and target settings work the same way.

```html
<button hx-delete="/items/12" hx-target="closest li" hx-swap="outerHTML">
  Delete
</button>
```

## 10: When should you use GET and when should you use POST with htmx?

Use GET to read data. The parameters go in the query string, and GET requests should not change anything on the server. Use POST, PUT, PATCH or DELETE to change data. The form values or `hx-vals` are sent in the body. This matches how HTML forms and HTTP work without htmx.

## 11: What does hx-push-url do?

`hx-push-url` updates the browser address bar and adds a history entry after the request. With `"true"`, htmx uses the request URL. You can also give it a different URL. This lets a partial page update still have a working back button and a shareable link.

```html
<a hx-get="/products?page=2" hx-target="#list" hx-push-url="true">Next</a>
```

## 12: What does hx-confirm do?

`hx-confirm` shows a browser confirmation dialog before the request is sent. If the user cancels, the request is not sent. It is a simple way to guard a delete action without writing any JavaScript.

```html
<button hx-delete="/accounts/9" hx-confirm="Delete this account?">
  Delete account
</button>
```

## 13: What do hx-indicator and the htmx-request class do?

While a request is running, htmx adds the `htmx-request` class to the element that sent it. An element named by `hx-indicator` also gets this class, and the default CSS for `htmx-indicator` hides it until the request starts. You use this to show a spinner or a loading message.

```css
.htmx-indicator {
  opacity: 0;
  transition: opacity 200ms;
}
.htmx-request .htmx-indicator,
.htmx-request.htmx-indicator {
  opacity: 1;
}
```

## 14: What does hx-boost do?

`hx-boost` turns normal links and forms inside an element into AJAX requests. htmx swaps the page body and updates the URL. Without JavaScript, the links and forms still work as normal page loads, so it is a simple progressive enhancement.

```html
<body hx-boost="true">
  <a href="/about">About</a>
</body>
```

## 15: What does hx-select do?

`hx-select` takes a CSS selector and swaps in only the matching part of the response. This is useful when the server returns a full page but you only want one section of it. The rest of the response is ignored.

```html
<a hx-get="/reports" hx-select="#summary" hx-target="#summary">
  Reload summary
</a>
```

## 16: What does hx-include do?

`hx-include` adds the values of other elements to the request. The value is a CSS selector. It is useful for elements that are outside the form or are not form fields at all.

```html
<input id="search" name="q" />
<button hx-get="/results" hx-include="#search" hx-target="#results">
  Search
</button>
```

## 17: What does hx-vals do?

`hx-vals` adds extra values to the request as a JSON object. These values are sent in addition to the form or element values. Use it for fixed values such as an ID that is already known on the page.

```html
<button hx-post="/cart/items" hx-vals='{"productId": 42, "qty": 1}'>
  Add to cart
</button>
```

## 18: What does hx-headers do?

`hx-headers` adds custom request headers as a JSON object. Use it for a header that only one part of the page needs. For a header that every request needs, such as a CSRF token, a global `htmx:configRequest` listener is easier to maintain.

```html
<div hx-get="/feed" hx-headers='{"X-Client": "web-dashboard"}'></div>
```

## 19: What is an out-of-band swap?

An out-of-band swap updates an element somewhere else on the page, not the target of the request. The server adds an element with `hx-swap-oob="true"` and an `id` that already exists on the page. htmx finds the element by its `id` and swaps it in. This lets one response update a counter, a message and the main content at the same time.

```html
<!-- main response -->
<li>New item</li>
<span id="item-count" hx-swap-oob="true">12 items</span>
```

## 20: What does hx-trigger with load and every do?

`load` fires once when the element is added to the page. `every 2s` fires on a timer. Together they make simple polling and first-load data loading possible without any script.

```html
<div hx-get="/notifications" hx-trigger="load, every 30s"></div>
```

## 21: What does the revealed trigger do?

`revealed` fires when the element scrolls into the visible part of the page. It is a common way to build infinite scroll. The last item in a list loads the next page, and the new items replace the trigger element.

```html
<div hx-get="/posts?page=3" hx-trigger="revealed" hx-swap="outerHTML"></div>
```

## 22: What does hx-disable do?

`hx-disable` tells htmx to skip the element and everything inside it. htmx does not add attributes or listeners there. Use it on a part of the page that contains user content you do not want htmx to process, or that has its own JavaScript.

## 23: What does hx-swap="none" do?

`hx-swap="none"` tells htmx to make the request but not change the DOM. This is useful when the response only carries headers, such as `HX-Trigger`, that tell the page to do something else. It is also useful for a fire and forget request, like logging a click.

```html
<button hx-post="/analytics/click" hx-swap="none">Track</button>
```

## 24: How do you run JavaScript when an htmx request finishes?

Listen for the `htmx:afterRequest` event on the element or on the document. The event has `detail.successful` and `detail.xhr` fields, which tell you whether the request worked. You can also use inline handlers with `hx-on:htmx:after-request`.

```html
<form
  hx-post="/signup"
  hx-on:htmx:after-request="if (event.detail.successful) this.reset()"
></form>
```

## 25: What does htmx.ajax do?

`htmx.ajax` sends an htmx request from JavaScript. You pass the HTTP method, the URL and an options object that can include `target` and `swap`. It is useful when a click on something that is not an htmx element must load content.

```javascript
htmx.ajax("GET", "/sidebar", { target: "#sidebar", swap: "innerHTML" });
```

## 26: How does the server know that a request came from htmx?

htmx adds the `HX-Request` header with the value `true` to every request it makes. Your server can read it and return only the HTML fragment, or the full page for a normal browser load. This lets one route serve both cases.

```javascript
import express from "express";

const app = express();

app.get("/items", (req, res) => {
  const items = ["Apples", "Pears"];
  const list = `<ul>${items.map((i) => `<li>${i}</li>`).join("")}</ul>`;
  if (req.get("HX-Request") === "true") {
    return res.send(list);
  }
  res.send(`<!doctype html><html><body>${list}</body></html>`);
});
```

## 27: What request headers does htmx send?

htmx sends `HX-Request`, which is always `true`. It also sends `HX-Target` with the ID of the target element, `HX-Trigger` with the ID of the triggered element and `HX-Trigger-Name` with its name. `HX-Current-URL` holds the browser URL, and `HX-Boosted` is set for requests from `hx-boost`. The server can use these to choose what to return.

## 28: Which response headers does htmx understand?

The server can set headers that change what htmx does. `HX-Trigger` fires client events. `HX-Redirect` and `HX-Location` navigate the browser. `HX-Refresh` reloads the page. `HX-Push-Url` and `HX-Replace-Url` change the address bar. `HX-Retarget` and `HX-Reswap` change the target and swap style from the server side.

## 29: What is the difference between HX-Redirect and HX-Location?

`HX-Redirect` makes the browser do a full page navigation to the given URL. `HX-Location` makes htmx load the URL with an AJAX request and swap it into the page, so the page does not fully reload. `HX-Location` also accepts a JSON value with a target and swap option.

```javascript
app.post("/login", (req, res) => {
  // successful login
  res.set("HX-Redirect", "/dashboard");
  res.status(200).end();
});
```

## 30: What does the HX-Trigger response header do?

`HX-Trigger` makes htmx fire a custom event on the page after the response arrives. The header value can be an event name or a JSON object. JavaScript or other htmx elements can then listen for that event. It lets the server tell the page that data changed without sending the full data.

```javascript
app.post("/cart", (req, res) => {
  res.set("HX-Trigger", JSON.stringify({ cartUpdated: { count: 3 } }));
  res.send("<span>Added</span>");
});
```

## 31: How do you use hx-swap modifiers like swap and settle?

Add a modifier after the swap style with a colon. `swap:300ms` waits before the old content is removed. `settle:500ms` sets how long the new content stays in the settling state. `transition:true` uses the View Transitions API when the browser supports it. These help you animate changes.

```html
<div hx-get="/status" hx-swap="innerHTML swap:200ms settle:400ms"></div>
```

## 32: What does the hx-params attribute do?

`hx-params` filters which parameters are sent with the request. `*` sends all of them, which is the default. `none` sends no parameters. `not` followed by names removes specific ones. Use it to keep sensitive or unused fields out of a request.

```html
<form hx-post="/profile" hx-params="name, email">
  <input name="name" />
  <input name="email" />
  <input name="internalFlag" />
</form>
```

## 33: What does hx-encoding do?

`hx-encoding="multipart/form-data"` sends the form as a multipart request. You need it for file uploads. Without it, the file name is sent but the file contents are not.

```html
<form hx-post="/avatar" hx-encoding="multipart/form-data">
  <input type="file" name="avatar" />
  <button>Upload</button>
</form>
```

## 34: What is an htmx extension?

An extension adds behavior that is not in the core library. You load the extension script after htmx and turn it on with `hx-ext`. Examples include `sse` for server sent events, `ws` for WebSockets and `json-enc` for JSON request bodies. You can also write your own extension.

```html
<script src="https://unpkg.com/htmx-ext-json-enc@2"></script>
<form hx-post="/orders" hx-ext="json-enc">...</form>
```

## 35: How do you use the htmx-ext-json-enc extension on the server?

The extension sends the form as JSON with a `Content-Type` of `application/json`. The Express server must parse JSON bodies, so add `express.json()` before the route. Without it, `req.body` stays empty.

```javascript
app.use(express.json());

app.post("/orders", (req, res) => {
  const { product, qty } = req.body;
  res.send(`<p>Ordered ${qty} x ${product}</p>`);
});
```

## 36: Which Express middleware do you need to read htmx form posts?

A normal HTML form sends `application/x-www-form-urlencoded`, so use `express.urlencoded`. For multipart forms, use a library such as `multer`. For JSON, use `express.json`. Add the middleware that matches the encoding your form uses.

```javascript
app.use(express.urlencoded({ extended: false }));
```

## 37: What does htmx.process do?

`htmx.process` tells htmx to look at an element and its children and activate any htmx attributes it finds. Use it after you add HTML to the page with plain JavaScript, such as `innerHTML` or a third party library. Swaps done by htmx already call this for you.

```javascript
const box = document.querySelector("#dynamic");
box.innerHTML = '<button hx-get="/hello">Say hi</button>';
htmx.process(box);
```

## 38: What is the htmx:load event?

htmx fires `htmx:load` on each new element after it is added to the page, including after swaps. You can listen to it to set up third party widgets, such as a date picker, on new content. It is a good place to attach listeners that must run on every new element.

```javascript
document.body.addEventListener("htmx:load", (event) => {
  event.detail.elt.querySelectorAll(".date-input").forEach(initDatePicker);
});
```

## 39: What does the once modifier do in hx-trigger?

The `once` modifier makes the trigger fire only one time. After that, clicks or other events are ignored. You use it for a button that should only do its action once, such as a request to start a process.

```html
<button hx-post="/start" hx-trigger="click once">Start</button>
```

## 40: What does the changed modifier do?

The `changed` modifier only sends the request when the value has actually changed since the last request. You often combine it with `keyup` so that pressing a key that does not change the text does not send a request.

```html
<input name="q" hx-get="/search" hx-trigger="keyup changed" hx-target="#hits" />
```

## 41: How do you debounce a search input with hx-trigger?

Add the `delay` modifier to wait a fixed time after the last event. If the user types again during the wait, the timer resets, so only one request is sent. Combine it with `changed` so the request is skipped when the text is the same.

```html
<input
  name="q"
  type="search"
  hx-get="/search"
  hx-target="#results"
  hx-trigger="keyup changed delay:300ms"
/>
<div id="results"></div>
```

## 42: What does the throttle modifier do?

`throttle` sends at most one request in the given time window. Unlike `delay`, the first event sends right away and later events in the window are dropped. Use it for events that fire often, such as scrolling or resizing, where you want a steady rate.

```html
<div hx-get="/metrics" hx-trigger="resize throttle:1s from:window"></div>
```

## 43: What does the from modifier do in hx-trigger?

`from:` makes the element listen for an event on a different element. You give it a CSS selector or `document`, `window` or `body`. This lets a button in one part of the page refresh a list somewhere else.

```html
<div id="count" hx-get="/cart/count" hx-trigger="cartUpdated from:body"></div>
```

## 44: Does a button with hx-post send the values of the fields around it?

No. A button that is not inside a form sends only its own request parameters, not the values of nearby inputs. To send other fields, use `hx-include` to name them, or wrap them in a form. Forgetting this is a common reason the server gets empty parameters.

## 45: What is the hx-sync attribute at a basic level?

`hx-sync` controls how requests from the same element or form are queued when a new request starts while one is in flight. The default is to let them run in parallel. With `hx-sync="this:replace"` the newest request replaces the old one. It helps avoid out-of-order responses.

```html
<input
  name="q"
  hx-get="/search"
  hx-trigger="keyup changed"
  hx-sync="this:replace"
  hx-target="#results"
/>
```

## 46: How do you disable a button while its request runs?

Use `hx-disabled-elt` with a selector for the elements to disable. htmx sets the `disabled` attribute during the request and removes it afterwards. This prevents double submits without custom JavaScript.

```html
<button hx-post="/checkout" hx-disabled-elt="this">Pay now</button>
```

## 47: What does hx-target="this" mean?

`this` points to the element with the `hx-target` attribute itself. Use it with `hx-swap="outerHTML"` when the element is replaced by the response, such as a row that becomes a read only row after editing.

## 48: What does closest do in hx-target?

`closest` finds the nearest ancestor that matches a selector, and the response goes there. It is handy for a delete button inside a list item, because you can target the `li` without knowing its ID.

```html
<li>
  Milk
  <button hx-delete="/items/3" hx-target="closest li" hx-swap="outerHTML">
    Remove
  </button>
</li>
```

## 49: What does the htmx-swapping class do?

htmx adds the `htmx-swapping` class to the old content just before it is removed. Then it adds `htmx-added` to new elements and `htmx-settling` during the settle time. You use these classes in CSS to fade old content out and new content in.

```css
.htmx-swapping {
  opacity: 0;
  transition: opacity 200ms ease-out;
}
.htmx-added {
  opacity: 0;
}
```

## 50: What is the difference between hx-on and hx-trigger?

`hx-trigger` decides which event sends the htmx request. `hx-on` runs a small piece of code when an event happens, without sending a request. For example, `hx-on:click` can hide a menu while `hx-trigger` on the same element sends the request. Use `hx-on` for simple handlers that do not need a separate JavaScript file.

```html
<button
  hx-get="/menu"
  hx-on:click="document.querySelector('#toast').hidden = true"
>
  Open menu
</button>
```

# Moderate Questions (51-100)

## 51: How do you return a validation error from a form without losing the user's input?

Re-render the form on the server with the values the user typed and the error messages next to the fields. Send it back with a 422 status. htmx 2 does not swap 4xx or 5xx responses by default, so you must configure it (see the next question). The server should always return the whole form so the input values are kept.

```javascript
app.post("/signup", express.urlencoded({ extended: false }), (req, res) => {
  const { email = "" } = req.body;
  if (!email.includes("@")) {
    return res.status(422).send(`
      <form hx-post="/signup" hx-target="this" hx-swap="outerHTML">
        <input name="email" value="${escapeHtml(email)}" />
        <p class="error">Enter a valid email.</p>
        <button>Sign up</button>
      </form>`);
  }
  res.send("<p>Thanks for signing up.</p>");
});
```

## 52: How does htmx 2 handle 4xx and 5xx responses by default?

By default htmx does not swap the content of 4xx and 5xx responses. It fires `htmx:responseError` instead, so the page keeps its old content. Successful 2xx responses and most 3xx responses are swapped as normal. You can change this for particular status codes with `htmx.config.responseHandling`.

## 53: How do you configure responseHandling in htmx 2?

`htmx.config.responseHandling` is an array of rules. Each rule has a `code` pattern, and it says whether to swap, and whether to treat the response as an error. The first matching rule wins. This lets you swap a 422 form response while still treating a 500 as an error.

```javascript
htmx.config.responseHandling = [
  { code: "204", swap: false },
  { code: "[23]..", swap: true },
  { code: "422", swap: true, error: false },
  { code: "[45]..", swap: false, error: true },
];
```

## 54: How do you show a message when a request fails?

Listen for `htmx:responseError` and `htmx:sendError` on the document. The first event means the server returned an error status. The second means the request never reached the server, such as a network failure. Show a toast or banner in both handlers.

```javascript
document.body.addEventListener("htmx:responseError", (event) => {
  const status = event.detail.xhr.status;
  showToast(`Request failed with status ${status}`);
});

document.body.addEventListener("htmx:sendError", () => {
  showToast("Network problem. Please try again.");
});
```

## 55: How do you use the HX-Trigger response header to update another part of the page?

Send `HX-Trigger` with the name of an event, or a JSON object with event details. Another element listens for that event with `hx-trigger` using the `from:` or the event name. The response can update the main content, and the event refreshes a counter elsewhere, without the server returning both.

```javascript
app.post("/favorites/:id", (req, res) => {
  res.set("HX-Trigger", "favoritesChanged");
  res.send("<button disabled>Saved</button>");
});
```

```html
<span hx-get="/favorites/count" hx-trigger="favoritesChanged from:body">0</span>
```

## 56: What is the difference between HX-Trigger, HX-Trigger-After-Swap and HX-Trigger-After-Settle?

`HX-Trigger` fires the event as soon as the response is received. `HX-Trigger-After-Swap` fires after the new content is placed in the DOM. `HX-Trigger-After-Settle` fires after the settle delay, when CSS transitions have finished. Use the later ones when a listener needs the new elements to exist. htmx 4 removes the two after-headers, so use `HX-Trigger` or a JavaScript event listener there.

## 57: What do HX-Retarget and HX-Reswap do?

`HX-Retarget` sets a new target selector, and `HX-Reswap` sets a new swap style. The server uses them when the element that made the request does not know where the result belongs. For example, a form that normally fills a panel can send an error into a different element by setting `HX-Retarget`.

```javascript
app.post("/checkout", (req, res) => {
  res.set("HX-Retarget", "#global-error");
  res.set("HX-Reswap", "innerHTML");
  res.status(200).send("<p>Card declined</p>");
});
```

## 58: What does the HX-Refresh response header do?

`HX-Refresh: true` makes htmx reload the whole page after the response. It is a blunt tool, and it is useful after a change that touches many parts of the page, such as a language switch. Prefer targeted swaps when you can, because a full reload loses scroll position and client state.

## 59: How do you change the browser URL from the server?

Send `HX-Push-Url` with the new URL, or `HX-Replace-Url` to change the URL without adding a history entry. This is useful when the server decides the final URL, for example after it normalizes a search query or redirects a filter.

```javascript
app.get("/search", (req, res) => {
  const q = (req.query.q || "").trim().toLowerCase();
  res.set("HX-Replace-Url", `/search?q=${encodeURIComponent(q)}`);
  res.send("<p>Results</p>");
});
```

## 60: How do you use the hx-push-url attribute with a partial page update?

Set `hx-push-url="true"` to push the request URL, or give it an explicit URL. When the user presses back, htmx restores the previous page content from its history cache, or requests the URL again if it is not cached. The server should return a full page for a request with no `HX-Request` header, so a page reload from the address bar still works.

## 61: What does the hx-select-oob attribute do?

`hx-select-oob` takes a list of selectors and swaps matching elements from the response out-of-band, into the page elements with the same `id`. It lets you pull a message or a counter out of a larger response without writing an out-of-band element on the server. htmx 4 replaces it with `<htmx-action>` elements or standard out-of-band swaps.

## 62: How do you choose the swap order when a response has out-of-band elements?

In htmx 2 the out-of-band elements are swapped before the main content. This matters when the main content depends on something the out-of-band swap sets up. If your code needs an exact order, put the dependent work in an event listener such as `htmx:afterSettle` so it does not depend on the swap order.

## 63: How do you swap a single item into a list with out-of-band syntax?

Return the new list item for the target, plus an out-of-band element that appends to the list or updates a count. Use `hx-swap-oob="beforeend:#todo-list"` to add an element into a container from an out-of-band response. The main response can then be empty or just a confirmation.

```javascript
app.post("/todos", express.urlencoded({ extended: false }), (req, res) => {
  const title = escapeHtml(req.body.title);
  res.send(`
    <p>Added</p>
    <li hx-swap-oob="beforeend:#todo-list">${title}</li>
  `);
});
```

## 64: How do you remove an element with htmx?

Return an empty response and use `hx-swap="outerHTML"` on the element to be removed. The empty response replaces the element with nothing. Alternatively, use `hx-swap="delete"` on the element, which removes it without reading the response body. Add `hx-confirm` if deleting is destructive.

```html
<li hx-target="this" hx-swap="outerHTML swap:300ms">
  Old note
  <button hx-delete="/notes/7">Delete</button>
</li>
```

## 65: How does hx-preserve keep an element's state across swaps?

`hx-preserve` keeps an element that has an `id` unchanged while its parent is swapped. The element is moved into the new content instead of being recreated. Use it for a video player, a canvas or an input with focus that must not reset during a swap.

```html
<video id="player" hx-preserve="true" src="/clip.mp4"></video>
```

## 66: How do you add CSS transitions between old and new content?

Use the `htmx-swapping`, `htmx-added` and `htmx-settling` classes, along with a `swap` or `settle` delay. The old element fades out during `swap`, and the new element fades in during `settle`. Keep the delays short so the page does not feel slow.

```css
.fade-out {
  transition: opacity 200ms;
}
.htmx-swapping {
  opacity: 0;
}
.htmx-added {
  opacity: 0;
}
.htmx-settling .fade-out {
  opacity: 1;
}
```

## 67: What does hx-history do and when do you turn it off?

`hx-history` controls whether htmx saves a snapshot of the page into its history cache. The snapshot is stored in `localStorage`, so a page that shows private data can be copied there. Set `hx-history="false"` on that element to keep its content out of the cache. The back button will then refetch the page instead of restoring it.

```html
<section hx-history="false">
  <p>Account balance: 1,204.50</p>
</section>
```

## 68: How big is the htmx history cache by default?

The default is controlled by `htmx.config.historyCacheSize`, which is 10 in htmx 2. htmx keeps that many recent page snapshots in `localStorage`. You can lower it to reduce storage use, or set it to 0 to disable snapshots, though back navigation will then reload more pages.

## 69: How do you add a CSRF token to every htmx request?

Listen for `htmx:configRequest` and add the token to the request headers. This runs before each request, so you do not need to change each element. The token is read from a meta tag that the server renders in the layout.

```javascript
document.body.addEventListener("htmx:configRequest", (event) => {
  const token = document.querySelector('meta[name="csrf-token"]').content;
  event.detail.headers["X-CSRF-Token"] = token;
});
```

## 70: Why would you use the json-enc extension instead of a normal form post?

With `hx-ext="json-enc"`, the form values are sent as a JSON body with a JSON content type, instead of URL encoded form data. This suits an API style server that already reads JSON, and it keeps the same form markup. Most of the time a plain form post is simpler, so only add the extension when the server or another client needs JSON.

## 71: How do you connect to server sent events with htmx?

Load the SSE extension, then set `hx-ext="sse"` on a container with `sse-connect` for the stream URL. Elements inside use `sse-swap` with an event name to replace their content when that event arrives. The server writes events with `text/event-stream`.

```html
<script src="https://unpkg.com/htmx-ext-sse@2"></script>
<div hx-ext="sse" sse-connect="/events">
  <p sse-swap="priceUpdate">Loading price</p>
</div>
```

```javascript
app.get("/events", (req, res) => {
  res.set({
    "Content-Type": "text/event-stream",
    "Cache-Control": "no-cache",
    Connection: "keep-alive",
  });
  res.flushHeaders();
  const timer = setInterval(() => {
    res.write(
      `event: priceUpdate\ndata: <span>${(Math.random() * 100).toFixed(2)}</span>\n\n`,
    );
  }, 2000);
  req.on("close", () => clearInterval(timer));
});
```

## 72: How do you connect to WebSockets with htmx?

Load the WebSocket extension, set `hx-ext="ws"` and `ws-connect` to the socket URL. A form with `ws-send` sends its values over the socket, and elements with `ws-connect` swap in messages the server sends. This suits chat or live collaboration pages.

```html
<script src="https://unpkg.com/htmx-ext-ws@2"></script>
<div hx-ext="ws" ws-connect="/chat">
  <div id="messages"></div>
  <form ws-send>
    <input name="message" />
  </form>
</div>
```

## 73: What does the htmx:beforeSwap event let you do?

`htmx:beforeSwap` fires before the response is put into the DOM. Its `detail` has the `xhr`, the `target`, and flags such as `shouldSwap` and `isError`. You can set `event.detail.shouldSwap` to `false` to skip the swap, or change `event.detail.target` to put the content somewhere else.

```javascript
document.body.addEventListener("htmx:beforeSwap", (event) => {
  if (event.detail.xhr.status === 401) {
    event.detail.shouldSwap = false;
    window.location.href = "/login";
  }
});
```

## 74: How do you handle a file upload with progress?

htmx does not show upload progress itself. Use `hx-encoding="multipart/form-data"` for the request, and use the `htmx:xhr:progress` event to read progress from the XHR object. Update a `progress` element from that event. Test with large files so you see the events firing.

## 75: How do you reset a form after a successful submit?

Listen to `htmx:afterRequest` on the form and check `event.detail.successful`. If the request worked, call `reset()` on the form element. This keeps the form simple, and the server still returns a fragment that shows the result.

```html
<form
  hx-post="/comments"
  hx-target="#comments"
  hx-swap="beforeend"
  hx-on:htmx:after-request="if (event.detail.successful) this.reset()"
>
  <textarea name="body"></textarea>
  <button>Post</button>
</form>
```

## 76: How do you build click-to-edit inline editing with htmx?

Show a read-only view with a button that does `hx-get` to an edit form. The edit form replaces the view with `outerHTML`. The form has a save button that does `hx-put`, and the server returns the read-only view again. Only the one element changes, and the server decides each state.

```html
<div id="name" hx-target="this" hx-swap="outerHTML">
  <p>Ada Lovelace</p>
  <button hx-get="/people/1/edit">Edit</button>
</div>
```

```javascript
app.get("/people/:id/edit", (req, res) => {
  res.send(`
    <form id="name" hx-put="/people/${req.params.id}" hx-target="this" hx-swap="outerHTML">
      <input name="name" value="Ada Lovelace" />
      <button>Save</button>
    </form>`);
});
```

## 77: How do you build a dependent dropdown?

Put a `select` with `hx-get` and `hx-trigger="change"` on the first field. The server returns the `option` list for the second field, and the second field's container is the target. The server filters by the selected value, so the browser sends only the first value.

```html
<select name="country" hx-get="/cities" hx-target="#city" hx-trigger="change">
  <option value="fr">France</option>
  <option value="de">Germany</option>
</select>
<select id="city" name="city"></select>
```

## 78: How do you open a modal that is loaded from the server?

Use a button with `hx-get` that targets a container at the end of the body. The response contains the modal markup, and the close button removes it with `hx-swap="delete"` or an empty swap. Keeping the modal on the server means its markup and validation stay in one place.

```html
<button hx-get="/modals/invite" hx-target="body" hx-swap="beforeend">
  Invite
</button>
```

## 79: How do you implement infinite scroll using a cursor?

Add a sentinel element at the end of the list with `hx-trigger="revealed"`. The server returns the next batch of items plus a new sentinel that points to the next cursor. When there are no more items, the server returns no sentinel. Using a cursor keeps the page stable when new rows are inserted.

```javascript
app.get("/feed", (req, res) => {
  const after = Number(req.query.after || 0);
  const rows = getPosts({ after, limit: 20 });
  const items = rows.map((p) => `<li>${escapeHtml(p.title)}</li>`).join("");
  const next = rows.length ? rows[rows.length - 1].id : null;
  const sentinel = next
    ? `<div hx-get="/feed?after=${next}" hx-trigger="revealed" hx-swap="outerHTML"></div>`
    : "";
  res.send(items + sentinel);
});
```

## 80: How do you handle session expiry during an htmx request?

When the session ends, the server returns a 401 status. Handle it on the client, usually in `htmx:beforeSwap`, by sending the user to the login page. On the server, you can also send an `HX-Redirect` header so htmx navigates the full page, which avoids swapping the login page into a small target.

```javascript
app.use((req, res, next) => {
  if (!req.session?.userId && req.get("HX-Request") === "true") {
    res.set("HX-Redirect", "/login");
    return res.status(401).end();
  }
  next();
});
```

## 81: How do you test htmx endpoints in Node.js?

Test the server with plain HTTP calls and check both modes. Send a request with the `HX-Request` header and assert that you get the fragment. Send it without the header and assert that you get the full page. Browser tests with Playwright cover the swap behavior, and server tests cover the response format.

```javascript
import { test } from "node:test";
import assert from "node:assert/strict";

test("fragment response has no html shell", async () => {
  const res = await fetch("http://localhost:3000/items", {
    headers: { "HX-Request": "true" },
  });
  const body = await res.text();
  assert.ok(!body.includes("<html"));
});
```

## 82: How does htmx work with a Content Security Policy?

htmx itself works under a strict CSP, but some features need care. The default indicator styles are added inline, so set `htmx.config.includeIndicatorStyles` to `false` and add your own CSS. Inline handlers in `hx-on` need `unsafe-inline` or a nonce. Setting `htmx.config.allowEval` to `false` turns off features that evaluate strings as code.

```javascript
htmx.config.includeIndicatorStyles = false;
htmx.config.allowEval = false;
```

## 83: What is htmx.config and how do you change a setting?

`htmx.config` is an object with settings such as `defaultSwapStyle`, `historyCacheSize`, `timeout` and `responseHandling`. You change one by setting a property before htmx starts requests. Put the configuration in a script that runs before the page uses htmx, or set it in a `meta name="htmx-config"` tag in the head.

```html
<meta
  name="htmx-config"
  content='{"defaultSwapStyle": "outerHTML", "timeout": 10000}'
/>
```

## 84: What does htmx.config.selfRequestsOnly do?

When `selfRequestsOnly` is `true`, htmx only sends requests to the same origin as the page. Requests to other domains are blocked. In htmx 2 the default is `true`. Set it to `false` only when you need htmx to call another origin, and then also set up CORS on that server.

## 85: How do you debug htmx at runtime?

Call `htmx.logAll()` in the console to log every htmx event with its details. It is a quick way to see which element fired, which target was used and what the response looked like. Turn it off with `htmx.logNone()` once you have the answer, since the logs are noisy.

```javascript
htmx.logAll();
```

## 86: How do you structure partial templates in a Node.js app?

Keep one template function for each fragment, such as a list item or a row, and reuse it in full page and fragment routes. The full page composes the same fragments, so both responses match. This avoids copies of the same markup in different files.

```javascript
// views/todo.js
export const todoItem = (todo) => `
  <li id="todo-${todo.id}">
    ${escapeHtml(todo.title)}
    <button hx-delete="/todos/${todo.id}" hx-target="closest li" hx-swap="outerHTML">
      Delete
    </button>
  </li>`;
```

## 87: How do you fire an htmx trigger from JavaScript?

Call `htmx.trigger(element, 'eventName')`. The element fires the event, and any element with `hx-trigger` for that event starts its request. It is the client side version of `HX-Trigger`, and it is useful after a non-htmx script changes the data.

```javascript
document.querySelector("#save-btn").addEventListener("click", () => {
  saveLocally();
  htmx.trigger(document.body, "localDataChanged");
});
```

## 88: What does a 204 No Content response do in htmx?

htmx does not swap the content for a 204 response by default, so the target stays the same. This is useful when the action only needs to succeed, such as a like button. You can still use headers like `HX-Trigger` on a 204 response to update other parts of the page.

```javascript
app.post("/likes/:id", (req, res) => {
  res.set("HX-Trigger", "likesChanged");
  res.status(204).end();
});
```

## 89: How do you show an indicator in a different place from the button?

Set `hx-indicator` on the element to a selector for the spinner. The spinner gets the `htmx-request` class while the request runs, so the default `htmx-indicator` CSS shows it. Use this when the spinner is in a status bar, not beside the button.

```html
<button hx-get="/report" hx-target="#report" hx-indicator="#spinner">
  Run report
</button>
<span id="spinner" class="htmx-indicator">Loading...</span>
```

## 90: How do you set a timeout for htmx requests?

Set `htmx.config.timeout` to the number of milliseconds. The default is 0, which means no timeout. When the time passes, htmx aborts the request and fires `htmx:timeout`. Listen to that event to tell the user what happened.

```javascript
htmx.config.timeout = 8000;
document.body.addEventListener("htmx:timeout", () => {
  showToast("The server took too long to respond.");
});
```

## 91: How do you keep the scroll position when a swap happens?

Use the `scroll` or `show` modifier in `hx-swap`. `scroll:top` scrolls the target element to the top after the swap, and `show:top` scrolls the window or target into view. Use them for a new page of results, so the user sees the top of the new content, and skip them for small inline updates.

```html
<div id="results" hx-get="/results?page=2" hx-swap="innerHTML show:top"></div>
```

## 92: How do you use the View Transitions API with htmx?

Add `transition:true` to `hx-swap`, or set `htmx.config.globalViewTransitions` to `true` for every swap. The browser animates between the old and new DOM when it supports the API. Browsers that do not support it swap as normal, so the feature is optional.

```html
<main
  hx-get="/page/2"
  hx-target="this"
  hx-swap="innerHTML transition:true"
></main>
```

## 93: How do you build tabs with htmx?

Each tab button uses `hx-get` for its panel, targets one shared panel element and sets `hx-push-url` if each tab should be a URL. The server returns the panel content for that tab. Use `aria-selected` on the buttons and update it with a small script, because htmx does not manage ARIA state for you.

```html
<nav role="tablist">
  <button
    role="tab"
    hx-get="/account/profile"
    hx-target="#panel"
    hx-push-url="true"
  >
    Profile
  </button>
  <button
    role="tab"
    hx-get="/account/billing"
    hx-target="#panel"
    hx-push-url="true"
  >
    Billing
  </button>
</nav>
<section id="panel"></section>
```

## 94: How do you build a multi-step form with htmx?

Keep the current step on the server. Each step is a form that posts to `/checkout/step/:n`, and the response is the next step's form in the same container. The server checks the data for the step, so the browser never has to hold the full state. Use `hx-push-url` so each step has a URL that can be reloaded.

## 95: How do you show progress for a long background job with htmx?

Return a 202 response with a status element that polls. The status element has `hx-get` and `hx-trigger="every 2s"`. When the job finishes, the server returns a status without the polling attributes, so the polling stops. This keeps the request short and avoids a long open connection.

```javascript
app.get("/jobs/:id", (req, res) => {
  const job = getJob(req.params.id);
  if (job.done) {
    return res.send(`<p>Report ready: <a href="${job.url}">Download</a></p>`);
  }
  res.send(`<p hx-get="/jobs/${job.id}" hx-trigger="every 2s" hx-swap="outerHTML">
    Working ${job.percent}%</p>`);
});
```

## 96: How do you keep a sorted and paged table in sync with the URL?

Put the sort column, direction and page in the query string. Each header link uses `hx-get` with the full query, `hx-push-url="true"` and targets the table body. On the server, read the parameters from `req.query` and return the table rows. The URL then works for sharing and for the back button.

## 97: How do you use a JavaScript library that binds to DOM nodes after an htmx swap?

htmx replaces DOM nodes, so listeners attached once at page load are lost. After each swap, listen for `htmx:afterSettle` and re-initialize the library on the new content. Many libraries offer an init function for a single element, which you call on `event.detail.elt`.

```javascript
document.body.addEventListener("htmx:afterSettle", (event) => {
  event.detail.elt.querySelectorAll("[data-tooltip]").forEach((el) => {
    initTooltip(el);
  });
});
```

## 98: What is the difference between htmx:afterSwap and htmx:afterSettle?

`htmx:afterSwap` fires right after the new content is placed in the DOM. `htmx:afterSettle` fires after the settle delay, when any CSS transition has finished and the new elements are in their final state. Use `afterSettle` when your code measures the layout, and use `afterSwap` for simple DOM setup.

## 99: How do you keep focus on an input when a list is re-rendered?

Swapping the element with `innerHTML` or `outerHTML` removes focus from the input. Use the idiomorph morph swap, which updates the DOM in place and keeps the focused element. Otherwise, store the focused element's id before the swap and focus it again in `htmx:afterSettle`.

```javascript
document.body.addEventListener("htmx:beforeSwap", (event) => {
  event.detail.focusedId = document.activeElement?.id;
});
document.body.addEventListener("htmx:afterSettle", (event) => {
  const id = event.detail.focusedId;
  if (id) document.getElementById(id)?.focus();
});
```

## 100: How do you cancel an in-flight htmx request?

Trigger the `htmx:abort` event on the element that made the request. htmx aborts the XHR for that element. This is useful for a search box that should drop the last request when the user keeps typing, or a cancel button on a long report. `hx-sync="this:replace"` is an alternative when you only need the latest request to win.

```javascript
document.querySelector("#cancel").addEventListener("click", () => {
  htmx.trigger(document.querySelector("#report-btn"), "htmx:abort");
});
```

# Advanced Questions (101-150)

## 101: Walk through the htmx request lifecycle for one click.

htmx first checks the trigger and any `hx-confirm`, then fires `htmx:configRequest` so you can change headers or parameters. It sends the request with an XHR object and adds the `htmx-request` class. When the response arrives, it fires `htmx:beforeSwap`, performs the swap, waits for the swap delay, runs the settle step, and fires `htmx:afterSettle`. Each step has an event, so you can hook in at any point.

## 102: Why does htmx have swap and settle delays?

The delays give the browser a chance to run CSS transitions. Old content is removed after the swap delay, which lets it fade out. New content is marked as settling during the settle delay, which lets it fade in. The default settle delay is 20 milliseconds, and `htmx.config.defaultSettleDelay` changes it globally. Delays add latency, so use only as much as the animation needs.

## 103: What changes in htmx 4 at the HTTP layer?

htmx 4 uses the `fetch()` API instead of `XMLHttpRequest`. htmx 2 uses XHR objects that you can read in events through `detail.xhr`, so code that depends on XHR fields needs changes in htmx 4. Check the migration guide for the new shape of event details before you upgrade.

## 104: How does htmx 4 change out-of-band swap order?

In htmx 2, out-of-band elements are swapped before the main content. In htmx 4 the main content is swapped first, then the out-of-band elements are swapped in document order. Code that assumed the old order can break, so make each swap independent, or move dependent work into an event listener.

## 105: How does the morph swap work?

A morph swap compares the old DOM tree with the new one and changes only the nodes that differ. In htmx 2 you use the idiomorph extension with `hx-ext="morph"` and `hx-swap="morph"`. htmx 4 has morph built in. Because existing nodes are kept, focus, scroll position and element state survive the update. The cost is more work for the browser on large trees.

## 106: How do you design event names for loose coupling between components?

Name events after what happened, such as `orderPlaced` or `cartUpdated`, and not after the component that should react. The sender does not need to know who listens. Keep the event payload small, and include an ID so the listener can fetch what it needs. Document the event names in one place, because they become an API between parts of the page.

## 107: How do you keep concurrent requests from overwriting each other?

Use `hx-sync` with a strategy. `drop` ignores new requests while one is running. `abort` cancels the running request. `replace` cancels the running request and keeps the new one. `queue` runs requests one after another, with `queue:last` keeping only the newest queued request. Pick the strategy that matches what the user expects from the control.

## 108: How do you prevent XSS in htmx applications?

htmx inserts whatever HTML the server returns, so the server must escape all user data before it builds a fragment. Use a template engine with auto escaping, or escape values yourself. Do not put untrusted text into `hx-vals` or `hx-headers` JSON without escaping, and use a CSP to limit inline script. htmx does not sanitize responses.

```javascript
export function escapeHtml(value) {
  return String(value)
    .replaceAll("&", "&amp;")
    .replaceAll("<", "&lt;")
    .replaceAll(">", "&gt;")
    .replaceAll('"', "&quot;")
    .replaceAll("'", "&#39;");
}
```

## 109: How do you protect htmx endpoints against CSRF?

Use a CSRF token for state changing requests, and send it with `htmx:configRequest`. Set cookies with `SameSite=Lax` or `Strict` to reduce cross site sends. You can also check the `Sec-Fetch-Site` and `Origin` headers on unsafe methods. Never allow state changes with GET, because htmx links and boosted links can be followed by any page.

## 110: Why does the Vary header matter for htmx responses?

The same URL returns different HTML for htmx requests and for normal page loads. A shared cache could serve the fragment to a full page request, or the reverse. Send `Vary: HX-Request` on those responses so caches store the two versions separately.

```javascript
app.get("/items", (req, res) => {
  res.vary("HX-Request");
  // respond with the fragment or the full page
  res.send("...");
});
```

## 111: How do you stop sensitive content from staying in the history cache?

htmx stores page snapshots in `localStorage` for the back button. Mark sensitive regions with `hx-history="false"`, and set `Cache-Control: no-store` on responses with private data. On logout, clear the history entries from `localStorage` in the same flow, so a shared computer cannot show the last user's pages.

## 112: How do you organize htmx routes in a large Express app?

Group routes by feature, and give each feature a fragment route and a full page route that share the same view functions. Put the shared fragments in one folder, and keep the layout in a single file. A small helper can pick the fragment or the full page based on `HX-Request`, which keeps each route short.

## 113: How do you stream content into the page with htmx?

A normal htmx request swaps once, after the full response arrives, so a streamed response does not update the page part by part. For incremental updates, use server sent events with the SSE extension, and send one event for each chunk. Use an out-of-band swap inside each event to append the chunk to the right container.

## 114: What are the trade-offs of htmx compared with a single page app?

htmx keeps state on the server, so each action needs a round trip and a fragment, but the client has less code to keep in sync. Rendering stays in one language, and pages still work without JavaScript when you use forms. A rich editor, offline use or heavy client side calculations are harder in htmx, so a SPA or a hybrid can be a better fit.

## 115: How do you write a custom htmx extension?

Call `htmx.defineExtension` with a name and an object. Use `onEvent` to react to htmx events, and `transformResponse` to change the response text before it is swapped. Your extension is turned on with `hx-ext` on an element, and it applies to that element and its children.

```javascript
htmx.defineExtension("uppercase-headings", {
  transformResponse(text, xhr, elt) {
    if (!elt.hasAttribute("data-uppercase")) return text;
    return text.replace(
      /<h2>(.*?)<\/h2>/g,
      (m, t) => `<h2>${t.toUpperCase()}</h2>`,
    );
  },
});
```

## 116: How does responseHandling choose a rule for a status code?

`htmx.config.responseHandling` is checked in order, and the first rule whose `code` pattern matches the status wins. Patterns can be exact codes or regular expressions such as `[45]..`. If no rule matches, htmx uses its defaults. Put the most specific rules first, such as the 422 rule before a general `[45]..` rule.

## 117: How do you avoid memory leaks in long running htmx pages?

htmx cleans up its own listeners when it removes an element. It fires `htmx:beforeCleanupElement` before that happens. Your own timers, sockets and global listeners are not cleaned up, so clear them in that event when they belong to a removed element. Otherwise a page that swaps many times can keep old objects in memory.

## 118: How do you handle network errors and timeouts in htmx?

A failed connection fires `htmx:sendError`, a timeout fires `htmx:timeout`, and an aborted request fires `htmx:sendAbort`. Each one has its own event, so you can show different messages. For failed requests that are safe to retry, you can add a retry with a short backoff in the `htmx:sendError` handler, but never retry unsafe methods without an idempotency key.

## 119: How do you make htmx updates accessible to screen reader users?

Put a polite `aria-live` region on the page and write a short status message into it after important swaps. Move focus to the new heading or first field when a whole view changes. Avoid swapping focused controls without need, and keep the same button labels, so the screen reader user does not lose their place.

## 120: How do you build optimistic UI with htmx?

Update the element in `htmx:beforeRequest`, for example by changing the class or text, and keep the old HTML in a data attribute. When the response arrives, the normal swap replaces the optimistic state with the server state. If the request fails, restore the old HTML in `htmx:responseError`. This is simple for small changes, but it gets hard when many elements depend on each other.

## 121: How do you push real time updates to many browser tabs from one Node.js server?

Keep a list of open SSE responses on the server, or use an event emitter that each connection subscribes to. When data changes, write one event to every open stream. Each browser uses `sse-swap` to update its own copy of the widget. Remove each response on `close` to avoid leaking connections.

```javascript
import { EventEmitter } from "node:events";

const bus = new EventEmitter();
app.get("/live", (req, res) => {
  res.set({ "Content-Type": "text/event-stream", "Cache-Control": "no-cache" });
  res.flushHeaders();
  const send = (html) => res.write(`event: update\ndata: ${html}\n\n`);
  bus.on("change", send);
  req.on("close", () => bus.off("change", send));
});
```

## 122: How do credentials and CORS work for htmx requests to another origin?

Cross origin requests need `htmx.config.selfRequestsOnly` set to `false`, and `htmx.config.withCredentials` set to `true` if cookies must be sent. The other server must answer with the right `Access-Control-Allow-Origin` and `Access-Control-Allow-Credentials` headers. A wildcard origin cannot be used with credentials, so list the exact origin.

## 123: How does browser HTTP caching affect htmx GET requests?

A GET response can be cached by the browser, so the same `hx-get` can show a stale fragment. Set `Cache-Control` on the fragment route to match how fresh the data must be. For data that changes often, use `no-cache` or a short `max-age`. Remember that the back button can also show cached snapshots.

## 124: How do you make htmx pages fast on the server side?

Keep fragments small, and pick the smallest target that changes. Use `hx-select` or out-of-band swaps only when they save work, because the full response still travels to the browser. Compress responses, cache rendered fragments when the data has not changed, and avoid N+1 database queries in fragment routes.

## 125: How do you use htmx next to a React island on the same page?

Let React own its own container, and keep htmx regions separate from React's tree. React re-renders by updating nodes it created, so an htmx swap inside its tree can break it. After htmx adds new content into a React container, call `htmx.process` on the new element. Communicate with events in both directions, not by sharing DOM nodes.

## 126: How do you test htmx behavior in a real browser?

Use Playwright or a similar tool to load the page, perform the click, and wait for the request to finish. Check the DOM after the swap, and check that the `htmx-request` class is gone. Assert on the response the server returned, too, so you know which fragment was used. Browser tests catch problems that server tests miss, such as wrong targets or swap styles.

```javascript
import { test, expect } from "@playwright/test";

test("adds a todo", async ({ page }) => {
  await page.goto("http://localhost:3000/");
  await page.fill('input[name="title"]', "Buy milk");
  await page.click("button");
  await expect(page.locator("#todo-list li")).toContainText("Buy milk");
  await expect(page.locator(".htmx-request")).toHaveCount(0);
});
```

## 127: How does one endpoint serve both HTML fragments and JSON?

Use content negotiation with the `Accept` header. htmx sends `Accept: text/html` by default, so the route can return a fragment for that and JSON for `application/json`. Check the header explicitly and set `Vary: Accept` so caches keep the two responses apart.

```javascript
app.get("/items", (req, res) => {
  const items = getItems();
  res.vary("Accept");
  if (req.accepts(["html", "json"]) === "json") {
    return res.json(items);
  }
  res.send(items.map((i) => `<li>${escapeHtml(i.name)}</li>`).join(""));
});
```

## 128: How do you make htmx form submits safe to retry?

A POST can run twice if the network drops after the server acted. Send an idempotency key in a hidden field or header, and store the result under that key on the server. A retry with the same key returns the stored result instead of creating a second record. Without it, `htmx:sendError` retry logic can duplicate orders.

## 129: How do redirects after a POST work with htmx?

The XHR follows a 303 redirect by itself, so htmx receives the response of the redirected GET and swaps it into the target. This is good for a fragment, but a full page change needs `HX-Redirect` or `HX-Location`. When a boosted form redirects, htmx updates the URL from the final response, so check the history entries after the change.

## 130: How do you use hx-boost safely in a large site?

Boosting applies to every link and form inside the element. Exclude links that download files, open a new tab, or leave the site by setting `hx-boost="false"` on them. Forms that need a full page load, such as payment redirects, also need an exclusion. Test the back button and scroll position on each area you boost.

## 131: How do you handle a 500 error page inside a target?

By default htmx does not swap a 500 response. If you want the server's error fragment in a visible place, set a `responseHandling` rule for `[45]..` with `swap: true` and `error: true`. The error fragment is then swapped and `htmx:responseError` still fires, so you can log the problem. Keep error fragments simple, with no stack traces.

## 132: How would you build a live shared task list with htmx?

Each list has an SSE connection that pushes out-of-band swaps for added, changed and removed tasks. Adding a task posts to the server, which saves it and publishes one event to all connections. The sender updates its own view from the same event, so every tab shows the same state. Use `hx-sync` on the form so repeated clicks do not duplicate tasks.

## 133: How would you build a dashboard with independent widgets?

Each widget is an element with its own `hx-get`, `hx-trigger="every Ns"` and target. The widgets fail independently, so one slow query does not block the others. Put the slow queries behind a short cache on the server, and set the polling interval per widget based on how fast its data changes.

## 134: How do you log out and clear htmx state?

Send the user to a logout route, and have the server clear the session and return `Clear-Site-Data: "cache", "storage"` where the browser supports it. On the client, remove the htmx history entries from `localStorage`, because those can contain private page snapshots. Then redirect with a full page load so no old state stays in memory.

## 135: What are the security risks of hx-vals and hx-headers with user input?

Their values are sent to the server as written, so an attacker who controls a value can change what the form sends. Treat every value as untrusted on the server, and check the logged-in user's permissions for each action. Do not put secrets in `hx-headers` in the HTML, because anyone can read the page source.

## 136: What are the risks of using the js: prefix in hx-vals?

A value that starts with `js:` is evaluated as JavaScript, so the page must not contain attacker controlled attributes. Setting `htmx.config.allowEval` to `false` stops this kind of evaluation. Prefer plain JSON for `hx-vals`, and keep the logic on the server.

## 137: When should you use hx-get on a link instead of a normal link with hx-boost?

`hx-get` on a single link is precise. Only that link changes the target, and the rest of the page is untouched. Boosting a whole section is faster to set up, but it changes every link and form inside it. Choose explicit `hx-get` for a few known actions, and boosting for a section where all links should behave the same.

## 138: How do you run many SSE connections in Node.js?

Browsers limit the number of HTTP/1.1 connections per host, usually six, so many open streams can block other requests. Use HTTP/2 to multiplex streams over one connection, or put all updates on one stream per page. Also set a timeout and a heartbeat comment, so proxies do not close idle streams.

## 139: What is the high level plan for migrating a site from htmx 2 to htmx 4?

Start by reading the htmx 2 to 4 migration guide and listing the features you use. Update the script tag to the 4.x line in a test branch, and run your browser tests. Fix changed event names, out-of-band ordering, `hx-select-oob` usages and removed after-headers. Move to 4.x in production only after tests pass, because npm still tags 2.x as latest.

## 140: How do event names change in htmx 4?

htmx 4 names events with a pattern such as `htmx:phase:action`, with optional sub-action parts, instead of the htmx 2 names. Listeners for older names stop firing, so search your code for `htmx:` and map each event to its new name from the migration guide. Check exact names in the guide, not from memory.

## 141: What does the attribute inheritance change in htmx 4 mean for your code?

In htmx 2, attributes such as `hx-target` and `hx-swap` are inherited by child elements in a way that is mostly implicit. htmx 4 makes inheritance more explicit, so a child may no longer pick up a parent's settings. Review nested elements that rely on inherited targets, and set the attribute on each element that needs it.

## 142: How do you replace hx-select-oob in htmx 4?

htmx 4 uses `<htmx-action>` elements in the response, or standard out-of-band swaps with `hx-swap-oob`. The action element tells htmx where to put the content, so you can move the server response from a selector based setting into the markup. Update the server templates first, then remove the old attributes from the HTML.

## 143: When is a morph swap a bad choice?

A morph has to compare two trees, so a very large list can be slower than a plain `innerHTML` swap. It also keeps old nodes, which means a stale attribute can stay if the new markup does not set it. Use morph where focus and state matter, and use plain swaps for large or simple content.

## 144: What does the consume modifier do?

`consume` stops the event from propagating to parent elements after it triggers a request. This matters when a button is inside a container that also has `hx-trigger` on a click event, because without it the parent request fires too. Use it to prevent duplicate requests from nested elements.

```html
<div hx-get="/panel" hx-trigger="click">
  <button hx-post="/save" hx-trigger="click consume">Save</button>
</div>
```

## 145: How do you design a consistent error handling strategy across an htmx app?

Decide per status code. Return a 422 with the form for validation errors, a 401 with `HX-Redirect` to log in, and a 403 with a short message fragment. For 500 errors, show a generic error in a known place and log the details on the server. Use one set of `responseHandling` rules and one global event listener, so each error looks the same everywhere.

## 146: How do you cache rendered fragments on the server?

Key the cache by the resource ID and a version or update timestamp, and store the rendered HTML. When the data changes, bump the version so old fragments are not used. Send an `ETag` for the fragment, and return `304 Not Modified` when the browser sends a matching `If-None-Match`, so unchanged fragments are not sent again.

## 147: How do you decide which fragment to return for each state?

Model the page as a set of server side states, such as loading, empty, error and ready. Each route picks the fragment for the current state from the data, instead of the browser keeping a state variable. This keeps the logic in one place and makes it easy to test each state by passing different data.

## 148: What happens to script tags inside an htmx response?

htmx 2 evaluates `script` tags in a swapped response by default, which is controlled by `htmx.config.allowScriptTags`. Scripts can run more than once if the same fragment is swapped again, so make them idempotent. If you do not need scripts in fragments, set `allowScriptTags` to `false` for stricter behavior.

## 149: What happens when an out-of-band swap has a duplicate id?

htmx looks up the target by `id`, and if two elements share one, it uses the first match in the document. The result can be the wrong element being updated, and the bug may only show up on some pages. Give each element a unique id, and generate ids from the data so they do not collide when the same fragment is rendered twice.

## 150: How would you decide if htmx fits a new project?

Start with the features the app needs. htmx fits server rendered pages with forms, lists, partial updates and real time widgets, and the team knows the backend well. It is a weaker fit for offline use, heavy client side state, rich editors or canvas drawing. Build a small prototype of the riskiest screen, then measure the request count, the code size and how the team feels about it before you commit.
