# Next.js Bundle Analyzer Interview Questions and Answers

_Last updated: December 11, 2026_

150 Next.js Bundle Analyzer interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced.

The answers target Next.js 16.5 (latest 16.5.1 at the time of writing) and `@next/bundle-analyzer` 16.5.1. Next.js 16 uses Turbopack by default, so the answers explain which analyzer works with which bundler: the `@next/bundle-analyzer` plugin reads webpack output, and the built-in analyzer started as `next experimental-analyze` in 16.1 and is run as `next analyze` in newer 16.x releases.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is the Next.js Bundle Analyzer?](#1-what-is-the-nextjs-bundle-analyzer)
- [2: What is the difference between @next/bundle-analyzer and the built-in Turbopack analyzer?](#2-what-is-the-difference-between-nextbundle-analyzer-and-the-built-in-turbopack-analyzer)
- [3: Why do you need a bundle analyzer in a Next.js project?](#3-why-do-you-need-a-bundle-analyzer-in-a-nextjs-project)
- [4: What is the difference between a bundle and a chunk?](#4-what-is-the-difference-between-a-bundle-and-a-chunk)
- [5: What does the treemap in the analyzer show?](#5-what-does-the-treemap-in-the-analyzer-show)
- [6: What is a module in bundle analysis terms?](#6-what-is-a-module-in-bundle-analysis-terms)
- [7: What do the stat size and parsed size mean?](#7-what-do-the-stat-size-and-parsed-size-mean)
- [8: Why does gzip size matter more than raw size for network transfer?](#8-why-does-gzip-size-matter-more-than-raw-size-for-network-transfer)
- [9: How do you install the @next/bundle-analyzer plugin?](#9-how-do-you-install-the-nextbundle-analyzer-plugin)
- [10: How do you wire the plugin into next.config?](#10-how-do-you-wire-the-plugin-into-nextconfig)
- [11: What does the enabled option do?](#11-what-does-the-enabled-option-do)
- [12: How do you run a webpack bundle analysis?](#12-how-do-you-run-a-webpack-bundle-analysis)
- [13: Why does the plugin produce no report when Turbopack builds the app?](#13-why-does-the-plugin-produce-no-report-when-turbopack-builds-the-app)
- [14: How do you run the built-in Turbopack analyzer?](#14-how-do-you-run-the-built-in-turbopack-analyzer)
- [15: What does the --output flag do for next analyze?](#15-what-does-the---output-flag-do-for-next-analyze)
- [16: Where does the built-in analyzer write its files?](#16-where-does-the-built-in-analyzer-write-its-files)
- [17: What does the openAnalyzer option control?](#17-what-does-the-openanalyzer-option-control)
- [18: What does the analyzerMode option control?](#18-what-does-the-analyzermode-option-control)
- [19: When would you choose the json analyzer mode?](#19-when-would-you-choose-the-json-analyzer-mode)
- [20: Which report files does the plugin generate?](#20-which-report-files-does-the-plugin-generate)
- [21: What is the difference between a client bundle and a server bundle?](#21-what-is-the-difference-between-a-client-bundle-and-a-server-bundle)
- [22: What is a Client Component in the App Router?](#22-what-is-a-client-component-in-the-app-router)
- [23: What does the 'use client' directive do to the bundle?](#23-what-does-the-use-client-directive-do-to-the-bundle)
- [24: What is a barrel file?](#24-what-is-a-barrel-file)
- [25: What is tree shaking and why does it matter for analysis?](#25-what-is-tree-shaking-and-why-does-it-matter-for-analysis)
- [26: How do you read the import chain for a module in the Turbopack analyzer?](#26-how-do-you-read-the-import-chain-for-a-module-in-the-turbopack-analyzer)
- [27: How do you filter the Turbopack analyzer by route?](#27-how-do-you-filter-the-turbopack-analyzer-by-route)
- [28: How do you filter the built-in analyzer by client and server?](#28-how-do-you-filter-the-built-in-analyzer-by-client-and-server)
- [29: What does the --port option do for next analyze?](#29-what-does-the---port-option-do-for-next-analyze)
- [30: What does the --snapshot option do?](#30-what-does-the---snapshot-option-do)
- [31: What is optimizePackageImports for?](#31-what-is-optimizepackageimports-for)
- [32: What is a dynamic import in JavaScript?](#32-what-is-a-dynamic-import-in-javascript)
- [33: What is next/dynamic?](#33-what-is-nextdynamic)
- [34: How do you turn off server rendering for a component loaded with next/dynamic?](#34-how-do-you-turn-off-server-rendering-for-a-component-loaded-with-nextdynamic)
- [35: What is the difference between lazy loading and code splitting?](#35-what-is-the-difference-between-lazy-loading-and-code-splitting)
- [36: Why does splitting by route help?](#36-why-does-splitting-by-route-help)
- [37: What is a duplicate package in a bundle?](#37-what-is-a-duplicate-package-in-a-bundle)
- [38: How do you find duplicate packages in the dependency tree?](#38-how-do-you-find-duplicate-packages-in-the-dependency-tree)
- [39: What is a third-party script?](#39-what-is-a-third-party-script)
- [40: What does next/script do?](#40-what-does-nextscript-do)
- [41: What does the strategy prop of next/script control?](#41-what-does-the-strategy-prop-of-nextscript-control)
- [42: What is a size budget?](#42-what-is-a-size-budget)
- [43: Why doesn't next build print JS bundle sizes anymore?](#43-why-doesnt-next-build-print-js-bundle-sizes-anymore)
- [44: What is a Server Component and how does it affect the bundle?](#44-what-is-a-server-component-and-how-does-it-affect-the-bundle)
- [45: What is the server-only package for?](#45-what-is-the-server-only-package-for)
- [46: What is serverExternalPackages?](#46-what-is-serverexternalpackages)
- [47: Does importing a package in a Server Component cost the same as in a Client Component?](#47-does-importing-a-package-in-a-server-component-cost-the-same-as-in-a-client-component)
- [48: Why does the plugin wrap the entire next.config object?](#48-why-does-the-plugin-wrap-the-entire-nextconfig-object)
- [49: What does the --profile flag do for next analyze?](#49-what-does-the---profile-flag-do-for-next-analyze)
- [50: What does the --no-mangling flag do for next analyze?](#50-what-does-the---no-mangling-flag-do-for-next-analyze)

### Moderate Questions (51-100)

- [51: How do you combine the webpack analyzer with other next.config wrappers?](#51-how-do-you-combine-the-webpack-analyzer-with-other-nextconfig-wrappers)
- [52: How do you run the webpack analysis in CI without opening a browser?](#52-how-do-you-run-the-webpack-analysis-in-ci-without-opening-a-browser)
- [53: How do you write next.config.mjs with the analyzer?](#53-how-do-you-write-nextconfigmjs-with-the-analyzer)
- [54: How do you write the TypeScript version of the config?](#54-how-do-you-write-the-typescript-version-of-the-config)
- [55: Why does some documentation show require() while ESM projects use import?](#55-why-does-some-documentation-show-require-while-esm-projects-use-import)
- [56: How do you keep your own webpack function when you use the plugin?](#56-how-do-you-keep-your-own-webpack-function-when-you-use-the-plugin)
- [57: How do you build with webpack when the project has a custom webpack config?](#57-how-do-you-build-with-webpack-when-the-project-has-a-custom-webpack-config)
- [58: How do you add npm scripts for both analyzers?](#58-how-do-you-add-npm-scripts-for-both-analyzers)
- [59: How do you compare two builds?](#59-how-do-you-compare-two-builds)
- [60: How do you save a named snapshot and compare it later?](#60-how-do-you-save-a-named-snapshot-and-compare-it-later)
- [61: What does next analyze export produce?](#61-what-does-next-analyze-export-produce)
- [62: How do you stream a snapshot to a script?](#62-how-do-you-stream-a-snapshot-to-a-script)
- [63: How do you limit an export to one route?](#63-how-do-you-limit-an-export-to-one-route)
- [64: How do you find which route pulls in a large library?](#64-how-do-you-find-which-route-pulls-in-a-large-library)
- [65: How do you find which Client Component causes a large client bundle?](#65-how-do-you-find-which-client-component-causes-a-large-client-bundle)
- [66: How do you move a chart library behind next/dynamic?](#66-how-do-you-move-a-chart-library-behind-nextdynamic)
- [67: What is the effect of importing a large icon library without optimizePackageImports?](#67-what-is-the-effect-of-importing-a-large-icon-library-without-optimizepackageimports)
- [68: When should you use optimizePackageImports instead of a deep import?](#68-when-should-you-use-optimizepackageimports-instead-of-a-deep-import)
- [69: What are the risks of deep imports from a package?](#69-what-are-the-risks-of-deep-imports-from-a-package)
- [70: How do you load a component only when the user clicks a button?](#70-how-do-you-load-a-component-only-when-the-user-clicks-a-button)
- [71: What does the loading option of next/dynamic do?](#71-what-does-the-loading-option-of-nextdynamic-do)
- [72: How do you lazy load a modal?](#72-how-do-you-lazy-load-a-modal)
- [73: How do you handle a dynamic component that depends on a browser API?](#73-how-do-you-handle-a-dynamic-component-that-depends-on-a-browser-api)
- [74: How do you find a heavy date library in your bundle?](#74-how-do-you-find-a-heavy-date-library-in-your-bundle)
- [75: How do you replace a heavy markdown parser with a server-rendered one?](#75-how-do-you-replace-a-heavy-markdown-parser-with-a-server-rendered-one)
- [76: How do you move markdown rendering from a Client Component to a Server Component?](#76-how-do-you-move-markdown-rendering-from-a-client-component-to-a-server-component)
- [77: Why doesn't a Server Component add its imports to the client bundle?](#77-why-doesnt-a-server-component-add-its-imports-to-the-client-bundle)
- [78: What happens when a Server Component imports a Client Component?](#78-what-happens-when-a-server-component-imports-a-client-component)
- [79: Where should you place a 'use client' boundary?](#79-where-should-you-place-a-use-client-boundary)
- [80: Why does placing 'use client' high in the tree grow the bundle?](#80-why-does-placing-use-client-high-in-the-tree-grow-the-bundle)
- [81: Why must props that cross a 'use client' boundary be serializable?](#81-why-must-props-that-cross-a-use-client-boundary-be-serializable)
- [82: How do you pass server-rendered children into a Client Component?](#82-how-do-you-pass-server-rendered-children-into-a-client-component)
- [83: What is the composition pattern for keeping a Client Component small?](#83-what-is-the-composition-pattern-for-keeping-a-client-component-small)
- [84: How does a context provider in a Client Component affect the bundle?](#84-how-does-a-context-provider-in-a-client-component-affect-the-bundle)
- [85: What happens when a utility file with 'use client' is imported from many places?](#85-what-happens-when-a-utility-file-with-use-client-is-imported-from-many-places)
- [86: How do you audit third-party scripts?](#86-how-do-you-audit-third-party-scripts)
- [87: What does beforeInteractive do in next/script?](#87-what-does-beforeinteractive-do-in-nextscript)
- [88: What is the cost of putting a third-party tag in the document head?](#88-what-is-the-cost-of-putting-a-third-party-tag-in-the-document-head)
- [89: How do you add a size budget to a Next.js app in CI?](#89-how-do-you-add-a-size-budget-to-a-nextjs-app-in-ci)
- [90: How do you fail a CI job when the client bundle grows past a limit?](#90-how-do-you-fail-a-ci-job-when-the-client-bundle-grows-past-a-limit)
- [91: How does size-limit help enforce budgets?](#91-how-does-size-limit-help-enforce-budgets)
- [92: Why might you rely on the analyzer instead of the build output for client size?](#92-why-might-you-rely-on-the-analyzer-instead-of-the-build-output-for-client-size)
- [93: How do you produce analyzer output as a CI artifact?](#93-how-do-you-produce-analyzer-output-as-a-ci-artifact)
- [94: How do you debug a bundle size regression in a pull request?](#94-how-do-you-debug-a-bundle-size-regression-in-a-pull-request)
- [95: How do you find the commit that grew the bundle?](#95-how-do-you-find-the-commit-that-grew-the-bundle)
- [96: How does next/font help bundle and page performance?](#96-how-does-nextfont-help-bundle-and-page-performance)
- [97: How can you tell whether a package is tree-shakable?](#97-how-can-you-tell-whether-a-package-is-tree-shakable)
- [98: What does the sideEffects field in package.json do?](#98-what-does-the-sideeffects-field-in-packagejson-do)
- [99: How do you avoid importing a full icon set when you use three icons?](#99-how-do-you-avoid-importing-a-full-icon-set-when-you-use-three-icons)
- [100: How do you handle a large data file that is only used on one route?](#100-how-do-you-handle-a-large-data-file-that-is-only-used-on-one-route)

### Advanced Questions (101-150)

- [101: How does the Turbopack analyzer trace module graphs?](#101-how-does-the-turbopack-analyzer-trace-module-graphs)
- [102: Why do server and client modules appear separately in the analyzer?](#102-why-do-server-and-client-modules-appear-separately-in-the-analyzer)
- [103: What does the nodejs report represent compared with the edge report?](#103-what-does-the-nodejs-report-represent-compared-with-the-edge-report)
- [104: Why do edge runtimes have stricter bundle limits?](#104-why-do-edge-runtimes-have-stricter-bundle-limits)
- [105: How do Route Handlers affect server bundles?](#105-how-do-route-handlers-affect-server-bundles)
- [106: When does serverExternalPackages reduce server bundle size?](#106-when-does-serverexternalpackages-reduce-server-bundle-size)
- [107: How do native modules interact with bundling?](#107-how-do-native-modules-interact-with-bundling)
- [108: How do you tell whether a package is in the client or only the server?](#108-how-do-you-tell-whether-a-package-is-in-the-client-or-only-the-server)
- [109: How does module concatenation affect what you see in the analyzer?](#109-how-does-module-concatenation-affect-what-you-see-in-the-analyzer)
- [110: How does minification affect the sizes you read in the treemap?](#110-how-does-minification-affect-the-sizes-you-read-in-the-treemap)
- [111: How do parsed size and gzip size guide a debugging decision?](#111-how-do-parsed-size-and-gzip-size-guide-a-debugging-decision)
- [112: How does Brotli change the transfer size estimate?](#112-how-does-brotli-change-the-transfer-size-estimate)
- [113: How do you interpret a module that appears in many chunks?](#113-how-do-you-interpret-a-module-that-appears-in-many-chunks)
- [114: How do you tell whether too many chunks hurt performance?](#114-how-do-you-tell-whether-too-many-chunks-hurt-performance)
- [115: How does HTTP/2 affect the cost of many small chunks?](#115-how-does-http2-affect-the-cost-of-many-small-chunks)
- [116: How do prefetching and Link interact with route bundles?](#116-how-do-prefetching-and-link-interact-with-route-bundles)
- [117: How does a static import differ from a dynamic import for code splitting?](#117-how-does-a-static-import-differ-from-a-dynamic-import-for-code-splitting)
- [118: Why is React DOM part of the baseline client bundle?](#118-why-is-react-dom-part-of-the-baseline-client-bundle)
- [119: Why might a module appear in the client bundle when you only import it on the server?](#119-why-might-a-module-appear-in-the-client-bundle-when-you-only-import-it-on-the-server)
- [120: How do environment checks like process.env affect the bundle?](#120-how-do-environment-checks-like-processenv-affect-the-bundle)
- [121: How do you keep development-only code out of production bundles?](#121-how-do-you-keep-development-only-code-out-of-production-bundles)
- [122: How do packages that ship both ESM and CommonJS affect the analyzer?](#122-how-do-packages-that-ship-both-esm-and-commonjs-affect-the-analyzer)
- [123: Why does a barrel file in a 'use client' module pull in unrelated components?](#123-why-does-a-barrel-file-in-a-use-client-module-pull-in-unrelated-components)
- [124: How do you keep a shared UI library from defeating tree shaking?](#124-how-do-you-keep-a-shared-ui-library-from-defeating-tree-shaking)
- [125: How would you plan the investigation of a route that grew by 500 KB after an upgrade?](#125-how-would-you-plan-the-investigation-of-a-route-that-grew-by-500-kb-after-an-upgrade)
- [126: Scenario: the client bundle grew after you added a date library. How do you debug it?](#126-scenario-the-client-bundle-grew-after-you-added-a-date-library-how-do-you-debug-it)
- [127: Scenario: the analyzer shows a Client Component importing a server-only database module. What do you do?](#127-scenario-the-analyzer-shows-a-client-component-importing-a-server-only-database-module-what-do-you-do)
- [128: Scenario: a chart library sits in the homepage bundle, but only one tab uses it. How do you fix it?](#128-scenario-a-chart-library-sits-in-the-homepage-bundle-but-only-one-tab-uses-it-how-do-you-fix-it)
- [129: Scenario: the webpack plugin prints no report after you upgraded to Next.js 16. Why?](#129-scenario-the-webpack-plugin-prints-no-report-after-you-upgraded-to-nextjs-16-why)
- [130: Scenario: your team has a size gate in CI, but the build now uses Turbopack by default. What do you do?](#130-scenario-your-team-has-a-size-gate-in-ci-but-the-build-now-uses-turbopack-by-default-what-do-you-do)
- [131: Scenario: a barrel file import brings unexpected client code into a page. Walk through the fix.](#131-scenario-a-barrel-file-import-brings-unexpected-client-code-into-a-page-walk-through-the-fix)
- [132: Scenario: a third-party analytics tag makes the page feel slow. How do you measure its cost?](#132-scenario-a-third-party-analytics-tag-makes-the-page-feel-slow-how-do-you-measure-its-cost)
- [133: Scenario: an icon library grew your bundle after a refactor. How do you diagnose it?](#133-scenario-an-icon-library-grew-your-bundle-after-a-refactor-how-do-you-diagnose-it)
- [134: Scenario: a component you load with next/dynamic still appears in the initial chunk. Why?](#134-scenario-a-component-you-load-with-nextdynamic-still-appears-in-the-initial-chunk-why)
- [135: Scenario: a developer imports the whole lodash package. How do you fix it?](#135-scenario-a-developer-imports-the-whole-lodash-package-how-do-you-fix-it)
- [136: Scenario: a Server Component passes a huge object to a Client Component as props. What happens?](#136-scenario-a-server-component-passes-a-huge-object-to-a-client-component-as-props-what-happens)
- [137: Scenario: the edge report lists a large module you did not expect. What steps do you take?](#137-scenario-the-edge-report-lists-a-large-module-you-did-not-expect-what-steps-do-you-take)
- [138: Scenario: a route's JavaScript is fine but its CSS is large. How do you analyze the CSS?](#138-scenario-a-routes-javascript-is-fine-but-its-css-is-large-how-do-you-analyze-the-css)
- [139: Scenario: a build takes twice as long after you added the webpack analyzer. Is that expected?](#139-scenario-a-build-takes-twice-as-long-after-you-added-the-webpack-analyzer-is-that-expected)
- [140: Scenario: a package appears twice in the bundle at different versions. How do you fix it?](#140-scenario-a-package-appears-twice-in-the-bundle-at-different-versions-how-do-you-fix-it)
- [141: Scenario: you must prove that a refactor reduced JavaScript for a route. What evidence do you present?](#141-scenario-you-must-prove-that-a-refactor-reduced-javascript-for-a-route-what-evidence-do-you-present)
- [142: Scenario: the client bundle is fine, but a server route times out on cold start. Which analyzer output helps?](#142-scenario-the-client-bundle-is-fine-but-a-server-route-times-out-on-cold-start-which-analyzer-output-helps)
- [143: Scenario: a teammate proposes adding 'use client' to the root layout. What do you say?](#143-scenario-a-teammate-proposes-adding-use-client-to-the-root-layout-what-do-you-say)
- [144: Scenario: the Turbopack analyzer lists a module under server, but you expected client. How do you find out why?](#144-scenario-the-turbopack-analyzer-lists-a-module-under-server-but-you-expected-client-how-do-you-find-out-why)
- [145: Scenario: the preview deployment's bundle differs from your local build. Why?](#145-scenario-the-preview-deployments-bundle-differs-from-your-local-build-why)
- [146: Scenario: a marketing page is mostly static, but its JavaScript is large. How do you reduce it?](#146-scenario-a-marketing-page-is-mostly-static-but-its-javascript-is-large-how-do-you-reduce-it)
- [147: Scenario: a team wants to ship source maps to production to debug bundle problems. What are the tradeoffs?](#147-scenario-a-team-wants-to-ship-source-maps-to-production-to-debug-bundle-problems-what-are-the-tradeoffs)
- [148: Scenario: you must justify removing a library to the team. What data do you present?](#148-scenario-you-must-justify-removing-a-library-to-the-team-what-data-do-you-present)
- [149: Scenario: how would you structure a bundle review in a pull request?](#149-scenario-how-would-you-structure-a-bundle-review-in-a-pull-request)
- [150: Walk me through how you would reduce a 1.2 MB client bundle in a Next.js 16 app.](#150-walk-me-through-how-you-would-reduce-a-12-mb-client-bundle-in-a-nextjs-16-app)

---

# Easy Questions (1-50)

## 1: What is the Next.js Bundle Analyzer?

It is a set of tools that shows what ends up in the JavaScript and CSS files Next.js produces. It draws each module as a box sized by its bytes, so you can spot large packages and unexpected imports. Two tools exist in the Next.js 16 era: the `@next/bundle-analyzer` plugin for webpack builds, and the built-in analyzer that runs on Turbopack output through `next analyze`.

## 2: What is the difference between @next/bundle-analyzer and the built-in Turbopack analyzer?

`@next/bundle-analyzer` is a plugin that adds `webpack-bundle-analyzer` to the webpack build pipeline. The built-in analyzer reads Turbopack's module graph and is started with the `next analyze` CLI command. The plugin does not produce a report for Turbopack builds, so the two tools are tied to different bundlers.

## 3: Why do you need a bundle analyzer in a Next.js project?

Next.js splits and tree-shakes code for you, but it cannot know which imports you added by accident. A bundle analyzer shows the real cost of each dependency, so you can decide whether to remove it, replace it, or load it later. Without one, performance problems tend to show up only as a slow first load on real devices.

## 4: What is the difference between a bundle and a chunk?

A bundle is a file the browser or server loads, and a chunk is one piece of a split build output. Next.js produces many chunks per route so each route loads only what it needs. When people say "bundle size" in a Next.js context, they usually mean the total size of the chunks a route loads.

## 5: What does the treemap in the analyzer show?

The treemap draws each module as a rectangle, where the area represents the module's size. Bigger rectangles are bigger modules, so the largest boxes are the first places to look. Clicking a box shows the size and the chain of imports that brought it into the bundle.

## 6: What is a module in bundle analysis terms?

A module is one file that the bundler processes, such as a component, a utility, or a file inside a package. A bundle is built from many modules that are joined together. The analyzer lists modules individually, so one large npm package can appear as many small boxes.

## 7: What do the stat size and parsed size mean?

The stat size is the size of the module as the bundler wrote it, before minification. The parsed size is the size of the code after minification, which is what the browser parses and executes. Parsed size is the better measure of JavaScript execution cost, while the stat size reflects the source footprint.

## 8: Why does gzip size matter more than raw size for network transfer?

Servers usually compress JavaScript with gzip or Brotli before sending it, so the bytes on the wire are smaller than the file on disk. The gzip size is an estimate of that transfer cost. Use it to judge download time, and use parsed size to judge the time spent running the code.

## 9: How do you install the @next/bundle-analyzer plugin?

Install it as a development dependency with your package manager, for example `npm install --save-dev @next/bundle-analyzer`. The plugin depends on `webpack-bundle-analyzer`, which is installed automatically. It is a build-time tool, so it never ships to users.

## 10: How do you wire the plugin into next.config?

You create the plugin with options, then wrap your Next.js config object with the function it returns. Here is an ESM `next.config.mjs` example:

```js
import bundleAnalyzer from "@next/bundle-analyzer";

const withBundleAnalyzer = bundleAnalyzer({
  enabled: process.env.ANALYZE === "true",
});

/** @type {import('next').NextConfig} */
const nextConfig = {};

export default withBundleAnalyzer(nextConfig);
```

## 11: What does the enabled option do?

When `enabled` is false, the plugin returns your config unchanged and adds nothing to the build. Tying it to `process.env.ANALYZE === 'true'` keeps normal builds fast and quiet. You only pay the analysis cost when you ask for it.

## 12: How do you run a webpack bundle analysis?

Set the `ANALYZE` variable and build with webpack, because the plugin does not work with the Turbopack build. In Next.js 16 that means passing `--webpack`:

```bash
ANALYZE=true npx next build --webpack
```

The build writes HTML reports and opens them in your browser by default.

## 13: Why does the plugin produce no report when Turbopack builds the app?

The plugin hooks into the `webpack` option of the Next.js config, and Turbopack ignores that option. The plugin also checks for the `TURBOPACK` environment variable and prints a warning, then returns your config unchanged. The fix is to build with `--webpack` for the plugin, or to use the built-in analyzer.

## 14: How do you run the built-in Turbopack analyzer?

Run `next analyze` through your package manager, such as `npx next analyze`. It analyzes the production bundle output and starts a local server where you can explore the report in the browser. It does not need the `@next/bundle-analyzer` package or any change to `next.config`.

## 15: What does the --output flag do for next analyze?

The `--output` flag writes the analysis to disk instead of starting the interactive server. Files are saved under `.next/diagnostics/analyze`, so you can open them later or copy them to compare builds. It is useful in CI and for sharing a result with a teammate.

## 16: Where does the built-in analyzer write its files?

It writes snapshot and UI files to the diagnostics folder inside your build directory, which is normally `.next/diagnostics/analyze`. The folder is a build artifact, so you should not commit it. Add the `.next` folder to `.gitignore` as you would for any build output.

## 17: What does the openAnalyzer option control?

`openAnalyzer` decides whether the plugin opens the generated report in your default browser after the build. Setting it to `false` is useful on a server or in CI, where no browser exists. Leaving it unset keeps the default behavior of `webpack-bundle-analyzer`, which opens the report.

## 18: What does the analyzerMode option control?

`analyzerMode` decides the output format the plugin writes. The default is `'static'`, which writes an HTML report, and `'json'` writes a JSON file instead. The type definition only accepts those two values.

## 19: When would you choose the json analyzer mode?

Choose `'json'` when a script needs to read the sizes, such as a CI job that checks a budget or a tool that compares two builds. The HTML file is meant for people to read, while the JSON file is easier for code to parse. Both come from the same analysis.

## 20: Which report files does the plugin generate?

The plugin writes one report per compilation target: `client` for browser code, and `nodejs` and `edge` for server code run by those runtimes. The file names follow the pattern `client.html`, `nodejs.html` and `edge.html`, or `.json` when `analyzerMode` is `'json'`. Look for them in the analyze folder under `.next` after a webpack build, because their exact location depends on each compiler's output path.

## 21: What is the difference between a client bundle and a server bundle?

The client bundle is the JavaScript the browser downloads and runs. The server bundle is code that runs on Node.js or the edge runtime, and it never reaches the browser. Only the client bundle affects page load time, so it is the one most performance work targets.

## 22: What is a Client Component in the App Router?

A Client Component is a React component that can use state, effects, and browser APIs. It is marked by a `'use client'` directive at the top of the file. Its code and the code it imports are included in the client bundle.

## 23: What does the 'use client' directive do to the bundle?

It marks a file as a boundary between the server and the browser. The file and every module it imports are added to the client bundle. A component that is not marked this way and is rendered on the server does not add its code to the browser.

## 24: What is a barrel file?

A barrel file is an `index.js` or `index.ts` file that re-exports many modules from one folder. Code can then import everything from one path, which is convenient. The downside is that a bundler may need to load the whole folder to read one export, which can pull in unrelated code.

## 25: What is tree shaking and why does it matter for analysis?

Tree shaking removes exports that nothing uses from the final bundle. It only works when the code uses static ES module imports and the package marks itself as side-effect free. When the analyzer shows a large module you did not expect, the cause is often a broken tree-shake, not a missing optimization.

## 26: How do you read the import chain for a module in the Turbopack analyzer?

Select a module in the treemap and open its import chain view, which lists the files that import it, back to the route entry point. This shows why the module is in the bundle, even if it was imported several levels down. Follow the chain from the largest module to the first file you control, because that file is usually where to make a change.

## 27: How do you filter the Turbopack analyzer by route?

The analyzer lets you choose a route in its filter controls, so the view shows only the modules that route loads. This is the fastest way to find out whether one page is heavy while others are fine. Compare the same route before and after a change to confirm the effect.

## 28: How do you filter the built-in analyzer by client and server?

Use the environment filter to switch between client and server modules. Client modules affect page load, and server modules affect cold start and memory. Keep the two views separate when you present findings, because a large server module does not make the page slower to load.

## 29: What does the --port option do for next analyze?

The `--port` option sets the port that the analyzer web server listens on. If you do not pass it, the analyzer uses the `PORT` environment variable or its default of 4000. Change it when another local process already uses that port.

## 30: What does the --snapshot option do?

The `--snapshot <name>` option saves the analysis under a name you choose, replacing any earlier snapshot with the same name. Snapshots make it possible to compare builds by name, such as `before` and `after`. Use short, descriptive names so you can find them later.

## 31: What is optimizePackageImports for?

It is a Next.js config option that rewrites imports from large packages so only the modules you use are loaded. It helps packages with hundreds of named exports, such as icon libraries and utility libraries. Next.js already applies it to some packages automatically, so check the official list before adding one.

## 32: What is a dynamic import in JavaScript?

A dynamic import uses `import('./module.js')`, which returns a promise and loads the module only when the code runs. The bundler puts the imported module in a separate chunk. This is the basic mechanism behind code splitting in modern JavaScript.

## 33: What is next/dynamic?

`next/dynamic` is a Next.js helper that wraps a dynamic import for React components. It lets you load a component later, optionally show a fallback while it loads, and skip server rendering for it. It is the Next.js way to split a heavy component out of the first load.

## 34: How do you turn off server rendering for a component loaded with next/dynamic?

Pass `ssr: false` in the options. The component is rendered only in the browser, which is useful for components that rely on `window` or other browser APIs. The component still lands in the client bundle, but it is loaded after the initial HTML.

```tsx
import dynamic from "next/dynamic";

const MapView = dynamic(() => import("./map-view"), {
  ssr: false,
  loading: () => <p>Loading map...</p>,
});

export default function Page() {
  return <MapView />;
}
```

## 35: What is the difference between lazy loading and code splitting?

Code splitting is the build step that puts code into separate files. Lazy loading is the runtime decision to fetch one of those files only when it is needed. You need both to keep the first load small: the build creates the chunk, and the app requests it later.

## 36: Why does splitting by route help?

Each route in the App Router gets its own entry chunks, so a visitor to the home page does not download the code for the admin page. Route-based splitting is automatic in Next.js. Analysis tells you whether a shared module ends up in every route, which is the case where splitting does not help.

## 37: What is a duplicate package in a bundle?

A duplicate package is a library that appears more than once in the bundle, usually at two different versions. It happens when different dependencies require different version ranges and the package manager installs both copies. Duplicates waste bytes, and they can cause subtle bugs when two copies of a stateful library run at once.

## 38: How do you find duplicate packages in the dependency tree?

Run `npm ls <package-name>` to see every installed version and the packages that depend on it. The same check works with `pnpm why <package-name>` in pnpm projects. Then decide whether you can align the version ranges or use an override.

## 39: What is a third-party script?

A third-party script is code from an outside vendor, such as analytics, chat widgets, ads, or tag managers. It is usually loaded with a `<script>` tag or a vendor snippet, so it is not in your bundle, but it still costs download and execution time. Measure it separately from your own code.

## 40: What does next/script do?

`next/script` is a component for loading external scripts with control over timing. It has a `strategy` prop that decides when the script loads relative to hydration and page load. It helps keep vendor scripts from blocking the main content.

## 41: What does the strategy prop of next/script control?

The `strategy` prop controls when a script is loaded. Values include `beforeInteractive`, `afterInteractive`, and `lazyOnload`, each with a different cost to page load. Choose the latest strategy that the script can tolerate, because earlier loading delays the page.

```tsx
import Script from "next/script";

export default function Layout({ children }) {
  return (
    <>
      <Script src="https://example.com/chat.js" strategy="lazyOnload" />
      {children}
    </>
  );
}
```

## 42: What is a size budget?

A size budget is a limit you set for a bundle, such as the maximum gzip size for a route's JavaScript. It turns bundle growth into a failing check instead of a surprise. Teams set budgets in CI so each change is measured before it merges.

## 43: Why doesn't next build print JS bundle sizes anymore?

Starting in Next.js 16.0, `next build` removed the JavaScript bundle size metrics from its output. To measure client bundles, use the analyzer, or a tool that reads the build output files directly. The change means your size checks need their own tooling.

## 44: What is a Server Component and how does it affect the bundle?

A Server Component renders on the server and is the default in the App Router. Its code does not need to be sent to the browser, so the imports it uses stay out of the client bundle. The output it produces, such as HTML, is what reaches the browser.

## 45: What is the server-only package for?

The `server-only` package is a small module that throws a build error if a client file imports it. You add `import 'server-only'` to files that must stay on the server, such as code that reads secrets or a database. It helps the analyzer's results stay clean by catching accidental imports early.

## 46: What is serverExternalPackages?

`serverExternalPackages` is a Next.js config option that tells the server build not to bundle the listed packages. Node.js then loads them from `node_modules` at runtime. It is mainly useful for packages with native code or other patterns that the bundler handles poorly.

## 47: Does importing a package in a Server Component cost the same as in a Client Component?

No. A server import costs server bundle size and cold start time, but not browser download time. A client import adds the package to the JavaScript the user downloads. The analyzer's environment filter shows which one you have.

## 48: Why does the plugin wrap the entire next.config object?

The plugin returns a new config object with a `webpack` function added, so it must receive your whole config. It calls your own `webpack` function, if you have one, from inside its wrapper. Wrapping the full config keeps your other settings unchanged.

## 49: What does the --profile flag do for next analyze?

The `--profile` flag turns on React's production profiling build, so the analyzer and the app can be profiled with React DevTools. It can change the bundle, so do not use it for size comparisons. Use it only when you need timing data.

## 50: What does the --no-mangling flag do for next analyze?

The `--no-mangling` flag turns off minifier name mangling, so variable and function names stay readable. This helps when you need to identify modules in a report, but the output is larger. Use it for debugging only, and compare sizes without it.

# Moderate Questions (51-100)

## 51: How do you combine the webpack analyzer with other next.config wrappers?

Each wrapper takes a config and returns a new config, so you can nest them. Apply the analyzer last, so it sees the final config, and keep the order consistent with the other plugins you use. The analyzer only adds a `webpack` function, so it does not override settings like `reactStrictMode` or `images`.

```js
import bundleAnalyzer from "@next/bundle-analyzer";
import withSomePlugin from "some-plugin";

const withBundleAnalyzer = bundleAnalyzer({
  enabled: process.env.ANALYZE === "true",
});

const nextConfig = withSomePlugin({ reactStrictMode: true });

export default withBundleAnalyzer(nextConfig);
```

## 52: How do you run the webpack analysis in CI without opening a browser?

Set `openAnalyzer: false` in the plugin options and write the report to a known location for the job to upload. Pass `analyzerMode: 'json'` when a script needs to read the numbers. Keep the `ANALYZE` flag on only in the job that needs it, so the rest of the pipeline stays fast.

```js
const withBundleAnalyzer = bundleAnalyzer({
  enabled: process.env.ANALYZE === "true",
  openAnalyzer: false,
  analyzerMode: "json",
});
```

## 53: How do you write next.config.mjs with the analyzer?

Use `import` syntax and export the wrapped config as the default export. The plugin's default export is a function, so you call it once to create the wrapper and then call the wrapper with your config. Keep the JSDoc type comment so editors can autocomplete the Next.js options.

## 54: How do you write the TypeScript version of the config?

Name the file `next.config.ts`, type the config as `NextConfig`, and import the plugin with a default import. The plugin's type definitions use `export =`, so your TypeScript settings must allow default imports from CommonJS modules, which the Next.js starter tsconfig does. After that, the wrapper keeps the same types as the rest of your config.

```ts
import type { NextConfig } from "next";
import bundleAnalyzer from "@next/bundle-analyzer";

const withBundleAnalyzer = bundleAnalyzer({
  enabled: process.env.ANALYZE === "true",
});

const nextConfig: NextConfig = {
  reactStrictMode: true,
};

export default withBundleAnalyzer(nextConfig);
```

## 55: Why does some documentation show require() while ESM projects use import?

Older examples use CommonJS, where `module.exports` and `require()` are standard. A project that sets `"type": "module"` or uses `.mjs` config files must use `import` and `export default`. The plugin works with either style, but the syntax must match the file extension Next.js loads.

## 56: How do you keep your own webpack function when you use the plugin?

The plugin calls your `webpack` function after adding its own plugin, if you define one in the config it wraps. Return the config object from your function, as webpack expects. Your function runs with the same arguments, so any changes you make are still applied to the build.

```js
const nextConfig = {
  webpack(config, { isServer }) {
    if (!isServer) {
      config.resolve.alias["lodash"] = "lodash-es";
    }
    return config;
  },
};

export default withBundleAnalyzer(nextConfig);
```

## 57: How do you build with webpack when the project has a custom webpack config?

Next.js 16 uses Turbopack by default, and a custom `webpack` config makes the build fail unless you choose a bundler. Pass `--webpack` to `next build` to use the bundled webpack, or `--custom-webpack` to use the webpack installed in your project. The analyzer report requires the first option.

## 58: How do you add npm scripts for both analyzers?

Add one script for the built-in analyzer and one for the webpack plugin, so the choice is clear to teammates. The webpack script must pass `--webpack`, and the built-in script calls `next analyze`. Keep the env variable inside the script so it works the same on every machine.

```json
{
  "scripts": {
    "analyze": "next analyze",
    "analyze:webpack": "ANALYZE=true next build --webpack"
  }
}
```

Windows shells do not accept the `VAR=value` prefix, so use a helper such as `cross-env` in that case.

## 59: How do you compare two builds?

Save each analysis under its own name, then compare the sizes of the modules and routes you care about. The built-in analyzer supports named snapshots through `--snapshot`, which is the most direct way to do it. For the webpack plugin, copy each report folder to a new name before the next build, so the second build does not overwrite the first.

## 60: How do you save a named snapshot and compare it later?

Build once with `--output --snapshot before`, make the change, then build again with `--output --snapshot after`. Both snapshots live in the diagnostics folder, and you can open either one. Use the export command to read the data into a script when you need a precise diff.

```bash
npx next analyze --output --snapshot before
# make the change, then
npx next analyze --output --snapshot after
```

## 61: What does next analyze export produce?

The `export` subcommand streams a saved snapshot as JSON Lines, with one JSON object per line. It does not build or start a server, so it runs quickly and works in scripts. The output describes the module graph, which makes it useful for tooling and for AI assistants that read bundle data.

## 62: How do you stream a snapshot to a script?

Run `next analyze export` with the snapshot name and redirect the output to a file. Each line is a separate JSON object, so a script can read them one at a time. Use this when you want to write your own budget check or report.

```bash
npx next analyze export --snapshot after > graph.jsonl
```

## 63: How do you limit an export to one route?

Pass `--route` with the route you care about. The export still includes the full module graph, so shared modules are included. Use it to focus a report on a single page without losing the context of shared code.

## 64: How do you find which route pulls in a large library?

Use the route filter in the Turbopack analyzer, then search for the library by name. The import chain shows which file brought the library in for that route. If the library is shared across routes, the chain shows the layout or shared component that loads it everywhere.

## 65: How do you find which Client Component causes a large client bundle?

Filter to the client view and sort or search for the large module. Follow its import chain until you reach the file with `'use client'` that first imports it. That boundary is usually the file to split, move, or lazy load.

## 66: How do you move a chart library behind next/dynamic?

Replace the static import with a dynamic one in the component that renders the chart. Pass a `loading` fallback so the layout does not jump, and use `ssr: false` only when the chart needs the browser. Check the analyzer again to confirm the chart moved to its own chunk.

```tsx
import dynamic from "next/dynamic";

const RevenueChart = dynamic(() => import("@/components/revenue-chart"), {
  loading: () => <div className="h-64" />,
});

export function Dashboard() {
  return <RevenueChart />;
}
```

## 67: What is the effect of importing a large icon library without optimizePackageImports?

Importing a named export from a package with many exports can still load the whole package, depending on how the package is built. The result is a large bundle for a few icons. Adding the package to `optimizePackageImports` tells Next.js to load only the modules you use.

## 68: When should you use optimizePackageImports instead of a deep import?

Use `optimizePackageImports` when you want to keep normal named imports and let Next.js handle the rest. Use a deep import, such as `import Check from 'icons/check'`, when a package does not support the option and exposes stable file paths. Deep imports tie your code to the package's internal layout, so use them only when no other option works.

## 69: What are the risks of deep imports from a package?

A deep import breaks when the package changes its folder structure in a minor release. It can also skip the package's `exports` map, which controls what the public API is. Check the package's documentation before relying on an internal path.

## 70: How do you load a component only when the user clicks a button?

Use `next/dynamic` or `React.lazy` with a state flag that renders the component after the click. The import is not requested until the flag is true, so the code stays out of the first load. Show a loading state while the chunk downloads.

```tsx
"use client";

import { useState } from "react";
import dynamic from "next/dynamic";

const ExportDialog = dynamic(() => import("./export-dialog"));

export function ExportButton() {
  const [open, setOpen] = useState(false);

  return (
    <>
      <button onClick={() => setOpen(true)}>Export</button>
      {open && <ExportDialog />}
    </>
  );
}
```

## 71: What does the loading option of next/dynamic do?

The `loading` option is a component that renders while the dynamic chunk is downloading. It prevents an empty gap in the layout and tells the user that something is happening. Keep the fallback close in size to the real component to avoid layout shift.

## 72: How do you lazy load a modal?

Import the modal dynamically in the component that opens it, and render it only when open. This keeps the modal's dependencies, such as a form library or a rich text editor, out of the page that opens it. Check the analyzer to confirm those dependencies moved into a separate chunk.

## 73: How do you handle a dynamic component that depends on a browser API?

Use `ssr: false` in the `next/dynamic` options so the component is rendered only in the browser. Without it, server rendering fails because `window` does not exist on the server. Use this option sparingly, because the page renders without the component on the server.

## 74: How do you find a heavy date library in your bundle?

Search the client view of the analyzer for the library name, then check how much of it is included. Many projects import a full date library for one formatting call. A smaller library or the built-in `Intl.DateTimeFormat` API often removes most of the cost.

```js
const formatted = new Intl.DateTimeFormat("en-US", {
  dateStyle: "medium",
}).format(new Date());
```

## 75: How do you replace a heavy markdown parser with a server-rendered one?

Move the parsing to a Server Component so the parser runs on the server, and send only the rendered HTML to the browser. The client no longer needs the parser's code, which often accounts for a large share of the bundle. Sanitize the HTML before rendering it, for example with a sanitizer library, when the markdown comes from users.

## 76: How do you move markdown rendering from a Client Component to a Server Component?

Remove the `'use client'` directive from the rendering file, then read the content in an async Server Component. Render the result as HTML or as plain React elements before anything reaches the browser. Only put `'use client'` on the small part that needs interactivity, such as a copy button.

## 77: Why doesn't a Server Component add its imports to the client bundle?

A Server Component runs only on the server, and its code is never sent to the browser. Only its output, such as HTML or serialized props for Client Components, reaches the client. That is why a heavy parsing or formatting library can be free for the browser when used in a Server Component.

## 78: What happens when a Server Component imports a Client Component?

The Client Component becomes part of the client bundle, and the Server Component renders it on the server first. The Server Component can pass serializable props to it. The Client Component's imports are added to the browser bundle, even though the parent runs on the server.

## 79: Where should you place a 'use client' boundary?

Place it as low in the component tree as you can, on the smallest component that needs state, effects, or browser APIs. Every module imported by that file joins the client bundle. Keeping boundaries small means fewer modules are shipped to the browser.

## 80: Why does placing 'use client' high in the tree grow the bundle?

A `'use client'` file pulls in everything it imports, including components that could have stayed on the server. A layout that adds the directive can make every page below it client code. The analyzer shows this clearly, because many server components appear in the client view.

## 81: Why must props that cross a 'use client' boundary be serializable?

React has to send the props from the server to the browser, so they must be data that can be serialized, such as strings, numbers, plain objects, arrays, and dates. Functions and class instances cannot be sent across the boundary, except for server actions. Passing a large object as a prop also adds its size to the page's data payload.

## 82: How do you pass server-rendered children into a Client Component?

Render the expensive part in the Server Component and pass it as the `children` prop to a Client Component wrapper. The wrapper handles the interactive shell, and the children stay on the server. This is the composition pattern that keeps client code small.

```tsx
// app/page.tsx (Server Component)
import { Accordion } from "./accordion";
import { HeavyReport } from "./heavy-report";

export default function Page() {
  return (
    <Accordion>
      <HeavyReport />
    </Accordion>
  );
}
```

```tsx
// app/accordion.tsx
"use client";

import { useState } from "react";

export function Accordion({ children }: { children: React.ReactNode }) {
  const [open, setOpen] = useState(false);
  return (
    <div>
      <button onClick={() => setOpen(!open)}>Toggle</button>
      {open && children}
    </div>
  );
}
```

## 83: What is the composition pattern for keeping a Client Component small?

Keep the stateful code in a small Client Component and move the content, data fetching, and layout into Server Components. Pass the server content in as props or children. The result is a client file that is small and does not import heavy modules.

## 84: How does a context provider in a Client Component affect the bundle?

A provider must be a Client Component when it holds state, so it and its imports join the client bundle. Put providers in their own small file and only wrap the parts of the tree that need them. Avoid importing large libraries into a provider file that wraps the whole app.

## 85: What happens when a utility file with 'use client' is imported from many places?

The file is a shared client module, so its code is in the bundle for every route that imports it, directly or through another module. If the file imports heavy libraries, the cost multiplies across routes. Move pure functions out of client-only files so server code can use them without the directive.

## 86: How do you audit third-party scripts?

Find every `<Script>` component and tag in the layout, then note the strategy and the vendor. Measure each one with the browser's performance tools, because the analyzer does not see vendor code. Compare page load with and without the script to find the real cost.

## 87: What does beforeInteractive do in next/script?

The `beforeInteractive` strategy loads the script before Next.js hydrates the page, and it is only allowed in the root layout. It blocks hydration until the script loads, so use it only for scripts that must run first, such as a consent script. Most vendor scripts work better with `afterInteractive` or `lazyOnload`.

## 88: What is the cost of putting a third-party tag in the document head?

A synchronous tag in the head blocks HTML parsing, and it delays the first paint of the page. It also adds the vendor's download and execution time before anything else runs. Moving the tag to `next/script` with a later strategy usually improves the measured loading time.

## 89: How do you add a size budget to a Next.js app in CI?

Build the app with the analyzer in JSON mode, read the sizes for each route, and fail the job when a route exceeds its limit. Store the budget in a file in the repository so it changes through review. Start with a limit slightly above the current size, then lower it as you remove code.

## 90: How do you fail a CI job when the client bundle grows past a limit?

Write a small Node.js script that reads the client sizes from the analyzer output, compares each route with its budget, and exits with a non-zero code when a route is over. Run it after the build step so the job fails before deployment. The script should print the route and the amount over the limit, so the author knows what to fix. Inspect the JSON your analyzer version writes before you hard-code any field names.

## 91: How does size-limit help enforce budgets?

`size-limit` is an npm package that measures the size of files or imports and checks them against limits in `package.json`. It can run in CI and report the result as a pull request comment. Use it for library code and for parts of an app that you can import directly.

## 92: Why might you rely on the analyzer instead of the build output for client size?

Since Next.js 16.0, `next build` no longer prints JavaScript bundle size metrics, so you cannot read client sizes from the terminal alone. The analyzer shows size per route and per module, so use it as the source of data for budgets.

## 93: How do you produce analyzer output as a CI artifact?

Run the built-in analyzer with `--output` and a snapshot name in the build job. Then upload the diagnostics folder with a step such as `actions/upload-artifact`, so reviewers can download the report. Give the artifact a name that includes the commit, which makes comparisons easier.

## 94: How do you debug a bundle size regression in a pull request?

Compare the analyzer output from the base branch and the pull request branch for the affected route. Find the module that grew or appeared, then follow its import chain to the change that caused it. Fix the cause in the pull request, or move the code behind a dynamic import if the cost is needed.

## 95: How do you find the commit that grew the bundle?

Use a bisect over the commit history: check out a commit in the middle, build with the analyzer, record the size, and repeat until the commit that caused the jump is found. `git bisect run` can automate the steps when the size check is a script that exits with a status code. This is quick even in large repositories.

## 96: How does next/font help bundle and page performance?

`next/font` loads fonts at build time and serves them from your own origin, so the browser does not make a request to a font host. It also adjusts fallback fonts to reduce layout shift. Font files are not JavaScript, so they are not in the client bundle, but they still affect the page's load time.

```tsx
import { Inter } from "next/font/google";

const inter = Inter({ subsets: ["latin"] });

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en" className={inter.className}>
      <body>{children}</body>
    </html>
  );
}
```

## 97: How can you tell whether a package is tree-shakable?

Check the package's `package.json` for `"sideEffects": false` or a list of side-effect files, and check that it ships ES module builds with an `exports` or `module` entry. Then import one named export and see whether the analyzer shows only that export. A package that only ships CommonJS usually cannot be tree shaken.

## 98: What does the sideEffects field in package.json do?

It tells bundlers which files can be removed when nothing imports their exports. A value of `false` means no file in the package has side effects, so unused modules can be dropped. A list of files names the exceptions, such as global CSS files, which must stay in the bundle.

## 99: How do you avoid importing a full icon set when you use three icons?

Import the individual icons by name from a package that supports tree shaking, and add the package to `optimizePackageImports` if it has many exports. Avoid importing the whole set into a shared barrel file. The analyzer should then show only the icons you use.

## 100: How do you handle a large data file that is only used on one route?

Move the data into a route-level module or fetch it on the server, so it is not part of a shared client file. If the data must be in the browser, load it with a dynamic import when the user needs it. Check the analyzer to confirm the file no longer appears in other routes.

# Advanced Questions (101-150)

## 101: How does the Turbopack analyzer trace module graphs?

It reads the module graph that Turbopack builds for each route and environment, then records each module, its size, and the edges between modules. The import chain view walks those edges backward from a module to the entry points. Because the graph covers server and client modules, the chain can cross a server-to-client boundary.

## 102: Why do server and client modules appear separately in the analyzer?

A module can be compiled for both environments, and each compiled copy has its own size and chunk. The client copy affects browser download, and the server copy affects server memory and cold start. The environment filter keeps the two views apart so you do not mix up the costs.

## 103: What does the nodejs report represent compared with the edge report?

The nodejs report covers server code that runs on the Node.js runtime, and the edge report covers code compiled for the edge runtime. Edge runtimes have stricter limits on code size and supported APIs, so the edge report matters for deployment limits. Check both reports when a route can run on either runtime.

## 104: Why do edge runtimes have stricter bundle limits?

Edge functions run in isolates with small startup budgets, and the platform caps the size of the code it deploys and loads. A bigger bundle takes longer to start, and it can exceed the platform's limit at deploy time. Keep server-only heavy code on the Node.js runtime when the edge limit is tight.

## 105: How do Route Handlers affect server bundles?

A Route Handler is a server module, so its imports are compiled into the server bundle for that route. A handler that imports a heavy library adds that library to the server output, even when the browser never loads it. Check the server view when a handler feels slow to cold start.

## 106: When does serverExternalPackages reduce server bundle size?

It reduces size when a package is large, has native code, or depends on dynamic file loading that the bundler cannot handle cleanly. The package then stays in `node_modules` and loads at runtime, so the server bundle shrinks. It does not change the client bundle, because packages used only on the server are not in the browser code.

## 107: How do native modules interact with bundling?

Native modules contain compiled binaries, such as `.node` files, which bundlers cannot always copy correctly. Next.js can leave them unbundled through `serverExternalPackages`, so Node.js loads the binary directly. Bundling them often causes errors that only appear in production.

## 108: How do you tell whether a package is in the client or only the server?

Open the analyzer, set the environment filter to client, and search for the package. If it appears in the client view, a client module imports it, directly or through a shared file. If it appears only in the server view, the browser never receives it.

## 109: How does module concatenation affect what you see in the analyzer?

Module concatenation, also called scope hoisting, merges several modules into one function to save space and speed up execution. The analyzer may show a combined block where you expected separate files. Use the import chain rather than the box names to trace where a module comes from.

## 110: How does minification affect the sizes you read in the treemap?

Minification removes whitespace and shortens names, so the parsed size is smaller than the stat size. The treemap sizes depend on whether you look at the stat, parsed, or gzip value, and the three can differ a lot. Compare builds using the same measure, or your numbers will not match.

## 111: How do parsed size and gzip size guide a debugging decision?

Parsed size tells you how much work the browser does to run the code, which matters on slow phones. Gzip size tells you how many bytes cross the network, which matters on slow connections. A module with a small gzip size can still be expensive to parse, so look at both before you decide.

## 112: How does Brotli change the transfer size estimate?

Brotli usually compresses JavaScript better than gzip, so the transfer size can be smaller than the gzip estimate. The actual result depends on the CDN and the browser's accepted encodings. Use gzip as a stable baseline for budgets, and treat Brotli as a bonus that varies by environment.

## 113: How do you interpret a module that appears in many chunks?

A module in many chunks is usually a shared dependency that the bundler copied because several routes need it or because it was split in different places. The copies can waste bytes when the module is large. Move the shared code into a common module that is imported from one place, and check the chunk list again.

## 114: How do you tell whether too many chunks hurt performance?

Each chunk adds a request and a little overhead for the browser to schedule and run it. If a route loads dozens of tiny chunks, the request overhead can outweigh the savings. Combine small modules that always load together, and split only the modules that are clearly separate.

## 115: How does HTTP/2 affect the cost of many small chunks?

HTTP/2 and HTTP/3 multiplex requests over one connection, so many small files cost less than they did under HTTP/1.1. The benefit depends on the server and the network, and the per-file overhead is still real. Treat the number of chunks as a tradeoff, not a rule.

## 116: How do prefetching and Link interact with route bundles?

The Next.js `Link` component prefetches the route's JavaScript for links visible in the viewport, which can load the next route's chunks before a click. This speeds up navigation but adds to the network use. Disable prefetching on links to rarely visited routes when the bandwidth cost matters.

## 117: How does a static import differ from a dynamic import for code splitting?

A static import is resolved at build time, so the bundler includes the module in the chunk that loads its importer. A dynamic import creates a split point, so the module goes into its own chunk that loads on demand. The analyzer shows the difference as a separate chunk for the dynamic import.

## 118: Why is React DOM part of the baseline client bundle?

React and React DOM are needed by every page that renders client components, so they form a fixed cost for most routes. The analyzer shows them in the client view for any route with interactivity. Fixed costs cannot be removed, so focus on the parts that differ between routes.

## 119: Why might a module appear in the client bundle when you only import it on the server?

A shared module can be imported by a server file and by a client file, and then it is included in the client bundle. Another cause is a `'use client'` file that imports the module, which pulls it into the client graph. The import chain shows which of these applies.

## 120: How do environment checks like process.env affect the bundle?

Next.js inlines values from `process.env` that start with `NEXT_PUBLIC_` at build time, which lets the bundler remove branches that cannot run. Checks against `process.env.NODE_ENV` also let the bundler remove development-only code from the production build. Keep development-only imports behind these checks, so they do not reach the production bundle.

```js
if (process.env.NODE_ENV === "development") {
  // The bundler removes this branch from production builds.
  import("./dev-tools.js").then((mod) => mod.install());
}
```

## 121: How do you keep development-only code out of production bundles?

Put the code behind a `process.env.NODE_ENV` check, or use a separate module that only development imports. The bundler's dead code elimination removes the unreachable branch when the condition is a build-time constant. Confirm the result in the analyzer, because a static import of the module still adds it.

## 122: How do packages that ship both ESM and CommonJS affect the analyzer?

A package can offer an ES module build and a CommonJS build through its `exports` map. Bundlers choose one based on the conditions they use, and the choice affects tree shaking. The analyzer shows which file was included, so you can check whether the ESM build was chosen.

## 123: Why does a barrel file in a 'use client' module pull in unrelated components?

A barrel re-exports many modules, and a client file that imports one name from the barrel can still bring the barrel's dependencies into the graph. If those modules have side effects or are not tree shakable, they stay in the bundle. Import from the specific file instead of the barrel in client code.

## 124: How do you keep a shared UI library from defeating tree shaking?

Make sure the library publishes ES modules, has a correct `sideEffects` field, and does not re-export everything from one root file. Then import components from their specific paths or rely on `optimizePackageImports`. Verify with the analyzer after each upgrade, because a minor version can change the build layout.

## 125: How would you plan the investigation of a route that grew by 500 KB after an upgrade?

Start by comparing the analyzer snapshots for the route before and after the upgrade, filtered to the client view. Find the modules that grew or appeared, and check whether a dependency upgrade added a duplicate version or a new side effect. Revert the upgrade locally to confirm the cause, then fix it with a version pin, an override, or a change in how the library is imported.

## 126: Scenario: the client bundle grew after you added a date library. How do you debug it?

Open the client analyzer view for the affected route and find the new date library's box and its import chain. Check whether the import pulls in locale data or a whole namespace of helpers. Replace it with a smaller option or the `Intl` APIs, then confirm the size drop in a new snapshot.

## 127: Scenario: the analyzer shows a Client Component importing a server-only database module. What do you do?

Treat it as a security and correctness bug, not just a size problem, because server code can leak secrets to the browser. Find the `'use client'` file that imports the module through its import chain. Move the data access into a Server Component or a Server Action, pass only serializable data to the client, and add `import 'server-only'` to the database module so the build fails if this happens again.

## 128: Scenario: a chart library sits in the homepage bundle, but only one tab uses it. How do you fix it?

Find the chart's import chain and identify the component that imports it on the homepage. Move the tab's content into its own component and load it with `next/dynamic` when the tab opens. Verify in the analyzer that the chart is now in a separate chunk, and that the homepage no longer lists it as an initial dependency.

## 129: Scenario: the webpack plugin prints no report after you upgraded to Next.js 16. Why?

Next.js 16 builds with Turbopack by default, and the plugin skips webpack work when it detects Turbopack. The plugin prints a warning and returns the config unchanged. Build with `--webpack` to produce the webpack report, or switch to `next analyze` for the Turbopack module graph.

## 130: Scenario: your team has a size gate in CI, but the build now uses Turbopack by default. What do you do?

Decide which analyzer will be the source of truth for the gate. For the built-in analyzer, run `next analyze --output --snapshot` in the build job and read the snapshot data. If the team needs the webpack report, add a separate job that runs `ANALYZE=true next build --webpack` and writes JSON, and keep the budget in one versioned file that both jobs read.

## 131: Scenario: a barrel file import brings unexpected client code into a page. Walk through the fix.

Follow the import chain from the unexpected module to the barrel file and find the import that uses it. Replace the barrel import with a direct import from the file that defines the component. Then check whether the barrel is still used elsewhere, and whether the package needs `optimizePackageImports` or a `sideEffects` fix.

## 132: Scenario: a third-party analytics tag makes the page feel slow. How do you measure its cost?

The analyzer does not include vendor scripts, so measure them in the browser. Use the performance panel or a lab test with the script enabled and disabled, and compare the total blocking time and load timing. Then move the tag to a later `next/script` strategy and measure again.

## 133: Scenario: an icon library grew your bundle after a refactor. How do you diagnose it?

Search the client analyzer view for the icon package and check how many modules from it are present. If many icons are included, a refactor probably changed a barrel import or a shared file that re-exports the whole set. Restore direct imports, or add the package to `optimizePackageImports`, and check the result in a new snapshot.

## 134: Scenario: a component you load with next/dynamic still appears in the initial chunk. Why?

The component may be imported statically somewhere else, such as a shared file, a barrel, or another client module that loads on every page. A static import anywhere in the initial graph keeps it in the initial chunk. Follow the import chain from the component to find the static import and convert it, too.

## 135: Scenario: a developer imports the whole lodash package. How do you fix it?

Replace the import with a named import from `lodash-es`, which is the ES module build, or import the method from its own module path. Use the analyzer to confirm that only the used functions remain. If a library has a native alternative, such as `Array.prototype.at` or `structuredClone`, prefer it when it fits the browser support you need.

```js
import { debounce } from "lodash-es";
```

## 136: Scenario: a Server Component passes a huge object to a Client Component as props. What happens?

React serializes the whole object and sends it to the browser with the page, so the payload grows with the object. The Client Component may also re-render more often when the prop changes. Pass only the fields the client needs, and keep the rest of the data on the server.

## 137: Scenario: the edge report lists a large module you did not expect. What steps do you take?

Find the route that runs on the edge runtime and check its import chain in the edge view. Look for a Node.js-only library, a shared utility with heavy imports, or a dependency that was added by an upgrade. Move the heavy code to the Node.js runtime, or replace it with an edge-compatible option.

## 138: Scenario: a route's JavaScript is fine but its CSS is large. How do you analyze the CSS?

The Turbopack analyzer can filter by type, including CSS, so select CSS in the filter to see the stylesheet modules. Check which global stylesheets or component styles add the most bytes, and look for unused utilities or large third-party CSS. Move route-specific styles into CSS Modules or colocated files so they load only where used.

## 139: Scenario: a build takes twice as long after you added the webpack analyzer. Is that expected?

Some extra time is expected, because the plugin adds a report step, and the report files can be large. The time should not double on its own, so compare the build with and without the plugin to find the cost. Keep the analyzer off by default, and enable it only in the job or on the machine that needs the report.

## 140: Scenario: a package appears twice in the bundle at different versions. How do you fix it?

Use `npm ls` to find which dependencies require each version, then align their version ranges where possible. If a transitive dependency is the cause, add an `overrides` entry in `package.json` so npm uses one version. Pnpm projects use its `overrides` setting with the same idea, and the analyzer should show one copy after the change.

## 141: Scenario: you must prove that a refactor reduced JavaScript for a route. What evidence do you present?

Present two named snapshots from the same commit range, one before and one after, filtered to the same route and client view. Show the total size and the change in the largest modules, with their import chains. Add the build commands and the environment so a reviewer can reproduce the numbers.

## 142: Scenario: the client bundle is fine, but a server route times out on cold start. Which analyzer output helps?

Use the server view, which covers the nodejs or edge reports, and look for the largest modules in that route's server chain. Heavy initialization code, such as a large SDK loaded at module scope, is a common cause. Lazy load that code inside the handler, or move it behind a dynamic import, and measure cold start again.

## 143: Scenario: a teammate proposes adding 'use client' to the root layout. What do you say?

Explain that every module imported by the layout becomes client code, and every page under it inherits that cost. Ask which parts actually need interactivity, and move those into small client components. Show the analyzer result before and after to make the tradeoff concrete.

## 144: Scenario: the Turbopack analyzer lists a module under server, but you expected client. How do you find out why?

Open the module's import chain and check whether any file in the chain is a server file, such as a Server Component or a Route Handler. A module can be server-only even when a component looks interactive, because the component may not have the `'use client'` directive. Confirm the directive is where you think it is, then check that the file is not imported only by server code.

## 145: Scenario: the preview deployment's bundle differs from your local build. Why?

Environment variables, the build mode, and the installed package versions can all differ between machines. A `NEXT_PUBLIC_` value that is set in one environment changes the output, and a lockfile that is not committed can change dependencies. Compare the `next info` output and the lockfile, and build both places with the same command.

## 146: Scenario: a marketing page is mostly static, but its JavaScript is large. How do you reduce it?

Check whether the page's components are Client Components by default, because most of the page can be a Server Component. Move the text, images, and layout to the server, and keep only the forms or menus as client components. Remove heavy widgets that run on every visit, and load optional ones after the page is interactive.

## 147: Scenario: a team wants to ship source maps to production to debug bundle problems. What are the tradeoffs?

Source maps help developers read stack traces and inspect the original code, but they can also reveal source code and comments to anyone. The trade-off is clearer debugging against exposure of implementation details. Many teams upload source maps to their error tracker only, and keep them off the public site.

## 148: Scenario: you must justify removing a library to the team. What data do you present?

Show the library's gzip and parsed size in the analyzer, the routes that load it, and the import chains that bring it in. Then show the replacement's size and the functions it covers, so the comparison is fair. Include the effect on the budget check, so the decision connects to a measurable goal.

## 149: Scenario: how would you structure a bundle review in a pull request?

Ask the author to attach the before and after analyzer snapshots for the affected routes, plus a short note on the largest change. Review the new dependencies, the new `'use client'` boundaries, and any new imports from barrel files. Accept the change when the budget passes, or when the team agrees that the extra size is worth the feature.

## 150: Walk me through how you would reduce a 1.2 MB client bundle in a Next.js 16 app.

Start by measuring: run the built-in analyzer with a named snapshot, filter to the client view, and list the largest routes and modules. Then work through the causes in order: remove or replace heavy dependencies, fix broken tree shaking and barrel imports, move interactive boundaries lower in the tree, and load rarely used components with `next/dynamic`. Save a snapshot after each change, and add a CI budget so the savings stay in place.
