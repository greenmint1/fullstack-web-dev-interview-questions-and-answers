# Analog Interview Questions and Answers

_Last updated: December 9, 2026_

150 Analog interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced. Analog is the meta-framework for Angular built on Vite, with file-based routing, server loaders, API routes on a Nitro server, Markdown content and SSR or SSG output. The answers target the current Analog 2.x line on top of modern Angular (standalone components, signals, `inject()` and the built-in control flow). Where a feature is still changing, the answer says so and points you to the docs for your exact version.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Analog?](#1-what-is-analog)
- [2: How is Analog different from plain Angular?](#2-how-is-analog-different-from-plain-angular)
- [3: What does "meta-framework" mean in this context?](#3-what-does-meta-framework-mean-in-this-context)
- [4: Which build tool does Analog use?](#4-which-build-tool-does-analog-use)
- [5: How do I create a new Analog project?](#5-how-do-i-create-a-new-analog-project)
- [6: What is the main folder where pages live?](#6-what-is-the-main-folder-where-pages-live)
- [7: What file name makes a page a route?](#7-what-file-name-makes-a-page-a-route)
- [8: What does the index page look like?](#8-what-does-the-index-page-look-like)
- [9: How do you make a nested route?](#9-how-do-you-make-a-nested-route)
- [10: What is a dynamic route in Analog?](#10-what-is-a-dynamic-route-in-analog)
- [11: What is a route group?](#11-what-is-a-route-group)
- [12: What does the default export rule mean for pages?](#12-what-does-the-default-export-rule-mean-for-pages)
- [13: Are route components lazy loaded in Analog?](#13-are-route-components-lazy-loaded-in-analog)
- [14: How do you set the page title in Analog?](#14-how-do-you-set-the-page-title-in-analog)
- [15: What is a layout in file-based routing?](#15-what-is-a-layout-in-file-based-routing)
- [16: What is a pathless layout?](#16-what-is-a-pathless-layout)
- [17: What does a catch-all route look like?](#17-what-does-a-catch-all-route-look-like)
- [18: How do you read a route parameter in a page component?](#18-how-do-you-read-a-route-parameter-in-a-page-component)
- [19: What does provideFileRouter do?](#19-what-does-providefilerouter-do)
- [20: How do you turn on component input binding for route params?](#20-how-do-you-turn-on-component-input-binding-for-route-params)
- [21: What is the job of the Analog Vite plugin?](#21-what-is-the-job-of-the-analog-vite-plugin)
- [22: What is src/app used for in an Analog project?](#22-what-is-srcapp-used-for-in-an-analog-project)
- [23: What is src/server for?](#23-what-is-srcserver-for)
- [24: What is a server loader in Analog?](#24-what-is-a-server-loader-in-analog)
- [25: How does a page read data from its server loader?](#25-how-does-a-page-read-data-from-its-server-loader)
- [26: Why would you use a server loader instead of an HTTP call in the page?](#26-why-would-you-use-a-server-loader-instead-of-an-http-call-in-the-page)
- [27: What is the .page.ts file responsible for?](#27-what-is-the-pagets-file-responsible-for)
- [28: What is an API route in Analog?](#28-what-is-an-api-route-in-analog)
- [29: Where do API route files go?](#29-where-do-api-route-files-go)
- [30: What library powers the handlers in API routes?](#30-what-library-powers-the-handlers-in-api-routes)
- [31: How do you return JSON from an API route?](#31-how-do-you-return-json-from-an-api-route)
- [32: What is Nitro?](#32-what-is-nitro)
- [33: What is SSR in Analog?](#33-what-is-ssr-in-analog)
- [34: What is SSG in Analog?](#34-what-is-ssg-in-analog)
- [35: How do you pick which routes are prerendered?](#35-how-do-you-pick-which-routes-are-prerendered)
- [36: What is Markdown content in Analog?](#36-what-is-markdown-content-in-analog)
- [37: What is front matter?](#37-what-is-front-matter)
- [38: Which Analog helpers render Markdown?](#38-which-analog-helpers-render-markdown)
- [39: How do you add content routes to the router?](#39-how-do-you-add-content-routes-to-the-router)
- [40: What is a .analog file?](#40-what-is-a-analog-file)
- [41: Does Analog use TypeScript?](#41-does-analog-use-typescript)
- [42: What is the Angular version Analog targets?](#42-what-is-the-angular-version-analog-targets)
- [43: Do you need NgModules in an Analog app?](#43-do-you-need-ngmodules-in-an-analog-app)
- [44: What is the difference between a page and a component in Analog?](#44-what-is-the-difference-between-a-page-and-a-component-in-analog)
- [45: How do you run an Analog app in production?](#45-how-do-you-run-an-analog-app-in-production)
- [46: What does the dev server do in Analog?](#46-what-does-the-dev-server-do-in-analog)
- [47: Can you use Angular services in an Analog page?](#47-can-you-use-angular-services-in-an-analog-page)
- [48: Can you use Angular Material or other UI libraries with Analog?](#48-can-you-use-angular-material-or-other-ui-libraries-with-analog)
- [49: What is a route group used for?](#49-what-is-a-route-group-used-for)
- [50: How do you check which routes Analog built?](#50-how-do-you-check-which-routes-analog-built)

### Moderate Questions (51-100)

- [51: How do you protect a route so only logged-in users can open it?](#51-how-do-you-protect-a-route-so-only-logged-in-users-can-open-it)
- [52: What does a functional guard look like in Angular?](#52-what-does-a-functional-guard-look-like-in-angular)
- [53: How do you share data between a server loader and the page?](#53-how-do-you-share-data-between-a-server-loader-and-the-page)
- [54: How do you handle a missing record in a server loader?](#54-how-do-you-handle-a-missing-record-in-a-server-loader)
- [55: Can a server loader read request headers or cookies?](#55-can-a-server-loader-read-request-headers-or-cookies)
- [56: How do you refresh server loader data after a change?](#56-how-do-you-refresh-server-loader-data-after-a-change)
- [57: What is the best place for database code in an Analog app?](#57-what-is-the-best-place-for-database-code-in-an-analog-app)
- [58: How do you write a POST API route?](#58-how-do-you-write-a-post-api-route)
- [59: How do you call an API route from an Analog page?](#59-how-do-you-call-an-api-route-from-an-analog-page)
- [60: How do you handle the difference between server and browser code?](#60-how-do-you-handle-the-difference-between-server-and-browser-code)
- [61: What is hydration in an SSR Analog app?](#61-what-is-hydration-in-an-ssr-analog-app)
- [62: What causes hydration mismatches?](#62-what-causes-hydration-mismatches)
- [63: How do you make a page render only on the client?](#63-how-do-you-make-a-page-render-only-on-the-client)
- [64: What does @defer do in an Analog page?](#64-what-does-defer-do-in-an-analog-page)
- [65: How do you set up SSG for a list of product pages?](#65-how-do-you-set-up-ssg-for-a-list-of-product-pages)
- [66: What happens to a route that is not prerendered in an SSR app?](#66-what-happens-to-a-route-that-is-not-prerendered-in-an-ssr-app)
- [67: How do you add an RSS feed as a static file?](#67-how-do-you-add-an-rss-feed-as-a-static-file)
- [68: How do you set route metadata for SEO tags?](#68-how-do-you-set-route-metadata-for-seo-tags)
- [69: How do you use the Angular Title service in Analog?](#69-how-do-you-use-the-angular-title-service-in-analog)
- [70: How do you add a 404 page?](#70-how-do-you-add-a-404-page)
- [71: How do you handle errors from a server loader in the UI?](#71-how-do-you-handle-errors-from-a-server-loader-in-the-ui)
- [72: How do you add a global layout that shows on every page?](#72-how-do-you-add-a-global-layout-that-shows-on-every-page)
- [73: How do you organize shared components in an Analog app?](#73-how-do-you-organize-shared-components-in-an-analog-app)
- [74: How do you use a signal in an Analog page?](#74-how-do-you-use-a-signal-in-an-analog-page)
- [75: How do you use computed in an Analog page?](#75-how-do-you-use-computed-in-an-analog-page)
- [76: How do you combine a route param with a server loader?](#76-how-do-you-combine-a-route-param-with-a-server-loader)
- [77: How do you show a loading state for a page that loads data?](#77-how-do-you-show-a-loading-state-for-a-page-that-loads-data)
- [78: How do you handle forms that post to an API route?](#78-how-do-you-handle-forms-that-post-to-an-api-route)
- [79: Why should you validate input in the API route too?](#79-why-should-you-validate-input-in-the-api-route-too)
- [80: How do you return a 404 from an API route?](#80-how-do-you-return-a-404-from-an-api-route)
- [81: How do you add a cache for an API route?](#81-how-do-you-add-a-cache-for-an-api-route)
- [82: Is an API route cached by default?](#82-is-an-api-route-cached-by-default)
- [83: What is a route rule in the Nitro layer?](#83-what-is-a-route-rule-in-the-nitro-layer)
- [84: How do you redirect one page to another in Analog?](#84-how-do-you-redirect-one-page-to-another-in-analog)
- [85: How do you set HTTP headers for a page response?](#85-how-do-you-set-http-headers-for-a-page-response)
- [86: What is the difference between a loader and a resolver?](#86-what-is-the-difference-between-a-loader-and-a-resolver)
- [87: How do you read the query string in a page?](#87-how-do-you-read-the-query-string-in-a-page)
- [88: How do you add a sitemap to an Analog site?](#88-how-do-you-add-a-sitemap-to-an-analog-site)
- [89: How do you use Markdown content as blog posts?](#89-how-do-you-use-markdown-content-as-blog-posts)
- [90: How do you list all blog posts from the content folder?](#90-how-do-you-list-all-blog-posts-from-the-content-folder)
- [91: How do you add a custom component inside Markdown?](#91-how-do-you-add-a-custom-component-inside-markdown)
- [92: What is the Vite config used for in an Analog app?](#92-what-is-the-vite-config-used-for-in-an-analog-app)
- [93: How do you set environment variables for a server loader?](#93-how-do-you-set-environment-variables-for-a-server-loader)
- [94: How do you test Analog pages?](#94-how-do-you-test-analog-pages)
- [95: How do you test a server loader?](#95-how-do-you-test-a-server-loader)
- [96: How do you add a sitewide analytics script?](#96-how-do-you-add-a-sitewide-analytics-script)
- [97: How do you create a dynamic route with two parameters?](#97-how-do-you-create-a-dynamic-route-with-two-parameters)
- [98: How do you add a route that matches only some values?](#98-how-do-you-add-a-route-that-matches-only-some-values)
- [99: How do you use a service that needs the server request?](#99-how-do-you-use-a-service-that-needs-the-server-request)
- [100: How do you deploy an Analog app to a static host?](#100-how-do-you-deploy-an-analog-app-to-a-static-host)

### Advanced Questions (101-150)

- [101: How does Analog decide between SSR and SSG for a route?](#101-how-does-analog-decide-between-ssr-and-ssg-for-a-route)
- [102: What happens during a server render of an Analog page?](#102-what-happens-during-a-server-render-of-an-analog-page)
- [103: How is the loader data passed from the server to the browser?](#103-how-is-the-loader-data-passed-from-the-server-to-the-browser)
- [104: What can go wrong with serialized loader data?](#104-what-can-go-wrong-with-serialized-loader-data)
- [105: How do you avoid leaking server state between requests?](#105-how-do-you-avoid-leaking-server-state-between-requests)
- [106: How does Analog handle concurrent requests with shared services?](#106-how-does-analog-handle-concurrent-requests-with-shared-services)
- [107: What is the cost of many prerendered routes?](#107-what-is-the-cost-of-many-prerendered-routes)
- [108: How do you make incremental static regeneration with Analog?](#108-how-do-you-make-incremental-static-regeneration-with-analog)
- [109: How does the Nitro server affect deployment?](#109-how-does-the-nitro-server-affect-deployment)
- [110: What should you check before you move from Node to an edge runtime?](#110-what-should-you-check-before-you-move-from-node-to-an-edge-runtime)
- [111: How do you handle secrets in an Analog app for SSR?](#111-how-do-you-handle-secrets-in-an-analog-app-for-ssr)
- [112: How do you protect an API route from abuse?](#112-how-do-you-protect-an-api-route-from-abuse)
- [113: How do you prevent CSRF with cookie-based sessions in Analog?](#113-how-do-you-prevent-csrf-with-cookie-based-sessions-in-analog)
- [114: How do you set a Content Security Policy for an Analog app?](#114-how-do-you-set-a-content-security-policy-for-an-analog-app)
- [115: What is the risk of rendering user-provided Markdown?](#115-what-is-the-risk-of-rendering-user-provided-markdown)
- [116: How does the build pipeline split code between server and client?](#116-how-does-the-build-pipeline-split-code-between-server-and-client)
- [117: What happens if a browser bundle imports a server-only module?](#117-what-happens-if-a-browser-bundle-imports-a-server-only-module)
- [118: How do you measure the cost of a route in Analog?](#118-how-do-you-measure-the-cost-of-a-route-in-analog)
- [119: How do you improve first contentful paint for an SSR Analog page?](#119-how-do-you-improve-first-contentful-paint-for-an-ssr-analog-page)
- [120: How do you reduce hydration cost on a large page?](#120-how-do-you-reduce-hydration-cost-on-a-large-page)
- [121: How do you design a data layer for an Analog app with many pages?](#121-how-do-you-design-a-data-layer-for-an-analog-app-with-many-pages)
- [122: How do you handle caching of loader data?](#122-how-do-you-handle-caching-of-loader-data)
- [123: How do you scale an Analog SSR app horizontally?](#123-how-do-you-scale-an-analog-ssr-app-horizontally)
- [124: What is the effect of zoneless change detection in Analog?](#124-what-is-the-effect-of-zoneless-change-detection-in-analog)
- [125: How do you handle an error during SSR without breaking the whole page?](#125-how-do-you-handle-an-error-during-ssr-without-breaking-the-whole-page)
- [126: How do you migrate an Angular app with NgModules to Analog?](#126-how-do-you-migrate-an-angular-app-with-ngmodules-to-analog)
- [127: How do you migrate from a client-only Angular app to Analog SSR?](#127-how-do-you-migrate-from-a-client-only-angular-app-to-analog-ssr)
- [128: How do you test SSR output in CI?](#128-how-do-you-test-ssr-output-in-ci)
- [129: How do you debug a hydration error in an Analog app?](#129-how-do-you-debug-a-hydration-error-in-an-analog-app)
- [130: How do you choose between a loader and a client-side HTTP call?](#130-how-do-you-choose-between-a-loader-and-a-client-side-http-call)
- [131: How do you manage state that spans several pages?](#131-how-do-you-manage-state-that-spans-several-pages)
- [132: What are the trade-offs of putting logic in a loader versus a service?](#132-what-are-the-trade-offs-of-putting-logic-in-a-loader-versus-a-service)
- [133: How do you handle a route that depends on a third-party API that is slow?](#133-how-do-you-handle-a-route-that-depends-on-a-third-party-api-that-is-slow)
- [134: How do you version an API route?](#134-how-do-you-version-an-api-route)
- [135: How do you handle breaking changes in Analog releases?](#135-how-do-you-handle-breaking-changes-in-analog-releases)
- [136: What is the role of the lock file in an Analog project?](#136-what-is-the-role-of-the-lock-file-in-an-analog-project)
- [137: How do you make a route accessible to screen readers?](#137-how-do-you-make-a-route-accessible-to-screen-readers)
- [138: How do you handle internationalization with Analog?](#138-how-do-you-handle-internationalization-with-analog)
- [139: How do you add a locale prefix to every route?](#139-how-do-you-add-a-locale-prefix-to-every-route)
- [140: How do you handle images in SSG output?](#140-how-do-you-handle-images-in-ssg-output)
- [141: What is a good strategy for an Analog app with a large content library?](#141-what-is-a-good-strategy-for-an-analog-app-with-a-large-content-library)
- [142: How do you add full-text search to a content site?](#142-how-do-you-add-full-text-search-to-a-content-site)
- [143: How do you monitor errors in production?](#143-how-do-you-monitor-errors-in-production)
- [144: How do you handle long-running work from an API route?](#144-how-do-you-handle-long-running-work-from-an-api-route)
- [145: How do you secure a write API route against replay attacks?](#145-how-do-you-secure-a-write-api-route-against-replay-attacks)
- [146: How do you check the health of an Analog SSR server?](#146-how-do-you-check-the-health-of-an-analog-ssr-server)
- [147: What are the risks of relying on the file-based router for large apps?](#147-what-are-the-risks-of-relying-on-the-file-based-router-for-large-apps)
- [148: How do you handle a route that must return different content by user role?](#148-how-do-you-handle-a-route-that-must-return-different-content-by-user-role)
- [149: How would you design a blog and a shop in one Analog app?](#149-how-would-you-design-a-blog-and-a-shop-in-one-analog-app)
- [150: How would you approach an interview question about moving an Analog app to a new host?](#150-how-would-you-approach-an-interview-question-about-moving-an-analog-app-to-a-new-host)

---

# Easy Questions (1-50)

## 1: What is Analog?

Analog is a meta-framework for Angular. It adds the things a real app needs on top of Angular itself, such as file-based routing, server-side rendering, API routes, and Markdown content. It runs on Vite for the dev server and builds.

## 2: How is Analog different from plain Angular?

Plain Angular gives you components, services, and the router, but you wire up the build, SSR, and server code yourself. Analog ships those parts ready to use. Your components are still Angular components, so the same knowledge applies.

## 3: What does "meta-framework" mean in this context?

A meta-framework sits on top of a base framework and adds structure around it. For Analog, the base is Angular and the extra structure covers routing from files, rendering modes, a server layer, and content handling.

## 4: Which build tool does Analog use?

Analog uses Vite. The Angular compiler runs through the Analog Vite plugin, so the dev server starts fast and hot module replacement works for components and templates.

## 5: How do I create a new Analog project?

You can scaffold a new app with the Analog `create-analog` starter, which sets up Angular, Vite, and the Analog plugins for you. Then you run the dev server with the script in `package.json`, usually `npm run dev`.

## 6: What is the main folder where pages live?

Pages live in `src/app/pages`. Each page is a file that ends in `.page.ts`. Analog builds the route table from these files, so you rarely write a route array by hand.

## 7: What file name makes a page a route?

A file ending in `.page.ts` inside `src/app/pages` becomes a route. For example, `about.page.ts` serves the `/about` URL. Files without the `.page.ts` suffix are not routes.

## 8: What does the index page look like?

You can name the index page `index.page.ts` or `(home).page.ts`. Both serve the `/` URL. The parentheses in `(home)` add no segment to the path.

## 9: How do you make a nested route?

Put the file in a folder with the parent name. For example, `about/team.page.ts` serves `/about/team`. You can also use a dot in the file name, such as `about.team.page.ts`, and get the same URL.

## 10: What is a dynamic route in Analog?

A dynamic route uses square brackets in the file name. For example, `products/[productId].page.ts` matches `/products/42` and gives the page a `productId` value. The bracket part becomes a URL parameter.

## 11: What is a route group?

A route group is a folder or file name wrapped in parentheses, like `(auth)/login.page.ts`. The parentheses group files together without adding a segment to the URL, so this page serves `/login`.

## 12: What does the default export rule mean for pages?

Each route page must use a default export for its component. Analog lazy-loads the route components, so the router needs a default export to load them.

```ts
// src/app/pages/about.page.ts
import { Component } from "@angular/core";

@Component({
  template: `<h1>About us</h1>`,
})
export default class AboutPageComponent {}
```

## 13: Are route components lazy loaded in Analog?

Yes. File-based routes are lazy loaded, so the code for a page loads when the user opens it. You get smaller first-load bundles without writing `loadComponent` yourself.

## 14: How do you set the page title in Analog?

You export a `routeMeta` object from the page file. The `title` field sets the document title for that route.

```ts
// src/app/pages/about.page.ts
import type { RouteMeta } from "@analogjs/router";

export const routeMeta: RouteMeta = {
  title: "About",
};
```

## 15: What is a layout in file-based routing?

A layout wraps the pages in a folder. If you have `products.page.ts` next to a `products/` folder, the parent file acts as the layout for every page in that folder. The layout component must include a `<router-outlet>` where the child pages render.

## 16: What is a pathless layout?

A pathless layout is a parent file with parentheses, such as `(auth).page.ts`, that wraps child pages without adding a URL segment. It shares markup, like a sidebar, between pages that do not share a URL prefix.

## 17: What does a catch-all route look like?

A catch-all uses square brackets with three dots, for example `[...page-not-found].page.ts`. It matches any path that no other route matched, and it is often used to show a 404 page.

## 18: How do you read a route parameter in a page component?

You can inject `ActivatedRoute` and read `paramMap`, or you can turn on component input binding and declare an input with the same name as the parameter.

```ts
// src/app/pages/products/[productId].page.ts
import { AsyncPipe } from "@angular/common";
import { Component, inject } from "@angular/core";
import { ActivatedRoute } from "@angular/router";
import { map } from "rxjs/operators";

@Component({
  imports: [AsyncPipe],
  template: `<p>Product: {{ productId$ | async }}</p>`,
})
export default class ProductPageComponent {
  private readonly route = inject(ActivatedRoute);

  readonly productId$ = this.route.paramMap.pipe(
    map((params) => params.get("productId")),
  );
}
```

## 19: What does provideFileRouter do?

`provideFileRouter()` is the function that turns the files in `src/app/pages` into a route table. You add it to the application providers, usually in `src/app/app.config.ts`, next to other providers.

## 20: How do you turn on component input binding for route params?

Pass `withComponentInputBinding()` to `provideFileRouter()`. After that, a page can declare an `@Input()` with the same name as a route parameter, and Angular fills it in for you.

## 21: What is the job of the Analog Vite plugin?

The Analog Vite plugin lets Vite compile Angular components and templates. It also adds the file-based routing and server features on top of the Vite build.

## 22: What is src/app used for in an Analog project?

It holds the application code: the root component, the app config, shared components, and the `pages` folder. Route files live under `src/app/pages`.

## 23: What is src/server for?

`src/server` holds server-side code, such as API route handlers. It runs on the Nitro server that Analog uses in development and in production builds.

## 24: What is a server loader in Analog?

A server loader is a `.server.ts` file that sits next to a page. It exports a `load` function that runs on the server for that route, and the page reads the result with `injectLoad`.

## 25: How does a page read data from its server loader?

The page calls `injectLoad` from `@analogjs/router`, with the type of the `load` function as the generic argument. The result is a signal-like value that you read in the template.

```ts
// src/app/pages/products/[id].server.ts
import type { PageServerLoad } from "@analogjs/router";

export const load = async ({ params }: PageServerLoad) => {
  return { id: params["id"], name: "Sample product" };
};
```

```ts
// src/app/pages/products/[id].page.ts
import { Component } from "@angular/core";
import { injectLoad } from "@analogjs/router";
import type { load } from "./[id].server";

@Component({
  template: `<h1>{{ product().name }}</h1>`,
})
export default class ProductPageComponent {
  protected readonly product = injectLoad<typeof load>();
}
```

## 26: Why would you use a server loader instead of an HTTP call in the page?

A server loader runs on the server, so it can use server-only code, such as a database client or secret keys, without sending them to the browser. The page gets the data already prepared for the first render.

## 27: What is the .page.ts file responsible for?

The `.page.ts` file defines the Angular component for that route, and it can also export route metadata such as `routeMeta`. It is the main file you edit for a page's UI.

## 28: What is an API route in Analog?

An API route is a server handler that responds to HTTP requests, such as a JSON endpoint. Analog runs API routes on its Nitro server, next to your Angular pages.

## 29: Where do API route files go?

API routes are placed in the server routes folder under `src/server`, with the path of the route matching the folder layout. For example, a file under an `api` folder maps to a URL that starts with `/api`.

## 30: What library powers the handlers in API routes?

API route handlers use h3 event handlers from the Nitro server. You import the helper from `h3` and return the response from the handler function.

## 31: How do you return JSON from an API route?

Return a plain object from the handler, and the server sends it as JSON. You can also set the status code with the event helpers from h3 when you need an error response.

## 32: What is Nitro?

Nitro is a server toolkit that builds the server output for many hosts, such as Node, edge runtimes, and serverless platforms. Analog uses it so the same server code can deploy to different places.

## 33: What is SSR in Analog?

SSR means server-side rendering. The server renders the Angular page to HTML for the first request, so the user sees content before the JavaScript loads. The browser then takes over the page.

## 34: What is SSG in Analog?

SSG means static site generation. Analog renders chosen routes at build time and writes them as HTML files. You then serve those files from a CDN without a running server.

## 35: How do you pick which routes are prerendered?

You list the routes in the Analog configuration, in the prerender settings of the Vite config. Routes that are not listed are rendered on demand when SSR is enabled.

## 36: What is Markdown content in Analog?

Analog can build pages from Markdown files. You put the files in a content folder, and the `@analogjs/content` package reads them, parses the front matter, and renders them as Angular content.

## 37: What is front matter?

Front matter is a block of metadata at the top of a Markdown file. It sits between two lines of three dashes and usually holds fields like `title` and `date`. Analog reads these fields and makes them available to the page.

## 38: Which Analog helpers render Markdown?

The content package provides `MarkdownComponent` for showing rendered Markdown and `injectContent()` for loading content data. Check the docs for your version to confirm the exact imports.

## 39: How do you add content routes to the router?

You call `withContentRoutes()` inside `provideFileRouter()`. This adds the routes that come from your Markdown content next to the routes from your page files.

## 40: What is a .analog file?

A `.analog` file is a single-file component format for Analog. It keeps the template, the class, and the styles in one file, similar to how Vue and Svelte single-file components work.

## 41: Does Analog use TypeScript?

Yes. Analog projects are written in TypeScript by default, and the examples in the docs use TypeScript types such as `PageServerLoad` and `RouteMeta`.

## 42: What is the Angular version Analog targets?

Analog targets modern Angular, so you get standalone components, signals, and the built-in control flow. Check the Analog release notes for the exact Angular version supported by the release you install.

## 43: Do you need NgModules in an Analog app?

No. Analog uses standalone components, so you do not need NgModules for pages or components. Older Angular code that uses NgModules can still run, but the new code does not need it.

## 44: What is the difference between a page and a component in Analog?

A page is a component that the router renders for a URL, and it lives in `src/app/pages` as a `.page.ts` file. A normal component is reused across pages and lives elsewhere in `src/app`.

## 45: How do you run an Analog app in production?

You build the app with the build script in `package.json`, then start the server output the build creates. The exact start command depends on the deployment target, so check the Analog deployment docs for your host.

## 46: What does the dev server do in Analog?

The dev server runs Vite with the Analog plugins. It compiles your pages and components on demand, serves API routes, and reloads the browser when files change.

## 47: Can you use Angular services in an Analog page?

Yes. Pages are normal Angular components, so you can inject services with `inject()`. Services provided in the application config are available to every page.

## 48: Can you use Angular Material or other UI libraries with Analog?

Yes. Analog pages are Angular components, so libraries that work with standalone Angular components also work in Analog. Import them in the component's `imports` array.

## 49: What is a route group used for?

A route group sorts pages into folders for organization without changing the URL. For example, you can group login and signup pages under `(auth)` and keep the URLs as `/login` and `/signup`.

## 50: How do you check which routes Analog built?

Run the dev server and open the routes in the browser, or read the file names in `src/app/pages` and check the URLs they map to. Since routes come from files, the folder structure is also your route map.

# Moderate Questions (51-100)

## 51: How do you protect a route so only logged-in users can open it?

Add a guard to the route metadata with the `canActivate` field of `routeMeta`, or use a functional guard that checks the auth state and returns a `UrlTree` for the login page when the user is not signed in. The guard runs before the page loads.

## 52: What does a functional guard look like in Angular?

A functional guard is a plain function that returns a boolean, a `UrlTree`, or an observable or promise of one of those. It uses `inject()` to read services, so you do not need a class.

```ts
import { inject } from "@angular/core";
import { Router } from "@angular/router";
import { AuthService } from "../services/auth.service";

export const authGuard = () => {
  const auth = inject(AuthService);
  const router = inject(Router);
  return auth.isLoggedIn() || router.parseUrl("/login");
};
```

## 53: How do you share data between a server loader and the page?

The `load` function in the `.server.ts` file returns the data, and the page reads it through `injectLoad`. The types flow from the loader to the page because the page uses `typeof load` as the generic argument.

## 54: How do you handle a missing record in a server loader?

You can throw an error from the loader or return a value that the page checks. For a 404, throw an error that the server layer turns into a 404 response, and make sure the page does not try to render the missing data.

## 55: Can a server loader read request headers or cookies?

Yes. The loader receives the request context, so you can read headers and cookies from the event. Use this for auth checks or locale selection, and keep secret values on the server.

## 56: How do you refresh server loader data after a change?

Navigate to the same route again or reload the page, because the loader runs on each request. For changes inside the app, combine a client call to a write API route with a reload of the route data.

## 57: What is the best place for database code in an Analog app?

Put database and secret-based code in the server folder or in `.server.ts` files, so it never ships to the browser. Keep the Angular page code limited to the data it receives.

## 58: How do you write a POST API route?

Create a handler file under `src/server` for the route path, read the request body with the h3 helper for the request body, validate it, and return a response. The Angular client then calls the route with `HttpClient` or `fetch`.

## 59: How do you call an API route from an Analog page?

Use Angular's `HttpClient` with a relative URL such as `/api/todos`. During SSR the request goes to the same server, so relative URLs work in both places if the base URL is set correctly for the environment.

## 60: How do you handle the difference between server and browser code?

Check the platform before you use browser-only APIs such as `window` or `localStorage`. Use `isPlatformBrowser` from `@angular/common` or move the code into a lifecycle hook that runs only in the browser.

```ts
import { Component, inject, PLATFORM_ID, OnInit } from "@angular/core";
import { isPlatformBrowser } from "@angular/common";

@Component({
  template: `<p>{{ theme }}</p>`,
})
export default class SettingsPageComponent implements OnInit {
  private readonly platformId = inject(PLATFORM_ID);
  theme = "light";

  ngOnInit() {
    if (isPlatformBrowser(this.platformId)) {
      this.theme = localStorage.getItem("theme") ?? "light";
    }
  }
}
```

## 61: What is hydration in an SSR Analog app?

Hydration is the step where Angular takes the HTML the server sent and attaches the component state and event listeners to it, so the page becomes interactive without rendering everything again. Mismatches between server and client output cause hydration errors, so keep the first render the same on both sides.

## 62: What causes hydration mismatches?

Common causes are random values, dates or times rendered differently on server and client, browser-only APIs used during the first render, and third-party scripts that change the DOM. Move these into the browser-only path or use a stable value.

## 63: How do you make a page render only on the client?

You can guard the browser-only part of the template with a flag set in `ngOnInit` or use `@defer` with a browser trigger. The server then renders the placeholder and the client fills in the rest after load.

## 64: What does @defer do in an Analog page?

`@defer` is Angular's built-in control flow for lazy loading parts of a template. You choose a trigger such as `on viewport` or `on idle`, and the deferred block loads only when that trigger fires.

## 65: How do you set up SSG for a list of product pages?

List the product URLs in the prerender route list in the Analog config, or generate the list from a content or data source at build time. The build writes one HTML file per URL, and you deploy those files to a static host.

## 66: What happens to a route that is not prerendered in an SSR app?

The server renders it when the user requests it, if SSR is enabled for the app. If you deploy only static files with no server, a route that is not prerendered returns a 404 page.

## 67: How do you add an RSS feed as a static file?

Add the API route for the feed to the prerender route list, so the build runs the handler once and writes the output to a file. This keeps the feed fast and removes the need for a server to produce it.

## 68: How do you set route metadata for SEO tags?

Use the route metadata to set the title, and use Angular's `Meta` and `Title` services in the page to set description and Open Graph tags. Set them in the page's `ngOnInit` or in a loader-driven effect so the tags are in the server output.

## 69: How do you use the Angular Title service in Analog?

Inject `Title` from `@angular/platform-browser` and call `setTitle()` with the page title. On SSR this value is included in the server HTML, so crawlers see it without running JavaScript.

## 70: How do you add a 404 page?

Create a catch-all route such as `[...page-not-found].page.ts` in `src/app/pages`. The catch-all matches any URL that no other route matched, so it works as a 404 page.

## 71: How do you handle errors from a server loader in the UI?

Use an error boundary or a check on the loader result in the template. You can also add an error handler to the route so the app shows an error page instead of a blank screen when the loader fails.

## 72: How do you add a global layout that shows on every page?

Create a root component that holds the header and footer and renders a `<router-outlet>`, and use it as the app root. The page routes then render inside the outlet.

## 73: How do you organize shared components in an Analog app?

Put reusable components in a folder such as `src/app/components` or `src/app/shared`, outside the `pages` folder. Pages import them, and the pages folder stays focused on routes.

## 74: How do you use a signal in an Analog page?

Create the state with `signal()` and read it in the template with the call syntax, for example `count()`. Signals work the same way in Analog as in any Angular component.

## 75: How do you use computed in an Analog page?

Use `computed()` to derive a value from signals, such as a total from a list of items. The computed value updates when its source signals change, and it caches the result until then.

## 76: How do you combine a route param with a server loader?

The loader receives the route params, so a file like `products/[id].server.ts` reads `params['id']` and loads the matching product. The page then gets that product through `injectLoad`.

## 77: How do you show a loading state for a page that loads data?

Analog runs the loader before the page renders on SSR, so the first render has the data. On client navigation, use a router loading indicator or a `@defer` placeholder while the new page data arrives.

## 78: How do you handle forms that post to an API route?

Use Angular forms in the page and send the form value with `HttpClient` to the API route. On the server, validate the body again, because the client check is not a security check.

## 79: Why should you validate input in the API route too?

Client validation helps users, but anyone can send a request to the API route without your page. The server must check the input again, return a 400 error for bad data, and never trust the client.

## 80: How do you return a 404 from an API route?

Set the response status to 404 with the h3 helper for setting the response status, then return a short message. This lets the client tell a missing item apart from a server error.

## 81: How do you add a cache for an API route?

Set a route rule for that path in the Nitro configuration, through the Analog Vite config, with a cache setting such as a max age. Check the docs for your version, since route rule names come from Nitro and may change.

## 82: Is an API route cached by default?

No. API routes are not cached by default, so each request runs the handler. You add caching per route when the data does not change often.

## 83: What is a route rule in the Nitro layer?

A route rule is a setting for a path pattern, such as caching, redirects, or headers. You set rules in the server config, and they apply to matching paths without changing the handler code.

## 84: How do you redirect one page to another in Analog?

For a simple redirect, use the `redirectTo` field in the route metadata or a redirect route in the router. For server-level redirects, use a Nitro route rule, which runs before the page renders.

## 85: How do you set HTTP headers for a page response?

For server-rendered pages, set headers in the server layer or in the route rules for the path. Use the headers for cache control, security policies, and content type, and keep the values close to the deployment setup.

## 86: What is the difference between a loader and a resolver?

A server loader runs on the server and its result is ready for the first render. An Angular resolver is a router function that runs before navigation finishes, and it runs on the client as well as on the server. Use a loader for data that needs server code.

## 87: How do you read the query string in a page?

Use `ActivatedRoute` with `queryParamMap`, then map the value you need. Query params do not change the file-based route, so the same page reads them on every request.

## 88: How do you add a sitemap to an Analog site?

Generate the sitemap as an API route or as a static file, and include the list of page URLs from the route files or the content folder. Add it to the prerender list so it is written during the build.

## 89: How do you use Markdown content as blog posts?

Put each post as a Markdown file in the content folder, add front matter with a title and date, and render the post with `MarkdownComponent`. The content routes use the file names or front matter to set the URLs.

## 90: How do you list all blog posts from the content folder?

Use the content helpers from `@analogjs/content` to load the list of files, then filter and sort them by the date in the front matter. Render the list in a page component.

## 91: How do you add a custom component inside Markdown?

Check the content docs for the way to map components into rendered Markdown in your version, because the exact mechanism can change. The safe approach is to keep the Markdown plain and put interactive parts in Angular pages.

## 92: What is the Vite config used for in an Analog app?

The Vite config sets up the Analog plugins, the Nitro server options, the prerender routes, and build settings. Most Analog features are turned on or tuned there, so it is the main config file to know.

## 93: How do you set environment variables for a server loader?

Use the environment setup of your host or the Vite and Nitro env options. Read the values in the loader only, so secrets stay on the server and never appear in the browser bundle.

## 94: How do you test Analog pages?

Test page components with Angular's `TestBed` and a test runner such as Vitest, since Analog uses Vite. Test API routes by calling the handler or the running server with an HTTP client in a test.

## 95: How do you test a server loader?

Import the `load` function and call it with a fake params object, then check the returned value. Mock the database or service it calls, so the test runs without a real backend.

## 96: How do you add a sitewide analytics script?

Add the script to the root `index.html` or inject it from the root component in the browser only. Keep the script out of the server render path if it changes the DOM, to avoid hydration issues.

## 97: How do you create a dynamic route with two parameters?

Use two bracket segments in the path, such as `[categoryId]/[productId].page.ts`. Each bracket becomes a parameter, and the page reads both through `ActivatedRoute` or input binding.

## 98: How do you add a route that matches only some values?

Analog routes match by file name, so use a more specific file for a known path, such as `new.page.ts`, and keep the dynamic `[id].page.ts` file for the rest. The static file takes priority over the dynamic one.

## 99: How do you use a service that needs the server request?

Pass the request through the server context to the service, or create a request-scoped provider in the server loader path. Keep the request data out of global singletons, because two users could share the same value.

## 100: How do you deploy an Analog app to a static host?

Prerender the routes you need, then deploy the generated HTML and assets to the host. Use the static output folder that the build writes, and make sure any API routes you need are either prerendered or moved to a separate service.

# Advanced Questions (101-150)

## 101: How does Analog decide between SSR and SSG for a route?

SSG is decided at build time by the list of prerendered routes. Any route in that list becomes a static HTML file, and other routes are rendered on the server per request when SSR is on. The same app can mix both modes, so you tune each route by its needs.

## 102: What happens during a server render of an Analog page?

The server runs the route match, the guards, and the server loader, then renders the Angular component to HTML with the loaded data. The HTML and a serialized state are sent to the browser, which then hydrates the page.

## 103: How is the loader data passed from the server to the browser?

The server serializes the loader result into the HTML response, so the browser reads it during hydration and does not call the loader again. This avoids a second request for the first page and keeps both sides in sync.

## 104: What can go wrong with serialized loader data?

Values that do not serialize, such as functions, class instances with methods, or `Date` values when the code expects a string, can change shape between server and browser. Keep loader results to plain JSON-friendly data.

## 105: How do you avoid leaking server state between requests?

Do not store request data in module-level variables on the server, since many requests share the same module. Pass data through function arguments or request-scoped providers, so each request keeps its own state.

## 106: How does Analog handle concurrent requests with shared services?

Root-provided services are shared by every request in the same server process, so they must not hold per-user state. Use request-scoped data passed through the loader or a per-request provider for anything user-specific.

## 107: What is the cost of many prerendered routes?

Each prerendered route adds a build step and an output file. For thousands of routes, builds get slow and storage grows, so prerender the high-traffic pages and render the rest on demand, or split the build by section.

## 108: How do you make incremental static regeneration with Analog?

Analog's build is a full build, so true incremental static regeneration like some other frameworks is not built in. A common pattern is to rebuild on a content change with a CI job, or to use the host's cache rules in front of the SSR server.

## 109: How does the Nitro server affect deployment?

Nitro compiles the server code into an output for the target host, such as a Node server, a serverless function, or an edge runtime. The same API route code can run on several hosts, but APIs that exist only on one runtime, such as some Node built-ins, can break on another.

## 110: What should you check before you move from Node to an edge runtime?

Check for Node-only APIs such as `fs`, the size limits of the runtime, and cold start times. Test the server output on the target runtime, because a build can succeed while the running code fails.

## 111: How do you handle secrets in an Analog app for SSR?

Read secrets from environment variables in the server code only, never in page components that build for the browser. Check the bundle output to confirm the secret names and values are not in the client files.

## 112: How do you protect an API route from abuse?

Add rate limiting in front of the route, such as at the host or in a Nitro middleware, and check the caller's identity with a token or session. Return a 429 status when the limit is hit, and log the attempts for review.

## 113: How do you prevent CSRF with cookie-based sessions in Analog?

Use `SameSite` cookies, check the `Origin` header on writes, or use a CSRF token that the page sends with each request. Keep the write API routes behind these checks, because a logged-in browser sends cookies automatically.

## 114: How do you set a Content Security Policy for an Analog app?

Set the policy header in the server response or in the route rules for the path. Avoid inline scripts that the SSR output needs without a nonce or hash, and test the page in the browser for blocked resources.

## 115: What is the risk of rendering user-provided Markdown?

Markdown can carry HTML, so untrusted content can inject scripts into the page. Sanitize the rendered output, or only render Markdown from sources you control, such as your own content folder in the repo.

## 116: How does the build pipeline split code between server and client?

The Vite build creates separate bundles for the browser and the server. Files marked as server only, such as `.server.ts` loaders and the server folder, go to the server bundle, and the browser bundle includes only what pages import.

## 117: What happens if a browser bundle imports a server-only module?

The build can fail, or the module can end up in the client bundle and leak code or secrets. Keep server modules behind the `.server.ts` naming and the server folder, and watch build warnings about imports from server code.

## 118: How do you measure the cost of a route in Analog?

Check the output size of the route's page chunk and its loader time on the server. Use the browser performance tools and the server timing logs to compare the render time against the budget you set for the route.

## 119: How do you improve first contentful paint for an SSR Analog page?

Keep the critical HTML small, defer non-critical components with `@defer`, and load fewer third-party scripts. Make the loader fast, because the server waits for it before sending the first byte of the page.

## 120: How do you reduce hydration cost on a large page?

Use `@defer` to hydrate parts of the page later, and avoid rendering huge lists on the server when only the top items are visible. Smaller DOM trees and fewer components on the first render shorten the hydration step.

## 121: How do you design a data layer for an Analog app with many pages?

Put data access in services or server modules with clear functions, and call them from loaders and API routes. This keeps one source of truth for queries, makes testing simpler, and avoids duplicate fetch logic in pages.

## 122: How do you handle caching of loader data?

The loader runs on each request, so cache inside the loader for expensive queries, with a short time to live and a cache key from the params. Invalidate the cache when the data changes, or accept stale data for the cache window.

## 123: How do you scale an Analog SSR app horizontally?

Run multiple server instances behind a load balancer, make sure no instance relies on local state, and share caches and sessions through an external store. Set a sensible connection pool size for the database layer.

## 124: What is the effect of zoneless change detection in Analog?

With zoneless change detection, Angular updates the view from signals and explicit notifications, not from zone patches on async calls. Analog pages work with it when the state is in signals, which reduces work and makes the render path easier to reason about.

## 125: How do you handle an error during SSR without breaking the whole page?

Catch errors in the loader and return a fallback value, or use an error boundary component in the template. Log the error on the server, and let the page render the parts that still work.

## 126: How do you migrate an Angular app with NgModules to Analog?

Move each feature to standalone components, add `provideFileRouter()` and the Analog plugin, and convert the route list to file-based pages step by step. You can keep old modules for a while, but new pages should be standalone.

## 127: How do you migrate from a client-only Angular app to Analog SSR?

Add the Analog plugin and the SSR setup, then fix browser-only code that breaks on the server. Start with the pages that benefit most from SSR, such as landing and product pages, and test hydration on each one.

## 128: How do you test SSR output in CI?

Run the build, start the server output, and request the key URLs with a test client. Check the status codes and key HTML strings, and fail the build when a page returns an error or an empty body.

## 129: How do you debug a hydration error in an Analog app?

Read the console message, which names the node that differs, then compare the server HTML with the first client render. Find the random value, the date, or the browser-only call that differs, and move it to the browser-only path.

## 130: How do you choose between a loader and a client-side HTTP call?

Use a loader for data needed in the first render, for SEO, or for secrets. Use a client-side call for data that changes often, depends on user input after load, or can wait until the page is shown.

## 131: How do you manage state that spans several pages?

Use a service with signals as the shared store, provided in the root injector for the app. Keep server-derived state in loaders, and use the store only for client-side state that many pages read.

## 132: What are the trade-offs of putting logic in a loader versus a service?

A loader keeps data fetching close to the route and runs on the server, which is good for SSR. A service is easier to reuse and test across pages, but you must make sure it is safe on the server when it runs during a render.

## 133: How do you handle a route that depends on a third-party API that is slow?

Set a timeout on the call in the loader, return a fallback or cached value on timeout, and log the slow call. For non-critical data, move the call to the client so the first render is not blocked.

## 134: How do you version an API route?

Put the version in the path, such as `/api/v1/products`, and keep the old handler until clients move. Document the change and add tests for both versions, so the old clients keep working.

## 135: How do you handle breaking changes in Analog releases?

Read the release notes for each minor and major version, update the Angular and Analog packages together, and run the tests and the build. Pin the versions in the lock file and upgrade in small steps.

## 136: What is the role of the lock file in an Analog project?

The lock file records the exact versions of Angular, Vite, Nitro, and the Analog packages, so every build uses the same code. Commit it, and install with the lock file in CI, so the build does not change without a code change.

## 137: How do you make a route accessible to screen readers?

Use semantic HTML in the page template, set the page title for each route, and move focus to the main heading after navigation. Angular's router and `Title` service help with the title, but the focus step is up to your code.

## 138: How do you handle internationalization with Analog?

Use route segments or a locale prefix such as `/en/products`, read the locale in the loader, and load the right translations on the server. Angular's built-in i18n or a runtime library can handle the strings, depending on your needs.

## 139: How do you add a locale prefix to every route?

Use a route group or a folder such as `[lang]` and read the value in the page and loader. Add a redirect from the root path to the default locale, and generate the locale pages during prerender.

## 140: How do you handle images in SSG output?

Put images in the public assets folder or import them in the build, and use the `NgOptimizedImage` directive for size and loading hints. The build copies the files to the output, so the static host serves them without a server.

## 141: What is a good strategy for an Analog app with a large content library?

Keep the content as Markdown files, generate the list of routes at build time, and prerender the pages. Use an index file for search, and move search itself to an API route or a separate service once the content grows.

## 142: How do you add full-text search to a content site?

Build an index at build time from the content, store it as a static JSON file, and load it in a client component. For larger sites, use a search service with an API route that proxies the query.

## 143: How do you monitor errors in production?

Send server errors from loaders and API routes to an error tracking service, and add a client error handler for browser errors. Include the route and the request ID in each report, so you can connect the server log and the client error.

## 144: How do you handle long-running work from an API route?

Do not hold the request open. Put the job in a queue, return a job ID with a 202 status, and let the client check the job status with a second route. This keeps response times short and avoids timeouts on the host.

## 145: How do you secure a write API route against replay attacks?

Use short-lived tokens with a nonce or a timestamp, and store used nonces for the token window on the server. Reject repeated requests with the same nonce, and use HTTPS for every call.

## 146: How do you check the health of an Analog SSR server?

Add a health API route that checks the critical dependencies, such as the database, and returns a 200 or 503 status. The host or load balancer calls this route to decide whether to send traffic to the instance.

## 147: What are the risks of relying on the file-based router for large apps?

File names can become hard to read when there are many nested folders, and renaming a file changes a public URL. Keep the folder layout simple, add redirects when URLs change, and document the route map for the team.

## 148: How do you handle a route that must return different content by user role?

Check the role in the loader or in a guard, and render the content the role can see. Do not hide sensitive data in the client only, because the server must make the choice before it sends the data.

## 149: How would you design a blog and a shop in one Analog app?

Use a content folder for blog posts with prerendered routes, and a shop with server loaders and API routes for products, carts, and orders. Share the layout and the auth service, and keep the shop data on the server to protect prices and stock levels.

## 150: How would you approach an interview question about moving an Analog app to a new host?

Start by listing the server features in use, such as API routes, loaders, and SSR. Check the Nitro target for the new host, test the build output there, move secrets and environment variables, and run a staging deploy with the same test suite before switching traffic.
