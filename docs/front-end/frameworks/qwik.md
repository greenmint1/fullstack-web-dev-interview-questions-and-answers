# Qwik Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers: 50 easy, 50 moderate and 50 advanced. The answers target Qwik v1 (the 1.x line, the current stable release) and Qwik City, its router and full-stack layer. Where Qwik v2 changes a package name or behavior, the answer says so.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Qwik?](#1-what-is-qwik)
- [2: What is resumability, and how is it different from hydration?](#2-what-is-resumability-and-how-is-it-different-from-hydration)
- [3: What does the $ suffix mean in Qwik?](#3-what-does-the--suffix-mean-in-qwik)
- [4: What is component$?](#4-what-is-component)
- [5: How do you create a new Qwik project?](#5-how-do-you-create-a-new-qwik-project)
- [6: What do the common npm scripts do in a Qwik project?](#6-what-do-the-common-npm-scripts-do-in-a-qwik-project)
- [7: How do you keep local state with useSignal?](#7-how-do-you-keep-local-state-with-usesignal)
- [8: When do you use useStore instead of useSignal?](#8-when-do-you-use-usestore-instead-of-usesignal)
- [9: How do you bind an input to state?](#9-how-do-you-bind-an-input-to-state)
- [10: How do you handle events in Qwik?](#10-how-do-you-handle-events-in-qwik)
- [11: Why can event handlers capture only some values from the surrounding code?](#11-why-can-event-handlers-capture-only-some-values-from-the-surrounding-code)
- [12: How do you pass props and type them?](#12-how-do-you-pass-props-and-type-them)
- [13: What is Slot and how is it used?](#13-what-is-slot-and-how-is-it-used)
- [14: How do you render a list?](#14-how-do-you-render-a-list)
- [15: How do you render something conditionally?](#15-how-do-you-render-something-conditionally)
- [16: Does Qwik use class or className for CSS classes?](#16-does-qwik-use-class-or-classname-for-css-classes)
- [17: What is useTask$?](#17-what-is-usetask)
- [18: What is useVisibleTask$?](#18-what-is-usevisibletask)
- [19: What is the difference between useTask$ and useVisibleTask$?](#19-what-is-the-difference-between-usetask-and-usevisibletask)
- [20: What is useComputed$?](#20-what-is-usecomputed)
- [21: What is a QRL?](#21-what-is-a-qrl)
- [22: What is noSerialize for?](#22-what-is-noserialize-for)
- [23: How do you know whether code runs on the server or in the browser?](#23-how-do-you-know-whether-code-runs-on-the-server-or-in-the-browser)
- [24: What is Qwik City?](#24-what-is-qwik-city)
- [25: How does file-based routing work in Qwik City?](#25-how-does-file-based-routing-work-in-qwik-city)
- [26: What is layout.tsx?](#26-what-is-layouttsx)
- [27: How do you create a dynamic route?](#27-how-do-you-create-a-dynamic-route)
- [28: What is a catch-all route?](#28-what-is-a-catch-all-route)
- [29: How do you navigate with a link?](#29-how-do-you-navigate-with-a-link)
- [30: How do you navigate from code?](#30-how-do-you-navigate-from-code)
- [31: How do you set the page title and meta tags?](#31-how-do-you-set-the-page-title-and-meta-tags)
- [32: What is routeLoader$?](#32-what-is-routeloader)
- [33: How do you read loader data in a component?](#33-how-do-you-read-loader-data-in-a-component)
- [34: What is routeAction$ and how is it different from routeLoader$?](#34-what-is-routeaction-and-how-is-it-different-from-routeloader)
- [35: How do you submit a form to a route action?](#35-how-do-you-submit-a-form-to-a-route-action)
- [36: How do you read the result of an action?](#36-how-do-you-read-the-result-of-an-action)
- [37: What is middleware in Qwik City?](#37-what-is-middleware-in-qwik-city)
- [38: What is an endpoint in Qwik City?](#38-what-is-an-endpoint-in-qwik-city)
- [39: How do you set cache headers for a page?](#39-how-do-you-set-cache-headers-for-a-page)
- [40: How do you redirect the user from a loader?](#40-how-do-you-redirect-the-user-from-a-loader)
- [41: How do you return an error page from a loader?](#41-how-do-you-return-an-error-page-from-a-loader)
- [42: How do you share state between components without passing props?](#42-how-do-you-share-state-between-components-without-passing-props)
- [43: How do you get a reference to a DOM element?](#43-how-do-you-get-a-reference-to-a-dom-element)
- [44: How do you add styles to a component?](#44-how-do-you-add-styles-to-a-component)
- [45: How do you read environment variables on the server?](#45-how-do-you-read-environment-variables-on-the-server)
- [46: What is useLocation?](#46-what-is-uselocation)
- [47: What does the qwikVite plugin do?](#47-what-does-the-qwikvite-plugin-do)
- [48: What is an adapter in Qwik City?](#48-what-is-an-adapter-in-qwik-city)
- [49: What is the difference between SSR and static site generation in Qwik City?](#49-what-is-the-difference-between-ssr-and-static-site-generation-in-qwik-city)
- [50: Can you use a React or Vue component inside Qwik?](#50-can-you-use-a-react-or-vue-component-inside-qwik)

### Moderate Questions (51-100)

- [51: How do you validate form input in a route action?](#51-how-do-you-validate-form-input-in-a-route-action)
- [52: Where does a routeLoader$ run during client-side navigation?](#52-where-does-a-routeloader-run-during-client-side-navigation)
- [53: What happens when a form is submitted with JavaScript turned off?](#53-what-happens-when-a-form-is-submitted-with-javascript-turned-off)
- [54: How do you load data that depends on search parameters, such as pagination?](#54-how-do-you-load-data-that-depends-on-search-parameters-such-as-pagination)
- [55: How do you set and read cookies?](#55-how-do-you-set-and-read-cookies)
- [56: How do you protect a set of routes with login?](#56-how-do-you-protect-a-set-of-routes-with-login)
- [57: What is server$ and when do you use it?](#57-what-is-server-and-when-do-you-use-it)
- [58: What rules apply to values captured by a server$ function?](#58-what-rules-apply-to-values-captured-by-a-server-function)
- [59: What is the difference between server$ and routeAction$?](#59-what-is-the-difference-between-server-and-routeaction)
- [60: How do you show loading, success and error states for a slow async call?](#60-how-do-you-show-loading-success-and-error-states-for-a-slow-async-call)
- [61: How does useResource$ differ from routeLoader$?](#61-how-does-useresource-differ-from-routeloader)
- [62: How do you debounce an input in Qwik?](#62-how-do-you-debounce-an-input-in-qwik)
- [63: What is the cleanup function in useTask$?](#63-what-is-the-cleanup-function-in-usetask)
- [64: How do you listen to window or document events?](#64-how-do-you-listen-to-window-or-document-events)
- [65: Does the component function run again when state changes?](#65-does-the-component-function-run-again-when-state-changes)
- [66: How do you run code once in the browser after the component mounts?](#66-how-do-you-run-code-once-in-the-browser-after-the-component-mounts)
- [67: How do you load a heavy browser library only when needed?](#67-how-do-you-load-a-heavy-browser-library-only-when-needed)
- [68: How do you pass a callback from a parent to a child component?](#68-how-do-you-pass-a-callback-from-a-parent-to-a-child-component)
- [69: How do you add Tailwind CSS to a Qwik project?](#69-how-do-you-add-tailwind-css-to-a-qwik-project)
- [70: How do you share loader code between several route files?](#70-how-do-you-share-loader-code-between-several-route-files)
- [71: When do you choose routeLoader$ and when do you choose useResource$ for slow data?](#71-when-do-you-choose-routeloader-and-when-do-you-choose-useresource-for-slow-data)
- [72: How do you handle a missing page or an unknown route?](#72-how-do-you-handle-a-missing-page-or-an-unknown-route)
- [73: How do you call your own API endpoint from the browser?](#73-how-do-you-call-your-own-api-endpoint-from-the-browser)
- [74: What is the difference between a route action and an endpoint?](#74-what-is-the-difference-between-a-route-action-and-an-endpoint)
- [75: How do you deploy a Qwik City app to a Node.js server?](#75-how-do-you-deploy-a-qwik-city-app-to-a-nodejs-server)
- [76: How do you add a third-party analytics script?](#76-how-do-you-add-a-third-party-analytics-script)
- [77: How do you handle images for performance?](#77-how-do-you-handle-images-for-performance)
- [78: How do you build a multi-language site?](#78-how-do-you-build-a-multi-language-site)
- [79: How do you upload a file through a Qwik form?](#79-how-do-you-upload-a-file-through-a-qwik-form)
- [80: How do you test a Qwik component?](#80-how-do-you-test-a-qwik-component)
- [81: How do you test the logic inside a routeLoader$?](#81-how-do-you-test-the-logic-inside-a-routeloader)
- [82: How do you make a signal update that depends on the previous value?](#82-how-do-you-make-a-signal-update-that-depends-on-the-previous-value)
- [83: What is the difference between useSignal with an object and useStore?](#83-what-is-the-difference-between-usesignal-with-an-object-and-usestore)
- [84: How do you keep a large list fast?](#84-how-do-you-keep-a-large-list-fast)
- [85: How does a child component update a parent's state?](#85-how-does-a-child-component-update-a-parents-state)
- [86: How do you show an optimistic update in the UI?](#86-how-do-you-show-an-optimistic-update-in-the-ui)
- [87: How do you add a loading indicator for a form submit?](#87-how-do-you-add-a-loading-indicator-for-a-form-submit)
- [88: What happens to loader data after an action succeeds?](#88-what-happens-to-loader-data-after-an-action-succeeds)
- [89: How do you read a cookie on the client?](#89-how-do-you-read-a-cookie-on-the-client)
- [90: How do you handle errors in a route action?](#90-how-do-you-handle-errors-in-a-route-action)
- [91: How do you log requests and timings?](#91-how-do-you-log-requests-and-timings)
- [92: How do you set a timeout on a slow external API call inside a loader?](#92-how-do-you-set-a-timeout-on-a-slow-external-api-call-inside-a-loader)
- [93: How do you choose between a page-level head and a component-level head?](#93-how-do-you-choose-between-a-page-level-head-and-a-component-level-head)
- [94: How do you build an accessible button that calls a Qwik event?](#94-how-do-you-build-an-accessible-button-that-calls-a-qwik-event)
- [95: How do you read a value from a loader inside a nested child component?](#95-how-do-you-read-a-value-from-a-loader-inside-a-nested-child-component)
- [96: How do you use a third-party JavaScript library that touches the DOM?](#96-how-do-you-use-a-third-party-javascript-library-that-touches-the-dom)
- [97: What is the best place to store the result of an expensive computation?](#97-what-is-the-best-place-to-store-the-result-of-an-expensive-computation)
- [98: How do you handle cache invalidation for server data?](#98-how-do-you-handle-cache-invalidation-for-server-data)
- [99: How do you expose a generic JSON API from Qwik City?](#99-how-do-you-expose-a-generic-json-api-from-qwik-city)
- [100: How do you decide between Qwik City pages, endpoints, and client-only code?](#100-how-do-you-decide-between-qwik-city-pages-endpoints-and-client-only-code)

### Advanced Questions (101-150)

- [101: How does the optimizer decide where to split code?](#101-how-does-the-optimizer-decide-where-to-split-code)
- [102: What does Qwik write into the HTML for resumability?](#102-what-does-qwik-write-into-the-html-for-resumability)
- [103: How does an event handler run in the browser without the app being loaded?](#103-how-does-an-event-handler-run-in-the-browser-without-the-app-being-loaded)
- [104: What is qwikloader and why does its size matter?](#104-what-is-qwikloader-and-why-does-its-size-matter)
- [105: How does Qwik prefetch code before the user interacts?](#105-how-does-qwik-prefetch-code-before-the-user-interacts)
- [106: How does the signal system update the DOM?](#106-how-does-the-signal-system-update-the-dom)
- [107: What exactly does useTask$ subscribe to?](#107-what-exactly-does-usetask-subscribe-to)
- [108: What makes serialized state grow, and why does that matter?](#108-what-makes-serialized-state-grow-and-why-does-that-matter)
- [109: How do you reduce the state Qwik serializes?](#109-how-do-you-reduce-the-state-qwik-serializes)
- [110: How does Qwik City run a request from start to finish?](#110-how-does-qwik-city-run-a-request-from-start-to-finish)
- [111: In what order do middleware functions run?](#111-in-what-order-do-middleware-functions-run)
- [112: How does streaming work in Qwik City?](#112-how-does-streaming-work-in-qwik-city)
- [113: How do you cache rendered pages at the CDN?](#113-how-do-you-cache-rendered-pages-at-the-cdn)
- [114: How do you guard against cache leaks of private pages?](#114-how-do-you-guard-against-cache-leaks-of-private-pages)
- [115: What security risks come with server$ functions?](#115-what-security-risks-come-with-server-functions)
- [116: How do you protect form actions from cross-site request forgery?](#116-how-do-you-protect-form-actions-from-cross-site-request-forgery)
- [117: How does Qwik prevent cross-site scripting in templates?](#117-how-does-qwik-prevent-cross-site-scripting-in-templates)
- [118: How do you keep secrets out of the browser?](#118-how-do-you-keep-secrets-out-of-the-browser)
- [119: What do loader results expose to the client?](#119-what-do-loader-results-expose-to-the-client)
- [120: Why does resumability improve time to interactive?](#120-why-does-resumability-improve-time-to-interactive)
- [121: What can make the first interaction slow in a Qwik app?](#121-what-can-make-the-first-interaction-slow-in-a-qwik-app)
- [122: How do you measure the performance of a Qwik app?](#122-how-do-you-measure-the-performance-of-a-qwik-app)
- [123: What is the trade-off of many small chunks?](#123-what-is-the-trade-off-of-many-small-chunks)
- [124: How do you handle a third-party object that cannot be serialized?](#124-how-do-you-handle-a-third-party-object-that-cannot-be-serialized)
- [125: How does the Qwik update model differ from React's?](#125-how-does-the-qwik-update-model-differ-from-reacts)
- [126: How do you migrate a React component to Qwik?](#126-how-do-you-migrate-a-react-component-to-qwik)
- [127: How do you move a long-running job out of a request?](#127-how-do-you-move-a-long-running-job-out-of-a-request)
- [128: How do you pass per-request data from middleware to a loader?](#128-how-do-you-pass-per-request-data-from-middleware-to-a-loader)
- [129: What limits should you keep in mind for edge runtimes?](#129-what-limits-should-you-keep-in-mind-for-edge-runtimes)
- [130: How do you debug a serialization error?](#130-how-do-you-debug-a-serialization-error)
- [131: What changes between dev and production in the optimizer?](#131-what-changes-between-dev-and-production-in-the-optimizer)
- [132: Why is there no hydration mismatch problem in Qwik?](#132-why-is-there-no-hydration-mismatch-problem-in-qwik)
- [133: How do you handle stale data on a long-lived page?](#133-how-do-you-handle-stale-data-on-a-long-lived-page)
- [134: How do you deploy a new version without breaking users on old pages?](#134-how-do-you-deploy-a-new-version-without-breaking-users-on-old-pages)
- [135: Are QRL URLs a security boundary?](#135-are-qrl-urls-a-security-boundary)
- [136: How does Qwik handle the same loader being called for two routes?](#136-how-does-qwik-handle-the-same-loader-being-called-for-two-routes)
- [137: When is Qwik a poor fit?](#137-when-is-qwik-a-poor-fit)
- [138: What are the ecosystem trade-offs of Qwik?](#138-what-are-the-ecosystem-trade-offs-of-qwik)
- [139: What is the main difference in Qwik v2?](#139-what-is-the-main-difference-in-qwik-v2)
- [140: What other behavior changes does Qwik v2 bring?](#140-what-other-behavior-changes-does-qwik-v2-bring)
- [141: How do you handle a failing child component without breaking the whole page?](#141-how-do-you-handle-a-failing-child-component-without-breaking-the-whole-page)
- [142: How do you design a loader that covers several failure cases?](#142-how-do-you-design-a-loader-that-covers-several-failure-cases)
- [143: Scenario: a page must show personal data but also be fast to cache. How do you split it?](#143-scenario-a-page-must-show-personal-data-but-also-be-fast-to-cache-how-do-you-split-it)
- [144: Scenario: a user reports the first click on a button is slow on mobile. What do you check?](#144-scenario-a-user-reports-the-first-click-on-a-button-is-slow-on-mobile-what-do-you-check)
- [145: Scenario: a form submit works in dev but fails in production behind a proxy. What do you check?](#145-scenario-a-form-submit-works-in-dev-but-fails-in-production-behind-a-proxy-what-do-you-check)
- [146: Scenario: a list of 10,000 items is slow to render on a Qwik page. How do you fix it?](#146-scenario-a-list-of-10000-items-is-slow-to-render-on-a-qwik-page-how-do-you-fix-it)
- [147: Scenario: a search box fires too many requests. How do you reduce them?](#147-scenario-a-search-box-fires-too-many-requests-how-do-you-reduce-them)
- [148: Scenario: a page loads quickly but search engines see an empty page. What is wrong?](#148-scenario-a-page-loads-quickly-but-search-engines-see-an-empty-page-what-is-wrong)
- [149: Scenario: a team wants to add a heavy client-only editor to a Qwik site. How do you keep the rest fast?](#149-scenario-a-team-wants-to-add-a-heavy-client-only-editor-to-a-qwik-site-how-do-you-keep-the-rest-fast)
- [150: How do you decide whether a Qwik app is built the right way for its scale?](#150-how-do-you-decide-whether-a-qwik-app-is-built-the-right-way-for-its-scale)

---

# Easy Questions (1-50)

## 1: What is Qwik?

Qwik is a web framework from Builder.io. Its main idea is resumability: the server sends HTML plus a small amount of state, and the browser does not have to run the whole app again before it works. Code is split into small pieces that load only when a user does something, like clicking a button. Qwik City is the router and full-stack layer built on top of it.

## 2: What is resumability, and how is it different from hydration?

With hydration (used by React, Vue and Angular SSR), the browser downloads the component code, runs it again over the server HTML, and attaches event listeners. The page is not interactive until this finishes. With resumability, Qwik writes the state and listener references into the HTML. The browser picks up where the server stopped and runs only the code for the event the user triggers.

## 3: What does the $ suffix mean in Qwik?

The `$` marks a lazy-loading boundary. The optimizer, a build step, sees a call such as `component$`, `onClick$` or `useTask$`, moves the function inside into its own chunk, and replaces it with a QRL (a lazy reference). The browser downloads that chunk only when it needs to run the code. You write normal functions, and the build does the splitting.

```tsx
import { component$, useSignal } from "@builder.io/qwik";

export const Counter = component$(() => {
  const count = useSignal(0);
  return (
    <button onClick$={() => count.value++}>Clicked {count.value} times</button>
  );
});
```

## 4: What is component$?

`component$` declares a Qwik component. It takes a function that returns JSX and wraps it so the optimizer can lazy load it. A component is a plain function that runs once per instance, not a class. Props arrive as one object, and you can type them with a generic.

## 5: How do you create a new Qwik project?

Run `npm create qwik@latest` and follow the prompts. You can pick an empty starter or a starter with Qwik City routes. Then run `npm install` and `npm run dev` to start the local dev server.

## 6: What do the common npm scripts do in a Qwik project?

`npm run dev` starts the dev server with hot reload. `npm run build` makes the production client and server output. `npm run preview` serves that production build on your machine so you can test it. `npm run qwik add` adds an integration, such as a deployment adapter.

## 7: How do you keep local state with useSignal?

`useSignal` creates a reactive box. You read and write the value through `.value`. When the value changes, only the parts of the template that use it update.

```tsx
import { component$, useSignal } from "@builder.io/qwik";

export default component$(() => {
  const count = useSignal(0);
  return <button onClick$={() => count.value++}>{count.value}</button>;
});
```

## 8: When do you use useStore instead of useSignal?

Use `useStore` when you have an object with several related fields, such as a form or a cart. It returns a reactive object, so you read and write fields directly without `.value`. Use `useSignal` for a single value such as a number, a string or a boolean.

```tsx
import { component$, useStore } from "@builder.io/qwik";

export const Profile = component$(() => {
  const user = useStore({ name: "Ada", visits: 0 });
  return (
    <button onClick$={() => user.visits++}>
      {user.name} visited {user.visits} times
    </button>
  );
});
```

## 9: How do you bind an input to state?

Use `bind:value` for text inputs and `bind:checked` for checkboxes. Qwik keeps the input and the signal in sync in both directions.

```tsx
const name = useSignal("");
return <input bind:value={name} />;
```

## 10: How do you handle events in Qwik?

Event attributes end with `$`, for example `onClick$`, `onInput$` and `onSubmit$`. The handler is a lazy function, so its code loads when the event fires. To stop the browser's default action, add a `preventdefault:` attribute such as `preventdefault:submit`.

```tsx
<form preventdefault:submit onSubmit$={() => console.log("submitted")}>
  <button type="submit">Send</button>
</form>
```

## 11: Why can event handlers capture only some values from the surrounding code?

A handler is saved into the HTML so the browser can run it later without the server. Everything it captures must be serializable, which means numbers, strings, plain objects, arrays, signals, stores and other QRLs. A value such as a live socket or a chart instance is not serializable, so the optimizer fails or the value is lost. Create such values inside `useVisibleTask$` on the client, or wrap them with `noSerialize`.

## 12: How do you pass props and type them?

Pass props as attributes and type the component with a generic. Read them through the `props` object so the value stays reactive.

```tsx
import { component$ } from "@builder.io/qwik";

type CardProps = { title: string; count?: number };

export const Card = component$<CardProps>((props) => {
  return (
    <article>
      <h2>{props.title}</h2>
      <p>{props.count ?? 0} items</p>
    </article>
  );
});
```

## 13: What is Slot and how is it used?

`<Slot />` marks where the children of a component appear. It works like content projection in other frameworks. For more than one insertion point, use named slots: put `<Slot name="footer" />` in the component and `q:slot="footer"` on the element you pass in.

## 14: How do you render a list?

Use `.map()` in JSX and give each item a stable `key`. Keys let Qwik match each row to the same DOM node when the list changes.

```tsx
<ul>
  {todos.value.map((todo) => (
    <li key={todo.id}>{todo.title}</li>
  ))}
</ul>
```

## 15: How do you render something conditionally?

Use `&&` or a ternary inside the JSX. Read the signal's `.value` in the expression so the template re-renders when it changes.

```tsx
{
  isOpen.value && <Panel />;
}
{
  isLoggedIn.value ? <Logout /> : <Login />;
}
```

## 16: Does Qwik use class or className for CSS classes?

Qwik JSX uses `class`, the same name as plain HTML. Write `class="card"` in your templates. Use `style` with a string or object for inline styles.

## 17: What is useTask$?

`useTask$` runs a function when the signals it reads change. It runs on the server during the first render, and again on the client when tracked values change. Read values through the `track` function so Qwik knows what to watch.

```tsx
useTask$(({ track }) => {
  const q = track(() => query.value);
  console.log("search for", q);
});
```

## 18: What is useVisibleTask$?

`useVisibleTask$` runs only in the browser. It is the place for browser APIs such as `window`, `IntersectionObserver` or a chart library. You can set when it starts with a `strategy` option, for example `document-ready` or `intersection-observer`.

```tsx
useVisibleTask$(() => {
  console.log("window width", window.innerWidth);
});
```

## 19: What is the difference between useTask$ and useVisibleTask$?

`useTask$` runs on the server and on the client, so it must not touch browser-only APIs. `useVisibleTask$` runs only in the browser, after the component is ready. Use `useTask$` for logic that should run on both sides, and `useVisibleTask$` for browser effects such as event listeners or third-party widgets.

## 20: What is useComputed$?

`useComputed$` creates a read-only signal whose value comes from other signals. It recalculates only when one of the signals it reads changes. Use it for derived values like a total or a filtered list.

```tsx
const items = useStore({ list: [{ price: 5 }, { price: 7 }] });
const total = useComputed$(() =>
  items.list.reduce((sum, i) => sum + i.price, 0),
);
```

## 21: What is a QRL?

QRL stands for Qwik Resource Locator. It is a serializable reference to a lazy-loaded function, plus any state the function captured. The optimizer creates one each time it sees `$`. QRLs are how Qwik can resume a handler in the browser without loading the full component first.

## 22: What is noSerialize for?

`noSerialize` wraps a value that cannot be sent in the HTML, such as a third-party object or a DOM handle. The value exists only in the browser session where it was created. After a server render, it is missing, so check for it before use.

```tsx
import { noSerialize } from "@builder.io/qwik";

const map = useSignal<NoSerialize<unknown>>();
```

## 23: How do you know whether code runs on the server or in the browser?

Import `isServer` and `isBrowser` from `@builder.io/qwik/build`. These flags are set at build time, so the code for the other side can be removed from the bundle. Use them to guard code that touches `window`, `localStorage` or Node APIs.

## 24: What is Qwik City?

Qwik City is the full-stack layer for Qwik. It adds file-based routing, layouts, route loaders for reading data, route actions for writes, middleware, API endpoints and the head management for page titles. You can use it for static sites, server-rendered apps and mixed setups.

## 25: How does file-based routing work in Qwik City?

Each file in `src/routes` becomes a URL. `src/routes/index.tsx` serves `/`, and `src/routes/about/index.tsx` serves `/about`. Folder names are the URL path segments, so the folder structure is your route table.

## 26: What is layout.tsx?

A `layout.tsx` file wraps every route in its folder and below. It renders the shared parts of the page, such as a header, and places the child route with `<Slot />`.

```tsx
import { component$, Slot } from "@builder.io/qwik";

export default component$(() => (
  <>
    <header>My site</header>
    <main>
      <Slot />
    </main>
  </>
));
```

## 27: How do you create a dynamic route?

Put the parameter name in square brackets, for example `src/routes/blog/[slug]/index.tsx`. Read the value with `useLocation().params.slug`.

## 28: What is a catch-all route?

A folder named with three dots and brackets, such as `[...slug]`, matches one or more path segments. It is useful for docs trees or CMS pages where the depth varies.

## 29: How do you navigate with a link?

Import `Link` from `@builder.io/qwik-city` and set the `href`. Qwik City handles the client-side navigation, so the page does not reload.

```tsx
import { Link } from "@builder.io/qwik-city";

<Link href="/about">About us</Link>;
```

## 30: How do you navigate from code?

Call `useNavigate()` inside the component. It returns a function you can call from an event handler.

```tsx
const nav = useNavigate();
<button onClick$={() => nav("/dashboard")}>Go</button>;
```

## 31: How do you set the page title and meta tags?

Export a `head` value of type `DocumentHead` from the route file. Qwik City places the title and meta tags into the HTML for that route.

```tsx
import type { DocumentHead } from "@builder.io/qwik-city";

export const head: DocumentHead = {
  title: "About us",
  meta: [{ name: "description", content: "Who we are" }],
};
```

## 32: What is routeLoader$?

`routeLoader$` defines server-side code that loads data for a route. It returns a hook, and components call that hook to read the data. The loader runs on the server during the page request and when a client-side navigation needs fresh data. The result is sent to the browser with the HTML.

```tsx
import { routeLoader$ } from "@builder.io/qwik-city";

export const useProduct = routeLoader$(async (requestEvent) => {
  const res = await fetch(
    `https://api.example.com/products/${requestEvent.params.id}`,
  );
  return res.json();
});
```

## 33: How do you read loader data in a component?

Call the hook that the loader returned, then read `.value`. The data is typed from the loader's return value.

```tsx
export default component$(() => {
  const product = useProduct();
  return <h1>{product.value.name}</h1>;
});
```

## 34: What is routeAction$ and how is it different from routeLoader$?

`routeLoader$` reads data when a page loads. `routeAction$` handles writes, such as saving a form. An action runs only when someone submits it or calls it, not on every navigation.

## 35: How do you submit a form to a route action?

Define the action with `routeAction$`, then pass the returned action to the `Form` component from Qwik City. The form still works when JavaScript is off, because it submits as a normal POST request.

```tsx
import { component$ } from "@builder.io/qwik";
import { Form, routeAction$ } from "@builder.io/qwik-city";

export const useAddTodo = routeAction$(async (data) => {
  // save data.title to a database here
  return { ok: true, title: data.title };
});

export default component$(() => {
  const action = useAddTodo();
  return (
    <Form action={action}>
      <input name="title" />
      <button type="submit">Add</button>
    </Form>
  );
});
```

## 36: How do you read the result of an action?

Read `action.value` in the component. Return a plain object from the action for a success result. Inside the action, call `requestEvent.fail(400, {...})` for validation errors, and check `action.value?.failed` in the template.

## 37: What is middleware in Qwik City?

Middleware is a function that runs before the route handler. You export `onRequest` from a route file or from a `layout.tsx`. Call `await requestEvent.next()` to continue to the next handler. Use middleware for auth checks, logging and headers.

```tsx
import type { RequestHandler } from "@builder.io/qwik-city";

export const onRequest: RequestHandler = async (requestEvent) => {
  const token = requestEvent.cookie.get("session")?.value;
  if (!token) {
    throw requestEvent.redirect(302, "/login");
  }
  await requestEvent.next();
};
```

## 38: What is an endpoint in Qwik City?

An endpoint is a route file that answers HTTP methods with no page. Export `onGet`, `onPost`, or the other method handlers from a file such as `src/routes/api/hello/index.ts`. Return JSON with `requestEvent.json(200, data)`.

```ts
import type { RequestHandler } from "@builder.io/qwik-city";

export const onGet: RequestHandler = async ({ json }) => {
  json(200, { message: "hello" });
};
```

## 39: How do you set cache headers for a page?

Call `requestEvent.cacheControl(...)` in a loader, middleware or endpoint. The response then gets a `Cache-Control` header, which CDNs and browsers use.

```ts
export const onGet: RequestHandler = async ({ cacheControl, json }) => {
  cacheControl({ maxAge: 60 });
  json(200, { time: Date.now() });
};
```

## 40: How do you redirect the user from a loader?

Throw a redirect with the `redirect` helper from Qwik City, for example `throw redirect(302, '/login')`. Qwik City sends the browser to the new URL. Use 301 for permanent moves and 302 or 303 for temporary ones.

## 41: How do you return an error page from a loader?

Throw the `error` helper from Qwik City with a status code, for example `throw error(404, 'Product not found')`. The framework shows the error page for that status.

## 42: How do you share state between components without passing props?

Create a context with `createContextId`, provide it higher in the tree with `useContextProvider`, and read it lower down with `useContext`. This works well for things like a theme or the current user.

```tsx
import {
  createContextId,
  useContext,
  useContextProvider,
  useStore,
} from "@builder.io/qwik";

export const CartContext = createContextId<{ count: number }>("cart");

// in a parent component:
const cart = useStore({ count: 0 });
useContextProvider(CartContext, cart);

// in a child component:
const cartState = useContext(CartContext);
```

## 43: How do you get a reference to a DOM element?

Create a signal with the element type, pass it to the `ref` attribute, and read `.value` later in an event handler or a visible task.

```tsx
const input = useSignal<HTMLInputElement>();
return (
  <>
    <input ref={input} />
    <button onClick$={() => input.value?.focus()}>Focus</button>
  </>
);
```

## 44: How do you add styles to a component?

Use `useStyles$` with a CSS string, or import a CSS file with the `?inline` suffix and pass it in. The styles are scoped to the component's output, and Qwik loads them with the component.

```tsx
import styles from "./card.css?inline";

export const Card = component$(() => {
  useStyles$(styles);
  return <div class="card">Hello</div>;
});
```

## 45: How do you read environment variables on the server?

Inside a loader, action or endpoint, call `requestEvent.env.get('NAME')`. Keep secrets on the server side this way, and never pass them into a component's props.

## 46: What is useLocation?

`useLocation` returns the current URL, the pathname, the route params and the query data as reactive values. Use it to read a search parameter, such as a page number.

```tsx
const loc = useLocation();
const page = loc.url.searchParams.get("page") ?? "1";
```

## 47: What does the qwikVite plugin do?

`qwikVite()` is the Vite plugin in `vite.config.ts`. It runs the optimizer, creates the lazy chunks, and sets up the dev server and the build for the client and the server. You rarely change it, but it is the piece that makes `$` work.

## 48: What is an adapter in Qwik City?

An adapter turns the build output into something a host can run, such as a Node server, Netlify functions, Vercel functions or Cloudflare workers. You add one with `npm run qwik add` and pick the target. Each adapter adds its own config file and build script.

## 49: What is the difference between SSR and static site generation in Qwik City?

SSR renders each page on the server when a request arrives, so the data is always fresh. Static site generation renders the pages once at build time and serves plain HTML files. Use static generation for pages that rarely change, such as docs or marketing pages, and SSR for pages with per-user data.

## 50: Can you use a React or Vue component inside Qwik?

Not directly. Qwik components are separate from other frameworks, and the code is not compatible. For most needs, use a Qwik-native library or write a small Qwik component. If you must use a widget from another framework, look for an existing integration package, or load the widget's plain JavaScript library in `useVisibleTask$`.

# Moderate Questions (51-100)

## 51: How do you validate form input in a route action?

Pass a validator as the second argument to `routeAction$`. Qwik City ships `zod$` and `z` from `@builder.io/qwik-city` for this. If validation fails, the action does not run, and `action.value.fieldErrors` holds the messages.

```tsx
import { component$ } from "@builder.io/qwik";
import { Form, routeAction$, zod$, z } from "@builder.io/qwik-city";

export const useSignup = routeAction$(
  async (data) => {
    // data.email and data.password are already checked here
    return { ok: true };
  },
  zod$({
    email: z.string().email(),
    password: z.string().min(8),
  }),
);

export default component$(() => {
  const signup = useSignup();
  return (
    <Form action={signup}>
      <input name="email" type="email" />
      <input name="password" type="password" />
      <button type="submit">Sign up</button>
    </Form>
  );
});
```

## 52: Where does a routeLoader$ run during client-side navigation?

The loader runs on the server. When the user clicks a `Link`, the browser asks the server for the loader data for the new route, and Qwik City returns it as JSON. The loader code never ships to the browser, so it can read secrets and call private APIs safely.

## 53: What happens when a form is submitted with JavaScript turned off?

The `Form` component renders a normal HTML form. The browser sends a POST request, the action runs on the server, and Qwik City returns a full page with the result. This is progressive enhancement: the same form works with or without JavaScript.

## 54: How do you load data that depends on search parameters, such as pagination?

Read the query with `useLocation()` inside the loader, or read the `requestEvent.query` value. Because the loader runs for each navigation that changes the URL, the data stays in sync with the page number.

```tsx
export const usePosts = routeLoader$(async ({ query }) => {
  const page = Number(query.get("page") ?? "1");
  const res = await fetch(`https://api.example.com/posts?page=${page}`);
  return res.json();
});
```

## 55: How do you set and read cookies?

Use `requestEvent.cookie`. Call `cookie.set(name, value, options)` to write a cookie, `cookie.get(name)` to read one, and `cookie.delete(name)` to remove it. Set `httpOnly` and `secure` for session cookies so client scripts cannot read them.

```ts
export const useLogin = routeAction$(async (data, { cookie }) => {
  cookie.set("session", "abc123", {
    path: "/",
    httpOnly: true,
    secure: true,
    maxAge: 60 * 60 * 24,
  });
  return { ok: true };
});
```

## 56: How do you protect a set of routes with login?

Put an `onRequest` middleware in a `layout.tsx` that covers those routes. Read the session cookie, and if it is missing or invalid, redirect to the login page. Because the check runs on the server, the protected HTML is never sent to a visitor who is not logged in.

## 57: What is server$ and when do you use it?

`server$` wraps a function so it runs on the server, but you can call it from browser code like a normal async function. Qwik sends the arguments to the server and returns the result. Use it for a small server-side call from a click handler, such as a lookup or a check against a secret.

```tsx
import { component$, useSignal } from "@builder.io/qwik";
import { server$ } from "@builder.io/qwik-city";

const getServerTime = server$(() => new Date().toISOString());

export const Clock = component$(() => {
  const time = useSignal("");
  return (
    <button onClick$={async () => (time.value = await getServerTime())}>
      {time.value || "Get time"}
    </button>
  );
});
```

## 58: What rules apply to values captured by a server$ function?

The captured values must be serializable, because Qwik sends them to the server along with the call. Arguments and return values must also be serializable. Never capture a secret in a `server$` function that could leak back to the client, and check every argument on the server, since the browser controls it.

## 59: What is the difference between server$ and routeAction$?

`routeAction$` is tied to a route. It has form integration, validation, and a `value` signal for the UI. `server$` is a plain function you can call from any component at any time, with no route binding. Use an action for form writes and `server$` for small one-off calls.

## 60: How do you show loading, success and error states for a slow async call?

Use `useResource$` with a `Resource` component. `Resource` takes `onPending`, `onResolved` and `onRejected` props, so you can render each state. The resource re-runs when the signals it tracks change.

```tsx
import {
  component$,
  Resource,
  useResource$,
  useSignal,
} from "@builder.io/qwik";

export const Weather = component$(() => {
  const city = useSignal("Tbilisi");
  const weather = useResource$(async ({ track, cleanup }) => {
    const name = track(() => city.value);
    const controller = new AbortController();
    cleanup(() => controller.abort());
    const res = await fetch(`https://api.example.com/weather?city=${name}`, {
      signal: controller.signal,
    });
    return res.json();
  });

  return (
    <Resource
      value={weather}
      onPending={() => <p>Loading...</p>}
      onRejected={() => <p>Could not load weather</p>}
      onResolved={(data) => <p>{data.summary}</p>}
    />
  );
});
```

## 61: How does useResource$ differ from routeLoader$?

`routeLoader$` runs on the server, before the page is sent, and belongs to a route. `useResource$` is a component-level async value that can run on the server and then refresh on the client when its tracked signals change. Use the loader for page data that should be ready on first paint, and `useResource$` for data that depends on UI state.

## 62: How do you debounce an input in Qwik?

Use `useTask$` with `track` on the input's signal, a `setTimeout` for the delay, and `cleanup` to clear the timer. The cleanup runs before the next change, so only the last value triggers the request.

```tsx
const query = useSignal("");
const debounced = useSignal("");

useTask$(({ track, cleanup }) => {
  const value = track(() => query.value);
  const id = setTimeout(() => (debounced.value = value), 300);
  cleanup(() => clearTimeout(id));
});
```

## 63: What is the cleanup function in useTask$?

`cleanup` takes a callback that runs before the task runs again, and when the component is removed. Use it to cancel timers, abort requests, or remove listeners. Forgetting it causes leaks and stale updates.

## 64: How do you listen to window or document events?

Use `useOnWindow` or `useOnDocument` with a `$` handler, for example `useOnWindow('resize', $(() => ...))`. Qwik attaches the listener and removes it with the component, so you do not need your own cleanup code.

```tsx
import { $, component$, useSignal, useOnWindow } from "@builder.io/qwik";

export const Width = component$(() => {
  const width = useSignal(0);
  useOnWindow(
    "resize",
    $(() => (width.value = window.innerWidth)),
  );
  return <p>{width.value}px</p>;
});
```

## 65: Does the component function run again when state changes?

No. A Qwik component function runs once per instance. When a signal changes, only the expressions that read it update in the DOM. This is one reason Qwik stays fast with large trees. Put side effects in `useTask$` or `useVisibleTask$`, not in the component body.

## 66: How do you run code once in the browser after the component mounts?

Use `useVisibleTask$` without any `track` calls. It runs one time in the browser after the component is ready. This is the right place to start a chart library or to read `localStorage`.

```tsx
useVisibleTask$(() => {
  const saved = localStorage.getItem("theme");
  if (saved) document.documentElement.dataset.theme = saved;
});
```

## 67: How do you load a heavy browser library only when needed?

Use a dynamic `import()` inside `useVisibleTask$` or inside an event handler. The bundler splits the library into its own chunk, so it loads only when the code runs.

```tsx
const openChart = $(async () => {
  const { Chart } = await import("chart.js/auto");
  // create the chart on a canvas ref here
});
```

## 68: How do you pass a callback from a parent to a child component?

Declare the prop as a `QRL` and call it from the child. Qwik can serialize the QRL, so the handler works after resume. This is how you pass events from a child up to its parent.

```tsx
import { component$, PropFunction } from "@builder.io/qwik";

export const SaveButton = component$<{
  onSave$: PropFunction<(value: string) => void>;
}>((props) => <button onClick$={() => props.onSave$("draft")}>Save</button>);
```

## 69: How do you add Tailwind CSS to a Qwik project?

Add Tailwind the way you would in any Vite project: install the Tailwind packages, add the Vite or PostCSS setup it asks for, and point its content paths at your `src` folder. Then use the utility classes in `class` attributes. Check the current Tailwind docs for the setup steps, since they change between releases.

## 70: How do you share loader code between several route files?

Put the `routeLoader$` in a shared module, such as `src/lib/loaders.ts`. Then re-export the hook from each route file that needs it. Qwik City supports this re-export pattern, so the same loader can run for several routes.

```ts
// src/routes/shop/layout.tsx
export { useCart } from "~/lib/loaders";
```

## 71: When do you choose routeLoader$ and when do you choose useResource$ for slow data?

Use `routeLoader$` for data that the first HTML needs, because the server waits for it before sending the page. Use `useResource$` for data that is not needed for first paint, such as comments or recommendations, so the page appears first and the data fills in with a loading state.

## 72: How do you handle a missing page or an unknown route?

Add a catch-all route such as `src/routes/[...catchall]/index.tsx`, and render a not-found message there. It matches any path that no other route handles. You can also throw `error(404, ...)` from a loader for a missing record.

## 73: How do you call your own API endpoint from the browser?

Use `fetch('/api/todos')` with a relative path. The endpoint is a file in `src/routes/api`, and it exports `onGet` or `onPost`. The call runs on the same origin, so no CORS setup is needed.

## 74: What is the difference between a route action and an endpoint?

An action is tied to a route and is usually called by a `Form` or `useAction`-style call from the UI. It returns data to the page. An endpoint is a raw HTTP handler at its own URL, used for APIs, webhooks and file downloads. Use an endpoint when other clients, not just your pages, need the URL.

## 75: How do you deploy a Qwik City app to a Node.js server?

Add the Node adapter with `npm run qwik add node-server`, then run `npm run build` and start the server file the adapter created. The app then runs like any Node HTTP server, so you can put it behind a reverse proxy.

## 76: How do you add a third-party analytics script?

Load it in `useVisibleTask$` after the page is ready, and insert a `<script>` element into the document head. Delaying it keeps it out of the first render and avoids slowing down the initial page.

## 77: How do you handle images for performance?

Use the `<img>` element with explicit `width` and `height`, so the layout does not shift. Add `loading="lazy"` to images below the fold. Serve modern formats such as WebP or AVIF when you can.

## 78: How do you build a multi-language site?

Use a dynamic first segment, such as `src/routes/[lang]/...`. Read `params.lang` in the layout or in the loaders, and load the matching strings. Keep the language in the URL so search engines can index each version.

## 79: How do you upload a file through a Qwik form?

Set `enctype="multipart/form-data"` on the `Form` and name the file input. In the action, read the `File` object from the form data, then store it or send it on. Validate the file type and size on the server, because the browser checks are easy to bypass.

## 80: How do you test a Qwik component?

Use a unit test runner such as Vitest with Qwik's testing helpers from `@builder.io/qwik/testing`, which can render a component into a DOM. For full flows, such as a login or a checkout, use an end-to-end tool such as Playwright against the running app.

## 81: How do you test the logic inside a routeLoader$?

Move the logic into a plain async function in a separate module, and call that function from the loader. Then unit test the plain function with any test runner. This avoids depending on the route wiring in your tests.

## 82: How do you make a signal update that depends on the previous value?

Read `.value` and write it back in the same handler. Qwik signals hold plain values, so updates are direct assignments. For an object, replace the object instead of mutating it inside a signal, so the change is detected.

```tsx
const user = useSignal({ name: "Ada", role: "user" });
user.value = { ...user.value, role: "admin" };
```

## 83: What is the difference between useSignal with an object and useStore?

`useStore` tracks changes to nested fields, so `store.user.name = 'x'` updates the page. A signal holding an object only notices a new object assignment, so you must replace the whole object. Pick `useStore` for editable objects and `useSignal` for values you swap as a whole.

## 84: How do you keep a large list fast?

Give each item a stable key, keep item state in small stores or signals, and avoid one big object that updates on every change. For very long lists, render only the rows that are on screen, using a windowing approach.

## 85: How does a child component update a parent's state?

Pass a signal or a store to the child as a prop, and let the child write to it. Or pass a QRL callback, and let the parent own the state. The callback style is easier to test because the parent controls every change.

## 86: How do you show an optimistic update in the UI?

Update the store or signal before the action finishes, so the UI feels instant. When the action returns an error, put the old value back. Show the server result when it arrives, so the page matches the database.

## 87: How do you add a loading indicator for a form submit?

Read `action.isRunning` from the action returned by `routeAction$`. Disable the submit button while it is true, and show a short text such as "Saving..." so the user knows the request is in progress.

## 88: What happens to loader data after an action succeeds?

Qwik City reruns the loaders on the page after an action completes, so the new data appears without a manual refresh. This is why a list that shows the saved item updates after a `Form` submit. If you need a different behavior, handle it in the action or in a client task.

## 89: How do you read a cookie on the client?

Client code cannot read `httpOnly` cookies, which is the point of that flag. For data the UI needs, return it from a loader and read it from the loader hook. Use client-side cookies only for values that are safe to expose, such as a theme name.

## 90: How do you handle errors in a route action?

Wrap the work in `try` and `catch`. On a known error, return `requestEvent.fail(400, { message })` so the UI can show it. On an unexpected error, log it on the server and return a generic message, so internal details do not reach the client.

## 91: How do you log requests and timings?

Write an `onRequest` middleware that records the start time, calls `await requestEvent.next()`, then logs the duration and the status. Because middleware wraps the handler, it sees every request under that folder.

```ts
export const onRequest: RequestHandler = async ({ url, next }) => {
  const start = Date.now();
  await next();
  console.log(url.pathname, Date.now() - start, "ms");
};
```

## 92: How do you set a timeout on a slow external API call inside a loader?

Pass `signal: AbortSignal.timeout(3000)` to `fetch`. If the API does not answer in time, the request throws, and you can catch it and return a fallback value or throw an error page.

## 93: How do you choose between a page-level head and a component-level head?

The `head` export on a route file controls the title and meta tags for that route. Layouts can export their own `head` too, and the route's values override them. Put shared tags, such as the site name and default image, in the layout, and page-specific tags in the route file.

## 94: How do you build an accessible button that calls a Qwik event?

Use a real `<button>` element so keyboard and screen reader behavior come for free. Attach the handler with `onClick$`, and add an `aria-label` when the visible text is not enough. Qwik does not change how native elements behave.

## 95: How do you read a value from a loader inside a nested child component?

Call the loader's hook directly in the child, since the hook is available in any component. Or pass the signal from the parent as a prop. Calling the hook in the child keeps the child self-contained.

## 96: How do you use a third-party JavaScript library that touches the DOM?

Create the library instance inside `useVisibleTask$`, since that code runs only in the browser after the element exists. Keep the instance in a `noSerialize` wrapper or a plain variable inside the task, and destroy it in `cleanup`.

## 97: What is the best place to store the result of an expensive computation?

Use `useComputed$` if the result depends only on signals and is cheap to keep in memory. For results from a server call, store them in a loader, a resource, or a cache layer. This avoids recalculating on every render.

## 98: How do you handle cache invalidation for server data?

Use `cacheControl` with a short `maxAge` for data that changes often, and rely on the CDN or your database cache for the rest. After a write action, the loaders rerun, so the page shows fresh data for the user who made the change.

## 99: How do you expose a generic JSON API from Qwik City?

Create `src/routes/api/[resource]/index.ts` and export `onGet` and `onPost`. Read the resource name from the params, validate the input, and return the result with `json(status, body)`. Keep the same validation rules you use for forms.

## 100: How do you decide between Qwik City pages, endpoints, and client-only code?

Use pages with loaders for content that must be in the first HTML. Use actions for form writes, endpoints for URLs other clients call, and `useVisibleTask$` or client code for browser-only behavior such as a map or a chart. Choosing the smallest option keeps the bundle small and the server work predictable.

# Advanced Questions (101-150)

## 101: How does the optimizer decide where to split code?

The optimizer scans your source for `$` suffixes. Each function marked this way becomes its own segment, which is a separate file in the build. Qwik also moves the captured variables into the QRL, so the segment can run on its own. In dev mode the segments keep readable names and load as separate modules; in production they are minified and hashed.

## 102: What does Qwik write into the HTML for resumability?

The server writes the rendered markup, a container element with the serialized state, and the QRL references for handlers. The state is written as a compact object graph that the browser reads when it resumes. The references point to segment URLs, so nothing needs to be executed to find them. Version 2 changes this format, as covered in a later question.

## 103: How does an event handler run in the browser without the app being loaded?

A small script, qwikloader, listens for events on the document. When an event fires, it reads the `on:click` style attribute on the element, finds the QRL, loads that one segment, and runs the handler with the state from the HTML. The rest of the component tree stays unloaded.

## 104: What is qwikloader and why does its size matter?

qwikloader is the tiny global event listener that Qwik injects. Its size is small and fixed, and it runs for every page. Because it is shared, the cost does not grow with the number of components. Keeping it small matters because the browser must parse it before the first interaction can start.

## 105: How does Qwik prefetch code before the user interacts?

Qwik uses the graph of QRLs it knows about, along with the current route, to decide which segments are likely next. It can prefetch them through a service worker or link hints, so the chunk is ready when the user clicks. Prefetching trades bandwidth for lower wait time, so it should be tuned for slow networks.

## 106: How does the signal system update the DOM?

Each signal keeps a list of subscribers, which are the text nodes, attributes and tasks that read it. When the value changes, Qwik updates only those subscribers, not the component function. Updates are batched and scheduled, so several changes in one event result in one DOM write.

## 107: What exactly does useTask$ subscribe to?

Only the signals read through `track` are subscribed. Reads outside `track` do not cause a rerun. This is why `track` is the key part of the API: it defines the dependency list explicitly, which keeps reruns predictable.

## 108: What makes serialized state grow, and why does that matter?

Every value a handler or task captures, plus the signals and stores reachable from them, goes into the HTML. Large arrays, deep object graphs and captured closures inflate the HTML and the parse cost on resume. Keep the state small, store ids instead of whole records, and read big data through loaders or resources.

## 109: How do you reduce the state Qwik serializes?

Capture only the values a handler needs, not a whole parent object. Use `noSerialize` for objects that cannot be sent. Replace large lists with ids, and look up items when the user acts. Derived values can be computed in the browser with `useComputed$` instead of stored.

## 110: How does Qwik City run a request from start to finish?

For a GET to a page, Qwik City matches the route, runs the middleware from the outermost layout inward, runs the route loaders, renders the component tree on the server, and streams the HTML. For a POST to an action, it runs the middleware, validates the input, runs the action, and then reruns the loaders for the response. Errors and redirects are handled at the same points.

## 111: In what order do middleware functions run?

Middleware runs from the outermost layout to the innermost route, in the order of the folder tree. Each one calls `next()` to pass control inward and continues after `next()` returns. A middleware in a parent layout always runs before the ones in child routes, so put auth checks in parent layouts.

## 112: How does streaming work in Qwik City?

The server can send the page shell first, then the rest as data finishes. The browser renders the early HTML while the slow parts are still arriving. This lowers the time to first byte for pages that depend on slow data, though the best use depends on which data is needed for the first paint.

## 113: How do you cache rendered pages at the CDN?

Set `Cache-Control` with `s-maxage` for the CDN and a shorter `max-age` for the browser, using `cacheControl`. Include `stale-while-revalidate` so the CDN can serve an old copy while it fetches a new one. Vary the cache by cookies only when the page really differs per user, because per-user caching is easy to get wrong.

## 114: How do you guard against cache leaks of private pages?

Do not cache any page that renders user-specific data unless the cache key includes the user. Mark such pages `private` in `Cache-Control`. Check this in tests, because a single public cache entry for a logged-in page can show one user's data to another.

## 115: What security risks come with server$ functions?

Every `server$` function is a public endpoint, because the browser can call it with any arguments. Validate all inputs on the server, check the session or role inside the function, and never return data the caller should not see. Rate limit it if it does anything costly.

## 116: How do you protect form actions from cross-site request forgery?

Use `SameSite` cookies for the session, so the browser does not send them on cross-site posts. Qwik City checks the request origin for form posts, but you should still verify the session and any sensitive action inside the action itself. For high-risk operations, add a per-session token and check it on the server.

## 117: How does Qwik prevent cross-site scripting in templates?

JSX text is escaped by default, so a value like `<script>` shows as text. The risk comes from `dangerouslySetInnerHTML`, which writes raw HTML. Sanitize any HTML from users or a CMS with a trusted library before you use that prop, and keep the allowlist strict.

## 118: How do you keep secrets out of the browser?

Read secrets only inside loaders, actions, endpoints and `server$` functions, using `requestEvent.env.get`. Never return a secret in the loader result, because the result is serialized to the page. Check the HTML and the network responses during review.

## 119: What do loader results expose to the client?

Everything a loader returns is serialized into the HTML and sent to the browser. Return only the fields the page needs, such as a name and a price, and leave out internal ids, tokens and flags. Trim the result on the server, not in the component.

## 120: Why does resumability improve time to interactive?

With hydration, the browser must run the component code before any handler works. With resumability, the page is interactive as soon as the HTML arrives, and the browser loads only the segment for each event. The main cost moves to the first click, which needs its own chunk, so prefetching matters.

## 121: What can make the first interaction slow in a Qwik app?

The first click on a handler needs the segment download and parse, and on a slow network that can take a visible moment. Long chains of dependent segments add round trips. Reduce the number of nested handlers that load on click, keep handler code small, and prefetch likely ones.

## 122: How do you measure the performance of a Qwik app?

Use the browser network panel to see which segments load, and the performance panel to see where input delay comes from. Track Interaction to Next Paint (INP) and Largest Contentful Paint (LCP) in production, with a real user monitoring tool. Check the bundle output from the build for oversized chunks.

## 123: What is the trade-off of many small chunks?

Small chunks load only what is needed, but each one is a separate request. On HTTP/2 or HTTP/3 this is cheap, and prefetching hides most of the delay. On high-latency networks, many dependent chunks can form a waterfall, so group related handlers when it helps.

## 124: How do you handle a third-party object that cannot be serialized?

Create the object in `useVisibleTask$` or inside an event handler, where it runs only in the browser. If it must live in a signal, wrap it with `noSerialize`, and check for `undefined` after a server render. Do not capture it in a `$` function that the server renders.

## 125: How does the Qwik update model differ from React's?

React re-runs the component function when state changes, then diffs the output. Qwik runs the component once, and each signal updates only the DOM parts that read it. That is why Qwik code uses `.value` reads in the JSX, and why effects go in tasks.

## 126: How do you migrate a React component to Qwik?

Map the hooks: `useState` becomes `useSignal` or `useStore`, `useMemo` becomes `useComputed$`, `useEffect` becomes `useTask$` (or `useVisibleTask$` for browser-only work), and `useContext` becomes `createContextId` with `useContext`. Replace `className` with `class`, change the component declaration to `component$`, and move handlers to `$` attributes.

## 127: How do you move a long-running job out of a request?

Do not run the job inside a loader or action, since the user waits for it. Put the job on a queue or a background worker, return a job id, and let the page poll or subscribe for the result. This keeps the request time short and the server responsive.

## 128: How do you pass per-request data from middleware to a loader?

Set a value in `requestEvent.sharedMap` inside the middleware, then read it in the loader or action with the same key. This is the cleanest way to pass a tenant id or a parsed session, because the value lives only for that request.

## 129: What limits should you keep in mind for edge runtimes?

Edge runtimes do not offer all Node APIs, and they limit CPU time, memory and bundle size. Keep loaders light, avoid heavy libraries in the server code, and test the built output on the target runtime. Confirm the adapter supports the APIs your code uses.

## 130: How do you debug a serialization error?

The error names the value that cannot be serialized. Find the closure that captured it, then either move that value into a `useVisibleTask$`, wrap it with `noSerialize`, or pass only the plain fields the handler needs. Read the dev-mode message closely, since it usually names the variable.

## 131: What changes between dev and production in the optimizer?

In dev, each segment is a readable module, which makes errors easy to trace. In production, the segments are minified, hashed and sometimes merged, so names in stack traces are harder to read. Test the production build before release, because a few issues only appear there.

## 132: Why is there no hydration mismatch problem in Qwik?

Qwik does not rebuild the DOM on the client, so it does not compare the server markup with a second render. The browser resumes the existing DOM. Problems that look like mismatches in other frameworks usually come from reading `window` or time on the server, which is what `isServer` and `useVisibleTask$` are for.

## 133: How do you handle stale data on a long-lived page?

Use a `useVisibleTask$` with a timer or a visibility listener to refetch, or use `useResource$` with a tracked value that changes on an interval. For shared data, a write action reruns the loaders, which refreshes the current page for the same user. Other tabs need their own refresh logic.

## 134: How do you deploy a new version without breaking users on old pages?

Old pages still reference the old segment URLs, which may be deleted after a deploy. Keep old build assets for a while, or handle failed chunk loads by reloading the page. Hashed file names with long cache lifetimes keep each version consistent.

## 135: Are QRL URLs a security boundary?

No. Segment files are public, since the browser must download them to run handlers. Do not hide logic in client segments and assume it is private. Put checks and secrets on the server, in loaders, actions and `server$` functions.

## 136: How does Qwik handle the same loader being called for two routes?

Each request runs its own loader, so the result is not shared between requests. If the same data is needed in two places on one page, read it once in a shared layout and pass it down, or use a context. This avoids double fetches to the same API.

## 137: When is Qwik a poor fit?

Qwik is a good fit for content-heavy and mostly read-only pages where the first load matters. It is less of a win for apps where almost every element runs heavy client code from the first moment, such as a drawing tool or a trading screen. Check that your team, your libraries and your hosting can support it.

## 138: What are the ecosystem trade-offs of Qwik?

The library ecosystem is smaller than React's or Vue's, so you may write more code yourself or wrap a plain JavaScript library. Check the maturity, maintenance and resumability fit of each library before you adopt it. Community resources and hiring pools are also smaller.

## 139: What is the main difference in Qwik v2?

Qwik v2 moves the core packages to the `@qwik.dev` scope, and the router to `@qwik.dev/router`. As of the release candidate announced in October 2026, the v2 line is not yet the stable default. Check the official upgrade guide before you plan an upgrade, because package names and some internals are changing.

## 140: What other behavior changes does Qwik v2 bring?

Release coverage for the v2 release candidate describes a change to how state is written in the HTML, removal of HTML comment markers, and experimental out-of-order streaming. It also rejects async functions in `useComputed$`, so async work belongs in loaders or resources. Verify these details against the official v2 docs.

## 141: How do you handle a failing child component without breaking the whole page?

Keep the failure local. Wrap risky async work in `useResource$` and show a rejected state in its `Resource` component. Catch errors inside actions and loaders and return a safe message. A thrown error in a loader shows the route error page, so only throw when the whole page cannot render.

## 142: How do you design a loader that covers several failure cases?

Return a result object with a status, such as `{ ok: true, data }` or `{ ok: false, reason }`, instead of throwing for expected cases like a missing item. Throw `error(...)` only for cases where the page should show an error page. This keeps the UI logic simple and the logs clean.

## 143: Scenario: a page must show personal data but also be fast to cache. How do you split it?

Put the shared parts in a cached layout or endpoint, and load the personal part with a separate `useResource$` or a private loader. The shared HTML can then be cached publicly, and the personal part stays private. Mark the personal responses `private`.

## 144: Scenario: a user reports the first click on a button is slow on mobile. What do you check?

Check the size and count of the segments that the click needs, the network timing on a throttled connection, and whether prefetching is working. Reduce the handler's imports, move heavy code out of the click path, and make sure the chunk is cacheable.

## 145: Scenario: a form submit works in dev but fails in production behind a proxy. What do you check?

Check the origin and host headers the proxy sends, and whether cookies are set with the correct domain, path and `secure` flag. Check that the form action URL is correct behind the proxy's path prefix, and that the adapter knows the public URL.

## 146: Scenario: a list of 10,000 items is slow to render on a Qwik page. How do you fix it?

Render only the visible rows with a windowing approach, and keep each row's state small. Avoid giving every row its own large store. Move filtering and sorting to a loader or the server, so the browser gets only the page of results it needs.

## 147: Scenario: a search box fires too many requests. How do you reduce them?

Debounce the input with a timer in `useTask$` and clear it in `cleanup`. Abort the previous request when a new one starts, using `AbortController`. Cache recent results on the server with a short `cacheControl` lifetime.

## 148: Scenario: a page loads quickly but search engines see an empty page. What is wrong?

The content probably comes from a `useVisibleTask$` or a client-only fetch, so the first HTML has nothing to index. Move the content into a loader, so the server renders it into the HTML, and keep the `head` export with the title and description. Test the page with the view-source output, not only the browser view.

## 149: Scenario: a team wants to add a heavy client-only editor to a Qwik site. How do you keep the rest fast?

Load the editor only on the page that needs it, using a dynamic import inside a visible task or an event handler. Keep the editor's state out of the serialized HTML by creating it in the browser. The other pages do not pay for the editor's bundle.

## 150: How do you decide whether a Qwik app is built the right way for its scale?

Review the route tree, the size of the serialized state, the number of handlers that load on the first interaction, and the cache rules for each page. Measure INP and LCP on real devices, and check the bundle sizes after each release. A small team can keep the design simple, and a large team benefits from clear rules about where loaders, actions and client code belong.
