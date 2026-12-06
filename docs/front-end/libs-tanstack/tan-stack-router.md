# TanStack Router Interview Questions and Answers

_Last updated: December 6, 2026_

This file has 120 interview questions and answers about TanStack Router: 40 easy, 40 moderate and 40 advanced. The answers target TanStack Router v1 for React (the `@tanstack/react-router` package). Most examples use file-based routing with the Vite plugin, since that is what the docs recommend for new projects.

## Table of Contents

- [Easy Questions (1-40)](#easy-questions-1-40)
- [Moderate Questions (41-80)](#moderate-questions-41-80)
- [Advanced Questions (81-120)](#advanced-questions-81-120)

### Easy Questions (1-40)

- [1: What is TanStack Router?](#1-what-is-tanstack-router)
- [2: How is TanStack Router different from React Router?](#2-how-is-tanstack-router-different-from-react-router)
- [3: How do you install TanStack Router in a Vite project?](#3-how-do-you-install-tanstack-router-in-a-vite-project)
- [4: What is a route tree?](#4-what-is-a-route-tree)
- [5: What is the root route?](#5-what-is-the-root-route)
- [6: How do you create a router and render it?](#6-how-do-you-create-a-router-and-render-it)
- [7: What is file-based routing?](#7-what-is-file-based-routing)
- [8: What is code-based routing?](#8-what-is-code-based-routing)
- [9: What is the routeTree.gen.ts file?](#9-what-is-the-routetreegents-file)
- [10: Why do you register the router with declare module?](#10-why-do-you-register-the-router-with-declare-module)
- [11: How do you define a dynamic path param?](#11-how-do-you-define-a-dynamic-path-param)
- [12: How do you read path params inside a component?](#12-how-do-you-read-path-params-inside-a-component)
- [13: How do you use the Link component?](#13-how-do-you-use-the-link-component)
- [14: How do you navigate from code?](#14-how-do-you-navigate-from-code)
- [15: What does the Outlet component do?](#15-what-does-the-outlet-component-do)
- [16: What is an index route?](#16-what-is-an-index-route)
- [17: What is a layout route?](#17-what-is-a-layout-route)
- [18: What is a pathless layout route?](#18-what-is-a-pathless-layout-route)
- [19: How does TanStack Router treat search params?](#19-how-does-tanstack-router-treat-search-params)
- [20: How do you validate search params with validateSearch?](#20-how-do-you-validate-search-params-with-validatesearch)
- [21: How do you read search params in a component?](#21-how-do-you-read-search-params-in-a-component)
- [22: How do you update search params with a Link?](#22-how-do-you-update-search-params-with-a-link)
- [23: What is a route loader?](#23-what-is-a-route-loader)
- [24: How do you read loader data in a component?](#24-how-do-you-read-loader-data-in-a-component)
- [25: What is beforeLoad used for?](#25-what-is-beforeload-used-for)
- [26: How do you redirect a user?](#26-how-do-you-redirect-a-user)
- [27: How do you show a 404 page?](#27-how-do-you-show-a-404-page)
- [28: What is errorComponent?](#28-what-is-errorcomponent)
- [29: What is pendingComponent?](#29-what-is-pendingcomponent)
- [30: What is a splat route?](#30-what-is-a-splat-route)
- [31: How do you style the active link?](#31-how-do-you-style-the-active-link)
- [32: What is preloading?](#32-what-is-preloading)
- [33: How do you add the router devtools?](#33-how-do-you-add-the-router-devtools)
- [34: What does the Navigate component do?](#34-what-does-the-navigate-component-do)
- [35: What are the main file naming rules in file-based routing?](#35-what-are-the-main-file-naming-rules-in-file-based-routing)
- [36: What is a route group?](#36-what-is-a-route-group)
- [37: How do you keep helper files inside the routes folder?](#37-how-do-you-keep-helper-files-inside-the-routes-folder)
- [38: Which frameworks does TanStack Router support?](#38-which-frameworks-does-tanstack-router-support)
- [39: What history types can TanStack Router use?](#39-what-history-types-can-tanstack-router-use)
- [40: What is TanStack Start and how does it relate to TanStack Router?](#40-what-is-tanstack-start-and-how-does-it-relate-to-tanstack-router)

### Moderate Questions (41-80)

- [41: How does router context work?](#41-how-does-router-context-work)
- [42: How do you use TanStack Router together with TanStack Query?](#42-how-do-you-use-tanstack-router-together-with-tanstack-query)
- [43: How do you build protected routes?](#43-how-do-you-build-protected-routes)
- [44: Why don't loaders get search params directly, and what is loaderDeps?](#44-why-dont-loaders-get-search-params-directly-and-what-is-loaderdeps)
- [45: How does loader caching work with staleTime and gcTime?](#45-how-does-loader-caching-work-with-staletime-and-gctime)
- [46: How do you refresh loader data after a mutation?](#46-how-do-you-refresh-loader-data-after-a-mutation)
- [47: How do you validate search params with Zod?](#47-how-do-you-validate-search-params-with-zod)
- [48: What are search middlewares?](#48-what-are-search-middlewares)
- [49: What is the difference between Link, useNavigate and router.navigate?](#49-what-is-the-difference-between-link-usenavigate-and-routernavigate)
- [50: How do you split a route into a critical file and a lazy file?](#50-how-do-you-split-a-route-into-a-critical-file-and-a-lazy-file)
- [51: What does autoCodeSplitting do?](#51-what-does-autocodesplitting-do)
- [52: What is getRouteApi and when do you need it?](#52-what-is-getrouteapi-and-when-do-you-need-it)
- [53: What does strict: false do in hooks like useParams and useSearch?](#53-what-does-strict-false-do-in-hooks-like-useparams-and-usesearch)
- [54: How do you reset an error and retry loading?](#54-how-do-you-reset-an-error-and-retry-loading)
- [55: How do you handle "item not found" from a loader?](#55-how-do-you-handle-item-not-found-from-a-loader)
- [56: What are pendingMs and pendingMinMs?](#56-what-are-pendingms-and-pendingminms)
- [57: How do you warn users before leaving a page with unsaved changes?](#57-how-do-you-warn-users-before-leaving-a-page-with-unsaved-changes)
- [58: How does scroll restoration work?](#58-how-does-scroll-restoration-work)
- [59: How do you make a path param optional?](#59-how-do-you-make-a-path-param-optional)
- [60: Flat files or nested folders: which should you use?](#60-flat-files-or-nested-folders-which-should-you-use)
- [61: What are linkOptions?](#61-what-are-linkoptions)
- [62: How do you make your own component work like a typed Link?](#62-how-do-you-make-your-own-component-work-like-a-typed-link)
- [63: How do you show a global loading bar during navigation?](#63-how-do-you-show-a-global-loading-bar-during-navigation)
- [64: How do you build breadcrumbs?](#64-how-do-you-build-breadcrumbs)
- [65: What is staticData?](#65-what-is-staticdata)
- [66: How can you preload a route manually?](#66-how-can-you-preload-a-route-manually)
- [67: How do you read route context in a component?](#67-how-do-you-read-route-context-in-a-component)
- [68: How do you test components that use TanStack Router?](#68-how-do-you-test-components-that-use-tanstack-router)
- [69: When would you set basepath?](#69-when-would-you-set-basepath)
- [70: How do relative navigation and the from option work?](#70-how-do-relative-navigation-and-the-from-option-work)
- [71: What do params.parse and params.stringify do?](#71-what-do-paramsparse-and-paramsstringify-do)
- [72: What is shouldReload?](#72-what-is-shouldreload)
- [73: What do the cause and preload loader arguments tell you?](#73-what-do-the-cause-and-preload-loader-arguments-tell-you)
- [74: How do you cancel loader requests when the user navigates away?](#74-how-do-you-cancel-loader-requests-when-the-user-navigates-away)
- [75: How do the main React Router concepts map to TanStack Router?](#75-how-do-the-main-react-router-concepts-map-to-tanstack-router)
- [76: How do you wrap the whole app with providers that need the router?](#76-how-do-you-wrap-the-whole-app-with-providers-that-need-the-router)
- [77: How do you show part of a page before slow data arrives?](#77-how-do-you-show-part-of-a-page-before-slow-data-arrives)
- [78: How do you handle forms and mutations in TanStack Router?](#78-how-do-you-handle-forms-and-mutations-in-tanstack-router)
- [79: How do you read the current location?](#79-how-do-you-read-the-current-location)
- [80: How do you check if the user can go back?](#80-how-do-you-check-if-the-user-can-go-back)

### Advanced Questions (81-120)

- [81: How does TanStack Router get type safety across the whole route tree?](#81-how-does-tanstack-router-get-type-safety-across-the-whole-route-tree)
- [82: Large apps can make TypeScript slow with TanStack Router. How do you keep it fast?](#82-large-apps-can-make-typescript-slow-with-tanstack-router-how-do-you-keep-it-fast)
- [83: How does the router decide which route matches a URL?](#83-how-does-the-router-decide-which-route-matches-a-url)
- [84: In what order do beforeLoad and loader run during a navigation?](#84-in-what-order-do-beforeload-and-loader-run-during-a-navigation)
- [85: How do you avoid request waterfalls with nested routes?](#85-how-do-you-avoid-request-waterfalls-with-nested-routes)
- [86: What is structural sharing in TanStack Router?](#86-what-is-structural-sharing-in-tanstack-router)
- [87: How does the loader cache decide whether to reuse data?](#87-how-does-the-loader-cache-decide-whether-to-reuse-data)
- [88: What is route masking and when is it useful?](#88-what-is-route-masking-and-when-is-it-useful)
- [89: How does server-side rendering work with TanStack Router?](#89-how-does-server-side-rendering-work-with-tanstack-router)
- [90: Can you change how search params are serialized?](#90-can-you-change-how-search-params-are-serialized)
- [91: What problems can you hit when storing a lot of state in search params?](#91-what-problems-can-you-hit-when-storing-a-lot-of-state-in-search-params)
- [92: If you use TanStack Query with the router, how should you set the router cache options?](#92-if-you-use-tanstack-query-with-the-router-how-should-you-set-the-router-cache-options)
- [93: How do errors flow through nested routes?](#93-how-do-errors-flow-through-nested-routes)
- [94: How do you keep route guards in sync when the user logs in or out?](#94-how-do-you-keep-route-guards-in-sync-when-the-user-logs-in-or-out)
- [95: Are route guards in beforeLoad a security feature?](#95-are-route-guards-in-beforeload-a-security-feature)
- [96: What is the risk with a redirect search param after login, and how do you fix it?](#96-what-is-the-risk-with-a-redirect-search-param-after-login-and-how-do-you-fix-it)
- [97: What are virtual file routes?](#97-what-are-virtual-file-routes)
- [98: How do you fine-tune what goes into each code-split chunk?](#98-how-do-you-fine-tune-what-goes-into-each-code-split-chunk)
- [99: What happens if the user clicks several links quickly?](#99-what-happens-if-the-user-clicks-several-links-quickly)
- [100: How do you keep the old page visible during navigation instead of showing a spinner?](#100-how-do-you-keep-the-old-page-visible-during-navigation-instead-of-showing-a-spinner)
- [101: How do you add view transitions between routes?](#101-how-do-you-add-view-transitions-between-routes)
- [102: How would you design routing for a multi-language app?](#102-how-would-you-design-routing-for-a-multi-language-app)
- [103: How do you test route guards and loaders without rendering the full app?](#103-how-do-you-test-route-guards-and-loaders-without-rendering-the-full-app)
- [104: The generated route tree is out of date or a new route doesn't show up. How do you debug it?](#104-the-generated-route-tree-is-out-of-date-or-a-new-route-doesnt-show-up-how-do-you-debug-it)
- [105: Preloading makes the app feel fast, but memory and API load go up. How do you tune it?](#105-preloading-makes-the-app-feel-fast-but-memory-and-api-load-go-up-how-do-you-tune-it)
- [106: How do you restore scroll in a virtualized list?](#106-how-do-you-restore-scroll-in-a-virtualized-list)
- [107: Where does a not-found error render when thrown from a nested route?](#107-where-does-a-not-found-error-render-when-thrown-from-a-nested-route)
- [108: How do you track page views for analytics?](#108-how-do-you-track-page-views-for-analytics)
- [109: How would you migrate a large app from React Router to TanStack Router?](#109-how-would-you-migrate-a-large-app-from-react-router-to-tanstack-router)
- [110: How do search params work in nested routes?](#110-how-do-search-params-work-in-nested-routes)
- [111: How does route context merging work?](#111-how-does-route-context-merging-work)
- [112: When should state live in the path, the search params or component state?](#112-when-should-state-live-in-the-path-the-search-params-or-component-state)
- [113: How would you build a modal that has its own URL?](#113-how-would-you-build-a-modal-that-has-its-own-url)
- [114: How do you handle links to external sites or plain anchors?](#114-how-do-you-handle-links-to-external-sites-or-plain-anchors)
- [115: How do you make a search param default without forcing every Link to pass it?](#115-how-do-you-make-a-search-param-default-without-forcing-every-link-to-pass-it)
- [116: A page is slow to open. How do you find out why?](#116-a-page-is-slow-to-open-how-do-you-find-out-why)
- [117: How do you prevent lost data when a session expires in the middle of a form?](#117-how-do-you-prevent-lost-data-when-a-session-expires-in-the-middle-of-a-form)
- [118: What are the trade-offs of TanStack Router compared with Next.js or React Router framework mode?](#118-what-are-the-trade-offs-of-tanstack-router-compared-with-nextjs-or-react-router-framework-mode)
- [119: Why does the router need a stable router instance, and what goes wrong if you create it inside a component?](#119-why-does-the-router-need-a-stable-router-instance-and-what-goes-wrong-if-you-create-it-inside-a-component)
- [120: How would you design routes for a multi-tenant SaaS app?](#120-how-would-you-design-routes-for-a-multi-tenant-saas-app)

---

# Easy Questions (1-40)

## 1: What is TanStack Router?

TanStack Router is a client-side router for React (and Solid) apps. It maps URLs to components, like any router, but it is built around TypeScript from the start. Paths, path params, search params, loader data and route context are all typed, so if you link to a route that does not exist or forget a required param, the compiler tells you.

It also includes things many routers leave to other libraries: data loading with caching, search param validation, preloading, pending and error states, and navigation blocking.

## 2: How is TanStack Router different from React Router?

Both handle nested routes, layouts and loaders. The main differences:

- **Type safety.** TanStack Router infers types for every route, so `to`, `params` and `search` are checked at compile time. React Router has typegen in its framework mode, but its plain library mode is mostly untyped.
- **Search params as state.** TanStack Router treats search params as typed, validated JSON-like state. React Router gives you a `URLSearchParams` object of strings.
- **Built-in loader cache.** Loader results are cached with `staleTime` and `gcTime`, similar to TanStack Query.
- **Router only.** TanStack Router is a client router. Full-stack features (SSR, server functions) live in TanStack Start, which is built on top of it.

## 3: How do you install TanStack Router in a Vite project?

Install the router and the Vite plugin. The plugin watches your `src/routes` folder and generates the route tree file.

```bash
npm install @tanstack/react-router
npm install -D @tanstack/router-plugin @tanstack/react-router-devtools
```

```ts
// vite.config.ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import { tanstackRouter } from "@tanstack/router-plugin/vite";

export default defineConfig({
  plugins: [
    // must come before the React plugin
    tanstackRouter({ target: "react", autoCodeSplitting: true }),
    react(),
  ],
});
```

## 4: What is a route tree?

The route tree is the full set of routes and how they nest. Each route has a parent, and the root route sits at the top. When a URL matches, the router renders every route on the path from the root down to the matched leaf, each one inside the `<Outlet />` of its parent.

With file-based routing the tree is built for you from the folder structure. With code-based routing you build it yourself with `addChildren`.

## 5: What is the root route?

The root route is the top of the tree. It always renders, no matter which URL is active, so it is the place for the app shell: header, navigation, global providers and the main `<Outlet />`.

In file-based routing it lives in `src/routes/__root.tsx`:

```tsx
import { createRootRoute, Link, Outlet } from "@tanstack/react-router";

export const Route = createRootRoute({
  component: () => (
    <>
      <nav>
        <Link to="/">Home</Link> <Link to="/about">About</Link>
      </nav>
      <Outlet />
    </>
  ),
});
```

## 6: How do you create a router and render it?

Call `createRouter` with the route tree, then pass the router to `<RouterProvider>`.

```tsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { createRouter, RouterProvider } from "@tanstack/react-router";
import { routeTree } from "./routeTree.gen";

const router = createRouter({ routeTree });

declare module "@tanstack/react-router" {
  interface Register {
    router: typeof router;
  }
}

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <RouterProvider router={router} />
  </StrictMode>,
);
```

## 7: What is file-based routing?

In file-based routing, files inside `src/routes` become routes. The file path decides the URL path, and each file exports a `Route` created with `createFileRoute`. For example, `src/routes/posts/$postId.tsx` handles `/posts/123`.

```tsx
// src/routes/about.tsx
import { createFileRoute } from "@tanstack/react-router";

export const Route = createFileRoute("/about")({
  component: () => <h1>About us</h1>,
});
```

The path string passed to `createFileRoute` is written and kept in sync by the plugin, so you usually don't type it by hand.

## 8: What is code-based routing?

Code-based routing means you create routes with `createRoute` and wire them together yourself. Each route needs a `getParentRoute` function so TypeScript can infer the tree.

```tsx
import {
  createRootRoute,
  createRoute,
  createRouter,
} from "@tanstack/react-router";

const rootRoute = createRootRoute();

const indexRoute = createRoute({
  getParentRoute: () => rootRoute,
  path: "/",
  component: () => <h1>Home</h1>,
});

const aboutRoute = createRoute({
  getParentRoute: () => rootRoute,
  path: "/about",
  component: () => <h1>About</h1>,
});

const routeTree = rootRoute.addChildren([indexRoute, aboutRoute]);
const router = createRouter({ routeTree });
```

It works fine, but file-based routing is recommended because it removes boilerplate and handles code splitting for you.

## 9: What is the routeTree.gen.ts file?

It is the file the router plugin (or the `@tanstack/router-cli`) generates from your `src/routes` folder. It imports every route file, connects parents and children, and exports `routeTree` along with the type information the router needs for type safety.

You should not edit it by hand. Most teams commit it to git so type checks work in CI without running the generator first, and exclude it from linting and formatting.

## 10: Why do you register the router with declare module?

The `Register` interface tells TanStack Router which router instance your app uses. After that, hooks and components like `Link`, `useNavigate` and `useSearch` know your full route tree and can check paths and params.

```ts
declare module "@tanstack/react-router" {
  interface Register {
    router: typeof router;
  }
}
```

Without it, `to` accepts any string and you lose most of the type safety the library is known for.

## 11: How do you define a dynamic path param?

Prefix a path segment with `$`. In file-based routing that means a file or folder named like `$postId.tsx`. The value is then available as `params.postId`.

```tsx
// src/routes/posts/$postId.tsx
export const Route = createFileRoute("/posts/$postId")({
  component: PostPage,
});

function PostPage() {
  const { postId } = Route.useParams();
  return <h1>Post {postId}</h1>;
}
```

Path params are always strings unless you add a `params.parse` function to convert them.

## 12: How do you read path params inside a component?

The simplest way is `Route.useParams()` inside the route file. From other files you can use `useParams` with a `from` option, so TypeScript knows which route you mean.

```tsx
import { useParams } from "@tanstack/react-router";

function PostTitle() {
  const { postId } = useParams({ from: "/posts/$postId" });
  return <span>#{postId}</span>;
}
```

In loaders and `beforeLoad`, params come in through the `params` argument.

## 13: How do you use the Link component?

`Link` renders an `<a>` tag and navigates without a full page reload. You pass `to` with the route path, and `params` or `search` if the route needs them. All three are type checked.

```tsx
import { Link } from "@tanstack/react-router";

<Link to="/posts/$postId" params={{ postId: "42" }}>
  Read post
</Link>

<Link to="/posts" search={{ page: 2 }}>
  Page 2
</Link>
```

Notice that `to` uses the route pattern (`/posts/$postId`), not a hand-built string like `/posts/42`. That is what lets TypeScript check it.

## 14: How do you navigate from code?

Use the `useNavigate` hook. It returns a function that takes the same options as `Link`.

```tsx
import { useNavigate } from "@tanstack/react-router";

function CreatePostButton() {
  const navigate = useNavigate();

  async function handleClick() {
    const post = await createPost();
    navigate({ to: "/posts/$postId", params: { postId: post.id } });
  }

  return <button onClick={handleClick}>Create</button>;
}
```

Use `Link` for things the user clicks to go somewhere, and `navigate` for redirects after an action like a form submit.

## 15: What does the Outlet component do?

`<Outlet />` marks where a child route renders inside its parent. A layout route renders its own UI (sidebar, tabs) and puts an `Outlet` where the child page should appear.

```tsx
export const Route = createFileRoute("/dashboard")({
  component: () => (
    <div className="layout">
      <Sidebar />
      <main>
        <Outlet />
      </main>
    </div>
  ),
});
```

If a route has no component, the router renders an `Outlet` for it by default.

## 16: What is an index route?

An index route is the route that renders when the URL matches the parent path exactly and no other child matches. In file-based routing it is a file called `index.tsx`, and its path ends with a slash.

For example, `src/routes/posts/index.tsx` creates the route `/posts/` and renders at `/posts`, while `src/routes/posts/$postId.tsx` renders at `/posts/42`. Both show up inside the `Outlet` of `src/routes/posts/route.tsx` if that file exists.

## 17: What is a layout route?

A layout route is a route that has children and wraps them with shared UI. In file-based routing you can create one with a `route.tsx` file inside a folder, or with a file that has the same name as a folder (`posts.tsx` next to a `posts/` folder).

```tsx
// src/routes/posts/route.tsx
export const Route = createFileRoute("/posts")({
  component: () => (
    <div>
      <h1>Posts</h1>
      <Outlet />
    </div>
  ),
});
```

## 18: What is a pathless layout route?

A pathless layout route wraps child routes with a layout or logic, but does not add anything to the URL. Its name starts with an underscore.

For example, `src/routes/_auth.tsx` plus `src/routes/_auth/settings.tsx` gives the URL `/settings`, but the page renders inside the `_auth` layout. This is the usual way to put several pages behind the same login check without adding `/auth` to their URLs.

## 19: How does TanStack Router treat search params?

It treats them as structured, typed state, not just strings. The router parses the query string as JSON where it can, so `?page=2&tags=["a","b"]` becomes `{ page: 2, tags: ["a", "b"] }`.

Each route can validate its own search params with `validateSearch`, and the result is typed everywhere you read or write them. This makes the URL a good place to store filters, sorting, pagination and tab state, so users can share and bookmark it.

## 20: How do you validate search params with validateSearch?

Add `validateSearch` to the route. It receives the raw parsed object and must return the typed version. Here is a plain function version:

```tsx
type ProductSearch = {
  page: number;
  sort: "newest" | "price";
};

export const Route = createFileRoute("/products")({
  validateSearch: (search: Record<string, unknown>): ProductSearch => ({
    page: Number(search.page ?? 1),
    sort: search.sort === "price" ? "price" : "newest",
  }),
});
```

You can also pass a schema from a validation library like Zod or Valibot. If validation throws, the route's `errorComponent` renders.

## 21: How do you read search params in a component?

Use `Route.useSearch()` in the route file, or `useSearch({ from })` in other files. The result has the type returned by `validateSearch`.

```tsx
function ProductsPage() {
  const { page, sort } = Route.useSearch();
  return (
    <p>
      Page {page}, sorted by {sort}
    </p>
  );
}
```

## 22: How do you update search params with a Link?

Pass `search` to `Link`. You can give a full object, or a function that gets the current search and returns the new one. The function form is handy when you only want to change one key.

```tsx
<Link
  from={Route.fullPath}
  search={(prev) => ({ ...prev, page: prev.page + 1 })}
>
  Next page
</Link>
```

Setting `from` tells TypeScript which route's search shape `prev` has. Leaving out `to` keeps you on the current path.

## 23: What is a route loader?

A loader is a function on a route that fetches the data the route needs before it renders. The router runs it during navigation, waits for it, and then renders the component with the data ready.

```tsx
export const Route = createFileRoute("/posts/$postId")({
  loader: async ({ params }) => {
    const res = await fetch(`/api/posts/${params.postId}`);
    if (!res.ok) throw new Error("Failed to load post");
    return res.json();
  },
  component: PostPage,
});
```

Loaders for all matched routes run in parallel, which helps avoid request waterfalls.

## 24: How do you read loader data in a component?

Call `Route.useLoaderData()` in the route's component. The return type matches what the loader returned.

```tsx
function PostPage() {
  const post = Route.useLoaderData();
  return <h1>{post.title}</h1>;
}
```

From other components you can use `useLoaderData({ from: "/posts/$postId" })`.

## 25: What is beforeLoad used for?

`beforeLoad` runs before the route's loader and before any child route loads. It is used for checks that should stop navigation early, like authentication, and for adding values to the route context that children and loaders can read.

```tsx
export const Route = createFileRoute("/_auth")({
  beforeLoad: ({ context, location }) => {
    if (!context.auth.isLoggedIn) {
      throw redirect({ to: "/login", search: { redirect: location.href } });
    }
  },
});
```

Unlike loaders, `beforeLoad` functions run one after another, from the root down.

## 26: How do you redirect a user?

Throw `redirect()` from `beforeLoad` or a loader. The router stops the current navigation and goes to the new location instead.

```tsx
import { redirect } from "@tanstack/react-router";

export const Route = createFileRoute("/old-pricing")({
  beforeLoad: () => {
    throw redirect({ to: "/pricing" });
  },
});
```

For an external URL, use `href` instead of `to`. Inside a component, use `navigate` or the `<Navigate />` component.

## 27: How do you show a 404 page?

Set `notFoundComponent` on a route. The root route's `notFoundComponent` shows when no route matches the URL. You can also set `defaultNotFoundComponent` on the router.

```tsx
export const Route = createRootRoute({
  component: RootLayout,
  notFoundComponent: () => (
    <div>
      <h1>Page not found</h1>
      <Link to="/">Go home</Link>
    </div>
  ),
});
```

For "the URL matched but the item doesn't exist" cases, throw `notFound()` from the loader.

## 28: What is errorComponent?

`errorComponent` is what the router shows when a route's loader, `beforeLoad` or component throws an error. It receives the `error` and a `reset` function. It works like an error boundary scoped to that route, so the rest of the layout stays on screen.

```tsx
export const Route = createFileRoute("/posts/$postId")({
  loader: fetchPost,
  errorComponent: ({ error }) => (
    <p>Could not load the post: {error.message}</p>
  ),
});
```

## 29: What is pendingComponent?

`pendingComponent` is shown while a route's loader is still running. By default it only appears if loading takes longer than 1 second (`pendingMs`), so fast navigations don't flash a spinner.

```tsx
export const Route = createFileRoute("/reports")({
  loader: fetchReports,
  pendingComponent: () => <p>Loading reports...</p>,
});
```

## 30: What is a splat route?

A splat (catch-all) route matches the rest of the URL, no matter how many segments it has. In file-based routing the file is named `$.tsx`, and the matched part is in `params._splat`.

```tsx
// src/routes/files/$.tsx
export const Route = createFileRoute("/files/$")({
  component: () => {
    const { _splat } = Route.useParams();
    return <p>Path: {_splat}</p>; // "/files/a/b/c" gives "a/b/c"
  },
});
```

It is useful for file browsers, docs pages and custom 404 handling under a section.

## 31: How do you style the active link?

`Link` knows when its target is active. You can use `activeProps` and `inactiveProps`, or style the `data-status="active"` attribute it adds.

```tsx
<Link
  to="/posts"
  activeProps={{ className: "font-bold" }}
  activeOptions={{ exact: true }}
>
  Posts
</Link>
```

By default a link is active when the current path starts with its path, so `/posts` is active on `/posts/42`. `activeOptions: { exact: true }` changes that to an exact match. You can also pass a function as children to get `isActive`.

## 32: What is preloading?

Preloading means loading a route's code and data before the user actually navigates there. With `defaultPreload: "intent"`, the router starts loading when the user hovers over or focuses a link, so by the time they click, the page is often ready.

```ts
const router = createRouter({
  routeTree,
  defaultPreload: "intent",
});
```

Other options are `"viewport"` (preload when the link scrolls into view) and `"render"` (preload as soon as the link renders). You can also set `preload` on a single `Link`.

## 33: How do you add the router devtools?

Install `@tanstack/react-router-devtools` and render `TanStackRouterDevtools` inside your root route. It shows the matched routes, params, search, loader data and cache status.

```tsx
import { TanStackRouterDevtools } from "@tanstack/react-router-devtools";

export const Route = createRootRoute({
  component: () => (
    <>
      <Outlet />
      <TanStackRouterDevtools />
    </>
  ),
});
```

Older projects import from `@tanstack/router-devtools`, which is the earlier package name. By default the devtools are left out of production builds.

## 34: What does the Navigate component do?

`<Navigate />` navigates as soon as it renders. It takes the same options as `navigate`. It is handy for small cases like "if this flag is set, send the user elsewhere" inside a component.

```tsx
function Checkout() {
  const cart = useCart();
  if (cart.items.length === 0) return <Navigate to="/cart" />;
  return <CheckoutForm />;
}
```

When the decision can be made before render, throwing `redirect()` in `beforeLoad` is better because the wrong page never shows.

## 35: What are the main file naming rules in file-based routing?

- `__root.tsx`: the root route.
- `index.tsx`: the index route of a folder.
- `$param.tsx`: a dynamic segment.
- `$.tsx`: a splat (catch-all) route.
- `_name`: a pathless layout, no URL segment.
- `route.tsx`: the layout route for its folder.
- `.lazy.tsx` suffix: the lazily loaded part of a route.
- `(folder)`: a route group, used only to organize files.
- `-` prefix: ignored by the generator.
- `posts.$postId.tsx`: dots work like folders, so you can keep a flat structure.

## 36: What is a route group?

A route group is a folder name wrapped in parentheses, like `(marketing)`. It lets you organize files without changing URLs and without creating a layout route.

For example, `src/routes/(marketing)/pricing.tsx` still has the URL `/pricing`. It is only for keeping the folder tidy.

## 37: How do you keep helper files inside the routes folder?

Prefix the file or folder name with `-`. The generator skips it, so it does not become a route.

```
src/routes/
  posts/
    -components/
      PostCard.tsx
    -api.ts
    index.tsx
```

This keeps components and helpers close to the route that uses them. You can also change the default prefix with the `routeFileIgnorePrefix` plugin option.

## 38: Which frameworks does TanStack Router support?

The main package is `@tanstack/react-router` for React. There is also `@tanstack/solid-router` for SolidJS. Both share the same core (`@tanstack/router-core`), so concepts like routes, loaders and search params work the same way.

For full-stack apps with server rendering, TanStack Start uses TanStack Router as its routing layer.

## 39: What history types can TanStack Router use?

- **Browser history** (default): normal URLs using the History API, like `/posts/1`.
- **Hash history**: URLs like `/#/posts/1`. Useful when the server can't be set up to serve `index.html` for every path.
- **Memory history**: keeps the location in memory, with no URL. Used in tests and in places without an address bar.

```ts
import { createHashHistory, createRouter } from "@tanstack/react-router";

const router = createRouter({ routeTree, history: createHashHistory() });
```

## 40: What is TanStack Start and how does it relate to TanStack Router?

TanStack Start is a full-stack React framework built on TanStack Router. It adds server-side rendering, streaming, server functions, API routes and deployment adapters.

If you only need a single page app that talks to an existing API, TanStack Router alone is enough. If you need SSR, SEO or server code in the same project, Start is the next step, and your routes keep working the same way.

---

# Moderate Questions (41-80)

## 41: How does router context work?

Router context is a typed object that every route's `beforeLoad` and `loader` can read. You declare its type on the root route with `createRootRouteWithContext`, then pass the real value to `createRouter`. This is how you hand things like a QueryClient or an auth object to loaders without importing globals.

```tsx
// __root.tsx
import { createRootRouteWithContext, Outlet } from "@tanstack/react-router";
import type { QueryClient } from "@tanstack/react-query";

interface RouterContext {
  queryClient: QueryClient;
  auth: { isLoggedIn: boolean; userId?: string };
}

export const Route = createRootRouteWithContext<RouterContext>()({
  component: () => <Outlet />,
});
```

```tsx
// main.tsx
const router = createRouter({
  routeTree,
  context: { queryClient, auth: undefined! }, // auth is filled in by RouterProvider below
});

function App() {
  const auth = useAuth();
  return <RouterProvider router={router} context={{ auth }} />;
}
```

Note the extra `()` after `createRootRouteWithContext<RouterContext>`. It is needed for the generic to work.

## 42: How do you use TanStack Router together with TanStack Query?

Put the `QueryClient` in router context. In the loader, call `ensureQueryData` so the data is in the Query cache before the page renders. In the component, read it with `useSuspenseQuery` using the same options. Query then owns caching, refetching and invalidation, and the router only makes sure the data is there in time.

```tsx
import { queryOptions, useSuspenseQuery } from "@tanstack/react-query";

const postQuery = (postId: string) =>
  queryOptions({
    queryKey: ["posts", postId],
    queryFn: () => fetch(`/api/posts/${postId}`).then((r) => r.json()),
  });

export const Route = createFileRoute("/posts/$postId")({
  loader: ({ context, params }) =>
    context.queryClient.ensureQueryData(postQuery(params.postId)),
  component: PostPage,
});

function PostPage() {
  const { postId } = Route.useParams();
  const { data: post } = useSuspenseQuery(postQuery(postId));
  return <h1>{post.title}</h1>;
}
```

## 43: How do you build protected routes?

Put the protected pages under a pathless layout route and check auth in its `beforeLoad`. If the user is not logged in, throw a redirect to the login page and pass the current location so you can send them back after login.

```tsx
// src/routes/_auth.tsx
export const Route = createFileRoute("/_auth")({
  beforeLoad: ({ context, location }) => {
    if (!context.auth.isLoggedIn) {
      throw redirect({
        to: "/login",
        search: { redirect: location.href },
      });
    }
  },
});
```

On the login route, validate the `redirect` search param, and after a successful login call `router.history.push(search.redirect)` or navigate to it. Because the check is in `beforeLoad`, no protected loader runs and no protected UI flashes.

## 44: Why don't loaders get search params directly, and what is loaderDeps?

Loader results are cached by the route match, which is based on the path and params. If loaders could read any search param, the router would not know which ones affect the data and could serve stale results.

`loaderDeps` fixes this. You pick the search params the loader depends on, and they become part of the cache key. When they change, the loader runs again.

```tsx
export const Route = createFileRoute("/products")({
  validateSearch: (s: Record<string, unknown>) => ({
    page: Number(s.page ?? 1),
    view: s.view === "grid" ? "grid" : "list",
  }),
  loaderDeps: ({ search }) => ({ page: search.page }),
  loader: ({ deps }) => fetchProducts({ page: deps.page }),
});
```

Here changing `view` does not refetch, but changing `page` does.

## 45: How does loader caching work with staleTime and gcTime?

The router keeps loader results in a cache, keyed by route, params and `loaderDeps`.

- `staleTime`: how long data counts as fresh. While fresh, navigating back to the route reuses it without calling the loader. The default is 0, so data is reloaded in the background on every navigation.
- `gcTime`: how long unused data stays in memory after the route is left. The default is 30 minutes.
- `preloadStaleTime` / `defaultPreloadStaleTime`: how long preloaded data stays fresh, 30 seconds by default, so hovering then clicking doesn't load twice.

```ts
export const Route = createFileRoute("/dashboard")({
  loader: fetchDashboard,
  staleTime: 60_000,
});
```

Stale data is still shown right away while the reload happens, like stale-while-revalidate.

## 46: How do you refresh loader data after a mutation?

Call `router.invalidate()`. It marks all loaded matches as stale and reloads the ones currently on screen.

```tsx
function DeleteButton({ id }: { id: string }) {
  const router = useRouter();

  async function onDelete() {
    await deletePost(id);
    await router.invalidate();
  }

  return <button onClick={onDelete}>Delete</button>;
}
```

If you use TanStack Query for data, invalidate the query with `queryClient.invalidateQueries` instead, because Query owns that cache.

## 47: How do you validate search params with Zod?

With Zod v4 (and other libraries that implement Standard Schema, like Valibot and ArkType), you can pass the schema straight to `validateSearch`.

```tsx
import { z } from "zod";

const searchSchema = z.object({
  page: z.number().int().min(1).default(1),
  q: z.string().default(""),
  sort: z.enum(["newest", "price"]).default("newest"),
});

export const Route = createFileRoute("/products")({
  validateSearch: searchSchema,
});
```

With Zod v3, wrap it with `zodValidator` from `@tanstack/zod-adapter`, and use its `fallback` helper so a bad value falls back to a default instead of throwing. The adapter also makes the input type correct, so `Link` doesn't force you to pass params that have defaults.

## 48: What are search middlewares?

Search middlewares change search params whenever a link or navigation is built for a route. Two built-in ones cover the common cases:

- `retainSearchParams`: keeps chosen params when navigating, so they don't get lost.
- `stripSearchParams`: removes params that equal their default value, to keep URLs short.

```tsx
import { retainSearchParams, stripSearchParams } from "@tanstack/react-router";

const defaults = { page: 1, sort: "newest" };

export const Route = createFileRoute("/products")({
  validateSearch: searchSchema,
  search: {
    middlewares: [retainSearchParams(["q"]), stripSearchParams(defaults)],
  },
});
```

They replaced the older `preSearchFilters` and `postSearchFilters` options.

## 49: What is the difference between Link, useNavigate and router.navigate?

- **Link**: for anything the user clicks. It renders a real `<a>` with `href`, so open-in-new-tab, right click and accessibility all work. It also handles preloading and active styles.
- **useNavigate**: for navigation after some code runs, like after a form submit. It is a hook, so it is used inside components.
- **router.navigate**: the same thing on the router instance, for code outside React components, like an auth service that sends the user to login.

A common mistake is using `navigate` in an `onClick` on a `button` or `div` where a `Link` would do. That loses the `href` and preloading.

## 50: How do you split a route into a critical file and a lazy file?

Put the parts needed to match and load the route (loader, `beforeLoad`, `validateSearch`) in the main file, and the UI in a `.lazy.tsx` file created with `createLazyFileRoute`. The lazy file is loaded only when the route is needed.

```tsx
// src/routes/posts.tsx
export const Route = createFileRoute("/posts")({
  loader: fetchPosts,
});
```

```tsx
// src/routes/posts.lazy.tsx
import { createLazyFileRoute } from "@tanstack/react-router";

export const Route = createLazyFileRoute("/posts")({
  component: Posts,
  pendingComponent: () => <p>Loading...</p>,
});
```

The lazy file can only hold `component`, `errorComponent`, `pendingComponent` and `notFoundComponent`.

## 51: What does autoCodeSplitting do?

With `autoCodeSplitting: true` in the plugin, you write each route in one file and the plugin splits it at build time. Things like the component and error component go into a separate chunk, while the loader and other critical options stay in the main bundle.

```ts
tanstackRouter({ target: "react", autoCodeSplitting: true });
```

It is the recommended setup because you get code splitting without managing `.lazy.tsx` files. The root route is never split, since it always renders.

## 52: What is getRouteApi and when do you need it?

`getRouteApi` gives you typed hooks for a route without importing the route file itself. This avoids circular imports, for example when a component file is imported by a route and needs to read that route's data.

```tsx
import { getRouteApi } from "@tanstack/react-router";

const routeApi = getRouteApi("/posts/$postId");

export function PostComments() {
  const { postId } = routeApi.useParams();
  const post = routeApi.useLoaderData();
  return (
    <section>
      Comments for {post.title} ({postId})
    </section>
  );
}
```

It also works well with code splitting, since importing the `Route` object from a split file can pull more code into a chunk than you want.

## 53: What does strict: false do in hooks like useParams and useSearch?

By default these hooks need a `from` so they know which route's types to use, and they throw if that route is not currently matched. With `strict: false`, the hook works from any route and returns a loose type where every possible param is optional.

```tsx
// works anywhere, e.g. in a shared header
const params = useParams({ strict: false });
const orgId = params.orgId; // string | undefined
```

Use `from` when the component always lives under a known route. Use `strict: false` for shared components that render in many places.

## 54: How do you reset an error and retry loading?

`errorComponent` receives `reset`, but resetting the error boundary alone does not run the loader again. Call `router.invalidate()` too, which reloads the data and clears the error.

```tsx
import { useRouter, type ErrorComponentProps } from "@tanstack/react-router";

function PostError({ error }: ErrorComponentProps) {
  const router = useRouter();
  return (
    <div>
      <p>{error.message}</p>
      <button onClick={() => router.invalidate()}>Try again</button>
    </div>
  );
}
```

If the error came from rendering (not from the loader), `reset()` alone is enough.

## 55: How do you handle "item not found" from a loader?

Throw `notFound()` from the loader. The router stops and renders the nearest `notFoundComponent` instead of the route component.

```tsx
import { notFound } from "@tanstack/react-router";

export const Route = createFileRoute("/posts/$postId")({
  loader: async ({ params }) => {
    const post = await getPost(params.postId);
    if (!post) throw notFound();
    return post;
  },
  notFoundComponent: () => <p>This post does not exist.</p>,
});
```

This keeps "the page exists but the record doesn't" separate from real errors, which go to `errorComponent`.

## 56: What are pendingMs and pendingMinMs?

- `pendingMs`: how long to wait before showing `pendingComponent`. Default is 1000 ms. Navigations faster than that never show a spinner.
- `pendingMinMs`: once the pending UI shows, keep it for at least this long. Default is 500 ms. This stops the spinner from flashing for a few frames.

You can set them per route or with `defaultPendingMs` and `defaultPendingMinMs` on the router. Lowering `pendingMs` makes slow pages feel more responsive, but too low and you get spinners on fast pages.

## 57: How do you warn users before leaving a page with unsaved changes?

Use `useBlocker`. Give it a `shouldBlockFn` that returns `true` when navigation should be stopped.

```tsx
import { useBlocker } from "@tanstack/react-router";

function EditForm() {
  const [isDirty, setIsDirty] = useState(false);

  useBlocker({
    shouldBlockFn: () => {
      if (!isDirty) return false;
      return !window.confirm("You have unsaved changes. Leave anyway?");
    },
    enableBeforeUnload: () => isDirty,
  });

  return <form onChange={() => setIsDirty(true)}>{/* fields */}</form>;
}
```

`enableBeforeUnload` also covers closing the tab and reloading. For a custom dialog instead of `confirm`, use `withResolver: true` and call `proceed` or `reset` from your modal.

## 58: How does scroll restoration work?

Turn it on with `scrollRestoration: true` when creating the router. The router saves the scroll position for each history entry and restores it when the user goes back or forward. New navigations scroll to the top.

```ts
const router = createRouter({
  routeTree,
  scrollRestoration: true,
});
```

Older code renders a `<ScrollRestoration />` component, which is deprecated in favor of the router option. For scrollable containers that are not the window, use `useElementScrollRestoration` or add a `data-scroll-restoration-id` attribute.

## 59: How do you make a path param optional?

Wrap it in braces with a dash: `{-$lang}`. The route then matches both with and without that segment.

```tsx
// src/routes/{-$lang}/about.tsx
export const Route = createFileRoute("/{-$lang}/about")({
  component: () => {
    const { lang } = Route.useParams(); // string | undefined
    return <p>Language: {lang ?? "en"}</p>;
  },
});
```

This matches `/about` and `/fr/about`. It is common for language prefixes where the default language has no prefix.

## 60: Flat files or nested folders: which should you use?

Both create the same routes. A dot in a file name acts like a folder separator.

```
# flat
posts.tsx
posts.index.tsx
posts.$postId.tsx

# nested
posts/
  route.tsx
  index.tsx
  $postId.tsx
```

Flat files are easy to scan in small apps. Folders scale better, because you can keep `-components` and helpers next to the routes. You can mix both in the same project, and many teams do.

## 61: What are linkOptions?

`linkOptions` lets you define link targets once, fully typed, and reuse them in `Link`, `navigate` and `redirect`. Without it, putting link options in a plain object loses the type checks.

```tsx
import { linkOptions } from "@tanstack/react-router";

export const navItems = [
  linkOptions({
    to: "/dashboard",
    label: "Summary",
    activeOptions: { exact: true },
  }),
  linkOptions({ to: "/dashboard/invoices", label: "Invoices" }),
];

export function DashboardNav() {
  return (
    <nav>
      {navItems.map(({ label, ...options }) => (
        <Link key={options.to} {...options}>
          {label}
        </Link>
      ))}
    </nav>
  );
}
```

## 62: How do you make your own component work like a typed Link?

Use `createLink`. It wraps any component that renders an anchor (your design system button, a MUI link) and gives it the full typed `Link` API, including preloading and active state.

```tsx
import { forwardRef } from "react";
import { createLink } from "@tanstack/react-router";

const BasicAnchor = forwardRef<
  HTMLAnchorElement,
  React.AnchorHTMLAttributes<HTMLAnchorElement>
>((props, ref) => <a ref={ref} className="btn btn-link" {...props} />);

export const ButtonLink = createLink(BasicAnchor);

// <ButtonLink to="/posts/$postId" params={{ postId: "1" }}>Open</ButtonLink>
```

The wrapped component must forward its ref and spread the props onto the anchor.

## 63: How do you show a global loading bar during navigation?

Read the router state with `useRouterState` and select only what you need. Selecting a small value means the component only re-renders when that value changes.

```tsx
import { useRouterState } from "@tanstack/react-router";

function TopLoadingBar() {
  const isLoading = useRouterState({ select: (s) => s.status === "pending" });
  return isLoading ? <div className="loading-bar" /> : null;
}
```

Without `select`, the component re-renders on every router state change, which is wasteful.

## 64: How do you build breadcrumbs?

Use `useMatches` to get all currently matched routes, from root to leaf. Put a title on each route with `staticData` or return it from the loader, then map over the matches.

```tsx
// in a route file
export const Route = createFileRoute("/posts")({
  staticData: { crumb: "Posts" },
});

// Breadcrumbs.tsx
function Breadcrumbs() {
  const matches = useMatches();
  return (
    <nav>
      {matches
        .filter((m) => m.staticData.crumb)
        .map((m) => (
          <Link key={m.id} to={m.fullPath}>
            {m.staticData.crumb}
          </Link>
        ))}
    </nav>
  );
}
```

For `staticData` to be typed, extend the `StaticDataRouteOption` interface with `declare module`.

## 65: What is staticData?

`staticData` is a plain object you attach to a route that never changes at runtime. It is good for metadata like a breadcrumb label, a layout flag, or which permission a page needs. You can read it from matches anywhere in the app.

```ts
declare module "@tanstack/react-router" {
  interface StaticDataRouteOption {
    crumb?: string;
    requiresAdmin?: boolean;
  }
}
```

If the value depends on params or fetched data, return it from the loader instead.

## 66: How can you preload a route manually?

Call `router.preloadRoute` with the same options you would pass to `navigate`. It loads the route's code and runs its loaders, then caches the result.

```tsx
const router = useRouter();

useEffect(() => {
  // user is likely to open the first result next
  router.preloadRoute({ to: "/posts/$postId", params: { postId: firstId } });
}, [firstId]);
```

This helps for things automatic preloading can't guess, like the next step of a wizard.

## 67: How do you read route context in a component?

Use `Route.useRouteContext()` or `useRouteContext({ from })`. It returns the merged context: what you passed to the router plus anything added by `beforeLoad` in parent routes.

```tsx
export const Route = createFileRoute("/_auth/settings")({
  component: Settings,
});

function Settings() {
  const { auth } = Route.useRouteContext();
  return <p>Logged in as {auth.userId}</p>;
}
```

You can pass `select` to pick a single value.

## 68: How do you test components that use TanStack Router?

Create a real router with a memory history and render it. This way `Link`, params and loaders all work like in the app.

```tsx
import { render, screen } from "@testing-library/react";
import {
  createMemoryHistory,
  createRouter,
  RouterProvider,
} from "@tanstack/react-router";
import { routeTree } from "../routeTree.gen";

test("shows the post page", async () => {
  const router = createRouter({
    routeTree,
    history: createMemoryHistory({ initialEntries: ["/posts/1"] }),
    context: { queryClient: new QueryClient() },
  });

  render(<RouterProvider router={router} />);
  expect(
    await screen.findByRole("heading", { name: /post 1/i }),
  ).toBeInTheDocument();
});
```

For a single component, you can build a small route tree with `createRootRoute` and one `createRoute` that renders it. Mock the network with something like MSW, not the router.

## 69: When would you set basepath?

Set `basepath` when the app is served from a sub-path, like `https://example.com/admin/`. The router adds it to every generated URL and strips it when matching.

```ts
const router = createRouter({ routeTree, basepath: "/admin" });
```

Your routes still use `/` and `/users`. Remember to also set `base` in the Vite config so assets load from the right path.

## 70: How do relative navigation and the from option work?

With `from`, you can use relative `to` values like `..` (parent) or `.` (current route). `from` also tells TypeScript where you start, so params and search are checked correctly.

```tsx
// on /posts/$postId/edit
<Link from={Route.fullPath} to="..">
  Back to post
</Link>
```

If you leave out `from`, relative paths are resolved from the root and you lose the typed params of the current route. In route files, `Route.fullPath` is a safe value for `from`.

## 71: What do params.parse and params.stringify do?

They convert path params between the URL string and the type your code uses. `parse` runs when matching, `stringify` runs when building URLs.

```tsx
export const Route = createFileRoute("/invoices/$invoiceId")({
  params: {
    parse: (p) => ({ invoiceId: Number(p.invoiceId) }),
    stringify: (p) => ({ invoiceId: String(p.invoiceId) }),
  },
  loader: ({ params }) => fetchInvoice(params.invoiceId), // number
});
```

If `parse` throws, the route does not match. They replaced the older top-level `parseParams` and `stringifyParams` options.

## 72: What is shouldReload?

`shouldReload` decides whether a loader runs again when the route stays matched (for example when an unrelated search param changes). It can be a boolean or a function that gets the loader arguments.

```ts
export const Route = createFileRoute("/feed")({
  loader: fetchFeed,
  shouldReload: ({ cause }) => cause === "enter",
});
```

This example only reloads when the user enters the route, not on every navigation inside it. `staleTime` still applies on top of this.

## 73: What do the cause and preload loader arguments tell you?

`cause` tells you why the loader runs: `"enter"` (route just matched), `"stay"` (route was already matched and is reloading) or `"preload"`. `preload` is a boolean that is `true` during preloading.

```ts
loader: async ({ params, preload }) => {
  const post = await fetchPost(params.postId);
  if (!preload) trackView(params.postId); // don't count hovers as views
  return post;
};
```

Use them to skip side effects like analytics during preloads.

## 74: How do you cancel loader requests when the user navigates away?

Loaders receive an `abortController`. Pass its signal to `fetch`. If the user navigates away before the loader finishes, the router aborts it and the request is cancelled.

```ts
loader: async ({ params, abortController }) => {
  const res = await fetch(`/api/posts/${params.postId}`, {
    signal: abortController.signal,
  });
  return res.json();
};
```

This saves bandwidth and avoids work for pages the user no longer wants.

## 75: How do the main React Router concepts map to TanStack Router?

| React Router                 | TanStack Router                           |
| ---------------------------- | ----------------------------------------- |
| `createBrowserRouter`        | `createRouter`                            |
| `<RouterProvider>`           | `<RouterProvider>`                        |
| `useParams()`                | `Route.useParams()` / `useParams({from})` |
| `useSearchParams()`          | `validateSearch` + `useSearch()`          |
| `loader` + `useLoaderData()` | `loader` + `Route.useLoaderData()`        |
| `<Outlet />`                 | `<Outlet />`                              |
| `<NavLink>`                  | `<Link activeProps={...}>`                |
| `redirect()`                 | `throw redirect({ to })`                  |
| `errorElement`               | `errorComponent`                          |
| `useBlocker`                 | `useBlocker`                              |

The biggest change in practice is search params: you replace manual string parsing with a schema per route.

## 76: How do you wrap the whole app with providers that need the router?

Use the `Wrap` option on the router for providers that should sit around everything, including error and not-found pages. Use `InnerWrap` for providers that need access to router hooks.

```tsx
const router = createRouter({
  routeTree,
  Wrap: ({ children }) => <ThemeProvider>{children}</ThemeProvider>,
  InnerWrap: ({ children }) => (
    <AnalyticsProvider>{children}</AnalyticsProvider>
  ),
});
```

For most apps, wrapping `<RouterProvider>` in `main.tsx` is just as good. `Wrap` matters more with SSR, where the router renders the app itself.

## 77: How do you show part of a page before slow data arrives?

Await the fast data and return the slow promise without awaiting it. The page renders as soon as the fast data is ready, and the slow part suspends until its promise resolves.

```tsx
export const Route = createFileRoute("/posts/$postId")({
  loader: async ({ params }) => {
    const commentsPromise = fetchComments(params.postId); // not awaited
    const post = await fetchPost(params.postId);
    return { post, commentsPromise };
  },
  component: PostPage,
});

function PostPage() {
  const { post, commentsPromise } = Route.useLoaderData();
  return (
    <>
      <h1>{post.title}</h1>
      <Await promise={commentsPromise} fallback={<p>Loading comments...</p>}>
        {(comments) => <CommentList comments={comments} />}
      </Await>
    </>
  );
}
```

On React 19 you can also use the `use()` hook inside a `Suspense` boundary. Older code wraps the promise with `defer()`, which is no longer needed.

## 78: How do you handle forms and mutations in TanStack Router?

TanStack Router does not have a built-in `action` like React Router. You handle the submit yourself (or with TanStack Query's `useMutation`), then refresh data and navigate.

```tsx
function NewPostForm() {
  const navigate = useNavigate();
  const router = useRouter();

  async function onSubmit(e: React.FormEvent<HTMLFormElement>) {
    e.preventDefault();
    const data = Object.fromEntries(new FormData(e.currentTarget));
    const post = await createPost(data);
    await router.invalidate();
    navigate({ to: "/posts/$postId", params: { postId: post.id } });
  }

  return <form onSubmit={onSubmit}>{/* fields */}</form>;
}
```

In TanStack Start, server functions fill the role that actions play in other frameworks.

## 79: How do you read the current location?

`useLocation` returns the current location: `pathname`, `search`, `hash`, `href` and `state`. Pass `select` to subscribe to one part only.

```tsx
const pathname = useLocation({ select: (l) => l.pathname });
```

For route-specific values, prefer `useParams` and `useSearch`, which are typed. `useLocation` is useful for things like analytics or a "copy link" button.

## 80: How do you check if the user can go back?

`useCanGoBack` returns `true` if there is a previous entry in this app's history. Use it for a back button that falls back to a safe page when the user landed directly on a deep link.

```tsx
function BackButton() {
  const router = useRouter();
  const canGoBack = useCanGoBack();

  return canGoBack ? (
    <button onClick={() => router.history.back()}>Back</button>
  ) : (
    <Link to="/">Home</Link>
  );
}
```

Calling `history.back()` blindly could take the user out of your app, for example back to a search engine.

---

# Advanced Questions (81-120)

## 81: How does TanStack Router get type safety across the whole route tree?

Each route is created with generics for its path, parent, search schema, params, context and loader data. `getParentRoute` (or the generated file) links every route to its parent, so types flow down: a child's params include the parent's params, and its context includes everything parents added in `beforeLoad`.

`addChildren` builds one big type for the full tree. The `Register` interface then plugs that type into every hook and component in the library. That is why `Link` can list every valid `to` value and require the right `params` for each one, with no code generation for the types themselves. The generated `routeTree.gen.ts` only wires files together.

## 82: Large apps can make TypeScript slow with TanStack Router. How do you keep it fast?

The router types are heavy because every `Link` checks against the full tree. Some things that help:

- Always pass `from` (or use `Route.useX` / `getRouteApi`) so TypeScript narrows to one route instead of checking a union of all routes.
- Use `strict: false` only where you really need it, since it creates large union types.
- Don't let loader return types be inferred from huge objects. Return smaller, explicit types.
- Use `linkOptions` for shared nav config instead of building big inferred arrays.
- Check `tsc --extendedDiagnostics` or `--generateTrace` to find which files are slow.

For very big apps, the docs also suggest avoiding deep `as const` objects and keeping route-level types simple.

## 83: How does the router decide which route matches a URL?

The router sorts routes by how specific they are before matching. Roughly:

1. Static segments win over dynamic ones (`/posts/new` beats `/posts/$postId`).
2. Dynamic segments win over optional ones, and optional ones win over splats.
3. Longer paths with more segments are checked before shorter ones.
4. Index routes match only the exact parent path.

So you don't need to order routes by hand like in some older routers. If `/posts/new` and `/posts/$postId` both exist, `/posts/new` always goes to the static route, no matter which file is defined first.

## 84: In what order do beforeLoad and loader run during a navigation?

1. The URL is matched and search params are validated for every matched route, from root to leaf.
2. `beforeLoad` runs for each matched route, one after another, from root to leaf. Each one can add to the context for the next. If one throws a redirect or error, the rest don't run.
3. All loaders run in parallel, each with the full context.
4. Components render after loaders finish, or the pending component shows if they take longer than `pendingMs`.

Because `beforeLoad` is serial, slow work there blocks the whole navigation. Keep it for quick checks and context setup, and put data fetching in loaders.

## 85: How do you avoid request waterfalls with nested routes?

In many apps, a parent component fetches data, renders, and only then a child component starts its own fetch. That makes a waterfall.

TanStack Router avoids this because all matched loaders start at the same time, before any component renders. To keep that benefit:

- Fetch in loaders, not in `useEffect`.
- Don't make a child loader wait on the parent's data unless it truly needs it. If it does, there is a `parentMatchPromise` argument, but use it sparingly.
- Move slow fetches from `beforeLoad` into loaders.
- Use preloading so the data starts loading on hover.

## 86: What is structural sharing in TanStack Router?

Structural sharing keeps object references the same when the data did not change. Search params are parsed from the URL on every navigation, so without it `useSearch()` would return a new object each time and trigger re-renders and effects, even if nothing changed.

You can turn it on for `select` results with `defaultStructuralSharing: true` on the router or `structuralSharing: true` on a hook call. Then a selector that returns a new object with the same values keeps the old reference.

```tsx
const filters = Route.useSearch({
  select: (s) => ({ status: s.status, sort: s.sort }),
  structuralSharing: true,
});
```

It only works for JSON-compatible values.

## 87: How does the loader cache decide whether to reuse data?

Each route match has an ID made from the route ID, its interpolated path and its `loaderDeps`. On navigation, the router looks for a cached match with the same ID.

- If found and still fresh (within `staleTime`), it is reused and the loader is skipped.
- If found but stale, the old data is shown and the loader runs in the background, unless `shouldReload` says not to.
- If not found, the loader runs and the route waits for it.

Matches no longer in use are dropped after `gcTime`. This is why anything that affects the data must be in params or `loaderDeps`; otherwise two different requests share one cache entry.

## 88: What is route masking and when is it useful?

Route masking shows one URL in the address bar while the app is actually on another route. A classic case is a photo modal: the app renders `/photos/5/modal` over the gallery, but the address bar shows `/photos/5`, so sharing the link opens the full photo page.

```tsx
<Link
  to="/photos/$photoId/modal"
  params={{ photoId: "5" }}
  mask={{ to: "/photos/$photoId", params: { photoId: "5" } }}
>
  Open photo
</Link>
```

You can also set masks for the whole app with `createRouteMask` and the router's `routeMasks` option. By default, reloading the page goes to the masked (visible) URL, which you can change with `unmaskOnReload`.

## 89: How does server-side rendering work with TanStack Router?

The router itself can run on the server: you create a router with a memory history for the request URL, call `router.load()` to run matching and loaders, then render. The loader results are serialized into the HTML and the client router picks them up during hydration, so loaders don't run twice.

Wiring this up by hand (streaming, dehydration, serialization of things like dates) is a lot of work. In practice, most teams use TanStack Start, which does it all and adds server functions. Code that runs in loaders must then work on both server and client, so avoid touching `window` there.

## 90: Can you change how search params are serialized?

Yes. By default the router uses JSON-style parsing and stringifying for each value. You can replace this with `parseSearch` and `stringifySearch` on the router, built with `parseSearchWith` and `stringifySearchWith`.

```ts
import {
  createRouter,
  parseSearchWith,
  stringifySearchWith,
} from "@tanstack/react-router";

const router = createRouter({
  routeTree,
  parseSearch: parseSearchWith((value) => JSON.parse(decodeFromBinary(value))),
  stringifySearch: stringifySearchWith((value) =>
    encodeToBinary(JSON.stringify(value)),
  ),
});
```

Teams do this to get shorter URLs (base64 or compressed) or to match an existing URL format from an older app.

## 91: What problems can you hit when storing a lot of state in search params?

- **URL length.** Browsers, proxies and servers have limits. Keep big data (long ID lists, drafts) out of the URL.
- **History spam.** Updating the URL on every keystroke fills the back stack. Use `replace: true` and debounce.
- **Readability.** JSON in the URL is hard to read and edit by hand. Strip defaults and keep values flat.
- **Breaking links.** Renaming a param breaks old bookmarks. Keep the schema backward compatible or add `.catch` fallbacks.
- **Privacy.** URLs end up in logs, analytics and referrer headers, so never put tokens or personal data there.

## 92: If you use TanStack Query with the router, how should you set the router cache options?

Let TanStack Query own the cache. A common setup is `defaultPreloadStaleTime: 0` on the router, so every preload and navigation calls the loader, and the loader just calls `ensureQueryData` or `prefetchQuery`. Query then decides whether data is fresh based on its own `staleTime`.

```ts
const router = createRouter({
  routeTree,
  context: { queryClient },
  defaultPreload: "intent",
  defaultPreloadStaleTime: 0,
});
```

If both caches have their own stale times, you get confusing behavior where one cache thinks data is fresh and the other doesn't. Invalidations should then go through `queryClient.invalidateQueries`.

## 93: How do errors flow through nested routes?

Each route's `errorComponent` acts like an error boundary around that route and its children. An error in a child loader or component renders the closest route with an `errorComponent`, walking up toward the root. The parent layout above that point stays visible.

Routes also have `onError` (called when a loader or `beforeLoad` throws) and `onCatch` (called when the error boundary catches a render error). Use them for logging. A thrown `redirect` or `notFound` is not an error; the router handles those itself. Set `defaultErrorComponent` on the router so routes without their own still show something useful.

## 94: How do you keep route guards in sync when the user logs in or out?

Pass the auth state to `RouterProvider` through `context`, and call `router.invalidate()` when it changes. Invalidate runs `beforeLoad` and loaders again with the new context, so a logged-out user on a protected page gets redirected right away.

```tsx
function App() {
  const auth = useAuth();

  useEffect(() => {
    router.invalidate();
  }, [auth.isLoggedIn]);

  return <RouterProvider router={router} context={{ auth }} />;
}
```

After login, wait until the auth state has updated before navigating to the `redirect` target. Otherwise the guard may still see the old state and send the user back to login.

## 95: Are route guards in beforeLoad a security feature?

No. On a client-only app, `beforeLoad` checks only control what the UI shows. Anyone can change the JavaScript, edit the context or call your API directly. They are a UX feature that stops normal users from seeing pages they can't use.

Real security must be on the server: the API checks the session or token and permissions on every request. The same goes for search and path params: validating them in the router keeps the UI from crashing, but the server must validate them again.

## 96: What is the risk with a redirect search param after login, and how do you fix it?

If the login page sends the user to whatever `?redirect=` says, an attacker can make a link like `/login?redirect=https://evil.com`. After logging in, the user lands on a fake site that looks like yours. This is an open redirect.

Fix it by only allowing internal paths:

```ts
validateSearch: z.object({
  redirect: z
    .string()
    .refine(
      (v) => v.startsWith("/") && !v.startsWith("//"),
      "Internal paths only",
    )
    .catch("/"),
});
```

Then navigate with the path, not with `href` or `window.location`.

## 97: What are virtual file routes?

Virtual file routes let you define the route tree in code (a config file) while still pointing each route at a file. You get the benefits of file-based routing, like code splitting and generated types, without being tied to the folder layout.

```ts
// routes.ts
import { rootRoute, route, index, layout } from "@tanstack/virtual-file-routes";

export const routes = rootRoute("root.tsx", [
  index("home.tsx"),
  route("/posts", "posts/posts.tsx", [
    index("posts/posts-home.tsx"),
    route("$postId", "posts/posts-detail.tsx"),
  ]),
  layout("first", "layout/first-layout.tsx", [route("/nested", "nested.tsx")]),
]);
```

Point the plugin at it with `virtualRouteConfig: "./src/routes.ts"`. It helps when migrating from another router or when the URL structure and the code structure need to differ.

## 98: How do you fine-tune what goes into each code-split chunk?

By default `autoCodeSplitting` puts the loader in the main bundle and splits UI pieces out. You can change the grouping with `codeSplittingOptions` and `defaultBehavior`, or per route with `codeSplitGroupings`.

```ts
tanstackRouter({
  autoCodeSplitting: true,
  codeSplittingOptions: {
    defaultBehavior: [["component"], ["errorComponent"], ["notFoundComponent"]],
  },
});
```

You might move the loader into a split chunk if it pulls in a heavy library, or group the component and error component together to save one request. Check bundle output after changes; more chunks are not always faster.

## 99: What happens if the user clicks several links quickly?

The router keeps only the latest navigation. When a new one starts, older pending loads are marked stale, their results are ignored, and their abort controllers are triggered. So the screen never jumps to an old page after the user already moved on.

Loaders should still pass the `abortController.signal` to `fetch`, or the old requests keep running on the network. Side effects in loaders (writes, analytics) can still happen for the cancelled navigation, so keep loaders free of side effects where you can.

## 100: How do you keep the old page visible during navigation instead of showing a spinner?

TanStack Router already does this by default: while the next route loads, the current page stays on screen until `pendingMs` passes. During that time you can show subtle feedback with `useRouterState({ select: (s) => s.isLoading })`, like a top progress bar or dimming the content.

If you want the old page to stay even longer, raise `pendingMs` for that route. If you want instant feedback, render skeletons with `pendingComponent` and a low `pendingMs`. Pick per route: keeping the old page works for quick loads, skeletons work better for pages that are always slow.

## 101: How do you add view transitions between routes?

Turn on `defaultViewTransition: true` on the router, or pass `viewTransition` to a single `Link` or `navigate` call. The router then wraps the DOM update in `document.startViewTransition` where the browser supports it.

```tsx
<Link to="/posts/$postId" params={{ postId }} viewTransition>
  {title}
</Link>
```

Style the animation with CSS (`::view-transition-old(root)` and so on) and `view-transition-name` on shared elements. Browsers without support just navigate normally, so it is safe to turn on.

## 102: How would you design routing for a multi-language app?

A common setup is an optional language param at the top: `src/routes/{-$lang}/...`. The default language has no prefix (`/about`), others do (`/fr/about`).

- Validate `lang` in `beforeLoad` against the supported list and throw `notFound()` or redirect for unknown values.
- Load translations in the `{-$lang}` layout loader and put the language in context.
- Make a `LocalizedLink` with `createLink` that adds the current `lang` automatically.
- Keep translated slugs out of route files; map them in loaders, because route paths must be static.

Newer versions also have a `rewrite` option for mapping public URLs to internal paths, which can handle locale prefixes in one place.

## 103: How do you test route guards and loaders without rendering the full app?

Loaders and `beforeLoad` are plain functions, so you can call them from the route object with fake arguments.

```ts
import { Route } from "../routes/_auth";
import { isRedirect } from "@tanstack/react-router";

test("redirects guests to login", () => {
  try {
    Route.options.beforeLoad!({
      context: { auth: { isLoggedIn: false } },
      location: { href: "/settings" },
    } as any);
    throw new Error("expected redirect");
  } catch (err) {
    expect(isRedirect(err)).toBe(true);
  }
});
```

For behavior that depends on route order and context merging, use a full router with memory history instead. A mix of both keeps tests fast but still realistic.

## 104: The generated route tree is out of date or a new route doesn't show up. How do you debug it?

- Make sure the plugin is listed before the React plugin in `vite.config.ts` and that the dev server is running, since it generates on file changes.
- Check that the file exports `Route` (exactly that name) and that the path string in `createFileRoute` matches the file location. The plugin fixes this on save, but only if it is running.
- Look for files ignored by the `-` prefix or by `routeFileIgnorePattern`.
- In CI or without Vite, run `tsr generate` from `@tanstack/router-cli`.
- If two files produce the same path (`posts.tsx` and `posts/route.tsx`), the generator reports a conflict. Keep only one.

## 105: Preloading makes the app feel fast, but memory and API load go up. How do you tune it?

- Raise `defaultPreloadDelay` (default 50 ms) so quick mouse moves over links don't trigger loads.
- Use `preload={false}` on links to heavy or rarely used pages.
- Lower `preloadGcTime` so preloaded data that is never used is dropped sooner.
- Set `preload: false` on a route to skip its loader on preloads while still preloading its code.
- Use `"viewport"` preloading only on short lists, never on long tables of links.

Watch the network tab and server metrics after changes. The goal is to preload what users are likely to open, not everything.

## 106: How do you restore scroll in a virtualized list?

Virtualized lists (like TanStack Virtual) scroll an inner element, not the window, and their items aren't in the DOM until scrolled to. The default restoration can't handle that, so read the saved position yourself.

```tsx
function Feed() {
  const scrollEntry = useElementScrollRestoration({ getElement: () => window });

  const virtualizer = useWindowVirtualizer({
    count: items.length,
    estimateSize: () => 80,
    initialOffset: scrollEntry?.scrollY,
  });
  // ...
}
```

For a scrolling `div`, give it a `data-scroll-restoration-id` and pass `{ id }` to the hook instead.

## 107: Where does a not-found error render when thrown from a nested route?

By default, the router uses "fuzzy" mode (`notFoundMode: "fuzzy"`). It renders the closest parent route that has a `notFoundComponent`, so the surrounding layout stays on screen. A 404 inside `/dashboard/...` can show inside the dashboard layout.

With `notFoundMode: "root"`, every not-found goes to the root route's `notFoundComponent`.

A `notFound()` thrown from a loader goes to that route's own `notFoundComponent` first, and you can target a specific route with `notFound({ routeId })`. Set `defaultNotFoundComponent` so nothing ever falls through to a blank screen.

## 108: How do you track page views for analytics?

Subscribe to router events. `onResolved` fires after a navigation has finished and the new location is in place.

```ts
const unsubscribe = router.subscribe(
  "onResolved",
  ({ toLocation, pathChanged }) => {
    if (pathChanged) {
      analytics.page(toLocation.pathname);
    }
  },
);
```

Using `pathChanged` avoids counting search param updates (like typing in a filter) as new page views. Don't track in loaders, since they also run on preload.

## 109: How would you migrate a large app from React Router to TanStack Router?

1. Add the plugin and create `__root.tsx` with the existing layout.
2. Move routes one area at a time, keeping URLs the same. Start with simple pages, then layouts with loaders.
3. Replace `useSearchParams` parsing with `validateSearch` schemas. This is where most bugs show up, since old code often assumed strings.
4. Turn route guards into `beforeLoad` with `redirect`.
5. Replace `NavLink` with `Link` and `activeProps`. TypeScript will point out every broken link.
6. Remove `react-router` once nothing imports it.

There is no official way to run both routers on the same URLs at once, so most teams migrate on a branch or route by route behind a short freeze. The official migration guide covers API mappings.

## 110: How do search params work in nested routes?

A child route inherits the validated search params of its parents and adds its own. So if the `/dashboard` layout validates `range`, every child route can read `range` with full types, and links to children must provide it if it is required.

This lets you put shared filters (date range, team) at the layout level, validate them once, and use `retainSearchParams` so they carry across navigations within that section. Keep child schemas from redefining a parent key with a different type, which leads to confusing types.

## 111: How does route context merging work?

Each `beforeLoad` can return an object. The router merges it into the context passed to the next `beforeLoad`, the route's loader and all child routes. The types merge the same way.

```tsx
// src/routes/_auth.tsx
export const Route = createFileRoute("/_auth")({
  beforeLoad: async ({ context }) => {
    const user = await context.auth.ensureUser();
    if (!user) throw redirect({ to: "/login" });
    return { user }; // now available as context.user below
  },
});

// src/routes/_auth/projects.tsx
export const Route = createFileRoute("/_auth/projects")({
  loader: ({ context }) => fetchProjects(context.user.id),
});
```

This is how you do dependency injection: a parent sets something up once and every child gets it, typed and non-null.

## 112: When should state live in the path, the search params or component state?

- **Path params:** the identity of the main resource on the page (`/projects/42`). Changing it means a different page.
- **Search params:** how you're viewing that resource (filters, sort, page, selected tab, open dialog). Users expect to share or bookmark these.
- **Component state:** short-lived UI details nobody needs to share (hover, an unsaved input, an animation).

A good test: if a user copies the URL and sends it to a coworker, what should they see? Everything needed for that belongs in the URL.

## 113: How would you build a modal that has its own URL?

There are two common approaches:

1. **Search param:** `?modal=edit-profile`. Simple and works on any page. The page renders the modal when the param is set, and closing it removes the param. Good for dialogs that belong to the current page.
2. **Route masking:** a real route like `/photos/5/modal` rendered over the list, masked as `/photos/5`. Direct visits or reloads open the full page version. Good for Instagram-style photo views.

In both cases, closing should go back in history if the user opened the modal from the page, so the back button works as expected.

## 114: How do you handle links to external sites or plain anchors?

`Link` is for routes in your app, so `to` only accepts known paths. For external URLs, use a normal `<a>` tag. To redirect to an external URL from a loader or `beforeLoad`, use `redirect({ href: "https://..." })`, which does a full page navigation.

You can also navigate inside the app with `href` on `navigate`, but you lose type checking, so use it only for URLs that come from data, like a saved redirect path.

## 115: How do you make a search param default without forcing every Link to pass it?

If `validateSearch` returns a required type, `Link` makes you pass that key. Use a schema where the input is optional but the output has a default.

```ts
const schema = z.object({
  page: z.number().int().min(1).default(1),
  sort: z.enum(["newest", "price"]).catch("newest"),
});
```

`.default()` fills missing values. `.catch()` also handles invalid ones, like `?sort=foo` from an old bookmark, instead of showing the error page. With Zod v3, use the adapter's `fallback` helper to get the same input and output types. Add `stripSearchParams` with the defaults so they don't clutter the URL.

## 116: A page is slow to open. How do you find out why?

1. Open the router devtools and look at the match timings and statuses. See whether time goes to `beforeLoad`, loaders or rendering.
2. Check the network tab for requests that start late. That usually means a fetch in `useEffect` or in `beforeLoad` that should be in a loader.
3. Check if the route chunk is large. A heavy chart library in the component makes the download slow; split it or preload it.
4. See whether preloading is working (data should already be there on click). Check `preloadStaleTime` and that links are real `Link`s.
5. Use the React profiler for slow renders, and `select` in hooks if components re-render on every router change.

## 117: How do you prevent lost data when a session expires in the middle of a form?

Combine a few things:

- Use `useBlocker` with `withResolver: true` and a custom dialog, so router navigations ask first.
- Turn on `enableBeforeUnload` for tab closes and reloads.
- When an API call returns 401, don't throw a redirect right away. Save the draft (local storage or server), then redirect to login with a `redirect` param back to the form.
- After login, restore the draft from storage.

The blocker only covers navigations; the auth flow must also be careful not to discard the form state.

## 118: What are the trade-offs of TanStack Router compared with Next.js or React Router framework mode?

**Pros:** the best type safety for routes and search params, a built-in data cache, flexible search param handling, and it works as a plain SPA with any backend.

**Cons:** on its own, it has no server rendering, so SEO-heavy sites need TanStack Start or another solution. It has a smaller community and fewer hosting presets than Next.js. The type system adds TypeScript overhead in large apps. And forms and mutations are left to you or to TanStack Query.

It is a strong pick for dashboards, internal tools and SaaS apps behind a login, where type safety and URL state matter more than SEO.

## 119: Why does the router need a stable router instance, and what goes wrong if you create it inside a component?

The router holds the cache, history listener, preloaded data and current state. If you call `createRouter` inside a component, every re-render can create a new router, which throws away the cache, re-runs all loaders and can reset the page.

Create it once at module level, or with `useState(() => createRouter(...))` when you need per-request routers (for example in tests or SSR). Put values that change over time (like auth) into `context` on `RouterProvider`, not into a new router.

## 120: How would you design routes for a multi-tenant SaaS app?

A typical structure:

```
src/routes/
  __root.tsx
  login.tsx
  _app.tsx                    # auth guard, loads user
  _app/
    $orgSlug/
      route.tsx               # loads org, checks membership, adds org to context
      index.tsx               # /acme
      projects/
        index.tsx             # /acme/projects
        $projectId.tsx        # /acme/projects/42
      settings.tsx
```

The `_app` layout checks login. The `$orgSlug` layout loads the organization, throws `notFound()` if the user isn't a member, and adds `org` to context, so child loaders never fetch it again. Shared filters go in search params on the right layout. The server still checks that the user belongs to the org on every API call, since the router checks are only for the UI.
