# Bundle Size and Code Splitting Interview Questions and Answers

_Last updated: December 7, 2026_

This file has 150 questions about making JavaScript bundles smaller and loading them faster: 50 easy, 50 moderate and 50 advanced. The answers focus on web front ends built with modern bundlers such as Vite (which uses Rolldown in Vite 8), Rollup, webpack, and esbuild, and they use JavaScript and Node.js for the code examples.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: Why does bundle size affect page speed?](#1-why-does-bundle-size-affect-page-speed)
- [2: What is a bundle?](#2-what-is-a-bundle)
- [3: What is a chunk?](#3-what-is-a-chunk)
- [4: What is minification?](#4-what-is-minification)
- [5: What is the difference between minification and compression?](#5-what-is-the-difference-between-minification-and-compression)
- [6: What is gzip and what is Brotli?](#6-what-is-gzip-and-what-is-brotli)
- [7: How can you check the size of a production bundle?](#7-how-can-you-check-the-size-of-a-production-bundle)
- [8: What is tree shaking?](#8-what-is-tree-shaking)
- [9: Why do ES modules help tree shaking more than CommonJS?](#9-why-do-es-modules-help-tree-shaking-more-than-commonjs)
- [10: How do you import only what you need from a utility library?](#10-how-do-you-import-only-what-you-need-from-a-utility-library)
- [11: What is code splitting?](#11-what-is-code-splitting)
- [12: What is dynamic import?](#12-what-is-dynamic-import)
- [13: What is the difference between a static import and a dynamic import?](#13-what-is-the-difference-between-a-static-import-and-a-dynamic-import)
- [14: When should you split code with dynamic imports?](#14-when-should-you-split-code-with-dynamic-imports)
- [15: What is route-based code splitting?](#15-what-is-route-based-code-splitting)
- [16: How do you lazy load a React component?](#16-how-do-you-lazy-load-a-react-component)
- [17: How do you lazy load a Vue component?](#17-how-do-you-lazy-load-a-vue-component)
- [18: How do you lazy load routes in Angular?](#18-how-do-you-lazy-load-routes-in-angular)
- [19: What is a vendor chunk?](#19-what-is-a-vendor-chunk)
- [20: Why does splitting out vendor code help caching?](#20-why-does-splitting-out-vendor-code-help-caching)
- [21: What is a content hash in a file name?](#21-what-is-a-content-hash-in-a-file-name)
- [22: What does a bundler do with a dynamic import that has a fixed path?](#22-what-does-a-bundler-do-with-a-dynamic-import-that-has-a-fixed-path)
- [23: Do you need to split code for small apps?](#23-do-you-need-to-split-code-for-small-apps)
- [24: What is a bundle analyzer?](#24-what-is-a-bundle-analyzer)
- [25: How do you find out which package makes the bundle large?](#25-how-do-you-find-out-which-package-makes-the-bundle-large)
- [26: What is the difference between a parsed size and a gzipped size?](#26-what-is-the-difference-between-a-parsed-size-and-a-gzipped-size)
- [27: What is a performance budget?](#27-what-is-a-performance-budget)
- [28: How do you set a size limit in a build?](#28-how-do-you-set-a-size-limit-in-a-build)
- [29: What is a polyfill?](#29-what-is-a-polyfill)
- [30: How can targeting modern browsers reduce bundle size?](#30-how-can-targeting-modern-browsers-reduce-bundle-size)
- [31: What is the build.target option in Vite?](#31-what-is-the-buildtarget-option-in-vite)
- [32: What is the sideEffects field in package.json?](#32-what-is-the-sideeffects-field-in-packagejson)
- [33: Why do side effects stop tree shaking?](#33-why-do-side-effects-stop-tree-shaking)
- [34: What is a barrel file?](#34-what-is-a-barrel-file)
- [35: How do you load CSS on demand?](#35-how-do-you-load-css-on-demand)
- [36: What is preload in HTML?](#36-what-is-preload-in-html)
- [37: What is modulepreload?](#37-what-is-modulepreload)
- [38: What is prefetch?](#38-what-is-prefetch)
- [39: Does type="module" on a script tag change how the browser loads code?](#39-does-typemodule-on-a-script-tag-change-how-the-browser-loads-code)
- [40: What is the cost of sourcemaps for users?](#40-what-is-the-cost-of-sourcemaps-for-users)
- [41: Should you minify code during development?](#41-should-you-minify-code-during-development)
- [42: What does a define option do in a bundler?](#42-what-does-a-define-option-do-in-a-bundler)
- [43: Why do libraries sometimes ship large files for the browser?](#43-why-do-libraries-sometimes-ship-large-files-for-the-browser)
- [44: What is the difference between a dependency and a devDependency for bundle size?](#44-what-is-the-difference-between-a-dependency-and-a-devdependency-for-bundle-size)
- [45: What is Moment.js locale loading and why is it a problem?](#45-what-is-momentjs-locale-loading-and-why-is-it-a-problem)
- [46: How do icons affect bundle size?](#46-how-do-icons-affect-bundle-size)
- [47: What is a chunk load error?](#47-what-is-a-chunk-load-error)
- [48: Why might a dynamic import take a long time even if the chunk is small?](#48-why-might-a-dynamic-import-take-a-long-time-even-if-the-chunk-is-small)
- [49: How do you check whether a chunk is used on the first page load?](#49-how-do-you-check-whether-a-chunk-is-used-on-the-first-page-load)
- [50: What is the first thing to try when a bundle is too big?](#50-what-is-the-first-thing-to-try-when-a-bundle-is-too-big)

### Moderate Questions (51-100)

- [51: How do you configure manual chunks in Vite?](#51-how-do-you-configure-manual-chunks-in-vite)
- [52: What is the risk of too many manual chunks?](#52-what-is-the-risk-of-too-many-manual-chunks)
- [53: How does webpack decide how to split chunks?](#53-how-does-webpack-decide-how-to-split-chunks)
- [54: What does the minSize option in webpack splitChunks do?](#54-what-does-the-minsize-option-in-webpack-splitchunks-do)
- [55: How do you name a dynamic chunk in webpack?](#55-how-do-you-name-a-dynamic-chunk-in-webpack)
- [56: What do webpackPrefetch and webpackPreload do?](#56-what-do-webpackprefetch-and-webpackpreload-do)
- [57: Why does a dynamic import with a variable path create many chunks?](#57-why-does-a-dynamic-import-with-a-variable-path-create-many-chunks)
- [58: How does import.meta.glob work in Vite?](#58-how-does-importmetaglob-work-in-vite)
- [59: What is the cost of creating a lot of small chunks?](#59-what-is-the-cost-of-creating-a-lot-of-small-chunks)
- [60: Why do dynamic imports sometimes duplicate code?](#60-why-do-dynamic-imports-sometimes-duplicate-code)
- [61: How do you avoid a waterfall of chunk requests?](#61-how-do-you-avoid-a-waterfall-of-chunk-requests)
- [62: What is esbuild and why is it fast?](#62-what-is-esbuild-and-why-is-it-fast)
- [63: How do you bundle a Node.js app with esbuild?](#63-how-do-you-bundle-a-nodejs-app-with-esbuild)
- [64: What are the limits of esbuild for bundle size work?](#64-what-are-the-limits-of-esbuild-for-bundle-size-work)
- [65: How do you get an analysis file from esbuild?](#65-how-do-you-get-an-analysis-file-from-esbuild)
- [66: What is Rollup's role in the Vite world?](#66-what-is-rollups-role-in-the-vite-world)
- [67: What is Rolldown?](#67-what-is-rolldown)
- [68: What changed in Vite 8 for the build pipeline?](#68-what-changed-in-vite-8-for-the-build-pipeline)
- [69: How do you compare build times fairly between bundlers?](#69-how-do-you-compare-build-times-fairly-between-bundlers)
- [70: What is a minifier and which ones are common?](#70-what-is-a-minifier-and-which-ones-are-common)
- [71: What does drop_console do?](#71-what-does-drop_console-do)
- [72: What is the cost of a sourcemap in a build?](#72-what-is-the-cost-of-a-sourcemap-in-a-build)
- [73: What is the assetsInlineLimit option in Vite?](#73-what-is-the-assetsinlinelimit-option-in-vite)
- [74: Why is a large image import a bundle problem?](#74-why-is-a-large-image-import-a-bundle-problem)
- [75: How do you avoid loading a heavy library until it is needed?](#75-how-do-you-avoid-loading-a-heavy-library-until-it-is-needed)
- [76: What is a lazy hydration and how does it relate to bundle size?](#76-what-is-a-lazy-hydration-and-how-does-it-relate-to-bundle-size)
- [77: How do server components reduce client bundle size?](#77-how-do-server-components-reduce-client-bundle-size)
- [78: How do you keep a server-only package out of a client bundle?](#78-how-do-you-keep-a-server-only-package-out-of-a-client-bundle)
- [79: What is the difference between a development and production build for bundle size?](#79-what-is-the-difference-between-a-development-and-production-build-for-bundle-size)
- [80: Why does the NODE_ENV value matter for React bundles?](#80-why-does-the-node_env-value-matter-for-react-bundles)
- [81: What is module federation?](#81-what-is-module-federation)
- [82: How do you avoid shipping two copies of the same library?](#82-how-do-you-avoid-shipping-two-copies-of-the-same-library)
- [83: How can Node.js packages make a bundle larger than expected?](#83-how-can-nodejs-packages-make-a-bundle-larger-than-expected)
- [84: What does the externals option do in a bundler?](#84-what-does-the-externals-option-do-in-a-bundler)
- [85: How does code splitting work with service workers?](#85-how-does-code-splitting-work-with-service-workers)
- [86: What is a chunk loading retry strategy?](#86-what-is-a-chunk-loading-retry-strategy)
- [87: Why is a long import chain a problem for start-up?](#87-why-is-a-long-import-chain-a-problem-for-start-up)
- [88: What is the effect of a CDN on bundle size?](#88-what-is-the-effect-of-a-cdn-on-bundle-size)
- [89: What cache headers should a hashed JavaScript file have?](#89-what-cache-headers-should-a-hashed-javascript-file-have)
- [90: Why does the entry file need a different cache policy than the chunks?](#90-why-does-the-entry-file-need-a-different-cache-policy-than-the-chunks)
- [91: How do you measure real user impact of a bundle change?](#91-how-do-you-measure-real-user-impact-of-a-bundle-change)
- [92: What is a long task and why does a big bundle cause one?](#92-what-is-a-long-task-and-why-does-a-big-bundle-cause-one)
- [93: What is requestIdleCallback used for in code loading?](#93-what-is-requestidlecallback-used-for-in-code-loading)
- [94: How do you keep a route from loading unused providers?](#94-how-do-you-keep-a-route-from-loading-unused-providers)
- [95: What is a common cause of a big entry chunk?](#95-what-is-a-common-cause-of-a-big-entry-chunk)
- [96: How do you use the Chrome DevTools Coverage tab?](#96-how-do-you-use-the-chrome-devtools-coverage-tab)
- [97: Why can unused CSS be as costly as unused JavaScript?](#97-why-can-unused-css-be-as-costly-as-unused-javascript)
- [98: How do you handle a dependency that is only used in a test?](#98-how-do-you-handle-a-dependency-that-is-only-used-in-a-test)
- [99: What is the difference between tree shaking and dead code elimination?](#99-what-is-the-difference-between-tree-shaking-and-dead-code-elimination)
- [100: What is the most common mistake when trying to shrink a bundle?](#100-what-is-the-most-common-mistake-when-trying-to-shrink-a-bundle)

### Advanced Questions (101-150)

- [101: How does the browser turn a JavaScript file into running code, and what does that cost?](#101-how-does-the-browser-turn-a-javascript-file-into-running-code-and-what-does-that-cost)
- [102: What is lazy parsing in JavaScript engines?](#102-what-is-lazy-parsing-in-javascript-engines)
- [103: How do you design chunk boundaries for a large app?](#103-how-do-you-design-chunk-boundaries-for-a-large-app)
- [104: How do you read a chunk graph?](#104-how-do-you-read-a-chunk-graph)
- [105: What is the critical rendering path for JavaScript?](#105-what-is-the-critical-rendering-path-for-javascript)
- [106: Why do async and defer matter for bundled scripts?](#106-why-do-async-and-defer-matter-for-bundled-scripts)
- [107: How do you design a bundle split for a micro frontend shell?](#107-how-do-you-design-a-bundle-split-for-a-micro-frontend-shell)
- [108: What trade-off does shared runtime code create in module federation?](#108-what-trade-off-does-shared-runtime-code-create-in-module-federation)
- [109: How does a bundler handle circular imports, and why does it matter for size?](#109-how-does-a-bundler-handle-circular-imports-and-why-does-it-matter-for-size)
- [110: Why can export * make tree shaking less effective?](#110-why-can-export--make-tree-shaking-less-effective)
- [111: How do you find a side effect that blocks tree shaking?](#111-how-do-you-find-a-side-effect-that-blocks-tree-shaking)
- [112: What is a pure annotation and how do you use it correctly?](#112-what-is-a-pure-annotation-and-how-do-you-use-it-correctly)
- [113: How do you reduce the size of a big framework runtime?](#113-how-do-you-reduce-the-size-of-a-big-framework-runtime)
- [114: How does a compiler-based framework reduce bundle size?](#114-how-does-a-compiler-based-framework-reduce-bundle-size)
- [115: What are the costs of a very large number of routes with lazy loading?](#115-what-are-the-costs-of-a-very-large-number-of-routes-with-lazy-loading)
- [116: How do you prefetch the next route without over-fetching?](#116-how-do-you-prefetch-the-next-route-without-over-fetching)
- [117: What is the cost of prefetching too much?](#117-what-is-the-cost-of-prefetching-too-much)
- [118: How do you handle the Brotli compression level?](#118-how-do-you-handle-the-brotli-compression-level)
- [119: What is the trade-off with pre-compressed files?](#119-what-is-the-trade-off-with-pre-compressed-files)
- [120: How do you measure the effect of a polyfill on a bundle?](#120-how-do-you-measure-the-effect-of-a-polyfill-on-a-bundle)
- [121: What is the useBuiltIns: 'usage' option in Babel?](#121-what-is-the-usebuiltins-usage-option-in-babel)
- [122: Why should you avoid importing the full core-js package?](#122-why-should-you-avoid-importing-the-full-core-js-package)
- [123: How do you keep the polyfill cost low for a modern-only app?](#123-how-do-you-keep-the-polyfill-cost-low-for-a-modern-only-app)
- [124: How does Node.js bundling for serverless functions help cold starts?](#124-how-does-nodejs-bundling-for-serverless-functions-help-cold-starts)
- [125: Why should a serverless bundle avoid large SDKs?](#125-why-should-a-serverless-bundle-avoid-large-sdks)
- [126: What is a .size-limit check and how does it run in CI?](#126-what-is-a-size-limit-check-and-how-does-it-run-in-ci)
- [127: How do you set budgets per route rather than for the whole app?](#127-how-do-you-set-budgets-per-route-rather-than-for-the-whole-app)
- [128: What should happen when a budget fails in CI?](#128-what-should-happen-when-a-budget-fails-in-ci)
- [129: What is the risk of measuring only the gzipped size?](#129-what-is-the-risk-of-measuring-only-the-gzipped-size)
- [130: How do you test whether a split chunk actually loads late enough?](#130-how-do-you-test-whether-a-split-chunk-actually-loads-late-enough)
- [131: What happens to the HTTP request count when you split code?](#131-what-happens-to-the-http-request-count-when-you-split-code)
- [132: How does Cache-Control: immutable help with chunk caching?](#132-how-does-cache-control-immutable-help-with-chunk-caching)
- [133: How do you handle a deploy that removes an old chunk?](#133-how-do-you-handle-a-deploy-that-removes-an-old-chunk)
- [134: What is the effect of a source map on the production CDN?](#134-what-is-the-effect-of-a-source-map-on-the-production-cdn)
- [135: Why can a CDN return a stale chunk after a deploy?](#135-why-can-a-cdn-return-a-stale-chunk-after-a-deploy)
- [136: How do you split a large data file out of the bundle?](#136-how-do-you-split-a-large-data-file-out-of-the-bundle)
- [137: What is the performance cost of a large JSON import?](#137-what-is-the-performance-cost-of-a-large-json-import)
- [138: How does the bundler handle import.meta.env values in Vite?](#138-how-does-the-bundler-handle-importmetaenv-values-in-vite)
- [139: What is the effect of a bundler plugin that transforms every file?](#139-what-is-the-effect-of-a-bundler-plugin-that-transforms-every-file)
- [140: How do you find duplicated code across chunks?](#140-how-do-you-find-duplicated-code-across-chunks)
- [141: What is the effect of a bundle containing many small modules instead of a few big ones?](#141-what-is-the-effect-of-a-bundle-containing-many-small-modules-instead-of-a-few-big-ones)
- [142: How does concatenateModules in webpack help?](#142-how-does-concatenatemodules-in-webpack-help)
- [143: What is the cost of a big CSS-in-JS runtime?](#143-what-is-the-cost-of-a-big-css-in-js-runtime)
- [144: How do you lower the cost of an icon font or sprite in the bundle?](#144-how-do-you-lower-the-cost-of-an-icon-font-or-sprite-in-the-bundle)
- [145: How do you decide between a library and writing the code yourself?](#145-how-do-you-decide-between-a-library-and-writing-the-code-yourself)
- [146: What is a bundle size regression test?](#146-what-is-a-bundle-size-regression-test)
- [147: How do you tune the minimum chunk size in a bundler?](#147-how-do-you-tune-the-minimum-chunk-size-in-a-bundler)
- [148: What trade-offs come with aggressive code splitting for a content site?](#148-what-trade-offs-come-with-aggressive-code-splitting-for-a-content-site)
- [149: How do you plan a bundle optimization project for a large app?](#149-how-do-you-plan-a-bundle-optimization-project-for-a-large-app)
- [150: How would you explain bundle size and code splitting to a team with mixed experience?](#150-how-would-you-explain-bundle-size-and-code-splitting-to-a-team-with-mixed-experience)

---

# Easy Questions (1-50)

## 1: Why does bundle size affect page speed?

The browser has to download, parse, compile and run every byte of JavaScript before the page becomes usable. On a slow phone or a weak mobile network, a large bundle can delay the first render and the first time the user can click something. Less JavaScript means less download time and less work on the main thread.

## 2: What is a bundle?

A bundle is one or more output files that a bundler creates from your source code and its dependencies. The bundler follows every `import` and `require`, joins the modules into files the browser can load, and often minifies them. A bundle can be a single file or many chunks.

## 3: What is a chunk?

A chunk is one output file produced by the bundler. An app may have an entry chunk that starts the app, plus extra chunks that load later. Each chunk has its own file name and can be cached separately by the browser.

## 4: What is minification?

Minification removes whitespace, comments and dead code, shortens local variable names, and rewrites some expressions into shorter forms. The code behaves the same but the file gets smaller. Minifiers such as esbuild and Terser run as part of a production build.

## 5: What is the difference between minification and compression?

Minification changes the source code text. Compression, such as gzip or Brotli, is applied to the final file when the server sends it, and the browser decompresses it. The two work together: a minified file compresses to an even smaller size over the network.

## 6: What is gzip and what is Brotli?

Both are compression formats for text files. Gzip is older and supported almost everywhere. Brotli usually gives a smaller file than gzip for JavaScript and CSS, and modern browsers support it over HTTPS. Servers and CDNs normally send Brotli when the browser asks for it with the `Accept-Encoding` header and falls back to gzip otherwise.

## 7: How can you check the size of a production bundle?

Run the production build and read the output log, which lists each file and its size. For a closer look, open the files in a bundle analyzer. Check both the raw size and the gzipped or Brotli size, because the network cost depends on the compressed size.

## 8: What is tree shaking?

Tree shaking is the removal of code that is exported but never used. The bundler reads the `import` and `export` statements, marks what is actually used, and drops the rest. It works best with ES modules, because their static structure lets the bundler know what is used before the code runs.

## 9: Why do ES modules help tree shaking more than CommonJS?

ES modules use static `import` and `export` statements, so the bundler knows the full list of imports before it runs any code. CommonJS uses `require()` calls that run at runtime and can be created inside conditions, so the bundler cannot easily tell what is used. For this reason, packages should ship an ES module build and point to it with the `module` or `exports` field in `package.json`.

## 10: How do you import only what you need from a utility library?

Import the single function from a path or from an ES module build. For example, use `import { debounce } from 'lodash-es'` instead of `import _ from 'lodash'`. The first form lets the bundler drop the rest of the library. The second form often pulls in the whole library.

```js
// Pulls in the whole library in many setups
import _ from "lodash";
_.debounce(fn, 200);

// Lets tree shaking keep only debounce
import { debounce } from "lodash-es";
debounce(fn, 200);
```

## 11: What is code splitting?

Code splitting means breaking the bundle into several chunks so that the browser only loads the code for the current screen or feature. The rest is loaded later, when the user needs it. This lowers the size of the first download, which usually makes the first page load faster.

## 12: What is dynamic import?

A dynamic import uses the `import()` function. It takes a module path and returns a Promise that resolves to the module. The bundler puts the imported module in its own chunk and loads it on demand.

```js
button.addEventListener("click", async () => {
  const { renderChart } = await import("./chart.js");
  renderChart(data);
});
```

## 13: What is the difference between a static import and a dynamic import?

A static import is written at the top of a file and must be loaded before the module that contains it can run. A dynamic import runs at the point where the code calls `import()`, and it returns a Promise. Static imports keep code in the same chunk. Dynamic imports create a split point.

## 14: When should you split code with dynamic imports?

Split code that is large and not needed at first load. Good examples are a chart library used on one dashboard tab, a rich text editor behind a button, a PDF export feature, or a settings page. Do not split small modules that every page uses, because an extra request can cost more than the saved bytes.

## 15: What is route-based code splitting?

It is splitting the bundle by page or route. Each route loads its own chunk when the user visits it. Most frameworks support this directly, and it is usually the first and biggest win for a multi-page app.

## 16: How do you lazy load a React component?

Use `React.lazy` with a dynamic import, and wrap the lazy component in `Suspense` so React can show a fallback while the chunk loads.

```js
import { lazy, Suspense } from "react";

const Editor = lazy(() => import("./Editor.jsx"));

export function Page() {
  return (
    <Suspense fallback={<p>Loading editor...</p>}>
      <Editor />
    </Suspense>
  );
}
```

## 17: How do you lazy load a Vue component?

Use `defineAsyncComponent` with a function that returns a dynamic import. Vue then loads the component when it first renders.

```js
import { defineAsyncComponent } from "vue";

const Chart = defineAsyncComponent(() => import("./Chart.vue"));
```

## 18: How do you lazy load routes in Angular?

Use `loadComponent` for a single lazy route or `loadChildren` for a lazy feature area. Both take a function that returns a dynamic import. Angular creates a separate chunk for each lazy part.

```js
export const routes = [
  {
    path: "reports",
    loadComponent: () =>
      import("./reports/reports.component").then((m) => m.ReportsComponent),
  },
];
```

## 19: What is a vendor chunk?

A vendor chunk holds code from third-party packages in node_modules, such as React or a date library. Because this code changes less often than your own code, putting it in its own chunk helps the browser keep it in cache across deploys.

## 20: Why does splitting out vendor code help caching?

When you change one line in your app code, only the chunk that contains that line gets a new file name. The vendor chunk keeps the same hash, so the browser can reuse it from cache. This is why the bundler adds a content hash to file names.

## 21: What is a content hash in a file name?

It is a short string built from the file's content, placed in the output file name, such as `app-3f9a1c.js`. If the content changes, the hash changes and the browser downloads the new file. If the content stays the same, the browser can keep using its cached copy for a long time.

## 22: What does a bundler do with a dynamic import that has a fixed path?

It creates a separate chunk for that module, and the chunk loads when the `import()` call runs. If the module is also imported statically somewhere else in the app, the module stays in the main chunk and the dynamic import reuses it, so no extra download happens.

## 23: Do you need to split code for small apps?

Not always. A small app with a few kilobytes of code may not gain much from splitting. Splitting adds extra requests and some runtime overhead. Start by measuring. Split when a chunk is large or when a feature is only needed by some users.

## 24: What is a bundle analyzer?

A bundle analyzer is a tool that draws the contents of your bundles as a map, where each box is a module or package and its size. It helps you find the packages that cost the most. Common choices are `rollup-plugin-visualizer`, which works with Vite and Rollup, and `webpack-bundle-analyzer` for webpack.

## 25: How do you find out which package makes the bundle large?

Open the bundle analyzer and sort by size, or use `source-map-explorer` on the built files. You can also run `npm ls <package>` to see where a package comes from. Look for big libraries that you only use in a small part of the app.

## 26: What is the difference between a parsed size and a gzipped size?

The parsed size is the size of the JavaScript after minification, as the browser sees it when it parses the file. The gzipped or Brotli size is the number of bytes sent over the network. Users pay the download cost for the compressed size, and the browser pays the parse and compile cost for the parsed size.

## 27: What is a performance budget?

A performance budget is a limit that a team agrees to stay under, such as a maximum size for the main JavaScript file. It helps catch regressions before they reach users. Budgets can be checked in the build or in CI.

## 28: How do you set a size limit in a build?

Use a tool or a built-in setting. In webpack you can set `performance.maxEntrypointSize` and `performance.maxAssetSize`. Angular projects set budgets in `angular.json`. The `size-limit` package can check the size of packages or entry files in CI and fail when the limit is passed.

## 29: What is a polyfill?

A polyfill is code that adds a feature to a browser that does not support it, such as `Array.prototype.at` in an old browser. Polyfills add bytes to your bundle. The best way to lower the cost is to need fewer of them.

## 30: How can targeting modern browsers reduce bundle size?

If you target only browsers that support modern syntax and features, the bundler can skip transforms and polyfills it would otherwise add. Set the target in a `browserslist` entry or in the bundler option, and keep the list realistic for your users.

## 31: What is the build.target option in Vite?

It sets the JavaScript syntax level that the build output must support. A newer target keeps modern syntax, which is usually smaller and faster to parse. Vite's default target already matches modern browsers, so change it only when you have real users on older browsers.

## 32: What is the sideEffects field in package.json?

It tells the bundler whether a package's modules have side effects, such as changing a global or adding a CSS rule when imported. Setting `"sideEffects": false` tells the bundler that unused modules can be dropped. If a file has real side effects, list it in an array, for example `"sideEffects": ["*.css"]`.

## 33: Why do side effects stop tree shaking?

If a module runs code at the top level, such as registering a global, the bundler must keep the module even if none of its exports are used. A function call at the top level that the bundler cannot prove to be pure also blocks removal. Marking a call as pure with a `/* @__PURE__ */` comment helps the bundler drop it when the result is not used.

## 34: What is a barrel file?

A barrel file is an `index.js` file that re-exports many modules from one folder, so that users can write one import line. Barrel files are convenient, but in some setups they make bundlers load more modules than needed, which slows builds and can grow the bundle. Import from the specific file when you can.

## 35: How do you load CSS on demand?

Put CSS for a split route or component in the same dynamic import, or let the bundler create a separate CSS file for each chunk. Vite does this by default with `build.cssCodeSplit`, which is on unless you turn it off.

## 36: What is preload in HTML?

It is a `<link rel="preload">` tag that tells the browser to fetch a resource early because the page will need it soon. It is useful for a font or a critical file that the browser would otherwise find late. Do not use it for everything, because too many preloads compete with each other for bandwidth.

## 37: What is modulepreload?

It is a `<link rel="modulepreload">` tag that fetches and parses an ES module before the script that imports it runs. Vite adds these tags automatically for the chunks the entry needs first. It cuts the time between fetching one module and the next in a chain of imports.

## 38: What is prefetch?

Prefetch tells the browser to download a resource at low priority, usually while the browser is idle, so that it is ready when the user goes to the next page. You can trigger a dynamic import on hover, and the module cache will reuse the chunk when the user clicks.

```js
const link = document.querySelector("#reports-link");

link.addEventListener("mouseenter", () => {
  import("./reports/reports.js"); // starts download, result is cached
});
```

## 39: Does type="module" on a script tag change how the browser loads code?

Yes. Module scripts are deferred by default, so they run after the HTML is parsed, and the browser can fetch them in parallel with the rest of the page. Older browsers used a separate `nomodule` script for legacy bundles. Modern builds usually need only the module script.

## 40: What is the cost of sourcemaps for users?

Source maps are not downloaded by the browser unless developer tools are open. They do not slow down normal visitors. They do take space on the server and in the build output, so many teams upload them to an error tracking service and do not serve them publicly.

## 41: Should you minify code during development?

No. Minification is for production builds. In development, bundlers skip it so that rebuilds are faster and the error messages are easier to read. The dev server in Vite serves modules on demand, so the cost of development builds is spread across the page loads.

## 42: What does a define option do in a bundler?

It replaces an identifier with a fixed value at build time. For example, replacing `process.env.NODE_ENV` with `"production"` lets the bundler remove development-only branches. This removes code that never runs in production and makes the bundle smaller.

## 43: Why do libraries sometimes ship large files for the browser?

Some libraries include code for many environments, such as older browsers, server-only features and all locales. Choosing an ES module build, a smaller package, or a subpath import often avoids this extra code. Check the package's `exports` field to see which builds it offers.

## 44: What is the difference between a dependency and a devDependency for bundle size?

Dependencies can end up in the browser bundle if your app imports them. Dev dependencies, such as test tools and linters, should never be imported by app code, so they never reach the bundle. Keep build-only tools in `devDependencies` and check that the app does not import them by accident.

## 45: What is Moment.js locale loading and why is it a problem?

Moment.js loads locale files through `require` and can pull in all locales if you import it in a standard way. This made the bundle much larger than most apps needed. Many teams switched to smaller date libraries, or import only the one locale they need.

## 46: How do icons affect bundle size?

Icon libraries often export hundreds of icons from one entry file. If you import from the root of the package, the bundle can grow quickly. Import each icon by its own path or use a package that supports tree shaking for icons, and check the result in the bundle analyzer.

## 47: What is a chunk load error?

It is an error that happens when the browser cannot load a dynamically imported chunk, for example after a new deploy removes the old file name. The app can catch the error and reload the page, or show a message asking the user to refresh.

## 48: Why might a dynamic import take a long time even if the chunk is small?

The browser has to wait for the network, and the chunk may depend on other chunks that load one after the other. Each request adds latency. A slow server, no caching or a long chain of dependencies can make a small chunk feel slow.

## 49: How do you check whether a chunk is used on the first page load?

Open the network panel in browser developer tools, reload the page and filter for JavaScript files. Chunks that load on the first page are the ones that add to the start-up time. You can also check the coverage tab to see how much of each loaded file runs.

## 50: What is the first thing to try when a bundle is too big?

Measure it with a bundle analyzer, find the largest package or feature, and check whether it is needed at first load. Then try the simplest fix first: import only what you need, remove unused packages, or split the feature with a dynamic import. Measure again after each change.

# Moderate Questions (51-100)

## 51: How do you configure manual chunks in Vite?

In the build config, you can group packages into named chunks with `manualChunks`. Vite 7 and earlier take this under `build.rollupOptions.output.manualChunks`. Vite 8 runs on Rolldown, so check the Vite 8 migration guide for the current option name before you copy an old config. Keep the groups few and large, because many small chunks add requests.

## 52: What is the risk of too many manual chunks?

Each chunk is a separate request, and each request adds latency, especially over HTTP/1.1 or on slow networks. Splitting the same code into many tiny chunks can make the page slower than one medium chunk. Also, a chunk that imports another chunk can create a waterfall of requests. Start with a few groups and measure.

## 53: How does webpack decide how to split chunks?

It uses the `optimization.splitChunks` setting. The default config moves modules that are shared by several chunks, or that come from `node_modules` and are large enough, into separate chunks. You can add `cacheGroups` to control which modules go into which chunk.

## 54: What does the minSize option in webpack splitChunks do?

It sets the minimum size, in bytes, that a module group must reach before webpack creates a separate chunk for it. A high value avoids tiny chunks. A low value creates more chunks, which may help caching but adds requests.

## 55: How do you name a dynamic chunk in webpack?

Add a magic comment inside the `import()` call, such as `/* webpackChunkName: "chart" */`. This sets the file name for the chunk, which makes the bundle analyzer and network logs easier to read. Names are not needed for the browser to work, so use them mainly for debugging and reports.

## 56: What do webpackPrefetch and webpackPreload do?

They are magic comments that tell webpack to add a `<link rel="prefetch">` or `<link rel="preload">` tag for the chunk. `webpackPrefetch` loads the chunk when the browser is idle. `webpackPreload` loads it with the page, so use it only for code the user needs right away.

```js
button.addEventListener("click", () => {
  import(
    /* webpackChunkName: "report" */ /* webpackPrefetch: true */ "./report.js"
  );
});
```

## 57: Why does a dynamic import with a variable path create many chunks?

Bundlers cannot know the exact file at build time, so they create one chunk for each file that matches the pattern. For example, `import('./pages/' + name + '.js')` may include every file in the folder. Use an explicit map from names to imports so the bundler knows exactly what to split.

```js
const pages = {
  home: () => import("./pages/home.js"),
  billing: () => import("./pages/billing.js"),
};

async function loadPage(name) {
  const load = pages[name];
  if (!load) throw new Error(`Unknown page: ${name}`);
  return load();
}
```

## 58: How does import.meta.glob work in Vite?

It lets you load many files that match a pattern. By default it returns a map of loader functions, so each file becomes its own chunk. With the `eager: true` option, it imports all matching files in the main chunk, which is useful only for small files used at start-up.

```js
const modules = import.meta.glob("./widgets/*.js");
// modules['./widgets/clock.js']() loads one widget on demand
```

## 59: What is the cost of creating a lot of small chunks?

Each chunk needs its own network request, parse and module setup. Shared code can also get duplicated across chunks if the split is not planned. The overhead is small for a few chunks and becomes real when there are dozens of chunks loading in a row.

## 60: Why do dynamic imports sometimes duplicate code?

If two chunks both import the same module, and that module is not placed in a shared chunk, the bundler may copy it into both. Shared chunks solve this. Check the bundle analyzer for the same package showing up in several outputs, and tune the chunk grouping if it does.

## 61: How do you avoid a waterfall of chunk requests?

A waterfall happens when chunk A loads only after the browser finishes loading the entry, and chunk B loads only after A is done. Flatten the tree by moving shared code into a common chunk, or preload the chunks the next screen needs. Vite's `modulepreload` tags reduce the waterfall for the first chunks.

## 62: What is esbuild and why is it fast?

esbuild is a bundler and minifier written in Go. It parses and prints code in parallel and does most work in one pass, so it builds much faster than JavaScript-based tools. It is often used for the transform step inside other tools and for server-side bundles.

## 63: How do you bundle a Node.js app with esbuild?

Call `esbuild.build` with the entry point, `bundle: true` and a `platform` of `node`. Mark packages that should stay outside the bundle as `external`, and minify if you want a smaller output.

```js
import { build } from "esbuild";

await build({
  entryPoints: ["src/server.js"],
  bundle: true,
  platform: "node",
  format: "esm",
  target: "node22",
  outdir: "dist",
  minify: true,
  external: ["sharp"], // native modules stay outside the bundle
});
```

## 64: What are the limits of esbuild for bundle size work?

esbuild does not type check your code, so you still need `tsc --noEmit` in CI. Its code splitting and minification can produce output that is a little larger than Terser's or Rolldown's in some cases. It also has fewer plugins and less advanced tree shaking than Rollup in some edge cases.

## 65: How do you get an analysis file from esbuild?

Set `metafile: true` in the build options. esbuild then returns a `metafile` object that lists every input and output, with byte sizes. You can save it as JSON and pass it to `esbuild.analyzeMetafile` to print a readable report.

```js
import { build, analyzeMetafile } from "esbuild";

const result = await build({
  entryPoints: ["src/main.js"],
  bundle: true,
  minify: true,
  outdir: "dist",
  metafile: true,
});

console.log(await analyzeMetafile(result.metafile));
```

## 66: What is Rollup's role in the Vite world?

Rollup was the default bundler for Vite for many years. It is known for good tree shaking and clean ES module output, and many Vite plugins were written for it. In Vite 8, Rolldown replaces the Rollup and esbuild combination for production builds, and Rolldown keeps Rollup-compatible plugin hooks so most plugins still work.

## 67: What is Rolldown?

Rolldown is a bundler written in Rust, built to be compatible with the Rollup plugin API and faster than the JavaScript-based Rollup. Vite 8 uses it for production builds. Rolldown 1.0 came out in 2026, so check the Vite and Rolldown release notes for the exact version you use.

## 68: What changed in Vite 8 for the build pipeline?

Vite 8 uses Rolldown for bundling and Oxc for transforms, where Vite 7 used Rollup and esbuild. The team reported much faster production builds. Vite 8 also switched CSS minification from esbuild to Lightning CSS by default, so check your CSS output after you upgrade.

## 69: How do you compare build times fairly between bundlers?

Use the same app, the same dependencies and the same machine. Run each build several times, discard the first run, and compare the median. Turn off caches that favor one tool, and report the output size as well as the time, because a faster build that ships a bigger bundle is not always a win.

## 70: What is a minifier and which ones are common?

A minifier shortens and rewrites JavaScript to a smaller form. Common options are Terser, which is slower but very thorough, esbuild's minifier, which is much faster, and SWC's minifier. Rolldown and Vite ship their own minification stage. The best choice depends on how much build time you can spend.

## 71: What does drop_console do?

It is a Terser option that removes `console.*` calls from the output. It can make the bundle smaller and avoid leaking data to the console. Esbuild has a similar effect through the `pure` option, which marks calls such as `console.log` as side-effect free so they can be dropped.

## 72: What is the cost of a sourcemap in a build?

A sourcemap is an extra file that maps the minified code back to the source. It makes the build slower and the output larger, but it does not change what users download. You can choose an inline map for development and a hidden map for production, or disable maps when you do not need them.

## 73: What is the assetsInlineLimit option in Vite?

It sets the size under which small files, such as icons or tiny images, are inlined as data URLs in the bundle. Inlining saves one request but makes the bundle bigger and cannot be cached on its own. The default is about 4 KB, so raise or lower it based on how many small assets the app has.

## 74: Why is a large image import a bundle problem?

If you import an image into JavaScript, the bundler can inline it as a data URL, which makes the JavaScript file bigger and slower to parse. Keep large images as separate files, load them with a URL, and use modern formats such as WebP or AVIF.

## 75: How do you avoid loading a heavy library until it is needed?

Move the code that uses the library into a module and load that module with a dynamic import. Only call the import when the user takes the action that needs the library. For example, load a PDF library when the user clicks export, not when the page first opens.

## 76: What is a lazy hydration and how does it relate to bundle size?

Lazy hydration means the framework waits to attach event handlers and state to a server-rendered part of the page until it is needed. It lowers the work at start-up even if the bundle size stays the same. Some frameworks support it through islands or partial hydration.

## 77: How do server components reduce client bundle size?

Server components run on the server and send their output, not their code, to the browser. Code that only runs on the server, such as database access, does not ship to the client. Client components are still bundled and sent. The benefit is that large server-only libraries never reach the browser.

## 78: How do you keep a server-only package out of a client bundle?

Put the code in a server-only file or module and make sure the client code does not import it. Some frameworks give a marker package, such as `server-only`, that causes a build error if a client module imports it. Check the bundle analyzer to confirm the package is absent from the client output.

## 79: What is the difference between a development and production build for bundle size?

A production build minifies code, removes development-only code, and applies tree shaking with the production environment set. A development build keeps more code for debugging and often includes extra warnings. Always measure size on a production build, and never compare a development bundle with a production one.

## 80: Why does the NODE_ENV value matter for React bundles?

React checks `process.env.NODE_ENV` and includes development warnings only when it is not `production`. When the bundler replaces the value at build time, it can remove those checks and the large development code. A missing define makes the React bundle much larger.

## 81: What is module federation?

Module federation lets separate builds share code at runtime. One app can load a component or module from another app without bundling it in. It can reduce duplicate code between micro frontends, but it adds network requests and needs careful version control of shared libraries.

## 82: How do you avoid shipping two copies of the same library?

Duplicate copies happen when different packages depend on different versions. Check the tree with `npm ls <package>`, then dedupe with your package manager. Use `pnpm dedupe` or the `overrides` field in `package.json` for npm to force one version when the versions are compatible.

## 83: How can Node.js packages make a bundle larger than expected?

A package may import polyfills for Node built-ins, such as `buffer` or `process`, because it was written for Node. Bundlers then add browser versions of these modules. Remove the package, replace it with a browser-friendly option, or import only the function you need.

## 84: What does the externals option do in a bundler?

It tells the bundler to leave a module out of the output and to load it from the environment at run time. This is common for server bundles, where you keep native modules outside, and for libraries that the host page already provides, such as React in a widget.

## 85: How does code splitting work with service workers?

A service worker can cache chunks after the first visit, so later loads come from the local cache. You can precache the entry and common chunks, and cache other chunks at run time. Make sure the cache is updated on deploy so the user does not run old code with new HTML.

## 86: What is a chunk loading retry strategy?

When a chunk fails to load, the app retries the request a few times with a short delay. If it still fails, the app can reload the page to get the latest HTML and chunk names. This keeps users from getting stuck after a deploy changes the file hashes.

## 87: Why is a long import chain a problem for start-up?

Each import in the chain is a request that waits for the previous file to be parsed. A chain of five modules can take five round trips even if each file is small. Flatten the chain by importing needed modules directly from the entry, or by using preload hints.

## 88: What is the effect of a CDN on bundle size?

A CDN does not make the file smaller, but it lowers the time to fetch it by serving it from a location close to the user. It also caches files across visits and can compress them with Brotli. Combine a CDN with good caching headers and hashed file names.

## 89: What cache headers should a hashed JavaScript file have?

Files with a content hash in the name can be cached for a long time, often with `Cache-Control: public, max-age=31536000, immutable`. The HTML that points to them should use a short cache or no cache, so users get the new file names after each deploy.

## 90: Why does the entry file need a different cache policy than the chunks?

The entry file, usually an HTML file, lists the names of the current JavaScript files. If the browser caches it for too long, it keeps asking for old chunk names that may no longer exist. The hashed chunks can be cached for a long time, but the HTML must be checked often.

## 91: How do you measure real user impact of a bundle change?

Use real user monitoring or the Performance API to track metrics such as Largest Contentful Paint, Interaction to Next Paint, and the time a long task blocks the main thread. Compare the same route before and after the change, across many users, because lab tests on a fast machine can hide the problem.

## 92: What is a long task and why does a big bundle cause one?

A long task is a block of main-thread work that lasts more than 50 milliseconds. Parsing, compiling and running a large script can create one, and during that time the page does not respond to input. Split large modules so the work happens in smaller steps.

## 93: What is requestIdleCallback used for in code loading?

It runs a callback when the browser is idle. Some apps use it to start loading a non-critical chunk after the page has finished its first render. Use it carefully, because it is not supported in every browser and an idle callback can run late on a busy page.

## 94: How do you keep a route from loading unused providers?

Move providers and setup code into the route that needs them, or into a lazy module. A global store, theme or analytics script that loads on every page adds to the entry chunk. Check the analyzer to see what the entry chunk contains.

## 95: What is a common cause of a big entry chunk?

A large entry chunk often comes from a heavy library imported at the top of the app, such as a chart or a markdown renderer. It can also come from a barrel file that pulls in many components, or from a global import of a utility library. Move these imports to the place they are used.

## 96: How do you use the Chrome DevTools Coverage tab?

Open the Coverage tab, reload the page, and record. It shows the percentage of each loaded file that ran during the session. A file with a low used percentage is a good candidate for splitting or for removing unused code.

## 97: Why can unused CSS be as costly as unused JavaScript?

The browser must download, parse and match unused CSS rules against the page, which costs time and memory. Tools such as PurgeCSS or a framework that splits CSS per route can remove the unused rules. Keep CSS modules or scoped styles close to the component that uses them.

## 98: How do you handle a dependency that is only used in a test?

Keep it in `devDependencies` and check that no file in the app imports it. Tools such as `knip` or your linter's import rules can report unused and misplaced imports. A test-only package in the app code can add a lot to the bundle without anyone noticing.

## 99: What is the difference between tree shaking and dead code elimination?

Tree shaking is a kind of dead code elimination that is focused on unused exports and modules. Dead code elimination is a wider term that also covers code the minifier or the compiler can prove is never reached, such as an `if (false)` branch after a constant replacement. Both help, and each works best with clear code.

## 100: What is the most common mistake when trying to shrink a bundle?

The most common mistake is changing code without measuring before and after. Teams often spend time on a small package while a large one or a duplicate copy stays in the bundle. Start with the analyzer, change the largest item, and confirm the result in the build output.

# Advanced Questions (101-150)

## 101: How does the browser turn a JavaScript file into running code, and what does that cost?

The browser downloads the file, scans it, parses it into a syntax tree, compiles it to bytecode, and then runs it. Parsing and compiling happen on the main thread and cost roughly in proportion to the size of the code. A smaller bundle reduces these costs. Code that is not run still costs parse time, unless the engine can use lazy parsing for it.

## 102: What is lazy parsing in JavaScript engines?

Engines such as V8 do a fast pre-parse of functions that are not called right away, and they fully compile a function only when it runs. This reduces start-up cost for large files with many unused functions. It does not remove the download cost, so shipping less code is still the bigger win.

## 103: How do you design chunk boundaries for a large app?

Start from the user flows. Put code needed on every page in the entry chunk, put route-specific code in route chunks, and put heavy optional features in their own chunks. Group shared code by how often it changes, so that stable vendor code stays cached. Review the graph of chunks after each change, because the boundaries that look clean in code can produce many requests in practice.

## 104: How do you read a chunk graph?

Use the bundler's metafile or the analyzer's graph view. Find the entry chunk and follow its imports. Look for long chains, large shared chunks loaded on every route, and chunks that are loaded but not used on the first screen. The goal is a shallow tree with few large requests in the critical path.

## 105: What is the critical rendering path for JavaScript?

It is the set of resources the browser must load before the first render. Scripts that block parsing, such as a plain script tag in the head, delay the render. Use `defer` or `type="module"` for app scripts, and keep the critical path short by moving optional code out of the entry.

## 106: Why do async and defer matter for bundled scripts?

Both let the browser download the script without stopping the HTML parser. `defer` runs the script after the document is parsed, in order. `async` runs it as soon as it downloads, in any order. Module scripts behave like `defer` by default, which suits most app bundles.

## 107: How do you design a bundle split for a micro frontend shell?

Keep the shell small and load each micro frontend as its own chunk or remote entry. Share the core libraries through a common runtime, such as module federation, so that each team does not ship its own copy. Set a budget for the shell and for each remote, and watch the total number of requests, because every remote adds a network round trip.

## 108: What trade-off does shared runtime code create in module federation?

Sharing reduces the total size, but it ties the versions of teams together. A shared library must be compatible across all remotes, and a version mismatch can break a page at run time. Teams need an agreed upgrade process, and the shared singleton can make rollbacks harder.

## 109: How does a bundler handle circular imports, and why does it matter for size?

Circular imports can prevent a bundler from removing unused code cleanly, because one module keeps another alive. They can also cause the code to run in an unexpected order, which breaks the tree shaking analysis. Break cycles by moving shared types or helpers into a separate module.

## 110: Why can export * make tree shaking less effective?

`export *` re-exports everything from a module. Some bundlers and setups handle it well, but in others it makes it harder to know which names are used, and it can keep a module alive even when only one name is imported. Explicit named exports give the bundler clearer information.

## 111: How do you find a side effect that blocks tree shaking?

Build with the bundler's warning or debug output for side effects, or check the output file for a module whose top-level code still runs. Common cases are a polyfill import, a global assignment or a CSS import. Mark the file as side-effect free if it is safe, or move the side effect into a function that runs only when needed.

## 112: What is a pure annotation and how do you use it correctly?

A `/* @__PURE__ */` comment before a call tells the minifier that the call has no side effects. If the result is unused, the minifier can drop the call. Use it only when the call is truly pure, because a wrong annotation can delete code that does something important.

```js
// Safe to drop if the result is never used
const schema = /* @__PURE__ */ createSchema({ strict: true });
```

## 113: How do you reduce the size of a big framework runtime?

Use the production build, keep the framework version current because newer versions often shrink the runtime, and remove unused framework features, such as dev-only helpers. Some frameworks let you disable unused components or features with a compile-time flag. Measure the runtime separately from your app code.

## 114: How does a compiler-based framework reduce bundle size?

Some frameworks compile components into small, targeted update code instead of shipping a large general-purpose runtime. This keeps the size of each component low, and unused parts can be dropped by tree shaking. The effect depends on the framework, so measure a real app before and after a change.

## 115: What are the costs of a very large number of routes with lazy loading?

Each route adds chunks and metadata, and the router may need to load its config on start-up. If many routes share code, each route may also load a copy of common modules unless they are in shared chunks. Measure the entry size as the route count grows, and group related routes when needed.

## 116: How do you prefetch the next route without over-fetching?

Prefetch on link hover, on focus, or when the link enters the viewport, and limit the number of prefetches at once. Skip prefetch on slow connections or when the user has enabled data saving, which you can detect with the `navigator.connection` API where it is supported.

## 117: What is the cost of prefetching too much?

Prefetching uses bandwidth and battery, and it can slow down the main content by competing for the network. It can also fill the browser cache with files the user never opens. Prefetch only the most likely next step, and stop when the network is busy.

## 118: How do you handle the Brotli compression level?

Brotli has quality levels from 0 to 11. Build pipelines usually compress at a high level, such as 11, once during the build, and serve the pre-compressed files. Dynamic compression on the server uses a lower level, such as 4 to 6, because higher levels take too much CPU time for each request.

```js
import { brotliCompressSync, constants } from "node:zlib";
import { readFileSync, writeFileSync } from "node:fs";

const input = readFileSync("dist/app.js");
const output = brotliCompressSync(input, {
  params: { [constants.BROTLI_PARAM_QUALITY]: 11 },
});
writeFileSync("dist/app.js.br", output);
```

## 119: What is the trade-off with pre-compressed files?

Pre-compressed files cost nothing at request time and have the best ratio, but the server must be set to serve them, and it must choose the right file based on the `Accept-Encoding` header. They also add files to the output. Make sure the CDN or server does not serve a stale `.br` file after a deploy.

## 120: How do you measure the effect of a polyfill on a bundle?

Build once with the polyfills and once without, using the same target, then compare the gzipped sizes and the number of polyfill modules in the analyzer. Check which browsers in your analytics need each polyfill. Many polyfills are needed only for old browsers that your app no longer supports.

## 121: What is the useBuiltIns: 'usage' option in Babel?

It is an option for `@babel/preset-env` that adds only the polyfills for the features the code actually uses, based on the target browsers. It avoids adding a full polyfill set. The core-js version must match the option, and the polyfills are still added to the bundle, so keep the targets modern.

## 122: Why should you avoid importing the full core-js package?

Importing all of core-js can add a large amount of code that the target browsers do not need. Use only the polyfills you need, or let the transform add them based on usage. Targeting modern browsers removes most of them.

## 123: How do you keep the polyfill cost low for a modern-only app?

Set the browserslist to the browsers you support, for example a list built on browser support data. Avoid importing global polyfill packages that the platform already provides. Use feature detection to load a polyfill only when the browser needs it, and load it with a dynamic import.

```js
if (!("structuredClone" in globalThis)) {
  await import("./polyfills/structured-clone.js");
}
```

## 124: How does Node.js bundling for serverless functions help cold starts?

A serverless platform loads the function code on the first request, so the time to load the code adds to the cold start. Bundling the function into one file with esbuild lowers the number of files the runtime must resolve, and marking large native modules as external keeps the bundle manageable. Measure the cold start after each change.

## 125: Why should a serverless bundle avoid large SDKs?

A large SDK adds parse time and memory to every cold start. Use the modular client packages, such as the AWS SDK v3 clients that you import one service at a time, instead of a full SDK that includes every service. This keeps the function small and fast to start.

## 126: What is a .size-limit check and how does it run in CI?

`size-limit` measures the size of a package or file as a bundler would produce it, then compares it with a limit you set. In CI, a failed check stops the pipeline. It is useful for a library, because it catches a growth in the published size before a release.

## 127: How do you set budgets per route rather than for the whole app?

Build each route entry with its own check, or measure the chunk list for each route using the build metafile. Compare the total of the entry plus the route chunks with a route budget. A total budget hides a single route that grows too much, so per route budgets help teams see the cost of each screen.

## 128: What should happen when a budget fails in CI?

The build should fail with a clear message that names the file, its size, and the limit. The author can then either shrink the code or agree to raise the limit in the same pull request. Raising a limit should need a reason, so that budgets do not drift upward over time.

## 129: What is the risk of measuring only the gzipped size?

Gzipped size hides the cost of parsing and running the code, which depends on the uncompressed size. Two files with the same gzipped size can cost very different amounts of CPU time. Track parsed size too, especially for script-heavy pages.

## 130: How do you test whether a split chunk actually loads late enough?

Use the network and performance panels to check when a chunk is requested. Also check whether the route waits for the chunk before showing content, which can hide the benefit of splitting. A loading state that appears fast can still be bad if the next view then waits for another chunk.

## 131: What happens to the HTTP request count when you split code?

Each chunk adds a request. With HTTP/2 and HTTP/3, the cost of extra requests is lower because connections are shared and multiplexed, but it is not zero. Each request still has its own headers, its own queue time and its own cache lookup. Balance the number of chunks with their size.

## 132: How does Cache-Control: immutable help with chunk caching?

The `immutable` directive tells the browser that a file will not change during its max age. The browser does not check for a new copy when the user reloads, which saves revalidation requests. It fits hashed chunks because a new version gets a new name.

## 133: How do you handle a deploy that removes an old chunk?

Keep old chunks on the CDN for a while after a deploy, so users with an older HTML page can still load them. Remove them only after the old version is gone from active sessions. Add a chunk load retry that reloads the page when a chunk cannot be fetched.

## 134: What is the effect of a source map on the production CDN?

If a source map is served publicly, anyone can read the source code, and the map file adds bandwidth only when someone downloads it. Most teams upload maps to an error tracker and remove them from the public output. This keeps the public bundle clean and protects the code.

## 135: Why can a CDN return a stale chunk after a deploy?

If the CDN caches the HTML page with a long lifetime, the page still points to old chunk names. Or the CDN may return a cached chunk under an unchanged name when the build used a fixed file name. Use hashed names for chunks and purge or short-cache the HTML on each deploy.

## 136: How do you split a large data file out of the bundle?

Store large static data, such as a country list or a lookup table, as a JSON file that the app fetches with `fetch`, or load it with a dynamic import when needed. Keep small data inline. Large inline data slows the parse of the main bundle and cannot be cached on its own.

## 137: What is the performance cost of a large JSON import?

Importing a JSON file into JavaScript makes the bundler inline its contents, which adds a parse step to the start-up. A large JSON file can slow the parse of the main chunk. Load it on demand with `fetch`, and cache the response in the service worker or in memory.

## 138: How does the bundler handle import.meta.env values in Vite?

Vite replaces the values of environment variables that start with the expected prefix at build time. Only those values reach the bundle, so keep secrets out of client-side environment variables. Using the replaced values lets the minifier remove branches that check for development mode.

## 139: What is the effect of a bundler plugin that transforms every file?

A plugin that runs on every file slows the build, and a bug in its transform can add code to every module. Plugins that parse code with a full JavaScript parser are costly. Limit the plugin with an include filter, and check the output for unexpected code.

## 140: How do you find duplicated code across chunks?

Use the analyzer's module list and look for a package that appears in several chunks, or use a tool that reports the same module in several outputs. Duplication often comes from a shared module that is not grouped into a shared chunk. Fix it with a manual chunk or a common module that every route uses.

## 141: What is the effect of a bundle containing many small modules instead of a few big ones?

Each module adds a small overhead for the module loader and for the bundler's wrapper code. A bundle with thousands of tiny modules can be slower to start than one with the same code in fewer modules. Bundlers often merge modules at build time, but the start-up cost still depends on how the code is shaped.

## 142: How does concatenateModules in webpack help?

Module concatenation, also called scope hoisting, merges modules that are imported in a simple way into one scope. It removes wrapper code and lowers the bundle size and start-up cost. It is enabled in production mode by default, and it only works for modules that use ES module syntax.

## 143: What is the cost of a big CSS-in-JS runtime?

A CSS-in-JS library sends its runtime code and generates styles while the page runs. This costs parse time and main-thread work, and it can grow with the number of styled components. Compile-time styling tools or zero-runtime options reduce this cost when they fit the app.

## 144: How do you lower the cost of an icon font or sprite in the bundle?

An icon font loads a separate file that must be downloaded before icons show, and an inline SVG sprite adds markup to the page. Load only the icons you need, or use SVG files that load on demand. Check the number of bytes each icon adds to the bundle and the first render.

## 145: How do you decide between a library and writing the code yourself?

Compare the bytes the library adds to the bundle with the bytes of the code you would write for your use case. A small helper function that you need once may cost less than a large library. Count the maintenance cost too, because a library gives you tests and updates that your own code does not.

## 146: What is a bundle size regression test?

It is a check in CI that compares the new build size with the size from the main branch, and reports the change for each file. It flags a pull request that adds a large dependency or a missed split. Store the baseline in the repo or in the CI cache, and make the report part of the review.

## 147: How do you tune the minimum chunk size in a bundler?

Set a minimum size for shared chunks, so the bundler does not create tiny shared files that add requests. Set a maximum size for initial chunks, so the bundler splits a large entry further. Check both values in the analyzer, and test the result on a real network profile, because the best value depends on the app and the user's connection.

## 148: What trade-offs come with aggressive code splitting for a content site?

Aggressive splitting can make each page fast on its own, but it adds loading states, more requests and more places for chunk load errors. For a content site where most visitors read one page, a small entry with per-page chunks is usually better. Test with real navigation paths, not only with a single page load.

## 149: How do you plan a bundle optimization project for a large app?

Set a baseline for the current size and key metrics on the most common routes. Find the largest contributors with the analyzer, fix the top few items, and set budgets so the gains stay. Measure the effect on real users after each release. Keep a short list of follow-up tasks rather than making many changes at once.

## 150: How would you explain bundle size and code splitting to a team with mixed experience?

Say that every byte of JavaScript costs download time, parse time and run time, and that the goal is to send only the code needed for the current screen. Show the analyzer output for the real app, name the largest items, and agree on a budget. Then pick one change, measure it, and keep the rule that a new dependency must justify its size.
