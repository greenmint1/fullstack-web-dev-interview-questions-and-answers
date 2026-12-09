# Remix and React Router v7 Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about Remix and React Router v7 framework mode: 50 easy, 50 moderate and 50 advanced. The answers target React Router v7 (the 7.x line, where 7.18.3 is the newest release I checked) and note where React Router v8 changes things. Remix 3 is covered separately because it is a new framework and not an upgrade path from Remix 2.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Remix and where does it fit now?](#1-what-is-remix-and-where-does-it-fit-now)
- [2: What is framework mode in React Router v7?](#2-what-is-framework-mode-in-react-router-v7)
- [3: What are the three modes of React Router v7?](#3-what-are-the-three-modes-of-react-router-v7)
- [4: How do you create a new framework mode project?](#4-how-do-you-create-a-new-framework-mode-project)
- [5: Which files does a new framework mode project contain?](#5-which-files-does-a-new-framework-mode-project-contain)
- [6: What does react-router.config.ts do?](#6-what-does-react-routerconfigts-do)
- [7: What is the reactRouter Vite plugin?](#7-what-is-the-reactrouter-vite-plugin)
- [8: What is app/root.tsx?](#8-what-is-approottsx)
- [9: What is app/routes.ts for?](#9-what-is-approutests-for)
- [10: What is file based routing in framework mode?](#10-what-is-file-based-routing-in-framework-mode)
- [11: What is a route module?](#11-what-is-a-route-module)
- [12: What is a loader?](#12-what-is-a-loader)
- [13: What is an action?](#13-what-is-an-action)
- [14: How does a component read loader data?](#14-how-does-a-component-read-loader-data)
- [15: What are generated route types and how do you create them?](#15-what-are-generated-route-types-and-how-do-you-create-them)
- [16: What is the difference between loader and clientLoader?](#16-what-is-the-difference-between-loader-and-clientloader)
- [17: What is the Form component?](#17-what-is-the-form-component)
- [18: What does redirect do in a loader or action?](#18-what-does-redirect-do-in-a-loader-or-action)
- [19: How do you return an HTTP status from a loader?](#19-how-do-you-return-an-http-status-from-a-loader)
- [20: What is the ErrorBoundary export?](#20-what-is-the-errorboundary-export)
- [21: What is HydrateFallback?](#21-what-is-hydratefallback)
- [22: What is useNavigation?](#22-what-is-usenavigation)
- [23: What is useFetcher?](#23-what-is-usefetcher)
- [24: What is a resource route?](#24-what-is-a-resource-route)
- [25: How do you read route params in a loader?](#25-how-do-you-read-route-params-in-a-loader)
- [26: What is useActionData?](#26-what-is-useactiondata)
- [27: What is the meta export?](#27-what-is-the-meta-export)
- [28: What is the links export?](#28-what-is-the-links-export)
- [29: How do nested routes render in framework mode?](#29-how-do-nested-routes-render-in-framework-mode)
- [30: What is an index route in a file based setup?](#30-what-is-an-index-route-in-a-file-based-setup)
- [31: What is useRevalidator?](#31-what-is-userevalidator)
- [32: What is useSubmit?](#32-what-is-usesubmit)
- [33: What does ScrollRestoration do?](#33-what-does-scrollrestoration-do)
- [34: Why do root.tsx and Scripts matter?](#34-why-do-roottsx-and-scripts-matter)
- [35: How do you return headers from a route?](#35-how-do-you-return-headers-from-a-route)
- [36: What is the handle export used for?](#36-what-is-the-handle-export-used-for)
- [37: What is shouldRevalidate?](#37-what-is-shouldrevalidate)
- [38: What loaders run after a form submission?](#38-what-loaders-run-after-a-form-submission)
- [39: Why redirect after a successful POST?](#39-why-redirect-after-a-successful-post)
- [40: What replaced the json helper from Remix v2?](#40-what-replaced-the-json-helper-from-remix-v2)
- [41: What replaced defer?](#41-what-replaced-defer)
- [42: What is the Await component?](#42-what-is-the-await-component)
- [43: How do cookie sessions work in framework mode?](#43-how-do-cookie-sessions-work-in-framework-mode)
- [44: What does the .server suffix do?](#44-what-does-the-server-suffix-do)
- [45: How do you start the production server?](#45-how-do-you-start-the-production-server)
- [46: What does ssr false do?](#46-what-does-ssr-false-do)
- [47: What does prerender do?](#47-what-does-prerender-do)
- [48: What is the prefetch prop on Link?](#48-what-is-the-prefetch-prop-on-link)
- [49: What is the difference between useLoaderData and useRouteLoaderData?](#49-what-is-the-difference-between-useloaderdata-and-userouteloaderdata)
- [50: How do you read search params in a loader?](#50-how-do-you-read-search-params-in-a-loader)

### Moderate Questions (51-100)

- [51: How do you move a Remix v2 app's imports to React Router v7?](#51-how-do-you-move-a-remix-v2-apps-imports-to-react-router-v7)
- [52: How do you convert remix.config.js to React Router config?](#52-how-do-you-convert-remixconfigjs-to-react-router-config)
- [53: What are the future flags in Remix v2 and what happened to them?](#53-what-are-the-future-flags-in-remix-v2-and-what-happened-to-them)
- [54: How do you get the current user in every route?](#54-how-do-you-get-the-current-user-in-every-route)
- [55: How do you protect a group of routes?](#55-how-do-you-protect-a-group-of-routes)
- [56: How do you handle a login with a session cookie?](#56-how-do-you-handle-a-login-with-a-session-cookie)
- [57: How does middleware work in React Router v7?](#57-how-does-middleware-work-in-react-router-v7)
- [58: How do you pass server data like a database client into loaders?](#58-how-do-you-pass-server-data-like-a-database-client-into-loaders)
- [59: How do you validate form input in an action?](#59-how-do-you-validate-form-input-in-an-action)
- [60: How do you handle file uploads?](#60-how-do-you-handle-file-uploads)
- [61: How do you build an optimistic UI with fetchers?](#61-how-do-you-build-an-optimistic-ui-with-fetchers)
- [62: How do you show a global loading bar?](#62-how-do-you-show-a-global-loading-bar)
- [63: How do multiple submit buttons on one form work?](#63-how-do-multiple-submit-buttons-on-one-form-work)
- [64: What is the difference between a navigation and a fetcher submit?](#64-what-is-the-difference-between-a-navigation-and-a-fetcher-submit)
- [65: How do you stop the user from leaving a page with unsaved changes?](#65-how-do-you-stop-the-user-from-leaving-a-page-with-unsaved-changes)
- [66: How do you get a 404 for unknown URLs?](#66-how-do-you-get-a-404-for-unknown-urls)
- [67: How do errors bubble in nested routes?](#67-how-do-errors-bubble-in-nested-routes)
- [68: What is the difference between a thrown error and a returned error?](#68-what-is-the-difference-between-a-thrown-error-and-a-returned-error)
- [69: How do you cache a page at the CDN?](#69-how-do-you-cache-a-page-at-the-cdn)
- [70: When would you prerender a route?](#70-when-would-you-prerender-a-route)
- [71: When would you use SPA mode instead of SSR?](#71-when-would-you-use-spa-mode-instead-of-ssr)
- [72: How do you deploy a framework mode app?](#72-how-do-you-deploy-a-framework-mode-app)
- [73: How do environment variables work in loaders and components?](#73-how-do-environment-variables-work-in-loaders-and-components)
- [74: How do you run type checks for a React Router app?](#74-how-do-you-run-type-checks-for-a-react-router-app)
- [75: How do you unit test a loader or action?](#75-how-do-you-unit-test-a-loader-or-action)
- [76: How do you add security headers to every page?](#76-how-do-you-add-security-headers-to-every-page)
- [77: How do you return JSON from a resource route?](#77-how-do-you-return-json-from-a-resource-route)
- [78: What happens when a POST reaches a route without an action?](#78-what-happens-when-a-post-reaches-a-route-without-an-action)
- [79: How do you read search params from a page that is paginated?](#79-how-do-you-read-search-params-from-a-page-that-is-paginated)
- [80: How do you build breadcrumbs from route handles?](#80-how-do-you-build-breadcrumbs-from-route-handles)
- [81: What does the viewTransition prop do?](#81-what-does-the-viewtransition-prop-do)
- [82: How do you cache data in the browser with clientLoader?](#82-how-do-you-cache-data-in-the-browser-with-clientloader)
- [83: What is clientAction?](#83-what-is-clientaction)
- [84: What does clientLoader.hydrate do?](#84-what-does-clientloaderhydrate-do)
- [85: How do you revalidate one fetcher without a navigation?](#85-how-do-you-revalidate-one-fetcher-without-a-navigation)
- [86: How do you run multiple fetchers at once?](#86-how-do-you-run-multiple-fetchers-at-once)
- [87: How do you force a full page reload for a form?](#87-how-do-you-force-a-full-page-reload-for-a-form)
- [88: What is the race condition with navigations?](#88-what-is-the-race-condition-with-navigations)
- [89: How do you read the pending form data in a component?](#89-how-do-you-read-the-pending-form-data-in-a-component)
- [90: How do you handle a webhook in a framework mode app?](#90-how-do-you-handle-a-webhook-in-a-framework-mode-app)
- [91: How do you set CORS headers for a resource route API?](#91-how-do-you-set-cors-headers-for-a-resource-route-api)
- [92: How do you protect a POST route from CSRF?](#92-how-do-you-protect-a-post-route-from-csrf)
- [93: What is the difference between a loader error and a 500 page?](#93-what-is-the-difference-between-a-loader-error-and-a-500-page)
- [94: How do you log errors from the server?](#94-how-do-you-log-errors-from-the-server)
- [95: How do you show a message after a redirect?](#95-how-do-you-show-a-message-after-a-redirect)
- [96: How do you handle timezones in loaders?](#96-how-do-you-handle-timezones-in-loaders)
- [97: How do you share a layout between two sets of routes?](#97-how-do-you-share-a-layout-between-two-sets-of-routes)
- [98: Can you use React Query or SWR with framework mode?](#98-can-you-use-react-query-or-swr-with-framework-mode)
- [99: How do you handle a long running action?](#99-how-do-you-handle-a-long-running-action)
- [100: How do you decide between loader data and client state?](#100-how-do-you-decide-between-loader-data-and-client-state)

### Advanced Questions (101-150)

- [101: Walk through what happens on a first page load with SSR.](#101-walk-through-what-happens-on-a-first-page-load-with-ssr)
- [102: What is a .data request?](#102-what-is-a-data-request)
- [103: What is a document request versus a data request?](#103-what-is-a-document-request-versus-a-data-request)
- [104: How does single fetch reduce requests?](#104-how-does-single-fetch-reduce-requests)
- [105: What causes a loader waterfall, and how do you prevent it?](#105-what-causes-a-loader-waterfall-and-how-do-you-prevent-it)
- [106: What causes hydration mismatches in framework mode?](#106-what-causes-hydration-mismatches-in-framework-mode)
- [107: What are the trade-offs of streaming with promises?](#107-what-are-the-trade-offs-of-streaming-with-promises)
- [108: How does middleware order work?](#108-how-does-middleware-order-work)
- [109: How do you type values passed through the request context?](#109-how-do-you-type-values-passed-through-the-request-context)
- [110: How do you return a 500 page for a crash during SSR?](#110-how-do-you-return-a-500-page-for-a-crash-during-ssr)
- [111: How do you show per route pending UI without a global spinner?](#111-how-do-you-show-per-route-pending-ui-without-a-global-spinner)
- [112: What is the cost of revalidation and how do you reduce it?](#112-what-is-the-cost-of-revalidation-and-how-do-you-reduce-it)
- [113: How do you cache loader data at the edge?](#113-how-do-you-cache-loader-data-at-the-edge)
- [114: How do you prevent XSS in framework mode?](#114-how-do-you-prevent-xss-in-framework-mode)
- [115: How do you keep secrets out of loader data?](#115-how-do-you-keep-secrets-out-of-loader-data)
- [116: How does route code splitting work?](#116-how-does-route-code-splitting-work)
- [117: How do you reduce client bundle size in a route?](#117-how-do-you-reduce-client-bundle-size-in-a-route)
- [118: How do you scale SSR for high traffic?](#118-how-do-you-scale-ssr-for-high-traffic)
- [119: When is prerendering better than SSR?](#119-when-is-prerendering-better-than-ssr)
- [120: What changed in Remix v2 loader behavior that people miss?](#120-what-changed-in-remix-v2-loader-behavior-that-people-miss)
- [121: What are the main breaking changes in React Router v8?](#121-what-are-the-main-breaking-changes-in-react-router-v8)
- [122: What is the Await unstable_promise option in v8?](#122-what-is-the-await-unstable_promise-option-in-v8)
- [123: What is the status of React Server Components in React Router?](#123-what-is-the-status-of-react-server-components-in-react-router)
- [124: How do you test a route component with its loader data?](#124-how-do-you-test-a-route-component-with-its-loader-data)
- [125: How do you debug a slow page?](#125-how-do-you-debug-a-slow-page)
- [126: What is the current status of Remix 3?](#126-what-is-the-current-status-of-remix-3)
- [127: Is Remix 3 the successor to Remix 2?](#127-is-remix-3-the-successor-to-remix-2)
- [128: Should you start a new project on Remix 3 or React Router v7?](#128-should-you-start-a-new-project-on-remix-3-or-react-router-v7)
- [129: What is your plan to migrate a Remix 2 app to React Router v7?](#129-what-is-your-plan-to-migrate-a-remix-2-app-to-react-router-v7)
- [130: How do you avoid data waterfalls across regions?](#130-how-do-you-avoid-data-waterfalls-across-regions)
- [131: What should never run inside a loader?](#131-what-should-never-run-inside-a-loader)
- [132: How do you make an action idempotent?](#132-how-do-you-make-an-action-idempotent)
- [133: How do you roll back an optimistic update on failure?](#133-how-do-you-roll-back-an-optimistic-update-on-failure)
- [134: What are the limits of fetchers for large uploads?](#134-what-are-the-limits-of-fetchers-for-large-uploads)
- [135: When do you need a custom entry.server.tsx?](#135-when-do-you-need-a-custom-entryservertsx)
- [136: How do you run framework mode on a custom Express server?](#136-how-do-you-run-framework-mode-on-a-custom-express-server)
- [137: How do you handle a slow third party API inside a page?](#137-how-do-you-handle-a-slow-third-party-api-inside-a-page)
- [138: How do you support multiple locales?](#138-how-do-you-support-multiple-locales)
- [139: How do you add feature flags?](#139-how-do-you-add-feature-flags)
- [140: How do you share route components across a monorepo?](#140-how-do-you-share-route-components-across-a-monorepo)
- [141: How do you decide between a resource route and a server action for an API?](#141-how-do-you-decide-between-a-resource-route-and-a-server-action-for-an-api)
- [142: How do you verify webhook signatures in an action?](#142-how-do-you-verify-webhook-signatures-in-an-action)
- [143: How do you handle offline use?](#143-how-do-you-handle-offline-use)
- [144: Do loaders run on every navigation?](#144-do-loaders-run-on-every-navigation)
- [145: How do you choose between SSR, SPA and prerender for a site with a blog and an account area?](#145-how-do-you-choose-between-ssr-spa-and-prerender-for-a-site-with-a-blog-and-an-account-area)
- [146: How do you debug a hydration error in production?](#146-how-do-you-debug-a-hydration-error-in-production)
- [147: How does React Router handle a user who submits a form twice?](#147-how-does-react-router-handle-a-user-who-submits-a-form-twice)
- [148: How do you test that a redirect happens after login?](#148-how-do-you-test-that-a-redirect-happens-after-login)
- [149: How do you keep a large app's route table maintainable?](#149-how-do-you-keep-a-large-apps-route-table-maintainable)
- [150: What should a senior developer know before choosing Remix or React Router v7 for a new project?](#150-what-should-a-senior-developer-know-before-choosing-remix-or-react-router-v7-for-a-new-project)

---

# Easy Questions (1-50)

## 1: What is Remix and where does it fit now?

Remix is a React framework for full stack web apps that leans on web standards like `Request`, `Response`, `FormData` and HTTP caching. In 2024 the Remix team merged Remix 2 into React Router v7 and pointed existing Remix users to React Router v7 as their continuation. So today you will mostly meet Remix as a name and as a history of the framework mode that now lives in React Router.

## 2: What is framework mode in React Router v7?

Framework mode is the full stack setup of React Router v7. It adds a Vite plugin, a build step, server rendering, route modules with loaders and actions, and a file or config based route table. You opt into it by creating a project with the framework template instead of installing only the router package.

## 3: What are the three modes of React Router v7?

Declarative mode uses `BrowserRouter` with `Routes` and `Route` in your components. Data mode uses `createBrowserRouter` with `RouterProvider` and adds loaders and actions. Framework mode builds on data mode and adds Vite-based tooling, server rendering and conventions for route modules.

## 4: How do you create a new framework mode project?

The official starter is created with the `create-react-router` package.

```bash
npx create-react-router@latest my-app
cd my-app
npm install
npm run dev
```

## 5: Which files does a new framework mode project contain?

A typical project has `react-router.config.ts` for framework settings, `vite.config.ts` for the Vite plugin, `app/root.tsx` for the root layout, `app/routes.ts` for the route table, and `app/routes/` for the route modules. Your server and client entry files are optional and only needed when you want to customize them.

## 6: What does react-router.config.ts do?

It exports the framework settings, such as whether server rendering is on, which routes to prerender, and where the app code lives. The file uses a typed default export.

```ts
// react-router.config.ts
import type { Config } from "@react-router/dev/config";

export default {
  ssr: true,
} satisfies Config;
```

## 7: What is the reactRouter Vite plugin?

The `reactRouter()` plugin from `@react-router/dev/vite` goes into `vite.config.ts`. It reads the route table, builds the client and server bundles, and sets up the dev server. Without it, the framework features do not run.

```ts
// vite.config.ts
import { reactRouter } from "@react-router/dev/vite";
import { defineConfig } from "vite";
import tsconfigPaths from "vite-tsconfig-paths";

export default defineConfig({
  plugins: [reactRouter(), tsconfigPaths()],
});
```

## 8: What is app/root.tsx?

It is the root route. It renders the HTML document shell, so it has the `html`, `head` and `body` tags, plus the `Links`, `Meta`, `Scripts` and `ScrollRestoration` components and an `Outlet` where child routes render. Every page in the app renders inside it.

## 9: What is app/routes.ts for?

It is the config based route table. It exports an array built with helpers from `@react-router/dev/routes`, such as `index`, `route`, `layout` and `prefix`, so you can map URLs to route module files explicitly.

```ts
// app/routes.ts
import type { RouteConfig } from "@react-router/dev/routes";
import { index, layout, route } from "@react-router/dev/routes";

export default [
  index("routes/home.tsx"),
  route("about", "routes/about.tsx"),
  layout("routes/dashboard-layout.tsx", [
    route("settings", "routes/settings.tsx"),
  ]),
] satisfies RouteConfig;
```

## 10: What is file based routing in framework mode?

Instead of listing routes by hand, you can use `flatRoutes()` from `@react-router/fs-routes`. It turns files in `app/routes/` into URLs using naming rules, such as `products.$productId.tsx` for `/products/:productId`. Both styles can be mixed, and config based routes are often easier to read in large apps.

## 11: What is a route module?

A route module is a file that exports the pieces of one route. The default export is the React component. Optional exports include `loader`, `action`, `meta`, `links`, `headers`, `handle`, `ErrorBoundary`, `HydrateFallback`, `clientLoader` and `clientAction`.

## 12: What is a loader?

A loader is a function that fetches data for a route before it renders. It runs on the server for document requests and on the server for client navigations that need fresh data, and the result is passed to the component. It receives `request`, `params`, `context` and `url`.

```tsx
// app/routes/products.$productId.tsx
import type { Route } from "./+types/products.$productId";

export async function loader({ params }: Route.LoaderArgs) {
  const product = await getProduct(params.productId);
  if (!product) {
    throw new Response("Not found", { status: 404 });
  }
  return { product };
}
```

## 13: What is an action?

An action handles data writes. It runs when a form or submit call sends a request with a method other than GET, such as POST, PUT, PATCH or DELETE. After it finishes, React Router revalidates the loaders on the page so the UI shows fresh data.

```tsx
// app/routes/todos.tsx
import { redirect } from "react-router";
import type { Route } from "./+types/todos";

export async function action({ request }: Route.ActionArgs) {
  const formData = await request.formData();
  await createTodo(String(formData.get("title")));
  return redirect("/todos");
}
```

## 14: How does a component read loader data?

Call `useLoaderData` and type it with `typeof loader` so the result is typed. In the newer style, you can also use the `loaderData` prop that React Router passes to the component.

```tsx
import { useLoaderData } from "react-router";
import type { Route } from "./+types/products.$productId";

export default function Product({ loaderData }: Route.ComponentProps) {
  return <h1>{loaderData.product.name}</h1>;
}
```

## 15: What are generated route types and how do you create them?

React Router generates types for each route, such as `Route.LoaderArgs` and `Route.ComponentProps`, into a `+types` folder next to the route module. You create them with `react-router typegen`, and `react-router dev` and `react-router build` run it for you. The types are imported with `import type { Route } from "./+types/<file>"`.

## 16: What is the difference between loader and clientLoader?

A `loader` runs on the server and its result is serialized to the browser. A `clientLoader` runs in the browser, so it can read browser-only state such as `localStorage` or an in-memory cache. A route can have both, and the client loader can decide whether to call the server loader.

## 17: What is the Form component?

`Form` is a wrapper around the HTML `form` element that submits to the route action by default. It keeps working before JavaScript loads, because the browser submits a normal form, and once JavaScript runs it sends the request without a full page reload.

```tsx
import { Form } from "react-router";

export default function NewTodo() {
  return (
    <Form method="post">
      <input name="title" required />
      <button type="submit">Add</button>
    </Form>
  );
}
```

## 18: What does redirect do in a loader or action?

`redirect` from `react-router` returns a `Response` with a 302 status by default and a `Location` header. Return it or throw it from a loader or action to send the user to another URL. Use it after a successful write, so a page refresh does not submit the form again.

## 19: How do you return an HTTP status from a loader?

Use the `data` helper from `react-router` to return a value with a status code and headers. You can also throw a `Response` to stop rendering and show the nearest error boundary.

```tsx
import { data } from "react-router";

export async function loader({ params }: Route.LoaderArgs) {
  const post = await findPost(params.slug);
  if (!post) {
    throw data("Post not found", { status: 404 });
  }
  return data({ post }, { headers: { "Cache-Control": "public, max-age=60" } });
}
```

## 20: What is the ErrorBoundary export?

It is a route module export that renders when a loader, action or component in that route (or a child route) throws. Inside it, you call `useRouteError` to get the error, and `isRouteErrorResponse` to check whether the error is a thrown response with a status code.

## 21: What is HydrateFallback?

It is a route module export that renders while the app is hydrating on the first load when a `clientLoader` is in use, or everywhere in SPA mode. It is where you put a loading skeleton that matches the layout of the real page.

## 22: What is useNavigation?

`useNavigation` returns the state of the current navigation. Its `state` is `idle`, `loading` or `submitting`. You use it to show spinners and disable buttons while a page or form is pending.

```tsx
import { useNavigation } from "react-router";

export function SubmitButton() {
  const navigation = useNavigation();
  const busy = navigation.state === "submitting";
  return <button disabled={busy}>{busy ? "Saving..." : "Save"}</button>;
}
```

## 23: What is useFetcher?

`useFetcher` lets you call a loader or action without starting a page navigation. The URL in the browser does not change. You get `fetcher.state` and `fetcher.data`, and a `fetcher.Form` component for forms that should not navigate. It is useful for things like a like button or an inline save.

## 24: What is a resource route?

A resource route is a route module that has a `loader` or `action` but no default export. It returns a non-HTML response, such as JSON, an image, a PDF or a sitemap. You use it for API-like endpoints inside the same app.

```ts
// app/routes/api.health.ts
export function loader() {
  return Response.json({ ok: true });
}
```

## 25: How do you read route params in a loader?

Loaders receive a `params` object that holds the dynamic segments of the URL. For a file named `products.$productId.tsx`, `params.productId` has the matching value. Params are strings, so convert them to numbers yourself if you need a number.

---

## 26: What is useActionData?

`useActionData` returns whatever the most recent action in the current route returned. It is the usual place to read validation errors after a failed form submit, because the action can return them with a 400 status instead of redirecting.

```tsx
import { data, useActionData } from "react-router";

export async function action({ request }: Route.ActionArgs) {
  const form = await request.formData();
  const email = String(form.get("email") ?? "");
  if (!email.includes("@")) {
    return data({ error: "Enter a valid email" }, { status: 400 });
  }
  await saveEmail(email);
  return { ok: true };
}

export default function Signup() {
  const actionData = useActionData<typeof action>();
  return <p>{actionData?.error}</p>;
}
```

## 27: What is the meta export?

The `meta` export returns an array of meta descriptors, such as `title` and `meta` tags, for the route. It is called with the route's loader data, so the title can depend on the data. In v7 the function receives `data` and `loaderData`. In v8, `data` is removed and you use `loaderData`.

```tsx
export function meta({ loaderData }: Route.MetaArgs) {
  return [{ title: `${loaderData.product.name} | Shop` }];
}
```

## 28: What is the links export?

The `links` export returns an array of link descriptors, such as stylesheets, preloads and icons, that React Router adds to the document head when the route is active. It lets a route bring its own CSS file without importing it in every page.

## 29: How do nested routes render in framework mode?

A parent route module renders its own layout and an `Outlet` where the child route appears. The URL segments match from the outside in, so a visit to `/dashboard/settings` runs the loaders for `dashboard` and `settings` in one request. Parent layouts stay mounted when only the child changes.

## 30: What is an index route in a file based setup?

An index route renders at the exact parent URL. In flat file routes you name it `_index.tsx` inside the parent's folder or next to it, and in config routes you use the `index` helper.

## 31: What is useRevalidator?

It gives you a `revalidate` function that reloads all the loaders on the current page without a navigation. Use it when data changes outside React Router, such as after a background job or an external webhook, and you want the page to show the new data.

## 32: What is useSubmit?

`useSubmit` returns a function that submits data to an action from code, such as an effect or a keyboard shortcut. You pass `FormData` or a plain object plus options such as `method` and `action`. The `Form` component is the declarative version of the same thing.

## 33: What does ScrollRestoration do?

It restores the scroll position when the user goes back or forward between pages, and it scrolls to the top on a new navigation. You place it once in `app/root.tsx`, next to the `Outlet`.

## 34: Why do root.tsx and Scripts matter?

`Links` injects the head links from route modules, `Meta` injects the meta descriptors, and `Scripts` injects the client JavaScript and the hydration data. If you forget `Scripts`, the page renders on the server but never becomes interactive. If you forget `Links`, route stylesheets never load.

## 35: How do you return headers from a route?

Export a `headers` function from the route module. React Router calls it when it sends the document and merges the returned headers into the response. It is the usual place for `Cache-Control` on pages that are safe to cache.

```tsx
export function headers() {
  return { "Cache-Control": "public, max-age=300" };
}
```

## 36: What is the handle export used for?

`handle` is a plain object you attach to a route, for example `{ breadcrumb: "Products" }`. Components higher in the tree read every matched route's handle with `useMatches`, which is the common way to build breadcrumbs without passing props down.

## 37: What is shouldRevalidate?

It is a route export that decides whether a loader runs again after a navigation or a submission. It receives the current and next URLs, the form action result and whether the default would run. Returning `false` keeps the loader's data from the previous load, which saves a request.

```tsx
export function shouldRevalidate({
  defaultShouldRevalidate,
  currentUrl,
  nextUrl,
}) {
  if (currentUrl.pathname === nextUrl.pathname) {
    return false;
  }
  return defaultShouldRevalidate;
}
```

## 38: What loaders run after a form submission?

By default, after an action succeeds, React Router revalidates all active loaders on the page. That keeps every component in sync with the server. You can narrow this with `shouldRevalidate` when a loader does not depend on the changed data.

## 39: Why redirect after a successful POST?

This is the Post/Redirect/Get pattern. If the action returns a page directly, a browser refresh resubmits the form. Redirecting after the write sends the browser to a new GET request, so a refresh only reloads the page.

## 40: What replaced the json helper from Remix v2?

In React Router v7 you can return a plain object from a loader, and React Router serializes it. When you need a status code or headers, use the `data` helper instead. The older `json` helper from Remix v2 is not needed in new code.

## 41: What replaced defer?

`defer` was removed in favor of returning promises directly. Put the promises inside the returned object and render them with the `Await` component inside a `Suspense` boundary. React Router streams the resolved values as they finish.

## 42: What is the Await component?

`Await` renders a value that comes from a promise returned by a loader. It takes `resolve` and renders children when the promise settles, and it takes `errorElement` to handle a rejected promise. It works with `Suspense` to show a fallback while waiting.

```tsx
import { Await, useLoaderData } from "react-router";
import { Suspense } from "react";

export async function loader() {
  return { reviews: getReviews() };
}

export default function Reviews() {
  const { reviews } = useLoaderData<typeof loader>();
  return (
    <Suspense fallback={<p>Loading reviews...</p>}>
      <Await resolve={reviews}>
        {(list) => (
          <ul>
            {list.map((r) => (
              <li key={r.id}>{r.text}</li>
            ))}
          </ul>
        )}
      </Await>
    </Suspense>
  );
}
```

## 43: How do cookie sessions work in framework mode?

You create a session storage with `createCookieSessionStorage` from `react-router`. In a loader you read the cookie with `getSession`, and in an action you write it and send `commitSession` in a `Set-Cookie` header. The session data stays on the server side in the cookie payload, so you should sign or encrypt it with a secret.

## 44: What does the .server suffix do?

A file or module named with `.server.ts` or `.server.tsx` cannot be imported by client code. The build fails if a component imports it, which protects database clients and secrets from reaching the browser. Loaders and actions can import these modules freely.

## 45: How do you start the production server?

After `react-router build`, you run the output with `react-router-serve`, which is a small Node server that serves the built files.

```json
{
  "scripts": {
    "build": "react-router build",
    "start": "react-router-serve ./build/server/index.js"
  }
}
```

## 46: What does ssr false do?

Setting `ssr: false` in `react-router.config.ts` turns the app into an SPA. The build outputs static client files and no server render happens. Loaders still run on the client, and you need a `HydrateFallback` to show while the first render happens.

## 47: What does prerender do?

The `prerender` option lists routes to render to static HTML at build time. You can pass an array of paths, `true` to render all static routes, or a function that returns the paths. The output is plain files you can host on any static host.

```ts
// react-router.config.ts
export default {
  prerender: ["/", "/about", "/pricing"],
} satisfies Config;
```

## 48: What is the prefetch prop on Link?

`Link` with `prefetch="intent"` starts loading a route's data and modules when the user hovers or focuses the link. With `prefetch="viewport"` it prefetches when the link enters the screen, and `prefetch="render"` does it as soon as the link renders. Prefetching makes the next navigation feel instant.

## 49: What is the difference between useLoaderData and useRouteLoaderData?

`useLoaderData` returns the data of the route that renders the hook. `useRouteLoaderData(routeId)` returns the data of any matched route by its ID. Use the second one in a shared component, such as a header that shows the current user from the root loader.

## 50: How do you read search params in a loader?

Loaders receive the request, so you build a `URL` from `request.url` and read `searchParams`. The loader then queries with those values, and the page reloads its data when the query string changes.

```ts
export async function loader({ request }: Route.LoaderArgs) {
  const url = new URL(request.url);
  const page = Number(url.searchParams.get("page") ?? "1");
  return { page, items: await listItems(page) };
}
```

---

# Moderate Questions (51-100)

## 51: How do you move a Remix v2 app's imports to React Router v7?

Most imports that came from `@remix-run/react` now come from `react-router`, and server helpers from `@remix-run/node` come from `react-router` or the matching `@react-router/node` package. The migration is mostly a search and replace, plus updating the Vite plugin to `reactRouter()` from `@react-router/dev/vite`. Check each package name against the official upgrade guide before you change them.

## 52: How do you convert remix.config.js to React Router config?

The Remix config file is replaced by `react-router.config.ts`, which uses the `Config` type. Settings such as `ssr`, `prerender` and `appDirectory` carry over with the same meaning. Route definitions move to `app/routes.ts` or stay file based with `flatRoutes()`.

## 53: What are the future flags in Remix v2 and what happened to them?

Remix v2 let you opt into `v3_*` and `v7_*` flags one at a time. React Router v7 made most of those behaviors the default, so the flags are no longer needed in migrated apps. Remove them after you check that the app works with the new defaults.

## 54: How do you get the current user in every route?

Load the user in the root route's loader, then read it in child routes with `useRouteLoaderData("root")`. Every child route that needs the user gets it without another request, and the root loader can redirect anonymous users if the whole app is private.

```tsx
// app/root.tsx
import { useRouteLoaderData } from "react-router";

export async function loader({ request }: Route.LoaderArgs) {
  return { user: await getUserFromRequest(request) };
}

export function useCurrentUser() {
  return useRouteLoaderData<typeof loader>("root")?.user ?? null;
}
```

## 55: How do you protect a group of routes?

Put the routes under a layout route and call a guard in that layout's loader. If the session has no user, the loader returns a `redirect` to the login page. Child routes never run until the guard passes, because loaders on the same page run in the matched tree.

```tsx
// app/routes/_auth.tsx (layout route)
import { redirect } from "react-router";

export async function loader({ request }: Route.LoaderArgs) {
  const user = await requireSessionUser(request);
  if (!user) {
    throw redirect("/login");
  }
  return { user };
}
```

## 56: How do you handle a login with a session cookie?

In the login action, check the credentials, call `getSession`, set the user ID with `session.set`, and return a redirect with `commitSession` in the `Set-Cookie` header. On logout, call `destroySession` and redirect. Keep the cookie `httpOnly` and `secure` in production.

## 57: How does middleware work in React Router v7?

Route middleware runs before the loaders and actions of a route, in order from the root down to the leaf. In v7 it is behind the `v8_middleware` future flag in the config. In React Router v8 it is always on, so new code should write it the same way and rely on the default.

## 58: How do you pass server data like a database client into loaders?

Create the client in a server only module and pass it through the request context. In v7 that is the `context` argument, which you fill in with the `getLoadContext` function in the custom server entry. The loader then reads `context` and gets the same client for each request.

## 59: How do you validate form input in an action?

Read the values from `request.formData()`, parse them with a schema library such as Zod, and return a `data` response with a 400 status and the field errors when parsing fails. The UI then reads those errors with `useActionData`. Never trust client validation alone, because a user can send any form data.

```tsx
import { data, redirect } from "react-router";
import { z } from "zod";

const Schema = z.object({ email: z.string().email() });

export async function action({ request }: Route.ActionArgs) {
  const parsed = Schema.safeParse(Object.fromEntries(await request.formData()));
  if (!parsed.success) {
    return data({ errors: parsed.error.flatten() }, { status: 400 });
  }
  await subscribe(parsed.data.email);
  return redirect("/thanks");
}
```

## 60: How do you handle file uploads?

Use a `Form` with `method="post"` and `encType="multipart/form-data"`. In the action, `await request.formData()` returns the file as a `File` object. Check the size and type before you store it, and stream large files to object storage instead of holding them in memory.

## 61: How do you build an optimistic UI with fetchers?

Read `fetcher.formData` while the fetcher is submitting, and show the new value right away. When the action finishes, the loader revalidates and the real value replaces the optimistic one. If the action fails, the UI goes back to the server value, so the user sees the correct data after the error.

```tsx
import { useFetcher } from "react-router";

export function LikeButton({ liked }: { liked: boolean }) {
  const fetcher = useFetcher();
  const current = fetcher.formData
    ? fetcher.formData.get("liked") === "true"
    : liked;
  return (
    <fetcher.Form method="post">
      <input type="hidden" name="liked" value={String(!current)} />
      <button>{current ? "Unlike" : "Like"}</button>
    </fetcher.Form>
  );
}
```

## 62: How do you show a global loading bar?

Read `useNavigation` in the root component. When `state` is `loading`, show the bar. Navigations and form submissions both update this value, so one indicator covers the whole app.

## 63: How do multiple submit buttons on one form work?

Give each button a `name` and `value`. The browser sends only the button that was pressed, so the action reads `formData.get("intent")` and branches. This avoids two forms when a form has actions such as Save and Delete.

```tsx
<Form method="post">
  <button name="intent" value="save">
    Save
  </button>
  <button name="intent" value="delete">
    Delete
  </button>
</Form>
```

## 64: What is the difference between a navigation and a fetcher submit?

A navigation updates the URL, shows the new route, and runs the loaders for that route. A fetcher submit runs the action without changing the URL, and the loaders revalidate in place. Use a fetcher for actions that belong to the current page, such as toggling a setting, and a navigation for actions that move the user.

## 65: How do you stop the user from leaving a page with unsaved changes?

Use `useBlocker` with a condition such as "the form is dirty". When the blocker is active, React Router pauses the navigation, and you show a confirm dialog. Call `blocker.proceed()` or `blocker.reset()` based on the answer.

## 66: How do you get a 404 for unknown URLs?

Add a catch all route file named `$.tsx`, which matches any path that no other route handles. Its loader throws a 404 response, and the nearest `ErrorBoundary` renders a not found page with the right HTTP status.

```tsx
// app/routes/$.tsx
export function loader() {
  throw new Response("Not Found", { status: 404 });
}
```

## 67: How do errors bubble in nested routes?

When a loader, action or component throws, React Router renders the nearest `ErrorBoundary` up the route tree. If the child route has no boundary, its parent's boundary shows the error, and the root boundary is the last stop. Put boundaries at the layout level so the sidebar and header stay visible during an error.

## 68: What is the difference between a thrown error and a returned error?

A thrown error stops the route and renders an error boundary, and it sets the HTTP status to 500 unless you throw a response. A returned value, such as a validation error from an action, does not stop rendering, and the component reads it through hooks like `useActionData`. Use thrown errors for failures the page cannot recover from.

## 69: How do you cache a page at the CDN?

Set `Cache-Control` in the `headers` export or on a loader's `data` response, with `public`, `max-age` and `s-maxage`. Use `stale-while-revalidate` to let the CDN serve a stale copy while it refreshes. Never mark pages that show user data as public.

## 70: When would you prerender a route?

Prerender pages whose content is the same for every visitor, such as the marketing pages, docs or a pricing page. The build renders them once and the server serves static HTML, which is fast and cheap. Keep dynamic routes on the server or in SPA mode.

## 71: When would you use SPA mode instead of SSR?

Use SPA mode for an internal dashboard or any app where search engines and first paint do not matter much. The build outputs static files, so you can host it anywhere, but the first screen waits for JavaScript. Set `ssr: false` and add a `HydrateFallback` for the first render.

## 72: How do you deploy a framework mode app?

For a Node server, deploy the output of `react-router build` and start it with `react-router-serve`, or use an Express adapter. For serverless or edge platforms, use the preset package for that platform, which adapts the request handler. For a fully static build, host the client output on any static host.

## 73: How do environment variables work in loaders and components?

Loaders and actions run on the server, so they read `process.env` and private secrets directly. Client code only sees variables that Vite exposes, which use the `VITE_` prefix and are read with `import.meta.env`. Never put a secret into a `VITE_` variable, because Vite inlines it into the client bundle.

## 74: How do you run type checks for a React Router app?

Run `react-router typegen` before `tsc`, because the route types are generated files. A common script is `"typecheck": "react-router typegen && tsc"`. Without this step, imports from `./+types/...` fail in the editor and in CI.

## 75: How do you unit test a loader or action?

Loaders and actions are plain functions, so you can call them with a `Request`, a `params` object and a `context` object. Assert on the returned value or on the thrown `Response`. This is faster than starting a browser, and you can add route level tests with `createRoutesStub` from `react-router` for the component side.

```ts
import { loader } from "./products.$productId";

it("throws a 404 for a missing product", async () => {
  const request = new Request("http://localhost/products/missing");
  const error = await loader({
    request,
    params: { productId: "missing" },
    context: {},
  } as any).catch((e: unknown) => e);
  expect(error).toBeInstanceOf(Response);
  expect((error as Response).status).toBe(404);
});
```

---

## 76: How do you add security headers to every page?

Set them in the root route's `headers` export, or in the server entry that wraps the request handler. Headers such as `Content-Security-Policy`, `X-Content-Type-Options` and `Strict-Transport-Security` belong on every document response. Route level `headers` exports can add or change headers for one page.

## 77: How do you return JSON from a resource route?

Return `Response.json` from the loader or action. Use the `status` option for errors, and do not add a default export, so the route returns only the response body. Clients can then call the URL with `fetch` like any other API.

```ts
// app/routes/api.products.ts
import { data } from "react-router";

export async function loader() {
  const products = await listProducts();
  return data(
    { products },
    { headers: { "Cache-Control": "private, max-age=30" } },
  );
}
```

## 78: What happens when a POST reaches a route without an action?

React Router returns a 405 Method Not Allowed response. This is expected for pages that only render content. If you see a 405 unexpectedly, check that the form's `action` path points to the route that has the action export.

## 79: How do you read search params from a page that is paginated?

Put the page number in the URL with `?page=2`, read it in the loader from `request.url`, and render Previous and Next `Link` components that build the new query string. Because the page number is in the URL, the back button and shared links work without extra code.

## 80: How do you build breadcrumbs from route handles?

Give each route a `handle` with a breadcrumb value. In the layout, call `useMatches` and filter the matches that have a breadcrumb. Each match has its own pathname and the handle data, so the list stays in sync with the current route.

```tsx
import { useMatches, Link } from "react-router";

export function Breadcrumbs() {
  const matches = useMatches();
  return (
    <nav>
      {matches
        .filter((m) => (m.handle as { crumb?: string })?.crumb)
        .map((m) => (
          <Link key={m.id} to={m.pathname}>
            {(m.handle as { crumb: string }).crumb}
          </Link>
        ))}
    </nav>
  );
}
```

## 81: What does the viewTransition prop do?

Passing `viewTransition` to `Link` or `Form` tells React Router to wrap the navigation in the browser View Transitions API. The browser animates between the old and new page. Browsers without support just navigate without the animation.

## 82: How do you cache data in the browser with clientLoader?

Keep a `Map` in a module, and let the `clientLoader` return the cached value when it is fresh, or call `serverLoader()` to fetch a new one. `serverLoader` is passed to the client loader's arguments. Clear or update the cache inside the `clientAction`, so the next read is not stale.

## 83: What is clientAction?

`clientAction` runs in the browser for a write instead of the server action. You can call `serverAction()` inside it to still run the server action, or skip the server call for a purely client write, such as a value stored in `localStorage`.

## 84: What does clientLoader.hydrate do?

Set `clientLoader.hydrate = true` to run the client loader during the first page load. Without it, React Router uses the server data from the initial HTML and runs the client loader only after hydration. Use it when the client loader must run before the first render, such as reading a theme from `localStorage`.

## 85: How do you revalidate one fetcher without a navigation?

Use the fetcher's `load` method to call a route's loader by URL, and read `fetcher.data`. Loading in a fetcher does not change the browser URL, so it fits sidebars, previews and tooltips that need data from another route.

## 86: How do you run multiple fetchers at once?

Each `useFetcher` call has its own state, so several fetchers can run in parallel without blocking each other. `useFetchers` returns all active fetchers, which you can use to show a combined pending state or to list in-flight saves.

## 87: How do you force a full page reload for a form?

Set `reloadDocument` on `Form` or `Link`. The browser then uses normal browser navigation and sends a full document request instead of the client router. This is useful for a logout that must clear all client state or for a link to a non-React page.

## 88: What is the race condition with navigations?

If the user clicks two links quickly, two loaders can run and finish in a different order. React Router cancels the earlier navigation, so the last click wins and the UI shows the correct page. Your own effects and fetch calls outside loaders must handle their own cancellation with `AbortController`.

## 89: How do you read the pending form data in a component?

Use `useNavigation().formData` while a submission is in progress. The value is the `FormData` that was sent, so you can show a preview of the saved values. Once the action finishes, the value goes away and the loader data shows the saved result.

## 90: How do you handle a webhook in a framework mode app?

Create a resource route with an action, and read the raw body with `request.text()` so the signature check uses the exact bytes that were sent. Verify the signature before you parse the JSON, and return a 2xx status quickly. Do the slow work in a background queue, not in the request.

## 91: How do you set CORS headers for a resource route API?

Return the `Access-Control-Allow-Origin` and related headers from the route, and handle `OPTIONS` with an action or a loader that returns a 204 response. Keep the allowed origins in a list, and do not return `*` when the endpoint uses cookies.

## 92: How do you protect a POST route from CSRF?

Use `SameSite=Lax` or `Strict` on the session cookie, which blocks most cross-site form posts. For sensitive actions, also check the `Origin` header against your own domain, or use a token stored in the session and sent in a hidden form field. Never accept state changes on GET requests.

## 93: What is the difference between a loader error and a 500 page?

A loader error that is not a response, such as a database exception, becomes a 500 error in the nearest boundary. The server logs the error, and the browser sees a generic message, so you should never show the raw error text to users. Throw a response with a specific status when you know the cause, such as a 403.

## 94: How do you log errors from the server?

Export a `handleError` function from `entry.server.tsx`. React Router calls it for each error that happens during a request, including errors that a boundary catches. It is the place to send errors to a logging service with the request URL attached.

## 95: How do you show a message after a redirect?

Use a flash style session value. In the action, store the message in the session, redirect, and in the next loader read the message and clear it with `commitSession`. The message shows once and does not stay on later visits.

## 96: How do you handle timezones in loaders?

Store timestamps in UTC on the server and send ISO strings to the client. Format dates in the component with the user's locale, or in a `clientLoader` that knows the timezone. Do not format dates in the loader, because the server's timezone may differ from the user's.

## 97: How do you share a layout between two sets of routes?

Create a layout route with `layout()` in `app/routes.ts` and nest both sets of routes under it. The layout's loader and component run for all children, so the shared navigation and auth check live in one file.

## 98: Can you use React Query or SWR with framework mode?

Yes, but it is usually not needed for data that loaders already provide. If you add a client cache, keep loader data as the first source and use the cache for data the server does not own, such as polling results. Mixing two sources of truth for the same data causes stale screens.

## 99: How do you handle a long running action?

Return quickly after you queue the job, and show the status with polling from a fetcher or with `useRevalidator` on a timer. The action should not wait for a 60 second job, because the browser will time out and the user will see an error even if the job succeeded.

## 100: How do you decide between loader data and client state?

Put anything that the server owns or that must survive a refresh into loader data. Keep UI state such as open menus, input focus and temporary filters in React state. If a value is shared across pages and comes from the server, the root loader is the right place to load it.

---

# Advanced Questions (101-150)

## 101: Walk through what happens on a first page load with SSR.

The server matches the URL to the route tree, runs the middleware, and calls every matched loader in parallel. It renders the React tree to a stream, with the loader data embedded in the HTML. The browser shows the HTML straight away, then downloads the client bundle and hydrates the page without refetching the data.

## 102: What is a .data request?

On a client navigation, the router does not ask the server for HTML. It requests the URL with a `.data` suffix, and the server returns the loader results as a serialized payload. That payload is what the client uses to render the next page, so the server does not render a full document on each click.

## 103: What is a document request versus a data request?

A document request is a full browser request for HTML, for example a first visit or a reload. A data request is the router's fetch for loader data during a client navigation, or for an action result. Your code can tell them apart by checking the `.data` suffix on the URL, but in v8 the `url` argument is the normalized form and should be used instead.

## 104: How does single fetch reduce requests?

Single fetch combines all the loaders for a navigation into one data request. Without it, each matched route would need its own request, which causes a waterfall. The server runs the loaders in parallel and returns one payload, so a deep page with three layouts still makes a single trip.

## 105: What causes a loader waterfall, and how do you prevent it?

A waterfall happens when one loader waits for another, for example when a child route reads data that a parent loader has not finished. React Router runs sibling and parent loaders in parallel, so the usual cause is code inside one loader that awaits several sequential calls. Use `Promise.all` for independent fetches and move slow, non-critical data into a returned promise.

```ts
export async function loader({ params }: Route.LoaderArgs) {
  const [product, reviews] = await Promise.all([
    getProduct(params.productId),
    getReviews(params.productId),
  ]);
  return { product, reviews };
}
```

## 106: What causes hydration mismatches in framework mode?

A mismatch happens when the server HTML differs from what the client renders on its first pass. Common causes are `Date.now()`, `Math.random()`, reading `window` during render, and a `clientLoader` that returns different data than the server loader. Move those reads into an effect or use `clientLoader.hydrate` so the first client render matches the server.

## 107: What are the trade-offs of streaming with promises?

Streaming shows the page shell and fast data early, so the user sees something quicker. The cost is that the HTTP response finishes later, and some crawlers and proxies handle streamed HTML less well. Stream only the slow, non-critical parts, and await the data that the page cannot render without.

## 108: How does middleware order work?

Middleware runs from the root route down to the leaf route before the loaders, and each middleware can run code after the rest of the chain finishes. A middleware that throws or returns a response stops the chain. Put cross-cutting work like logging, auth and request IDs in middleware, and keep route loaders focused on data.

## 109: How do you type values passed through the request context?

In v8 the context is a `RouterContextProvider`, and you create typed keys with `createContext`. The server sets a value in middleware, and a loader reads it with `context.get`. This replaces the untyped object that older versions passed to `getLoadContext`.

## 110: How do you return a 500 page for a crash during SSR?

If rendering fails before any HTML is sent, React Router renders the nearest error boundary with a 500 status. If the failure happens after the stream has started, the status cannot change, so the boundary renders in the page body. Keep the root `ErrorBoundary` simple, because if it throws, React Router shows a plain fallback.

## 111: How do you show per route pending UI without a global spinner?

Read `useNavigation` and check `location` or `formAction` against the link you are rendering. This lets each list item show its own pending state while the rest of the page stays interactive. A global spinner is simpler but blocks the whole view.

## 112: What is the cost of revalidation and how do you reduce it?

Every action revalidates every active loader by default, which costs one data request and a database round trip per loader. Use `shouldRevalidate` to skip loaders whose data did not change, and move slow data into fetchers so a small write does not reload the whole page.

## 113: How do you cache loader data at the edge?

Set `Cache-Control` with `s-maxage` for the shared cache and `stale-while-revalidate` for background refresh. Be careful with `.data` requests, because a cache key that ignores the request type can serve HTML where JSON is expected. Vary on the headers that change the response, such as `Cookie` when the page depends on the session.

## 114: How do you prevent XSS in framework mode?

React escapes text by default, so the usual risk is `dangerouslySetInnerHTML`. Sanitize any HTML from users with a library such as DOMPurify before rendering it, and do not put user data into a `<script>` block without escaping. Validate URLs in `Link` or `redirect` targets, because a `javascript:` URL in a redirect is a common mistake.

## 115: How do you keep secrets out of loader data?

Loader return values are serialized into the HTML and the data requests, so every field you return reaches the browser. Return only what the component needs, and keep tokens, internal IDs and admin flags on the server. Put database and API clients in `.server` modules so they cannot be imported by the client.

## 116: How does route code splitting work?

React Router splits each route module into its own chunk, so the browser downloads only the code for the matched routes. Shared dependencies go into common chunks. You can control the split with the `splitRouteModules` option, and in v8 it is on by default.

## 117: How do you reduce client bundle size in a route?

Keep server only code in `.server` files, which the bundler removes from the client build. Move heavy UI libraries into the route that uses them and load them with `React.lazy` where that helps. Check the route's chunk with the build output after each change.

## 118: How do you scale SSR for high traffic?

Cache the shared pages at the CDN, prerender the static ones, and keep loaders fast by caching database reads. Run the server as stateless nodes so any node can serve any request, and keep session state in a shared store or in the signed cookie. Monitor the time to first byte and the loader durations, not only the CPU.

## 119: When is prerendering better than SSR?

Prerendering wins when the page is the same for all users and changes rarely, because the build does the work once and the CDN serves the file. SSR wins when the page depends on the user, the request or fresh data. A mixed approach is common, with prerendered marketing pages and SSR for the account area.

## 120: What changed in Remix v2 loader behavior that people miss?

Remix v2 apps often rely on the normalized URL, while React Router v8 passes the raw request to loaders and actions. Code that reads `request.url` and expects a `.data` suffix to be removed must switch to the `url` argument. Check every loader that branches on the path during the upgrade.

## 121: What are the main breaking changes in React Router v8?

Packages changed: `react-router-dom` is removed, so `RouterProvider` and `HydratedRouter` come from `react-router/dom`. The `meta` data field is replaced by `loaderData`, and `hasErrorBoundary` is removed because the router infers it. The packages are ESM only, the minimum Node version is 22.22, and Vite 7 or later is required.

## 122: What is the Await unstable_promise option in v8?

In React Router 8.5 the `Await` component can take an `unstable_promise` prop that is based on React's `use()` API. It is opt-in and marked unstable, so use it only for experiments. Production code should keep the stable `resolve` prop with `Suspense` until the API is final.

## 123: What is the status of React Server Components in React Router?

RSC support in framework mode has been shipped behind `unstable_` flags and Vite plugin options. The API can change between releases, and some setups need extra config. Treat it as preview work, and do not build a production app around it without reading the release notes for each version.

## 124: How do you test a route component with its loader data?

Use `createRoutesStub` from `react-router`, which renders your route with a fake loader and action. You pass the route path, the component and the loader data, then render it with Testing Library. This tests the component with the router's data flow, without starting the real server.

```tsx
import { createRoutesStub } from "react-router";
import { render, screen } from "@testing-library/react";
import Product from "./products.$productId";

it("shows the product name", async () => {
  const Stub = createRoutesStub([
    {
      path: "/products/:productId",
      Component: Product,
      loader: () => ({ product: { name: "Lamp" } }),
    },
  ]);
  render(<Stub initialEntries={["/products/1"]} />);
  expect(await screen.findByText("Lamp")).toBeInTheDocument();
});
```

## 125: How do you debug a slow page?

Open the network panel and look at the `.data` requests and the server timing for each loader. Log the duration of each loader on the server with a wrapper around `Promise.all`. A slow page usually has one slow loader, a waterfall, or too many revalidations, and the timing shows which one.

---

## 126: What is the current status of Remix 3?

Remix 3 is a ground-up rebuild that is in beta. The team ships beta releases on the `next` tag, and the early preview was reported in mid 2026. It drops the React runtime and uses its own forked, Preact-style rendering with an imperative state model. It is a separate framework, not the next version of React Router.

## 127: Is Remix 3 the successor to Remix 2?

Not in the upgrade sense. The Remix team pointed Remix 2 users to React Router v7 as their continuation, and Remix 3 is positioned as a fresh start with a different runtime. Moving a Remix 2 app to Remix 3 means rewriting the UI layer, so the migration is closer to a new project.

## 128: Should you start a new project on Remix 3 or React Router v7?

For a production app that must ship now, choose React Router v7, because it is stable, uses React, and has the ecosystem of React libraries. Remix 3 fits a team that wants to test the new runtime and accepts beta churn. Make the choice based on whether you need React components and libraries, because that is the biggest practical difference.

## 129: What is your plan to migrate a Remix 2 app to React Router v7?

Upgrade to the latest Remix 2 release first, so the deprecation warnings are clear. Move the packages and imports to `react-router`, replace `remix.config` with `react-router.config.ts`, and switch the Vite plugin. Remove the old future flags, fix the route module types with typegen, and run the test suite after each step.

## 130: How do you avoid data waterfalls across regions?

Put the loader's database near the server that renders the page, or read from a regional replica. If a page needs data from three services, call them in parallel with `Promise.all` and cache the stable ones. Run the server close to the users, but keep the data close to the server, because a cross-region call in every loader costs more than any gain from the edge.

## 131: What should never run inside a loader?

Do not put slow jobs, such as sending emails, generating PDFs or calling a rate limited API, inside a loader or action. Loaders run on every navigation that needs data, and actions run on every submit, so a repeat call can run the job again. Put that work on a queue, and let the action enqueue the job and return.

## 132: How do you make an action idempotent?

Give each form submission a unique key, such as a hidden field with a UUID, and store the key with the result. If the same key arrives again, return the stored result instead of writing again. This protects against double clicks and retries from flaky networks.

## 133: How do you roll back an optimistic update on failure?

When the action fails, the fetcher's data returns to the server value after the revalidation, so the UI shows the true state. For more control, store the previous value in the component and show an error message with the failure. Make sure the error is visible, because a silent rollback looks like a bug to the user.

## 134: What are the limits of fetchers for large uploads?

Fetchers do not report upload progress, and a single failure is hard to retry from the UI. For large files, upload directly to object storage with a signed URL from a resource route, then submit the form with the storage key. The action then only records the metadata.

## 135: When do you need a custom entry.server.tsx?

Customize it when you need to change how the HTML response is streamed, set headers on every document, add a request timeout, or handle server errors in one place. Keep the default unless you have one of these needs, because the default already handles streaming and status codes.

## 136: How do you run framework mode on a custom Express server?

Use the request handler from `@react-router/express` in an Express route. Express handles the middleware for sessions, logging and static assets, and React Router handles the page and data routes. Put the static file middleware before the React Router handler, so the built assets are served without going through the route table.

```ts
import express from "express";
import { createRequestHandler } from "@react-router/express";
import * as build from "./build/server/index.js";

const app = express();
app.use(express.static("build/client"));
app.all("*", createRequestHandler({ build }));
app.listen(3000);
```

## 137: How do you handle a slow third party API inside a page?

Put the call in a promise that the loader returns, and render it with `Await` and a fallback. Set a timeout with `AbortSignal.timeout` so a hung request does not block the page forever. Return the partial page with an error state if the API fails, instead of throwing the whole route.

## 138: How do you support multiple locales?

Detect the locale from the URL prefix, a cookie or the `Accept-Language` header in a middleware or the root loader. Pass the locale through `useRouteLoaderData` or the context, and load the translation files on the server. Keep the URL as the source of truth, so links and the back button keep the right language.

## 139: How do you add feature flags?

Read the flags in the root loader or middleware, and return only the flags the client needs. Components read them through the root loader data. Evaluate the flags on the server for each request, so a user does not see a flag flip while the page loads.

## 140: How do you share route components across a monorepo?

Export the route components from a shared package, and import them in each app's route modules. Keep the loaders in each app, because they depend on that app's database and auth. Shared UI works well, but shared loaders couple the apps to the same backend contract.

## 141: How do you decide between a resource route and a server action for an API?

Use a resource route when other clients, such as a mobile app or a third party, need a stable URL with a defined response. Use an action when the call is only for this app's forms and fetchers, because the action gets the form context for free. Public APIs need versioned URLs and documentation, which the action approach does not give you.

## 142: How do you verify webhook signatures in an action?

Read `request.text()` once, compute the HMAC with the shared secret and compare it using a constant time function, such as `crypto.timingSafeEqual`. Parse the JSON only after the check passes, and reject the request with a 401 if it fails. Keep a record of processed event IDs, because providers retry deliveries.

## 143: How do you handle offline use?

Route data is fetched from the server, so a true offline app needs a service worker and a local cache. React Router does not give you an offline data layer by itself. Cache the loader responses or use `clientLoader` with IndexedDB, and show a clear offline state when the server cannot be reached.

## 144: Do loaders run on every navigation?

No. React Router reruns a loader when its URL params or search params change, when an action ran, or when `useRevalidator` is called. It does not rerun on hash changes or on a focus event. If you need fresh data on focus, use a timer or a fetcher you control.

## 145: How do you choose between SSR, SPA and prerender for a site with a blog and an account area?

Prerender the blog and marketing pages for speed and cheap hosting, and use SSR for the account area, because it depends on the user. Set `prerender` for the public routes, and keep `ssr: true` for the rest. This is one app with different rendering per route, and the CDN cache rules separate the two.

## 146: How do you debug a hydration error in production?

Reproduce the page with the same request in development, because the error message in production is minified. Check for browser-only code in render, a random or time based value, and a `clientLoader` that returns different data. Add `suppressHydrationWarning` only to a text node that you know differs, not to a whole subtree.

## 147: How does React Router handle a user who submits a form twice?

Each submit is a separate request, and the second one runs the action again unless the app stops it. Disable the button while `useNavigation` reports `submitting`, and make the action idempotent for writes that must not repeat. The browser does not dedupe form posts for you.

## 148: How do you test that a redirect happens after login?

Use a request level test that calls the action with a `Request` containing valid credentials, then check the response status and the `Location` header. Assert that the `Set-Cookie` header contains the session, so you know the cookie was committed. Keep one browser test for the full flow, since unit tests miss the navigation step.

## 149: How do you keep a large app's route table maintainable?

Use `layout` routes to group sections, keep one feature per folder with its route modules, and generate the route table from a feature list if the app has many routes. Keep loaders small and move business logic into service modules that are easy to test. Review the route table in code review, because a missing layout route is an easy bug to miss.

## 150: What should a senior developer know before choosing Remix or React Router v7 for a new project?

React Router v7 framework mode is the production path for the Remix ideas, and it runs on React with a stable API and a large ecosystem. Remix 3 is a beta rewrite without React, so it suits experiments rather than deadlines. The senior answer weighs team skills, hosting, the React library needs and the risk of beta churn, and it notes that React Router v8 is the current major release, which changes packages and loader request handling.

---
