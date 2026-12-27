# Vue.js Optimization Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions on Vue.js performance: 50 easy, 50 moderate and 50 advanced. The answers target Vue 3.5, which is the current stable line, and Nuxt 4. Where a feature is still experimental or pre-release, the answer says so. Check the official release notes before you rely on a pre-release feature in production.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: Why does performance matter in a Vue app?](#1-why-does-performance-matter-in-a-vue-app)
- [2: What is the difference between a reactive state change and a re-render?](#2-what-is-the-difference-between-a-reactive-state-change-and-a-re-render)
- [3: What does ref() return and why does that matter for speed?](#3-what-does-ref-return-and-why-does-that-matter-for-speed)
- [4: What does reactive() do to nested objects?](#4-what-does-reactive-do-to-nested-objects)
- [5: What is a computed property?](#5-what-is-a-computed-property)
- [6: Why should a computed getter have no side effects?](#6-why-should-a-computed-getter-have-no-side-effects)
- [7: What is the difference between a method and a computed property in a template?](#7-what-is-the-difference-between-a-method-and-a-computed-property-in-a-template)
- [8: What does watch() do?](#8-what-does-watch-do)
- [9: What is the default flush timing for watchers?](#9-what-is-the-default-flush-timing-for-watchers)
- [10: What is the cost of watch with deep set to true?](#10-what-is-the-cost-of-watch-with-deep-set-to-true)
- [11: What does the immediate option do in watch?](#11-what-does-the-immediate-option-do-in-watch)
- [12: What is the v-if directive?](#12-what-is-the-v-if-directive)
- [13: What is the v-show directive?](#13-what-is-the-v-show-directive)
- [14: When should you choose v-if over v-show?](#14-when-should-you-choose-v-if-over-v-show)
- [15: Why must v-for have a key?](#15-why-must-v-for-have-a-key)
- [16: Why is using the array index as a key a problem?](#16-why-is-using-the-array-index-as-a-key-a-problem)
- [17: What does v-once do?](#17-what-does-v-once-do)
- [18: What is v-memo?](#18-what-is-v-memo)
- [19: Give a simple example of v-memo on a list.](#19-give-a-simple-example-of-v-memo-on-a-list)
- [20: What is KeepAlive?](#20-what-is-keepalive)
- [21: Which lifecycle hooks run with KeepAlive?](#21-which-lifecycle-hooks-run-with-keepalive)
- [22: What is defineAsyncComponent?](#22-what-is-defineasynccomponent)
- [23: How do you write a dynamic import in a Vue component?](#23-how-do-you-write-a-dynamic-import-in-a-vue-component)
- [24: What is a route-level lazy load?](#24-what-is-a-route-level-lazy-load)
- [25: How do you lazy load a route in Vue Router?](#25-how-do-you-lazy-load-a-route-in-vue-router)
- [26: What is the difference between a fully eager import and a lazy import?](#26-what-is-the-difference-between-a-fully-eager-import-and-a-lazy-import)
- [27: What is a virtual list?](#27-what-is-a-virtual-list)
- [28: Why does rendering a very long list slow down the page?](#28-why-does-rendering-a-very-long-list-slow-down-the-page)
- [29: What is the difference between a Vue component and a plain function call in a template?](#29-what-is-the-difference-between-a-vue-component-and-a-plain-function-call-in-a-template)
- [30: What does the loading attribute on img do?](#30-what-does-the-loading-attribute-on-img-do)
- [31: What is the Nuxt NuxtImg component?](#31-what-is-the-nuxt-nuxtimg-component)
- [32: What is the Nuxt ClientOnly component?](#32-what-is-the-nuxt-clientonly-component)
- [33: What is server-side rendering in Vue?](#33-what-is-server-side-rendering-in-vue)
- [34: What is hydration?](#34-what-is-hydration)
- [35: What is Nuxt?](#35-what-is-nuxt)
- [36: What is the app directory in Nuxt 4?](#36-what-is-the-app-directory-in-nuxt-4)
- [37: What does useFetch do in Nuxt?](#37-what-does-usefetch-do-in-nuxt)
- [38: Why does the key matter in useAsyncData or useFetch?](#38-why-does-the-key-matter-in-useasyncdata-or-usefetch)
- [39: What is the difference between useFetch and $fetch in Nuxt?](#39-what-is-the-difference-between-usefetch-and-fetch-in-nuxt)
- [40: What is the Vue DevTools?](#40-what-is-the-vue-devtools)
- [41: What does app.config.performance do?](#41-what-does-appconfigperformance-do)
- [42: What is tree shaking?](#42-what-is-tree-shaking)
- [43: What are the Vue compile-time feature flags?](#43-what-are-the-vue-compile-time-feature-flags)
- [44: What is the difference between the full Vue build and the runtime build?](#44-what-is-the-difference-between-the-full-vue-build-and-the-runtime-build)
- [45: What is script setup?](#45-what-is-script-setup)
- [46: Why should you avoid putting every value in a reactive object?](#46-why-should-you-avoid-putting-every-value-in-a-reactive-object)
- [47: What is Object.freeze used for in Vue?](#47-what-is-objectfreeze-used-for-in-vue)
- [48: What does the v-bind shorthand do?](#48-what-does-the-v-bind-shorthand-do)
- [49: How do transitions affect performance?](#49-how-do-transitions-affect-performance)
- [50: What is one quick win for a slow Vue page?](#50-what-is-one-quick-win-for-a-slow-vue-page)

### Moderate Questions (51-100)

- [51: What does shallowRef do?](#51-what-does-shallowref-do)
- [52: When should you use shallowRef instead of ref?](#52-when-should-you-use-shallowref-instead-of-ref)
- [53: What does triggerRef do?](#53-what-does-triggerref-do)
- [54: What does shallowReactive do?](#54-what-does-shallowreactive-do)
- [55: What does markRaw do?](#55-what-does-markraw-do)
- [56: How do you store a Leaflet or Chart.js instance in reactive state?](#56-how-do-you-store-a-leaflet-or-chartjs-instance-in-reactive-state)
- [57: What does toRaw return?](#57-what-does-toraw-return)
- [58: What is the cost of reactivity in a large list of objects?](#58-what-is-the-cost-of-reactivity-in-a-large-list-of-objects)
- [59: How do you reduce re-renders in a parent-child tree?](#59-how-do-you-reduce-re-renders-in-a-parent-child-tree)
- [60: What does defineProps with reactive destructure do in Vue 3.5?](#60-what-does-defineprops-with-reactive-destructure-do-in-vue-35)
- [61: Why do props that are new objects on every render cause extra updates?](#61-why-do-props-that-are-new-objects-on-every-render-cause-extra-updates)
- [62: What is a stable prop reference?](#62-what-is-a-stable-prop-reference)
- [63: How does the scheduler batch updates?](#63-how-does-the-scheduler-batch-updates)
- [64: What does nextTick do?](#64-what-does-nexttick-do)
- [65: What is the cost of a v-for inside a v-for?](#65-what-is-the-cost-of-a-v-for-inside-a-v-for)
- [66: How do you debounce an input that drives an expensive computed property?](#66-how-do-you-debounce-an-input-that-drives-an-expensive-computed-property)
- [67: What is the difference between computed and a watcher for derived data?](#67-what-is-the-difference-between-computed-and-a-watcher-for-derived-data)
- [68: What is the issue with using watch to copy one ref into another?](#68-what-is-the-issue-with-using-watch-to-copy-one-ref-into-another)
- [69: What is onWatcherCleanup in Vue 3.5?](#69-what-is-onwatchercleanup-in-vue-35)
- [70: Why should you stop watchers you no longer need?](#70-why-should-you-stop-watchers-you-no-longer-need)
- [71: What does the once option do on watch?](#71-what-does-the-once-option-do-on-watch)
- [72: What is the Vue 3.5 reactivity system improvement?](#72-what-is-the-vue-35-reactivity-system-improvement)
- [73: What does useTemplateRef do?](#73-what-does-usetemplateref-do)
- [74: How do you avoid a layout thrash when measuring DOM after a change?](#74-how-do-you-avoid-a-layout-thrash-when-measuring-dom-after-a-change)
- [75: What is the cost of an inline function in a template?](#75-what-is-the-cost-of-an-inline-function-in-a-template)
- [76: Should you use a method or an inline handler on a large list?](#76-should-you-use-a-method-or-an-inline-handler-on-a-large-list)
- [77: What is the cost of v-html?](#77-what-is-the-cost-of-v-html)
- [78: How does the key attribute on a component affect performance?](#78-how-does-the-key-attribute-on-a-component-affect-performance)
- [79: What is the cost of mounting a component that is hidden with v-show?](#79-what-is-the-cost-of-mounting-a-component-that-is-hidden-with-v-show)
- [80: How does defineAsyncComponent help with loading states?](#80-how-does-defineasynccomponent-help-with-loading-states)
- [81: What is the Vue 3.5 hydration strategy for async components?](#81-what-is-the-vue-35-hydration-strategy-for-async-components)
- [82: What is the difference between lazy hydration and lazy loading?](#82-what-is-the-difference-between-lazy-hydration-and-lazy-loading)
- [83: What is Suspense in Vue?](#83-what-is-suspense-in-vue)
- [84: Why does a fast navigation sometimes show a flash of the loading component?](#84-why-does-a-fast-navigation-sometimes-show-a-flash-of-the-loading-component)
- [85: How do you preload a route chunk?](#85-how-do-you-preload-a-route-chunk)
- [86: What is the effect of a large global store on route chunks?](#86-what-is-the-effect-of-a-large-global-store-on-route-chunks)
- [87: What does Pinia's storeToRefs do?](#87-what-does-pinias-storetorefs-do)
- [88: How do you reduce the cost of a Pinia store?](#88-how-do-you-reduce-the-cost-of-a-pinia-store)
- [89: What is a getter cache in Pinia?](#89-what-is-a-getter-cache-in-pinia)
- [90: How do you handle many API calls on page load?](#90-how-do-you-handle-many-api-calls-on-page-load)
- [91: What is the cost of a watch on a route param that fetches data?](#91-what-is-the-cost-of-a-watch-on-a-route-param-that-fetches-data)
- [92: What is the difference between useFetch and useLazyFetch in Nuxt?](#92-what-is-the-difference-between-usefetch-and-uselazyfetch-in-nuxt)
- [93: What does the server option on useFetch control in Nuxt?](#93-what-does-the-server-option-on-usefetch-control-in-nuxt)
- [94: What does the getCachedData option do in Nuxt?](#94-what-does-the-getcacheddata-option-do-in-nuxt)
- [95: What is the Nuxt payload?](#95-what-is-the-nuxt-payload)
- [96: What is the Nuxt route rule for caching a page?](#96-what-is-the-nuxt-route-rule-for-caching-a-page)
- [97: What does prerender mean in Nuxt?](#97-what-does-prerender-mean-in-nuxt)
- [98: What does Nuxt's NuxtLink prefetch do?](#98-what-does-nuxts-nuxtlink-prefetch-do)
- [99: How do you keep Nuxt's client bundle small?](#99-how-do-you-keep-nuxts-client-bundle-small)
- [100: What does the Nuxt analyze command do?](#100-what-does-the-nuxt-analyze-command-do)

### Advanced Questions (101-150)

- [101: How does Vue 3.5 track dependencies internally?](#101-how-does-vue-35-track-dependencies-internally)
- [102: What does the version check in the Vue 3.5 reactivity system prevent?](#102-what-does-the-version-check-in-the-vue-35-reactivity-system-prevent)
- [103: What is the cost of a long chain of computed properties?](#103-what-is-the-cost-of-a-long-chain-of-computed-properties)
- [104: How does the scheduler decide when to flush component updates?](#104-how-does-the-scheduler-decide-when-to-flush-component-updates)
- [105: Why does sorting the update queue by component id matter?](#105-why-does-sorting-the-update-queue-by-component-id-matter)
- [106: What is a recursive update and how do you prevent one?](#106-what-is-a-recursive-update-and-how-do-you-prevent-one)
- [107: How does Vue compile a template?](#107-how-does-vue-compile-a-template)
- [108: What are the patch flags in the compiled output?](#108-what-are-the-patch-flags-in-the-compiled-output)
- [109: What is a block tree?](#109-what-is-a-block-tree)
- [110: How do Vue's compile-time optimizations help SSR?](#110-how-do-vues-compile-time-optimizations-help-ssr)
- [111: What is the Vapor mode in Vue?](#111-what-is-the-vapor-mode-in-vue)
- [112: How do you opt a component into Vapor mode?](#112-how-do-you-opt-a-component-into-vapor-mode)
- [113: What are the trade-offs of Vapor mode?](#113-what-are-the-trade-offs-of-vapor-mode)
- [114: What is the difference between a shallow reactive state and a fully reactive state in terms of memory?](#114-what-is-the-difference-between-a-shallow-reactive-state-and-a-fully-reactive-state-in-terms-of-memory)
- [115: How do you find a memory leak in a Vue app?](#115-how-do-you-find-a-memory-leak-in-a-vue-app)
- [116: Which watchers can leak memory?](#116-which-watchers-can-leak-memory)
- [117: What is effectScope?](#117-what-is-effectscope)
- [118: What is a common cause of KeepAlive memory growth?](#118-what-is-a-common-cause-of-keepalive-memory-growth)
- [119: How does the max prop on KeepAlive work?](#119-how-does-the-max-prop-on-keepalive-work)
- [120: How do you clear one cached component in KeepAlive?](#120-how-do-you-clear-one-cached-component-in-keepalive)
- [121: What is the Suspense interaction with KeepAlive?](#121-what-is-the-suspense-interaction-with-keepalive)
- [122: How does hydration mismatch detection work?](#122-how-does-hydration-mismatch-detection-work)
- [123: What are common causes of hydration mismatches?](#123-what-are-common-causes-of-hydration-mismatches)
- [124: How do you fix a timestamp that differs between server and client?](#124-how-do-you-fix-a-timestamp-that-differs-between-server-and-client)
- [125: What does useId do in Vue 3.5?](#125-what-does-useid-do-in-vue-35)
- [126: What is the Nuxt island feature?](#126-what-is-the-nuxt-island-feature)
- [127: What is the trade-off of Nuxt islands?](#127-what-is-the-trade-off-of-nuxt-islands)
- [128: How does lazy hydration help a page with many widgets?](#128-how-does-lazy-hydration-help-a-page-with-many-widgets)
- [129: What does defineLazyHydrationComponent do in Nuxt?](#129-what-does-definelazyhydrationcomponent-do-in-nuxt)
- [130: What happens if a lazily hydrated component receives a prop change before it is hydrated?](#130-what-happens-if-a-lazily-hydrated-component-receives-a-prop-change-before-it-is-hydrated)
- [131: How does streaming SSR help performance?](#131-how-does-streaming-ssr-help-performance)
- [132: What is the Nuxt payload extraction setting?](#132-what-is-the-nuxt-payload-extraction-setting)
- [133: How do you reduce LCP on a Nuxt product page?](#133-how-do-you-reduce-lcp-on-a-nuxt-product-page)
- [134: How do you debug a slow component update in Vue DevTools?](#134-how-do-you-debug-a-slow-component-update-in-vue-devtools)
- [135: What does a slow render usually point to?](#135-what-does-a-slow-render-usually-point-to)
- [136: How do you handle a table with 50,000 rows?](#136-how-do-you-handle-a-table-with-50000-rows)
- [137: When should you move work to a Web Worker?](#137-when-should-you-move-work-to-a-web-worker)
- [138: What is the trade-off of using a Web Worker for Vue state?](#138-what-is-the-trade-off-of-using-a-web-worker-for-vue-state)
- [139: How do you reduce the bundle size of a charting dependency?](#139-how-do-you-reduce-the-bundle-size-of-a-charting-dependency)
- [140: How does Vite split a Vue app into chunks?](#140-how-does-vite-split-a-vue-app-into-chunks)
- [141: What is the role of modulepreload in a Vue build?](#141-what-is-the-role-of-modulepreload-in-a-vue-build)
- [142: How do HTTP caching headers help a Vue app?](#142-how-do-http-caching-headers-help-a-vue-app)
- [143: What is the role of a CDN for a Vue app?](#143-what-is-the-role-of-a-cdn-for-a-vue-app)
- [144: How do you measure the effect of a change on Core Web Vitals?](#144-how-do-you-measure-the-effect-of-a-change-on-core-web-vitals)
- [145: Why does INP matter for Vue apps?](#145-why-does-inp-matter-for-vue-apps)
- [146: How do you reduce work in an event handler that updates many items?](#146-how-do-you-reduce-work-in-an-event-handler-that-updates-many-items)
- [147: How do you design a dashboard with many charts for good performance?](#147-how-do-you-design-a-dashboard-with-many-charts-for-good-performance)
- [148: How would you optimize an editor component with a large document?](#148-how-would-you-optimize-an-editor-component-with-a-large-document)
- [149: How do you decide between a computed property, a method and a watcher in a hot path?](#149-how-do-you-decide-between-a-computed-property-a-method-and-a-watcher-in-a-hot-path)
- [150: How would you approach a performance review of a Vue and Nuxt app?](#150-how-would-you-approach-a-performance-review-of-a-vue-and-nuxt-app)

---

# Easy Questions (1-50)

## 1: Why does performance matter in a Vue app?

Slow pages hurt user experience and search ranking. In Vue, the main costs are the JavaScript the browser must download and run, the number of component updates on each state change, and the DOM work that follows. Most optimization work reduces one of these three costs.

## 2: What is the difference between a reactive state change and a re-render?

A reactive state change marks the components that read that state as needing an update. The re-render happens later, in a batch, when Vue runs its scheduler. Many changes in the same tick cause only one re-render per affected component.

## 3: What does ref() return and why does that matter for speed?

`ref()` returns an object with a `.value` property. Vue wraps the value in a reactive proxy if it is an object. Using a `ref` for a primitive such as a number or a string is cheap, because no deep proxy is created.

## 4: What does reactive() do to nested objects?

`reactive()` returns a Proxy. Access to nested properties creates proxies lazily, the first time they are read. Every nested object you pass through the proxy gets tracked, so very large objects add overhead even when you only read a few fields.

## 5: What is a computed property?

A computed property is a value derived from other reactive state. Vue caches it and recalculates only when one of its dependencies changes. Reading a computed property in a template that re-renders for other reasons does not run its getter again.

## 6: Why should a computed getter have no side effects?

Vue can run a computed getter at any time it needs a value, and it decides when to re-run it based on dependency tracking. Side effects such as API calls or writing to other state inside the getter make the behavior hard to predict and can cause extra updates. Put side effects in `watch` instead.

## 7: What is the difference between a method and a computed property in a template?

A method runs every time the template renders, even if its inputs have not changed. A computed property caches its result and runs only when its dependencies change. For expensive derived data, use a computed property.

## 8: What does watch() do?

`watch()` runs a callback when a specific source changes. It is useful for side effects such as logging, fetching data or syncing with a non-Vue library. It does not cache a value the way computed does.

## 9: What is the default flush timing for watchers?

The default flush is `'pre'`, which means the watcher runs before the component re-renders. Use `flush: 'post'` when the callback needs to read the DOM after the update. Use `flush: 'sync'` only in rare cases, because it runs on every single change.

## 10: What is the cost of watch with deep set to true?

With `deep: true`, Vue walks the whole object tree to track every nested property. On large objects this is slow, and it runs on every change. Watch a getter that returns only the field you need, such as `watch(() => state.user.id, fn)`, when possible.

## 11: What does the immediate option do in watch?

`immediate: true` runs the callback once right away, with the current value. This is useful for loading initial data. It does not change how often the watcher runs after that.

## 12: What is the v-if directive?

`v-if` adds or removes an element from the DOM based on a condition. When the condition is false, the element and its component instance are destroyed. Each toggle costs a create or a destroy.

## 13: What is the v-show directive?

`v-show` always renders the element but toggles its CSS `display` value. It is cheaper for elements that toggle often, because Vue does not create or destroy the component. The initial render cost is higher, since the element is always in the DOM.

## 14: When should you choose v-if over v-show?

Use `v-if` when the condition is rarely true or when the content is expensive and not needed at first. Use `v-show` when the element toggles often, such as a tooltip or a tab panel that users switch between frequently.

## 15: Why must v-for have a key?

The key tells Vue which node belongs to which item, so it can reuse DOM elements when the list changes. Without a key, Vue patches nodes by position, which can cause extra DOM work and wrong state in inputs.

## 16: Why is using the array index as a key a problem?

When items are added, removed or reordered, the index for each item changes. Vue then reuses the wrong nodes and may update components that did not change. Use a stable unique id from your data as the key.

## 17: What does v-once do?

`v-once` renders an element and its children once and then skips all future updates for that subtree. It is useful for static content that comes from props or state but never changes after the first render. Using it on dynamic content causes stale values.

## 18: What is v-memo?

`v-memo` takes an array of dependency values. Vue skips patching the element and its children when every value in the array is the same as on the previous render. It is most useful on large `v-for` lists where each row has many nodes.

## 19: Give a simple example of v-memo on a list.

```vue
<template>
  <div v-for="item in list" :key="item.id" v-memo="[item.id === selectedId]">
    <ProductRow :item="item" :selected="item.id === selectedId" />
  </div>
</template>
```

Rows that are not the selected row or the previously selected row keep their old vnode, so Vue skips their patch work.

## 20: What is KeepAlive?

`<KeepAlive>` is a built-in component that caches the component instances it wraps. When the wrapped component is hidden, Vue keeps its state and DOM instead of destroying them. When it shows again, the cached instance comes back without a new mount.

## 21: Which lifecycle hooks run with KeepAlive?

Wrapped components get `onActivated` when they are shown and `onDeactivated` when they are hidden. The regular mount and unmount hooks run only once for each cached instance. Use the activated hook to refresh data that may be stale.

## 22: What is defineAsyncComponent?

`defineAsyncComponent` wraps a function that loads a component, usually a dynamic import. Vue loads the component only when it first renders. This splits the code into a separate chunk and lowers the initial bundle size.

## 23: How do you write a dynamic import in a Vue component?

```js
import { defineAsyncComponent } from "vue";

const Chart = defineAsyncComponent(() => import("./Chart.vue"));
```

The bundler creates a separate chunk for `Chart.vue`. The browser downloads it only when the component is needed.

## 24: What is a route-level lazy load?

In Vue Router, you can set a route's `component` to a function that returns a dynamic import. Each route then becomes its own chunk, so users download the code for a page only when they visit it. This is the most common way to split a Vue app.

## 25: How do you lazy load a route in Vue Router?

```js
const routes = [
  { path: "/reports", component: () => import("./views/Reports.vue") },
];
```

The import runs when the user navigates to `/reports`, not when the router is created.

## 26: What is the difference between a fully eager import and a lazy import?

An eager import is included in the main chunk, so it adds to the download for every user on the first page load. A lazy import is in a separate chunk that loads on demand. Lazy imports lower the initial load time at the cost of a short delay when the user first needs the code.

## 27: What is a virtual list?

A virtual list renders only the rows that are visible in the viewport, plus a small buffer. It keeps the DOM small even when the data has thousands of items. Libraries such as `@tanstack/vue-virtual` handle the measurement and scroll logic.

## 28: Why does rendering a very long list slow down the page?

Each row adds DOM nodes, component instances and reactive dependencies. The browser must lay out and paint all of them, and Vue must track and patch them on each change. A virtual list limits this work to the visible rows.

## 29: What is the difference between a Vue component and a plain function call in a template?

A component is a Vue instance with its own state, props, lifecycle and render output. Calling a plain function in the template just returns a value during render. Components add a small overhead, so use them for real UI units and not for every small piece of text.

## 30: What does the loading attribute on img do?

`<img loading="lazy">` tells the browser to delay loading an image until it is near the viewport. This reduces the initial network cost on long pages. It is a browser feature and works with any framework, including Vue.

## 31: What is the Nuxt NuxtImg component?

`NuxtImg` comes from the `@nuxt/image` module. It sets sizes, formats and lazy loading for images and can resize them on the fly through a provider. It is a common way to cut image bytes in a Nuxt app.

## 32: What is the Nuxt ClientOnly component?

`<ClientOnly>` renders its slot only in the browser. On the server it renders a fallback slot or nothing. Use it for widgets that depend on `window` or the DOM, so the server render does not break.

## 33: What is server-side rendering in Vue?

Server-side rendering (SSR) runs the Vue app on the server and sends HTML to the browser. The user sees content before the JavaScript loads. The browser then hydrates the HTML by attaching event listeners and reactivity to it.

## 34: What is hydration?

Hydration is the step where Vue takes the server-rendered HTML and attaches reactivity and event listeners without re-creating the DOM. If the client render does not match the server HTML, Vue reports a hydration mismatch and may re-render parts of the page.

## 35: What is Nuxt?

Nuxt is a full-stack framework built on Vue. It adds routing, data fetching, SSR, static generation, server routes and build setup on top of Vue and Vite. Nuxt 4 is the current major version.

## 36: What is the app directory in Nuxt 4?

Nuxt 4 uses an `app/` directory for application code, such as pages, components and layouts. The `server/` and `shared/` folders stay at the root. This layout lets Nuxt keep build-only files out of the app bundle more cleanly.

## 37: What does useFetch do in Nuxt?

`useFetch` fetches data during SSR and passes the result to the client in the payload. The client then reuses that data and does not fetch it again. Each call has a key, and calls with the same key share their result.

## 38: Why does the key matter in useAsyncData or useFetch?

Nuxt uses the key to store and reuse the result between server and client. If two calls use the same key, they share the cached value. A missing or unstable key can cause duplicate requests or stale data.

## 39: What is the difference between useFetch and $fetch in Nuxt?

`useFetch` is a composable. It handles SSR, the payload and the key, so the data is not fetched twice. `$fetch` is a plain fetch helper and runs each time you call it. Use `$fetch` for actions such as form posts, and `useFetch` for data needed to render a page.

## 40: What is the Vue DevTools?

Vue DevTools is a browser extension and standalone app for inspecting a Vue app. It shows the component tree, props, state, events and routing. It also includes a performance timeline for finding slow updates.

## 41: What does app.config.performance do?

Setting `app.config.performance = true` enables performance marks for component render, patch and update in development builds. The marks show up in the Vue DevTools timeline. It has no effect in production builds.

## 42: What is tree shaking?

Tree shaking removes code that your app never imports from the final bundle. It works best with ES modules and named imports. Importing from `vue` with named imports such as `import { ref } from 'vue'` lets the bundler drop the parts you do not use.

## 43: What are the Vue compile-time feature flags?

Flags such as `__VUE_OPTIONS_API__` and `__VUE_PROD_DEVTOOLS__` let you turn off parts of the Vue runtime at build time. Setting the Options API flag to false removes that code from the bundle. Vite and other bundlers read these defines.

## 44: What is the difference between the full Vue build and the runtime build?

The full build includes the template compiler, so it can compile templates in the browser. The runtime build leaves the compiler out and needs precompiled templates. Single-file components compiled by Vite or the Vue CLI use the runtime build, which is smaller.

## 45: What is script setup?

`<script setup>` is a compile-time syntax for single-file components. It compiles to a more efficient render function than the Options API, and it removes some boilerplate. It also helps tree shaking because only the used imports survive.

## 46: Why should you avoid putting every value in a reactive object?

Each reactive property adds tracking cost. Static data such as a list of country codes does not need to be reactive. Keep it as a plain constant, and wrap only the values that change.

## 47: What is Object.freeze used for in Vue?

`Object.freeze` stops Vue from making an object reactive. Vue skips frozen objects during proxy creation, so reads are faster. Use it for large read-only data that you load once, such as a lookup table.

## 48: What does the v-bind shorthand do?

The `:` shorthand is the same as `v-bind:`. It binds an attribute or a prop to a JavaScript expression. The shorthand does not affect performance. It is only a syntax choice.

## 49: How do transitions affect performance?

`<Transition>` runs CSS or JavaScript hooks when an element enters or leaves. Animating `transform` and `opacity` avoids layout and paint work. Animating properties such as `width` or `top` forces the browser to do layout on each frame.

## 50: What is one quick win for a slow Vue page?

Measure first with the browser performance panel and Vue DevTools, then fix the largest cost. Common quick wins are lazy loading routes, adding keys to lists, moving expensive calculations into computed properties, and virtualizing long lists.

# Moderate Questions (51-100)

## 51: What does shallowRef do?

`shallowRef` tracks only the `.value` assignment. Nested properties are not made reactive. Replacing the whole value triggers an update, but mutating a nested field does not. It fits large data sets that you replace as a whole, such as an API response.

## 52: When should you use shallowRef instead of ref?

Use it when the value is large and you update it by replacing it, for example a list of 10,000 rows from an API. The deep proxy work is skipped, and reads are faster. If you mutate nested fields, use `triggerRef` after the change or switch back to `ref`.

## 53: What does triggerRef do?

`triggerRef` forces effects that depend on a `shallowRef` to run, even when you did not assign a new value. Use it after you mutate a nested object held inside a shallow ref. Without it, the component will not update.

## 54: What does shallowReactive do?

`shallowReactive` makes only the top-level properties reactive. Nested objects are stored as plain values. Changing `state.items[0].name` does not trigger an update, but changing `state.items` does.

## 55: What does markRaw do?

`markRaw` marks an object so Vue never wraps it in a proxy. It is useful for third-party class instances, such as a map or chart library instance, that break or slow down when wrapped. The object still works in templates and can be stored in reactive state without becoming a proxy.

## 56: How do you store a Leaflet or Chart.js instance in reactive state?

Wrap the instance with `markRaw` before storing it, or keep it in a plain variable outside the reactive state. Proxying the instance can break its internal checks and adds tracking on every internal property access.

```js
import { markRaw, shallowRef } from "vue";

const chart = shallowRef(null);
chart.value = markRaw(new Chart(canvas, config));
```

## 57: What does toRaw return?

`toRaw` returns the original object behind a reactive or readonly proxy. Reading or writing through the raw object does not trigger tracking. Use it for read-only work, such as passing the data to a library that does not need reactivity.

## 58: What is the cost of reactivity in a large list of objects?

Each object you read through a reactive proxy becomes a tracked dependency. Reading thousands of fields in a render adds thousands of dependency links. Keep large lists shallow, or use computed properties that return only the fields you need.

## 59: How do you reduce re-renders in a parent-child tree?

Pass only the props a child needs, and keep prop values stable. When a parent re-renders, all its children re-render too unless the child is memoized. Use `v-memo`, a computed prop, or split state so that a small change does not touch the whole tree.

## 60: What does defineProps with reactive destructure do in Vue 3.5?

Vue 3.5 supports destructuring props in `defineProps` while keeping them reactive. Vue rewrites the destructured names to read from props at compile time. This keeps the code short without losing reactivity.

## 61: Why do props that are new objects on every render cause extra updates?

Vue compares props by reference. A new object or array created in the parent's render, such as `:options="{ a: 1 }"`, is a new value on every render. The child then re-renders. Move the literal into a constant or a computed property.

## 62: What is a stable prop reference?

A stable prop keeps the same reference between renders unless its source changes. Computed properties and constants both give stable references. Stable references let child components skip work, especially when combined with `v-memo` or memoized components.

## 63: How does the scheduler batch updates?

Vue queues component updates and flushes them together in a microtask. If you change the same state five times in one function, the component re-renders once. Use `nextTick` to wait for the DOM to update after a change.

## 64: What does nextTick do?

`nextTick` returns a promise that resolves after the pending DOM updates are flushed. Use it when you need to read the DOM after a state change. It does not make the update faster. It only waits for the update that is already queued.

## 65: What is the cost of a v-for inside a v-for?

Nested loops multiply the number of nodes and reactive dependencies. A 100 by 100 grid creates 10,000 cells. Flatten the data where possible, use `v-memo` on the inner rows, or virtualize the grid.

## 66: How do you debounce an input that drives an expensive computed property?

Keep the input value raw, then debounce a second ref that the computed reads. Use `watchDebounced` from VueUse or a small `customRef` helper. This runs the expensive work after the user stops typing for a short time.

```js
import { customRef } from "vue";

export function debouncedRef(value, delay = 300) {
  let timer;
  return customRef((track, trigger) => ({
    get() {
      track();
      return value;
    },
    set(next) {
      clearTimeout(timer);
      timer = setTimeout(() => {
        value = next;
        trigger();
      }, delay);
    },
  }));
}
```

## 67: What is the difference between computed and a watcher for derived data?

A computed property returns a value and caches it. A watcher runs a callback on change and does not return a value. Use a computed for derived data used in templates. Use a watcher only when you need a side effect, such as saving to storage.

## 68: What is the issue with using watch to copy one ref into another?

It runs one extra update cycle and can cause a visible flash because the second value updates after the render. It also creates two sources of truth that can get out of sync. Use a computed property that reads the source instead.

## 69: What is onWatcherCleanup in Vue 3.5?

`onWatcherCleanup` registers a cleanup function that runs before the watcher re-runs or stops. Use it to cancel a pending fetch or timer. It replaces the old pattern of passing an `onCleanup` argument to the watcher callback.

## 70: Why should you stop watchers you no longer need?

Watchers created inside a component are stopped automatically on unmount. Watchers created outside a component, such as in a store or a module, keep running until you stop them. Save the return value of `watch` and call it when the work is done.

## 71: What does the once option do on watch?

`once: true` makes a watcher run its callback one time and then stop. It was added in Vue 3.4. It is useful for one-time setup, such as reacting to the first value of a route param.

## 72: What is the Vue 3.5 reactivity system improvement?

Vue 3.5 rewrote the reactivity system around versioned dependencies and linked lists. It uses less memory, runs computed properties more efficiently, and avoids extra work when a computed value does not change. Most apps see faster updates after upgrading, with no code changes.

## 73: What does useTemplateRef do?

`useTemplateRef` gives a typed ref to a template element or component. It replaces the older pattern of a ref with the same name as the `ref` attribute. Use it for direct DOM access, such as focusing an input or measuring a node.

## 74: How do you avoid a layout thrash when measuring DOM after a change?

Read all layout values in one batch, then write. Reading `offsetHeight` after each state change forces the browser to recalc layout each time. Wait for `nextTick` once, then read the values together.

## 75: What is the cost of an inline function in a template?

In Vue 3, Vue caches inline event handlers in compiled templates when they do not depend on the `v-for` scope. The cost is small in most cases. A handler that closes over a loop variable creates a new function on each render, so move it to a method for large lists.

## 76: Should you use a method or an inline handler on a large list?

Use a method and pass the item as an argument, such as `@click="select(item.id)"`. The compiler does not need to create a new closure for each row. This keeps the render simpler and makes the handler easy to test.

## 77: What is the cost of v-html?

`v-html` replaces the element's content with raw HTML. Vue cannot patch the inner nodes, so each update replaces the whole subtree. Use it only for trusted content. For dynamic lists, render the items with `v-for` instead.

## 78: How does the key attribute on a component affect performance?

Changing the key forces Vue to destroy the old component and mount a new one. This is useful for resetting state, but it costs a full mount. Avoid changing keys on every update, such as using `Date.now()` as the key.

## 79: What is the cost of mounting a component that is hidden with v-show?

The component mounts once and stays in memory. Its child components, watchers and timers also run. Hidden components with heavy work can slow the page. Combine `v-show` with lazy loading or `v-if` when the content is expensive.

## 80: How does defineAsyncComponent help with loading states?

It accepts `loadingComponent`, `errorComponent`, `delay` and `timeout` options. The `delay` option avoids flashing a spinner for fast loads. The `timeout` option shows an error component if the chunk takes too long.

```js
const Editor = defineAsyncComponent({
  loader: () => import("./Editor.vue"),
  loadingComponent: Spinner,
  delay: 200,
  timeout: 10000,
});
```

## 81: What is the Vue 3.5 hydration strategy for async components?

Vue 3.5 added hydration strategy helpers such as `hydrateOnIdle`, `hydrateOnVisible`, `hydrateOnMediaQuery` and `hydrateOnInteraction`. You pass one as the `hydrate` option of `defineAsyncComponent`. The component's JavaScript still loads, but its hydration waits until the strategy fires.

```js
import { defineAsyncComponent, hydrateOnVisible } from "vue";

const Comments = defineAsyncComponent({
  loader: () => import("./Comments.vue"),
  hydrate: hydrateOnVisible(),
});
```

## 82: What is the difference between lazy hydration and lazy loading?

Lazy loading delays downloading the code. Lazy hydration can still download the code early, but delays attaching Vue to the server HTML until later. The server HTML stays visible and clickable only after hydration, so pick the strategy that fits the widget.

## 83: What is Suspense in Vue?

`<Suspense>` shows a fallback slot while async components or async setup functions resolve. It works with `defineAsyncComponent` and `await` in `setup`. Suspense is still marked experimental in the Vue docs, so check the current status before you use it in a shared library.

## 84: Why does a fast navigation sometimes show a flash of the loading component?

The loader starts when the component renders. If the chunk is already cached, it resolves in a microtask, but the loading state still renders briefly. Use `delay` to skip the spinner for fast loads, or preload the chunk before navigation.

## 85: How do you preload a route chunk?

Call the dynamic import early, for example on hover of a link, so the browser caches the chunk before the click. Vue Router does not do this for you by default. Keep the preload light, because it downloads code the user may not need.

```js
const loadReports = () => import("./views/Reports.vue");

// On hover or focus of the link, start the download early.
function onLinkHover() {
  loadReports();
}
```

## 86: What is the effect of a large global store on route chunks?

If the store imports every page's data layer at startup, the route split does not help much, because the main chunk still holds that code. Move page-specific store modules to their route chunks, and register them when the route loads.

## 87: What does Pinia's storeToRefs do?

`storeToRefs` returns refs for the reactive state and getters of a store, without the actions. It keeps destructured values reactive. The helper saves a little work compared with reading each property through the store proxy in a hot path.

## 88: How do you reduce the cost of a Pinia store?

Keep the state small and normalized, and do not store large derived lists. Use getters for derived values and cache results when you can. Avoid storing full API responses when you only need a few fields.

## 89: What is a getter cache in Pinia?

Pinia getters are computed properties under the hood. They cache their result until a dependency changes. Calling a getter in several components does not run it several times, as long as the dependencies stay the same.

## 90: How do you handle many API calls on page load?

Combine them where you can, and use `Promise.all` for calls that do not depend on each other. Fetch data needed for the first paint first. Defer the rest until the user needs it, or fetch it on idle.

## 91: What is the cost of a watch on a route param that fetches data?

Every param change triggers a new fetch. If the user switches pages quickly, responses can arrive out of order. Cancel the previous request with an AbortController in the watcher cleanup, so only the latest response updates the state.

```js
import { onWatcherCleanup, watch } from "vue";

watch(
  () => route.params.id,
  (id) => {
    const controller = new AbortController();
    onWatcherCleanup(() => controller.abort());
    load(id, controller.signal);
  },
);
```

## 92: What is the difference between useFetch and useLazyFetch in Nuxt?

`useFetch` blocks navigation until the data resolves on the server. `useLazyFetch` does not block navigation, so the page renders with a loading state and the data arrives later. Use the lazy variant for data that is not needed for the first paint.

## 93: What does the server option on useFetch control in Nuxt?

Setting `server: false` makes the request run only on the client. Use it for data that depends on the browser, such as the user's local storage. It keeps the server work out of the render path.

## 94: What does the getCachedData option do in Nuxt?

`getCachedData` lets you control when Nuxt reuses data already in the payload or cache. It can skip a refetch during client navigation. Use it for data that rarely changes, so you do not hit the API on every page visit.

## 95: What is the Nuxt payload?

The payload is the serialized data that the server sends with the HTML so the client can reuse it. It includes the results of `useFetch`, `useAsyncData` and `useState`. A large payload adds to the initial HTML size, so keep only the data the client needs.

## 96: What is the Nuxt route rule for caching a page?

In `nuxt.config.ts`, `routeRules` can set `swr` for stale-while-revalidate caching, `isr` for incremental static regeneration on supported hosts, or `prerender` for static pages. These rules move work from each request to build time or to the cache.

```js
export default defineNuxtConfig({
  routeRules: {
    "/blog/**": { swr: 3600 },
    "/about": { prerender: true },
  },
});
```

## 97: What does prerender mean in Nuxt?

Prerendering generates the HTML for a route at build time. The server then serves a static file with no render work per request. Use it for pages whose content does not change per user.

## 98: What does Nuxt's NuxtLink prefetch do?

`NuxtLink` prefetches the route chunk and payload for links that enter the viewport. This makes client navigation faster. You can turn it off per link if the link is rarely clicked.

## 99: How do you keep Nuxt's client bundle small?

Use `<LazyComponent>` for heavy components that are not needed on first render, and move server-only code into `server/`. Check the bundle with the Nuxt analyze command and remove large libraries that you use only for one small task.

## 100: What does the Nuxt analyze command do?

`npx nuxt analyze` builds the app and writes reports for the client and server bundles. The reports show which modules are the largest. Use them to find heavy imports before you change code.

# Advanced Questions (101-150)

## 101: How does Vue 3.5 track dependencies internally?

Vue 3.5 gives each reactive property a dependency record with a version number. An effect stores links to the dependencies it read, and the links live in a linked list. When a dependency changes, Vue bumps its version and only marks effects whose recorded version is out of date. This avoids re-running computed values that did not really change.

## 102: What does the version check in the Vue 3.5 reactivity system prevent?

Before a computed re-runs, Vue checks whether any of its dependencies have a newer version than the last run. If the dependencies did not change in a meaningful way, the computed returns its cached value. This stops chains of computed properties from re-running all the way down when nothing changed.

## 103: What is the cost of a long chain of computed properties?

Each link in the chain adds a check on read. Vue avoids re-running unchanged links, but very deep chains still cost time on each change. Flatten hot paths, and combine steps that always run together.

## 104: How does the scheduler decide when to flush component updates?

Component updates go to a queue sorted by component uid, so parents update before children. Vue flushes the queue in a microtask. Watchers with `flush: 'pre'` run inside that queue before the component render. Post watchers run after the DOM patch.

## 105: Why does sorting the update queue by component id matter?

A parent update can unmount or change props on a child. If the child rendered first, it would do the work twice or read stale props. Parent-first order means each child renders at most once per flush, with its latest props.

## 106: What is a recursive update and how do you prevent one?

A recursive update happens when a watcher or render changes state that triggers the same component to update again. Vue stops after a limit and warns about infinite recursion. Fix it by making the write conditional, or by moving the derived value into a computed property.

## 107: How does Vue compile a template?

The compiler parses the template into an AST, applies transforms, and generates a render function. Static subtrees are hoisted out of the render function, and static props are marked. The patch function then skips over static nodes, which lowers the cost of each update.

## 108: What are the patch flags in the compiled output?

Each dynamic vnode gets a patch flag that describes what can change, such as text, class, style or props. The patch step reads the flag and skips the checks that do not apply. Block trees collect only the dynamic nodes, so the diff does not walk the static parts.

## 109: What is a block tree?

A block is a vnode that records its dynamic children in a flat array. During patch, Vue iterates over that array instead of walking every child. Block trees make updates in large templates much faster, because most of the template is static.

## 110: How do Vue's compile-time optimizations help SSR?

The compiler can hoist static content and mark what needs hydration. The server render skips static subtrees in a similar way to the client. The client then hydrates only the dynamic parts, which lowers the hydration cost.

## 111: What is the Vapor mode in Vue?

Vapor mode is an alternative compilation and runtime strategy that skips the virtual DOM for components. The compiler generates code that updates the DOM directly, through a reactive effect per binding. It aims to reduce memory and update cost. As of the latest sources I could check, it is an opt-in pre-release in the Vue 3.6 line, not a default in the stable 3.5 release.

## 112: How do you opt a component into Vapor mode?

In Vue 3.6 pre-releases, you mark the component with the `vapor` attribute on `<script setup>`, such as `<script setup vapor>`, and create the app with the Vapor entry point. Vapor and virtual DOM components can be mixed through an interop layer. Check the current Vue docs for the exact setup, since the API may still change before the stable release.

## 113: What are the trade-offs of Vapor mode?

Vapor can lower memory use and update cost for components with many bindings. It can make less difference for components that already have a small template or that are dominated by network or image load. Interop between Vapor and virtual DOM components adds a boundary cost, so mixing many components of each type can reduce the gain.

## 114: What is the difference between a shallow reactive state and a fully reactive state in terms of memory?

A fully reactive object creates a proxy for each nested object it reads, plus dependency records for each property. A shallow object creates far fewer proxies and records. For a large data set that you replace as a whole, shallow state uses much less memory.

## 115: How do you find a memory leak in a Vue app?

Take heap snapshots in the browser DevTools before and after a user flow, then compare them. Common causes are event listeners not removed in `onUnmounted`, timers not cleared, watchers created outside components, and global caches that keep component instances. Check that the number of detached components returns to baseline after navigation.

## 116: Which watchers can leak memory?

Watchers created inside `setup` stop on unmount. Watchers created in a composable called outside a component, or in a store module, keep running. Use `effectScope` to group them and call `scope.stop()` when they are no longer needed.

## 117: What is effectScope?

`effectScope` groups reactive effects, such as computed properties and watchers, so you can stop them all at once. It is the tool Vue uses for component cleanup. Use it in composables that run outside a component so you can dispose of their effects.

```js
import { effectScope, ref, watch } from "vue";

const scope = effectScope();
scope.run(() => {
  const count = ref(0);
  watch(count, () => {});
});
// later
scope.stop();
```

## 118: What is a common cause of KeepAlive memory growth?

KeepAlive holds every cached instance until it is evicted. Routes with large DOM trees, such as a table of 10,000 rows, stay in memory. Set the `max` prop on KeepAlive so Vue evicts the least recently used instances.

## 119: How does the max prop on KeepAlive work?

`max` limits the number of cached component instances. When the limit is reached, Vue destroys the least recently used instance when a new one is cached. This keeps memory bounded while still giving fast back navigation for recent views.

## 120: How do you clear one cached component in KeepAlive?

Change the key of the router view or the component, or remove the component from the `include` list. The cached instance is then destroyed. Use this when a view must reset after a specific action, such as a saved form.

## 121: What is the Suspense interaction with KeepAlive?

Suspense and KeepAlive both hold component state around async boundaries. A cached component inside a suspended boundary can keep stale data while the new one loads. Test the pending state explicitly, since the experimental Suspense behavior can change between releases.

## 122: How does hydration mismatch detection work?

In development, Vue compares the server HTML with the client vdom during hydration. If they differ, it logs a warning and can re-render the subtree on the client. In production, the mismatch details are hidden unless you enable the `__VUE_PROD_HYDRATION_MISMATCH_DETAILS__` flag at build time.

## 123: What are common causes of hydration mismatches?

The most common causes are values that differ between server and client, such as `Date.now()`, `Math.random()`, `window` checks in render, locale formatting, and browser-only extensions that change the DOM. Move these values into `onMounted` or wrap the widget in `<ClientOnly>`.

## 124: How do you fix a timestamp that differs between server and client?

Render a stable value during SSR, then update it after mount. Do this with a ref set in `onMounted`, or use `<ClientOnly>` for the whole element. Avoid calling `new Date()` directly in the template when the value is not stable.

## 125: What does useId do in Vue 3.5?

`useId` generates an id that is stable between the server and client. It avoids mismatches in attributes such as `id` and `aria-describedby`. Use it for form fields and ARIA links instead of a random string.

## 126: What is the Nuxt island feature?

Nuxt component islands render a component on the server and send only its HTML to the client, with its props serialized. The island has no client-side Vue runtime for that component unless you mark a part of it as interactive. This keeps large static parts out of the client bundle. Islands are available through `<NuxtIsland>` and the components folder rules, and they are configured through Nuxt's experimental options in the 4.x docs.

## 127: What is the trade-off of Nuxt islands?

Islands cut the client bundle for static parts, but each island is a separate server request unless it is cached. Interactive parts still need hydration. Use islands for content such as footers, product specs or blog bodies, and keep interactive widgets as regular components.

## 128: How does lazy hydration help a page with many widgets?

A lazily hydrated component keeps its server HTML and waits to attach Vue until a trigger fires, such as entering the viewport or receiving a click. The main thread is free during the first load, which helps Interaction to Next Paint and Total Blocking Time. The trade-off is that the widget does not respond to input before hydration.

## 129: What does defineLazyHydrationComponent do in Nuxt?

It creates a lazy version of a component with a hydration strategy, such as `hydrate-on-visible`. Nuxt loads the component's code and hydrates it only when the strategy fires. The `rootMargin` option can start hydration before the element enters the viewport.

## 130: What happens if a lazily hydrated component receives a prop change before it is hydrated?

Changing a prop on the lazy component triggers hydration right away. This is useful when the parent needs the component active, but it can surprise you when a parent re-renders for another reason. Keep props stable on lazy components to avoid early hydration.

## 131: How does streaming SSR help performance?

Streaming sends the HTML in chunks as the server renders them, so the browser can paint the shell before the slow data arrives. Pair it with Suspense or async data so the fast parts are not blocked by the slowest request. Nuxt supports this through its server render pipeline with the right data fetching setup.

## 132: What is the Nuxt payload extraction setting?

Payload extraction moves the data for each prerendered route into a separate JSON file. The HTML for the page is smaller, and the client fetches the payload when it navigates. It helps on mostly static sites with many pages that share the same header and footer.

## 133: How do you reduce LCP on a Nuxt product page?

Prerender or cache the page with `routeRules`, use `NuxtImg` with the right sizes for the hero image, and preload the hero with a `<link rel="preload">`. Keep the data fetch on the server so the HTML has the content. Avoid client-only fetches for above-the-fold text.

## 134: How do you debug a slow component update in Vue DevTools?

Open the Performance or Timeline tab with `app.config.performance` enabled in development. Look for the component that takes the longest to render, then check its props and reactive dependencies. A large prop object that changes on each parent render is a common cause.

## 135: What does a slow render usually point to?

A slow render often means too many nodes, too many reactive reads, or a heavy computed in the template. Use the profiler to find which component is slow, then reduce its node count, memoize expensive rows, or move the calculation out of the template.

## 136: How do you handle a table with 50,000 rows?

Virtualize the rows, so only the visible ones render. Keep the row data in a `shallowRef` and replace it on each fetch. Sort and filter in a computed property or in a Web Worker, then pass the result to the virtual list.

## 137: When should you move work to a Web Worker?

Move work to a worker when it takes more than about 50 milliseconds on the main thread, such as parsing a large CSV or running a search index. Use Comlink or a similar helper to call the worker like a function. Send large data with transferable objects when you can, since copying has a cost.

## 138: What is the trade-off of using a Web Worker for Vue state?

The worker cannot touch the DOM or Vue refs directly. Data sent to and from the worker is copied, unless you transfer it. The round trip adds latency, so workers pay off only for heavy, self-contained tasks.

## 139: How do you reduce the bundle size of a charting dependency?

Import only the modules you use, such as one chart type from a modular library, instead of the full package. Load the chart component with `defineAsyncComponent` or a Nuxt lazy component. Check the analyzer report to confirm the library is split out of the main chunk.

## 140: How does Vite split a Vue app into chunks?

Vite and Rollup create one chunk per dynamic import and split shared code into common chunks. The `build.rollupOptions.output.manualChunks` option lets you group libraries into a named vendor chunk. Use it with care, since a poor grouping can make the browser download more code on each page.

## 141: What is the role of modulepreload in a Vue build?

Vite emits `<link rel="modulepreload">` tags for the chunks a route needs, so the browser fetches them in parallel with the main chunk. This shortens the waterfall for lazy routes. Too many preloads can slow the first load, so check the network panel.

## 142: How do HTTP caching headers help a Vue app?

Hashed asset file names let you use long `Cache-Control` lifetimes, such as one year with `immutable`, for JS and CSS. The HTML should stay short-lived or revalidated. This way users download a new bundle only after a release.

## 143: What is the role of a CDN for a Vue app?

A CDN serves static assets from a location near the user. For a Nuxt app, it can also cache prerendered pages and SWR responses. This cuts the round trip time, which affects the time to first byte and all later requests.

## 144: How do you measure the effect of a change on Core Web Vitals?

Use a real user monitoring tool or the `web-vitals` library to collect LCP, INP and CLS from production. Compare the distributions before and after the change, since lab numbers can differ from field data. Test on a slow device profile as well.

## 145: Why does INP matter for Vue apps?

INP measures how quickly the page responds to user input across the visit. Long tasks from big updates, watchers or hydration delay the next paint after a click. Reduce the work in event handlers and split large updates into smaller tasks.

## 146: How do you reduce work in an event handler that updates many items?

Batch the state change into one assignment, so the scheduler runs one update. Move heavy calculations out of the handler and into a computed property or a worker. Use `requestIdleCallback` or `scheduler.yield` for non-urgent work, so the browser can paint between chunks.

## 147: How do you design a dashboard with many charts for good performance?

Lazy load each chart, so only the visible ones mount. Share one data fetch across charts with a keyed `useFetch` or a store getter. Use `v-memo` or a computed prop for chart options, and stop chart instances on unmount to free memory.

## 148: How would you optimize an editor component with a large document?

Keep the document in a `shallowRef` or a plain object with explicit change events, so Vue does not proxy every node. Render only the visible blocks with a virtual list. Use `markRaw` for the editor engine instance, and batch updates from keystrokes with a short debounce.

## 149: How do you decide between a computed property, a method and a watcher in a hot path?

Use a computed for a value that a template reads often and that depends on reactive state. Use a method only for an action or a value that depends on arguments. Use a watcher for side effects, such as saving to storage. In a hot path, a computed is usually the cheapest option because it caches the result.

## 150: How would you approach a performance review of a Vue and Nuxt app?

Start with field data from real users, then profile the slowest page in the browser and in Vue DevTools. Check the bundle with the analyzer and the server render time with logs. Fix the largest cost first, such as a large chunk or a slow hydration, and measure again before the next change.
