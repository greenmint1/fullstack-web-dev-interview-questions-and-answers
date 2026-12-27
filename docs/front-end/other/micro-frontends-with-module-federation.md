# Micro-Frontends with Module Federation Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions about Module Federation for front-end developers: 50 easy, 50 moderate and 50 advanced. The answers focus on Module Federation itself and do not depend on one framework. The build examples use webpack 5 with `ModuleFederationPlugin`, the Module Federation 2.0 packages (`@module-federation/enhanced` and `@module-federation/runtime`), Rspack and the Vite plugin. Code is in JavaScript and TypeScript.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Module Federation?](#1-what-is-module-federation)
- [2: What problem does Module Federation solve?](#2-what-problem-does-module-federation-solve)
- [3: What is a micro-frontend?](#3-what-is-a-micro-frontend)
- [4: What is the difference between a host and a remote?](#4-what-is-the-difference-between-a-host-and-a-remote)
- [5: What is a remote entry file?](#5-what-is-a-remote-entry-file)
- [6: What does the name option do in ModuleFederationPlugin?](#6-what-does-the-name-option-do-in-modulefederationplugin)
- [7: What does the filename option do?](#7-what-does-the-filename-option-do)
- [8: What does the exposes option do?](#8-what-does-the-exposes-option-do)
- [9: What does the remotes option do?](#9-what-does-the-remotes-option-do)
- [10: What does the shared option do?](#10-what-does-the-shared-option-do)
- [11: What is a shared module in Module Federation?](#11-what-is-a-shared-module-in-module-federation)
- [12: What does singleton: true mean?](#12-what-does-singleton-true-mean)
- [13: What does requiredVersion do?](#13-what-does-requiredversion-do)
- [14: What does strictVersion do?](#14-what-does-strictversion-do)
- [15: What does eager: true do for a shared module?](#15-what-does-eager-true-do-for-a-shared-module)
- [16: How does a host load a remote module at runtime?](#16-how-does-a-host-load-a-remote-module-at-runtime)
- [17: What does the import() call look like for a remote module?](#17-what-does-the-import-call-look-like-for-a-remote-module)
- [18: What is the difference between Module Federation and an npm package?](#18-what-is-the-difference-between-module-federation-and-an-npm-package)
- [19: What is the difference between Module Federation 1 and Module Federation 2?](#19-what-is-the-difference-between-module-federation-1-and-module-federation-2)
- [20: What is @module-federation/enhanced?](#20-what-is-module-federationenhanced)
- [21: What is the difference between webpack's ModuleFederationPlugin and the enhanced version?](#21-what-is-the-difference-between-webpacks-modulefederationplugin-and-the-enhanced-version)
- [22: What is Rspack and how does it relate to Module Federation?](#22-what-is-rspack-and-how-does-it-relate-to-module-federation)
- [23: What is the Vite plugin for Module Federation?](#23-what-is-the-vite-plugin-for-module-federation)
- [24: What is a container in Module Federation?](#24-what-is-a-container-in-module-federation)
- [25: What is a share scope?](#25-what-is-a-share-scope)
- [26: Can one app be both a host and a remote?](#26-can-one-app-be-both-a-host-and-a-remote)
- [27: Why do remote apps need a unique name?](#27-why-do-remote-apps-need-a-unique-name)
- [28: What is the bootstrap pattern and why is it needed?](#28-what-is-the-bootstrap-pattern-and-why-is-it-needed)
- [29: What does the shareScope option do?](#29-what-does-the-sharescope-option-do)
- [30: What is a manifest in Module Federation?](#30-what-is-a-manifest-in-module-federation)
- [31: What does a remote URL with a name look like in the remotes option?](#31-what-does-a-remote-url-with-a-name-look-like-in-the-remotes-option)
- [32: What is the difference between exposes and shared?](#32-what-is-the-difference-between-exposes-and-shared)
- [33: What does the library option do?](#33-what-does-the-library-option-do)
- [34: What happens if a remote is down when the host loads?](#34-what-happens-if-a-remote-is-down-when-the-host-loads)
- [35: What is the Module Federation runtime package?](#35-what-is-the-module-federation-runtime-package)
- [36: How do you register a remote at runtime?](#36-how-do-you-register-a-remote-at-runtime)
- [37: What is a dynamic remote?](#37-what-is-a-dynamic-remote)
- [38: Why should you not import a remote with a static import at the top of the entry file?](#38-why-should-you-not-import-a-remote-with-a-static-import-at-the-top-of-the-entry-file)
- [39: What does the import: false option on a shared module do?](#39-what-does-the-import-false-option-on-a-shared-module-do)
- [40: What is the version option in shared?](#40-what-is-the-version-option-in-shared)
- [41: What is a runtime plugin?](#41-what-is-a-runtime-plugin)
- [42: How do you test a host app against a remote in local development?](#42-how-do-you-test-a-host-app-against-a-remote-in-local-development)
- [43: How does the remote's build output differ from a normal single-page app build?](#43-how-does-the-remotes-build-output-differ-from-a-normal-single-page-app-build)
- [44: Why do remotes need CORS headers?](#44-why-do-remotes-need-cors-headers)
- [45: What is publicPath and why does it matter for remotes?](#45-what-is-publicpath-and-why-does-it-matter-for-remotes)
- [46: What does the remote's chunk loading look like in the browser network tab?](#46-what-does-the-remotes-chunk-loading-look-like-in-the-browser-network-tab)
- [47: What is the difference between a remote module and a remote app?](#47-what-is-the-difference-between-a-remote-module-and-a-remote-app)
- [48: Does hot module reloading work across remotes?](#48-does-hot-module-reloading-work-across-remotes)
- [49: What is the difference between a lazy loaded route and a federated remote?](#49-what-is-the-difference-between-a-lazy-loaded-route-and-a-federated-remote)
- [50: What does it mean that Module Federation shares code at runtime instead of build time?](#50-what-does-it-mean-that-module-federation-shares-code-at-runtime-instead-of-build-time)

### Moderate Questions (51-100)

- [51: How do you set up a basic host and remote with webpack 5?](#51-how-do-you-set-up-a-basic-host-and-remote-with-webpack-5)
- [52: How do you set up a remote with Rspack?](#52-how-do-you-set-up-a-remote-with-rspack)
- [53: How do you set up Module Federation with Vite?](#53-how-do-you-set-up-module-federation-with-vite)
- [54: How do you write a TypeScript declaration for a remote module?](#54-how-do-you-write-a-typescript-declaration-for-a-remote-module)
- [55: How does the dts option generate types for remotes?](#55-how-does-the-dts-option-generate-types-for-remotes)
- [56: How do you use createInstance from @module-federation/enhanced/runtime?](#56-how-do-you-use-createinstance-from-module-federationenhancedruntime)
- [57: How does loadRemote work in the runtime package?](#57-how-does-loadremote-work-in-the-runtime-package)
- [58: How do you pass remotes at runtime with registerRemotes?](#58-how-do-you-pass-remotes-at-runtime-with-registerremotes)
- [59: What does registerShared do?](#59-what-does-registershared-do)
- [60: How do you register runtime plugins?](#60-how-do-you-register-runtime-plugins)
- [61: What do runtime plugin hooks look like?](#61-what-do-runtime-plugin-hooks-look-like)
- [62: How do you handle a failed remote load with a fallback?](#62-how-do-you-handle-a-failed-remote-load-with-a-fallback)
- [63: How do you render a remote component with error handling in any framework?](#63-how-do-you-render-a-remote-component-with-error-handling-in-any-framework)
- [64: How do you version remotes so hosts do not break?](#64-how-do-you-version-remotes-so-hosts-do-not-break)
- [65: How does version negotiation pick a shared module version?](#65-how-does-version-negotiation-pick-a-shared-module-version)
- [66: What is the shareStrategy option?](#66-what-is-the-sharestrategy-option)
- [67: What is the difference between singleton and strictVersion failure?](#67-what-is-the-difference-between-singleton-and-strictversion-failure)
- [68: How do you share a design system library across remotes?](#68-how-do-you-share-a-design-system-library-across-remotes)
- [69: How do you share a state library across micro-frontends safely?](#69-how-do-you-share-a-state-library-across-micro-frontends-safely)
- [70: How do you share a non-component module like a utility function?](#70-how-do-you-share-a-non-component-module-like-a-utility-function)
- [71: How do you handle two remotes that use different React versions?](#71-how-do-you-handle-two-remotes-that-use-different-react-versions)
- [72: How do you deploy remotes independently?](#72-how-do-you-deploy-remotes-independently)
- [73: How do you use a manifest for remote discovery?](#73-how-do-you-use-a-manifest-for-remote-discovery)
- [74: What does the mf-manifest.json file contain?](#74-what-does-the-mf-manifestjson-file-contain)
- [75: How do you set up caching headers for remoteEntry.js?](#75-how-do-you-set-up-caching-headers-for-remoteentryjs)
- [76: How do you handle environment-specific remote URLs?](#76-how-do-you-handle-environment-specific-remote-urls)
- [77: How do you load a remote URL from a config service at runtime?](#77-how-do-you-load-a-remote-url-from-a-config-service-at-runtime)
- [78: How do you handle CSS in remotes?](#78-how-do-you-handle-css-in-remotes)
- [79: How do you isolate CSS between remotes?](#79-how-do-you-isolate-css-between-remotes)
- [80: How do you share routing between a host and a remote?](#80-how-do-you-share-routing-between-a-host-and-a-remote)
- [81: How do you pass props and callbacks from host to remote?](#81-how-do-you-pass-props-and-callbacks-from-host-to-remote)
- [82: How do you communicate between remotes?](#82-how-do-you-communicate-between-remotes)
- [83: How do you share global state across remotes?](#83-how-do-you-share-global-state-across-remotes)
- [84: How do you run the host and remotes together in local development?](#84-how-do-you-run-the-host-and-remotes-together-in-local-development)
- [85: How do you test a remote in isolation?](#85-how-do-you-test-a-remote-in-isolation)
- [86: How do you write an integration test that loads a remote?](#86-how-do-you-write-an-integration-test-that-loads-a-remote)
- [87: How do you mock remotes in unit tests?](#87-how-do-you-mock-remotes-in-unit-tests)
- [88: How do you test the shared module configuration?](#88-how-do-you-test-the-shared-module-configuration)
- [89: How do you monitor remote load failures in production?](#89-how-do-you-monitor-remote-load-failures-in-production)
- [90: How do you reduce the cost of many remote chunks?](#90-how-do-you-reduce-the-cost-of-many-remote-chunks)
- [91: How do you preload a remote before the user navigates?](#91-how-do-you-preload-a-remote-before-the-user-navigates)
- [92: What is the difference between eager and async shared loading?](#92-what-is-the-difference-between-eager-and-async-shared-loading)
- [93: How does Module Federation interact with code splitting?](#93-how-does-module-federation-interact-with-code-splitting)
- [94: What is the difference between exposing a component and exposing a whole app?](#94-what-is-the-difference-between-exposing-a-component-and-exposing-a-whole-app)
- [95: How do you expose a store or service object instead of a component?](#95-how-do-you-expose-a-store-or-service-object-instead-of-a-component)
- [96: What causes "Shared module is not available" errors?](#96-what-causes-shared-module-is-not-available-errors)
- [97: What causes remote not found or container initialization errors?](#97-what-causes-remote-not-found-or-container-initialization-errors)
- [98: How do you find out which version of a shared module runs in the browser?](#98-how-do-you-find-out-which-version-of-a-shared-module-runs-in-the-browser)
- [99: How does Module Federation affect the bundle size of the host?](#99-how-does-module-federation-affect-the-bundle-size-of-the-host)
- [100: When would you choose Module Federation over an iframe or Web Components?](#100-when-would-you-choose-module-federation-over-an-iframe-or-web-components)

### Advanced Questions (101-150)

- [101: How does the runtime resolve a remote entry file?](#101-how-does-the-runtime-resolve-a-remote-entry-file)
- [102: What do container init and get do internally?](#102-what-do-container-init-and-get-do-internally)
- [103: How does share scope negotiation pick a version when several providers exist?](#103-how-does-share-scope-negotiation-pick-a-version-when-several-providers-exist)
- [104: How does semver range matching work with requiredVersion?](#104-how-does-semver-range-matching-work-with-requiredversion)
- [105: What happens when a shared module has no compatible version?](#105-what-happens-when-a-shared-module-has-no-compatible-version)
- [106: How are shared module instances deduplicated across remotes?](#106-how-are-shared-module-instances-deduplicated-across-remotes)
- [107: How does the runtime handle multiple versions of the same package in one page?](#107-how-does-the-runtime-handle-multiple-versions-of-the-same-package-in-one-page)
- [108: What is the difference between the share scope and the global scope?](#108-what-is-the-difference-between-the-share-scope-and-the-global-scope)
- [109: How does manifest-based remote discovery work internally?](#109-how-does-manifest-based-remote-discovery-work-internally)
- [110: How does the runtime cache loaded remotes?](#110-how-does-the-runtime-cache-loaded-remotes)
- [111: How do you design a versioned contract between host and remote?](#111-how-do-you-design-a-versioned-contract-between-host-and-remote)
- [112: How do you roll back a bad remote deploy?](#112-how-do-you-roll-back-a-bad-remote-deploy)
- [113: How do you handle a breaking change in an exposed API?](#113-how-do-you-handle-a-breaking-change-in-an-exposed-api)
- [114: How do you run a canary release of a remote?](#114-how-do-you-run-a-canary-release-of-a-remote)
- [115: How do you do a blue-green deployment with remote URLs?](#115-how-do-you-do-a-blue-green-deployment-with-remote-urls)
- [116: How do you keep the build graph in CI for many remotes?](#116-how-do-you-keep-the-build-graph-in-ci-for-many-remotes)
- [117: How do you choose between a monorepo and separate repositories for remotes?](#117-how-do-you-choose-between-a-monorepo-and-separate-repositories-for-remotes)
- [118: How does Module Federation work with server-side rendering?](#118-how-does-module-federation-work-with-server-side-rendering)
- [119: What are the challenges of SSR with Module Federation?](#119-what-are-the-challenges-of-ssr-with-module-federation)
- [120: How does the Node runtime differ from the browser runtime?](#120-how-does-the-node-runtime-differ-from-the-browser-runtime)
- [121: How do you handle hydration mismatch when a remote renders on the server?](#121-how-do-you-handle-hydration-mismatch-when-a-remote-renders-on-the-server)
- [122: How do you write a runtime plugin that logs every remote request?](#122-how-do-you-write-a-runtime-plugin-that-logs-every-remote-request)
- [123: How do you write a runtime plugin that rewrites remote URLs?](#123-how-do-you-write-a-runtime-plugin-that-rewrites-remote-urls)
- [124: How do you use the beforeRequest hook to add auth headers?](#124-how-do-you-use-the-beforerequest-hook-to-add-auth-headers)
- [125: What is the loadShare hook and when do you use it?](#125-what-is-the-loadshare-hook-and-when-do-you-use-it)
- [126: How do you build a custom fallback strategy for a shared module?](#126-how-do-you-build-a-custom-fallback-strategy-for-a-shared-module)
- [127: How do you implement a remote feature flag?](#127-how-do-you-implement-a-remote-feature-flag)
- [128: How does Module Federation fit with a shell app and routing?](#128-how-does-module-federation-fit-with-a-shell-app-and-routing)
- [129: What are the security risks of loading remote code at runtime?](#129-what-are-the-security-risks-of-loading-remote-code-at-runtime)
- [130: How do you restrict which remotes a host can load?](#130-how-do-you-restrict-which-remotes-a-host-can-load)
- [131: How do you use Subresource Integrity with remotes?](#131-how-do-you-use-subresource-integrity-with-remotes)
- [132: How do you handle the content security policy for remotes?](#132-how-do-you-handle-the-content-security-policy-for-remotes)
- [133: What is the performance cost of the remote entry request waterfall?](#133-what-is-the-performance-cost-of-the-remote-entry-request-waterfall)
- [134: How do you measure the cost of each remote in production?](#134-how-do-you-measure-the-cost-of-each-remote-in-production)
- [135: How do you handle shared dependency upgrades across many teams?](#135-how-do-you-handle-shared-dependency-upgrades-across-many-teams)
- [136: How do you enforce a shared dependency version policy in CI?](#136-how-do-you-enforce-a-shared-dependency-version-policy-in-ci)
- [137: How do you handle a remote that changes its exposes name?](#137-how-do-you-handle-a-remote-that-changes-its-exposes-name)
- [138: How do you handle type drift between host and remote?](#138-how-do-you-handle-type-drift-between-host-and-remote)
- [139: How does Module Federation compare with import maps and native ES modules?](#139-how-does-module-federation-compare-with-import-maps-and-native-es-modules)
- [140: How does Module Federation compare with single-spa?](#140-how-does-module-federation-compare-with-single-spa)
- [141: How does Module Federation compare with the build-time npm package approach?](#141-how-does-module-federation-compare-with-the-build-time-npm-package-approach)
- [142: How does Module Federation compare with iframes?](#142-how-does-module-federation-compare-with-iframes)
- [143: How does Module Federation compare with Web Components?](#143-how-does-module-federation-compare-with-web-components)
- [144: How does Module Federation compare with server-side composition?](#144-how-does-module-federation-compare-with-server-side-composition)
- [145: How do you migrate from Module Federation 1 to Module Federation 2?](#145-how-do-you-migrate-from-module-federation-1-to-module-federation-2)
- [146: How do you migrate from a webpack-only setup to Rspack?](#146-how-do-you-migrate-from-a-webpack-only-setup-to-rspack)
- [147: How do you design a fallback UI and an error budget for remote outages?](#147-how-do-you-design-a-fallback-ui-and-an-error-budget-for-remote-outages)
- [148: Scenario: a checkout remote loads a newer React than the host. What do you do?](#148-scenario-a-checkout-remote-loads-a-newer-react-than-the-host-what-do-you-do)
- [149: Scenario: a host page is slow because it waits for five remotes. How do you fix it?](#149-scenario-a-host-page-is-slow-because-it-waits-for-five-remotes-how-do-you-fix-it)
- [150: Scenario: design a micro-frontend platform for 30 teams using Module Federation. What do you decide?](#150-scenario-design-a-micro-frontend-platform-for-30-teams-using-module-federation-what-do-you-decide)

---

# Easy Questions (1-50)

## 1: What is Module Federation?

Module Federation is a feature of the webpack 5 bundler that lets one JavaScript build load code from another separately built and deployed app at runtime. Each app can expose some modules and consume modules from other apps. Modern tools such as Rspack and Vite can also use it through plugins.

## 2: What problem does Module Federation solve?

It lets several teams build and deploy parts of one web application on their own schedules. Before this, teams often shared code through npm packages, which meant a new package version had to be published and every app had to upgrade before the change reached users. With Module Federation, a remote app can ship a change and the host gets it the next time it loads the remote.

## 3: What is a micro-frontend?

A micro-frontend is a front-end part of a larger product that a team can build, test and deploy on its own. The product looks like one site to the user, but the code comes from several independent apps. Module Federation is one way to connect these parts at build time or at runtime.

## 4: What is the difference between a host and a remote?

A host is the app that loads code from other apps. A remote is an app that exposes some of its modules for other apps to use. One app can act as both a host and a remote, which is common in larger setups.

## 5: What is a remote entry file?

The remote entry file, usually named `remoteEntry.js`, is a small script built by Module Federation. It does not contain the whole app. It is a container that lists the exposed modules and tells the runtime how to load them, so the host only needs its URL to start using the remote.

## 6: What does the name option do in ModuleFederationPlugin?

The `name` option gives the build a unique container name. Other apps use this name when they refer to the remote, for example `checkout@https://checkout.example.com/remoteEntry.js` in the host's `remotes` option. The name must be a valid JavaScript identifier, and it must be unique across the apps that share a page.

## 7: What does the filename option do?

The `filename` option sets the name of the remote entry file that the build emits. The default is `remoteEntry.js` in many setups, but you can change it. The host must use the same file name in its remote URL, so keep the two in sync.

## 8: What does the exposes option do?

The `exposes` option lists the modules that the remote makes available to other apps. Each key is a public path, such as `./Button`, and each value is the local file that the path maps to.

```js
// remote webpack.config.js (simplified)
const { ModuleFederationPlugin } = require("webpack").container;

module.exports = {
  plugins: [
    new ModuleFederationPlugin({
      name: "design",
      filename: "remoteEntry.js",
      exposes: {
        "./Button": "./src/Button.js",
      },
    }),
  ],
};
```

## 9: What does the remotes option do?

The `remotes` option tells the host which remote apps it can load and where their entry files are. Each key is the remote's name and the value is a string that includes the URL of its remote entry file. In code, the host imports a remote module with a path like `design/Button`.

```js
new ModuleFederationPlugin({
  name: "shell",
  remotes: {
    design: "design@https://design.example.com/remoteEntry.js",
  },
});
```

## 10: What does the shared option do?

The `shared` option lists packages that the host and remotes should use only once on a page, such as React or a design library. Without it, each app would ship its own copy of the same package, which makes the page larger and can break things like React hooks, which need one React instance.

## 11: What is a shared module in Module Federation?

A shared module is a package listed in the `shared` option. When two or more apps on the page need the same package, the runtime checks their versions and picks one copy to use for all of them. The apps agree on this through a shared scope, which is an object in the browser that holds the loaded copies.

## 12: What does singleton: true mean?

With `singleton: true`, only one version of the shared package can be loaded on the page. If the host and a remote need different versions, the runtime uses the one that is already loaded, or the one that best fits the required range, and it warns when a version does not match. React and other libraries that need a single instance should use this option.

## 13: What does requiredVersion do?

`requiredVersion` is a semver range that says which versions of a shared package the app can work with. The runtime uses it to decide whether a copy of the package is compatible. If you leave it out, the build uses the version from the app's `package.json`.

```js
shared: {
  react: { singleton: true, requiredVersion: '^18.2.0' },
  'react-dom': { singleton: true, requiredVersion: '^18.2.0' },
},
```

## 14: What does strictVersion do?

With `strictVersion: true`, a shared package whose version does not match `requiredVersion` causes an error at runtime instead of a console warning. The default is to warn and keep going with the version that was loaded. Use the strict mode when a version mismatch would break the app and failing early is better than running with the wrong code.

## 15: What does eager: true do for a shared module?

`eager: true` puts the shared package directly into the bundle that loads first, so the app does not need to wait for an async fetch to get it. This removes one async step, but the eager copy is not checked against other providers in the same way, and the bundle gets bigger. Use it only for small, always-needed packages, or when a bootstrap step needs the module before anything else runs.

## 16: How does a host load a remote module at runtime?

The host imports the remote module with a dynamic import, such as `import('design/Button')`. When this runs, the runtime fetches the remote entry file if it is not loaded yet, initializes the container, and then loads the chunk for the exposed module. The host only downloads the code it actually needs.

```js
const { default: Button } = await import("design/Button");
```

## 17: What does the import() call look like for a remote module?

It looks like a normal dynamic import, using the remote name as the first part of the path. The module path after the slash matches an entry in the remote's `exposes` option, so `design/Button` maps to `./Button`. Because it is a dynamic import, bundlers split it into a separate chunk, and the runtime loads it on demand.

## 18: What is the difference between Module Federation and an npm package?

An npm package is copied into the host at build time, so every change needs a new build and release of the host. A federated remote is loaded at runtime from its own URL, so the owner can release a change without rebuilding the host. An npm package also has one version per build, while a remote can change without the host knowing about the change.

## 19: What is the difference between Module Federation 1 and Module Federation 2?

Module Federation 1 is the feature that shipped in webpack 5. It works well with webpack only and has limited tooling around it. Module Federation 2.0 is the newer version, which adds a runtime API, a plugin system, a manifest format, type support and support for Rspack and Vite. Most new projects use Module Federation 2.0.

## 20: What is @module-federation/enhanced?

`@module-federation/enhanced` is the package that adds Module Federation 2.0 features on top of the basic webpack or Rspack plugin. It provides entry points for webpack, Rspack and the runtime, so you import the plugin from there to get the new features. It also includes the runtime that the browser uses to load remotes.

```js
const {
  ModuleFederationPlugin,
} = require("@module-federation/enhanced/webpack");
```

## 21: What is the difference between webpack's ModuleFederationPlugin and the enhanced version?

Webpack ships a basic `ModuleFederationPlugin` under `webpack.container`. The enhanced version from `@module-federation/enhanced` supports more features, such as runtime plugins, a manifest file, type generation and a runtime API that works with other bundlers. The option names for `name`, `exposes`, `remotes` and `shared` are mostly the same, so moving between them is simple in many cases.

## 22: What is Rspack and how does it relate to Module Federation?

Rspack is a Rust-based bundler with a webpack-compatible API. It supports Module Federation through its container plugin and through the enhanced package at `@module-federation/enhanced/rspack`. Teams that want faster builds often move from webpack to Rspack and keep the same Module Federation setup.

## 23: What is the Vite plugin for Module Federation?

The `@module-federation/vite` plugin adds Module Federation support to Vite. Vite serves modules as native ES modules during development, so the plugin builds the remote entry and the shared modules in a way the runtime can load. You add the plugin to `vite.config.js` with the same kinds of options as the webpack plugin.

```js
import { defineConfig } from "vite";
import { federation } from "@module-federation/vite";

export default defineConfig({
  plugins: [
    federation({
      name: "design",
      filename: "remoteEntry.js",
      exposes: { "./Button": "./src/Button.jsx" },
      shared: ["react", "react-dom"],
    }),
  ],
});
```

## 24: What is a container in Module Federation?

A container is the object that a remote entry file creates in the browser. It has an `init` method, which sets up the shared scope, and a `get` method, which returns a factory for an exposed module. The runtime uses these two methods to load remotes, and you rarely call them yourself.

## 25: What is a share scope?

A share scope is a shared object in the page where loaded copies of shared packages are kept. Each app adds the packages it provides and reads the ones it needs. The default scope is named `default`, and you can use other names with the `shareScope` option.

## 26: Can one app be both a host and a remote?

Yes. An app can expose some modules for others to use and also load modules from other remotes. This is common in a shell app that renders a header from one remote, a page from another, and also exposes a small widget to a third app.

## 27: Why do remote apps need a unique name?

The name is how the host refers to the remote, and it is also used to store the remote's container on the page. If two remotes use the same name, one can overwrite the other, and the host may load the wrong code. Choose a short, stable name that matches the team or product, such as `checkout` or `catalog`.

## 28: What is the bootstrap pattern and why is it needed?

The bootstrap pattern moves the app's entry code into a separate file, `bootstrap.js`, that starts with a dynamic import of the real app code. This gives the runtime time to set up the shared scope before any shared module is used. Without it, the app can fail with errors about shared modules not being ready, because the entry file uses shared packages before they are initialized.

```js
// index.js
import("./bootstrap");
```

## 29: What does the shareScope option do?

The `shareScope` option sets the name of the share scope that an app uses. Apps in the same scope share packages with each other. Most setups use the default scope, but a separate scope can keep a group of apps apart from others on the same page, for example when two independent products share a page.

## 30: What is a manifest in Module Federation?

A manifest is a JSON file that lists a remote's name, its entry file, its exposed modules, its shared packages and its files. The runtime can read the manifest to find out what a remote provides before loading it. The enhanced plugin can emit a manifest named `mf-manifest.json` when you turn on the `manifest` option.

## 31: What does a remote URL with a name look like in the remotes option?

It uses the form `name@url`, where `name` is the remote's name and `url` is the full address of its entry file. The part before the `@` is what the host uses in import paths, and the part after it is where the runtime fetches the file from.

```js
remotes: {
  catalog: 'catalog@https://catalog.example.com/remoteEntry.js',
},
```

## 32: What is the difference between exposes and shared?

The `exposes` option makes modules from this app available to others. The `shared` option makes packages shared between apps on the same page, so each package loads once. An app can expose a component and also share React, and the two options work at different levels.

## 33: What does the library option do?

The `library` option sets how the remote's container is published in the global scope, for example as a global variable. Module Federation remotes are usually loaded by URL and do not need a global name, but some setups use the library option to expose the container through a known global. Most new setups keep the default.

## 34: What happens if a remote is down when the host loads?

The dynamic import for the remote fails and the promise rejects. The host should catch the error and show a fallback UI, such as a message or a link to the old page, so the rest of the app still works. If the host loads the remote during its first render without a fallback, the whole page can break.

## 35: What is the Module Federation runtime package?

The runtime package is `@module-federation/runtime` in the core packages, and `@module-federation/enhanced/runtime` in the enhanced package. It holds the code that loads remotes, resolves shared modules and calls plugin hooks in the browser. You can use it directly when you want to load remotes without relying on static `remotes` in the build.

## 36: How do you register a remote at runtime?

You can call `registerRemotes` on a Module Federation instance and pass the list of remotes to add. This is useful when the list of remotes comes from a config service or depends on the user or the environment.

```js
import { createInstance } from "@module-federation/enhanced/runtime";

const mf = createInstance({ name: "shell", remotes: [] });
mf.registerRemotes([
  { name: "catalog", entry: "https://catalog.example.com/remoteEntry.js" },
]);
```

## 37: What is a dynamic remote?

A dynamic remote is a remote whose URL is not known when the app is built. The host gets the URL at runtime, for example from an API, a config file or a feature flag. The host registers the remote with the runtime and then loads its modules, so one build can work with different remote versions in different environments.

## 38: Why should you not import a remote with a static import at the top of the entry file?

A static import makes the bundler load the remote before the shared scope is ready, and the remote is also required to exist when the app starts. If the remote is down or slow, the whole app can fail to start. Use a dynamic import, placed after the bootstrap step, so the host can handle errors and choose when to load the remote.

## 39: What does the import: false option on a shared module do?

With `import: false`, the build does not bundle a fallback copy of the shared package. The host expects another app on the page to provide the package. If no app provides it, the code that needs the package fails. Use this option only when you are sure that a provider will always be loaded first.

## 40: What is the version option in shared?

The `version` option sets the version of the copy that the app bundles as its fallback. The build usually reads this value from `package.json`, so you rarely need to set it by hand. The runtime compares this value with `requiredVersion` and with the versions that other apps provide when it chooses which copy to use.

## 41: What is a runtime plugin?

A runtime plugin is a small object that can hook into the steps of loading a remote, such as before a request is sent or when a remote fails to load. Plugins let you add logging, auth headers, fallbacks or URL rewrites without changing each remote. You add them with the `runtimePlugins` option in the build or with the `plugins` option when you create the runtime instance.

## 42: How do you test a host app against a remote in local development?

Run the remote's dev server on its own port, then set the host's remote URL to that address. Many teams keep a config that points to the local URL in development and to the production URL in release builds. Running the host and remotes side by side lets you test real integration without deploying.

## 43: How does the remote's build output differ from a normal single-page app build?

A remote build produces a remote entry file, a set of chunks for the exposed modules and the shared packages it provides, and no single `index.html` page that owns the whole app. The host loads the remote's entry file and chunks at runtime. The remote may still have its own page for standalone development, but that page is not the way the host uses it.

## 44: Why do remotes need CORS headers?

The host and the remote usually run on different domains, so the browser checks whether the host is allowed to load the remote's files. The remote must send an `Access-Control-Allow-Origin` header for its entry file and chunks, or the browser blocks the request. Scripts loaded with a plain script tag are not checked this way, but the runtime fetches files and needs the header.

## 45: What is publicPath and why does it matter for remotes?

`publicPath` is the base URL that the build uses to load its chunks. A remote that runs on another domain must know its full public address, or the chunks will load from the host's domain and fail. Setting `publicPath` to `auto` lets webpack work out the path from the script URL, and some teams set it to the full CDN address instead.

## 46: What does the remote's chunk loading look like in the browser network tab?

The browser first requests the remote entry file, then requests the chunk for the exposed module when the host imports it. Shared packages can also show up as separate requests. Each step is a normal HTTP request, so you can check its status, size and timing in the network panel.

## 47: What is the difference between a remote module and a remote app?

A remote module is one exposed file, such as a button or a helper function. A remote app is the full deployed unit that owns the entry file and the set of exposed modules. A host can load one module from a remote app, several modules from it, or a whole page that the remote renders.

## 48: Does hot module reloading work across remotes?

Hot module reloading works within one app's dev server. When you change a remote file, its dev server can reload the change, and the host picks it up if the host is running with that remote. Changes across several dev servers can be harder to follow, so many teams restart the host after changing a shared package or the shape of an exposed module.

## 49: What is the difference between a lazy loaded route and a federated remote?

A lazy loaded route is code split inside one app and built with it, so the same team owns and deploys the code. A federated remote is code from another app, built and deployed separately, and loaded from its own URL at runtime. You can use both at the same time, for example by lazy loading a route that renders a remote component.

## 50: What does it mean that Module Federation shares code at runtime instead of build time?

It means the host does not contain the remote's code in its build output. The host stores only the remote's URL and the names of the modules it needs. When the page runs, the host fetches the remote's files and runs them. Changes in the remote reach users without a new build of the host, but the host must still work with the remote's current shape.

# Moderate Questions (51-100)

## 51: How do you set up a basic host and remote with webpack 5?

Create two apps, each with its own webpack config. The remote declares its name and exposes a module, and the host declares the remote in its `remotes` option. Both apps share React through the `shared` option so only one copy loads. Start the remote first, then the host, and the host can import the remote module with a dynamic import.

```js
// host/webpack.config.js
const { ModuleFederationPlugin } = require("webpack").container;

module.exports = {
  mode: "development",
  devServer: { port: 3000 },
  plugins: [
    new ModuleFederationPlugin({
      name: "host",
      remotes: {
        catalog: "catalog@http://localhost:3001/remoteEntry.js",
      },
      shared: {
        react: { singleton: true, requiredVersion: "^18.2.0" },
        "react-dom": { singleton: true, requiredVersion: "^18.2.0" },
      },
    }),
  ],
};
```

## 52: How do you set up a remote with Rspack?

Rspack supports the same plugin shape as webpack, so the config is close to the webpack version. Import the plugin from the enhanced Rspack entry point and place it in the `plugins` array of `rspack.config.js`. The `name`, `exposes` and `shared` options work the same way, which makes moving from webpack to Rspack a small change in most projects.

```js
// catalog/rspack.config.js
const {
  ModuleFederationPlugin,
} = require("@module-federation/enhanced/rspack");

module.exports = {
  entry: "./src/index.js",
  plugins: [
    new ModuleFederationPlugin({
      name: "catalog",
      filename: "remoteEntry.js",
      exposes: { "./ProductList": "./src/ProductList.jsx" },
      shared: { react: { singleton: true }, "react-dom": { singleton: true } },
    }),
  ],
};
```

## 53: How do you set up Module Federation with Vite?

Install `@module-federation/vite` and add the `federation` plugin to `vite.config.js`. Give the plugin a name, the exposed modules and the remotes it uses. Build the remote with `vite build`, because the remote entry file must exist in the build output before the host can load it. Development servers also work, but production builds are more reliable for remotes.

## 54: How do you write a TypeScript declaration for a remote module?

TypeScript does not know the types of a module that comes from a remote URL. A simple fix is a declaration file that tells the compiler the module exists and what type it has. This works, but the declaration can drift from the real code, so many teams use generated types instead.

```ts
// src/remotes.d.ts
declare module "catalog/ProductList" {
  import type { ComponentType } from "react";

  const ProductList: ComponentType<{ category: string }>;
  export default ProductList;
}
```

## 55: How does the dts option generate types for remotes?

When the `dts` option is on in the enhanced plugin, the build emits a types package for each remote next to its entry file. The host downloads the types package with its remote and uses it during type checks. This keeps the types in step with the exposed modules, so a change to a remote's props shows up as a type error in the host.

## 56: How do you use createInstance from @module-federation/enhanced/runtime?

`createInstance` makes a new Module Federation runtime instance in the browser. You give it the app's name, its remotes, its shared packages and any plugins. Use the returned instance to load remotes with `loadRemote`. Use it when your app loads remotes without a build-time `remotes` option, or when you want full control over the runtime.

```js
import { createInstance } from "@module-federation/enhanced/runtime";

export const mf = createInstance({
  name: "shell",
  remotes: [
    { name: "catalog", entry: "https://catalog.example.com/remoteEntry.js" },
  ],
  shared: {
    react: {
      version: "18.2.0",
      lib: () => React,
      shareConfig: { singleton: true, requiredVersion: "^18.2.0" },
    },
  },
});
```

## 57: How does loadRemote work in the runtime package?

`loadRemote` takes a path such as `catalog/ProductList`, finds the remote named `catalog`, loads its entry file if needed, and returns the exposed module. You can call it on an instance, as in `mf.loadRemote('catalog/ProductList')`, or import the function directly from the runtime package. The result is a promise, so you handle load errors with `try` and `catch` or a `.catch()` call.

```js
const ProductList = await mf.loadRemote("catalog/ProductList");
```

## 58: How do you pass remotes at runtime with registerRemotes?

Call `registerRemotes` on the instance and pass an array of remote objects, each with a `name` and an `entry` URL. This is how a host adds remotes that come from a config service or a feature flag. Registering the same name twice needs care, because the runtime can warn or refuse to replace the earlier entry.

```js
const config = await fetch("/api/remotes").then((res) => res.json());
mf.registerRemotes(config.remotes);
```

## 59: What does registerShared do?

`registerShared` adds shared package definitions to a runtime instance after it was created. It is the runtime counterpart of the `shared` option in the build. Use it when the list of shared packages is known only at run time, which is rare, because most apps set `shared` in the build config.

## 60: How do you register runtime plugins?

You can pass a `plugins` array when you call `createInstance`, or call `registerPlugins` on an instance later. Each plugin is an object that can define hook functions. The runtime calls the hooks in order, so the order of the array matters if two plugins change the same value.

```js
const mf = createInstance({
  name: "shell",
  remotes: [],
  plugins: [loggingPlugin()],
});

mf.registerPlugins([authPlugin()]);
```

## 61: What do runtime plugin hooks look like?

A hook is a function on the plugin object, named after a step in the runtime. Two common hooks are `beforeRequest`, which runs before the runtime fetches a remote, and `errorLoadRemote`, which runs when a remote fails to load. Each hook receives an object with the current values and returns the object, possibly changed, so the runtime can continue.

```js
const loggingPlugin = () => ({
  name: "logging-plugin",
  beforeRequest(args) {
    console.info("[mf] loading remote", args.id);
    return args;
  },
  errorLoadRemote(args) {
    console.error("[mf] failed to load remote", args.id);
    return args;
  },
});
```

## 62: How do you handle a failed remote load with a fallback?

Wrap the load in a `try` and `catch` block, or use a runtime plugin hook for failed loads. In the catch, render a fallback component such as a message or a link to a simpler page. Log the error with the remote's name so you can track failures in production.

```js
async function loadCatalog() {
  try {
    return await mf.loadRemote("catalog/ProductList");
  } catch (error) {
    console.error("catalog remote failed", error);
    return FallbackProductList;
  }
}
```

## 63: How do you render a remote component with error handling in any framework?

Load the remote module first, then render it inside an error boundary provided by the framework, or inside a small wrapper that catches load errors and shows a fallback. In React this is an error boundary plus Suspense. In Vue or Svelte it is a wrapper component that handles the load promise. The principle is the same: the host should not crash when a remote fails.

## 64: How do you version remotes so hosts do not break?

Treat the exposed modules and their props as a public API. Add new props as optional, keep old names working for a while, and announce removals before they happen. Use semantic versioning for the remote's public surface, and keep a list of the hosts that use each remote so you know who a change will affect.

## 65: How does version negotiation pick a shared module version?

When the host and a remote both provide the same shared package, the runtime compares their versions with the `requiredVersion` ranges. If a provided version fits every range that needs it, the runtime uses the highest matching version. If no provided version fits, the app uses its own bundled fallback or warns, depending on the options. Version negotiation happens in the browser when the first app needs the package.

## 66: What is the shareStrategy option?

`shareStrategy` controls how the runtime picks a shared package when several apps provide one. With `version-first`, the runtime compares versions before loading a copy, so it can choose the best version among all available providers. With `loaded-first`, the runtime reuses the copy that is already loaded when it fits, which avoids an extra download but may pick an older version.

## 67: What is the difference between singleton and strictVersion failure?

`singleton` says only one copy of a package may load, so the runtime tries to use a single version for every app. `strictVersion` decides what happens when the loaded version does not match `requiredVersion`. Without strict mode, the app runs with a console warning. With strict mode, the mismatch throws an error, which stops the app from running with a version it was not built for.

## 68: How do you share a design system library across remotes?

Put the design system in its own package and list it in `shared` with `singleton: true` in every app that uses it. Pin a major version range, and publish changes with a clear version policy so that remotes can upgrade together. Also expose the components as a remote if a team needs them loaded at runtime rather than in the build.

## 69: How do you share a state library across micro-frontends safely?

Share the state library as a single instance with `singleton: true`, so every app talks to the same store. Keep the state shape small and documented, and avoid letting each remote write to unrelated parts of the store. A common approach is a small shared event or store API with clear ownership of each slice.

## 70: How do you share a non-component module like a utility function?

Expose the module from the remote the same way you expose a component, for example `'./formatPrice': './src/formatPrice.js'`. The host imports it with `await import('pricing/formatPrice')`. Because a utility has no visual part, it is a good test of the contract, since a change in its output can break the host.

## 71: How do you handle two remotes that use different React versions?

Pick one React version for the whole page, which is the most reliable choice, and use `singleton: true` so every app uses that copy. If a remote must stay on an older version for a time, you can keep it in its own share scope, but hooks and context may not work across the two copies. Plan an upgrade path so that the old version is removed as soon as possible.

## 72: How do you deploy remotes independently?

Each remote has its own repository or build pipeline and deploys its entry file, chunks and assets to its own location, such as a CDN path. The host does not change when a remote deploys, because it loads the remote's URL at runtime. Keep the remote entry file name stable and make the old and new files available until traffic has moved.

## 73: How do you use a manifest for remote discovery?

Publish a manifest for each remote and let the host read the manifest URL to find the remote's entry, exposed modules and shared packages. The host can then choose remotes by name without knowing the file paths in advance. A registry service can list the manifests of all remotes, so a shell app can find new remotes without a code change.

## 74: What does the mf-manifest.json file contain?

It holds metadata about the remote, such as its name, the public path of its entry file, the list of exposed modules with their files, and the shared packages it uses with their versions. Tools and runtimes read it to find out what the remote provides. The file is generated during the build when the enhanced plugin's `manifest` option is on.

## 75: How do you set up caching headers for remoteEntry.js?

The remote entry file should not be cached for long, because it can change on each deploy and it points to the current chunks. Serve it with a short cache lifetime or `no-cache` and a revalidation rule. Chunks with content hashes in their file names can be cached for a long time, since a new deploy creates new file names.

## 76: How do you handle environment-specific remote URLs?

Keep one remote URL per environment in a config file or environment variable, and read it when the host builds. For dev, staging and production, point the host at different entry files. This is simple and safe, but a change in URL needs a new build of the host, so for frequent changes, use a runtime config instead.

## 77: How do you load a remote URL from a config service at runtime?

On app start, fetch a JSON config that lists the remote names and URLs. Call `registerRemotes` with that list before loading any remote. Cache the config for a short time, and keep a default list in the bundle so the app still works if the config service is down.

```js
async function bootstrapRemotes(mf) {
  let remotes = DEFAULT_REMOTES;
  try {
    remotes = await fetch("/config/remotes.json").then((res) => res.json());
  } catch {
    // use the built-in defaults
  }
  mf.registerRemotes(remotes);
}
```

## 78: How do you handle CSS in remotes?

Each remote ships its own CSS, which the host must load with the component. Use CSS Modules, a CSS-in-JS library or a naming prefix so that class names from one remote do not clash with another. Global styles such as resets should live in the shell app, and each remote should avoid changing global elements like body.

## 79: How do you isolate CSS between remotes?

Use scoped class names, such as CSS Modules hashes or a prefix per remote, and avoid global selectors in remote components. Shadow DOM isolates styles fully, but it complicates theming and events. Test the full page after a remote deploys, since a style leak can break a different team's page without a code change in that team's repo.

## 80: How do you share routing between a host and a remote?

The host owns the top-level router, and remotes render inside a path that the host gives them. The host passes the current location or a navigate function as a prop or through a shared context. Remotes should not create their own top-level router, or the browser history can get out of sync. Agree on the URL structure for each remote in advance.

## 81: How do you pass props and callbacks from host to remote?

Pass them as normal props to the remote component, the same way you would for any component. Keep the props simple and serializable when possible, because functions and complex objects make the contract harder to version. Document each prop in the remote's public API.

## 82: How do you communicate between remotes?

Use a small event contract, such as custom DOM events or a shared event bus object provided by the shell. Name events with the publisher's name and a version, and keep the payload small. Avoid direct imports between remotes, because that creates a hidden dependency that blocks independent deploys.

```js
window.dispatchEvent(
  new CustomEvent("cart:item-added", { detail: { sku: "A-100", qty: 1 } }),
);
```

## 83: How do you share global state across remotes?

Put the shared state in a store that the shell provides as a singleton, or use a shared package with `singleton: true`. Limit what each remote can change, and document which fields are shared. Global state is easy to misuse, so keep it small and only for data that many apps really need, such as the current user.

## 84: How do you run the host and remotes together in local development?

Start each app's dev server on its own port, then point the host at those ports through the local config. A script or task runner can start all the apps at once. Keep the ports in a shared config file so that every developer uses the same values, and document which apps must run for a given feature.

## 85: How do you test a remote in isolation?

Run the remote on its own with a small harness page that renders each exposed module with sample props. This lets you test a component without the host. Unit tests and visual tests can run against the remote's own code, so a failure in the host does not hide a bug in the remote.

## 86: How do you write an integration test that loads a remote?

Start the remote's built output or dev server, then run the host with a browser test tool such as Playwright. The test opens a page in the host, waits for the remote content to appear, and checks the result. Use a test for each important remote, and run it in CI after both apps build, so breaking changes show up before deploy.

## 87: How do you mock remotes in unit tests?

Replace the remote import with a stub in your test runner's module mock system, or wrap the load call so tests can pass a fake module. The stub should return the same shape as the real module, so the component under test gets the props and exports it expects. Keep the stubs close to the real contract, or the tests will pass while the real code fails.

## 88: How do you test the shared module configuration?

Write a test that reads the host's and each remote's `shared` settings and checks that they agree on the important packages. A small script in CI can compare the singleton flags and version ranges across all apps. This catches a missing `singleton: true` before users see two copies of React.

## 89: How do you monitor remote load failures in production?

Send an event to your monitoring tool when a remote fails to load, with the remote name, the URL and the error. A runtime plugin is a good place for this, because it sees every load. Track failure rates per remote, and set alerts so a broken remote shows up quickly without waiting for user reports.

## 90: How do you reduce the cost of many remote chunks?

Combine shared packages into one vendor chunk, avoid loading remotes that the current page does not need, and keep the list of exposed modules small. Also check for duplicate copies of large packages across remotes, since each copy adds to the download. A bundle analyzer shows which modules take the most space.

## 91: How do you preload a remote before the user navigates?

Load the remote entry file or the module early, for example when the user hovers a link or after the first page is ready. The runtime caches loaded remotes, so the later import finishes quickly. Preloading costs bandwidth, so limit it to pages the user is likely to visit next.

## 92: What is the difference between eager and async shared loading?

Eager shared modules are bundled into the first chunk of the app, so they are ready at once but make that chunk bigger. Async shared modules are loaded on demand, so the first chunk is smaller, but the app must wait for the fetch before it can use them. Most apps use async loading and reserve eager loading for small modules needed at startup.

## 93: How does Module Federation interact with code splitting?

Each exposed module becomes its own chunk, and the runtime loads it when the host imports it. Shared packages are split out too, so they can be cached on their own. This is similar to a dynamic import in a single app, but the chunk belongs to another app and is fetched through the remote's entry file.

## 94: What is the difference between exposing a component and exposing a whole app?

Exposing a component gives the host one module with a clear input and output. Exposing a whole app means the remote renders its own routes and state inside a container the host provides. Components are easier to version and test. Whole-app exposure gives the owning team more control, but it is harder to keep the host and remote in step.

## 95: How do you expose a store or service object instead of a component?

Expose a module that exports the object or a factory function, such as `'./cartStore': './src/cartStore.js'`. The host imports it and uses the same object. Keep the public surface small and stable, and avoid exposing internal state that the owning team may need to change later.

## 96: What causes "Shared module is not available" errors?

This error usually means the app tried to use a shared package before the shared scope was ready. A common cause is an entry file that uses React before the bootstrap step has run. Another cause is `import: false` with no app providing the package. Check the order of imports and make sure a provider is loaded before any consumer.

## 97: What causes remote not found or container initialization errors?

The most common causes are a wrong remote URL, a file name that does not match the `filename` option, a missing CORS header, a remote that was not deployed, or a name in the host that does not match the remote's `name`. Open the network tab and check whether the entry file loads and returns JavaScript. Then compare the name in both configs.

## 98: How do you find out which version of a shared module runs in the browser?

Log the instance's shared module information from the runtime, or check the shared scope object in the browser console. Some teams add a debug runtime plugin that prints the chosen version for each package. Comparing these logs across environments shows whether the production build picks the version you expected.

## 99: How does Module Federation affect the bundle size of the host?

The host bundle gets smaller because it no longer includes the remote's code. It may get a little bigger for the runtime, the remote list and the shared package setup. The total download can grow if each remote ships its own copy of a shared package, so check the shared config to avoid this.

## 100: When would you choose Module Federation over an iframe or Web Components?

Choose Module Federation when teams need to share a single page, share packages and styles, and keep the user experience smooth with one React or Vue app model. Iframes give strong isolation but make layout, routing and events harder. Web Components isolate elements well, but sharing state and framework code takes more work. Module Federation fits best when the apps share a framework and need tight integration.

# Advanced Questions (101-150)

## 101: How does the runtime resolve a remote entry file?

The runtime reads the remote's URL from its registration, fetches the entry file as a script, and runs it. The script registers a container on the page under the remote's name. The runtime then calls the container's `init` with the share scope and `get` with the module path. Each remote is loaded once, and later calls reuse the cached container.

## 102: What do container init and get do internally?

`init(shareScope)` gives the remote the shared scope object so it can register the packages it provides and read the ones other apps provide. It runs once per container. `get(modulePath)` returns a promise for a factory function, which the runtime calls to produce the exposed module. The split lets the runtime negotiate shared versions before any exposed code runs.

## 103: How does share scope negotiation pick a version when several providers exist?

Each app registers the versions of a shared package that it bundles, with their `requiredVersion` ranges. When an app asks for the package, the runtime collects all registered versions and checks which ones satisfy every consumer's range. It prefers the highest version that fits, which may be a newer copy than the one the host would have chosen on its own. The result is cached so later requests reuse the same copy.

## 104: How does semver range matching work with requiredVersion?

The runtime treats `requiredVersion` as a semver range, so `^18.2.0` accepts 18.2.0 and any later 18.x release, but not 19.0.0. A provided version is accepted if it falls inside the range. Pre-release versions are usually excluded unless the range asks for them. The range should be wide enough to allow compatible upgrades and narrow enough to block breaking ones.

## 105: What happens when a shared module has no compatible version?

The runtime looks for a fallback. If the app bundled its own copy, it can use that copy and warn, or throw an error if strict mode is on. If the app has no fallback because of `import: false`, the import fails. The safest design keeps a fallback bundled and makes sure version ranges are compatible across apps during CI.

## 106: How are shared module instances deduplicated across remotes?

The shared scope keeps one entry per package and version. When two apps ask for the same package with a compatible range, the runtime gives both the same copy. This is what makes hooks and context work across apps. A copy is not shared when its version falls outside the range, so the second app gets its own instance, and cross-app context stops working for that package.

## 107: How does the runtime handle multiple versions of the same package in one page?

With the default settings, the runtime keeps one version for each singleton package and may keep more versions for non-singleton packages. Each app that needs a different version gets its own copy, and the page loads both. This works for libraries that do not hold global state, but it can break libraries that expect one instance, such as React.

## 108: What is the difference between the share scope and the global scope?

The share scope is the Module Federation registry for shared packages and their versions. The global scope is the browser's `window` object, which every script can read. Module Federation stores containers in a global variable named after the remote, but shared packages live in the share scope object. Mixing the two, for example by writing a shared package to `window` by hand, can cause version bugs.

## 109: How does manifest-based remote discovery work internally?

The host or a registry fetches the manifest JSON for a remote. The manifest gives the runtime the entry file URL, the exposed modules and their chunk files, and the shared packages with their versions. The runtime can then decide what to load and what to warn about before running any remote code. This removes the need to know the file names in the host config.

## 110: How does the runtime cache loaded remotes?

Once a remote's entry file has loaded and its container is initialized, the runtime keeps the container in memory and reuses it for later requests. Module factories are also cached, so importing the same exposed module twice returns the same result. A failed load is usually not cached, so a later call can retry the fetch.

## 111: How do you design a versioned contract between host and remote?

Write the contract as a typed interface that lists each exposed module, its props, its events and its supported versions. Publish the types with the remote, and have the host check them in CI. Use additive changes for minor versions and a new module path or major version for breaking changes, so old hosts keep working during the migration.

## 112: How do you roll back a bad remote deploy?

Keep the previous remote build's files available, and point the entry URL back to them. If the remote's entry file name is fixed, rollback means restoring the old `remoteEntry.js` and its chunks. Hashed chunk names make this safe, because old chunks stay in place. Check that the old build still works with the current host and shared packages.

## 113: How do you handle a breaking change in an exposed API?

Add the new API next to the old one and mark the old one as deprecated. Let hosts move to the new API on their own schedule, and track which hosts still use the old one. Remove the old API only after every host has moved, and make the removal part of a planned release.

## 114: How do you run a canary release of a remote?

Publish the new build to a separate URL and route a small share of hosts or users to it, using a config service or a feature flag. Watch error rates and performance for the canary, and move all traffic to the new build when it looks healthy. Roll back by pointing the config back to the stable URL.

## 115: How do you do a blue-green deployment with remote URLs?

Run two copies of the remote, blue and green, each with its own entry URL. Switch the URL that the host reads, through a config or an alias, once the new copy is ready. This works well because the host does not change, but the switch must be atomic and the old copy must stay up for a rollback.

## 116: How do you keep the build graph in CI for many remotes?

Use a monorepo tool or a build cache so that each change only rebuilds the apps it affects. Each remote builds and publishes its entry file, and a final job builds the host with the latest remote URLs. Run contract tests after all the apps build, since a change in one remote can break the host's integration.

## 117: How do you choose between a monorepo and separate repositories for remotes?

A monorepo makes shared packages, versions and tests easier to keep in step, and it can use one CI pipeline with caching. Separate repositories give each team full control and clear ownership, but they make shared configuration and contract tests harder. Pick the option that matches the team structure, and make sure each remote can still build and deploy on its own.

## 118: How does Module Federation work with server-side rendering?

Server rendering needs the server to load remote modules too, so the runtime must work in Node.js, not only in the browser. The server fetches the remote's code, renders it to HTML, and sends the page to the browser. The browser then loads the same remote code and attaches to the HTML, which is called hydration. Both sides must use the same versions of the shared packages.

## 119: What are the challenges of SSR with Module Federation?

The server and browser can load different versions of a remote, which leads to hydration mismatches. The server must handle remote load failures without stopping the response. Remote code can also rely on browser APIs that do not exist in Node.js. Teams often solve these by rendering only the shell on the server and loading remotes in the browser.

## 120: How does the Node runtime differ from the browser runtime?

The browser runtime fetches remote files with a script tag or fetch and attaches containers to the page. The Node runtime loads remote code by importing the files through the Node module system, and it does not have a global `window` object. Some plugins and features differ between the two, so test both paths in CI.

## 121: How do you handle hydration mismatch when a remote renders on the server?

Make sure the server and the browser load the same remote version, which the manifest or a pinned config can ensure. Render the same markup in both places, and move browser-only values into an effect that runs after hydration. If a remote fails on the server, render a fallback with the same markup in both environments so the page still matches.

## 122: How do you write a runtime plugin that logs every remote request?

Create a plugin object with a `beforeRequest` hook that logs the remote name and the module path, then returns the args object unchanged. Register it with `createInstance` or `registerPlugins`. Keep the logging light, because it runs for every load, and remove sensitive values from the logs.

## 123: How do you write a runtime plugin that rewrites remote URLs?

Use the `beforeRequest` hook to change the entry URL in the args object before the runtime fetches it. This is useful for routing a remote to a preview URL in a test environment. Make sure the hook only rewrites URLs for the environments that need it, and return the args object so the runtime continues.

```js
// Sketch only: check the args your runtime version passes to beforeRequest
// before you change the remote info it contains.
const previewPlugin = () => ({
  name: "preview-url-plugin",
  beforeRequest(args) {
    const usePreview = new URLSearchParams(window.location.search).has(
      "preview",
    );
    if (usePreview && args.id === "catalog") {
      // point the lookup at the preview entry here, then return args
    }
    return args;
  },
});
```

## 124: How do you use the beforeRequest hook to add auth headers?

Module Federation fetches entry files with its own request logic, so a plugin cannot add headers to every script request in a simple way. Instead, put the auth check on the server or the CDN that serves the files, for example with signed URLs. Use a runtime plugin to add a query token or a signed path when the remote is private, and keep secrets out of the browser.

## 125: What is the loadShare hook and when do you use it?

The `loadShare` hook runs when the runtime loads a shared package. You can use it to log which version is used, to swap in a fallback, or to measure load time. Like other hooks, it receives the args object and must return it, so the runtime can keep going. Use it for diagnosis and careful policy, not for routine logic.

## 126: How do you build a custom fallback strategy for a shared module?

Use a runtime plugin that watches the shared load step and substitutes a known-good copy when the chosen version fails a check. The fallback copy can be the version bundled with the host. Keep the strategy simple and test it in staging, since a silent swap can hide version problems that would otherwise show up in logs.

## 127: How do you implement a remote feature flag?

Let the host read the flag from a config service and decide whether to load the remote or a fallback. Keep the flag at the host, not inside the remote, so that the decision is made in one place. Remove the flag after the rollout, and keep the old path in the host for as long as the flag exists.

## 128: How does Module Federation fit with a shell app and routing?

The shell app owns the top-level routes and the layout, such as the header and navigation. Each route maps to a remote that renders the page, and the shell loads the remote when the user visits that route. Route ownership should be written down, so each team knows which URLs it controls.

## 129: What are the security risks of loading remote code at runtime?

A remote runs with the same permissions as the host page, so a compromised remote can read cookies, storage and page data. Only load remotes from trusted, controlled domains, and use HTTPS. Review who can deploy each remote, since a deploy is effectively a code change to the host.

## 130: How do you restrict which remotes a host can load?

Keep an allow list of remote names and origins in the host, and check each registration against it. Reject remotes from unknown domains, and log attempts to load other URLs. A runtime plugin can enforce this check in one place for all remote loads.

## 131: How do you use Subresource Integrity with remotes?

Subresource Integrity needs a known hash for each file, but remote entry files and chunks change on each deploy. For most remotes, it is not practical to pin hashes in the host. A better approach is to lock the remote to a version through a manifest, use signed content from a trusted CDN, and review each deploy.

## 132: How do you handle the content security policy for remotes?

The host's CSP must allow scripts from each remote's origin in `script-src`, and the remote's CSP must allow the host to fetch from it. If the remote loads CSS or images from other places, add those origins too. Use nonces or hashes for inline scripts that the runtime needs, and test the CSP in report-only mode before enforcing it.

## 133: What is the performance cost of the remote entry request waterfall?

The runtime fetches the entry file, then the container's chunks, then shared packages, and each step waits for the one before it. On slow networks this makes the first render late. Reduce the waterfall with preloading, by putting the entry URL in the HTML as a `link` with `rel="preload"` or `rel="modulepreload"` when the URL is known, and by keeping the number of remotes on the first screen small.

## 134: How do you measure the cost of each remote in production?

Use the performance API to record the time from the start of each remote load to its end, and tag the measurement with the remote name. Send these values to your analytics tool, and compare the medians and the 95th percentile for each remote. This shows which remote slows the page down, so teams can fix their own part.

## 135: How do you handle shared dependency upgrades across many teams?

Choose a date for the upgrade, publish the new version as a shared package, and ask each team to update its `requiredVersion` and its build. Keep the old version working for a time, so teams can move at their own pace. Track which remotes still use the old version, and use the shared config tests to block a release that would break the mix.

## 136: How do you enforce a shared dependency version policy in CI?

Write a script that reads the shared config from every app and fails the build when a singleton package uses a range outside the agreed policy. Run it in each pull request and in the host's build. A policy file that lists the allowed versions makes the rule easy to change and review.

## 137: How do you handle a remote that changes its exposes name?

Keep the old exposed name in the remote for a deprecation period, and point it to the same module as the new name. Tell the host teams to move to the new name and track the migration. Remove the old name only after the last host has moved, and record the change in the remote's changelog.

## 138: How do you handle type drift between host and remote?

Generate the types from the remote build and publish them with the remote, so the host always compiles against the current version. Run a type check in the host's CI against the latest remote types, and also run it when the remote changes. If you must use manual declarations, add a test that compares them with the exposed module's types.

## 139: How does Module Federation compare with import maps and native ES modules?

Import maps map module names to URLs, and native ES modules load those files in the browser without a bundler. This approach is simple and standard, and it works well for libraries. Module Federation adds shared version negotiation, a container model and a build-time integration with the bundler, which import maps do not provide. Many teams use import maps for shared libraries and Module Federation for the apps.

## 140: How does Module Federation compare with single-spa?

single-spa is a runtime router for multiple framework apps, which mounts and unmounts apps at set URLs. Module Federation shares modules and code between apps built with a bundler. The two are often used together: single-spa handles the app lifecycle, and Module Federation loads the code. Choose single-spa when apps use different frameworks and need strict lifecycle control.

## 141: How does Module Federation compare with the build-time npm package approach?

With npm packages, a shared component is built into each consumer, so every change needs a new release and an update in every app. Module Federation loads the component at runtime, so one deploy reaches all hosts. The npm approach is simpler to type-check and test, while Module Federation is better for fast, independent releases.

## 142: How does Module Federation compare with iframes?

Iframes give full isolation of CSS, JavaScript and the browser context, but they make layout, routing, events and shared state harder. Module Federation runs the code in the same page, so integration is easier and faster, but a bad remote can affect the host. Choose iframes when strong isolation matters more than integration.

## 143: How does Module Federation compare with Web Components?

Web Components are a browser standard for custom elements, and they work across frameworks. They isolate styles and markup well. Module Federation shares code and dependencies, such as one React, which Web Components do not do on their own. Many teams wrap federated components as custom elements when they need framework-neutral output.

## 144: How does Module Federation compare with server-side composition?

Server-side composition builds the page on the server by fetching fragments from several services. This gives fast first paint and good SEO, but the client has less control and the fragments are not shared code. Module Federation runs in the browser and can share packages and state, but it needs more client work. Some teams combine both approaches.

## 145: How do you migrate from Module Federation 1 to Module Federation 2?

Start by switching the build to the enhanced plugin and checking that the existing `name`, `exposes`, `remotes` and `shared` options still work. Move to the runtime API for loading remotes if you need it, and add a manifest if other tools read it. Test each remote and host pair in staging, since shared version behavior can differ slightly between the two versions.

## 146: How do you migrate from a webpack-only setup to Rspack?

Install the Rspack packages, replace the webpack config with an Rspack config, and switch the Module Federation import to the Rspack entry point. Check loaders and plugins, since some webpack-specific ones need replacements. Run the full test suite and compare the bundle output before moving production traffic.

## 147: How do you design a fallback UI and an error budget for remote outages?

Define the content a user should still see when a remote fails, such as a summary, a cached view or a message with a link. Track the error rate for each remote and set a budget, so a team knows how much failure is acceptable each month. When a remote goes over budget, the shell can switch to the fallback for that part of the page until the team fixes the problem.

## 148: Scenario: a checkout remote loads a newer React than the host. What do you do?

First check whether the two apps can use the same React version, because that is the most reliable fix. If the host can upgrade, update its React and its `requiredVersion` to match the newer one. If the host cannot upgrade yet, check that the remote still works with the host's copy and that strict mode is off, then plan the upgrade and remove the old version as soon as possible.

## 149: Scenario: a host page is slow because it waits for five remotes. How do you fix it?

Find which remotes block the first render, using the timing data for each remote. Load the non-critical remotes after the first paint, and show placeholders while they load. Preload the remotes the user is likely to need next, reduce the number of chunks per remote, and check that shared packages are not duplicated.

## 150: Scenario: design a micro-frontend platform for 30 teams using Module Federation. What do you decide?

Start with the contracts. Each team owns one or more remotes, publishes typed exposed modules, and follows one shared config policy for React and the design system. A shell app owns routing, layout and a remote registry read from a config service. CI runs contract tests, shared version checks and integration tests on every change, while each remote deploys on its own pipeline with a rollback path. Track load failures and timings per remote, and review the platform rules each quarter so that the shared parts stay small.
