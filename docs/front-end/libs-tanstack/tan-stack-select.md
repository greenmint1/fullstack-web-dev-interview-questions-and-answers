# TanStack Select Interview Questions and Answers

_Last updated: December 6, 2026_

This file has 120 questions: 40 easy, 40 moderate and 40 advanced. The answers target the public repo as it was checked on December 6, 2026. TanStack Select is in alpha, and the repo is still a skeleton: the core package exports only a placeholder constant, the React hooks are not written yet, and the packages are not on npm under the names the docs use. Where an answer describes a pattern rather than a TanStack Select API, it says so.

## Table of Contents

- [Easy Questions (1-40)](#easy-questions-1-40)
- [Moderate Questions (41-80)](#moderate-questions-41-80)
- [Advanced Questions (81-120)](#advanced-questions-81-120)

### Easy Questions (1-40)

- [1: What is TanStack Select?](#1-what-is-tanstack-select)
- [2: What does headless mean here?](#2-what-does-headless-mean-here)
- [3: Which kinds of components does the project target?](#3-which-kinds-of-components-does-the-project-target)
- [4: What is the release status?](#4-what-is-the-release-status)
- [5: Which packages are in the repo?](#5-which-packages-are-in-the-repo)
- [6: Why does the installation page say to install only one package?](#6-why-does-the-installation-page-say-to-install-only-one-package)
- [7: Which package do you install for React?](#7-which-package-do-you-install-for-react)
- [8: Which package do you install for plain JavaScript?](#8-which-package-do-you-install-for-plain-javascript)
- [9: Which package do you install for Solid?](#9-which-package-do-you-install-for-solid)
- [10: Which React versions does the adapter support?](#10-which-react-versions-does-the-adapter-support)
- [11: What does the core package export today?](#11-what-does-the-core-package-export-today)
- [12: Why does the React adapter re-export the core package?](#12-why-does-the-react-adapter-re-export-the-core-package)
- [13: Does the React adapter have any hooks yet?](#13-does-the-react-adapter-have-any-hooks-yet)
- [14: What license does TanStack Select use?](#14-what-license-does-tanstack-select-use)
- [15: Where are the official docs?](#15-where-are-the-official-docs)
- [16: Is the quick start guide usable today?](#16-is-the-quick-start-guide-usable-today)
- [17: What is a select element?](#17-what-is-a-select-element)
- [18: What is a multi-select?](#18-what-is-a-multi-select)
- [19: What is an autocomplete?](#19-what-is-an-autocomplete)
- [20: What is a combobox?](#20-what-is-a-combobox)
- [21: What is a dropdown?](#21-what-is-a-dropdown)
- [22: What is a listbox?](#22-what-is-a-listbox)
- [23: Why build a custom select instead of using the native one?](#23-why-build-a-custom-select-instead-of-using-the-native-one)
- [24: What is a controlled component?](#24-what-is-a-controlled-component)
- [25: What is an uncontrolled component?](#25-what-is-an-uncontrolled-component)
- [26: What does primitive mean in a UI library?](#26-what-does-primitive-mean-in-a-ui-library)
- [27: What other libraries are in the TanStack family?](#27-what-other-libraries-are-in-the-tanstack-family)
- [28: How is TanStack Select like TanStack Table and TanStack Form?](#28-how-is-tanstack-select-like-tanstack-table-and-tanstack-form)
- [29: What does framework-agnostic core mean?](#29-what-does-framework-agnostic-core-mean)
- [30: How does an adapter differ from the core?](#30-how-does-an-adapter-differ-from-the-core)
- [31: Why do adapters use peer dependencies for the framework?](#31-why-do-adapters-use-peer-dependencies-for-the-framework)
- [32: What is TypeScript's role in this repo?](#32-what-is-typescripts-role-in-this-repo)
- [33: What is a monorepo?](#33-what-is-a-monorepo)
- [34: What is pnpm used for in this repo?](#34-what-is-pnpm-used-for-in-this-repo)
- [35: What do Nx and Changesets do in this repo?](#35-what-do-nx-and-changesets-do-in-this-repo)
- [36: How do you start working on the repo locally?](#36-how-do-you-start-working-on-the-repo-locally)
- [37: Which test and lint tools does the repo use?](#37-which-test-and-lint-tools-does-the-repo-use)
- [38: Why should you check the package name before installing?](#38-why-should-you-check-the-package-name-before-installing)
- [39: Where is the source of truth for the API?](#39-where-is-the-source-of-truth-for-the-api)
- [40: Is TanStack Select ready for a production project today?](#40-is-tanstack-select-ready-for-a-production-project-today)

### Moderate Questions (41-80)

- [41: How do you import the core package in plain JavaScript?](#41-how-do-you-import-the-core-package-in-plain-javascript)
- [42: How do you import from the React package?](#42-how-do-you-import-from-the-react-package)
- [43: What does the repo's rule against barrel files mean for adapters?](#43-what-does-the-repos-rule-against-barrel-files-mean-for-adapters)
- [44: What is a barrel file?](#44-what-is-a-barrel-file)
- [45: How do named exports help with tree shaking?](#45-how-do-named-exports-help-with-tree-shaking)
- [46: What does version 0.0.1 tell you about an install?](#46-what-does-version-001-tell-you-about-an-install)
- [47: How do you pin an alpha version?](#47-how-do-you-pin-an-alpha-version)
- [48: What does the caret mean for a 0.x version?](#48-what-does-the-caret-mean-for-a-0x-version)
- [49: How would you test a React select with Testing Library?](#49-how-would-you-test-a-react-select-with-testing-library)
- [50: Why query by role instead of by class name?](#50-why-query-by-role-instead-of-by-class-name)
- [51: How do you test keyboard support?](#51-how-do-you-test-keyboard-support)
- [52: How do you unit test the core constant?](#52-how-do-you-unit-test-the-core-constant)
- [53: How do you model a combobox state?](#53-how-do-you-model-a-combobox-state)
- [54: How do you close a dropdown when the user clicks outside?](#54-how-do-you-close-a-dropdown-when-the-user-clicks-outside)
- [55: How do you handle the Escape key?](#55-how-do-you-handle-the-escape-key)
- [56: How do you move the active option with the arrow keys?](#56-how-do-you-move-the-active-option-with-the-arrow-keys)
- [57: How does aria-activedescendant work?](#57-how-does-aria-activedescendant-work)
- [58: Which ARIA attributes does a combobox input need?](#58-which-aria-attributes-does-a-combobox-input-need)
- [59: How do you filter options for an autocomplete?](#59-how-do-you-filter-options-for-an-autocomplete)
- [60: How do you debounce the search input?](#60-how-do-you-debounce-the-search-input)
- [61: How do you load options from an API in React?](#61-how-do-you-load-options-from-an-api-in-react)
- [62: How do you keep old results on screen while a new search loads?](#62-how-do-you-keep-old-results-on-screen-while-a-new-search-loads)
- [63: How do you store the values of a multi-select?](#63-how-do-you-store-the-values-of-a-multi-select)
- [64: How do you show selected items as chips?](#64-how-do-you-show-selected-items-as-chips)
- [65: How do you disable an option?](#65-how-do-you-disable-an-option)
- [66: How do you group options?](#66-how-do-you-group-options)
- [67: How do you render custom option content?](#67-how-do-you-render-custom-option-content)
- [68: How do you show a "no results" message accessibly?](#68-how-do-you-show-a-no-results-message-accessibly)
- [69: How do you connect a label to a custom select?](#69-how-do-you-connect-a-label-to-a-custom-select)
- [70: How do you put a select inside TanStack Form?](#70-how-do-you-put-a-select-inside-tanstack-form)
- [71: How do you show a validation error for a select?](#71-how-do-you-show-a-validation-error-for-a-select)
- [72: How do you reset a select after a form submit?](#72-how-do-you-reset-a-select-after-a-form-submit)
- [73: When should you move select state into a shared store?](#73-when-should-you-move-select-state-into-a-shared-store)
- [74: Where should focus go after the user picks an option?](#74-where-should-focus-go-after-the-user-picks-an-option)
- [75: What should happen when the page scrolls while the list is open?](#75-what-should-happen-when-the-page-scrolls-while-the-list-is-open)
- [76: How do you position a dropdown next to its trigger?](#76-how-do-you-position-a-dropdown-next-to-its-trigger)
- [77: When should you render the list in a portal?](#77-when-should-you-render-the-list-in-a-portal)
- [78: How do you compare object values in a select?](#78-how-do-you-compare-object-values-in-a-select)
- [79: How does TanStack Select compare to react-select today?](#79-how-does-tanstack-select-compare-to-react-select-today)
- [80: How does TanStack Select compare to Downshift or Headless UI?](#80-how-does-tanstack-select-compare-to-downshift-or-headless-ui)

### Advanced Questions (81-120)

- [81: Why split a headless library into a core and adapters?](#81-why-split-a-headless-library-into-a-core-and-adapters)
- [82: What belongs in the core and what belongs in an adapter?](#82-what-belongs-in-the-core-and-what-belongs-in-an-adapter)
- [83: How would you design the core state?](#83-how-would-you-design-the-core-state)
- [84: How do you test the core without a DOM?](#84-how-do-you-test-the-core-without-a-dom)
- [85: How do you handle server rendering and hydration for a select?](#85-how-do-you-handle-server-rendering-and-hydration-for-a-select)
- [86: How do you keep the accessible name in sync with the visible label?](#86-how-do-you-keep-the-accessible-name-in-sync-with-the-visible-label)
- [87: What is the difference between a listbox and a combobox pattern?](#87-what-is-the-difference-between-a-listbox-and-a-combobox-pattern)
- [88: How do you announce a selection to screen reader users?](#88-how-do-you-announce-a-selection-to-screen-reader-users)
- [89: How do you handle IME input in an autocomplete?](#89-how-do-you-handle-ime-input-in-an-autocomplete)
- [90: How do you handle focus when the list opens?](#90-how-do-you-handle-focus-when-the-list-opens)
- [91: How do you keep the highlighted option visible when the list scrolls?](#91-how-do-you-keep-the-highlighted-option-visible-when-the-list-scrolls)
- [92: How do you prevent the list from re-rendering on every keystroke?](#92-how-do-you-prevent-the-list-from-re-rendering-on-every-keystroke)
- [93: How do you handle a list with thousands of options?](#93-how-do-you-handle-a-list-with-thousands-of-options)
- [94: How do you avoid race conditions in an async search?](#94-how-do-you-avoid-race-conditions-in-an-async-search)
- [95: How do you render option labels from a server safely?](#95-how-do-you-render-option-labels-from-a-server-safely)
- [96: Should the server trust the selected value?](#96-should-the-server-trust-the-selected-value)
- [97: How should you handle breaking changes in an alpha library?](#97-how-should-you-handle-breaking-changes-in-an-alpha-library)
- [98: Why wrap an alpha library in your own component?](#98-why-wrap-an-alpha-library-in-your-own-component)
- [99: What do Changesets do for a library like this?](#99-what-do-changesets-do-for-a-library-like-this)
- [100: Why does the repo use pnpm workspaces?](#100-why-does-the-repo-use-pnpm-workspaces)
- [101: What does Knip do in this repo?](#101-what-does-knip-do-in-this-repo)
- [102: How does Nx help a monorepo?](#102-how-does-nx-help-a-monorepo)
- [103: How do you test behavior rather than implementation?](#103-how-do-you-test-behavior-rather-than-implementation)
- [104: How do you design the option model?](#104-how-do-you-design-the-option-model)
- [105: How do you design controlled and uncontrolled modes in a headless library?](#105-how-do-you-design-controlled-and-uncontrolled-modes-in-a-headless-library)
- [106: How do you support single and multi-select with one state model?](#106-how-do-you-support-single-and-multi-select-with-one-state-model)
- [107: How do you type a generic select in TypeScript?](#107-how-do-you-type-a-generic-select-in-typescript)
- [108: How would you build a country picker with 250 entries?](#108-how-would-you-build-a-country-picker-with-250-entries)
- [109: How would you build a user search with a slow API?](#109-how-would-you-build-a-user-search-with-a-slow-api)
- [110: How do you keep a select usable inside a modal?](#110-how-do-you-keep-a-select-usable-inside-a-modal)
- [111: How do you show validation errors for a select in a form?](#111-how-do-you-show-validation-errors-for-a-select-in-a-form)
- [112: When should you use the native select on mobile?](#112-when-should-you-use-the-native-select-on-mobile)
- [113: How do you support right-to-left languages?](#113-how-do-you-support-right-to-left-languages)
- [114: How do you localize the labels in a headless select?](#114-how-do-you-localize-the-labels-in-a-headless-select)
- [115: The team ships in two weeks. Would you pick TanStack Select?](#115-the-team-ships-in-two-weeks-would-you-pick-tanstack-select)
- [116: How do you contribute to TanStack Select?](#116-how-do-you-contribute-to-tanstack-select)
- [117: What is the path to a stable 1.0 release?](#117-what-is-the-path-to-a-stable-10-release)
- [118: How would you test the core transitions with no framework?](#118-how-would-you-test-the-core-transitions-with-no-framework)
- [119: How would you judge if the project is still maintained?](#119-how-would-you-judge-if-the-project-is-still-maintained)
- [120: Walk through a design review for a select used in a checkout flow.](#120-walk-through-a-design-review-for-a-select-used-in-a-checkout-flow)

---

# Easy Questions (1-40)

## 1: What is TanStack Select?

TanStack Select is a headless UI library for building select, multi-select, autocomplete and dropdown components. It gives you the behavior and state, and you write the markup and styles. The project calls itself alpha, so its API can still change.

## 2: What does headless mean here?

A headless library handles the hard parts, such as keyboard handling, open and close state and ARIA attributes. It does not ship any visual design. You bring your own elements, CSS and layout, so the component matches your app.

## 3: Which kinds of components does the project target?

The overview page says it is for advanced custom select, autocomplete and dropdown components. The repo description also names multi-select. These are the four component types the project is built around.

## 4: What is the release status?

The overview page marks TanStack Select as alpha and says the API is subject to change. The three packages in the repo are at version 0.0.1. Treat it as an experiment, and plan for breaking changes before a stable release.

## 5: Which packages are in the repo?

The packages folder has three packages: `@tanstack/select` (the core), `@tanstack/react-select` and `@tanstack/solid-select`. The installation page names the same three. There is no Svelte or Vue package in the repo yet, even though the repo description mentions those frameworks.

## 6: Why does the installation page say to install only one package?

The docs say to install only one of the packages, based on your use case. Each framework package re-exports everything from the core package. Installing the core and a framework package together is not needed.

## 7: Which package do you install for React?

Use `npm install @tanstack/react-select`. The installation page says it works with React v16.8 and later. At the time of checking, the scoped name returned a 404 from the npm registry, so this install command will fail until the package is published.

## 8: Which package do you install for plain JavaScript?

Use `npm install @tanstack/select`. The docs say the core package works with any framework or with none. It is the right choice if you are writing your own adapter.

## 9: Which package do you install for Solid?

Use `npm install @tanstack/solid-select`. The docs say it is compatible with Solid v1.9.5 and later. Its peer dependency is `solid-js`.

## 10: Which React versions does the adapter support?

The installation page says React v16.8 or later. Version 16.8 is the release that added hooks, so the adapter is written for hook-based React. The React package declares `react` and `react-dom` as peer dependencies.

## 11: What does the core package export today?

It exports one value: a constant named `select` set to the string `'select'`. The source file is a placeholder, so you cannot build a component from it yet.

```js
import { select } from "@tanstack/select";

console.log(select); // 'select'
```

## 12: Why does the React adapter re-export the core package?

The React index file uses `export * from '@tanstack/select'`. The adapter docs say that if you want the core functions directly, the React adapter re-exports everything from the core package. You get the core and the hooks from one import path.

## 13: Does the React adapter have any hooks yet?

No. The React index file has a comment about exporting each hook by name, but there are no hook exports. The React adapter docs have a "React Hooks" section that only says `TODO`.

## 14: What license does TanStack Select use?

The repo uses the MIT license. The license file is copyright 2025 Tanner Linsley. MIT lets you use, copy and modify the code, as long as you keep the license notice.

## 15: Where are the official docs?

The docs source lives in the repo's `docs` folder. It has an overview, an installation page, a quick start, framework pages for React and Solid, and a reference page for the core variable. The site at tanstack.com/select returned a 404 when it was checked.

## 16: Is the quick start guide usable today?

Not yet. The quick start page repeats one sentence from the overview. Read the package source and the installation page instead.

## 17: What is a select element?

A select element is the native HTML `<select>` control. It shows a list of options, and the browser handles the list, the keyboard and the focus. Native selects are simple, but they are hard to style and customize.

## 18: What is a multi-select?

A multi-select lets the user choose more than one option. The value is usually an array. Users often add and remove items from a list of chips or tags.

## 19: What is an autocomplete?

An autocomplete is a text input that shows matching options as the user types. It filters a list of options or fetches results from a server. It is one kind of combobox.

## 20: What is a combobox?

A combobox is a widget that combines a text input with a popup list. The ARIA spec defines a `combobox` role for this pattern. Autocompletes and many custom selects use it.

## 21: What is a dropdown?

A dropdown is a trigger, often a button, that opens a list of choices. The list appears on top of the page content. Dropdowns can be menus, which run actions, or selects, which set a value.

## 22: What is a listbox?

A listbox is a list of options that the user picks from. In ARIA it has the `listbox` role, and each option has the `option` role. A custom select usually renders a listbox inside a popup.

## 23: Why build a custom select instead of using the native one?

Native selects are limited in styling, and the look differs between browsers and operating systems. Custom selects let you add search, grouping, icons and custom rendering. The cost is that you must rebuild keyboard support and screen reader behavior yourself, or use a library that does.

## 24: What is a controlled component?

A controlled component gets its value from props, and it reports changes through callbacks. In React, the parent component owns the state. The child only shows the value it receives.

## 25: What is an uncontrolled component?

An uncontrolled component keeps its own state. You read the value through a ref or when the form is submitted. It is simpler to write, but it is harder to sync with other parts of the UI.

## 26: What does primitive mean in a UI library?

A primitive is a low-level building block, such as a listbox or a combobox, that you combine to make a finished component. The repo description calls TanStack Select a set of select, multi-select and autocomplete primitives.

## 27: What other libraries are in the TanStack family?

The family includes TanStack Query for server state, TanStack Table for headless tables, TanStack Form for forms, TanStack Router for routing, TanStack Store for state and TanStack Start for full-stack apps. TanStack Select is a newer member. It follows the same headless idea as Table and Form.

## 28: How is TanStack Select like TanStack Table and TanStack Form?

All three give you logic and state, and leave the markup to you. Each one has a framework-free core and framework adapters on top. You use the same mental model: the library holds the state, and your code renders it.

## 29: What does framework-agnostic core mean?

The core code does not depend on React, Solid, Vue or Svelte. The same logic can run in any of them. Adapters wrap the core with each framework's own patterns, such as hooks in React.

## 30: How does an adapter differ from the core?

The core holds the logic and the utilities. An adapter adds framework bindings, such as hooks, and re-exports the core. In TanStack Select, the React and Solid adapters both re-export `@tanstack/select`.

## 31: Why do adapters use peer dependencies for the framework?

A peer dependency tells npm to use the app's own copy of the framework. If the library bundled its own React, the app could end up with two copies. Two copies of React break hooks.

## 32: What is TypeScript's role in this repo?

The source files are TypeScript (`.ts`), and the repo has a root `tsconfig.json`. The code and types are written in TypeScript, and the published packages ship type information for users.

## 33: What is a monorepo?

A monorepo is one repository that holds several packages. TanStack Select is one: the `packages` folder holds three packages, and `pnpm-workspace.yaml` links them together.

## 34: What is pnpm used for in this repo?

pnpm is the package manager. The repo has a `pnpm-lock.yaml` file and a `pnpm-workspace.yaml` file. CONTRIBUTING asks you to install pnpm and run `pnpm install` before you work on the code.

## 35: What do Nx and Changesets do in this repo?

The repo has an `nx.json` file and a `.nx` folder, which point to Nx as the task runner. It also has a `.changeset` folder, which points to Changesets for versioning and changelogs. Read `CONTRIBUTING.md` before you change how releases work.

## 36: How do you start working on the repo locally?

CONTRIBUTING says to install pnpm, run `pnpm install` to link the packages, then run `pnpm dev` to rebuild and test as you edit. Commit your work and open a pull request when you are done.

```sh
pnpm install
pnpm dev
```

## 37: Which test and lint tools does the repo use?

The root has a `vitest.workspace.js` file for Vitest, an `eslint.config.js` file for ESLint, a `prettier.config.js` file for Prettier and a `knip.json` file for Knip. Knip finds unused exports and dependencies.

## 38: Why should you check the package name before installing?

The official scoped names are not on the npm registry as of December 2026. Check the publisher and the repository link before you install anything with a TanStack name.

## 39: Where is the source of truth for the API?

The source code is the source of truth. The docs are thin and some pages say TODO. If the docs and the source disagree, trust the source and the release notes.

## 40: Is TanStack Select ready for a production project today?

No. It is alpha, the packages are not on npm at the names the docs use, and the React hooks are not documented. For production, use a stable library such as React Aria, Downshift, Headless UI or react-select, and watch TanStack Select for a stable release.

---

# Moderate Questions (41-80)

## 41: How do you import the core package in plain JavaScript?

Import the named export from `@tanstack/select`. The export is currently a placeholder constant, so this only confirms the package loads. Once the package is published and has real functions, the same import line will bring them in.

```js
import { select } from "@tanstack/select";
```

## 42: How do you import from the React package?

Import from `@tanstack/react-select`. The React index re-exports the core, so core names also come through this path. No React hooks are exported yet, so the import only gives you the core re-exports today.

```js
import { select } from "@tanstack/react-select";
```

## 43: What does the repo's rule against barrel files mean for adapters?

The React and Solid index files say to export every hook individually and not to use barrel files. Each hook gets its own named export. The rule keeps the public surface small and easy to review.

## 44: What is a barrel file?

A barrel file is an `index` file that re-exports many modules from one folder. It lets you write one import for many things. The downside is that bundlers may pull in more code than you use, and it can make cycles harder to spot.

## 45: How do named exports help with tree shaking?

Named exports let a bundler see which functions you import. It can drop the ones you do not use. A default export of one big object is harder to trim. This is why the repo asks for named exports on each hook.

## 46: What does version 0.0.1 tell you about an install?

It tells you the package is a pre-release placeholder. The API can change in any release, and the version does not promise compatibility. Pin the version and read each changelog before you upgrade.

## 47: How do you pin an alpha version?

Use an exact version with `--save-exact` so npm writes the version without a caret. Commit the lockfile so every machine installs the same code.

```sh
npm install --save-exact @tanstack/react-select@0.0.1
```

## 48: What does the caret mean for a 0.x version?

In semver, `^0.0.1` only matches `0.0.x` releases. For 0.x versions, a caret range is narrower than it looks, so a minor bump is treated as breaking. Still, alpha projects can break in patch releases, so pinning is the safer choice.

## 49: How would you test a React select with Testing Library?

Render the component, then find the control by its role. Use `getByRole('combobox')` for an autocomplete and `getByRole('option', { name })` for an option. Test what the user sees and does, not the internal state.

## 50: Why query by role instead of by class name?

Roles and accessible names match what assistive technology sees. A test that finds a control by role also checks that the control is labeled. Class names change with styling and do not prove anything about accessibility.

## 51: How do you test keyboard support?

Use `@testing-library/user-event`. Call `await user.keyboard('{ArrowDown}')` to move through options, then `await user.keyboard('{Enter}')` to pick one. Check the selected value after each step.

```js
import userEvent from "@testing-library/user-event";

const user = userEvent.setup();
await user.click(screen.getByRole("combobox"));
await user.keyboard("{ArrowDown}{Enter}");
```

## 52: How do you unit test the core constant?

Use Vitest and check that the value is the string `'select'`. It is a small test, but it proves the package builds and exports what the docs say. It will not cover the behavior you need later.

```js
import { expect, test } from "vitest";
import { select } from "@tanstack/select";

test("exports the select constant", () => {
  expect(select).toBe("select");
});
```

## 53: How do you model a combobox state?

Keep one state object with the open flag, the input text, the highlighted index and the selected value. Use a reducer so each user event maps to one clear transition. The rest of the UI reads from this state.

```js
function reducer(state, action) {
  switch (action.type) {
    case "open":
      return { ...state, open: true };
    case "close":
      return { ...state, open: false, active: -1 };
    case "move":
      return { ...state, active: action.index };
    default:
      return state;
  }
}
```

## 54: How do you close a dropdown when the user clicks outside?

Listen for `pointerdown` on the document. If the target is outside the dropdown and the trigger, close it. Remove the listener when the component unmounts.

```js
useEffect(() => {
  function onPointerDown(event) {
    if (!wrapperRef.current.contains(event.target)) close();
  }
  document.addEventListener("pointerdown", onPointerDown);
  return () => document.removeEventListener("pointerdown", onPointerDown);
}, []);
```

## 55: How do you handle the Escape key?

Listen for `Escape` on the input or the wrapper. Close the list and keep the focus on the input. Do not clear the typed text unless the design says so.

## 56: How do you move the active option with the arrow keys?

Track an index. On `ArrowDown`, go to the next index. On `ArrowUp`, go to the previous one. Wrap around at both ends with a modulo so the highlight does not get stuck.

```js
function next(index, length) {
  return (index + 1) % length;
}

function prev(index, length) {
  return (index - 1 + length) % length;
}
```

## 57: How does aria-activedescendant work?

The input keeps the focus. The `aria-activedescendant` attribute holds the id of the option that is highlighted. Screen readers read that option without the focus moving. It is the usual pattern for a combobox.

## 58: Which ARIA attributes does a combobox input need?

Use `role="combobox"`, `aria-expanded` to show whether the list is open, `aria-controls` to point at the listbox id, and `aria-activedescendant` for the highlighted option. Add `aria-autocomplete="list"` when the list filters as the user types.

## 59: How do you filter options for an autocomplete?

Lower-case both the query and the option label, then check whether the label includes the query. Keep the full list in memory for small sets. For large or remote sets, filter on the server.

```js
const matches = options.filter((option) =>
  option.label.toLowerCase().includes(query.trim().toLowerCase()),
);
```

## 60: How do you debounce the search input?

Wait a short time after the last keystroke before you run the search. A delay of about 250 ms is common. Cancel the pending timer when the input changes again.

```js
useEffect(() => {
  const timer = setTimeout(() => setDebouncedQuery(query), 250);
  return () => clearTimeout(timer);
}, [query]);
```

## 61: How do you load options from an API in React?

Use TanStack Query with the search text in the query key. Each new search gets its own cache entry. The fetch runs only when the search changes.

```js
import { useQuery } from "@tanstack/react-query";

function useCountries(search) {
  return useQuery({
    queryKey: ["countries", search],
    queryFn: async () => {
      const res = await fetch(`/api/countries?q=${encodeURIComponent(search)}`);
      if (!res.ok) throw new Error("Request failed");
      return res.json();
    },
  });
}
```

## 62: How do you keep old results on screen while a new search loads?

Use `placeholderData: keepPreviousData` in TanStack Query v5. The list stays on screen while the next request runs, so the dropdown does not flash empty on each keystroke.

```js
import { keepPreviousData, useQuery } from "@tanstack/react-query";

useQuery({
  queryKey: ["countries", search],
  queryFn: () => fetchCountries(search),
  placeholderData: keepPreviousData,
});
```

## 63: How do you store the values of a multi-select?

Store an array of selected values. Toggle a value on click: add it if it is missing, remove it if it is already there. Keep the array as the only source of truth.

```js
function toggle(values, value) {
  return values.includes(value)
    ? values.filter((v) => v !== value)
    : [...values, value];
}
```

## 64: How do you show selected items as chips?

Map the selected values to labels, then render each one as a button with a remove control. Give each remove button an accessible name that names the item, such as "Remove Germany".

## 65: How do you disable an option?

Mark the option with `aria-disabled="true"` so screen readers announce it as unavailable. Skip it when you move the highlight with the arrow keys. Do not remove it from the list, since users may need to see that it exists.

## 66: How do you group options?

Group the options by a key, then render a group label followed by its options. Give each group a `role="group"` element with `aria-labelledby` pointing at the label. Keep the option order the same across groups for keyboard users.

## 67: How do you render custom option content?

Pass a render function that receives the option and returns the content. Keep the option's role and id on the outer element, and put the custom markup inside it. The behavior should not depend on the markup.

## 68: How do you show a "no results" message accessibly?

Render the message in a live region, such as `role="status"`, so screen readers announce it when results change. Show it inside the listbox area or next to the input. Keep the text short.

## 69: How do you connect a label to a custom select?

Use a visible `<label>` with `htmlFor` pointing at the input id, or `aria-labelledby` on the input. In React 18 and later, `useId` gives you a stable id that also works with server rendering.

```js
const id = useId();

return (
  <>
    <label htmlFor={id}>Country</label>
    <input id={id} role="combobox" />
  </>
);
```

## 70: How do you put a select inside TanStack Form?

Read the value from the field state, and send changes through the field's change handler. In TanStack Form, the field exposes `field.state.value` and `field.handleChange`. Your select only needs a value and a change callback.

```js
<form.Field name="country">
  {(field) => (
    <CountrySelect
      value={field.state.value}
      onChange={(next) => field.handleChange(next)}
    />
  )}
</form.Field>
```

## 71: How do you show a validation error for a select?

Read `field.state.meta.errors` and render the first message next to the control. Set `aria-invalid="true"` on the input and point `aria-describedby` at the error text. Screen readers then read the error with the field.

## 72: How do you reset a select after a form submit?

Call `form.reset()` after the submit succeeds. The field goes back to its default value. If the select keeps its own input text, clear that text too, since the form does not know about it.

## 73: When should you move select state into a shared store?

Only when several parts of the page must read the same selection. For a single dropdown, keep the state local. For shared state, TanStack Store or Zustand can hold it, and the select reads and writes through the store.

## 74: Where should focus go after the user picks an option?

Return focus to the trigger or the input. Close the list first, then move focus. Do this in the same handler so the focus does not get lost when the list unmounts.

## 75: What should happen when the page scrolls while the list is open?

Either reposition the list to follow the trigger, or close it. Closing is simpler and avoids jumping popups. Many libraries reposition with a positioning helper on scroll and resize events.

## 76: How do you position a dropdown next to its trigger?

Use a positioning helper such as `@floating-ui/react`. It computes the x and y coordinates, flips the list when there is no room below, and shifts it to stay on screen. Hand-written positioning gets edge cases wrong.

## 77: When should you render the list in a portal?

Use a portal when a parent has `overflow: hidden`, a transform or a low z-index that would clip or hide the list. `createPortal` from `react-dom` renders the list in `document.body` while keeping the React tree the same.

## 78: How do you compare object values in a select?

Compare by a stable key, such as an id, not by object reference. Two objects with the same id from two fetches are not equal in JavaScript. Pass a function that returns the key, and use it for equality and for the React `key` prop.

## 79: How does TanStack Select compare to react-select today?

react-select ships a full styled component that many teams already use, and its API is stable. TanStack Select is headless and in alpha, and its React hooks are not written yet. Use react-select for a project that ships soon, and watch TanStack Select for a future switch.

## 80: How does TanStack Select compare to Downshift or Headless UI?

Downshift gives you hooks such as `useSelect` and `useCombobox`, and it has been used for years. Headless UI gives you unstyled components such as Listbox and Combobox for React and Vue. Both are stable. TanStack Select is newer and has no stable hooks yet, so for a live project, choose one of these.

---

# Advanced Questions (81-120)

## 81: Why split a headless library into a core and adapters?

The state rules, filtering and keyboard logic do not depend on a framework. Putting them in a core means you test and fix them once. Each adapter then only maps the core to its framework's idioms, such as hooks or signals.

## 82: What belongs in the core and what belongs in an adapter?

The core holds the state machine, the option model, filtering helpers and keyboard transitions. The adapter holds hooks, context, refs and the wiring to the framework's render cycle. If a function needs React or Solid, it belongs in the adapter.

## 83: How would you design the core state?

Use a pure state object with a reducer-style `transition(state, event)` function. Each user event produces a new state with no side effects. Side effects, such as focusing an element or fetching data, stay in the adapter. This makes the core easy to test without a DOM.

## 84: How do you test the core without a DOM?

Call the transition function directly with a state and an event, then check the new state. Run these tests in Vitest with no browser. Keep the DOM tests for the adapter, where focus and ARIA attributes are real.

## 85: How do you handle server rendering and hydration for a select?

Generate ids with `useId` so the server and client produce the same markup. Keep the closed state the same on both sides. Do not read `window` or measure the DOM during render, since the server has none.

## 86: How do you keep the accessible name in sync with the visible label?

Use one source for both: the visible label text. Connect the input with `aria-labelledby` pointing at the label id. If the label changes, the accessible name changes with it, and no second string needs updating.

## 87: What is the difference between a listbox and a combobox pattern?

A listbox is a list the user picks from, and focus usually sits on the list. A combobox has a text input that controls a popup. The ARIA pattern for each has different keyboard rules, so choose the one that matches the interaction.

## 88: How do you announce a selection to screen reader users?

Update a polite live region with the selected label, such as "Germany selected". Keep the message short. Do not announce on every arrow key press, or the output becomes noise.

## 89: How do you handle IME input in an autocomplete?

Track `compositionstart` and `compositionend` on the input. While composition is active, do not commit the highlighted option on Enter, and do not run the search on each intermediate keystroke. Otherwise, East Asian and other IME users see broken input.

## 90: How do you handle focus when the list opens?

Keep focus on the input for a combobox. For a listbox button, move focus to the first selected option, or the first option when nothing is selected. Restore focus to the trigger when the list closes.

## 91: How do you keep the highlighted option visible when the list scrolls?

Call `scrollIntoView({ block: 'nearest' })` on the active option element when its index changes. The `nearest` value avoids jumping the whole page. Use a ref map or a query by id to find the element.

## 92: How do you prevent the list from re-rendering on every keystroke?

Memoize each option row with `React.memo` and pass stable callbacks. Keep the query state in the component that owns the input, and pass only the filtered list down. Profile before you add memoization everywhere.

## 93: How do you handle a list with thousands of options?

Virtualize the list so only visible rows exist in the DOM. TanStack Virtual does this for React and other frameworks. Keep the virtual rows linked to the ARIA listbox with the right `aria-setsize` and `aria-posinset` values, or screen readers report the wrong count.

## 94: How do you avoid race conditions in an async search?

Cancel the previous request when a new query starts. With `fetch`, pass an `AbortSignal`. With TanStack Query, the query key already separates results, so a stale response does not overwrite the newest one.

```js
const controller = new AbortController();
fetch(url, { signal: controller.signal });
// call controller.abort() when the query changes
```

## 95: How do you render option labels from a server safely?

Render them as text. React escapes text children by default. Do not use `dangerouslySetInnerHTML` for labels, since a compromised or careless API could inject script. If you must show formatted text, sanitize it on the server.

## 96: Should the server trust the selected value?

No. Validate the submitted value on the server against the allowed set. A client-side select only limits the choice in the UI. A user can send any value with a direct request.

## 97: How should you handle breaking changes in an alpha library?

Pin the exact version, read the changelog before you upgrade, and keep the library behind your own wrapper component. The wrapper is the only file that imports the library. Changes then touch one place.

## 98: Why wrap an alpha library in your own component?

It limits the blast radius. Your app code uses your own props, such as `options`, `value` and `onChange`. If the library's API changes, you update the wrapper once and the rest of the app stays the same.

## 99: What do Changesets do for a library like this?

Each change adds a small markdown file that names the affected packages and the bump type. When it is time to release, the tool reads those files, bumps the versions and writes the changelog. This makes release notes part of each pull request.

## 100: Why does the repo use pnpm workspaces?

Workspaces link the local packages in the same repo, so each package can depend on the others by name. Shared dependencies are installed once, which keeps the install small and the versions consistent.

## 101: What does Knip do in this repo?

Knip finds unused files, exports and dependencies. It fits the rule against barrel files, because unused re-exports show up in its report. Run it in CI to catch dead code before it ships.

## 102: How does Nx help a monorepo?

Nx runs tasks, such as build and test, in dependency order. It caches results, so unchanged packages skip work. The `nx.json` file defines the task graph for the repo.

## 103: How do you test behavior rather than implementation?

Assert on what the user can see and do: the selected label, the open state exposed through `aria-expanded`, and the options in the listbox. Avoid checking internal state or hook return values, since those change during a refactor.

## 104: How do you design the option model?

Use one shape for every option, such as `{ value, label, disabled, group }`. Let the consumer pass a function for the value key and the label. This keeps the component working with plain strings and with objects.

## 105: How do you design controlled and uncontrolled modes in a headless library?

Accept an optional `value` prop. If it is set, the component is controlled and calls `onChange`. If it is not set, the component keeps its own state and uses an optional `defaultValue`. This is the same pattern many form libraries use.

## 106: How do you support single and multi-select with one state model?

Store the value as an array in the core and treat single-select as a list with at most one item. The adapter exposes the single value when the mode is single. One reducer then covers both modes.

## 107: How do you type a generic select in TypeScript?

Make the option type a generic, so the value type flows from the options to the callback. The `onChange` argument then matches the value type, not a plain `string`. Use `const` type parameters if you want literal types from the option list.

```ts
type Option<T> = { value: T; label: string };

function useSelect<T>(options: Option<T>[]) {
  // the value type T flows from options to onChange
}
```

## 108: How would you build a country picker with 250 entries?

Keep the list in memory, filter on each keystroke, and render with virtualization if the list is long. Group by region if it helps users scan. Keep the selected value as the ISO code, and show the name.

## 109: How would you build a user search with a slow API?

Debounce the input, use a query key with the search text, and keep previous results on screen while the next request runs. Show a loading state in a live region. Abort or ignore stale responses. Set a minimum query length to cut down on requests.

## 110: How do you keep a select usable inside a modal?

Trap focus inside the modal and render the list in a portal inside the modal's stacking context. Close the list on Escape before closing the modal. Test the Escape order, since two listeners can both fire.

## 111: How do you show validation errors for a select in a form?

Show the error after the first blur or the first submit, not on every change. Link the message with `aria-describedby`, and move focus to the first invalid field on submit. Keep the same rules on the server.

## 112: When should you use the native select on mobile?

Use the native select when the list is short and the native picker is good, since it gives mobile users a familiar wheel or sheet. Use a custom select for search, grouping or custom rendering. Test with real devices, since the native picker differs by platform.

## 113: How do you support right-to-left languages?

Use logical CSS properties, such as `inset-inline-start`, and let the document direction set the layout. Keep the arrow keys tied to the reading order, not the physical direction, so the list behaves the same in both directions.

## 114: How do you localize the labels in a headless select?

Pass the text for "no results", "loading" and "remove" as props, or read them from your i18n library. Do not hard-code English strings in the core. Keep the option labels translated by the data source.

## 115: The team ships in two weeks. Would you pick TanStack Select?

No. It is alpha, the packages are not on npm at the names in the docs, and the React hooks are not written. Pick react-select or a stable headless library, and keep the wrapper rule in mind for a later move.

## 116: How do you contribute to TanStack Select?

Read CONTRIBUTING.md, install pnpm, run `pnpm install` and `pnpm dev`, then make a focused change with tests. Add a changeset for any change that affects a published package. Open a pull request with a short description of the behavior change.

## 117: What is the path to a stable 1.0 release?

The repo does not publish a roadmap or a 1.0 date. Watch the releases and the changesets for signs of API stability. Do not assume a date.

## 118: How would you test the core transitions with no framework?

Write Vitest tests that call each transition with a starting state and an event, then check the next state. Cover the edge cases: empty options, all options disabled and wrap-around at the ends. The tests run in milliseconds and need no DOM.

## 119: How would you judge if the project is still maintained?

Check the commit dates, open issues, releases and the changeset history. In this check, the most recent commit on the default branch was dated April 27, 2025, and there were 7 open pull requests. Before you adopt a library, confirm it has recent activity.

## 120: Walk through a design review for a select used in a checkout flow.

Ask what the select must do: country or card type, short or long list, search or not, single or multi. Pick the simplest control that meets the need, such as the native select for a short list. Wrap any library behind your own component, test keyboard and screen reader behavior, validate on the server, and plan for a rollback if the library changes.
