# Front-End Architecture and Folder Structure Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about how to organize front-end code: 50 easy, 50 moderate and 50 advanced. The examples use JavaScript and TypeScript with ES modules, and they use React-style components where a framework is needed. The ideas apply to Angular, Vue, Svelte and other frameworks too.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is front-end architecture?](#1-what-is-front-end-architecture)
- [2: Why does folder structure matter in a front-end project?](#2-why-does-folder-structure-matter-in-a-front-end-project)
- [3: What is a layer-based (type-based) folder structure?](#3-what-is-a-layer-based-type-based-folder-structure)
- [4: What does a typical layer-based folder structure look like?](#4-what-does-a-typical-layer-based-folder-structure-look-like)
- [5: What is a feature-based (domain-based) folder structure?](#5-what-is-a-feature-based-domain-based-folder-structure)
- [6: What are the main advantages of a layer-based structure?](#6-what-are-the-main-advantages-of-a-layer-based-structure)
- [7: What are the main problems with a layer-based structure as an app grows?](#7-what-are-the-main-problems-with-a-layer-based-structure-as-an-app-grows)
- [8: What is the main benefit of a feature-based structure?](#8-what-is-the-main-benefit-of-a-feature-based-structure)
- [9: What is a "shared" folder and what should go into it?](#9-what-is-a-shared-folder-and-what-should-go-into-it)
- [10: What is the difference between a page and a component?](#10-what-is-the-difference-between-a-page-and-a-component)
- [11: What is separation of concerns in front-end code?](#11-what-is-separation-of-concerns-in-front-end-code)
- [12: What is a JavaScript module and why split code into modules?](#12-what-is-a-javascript-module-and-why-split-code-into-modules)
- [13: What is a barrel file?](#13-what-is-a-barrel-file)
- [14: Why do most front-end projects keep app code inside a src folder?](#14-why-do-most-front-end-projects-keep-app-code-inside-a-src-folder)
- [15: What is the public folder used for in a Vite project?](#15-what-is-the-public-folder-used-for-in-a-vite-project)
- [16: What is colocation?](#16-what-is-colocation)
- [17: What is the role of a utils folder, and why can it become a problem?](#17-what-is-the-role-of-a-utils-folder-and-why-can-it-become-a-problem)
- [18: What is the difference between a components folder and a pages folder?](#18-what-is-the-difference-between-a-components-folder-and-a-pages-folder)
- [19: What goes into a hooks folder in a React project?](#19-what-goes-into-a-hooks-folder-in-a-react-project)
- [20: What is a services folder usually used for?](#20-what-is-a-services-folder-usually-used-for)
- [21: What is a types folder for in a TypeScript project?](#21-what-is-a-types-folder-for-in-a-typescript-project)
- [22: Where should test files go?](#22-where-should-test-files-go)
- [23: What naming conventions are common for files and folders?](#23-what-naming-conventions-are-common-for-files-and-folders)
- [24: What is the difference between relative and absolute imports?](#24-what-is-the-difference-between-relative-and-absolute-imports)
- [25: How do you set up a path alias like @/ in a Vite and TypeScript project?](#25-how-do-you-set-up-a-path-alias-like--in-a-vite-and-typescript-project)
- [26: What is the assets folder for?](#26-what-is-the-assets-folder-for)
- [27: What usually goes into a config folder?](#27-what-usually-goes-into-a-config-folder)
- [28: What is the difference between a lib folder and a utils folder?](#28-what-is-the-difference-between-a-lib-folder-and-a-utils-folder)
- [29: What is an entry point in a front-end app?](#29-what-is-an-entry-point-in-a-front-end-app)
- [30: What does a typical single-page app folder look like around its entry file?](#30-what-does-a-typical-single-page-app-folder-look-like-around-its-entry-file)
- [31: What does App.tsx usually do in a React app?](#31-what-does-apptsx-usually-do-in-a-react-app)
- [32: Where do route components usually live?](#32-where-do-route-components-usually-live)
- [33: What is a store folder and what should go in it?](#33-what-is-a-store-folder-and-what-should-go-in-it)
- [34: What is a layout component?](#34-what-is-a-layout-component)
- [35: Where should constants go?](#35-where-should-constants-go)
- [36: What is a feature in the context of folder structure?](#36-what-is-a-feature-in-the-context-of-folder-structure)
- [37: What is the benefit of keeping styles, tests and components together?](#37-what-is-the-benefit-of-keeping-styles-tests-and-components-together)
- [38: What does the single responsibility principle mean for modules?](#38-what-does-the-single-responsibility-principle-mean-for-modules)
- [39: What is a dependency between modules?](#39-what-is-a-dependency-between-modules)
- [40: What is a circular dependency and why is it a problem?](#40-what-is-a-circular-dependency-and-why-is-it-a-problem)
- [41: How can you find circular dependencies in a project?](#41-how-can-you-find-circular-dependencies-in-a-project)
- [42: What is tree shaking, and how does folder structure affect it?](#42-what-is-tree-shaking-and-how-does-folder-structure-affect-it)
- [43: What is code splitting?](#43-what-is-code-splitting)
- [44: How do you lazy load a route component in React?](#44-how-do-you-lazy-load-a-route-component-in-react)
- [45: What is the public API of a module?](#45-what-is-the-public-api-of-a-module)
- [46: What is a monorepo?](#46-what-is-a-monorepo)
- [47: What is the difference between a monorepo and a multi-repo setup?](#47-what-is-the-difference-between-a-monorepo-and-a-multi-repo-setup)
- [48: What is a workspace in npm, pnpm or Yarn?](#48-what-is-a-workspace-in-npm-pnpm-or-yarn)
- [49: Where does a design system fit in a folder structure?](#49-where-does-a-design-system-fit-in-a-folder-structure)
- [50: How would you organize basic UI primitives such as buttons and inputs?](#50-how-would-you-organize-basic-ui-primitives-such-as-buttons-and-inputs)

### Moderate Questions (51-100)

- [51: What is the main trade-off of using barrel files?](#51-what-is-the-main-trade-off-of-using-barrel-files)
- [52: Why can barrel files slow down a dev server?](#52-why-can-barrel-files-slow-down-a-dev-server)
- [53: How can barrel files cause circular dependencies?](#53-how-can-barrel-files-cause-circular-dependencies)
- [54: When should you not use a barrel file?](#54-when-should-you-not-use-a-barrel-file)
- [55: What is the rule for importing code from another feature?](#55-what-is-the-rule-for-importing-code-from-another-feature)
- [56: How do you enforce module boundaries with ESLint?](#56-how-do-you-enforce-module-boundaries-with-eslint)
- [57: What is dependency direction and why does it matter?](#57-what-is-dependency-direction-and-why-does-it-matter)
- [58: What is a layered architecture in a front-end app?](#58-what-is-a-layered-architecture-in-a-front-end-app)
- [59: What is Feature-Sliced Design?](#59-what-is-feature-sliced-design)
- [60: What are the layers in Feature-Sliced Design, and what is the import rule?](#60-what-are-the-layers-in-feature-sliced-design-and-what-is-the-import-rule)
- [61: What are slices and segments in Feature-Sliced Design?](#61-what-are-slices-and-segments-in-feature-sliced-design)
- [62: What is an entity in Feature-Sliced Design?](#62-what-is-an-entity-in-feature-sliced-design)
- [63: How does Feature-Sliced Design differ from a plain feature-based structure?](#63-how-does-feature-sliced-design-differ-from-a-plain-feature-based-structure)
- [64: What does the index.ts file inside a slice do?](#64-what-does-the-indexts-file-inside-a-slice-do)
- [65: How do you keep components from calling fetch directly?](#65-how-do-you-keep-components-from-calling-fetch-directly)
- [66: What is the adapter pattern for API responses?](#66-what-is-the-adapter-pattern-for-api-responses)
- [67: Where should TanStack Query hooks live in a feature-based app?](#67-where-should-tanstack-query-hooks-live-in-a-feature-based-app)
- [68: What is a query key factory, and why use one?](#68-what-is-a-query-key-factory-and-why-use-one)
- [69: Where should form logic and validation live?](#69-where-should-form-logic-and-validation-live)
- [70: How do you organize route definitions in a larger app?](#70-how-do-you-organize-route-definitions-in-a-larger-app)
- [71: What is the container and presentational component pattern, and is it still useful?](#71-what-is-the-container-and-presentational-component-pattern-and-is-it-still-useful)
- [72: How does folder structure help with prop drilling?](#72-how-does-folder-structure-help-with-prop-drilling)
- [73: How do you structure context providers?](#73-how-do-you-structure-context-providers)
- [74: How do you organize design tokens and theme values?](#74-how-do-you-organize-design-tokens-and-theme-values)
- [75: How should CSS be organized in a component-based project?](#75-how-should-css-be-organized-in-a-component-based-project)
- [76: How do you organize tests by type?](#76-how-do-you-organize-tests-by-type)
- [77: What belongs in a test utils folder?](#77-what-belongs-in-a-test-utils-folder)
- [78: Where should mock API handlers live?](#78-where-should-mock-api-handlers-live)
- [79: How do you organize Storybook stories?](#79-how-do-you-organize-storybook-stories)
- [80: How do you organize translation files in an app with i18n?](#80-how-do-you-organize-translation-files-in-an-app-with-i18n)
- [81: How do you organize feature flags?](#81-how-do-you-organize-feature-flags)
- [82: How do you organize environment variables in a Vite app?](#82-how-do-you-organize-environment-variables-in-a-vite-app)
- [83: How do monorepos share a TypeScript config?](#83-how-do-monorepos-share-a-typescript-config)
- [84: What does pnpm --filter do in a monorepo?](#84-what-does-pnpm---filter-do-in-a-monorepo)
- [85: What is the workspace protocol?](#85-what-is-the-workspace-protocol)
- [86: How do you share a UI library in a monorepo without building it first?](#86-how-do-you-share-a-ui-library-in-a-monorepo-without-building-it-first)
- [87: How does the exports field protect a package?](#87-how-does-the-exports-field-protect-a-package)
- [88: What is the imports field in package.json, and when do you use it?](#88-what-is-the-imports-field-in-packagejson-and-when-do-you-use-it)
- [89: How do Nx tags and constraints help manage a monorepo?](#89-how-do-nx-tags-and-constraints-help-manage-a-monorepo)
- [90: What does the Turborepo cache do?](#90-what-does-the-turborepo-cache-do)
- [91: How do you decide whether a file belongs in shared or in a feature?](#91-how-do-you-decide-whether-a-file-belongs-in-shared-or-in-a-feature)
- [92: What is a shared folder that has become a dumping ground?](#92-what-is-a-shared-folder-that-has-become-a-dumping-ground)
- [93: What is CODEOWNERS, and how does it help with architecture?](#93-what-is-codeowners-and-how-does-it-help-with-architecture)
- [94: How do you handle error boundaries in a feature-based app?](#94-how-do-you-handle-error-boundaries-in-a-feature-based-app)
- [95: Where should loading and skeleton components go?](#95-where-should-loading-and-skeleton-components-go)
- [96: How do you structure nested routes in a React Router app?](#96-how-do-you-structure-nested-routes-in-a-react-router-app)
- [97: How do you refactor from a layer-based folder structure to a feature-based one?](#97-how-do-you-refactor-from-a-layer-based-folder-structure-to-a-feature-based-one)
- [98: How do you structure a Next.js App Router project?](#98-how-do-you-structure-a-nextjs-app-router-project)
- [99: How do you structure an Angular app with standalone components and lazy routes?](#99-how-do-you-structure-an-angular-app-with-standalone-components-and-lazy-routes)
- [100: How do you structure a Vue 3 project around composables?](#100-how-do-you-structure-a-vue-3-project-around-composables)

### Advanced Questions (101-150)

- [101: What is a modular monolith in a front-end context?](#101-what-is-a-modular-monolith-in-a-front-end-context)
- [102: How do you choose between one front-end app and micro-frontends?](#102-how-do-you-choose-between-one-front-end-app-and-micro-frontends)
- [103: What is Module Federation and what problem does it solve?](#103-what-is-module-federation-and-what-problem-does-it-solve)
- [104: What does the shared option do in Module Federation, and why set React as a singleton?](#104-what-does-the-shared-option-do-in-module-federation-and-why-set-react-as-a-singleton)
- [105: How do micro-frontends handle routing?](#105-how-do-micro-frontends-handle-routing)
- [106: How do you keep contracts stable between micro-frontends?](#106-how-do-you-keep-contracts-stable-between-micro-frontends)
- [107: What is hexagonal (ports and adapters) architecture, and how does it apply to a front end?](#107-what-is-hexagonal-ports-and-adapters-architecture-and-how-does-it-apply-to-a-front-end)
- [108: What belongs in the domain layer of a front-end app?](#108-what-belongs-in-the-domain-layer-of-a-front-end-app)
- [109: Why should framework imports stay out of domain code?](#109-why-should-framework-imports-stay-out-of-domain-code)
- [110: How does dependency inversion apply to an API client?](#110-how-does-dependency-inversion-apply-to-an-api-client)
- [111: How do you separate server state from client state at the architecture level?](#111-how-do-you-separate-server-state-from-client-state-at-the-architecture-level)
- [112: How does a normalized store affect the folder structure?](#112-how-does-a-normalized-store-affect-the-folder-structure)
- [113: How do React Server Components change folder design?](#113-how-do-react-server-components-change-folder-design)
- [114: How do you design folders around the 'use client' boundary?](#114-how-do-you-design-folders-around-the-use-client-boundary)
- [115: How do you stop server-only code from reaching the client bundle?](#115-how-do-you-stop-server-only-code-from-reaching-the-client-bundle)
- [116: How do you set performance budgets for a folder-structured app?](#116-how-do-you-set-performance-budgets-for-a-folder-structured-app)
- [117: How do you use a dependency graph to find architecture violations?](#117-how-do-you-use-a-dependency-graph-to-find-architecture-violations)
- [118: How do you write architecture rules as code?](#118-how-do-you-write-architecture-rules-as-code)
- [119: How do you version and release internal packages in a monorepo?](#119-how-do-you-version-and-release-internal-packages-in-a-monorepo)
- [120: How do you handle breaking changes in a shared component library?](#120-how-do-you-handle-breaking-changes-in-a-shared-component-library)
- [121: How would you design a plugin system for a front-end app?](#121-how-would-you-design-a-plugin-system-for-a-front-end-app)
- [122: How do you build a design token pipeline across platforms?](#122-how-do-you-build-a-design-token-pipeline-across-platforms)
- [123: How do you structure a multi-brand or white-label app?](#123-how-do-you-structure-a-multi-brand-or-white-label-app)
- [124: How do you organize heavy modules such as charts or code editors?](#124-how-do-you-organize-heavy-modules-such-as-charts-or-code-editors)
- [125: How do ESM and CommonJS packaging affect a library's structure?](#125-how-do-esm-and-commonjs-packaging-affect-a-librarys-structure)
- [126: How do you design a component library so it tree shakes well?](#126-how-do-you-design-a-component-library-so-it-tree-shakes-well)
- [127: Why do the types condition come first in the exports field?](#127-why-do-the-types-condition-come-first-in-the-exports-field)
- [128: How do you load a Web Worker from a module in a folder structure?](#128-how-do-you-load-a-web-worker-from-a-module-in-a-folder-structure)
- [129: How do you share code between a web app and a React Native app?](#129-how-do-you-share-code-between-a-web-app-and-a-react-native-app)
- [130: How do you avoid duplicate versions of the same package in a monorepo?](#130-how-do-you-avoid-duplicate-versions-of-the-same-package-in-a-monorepo)
- [131: How do you structure a dashboard made of many independent widgets?](#131-how-do-you-structure-a-dashboard-made-of-many-independent-widgets)
- [132: How do Suspense boundaries fit into the folder structure?](#132-how-do-suspense-boundaries-fit-into-the-folder-structure)
- [133: How does folder structure help prevent hydration bugs in server-rendered apps?](#133-how-does-folder-structure-help-prevent-hydration-bugs-in-server-rendered-apps)
- [134: How do you structure code for several rendering modes, such as SSR, SPA and static output?](#134-how-do-you-structure-code-for-several-rendering-modes-such-as-ssr-spa-and-static-output)
- [135: Where should authentication logic live in a front-end app?](#135-where-should-authentication-logic-live-in-a-front-end-app)
- [136: How do you organize permission checks in the UI?](#136-how-do-you-organize-permission-checks-in-the-ui)
- [137: How do you migrate a large JavaScript codebase to TypeScript one folder at a time?](#137-how-do-you-migrate-a-large-javascript-codebase-to-typescript-one-folder-at-a-time)
- [138: What is an architecture decision record, and where does it go?](#138-what-is-an-architecture-decision-record-and-where-does-it-go)
- [139: How do you measure whether a folder structure is working?](#139-how-do-you-measure-whether-a-folder-structure-is-working)
- [140: A feature imports internal files from another feature. How do you fix it?](#140-a-feature-imports-internal-files-from-another-feature-how-do-you-fix-it)
- [141: The production build time doubled after a merge. How do you investigate?](#141-the-production-build-time-doubled-after-a-merge-how-do-you-investigate)
- [142: A team wants to add a shared package with its own state management. How do you review it?](#142-a-team-wants-to-add-a-shared-package-with-its-own-state-management-how-do-you-review-it)
- [143: First page load is slow on a route. How do you diagnose and restructure?](#143-first-page-load-is-slow-on-a-route-how-do-you-diagnose-and-restructure)
- [144: Two teams work in the same folder. How do you split ownership?](#144-two-teams-work-in-the-same-folder-how-do-you-split-ownership)
- [145: CI takes 40 minutes in a monorepo with 30 packages. What do you do?](#145-ci-takes-40-minutes-in-a-monorepo-with-30-packages-what-do-you-do)
- [146: How would you structure a new front-end app for a team of 20 developers?](#146-how-would-you-structure-a-new-front-end-app-for-a-team-of-20-developers)
- [147: How do you keep a design system and product code from drifting apart?](#147-how-do-you-keep-a-design-system-and-product-code-from-drifting-apart)
- [148: When is an event bus a bad idea in a front-end architecture?](#148-when-is-an-event-bus-a-bad-idea-in-a-front-end-architecture)
- [149: What are common anti-patterns in front-end folder structure?](#149-what-are-common-anti-patterns-in-front-end-folder-structure)
- [150: What questions do you ask before choosing a folder structure for a new project?](#150-what-questions-do-you-ask-before-choosing-a-folder-structure-for-a-new-project)

---

# Easy Questions (1-50)

## 1: What is front-end architecture?

Front-end architecture is the set of decisions about how a web app is split into parts and how those parts talk to each other. It covers folder layout, module boundaries, where state lives, how data is fetched, how routes are loaded and how shared code is reused. Good architecture makes the app easier to change without breaking unrelated parts.

## 2: Why does folder structure matter in a front-end project?

Folders are the first thing a developer sees when they open a project. A clear structure helps people find code quickly, decide where new code belongs and avoid duplicate code. A messy structure slows down every new feature, and it makes reviews and refactors harder.

## 3: What is a layer-based (type-based) folder structure?

A layer-based structure groups files by their technical role. All components go in one folder, all hooks in another, all services in another, and so on. It is easy to start with because each kind of file has an obvious home.

## 4: What does a typical layer-based folder structure look like?

```text
src/
  components/
  hooks/
  pages/
  services/
  store/
  utils/
  types/
```

Each folder holds files of one kind, no matter which feature they belong to.

## 5: What is a feature-based (domain-based) folder structure?

A feature-based structure groups files by what they do for the user, such as `cart`, `checkout` or `profile`. Each feature folder holds its own components, hooks, API calls and tests. Code that is shared by many features moves to a common folder.

## 6: What are the main advantages of a layer-based structure?

It is simple and quick to set up, and new developers learn it fast. For a small app with a few screens, it works well. You always know where a component or a hook lives because the folder name says what it is.

## 7: What are the main problems with a layer-based structure as an app grows?

A single feature touches many folders. Adding a "wishlist" feature means editing `components/`, `hooks/`, `services/` and `store/` at the same time. Folders such as `components/` can grow to hundreds of files with no clear grouping, and it becomes hard to tell which files can be deleted safely.

## 8: What is the main benefit of a feature-based structure?

Code that changes together stays together. When a feature changes, most of the edits happen inside one folder. Deleting or moving a feature is also simpler, because you remove or move one folder instead of searching many folders for leftover files.

## 9: What is a "shared" folder and what should go into it?

A shared folder holds code that is used by many features and has no business meaning of its own, such as a button component, a date formatter or an HTTP client wrapper. The rule is simple: code only goes into `shared/` when at least two features need it. Otherwise it belongs inside the feature that uses it.

## 10: What is the difference between a page and a component?

A page is a component that the router renders for a URL, such as `/products/42`. A component is a reusable piece of UI that can appear on many pages. Pages usually compose components and handle route-level concerns, such as reading URL parameters and loading the data the page needs.

## 11: What is separation of concerns in front-end code?

Separation of concerns means each part of the code handles one job. Rendering UI, fetching data, storing state and formatting values are different jobs, so they live in different places. When the parts are separate, you can test and change one without touching the others.

## 12: What is a JavaScript module and why split code into modules?

A module is a file with its own scope that exports values and imports values from other files. Modules let you keep code in small files with clear inputs and outputs. The browser and bundlers use the `import` and `export` syntax from ES modules to load them.

## 13: What is a barrel file?

A barrel file is an `index.js` or `index.ts` file that re-exports the contents of other files in the same folder. It lets other code import from the folder path instead of from each file.

```ts
// src/features/cart/index.ts
export { CartPanel } from "./CartPanel";
export { useCart } from "./useCart";
```

```ts
import { CartPanel, useCart } from "@/features/cart";
```

Barrels make imports shorter, but they can also cause problems, which is covered later in this file.

## 14: Why do most front-end projects keep app code inside a src folder?

The `src` folder separates source code from config files, lock files and build output at the project root. Tools such as Vite, Create React App and many lint setups assume `src` is the source root. It also keeps the root folder readable.

## 15: What is the public folder used for in a Vite project?

Files in `public/` are copied to the build output as they are, and they are served from the root URL. For example, `public/logo.svg` is available at `/logo.svg`. Files in `src/` that are imported from JavaScript are processed and hashed by the bundler, but files in `public/` are not. Use `public/` for files that must keep a fixed URL, such as `robots.txt` or a favicon.

## 16: What is colocation?

Colocation means keeping files that are related to each other in the same folder. A component, its styles, its tests and its story can all sit next to each other. When you open the component, you see everything that belongs to it.

```text
src/components/Button/
  Button.tsx
  Button.module.css
  Button.test.tsx
  Button.stories.tsx
```

## 17: What is the role of a utils folder, and why can it become a problem?

A utils folder holds small helper functions, such as `formatDate` or `slugify`. It is convenient at first. Over time it fills with unrelated functions that have no clear owner, and everything starts importing from it. The result is a large, hard-to-change pile of code that every feature depends on.

## 18: What is the difference between a components folder and a pages folder?

The components folder holds reusable UI pieces. The pages folder holds the screens that the router renders. Some teams put route-level code in `pages/` or `routes/` and keep `components/` for pieces that are reused across screens. Either way, the split tells a reader which files are entry points and which are building blocks.

## 19: What goes into a hooks folder in a React project?

Custom hooks go there, such as `useAuth`, `useDebounce` or `useLocalStorage`. A hook that is only used by one feature should live in that feature's folder. Keep the `use` prefix in the file name so people and linters can see that it is a hook.

## 20: What is a services folder usually used for?

A services folder holds code that talks to the outside world, such as API clients, WebSocket connections or browser storage wrappers. Components call functions from this folder rather than building HTTP requests themselves. This makes the requests easier to test, mock and change in one place.

## 21: What is a types folder for in a TypeScript project?

It holds shared type definitions, such as the shape of an API response or a domain model used in many features. Types that belong to one feature should stay in that feature. Keeping shared types in one place helps avoid copies that drift apart over time.

## 22: Where should test files go?

You can keep them next to the code they test, such as `CartPanel.test.tsx` beside `CartPanel.tsx`. You can also keep them in a separate `tests/` folder that mirrors the source tree. Colocated tests are easier to find and move with the code. Separate test folders are useful for end-to-end tests that cover many features at once.

## 23: What naming conventions are common for files and folders?

Many teams use kebab-case for folders and file names, such as `shopping-cart/`, and PascalCase for component files, such as `ProductCard.tsx`. The main goal is consistency. Pick one rule, write it down in the project docs and enforce it with a linter or a review checklist.

## 24: What is the difference between relative and absolute imports?

A relative import starts with `./` or `../` and is based on the current file's location, such as `../../shared/button`. An absolute import, in this context, starts from a known source root, such as `src/shared/button`, or uses an alias such as `@/shared/button`. Aliases keep imports short and stable when files move, but they need configuration in the bundler and in TypeScript.

## 25: How do you set up a path alias like @/ in a Vite and TypeScript project?

Add the alias to `tsconfig.json` so that TypeScript can resolve it, and add the same alias to the Vite config so that the bundler can resolve it at build time.

```json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

```js
// vite.config.js
import { fileURLToPath, URL } from "node:url";
import { defineConfig } from "vite";

export default defineConfig({
  resolve: {
    alias: {
      "@": fileURLToPath(new URL("./src", import.meta.url)),
    },
  },
});
```

Vite does not read the `paths` field on its own. If you do not want to repeat the alias, the `vite-tsconfig-paths` plugin reads it for you.

## 26: What is the assets folder for?

It holds files that the code imports, such as images, fonts and icons. When you import an asset in JavaScript, the bundler processes it, which often means adding a content hash to the file name for caching. Files that need a fixed URL belong in `public/` instead.

## 27: What usually goes into a config folder?

Runtime configuration, feature flags, environment-specific values and route definitions are common examples. The main rule is that config is read-only data that the rest of the app uses. Keep secrets out of front-end config, because anything in the browser bundle can be read by users.

## 28: What is the difference between a lib folder and a utils folder?

Some teams use `lib/` for wrappers around third-party libraries, such as a configured HTTP client, a date library wrapper or an analytics client. They use `utils/` for plain helper functions with no setup or side effects. Either name works. Pick one, and write down what each folder is for so the two do not blur together.

## 29: What is an entry point in a front-end app?

The entry point is the first file that runs when the app starts. In a Vite project it is usually `src/main.ts` or `src/main.tsx`, which is loaded by `index.html`. The entry point creates the app, mounts it into the page and sets up global things such as the router and global styles.

## 30: What does a typical single-page app folder look like around its entry file?

```text
index.html
src/
  main.tsx        entry point, mounts the app
  App.tsx         root component, sets up providers and routes
  routes/         one file per route
  features/       feature folders
  shared/         code used by many features
```

The entry file stays small. Most of the code lives in feature and shared folders.

## 31: What does App.tsx usually do in a React app?

It is the root component. It wraps the app in providers, such as the router, a query client or a theme provider, and it renders the route tree. Keeping it small makes it easier to see the global setup in one place.

## 32: Where do route components usually live?

They live in a `routes/` or `pages/` folder, or in the feature folder that owns the screen. Each route file usually loads data for the screen and renders feature components. In frameworks with file-based routing, such as Next.js, the folder structure is the route structure, so the route files live in the route folders.

## 33: What is a store folder and what should go in it?

A store folder holds global client state, such as the current user session, theme or a shopping cart shared by many pages. Server data, such as a list of products from an API, is usually better kept in a data-fetching cache. State that only one component needs should stay local to that component.

## 34: What is a layout component?

A layout component is a wrapper that draws the parts of a page that stay the same across screens, such as a header, a sidebar and a footer. The page content is rendered in a slot, such as `children` in React or `<router-outlet>` in Angular. Layouts usually live in a `layouts/` folder or in a shared folder.

## 35: Where should constants go?

Constants that are used by only one feature belong in that feature's folder, such as `cart/constants.ts`. Constants used across the app, such as route paths or storage keys, can go in a shared or config folder. Keep them close to where they are used, and move them only when a second feature needs them.

## 36: What is a feature in the context of folder structure?

A feature is a part of the product that a user can recognize, such as "search", "checkout" or "notifications". A feature folder contains all the code for that part, including UI, logic, API calls and tests. Features usually have a public entry point that other parts of the app use.

## 37: What is the benefit of keeping styles, tests and components together?

When the files are together, it is clear which tests and styles belong to a component. You can move or delete the component and its files as one unit. Reviewers can also see the component, its tests and its styles in the same pull request folder.

## 38: What does the single responsibility principle mean for modules?

A module should have one main reason to change. A file that formats prices, calls an API and renders a table has three reasons to change. Splitting it into three modules makes each one easier to test and less likely to break when another part changes.

## 39: What is a dependency between modules?

A dependency exists when one module imports something from another. If `CartPanel` imports `formatPrice` from `shared/format`, then `CartPanel` depends on `shared/format`. Dependencies are normal, but they should point in a clear direction so that changes do not ripple through the whole app.

## 40: What is a circular dependency and why is it a problem?

A circular dependency happens when module A imports B, and B (directly or through other modules) imports A. Bundlers can load these files in an unexpected order, so some values may be `undefined` at the time they are used. Circular dependencies also make it hard to reuse or test one of the modules alone.

## 41: How can you find circular dependencies in a project?

You can use a tool such as madge, which reads the import graph and reports cycles. The command below checks the `src` folder and prints the cycles it finds.

```bash
npx madge --circular src
```

You can also turn on the `import/no-cycle` rule from `eslint-plugin-import` so that new cycles fail in the linter.

## 42: What is tree shaking, and how does folder structure affect it?

Tree shaking is the process where the bundler removes exports that are never used from the final bundle. It works best when modules are small and when the package declares which files have side effects. In `package.json`, setting `"sideEffects": false` tells bundlers that importing a file does nothing except provide its exports, so unused modules can be dropped. Files with real side effects, such as global CSS, need to be listed.

```json
{
  "sideEffects": ["*.css"]
}
```

## 43: What is code splitting?

Code splitting divides the app bundle into smaller files that the browser loads when they are needed. The most common split is one chunk per route, so the checkout code is only downloaded when the user visits checkout. The folder structure helps here, because a route or feature folder is a natural boundary for a split.

## 44: How do you lazy load a route component in React?

Use `React.lazy` with a dynamic `import()` and wrap the lazy component in `Suspense`.

```tsx
import { lazy, Suspense } from "react";

const CheckoutPage = lazy(() => import("@/features/checkout/CheckoutPage"));

export function AppRoutes() {
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <CheckoutPage />
    </Suspense>
  );
}
```

The bundler creates a separate chunk for the lazy module.

## 45: What is the public API of a module?

The public API is the set of exports that other parts of the app are allowed to use. Everything else is internal. A feature might export `CartPanel` and `useCart` from its `index.ts`, and keep `cartReducer` and `cartApi` private. Keeping the public API small makes later refactors safer.

## 46: What is a monorepo?

A monorepo is one repository that holds several projects or packages, such as a web app, an admin panel and a shared UI library. The projects share one version control history, and they often share build and lint configuration. Tools like pnpm, npm workspaces, Nx and Turborepo help manage them.

## 47: What is the difference between a monorepo and a multi-repo setup?

In a multi-repo setup, each project has its own repository and its own release cycle. A monorepo keeps them in one place, which makes it easier to change shared code across projects in one commit. Multi-repos give each team more independence but make cross-project changes slower and more error-prone.

## 48: What is a workspace in npm, pnpm or Yarn?

A workspace is a package inside a monorepo that has its own `package.json`. The root `package.json` lists the workspace folders, so the package manager can link them together. In npm you add a `workspaces` field, and in pnpm you create a `pnpm-workspace.yaml` file.

```json
{
  "name": "my-monorepo",
  "private": true,
  "workspaces": ["apps/*", "packages/*"]
}
```

## 49: Where does a design system fit in a folder structure?

A design system is a set of shared UI components, styles and tokens, such as colors and spacing. In a monorepo, it often lives in its own package, such as `packages/ui`, which apps import by name. In a single app, it usually lives in a `shared/ui` or `components/ui` folder.

## 50: How would you organize basic UI primitives such as buttons and inputs?

Put low-level building blocks, such as `Button`, `Input` and `Modal`, in a shared UI folder. Keep them free of business logic, so they do not import from features. Each primitive gets its own folder with its styles, tests and a story, following the colocation pattern from earlier.

# Moderate Questions (51-100)

## 51: What is the main trade-off of using barrel files?

Barrels make imports shorter and give a folder a single entry point. The cost is that importing one name can pull in every module the barrel re-exports. That can slow down development servers and make bundles larger when the bundler cannot prove that a module is free of side effects.

## 52: Why can barrel files slow down a dev server?

In development, Vite and similar tools load each module as the browser requests it. If a file imports one symbol from a big barrel, the tool may load every file the barrel re-exports, even if only one of them is used on that screen. Large barrels that re-export hundreds of modules are a common cause of slow cold starts.

## 53: How can barrel files cause circular dependencies?

Imagine `features/cart/index.ts` re-exports a component that imports `features/cart/index.ts` back, or a shared component that imports the barrel of the feature that uses it. The barrel acts as a hub, so it is easy to create a loop without noticing. A loop through a barrel can be hard to spot in code review.

## 54: When should you not use a barrel file?

Avoid a barrel when code inside the same feature imports its own siblings, because a direct relative import is clearer and avoids the loop. Also avoid barrels in shared folders that hold many unrelated modules. A barrel is most useful as the public API of one feature or package, where it lists a small set of exports on purpose.

## 55: What is the rule for importing code from another feature?

Another feature should only import from its public entry point, such as `@/features/cart`, and never from a deep path such as `@/features/cart/internal/cartReducer`. The public entry point is the contract. Everything behind it can change without breaking other features.

## 56: How do you enforce module boundaries with ESLint?

The core `no-restricted-imports` rule can block deep imports with a pattern. The config below stops any file from importing a path two levels inside `features/`.

```js
// eslint.config.js (flat config)
export default [
  {
    rules: {
      "no-restricted-imports": [
        "error",
        {
          patterns: [
            {
              group: ["@/features/*/*"],
              message:
                "Import from the feature entry point (index.ts) instead.",
            },
          ],
        },
      ],
    },
  },
];
```

This rule is simple, but it does not know which feature is importing which. Tools like `eslint-plugin-boundaries` or Nx's `@nx/enforce-module-boundaries` check that too.

## 57: What is dependency direction and why does it matter?

Dependency direction describes which modules are allowed to import which others. A common rule is that UI code can import logic code, but logic code must not import UI code. When the direction is clear, you can change a component without affecting the business rules, and you can test the rules without rendering anything.

## 58: What is a layered architecture in a front-end app?

A layered architecture splits the app into layers, such as UI components, hooks or state, data access and domain logic, with rules about which layer can import which. A component calls a hook, the hook calls an API module, and the API module returns plain data. Each layer hides its details from the layers above it.

## 59: What is Feature-Sliced Design?

Feature-Sliced Design, often shortened to FSD, is an architecture guide for front-end apps. It splits code into layers, layers into slices (business areas), and slices into segments (technical parts). It gives a fixed vocabulary and import rules, so teams that use it can agree on where code goes.

## 60: What are the layers in Feature-Sliced Design, and what is the import rule?

From top to bottom, the standard layers are `app`, `pages`, `widgets`, `features`, `entities` and `shared`. A module can import from layers below it, but not from layers above or from the same layer in a different slice. For example, `features/cart` can import `entities/product`, but `entities/product` cannot import `features/cart`.

```text
src/
  app/        providers, global styles, router setup
  pages/      route screens
  widgets/    large UI blocks such as a header
  features/   user actions such as add-to-cart
  entities/   business objects such as product or user
  shared/     reusable code with no business meaning
```

## 61: What are slices and segments in Feature-Sliced Design?

A slice is a folder inside a layer, such as `features/add-to-cart/` or `entities/product/`. A segment is a folder inside a slice that groups code by purpose. The common segment names are `ui`, `model`, `api`, `lib` and `config`. Each slice exposes its public API through an `index.ts` file.

## 62: What is an entity in Feature-Sliced Design?

An entity is a business object that the app works with, such as a product, a user or an order. The entity slice holds the data types, the display components for that object, and the API calls that load it. An entity does not know about the actions users take on it, which belong to features.

## 63: How does Feature-Sliced Design differ from a plain feature-based structure?

A plain feature-based structure only asks you to group code by feature. Feature-Sliced Design adds layers with import rules, a standard set of segment names and a shared language for the parts. It takes more effort to learn, but it helps large teams that need the same rules across many apps.

## 64: What does the index.ts file inside a slice do?

It is the public API of the slice. It re-exports the components, hooks and types that other layers may use, and nothing else. Code outside the slice imports from `index.ts`, so the rest of the slice can change freely.

## 65: How do you keep components from calling fetch directly?

Create an API module, for example `shared/api/client.ts` or `features/cart/api/cartApi.ts`, that owns the URLs, headers and error handling. Components and hooks call functions from that module. If the backend URL or auth header changes, you edit one file rather than every component.

```ts
// features/cart/api/cartApi.ts
export async function fetchCart(): Promise<CartResponse> {
  const res = await fetch("/api/cart", { credentials: "include" });
  if (!res.ok) {
    throw new Error(`Failed to load cart: ${res.status}`);
  }
  return res.json();
}
```

## 66: What is the adapter pattern for API responses?

An adapter converts the shape of data from the server into the shape the UI needs. The server might return `price_cents` and `img_url`, while the UI wants `priceLabel` and `imageUrl`. Putting that mapping in the API layer keeps the UI free of server naming, and when the API changes, only the adapter needs an update.

## 67: Where should TanStack Query hooks live in a feature-based app?

They usually live in the feature's `api/` folder or in a `queries/` subfolder, and they are exported from the feature's `index.ts` when other features need them. The hook wraps a fetch function from the same folder and gives the query a key. Components call the hook, so the data-fetching details stay in one place.

## 68: What is a query key factory, and why use one?

A query key factory is a small object that builds the cache keys for a feature in one place. It prevents typos and makes it easy to invalidate related queries. The pattern below is a common shape for this.

```ts
// features/cart/api/cartKeys.ts
export const cartKeys = {
  all: ["cart"] as const,
  detail: (cartId: string) => [...cartKeys.all, "detail", cartId] as const,
};
```

After a mutation, you can call `queryClient.invalidateQueries({ queryKey: cartKeys.all })` to refresh every cart query.

## 69: Where should form logic and validation live?

Form state and submit handlers belong in the feature that owns the form, such as `features/checkout/`. Validation schemas can live in the same feature if they are only used there. A reusable schema, such as an address or email check, can move to `shared/` once two features need it.

## 70: How do you organize route definitions in a larger app?

You can keep one central route file that lists the top-level routes and lazy-loads each page, or you can let each feature export its own routes and combine them in the app setup. A central file is easy to scan, and per-feature routes keep a feature's URLs close to its code. Pick one approach and use it everywhere.

## 71: What is the container and presentational component pattern, and is it still useful?

The pattern separates components that fetch data and manage state (containers) from components that only render props (presentational). It was common with class components. Today, custom hooks cover most of the same need, so teams usually split the logic into a hook and keep the component as a simple renderer. The idea of separating data from display is still useful, even if the names are less common.

## 72: How does folder structure help with prop drilling?

When state is stored in a feature-level context or a store, components inside that feature can read it directly instead of receiving it through many layers of props. Keeping the context provider inside the feature folder limits its reach to the code that needs it. Global context for everything makes the app harder to follow.

## 73: How do you structure context providers?

Put each provider in the folder of the feature that owns its state, such as `features/cart/CartProvider.tsx`. Mount the provider in the page or layout that needs it, not in the root app if only one area uses it. Export a small hook, such as `useCart`, that throws a clear error when it is used outside the provider.

## 74: How do you organize design tokens and theme values?

Keep tokens, such as colors, spacing and font sizes, in one place, such as `shared/styles/tokens.css` or a `tokens.json` file that a build step turns into CSS variables. Components read the tokens through CSS variables or a theme object instead of hard-coding values. This makes theme changes a one-file edit.

## 75: How should CSS be organized in a component-based project?

Component styles can live next to the component using CSS Modules, such as `Button.module.css`, so class names are scoped to that file. Global rules, resets and tokens go into a `styles/` folder that is imported once in the entry point. Avoid mixing global selectors inside component files, because they can leak into other parts of the app.

## 76: How do you organize tests by type?

A common split is unit tests next to the code they cover, integration tests for a feature or screen, and end-to-end tests in a top-level folder such as `e2e/`. Each type runs with its own command and config. Keeping the types apart means the fast tests can run on every change while the slow end-to-end suite runs less often.

```text
src/features/cart/CartPanel.test.tsx   unit and integration
e2e/checkout.spec.ts                   end-to-end
```

## 77: What belongs in a test utils folder?

It holds helpers that many tests need, such as a `renderWithProviders` function that wraps a component in the router, theme and query client it needs. It can also hold factories that build fake data. Keep it out of production code, so test helpers never end up in the app bundle.

## 78: Where should mock API handlers live?

Mock Service Worker (MSW) handlers are often kept in `src/mocks/` or `test/mocks/`. The same handlers can run in the browser for development and in Node for tests. Keeping them in one place means both environments return the same fake data.

## 79: How do you organize Storybook stories?

Put each story file next to its component, such as `Button.stories.tsx` beside `Button.tsx`. Stories are easier to keep up to date when they live with the component. Shared story decorators, such as a theme wrapper, go in a `.storybook/` folder.

## 80: How do you organize translation files in an app with i18n?

A common layout is one folder per language, such as `locales/en/common.json` and `locales/de/common.json`, with separate namespaces for each feature if the app is large. Keys should follow a clear pattern, such as `cart.emptyMessage`. Keeping every language file in the same shape makes missing keys easy to find.

## 81: How do you organize feature flags?

Define the flag names in one config module, such as `shared/config/flags.ts`, and read them through a small hook, such as `useFlag('newCheckout')`. Components then depend on the hook rather than on the flag provider. When a flag is removed, you delete the hook call and the flag name in one place.

## 82: How do you organize environment variables in a Vite app?

Vite only exposes variables that start with `VITE_` to client code, and it reads them through `import.meta.env`. Keep the variable names in one typed module, such as `shared/config/env.ts`, so the rest of the app imports a typed object instead of reading raw strings.

```ts
// shared/config/env.ts
export const env = {
  apiUrl: import.meta.env.VITE_API_URL as string,
};
```

Anything in this file ends up in the browser bundle, so do not put secrets here.

## 83: How do monorepos share a TypeScript config?

Create a package such as `packages/tsconfig` that holds a base `tsconfig.json`, and let each app or package extend it. This keeps compiler options the same across the repo. The `extends` field accepts a relative path or a package name.

```json
{
  "extends": "@repo/tsconfig/base.json",
  "compilerOptions": {
    "jsx": "react-jsx"
  }
}
```

## 84: What does pnpm --filter do in a monorepo?

The `--filter` flag limits a command to one or more packages in the workspace. For example, `pnpm --filter web build` runs the build script only in the `web` package. You can also use it to run a command in a package and everything it depends on, which keeps CI runs shorter.

## 85: What is the workspace protocol?

When a package depends on another package in the same monorepo, you can write `"@repo/ui": "workspace:*"` in its `package.json`. The package manager links the local folder instead of downloading a published version. This makes sure the app always uses the local code it was developed with.

## 86: How do you share a UI library in a monorepo without building it first?

Some teams export the TypeScript source from the internal package and let the app's bundler compile it. The package `exports` field points at the source file, and the app's Vite or Next.js build compiles it along with the rest of the app. This avoids a separate build step, but the app's build config must handle the package's syntax and file types.

## 87: How does the exports field protect a package?

The `exports` field in `package.json` lists the paths other code is allowed to import. Anything not listed cannot be imported by a bare path. This stops other packages from reaching into internal files.

```json
{
  "name": "@repo/ui",
  "exports": {
    ".": "./src/index.ts",
    "./button": "./src/button/index.ts"
  }
}
```

With this setup, `import { Button } from '@repo/ui/button'` works, but `@repo/ui/src/button/Button.tsx` does not.

## 88: What is the imports field in package.json, and when do you use it?

The `imports` field defines private aliases that start with `#`, and they only work inside that package. It is a standard Node.js feature, so you can use it without a bundler alias. Node.js and most modern bundlers support it.

```json
{
  "imports": {
    "#utils/*": "./src/utils/*.js"
  }
}
```

A file can then write `import { formatDate } from '#utils/date'`. Node.js resolves these targets to real files at run time, so the target must exist as written. In a TypeScript source tree, that means the target points at compiled output or that a tool maps the paths, which is why many teams use a bundler alias instead.

## 89: How do Nx tags and constraints help manage a monorepo?

Nx lets you tag each project, for example with `scope:shop` for its business area and `type:feature` for its kind. The `@nx/enforce-module-boundaries` ESLint rule reads these tags and the constraints you write, and it fails the lint step when a project imports something it is not allowed to. This turns architecture rules into checks that run in CI.

## 90: What does the Turborepo cache do?

Turborepo runs tasks such as build, test and lint across packages, in dependency order. It caches task outputs based on the inputs, so unchanged packages are skipped on the next run. The result is faster CI and local builds, as long as the task inputs are declared correctly.

## 91: How do you decide whether a file belongs in shared or in a feature?

Start in the feature. Move code to `shared/` only when a second feature needs it and it has no feature-specific rules. This keeps `shared/` small. If you are unsure, leave the code where it is and copy it once. A small duplicate is cheaper than a shared module that serves too many masters.

## 92: What is a shared folder that has become a dumping ground?

It is a `shared/` or `utils/` folder with dozens of loosely related files, and every feature imports from it. The symptoms are unclear names, files with many unrelated exports and no owner. The fix is to move feature-specific code back into features, split the rest into named modules and add ownership rules.

## 93: What is CODEOWNERS, and how does it help with architecture?

CODEOWNERS is a file, usually at `.github/CODEOWNERS`, that maps folders to the teams who must approve changes there. For example, `/src/shared/ @platform-team` asks that team to review every change to shared code. It helps keep shared modules from changing without review.

## 94: How do you handle error boundaries in a feature-based app?

Place an error boundary around each route or feature area, not only at the root. When a widget fails, the rest of the page still renders, and the user sees a fallback for that area. In React, error boundaries are class components, or you can use a library that provides them.

## 95: Where should loading and skeleton components go?

If a skeleton only appears in one feature, keep it in that feature's `ui/` folder. If many features show the same loading pattern, put a generic skeleton in `shared/ui/`. Keep the rule the same as for other components: move code to shared only when it is used in more than one place.

## 96: How do you structure nested routes in a React Router app?

Use a layout route that renders an `<Outlet />` for its children. Keep the layout component next to the routes it wraps, so the folder structure mirrors the URL structure. A `/shop` layout could live in `features/shop/ShopLayout.tsx`, with child routes in the same feature folder.

## 97: How do you refactor from a layer-based folder structure to a feature-based one?

Move one feature at a time rather than rewriting everything. Create the new feature folder, move the feature's files there, update their imports, and run the tests after each move. An optional step is to keep a re-export at the old path during the transition, and remove it when no imports remain. Tools such as the TypeScript language server can update import paths when you move a file.

## 98: How do you structure a Next.js App Router project?

The `app/` folder defines routes through its folder names. Route groups, written as `(marketing)`, group folders without changing the URL. Folders that start with an underscore, such as `_components`, are private and do not create routes. Components and helpers can be colocated in route folders, and only `page.tsx` or `route.ts` files make a URL reachable.

```text
app/
  (marketing)/
    about/page.tsx
  shop/
    page.tsx
    _components/ProductGrid.tsx
```

## 99: How do you structure an Angular app with standalone components and lazy routes?

Each feature gets its own folder with components, services and a route file. The route config lazy-loads the component with `loadComponent`, so each feature becomes its own chunk.

```ts
// app.routes.ts
import { Routes } from "@angular/router";

export const routes: Routes = [
  {
    path: "cart",
    loadComponent: () =>
      import("./features/cart/cart.component").then((m) => m.CartComponent),
  },
];
```

## 100: How do you structure a Vue 3 project around composables?

Put reusable logic in a `composables/` folder or inside each feature, with each function named with a `use` prefix, such as `useCart`. Components use `<script setup>` to call the composables and render the results. Shared composables go in `shared/composables/`, and feature composables stay in their feature folder, following the same rules as React hooks.

# Advanced Questions (101-150)

## 101: What is a modular monolith in a front-end context?

A modular monolith is one deployable front-end app that is split into modules with strict boundaries, public APIs and enforced import rules. It keeps the simple deploy and build of a single app while giving each module the isolation of a separate package. Many teams reach this design before they consider micro-frontends.

## 102: How do you choose between one front-end app and micro-frontends?

Micro-frontends help when several teams need to release independently and use different frameworks or versions. They add costs: runtime loading, shared dependency management, duplicated styling and harder end-to-end testing. A modular monolith is usually the better default unless the organizational need is clear.

## 103: What is Module Federation and what problem does it solve?

Module Federation is a build feature, first introduced in webpack 5, that lets one app load code from another app at run time. The app that loads code is the host, and the app that provides it is the remote. Teams can deploy their remote without rebuilding the host, which supports independent releases.

## 104: What does the shared option do in Module Federation, and why set React as a singleton?

The `shared` option tells the host and remotes which packages they should share instead of bundling separate copies. React must be a singleton, because two copies of React in one page break hooks and context. The `requiredVersion` option sets the version range that each side accepts.

```js
const { container } = require("webpack");

module.exports = {
  plugins: [
    new container.ModuleFederationPlugin({
      name: "shell",
      remotes: {
        cart: "cart@https://cart.example.com/remoteEntry.js",
      },
      shared: {
        react: { singleton: true, requiredVersion: "^18.0.0" },
        "react-dom": { singleton: true, requiredVersion: "^18.0.0" },
      },
    }),
  ],
};
```

The version numbers here are only an example. Match them to the React version your apps actually use.

## 105: How do micro-frontends handle routing?

One app, usually called the shell, owns the top-level router and decides which micro-frontend renders for each URL prefix. Each micro-frontend handles the routes below its prefix. The shell and the remotes must agree on the URL structure, so changing a prefix is a cross-team change.

## 106: How do you keep contracts stable between micro-frontends?

Put the shared contracts in a small versioned package, such as event names, payload types and route prefixes. Each team depends on that package with a version range. Breaking changes are released as a new major version, with a deprecation period where both versions work.

## 107: What is hexagonal (ports and adapters) architecture, and how does it apply to a front end?

Hexagonal architecture puts the core logic in the center and connects it to the outside world through ports, which are interfaces, and adapters, which are the implementations. In a front end, the core might be pure business rules, the ports might describe how to load a cart, and the adapters might call a REST API or a mock. The core does not know which adapter is used.

## 108: What belongs in the domain layer of a front-end app?

The domain layer holds business rules, such as how a discount is applied or whether an order can be cancelled. It should be plain TypeScript with no imports from React, the router or the HTTP client. That makes it fast to unit test and easy to reuse in another front end or a Node.js service.

```ts
// domain/pricing.ts
export function applyDiscount(totalCents: number, percent: number): number {
  if (percent < 0 || percent > 100) {
    throw new RangeError("percent must be between 0 and 100");
  }
  return Math.round(totalCents * (1 - percent / 100));
}
```

## 109: Why should framework imports stay out of domain code?

Framework imports tie the business rules to a specific version of a framework. If a React component imports the domain function, the logic can only run where React runs. Keeping the domain free of framework code lets you test it with a plain test runner, reuse it on the server and survive a framework migration with fewer changes.

## 110: How does dependency inversion apply to an API client?

The high-level code, such as a cart hook, depends on an interface like `CartRepository`, not on a concrete `fetch` call. The concrete client is created at the app's edge and passed in, usually through a context provider or a factory function. Tests then pass a fake repository with no network calls.

```ts
interface CartRepository {
  load(): Promise<{ items: { id: string; qty: number }[] }>;
}

export function createCartService(repo: CartRepository) {
  return {
    async itemCount() {
      const cart = await repo.load();
      return cart.items.reduce((sum, item) => sum + item.qty, 0);
    },
  };
}
```

## 111: How do you separate server state from client state at the architecture level?

Server state, such as a product list or an order, is owned by the server and cached on the client. Client state, such as an open dropdown or a draft form, lives only in the browser. Put server state behind a data-fetching layer with cache and invalidation rules, and keep client state in local components or a small store. Mixing the two in one global store is a common source of stale data bugs.

## 112: How does a normalized store affect the folder structure?

A normalized store keeps each entity once, keyed by ID, and stores relationships as IDs. Each entity type maps to a slice or module, such as `entities/product`, with its own reducers or query keys. This structure fits the feature-based layout, because a feature reads only the entity slices it needs.

## 113: How do React Server Components change folder design?

Server components run on the server and can read data directly. Client components, marked with the `'use client'` directive, run in the browser and handle events and state. Folders need to make this boundary visible, so teams often keep server-only data code in one folder and client-only interactive components in another.

## 114: How do you design folders around the 'use client' boundary?

Put the `'use client'` directive in the smallest component that needs browser features, and keep data loading in server components above it. Import the client component into the server component, not the other way around, because a file marked `'use client'` pulls its imports into the client bundle. A folder such as `features/cart/client/` for interactive parts and `features/cart/server/` for data loading makes the rule easy to see.

## 115: How do you stop server-only code from reaching the client bundle?

Add `import 'server-only'` at the top of server-only modules. If a client component imports that module, the build fails with an error, which is safer than relying on a code review. The `server-only` package is the standard way to mark these modules.

## 116: How do you set performance budgets for a folder-structured app?

Set a size limit for each route or feature chunk and check it in CI. A tool such as `size-limit` or a bundler plugin can report the gzipped size of each entry point. When a feature exceeds its budget, the report shows which folder grew, and the team can split the code or lazy load it.

## 117: How do you use a dependency graph to find architecture violations?

A dependency graph shows which module imports which. Tools such as dependency-cruiser build the graph from your source and check it against rules. The output lists violations, such as a feature importing from the app layer, and the rules can run in CI so that violations fail the build.

## 118: How do you write architecture rules as code?

Keep the rules in a config file that the build reads, so they are checked on every change and not only in review. dependency-cruiser uses a `forbidden` list where each rule names the source path and the target path. The config below blocks any file in `src/features` from importing `src/app`.

```js
// .dependency-cruiser.cjs
module.exports = {
  forbidden: [
    {
      name: "features-must-not-import-app",
      severity: "error",
      from: { path: "^src/features" },
      to: { path: "^src/app" },
    },
  ],
};
```

## 119: How do you version and release internal packages in a monorepo?

Tools such as Changesets let developers record a change and its semver bump in a file that lives with the pull request. When the release runs, the tool bumps the versions, updates the changelogs and publishes the packages. This keeps the release process repeatable across many packages.

## 120: How do you handle breaking changes in a shared component library?

Mark the old API as deprecated with a clear replacement, and keep it working for a planned period. Publish the breaking change as a new major version, and include a migration guide. For large changes, a codemod can rewrite imports or props automatically across the monorepo.

## 121: How would you design a plugin system for a front-end app?

Define a small, stable interface, such as a function that receives a registry for routes, menu items or commands. Plugins are loaded from their own folder or package and register what they provide at start-up. Keep the interface versioned, and treat it as a public API, because plugin authors depend on it.

## 122: How do you build a design token pipeline across platforms?

Store tokens in a neutral format, such as JSON, in one source package. A build tool such as Style Dictionary converts them into CSS variables for the web, and into other formats for native apps. The web app, the design system and the native app all read the same token source, so they stay consistent.

## 123: How do you structure a multi-brand or white-label app?

Keep the shared features in one set of folders and put each brand's theme, copy and config in its own folder, such as `brands/acme/`. The build selects the brand with an environment variable or a bundler alias, and only that brand's files are bundled. Shared components read tokens and do not hard-code brand colors.

## 124: How do you organize heavy modules such as charts or code editors?

Keep them behind a dynamic `import()` so they load only when a user needs them. Wrap the entry point in a small component that shows a placeholder while it loads. Some apps also preload the chunk on hover or on focus, so the wait feels short when the user clicks.

## 125: How do ESM and CommonJS packaging affect a library's structure?

A library can ship ES modules for modern bundlers and CommonJS for older Node.js code. The `exports` field can separate them with `import` and `require` conditions, and the `types` condition should come first so that TypeScript finds the declaration files. Many libraries now ship ESM only, because Node.js can load ESM from a package, but libraries that must support old tooling still need both formats.

```json
{
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js",
      "require": "./dist/index.cjs"
    }
  }
}
```

## 126: How do you design a component library so it tree shakes well?

Build it as ES modules, mark it with `"sideEffects": false` or list the files that have side effects, and give each component its own entry point in the `exports` field. Consumers who import one component then get only that component's code. Avoid a single giant entry file that imports everything and runs setup code on load.

## 127: Why do the types condition come first in the exports field?

TypeScript checks conditions in the order they are written, and it stops at the first one that matches. If `types` comes after `import`, TypeScript may pick the JavaScript file and lose the type declarations. Putting `types` first lets TypeScript find the `.d.ts` file while bundlers still find the JavaScript.

## 128: How do you load a Web Worker from a module in a folder structure?

Keep the worker file in the feature that uses it, such as `features/export/export.worker.ts`. Create the worker with `new Worker(new URL('./export.worker.ts', import.meta.url), { type: 'module' })`, which lets the bundler find and bundle the file. Worker code cannot use DOM APIs, so keep it free of React and the DOM, and pass data in and out with messages.

## 129: How do you share code between a web app and a React Native app?

Put shared logic, such as the domain layer, API types and hooks that do not touch the DOM, in a package in the monorepo. Keep platform UI in separate apps. Platform-specific files can use suffixes such as `.web.tsx` and `.native.tsx`, which the bundler or Metro resolves based on the target. The shared package must not import DOM-only or native-only APIs.

## 130: How do you avoid duplicate versions of the same package in a monorepo?

Pin shared dependency versions in one place, and use the package manager's `dedupe` command to merge duplicates in the lock file. Check for duplicates with the list command, such as `pnpm why react`, after a change. Duplicate copies of React or other singletons cause bugs that are hard to find, so treat them as errors.

## 131: How do you structure a dashboard made of many independent widgets?

Treat each widget as a slice with its own folder, data hook and error boundary, so a slow or broken widget does not block the others. Each widget loads its own data, and the page composes them in a layout component. Shared chart and table components go in `shared/ui/`, while widget-specific mapping stays in the widget.

## 132: How do Suspense boundaries fit into the folder structure?

Place a Suspense boundary where a fallback makes sense for the user, usually around a feature or a widget, not around the whole app. The boundary belongs in the layout or page that composes the features, and each feature stays unaware of which boundary wraps it. This keeps loading behavior easy to change without touching feature code.

## 133: How does folder structure help prevent hydration bugs in server-rendered apps?

Hydration errors happen when the server and browser render different markup, often because of browser-only values such as `window`, `localStorage` or `Date.now()`. Keep browser-only code in client modules and read those values inside effects or client components. A `shared/browser/` folder with guarded helpers, for example one that returns a fallback when `window` is undefined, makes the rule easy to follow.

## 134: How do you structure code for several rendering modes, such as SSR, SPA and static output?

Keep the rendering-independent code, such as the domain layer, components and hooks, free of environment checks. Put the environment-specific code in entry files, such as one client entry and one server entry, that import the shared app code. This way the same features work in each mode, and only the entry points change.

## 135: Where should authentication logic live in a front-end app?

Put token storage, login calls and session state in an `auth` feature or in the app layer, and expose a small hook such as `useSession`. Route guards read the session and redirect when a user is not signed in. The browser check is only for user experience, because the server must still check every request.

## 136: How do you organize permission checks in the UI?

Keep the rules in one policy module, for example `shared/auth/permissions.ts`, with functions such as `canEditOrder(user, order)`. Components call the policy rather than testing roles inline, which makes the rules easy to test and change. The server remains the source of truth, and the UI checks only hide or disable actions that the server would reject anyway.

## 137: How do you migrate a large JavaScript codebase to TypeScript one folder at a time?

Enable `allowJs` in `tsconfig.json`, then rename files one folder at a time and fix the errors in each folder. Use `checkJs` to get type feedback on files that stay in JavaScript. A separate `tsconfig` for strict folders can turn on `strict` only where the code is ready, and the main config can be made stricter later.

## 138: What is an architecture decision record, and where does it go?

An architecture decision record, or ADR, is a short document that explains a significant design choice, the options considered and the reason for the decision. Store ADRs in the repo, often in `docs/adr/`, with a number in the file name. They help new team members understand why the folders look the way they do.

## 139: How do you measure whether a folder structure is working?

Track signals such as the number of import cycles, the count of cross-feature deep imports, the build time for each package and how many files change together in one pull request. If a feature changes across many shared folders every time, its boundaries may be wrong. Review these numbers every few months, not only when a problem appears.

## 140: A feature imports internal files from another feature. How do you fix it?

First, find out why the code is needed. If the other feature only needs a type or a function, move it to the public API of the owning feature or to `shared/` if it has no owner. Then add a lint rule that blocks deep imports, so the problem cannot come back. Make the change in small steps so that each pull request is easy to review.

## 141: The production build time doubled after a merge. How do you investigate?

Compare the build output before and after the merge. A bundle visualizer such as `rollup-plugin-visualizer` shows which modules grew. Look for new barrel imports that pull large modules into one chunk, new dependencies that replace small utilities and missing `sideEffects` flags. Fix the cause in the folder that introduced it, then rerun the build to confirm.

## 142: A team wants to add a shared package with its own state management. How do you review it?

Ask what problem the package solves, and whether an existing store or the data-fetching cache already covers it. Check that the package has clear ownership, a small public API and no dependency on feature code. Require tests, a README with the rules, and a plan for how other packages will use it. Reject it if it duplicates a tool the team already uses.

## 143: First page load is slow on a route. How do you diagnose and restructure?

Use the browser's performance panel and the bundle report to see which chunks the route loads. Common causes are a large shared chunk that every route downloads, a heavy library imported at the top of a layout and a missing route-based split. The fix is usually to move heavy code behind lazy routes, move rarely used imports out of shared layouts and preload the chunks a user is likely to need next.

## 144: Two teams work in the same folder. How do you split ownership?

Move the shared code into a folder that one team owns, or split the folder by feature so each team owns its own subfolder. Add CODEOWNERS entries for each area, so reviews go to the right people. Write down the rules for the shared parts, and agree on an API that the other team can use without editing the code.

## 145: CI takes 40 minutes in a monorepo with 30 packages. What do you do?

Run only the packages that changed and the packages that depend on them, with a tool such as Nx's affected commands or Turborepo's filters. Turn on remote caching, so CI reuses outputs from earlier runs. Run tasks in parallel, and split slow test suites into shards. Check the task graph for unnecessary dependencies, because a single extra edge can serialize the whole build.

## 146: How would you structure a new front-end app for a team of 20 developers?

Start with a modular monolith. Use feature folders with public entry points, a small shared folder with clear owners and lint rules for module boundaries. Set up the monorepo tools early, add CODEOWNERS and write down the rules in an ADR. Keep the first features simple, and review the structure every few months as the team grows.

## 147: How do you keep a design system and product code from drifting apart?

Keep the design system in its own package with tests and visual regression checks. Product code imports from the package and does not copy components. When a team needs a change, it opens a pull request in the design system, which the design system owners review. Teams that need a special variant should add a prop or a token instead of forking a component.

## 148: When is an event bus a bad idea in a front-end architecture?

An event bus, where modules publish and subscribe to named events, hides the connection between the sender and the receiver. Following the flow means searching for event names, and errors show up at run time instead of compile time. Use direct function calls, props or typed stores for most flows, and reserve an event bus for cases such as cross-micro-frontend messages where direct imports are not possible.

## 149: What are common anti-patterns in front-end folder structure?

Common problems include a `utils/` folder that everything imports, feature code placed in `shared/` too early, deep imports across features, circular dependencies between folders and folders named by technical role only. Another problem is a structure that mirrors the backend API instead of the user's features. The fix is usually to set clear rules, enforce them with lint and move code in small steps.

## 150: What questions do you ask before choosing a folder structure for a new project?

Ask how many teams will work on the code and whether they will release on the same schedule. Ask which parts of the app change together, which parts are shared and whether the app is server rendered. Ask whether the project needs micro-frontends, a monorepo or one package, and which tools the team already knows. The answers decide whether a simple feature-based layout is enough or whether layers, public APIs and workspace tools are needed.
