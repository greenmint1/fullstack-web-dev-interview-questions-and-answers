# Client-Side Routing Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions on client-side routing: 50 easy, 50 moderate and 50 advanced. The answers cover the History API, the Navigation API, hash routing, route matching, nested routes, lazy loading, guards, scroll restoration and data loaders. Where a framework is needed, examples use React Router, Vue Router or Angular Router, and the Navigation API notes reflect browser support as of late 2026.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is client-side routing?](#1-what-is-client-side-routing)
- [2: How is client-side routing different from server-side routing?](#2-how-is-client-side-routing-different-from-server-side-routing)
- [3: What is the History API?](#3-what-is-the-history-api)
- [4: What does history.pushState do?](#4-what-does-historypushstate-do)
- [5: What is the difference between pushState and replaceState?](#5-what-is-the-difference-between-pushstate-and-replacestate)
- [6: Does pushState fire a popstate event?](#6-does-pushstate-fire-a-popstate-event)
- [7: What is the popstate event?](#7-what-is-the-popstate-event)
- [8: What is hash routing?](#8-what-is-hash-routing)
- [9: Which event tells a hash router that the route changed?](#9-which-event-tells-a-hash-router-that-the-route-changed)
- [10: When would you choose hash routing over history routing?](#10-when-would-you-choose-hash-routing-over-history-routing)
- [11: What is a server fallback for history routing?](#11-what-is-a-server-fallback-for-history-routing)
- [12: What is a route parameter?](#12-what-is-a-route-parameter)
- [13: How do you read a route parameter in React Router?](#13-how-do-you-read-a-route-parameter-in-react-router)
- [14: How do you read a route parameter in Vue Router?](#14-how-do-you-read-a-route-parameter-in-vue-router)
- [15: How do you read a route parameter in Angular?](#15-how-do-you-read-a-route-parameter-in-angular)
- [16: What is a query string and how is it different from a route parameter?](#16-what-is-a-query-string-and-how-is-it-different-from-a-route-parameter)
- [17: How do you read query parameters in plain JavaScript?](#17-how-do-you-read-query-parameters-in-plain-javascript)
- [18: What is a catch-all route?](#18-what-is-a-catch-all-route)
- [19: What is the difference between a link and programmatic navigation?](#19-what-is-the-difference-between-a-link-and-programmatic-navigation)
- [20: Why use the router's link component instead of a plain a tag?](#20-why-use-the-routers-link-component-instead-of-a-plain-a-tag)
- [21: How do active link styles work?](#21-how-do-active-link-styles-work)
- [22: What are nested routes?](#22-what-are-nested-routes)
- [23: What is an outlet?](#23-what-is-an-outlet)
- [24: How does route matching choose between two routes?](#24-how-does-route-matching-choose-between-two-routes)
- [25: What is a redirect route?](#25-what-is-a-redirect-route)
- [26: What is the Navigation API?](#26-what-is-the-navigation-api)
- [27: How do you start a navigation with the Navigation API?](#27-how-do-you-start-a-navigation-with-the-navigation-api)
- [28: How is the navigate event different from popstate?](#28-how-is-the-navigate-event-different-from-popstate)
- [29: What does event.intercept do?](#29-what-does-eventintercept-do)
- [30: What is event.signal on a navigate event?](#30-what-is-eventsignal-on-a-navigate-event)
- [31: How do you read session history with the Navigation API?](#31-how-do-you-read-session-history-with-the-navigation-api)
- [32: What problems with the History API does the Navigation API solve?](#32-what-problems-with-the-history-api-does-the-navigation-api-solve)
- [33: What is the currententrychange event?](#33-what-is-the-currententrychange-event)
- [34: How do you check whether the Navigation API is available?](#34-how-do-you-check-whether-the-navigation-api-is-available)
- [35: What is the scroll restoration problem in single page apps?](#35-what-is-the-scroll-restoration-problem-in-single-page-apps)
- [36: How do you take manual control of scroll restoration?](#36-how-do-you-take-manual-control-of-scroll-restoration)
- [37: What does the scroll option on event.intercept do?](#37-what-does-the-scroll-option-on-eventintercept-do)
- [38: How does React Router handle scroll restoration?](#38-how-does-react-router-handle-scroll-restoration)
- [39: How does Vue Router handle scroll behavior?](#39-how-does-vue-router-handle-scroll-behavior)
- [40: How does Angular handle scroll restoration?](#40-how-does-angular-handle-scroll-restoration)
- [41: What is lazy loading a route?](#41-what-is-lazy-loading-a-route)
- [42: How do you lazy load a route component in React?](#42-how-do-you-lazy-load-a-route-component-in-react)
- [43: How do you lazy load a route component in Vue Router?](#43-how-do-you-lazy-load-a-route-component-in-vue-router)
- [44: How do you lazy load routes in Angular?](#44-how-do-you-lazy-load-routes-in-angular)
- [45: What is a common problem with lazy loaded routes after a deploy?](#45-what-is-a-common-problem-with-lazy-loaded-routes-after-a-deploy)
- [46: What is a route guard?](#46-what-is-a-route-guard)
- [47: How do you guard a route in Angular?](#47-how-do-you-guard-a-route-in-angular)
- [48: How do you guard a route in Vue Router?](#48-how-do-you-guard-a-route-in-vue-router)
- [49: How do you guard a route in React Router?](#49-how-do-you-guard-a-route-in-react-router)
- [50: What is a data loader?](#50-what-is-a-data-loader)

### Moderate Questions (51-100)

- [51: What is the difference between a browser router and a memory router?](#51-what-is-the-difference-between-a-browser-router-and-a-memory-router)
- [52: How do you deploy a router under a sub path such as /app/?](#52-how-do-you-deploy-a-router-under-a-sub-path-such-as-app)
- [53: Are relative links resolved against the route or the URL?](#53-are-relative-links-resolved-against-the-route-or-the-url)
- [54: What is an index route?](#54-what-is-an-index-route)
- [55: What is an optional route parameter?](#55-what-is-an-optional-route-parameter)
- [56: What are named routes and why use them?](#56-what-are-named-routes-and-why-use-them)
- [57: How do you keep route parameters typed in TypeScript?](#57-how-do-you-keep-route-parameters-typed-in-typescript)
- [58: What does withComponentInputBinding do in Angular?](#58-what-does-withcomponentinputbinding-do-in-angular)
- [59: When should you use a resolver in Angular instead of loading data in the component?](#59-when-should-you-use-a-resolver-in-angular-instead-of-loading-data-in-the-component)
- [60: What is the order of Vue Router navigation guards?](#60-what-is-the-order-of-vue-router-navigation-guards)
- [61: How do you block navigation when a form has unsaved changes?](#61-how-do-you-block-navigation-when-a-form-has-unsaved-changes)
- [62: How do you cancel a navigation with the Navigation API?](#62-how-do-you-cancel-a-navigation-with-the-navigation-api)
- [63: Why does fast navigation cause stale data in the UI?](#63-why-does-fast-navigation-cause-stale-data-in-the-ui)
- [64: What is route preloading?](#64-what-is-route-preloading)
- [65: How does Angular preload lazy routes?](#65-how-does-angular-preload-lazy-routes)
- [66: How do you show a pending state during navigation in React Router?](#66-how-do-you-show-a-pending-state-during-navigation-in-react-router)
- [67: How do you handle errors for one route without breaking the whole app?](#67-how-do-you-handle-errors-for-one-route-without-breaking-the-whole-app)
- [68: What does document.startViewTransition do for routing?](#68-what-does-documentstartviewtransition-do-for-routing)
- [69: How do you turn on view transitions in Angular?](#69-how-do-you-turn-on-view-transitions-in-angular)
- [70: Why should you move focus after a route change?](#70-why-should-you-move-focus-after-a-route-change)
- [71: How do you set the document title for each route?](#71-how-do-you-set-the-document-title-for-each-route)
- [72: How do you pass data between routes without putting it in the URL?](#72-how-do-you-pass-data-between-routes-without-putting-it-in-the-url)
- [73: How do you handle form submits as navigations?](#73-how-do-you-handle-form-submits-as-navigations)
- [74: How do you use hash routing in React Router?](#74-how-do-you-use-hash-routing-in-react-router)
- [75: When would you use createMemoryRouter in a React test?](#75-when-would-you-use-creatememoryrouter-in-a-react-test)
- [76: How do you test a Vue Router setup without a browser URL?](#76-how-do-you-test-a-vue-router-setup-without-a-browser-url)
- [77: How do you reset component state when only a route param changes?](#77-how-do-you-reset-component-state-when-only-a-route-param-changes)
- [78: What is a request waterfall in nested routes and how do you avoid it?](#78-what-is-a-request-waterfall-in-nested-routes-and-how-do-you-avoid-it)
- [79: What is the cost of many small chunks in route-based code splitting?](#79-what-is-the-cost-of-many-small-chunks-in-route-based-code-splitting)
- [80: What happens when router.push fails in Vue Router?](#80-what-happens-when-routerpush-fails-in-vue-router)
- [81: When should you use navigation.updateCurrentEntry?](#81-when-should-you-use-navigationupdatecurrententry)
- [82: How does client-side routing affect SEO?](#82-how-does-client-side-routing-affect-seo)
- [83: How should you set a canonical link for each route?](#83-how-should-you-set-a-canonical-link-for-each-route)
- [84: How do you send analytics page views in a SPA?](#84-how-do-you-send-analytics-page-views-in-a-spa)
- [85: What are the Angular router events?](#85-what-are-the-angular-router-events)
- [86: Why do trailing slashes matter for routing?](#86-why-do-trailing-slashes-matter-for-routing)
- [87: How should you handle special characters in route params?](#87-how-should-you-handle-special-characters-in-route-params)
- [88: How do you keep existing query parameters when you change one?](#88-how-do-you-keep-existing-query-parameters-when-you-change-one)
- [89: How do you attach extra data to a route?](#89-how-do-you-attach-extra-data-to-a-route)
- [90: How do you handle a chunk load error inside a lazy route?](#90-how-do-you-handle-a-chunk-load-error-inside-a-lazy-route)
- [91: Should a query string change keep the scroll position?](#91-should-a-query-string-change-keep-the-scroll-position)
- [92: How do you redirect back to the original page after login?](#92-how-do-you-redirect-back-to-the-original-page-after-login)
- [93: What is a pathless layout route?](#93-what-is-a-pathless-layout-route)
- [94: How do you handle 404, 403 and redirect cases differently?](#94-how-do-you-handle-404-403-and-redirect-cases-differently)
- [95: What is a modal route or background location?](#95-what-is-a-modal-route-or-background-location)
- [96: What does keep-alive do with router-view in Vue?](#96-what-does-keep-alive-do-with-router-view-in-vue)
- [97: What is RouteReuseStrategy in Angular?](#97-what-is-routereusestrategy-in-angular)
- [98: How do you update the URL when a user types in a search box?](#98-how-do-you-update-the-url-when-a-user-types-in-a-search-box)
- [99: Can changing the URL too often cause problems?](#99-can-changing-the-url-too-often-cause-problems)
- [100: When should you use the Navigation API directly instead of a framework router?](#100-when-should-you-use-the-navigation-api-directly-instead-of-a-framework-router)

### Advanced Questions (101-150)

- [101: How does event.intercept behave when more than one navigate listener runs?](#101-how-does-eventintercept-behave-when-more-than-one-navigate-listener-runs)
- [102: How would you build a minimal router on the Navigation API?](#102-how-would-you-build-a-minimal-router-on-the-navigation-api)
- [103: What is URLPattern and how do you use it?](#103-what-is-urlpattern-and-how-do-you-use-it)
- [104: How is URLPattern different from a regular expression route match?](#104-how-is-urlpattern-different-from-a-regular-expression-route-match)
- [105: How do you use a base URL with URLPattern?](#105-how-do-you-use-a-base-url-with-urlpattern)
- [106: How do route ranking and ambiguous routes affect correctness?](#106-how-do-route-ranking-and-ambiguous-routes-affect-correctness)
- [107: How do startTransition and useTransition help with route changes in React?](#107-how-do-starttransition-and-usetransition-help-with-route-changes-in-react)
- [108: How does Suspense change what the user sees during a navigation?](#108-how-does-suspense-change-what-the-user-sees-during-a-navigation)
- [109: How do you invalidate prefetched data when the user changes it?](#109-how-do-you-invalidate-prefetched-data-when-the-user-changes-it)
- [110: How do you recover from a deployment that removed lazy chunks?](#110-how-do-you-recover-from-a-deployment-that-removed-lazy-chunks)
- [111: How does a service worker affect navigation requests?](#111-how-does-a-service-worker-affect-navigation-requests)
- [112: How does routing work during server rendering?](#112-how-does-routing-work-during-server-rendering)
- [113: What is streaming with route-level data?](#113-what-is-streaming-with-route-level-data)
- [114: How do you prevent an open redirect in a router?](#114-how-do-you-prevent-an-open-redirect-in-a-router)
- [115: What XSS risks come from route parameters and the hash?](#115-what-xss-risks-come-from-route-parameters-and-the-hash)
- [116: Why should you keep tokens and secrets out of the URL?](#116-why-should-you-keep-tokens-and-secrets-out-of-the-url)
- [117: How do you avoid memory leaks in a long running SPA?](#117-how-do-you-avoid-memory-leaks-in-a-long-running-spa)
- [118: How do you find and fix a navigation waterfall?](#118-how-do-you-find-and-fix-a-navigation-waterfall)
- [119: How do you keep a route table manageable with hundreds of routes?](#119-how-do-you-keep-a-route-table-manageable-with-hundreds-of-routes)
- [120: How do you get typed routes end to end in TypeScript?](#120-how-do-you-get-typed-routes-end-to-end-in-typescript)
- [121: How do you give nested layouts independent loading states?](#121-how-do-you-give-nested-layouts-independent-loading-states)
- [122: What are parallel routes or named outlets?](#122-what-are-parallel-routes-or-named-outlets)
- [123: What are auxiliary routes in Angular?](#123-what-are-auxiliary-routes-in-angular)
- [124: What happens when a new navigation starts while a guard is still pending in Vue Router?](#124-what-happens-when-a-new-navigation-starts-while-a-guard-is-still-pending-in-vue-router)
- [125: How do canMatch and canActivate differ in Angular?](#125-how-do-canmatch-and-canactivate-differ-in-angular)
- [126: How do canMatch guards help with feature flags?](#126-how-do-canmatch-guards-help-with-feature-flags)
- [127: What edge cases break Back button handling?](#127-what-edge-cases-break-back-button-handling)
- [128: How do you scroll to an anchor when the target loads late?](#128-how-do-you-scroll-to-an-anchor-when-the-target-loads-late)
- [129: What should you watch for with the View Transitions API in routing?](#129-what-should-you-watch-for-with-the-view-transitions-api-in-routing)
- [130: How do you announce route changes to screen reader users?](#130-how-do-you-announce-route-changes-to-screen-reader-users)
- [131: How do you refresh loader data after a form action in React Router?](#131-how-do-you-refresh-loader-data-after-a-form-action-in-react-router)
- [132: Why do loaders sometimes return old data after a mutation?](#132-why-do-loaders-sometimes-return-old-data-after-a-mutation)
- [133: How do you show a confirm dialog before leaving with the Navigation API?](#133-how-do-you-show-a-confirm-dialog-before-leaving-with-the-navigation-api)
- [134: When does a navigation not go through the same document?](#134-when-does-a-navigation-not-go-through-the-same-document)
- [135: How do you split routing ownership in a micro frontend setup?](#135-how-do-you-split-routing-ownership-in-a-micro-frontend-setup)
- [136: How do you move an existing History API router to the Navigation API?](#136-how-do-you-move-an-existing-history-api-router-to-the-navigation-api)
- [137: How do you debug a race between a loader and the rendered component?](#137-how-do-you-debug-a-race-between-a-loader-and-the-rendered-component)
- [138: How do you design URLs as state?](#138-how-do-you-design-urls-as-state)
- [139: How do route loaders and client caches like TanStack Query or SWR fit together?](#139-how-do-route-loaders-and-client-caches-like-tanstack-query-or-swr-fit-together)
- [140: What causes hydration mismatches related to routing?](#140-what-causes-hydration-mismatches-related-to-routing)
- [141: How do server rewrites and client routes work together?](#141-how-do-server-rewrites-and-client-routes-work-together)
- [142: How do you design routes for multiple languages?](#142-how-do-you-design-routes-for-multiple-languages)
- [143: How do you test navigation in end-to-end tests?](#143-how-do-you-test-navigation-in-end-to-end-tests)
- [144: What steps does Angular run for each navigation?](#144-what-steps-does-angular-run-for-each-navigation)
- [145: What is the full order of Vue Router resolution?](#145-what-is-the-full-order-of-vue-router-resolution)
- [146: How does React Router run matching, loaders and actions for one navigation?](#146-how-does-react-router-run-matching-loaders-and-actions-for-one-navigation)
- [147: How do you keep route matching fast with many routes?](#147-how-do-you-keep-route-matching-fast-with-many-routes)
- [148: A user says that Back after opening a modal goes to the wrong page. How do you debug it?](#148-a-user-says-that-back-after-opening-a-modal-goes-to-the-wrong-page-how-do-you-debug-it)
- [149: The app works locally but a refresh returns 404 in production behind a CDN. What do you check?](#149-the-app-works-locally-but-a-refresh-returns-404-in-production-behind-a-cdn-what-do-you-check)
- [150: How would you design routing for a dashboard with tabs, filters and shareable views?](#150-how-would-you-design-routing-for-a-dashboard-with-tabs-filters-and-shareable-views)

---

# Easy Questions (1-50)

## 1: What is client-side routing?

In a single page app, the browser loads one HTML page and one set of JavaScript. When the URL changes, the app updates the visible view itself instead of asking the server for a new HTML page. A router reads the URL, picks the matching component, and renders it. The server still returns the app shell for direct requests.

## 2: How is client-side routing different from server-side routing?

With server-side routing, every URL request reaches the server, which returns a full HTML page. With client-side routing, the server sends the app once, and later URL changes are handled by JavaScript in the browser. Navigation after the first load feels faster, but the first render depends on JavaScript, so search engine visibility needs extra work such as server rendering or prerendering.

## 3: What is the History API?

The History API is the part of `window.history` that lets scripts change the URL and the session history without a full page load. The main members are `history.pushState()`, `history.replaceState()`, `history.back()`, `history.forward()`, `history.go()`, `history.state` and `history.scrollRestoration`.

## 4: What does history.pushState do?

It adds a new entry to the session history and updates the address bar. It does not load anything from the server.

```js
history.pushState({ page: "about" }, "", "/about");
console.log(location.pathname); // "/about"
```

The state object must be something the structured clone algorithm can copy, so no functions or DOM nodes.

## 5: What is the difference between pushState and replaceState?

`pushState` adds a new history entry, so the Back button returns to the previous URL. `replaceState` changes the current entry in place. Use `replaceState` for redirects, or to fix a URL after a form submit, so the user does not get an extra Back step.

## 6: Does pushState fire a popstate event?

No. The `popstate` event fires when the active history entry changes because the user pressed Back or Forward, or because code called `history.back()`, `history.forward()` or `history.go()`. Calling `pushState` or `replaceState` does not fire it, so a router must render the new view itself after each push.

## 7: What is the popstate event?

It is the event the History API fires when the user moves through history entries that were created by `pushState` or `replaceState`.

```js
window.addEventListener("popstate", (event) => {
  renderRoute(location.pathname, event.state);
});
```

`event.state` holds the state object saved with that entry. A normal link click to a new page does not fire it.

## 8: What is hash routing?

Hash routing puts the route in the fragment after the `#`, for example `https://example.com/#/products/42`. Browsers never send the fragment to the server, so the server can always return the same `index.html`. The app reads `location.hash` and renders the matching view. Each change of the hash adds a history entry, so Back works.

## 9: Which event tells a hash router that the route changed?

The `hashchange` event fires when the fragment changes. Its `event.oldURL` and `event.newURL` properties give the previous and new full URLs.

```js
window.addEventListener("hashchange", () => {
  renderRoute(location.hash.slice(1) || "/");
});
```

Clicking a link to `#section` also fires it.

## 10: When would you choose hash routing over history routing?

Choose hash routing when you host on static storage that cannot rewrite unknown paths to `index.html`, or when you have no control over the server. The downsides are less clean URLs, the server cannot read the route because it never sees the fragment, and search engines generally ignore fragment routes.

## 11: What is a server fallback for history routing?

When a user opens `/products/42` directly, refreshes the page, or follows a shared link, the browser asks the server for that exact path. The app exists only at `/`, so the server must return `index.html` for any path that is not a real file. Without this, the user sees a 404. For example, nginx uses `try_files $uri /index.html;`.

## 12: What is a route parameter?

A route parameter is a dynamic segment in a route pattern, such as `/users/:id`. For the URL `/users/42`, the router extracts `id` as `"42"` and passes it to the component. Values are always strings, so convert them yourself when you need a number.

## 13: How do you read a route parameter in React Router?

```jsx
import { useParams } from "react-router";

function UserPage() {
  const { id } = useParams();
  return <h1>User {id}</h1>;
}
```

The route is defined with a pattern such as `path: 'users/:id'`.

## 14: How do you read a route parameter in Vue Router?

```vue
<script setup>
import { useRoute } from "vue-router";

const route = useRoute();
console.log(route.params.id); // "42" for /users/42
</script>
```

`useRoute()` returns a reactive object, so the component updates when the param changes.

## 15: How do you read a route parameter in Angular?

```ts
import { Component, inject } from "@angular/core";
import { ActivatedRoute } from "@angular/router";

@Component({ selector: "app-user", template: "<h1>User {{ id }}</h1>" })
export class UserComponent {
  private route = inject(ActivatedRoute);
  id = this.route.snapshot.paramMap.get("id");
}
```

Use `paramMap` as an observable when the component stays mounted while the param changes. The snapshot only reads the value once.

## 16: What is a query string and how is it different from a route parameter?

The query string is the part after `?`, such as `/search?q=shoes&page=2`. It is not part of the route pattern, so any route matches it, and it is used for optional or filter values. Route parameters are required parts of the path. Routers give you separate APIs for each.

## 17: How do you read query parameters in plain JavaScript?

Use `URLSearchParams` with `location.search`.

```js
const params = new URLSearchParams(location.search);
const q = params.get("q"); // "shoes"
const page = Number(params.get("page") ?? 1); // 2
```

`get` returns `null` when the key is missing, so give a default.

## 18: What is a catch-all route?

A catch-all route matches any path that no earlier route matched. It is used for a 404 page. React Router uses `path: '*'`, Vue Router 4 uses `path: '/:pathMatch(.*)*'`, and Angular uses `path: '**'`. Put it last, because the first matching route wins in some routers.

## 19: What is the difference between a link and programmatic navigation?

A link is an element the user clicks. Programmatic navigation is code that changes the route, such as after a successful form submit or a login. React Router uses `useNavigate()`, Vue Router uses `router.push()`, and Angular uses `router.navigateByUrl()`. Both paths should update the URL and the rendered view together.

## 20: Why use the router's link component instead of a plain a tag?

A plain `<a href="/about">` causes a full page load, which drops app state and downloads the JavaScript again. Router link components such as React Router's `Link`, Vue Router's `RouterLink` and Angular's `routerLink` intercept the normal click, update the URL with the History API, and render the new view. Ctrl-click and middle-click still open a new tab.

## 21: How do active link styles work?

Router link components add a marker to the link that matches the current URL. React Router's `NavLink` adds an `active` class and `aria-current="page"`. Vue Router adds `router-link-active` and `router-link-exact-active`. Angular's `routerLinkActive` directive adds a class you name. Use `aria-current` so screen reader users also hear which page is active.

## 22: What are nested routes?

Nested routes render child views inside a parent layout. For example, `/dashboard/settings` can render a Dashboard layout with a sidebar, and the Settings page inside the layout's main area. The parent stays mounted while the child changes.

## 23: What is an outlet?

An outlet is a placeholder in a parent component where the matched child route renders. React Router uses `<Outlet />`, Vue Router uses `<RouterView />` inside the parent component, and Angular uses `<router-outlet />`. Angular and Vue also support named outlets for extra panels.

## 24: How does route matching choose between two routes?

The router compares each URL segment with the patterns it knows. Static segments beat dynamic ones, so `/users/new` beats `/users/:id`. Angular tries routes in the order they are defined, so specific routes must come first. React Router ranks routes by specificity. Vue Router 4 also scores routes, so the order matters less.

## 25: What is a redirect route?

A route that sends the user to another path instead of rendering a component. It is used for old URLs and for sending `/` to a default page. Use a replacing redirect so that Back does not return to the redirecting URL.

```jsx
// React Router
<Route path="old-page" element={<Navigate to="/new-page" replace />} />
```

```js
// Vue Router
{ path: '/old', redirect: '/new' }
```

```ts
// Angular
{ path: 'old', redirectTo: 'new' }
```

## 26: What is the Navigation API?

The Navigation API is a newer browser API that handles all navigations in one place through `window.navigation`. It fires a `navigate` event for link clicks, form submits, programmatic navigations and history traversal. The handler can intercept the navigation with `event.intercept()`. It also exposes the session history entries and a promise for each navigation. It shipped in Chrome and Edge 102, Safari 26.2 and Firefox 147.

## 27: How do you start a navigation with the Navigation API?

`navigation.navigate()` returns an object with `committed` and `finished` promises.

```js
const result = await navigation.navigate("/about", {
  history: "push",
  state: { from: "home" },
});
await result.finished;
```

The `history` option accepts `'auto'`, `'push'` or `'replace'`.

## 28: How is the navigate event different from popstate?

The `popstate` event only covers history traversal. The `navigate` event covers link clicks, form submits, `navigation.navigate()` calls, reloads and Back or Forward. Its properties include `navigationType` (`'push'`, `'replace'`, `'reload'` or `'traverse'`), `destination.url`, `canIntercept`, `userInitiated` and `signal`. One listener can handle every case.

## 29: What does event.intercept do?

It turns a navigation into a same-document update. The browser does not load a new page; your handler renders the new view instead.

```js
navigation.addEventListener("navigate", (event) => {
  if (!event.canIntercept) return;

  const url = new URL(event.destination.url);
  if (!url.pathname.startsWith("/app/")) return;

  event.intercept({
    async handler() {
      const html = await renderPage(url.pathname); // your own function
      document.querySelector("#main").innerHTML = html;
    },
  });
});
```

## 30: What is event.signal on a navigate event?

It is an `AbortSignal` that aborts when the navigation is superseded by a newer one or cancelled. Pass it to `fetch` so that a slow request for an old page stops when the user moves on.

```js
navigation.addEventListener("navigate", (event) => {
  if (!event.canIntercept) return;
  event.intercept({
    async handler() {
      const res = await fetch(new URL(event.destination.url).pathname, {
        signal: event.signal,
      });
      // render res
    },
  });
});
```

## 31: How do you read session history with the Navigation API?

Use `navigation.entries()`, which returns the history entries for the current document. Each entry has `url`, `key`, `id`, `index` and `getState()`. The properties `navigation.currentEntry`, `navigation.canGoBack` and `navigation.canGoForward` give quick checks, and `navigation.back()`, `navigation.forward()` and `navigation.traverseTo(key)` move through the history.

## 32: What problems with the History API does the Navigation API solve?

The History API has no event for `pushState`, so routers must wrap it. It offers no central place to intercept or cancel a navigation. It does not tell you if a navigation came from a user click or from code. The Navigation API covers all of these with one event, a way to intercept, and the `userInitiated` flag.

## 33: What is the currententrychange event?

It fires when `navigation.currentEntry` changes, which happens after a navigation commits or a Back or Forward action. Use it to refresh UI that depends on the current URL. To change the state of the current entry without a navigation, call `navigation.updateCurrentEntry({ state })`.

## 34: How do you check whether the Navigation API is available?

Feature-detect it and fall back to the History API when it is missing. This matters for older browsers.

```js
if ("navigation" in window) {
  navigation.addEventListener("navigate", handleNavigate);
} else {
  window.addEventListener("popstate", () => renderRoute(location.pathname));
}
```

## 35: What is the scroll restoration problem in single page apps?

When the user presses Back, the browser tries to restore the old scroll position right away. The SPA may not have rendered the content yet, so the scroll position is wrong or lost. A new route also usually should start at the top, while Back should return to the earlier position. Browsers offer a setting to take control of this.

## 36: How do you take manual control of scroll restoration?

Set `history.scrollRestoration` to `'manual'` and store the position yourself.

```js
history.scrollRestoration = "manual";

const positions = new Map();
window.addEventListener("scroll", () => {
  positions.set(location.href, window.scrollY);
});
```

After the new view renders, restore the saved value for the URL you are returning to, and scroll to the top for new pages.

## 37: What does the scroll option on event.intercept do?

The `scroll` option controls when the browser scrolls after an intercepted navigation. The default, `'after-transition'`, scrolls to the top or to the fragment once your handler finishes. Set `scroll: 'manual'` to handle it yourself.

```js
event.intercept({
  scroll: "manual",
  async handler() {
    await renderPage();
    window.scrollTo(0, savedPosition(event.destination.url));
  },
});
```

## 38: How does React Router handle scroll restoration?

Data routers created with `createBrowserRouter` support a `ScrollRestoration` component. Place it once in the root layout. It saves the scroll position for each location and restores it on Back and Forward. It stores the values in `sessionStorage`, and it resets the scroll to the top on normal navigations.

## 39: How does Vue Router handle scroll behavior?

You define a `scrollBehavior` function in `createRouter`. It receives `to`, `from` and `savedPosition`, where `savedPosition` is set on Back and Forward.

```js
const router = createRouter({
  history: createWebHistory(),
  routes,
  scrollBehavior(to, from, savedPosition) {
    if (savedPosition) return savedPosition;
    if (to.hash) return { el: to.hash };
    return { top: 0 };
  },
});
```

## 40: How does Angular handle scroll restoration?

Add `withInMemoryScrolling` to `provideRouter`. It can restore positions on Back and Forward, and it can scroll to anchors.

```ts
import { provideRouter, withInMemoryScrolling } from "@angular/router";

export const appConfig = {
  providers: [
    provideRouter(
      routes,
      withInMemoryScrolling({
        scrollPositionRestoration: "enabled",
        anchorScrolling: "enabled",
      }),
    ),
  ],
};
```

## 41: What is lazy loading a route?

Lazy loading means the code for a route is downloaded only when the user first visits it. Bundlers split the code at each dynamic `import()` into a separate chunk. The initial bundle gets smaller, so the first page loads faster.

## 42: How do you lazy load a route component in React?

Use `React.lazy` with a dynamic import, and wrap the component in `Suspense` to show a fallback while the chunk loads. The imported module must have a default export.

```jsx
import { lazy, Suspense } from "react";

const Reports = lazy(() => import("./pages/Reports"));

<Route
  path="reports"
  element={
    <Suspense fallback={<p>Loading...</p>}>
      <Reports />
    </Suspense>
  }
/>;
```

## 43: How do you lazy load a route component in Vue Router?

Give the `component` property a function that returns a dynamic import.

```js
const routes = [
  { path: "/reports", component: () => import("./pages/Reports.vue") },
];
```

Vue Router caches the loaded module, so the chunk downloads once.

## 44: How do you lazy load routes in Angular?

Use `loadComponent` for a single component and `loadChildren` for a group of routes.

```ts
import { Routes } from "@angular/router";

export const routes: Routes = [
  {
    path: "reports",
    loadComponent: () =>
      import("./reports/reports.component").then((m) => m.ReportsComponent),
  },
  {
    path: "admin",
    loadChildren: () =>
      import("./admin/admin.routes").then((m) => m.ADMIN_ROUTES),
  },
];
```

## 45: What is a common problem with lazy loaded routes after a deploy?

Old index.html files still reference chunk filenames with the old hashes. After a deploy, those files may no longer exist on the server, so the dynamic import fails with a chunk load error. Common fixes are to keep old build assets online for a while, to retry the import, or to ask the user to reload when the error happens.

## 46: What is a route guard?

A route guard is a function the router runs before a navigation finishes. It can allow the navigation, cancel it, or redirect to another route. Teams use guards for login checks, role checks and unsaved changes. Each router has its own guard API.

## 47: How do you guard a route in Angular?

Write a functional guard with `CanActivateFn` and attach it with `canActivate`.

```ts
import { inject } from "@angular/core";
import { CanActivateFn, Router } from "@angular/router";
import { AuthService } from "./auth.service";

export const authGuard: CanActivateFn = () => {
  const auth = inject(AuthService);
  const router = inject(Router);
  return auth.isLoggedIn() ? true : router.createUrlTree(["/login"]);
};

// in the routes array: { path: 'account', canActivate: [authGuard], component: AccountComponent }
```

## 48: How do you guard a route in Vue Router?

Use `router.beforeEach` or a `beforeEnter` hook on the route. Return a location to redirect, or `false` to cancel the navigation.

```js
router.beforeEach((to) => {
  if (to.meta.requiresAuth && !isLoggedIn()) {
    return { name: "login", query: { redirect: to.fullPath } };
  }
});
```

## 49: How do you guard a route in React Router?

In a data router, a loader can return or throw a `redirect` response. The loader runs before the route renders.

```jsx
import { redirect } from "react-router";

async function requireUser() {
  const user = await getCurrentUser(); // your own function
  if (!user) return redirect("/login");
  return user;
}

// { path: 'account', loader: requireUser, Component: Account }
```

## 50: What is a data loader?

A data loader is a function attached to a route that fetches the data the route needs. The router runs it before rendering the view, so the component can read data without its own loading state. React Router calls them loaders, and Angular uses `resolve` functions for the same job. Vue Router uses navigation guards for this.

# Moderate Questions (51-100)

## 51: What is the difference between a browser router and a memory router?

A browser router reads and writes the real URL through the History API, so it fits the running app. A memory router keeps the location in a plain variable. Tests and some embedded views use memory routers because they need no real URL. React Router has `createMemoryRouter` and `MemoryRouter` for this, and Vue Router has `createMemoryHistory`.

## 52: How do you deploy a router under a sub path such as /app/?

Tell the router the base path. In Vue Router, pass it to the history factory: `createWebHistory('/app/')`. React Router accepts a `basename` option in `createBrowserRouter`. Angular uses the `<base href="/app/">` tag and the `APP_BASE_HREF` token when needed. Every link and redirect then gets the prefix automatically.

## 53: Are relative links resolved against the route or the URL?

It depends on the router. React Router resolves relative `to` values against the route hierarchy, so a link inside a nested route can point to a sibling route with `..`. Angular resolves `routerLink` paths from the root unless you pass `relativeTo`, which makes them relative to a given route. Vue Router paths are absolute when they start with a slash, and the default behavior differs between routers, so check the docs for the router you use.

## 54: What is an index route?

An index route is the child route that renders when the parent path matches exactly and no other child matches. React Router marks it with `index: true`, so `/dashboard` renders the Dashboard layout with a default child such as an overview page. Angular uses a child route with `path: ''` for the same purpose, and Vue Router uses a child with `path: ''`.

## 55: What is an optional route parameter?

It is a segment that may be missing. Vue Router writes it as `/:lang?`, so `/about` and `/en/about` both match one route. Use optional segments for locale prefixes, but keep the number of routes small, because each variant can create ambiguous matches.

## 56: What are named routes and why use them?

A named route is a route with a `name` in Vue Router, such as `{ path: '/users/:id', name: 'user', component: User }`. You navigate by name and pass params, so you do not repeat URL strings.

```js
router.push({ name: "user", params: { id: 42 } });
```

Renaming a path then only changes one line in the route table.

## 57: How do you keep route parameters typed in TypeScript?

Declare the param shape next to the route and parse the strings at the boundary. Route params are always `string` values, so write a parser that returns a number or throws.

```ts
type UserParams = { id: string };

function parseUserId(params: UserParams): number {
  const id = Number(params.id);
  if (!Number.isInteger(id) || id <= 0) throw new Error("Invalid user id");
  return id;
}
```

## 58: What does withComponentInputBinding do in Angular?

When you pass `withComponentInputBinding()` to `provideRouter`, route params, query params and resolved data become `@Input()` or `input()` values on the routed component. You no longer inject `ActivatedRoute` just to read `id`.

```ts
import { input } from "@angular/core";

export class UserComponent {
  id = input.required<string>(); // bound from the :id route param
}
```

## 59: When should you use a resolver in Angular instead of loading data in the component?

A resolver runs before the route activates, so the component renders with data already in place, and a failed fetch can cancel the navigation. Use it for data the page cannot render without. Load data in the component when the page can show a loading state, or when the data changes often while the page is open.

## 60: What is the order of Vue Router navigation guards?

The router runs the guards in a fixed order. First `beforeRouteLeave` in the components being left, then the global `beforeEach`, then `beforeRouteUpdate` in reused components, then the `beforeEnter` route config, then async route components are resolved, then `beforeRouteEnter` in the incoming component, then the global `beforeResolve`. Finally the `afterEach` hooks run. `afterEach` cannot cancel a navigation.

## 61: How do you block navigation when a form has unsaved changes?

Use the router's leave hook. React Router has `useBlocker`, Vue Router has `beforeRouteLeave` in the component, and Angular has a `canDeactivate` guard. For full page unloads, such as closing the tab, add a `beforeunload` listener, because router guards cannot stop a page unload.

```jsx
import { useBlocker } from "react-router";

const blocker = useBlocker(
  ({ currentLocation, nextLocation }) =>
    isDirty && currentLocation.pathname !== nextLocation.pathname,
);
```

Then show a dialog when `blocker.state === 'blocked'`.

## 62: How do you cancel a navigation with the Navigation API?

Call `event.preventDefault()` inside the `navigate` listener. The navigation does not start. This only works for navigations that are cancelable, so check `event.cancelable` first.

```js
navigation.addEventListener("navigate", (event) => {
  if (event.cancelable && hasUnsavedChanges()) {
    event.preventDefault();
  }
});
```

## 63: Why does fast navigation cause stale data in the UI?

If the user moves from page A to page B while A's request is still running, A's response can arrive after B's and overwrite the screen. The fix is to cancel the old request. With `fetch`, pass an `AbortSignal` from an `AbortController` and abort it when the next navigation starts. Routers such as React Router do this for loaders automatically.

## 64: What is route preloading?

Preloading downloads a route's code or data before the user clicks. A common method is to start the dynamic import when the user hovers or focuses a link. Bundlers also support hints, such as `/* webpackPrefetch: true */` in webpack. This makes the next navigation feel instant.

```js
const link = document.querySelector('a[href="/reports"]');
link.addEventListener(
  "pointerenter",
  () => {
    import("./pages/Reports.js");
  },
  { once: true },
);
```

## 65: How does Angular preload lazy routes?

Pass a preloading strategy to `withPreloading`. `PreloadAllModules` loads every lazy route in the background after the first render. Write your own `PreloadingStrategy` to load only some routes, for example those linked from the current page.

```ts
import {
  provideRouter,
  withPreloading,
  PreloadAllModules,
} from "@angular/router";

provideRouter(routes, withPreloading(PreloadAllModules));
```

## 66: How do you show a pending state during navigation in React Router?

`useNavigation()` returns the navigation state. Its `state` property is `'idle'`, `'loading'` or `'submitting'`, and it has the `location` being loaded. Use it to show a progress bar or to dim the old view while the next loader runs.

```jsx
import { useNavigation } from "react-router";

function TopBar() {
  const navigation = useNavigation();
  return navigation.state === "loading" ? <p>Loading...</p> : null;
}
```

## 67: How do you handle errors for one route without breaking the whole app?

Give the route an error element. React Router supports `errorElement` on a route, and the error renders inside the parent layout while the rest of the app keeps working. In Vue, you can use `onErrorCaptured` in a layout, and in Angular you can catch loading failures in a resolver or a guard and redirect to an error route.

## 68: What does document.startViewTransition do for routing?

It takes a snapshot of the old page, runs your callback that updates the DOM, then animates between the two snapshots. Wrap your route render in it to get a native crossfade or a shared element transition.

```js
function renderRoute(view) {
  if (!document.startViewTransition) {
    view();
    return;
  }
  document.startViewTransition(() => view());
}
```

## 69: How do you turn on view transitions in Angular?

Add `withViewTransitions()` to `provideRouter`. The router then wraps each navigation in `document.startViewTransition`. You can also name elements with the CSS `view-transition-name` property to make shared element transitions.

```ts
provideRouter(routes, withViewTransitions());
```

## 70: Why should you move focus after a route change?

A route change in a SPA does not move focus, so a keyboard user stays on the link they clicked, even when the page content changed. Move focus to the main heading or a container with `tabindex="-1"` after the new view renders. This keeps the next Tab press in the right place.

## 71: How do you set the document title for each route?

Vue Router lets you set `document.title` in a `beforeEach` or `afterEach` hook, using a `meta.title` value. Angular has a `title` property on each route and a `TitleStrategy` for custom logic. React Router supports a `handle` object per route, and you can read it with `useMatches()` and set the title in an effect.

```js
router.afterEach((to) => {
  document.title = to.meta.title ?? "My app";
});
```

## 72: How do you pass data between routes without putting it in the URL?

Use the router's location state. In React Router, `navigate('/checkout', { state: { cartId } })` and then `useLocation().state` in the target route. Angular's `router.navigate` accepts a `state` option, and the target can read it from `router.getCurrentNavigation()` or `history.state`. Location state lives in the history entry, so it survives Back and Forward but not a different browser session, so treat it as a convenience, not as a source of truth.

## 73: How do you handle form submits as navigations?

Forms that use `GET` put their fields into the query string, so the URL can carry filter state. For `POST` forms, the router or a server action handles the request and then redirects. With the Navigation API, a form submit fires a `navigate` event, so the same listener can handle it. Use `event.formData` to read the submitted fields.

## 74: How do you use hash routing in React Router?

Use `createHashRouter` instead of `createBrowserRouter`. The routes stay the same, and the router reads the path from the hash.

```jsx
import { createHashRouter, RouterProvider } from "react-router";

const router = createHashRouter([{ path: "/", element: <Home /> }]);

export default function App() {
  return <RouterProvider router={router} />;
}
```

## 75: When would you use createMemoryRouter in a React test?

Use it when you need to start the app at a specific path without a browser. Pass `initialEntries` to set the starting URL and render the router under test. It lets you check guards, loaders and redirects in Jest or Vitest without touching the real URL.

```jsx
import { createMemoryRouter, RouterProvider } from "react-router";

const router = createMemoryRouter(routes, { initialEntries: ["/users/42"] });
render(<RouterProvider router={router} />);
```

## 76: How do you test a Vue Router setup without a browser URL?

Create the router with `createMemoryHistory()` and push the starting path before mounting. Then `await router.isReady()` and assert on `router.currentRoute.value`. Guards run in tests exactly as they do in the app.

```js
const router = createRouter({ history: createMemoryHistory(), routes });
router.push("/users/42");
await router.isReady();
```

## 77: How do you reset component state when only a route param changes?

Components often keep state when the param changes, because the same component instance stays mounted. Force a remount with a key. In React, use `key={id}` on the element. In Vue, use `:key="$route.fullPath"` on `<RouterView>`. Angular reuses the component by default, so either handle the param stream or write a custom `RouteReuseStrategy`.

## 78: What is a request waterfall in nested routes and how do you avoid it?

A waterfall happens when a parent loader finishes before a child loader starts, even though neither depends on the other. The fix is to start the independent requests in parallel. In React Router, loaders for the matched route chain already run in parallel. Make sure each loader starts its own fetch without awaiting another route's data.

## 79: What is the cost of many small chunks in route-based code splitting?

Each chunk is a network request, and the browser must parse and run each one. Too many tiny chunks can slow the first navigation more than a few larger ones. Group routes that users visit together, and share common code in one vendor chunk. Measure with your bundler's report before splitting further.

## 80: What happens when router.push fails in Vue Router?

Since Vue Router 4, `push` returns a promise that resolves to a navigation failure or `undefined` when the navigation succeeds. Failures include cancelled navigations and redirects. Check them with `isNavigationFailure` from `vue-router`, so a cancelled navigation is not logged as an error.

```js
import { isNavigationFailure, NavigationFailureType } from "vue-router";

const failure = await router.push("/admin");
if (isNavigationFailure(failure, NavigationFailureType.aborted)) {
  console.log("Navigation was blocked by a guard");
}
```

## 81: When should you use navigation.updateCurrentEntry?

Use it to save small UI state on the current history entry without creating a new one. For example, a filter panel can store its open state, so Back and refresh restore it. Keep the stored state small, because it is kept in the history entry.

```js
navigation.updateCurrentEntry({ state: { panelOpen: true } });
```

## 82: How does client-side routing affect SEO?

Search engines can run JavaScript, but they may index routes later than static HTML. Each route needs its own title, meta description and canonical link in the first response, not only after JavaScript runs. Use server rendering or prerendering for public routes, and list every public URL in a sitemap.

## 83: How should you set a canonical link for each route?

Render a `<link rel="canonical">` tag in the head for each route, pointing to the preferred URL without tracking parameters. With SSR, put it in the server response. In a pure SPA, search engines that read the rendered DOM can see it, but this is less reliable than server output.

## 84: How do you send analytics page views in a SPA?

Send the page view on each route change, not only on the first load. Vue Router uses `router.afterEach`. Angular listens to `NavigationEnd` from the router events. The Navigation API can use a `navigate` listener, and it can read the final URL once the navigation finishes.

## 85: What are the Angular router events?

Angular emits, among others, `NavigationStart`, `RoutesRecognized`, `GuardsCheckStart`, `ResolveStart`, `NavigationEnd`, `NavigationCancel` and `NavigationError`. Subscribe to `router.events` and check the type with `instanceof`. Use `NavigationEnd` for page views and `NavigationError` to show a failure message.

```ts
router.events.subscribe((event) => {
  if (event instanceof NavigationEnd) {
    trackPageView(event.urlAfterRedirects);
  }
});
```

## 86: Why do trailing slashes matter for routing?

`/about` and `/about/` may point to the same page, but they are different URLs for caching, analytics and canonical links. Pick one style and redirect the other. Static hosts often have their own setting for this. Keep the router and the host consistent, or the same page can get two addresses.

## 87: How should you handle special characters in route params?

Encode values when you build a URL, and decode them when you read them. Use `encodeURIComponent` for a single segment, because it also encodes slashes. Routers usually decode params for you, but decoding twice can corrupt values such as `%2F` or a plus sign.

```js
const slug = "shoes & boots/kids";
const url = `/categories/${encodeURIComponent(slug)}`; // /categories/shoes%20%26%20boots%2Fkids
```

## 88: How do you keep existing query parameters when you change one?

Copy the current query and override only the key you change. In Vue Router, spread `route.query` into the `query` option. In React Router, copy `searchParams` from `useSearchParams` before calling `setSearchParams`. Without this, filters get lost when the user changes the page number.

```js
router.push({ query: { ...route.query, page: 2 } });
```

## 89: How do you attach extra data to a route?

Use the route metadata field: `meta` in Vue Router, `data` in Angular, and `handle` in React Router. Read it in guards, layouts or the title logic. This keeps rules such as `requiresAuth` in one place instead of spreading checks across components.

```ts
// Angular
{ path: 'admin', component: AdminComponent, data: { role: 'admin' } }
```

## 90: How do you handle a chunk load error inside a lazy route?

Wrap the dynamic import in a retry helper and show an error state if it still fails. In React, a failed `lazy` import throws during render, so an error boundary or `errorElement` catches it. Vue's async components also support an `onError` callback through `defineAsyncComponent`.

## 91: Should a query string change keep the scroll position?

Usually yes. Filters, sorting or paging change the data but not the page the user is reading, so resetting to the top is annoying. Use `replace` for these updates, and keep the scroll position unless the page content changed a lot. In React Router, pass `preventScrollReset: true` in the options of `setSearchParams`.

## 92: How do you redirect back to the original page after login?

Store the target URL in the redirect to the login page, then read it after login and navigate there. Check that the value is a path on your own site, otherwise an attacker can use your login page as an open redirect.

```js
function safeReturnPath(value) {
  return typeof value === "string" &&
    value.startsWith("/") &&
    !value.startsWith("//")
    ? value
    : "/";
}
```

## 93: What is a pathless layout route?

A layout route has no path segment of its own. It wraps child routes with shared UI, such as a sidebar or a guard, without adding to the URL. React Router routes without a `path` act as layouts. Angular uses a route with `component` and `children` but no `path`. Vue Router routes always need a path, so use a parent route with a shared path prefix instead.

## 94: How do you handle 404, 403 and redirect cases differently?

Use a 404 page for unknown URLs, and a 403 or "access denied" view for known URLs the user cannot open, so the user knows the page exists. Redirect to login for missing sessions. Keep these cases separate in your route table, instead of sending everything to one error page.

## 95: What is a modal route or background location?

A modal route shows a view on top of the current page while the URL changes. Store the page the user came from in the location state, render it behind the modal, and render the modal from the new URL. Closing the modal goes back to the stored page. This keeps the modal shareable, because a direct visit to the URL shows the full page.

```jsx
navigate(`/photos/${id}`, { state: { backgroundLocation: location } });
```

## 96: What does keep-alive do with router-view in Vue?

Wrapping `<RouterView>` in `<KeepAlive>` keeps the inactive components in memory instead of destroying them. The user's scroll position, form inputs and component state stay when they return. Use `include` or `max` to limit what is kept, because cached components use memory.

## 97: What is RouteReuseStrategy in Angular?

It decides whether Angular destroys a routed component or keeps it when the user leaves the route. The default destroys it. Write a custom strategy to cache components for routes such as list pages, so going back restores the previous view. Always limit the cache, or memory grows with every visit.

## 98: How do you update the URL when a user types in a search box?

Debounce the input so the router is updated after the user pauses, and use `replace` so typing does not fill the Back history. Keep the input value in local state, and sync it from the URL when the URL changes from outside, such as Back or a shared link.

## 99: Can changing the URL too often cause problems?

Yes. Each `push` adds a history entry, so a search box that pushes on every keystroke makes Back useless. Some browsers also limit how many `pushState` calls happen in a short time and show errors. Use `replace` for frequent updates and `push` only for steps the user should be able to go back to.

## 100: When should you use the Navigation API directly instead of a framework router?

Use it directly for small apps, widgets or micro frontends that need only to intercept navigations and render a few views. Framework routers add matching, nested layouts, guards and loaders, and are better for most large apps. Many teams use a framework router with the Navigation API underneath, when it is available, so the framework gets one place to observe navigations.

# Advanced Questions (101-150)

## 101: How does event.intercept behave when more than one navigate listener runs?

Every listener receives the same `navigate` event object, so any of them can call `event.intercept()`. The browser combines the handlers that were registered, and the navigation waits until all of them finish. Keep listeners small, with one clear owner for each route, and check `event.canIntercept` and `event.destination` before you intercept.

## 102: How would you build a minimal router on the Navigation API?

Listen to `navigate`, match the destination path with a table of patterns, and call `event.intercept()` with a handler that renders the matched view. Use `event.signal` for cancellation. Return early for cross-origin or non-intercept cases. The skeleton is short, but matching, errors and scroll handling add most of the real work.

```js
const routes = [
  { pattern: new URLPattern({ pathname: "/" }), render: renderHome },
  { pattern: new URLPattern({ pathname: "/users/:id" }), render: renderUser },
];

navigation.addEventListener("navigate", (event) => {
  if (!event.canIntercept) return;
  const url = event.destination.url;
  const route = routes.find((r) => r.pattern.test(url));
  if (!route) return;

  event.intercept({
    async handler() {
      const params = route.pattern.exec(url).pathname.groups;
      await route.render(params, { signal: event.signal });
    },
  });
});
```

`renderHome` and `renderUser` are placeholders for your own functions.

## 103: What is URLPattern and how do you use it?

URLPattern is a browser API that matches URLs against a pattern with named groups. You build it with `new URLPattern(input, baseURL)`, where the input can be a string or an object with `pathname`, `search`, `hash`, `hostname` and other parts. `test()` returns a boolean and `exec()` returns the groups or `null`. Chrome and Edge support it from 95 and Firefox from 142. Safari support has been reported inconsistently, so check the current MDN browser table, or use a polyfill, before you rely on it.

```js
const pattern = new URLPattern({ pathname: "/users/:id" });

pattern.test("https://example.com/users/42"); // true
const match = pattern.exec("https://example.com/users/42");
console.log(match.pathname.groups.id); // "42"
```

## 104: How is URLPattern different from a regular expression route match?

A regular expression matches the full string, so you must escape special characters and write the group names yourself. URLPattern understands URL parts, so `:id` matches one path segment, and it has separate handling for the protocol, host, path, search and hash. It also resolves relative patterns against a base URL. Regular expressions still work when you need a pattern URLPattern cannot express.

## 105: How do you use a base URL with URLPattern?

Pass the base as the second argument, or put `baseURL` in the init object. The pattern then matches only URLs under that base, which is useful when the app lives under a sub path.

```js
const pattern = new URLPattern("users/:id", "https://example.com/app/");

pattern.test("https://example.com/app/users/7"); // true
```

## 106: How do route ranking and ambiguous routes affect correctness?

When two patterns can match the same URL, the router must pick one in a predictable way. `/files/:name` and `/files/*` overlap, and a wrong choice can show the wrong view or skip a guard. Use ranking rules that are documented and test them. Avoid patterns that overlap unless the order is clear, and add a test per important URL.

## 107: How do startTransition and useTransition help with route changes in React?

Route updates that trigger slow renders can freeze the current screen. Wrapping the state update in `startTransition` tells React the update can be interrupted, so the old view stays responsive while the new one renders. React Router supports this with the `future.v7_startTransition` flag in v6, and it is the default behavior in later versions. Use `useTransition` in your own code for the same effect.

## 108: How does Suspense change what the user sees during a navigation?

Without transitions, a suspended route can show its fallback right away, replacing the screen the user was looking at. With a transition, React keeps the previous screen until the new content is ready. Design fallbacks for the first load and for later navigations separately, because the user expects different behavior in each case.

## 109: How do you invalidate prefetched data when the user changes it?

Treat prefetch results as cache entries with a key and a time limit. After a mutation, remove or refresh the entries that depend on it. In React Router, a successful action revalidates the active loaders automatically. For prefetched data that is not active, mark it stale and refetch when the route opens.

## 110: How do you recover from a deployment that removed lazy chunks?

Keep a copy of the previous build for a short time, retry the failed import once after a short delay, and if it still fails, reload the page once so the browser gets the new `index.html`. Guard the reload with a flag in `sessionStorage` to prevent a loop. Show a message when the user is in the middle of a form, so they do not lose data.

## 111: How does a service worker affect navigation requests?

A service worker can answer navigation requests itself. A common setup returns the cached app shell for any navigation that is not a real file, which makes the SPA work offline. Navigation preload lets the browser start the network request while the service worker boots. Keep the shell small, and make sure cache versions match the deployed build.

```js
self.addEventListener("fetch", (event) => {
  if (event.request.mode !== "navigate") return;
  event.respondWith(
    fetch(event.request).catch(() => caches.match("/index.html")),
  );
});
```

## 112: How does routing work during server rendering?

The server matches the request URL to a route, runs the loaders or resolvers, and renders the HTML. In React Router this uses `createStaticHandler` and `StaticRouterProvider`. The browser then hydrates the same route tree. If the server and client match different routes or load different data, you see hydration warnings, so both sides must use the same route definitions.

## 113: What is streaming with route-level data?

The server sends the HTML shell first, then fills in slower sections when their data is ready. React Router supports deferred loader data with `defer` in older versions and streaming with `Await` and `Suspense`. The user sees the page sooner, but the loader must not block on the slow part, or the streaming benefit is lost.

## 114: How do you prevent an open redirect in a router?

Validate every redirect target taken from the URL, such as a `next` or `returnTo` parameter. Allow only paths on your own origin, reject protocol-relative values like `//evil.example`, and reject absolute URLs unless they are on an allow list. Parse the value with `new URL(value, location.origin)` and compare the origin before navigating.

```js
function isSafeRedirect(value) {
  try {
    const url = new URL(value, location.origin);
    return url.origin === location.origin;
  } catch {
    return false;
  }
}
```

## 115: What XSS risks come from route parameters and the hash?

Values from the URL are user controlled. Rendering them with `innerHTML` or inside `href` attributes can run script, for example with a `javascript:` URL. Render params as text, validate them against an expected format, and reject unsafe URL schemes before you set an `href`. Frameworks escape text by default, but `dangerouslySetInnerHTML` and `v-html` bypass that protection.

## 116: Why should you keep tokens and secrets out of the URL?

URLs appear in browser history, server logs, proxies, analytics tools and the `Referer` header sent to other sites. A token in a query string can leak through any of these. Send secrets in headers or cookies, and use one-time codes that expire quickly when a link must carry a value, such as a password reset.

## 117: How do you avoid memory leaks in a long running SPA?

Remove every listener that a route adds when the route unmounts. Abort in-flight fetches, clear timers and unsubscribe from router events. With the Navigation API, call `removeEventListener` for `navigate` and `currententrychange` in your cleanup code. Leaks usually show up as growing memory after many navigations, so test with repeated visits to the same routes.

## 118: How do you find and fix a navigation waterfall?

Use the browser's network timeline and the router's events to see the order of chunk downloads, loaders and API calls. A waterfall shows as one request starting only after another finishes. Fix it by preloading chunks on hover, starting independent requests in parallel, and moving shared data to the parent route so children do not refetch it.

## 119: How do you keep a route table manageable with hundreds of routes?

Split the route table by feature and let each feature export its own routes. Use lazy loading for each feature, and generate typed route helpers from one source of truth. Avoid heavy matching logic in the router by using simple static prefixes. Check the matching cost in a test that resolves many URLs.

## 120: How do you get typed routes end to end in TypeScript?

Put the route paths and params in one typed object, and build links and navigation calls from it. Compile-time checks then reject a link to a route that does not exist or a missing param. Some routers, such as TanStack Router, generate these types from the route tree. In other routers, write a small helper that maps a path to its params type.

```ts
const paths = {
  user: (id: number) => `/users/${id}`,
  report: (year: number) => `/reports/${year}`,
} as const;

// link to /users/42
const link = paths.user(42);
```

## 121: How do you give nested layouts independent loading states?

Put each slow data source in its own nested route, and render each child with its own `Suspense` boundary or pending indicator. The parent layout then shows right away and each panel fills in when its data arrives. Avoid one big loader in the top route, because it blocks the whole screen.

## 122: What are parallel routes or named outlets?

Parallel routes render more than one route at the same time in one layout, such as a main view and a side panel. Each slot has its own outlet and its own route state. Vue Router supports this with named views, where `<RouterView name="sidebar" />` renders a separate component. Angular has named outlets, and Next.js has parallel routes in the App Router.

## 123: What are auxiliary routes in Angular?

Auxiliary routes are named outlets that live in the same URL. They use the `(outlet:route)` syntax, such as `/inbox(popup:compose)`. The main outlet and the auxiliary outlet change independently. Use them for panels that should keep their own route, such as a chat window, while the main view changes.

## 124: What happens when a new navigation starts while a guard is still pending in Vue Router?

The newer navigation cancels the older one. Vue Router marks the earlier navigation as aborted, so its guards stop affecting the route, and the app ends up on the latest target. Guards that call slow APIs must check that the navigation still matches what they started with, or they can apply stale results.

## 125: How do canMatch and canActivate differ in Angular?

`canMatch` runs during route matching, before the router loads the lazy module. If it returns false, the router tries the next route, and the lazy code is never downloaded. `canActivate` runs after the route matches, so the module is already loaded. Use `canMatch` to pick between two lazy features for the same path, such as one for admins and one for users.

```ts
export const routes: Routes = [
  {
    path: "dashboard",
    canMatch: [isAdminGuard],
    loadChildren: () =>
      import("./admin/admin.routes").then((m) => m.ADMIN_ROUTES),
  },
  {
    path: "dashboard",
    loadChildren: () => import("./user/user.routes").then((m) => m.USER_ROUTES),
  },
];
```

## 126: How do canMatch guards help with feature flags?

They let you choose a route by a runtime condition before any code loads. A guard reads the feature flag, and the router matches the route that the flag allows. Users who never see the feature never download its code. Keep the check synchronous or fast, because it runs during matching.

## 127: What edge cases break Back button handling?

Opening a page in a new tab has no Back history. A user who lands on your app from another site presses Back and leaves the app, which may be surprising if you replaced the first entry. Calling `history.back()` when there is no previous entry does nothing. Check `navigation.canGoBack` with the Navigation API before adding your own "back" button, and fall back to a known route if it is false.

## 128: How do you scroll to an anchor when the target loads late?

The browser scrolls to a fragment when the element exists, but lazy content may render later, so the scroll does nothing. Retry the scroll after the content is ready, or use `IntersectionObserver` to wait for the target. Frameworks differ here, so test the anchor after a full navigation, not only after a fast local render.

```js
function scrollToHash(hash) {
  const id = decodeURIComponent(hash.slice(1));
  const find = () => document.getElementById(id);
  const el = find();
  if (el) return el.scrollIntoView();

  const observer = new MutationObserver(() => {
    const target = find();
    if (target) {
      observer.disconnect();
      target.scrollIntoView();
    }
  });
  observer.observe(document.body, { childList: true, subtree: true });
}
```

## 129: What should you watch for with the View Transitions API in routing?

Wait for the returned `finished` promise before you start the next navigation, or the old and new snapshots can overlap. Keep the transition short, and respect `prefers-reduced-motion` by turning off the animation in CSS. Shared element names must be unique on the page, so a list of many items needs a generated name per item.

```js
const transition = document.startViewTransition(() => renderPage());
await transition.finished;
```

## 130: How do you announce route changes to screen reader users?

Update `document.title` and move focus to the new page heading, so the screen reader reads the new page. For status messages that are not in the focus target, use a live region with `aria-live="polite"`. Test with a real screen reader, because a title change alone is not always announced.

## 131: How do you refresh loader data after a form action in React Router?

After an action succeeds, React Router revalidates the loaders of the active routes, so the page shows fresh data without extra code. Use `useFetcher` for actions that should not change the URL, such as a like button. For data outside the router, call `revalidator.revalidate()` from `useRevalidator`.

## 132: Why do loaders sometimes return old data after a mutation?

Usually the mutation went to a different API than the loader reads, or a cache outside the router still holds the old value. Check the cache keys, and make the action update or invalidate the same source. Optimistic updates can hide this, so roll back the optimistic value when the request fails.

## 133: How do you show a confirm dialog before leaving with the Navigation API?

The `navigate` handler is synchronous, so you cannot wait for a dialog inside it. Cancel the navigation with `event.preventDefault()`, show the dialog, and when the user confirms, call `navigation.navigate()` again with the same destination and a flag that tells your listener to let it through. Also handle the case where the user traverses history, because those navigations can be cancelled only in some situations.

```js
let allowNext = false;

navigation.addEventListener("navigate", (event) => {
  if (allowNext) {
    allowNext = false;
    return;
  }
  if (event.cancelable && hasUnsavedChanges()) {
    event.preventDefault();
    showConfirm().then((ok) => {
      if (ok) {
        allowNext = true;
        navigation.navigate(event.destination.url, { history: "push" });
      }
    });
  }
});
```

## 134: When does a navigation not go through the same document?

Links to another origin, to a file download, or to a page of a multi-page site load a new document. The `navigate` event may still fire, but `event.canIntercept` is false, so you cannot render the page yourself. Same-origin navigations inside your app stay in the same document and can be intercepted. Check `canIntercept` before you assume a navigation will reach your handler.

## 135: How do you split routing ownership in a micro frontend setup?

One shell app owns the top-level routes and the browser history. Each micro frontend owns a prefix, such as `/billing/*`, and mounts its own router inside that prefix. Agree on the prefix list in one place, and avoid two routers listening to the same navigations and rewriting the URL. Share the current location through a small interface, not through direct history calls.

## 136: How do you move an existing History API router to the Navigation API?

Start with feature detection, and use the Navigation API only when it exists. Keep the old `popstate` listener for browsers without support. Move one route type at a time, such as page views first, and test Back, Forward, reload and link clicks in each browser you support. Remove the old path after the new one has run in production for a while.

## 137: How do you debug a race between a loader and the rendered component?

Log the route key, the loader start and end times, and the param value the component reads. A race appears when the component renders with the previous param while the loader already returned the new one, or the other way around. Read data from the router's loader result, not from a separate global variable, so both always match the same navigation.

## 138: How do you design URLs as state?

Put the state a user would share in the URL: filters, sorting, selected tab and the current item. Keep names stable and short, and validate every value when it is read, because old links must still work after a change. Version the URL schema if a change would break saved links, and map old keys to new ones with a redirect.

## 139: How do route loaders and client caches like TanStack Query or SWR fit together?

A loader can start the fetch and return a promise, and the cache can store the result for the component to read later. Use `queryClient.ensureQueryData` or a similar call inside the loader, so the cache is filled before render. Then the component reads from the cache and does not show a loading state for data already fetched.

## 140: What causes hydration mismatches related to routing?

The server and client can disagree on the base path, the trailing slash setting, the locale, or the time zone of a date in the URL. They can also match different routes if the route tables differ. Make the base path and route definitions shared code, and keep time and locale logic out of the first render, or the markup will not match.

## 141: How do server rewrites and client routes work together?

A CDN or server rule can rewrite a path to `index.html`, redirect a locale prefix, or serve a static file for a known path. The client router then handles everything the server did not match. Keep the server rules small and documented. If both layers handle the same path, the user may get a redirect loop or a stale page.

## 142: How do you design routes for multiple languages?

Put the locale in a path prefix, such as `/fr/products`, and detect the default from the browser only for the first visit. When the user switches language, keep the same path and change the prefix. Add `hreflang` links for each language version so search engines show the right page to each user.

## 143: How do you test navigation in end-to-end tests?

Click the link as a user does, then wait for the URL and a stable element of the new page, not a fixed delay. Test guards by visiting a protected URL while logged out and checking the redirect target. Playwright's `expect(page).toHaveURL()` retries until the URL matches, which avoids flaky tests.

```js
await page.getByRole("link", { name: "Settings" }).click();
await expect(page).toHaveURL(/\/settings$/);
await expect(page.getByRole("heading", { name: "Settings" })).toBeVisible();
```

## 144: What steps does Angular run for each navigation?

Angular parses the URL, recognizes the matching routes, runs `canMatch` guards, loads lazy modules, runs `canDeactivate` and `canActivateChild` and `canActivate` guards, runs resolvers, and then activates the components. Each step can cancel or redirect the navigation. Knowing the order helps you decide where to put a check, such as a fast auth check before a slow resolver.

## 145: What is the full order of Vue Router resolution?

Vue Router runs `beforeRouteLeave` in the components being left, then global `beforeEach`, then `beforeRouteUpdate` in reused components, then route-level `beforeEnter`, then it resolves async route components, then `beforeRouteEnter` in the entered components, then global `beforeResolve`. After the navigation is confirmed, it runs the `afterEach` hooks and updates the DOM. A redirect restarts the whole sequence with the new target.

## 146: How does React Router run matching, loaders and actions for one navigation?

It matches the URL to a branch of nested routes, then runs the loaders of the matched routes in parallel. For a form submit, it runs the action first, then revalidates the loaders of the active routes. Each navigation tracks its own state, so a newer navigation cancels the older one's pending loaders through the request signal.

## 147: How do you keep route matching fast with many routes?

Most routers match in a linear scan that is fast for a few hundred routes. For large tables, group routes by their first static segment, so only one group is checked per navigation. Measure before optimizing, because matching is rarely the bottleneck compared with chunk downloads and data fetching.

## 148: A user says that Back after opening a modal goes to the wrong page. How do you debug it?

Check whether the modal changed the URL with `pushState` or `navigate` and whether it also stores the background location. If the modal pushed a new entry, Back closes the modal and shows the earlier URL, which is correct. If it replaced the entry, Back skips the page the user came from. Print `navigation.entries()` or `history.state` on each step to see the real stack.

## 149: The app works locally but a refresh returns 404 in production behind a CDN. What do you check?

First, confirm the CDN or static host has a rewrite rule that returns `index.html` for unknown paths. Check that the base path in the build matches the public path, because a wrong base points asset URLs to the wrong folder. Look at the response status and headers in the browser network panel, and check whether a cache is serving an old 404 for the path.

## 150: How would you design routing for a dashboard with tabs, filters and shareable views?

Put the active tab and the filters in the URL, so a link opens the same view. Use nested routes for the tabs so each tab loads its own data and code, and keep filter changes as `replace` updates to avoid cluttering history. Validate every URL value at the boundary, preserve scroll and focus, and add a fallback for invalid values. The trade-off is more URL work up front, but the result is easy to share, test and bookmark.
