# React Router DOM Interview Questions and Answers

_Last updated: December 6, 2026_

This file has 120 interview questions and answers about `react-router-dom`: 40 easy, 40 moderate and 40 advanced. The answers target `react-router-dom` 7.x (7.18 is the last release of that package), which re-exports everything from `react-router` 7. Where something changed in React Router 8, where the `react-router-dom` package was removed, the answer says so.

## Table of Contents

- [Easy Questions (1-40)](#easy-questions-1-40)
- [Moderate Questions (41-80)](#moderate-questions-41-80)
- [Advanced Questions (81-120)](#advanced-questions-81-120)

### Easy Questions (1-40)

- [1: What is react-router-dom?](#1-what-is-react-router-dom)
- [2: How is react-router-dom related to the react-router package?](#2-how-is-react-router-dom-related-to-the-react-router-package)
- [3: How do you install react-router-dom?](#3-how-do-you-install-react-router-dom)
- [4: What is client-side routing?](#4-what-is-client-side-routing)
- [5: What are the three modes of React Router?](#5-what-are-the-three-modes-of-react-router)
- [6: What is BrowserRouter?](#6-what-is-browserrouter)
- [7: How do you define routes with Routes and Route?](#7-how-do-you-define-routes-with-routes-and-route)
- [8: What is the Link component?](#8-what-is-the-link-component)
- [9: Why use Link instead of a plain a tag?](#9-why-use-link-instead-of-a-plain-a-tag)
- [10: What is NavLink and how is it different from Link?](#10-what-is-navlink-and-how-is-it-different-from-link)
- [11: How do you read URL params with useParams?](#11-how-do-you-read-url-params-with-useparams)
- [12: What is a dynamic segment?](#12-what-is-a-dynamic-segment)
- [13: What is useNavigate?](#13-what-is-usenavigate)
- [14: What is the Navigate component?](#14-what-is-the-navigate-component)
- [15: What is a nested route?](#15-what-is-a-nested-route)
- [16: What is Outlet?](#16-what-is-outlet)
- [17: What is an index route?](#17-what-is-an-index-route)
- [18: How do you create a 404 page?](#18-how-do-you-create-a-404-page)
- [19: What is useLocation?](#19-what-is-uselocation)
- [20: How do you read query strings with useSearchParams?](#20-how-do-you-read-query-strings-with-usesearchparams)
- [21: What is HashRouter and when do you use it?](#21-what-is-hashrouter-and-when-do-you-use-it)
- [22: What is MemoryRouter?](#22-what-is-memoryrouter)
- [23: What is a layout route?](#23-what-is-a-layout-route)
- [24: How do you go back to the previous page?](#24-how-do-you-go-back-to-the-previous-page)
- [25: What does replace do in navigation?](#25-what-does-replace-do-in-navigation)
- [26: How do you pass state when navigating?](#26-how-do-you-pass-state-when-navigating)
- [27: What is createBrowserRouter?](#27-what-is-createbrowserrouter)
- [28: What is RouterProvider?](#28-what-is-routerprovider)
- [29: What is a loader?](#29-what-is-a-loader)
- [30: What is useLoaderData?](#30-what-is-useloaderdata)
- [31: What is an action?](#31-what-is-an-action)
- [32: What is the Form component?](#32-what-is-the-form-component)
- [33: What is errorElement or ErrorBoundary on a route?](#33-what-is-errorelement-or-errorboundary-on-a-route)
- [34: What is useRouteError?](#34-what-is-userouteerror)
- [35: What are optional segments?](#35-what-are-optional-segments)
- [36: What is a splat route?](#36-what-is-a-splat-route)
- [37: Does the order of routes matter?](#37-does-the-order-of-routes-matter)
- [38: How do you run the app under a sub path with basename?](#38-how-do-you-run-the-app-under-a-sub-path-with-basename)
- [39: Are routes case sensitive?](#39-are-routes-case-sensitive)
- [40: What is relative linking?](#40-what-is-relative-linking)

### Moderate Questions (41-80)

- [41: How do you protect routes in declarative mode?](#41-how-do-you-protect-routes-in-declarative-mode)
- [42: How do you protect routes in data mode?](#42-how-do-you-protect-routes-in-data-mode)
- [43: What does redirect do and why do you sometimes throw it?](#43-what-does-redirect-do-and-why-do-you-sometimes-throw-it)
- [44: How do you show a global loading indicator?](#44-how-do-you-show-a-global-loading-indicator)
- [45: How do you show form validation errors from an action?](#45-how-do-you-show-form-validation-errors-from-an-action)
- [46: What is useFetcher and when do you use it instead of Form?](#46-what-is-usefetcher-and-when-do-you-use-it-instead-of-form)
- [47: How do you build optimistic UI with a fetcher?](#47-how-do-you-build-optimistic-ui-with-a-fetcher)
- [48: What is revalidation and when does it happen?](#48-what-is-revalidation-and-when-does-it-happen)
- [49: How does shouldRevalidate work?](#49-how-does-shouldrevalidate-work)
- [50: What is useRevalidator?](#50-what-is-userevalidator)
- [51: How do you lazy load routes in data mode?](#51-how-do-you-lazy-load-routes-in-data-mode)
- [52: How do you code split routes in declarative mode?](#52-how-do-you-code-split-routes-in-declarative-mode)
- [53: What is useRouteLoaderData?](#53-what-is-userouteloaderdata)
- [54: How do you build breadcrumbs with useMatches and handle?](#54-how-do-you-build-breadcrumbs-with-usematches-and-handle)
- [55: What is useOutletContext?](#55-what-is-useoutletcontext)
- [56: How do you return a 404 from a loader?](#56-how-do-you-return-a-404-from-a-loader)
- [57: What is isRouteErrorResponse?](#57-what-is-isrouteerrorresponse)
- [58: What does the data helper do?](#58-what-does-the-data-helper-do)
- [59: How do you stream slow data with Await?](#59-how-do-you-stream-slow-data-with-await)
- [60: What is HydrateFallback?](#60-what-is-hydratefallback)
- [61: How does ScrollRestoration work?](#61-how-does-scrollrestoration-work)
- [62: How do you warn the user about unsaved changes?](#62-how-do-you-warn-the-user-about-unsaved-changes)
- [63: What is useBeforeUnload?](#63-what-is-usebeforeunload)
- [64: How do you test components that use React Router?](#64-how-do-you-test-components-that-use-react-router)
- [65: How do you change one search param without losing the others?](#65-how-do-you-change-one-search-param-without-losing-the-others)
- [66: How do you build a search form with Form method get?](#66-how-do-you-build-a-search-form-with-form-method-get)
- [67: What is useSubmit?](#67-what-is-usesubmit)
- [68: How do you handle several different submits in one action?](#68-how-do-you-handle-several-different-submits-in-one-action)
- [69: How do you show pending state for one link?](#69-how-do-you-show-pending-state-for-one-link)
- [70: What are generatePath and href used for?](#70-what-are-generatepath-and-href-used-for)
- [71: What is matchPath?](#71-what-is-matchpath)
- [72: What is useRoutes?](#72-what-is-useroutes)
- [73: What is createRoutesFromElements?](#73-what-is-createroutesfromelements)
- [74: What arguments does a loader get?](#74-what-arguments-does-a-loader-get)
- [75: Why should you pass request.signal to fetch in a loader?](#75-why-should-you-pass-requestsignal-to-fetch-in-a-loader)
- [76: How do you upload files with Form?](#76-how-do-you-upload-files-with-form)
- [77: How do you submit JSON instead of form data?](#77-how-do-you-submit-json-instead-of-form-data)
- [78: How do you upgrade from v6 to v7?](#78-how-do-you-upgrade-from-v6-to-v7)
- [79: How do you upgrade from react-router-dom v7 to React Router v8?](#79-how-do-you-upgrade-from-react-router-dom-v7-to-react-router-v8)
- [80: What is useFetchers?](#80-what-is-usefetchers)

### Advanced Questions (81-120)

- [81: How do data routers avoid request waterfalls?](#81-how-do-data-routers-avoid-request-waterfalls)
- [82: Loaders vs fetching in useEffect: what are the trade-offs?](#82-loaders-vs-fetching-in-useeffect-what-are-the-trade-offs)
- [83: What happens if the user clicks a second link while the first is still loading?](#83-what-happens-if-the-user-clicks-a-second-link-while-the-first-is-still-loading)
- [84: How does the router handle race conditions between fetchers and revalidation?](#84-how-does-the-router-handle-race-conditions-between-fetchers-and-revalidation)
- [85: What is middleware in React Router and how do you use it?](#85-what-is-middleware-in-react-router-and-how-do-you-use-it)
- [86: How is the context object different with middleware on?](#86-how-is-the-context-object-different-with-middleware-on)
- [87: What is dataStrategy?](#87-what-is-datastrategy)
- [88: What is patchRoutesOnNavigation?](#88-what-is-patchroutesonnavigation)
- [89: Why is the object form of lazy faster than the function form?](#89-why-is-the-object-form-of-lazy-faster-than-the-function-form)
- [90: How do errors bubble through nested routes?](#90-how-do-errors-bubble-through-nested-routes)
- [91: What happens if the ErrorBoundary itself throws?](#91-what-happens-if-the-errorboundary-itself-throws)
- [92: How do you server render with data mode without framework mode?](#92-how-do-you-server-render-with-data-mode-without-framework-mode)
- [93: What is hydrationData?](#93-what-is-hydrationdata)
- [94: What is framework mode and how is it different from data mode?](#94-what-is-framework-mode-and-how-is-it-different-from-data-mode)
- [95: How does type safety work in framework mode?](#95-how-does-type-safety-work-in-framework-mode)
- [96: What are clientLoader and clientAction?](#96-what-are-clientloader-and-clientaction)
- [97: What are SPA mode and prerendering in framework mode?](#97-what-are-spa-mode-and-prerendering-in-framework-mode)
- [98: How do you avoid an open redirect after login?](#98-how-do-you-avoid-an-open-redirect-after-login)
- [99: What security issues come with URL params and search params?](#99-what-security-issues-come-with-url-params-and-search-params)
- [100: How do you protect actions from CSRF?](#100-how-do-you-protect-actions-from-csrf)
- [101: Which router hooks cause extra re-renders and how do you limit them?](#101-which-router-hooks-cause-extra-re-renders-and-how-do-you-limit-them)
- [102: How does link prefetching work?](#102-how-does-link-prefetching-work)
- [103: How would you organize routes in a large app?](#103-how-would-you-organize-routes-in-a-large-app)
- [104: How do you combine loaders with TanStack Query?](#104-how-do-you-combine-loaders-with-tanstack-query)
- [105: How do you customize scroll restoration?](#105-how-do-you-customize-scroll-restoration)
- [106: What is the difference between route relative and path relative links?](#106-what-is-the-difference-between-route-relative-and-path-relative-links)
- [107: How did relative links inside splat routes change in v7?](#107-how-did-relative-links-inside-splat-routes-change-in-v7)
- [108: How does React Router treat trailing slashes?](#108-how-does-react-router-treat-trailing-slashes)
- [109: When should state live in search params instead of React state?](#109-when-should-state-live-in-search-params-instead-of-react-state)
- [110: How do you build a modal that has its own URL?](#110-how-do-you-build-a-modal-that-has-its-own-url)
- [111: What are the edge cases of useBlocker?](#111-what-are-the-edge-cases-of-useblocker)
- [112: How do view transitions work in React Router?](#112-how-do-view-transitions-work-in-react-router)
- [113: How does BrowserRouter use the History API?](#113-how-does-browserrouter-use-the-history-api)
- [114: What is the flushSync option and why is RouterProvider imported from a DOM package?](#114-what-is-the-flushsync-option-and-why-is-routerprovider-imported-from-a-dom-package)
- [115: How do you unit test loaders and actions?](#115-how-do-you-unit-test-loaders-and-actions)
- [116: What are descendant routes and why are they a problem in data mode?](#116-what-are-descendant-routes-and-why-are-they-a-problem-in-data-mode)
- [117: Why does my loader seem to run too often, or not at all?](#117-why-does-my-loader-seem-to-run-too-often-or-not-at-all)
- [118: How do you choose between React Router, TanStack Router and Next.js?](#118-how-do-you-choose-between-react-router-tanstack-router-and-nextjs)
- [119: How would you design routing for a multi-step checkout?](#119-how-would-you-design-routing-for-a-multi-step-checkout)
- [120: How would you move a big declarative app to data mode step by step?](#120-how-would-you-move-a-big-declarative-app-to-data-mode-step-by-step)

---

# Easy Questions (1-40)

## 1: What is react-router-dom?

`react-router-dom` is the routing library most React web apps use. It maps URLs to components, so when the user goes to `/products/42` the app shows the product page without a full page reload. It also gives you links, redirects, URL params, query strings and, in newer versions, data loading and form handling.

## 2: How is react-router-dom related to the react-router package?

Up to v6 there were two packages: `react-router` had the core logic and `react-router-dom` added the browser parts (`BrowserRouter`, `Link` and so on). In v7 everything moved into `react-router`, and `react-router-dom` became a thin package that just re-exports it, so old imports keep working. In v8 `react-router-dom` was removed: you import from `react-router`, and `RouterProvider` / `HydratedRouter` from `react-router/dom`.

```js
// v6 and v7
import { Link, useParams } from "react-router-dom";

// v7 (recommended) and v8
import { Link, useParams } from "react-router";
import { RouterProvider } from "react-router/dom";
```

## 3: How do you install react-router-dom?

Install it with npm next to React:

```bash
npm install react-router-dom
```

For a new project you can install `react-router` instead, since v7 has everything in that package. v7 needs React 18 or newer.

## 4: What is client-side routing?

With server-side routing every link click asks the server for a new HTML page. With client-side routing the browser loads the app once, and when the user clicks a link, JavaScript changes the URL with the History API and renders a different component. The page doesn't reload, so it feels faster and app state (like an open sidebar) survives the navigation.

## 5: What are the three modes of React Router?

React Router 7 can be used in three ways:

- **Declarative mode:** `<BrowserRouter>`, `<Routes>` and `<Route>`. Just URL matching and navigation, like v6 without data APIs.
- **Data mode:** routes are defined as objects with `createBrowserRouter` and rendered with `<RouterProvider>`. Adds loaders, actions, pending states, error boundaries and fetchers.
- **Framework mode:** React Router used through its Vite plugin, with file-based route config, server rendering, code splitting and generated types. This is what Remix turned into.

## 6: What is BrowserRouter?

`BrowserRouter` is the router for declarative mode. It keeps the UI in sync with the browser URL using the History API (`pushState`, `popstate`). You wrap your app in it once, usually in `main.jsx`.

```jsx
import { createRoot } from "react-dom/client";
import { BrowserRouter } from "react-router-dom";
import App from "./App";

createRoot(document.getElementById("root")).render(
  <BrowserRouter>
    <App />
  </BrowserRouter>,
);
```

## 7: How do you define routes with Routes and Route?

Put `<Route>` elements inside `<Routes>`. Each route has a `path` and an `element`. `<Routes>` looks at the current URL, picks the best match and renders its element.

```jsx
import { Routes, Route } from "react-router-dom";

export default function App() {
  return (
    <Routes>
      <Route path="/" element={<Home />} />
      <Route path="/about" element={<About />} />
      <Route path="/users/:id" element={<User />} />
    </Routes>
  );
}
```

## 8: What is the Link component?

`<Link>` renders an `<a>` tag that navigates on the client. When clicked it calls `preventDefault`, updates the URL and lets the router render the new route. Things like Ctrl+click and middle click still work because there is a real `href`.

```jsx
<Link to="/about">About us</Link>
<Link to={{ pathname: "/search", search: "?q=shoes" }}>Shoes</Link>
```

## 9: Why use Link instead of a plain a tag?

A plain `<a href="/about">` makes the browser request a new page from the server. The whole app reloads, React state is lost and you download the JS again. `<Link>` changes the URL with the History API, so only the matching components re-render. Use plain `<a>` only for external sites or files.

## 10: What is NavLink and how is it different from Link?

`NavLink` is a `Link` that knows if it is active. When its `to` matches the current URL it gets an `active` class and `aria-current="page"`. You can also pass a function to `className`, `style` or `children` to get `isActive` and `isPending`.

```jsx
<NavLink
  to="/messages"
  className={({ isActive, isPending }) =>
    isActive ? "active" : isPending ? "pending" : ""
  }
>
  Messages
</NavLink>
```

Add the `end` prop if the link should only be active on the exact path and not on child paths.

## 11: How do you read URL params with useParams?

`useParams` returns an object with the dynamic segments of the matched route. Values are always strings (or `undefined`), so convert them if you need a number.

```jsx
import { useParams } from "react-router-dom";

// route: <Route path="/users/:userId" element={<User />} />
function User() {
  const { userId } = useParams();
  return <h1>User {userId}</h1>;
}
```

## 12: What is a dynamic segment?

A dynamic segment is a part of the path that starts with `:`, like `:userId` in `/users/:userId`. It matches any value in that position, and the value shows up in `useParams` (or `params` in a loader). A path can have more than one, like `/teams/:teamId/members/:memberId`.

## 13: What is useNavigate?

`useNavigate` returns a function to change the URL from code, for example after a form is saved or a timer ends. You can pass a path or a number for history steps.

```jsx
import { useNavigate } from "react-router-dom";

function SaveButton() {
  const navigate = useNavigate();

  async function handleSave() {
    await save();
    navigate("/dashboard");
  }

  return <button onClick={handleSave}>Save</button>;
}
```

Use `<Link>` for things the user clicks to go somewhere. Use `navigate` for redirects that happen because of some logic. In data mode, redirects after a submit are better done in an action with `redirect`.

## 14: What is the Navigate component?

`<Navigate>` redirects as soon as it renders. It is the component version of `useNavigate`, handy inside JSX, for example in a route guard.

```jsx
<Route path="/old-page" element={<Navigate to="/new-page" replace />} />
```

## 15: What is a nested route?

A nested route is a `<Route>` inside another `<Route>`. The child path is added to the parent path, and the parent element stays on screen while the child changes. This matches the way most UIs are built: a layout with a part that changes.

```jsx
<Routes>
  <Route path="/dashboard" element={<Dashboard />}>
    <Route path="stats" element={<Stats />} />
    <Route path="settings" element={<Settings />} />
  </Route>
</Routes>
```

`/dashboard/stats` renders `Dashboard` with `Stats` inside it.

## 16: What is Outlet?

`<Outlet>` is the place in a parent route's component where the matched child route renders. Without it the child route matches but nothing shows up.

```jsx
import { Outlet } from "react-router-dom";

function Dashboard() {
  return (
    <div>
      <Sidebar />
      <main>
        <Outlet />
      </main>
    </div>
  );
}
```

## 17: What is an index route?

An index route renders in the parent's outlet when the URL is exactly the parent's path. It has the `index` prop instead of a `path`. Think of it as the default child.

```jsx
<Route path="/dashboard" element={<Dashboard />}>
  <Route index element={<DashboardHome />} />
  <Route path="stats" element={<Stats />} />
</Route>
```

At `/dashboard` you see `DashboardHome`. Index routes can't have children.

## 18: How do you create a 404 page?

Add a route with `path="*"`. It matches any URL that no other route matched, because the router ranks it last.

```jsx
<Routes>
  <Route path="/" element={<Home />} />
  <Route path="/about" element={<About />} />
  <Route path="*" element={<NotFound />} />
</Routes>
```

In data mode, a URL with no match goes to the closest `errorElement` with a 404 error, so you can also handle it there.

## 19: What is useLocation?

`useLocation` returns the current location object: `pathname`, `search`, `hash`, `state` and `key`. A common use is running an effect on every page change, like sending a page view to analytics.

```jsx
import { useEffect } from "react";
import { useLocation } from "react-router-dom";

function PageViews() {
  const location = useLocation();

  useEffect(() => {
    analytics.page(location.pathname);
  }, [location.pathname]);

  return null;
}
```

## 20: How do you read query strings with useSearchParams?

`useSearchParams` works a bit like `useState` for the query string. It returns a `URLSearchParams` object and a setter. Calling the setter navigates to the new URL.

```jsx
import { useSearchParams } from "react-router-dom";

function Products() {
  const [searchParams, setSearchParams] = useSearchParams();
  const sort = searchParams.get("sort") ?? "newest";

  return (
    <select
      value={sort}
      onChange={(e) => setSearchParams({ sort: e.target.value })}
    >
      <option value="newest">Newest</option>
      <option value="price">Price</option>
    </select>
  );
}
```

## 21: What is HashRouter and when do you use it?

`HashRouter` keeps the route in the hash part of the URL, like `example.com/#/about`. The server only ever sees `/`, so it works on static hosts where you can't set up a rewrite that sends every path to `index.html`. It is not good for SEO and it looks old, so use `BrowserRouter` whenever you can control the server.

## 22: What is MemoryRouter?

`MemoryRouter` keeps the history in memory instead of the address bar. The URL in the browser never changes. It is mostly used in tests, Storybook and places with no address bar, like a browser extension popup or an embedded widget.

```jsx
<MemoryRouter initialEntries={["/users/1"]}>
  <App />
</MemoryRouter>
```

## 23: What is a layout route?

A layout route is a parent route with no `path`. It only wraps its children in some shared UI and doesn't add anything to the URL.

```jsx
<Routes>
  <Route element={<MarketingLayout />}>
    <Route path="/" element={<Home />} />
    <Route path="/pricing" element={<Pricing />} />
  </Route>
  <Route path="/app" element={<AppLayout />}>
    <Route index element={<AppHome />} />
  </Route>
</Routes>
```

`MarketingLayout` must render an `<Outlet />`.

## 24: How do you go back to the previous page?

Pass a number to the `navigate` function. `-1` goes back one entry, `1` goes forward.

```jsx
const navigate = useNavigate();

<button onClick={() => navigate(-1)}>Back</button>;
```

If the user landed on the page directly (from a shared link) there may be no previous entry in your app, so sometimes it is better to link to a fixed parent page.

## 25: What does replace do in navigation?

By default navigation pushes a new entry onto the history stack. With `replace` the current entry is replaced, so the back button skips it. Use it for redirects, like after login, so the user doesn't press back and land on the login page again.

```jsx
navigate("/dashboard", { replace: true });
<Link to="/dashboard" replace>
  Go
</Link>;
```

## 26: How do you pass state when navigating?

Use the `state` option. It is stored in the history entry, not in the URL, and you read it with `useLocation().state`.

```jsx
// sender
navigate("/checkout", { state: { from: "cart" } });

// receiver
const location = useLocation();
const from = location.state?.from;
```

State survives a page refresh in the same tab, but it is lost if someone opens the URL in a new tab or shares it. Don't put anything there that the page can't live without.

## 27: What is createBrowserRouter?

`createBrowserRouter` creates a data router from an array of route objects. It turns on data mode: loaders, actions, `useNavigation`, fetchers, error elements and so on. You call it once, outside of your components.

```jsx
import { createBrowserRouter } from "react-router-dom";

const router = createBrowserRouter([
  {
    path: "/",
    Component: Root,
    children: [
      { index: true, Component: Home },
      { path: "about", Component: About },
    ],
  },
]);
```

You can use `element: <Root />` or `Component: Root`. Both work.

## 28: What is RouterProvider?

`<RouterProvider>` renders a router made with `createBrowserRouter` (or `createHashRouter` / `createMemoryRouter`). It replaces `<BrowserRouter>` and `<Routes>`.

```jsx
import { createRoot } from "react-dom/client";
import { RouterProvider } from "react-router-dom";

createRoot(document.getElementById("root")).render(
  <RouterProvider router={router} />,
);
```

In v7 the DOM version of `RouterProvider` lives in `react-router/dom`. `react-router-dom` re-exports that one for you.

## 29: What is a loader?

A loader is a function on a route that loads data before the route renders. The router calls it on navigation, waits for it, and then renders the page with the data ready. It gets `params` and the `request`.

```jsx
const router = createBrowserRouter([
  {
    path: "/users/:id",
    loader: async ({ params }) => {
      const res = await fetch(`/api/users/${params.id}`);
      return res.json();
    },
    Component: User,
  },
]);
```

Loaders only work with data routers, not with `<BrowserRouter>`.

## 30: What is useLoaderData?

`useLoaderData` returns what the route's loader returned. You don't need loading flags in the component because the router waits for the loader before rendering it.

```jsx
import { useLoaderData } from "react-router-dom";

function User() {
  const user = useLoaderData();
  return <h1>{user.name}</h1>;
}
```

## 31: What is an action?

An action is a route function that handles writes: creating, updating or deleting data. It runs when a `<Form>` with a non-GET method is submitted to that route. After it finishes, the router reloads the data of the loaders on the page so the UI shows fresh data.

```jsx
{
  path: "/projects/new",
  action: async ({ request }) => {
    const formData = await request.formData();
    const project = await createProject(formData.get("name"));
    return redirect(`/projects/${project.id}`);
  },
  Component: NewProject,
}
```

## 32: What is the Form component?

`<Form>` works like a normal HTML form, but instead of a full page post it sends the data to a route action on the client. The router handles the pending state and then reloads the loaders.

```jsx
import { Form } from "react-router-dom";

function NewProject() {
  return (
    <Form method="post">
      <input name="name" />
      <button type="submit">Create</button>
    </Form>
  );
}
```

Without an `action` prop it posts to the closest route's action. `method="get"` doesn't call an action. It navigates with the form fields in the query string.

## 33: What is errorElement or ErrorBoundary on a route?

In data mode each route can have an `errorElement` (or `ErrorBoundary` component). If a loader, action or render of that route throws, the router renders the error element instead of the route. Errors bubble up to the nearest parent route that has one.

```jsx
{
  path: "/",
  Component: Root,
  ErrorBoundary: RootError,
  children: [/* ... */],
}
```

Put one on the root route at least, otherwise users see the default "Unexpected Application Error" screen.

## 34: What is useRouteError?

`useRouteError` returns the error that was thrown, inside an error element. It can be an `Error`, a thrown response (like a 404) or anything else that was thrown.

```jsx
import { useRouteError, isRouteErrorResponse } from "react-router-dom";

function RootError() {
  const error = useRouteError();

  if (isRouteErrorResponse(error)) {
    return (
      <h1>
        {error.status} {error.statusText}
      </h1>
    );
  }
  return <h1>Something went wrong</h1>;
}
```

## 35: What are optional segments?

Add `?` to the end of a segment to make it optional. Both dynamic and static segments can be optional.

```jsx
<Route path="/:lang?/about" element={<About />} />
// matches /about and /en/about

<Route path="/users/edit?" element={<User />} />
// matches /users and /users/edit
```

## 36: What is a splat route?

A splat route ends with `/*`. It matches everything after that point, and the rest of the path is in `params["*"]`.

```jsx
<Route path="/files/*" element={<FileViewer />} />;

function FileViewer() {
  const params = useParams();
  // URL /files/docs/2026/report.pdf
  // params["*"] === "docs/2026/report.pdf"
}
```

`path="*"` on its own is the catch-all used for 404 pages.

## 37: Does the order of routes matter?

No. Since v6 the router ranks routes by how specific they are, not by order. Static segments beat dynamic ones and dynamic ones beat splats. So `/users/new` wins over `/users/:id` even if `:id` comes first. In v5 you had to use `<Switch>` and order routes carefully, which is no longer needed.

## 38: How do you run the app under a sub path with basename?

If the app is served from `/app` instead of `/`, set `basename`. Then all routes and links are written without the prefix and the router adds it.

```jsx
<BrowserRouter basename="/app">...</BrowserRouter>;

const router = createBrowserRouter(routes, { basename: "/app" });
```

`<Link to="/settings">` then points to `/app/settings`.

## 39: Are routes case sensitive?

No, by default `/About` and `/about` match the same route. Add `caseSensitive` to a route if it must match exactly.

```jsx
<Route path="/Docs" caseSensitive element={<Docs />} />
```

In route objects it is `caseSensitive: true`.

## 40: What is relative linking?

A `to` value that doesn't start with `/` is relative to the route it is rendered in, not to the current URL. Inside `/dashboard`, `<Link to="stats">` goes to `/dashboard/stats` and `<Link to="..">` goes up one route. This lets you move a group of routes to a new path without changing every link inside it.

```jsx
function Dashboard() {
  return (
    <nav>
      <Link to="stats">Stats</Link>
      <Link to="..">Back to home</Link>
    </nav>
  );
}
```

# Moderate Questions (41-80)

## 41: How do you protect routes in declarative mode?

Make a layout route that checks the user. If there is no user it renders `<Navigate>` to the login page, otherwise it renders `<Outlet>`. Save the current location so you can send the user back after login.

```jsx
import { Navigate, Outlet, useLocation } from "react-router-dom";

function RequireAuth() {
  const { user } = useAuth();
  const location = useLocation();

  if (!user) {
    return <Navigate to="/login" replace state={{ from: location }} />;
  }
  return <Outlet />;
}

<Routes>
  <Route element={<RequireAuth />}>
    <Route path="/account" element={<Account />} />
    <Route path="/orders" element={<Orders />} />
  </Route>
  <Route path="/login" element={<Login />} />
</Routes>;
```

This only hides UI. The API must still check auth on every request.

## 42: How do you protect routes in data mode?

Check auth in the loader and `throw redirect(...)` when the user isn't logged in. The page component never renders and no flash of the protected page appears, because the redirect happens before rendering.

```jsx
import { redirect } from "react-router-dom";

async function requireUser(request) {
  const user = await getCurrentUser();
  if (!user) {
    const url = new URL(request.url);
    throw redirect(`/login?redirectTo=${encodeURIComponent(url.pathname)}`);
  }
  return user;
}

const accountRoute = {
  path: "account",
  loader: async ({ request }) => {
    const user = await requireUser(request);
    return { user };
  },
  Component: Account,
};
```

To protect many routes at once, put the check in a parent route loader or, better, in middleware (see question 85). Child loaders run in parallel with the parent, so a parent loader check alone doesn't stop child loaders from running.

## 43: What does redirect do and why do you sometimes throw it?

`redirect(url)` creates a `Response` with status 302 and a `Location` header. When a loader or action returns or throws it, the router navigates to that URL. Throwing is useful inside helper functions: the helper can stop the whole loader without the caller checking the result.

```jsx
loader: async () => {
  const user = await getUser();
  if (!user) throw redirect("/login");
  return { user };
};
```

There is also `redirectDocument` (forces a full page load, for example to another app on the same domain) and `replace` (redirects with a history replace instead of a push).

## 44: How do you show a global loading indicator?

Use `useNavigation`. Its `state` is `"idle"`, `"loading"` (loaders are running for a new page) or `"submitting"` (an action is running).

```jsx
import { Outlet, useNavigation } from "react-router-dom";

function Root() {
  const navigation = useNavigation();
  const busy = navigation.state !== "idle";

  return (
    <>
      {busy && <div className="top-progress-bar" />}
      <div style={{ opacity: busy ? 0.6 : 1 }}>
        <Outlet />
      </div>
    </>
  );
}
```

`navigation.location` tells you where the user is going, and `navigation.formData` has the submitted data during a submit.

## 45: How do you show form validation errors from an action?

Return the errors from the action instead of redirecting, then read them with `useActionData`. Returning a 400 status with `data()` also stops the router from reloading all the loaders for nothing.

```jsx
import { Form, data, redirect, useActionData } from "react-router-dom";

async function action({ request }) {
  const formData = await request.formData();
  const email = String(formData.get("email") ?? "");
  const errors = {};

  if (!email.includes("@")) errors.email = "Enter a valid email";
  if (Object.keys(errors).length) return data({ errors }, { status: 400 });

  await subscribe(email);
  return redirect("/thanks");
}

function Signup() {
  const actionData = useActionData();
  return (
    <Form method="post">
      <input name="email" />
      {actionData?.errors?.email && <p>{actionData.errors.email}</p>}
      <button>Subscribe</button>
    </Form>
  );
}
```

## 46: What is useFetcher and when do you use it instead of Form?

`useFetcher` calls loaders and actions without navigating. The URL stays the same and there is no new history entry. Use it for things like a "like" button, adding to cart, inline edits, or loading data for a combobox. Each fetcher has its own `state`, `data` and `formData`, so many can run at the same time.

```jsx
import { useFetcher } from "react-router-dom";

function LikeButton({ postId, liked }) {
  const fetcher = useFetcher();

  return (
    <fetcher.Form method="post" action={`/posts/${postId}/like`}>
      <button disabled={fetcher.state !== "idle"}>
        {liked ? "Unlike" : "Like"}
      </button>
    </fetcher.Form>
  );
}
```

Use `<Form>` when the submit should move the user to another page or should be in history.

## 47: How do you build optimistic UI with a fetcher?

While the fetcher is submitting, `fetcher.formData` holds the data that was sent. Read the value from there and show it right away. If the action fails, `formData` goes away, the loaders reload and the UI goes back to the real value.

```jsx
function FavoriteButton({ contact }) {
  const fetcher = useFetcher();
  const favorite = fetcher.formData
    ? fetcher.formData.get("favorite") === "true"
    : contact.favorite;

  return (
    <fetcher.Form method="post">
      <button name="favorite" value={favorite ? "false" : "true"}>
        {favorite ? "★" : "☆"}
      </button>
    </fetcher.Form>
  );
}
```

## 48: What is revalidation and when does it happen?

Revalidation means calling the loaders of the current page again so the data is fresh. The router does it on its own:

- after an action runs (from `<Form>`, `useSubmit` or a fetcher)
- when URL search params change for the same route
- when you navigate to the same URL again
- when you call `revalidator.revalidate()`

On normal navigation, only loaders whose route is new or whose params changed run. Parent routes that stay the same keep their data.

## 49: How does shouldRevalidate work?

`shouldRevalidate` is a route function that lets you skip a reload of that route's loader. It gets info about the change and `defaultShouldRevalidate`, which is what the router would do without it. Return `true` or `false`.

```jsx
{
  path: "/projects",
  loader: projectsLoader,
  shouldRevalidate: ({ currentUrl, nextUrl, defaultShouldRevalidate }) => {
    // the list doesn't depend on the "tab" search param
    if (
      currentUrl.pathname === nextUrl.pathname &&
      currentUrl.searchParams.get("tab") !== nextUrl.searchParams.get("tab")
    ) {
      return false;
    }
    return defaultShouldRevalidate;
  },
}
```

Use it to cut slow requests, but be careful: if you skip too much, the page shows old data.

## 50: What is useRevalidator?

`useRevalidator` lets you reload the page loaders yourself. It returns `{ revalidate, state }`. Typical uses are polling, reloading when the window gets focus again, or after a websocket message.

```jsx
import { useEffect } from "react";
import { useRevalidator } from "react-router-dom";

function useRevalidateOnFocus() {
  const revalidator = useRevalidator();

  useEffect(() => {
    const onFocus = () => {
      if (revalidator.state === "idle") revalidator.revalidate();
    };
    window.addEventListener("focus", onFocus);
    return () => window.removeEventListener("focus", onFocus);
  }, [revalidator]);
}
```

## 51: How do you lazy load routes in data mode?

Use the route `lazy` property. It is called the first time the route matches, and the router loads the code and the data at the same time.

```jsx
const router = createBrowserRouter([
  {
    path: "/reports",
    lazy: async () => {
      const { loader, Component, ErrorBoundary } =
        await import("./routes/reports");
      return { loader, Component, ErrorBoundary };
    },
  },
]);
```

Since v7.5 `lazy` can also be an object with one function per property, so the loader can load without waiting for the component code:

```jsx
{
  path: "/reports",
  lazy: {
    loader: async () => (await import("./routes/reports.loader")).loader,
    Component: async () => (await import("./routes/reports")).default,
  },
}
```

Keep `path`, `index` and `children` outside of `lazy`, since the router needs them to match.

## 52: How do you code split routes in declarative mode?

There are no route modules in declarative mode, so use `React.lazy` with `Suspense`.

```jsx
import { lazy, Suspense } from "react";
import { Routes, Route } from "react-router-dom";

const Reports = lazy(() => import("./pages/Reports"));

function App() {
  return (
    <Suspense fallback={<Spinner />}>
      <Routes>
        <Route path="/reports" element={<Reports />} />
      </Routes>
    </Suspense>
  );
}
```

The downside is that the component starts fetching its data only after its code arrives and it renders, so you get a waterfall. Data mode `lazy` avoids that.

## 53: What is useRouteLoaderData?

`useLoaderData` only gives you the data of the route the component belongs to. `useRouteLoaderData(routeId)` gives you the data of any route that is currently matched, usually a parent. Give the route an `id` first.

```jsx
const router = createBrowserRouter([
  {
    id: "root",
    path: "/",
    loader: () => getCurrentUser(),
    Component: Root,
    children: [{ path: "settings", Component: Settings }],
  },
]);

function Settings() {
  const user = useRouteLoaderData("root");
  return <p>Signed in as {user.email}</p>;
}
```

## 54: How do you build breadcrumbs with useMatches and handle?

Every route can have a `handle` object with anything you want in it. `useMatches` returns all matched routes from root to leaf, each with its `handle`, `params` and `loaderData`. Filter the ones that have a breadcrumb.

```jsx
const routes = [
  {
    path: "/",
    Component: Root,
    handle: { crumb: () => <Link to="/">Home</Link> },
    children: [
      {
        path: "projects/:id",
        loader: projectLoader,
        Component: Project,
        handle: { crumb: (data) => <span>{data.name}</span> },
      },
    ],
  },
];

function Breadcrumbs() {
  const matches = useMatches();
  return (
    <ol>
      {matches
        .filter((m) => m.handle?.crumb)
        .map((m) => (
          <li key={m.id}>{m.handle.crumb(m.loaderData)}</li>
        ))}
    </ol>
  );
}
```

In older code you will see `m.data`. It was deprecated in favor of `loaderData` and removed in v8.

## 55: What is useOutletContext?

A parent can pass a value to whatever renders in its outlet with `<Outlet context={...} />`, and the child reads it with `useOutletContext`. It saves you from making a React context for something only one layout and its children need.

```jsx
function Dashboard() {
  const [filter, setFilter] = useState("all");
  return <Outlet context={{ filter, setFilter }} />;
}

function Tasks() {
  const { filter } = useOutletContext();
  return <TaskList filter={filter} />;
}
```

## 56: How do you return a 404 from a loader?

Throw a response with a 404 status. The router stops and renders the closest error boundary, where `isRouteErrorResponse` will be true.

```jsx
import { data } from "react-router-dom";

async function loader({ params }) {
  const product = await getProduct(params.id);
  if (!product) {
    throw data("Product not found", { status: 404 });
  }
  return product;
}
```

You can also throw `new Response("Not found", { status: 404 })`. This way the page component only handles the happy path.

## 57: What is isRouteErrorResponse?

`isRouteErrorResponse(error)` checks if the error in an error boundary came from a thrown response (or `data()`) rather than a real exception. If true, the error has `status`, `statusText` and `data`. Use it to show a "not found" page for 404s and a generic error page for bugs.

```jsx
function ProductError() {
  const error = useRouteError();

  if (isRouteErrorResponse(error) && error.status === 404) {
    return <p>{error.data}</p>;
  }
  if (error instanceof Error) {
    return <p>Unexpected error: {error.message}</p>;
  }
  return <p>Unknown error</p>;
}
```

## 58: What does the data helper do?

`data(value, init)` lets a loader or action return a value together with a status code and headers. The component still gets the plain value from `useLoaderData` / `useActionData`. It replaces the old `json()` helper, which was deprecated in v7.

```jsx
import { data } from "react-router-dom";

export async function action({ request }) {
  const result = await saveForm(await request.formData());
  if (!result.ok) {
    return data({ errors: result.errors }, { status: 422 });
  }
  return data({ ok: true }, { headers: { "X-Saved": "1" } });
}
```

In data mode (client only), you can return plain objects directly from loaders too. Headers mostly matter on the server, in framework mode.

## 59: How do you stream slow data with Await?

Return an object from the loader where the fast data is awaited and the slow data is a promise. The page renders with the fast data, and `<Await>` inside `<Suspense>` shows the slow part when its promise resolves.

```jsx
import { Suspense } from "react";
import { Await, useLoaderData } from "react-router-dom";

async function loader({ params }) {
  const reviews = getReviews(params.id); // not awaited
  const product = await getProduct(params.id);
  return { product, reviews };
}

function Product() {
  const { product, reviews } = useLoaderData();
  return (
    <>
      <h1>{product.name}</h1>
      <Suspense fallback={<p>Loading reviews...</p>}>
        <Await resolve={reviews} errorElement={<p>Could not load reviews</p>}>
          {(list) => <Reviews items={list} />}
        </Await>
      </Suspense>
    </>
  );
}
```

The promise must be inside an object, not the loader's return value itself. v6 needed `defer()` for this. In v7 you return the promise as is. With React 19 you can also read it with `use(reviews)`.

## 60: What is HydrateFallback?

With a data router, the loaders must finish before the first render of a route. `HydrateFallback` (or `hydrateFallbackElement`) is what the user sees while the first loaders run on page load, for example a splash screen. It only shows on that first load, not on later navigations.

```jsx
const router = createBrowserRouter([
  {
    path: "/",
    loader: rootLoader,
    Component: Root,
    HydrateFallback: () => <p>Loading app...</p>,
  },
]);
```

In framework mode it is also used for routes with a `clientLoader` that must run during hydration.

## 61: How does ScrollRestoration work?

In data mode, render `<ScrollRestoration />` once, usually in the root route. It scrolls to the top on new navigations and puts the scroll back where it was when the user goes back or forward. Positions are stored in `sessionStorage`, so they survive a reload.

```jsx
function Root() {
  return (
    <>
      <Outlet />
      <ScrollRestoration />
    </>
  );
}
```

Use `<Link preventScrollReset>` when a link should keep the current scroll, like tabs or filters in the middle of a page. In declarative mode there is no built-in scroll restoration, so you write a small effect yourself.

## 62: How do you warn the user about unsaved changes?

Use `useBlocker` (data mode only). Pass `true` or a function that decides if the navigation should be blocked. Then show your own dialog and call `proceed()` or `reset()`.

```jsx
import { useBlocker } from "react-router-dom";

function EditForm() {
  const [dirty, setDirty] = useState(false);
  const blocker = useBlocker(
    ({ currentLocation, nextLocation }) =>
      dirty && currentLocation.pathname !== nextLocation.pathname,
  );

  return (
    <>
      <form onChange={() => setDirty(true)}>{/* fields */}</form>
      {blocker.state === "blocked" && (
        <dialog open>
          <p>Leave without saving?</p>
          <button onClick={() => blocker.proceed()}>Leave</button>
          <button onClick={() => blocker.reset()}>Stay</button>
        </dialog>
      )}
    </>
  );
}
```

`useBlocker` only covers navigation inside the app. Closing the tab or reloading needs `useBeforeUnload`.

## 63: What is useBeforeUnload?

It is a small wrapper over the browser `beforeunload` event. It runs before the page is unloaded, which is the only point where you can ask the browser to show its "leave site?" prompt or quickly save something to `localStorage`.

```jsx
import { useCallback } from "react";
import { useBeforeUnload } from "react-router-dom";

function Editor({ text, dirty }) {
  useBeforeUnload(
    useCallback(
      (event) => {
        localStorage.setItem("draft", text);
        if (dirty) event.preventDefault();
      },
      [text, dirty],
    ),
  );
  return null;
}
```

## 64: How do you test components that use React Router?

The component needs a router around it, or hooks like `useParams` throw. For simple components wrap them in `<MemoryRouter initialEntries={[...]}>`. For data mode use `createMemoryRouter`, or `createRoutesStub` which v7 added for exactly this.

```jsx
import { render, screen } from "@testing-library/react";
import { createRoutesStub } from "react-router-dom";

test("shows the user name", async () => {
  const Stub = createRoutesStub([
    {
      path: "/users/:id",
      Component: User,
      loader: () => ({ name: "Ana" }),
    },
  ]);

  render(<Stub initialEntries={["/users/1"]} />);
  expect(await screen.findByText("Ana")).toBeInTheDocument();
});
```

## 65: How do you change one search param without losing the others?

Passing a new object to `setSearchParams` replaces the whole query string. To change only one key, pass a function and edit the previous params.

```jsx
const [searchParams, setSearchParams] = useSearchParams();

function setPage(page) {
  setSearchParams((prev) => {
    prev.set("page", String(page));
    return prev;
  });
}

function clearFilters() {
  setSearchParams((prev) => {
    prev.delete("color");
    prev.delete("size");
    prev.set("page", "1");
    return prev;
  });
}
```

Unlike React state, calls in the same tick are not queued, so two calls in a row can overwrite each other. Do all changes in one call. Pass `{ replace: true }` as the second argument if every change shouldn't create a history entry.

## 66: How do you build a search form with Form method get?

A `<Form method="get">` doesn't run an action. It navigates to the form's action URL with the fields in the query string, the same as an HTML form. The loader reads them from `request.url`.

```jsx
async function loader({ request }) {
  const q = new URL(request.url).searchParams.get("q") ?? "";
  return { q, results: await search(q) };
}

function Search() {
  const { q, results } = useLoaderData();
  return (
    <>
      <Form method="get">
        <input name="q" defaultValue={q} />
        <button>Search</button>
      </Form>
      <Results items={results} />
    </>
  );
}
```

The search lives in the URL, so it can be bookmarked, shared and works with the back button.

## 67: What is useSubmit?

`useSubmit` submits a form or data from code. It does the same thing as `<Form>`, so use it when you need to submit on an event other than clicking a submit button, like typing in a search box.

```jsx
import { Form, useSubmit } from "react-router-dom";

function SearchBox({ q }) {
  const submit = useSubmit();

  return (
    <Form onChange={(e) => submit(e.currentTarget, { replace: q !== null })}>
      <input name="q" defaultValue={q ?? ""} />
    </Form>
  );
}
```

Using `replace` here keeps the history from filling up with one entry per key press.

## 68: How do you handle several different submits in one action?

Give each submit button a `name` and `value` (often `intent`) and branch on it in the action. The value of the clicked button is part of the form data.

```jsx
async function action({ request, params }) {
  const formData = await request.formData();
  const intent = formData.get("intent");

  switch (intent) {
    case "update":
      await updateTask(params.id, formData.get("title"));
      return { ok: true };
    case "delete":
      await deleteTask(params.id);
      return redirect("/tasks");
    default:
      throw data("Unknown intent", { status: 400 });
  }
}

<Form method="post">
  <input name="title" />
  <button name="intent" value="update">
    Save
  </button>
  <button name="intent" value="delete">
    Delete
  </button>
</Form>;
```

## 69: How do you show pending state for one link?

`NavLink` gets `isPending` while the router is loading the page that link points to. Use it to show a spinner or style next to the clicked item, for example in a sidebar list.

```jsx
<NavLink
  to={`/contacts/${contact.id}`}
  className={({ isActive, isPending }) =>
    isActive ? "active" : isPending ? "pending" : ""
  }
>
  {contact.name}
</NavLink>
```

`isPending` only works with data routers, since declarative mode has no loading step.

## 70: What are generatePath and href used for?

They build a URL from a route pattern and params, so you don't glue strings together by hand. Values are URL encoded for you.

```jsx
import { generatePath, href } from "react-router-dom";

generatePath("/users/:id/posts/:postId", { id: "7", postId: "42" });
// "/users/7/posts/42"

href("/users/:id", { id: "7" });
// "/users/7"
```

`href` was added in v7. In framework mode it is type checked against your real routes, so a wrong path or a missing param is a TypeScript error.

## 71: What is matchPath?

`matchPath(pattern, pathname)` checks one path against one pattern outside of rendering. It returns `null` or a match object with `params`, `pathname` and `pathnameBase`.

```jsx
import { matchPath } from "react-router-dom";

const match = matchPath("/projects/:id", "/projects/12");
// { params: { id: "12" }, pathname: "/projects/12", ... }

const isProjectPage = !!matchPath(
  { path: "/projects", end: false },
  location.pathname,
);
```

It is useful for things like deciding to hide a header on some pages. `useMatch` is the hook version for the current location.

## 72: What is useRoutes?

`useRoutes` renders routes from an array of route objects instead of JSX `<Route>` elements. It works with `<BrowserRouter>`, so it is a way to keep a route config in plain JS without moving to data mode.

```jsx
import { useRoutes } from "react-router-dom";

function App() {
  return useRoutes([
    { path: "/", element: <Home /> },
    {
      path: "/admin",
      element: <AdminLayout />,
      children: [{ path: "users", element: <AdminUsers /> }],
    },
    { path: "*", element: <NotFound /> },
  ]);
}
```

Loaders and actions in these objects are ignored. They only work with a data router.

## 73: What is createRoutesFromElements?

It turns JSX `<Route>` elements into route objects. It lets you use data mode with the JSX route style you know from declarative mode.

```jsx
import {
  createBrowserRouter,
  createRoutesFromElements,
  Route,
} from "react-router-dom";

const router = createBrowserRouter(
  createRoutesFromElements(
    <Route path="/" element={<Root />} errorElement={<RootError />}>
      <Route index element={<Home />} />
      <Route path="users/:id" loader={userLoader} element={<User />} />
    </Route>,
  ),
);
```

It is the same thing as writing the objects yourself. Pick the style the team reads more easily.

## 74: What arguments does a loader get?

A loader gets one object with:

- `params`: the dynamic segments of the URL
- `request`: a Fetch `Request` with the full URL, headers and an abort `signal`
- `context`: values from middleware or the server (more in question 85)

```jsx
async function loader({ request, params }) {
  const url = new URL(request.url);
  const page = Number(url.searchParams.get("page") ?? 1);

  const res = await fetch(`/api/teams/${params.teamId}/members?page=${page}`, {
    signal: request.signal,
  });
  if (!res.ok) throw data("Failed to load", { status: res.status });
  return res.json();
}
```

Loaders get a `Request` and not the location so the same function can run in the browser and on the server.

## 75: Why should you pass request.signal to fetch in a loader?

If the user clicks another link before the loader finishes, the router aborts that navigation and the signal fires. Passing it to `fetch` cancels the HTTP request too, so you don't waste bandwidth and the server can stop work. The router already ignores results from aborted loaders, so this is about cleaning up, not about correctness.

```jsx
loader: ({ params, request }) =>
  fetch(`/api/search?q=${params.q}`, { signal: request.signal }),
```

## 76: How do you upload files with Form?

Set `encType="multipart/form-data"` on the form, just like in HTML. In the action, `request.formData()` gives you `File` objects.

```jsx
<Form method="post" encType="multipart/form-data">
  <input type="file" name="avatar" accept="image/*" />
  <button>Upload</button>
</Form>;

async function action({ request }) {
  const formData = await request.formData();
  const file = formData.get("avatar");
  if (!(file instanceof File) || file.size === 0) {
    return data({ error: "Pick a file" }, { status: 400 });
  }
  await uploadToApi(file);
  return redirect("/profile");
}
```

## 77: How do you submit JSON instead of form data?

Pass `encType: "application/json"` to `useSubmit` or `fetcher.submit`. In the action read it with `request.json()`.

```jsx
const fetcher = useFetcher();

fetcher.submit(
  { items: cart.items, coupon: "SPRING" },
  { method: "post", action: "/checkout", encType: "application/json" },
);

async function action({ request }) {
  const { items, coupon } = await request.json();
  return placeOrder(items, coupon);
}
```

This is useful when the data is nested or isn't coming from a real form.

## 78: How do you upgrade from v6 to v7?

The upgrade is small if you first turn on the v6 future flags one by one and fix any warnings:

- `v7_relativeSplatPath`, `v7_startTransition`
- in data mode also `v7_fetcherPersist`, `v7_normalizeFormMethod`, `v7_partialHydration`, `v7_skipActionErrorRevalidation`

Then update to v7. Other things to know: React 18 is the minimum, `json()` and `defer()` are deprecated (return objects or use `data()`), and you can change imports from `react-router-dom` to `react-router` when you like. Since v7 runs state updates in `startTransition`, `React.lazy` components inside routes behave better without extra code.

## 79: How do you upgrade from react-router-dom v7 to React Router v8?

The `react-router-dom` package doesn't exist in v8. Change the imports first while still on v7, where both work:

```js
// before
import { Link, createBrowserRouter, RouterProvider } from "react-router-dom";

// after
import { Link, createBrowserRouter } from "react-router";
import { RouterProvider } from "react-router/dom";
```

Other v8 changes: React 19.2.7 and Node 22.22 are the minimum, packages are ESM only, middleware is always on (so `context` is always a `RouterContextProvider`), and the deprecated `data` field on matches and in `meta` is gone in favor of `loaderData`.

## 80: What is useFetchers?

`useFetchers` returns all fetchers that are currently running, from any component. It is used when one part of the UI needs to know about work started in another part. For example, a cart badge can include items that are still being added, or a list can hide rows that are being deleted.

```jsx
import { useFetchers } from "react-router-dom";

function CartCount({ count }) {
  const fetchers = useFetchers();
  const adding = fetchers.filter(
    (f) => f.formData?.get("intent") === "add-to-cart",
  ).length;

  return <span>{count + adding}</span>;
}
```

You can also give a fetcher a `key` with `useFetcher({ key: "cart" })` and read the same fetcher from another component with the same key.

# Advanced Questions (81-120)

## 81: How do data routers avoid request waterfalls?

With fetching in `useEffect`, a parent component renders, fetches, then renders its child, which only then starts its own fetch. Each level waits for the one above. A data router knows all matched routes from the URL before anything renders, so it calls the loaders of every matched route at the same time. With `lazy` routes it also loads route code and data in parallel. Total wait is the slowest loader, not the sum of all of them.

## 82: Loaders vs fetching in useEffect: what are the trade-offs?

Loaders ("fetch then render") start earlier, run in parallel, handle race conditions and cancellation, and the component gets data without loading flags. After actions the data reloads on its own. The cost is that the page waits for the data before it shows, so slow loaders need `Await` streaming or pending UI, and the data code is tied to the router. Fetching in `useEffect` ("render then fetch") is simpler for small widgets but leads to waterfalls, flicker and race bugs. Many teams use loaders together with TanStack Query (question 104) to get both early fetching and a cache.

## 83: What happens if the user clicks a second link while the first is still loading?

The router cancels the first navigation. Its `request.signal` aborts, any result that still comes back is ignored, and only the latest navigation is committed. This means you never see data of page A show up on page B because A was slower. Pending submissions work the same way: a new navigation interrupts a loading navigation, and the action result is still used for revalidation. If you fetch in effects you have to do this yourself with cleanup flags or `AbortController`.

## 84: How does the router handle race conditions between fetchers and revalidation?

Each fetcher has its own lifecycle, so several can run at once. After any action, the router reloads the page loaders and also reloads idle fetchers that called `fetcher.load`. If a new action finishes while an older revalidation is still running, the old one is thrown away and a new one starts, so the last write wins on screen. Since v7, fetchers by default stay around until they are idle even if their component unmounts (`v7_fetcherPersist` behavior), so a delete button in a row that disappears optimistically still finishes its request.

## 85: What is middleware in React Router and how do you use it?

Middleware runs before and after the loaders and actions of a route and its children. It is the right place for auth, logging and setting up shared values. In v7 data mode you turn it on with the `v8_middleware` future flag. In v8 it is always on. Values are passed with typed contexts created by `createContext`.

```jsx
import { createBrowserRouter, createContext, redirect } from "react-router-dom";

const userContext = createContext(null);

async function authMiddleware({ context }, next) {
  const user = await getCurrentUser();
  if (!user) throw redirect("/login");
  context.set(userContext, user);
  await next();
}

const router = createBrowserRouter(
  [
    {
      path: "/app",
      middleware: [authMiddleware],
      loader: ({ context }) => ({ user: context.get(userContext) }),
      Component: AppLayout,
      children: [/* every child is protected */],
    },
  ],
  { future: { v8_middleware: true } },
);
```

Unlike a parent loader, middleware runs before any child loader starts, so a redirect here really stops all of them.

## 86: How is the context object different with middleware on?

Without middleware, `context` in data mode was just whatever object you passed. With middleware on, it is a `RouterContextProvider` instance and you read and write it with `context.get(key)` and `context.set(key, value)`. Keys are made with `createContext(defaultValue)`, which gives you type safety in TypeScript and avoids name clashes. You can give initial values per navigation with the router's `getContext` option. On the server in framework mode, `getLoadContext` must return a `RouterContextProvider` in v8; returning a plain object is no longer supported.

## 87: What is dataStrategy?

`dataStrategy` is a `createBrowserRouter` option that controls how loaders and actions are run. By default all matching loaders run in parallel. With your own strategy you can, for example, load all routes in one request, add shared caching, or pass extra arguments to handlers.

```jsx
const router = createBrowserRouter(routes, {
  async dataStrategy({ matches }) {
    const toRun = matches.filter((m) => m.shouldLoad);
    const results = await Promise.all(
      toRun.map((m) =>
        m.resolve(async (handler) => {
          const start = performance.now();
          const result = await handler();
          console.log(m.route.id, performance.now() - start, "ms");
          return result;
        }),
      ),
    );
    return Object.fromEntries(results.map((r, i) => [toRun[i].route.id, r]));
  },
});
```

It must return an object keyed by route id. Always call `match.resolve()` for matches that should load, so `lazy` routes still get processed. Most apps never need this. It is meant for library authors and special cases.

## 88: What is patchRoutesOnNavigation?

In a very large app, even the route table can be big. `patchRoutesOnNavigation` lets you start with a small route tree and add routes when a path doesn't match yet (sometimes called "fog of war"). It is called with the `path` and a `patch` function.

```jsx
const router = createBrowserRouter(
  [{ id: "root", path: "/", Component: Root, children: [] }],
  {
    async patchRoutesOnNavigation({ path, patch }) {
      if (path.startsWith("/admin")) {
        const { adminRoutes } = await import("./admin/routes");
        patch("root", adminRoutes);
      }
    },
  },
);
```

`patch(null, routes)` adds routes at the top level. It is also called for fetcher calls to unknown paths. Framework mode does this for you based on the route manifest.

## 89: Why is the object form of lazy faster than the function form?

With `lazy: () => import("./route")` the router has to download the whole module, component included, before it can call the loader. With the object form, each property has its own loader function, so you can split the loader into a small file and start fetching data right away while the bigger component code downloads.

```jsx
{
  path: "/analytics",
  lazy: {
    loader: async () => (await import("./analytics/loader")).loader,
    Component: async () => (await import("./analytics/page")).default,
    ErrorBoundary: async () => (await import("./analytics/error")).default,
  },
}
```

A small detail: things like `middleware` and `shouldRevalidate` that are needed early should also be split out, or put on the route directly.

## 90: How do errors bubble through nested routes?

When a loader, action or render throws, the router renders the closest `ErrorBoundary` at or above that route. Parent layouts above it still render normally, so a broken widget route doesn't wipe out the navigation bar. If an action throws, the error goes to the boundary of the route that owns the action. If no route has a boundary, the router uses its built-in default page. A good setup is a root boundary for the whole app plus boundaries on important sections so one failure stays local.

## 91: What happens if the ErrorBoundary itself throws?

The error goes to the next boundary above it. If the root error boundary throws, the router shows its default error screen. So keep error boundaries simple: no loader data that might be missing (the route's own loader may have failed, so `useLoaderData` there can be `undefined`), no complex hooks. Read parent data with `useRouteLoaderData` and check for `undefined`.

## 92: How do you server render with data mode without framework mode?

Use the static APIs on the server: `createStaticHandler` runs the loaders for a request, `createStaticRouter` builds a router from the result, and `StaticRouterProvider` renders it.

```jsx
import { renderToString } from "react-dom/server";
import {
  createStaticHandler,
  createStaticRouter,
  StaticRouterProvider,
} from "react-router-dom";
import { routes } from "./routes.js";

const handler = createStaticHandler(routes);

export async function render(request) {
  const context = await handler.query(request);
  if (context instanceof Response) return context; // redirect

  const router = createStaticRouter(handler.dataRoutes, context);
  const html = renderToString(
    <StaticRouterProvider router={router} context={context} />,
  );
  return new Response(`<!DOCTYPE html>${html}`, {
    status: context.statusCode,
    headers: { "Content-Type": "text/html" },
  });
}
```

On the client, `createBrowserRouter(routes)` picks up `window.__staticRouterHydrationData` that `StaticRouterProvider` put in the page, so loaders don't run again on hydration. Wire up the client entry, assets and streaming yourself, or use framework mode, which does all of it.

## 93: What is hydrationData?

`hydrationData` is a `createBrowserRouter` option with the loader data, action data and errors that the server already has. The router starts in that state instead of calling the loaders again on page load. `StaticRouterProvider` writes it to `window.__staticRouterHydrationData` and the browser router reads it by default. You can pass only part of it: routes with missing data run their loaders, and `HydrateFallback` shows while they do (partial hydration).

## 94: What is framework mode and how is it different from data mode?

Framework mode is React Router used through `@react-router/dev` and its Vite plugin. Routes are listed in `app/routes.ts` and each route is a module that exports `loader`, `action`, `default` component, `ErrorBoundary`, `meta` and so on.

```ts
// app/routes.ts
import {
  type RouteConfig,
  index,
  route,
  layout,
} from "@react-router/dev/routes";

export default [
  index("routes/home.tsx"),
  layout("routes/dashboard-layout.tsx", [
    route("projects/:id", "routes/project.tsx"),
  ]),
] satisfies RouteConfig;
```

On top of data mode it adds server rendering, server-only loaders and actions, automatic code splitting, prerendering, SPA mode, `<Link prefetch>` and generated types. You trade some control over the build for a lot less setup.

## 95: How does type safety work in framework mode?

React Router generates types for each route module in a `+types` folder. You import `Route` from there and get typed `params`, `loaderData` and `actionData` without writing them yourself.

```tsx
// app/routes/project.tsx
import type { Route } from "./+types/project";

export async function loader({ params }: Route.LoaderArgs) {
  // params.id is typed as string
  return { project: await getProject(params.id) };
}

export default function Project({ loaderData }: Route.ComponentProps) {
  return <h1>{loaderData.project.name}</h1>;
}
```

In data mode there is no type generation. You type `useLoaderData<typeof loader>()` by hand.

## 96: What are clientLoader and clientAction?

In framework mode, `loader` and `action` run on the server. `clientLoader` and `clientAction` run in the browser. You use them to add a browser cache, call a browser-only API, or skip the server call. Inside them you can call `serverLoader()` / `serverAction()` to still get the server data.

```tsx
let cache: unknown;

export async function clientLoader({ serverLoader }: Route.ClientLoaderArgs) {
  if (!cache) cache = await serverLoader();
  return cache;
}
clientLoader.hydrate = true as const;
```

With `hydrate = true` the client loader also runs on the first page load, and you should export a `HydrateFallback` for that moment.

## 97: What are SPA mode and prerendering in framework mode?

In `react-router.config.ts`, `ssr: false` builds a single page app: no server needed, only `clientLoader`s run, and you get a static `index.html` you can host anywhere. `prerender` builds HTML at build time for chosen paths, so static pages like the home page or docs load fast and are good for SEO, while the rest still works as an SPA or with SSR.

```ts
import type { Config } from "@react-router/dev/config";

export default {
  ssr: false,
  prerender: ["/", "/about", "/pricing"],
} satisfies Config;
```

## 98: How do you avoid an open redirect after login?

A common pattern is `/login?redirectTo=/orders`. If you redirect to that value without checking it, an attacker can send `?redirectTo=https://evil.example` or `//evil.example` and use your trusted domain to send users to a phishing site.

```jsx
function safeRedirect(to, fallback = "/") {
  if (typeof to !== "string" || !to.startsWith("/") || to.startsWith("//")) {
    return fallback;
  }
  return to;
}

async function action({ request }) {
  const formData = await request.formData();
  await login(formData);
  const url = new URL(request.url);
  return redirect(safeRedirect(url.searchParams.get("redirectTo")));
}
```

Also watch out for backslashes (`/\evil.example`), which some browsers treat as `//`. Checking against a list of allowed paths is even safer.

## 99: What security issues come with URL params and search params?

Everything in the URL is user input. Don't put params into `dangerouslySetInnerHTML`, and don't use them as a link `href` without checking the protocol, because `javascript:` URLs can run code (React 19 blocks them in `href`, but you should not rely on it alone). Don't trust IDs in params for access control: the loader or API must check that the user can see that record. Don't put secrets or tokens in the URL, since they end up in history, logs and `Referer` headers.

## 100: How do you protect actions from CSRF?

`<Form>` sends normal requests that include cookies. In data mode the actions run in the browser and call your API, so the API must protect itself: use `SameSite=Lax` or `Strict` cookies, check the `Origin` header, or use CSRF tokens. In framework mode the actions run on your server, so the same rules apply to them directly. Never change data in a loader (a GET), because GET requests are easy to trigger from other sites with an image tag or a link.

## 101: Which router hooks cause extra re-renders and how do you limit them?

Hooks like `useNavigation`, `useLocation` and `useSearchParams` re-render the component every time that state changes. `useNavigation` changes at least twice per navigation (loading, then idle), and `useLocation` changes on every URL change. If you call them high in the tree, in a big layout, the whole subtree re-renders. Move them into small leaf components (a progress bar, an active tab), and pass only what a child needs. In v8.4 the router split its internal contexts so that components re-render less when unrelated router state changes, but keeping these hooks low is still the main fix.

## 102: How does link prefetching work?

In framework mode, `<Link prefetch="intent">` loads the route's code and data when the user hovers or focuses the link, so the click feels instant. Other values are `"render"` (as soon as the link shows), `"viewport"` (when it scrolls into view) and `"none"` (default). It adds `<link rel="prefetch">` tags for the data and modules.

```tsx
<Link to="/pricing" prefetch="intent">
  Pricing
</Link>
```

Data mode has no `prefetch` prop. You can warm things up yourself, for example by calling the `import()` of a lazy route on hover, or by prefilling a query cache.

## 103: How would you organize routes in a large app?

Keep the top level route config small and split by feature: each area (`billing`, `admin`, `settings`) exports its own routes array, loaded with `lazy` or `patchRoutesOnNavigation`. Keep each route's loader, action and component next to each other in one folder. Use layout routes for shared shells and auth checks instead of repeating them. Give routes stable `id`s where other code uses `useRouteLoaderData`. In framework mode, `prefix()` and `layout()` in `routes.ts` help with the same grouping.

## 104: How do you combine loaders with TanStack Query?

Use the loader to start or reuse a query with the shared `queryClient`, and the component reads from the same query with `useQuery` or `useSuspenseQuery`. The loader makes the request start early and in parallel. The query cache gives you caching, background refresh and deduping.

```jsx
const projectQuery = (id) => ({
  queryKey: ["project", id],
  queryFn: () => fetchProject(id),
  staleTime: 30_000,
});

const projectRoute = {
  path: "projects/:id",
  loader: async ({ params }) => {
    await queryClient.ensureQueryData(projectQuery(params.id));
    return { id: params.id };
  },
  action: async ({ request, params }) => {
    await updateProject(params.id, await request.formData());
    await queryClient.invalidateQueries({ queryKey: ["project", params.id] });
    return { ok: true };
  },
  Component: Project,
};

function Project() {
  const { id } = useLoaderData();
  const { data: project } = useSuspenseQuery(projectQuery(id));
  return <h1>{project.name}</h1>;
}
```

## 105: How do you customize scroll restoration?

`<ScrollRestoration>` stores positions by `location.key` by default, so each history entry has its own position. Pass `getKey` to change that. Keying by pathname means returning to a list page later (not only via back) restores its scroll.

```jsx
<ScrollRestoration
  getKey={(location, matches) => {
    const paths = ["/", "/products"];
    return paths.includes(location.pathname) ? location.pathname : location.key;
  }}
/>
```

If the page scrolls inside a container instead of the window, the built-in component won't see it. You have to save and restore that element's `scrollTop` yourself.

## 106: What is the difference between route relative and path relative links?

By default `..` in a link goes up one route in the route tree, not one segment in the URL. That matters when a route path has more than one segment. With `relative="path"`, `..` removes one URL segment instead.

```jsx
// route: path "contacts/:id/edit" (one route, three segments)
<Link to="..">Cancel</Link>
// goes to the parent route, for example "/"

<Link to=".." relative="path">Cancel</Link>
// goes to "/contacts/42"
```

`relative` also works on `useNavigate`, `<Form>` and `useSubmit`.

## 107: How did relative links inside splat routes change in v7?

In v6, links inside a splat route (`dashboard/*`) were resolved from the part of the path before the `*`. So at `/dashboard/team`, `<Link to="settings">` went to `/dashboard/settings`. That was confusing and different from how `..` worked. In v7 (the `v7_relativeSplatPath` flag in v6) the splat part counts as a normal path, so the same link goes to `/dashboard/team/settings`. When upgrading, check links in splat routes and descendant `<Routes>` and change them to `../settings` if you need the old result.

## 108: How does React Router treat trailing slashes?

For matching, `/about` and `/about/` match the same route. Relative links can still behave differently, because the router resolves them from the route, not the raw URL, which is why `..` is predictable. The router does not redirect between the two forms on its own. If you care about one canonical URL for SEO, add a redirect at the server or CDN level. In framework mode v8, the data requests for loaders also keep the trailing slash, so your loader sees the same URL the user typed.

## 109: When should state live in search params instead of React state?

Put state in the URL when users expect to share, bookmark or go back to it: filters, sorting, page number, search text, selected tab. Keep it in React state when it is temporary or private: open menus, half-typed inputs, hover state. URL state needs parsing and validation (everything is a string and can be edited by hand), and every change runs loaders again by default, so debounce search inputs and use `replace` for changes that shouldn't add history entries.

```jsx
const [params, setParams] = useSearchParams();
const page = Math.max(1, Number(params.get("page")) || 1);
const sort = ["price", "newest"].includes(params.get("sort"))
  ? params.get("sort")
  : "newest";
```

## 110: How do you build a modal that has its own URL?

Open the modal by linking to its route and passing the current location as `background` state. When `background` exists, render the main routes with that location and render the modal route on top. When someone opens the URL directly, there is no state, so the full page shows instead.

```jsx
function App() {
  const location = useLocation();
  const background = location.state?.background;

  return (
    <>
      <Routes location={background || location}>
        <Route path="/" element={<Gallery />} />
        <Route path="/photos/:id" element={<PhotoPage />} />
      </Routes>
      {background && (
        <Routes>
          <Route path="/photos/:id" element={<PhotoModal />} />
        </Routes>
      )}
    </>
  );
}

<Link to={`/photos/${photo.id}`} state={{ background: location }}>
  <img src={photo.thumb} alt={photo.title} />
</Link>;
```

Closing the modal is just `navigate(-1)`.

## 111: What are the edge cases of useBlocker?

`useBlocker` can't stop the browser back button from changing the URL, since `popstate` fires after the fact. For back and forward, the router puts the URL back and then shows the blocked state. It doesn't cover reloads, closing the tab or typing a new URL, so pair it with `useBeforeUnload`. Only one blocker can be active at a time. Your blocker function should not block navigation that your own save triggers. A common pattern is to skip blocking when `navigation.state === "submitting"` or when the next path is the success page. In declarative `<BrowserRouter>` apps it doesn't work at all.

## 112: How do view transitions work in React Router?

In v7 you can pass `viewTransition` to `Link`, `NavLink`, `Form` and `navigate`, and the router would wrap the DOM update in `document.startViewTransition()`. `useViewTransitionState(to)` and NavLink's `isTransitioning` let you set `view-transition-name` to the right element.

```jsx
<NavLink to={`/images/${id}`} viewTransition>
  {({ isTransitioning }) => (
    <img
      src={src}
      style={{ viewTransitionName: isTransitioning ? "hero" : "none" }}
    />
  )}
</NavLink>
```

In v8.5 these APIs were deprecated in favor of React's own `<ViewTransition>` component (React 19.3 and later). They still work, so you'll see them in code, but new code on React 19.3+ should use React's component.

## 113: How does BrowserRouter use the History API?

On a link click the router calls `history.pushState` (or `replaceState`) with a state object that holds a unique `key`, your `state` and an index, then updates its own location and re-renders. When the user presses back or forward the browser fires `popstate`, the router reads the new URL and state and renders that. `pushState` never makes a request, which is why the server must return `index.html` for any app path, or a reload on `/users/5` gives a 404. `HashRouter` uses the hash instead, so the server never sees the path.

## 114: What is the flushSync option and why is RouterProvider imported from a DOM package?

The router wraps its updates in `React.startTransition` by default. That is good for performance but means the DOM may not update right away. `navigate(to, { flushSync: true })` (and the same option on `useSubmit` and fetchers) makes the update synchronous with `ReactDOM.flushSync`, for example when you need to focus an element on the new page immediately. Since the core `react-router` package doesn't depend on `react-dom`, the version of `RouterProvider` that knows about `flushSync` lives in `react-router/dom`. `react-router-dom` re-exports that one, and in v8 you import it from `react-router/dom` directly.

## 115: How do you unit test loaders and actions?

Loaders and actions are plain async functions that take a `Request` and `params`, so you can call them directly in Node without rendering anything.

```js
import { test, expect } from "vitest";
import { loader, action } from "./project.js";

test("loader throws 404 for missing project", async () => {
  const request = new Request("http://localhost/projects/999");
  await expect(
    loader({ request, params: { id: "999" } }),
  ).rejects.toMatchObject({ init: { status: 404 } });
});

test("action redirects after create", async () => {
  const body = new FormData();
  body.set("name", "Website");
  const request = new Request("http://localhost/projects/new", {
    method: "POST",
    body,
  });
  const response = await action({ request, params: {} });
  expect(response.status).toBe(302);
  expect(response.headers.get("Location")).toMatch(/^\/projects\//);
});
```

`data()` creates an object with `data` and `init`, while `redirect()` returns a real `Response`, which is why the checks look different. For the full flow, render with `createRoutesStub` and check the UI.

## 116: What are descendant routes and why are they a problem in data mode?

Descendant routes are `<Routes>` rendered deep inside a component, like `<Route path="settings/*" element={<Settings />} />` where `Settings` renders its own `<Routes>`. The router only learns about them when that component renders. That works in declarative mode, but in data mode loaders, actions, error elements and `useMatches` only know about routes passed to `createBrowserRouter`, so descendant routes get none of those features. When moving to data mode, lift them into the `children` of the route config. You also can't put a `<BrowserRouter>` inside another router; it throws "You cannot render a <Router> inside another <Router>".

## 117: Why does my loader seem to run too often, or not at all?

Common reasons:

- A loader runs on every search param change. Add `shouldRevalidate` if the data doesn't depend on that param.
- After every action, all loaders on the page run again. Return 4xx from failed actions to skip that (default in v7), or use `shouldRevalidate`.
- `createBrowserRouter` is called inside a component, so a new router is created on every render. Create it once at module level.
- A loader on a route rendered through descendant `<Routes>` never runs (question 116).

A `console.log` of `request.url` and `request.method` in the loader, plus the Network tab, usually shows the cause quickly.

## 118: How do you choose between React Router, TanStack Router and Next.js?

React Router is the safe default for client-rendered React apps and has the biggest user base, and framework mode gives you SSR without moving to another framework. TanStack Router is client first with very strong TypeScript types for routes and search params and built-in caching, which is good for complex dashboards. Next.js is a full framework with React Server Components, image handling and tight Vercel integration, better when you want the whole stack chosen for you. For an existing app on `react-router-dom`, staying on React Router and moving step by step to data or framework mode is usually cheaper than a rewrite.

## 119: How would you design routing for a multi-step checkout?

Give each step its own URL (`/checkout/shipping`, `/checkout/payment`, `/checkout/review`) under a `checkout` layout route, so back and refresh work. Keep the order data on the server or in a cart session, not only in memory, so a refresh doesn't lose it. Each step's loader checks that previous steps are done and redirects back if not, and each step's action validates and redirects to the next step. The layout uses `useMatches` or `handle` to show the progress bar. The final submit uses an action that returns errors with `data(..., { status: 400 })` on failure and redirects with `replace` to the confirmation page on success, so the user can't go back and pay twice.

```jsx
{
  path: "checkout",
  Component: CheckoutLayout,
  children: [
    { index: true, loader: () => redirect("shipping") },
    { path: "shipping", handle: { step: 1 }, loader: shippingLoader, action: shippingAction, Component: Shipping },
    { path: "payment", handle: { step: 2 }, loader: requireShipping, action: paymentAction, Component: Payment },
    { path: "review", handle: { step: 3 }, loader: requirePayment, action: placeOrder, Component: Review },
  ],
}
```

## 120: How would you move a big declarative app to data mode step by step?

You don't have to rewrite everything at once:

1. Switch from `<BrowserRouter>` to `createBrowserRouter` with a single splat route that renders your existing `<App />`: `createBrowserRouter([{ path: "*", Component: App }])`. Everything works as before, and you can now use data APIs.
2. Move routes from the `<Routes>` in `App` into the route config one at a time, starting with simple leaf pages. Add their loaders and remove the `useEffect` fetching.
3. Add an `ErrorBoundary` on the root route early, so failures in new loaders show something useful.
4. Turn form handling into actions, add `useNavigation` pending UI, and use `lazy` for heavy pages.
5. Change imports from `react-router-dom` to `react-router` so the later move to v8 is a find and replace.

Test each step on its own, since the old and new routes live side by side the whole time.
