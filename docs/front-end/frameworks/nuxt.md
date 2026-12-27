# Nuxt Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers on Nuxt: 50 easy, 50 moderate and 50 advanced. The answers target Nuxt 4 (the 4.x line, with the `app/` directory layout and the Nuxt 4 data fetching behavior). Where an answer shows a config option or a helper, it is the one from the Nuxt 4 docs.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Nuxt?](#1-what-is-nuxt)
- [2: How is Nuxt related to Vue?](#2-how-is-nuxt-related-to-vue)
- [3: What rendering modes does Nuxt support?](#3-what-rendering-modes-does-nuxt-support)
- [4: How do you create a new Nuxt project?](#4-how-do-you-create-a-new-nuxt-project)
- [5: What does the app directory hold in Nuxt 4?](#5-what-does-the-app-directory-hold-in-nuxt-4)
- [6: What is the purpose of nuxt.config.ts?](#6-what-is-the-purpose-of-nuxtconfigts)
- [7: How does file-based routing work in Nuxt?](#7-how-does-file-based-routing-work-in-nuxt)
- [8: How do you create a dynamic route in Nuxt?](#8-how-do-you-create-a-dynamic-route-in-nuxt)
- [9: How do you create a catch-all route?](#9-how-do-you-create-a-catch-all-route)
- [10: How do you create nested routes?](#10-how-do-you-create-nested-routes)
- [11: What is app.vue and when do you use it?](#11-what-is-appvue-and-when-do-you-use-it)
- [12: What do NuxtPage and NuxtLayout do?](#12-what-do-nuxtpage-and-nuxtlayout-do)
- [13: How do layouts work in Nuxt?](#13-how-do-layouts-work-in-nuxt)
- [14: How are components registered in Nuxt?](#14-how-are-components-registered-in-nuxt)
- [15: Which things are auto imported in Nuxt?](#15-which-things-are-auto-imported-in-nuxt)
- [16: How do you move between pages?](#16-how-do-you-move-between-pages)
- [17: How do you read route parameters and query strings?](#17-how-do-you-read-route-parameters-and-query-strings)
- [18: How do you navigate in code with the router?](#18-how-do-you-navigate-in-code-with-the-router)
- [19: What is the difference between the public folder and the assets folder?](#19-what-is-the-difference-between-the-public-folder-and-the-assets-folder)
- [20: How do you set the page title and meta tags?](#20-how-do-you-set-the-page-title-and-meta-tags)
- [21: What does definePageMeta do?](#21-what-does-definepagemeta-do)
- [22: What is a Nuxt plugin and how do you write one?](#22-what-is-a-nuxt-plugin-and-how-do-you-write-one)
- [23: What is route middleware?](#23-what-is-route-middleware)
- [24: Which commands do you use during development and for production builds?](#24-which-commands-do-you-use-during-development-and-for-production-builds)
- [25: What does nuxi generate do?](#25-what-does-nuxi-generate-do)
- [26: How do you fetch data in a page?](#26-how-do-you-fetch-data-in-a-page)
- [27: What is the difference between $fetch and useFetch?](#27-what-is-the-difference-between-fetch-and-usefetch)
- [28: What is the server folder used for?](#28-what-is-the-server-folder-used-for)
- [29: How do you write an API route?](#29-how-do-you-write-an-api-route)
- [30: How do you read query parameters and a request body in an API route?](#30-how-do-you-read-query-parameters-and-a-request-body-in-an-api-route)
- [31: What is useState and why use it instead of ref?](#31-what-is-usestate-and-why-use-it-instead-of-ref)
- [32: What is the ClientOnly component?](#32-what-is-the-clientonly-component)
- [33: How do you show a loading state while data loads?](#33-how-do-you-show-a-loading-state-while-data-loads)
- [34: How do you handle a 404 or other error page?](#34-how-do-you-handle-a-404-or-other-error-page)
- [35: How do you read runtime config?](#35-how-do-you-read-runtime-config)
- [36: What are import.meta.client and import.meta.server?](#36-what-are-importmetaclient-and-importmetaserver)
- [37: What is hydration?](#37-what-is-hydration)
- [38: How do you add a Nuxt module?](#38-how-do-you-add-a-nuxt-module)
- [39: How do you add global CSS?](#39-how-do-you-add-global-css)
- [40: How do you add a state library such as Pinia?](#40-how-do-you-add-a-state-library-such-as-pinia)
- [41: How do you write a composable?](#41-how-do-you-write-a-composable)
- [42: How do you pick a layout for one page?](#42-how-do-you-pick-a-layout-for-one-page)
- [43: What changed in the folder layout between Nuxt 3 and Nuxt 4?](#43-what-changed-in-the-folder-layout-between-nuxt-3-and-nuxt-4)
- [44: What is Nitro?](#44-what-is-nitro)
- [45: How do you use environment variables with Nuxt?](#45-how-do-you-use-environment-variables-with-nuxt)
- [46: What is the .nuxt folder?](#46-what-is-the-nuxt-folder)
- [47: What is Nuxt DevTools?](#47-what-is-nuxt-devtools)
- [48: Does Nuxt support TypeScript?](#48-does-nuxt-support-typescript)
- [49: How do you show a custom head section for all pages?](#49-how-do-you-show-a-custom-head-section-for-all-pages)
- [50: What is the difference between a page and a component?](#50-what-is-the-difference-between-a-page-and-a-component)

### Moderate Questions (51-100)

- [51: How is useFetch different from useAsyncData?](#51-how-is-usefetch-different-from-useasyncdata)
- [52: What does the key option do?](#52-what-does-the-key-option-do)
- [53: What is useLazyFetch?](#53-what-is-uselazyfetch)
- [54: What does server false do in useFetch?](#54-what-does-server-false-do-in-usefetch)
- [55: Why use the default option?](#55-why-use-the-default-option)
- [56: How do you refresh data that was already fetched?](#56-how-do-you-refresh-data-that-was-already-fetched)
- [57: How do you refetch when a reactive value changes?](#57-how-do-you-refetch-when-a-reactive-value-changes)
- [58: What do the pick and transform options do?](#58-what-do-the-pick-and-transform-options-do)
- [59: How do you handle errors from a fetch?](#59-how-do-you-handle-errors-from-a-fetch)
- [60: How do you forward cookies and headers from the browser to an API during SSR?](#60-how-do-you-forward-cookies-and-headers-from-the-browser-to-an-api-during-ssr)
- [61: What is useCookie?](#61-what-is-usecookie)
- [62: How do middleware functions redirect or stop navigation?](#62-how-do-middleware-functions-redirect-or-stop-navigation)
- [63: How do you protect a set of pages with middleware?](#63-how-do-you-protect-a-set-of-pages-with-middleware)
- [64: What is routeRules?](#64-what-is-routerules)
- [65: How do you set caching per route?](#65-how-do-you-set-caching-per-route)
- [66: How do you keep secrets safe in runtime config?](#66-how-do-you-keep-secrets-safe-in-runtime-config)
- [67: How do you write server middleware?](#67-how-do-you-write-server-middleware)
- [68: What is a server plugin?](#68-what-is-a-server-plugin)
- [69: What are server utils?](#69-what-are-server-utils)
- [70: How do you call an API route from a component?](#70-how-do-you-call-an-api-route-from-a-component)
- [71: What is Nitro storage?](#71-what-is-nitro-storage)
- [72: Why does useState keep state across SSR and the browser?](#72-why-does-usestate-keep-state-across-ssr-and-the-browser)
- [73: How do you set up useState with a key so two places share one value?](#73-how-do-you-set-up-usestate-with-a-key-so-two-places-share-one-value)
- [74: What is the Nuxt payload?](#74-what-is-the-nuxt-payload)
- [75: How do you add page transitions?](#75-how-do-you-add-page-transitions)
- [76: What causes a hydration mismatch and how do you fix it?](#76-what-causes-a-hydration-mismatch-and-how-do-you-fix-it)
- [77: How do you use ClientOnly?](#77-how-do-you-use-clientonly)
- [78: What do the .client and .server suffixes do?](#78-what-do-the-client-and-server-suffixes-do)
- [79: How do you set a title that depends on fetched data?](#79-how-do-you-set-a-title-that-depends-on-fetched-data)
- [80: What are Nuxt layers?](#80-what-are-nuxt-layers)
- [81: How do you optimize images?](#81-how-do-you-optimize-images)
- [82: How do you add i18n to a Nuxt app?](#82-how-do-you-add-i18n-to-a-nuxt-app)
- [83: How do you test a Nuxt app?](#83-how-do-you-test-a-nuxt-app)
- [84: How do you mock a composable like useFetch in a test?](#84-how-do-you-mock-a-composable-like-usefetch-in-a-test)
- [85: How do you run code only once even when SSR and hydration both run it?](#85-how-do-you-run-code-only-once-even-when-ssr-and-hydration-both-run-it)
- [86: How do you read the incoming request in a composable during SSR?](#86-how-do-you-read-the-incoming-request-in-a-composable-during-ssr)
- [87: How do you cache a server route response?](#87-how-do-you-cache-a-server-route-response)
- [88: How do you use nuxtApp hooks?](#88-how-do-you-use-nuxtapp-hooks)
- [89: How do you handle errors inside part of a page?](#89-how-do-you-handle-errors-inside-part-of-a-page)
- [90: How do you add a sitemap or robots file?](#90-how-do-you-add-a-sitemap-or-robots-file)
- [91: How do you use a headless CMS or Markdown content in Nuxt?](#91-how-do-you-use-a-headless-cms-or-markdown-content-in-nuxt)
- [92: What does the dedupe option do?](#92-what-does-the-dedupe-option-do)
- [93: How do you avoid a second fetch when data is already in the payload?](#93-how-do-you-avoid-a-second-fetch-when-data-is-already-in-the-payload)
- [94: How do you send a form with $fetch?](#94-how-do-you-send-a-form-with-fetch)
- [95: How do you update the page after a change without a full reload?](#95-how-do-you-update-the-page-after-a-change-without-a-full-reload)
- [96: How do you build infinite scroll with useFetch?](#96-how-do-you-build-infinite-scroll-with-usefetch)
- [97: Why is a page slow to start even when the API is fast?](#97-why-is-a-page-slow-to-start-even-when-the-api-is-fast)
- [98: How does the Nitro preset change the build output?](#98-how-does-the-nitro-preset-change-the-build-output)
- [99: How do you check route parameters before a page renders?](#99-how-do-you-check-route-parameters-before-a-page-renders)
- [100: How do you build login with cookies in Nuxt?](#100-how-do-you-build-login-with-cookies-in-nuxt)

### Advanced Questions (101-150)

- [101: Walk through what happens when a user requests a page in SSR mode.](#101-walk-through-what-happens-when-a-user-requests-a-page-in-ssr-mode)
- [102: How does the payload prevent double fetching?](#102-how-does-the-payload-prevent-double-fetching)
- [103: Why is data a shallow ref in Nuxt 4?](#103-why-is-data-a-shallow-ref-in-nuxt-4)
- [104: What does Nuxt 4 do with data when no component uses a useAsyncData key any more?](#104-what-does-nuxt-4-do-with-data-when-no-component-uses-a-useasyncdata-key-any-more)
- [105: What is the difference between the Nitro output for Node and for edge runtimes?](#105-what-is-the-difference-between-the-nitro-output-for-node-and-for-edge-runtimes)
- [106: How would you deploy the same Nuxt app to several platforms?](#106-how-would-you-deploy-the-same-nuxt-app-to-several-platforms)
- [107: How does Vite fit into a Nuxt build?](#107-how-does-vite-fit-into-a-nuxt-build)
- [108: How does route based code splitting work?](#108-how-does-route-based-code-splitting-work)
- [109: What are Nuxt Islands?](#109-what-are-nuxt-islands)
- [110: How do you decide between an island and a normal component?](#110-how-do-you-decide-between-an-island-and-a-normal-component)
- [111: How do isr and swr work in route rules?](#111-how-do-isr-and-swr-work-in-route-rules)
- [112: How do you design a multi tenant app with Nuxt?](#112-how-do-you-design-a-multi-tenant-app-with-nuxt)
- [113: How do you keep runtime config secrets from leaking?](#113-how-do-you-keep-runtime-config-secrets-from-leaking)
- [114: What XSS risks does a Nuxt app have, and how do you reduce them?](#114-what-xss-risks-does-a-nuxt-app-have-and-how-do-you-reduce-them)
- [115: How do you handle a race between navigations and a fetch?](#115-how-do-you-handle-a-race-between-navigations-and-a-fetch)
- [116: What are common root causes of hydration errors that are hard to find?](#116-what-are-common-root-causes-of-hydration-errors-that-are-hard-to-find)
- [117: Why is module level state unsafe on the server?](#117-why-is-module-level-state-unsafe-on-the-server)
- [118: How does useState differ from a Pinia store for SSR?](#118-how-does-usestate-differ-from-a-pinia-store-for-ssr)
- [119: How would you reduce Time to First Byte for an SSR page?](#119-how-would-you-reduce-time-to-first-byte-for-an-ssr-page)
- [120: How do you cut the JavaScript size of a Nuxt app?](#120-how-do-you-cut-the-javascript-size-of-a-nuxt-app)
- [121: What are Lazy components and when do they help?](#121-what-are-lazy-components-and-when-do-they-help)
- [122: How do you move a Nuxt 3 app to Nuxt 4 with less risk?](#122-how-do-you-move-a-nuxt-3-app-to-nuxt-4-with-less-risk)
- [123: What does future.compatibilityVersion do?](#123-what-does-futurecompatibilityversion-do)
- [124: How does keepalive work on a page?](#124-how-does-keepalive-work-on-a-page)
- [125: How do you write a Nuxt module?](#125-how-do-you-write-a-nuxt-module)
- [126: How do you test SSR output?](#126-how-do-you-test-ssr-output)
- [127: How do you debug an error that only happens in production SSR?](#127-how-do-you-debug-an-error-that-only-happens-in-production-ssr)
- [128: How do you add rate limiting to a Nuxt server route?](#128-how-do-you-add-rate-limiting-to-a-nuxt-server-route)
- [129: How do you handle file uploads in a server route?](#129-how-do-you-handle-file-uploads-in-a-server-route)
- [130: How would you fix a page with many sequential fetches that load slowly?](#130-how-would-you-fix-a-page-with-many-sequential-fetches-that-load-slowly)
- [131: A page flickers between the server render and the client render. What do you check?](#131-a-page-flickers-between-the-server-render-and-the-client-render-what-do-you-check)
- [132: How do you handle i18n routes and hreflang tags for SEO?](#132-how-do-you-handle-i18n-routes-and-hreflang-tags-for-seo)
- [133: How do you track production errors?](#133-how-do-you-track-production-errors)
- [134: How would you handle caching in a multi region edge deploy?](#134-how-would-you-handle-caching-in-a-multi-region-edge-deploy)
- [135: What are the trade offs between SSR, SSG and SPA mode?](#135-what-are-the-trade-offs-between-ssr-ssg-and-spa-mode)
- [136: When would you choose Nuxt over plain Vue?](#136-when-would-you-choose-nuxt-over-plain-vue)
- [137: How do layers interact when two layers define the same file?](#137-how-do-layers-interact-when-two-layers-define-the-same-file)
- [138: How do you implement role based access control?](#138-how-do-you-implement-role-based-access-control)
- [139: How do you add a third party widget that needs the DOM?](#139-how-do-you-add-a-third-party-widget-that-needs-the-dom)
- [140: What does Nuxt's auto import do with name collisions?](#140-what-does-nuxts-auto-import-do-with-name-collisions)
- [141: How do you version an API from Nuxt server routes?](#141-how-do-you-version-an-api-from-nuxt-server-routes)
- [142: How would you run background work from a Nuxt app?](#142-how-would-you-run-background-work-from-a-nuxt-app)
- [143: How do you optimize images with a sized layout to avoid layout shift?](#143-how-do-you-optimize-images-with-a-sized-layout-to-avoid-layout-shift)
- [144: How do you avoid memory leaks in a Nuxt plugin that adds global listeners?](#144-how-do-you-avoid-memory-leaks-in-a-nuxt-plugin-that-adds-global-listeners)
- [145: How does the route key affect re-rendering?](#145-how-does-the-route-key-affect-re-rendering)
- [146: How do you migrate a page from the Options API to script setup?](#146-how-do-you-migrate-a-page-from-the-options-api-to-script-setup)
- [147: How do you structure a large Nuxt 4 project for a team?](#147-how-do-you-structure-a-large-nuxt-4-project-for-a-team)
- [148: How do you handle a page that must always fetch fresh data but still needs SSR?](#148-how-do-you-handle-a-page-that-must-always-fetch-fresh-data-but-still-needs-ssr)
- [149: How do you protect an API from abuse and bad input?](#149-how-do-you-protect-an-api-from-abuse-and-bad-input)
- [150: How would you explain a Nuxt app's request flow to a new team member?](#150-how-would-you-explain-a-nuxt-apps-request-flow-to-a-new-team-member)

---

# Easy Questions (1-50)

## 1: What is Nuxt?

Nuxt is an open source framework built on top of Vue. It adds the parts a real app needs: file-based routing, server rendering, data fetching helpers, auto imports, an API server layer and a build setup. You can use it to build full websites, dashboards and apps.

## 2: How is Nuxt related to Vue?

Vue is the UI library that handles components and reactivity. Nuxt uses Vue under the hood and adds a project structure, a router, rendering modes and a server on top. Everything you write in a Nuxt page or component is still Vue code.

## 3: What rendering modes does Nuxt support?

Nuxt can render pages on the server for each request (SSR), build them as static HTML files ahead of time (SSG or prerendering), or run only in the browser as a single page app (SPA mode with `ssr: false`). You can also mix these per route with `routeRules`, so some pages are static and others are rendered on demand.

## 4: How do you create a new Nuxt project?

Run the project starter with the Nuxt CLI, which is called `nuxi`:

```bash
npx nuxi@latest init my-app
cd my-app
npm install
npm run dev
```

The starter creates the project folders and a `nuxt.config.ts` file.

## 5: What does the app directory hold in Nuxt 4?

In Nuxt 4 most of your front end code lives in an `app/` folder. It holds `app/app.vue`, `app/pages`, `app/components`, `app/composables`, `app/layouts`, `app/middleware`, `app/plugins` and `app/utils`. The `server/` folder, `public/` and `nuxt.config.ts` stay at the project root.

## 6: What is the purpose of nuxt.config.ts?

It is the main config file for the project. You use it to set modules, global CSS, runtime config, route rules, app head defaults and build options. The file uses the `defineNuxtConfig` helper, which gives you types and autocomplete.

```ts
export default defineNuxtConfig({
  compatibilityDate: "2025-07-15",
  modules: ["@pinia/nuxt"],
  css: ["~/assets/main.css"],
});
```

## 7: How does file-based routing work in Nuxt?

Each `.vue` file in `app/pages/` becomes a route. The file path gives the URL, so `app/pages/about.vue` serves `/about` and `app/pages/blog/index.vue` serves `/blog`. You do not write route config by hand for simple cases.

## 8: How do you create a dynamic route in Nuxt?

Put the parameter in square brackets in the file name. The file `app/pages/posts/[id].vue` matches `/posts/1`, `/posts/abc` and so on. You read the value with `useRoute()`.

```vue
<script setup lang="ts">
const route = useRoute();
const id = route.params.id;
</script>
```

## 9: How do you create a catch-all route?

Use three dots inside the brackets. The file `app/pages/docs/[...slug].vue` matches `/docs/a`, `/docs/a/b/c` and so on. The matched parts are in `route.params.slug` as an array.

## 10: How do you create nested routes?

Create a folder with a `.vue` file of the same name, then put child pages inside the folder. For example, `app/pages/users.vue` acts as the parent and its children live in `app/pages/users/[id].vue`. The parent file must render a `<NuxtPage />` where the child should appear.

## 11: What is app.vue and when do you use it?

`app/app.vue` is the root component of the app. If you do not have a `pages/` folder, Nuxt renders `app.vue` directly. If you do have pages, `app.vue` is the place for things shared by every page, such as a layout wrapper, and it should render `<NuxtLayout>` and `<NuxtPage>`.

## 12: What do NuxtPage and NuxtLayout do?

`<NuxtPage />` renders the matched page for the current route. `<NuxtLayout />` wraps that page in a layout component, such as the default layout. Together they form the usual `app.vue` template:

```vue
<template>
  <NuxtLayout>
    <NuxtPage />
  </NuxtLayout>
</template>
```

## 13: How do layouts work in Nuxt?

Layouts are Vue files in `app/layouts/`. The `default.vue` file is used when a page does not set another layout. A layout renders a `<slot />` where the page goes, so a header and footer can wrap every page. A page picks a different layout with `definePageMeta({ layout: 'admin' })`.

## 14: How are components registered in Nuxt?

Nuxt auto imports every component in `app/components/`, so you use it in a template without an import statement. The component name comes from its path. The file `components/base/Button.vue` becomes `<BaseButton />`. You can still import a component by hand if you prefer.

## 15: Which things are auto imported in Nuxt?

Nuxt auto imports components, composables (files in `composables/`), utilities from `utils/`, and many built in helpers such as `useRoute`, `useRouter`, `useFetch`, `useState`, `useHead` and `navigateTo`. You can use them in any file without writing an import line. This is why a Nuxt page often has no imports at the top.

## 16: How do you move between pages?

Use `<NuxtLink to="/about">` for links in a template. It renders a normal `<a>` tag, and it prefetches the target page when the link is visible, so navigation is fast. In code, use `navigateTo('/about')`, which works in components, middleware and server code.

## 17: How do you read route parameters and query strings?

Call `useRoute()` inside a component or composable. Parameters are in `route.params`, and query string values are in `route.query`. For `/search?q=nuxt` you read `route.query.q`.

## 18: How do you navigate in code with the router?

Call `useRouter()` to get the router instance, then use `push` or `replace`:

```ts
const router = useRouter();
await router.push("/dashboard");
await router.replace({ path: "/login", query: { next: "/dashboard" } });
```

`push` adds a history entry and `replace` swaps the current one.

## 19: What is the difference between the public folder and the assets folder?

Files in `public/` are copied as they are and served from the site root. A file at `public/robots.txt` is served at `/robots.txt`, and the URL never changes. Files in `assets/` are processed by the build tool, so you import them in code and Vite can hash the file name and optimize it.

## 20: How do you set the page title and meta tags?

Use the `useHead` composable for general head tags and `useSeoMeta` for SEO tags. Both accept reactive values, so the title can change with fetched data.

```vue
<script setup lang="ts">
useSeoMeta({
  title: "My blog",
  description: "Articles about web development",
  ogTitle: "My blog",
});
</script>
```

## 21: What does definePageMeta do?

`definePageMeta` sets metadata for a single page. The most common options are `layout`, which picks the layout, and `middleware`, which runs route middleware before the page loads. It is a compiler macro, so you call it at the top of a page's `<script setup>` and it does not need an import.

## 22: What is a Nuxt plugin and how do you write one?

A plugin is a file in `app/plugins/` that runs when the app starts. You use `defineNuxtPlugin` and can add helpers to the app with `provide`. Nuxt runs each plugin once for each app instance, so it is a good place for setup code.

```ts
export default defineNuxtPlugin(() => {
  return {
    provide: {
      formatDate: (value: Date) => value.toISOString().slice(0, 10),
    },
  };
});
```

In a component, you then call `useNuxtApp().$formatDate(new Date())`.

## 23: What is route middleware?

Route middleware is a function that runs before a route renders. Named middleware lives in `app/middleware/` and you enable it per page with `definePageMeta`. Global middleware has a `.global.ts` suffix and runs on every route change. Middleware can return `navigateTo()` to redirect or `abortNavigation()` to stop the navigation.

## 24: Which commands do you use during development and for production builds?

Run `npm run dev` (which runs `nuxi dev`) to start the dev server with hot reload. Run `nuxi build` to create a production build in `.output/`. Run `nuxi preview` to test that build locally. The exact script names depend on what your starter put in `package.json`.

## 25: What does nuxi generate do?

`nuxi generate` builds the site and prerenders every route it can find into plain HTML files. The result can be hosted on any static file server. You use it for sites whose content does not change between requests, such as a documentation site or a marketing site.

## 26: How do you fetch data in a page?

Use the `useFetch` composable. It calls an API and returns reactive refs such as `data`, `pending` and `error`. Nuxt runs the request on the server during the first render, then passes the result to the browser, so the client does not fetch it again.

```vue
<script setup lang="ts">
const { data: posts, pending, error } = await useFetch("/api/posts");
</script>
```

## 27: What is the difference between $fetch and useFetch?

`$fetch` is a plain HTTP helper that works everywhere, including event handlers and the browser. It does not know about the page lifecycle. `useFetch` wraps `$fetch` for use in components. It caches the result, shares state during SSR, and gives you reactive `data`, `pending` and `error` values.

Use `useFetch` for data a page needs to render. Use `$fetch` for actions such as submitting a form in response to a click.

## 28: What is the server folder used for?

The `server/` folder holds the backend part of the app, which Nuxt runs with Nitro. `server/api/` contains API routes, `server/routes/` contains routes without the `/api` prefix, `server/middleware/` runs on every server request, and `server/utils/` holds helpers that are auto imported on the server. Code in this folder never reaches the browser.

## 29: How do you write an API route?

Create a file in `server/api/` and export a handler made with `defineEventHandler`. The file name sets the path and the method. The file `server/api/hello.get.ts` handles `GET /api/hello`.

```ts
export default defineEventHandler(() => {
  return { message: "Hello from Nuxt" };
});
```

Returned objects are sent as JSON.

## 30: How do you read query parameters and a request body in an API route?

Use `getQuery(event)` for query string values and `await readBody(event)` for a JSON body. Both helpers are auto imported in `server/`. The `event` object is the handler's argument.

```ts
export default defineEventHandler(async (event) => {
  const { page } = getQuery(event);
  const body = await readBody(event);
  return { page, body };
});
```

## 31: What is useState and why use it instead of ref?

`useState` creates a reactive value that is shared by all components that use the same key, and it survives from the server to the browser during SSR. A plain `ref` at module level is shared across requests on the server, which is a bug. Use `useState('count', () => 0)` for state that must be shared and kept in sync with the server render.

## 32: What is the ClientOnly component?

`<ClientOnly>` renders its slot only in the browser. Server output shows the `<template #fallback>` content instead. Use it for widgets that rely on `window`, such as a chart library or a map. It also helps avoid hydration mismatches in those parts of the page.

## 33: How do you show a loading state while data loads?

`useFetch` returns a `pending` ref that is `true` while the request runs. In the template you can show a placeholder with `v-if="pending"` and the data with `v-else`. You can also use `status` to check whether the request is `idle`, `pending`, `success` or `error`.

## 34: How do you handle a 404 or other error page?

Create `app/error.vue` for the app wide error page. It receives an `error` prop with the status code and message. You can throw an error with `createError({ statusCode: 404, statusMessage: 'Not Found' })` on a page, or call `showError()` to show the error page right away.

## 35: How do you read runtime config?

Define values in the `runtimeConfig` section of `nuxt.config.ts`. Keys outside `public` are only available on the server, and keys inside `public` are available in the browser too. Read them with `useRuntimeConfig()`. You can override a value with an environment variable such as `NUXT_PUBLIC_API_BASE`.

```ts
export default defineNuxtConfig({
  runtimeConfig: {
    apiSecret: "",
    public: { apiBase: "/api" },
  },
});
```

## 36: What are import.meta.client and import.meta.server?

They are boolean flags that tell you where the code is running. `import.meta.client` is `true` in the browser, and `import.meta.server` is `true` during server rendering and in server code. `import.meta.dev` is `true` in development. Nuxt removes the branch that does not apply during the build, so these flags are better than checking `window` yourself.

## 37: What is hydration?

Hydration is the step where Vue takes the HTML that the server sent and attaches event listeners and reactive state to it in the browser. The page is visible before hydration, but buttons only work after it finishes. Nuxt uses the payload it sent with the HTML, so the browser does not repeat the data requests.

## 38: How do you add a Nuxt module?

Install the package with npm and add its name to the `modules` array in `nuxt.config.ts`. Modules add features such as state libraries, UI kits, image handling or SEO tools. Each module can also take its own options in the same config file.

```ts
export default defineNuxtConfig({
  modules: ["@pinia/nuxt", "@nuxt/image"],
});
```

## 39: How do you add global CSS?

Put the stylesheet in the project and list it under the `css` key in `nuxt.config.ts`. Nuxt adds it to every page. You can use a path with an alias, such as `'~/assets/main.css'`, or a package name, such as `'@unocss/reset/tailwind.css'`.

## 40: How do you add a state library such as Pinia?

Install `pinia` and `@pinia/nuxt`, then add `'@pinia/nuxt'` to `modules`. Define stores in the `stores/` folder with `defineStore`, and Nuxt auto imports them. Pinia state works with SSR because the module sends the store state to the browser.

## 41: How do you write a composable?

A composable is a function that reuses reactive logic. Put it in `app/composables/` with a name that starts with `use`, such as `useCounter.ts`. Nuxt auto imports it, so any component can call it.

```ts
export const useCounter = () => {
  const count = useState("counter", () => 0);
  const increment = () => count.value++;
  return { count, increment };
};
```

## 42: How do you pick a layout for one page?

Set the `layout` key in `definePageMeta`. The page `app/pages/admin/index.vue` with `definePageMeta({ layout: 'admin' })` uses `app/layouts/admin.vue`. You can also set `layout: false` to render the page with no layout at all.

## 43: What changed in the folder layout between Nuxt 3 and Nuxt 4?

Nuxt 4 moves app code into the `app/` directory, so `pages/`, `components/`, `layouts/`, `composables/`, `middleware/` and `plugins/` are now inside it. The `server/` folder and `public/` stay in the root. This keeps app code and server code apart and makes the project easier to read. Nuxt 4 can still use the old layout if you set the source directory in the config.

## 44: What is Nitro?

Nitro is the server engine inside Nuxt. It runs the `server/` folder, handles the SSR request and builds the output for a target platform. Nitro also powers the built in storage and caching, and it can produce output for Node.js servers, serverless functions and edge runtimes.

## 45: How do you use environment variables with Nuxt?

Nuxt reads environment variables that match the runtime config keys. The variable `NUXT_API_SECRET` sets `runtimeConfig.apiSecret`, and `NUXT_PUBLIC_API_BASE` sets `runtimeConfig.public.apiBase`. You set these when you start the server, so you do not need to rebuild the app to change them.

## 46: What is the .nuxt folder?

`.nuxt/` is generated by Nuxt during development and build. It holds the types, generated imports and the Vue app entry. You should not edit it by hand, and you should not commit it to git. Nuxt creates it again when you run the dev server.

## 47: What is Nuxt DevTools?

Nuxt DevTools is a panel that shows in the browser during development. It lists routes, components, composables, modules, the payload and the server routes. It is enabled by default in development, and you can turn it off with `devtools: { enabled: false }` in `nuxt.config.ts`.

## 48: Does Nuxt support TypeScript?

Yes. Nuxt creates a `tsconfig.json` that extends generated types, so auto imports, route names and runtime config keys have types. You can write `.vue` files with `<script setup lang="ts">`, and you can write server handlers in `.ts` files. Run `nuxi typecheck` to check the types, if the command is set up in your project.

## 49: How do you show a custom head section for all pages?

Set default head values in `app.head` in `nuxt.config.ts`. These apply to every page. A page can overwrite a value by calling `useHead` or `useSeoMeta`, which keeps the common defaults in one place.

```ts
export default defineNuxtConfig({
  app: {
    head: {
      htmlAttrs: { lang: "en" },
      meta: [
        { name: "viewport", content: "width=device-width, initial-scale=1" },
      ],
    },
  },
});
```

## 50: What is the difference between a page and a component?

A page is a `.vue` file in `app/pages/` that Nuxt maps to a URL. A component is a reusable `.vue` file in `app/components/` that you place inside a page or another component. Pages get route features such as `definePageMeta`, middleware and layouts. Components do not map to a URL.

---

# Moderate Questions (51-100)

## 51: How is useFetch different from useAsyncData?

`useFetch` is a shortcut for the common case: it takes a URL, calls `$fetch` for you and handles the request key. `useAsyncData` takes any async function, so you can call a database, an SDK or several requests and combine the results. Use `useAsyncData` when the data does not come from a single URL call.

```ts
const { data } = await useAsyncData("user", () => $fetch(`/api/users/${id}`));
```

## 52: What does the key option do?

The key identifies the cached result. Nuxt uses it to share the data between the server render and the browser, and to avoid fetching the same data twice. If you do not pass a key to `useAsyncData`, Nuxt makes one from the file and line, but an explicit key is clearer and easier to refresh later. Two calls with the same key share one cache entry.

## 53: What is useLazyFetch?

`useLazyFetch` works like `useFetch`, but it does not block navigation. The page renders right away with `pending` set to `true`, and the data arrives later. The `await` is not needed. Use it for data that is not needed for the first paint, such as a sidebar list.

## 54: What does server false do in useFetch?

`server: false` makes the request run only in the browser. The server skips it during SSR, and the page shows the loading state until the browser request finishes. Use it for data that depends on the browser, such as data stored in local storage, or data you do not want to block the server render.

## 55: Why use the default option?

`default` gives `data` a starting value before the request finishes, so templates do not have to handle `null`. It takes a function, such as `default: () => []`. A function is better than a plain value for objects and arrays, because each call gets a new value and the object is not shared between components.

## 56: How do you refresh data that was already fetched?

Call `refresh()` from the object returned by `useFetch` or `useAsyncData`. It runs the same request again and updates `data`. For a fetch that did not run on load, call `execute()` instead. To refresh some other fetch that shares the same key, call `refreshNuxtData('key')`.

## 57: How do you refetch when a reactive value changes?

Pass a reactive URL, such as a computed ref or a function that returns the URL. When the values it reads change, Nuxt runs the request again. For example, `useFetch(() => `/api/posts?page=${page.value}`)` fetches a new page whenever `page` changes. Use the `watch` option if you need to control which values trigger a refetch.

## 58: What do the pick and transform options do?

`pick` keeps only the listed fields in `data`, which reduces the payload that is sent from the server to the browser. `transform` runs a function on the result after it arrives, which is useful for mapping the API shape to the shape your UI needs. Both run before the data is stored.

```ts
const { data: names } = await useFetch("/api/users", {
  pick: ["id", "name"],
  transform: (users) => users.map((u) => u.name),
});
```

## 59: How do you handle errors from a fetch?

Both composables return an `error` ref, which is `null` when the request works. Show a message in the template when `error` is set. To stop the page and show the error page, you can throw with `createError` or call `showError(error.value)`. Note that a fetch error does not stop the page unless you do one of these things.

## 60: How do you forward cookies and headers from the browser to an API during SSR?

During SSR the request comes from the server, so the browser's cookies are not sent to your API by default. Use `useRequestHeaders(['cookie'])` and pass the result as the `headers` option. The helper `useRequestFetch()` also forwards the headers from the current request when you call an internal API.

```ts
const headers = useRequestHeaders(["cookie"]);
const { data } = await useFetch("/api/me", { headers });
```

## 61: What is useCookie?

`useCookie` gives you a reactive ref that reads and writes a cookie, on both the server and the browser. Setting `.value` updates the cookie. Pass options such as `maxAge`, `path` or `sameSite`. It is a simple way to store a session token or a theme choice that the server should also see.

## 62: How do middleware functions redirect or stop navigation?

Route middleware can return `navigateTo('/login')` to send the user to another route, or `abortNavigation()` to cancel the current navigation. If it returns nothing, the navigation continues. Middleware receives `to` and `from` route objects, so it can check the target URL before it runs.

## 63: How do you protect a set of pages with middleware?

Create a named middleware file, such as `app/middleware/auth.ts`, and check the user state inside it. Add `middleware: 'auth'` in `definePageMeta` on each protected page. Client middleware alone is not real security, because the browser can be changed, so the API routes must check the session too.

```ts
export default defineNuxtRouteMiddleware(() => {
  const user = useState<{ id: string } | null>("user");
  if (!user.value) {
    return navigateTo("/login");
  }
});
```

## 64: What is routeRules?

`routeRules` is a section of `nuxt.config.ts` that sets behavior by URL pattern. You can use it for redirects, headers, caching, prerendering and SSR settings. It is a single place for the rules, so you do not need a server file per URL.

```ts
export default defineNuxtConfig({
  routeRules: {
    "/": { prerender: true },
    "/old-page": { redirect: "/new-page" },
    "/admin/**": { ssr: false },
  },
});
```

## 65: How do you set caching per route?

Use the `swr` option in `routeRules` to serve a cached response while it refreshes in the background. The value is the number of seconds, such as `'/blog/**': { swr: 3600 }`. Use `isr` for incremental static regeneration on platforms that support it, or `cache` with options for a server handler. Each option depends on the hosting platform.

## 66: How do you keep secrets safe in runtime config?

Keep secrets outside the `public` key. Only keys under `runtimeConfig.public` go into the browser bundle, and everything else stays on the server. Set the secret values as environment variables on the server, such as `NUXT_API_SECRET`. Never put a secret in a `public` key or in a value that a component reads.

## 67: How do you write server middleware?

Put a file in `server/middleware/` and export a `defineEventHandler`. It runs for every server request before the route handler. You can use it to add headers, log requests or check a token. Return nothing to continue, or return a response to stop the request.

```ts
export default defineEventHandler((event) => {
  console.log(getRequestURL(event).pathname);
});
```

## 68: What is a server plugin?

A server plugin is a file in `server/plugins/` that runs once when the Nitro server starts. It is the place for work such as connecting to a database, setting up a client or registering hooks. It runs in the server only, so it is not part of the browser bundle.

## 69: What are server utils?

Helpers in `server/utils/` are auto imported in server routes and middleware. Use them to share code such as database helpers or auth checks. They are not sent to the browser, so they can use server only libraries. Export a function with a clear name and import it by name where you need it, if your project prefers explicit imports.

## 70: How do you call an API route from a component?

Pass the path to `useFetch`, for example `useFetch('/api/posts')`. Nuxt calls the handler directly during SSR and uses an HTTP request in the browser. For a click action, call `$fetch('/api/posts', { method: 'POST', body })` in a handler function.

## 71: What is Nitro storage?

Nitro storage is a key value API. You get a storage object with `useStorage()` and read or write values by key. The backing driver can be memory, the file system, Redis or a cloud store, which you set in the Nitro config. It is a simple way to keep small data without adding a database.

```ts
const storage = useStorage("cache");
await storage.setItem("last-run", new Date().toISOString());
```

## 72: Why does useState keep state across SSR and the browser?

During SSR, Nuxt stores the `useState` values in the payload that it sends with the HTML. The browser reads the payload when the app starts, so the state starts with the same value the server used. This avoids a mismatch and removes the need for a second request.

## 73: How do you set up useState with a key so two places share one value?

Give the same key to each call. Both `useState('theme', () => 'light')` calls read and write the same value, even in separate components. Use a clear, unique key, because two unrelated calls with the same key will share the value by accident.

## 74: What is the Nuxt payload?

The payload is the data that Nuxt sends with the server rendered HTML. It holds the results of `useFetch` and `useAsyncData` calls and `useState` values. The browser uses it during hydration to skip the requests that already ran on the server. Payload extraction can move the payload into a separate JSON file, which helps caching for static sites.

## 75: How do you add page transitions?

You can set a transition name in `app.vue` on `<NuxtPage>`, or set `pageTransition` per page with `definePageMeta`. The transition uses the Vue `<Transition>` settings, such as `name` and `mode`. The CSS classes that the transition needs are your job to write.

```vue
<template>
  <NuxtPage :transition="{ name: 'fade', mode: 'out-in' }" />
</template>
```

## 76: What causes a hydration mismatch and how do you fix it?

A hydration mismatch happens when the HTML from the server is different from what the browser renders on its first pass. Common causes are `Date.now()`, `Math.random()`, `window` checks in the template, and locale or timezone differences. Fix it by making the first render the same on both sides, by moving browser-only code into `onMounted` or `<ClientOnly>`, or by storing the value in `useState` so both sides read the same data.

## 77: How do you use ClientOnly?

Wrap a component that only works in the browser with `<ClientOnly>`. The server sends the `#fallback` slot, and the component renders after hydration. Use it for maps, charts, rich text editors and anything that reads `window` or `localStorage`.

```vue
<ClientOnly>
  <MapView />
  <template #fallback>
    <p>Loading map...</p>
  </template>
</ClientOnly>
```

## 78: What do the .client and .server suffixes do?

A file named `widget.client.vue` or `plugin.client.ts` is included only in the browser build. A file with `.server` is included only in the server build. This is an easy way to load a browser library without guards in the code. The suffix works for components, plugins and some other files, so check the docs for the file type you use.

## 79: How do you set a title that depends on fetched data?

Pass a computed or reactive value to `useHead` or `useSeoMeta`. When the data arrives, the title updates in the page. Because the data is fetched during SSR, the title in the server HTML is correct, which helps search engines.

```vue
<script setup lang="ts">
const { data: post } = await useFetch(`/api/posts/${id}`);
useSeoMeta({
  title: () => post.value?.title ?? "Post",
});
</script>
```

## 80: What are Nuxt layers?

A layer is a Nuxt project that another project can extend. You list layers under `extends` in `nuxt.config.ts`, and the base layer's pages, components, composables and config are merged in. Layers are useful for sharing a design system or a multi-site setup across projects in one monorepo.

```ts
export default defineNuxtConfig({
  extends: ["../base-layer"],
});
```

## 81: How do you optimize images?

Install `@nuxt/image` and use `<NuxtImg>` or `<NuxtPicture>`. The component resizes, converts formats and adds a `loading="lazy"` attribute, based on the options you pass, such as `width`, `height`, `format` and `sizes`. Set a provider in the module config to use an image CDN, or use the local provider for files in `public/`.

## 82: How do you add i18n to a Nuxt app?

Use the `@nuxtjs/i18n` module. It adds locale based routes such as `/fr/about`, a `useI18n()` composable for translated strings, and a locale switcher pattern. You list the locales and their message files in the module config. The module also helps with `hreflang` tags for SEO.

## 83: How do you test a Nuxt app?

Use Vitest with `@nuxt/test-utils`. The package has a `defineVitestConfig` helper that sets up Nuxt for tests, so component tests can use auto imports and the Nuxt app. Use `mountSuspended` to mount a component inside the Nuxt app with its plugins, and use the `environment: 'nuxt'` setting for component and page tests.

## 84: How do you mock a composable like useFetch in a test?

Use `mockNuxtImport` from `@nuxt/test-utils/runtime`. It replaces an auto imported function in the file under test, such as `useFetch`, with a mock. This keeps the test focused on the component and avoids real network calls. Import the mock before the component so the replacement is in place.

## 85: How do you run code only once even when SSR and hydration both run it?

Wrap the code in `callOnce`. It runs the function a single time for the request, and the result is sent to the browser so it is not run again when the page hydrates. Use it for one time setup such as loading a feature flag or initializing an analytics object.

```ts
await callOnce(async () => {
  const flags = await $fetch("/api/flags");
  useState("flags", () => flags);
});
```

## 86: How do you read the incoming request in a composable during SSR?

Call `useRequestEvent()` to get the current event object on the server. You can read headers, cookies and the client IP from it. In the browser the function returns `undefined`, so check the result before you use it. Use `useRequestURL()` if you only need the requested URL.

## 87: How do you cache a server route response?

Wrap the handler with `defineCachedEventHandler` and set `maxAge` and other options. The response is stored in the Nitro cache for that time. Use it for expensive calls to an external API. Use `defineCachedFunction` when you only want to cache one function that the handler calls.

```ts
export default defineCachedEventHandler(
  async () => {
    return await $fetch("https://api.example.com/items");
  },
  { maxAge: 60 },
);
```

## 88: How do you use nuxtApp hooks?

Call `useNuxtApp().hook('name', callback)` to run code at a point in the app lifecycle. Common hook names include `app:mounted` when the app mounts in the browser and `page:finish` when a page finishes rendering. Nuxt also lets you call hooks from plugins, so you can add behavior in one place.

```ts
const nuxtApp = useNuxtApp();
nuxtApp.hook("app:mounted", () => {
  console.log("App mounted");
});
```

## 89: How do you handle errors inside part of a page?

Wrap the part with `<NuxtErrorBoundary>`. If a child component throws during render or in an event handler, the boundary shows its `#error` slot and the rest of the page keeps working. This is useful for a widget that can fail without taking down the whole page.

## 90: How do you add a sitemap or robots file?

Use the `@nuxtjs/sitemap` and `@nuxtjs/robots` modules, which generate `/sitemap.xml` and `/robots.txt` from your routes and config. You can also add a static `robots.txt` to the `public/` folder for a simple case. Check the module docs for the options that match your setup.

## 91: How do you use a headless CMS or Markdown content in Nuxt?

The `@nuxt/content` module reads Markdown, YAML and JSON files and provides a query API for them. You can list and filter content in a page, and the module creates routes from the content folders. Other teams use a headless CMS through `useFetch` calls to its API, with the same pattern for caching and error handling.

## 92: What does the dedupe option do?

`dedupe` controls what happens when the same request starts again while the first one is still running. With `'cancel'`, the earlier request is cancelled and the newer one is used. With `'defer'`, the new call waits for the running request and reuses its result. Use it to avoid duplicate requests when a user clicks or types quickly.

```ts
const { data } = await useFetch("/api/search", {
  query: { q: term },
  dedupe: "cancel",
});
```

## 93: How do you avoid a second fetch when data is already in the payload?

Use the `getCachedData` option. It takes a function that returns the cached value for the key, or `undefined` to fetch again. A common pattern checks `nuxtApp.payload.data[key]` first, which holds the data from SSR, and then the static data for prerendered pages.

## 94: How do you send a form with $fetch?

Call `$fetch` inside a submit handler with the method and body. Show a loading state while it runs and handle errors with `try` and `catch`. After a successful submit, refresh the data that the page shows, or navigate to another page with `navigateTo`.

```ts
async function submit() {
  try {
    await $fetch("/api/contact", { method: "POST", body: form });
    await navigateTo("/thanks");
  } catch (err) {
    errorMessage.value = "Could not send the form";
  }
}
```

## 95: How do you update the page after a change without a full reload?

Call `refreshNuxtData('posts')` or `refresh()` after the change, so the page fetches the list again. To show the change before the server confirms it, update the local value first (optimistic update) and then roll back on error. `clearNuxtData('posts')` removes the cached data so the next read fetches it again.

## 96: How do you build infinite scroll with useFetch?

Keep the page number in a ref and fetch with it in the URL. When the user reaches the bottom, increase the page and append the new items to an array in your own state. Use a `useState` value or a plain ref in the component for the list, because `data` only holds the last response.

## 97: Why is a page slow to start even when the API is fast?

The usual cause is a waterfall, where each fetch waits for the one before it. Start independent requests together with `Promise.all`, or run them as separate `useFetch` calls that Nuxt runs at the same time. Also check for a component that waits on `await` for data it does not need on the first paint, and move that call to `useLazyFetch`.

## 98: How does the Nitro preset change the build output?

A preset tells Nitro which platform the build is for, such as Node.js, Vercel, Netlify or Cloudflare. Set it with `nitro: { preset: 'vercel' }` in `nuxt.config.ts`, or with the `NITRO_PRESET` environment variable during the build. The same code can run on several platforms, but each preset may limit file system and Node.js API use.

## 99: How do you check route parameters before a page renders?

Add a `validate` function to `definePageMeta`. It gets the route and returns `true` if the page should render. If it returns `false`, Nuxt shows a 404 error. Use this for an ID that must be a number, so bad URLs do not reach the page's data fetches.

```ts
definePageMeta({
  validate: (route) => /^\d+$/.test(String(route.params.id)),
});
```

## 100: How do you build login with cookies in Nuxt?

Create a server route, such as `server/api/login.post.ts`, that checks the password and sets a session cookie with `setCookie` and `httpOnly: true`. The browser cannot read an `httpOnly` cookie, which protects it from scripts. Later server routes read the cookie with `getCookie` and check the session, and client middleware only uses the result to route users.

---

# Advanced Questions (101-150)

## 101: Walk through what happens when a user requests a page in SSR mode.

Nitro receives the request and matches it to a route. Vue renders the app on the server, and each `useFetch` or `useAsyncData` call runs and stores its result in the payload. Nuxt serializes the HTML and the payload into the response. In the browser, Vue hydrates the same HTML with the payload, so the page becomes interactive without repeating the requests.

## 102: How does the payload prevent double fetching?

The server saves the result of each keyed fetch and `useState` value in the payload. When the browser starts, Nuxt reads the payload before the first render, so the fetch calls find their data under the same keys and skip the network. Keys must match on both sides, which is why a key that depends on random or time values causes a double fetch.

## 103: Why is data a shallow ref in Nuxt 4?

A shallow ref only tracks changes to the `.value` itself, not to nested fields. Nuxt 4 uses this by default because most API data is read, not edited in place, and deep tracking of large responses costs memory and CPU. If you change a nested field, replace the whole value, or set up the state in a way that makes the update visible to Vue.

## 104: What does Nuxt 4 do with data when no component uses a useAsyncData key any more?

Nuxt 4 removes the data for a key once the last component that uses it unmounts. This stops the cache from growing as the user moves through pages. The side effect is that going back to a page fetches again, unless the data is cached in `useState` or the key is still in use by another mounted component.

## 105: What is the difference between the Nitro output for Node and for edge runtimes?

A Node preset builds a server that can use the file system, Node APIs and long running processes. An edge runtime has limits: there is no full Node.js API, the process starts per request, and the file system is missing or read only. You need to move caching and storage into services such as a KV store and avoid Node only libraries when you target the edge.

## 106: How would you deploy the same Nuxt app to several platforms?

Keep the code the same and change only the Nitro preset, with `NITRO_PRESET` or the `nitro.preset` setting. Then check each platform's limits, such as the function time limit, the file system, and whether Node APIs exist. Use `runtimeConfig` for the values that change between environments, so the build does not need to change.

## 107: How does Vite fit into a Nuxt build?

Nuxt uses Vite to build the client code and the Vue templates, and it passes the server code to Nitro. You can change the Vite setup with the `vite` key in `nuxt.config.ts`, for example to add a plugin or change the build target. The Vite options apply to the client build and the dev server, so check which part of the build an option affects.

## 108: How does route based code splitting work?

Each page file becomes its own chunk, so the browser only downloads the JavaScript for the page it shows. Components used on a page are also split when you use the `Lazy` prefix, such as `<LazyHeavyChart />`. The `Lazy` version loads the component when it is rendered, and you can add a `v-if` to delay it until the user needs it.

## 109: What are Nuxt Islands?

An island is a component that renders on the server and sends only its HTML to the browser, with no client side JavaScript for that part. You create it with a `.island.vue` file and render it with `<NuxtIsland name="..." />`. Islands suit parts of a page that do not need interaction, such as a footer built from a CMS. Interactive parts stay as normal components.

## 110: How do you decide between an island and a normal component?

Use an island when a part of the page is mostly static and it does not need JavaScript in the browser, because the bundle size is smaller. Use a normal component when the part needs state, events or browser APIs. An island can still fetch its own data on the server, so the page keeps its content even when the client code is small.

## 111: How do isr and swr work in route rules?

`swr` serves the cached HTML at once and regenerates it in the background after the set number of seconds. `isr` does a similar job but is handled by the hosting platform, so the cache is kept on the edge and stored between deployments. Both reduce server load. Set them only for content that can be a little stale, such as a blog post list.

## 112: How do you design a multi tenant app with Nuxt?

Pick a tenant from the host name or the path in middleware, and store it in `useState` or in a request context, so every fetch sends the tenant ID. Keep tenant specific config in the runtime config or in a database, and never let a tenant ID from the browser pick the data without a check on the server. Use layers to share code between tenants and keep each tenant's theme in its own layer.

## 113: How do you keep runtime config secrets from leaking?

Only put values that the browser needs in `runtimeConfig.public`, because that object is sent to the browser. Keep secrets under the root of `runtimeConfig` and read them only in server code. Review the payload and the rendered HTML during security checks, because a value read in a component can end up in the payload by accident.

## 114: What XSS risks does a Nuxt app have, and how do you reduce them?

The main risk is `v-html` with user content, because it inserts raw HTML. Sanitize the content on the server or with a library such as DOMPurify before you render it. Vue escapes text in normal `{{ }}` bindings, so keep to that where you can. Also set a Content Security Policy header in `routeRules` or in a server middleware.

## 115: How do you handle a race between navigations and a fetch?

If the user moves to another page while a fetch is running, the old result can land in the new page. Give the fetch a key that changes with the route, or use `dedupe: 'cancel'` so the earlier request stops. Watch the reactive params in the URL, so the fetch restarts when the input changes instead of mixing the results.

## 116: What are common root causes of hydration errors that are hard to find?

Watch for differences between server and browser: a locale or time zone formatting a date, a browser extension that changes the DOM, a `v-if` on `window`, and a random ID made during render. Also check for HTML that the browser fixes on its own, such as a `<p>` that contains a `<div>`. Fix the cause in the template so both sides render the same markup.

## 117: Why is module level state unsafe on the server?

A module variable is created once per server process, so every request shares it. One user's data can then appear in another user's response. Put request specific data in `useState`, which Nuxt keeps per request during SSR, or in a value created inside a function.

```ts
// Unsafe on the server: shared by all requests
let currentUser = null;

// Safe: stored per request during SSR
const currentUserState = useState("currentUser", () => null);
```

## 118: How does useState differ from a Pinia store for SSR?

`useState` is a small shared value that Nuxt sends in the payload, so it fits a few values such as a theme or a user object. A Pinia store is a fuller state layer with actions and getters, and the Pinia module also handles SSR state. Use `useState` for simple shared values and a store when the state has logic that many parts of the app use.

## 119: How would you reduce Time to First Byte for an SSR page?

Measure first, using server timing logs or the platform's metrics. Cache responses that do not change per user, with `routeRules` or `defineCachedEventHandler`. Run independent fetches in parallel, and move slow calls to `useLazyFetch` so they do not block the response. Place the server near the users or the database, because network distance often dominates.

## 120: How do you cut the JavaScript size of a Nuxt app?

Move browser only code into `.client` components, use `Lazy` components for heavy parts, and choose smaller libraries. Check the bundle with a visualizer plugin added through the Vite config, and remove unused packages. Use islands for static parts of a page so their code stays on the server.

## 121: What are Lazy components and when do they help?

A component used with the `Lazy` prefix, such as `<LazyChart />`, is loaded on demand. Nuxt puts its code in a separate chunk and loads the chunk when the component is first rendered. This helps when the component is big and is not visible on the first screen, such as a modal or a chart below the fold.

## 122: How do you move a Nuxt 3 app to Nuxt 4 with less risk?

Update to the latest Nuxt 3 release first, and fix the warnings it shows. Then set `future.compatibilityVersion: 4` in `nuxt.config.ts` to turn on the Nuxt 4 behavior and test the app. Move the folders into `app/`, then update the data fetching code where the shallow refs change how data is read. Run the tests and check the SSR pages in staging before the final upgrade.

## 123: What does future.compatibilityVersion do?

It enables the behavior of a newer Nuxt major version on the current release, without you having to upgrade the whole project in one step. Setting it to `4` on Nuxt 3 turns on Nuxt 4 defaults, such as the new folder layout and the data fetching behavior. This lets a team test the changes in a branch before they move to the new major version.

## 124: How does keepalive work on a page?

Setting `keepalive: true` in `definePageMeta` keeps the page component in memory when the user navigates away. Returning to the page shows the same state, such as form input or scroll position, without running the setup again. Use it for pages that the user goes back to often, and watch the memory use when many pages are kept.

## 125: How do you write a Nuxt module?

Use `defineNuxtModule` from `@nuxt/kit`. In `setup`, you register parts of the app with helpers such as `addPlugin`, `addComponent`, `addImports` and `addServerHandler`, and resolve file paths with `createResolver`. The module can also take options and add them to the runtime config.

```ts
import { defineNuxtModule, addPlugin, createResolver } from "@nuxt/kit";

export default defineNuxtModule({
  meta: { name: "my-module" },
  setup(options, nuxt) {
    const resolver = createResolver(import.meta.url);
    addPlugin(resolver.resolve("./runtime/plugin"));
  },
});
```

## 126: How do you test SSR output?

Test the server render by requesting the route and checking the HTML, or use `@nuxt/test-utils` with its `setup` and `$fetch` helpers to start a real build and call the pages. This catches problems that component tests miss, such as a missing payload, a wrong title or a server only error. Keep these tests few and slow, and keep most logic tests fast.

## 127: How do you debug an error that only happens in production SSR?

Check the server logs first, because the error page hides the stack trace. Turn on source maps for the build, and add a server plugin or a Nitro error hook that logs the request path and the user ID. Reproduce the request locally with `nuxi preview` using the same environment variables, since missing runtime config is a common cause.

## 128: How do you add rate limiting to a Nuxt server route?

Write a server middleware that counts requests per IP or per token in Nitro storage, and returns a 429 status with `setResponseStatus` when the limit is reached. Use a shared store such as Redis when the app runs on several instances, because memory storage is per process. Put the limit in config so you can change it per route.

## 129: How do you handle file uploads in a server route?

Use `readMultipartFormData(event)` from h3 to read the parts of a form upload. Check the file type and size before you save it, and never trust the file name sent by the browser. Store the file in object storage, and save only its key and metadata in your database.

## 130: How would you fix a page with many sequential fetches that load slowly?

Find the chain with the browser network panel or the server logs. Combine calls the server can make together, move the data joins into a single API route, and run the others in parallel. Keep the data the page shows first in `useFetch`, and move the rest to `useLazyFetch` so the page renders sooner.

## 131: A page flickers between the server render and the client render. What do you check?

Check whether the value comes from something different on each side, such as a random number, the current time or a value from local storage. Move that value into `useState` or the payload so both sides use the same data. If the value only exists in the browser, render it after mount with `<ClientOnly>` and a fallback that matches the server output.

## 132: How do you handle i18n routes and hreflang tags for SEO?

Use the i18n module's locale routes, and add `<link rel="alternate" hreflang="...">` tags with `useHead` for each language version of the page. Set the `lang` attribute on the `html` element, and use a canonical link for each page. Check the sitemap so each language URL is listed.

## 133: How do you track production errors?

Use the `app:error` hook or the `vue:error` hook on the client, and send the error with its route and user context to an error service. On the server, a Nitro plugin or a server middleware can catch errors from routes. Avoid sending personal data in the report, and use source maps so the stack traces are readable.

## 134: How would you handle caching in a multi region edge deploy?

Set `swr` or `isr` in `routeRules` for pages that can be a little stale, and use an explicit cache key for each route. Plan how to clear the cache when content changes, using the platform's purge API or a short TTL. Keep the user specific data out of the cached pages, so one user never sees another user's data.

## 135: What are the trade offs between SSR, SSG and SPA mode?

SSR gives fresh content and a fast first paint, but it needs a running server and costs more per request. SSG is cheap and fast to serve, but it only works for pages that do not change between builds. SPA mode is simple to host, but the first paint is slow and search engines see an empty page. Many apps mix them with `routeRules`.

## 136: When would you choose Nuxt over plain Vue?

Choose Nuxt when you need SSR or SEO, file-based routing, a server API in the same project, or a standard way to structure a team's code. Plain Vue with Vite is a good fit for an internal tool or a client-only app that does not need a server. The extra features in Nuxt also mean more conventions to learn.

## 137: How do layers interact when two layers define the same file?

The project's own files override files from the layers it extends, and a layer that extends another can override the base. Components, pages and composables with the same name are replaced, not merged. Check the final list with the Nuxt DevTools or the `.nuxt` generated files, and name files carefully to avoid silent overrides.

## 138: How do you implement role based access control?

Store the user's roles on the server session and check them in each API route, not only in a client middleware. In the client, use a middleware with a `definePageMeta` role setting to hide pages the user cannot use. The browser check is for user experience only, so the server check is what protects the data.

## 139: How do you add a third party widget that needs the DOM?

Load it only in the browser, with a `.client` component or inside `<ClientOnly>`. Create the widget in `onMounted`, and clean it up in `onBeforeUnmount` so it does not leak when the user leaves the page. If the script is loaded from a URL, use `useHead` with `script` tags and `defer`, or load it with `useScript` if your version offers it.

## 140: What does Nuxt's auto import do with name collisions?

If two files export the same name, Nuxt can only auto import one of them, and the other is ignored or gives a warning. Give helpers clear, unique names, or import the one you want explicitly. Check the generated imports in the DevTools if a value is not the one you expect.

## 141: How do you version an API from Nuxt server routes?

Put the versions in folders, such as `server/api/v1/posts.get.ts` and `server/api/v2/posts.get.ts`. Keep the shared logic in `server/utils/` so both versions call the same functions. Remove old versions after the clients move, and document the change in the response shape.

## 142: How would you run background work from a Nuxt app?

A request handler should return quickly, so do not run long jobs inside it. Put the job on a queue or a worker service, and have the Nuxt server store the job status in storage or a database that the client polls. Use Nitro tasks only if your Nitro version supports them and your hosting platform allows long running work.

## 143: How do you optimize images with a sized layout to avoid layout shift?

Give `<NuxtImg>` or `<NuxtPicture>` the `width` and `height` values, or use the `aspect-ratio` CSS on the container. Use `sizes` so the browser picks a smaller image on small screens. Use `loading="lazy"` for images below the fold, and `priority` or eager loading for the main hero image.

## 144: How do you avoid memory leaks in a Nuxt plugin that adds global listeners?

Add the listener in the plugin or in a composable, and remove it when the scope ends. Use `onScopeDispose` in a composable, or `onBeforeUnmount` in a component, to call the removal function. Global listeners on `window` need care, because they live as long as the app unless you remove them.

## 145: How does the route key affect re-rendering?

By default Nuxt keys the page by its route, so going from one post to another post mounts a new page component. If you want the same component to update instead of remount, use a different `key` setup. You can set `key` in `definePageMeta` or on `<NuxtPage>` to control when the component is recreated.

## 146: How do you migrate a page from the Options API to script setup?

Move `data` into `ref` or `useState` calls, `methods` into functions, and `computed` into `computed()`. Replace `this.$route` with `useRoute()`, and use auto imports where the Options API used mixins. Keep one step per page, run the tests after each page, and check the SSR output on each change.

## 147: How do you structure a large Nuxt 4 project for a team?

Use the `app/` layout with feature folders for the code that belongs together, and layers for shared design systems or base config. Keep server code in `server/` with a folder per API area, and keep types next to their code. Document the conventions in the repo, and add tests and lint rules that enforce them.

## 148: How do you handle a page that must always fetch fresh data but still needs SSR?

Use `useFetch` with no `getCachedData` option, so the payload does not hold stale data. Use `routeRules` to turn off swr and caching for that path, with the option your hosting platform supports. Check that the response headers tell the CDN not to cache it.

## 149: How do you protect an API from abuse and bad input?

Validate each request body and query on the server with a schema library, such as Zod or Valibot, and return a 400 status with `createError` when the input is wrong. Add rate limits, check the auth token on each protected route, and set request size limits on the server. Log failed attempts so you can spot abuse.

## 150: How would you explain a Nuxt app's request flow to a new team member?

A request to a page goes to Nitro, which renders the Vue app on the server and writes the payload into the HTML. The browser hydrates the same app with the payload and runs the client code from there. API calls go to `server/api/` routes, which run on the server with access to secrets. Each part has its own place in the repo, so you know where to look for the code that handles each step.
