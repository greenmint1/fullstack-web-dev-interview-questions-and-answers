# PrimeReact Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target PrimeReact 11.2.4, which needs React 19 or newer and splits the library into unstyled primitives (`primereact`) and themed components (`@primereact/ui`). PrimeReact 10.x is covered as legacy, and the questions on migrating from v10 to v11 explain what changed.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is PrimeReact and who maintains it?](#1-what-is-primereact-and-who-maintains-it)
- [2: What changed between PrimeReact 10 and PrimeReact 11?](#2-what-changed-between-primereact-10-and-primereact-11)
- [3: What does each PrimeReact 11 package provide?](#3-what-does-each-primereact-11-package-provide)
- [4: Which React version does PrimeReact 11 support?](#4-which-react-version-does-primereact-11-support)
- [5: How do you install the themed PrimeReact 11 components?](#5-how-do-you-install-the-themed-primereact-11-components)
- [6: How do you install the unstyled primitives only?](#6-how-do-you-install-the-unstyled-primitives-only)
- [7: How do you import a PrimeReact 11 component?](#7-how-do-you-import-a-primereact-11-component)
- [8: Why does the package use one subpath per component?](#8-why-does-the-package-use-one-subpath-per-component)
- [9: What does PrimeReactProvider do?](#9-what-does-primereactprovider-do)
- [10: What is a theme preset in PrimeReact 11?](#10-what-is-a-theme-preset-in-primereact-11)
- [11: Which presets does @primeuix/themes ship?](#11-which-presets-does-primeuixthemes-ship)
- [12: How do you apply the Aura preset to the whole app?](#12-how-do-you-apply-the-aura-preset-to-the-whole-app)
- [13: What is the PrimeUI license key for?](#13-what-is-the-primeui-license-key-for)
- [14: How does the PrimeUI license differ from the v10 MIT license?](#14-how-does-the-primeui-license-differ-from-the-v10-mit-license)
- [15: Who qualifies for the free PrimeUI Community License?](#15-who-qualifies-for-the-free-primeui-community-license)
- [16: What is the Commercial PrimeUI license?](#16-what-is-the-commercial-primeui-license)
- [17: What does the pass-through (pt) prop do?](#17-what-does-the-pass-through-pt-prop-do)
- [18: What are the severity values of the Button component?](#18-what-are-the-severity-values-of-the-button-component)
- [19: What does the variant prop of Button control?](#19-what-does-the-variant-prop-of-button-control)
- [20: What sizes can a PrimeReact Button use?](#20-what-sizes-can-a-primereact-button-use)
- [21: How do you add an icon to a PrimeReact 11 button?](#21-how-do-you-add-an-icon-to-a-primereact-11-button)
- [22: How do you build a select box with the Select primitive?](#22-how-do-you-build-a-select-box-with-the-select-primitive)
- [23: How do you read the selected value of a Select?](#23-how-do-you-read-the-selected-value-of-a-select)
- [24: How do you open and close a Dialog in PrimeReact 11?](#24-how-do-you-open-and-close-a-dialog-in-primereact-11)
- [25: What do the modal and dismissable props do on a Dialog?](#25-what-do-the-modal-and-dismissable-props-do-on-a-dialog)
- [26: What does position do on a Dialog?](#26-what-does-position-do-on-a-dialog)
- [27: What is the DataTable component for?](#27-what-is-the-datatable-component-for)
- [28: Why did the DataTable rows prop change from value to data?](#28-why-did-the-datatable-rows-prop-change-from-value-to-data)
- [29: What does dataKey do in a DataTable?](#29-what-does-datakey-do-in-a-datatable)
- [30: How do you turn on pagination in a DataTable?](#30-how-do-you-turn-on-pagination-in-a-datatable)
- [31: How do you sort a DataTable column by default?](#31-how-do-you-sort-a-datatable-column-by-default)
- [32: How does the DataTable selection work?](#32-how-does-the-datatable-selection-work)
- [33: What are the filter match modes in PrimeReact 11?](#33-what-are-the-filter-match-modes-in-primereact-11)
- [34: What is a compound component?](#34-what-is-a-compound-component)
- [35: What is the difference between a primitive and a themed component?](#35-what-is-the-difference-between-a-primitive-and-a-themed-component)
- [36: What does the Select.Trigger part render?](#36-what-does-the-selecttrigger-part-render)
- [37: How do you let the user pick several values in a Select?](#37-how-do-you-let-the-user-pick-several-values-in-a-select)
- [38: What does filter do on a Select?](#38-what-does-filter-do-on-a-select)
- [39: What does the ripple setting do?](#39-what-does-the-ripple-setting-do)
- [40: What does inputVariant control?](#40-what-does-inputvariant-control)
- [41: What is the preflight option?](#41-what-is-the-preflight-option)
- [42: What is the zIndex setting for?](#42-what-is-the-zindex-setting-for)
- [43: What is the defaults prop on PrimeReactProvider?](#43-what-is-the-defaults-prop-on-primereactprovider)
- [44: What does the locale prop do?](#44-what-does-the-locale-prop-do)
- [45: What does the usePrimeReact hook return?](#45-what-does-the-useprimereact-hook-return)
- [46: What is useTheme used for?](#46-what-is-usetheme-used-for)
- [47: What are design tokens in a PrimeReact preset?](#47-what-are-design-tokens-in-a-primereact-preset)
- [48: Which component families does PrimeReact 11 cover?](#48-which-component-families-does-primereact-11-cover)
- [49: How does PrimeReact support TypeScript?](#49-how-does-primereact-support-typescript)
- [50: How do you use PrimeReact 10 styles inside a v11 app?](#50-how-do-you-use-primereact-10-styles-inside-a-v11-app)

### Moderate Questions (51-100)

- [51: How do you set up PrimeReact 11 in a Next.js App Router project?](#51-how-do-you-set-up-primereact-11-in-a-nextjs-app-router-project)
- [52: Why does the PrimeReactProvider need 'use client'?](#52-why-does-the-primereactprovider-need-use-client)
- [53: How does server-side rendering affect the styles?](#53-how-does-server-side-rendering-affect-the-styles)
- [54: How do you change the primary color with definePreset?](#54-how-do-you-change-the-primary-color-with-definepreset)
- [55: When do you use updatePrimaryPalette instead of definePreset?](#55-when-do-you-use-updateprimarypalette-instead-of-definepreset)
- [56: How do you turn on dark mode in PrimeReact 11?](#56-how-do-you-turn-on-dark-mode-in-primereact-11)
- [57: How do you control the order of PrimeReact styles with Tailwind CSS?](#57-how-do-you-control-the-order-of-primereact-styles-with-tailwind-css)
- [58: How do you style one internal part of a themed component?](#58-how-do-you-style-one-internal-part-of-a-themed-component)
- [59: When should you use pt on the provider instead of on each component?](#59-when-should-you-use-pt-on-the-provider-instead-of-on-each-component)
- [60: What is the difference between defaults and pt?](#60-what-is-the-difference-between-defaults-and-pt)
- [61: How do you bind a Select to React Hook Form?](#61-how-do-you-bind-a-select-to-react-hook-form)
- [62: How do you close a Dialog after an async save succeeds?](#62-how-do-you-close-a-dialog-after-an-async-save-succeeds)
- [63: How do you make a Dialog fill the screen on small devices?](#63-how-do-you-make-a-dialog-fill-the-screen-on-small-devices)
- [64: How do you add a server-side search to a Select?](#64-how-do-you-add-a-server-side-search-to-a-select)
- [65: How do you show a message when a Select has no matching options?](#65-how-do-you-show-a-message-when-a-select-has-no-matching-options)
- [66: How do you load DataTable pages from the server?](#66-how-do-you-load-datatable-pages-from-the-server)
- [67: How do you sort a DataTable on the server?](#67-how-do-you-sort-a-datatable-on-the-server)
- [68: How do you select rows with a checkbox column?](#68-how-do-you-select-rows-with-a-checkbox-column)
- [69: How do you keep row expansion state in a DataTable?](#69-how-do-you-keep-row-expansion-state-in-a-datatable)
- [70: How do you allow column resizing and reordering?](#70-how-do-you-allow-column-resizing-and-reordering)
- [71: How do you group rows in a DataTable?](#71-how-do-you-group-rows-in-a-datatable)
- [72: How do you wrap tests with PrimeReactProvider?](#72-how-do-you-wrap-tests-with-primereactprovider)
- [73: How do you test a Dialog that renders through a Portal?](#73-how-do-you-test-a-dialog-that-renders-through-a-portal)
- [74: What does the error "PrimeReactProvider not found" mean?](#74-what-does-the-error-primereactprovider-not-found-mean)
- [75: Why do Select and Dialog show hydration warnings in Next.js?](#75-why-do-select-and-dialog-show-hydration-warnings-in-nextjs)
- [76: How do you migrate a v10 Dropdown to a v11 Select?](#76-how-do-you-migrate-a-v10-dropdown-to-a-v11-select)
- [77: How do you migrate a v10 MultiSelect to v11?](#77-how-do-you-migrate-a-v10-multiselect-to-v11)
- [78: How do you migrate a v10 Calendar to DatePicker?](#78-how-do-you-migrate-a-v10-calendar-to-datepicker)
- [79: How do you migrate a v10 InputSwitch to ToggleSwitch?](#79-how-do-you-migrate-a-v10-inputswitch-to-toggleswitch)
- [80: How do you migrate v10 Password and Steps components?](#80-how-do-you-migrate-v10-password-and-steps-components)
- [81: How do you migrate a v10 OverlayPanel to Popover?](#81-how-do-you-migrate-a-v10-overlaypanel-to-popover)
- [82: How do you replace the v10 theme CSS imports?](#82-how-do-you-replace-the-v10-theme-css-imports)
- [83: How do you move the v10 provider settings to v11?](#83-how-do-you-move-the-v10-provider-settings-to-v11)
- [84: How do you replace components that are missing in v11.2.4?](#84-how-do-you-replace-components-that-are-missing-in-v1124)
- [85: How do you migrate the v10 Column markup to v11 parts?](#85-how-do-you-migrate-the-v10-column-markup-to-v11-parts)
- [86: How do you migrate PrimeIcons CSS classes to @primeicons/react?](#86-how-do-you-migrate-primeicons-css-classes-to-primeiconsreact)
- [87: How do you store the PrimeUI license key in a Next.js app?](#87-how-do-you-store-the-primeui-license-key-in-a-nextjs-app)
- [88: How do you pass locale messages to the provider?](#88-how-do-you-pass-locale-messages-to-the-provider)
- [89: How do you make a full-width raised rounded Button?](#89-how-do-you-make-a-full-width-raised-rounded-button)
- [90: How do you make a Dialog draggable without letting it leave the screen?](#90-how-do-you-make-a-dialog-draggable-without-letting-it-leave-the-screen)
- [91: What is the difference between modal and trapped on a Dialog?](#91-what-is-the-difference-between-modal-and-trapped-on-a-dialog)
- [92: How does the appendTo prop change where a Dialog renders?](#92-how-does-the-appendto-prop-change-where-a-dialog-renders)
- [93: How do you test keyboard use of a Select?](#93-how-do-you-test-keyboard-use-of-a-select)
- [94: How do you associate a label with a PrimeReact input?](#94-how-do-you-associate-a-label-with-a-primereact-input)
- [95: How do you show a validation error on a Select?](#95-how-do-you-show-a-validation-error-on-a-select)
- [96: How do you lazy load a DataTable in Next.js?](#96-how-do-you-lazy-load-a-datatable-in-nextjs)
- [97: When should a team choose the styled packages over the primitives?](#97-when-should-a-team-choose-the-styled-packages-over-the-primitives)
- [98: How do you use PrimeReact primitives with Tailwind CSS?](#98-how-do-you-use-primereact-primitives-with-tailwind-css)
- [99: How do you switch themes at runtime?](#99-how-do-you-switch-themes-at-runtime)
- [100: How do you write a test that checks a Select value with Testing Library?](#100-how-do-you-write-a-test-that-checks-a-select-value-with-testing-library)

### Advanced Questions (101-150)

- [101: How is PrimeReact 11 layered internally?](#101-how-is-primereact-11-layered-internally)
- [102: What does @primereact/core contribute to every component?](#102-what-does-primereactcore-contribute-to-every-component)
- [103: How does the themed layer generate CSS?](#103-how-does-the-themed-layer-generate-css)
- [104: How does the CSS layer order decide which style wins?](#104-how-does-the-css-layer-order-decide-which-style-wins)
- [105: What does preflight do, and when should you turn it off?](#105-what-does-preflight-do-and-when-should-you-turn-it-off)
- [106: What is isolation and when do you need withIsolation?](#106-what-is-isolation-and-when-do-you-need-withisolation)
- [107: How does withShadowRoot help with shadow DOM?](#107-how-does-withshadowroot-help-with-shadow-dom)
- [108: Why does withIsolation need a unique key?](#108-why-does-withisolation-need-a-unique-key)
- [109: How does the license check run?](#109-how-does-the-license-check-run)
- [110: How does tree shaking reduce the bundle?](#110-how-does-tree-shaking-reduce-the-bundle)
- [111: What does a preset cost in bundle size?](#111-what-does-a-preset-cost-in-bundle-size)
- [112: How does pass-through merging work for sections and props?](#112-how-does-pass-through-merging-work-for-sections-and-props)
- [113: How do you apply pass-through to every instance of a component?](#113-how-do-you-apply-pass-through-to-every-instance-of-a-component)
- [114: How do design tokens reach the components?](#114-how-do-design-tokens-reach-the-components)
- [115: How do you extend a preset without copying it?](#115-how-do-you-extend-a-preset-without-copying-it)
- [116: How do you check that a custom palette has enough contrast?](#116-how-do-you-check-that-a-custom-palette-has-enough-contrast)
- [117: How should you handle focus in a PrimeReact Dialog?](#117-how-should-you-handle-focus-in-a-primereact-dialog)
- [118: How does the Select handle controlled and uncontrolled state?](#118-how-does-the-select-handle-controlled-and-uncontrolled-state)
- [119: How do you handle very large option lists in a Select?](#119-how-do-you-handle-very-large-option-lists-in-a-select)
- [120: How do you handle very large data sets in a DataTable?](#120-how-do-you-handle-very-large-data-sets-in-a-datatable)
- [121: How do row expansion and selection interact in a DataTable?](#121-how-do-row-expansion-and-selection-interact-in-a-datatable)
- [122: How do you keep a DataTable column order and width between sessions?](#122-how-do-you-keep-a-datatable-column-order-and-width-between-sessions)
- [123: How does the groupField option interact with sorting?](#123-how-does-the-groupfield-option-interact-with-sorting)
- [124: How do you migrate a large app from v10 to v11 in steps?](#124-how-do-you-migrate-a-large-app-from-v10-to-v11-in-steps)
- [125: What should a team check before it upgrades from v10 to v11?](#125-what-should-a-team-check-before-it-upgrades-from-v10-to-v11)
- [126: What does the v10 unstyled mode look like in v11?](#126-what-does-the-v10-unstyled-mode-look-like-in-v11)
- [127: How does v10 unstyled mode compare with the v11 primitives?](#127-how-does-v10-unstyled-mode-compare-with-the-v11-primitives)
- [128: What is the difference between v10 PrimeReactContext and v11 PrimeReactContext?](#128-what-is-the-difference-between-v10-primereactcontext-and-v11-primereactcontext)
- [129: Why does v10 PrimeReact (the default export) appear in old code?](#129-why-does-v10-primereact-the-default-export-appear-in-old-code)
- [130: How do you choose between Tailwind CSS and a PrimeReact preset?](#130-how-do-you-choose-between-tailwind-css-and-a-primereact-preset)
- [131: What are the trade-offs of the styled @primereact/ui package?](#131-what-are-the-trade-offs-of-the-styled-primereactui-package)
- [132: What are the trade-offs of building on the primitives alone?](#132-what-are-the-trade-offs-of-building-on-the-primitives-alone)
- [133: Which license tier should a small startup choose?](#133-which-license-tier-should-a-small-startup-choose)
- [134: How do you handle the license for a monorepo with several apps?](#134-how-do-you-handle-the-license-for-a-monorepo-with-several-apps)
- [135: How do you keep the v10 and v11 packages side by side during a migration?](#135-how-do-you-keep-the-v10-and-v11-packages-side-by-side-during-a-migration)
- [136: What should you check in the primereact package exports after an upgrade?](#136-what-should-you-check-in-the-primereact-package-exports-after-an-upgrade)
- [137: How do you monitor PrimeReact performance in production?](#137-how-do-you-monitor-primereact-performance-in-production)
- [138: How do you reduce the render cost of a DataTable with many rows?](#138-how-do-you-reduce-the-render-cost-of-a-datatable-with-many-rows)
- [139: How do you keep a Select fast with a large option list?](#139-how-do-you-keep-a-select-fast-with-a-large-option-list)
- [140: What is a safe approach for user-provided HTML in a DataTable cell?](#140-what-is-a-safe-approach-for-user-provided-html-in-a-datatable-cell)
- [141: How do you protect a server-paged DataTable from abusive requests?](#141-how-do-you-protect-a-server-paged-datatable-from-abusive-requests)
- [142: How does accessibility depend on the chosen layer?](#142-how-does-accessibility-depend-on-the-chosen-layer)
- [143: How do you check the color contrast of a Select trigger in dark mode?](#143-how-do-you-check-the-color-contrast-of-a-select-trigger-in-dark-mode)
- [144: How do you handle focus and keyboard order in a Dialog with a form?](#144-how-do-you-handle-focus-and-keyboard-order-in-a-dialog-with-a-form)
- [145: What is the trade-off of dismissable={false} on a Dialog?](#145-what-is-the-trade-off-of-dismissablefalse-on-a-dialog)
- [146: How do you run several PrimeReact apps on one page without style clashes?](#146-how-do-you-run-several-primereact-apps-on-one-page-without-style-clashes)
- [147: How do you support a multi-tenant product with a different theme per customer?](#147-how-do-you-support-a-multi-tenant-product-with-a-different-theme-per-customer)
- [148: Why is the license key visible in the browser, and what does that mean for a team?](#148-why-is-the-license-key-visible-in-the-browser-and-what-does-that-mean-for-a-team)
- [149: When should you pick PrimeReact 11 over another React component library?](#149-when-should-you-pick-primereact-11-over-another-react-component-library)
- [150: What is the most common mistake when upgrading to PrimeReact 11?](#150-what-is-the-most-common-mistake-when-upgrading-to-primereact-11)

---

# Easy Questions (1-50)

## 1: What is PrimeReact and who maintains it?

PrimeReact is a set of React UI components published by PrimeTek Informatics on npm as `primereact`. In version 11 the project is split into two layers: unstyled primitives in the `primereact` package, and themed, ready-to-use components in `@primereact/ui`. Both layers handle behavior, keyboard navigation and ARIA attributes, so the choice is mostly about how much visual control you want to write yourself.

## 2: What changed between PrimeReact 10 and PrimeReact 11?

Version 11 is a major release with several breaking changes. It requires React 19 or newer, it replaces CSS theme files with design token presets passed to `PrimeReactProvider`, and it moves the provider to `@primereact/core`. Several components were renamed, and the DataTable rows prop changed from `value` to `data`. The license also moved from MIT (v10) to the PrimeUI License (v11).

```tsx
// Legacy PrimeReact 10
import { PrimeReactProvider } from "primereact/api";
import { Dropdown } from "primereact/dropdown";

// PrimeReact 11
import { PrimeReactProvider } from "@primereact/core";
import { Select } from "primereact/select";
```

## 3: What does each PrimeReact 11 package provide?

The `primereact` package contains the unstyled primitives, such as `Select.Root` and `Dialog.Root`, and ships no CSS. `@primereact/ui` contains the themed components, such as `Button` and `DataTable`, which build on the primitives and on `@primereact/styles`. `@primereact/core` holds `PrimeReactProvider` and the configuration hooks, `@primeuix/themes` holds the design token presets, and `@primeicons/react` provides icon components.

## 4: Which React version does PrimeReact 11 support?

The peer dependency for both `react` and `react-dom` is `>=19.0.0`, so PrimeReact 11 does not run on React 18 or older. PrimeReact 10 accepted React 17, 18 and 19 through its peer range, so a project on React 18 has to stay on v10 or upgrade React first.

## 5: How do you install the themed PrimeReact 11 components?

Install the styled package, the preset package and the icon package together. The `@primereact/ui` package pulls in `primereact`, `@primereact/core` and `@primereact/styles` as its own dependencies.

```bash
npm install @primereact/ui @primeuix/themes @primeicons/react
```

## 6: How do you install the unstyled primitives only?

Install the `primereact` package if you want to bring your own styles, for example with Tailwind CSS. The package has no CSS and does not need a preset to render. The application should still be wrapped once with `PrimeReactProvider` from `@primereact/core`, because the primitives read their configuration from that provider.

```bash
npm install primereact
```

## 7: How do you import a PrimeReact 11 component?

Each component has its own subpath. Primitives come from `primereact/<name>` and themed components come from `@primereact/ui/<name>`. Using the subpath keeps the bundle small, because each subpath only includes the code for that component.

```tsx
import { Select } from "primereact/select"; // primitive parts, no styles
import { Button } from "@primereact/ui/button"; // themed component
```

## 8: Why does the package use one subpath per component?

The package `exports` map sends `./*` to a per-component entry point, and the package sets `sideEffects` to `false`. A bundler can therefore drop every component you do not import. This matters for a library with dozens of components, because a single root import would pull in code for the whole set.

## 9: What does PrimeReactProvider do?

`PrimeReactProvider` is the root configuration component. It takes the theme preset, the license key, the locale, the default pass-through options, the z-index values and a few global flags. Components and hooks below it read that configuration through context, and `usePrimeReact` throws an error when no provider is above the component.

```tsx
"use client";

import { PrimeReactProvider } from "@primereact/core";
import Aura from "@primeuix/themes/aura";

export function Providers({ children }: { children: React.ReactNode }) {
  return (
    <PrimeReactProvider theme={{ preset: Aura }}>{children}</PrimeReactProvider>
  );
}
```

## 10: What is a theme preset in PrimeReact 11?

A preset is an object of design tokens, such as the primary palette, surface colors, border radius and font settings. Presets replace the CSS theme files of v10. The provider applies the preset to every themed component, and the components read the tokens as CSS variables.

## 11: Which presets does @primeuix/themes ship?

The `@primeuix/themes` package version 2.0.3 ships four presets: Aura, Lara, Material and Nora. Each one is a separate subpath, so you import only the preset you use. Aura is the most common starting point in the PrimeReact 11 docs.

```ts
import Aura from "@primeuix/themes/aura";
import Lara from "@primeuix/themes/lara";
import Material from "@primeuix/themes/material";
import Nora from "@primeuix/themes/nora";
```

## 12: How do you apply the Aura preset to the whole app?

Pass the preset under `theme.preset` on `PrimeReactProvider`, and wrap the app once at the root. Every themed component under the provider then uses Aura. The preset is a plain object, so you can also change it at build time without touching any component.

```tsx
"use client";

import { PrimeReactProvider } from "@primereact/core";
import Aura from "@primeuix/themes/aura";

export function App({ children }: { children: React.ReactNode }) {
  return (
    <PrimeReactProvider
      theme={{ preset: Aura }}
      license={process.env.NEXT_PUBLIC_PRIMEUI_LICENSE}
    >
      {children}
    </PrimeReactProvider>
  );
}
```

## 13: What is the PrimeUI license key for?

The `license` prop on `PrimeReactProvider` takes the license token once, and the provider registers it on mount. The provider also checks the license when it mounts. If the key is missing or invalid, it logs a `[PrimeUI]` warning and shows a banner. Check that your app with the key set does not show the banner in production.

## 14: How does the PrimeUI license differ from the v10 MIT license?

PrimeReact 10 is under the MIT license, which allows commercial use without a key or fee. PrimeReact 11 is under the PrimeUI License, a commercial license with a free Community tier. Teams that upgrade need to check their eligibility before they ship v11 to production.

## 15: Who qualifies for the free PrimeUI Community License?

The Community License is free for organizations with less than $1,000,000 USD in annual gross revenue, fewer than 5 developers, fewer than 10 employees and less than $3,000,000 USD in venture capital or outside funding. Individuals, students, non-profits and non-commercial open source projects also qualify. The Community License requires annual renewal by confirming that you still qualify.

## 16: What is the Commercial PrimeUI license?

The Commercial License is for organizations that do not qualify for the Community License. It is licensed per developer and is perpetual, with one year of updates included. Renewal is optional and extends access to new versions. The Commercial Suite also includes PrimeBlocks, Theme Designer, the PrimeUI Pro components and premium support.

## 17: What does the pass-through (pt) prop do?

Pass-through lets you set attributes, classes and props on the internal DOM nodes of a component without forking it. You can pass `pt` to a component for one instance, or to `PrimeReactProvider` for every component in the app. It is the main way to adjust a themed component beyond what the preset covers.

```tsx
import { Button } from "@primereact/ui/button";

<Button pt={{ root: { className: "my-button" } }}>Save</Button>;
```

## 18: What are the severity values of the Button component?

The `severity` prop changes the color role of a button. The typed values are `secondary`, `info`, `success`, `warn`, `help`, `danger` and `contrast`. The prop also accepts any other string, which is typed as `string & {}`, so custom severities can be added through the preset or pass-through.

```tsx
import { Button } from "@primereact/ui/button";

<Button severity="danger">Delete account</Button>;
```

## 19: What does the variant prop of Button control?

The `variant` prop changes the visual style of the button. It accepts `outlined`, `text` and `link`, and the default is a filled button. Use `text` for low-emphasis actions, such as a cancel button in a toolbar, and `link` for actions that should look like a hyperlink.

```tsx
import { Button } from '@primereact/ui/button';

<Button variant="outlined">Cancel</Button>
<Button variant="text">Skip</Button>
```

## 20: What sizes can a PrimeReact Button use?

The `size` prop accepts `small`, `normal` and `large`. Pick `small` for dense toolbars and tables, and `large` for a primary call to action on a landing page.

```tsx
import { Button } from '@primereact/ui/button';

<Button size="small">Edit</Button>
<Button size="large">Get started</Button>;
```

## 21: How do you add an icon to a PrimeReact 11 button?

Icons come from `@primeicons/react`, which exports one component per icon from its own subpath. Place the icon as a child of the button, next to the label. Use `iconOnly` when the button has no text, and give it an accessible name with `aria-label`.

```tsx
import { Button } from "@primereact/ui/button";
import { Save } from "@primeicons/react/save";

<Button>
  <Save />
  Save
</Button>;

<Button iconOnly aria-label="Save">
  <Save />
</Button>;
```

## 22: How do you build a select box with the Select primitive?

`Select` is a compound component. `Select.Root` holds the state and the option props, and the parts (`Trigger`, `Value`, `Indicator`, `Portal`, `Positioner`, `Popup` and `List`) render the markup. The `options`, `optionLabel` and `optionValue` props tell the root how to read each item.

```tsx
import { Select } from "primereact/select";
import { ChevronDown } from "@primeicons/react/chevron-down";

const languages = [
  { label: "TypeScript", value: "ts" },
  { label: "JavaScript", value: "js" },
];

export function LanguagePicker() {
  return (
    <Select.Root options={languages} optionLabel="label" optionValue="value">
      <Select.Trigger className="flex w-56 items-center justify-between rounded-md border px-3 py-2">
        <Select.Value placeholder="Select a language" />
        <Select.Indicator>
          <ChevronDown />
        </Select.Indicator>
      </Select.Trigger>
      <Select.Portal>
        <Select.Positioner>
          <Select.Popup className="rounded-md border bg-white shadow-lg">
            <Select.List />
          </Select.Popup>
        </Select.Positioner>
      </Select.Portal>
    </Select.Root>
  );
}
```

## 23: How do you read the selected value of a Select?

Pass `onValueChange` to `Select.Root`. The callback receives an event object, and the selected value is on `event.value`. Use `value` for controlled mode, or `defaultValue` when the component should manage its own state.

```tsx
import { useState } from "react";
import { Select } from "primereact/select";

export function RolePicker({
  options,
}: {
  options: { label: string; value: string }[];
}) {
  const [role, setRole] = useState<string | undefined>(undefined);

  return (
    <Select.Root
      options={options}
      optionLabel="label"
      optionValue="value"
      value={role}
      onValueChange={(event) => setRole(event.value as string)}
    >
      <Select.Trigger>
        <Select.Value placeholder="Choose a role" />
      </Select.Trigger>
    </Select.Root>
  );
}
```

## 24: How do you open and close a Dialog in PrimeReact 11?

Use the `Dialog` namespace from `primereact/dialog`. `Dialog.Root` takes `open` and `onOpenChange`, and the event object's `value` is the next open state. Place `Dialog.Trigger` where the user clicks to open the dialog, and put the content in `Dialog.Popup` inside `Dialog.Portal`.

```tsx
import { useState } from "react";
import { Dialog } from "primereact/dialog";

export function ConfirmDialog() {
  const [open, setOpen] = useState(false);

  return (
    <Dialog.Root
      open={open}
      onOpenChange={(event) => setOpen(event.value ?? false)}
    >
      <Dialog.Trigger>Delete project</Dialog.Trigger>
      <Dialog.Portal>
        <Dialog.Backdrop />
        <Dialog.Positioner>
          <Dialog.Popup>
            <Dialog.Title>Delete this project?</Dialog.Title>
            <Dialog.Close>Cancel</Dialog.Close>
          </Dialog.Popup>
        </Dialog.Positioner>
      </Dialog.Portal>
    </Dialog.Root>
  );
}
```

## 25: What do the modal and dismissable props do on a Dialog?

`modal` blocks interaction with the page behind the dialog, and `dismissable` controls whether a click outside the popup closes it. The primitive also exposes `closeOnEscape` and `blockScroll`. Set `dismissable={false}` for a form that must not lose data when the user clicks the backdrop by mistake.

```tsx
<Dialog.Root
  open={open}
  onOpenChange={(e) => setOpen(e.value ?? false)}
  modal
  dismissable={false}
>
  {/* ...trigger and content */}
</Dialog.Root>
```

## 26: What does position do on a Dialog?

The `position` prop places the dialog in the viewport. The typed values are `center`, `top`, `bottom`, `left`, `right`, `topleft`, `topright`, `bottomleft` and `bottomright`. Use `left` or `right` for a side panel, and `center` for a standard confirmation box.

```tsx
<Dialog.Root
  open={open}
  onOpenChange={(e) => setOpen(e.value ?? false)}
  position="right"
>
  {/* ...trigger and content */}
</Dialog.Root>
```

## 27: What is the DataTable component for?

`DataTable` renders rows of data as a table, with optional sorting, filtering, selection, pagination, row expansion and column resizing. The primitive lives at `primereact/datatable` and the themed version at `@primereact/ui/datatable`. The table reads its rows from the `data` prop and assembles the markup from parts such as `Root`, `Table`, `THead`, `TBody` and `Row`.

## 28: Why did the DataTable rows prop change from value to data?

In v10 the rows were passed as `value`. In v11 the rows are passed as `data`. This is a common source of bugs during migration, because a table can render without errors while showing no rows. Rename the prop and check that the rows appear.

```tsx
// Legacy PrimeReact 10
<DataTable value={products} dataKey="id">{/* columns */}</DataTable>

// PrimeReact 11
<DataTable.Root data={products} dataKey="id">{/* parts */}</DataTable.Root>
```

## 29: What does dataKey do in a DataTable?

`dataKey` names the field that uniquely identifies each row, such as `id`. The table uses that field to track selection, row expansion and the keys in `selectedKeys` and `expandedKeys`. Without a stable key, selections can jump to the wrong row after sorting or after the data reloads.

```tsx
<DataTable.Root data={orders} dataKey="orderId" selectionMode="multiple">
  {/* parts */}
</DataTable.Root>
```

## 30: How do you turn on pagination in a DataTable?

Set `paginator` on the root and give `rows` the number of rows per page. Add `rowsPerPageOptions` to let the user choose a page size. The `onPageChange` callback fires with the page, the rows per page, the first row index and the page count.

```tsx
<DataTable.Root
  data={users}
  dataKey="id"
  paginator
  rows={10}
  rowsPerPageOptions={[10, 25, 50]}
  onPageChange={(e) => console.log(e.page, e.rows)}
>
  {/* parts */}
</DataTable.Root>
```

## 31: How do you sort a DataTable column by default?

Set `sortField` and `sortOrder` on the root for controlled sorting, or `defaultSortField` and `defaultSortOrder` for uncontrolled sorting. `SortOrder` is `1` for ascending, `-1` for descending and `0` for no sort. The `onSortChange` event gives you `field` and `order` when the user clicks a header.

```tsx
<DataTable.Root
  data={products}
  dataKey="id"
  defaultSortField="price"
  defaultSortOrder={1}
>
  {/* parts */}
</DataTable.Root>
```

## 32: How does the DataTable selection work?

Set `selectionMode` to `single` or `multiple`, and pass `selectedKeys` with `onSelectionChange` to control the selection. The selection is a record keyed by row key, such as `{ "42": true }`. The event also reports the `type` of selection, which is `row`, `checkbox`, `radio` or `all`.

```tsx
import { useState } from "react";
import { DataTable } from "primereact/datatable";

export function Selectable({ rows }: { rows: { id: string; name: string }[] }) {
  const [selected, setSelected] = useState<Record<string, boolean>>({});

  return (
    <DataTable.Root
      data={rows}
      dataKey="id"
      selectionMode="multiple"
      selectedKeys={selected}
      onSelectionChange={(e) => setSelected(e.value)}
    >
      {/* parts */}
    </DataTable.Root>
  );
}
```

## 33: What are the filter match modes in PrimeReact 11?

`FilterMatchMode` is exported from `primereact/datatable`. It is a read-only object of named constants such as `StartsWith`, `Contains`, `Equals`, `In`, `Between` and `DateIs`. In v10 the same constants were written in upper case, such as `CONTAINS`. Import the constant rather than typing its string value, so a typo becomes a compile error.

```tsx
import { FilterMatchMode } from "primereact/datatable";

console.log(FilterMatchMode.Contains); // "contains"
```

## 34: What is a compound component?

A compound component is one component made from several named parts that share state through context. `Select` and `Dialog` in v11 are compound components, because you assemble `Root`, `Trigger`, `Popup` and the other parts yourself. The parts can be nested, reordered or wrapped in your own markup without losing the behavior.

## 35: What is the difference between a primitive and a themed component?

A primitive gives you the state, the events, the keyboard handling and the ARIA attributes, but no colors, spacing or borders. A themed component uses the same primitive internally and adds the preset styles, so `Button` from `@primereact/ui/button` is built on `primereact/button`. Choose primitives when the design system is yours, and themed components when you want the PrimeReact look.

## 36: What does the Select.Trigger part render?

`Select.Trigger` is the element the user clicks or focuses to open the list. It holds the `Select.Value` and `Select.Indicator` children. Style the trigger for the closed state, and style `Select.Popup` for the open list.

## 37: How do you let the user pick several values in a Select?

Set `multiple` on `Select.Root` so the selection becomes an array of values. The `value` and `onValueChange` props then use arrays, and the trigger shows the selected labels.

```tsx
import { useState } from "react";
import { Select } from "primereact/select";

export function SkillPicker({
  skills,
}: {
  skills: { label: string; value: string }[];
}) {
  const [picked, setPicked] = useState<string[]>([]);

  return (
    <Select.Root
      multiple
      options={skills}
      optionLabel="label"
      optionValue="value"
      value={picked}
      onValueChange={(e) => setPicked(e.value as string[])}
    >
      <Select.Trigger>
        <Select.Value placeholder="Pick skills" />
      </Select.Trigger>
    </Select.Root>
  );
}
```

## 38: What does filter do on a Select?

Set `filter` to show a search box at the top of the list, so the user can narrow a long list. The `filterMatchMode` prop picks how the text is matched, with `contains`, `startsWith`, `endsWith` or `equals`. Listen to `onFilterValueChange` when the filtering should happen on the server.

```tsx
<Select.Root
  options={countries}
  optionLabel="name"
  optionValue="code"
  filter
  filterMatchMode="startsWith"
>
  {/* parts */}
</Select.Root>
```

## 39: What does the ripple setting do?

`ripple` is a boolean on `PrimeReactProvider` that turns on the ink ripple effect for components that support it. It is off by default in v11. Turn it on only when the design calls for it, because the effect adds markup and animation to every supported element.

```tsx
<PrimeReactProvider theme={{ preset: Aura }} ripple>
  {children}
</PrimeReactProvider>
```

## 40: What does inputVariant control?

`inputVariant` sets the default look of input fields to `outlined` or `filled`. It is a provider-level setting, so every input under the provider follows it without a prop on each field.

```tsx
<PrimeReactProvider theme={{ preset: Aura }} inputVariant="filled">
  {children}
</PrimeReactProvider>
```

## 41: What is the preflight option?

`preflight` is a provider setting that is `true` by default. It resets the browser defaults on the native elements that PrimeReact renders, such as buttons, inputs and lists. The reset sits in a CSS layer ordered before the app styles, so your styles still override it without `!important`.

```tsx
<PrimeReactProvider theme={{ preset: Aura }} preflight={false}>
  {children}
</PrimeReactProvider>
```

## 42: What is the zIndex setting for?

`zIndex` sets the base z-index for the overlay layers: `modal` (default 1100), `overlay` (default 1000), `menu` (default 1000) and `tooltip` (default 1100). Change these values when your app has a fixed header or a sidebar that must sit above or below PrimeReact overlays. Set them once on the provider instead of on each component.

```tsx
<PrimeReactProvider
  theme={{ preset: Aura }}
  zIndex={{ modal: 1200, overlay: 1150, tooltip: 1300 }}
>
  {children}
</PrimeReactProvider>
```

## 43: What is the defaults prop on PrimeReactProvider?

`defaults` sets default props for a component everywhere it appears under the provider. It is keyed by the component name, such as `Button` or `Checkbox.Root`. Use it for a small set of app-wide defaults, and pass props directly on the component when the difference is local.

```tsx
<PrimeReactProvider
  theme={{ preset: Aura }}
  defaults={{ Button: { props: { size: "small" } } }}
>
  {children}
</PrimeReactProvider>
```

## 44: What does the locale prop do?

`locale` selects the language used for the built-in messages of the components. The value is a language code, and `locales` lets you register message sets before you select one. The provider applies both in one step, so a language defined in `locales` can be chosen in the same render.

```tsx
<PrimeReactProvider theme={{ preset: Aura }} locale="de">
  {children}
</PrimeReactProvider>
```

## 45: What does the usePrimeReact hook return?

`usePrimeReact` returns the resolved provider configuration, the locale, the pass-through context and the theme context in a single object. Use it when a custom component needs to read the active settings, such as the z-index or the input variant. It throws when no `PrimeReactProvider` is above the component, so only call it inside the provider tree.

```tsx
import { usePrimeReact } from "@primereact/core";

export function ThemeInfo() {
  const { config } = usePrimeReact();
  return <span>Input variant: {config.inputVariant ?? "default"}</span>;
}
```

## 46: What is useTheme used for?

`useTheme` returns the active theme configuration from the nearest provider, or `null` when no theme is set. It is useful for a component that must match the current preset, such as a chart that picks colors from the theme. The hook reads context only, so it does not change the theme.

## 47: What are design tokens in a PrimeReact preset?

Design tokens are named values such as `primary.color`, `surface.0` or `border.radius`, grouped into a preset. The preset is emitted as CSS variables, so you can change the look of every component by changing one token. The `dt` function from `@primeuix/styled` reads those tokens in your own styles.

## 48: Which component families does PrimeReact 11 cover?

PrimeReact 11 covers form inputs, such as `InputText`, `Textarea`, `InputNumber`, `InputPassword`, `Select`, `DatePicker`, `ToggleSwitch` and `Checkbox`. It also includes buttons, overlays such as `Dialog`, `Popover`, `Tooltip` and `Drawer`, data components such as `DataTable`, `DataView` and `Tree`, and navigation, such as `Tabs`, `Breadcrumb` and `Stepper`. Check the component list in the docs for the full set, because the list changes between releases.

## 49: How does PrimeReact support TypeScript?

Every subpath ships `.d.ts` files, and the props of each component are exported as types such as `ButtonProps`, `SelectProps` and `DataTableProps`. The types are generated from the same source as the runtime code, so they match the installed version. Import the type namespace when you need it, for example `SelectProps` from `primereact/select`.

```tsx
import type { SelectProps } from "primereact/select";
```

## 50: How do you use PrimeReact 10 styles inside a v11 app?

You cannot load the v10 CSS theme files next to v11 components, because the two versions use different class names and token systems. The safe path is to finish the migration component by component. For a short transition, keep the v10 packages in a separate page or micro-frontend and avoid mixing the two versions in one component tree.

# Moderate Questions (51-100)

## 51: How do you set up PrimeReact 11 in a Next.js App Router project?

Create a client component that renders `PrimeReactProvider`, and render it once in the root layout. The provider uses state and effects, so it must be a client component, while the layout can stay a server component. Pass `children` through so the server-rendered pages still sit inside the provider.

```tsx
// app/providers.tsx
"use client";

import { PrimeReactProvider } from "@primereact/core";
import Aura from "@primeuix/themes/aura";

export function Providers({ children }: { children: React.ReactNode }) {
  return (
    <PrimeReactProvider theme={{ preset: Aura }}>{children}</PrimeReactProvider>
  );
}
```

```tsx
// app/layout.tsx
import { Providers } from "./providers";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>
        <Providers>{children}</Providers>
      </body>
    </html>
  );
}
```

## 52: Why does the PrimeReactProvider need 'use client'?

The provider holds React state, uses `useEffect` for the license check, and creates context values that components read on the client. None of those work in a server component, so Next.js requires the `'use client'` directive at the top of the file. Keep the provider file small, so that the boundary between server and client code stays clear.

## 53: How does server-side rendering affect the styles?

On the server, the components have to emit their theme CSS into the HTML, or the first paint shows unstyled markup. The core package provides a `PrimeReactStyleSheet` class, and the provider accepts a stylesheet through its `stylesheet` prop. Follow the installation guide for your framework, because the wiring differs between Next.js, Remix and plain React SSR.

## 54: How do you change the primary color with definePreset?

`definePreset` takes a base preset and returns a new preset with your overrides merged in. Pass Aura as the base and override only the palette steps you want to change, so every other token keeps the Aura value. Palette values are written as references, such as `{indigo.500}`, which point to the color scales in the preset.

```ts
// theme/brand.ts
import { definePreset } from "@primeuix/themes";
import Aura from "@primeuix/themes/aura";

export const BrandPreset = definePreset(Aura, {
  semantic: {
    primary: {
      500: "{indigo.500}",
      600: "{indigo.600}",
    },
  },
});
```

```tsx
<PrimeReactProvider theme={{ preset: BrandPreset }}>
  {children}
</PrimeReactProvider>
```

## 55: When do you use updatePrimaryPalette instead of definePreset?

`definePreset` builds a preset once, at module load time, and the result is a plain value you pass to the provider. `updatePrimaryPalette` merges a palette into `semantic.primary` of the active preset and applies the result at runtime. Use it when the primary color is chosen by the user, such as a theme picker, and keep `definePreset` for colors that are fixed at build time.

```ts
import { updatePrimaryPalette } from "@primeuix/themes";

// Runs at runtime, so call it once the user picks a color.
updatePrimaryPalette({ 500: "{teal.500}", 600: "{teal.600}" });
```

## 56: How do you turn on dark mode in PrimeReact 11?

Set `darkModeSelector` in the theme options. The value can be `system`, which follows the operating system setting, `none`, which turns dark mode off, or a CSS selector, such as `.app-dark`, that you toggle on an ancestor element. A selector gives you manual control, so the user can override the operating system setting.

```tsx
<PrimeReactProvider
  theme={{
    preset: Aura,
    options: { darkModeSelector: ".app-dark" },
  }}
>
  {children}
</PrimeReactProvider>
```

```ts
// Toggle the class on <html> from a settings control.
document.documentElement.classList.toggle("app-dark");
```

## 57: How do you control the order of PrimeReact styles with Tailwind CSS?

Set `cssLayer` in the theme options so PrimeReact styles sit in a named CSS layer. The `order` string lists the layers from lowest to highest priority, and the layers you name must match the layers your Tailwind setup uses. Declaring the order up front lets Tailwind utilities win over component defaults without `!important`.

```tsx
<PrimeReactProvider
  theme={{
    preset: Aura,
    options: {
      cssLayer: {
        name: "primereact",
        order: "tailwind-base, primereact, tailwind-utilities",
      },
    },
  }}
>
  {children}
</PrimeReactProvider>
```

## 58: How do you style one internal part of a themed component?

Pass a `pt` object with the part name as the key, and put the class or attribute under that key. The `root` key targets the outermost element, and the other keys match the internal parts that the component exposes. Pass-through changes one element without touching the preset, which keeps the rest of the component consistent.

```tsx
import { Button } from "@primereact/ui/button";

<Button pt={{ root: { className: "rounded-full shadow-md" } }}>Upgrade</Button>;
```

## 59: When should you use pt on the provider instead of on each component?

Put `pt` on `PrimeReactProvider` when the same change applies to every instance of a component, such as a company-wide button class. Put `pt` on the component when the change is specific to one screen. The `ptOptions` prop controls how the provider and component values merge, and the defaults are `mergeSections: true` and `mergeProps: false`.

## 60: What is the difference between defaults and pt?

`defaults` sets component props, such as `size` or `severity`, so the component behaves differently. `pt` sets DOM attributes and classes on the internal nodes, so the markup looks different. Use `defaults` for behavior and sizing choices, and `pt` for styling and attributes that the props do not cover.

## 61: How do you bind a Select to React Hook Form?

Wrap the `Select.Root` in `Controller` from React Hook Form, and connect the `value` and `onValueChange` props to the field's `value` and `onChange`. The event from `onValueChange` carries the value on `event.value`, so pass that to the form field instead of the event object. Validation then works the same way as for other inputs.

```tsx
import { Controller, useForm } from "react-hook-form";
import { Select } from "primereact/select";

type FormValues = { country: string };

export function CountryForm({
  countries,
}: {
  countries: { label: string; value: string }[];
}) {
  const { control, handleSubmit } = useForm<FormValues>({
    defaultValues: { country: "" },
  });

  return (
    <form onSubmit={handleSubmit((values) => console.log(values))}>
      <Controller
        name="country"
        control={control}
        rules={{ required: "Choose a country" }}
        render={({ field }) => (
          <Select.Root
            options={countries}
            optionLabel="label"
            optionValue="value"
            value={field.value}
            onValueChange={(e) => field.onChange(e.value)}
          >
            <Select.Trigger>
              <Select.Value placeholder="Country" />
            </Select.Trigger>
          </Select.Root>
        )}
      />
      <button type="submit">Save</button>
    </form>
  );
}
```

## 62: How do you close a Dialog after an async save succeeds?

Keep the open state in your component, and set it to `false` after the request resolves. Do not close the dialog before the save finishes, because the user would lose the form if the save fails. Show an error inside the dialog when the request fails, and leave the dialog open so the user can retry.

```tsx
import { useState } from "react";
import { Dialog } from "primereact/dialog";

export function RenameDialog({
  onSave,
}: {
  onSave: (name: string) => Promise<void>;
}) {
  const [open, setOpen] = useState(false);
  const [name, setName] = useState("");
  const [error, setError] = useState<string | null>(null);

  async function handleSave() {
    try {
      await onSave(name);
      setOpen(false);
    } catch {
      setError("Could not save. Try again.");
    }
  }

  return (
    <Dialog.Root open={open} onOpenChange={(e) => setOpen(e.value ?? false)}>
      <Dialog.Trigger>Rename</Dialog.Trigger>
      <Dialog.Portal>
        <Dialog.Positioner>
          <Dialog.Popup>
            <input value={name} onChange={(e) => setName(e.target.value)} />
            {error && <p role="alert">{error}</p>}
            <button onClick={handleSave}>Save</button>
          </Dialog.Popup>
        </Dialog.Positioner>
      </Dialog.Portal>
    </Dialog.Root>
  );
}
```

## 63: How do you make a Dialog fill the screen on small devices?

Use the `fullScreen` prop with a flag from your layout, such as a media query hook. The prop turns the popup into a full-viewport sheet, which suits forms on phones better than a centered box. Keep the same `Dialog.Root` so the open state and the trigger stay unchanged.

```tsx
const isMobile = window.matchMedia("(max-width: 640px)").matches;

<Dialog.Root
  open={open}
  onOpenChange={(e) => setOpen(e.value ?? false)}
  fullScreen={isMobile}
>
  {/* ...trigger and content */}
</Dialog.Root>;
```

## 64: How do you add a server-side search to a Select?

Set `filter` on the root and listen to `onFilterValueChange`, which gives you the typed text as `event.query`. Fetch the matching options from the server in that handler, and pass the result to `options`. Debounce the request, so that the server does not receive one call per keystroke.

```tsx
import { useState } from "react";
import { Select } from "primereact/select";

type Option = { label: string; value: string };

export function UserSearch({
  fetchUsers,
}: {
  fetchUsers: (q: string) => Promise<Option[]>;
}) {
  const [options, setOptions] = useState<Option[]>([]);

  return (
    <Select.Root
      options={options}
      optionLabel="label"
      optionValue="value"
      filter
      onFilterValueChange={async (e) => setOptions(await fetchUsers(e.query))}
    >
      <Select.Trigger>
        <Select.Value placeholder="Search users" />
      </Select.Trigger>
    </Select.Root>
  );
}
```

## 65: How do you show a message when a Select has no matching options?

Add the `Select.Empty` part inside the popup, next to `Select.List`. The part renders only when the list has no visible options, so it reacts to the filter text as well. Keep the message short and describe what the user can do next, such as changing the search text.

```tsx
<Select.Popup>
  <Select.List />
  <Select.Empty>No matching countries</Select.Empty>
</Select.Popup>
```

## 66: How do you load DataTable pages from the server?

Set `lazy` on the root and pass the total count as `totalRecords`. In `onPageChange`, request the page from the server and store the rows in state, then pass only the current page to `data`. The `page`, `rows`, `first` and `pageCount` values come with the event, so you can build the request without reading the table state.

```tsx
import { useEffect, useState } from "react";
import { DataTable } from "primereact/datatable";

type Row = { id: string; name: string };

export function RemoteTable({
  fetchPage,
}: {
  fetchPage: (
    page: number,
    rows: number,
  ) => Promise<{ items: Row[]; total: number }>;
}) {
  const [items, setItems] = useState<Row[]>([]);
  const [total, setTotal] = useState(0);
  const [page, setPage] = useState(0);
  const [rows, setRows] = useState(10);

  useEffect(() => {
    fetchPage(page, rows).then((res) => {
      setItems(res.items);
      setTotal(res.total);
    });
  }, [page, rows, fetchPage]);

  return (
    <DataTable.Root
      data={items}
      dataKey="id"
      lazy
      totalRecords={total}
      paginator
      rows={rows}
      page={page}
      onPageChange={(e) => {
        setPage(e.page);
        setRows(e.rows);
      }}
    >
      {/* parts */}
    </DataTable.Root>
  );
}
```

## 67: How do you sort a DataTable on the server?

Set `lazy` and keep `sortField` and `sortOrder` in state. The `onSortChange` event gives the next `field` and `order`, so store them and refetch the data with those values. Without `lazy`, the table sorts only the rows it has, which is wrong when the server holds more pages.

```tsx
const [sort, setSort] = useState<{ field?: string; order?: 1 | -1 | 0 }>({});

<DataTable.Root
  data={rows}
  dataKey="id"
  lazy
  sortField={sort.field}
  sortOrder={sort.order}
  onSortChange={(e) => setSort({ field: e.field, order: e.order })}
>
  {/* parts */}
</DataTable.Root>;
```

## 68: How do you select rows with a checkbox column?

Set `selectionMode="multiple"` and control `selectedKeys` in React state. The selection event includes a `type` of `checkbox`, `row`, `radio` or `all`, so you can tell a checkbox click from a row click. Keep the selection as a record keyed by `dataKey`, because that record is what the table expects.

```tsx
const [selected, setSelected] = useState<Record<string, boolean>>({});

<DataTable.Root
  data={users}
  dataKey="id"
  selectionMode="multiple"
  selectedKeys={selected}
  onSelectionChange={(e) => {
    if (e.type === "all") console.log("Selected everything on the page");
    setSelected(e.value);
  }}
>
  {/* parts */}
</DataTable.Root>;
```

## 69: How do you keep row expansion state in a DataTable?

Control `expandedKeys` in state and update it from `onExpandedChange`. The event value is a record keyed by row key, with `true` for each expanded row. Controlling the state lets you collapse rows from outside the table, or restore the expanded rows after a data refresh.

```tsx
const [expanded, setExpanded] = useState<Record<string, boolean>>({});

<DataTable.Root
  data={orders}
  dataKey="id"
  expandedKeys={expanded}
  onExpandedChange={(e) => setExpanded(e.value)}
>
  {/* parts */}
</DataTable.Root>;
```

## 70: How do you allow column resizing and reordering?

Set `resizableColumns` for drag-to-resize handles and `reorderableColumns` for drag-to-move headers. The `onColumnReorder` callback tells you where a column moved, so you can save the new order in user preferences. Turn on the features only for tables that need them, since each one adds drag handlers and extra markup.

```tsx
<DataTable.Root
  data={products}
  dataKey="id"
  resizableColumns
  reorderableColumns
  onColumnReorder={(e) => console.log("Moved column", e)}
>
  {/* parts */}
</DataTable.Root>
```

## 71: How do you group rows in a DataTable?

Set `groupField` to the property that holds the group value, and sort the data by that field first. The table inserts a group header row when the value changes, so unsorted data produces many small groups. Use the `RowGroupHeader` and `RowGroupFooter` parts to render the group labels and totals.

```tsx
<DataTable.Root data={sales} dataKey="id" groupField="region">
  {/* parts, including the group header and footer */}
</DataTable.Root>
```

## 72: How do you wrap tests with PrimeReactProvider?

Create a `render` helper that wraps the component in `PrimeReactProvider`, then use it in every test. Without the provider, the themed components and the primitive hooks throw the provider error. Use the same preset as the app, so the tests run against the same structure.

```tsx
// test/render.tsx
import { render } from "@testing-library/react";
import { PrimeReactProvider } from "@primereact/core";
import Aura from "@primeuix/themes/aura";

export function renderWithPrime(ui: React.ReactElement) {
  return render(
    <PrimeReactProvider theme={{ preset: Aura }}>{ui}</PrimeReactProvider>,
  );
}
```

## 73: How do you test a Dialog that renders through a Portal?

A Dialog's popup is rendered into `document.body` through `Dialog.Portal`, so queries that start from the component's container do not find it. Use `screen` from Testing Library, and wait for the popup with `findByRole('dialog')`. Clicking a trigger and then checking the popup is enough to test the open flow.

```tsx
import { screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";

await userEvent.click(screen.getByRole("button", { name: "Delete project" }));
expect(await screen.findByRole("dialog")).toBeInTheDocument();
```

## 74: What does the error "PrimeReactProvider not found" mean?

The error comes from `usePrimeReact`, which runs inside a component that has no provider above it. The usual causes are a component rendered outside the layout, a test that renders without the wrapper, or a second React root created by a library. Move the provider higher in the tree, or check that the component is rendered inside the same React root.

## 75: Why do Select and Dialog show hydration warnings in Next.js?

Overlays such as `Dialog.Portal` and `Select.Portal` need the browser DOM, so the server and client markup can differ when the component renders in the first pass. Mount the overlay after the first client render with a `mounted` flag, or load the component with `dynamic` and `ssr: false`. Keep the trigger on the server if it is needed for the page content.

## 76: How do you migrate a v10 Dropdown to a v11 Select?

The v10 `Dropdown` component is `Select` in v11, and the root takes the options and the value. Rename `onChange` to `onValueChange` and read the value from `event.value`. The `optionLabel` and `optionValue` props keep their names, and `placeholder` moves to `Select.Value`.

```tsx
// Legacy PrimeReact 10
import { Dropdown } from "primereact/dropdown";

<Dropdown
  value={city}
  options={cities}
  optionLabel="name"
  optionValue="code"
  onChange={(e) => setCity(e.value)}
  placeholder="Pick a city"
/>;

// PrimeReact 11
import { Select } from "primereact/select";

<Select.Root
  value={city}
  options={cities}
  optionLabel="name"
  optionValue="code"
  onValueChange={(e) => setCity(e.value)}
>
  <Select.Trigger>
    <Select.Value placeholder="Pick a city" />
  </Select.Trigger>
</Select.Root>;
```

## 77: How do you migrate a v10 MultiSelect to v11?

The `MultiSelect` component is not in the `primereact@11.2.4` package listing. The usual replacement is `Select` with the `multiple` prop, which keeps an array as the value. Check the Select docs for the parts that show selected chips or a count, because those parts differ from the v10 `MultiSelect` markup.

```tsx
// PrimeReact 11
<Select.Root
  multiple
  options={skills}
  optionLabel="name"
  optionValue="id"
  value={ids}
  onValueChange={(e) => setIds(e.value as string[])}
>
  <Select.Trigger>
    <Select.Value placeholder="Skills" />
  </Select.Trigger>
</Select.Root>
```

## 78: How do you migrate a v10 Calendar to DatePicker?

In v11 the `Calendar` component is named `DatePicker`, and it lives at `primereact/datepicker`. The name changed, so search the codebase for `Calendar` imports and check the DatePicker props in the v11 types, because the event and value names may differ from v10. Test every date field after the migration, since the formats and the time zone handling are the most common source of errors.

## 79: How do you migrate a v10 InputSwitch to ToggleSwitch?

`InputSwitch` in v10 became `ToggleSwitch` in v11, and it lives at `primereact/toggleswitch`. Read the props from the v11 type declarations before you change the call sites, because the checked state and the change event follow the v11 naming. Keep the label next to the switch with a real `<label>` element, so the control stays accessible.

## 80: How do you migrate v10 Password and Steps components?

`Password` in v10 is `InputPassword` in v11, and `Steps` is `Stepper`. The v11 names live at `primereact/inputpassword` and `primereact/stepper`. Compare the props in the v11 types, because the strength meter and the step navigation changed between versions.

## 81: How do you migrate a v10 OverlayPanel to Popover?

The `OverlayPanel` component of v10 corresponds to `Popover` in v11, which lives at `primereact/popover`. The popover opens from a trigger and renders its content in an overlay layer, the same role `OverlayPanel` had. Check the trigger and the open state props in the Popover types, because the names are not guaranteed to match v10.

## 82: How do you replace the v10 theme CSS imports?

In v10 you imported a theme file, such as `lara-light-blue`, and the PrimeIcons CSS, in the root of the app. In v11 you choose a preset and pass it to `PrimeReactProvider`, and the icons come from `@primeicons/react`, so the CSS imports go away. Remove the v10 stylesheet imports together with the provider change, so the app does not load both sets of styles.

```tsx
// Legacy PrimeReact 10, in main.tsx
import "primereact/resources/themes/lara-light-blue/theme.css";
import "primereact/resources/primereact.min.css";
import "primeicons/primeicons.css";

// PrimeReact 11, in the provider
import { PrimeReactProvider } from "@primereact/core";
import Lara from "@primeuix/themes/lara";

<PrimeReactProvider theme={{ preset: Lara }}>{children}</PrimeReactProvider>;
```

## 83: How do you move the v10 provider settings to v11?

In v10 the global options were passed as `value` to a `PrimeReactProvider` imported from `primereact/api`. In v11 the provider comes from `@primereact/core`, and the options are top-level props such as `ripple`, `inputVariant` and `locale`. Move each option to the matching prop, and check that the options you set still exist in the v11 `PrimeReactProps` type.

```tsx
// Legacy PrimeReact 10
import { PrimeReactProvider } from "primereact/api";

<PrimeReactProvider value={{ ripple: true, inputStyle: "filled" }}>
  {children}
</PrimeReactProvider>;

// PrimeReact 11
import { PrimeReactProvider } from "@primereact/core";

<PrimeReactProvider theme={{ preset: Aura }} ripple inputVariant="filled">
  {children}
</PrimeReactProvider>;
```

## 84: How do you replace components that are missing in v11.2.4?

Some v10 components do not appear in the `primereact@11.2.4` package listing, such as `Chart`, `Editor`, `Image`, `Dock`, `BlockUI`, `ConfirmDialog`, `ConfirmPopup`, `Menubar`, `TieredMenu`, `PanelMenu`, `MegaMenu`, `PickList`, `OrderList`, `Mention` and `Messages`. Some of them may return in a later release, and some have a different replacement, so check the docs before you migrate. Until a replacement exists, keep the old component in a separate v10 package, or build the feature with a headless hook.

## 85: How do you migrate the v10 Column markup to v11 parts?

In v10 the `DataTable` took `Column` children, and each column had its own header and body templates. In v11 the table is composed from parts, such as `Root`, `Table`, `THead`, `THeadRow`, `THeadCell`, `TBody`, `Row` and `Cell`, which you place yourself. Move each column's body template into the `Cell` part and each header into the `THeadCell` part, so the markup is explicit.

## 86: How do you migrate PrimeIcons CSS classes to @primeicons/react?

The v10 app used `<i className="pi pi-check" />` and the icon font. In v11 you import the icon as a component from `@primeicons/react`, with one subpath per icon, and render it as a child. Replace the class names one by one with the matching import, and remove the icon CSS once no `pi` class remains.

```tsx
// Legacy PrimeReact 10
<i className="pi pi-check" />;

// PrimeReact 11
import { Check } from "@primeicons/react/check";

<Check />;
```

## 87: How do you store the PrimeUI license key in a Next.js app?

Store the key in an environment variable and pass it to the provider in the client component. In Next.js, a variable that starts with `NEXT_PUBLIC_` is inlined into the browser bundle, and the provider sends the key to the browser by design, so the key is visible to users. Confirm that your license allows the key to ship in client code, and do not reuse a key from another project.

```tsx
<PrimeReactProvider
  theme={{ preset: Aura }}
  license={process.env.NEXT_PUBLIC_PRIMEUI_LICENSE}
>
  {children}
</PrimeReactProvider>
```

## 88: How do you pass locale messages to the provider?

Use the `locale` prop to pick the active language, and the `locales` prop to register message sets keyed by language code. The provider registers `locales` before it applies `locale`, so a language you define in the same call can be selected at once. Load the message sets from your translation files, and keep them in the same place as the rest of your translations.

```tsx
<PrimeReactProvider
  theme={{ preset: Aura }}
  locale="fr"
  locales={frenchMessages}
>
  {children}
</PrimeReactProvider>
```

## 89: How do you make a full-width raised rounded Button?

Set `fluid` for full width, `raised` for a shadow and `rounded` for pill-shaped corners. The props are boolean, so you can combine them freely on one button. Use `plain` when you want the severity color on the text only, and leave the default look for most actions.

```tsx
import { Button } from "@primereact/ui/button";

<Button fluid raised rounded severity="success">
  Start free trial
</Button>;
```

## 90: How do you make a Dialog draggable without letting it leave the screen?

Set `draggable` to let the user move the dialog by its header, and `keepInViewport` to stop it from leaving the visible area. Both props are booleans on `Dialog.Root`. Pair them with a `Dialog.Title` in the header, so the user has a clear handle to drag.

```tsx
<Dialog.Root
  open={open}
  onOpenChange={(e) => setOpen(e.value ?? false)}
  draggable
  keepInViewport
>
  {/* ...trigger and content */}
</Dialog.Root>
```

## 91: What is the difference between modal and trapped on a Dialog?

`modal` blocks interaction with the page behind the dialog and dims the background. `trapped` keeps keyboard focus inside the dialog while it is open, so Tab cycles through the dialog's controls. A dialog that must block input and keep focus usually needs both props, while a non-modal panel can use `trapped` alone.

```tsx
<Dialog.Root
  open={open}
  onOpenChange={(e) => setOpen(e.value ?? false)}
  modal
  trapped
>
  {/* ...trigger and content */}
</Dialog.Root>
```

## 92: How does the appendTo prop change where a Dialog renders?

`appendTo` accepts `body`, `self` or an `HTMLElement`, and it decides which element receives the dialog's DOM. Use `body` when the dialog should sit above the app's layout, and `self` when the dialog must stay inside a specific container, such as a shadow root or a component with its own stacking context.

```tsx
<Dialog.Root
  open={open}
  onOpenChange={(e) => setOpen(e.value ?? false)}
  appendTo="self"
>
  {/* ...trigger and content */}
</Dialog.Root>
```

## 93: How do you test keyboard use of a Select?

Use `user-event` to focus the trigger, open the list with the keyboard, move with the arrow keys and press Enter. Assert the selected value on the trigger, not on an internal list item, so the test describes what the user sees. Keyboard tests catch the focus problems that a click-only test misses. Query the trigger by the role it exposes in the DOM, which you can check with `screen.logTestingPlaygroundURL()` or by printing the markup.

```tsx
import userEvent from "@testing-library/user-event";
import { screen } from "@testing-library/react";

const user = userEvent.setup();
const trigger = screen
  .getByText("Select a language")
  .closest("button") as HTMLElement;
trigger.focus();
await user.keyboard("{Enter}{ArrowDown}{Enter}");
expect(trigger).toHaveTextContent("TypeScript");
```

## 94: How do you associate a label with a PrimeReact input?

Give the input an `id` and point a `<label htmlFor>` at it. Screen readers then announce the label when the input gets focus, and clicking the label moves focus into the field. Do not rely on the placeholder as the only label, because it disappears once the user types.

```tsx
import { InputText } from "primereact/inputtext";

<>
  <label htmlFor="email">Email</label>
  <InputText id="email" type="email" />
</>;
```

## 95: How do you show a validation error on a Select?

Mark the trigger as invalid with `aria-invalid`, if the trigger passes ARIA attributes through to the DOM, and render the message next to the field with an `id` that the trigger references through `aria-describedby`. Validation logic stays in your form library. The visual error state depends on the preset, so test the error color in both light and dark mode.

```tsx
<Select.Root
  options={roles}
  optionLabel="label"
  optionValue="value"
  value={role}
  onValueChange={(e) => setRole(e.value as string)}
>
  <Select.Trigger aria-invalid={!role} aria-describedby="role-error">
    <Select.Value placeholder="Choose a role" />
  </Select.Trigger>
</Select.Root>;
{
  !role && <p id="role-error">Choose a role to continue.</p>;
}
```

## 96: How do you lazy load a DataTable in Next.js?

Load the table with `next/dynamic` when the table is heavy and not needed on the first screen. Set `ssr: false` only when the table depends on browser-only APIs, because server rendering it keeps the first paint faster. Show a simple placeholder while the chunk loads, so the layout does not jump.

```tsx
"use client";

import dynamic from "next/dynamic";

const UsersTable = dynamic(
  () => import("./users-table").then((m) => m.UsersTable),
  {
    ssr: false,
    loading: () => <p>Loading table...</p>,
  },
);

export function UsersPage() {
  return <UsersTable />;
}
```

## 97: When should a team choose the styled packages over the primitives?

Choose `@primereact/ui` when the team wants a complete design out of the box, with a preset, icons and the standard component look. Choose `primereact` when the product has its own design system, or when you use Tailwind CSS and want full control of every class. A mixed approach is common, where the primitives back the custom components and the themed components fill the gaps.

## 98: How do you use PrimeReact primitives with Tailwind CSS?

Use the `primereact` primitives and style each part with Tailwind classes, as in the Select example. Keep the provider in place, because the primitives read their configuration from it. Set `cssLayer` if the Tailwind utilities need to win over any PrimeReact style that still applies, and keep the layer order the same across the app.

## 99: How do you switch themes at runtime?

Keep the active preset in state and pass it to `PrimeReactProvider`, so changing the state updates the theme for every component. For a user-chosen accent color, use `updatePrimaryPalette` in a click handler, and store the choice in local storage so it survives a reload. Use a separate preset object for each theme, so the change is easy to test.

```tsx
const [preset, setPreset] = useState(Aura);

<PrimeReactProvider theme={{ preset }}>{children}</PrimeReactProvider>;
```

## 100: How do you write a test that checks a Select value with Testing Library?

Open the Select with a click, choose an option by its visible label and assert the value shown on the trigger. Query the trigger and the options by their accessible role or visible text, which keeps the test independent of the class names. Check the role the trigger exposes in the DOM before you write the query. Wrap the render in the provider, so the component gets the theme and the configuration it needs.

```tsx
import { screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { renderWithPrime } from "./render";
import { CountryPicker } from "./country-picker";

it("shows the chosen country", async () => {
  renderWithPrime(<CountryPicker />);
  await userEvent.click(screen.getByText("Choose a country"));
  await userEvent.click(await screen.findByText("Georgia"));
  expect(screen.getByText("Georgia")).toBeInTheDocument();
});
```

# Advanced Questions (101-150)

## 101: How is PrimeReact 11 layered internally?

The stack has four layers. `@primereact/types` holds the TypeScript types, `@primereact/hooks` and `@primereact/headless` hold the state and behavior hooks, `primereact` wraps those hooks as unstyled primitives, and `@primereact/ui` adds the themed rendering through `@primereact/styles`. `@primereact/core` sits underneath both component layers and supplies the provider, the configuration, the pass-through system and the stylesheet runtime. Knowing the layers helps you find where a bug lives: a wrong default usually sits in core or headless, and a wrong color sits in the preset or the styles.

## 102: What does @primereact/core contribute to every component?

Every component is built with the core `Component` and `Base` modules, which resolve props from the provider defaults, merge pass-through values and expose the instance to the DOM. The same modules handle locale messages, the overlay manager and the z-index counter. Because all components share this base, a change to the core behavior affects the whole library at once, so upgrade the core and the components together.

## 103: How does the themed layer generate CSS?

The themed components read design tokens through `@primeuix/styled`, which turns the preset into CSS variables and rule sets. The styles are inserted by a `StyleSheet` instance, grouped by layer, and updated when the preset changes. Inspecting the `<style>` tags in the document head shows which layers are active, which is the first step when a style does not match the preset.

## 104: How does the CSS layer order decide which style wins?

Browsers apply CSS layers in the order they are first declared, and a rule in a later layer wins over a rule in an earlier layer, whatever the selector specificity. The `cssLayer` option names the layer that holds the PrimeReact styles, and `order` lets you place other layers before or after it. The example below uses `primereact` as that name. Declare the order once, at the root, so each library joins the same sequence.

```tsx
<PrimeReactProvider
  theme={{
    preset: Aura,
    options: {
      cssLayer: { name: "primereact", order: "base, primereact, app" },
    },
  }}
>
  {children}
</PrimeReactProvider>
```

## 105: What does preflight do, and when should you turn it off?

`preflight` adds a reset for the native elements that PrimeReact renders, placed in a CSS layer ordered ahead of the app. It removes default margins, sets box sizing and normalizes form controls, so the components look the same across browsers. Turn it off when the app already ships a reset, such as Tailwind's preflight, because two resets can conflict on the same elements and you lose a predictable baseline.

## 106: What is isolation and when do you need withIsolation?

`withIsolation` gives an app its own theme runtime and a key, and it scopes the styles to `[data-p-theme="<key>"]`. Use it when several PrimeReact apps, or several copies of the library, run on one page and must not overwrite each other's styles. The API is marked experimental in the types, so pin the version and test it before you depend on it in production.

```tsx
import { withIsolation } from "@primereact/core/isolation";

<PrimeReactProvider
  theme={{ preset: Aura }}
  isolation={withIsolation({ key: "shop" })}
>
  {children}
</PrimeReactProvider>;
```

## 107: How does withShadowRoot help with shadow DOM?

`withShadowRoot` copies the page styles into the shadow roots that the app renders in. The default mode of the app stays as it is, and the option only adds the style copy, so the components inside a shadow root look the same as in the page. Use it when a PrimeReact app runs inside a web component or an embedded widget that owns its own shadow root.

```tsx
import { withShadowRoot } from "@primereact/core/shadowroot";

<PrimeReactProvider theme={{ preset: Aura }} shadowRoot={withShadowRoot()}>
  {children}
</PrimeReactProvider>;
```

## 108: Why does withIsolation need a unique key?

The key is the attribute value that scopes the styles and the namespace for the ids that the components generate. Two apps with the same key share the scope, and their styles can override each other. Pick a short key per app, such as `shop` or `admin`, and keep it stable across releases, because a changed key changes the generated selectors.

## 109: How does the license check run?

The provider registers the `license` value through the license manager when the prop is set, and it verifies the license once on mount against a release date. If the check fails, it logs a warning with the `[PrimeUI]` prefix and calls the banner function from the license module. The check runs in the browser, so it is a notice and a gate for the UI, not a server-side control, and it should not be treated as protection for secret data.

## 110: How does tree shaking reduce the bundle?

The packages set `sideEffects` to `false`, and each component sits behind its own subpath. A bundler that understands ES modules can drop the components, the presets and the locale files you do not import. Import from the component subpath, not from a barrel file, and check the output with a bundle analyzer after each upgrade.

## 111: What does a preset cost in bundle size?

A preset is a large object of design tokens, and every preset you import adds its tokens to the bundle. Import one preset, such as Aura, and avoid importing several presets just to compare them in code. For a themed switcher, load each preset with a static `import()` from a map, and pass the chosen one to the provider. A template string in the import path makes it harder for the bundler to split the chunks.

```tsx
const presets = {
  aura: () => import("@primeuix/themes/aura").then((m) => m.default),
  lara: () => import("@primeuix/themes/lara").then((m) => m.default),
};
```

## 112: How does pass-through merging work for sections and props?

`ptOptions` decides how the provider-level and component-level pass-through values combine. By default `mergeSections` is `true`, so sections from both levels are kept, and `mergeProps` is `false`, so a prop at the component level replaces the provider-level prop instead of merging with it. Set `mergeProps: true` when you want class names from both levels to combine, and test the result, because merged props can duplicate classes.

```tsx
<PrimeReactProvider
  theme={{ preset: Aura }}
  ptOptions={{ mergeSections: true, mergeProps: true }}
>
  {children}
</PrimeReactProvider>
```

## 113: How do you apply pass-through to every instance of a component?

Put the change in the `pt` prop of `PrimeReactProvider`, keyed by the component name. Every instance of that component then receives the change, and an instance can still override one part with its own `pt`. Keep the global pass-through small, because a large object is hard to review and easy to break during an upgrade.

## 114: How do design tokens reach the components?

A preset defines tokens for the palette, the semantic colors and the components. The styled layer resolves each token into a CSS variable, and the component rules use the variables, so a change to the preset updates every component without a rebuild. The `dt` helper from `@primeuix/styled` references a token in your own CSS-in-JS code, so your styles can follow the preset.

## 115: How do you extend a preset without copying it?

Use `definePreset` with a base preset and one or more override objects. The result is a new preset, and the base stays unchanged, so you can keep Aura as the reference and layer your brand on top. Keep each override in its own file, so a change to one brand token is easy to find and review.

```ts
import { definePreset } from "@primeuix/themes";
import Aura from "@primeuix/themes/aura";

const Brand = definePreset(Aura, {
  semantic: { primary: { 500: "{emerald.500}" } },
});
```

## 116: How do you check that a custom palette has enough contrast?

Test the text and background pairs that the components use, such as the primary button text on the primary color, against the contrast ratio that WCAG asks for. Run the check for light and dark modes separately, because a palette step can pass in one and fail in the other. Automate the check in CI with an accessibility tool, and review the focus ring colors by hand, since they are often missed.

## 117: How should you handle focus in a PrimeReact Dialog?

The dialog moves focus into the popup when it opens, and `trapped` keeps Tab inside it. Check in a test that focus returns to the trigger when the dialog closes. Give the dialog a `Dialog.Title`, so the screen reader announces the purpose of the popup on open.

## 118: How does the Select handle controlled and uncontrolled state?

In controlled mode you pass `value` and update it in `onValueChange`, so the parent owns the selection. In uncontrolled mode you pass `defaultValue` and read the result from the event, so the component owns the selection. Mixing the two on the same component causes the selection to look stuck, so choose one pattern per field.

## 119: How do you handle very large option lists in a Select?

Keep the option list small on the client, and switch to server-side search with `filter` and `onFilterValueChange` when the list grows beyond what the user can scan. Load the options for the query, not the whole catalog. Check the performance of the initial render with a profiler, because rendering thousands of options at once can block the main thread.

## 120: How do you handle very large data sets in a DataTable?

Use `lazy` with server-side paging and sorting, so the browser holds only the current page. Keep `dataKey` stable, so selection and expansion state survive a page change. For a large in-memory set, check the render time with a profiler before you add features, because each added feature adds work to every row.

## 121: How do row expansion and selection interact in a DataTable?

Both features store their state in records keyed by `dataKey`, so a row can be expanded and selected at the same time. The two states are independent, which means that clearing the selection does not collapse the expanded rows. Reset each record separately when the data changes, so the table does not show stale state for rows that no longer exist.

## 122: How do you keep a DataTable column order and width between sessions?

Listen to `onColumnReorder` and to the resize events, and store the column order and the widths in local storage or in the user profile. Restore them on mount, and ignore any saved column that no longer exists in the schema. This avoids a layout that breaks after the team adds or removes a column.

## 123: How does the groupField option interact with sorting?

Grouping relies on the order of the rows, so the table starts a new group each time the group value changes. If the rows are not sorted by the group field, the same group appears several times. Sort by the group field first, either on the server or with the table's own sort, and then group.

## 124: How do you migrate a large app from v10 to v11 in steps?

Move the provider and the theme first, so every v10 component is replaced in one step, or move one route at a time with a separate v10 bundle for the routes that are not ready. Migrate the shared components, such as the buttons and the inputs, before the complex ones such as the DataTable. Keep a list of the components that have no v11 equivalent, and decide on each one before the release date.

## 125: What should a team check before it upgrades from v10 to v11?

Check the React version first, because v11 needs React 19. Then check the license, the components that are missing or renamed, the DataTable rows prop, the provider location and the theme imports. Run the full test suite on a branch, and check the bundle size before and after the upgrade, since the new subpath layout changes what each route loads.

## 126: What does the v10 unstyled mode look like in v11?

In v10 you turned on unstyled mode with `unstyled: true` on the context, and the components then rendered without the theme CSS and with pass-through for every style. In v11 the same idea is split into two parts: the `primereact` primitives ship no CSS at all, and the `unstyled` prop on `PrimeReactProvider` controls the themed components. Check the v11 `PrimeReactProps` type before you copy an old v10 setup, because the two prop sets are not the same.

## 127: How does v10 unstyled mode compare with the v11 primitives?

Legacy v10 unstyled mode kept the component APIs and removed the theme, so you styled the same components with pass-through. The v11 primitives go further: they expose parts and state, and they render only the structure you compose from those parts. Choose the primitives for a new design system, and keep v10 unstyled mode only where you cannot move the code yet.

## 128: What is the difference between v10 PrimeReactContext and v11 PrimeReactContext?

Both versions export a `PrimeReactContext`, but the v11 context comes from `@primereact/core` and holds the resolved configuration, while the v10 context comes from `primereact/api` and holds a partial options object. Do not import the v10 context into a v11 app, because the shape of the value is different. Read the configuration with `usePrimeReact` in v11, which returns a typed object.

## 129: Why does v10 PrimeReact (the default export) appear in old code?

The v10 API exported a default object named `PrimeReact` that held the global options, and it was deprecated in favor of the context since version 9.6.0. Old code sets `PrimeReact.ripple = true` or reads `PrimeReact.locale` directly. In v11 those settings move into the provider props, so remove the direct assignments and pass the values as props.

```ts
// Legacy PrimeReact 10
import PrimeReact from 'primereact/api';
PrimeReact.ripple = true;

// PrimeReact 11
<PrimeReactProvider theme={{ preset: Aura }} ripple>{children}</PrimeReactProvider>;
```

## 130: How do you choose between Tailwind CSS and a PrimeReact preset?

A preset gives you a complete, consistent theme with one configuration point, and the PrimeReact styles stay in sync with the components. Tailwind gives you full control of every class and fits a design system you already own. Many teams use the primitives with Tailwind for custom components, and the presets for the standard widgets, which avoids building every dropdown and dialog from scratch.

## 131: What are the trade-offs of the styled @primereact/ui package?

The styled package saves time, because the components look right after one provider call and the preset covers the palette, the states and the dark mode. The cost is a larger style layer that you must override carefully, and a dependency on the preset's token names. Keep the overrides in preset and pass-through files, so an upgrade shows you exactly which decisions you made.

## 132: What are the trade-offs of building on the primitives alone?

The primitives keep the behavior and accessibility work but leave the visuals to you. That gives full control of the markup, and it removes the style layer from the bundle. The cost is that every component needs a set of classes, states and focus styles, so plan the design work before you start.

## 133: Which license tier should a small startup choose?

A startup that stays under the Community License limits, which are $1,000,000 USD in annual gross revenue, fewer than 5 developers, fewer than 10 employees and less than $3,000,000 USD in outside funding, can use the free Community License. Check the limits every year, because the Community License requires annual renewal. A company that grows past a limit moves to the Commercial License, which is licensed per developer.

## 134: How do you handle the license for a monorepo with several apps?

The provider takes one key per app, and every app that uses the styled components needs a valid key for its own usage. Store the key in the secrets of each deployment, and keep the Community License eligibility in mind for the whole company, since the limits count the organization, not the app. Confirm the terms with the vendor, because the license text is the source of truth.

## 135: How do you keep the v10 and v11 packages side by side during a migration?

Install both versions under different package names with an alias, such as `primereact-v10`, and import each version from its own alias. Keep the two apps or routes separate, so the providers and the CSS never meet on one page. Remove the alias once the last v10 route is gone, so the bundle does not carry both versions.

```bash
npm install primereact-v10@npm:primereact@10.9.8
```

## 136: What should you check in the primereact package exports after an upgrade?

Check that each subpath you import still exists in the new version, because the package listing changes between releases. Look at the `exports` map and the `types` of each component, and run the TypeScript compiler before the tests. A component that disappeared fails at build time, which is easier to fix than a runtime error on a rarely used page.

## 137: How do you monitor PrimeReact performance in production?

Measure the bundle size of each route with a bundle analyzer, and measure the interaction time of the heavy components, such as the DataTable, with the browser performance tools or real user monitoring. Watch the number of rendered rows and cells, because a table with many columns grows quickly. Set a budget for the route and fail the build when it is exceeded.

## 138: How do you reduce the render cost of a DataTable with many rows?

Use server-side paging, so the table renders one page at a time, and avoid heavy cell templates for every row. Memoize the column definitions and the row data, so React skips work when the parent renders for unrelated reasons. Check the change with a profiler, because the cost often sits in a single template and not in the table itself.

## 139: How do you keep a Select fast with a large option list?

Use `filter` with server-side search, so the list holds only the matching options. Memoize the `options` array, since a new array on each render makes the Select rebuild the option list. Measure the open time with the list at its largest expected size, not with ten sample items.

## 140: What is a safe approach for user-provided HTML in a DataTable cell?

Treat the cell content as untrusted text, and render it as text rather than as HTML. If the product must show rich content, sanitize the HTML on the server with a maintained sanitizer, and render only the sanitized result. Never pass user input into a `dangerouslySetInnerHTML` cell template.

## 141: How do you protect a server-paged DataTable from abusive requests?

Clamp the `rows` value on the server, and reject page numbers and sort fields that the API does not allow. The client sends `page`, `rows`, `sortField` and `sortOrder` from the events, so the server must validate each one. Rate-limit the endpoint, because a fast user can send a request on every page change.

## 142: How does accessibility depend on the chosen layer?

The primitives supply the ARIA roles, the keyboard handling and the focus management, so the accessibility depends on the parts you assemble around them. The styled components use the same primitives, so they inherit that behavior, but a custom template can still break the semantics. Test each custom template with a screen reader and with keyboard-only navigation.

## 143: How do you check the color contrast of a Select trigger in dark mode?

Sample the trigger text and background in dark mode with the browser's contrast tool, and compare the result with the target ratio. The preset sets the surface and text tokens for dark mode, so a custom color in a template can fail even when the preset passes. Fix the token in the preset, not with a one-off class, so every component stays consistent.

## 144: How do you handle focus and keyboard order in a Dialog with a form?

Put the first field first in the DOM, so focus lands on it when the dialog opens. Keep the primary action last, and place the close control where the user expects it. Test Tab and Shift+Tab across the form, because a custom footer can change the order.

## 145: What is the trade-off of dismissable={false} on a Dialog?

Turning off the dismiss gesture stops accidental data loss, but it also removes an escape route that some users expect. Always keep a visible close control, and keep `closeOnEscape` on unless the flow requires confirmation. Explain the reason in the UI, so the user knows why the dialog stays open.

## 146: How do you run several PrimeReact apps on one page without style clashes?

Use `withIsolation` with a unique key for each app, and render each app in its own root container. Each app then gets its own theme runtime and its own scoped styles. Test the page in every browser you support, since the experimental API is the part most likely to change between releases.

## 147: How do you support a multi-tenant product with a different theme per customer?

Build one preset per tenant with `definePreset` on a shared base, and pass the tenant's preset to the provider when the tenant loads. If tenants appear on one page, use isolation with a key per tenant. Keep the tenant presets in data, not in code, when the list changes often.

## 148: Why is the license key visible in the browser, and what does that mean for a team?

The provider receives the key on the client, so the key ships in the JavaScript bundle and any user can read it. The license terms, not the key, control who may use the software, so a leaked key is a licensing concern rather than a secret that unlocks data. Do not reuse the key for a backend service, and do not rely on the banner as a security boundary.

## 149: When should you pick PrimeReact 11 over another React component library?

Pick PrimeReact 11 when the team wants a large set of ready-made components, including the DataTable, the Select and the DatePicker, and when the React 19 requirement and the license fit the company. Check the component list against the screens you need, since some v10 components are absent in 11.2.4. Compare the result with the other libraries on accessibility, bundle size and the license, rather than on the screenshots.

## 150: What is the most common mistake when upgrading to PrimeReact 11?

The most common mistake is to keep the v10 CSS and the v11 provider together, which gives a page with mixed styles and missing components. The second most common is the DataTable rows prop, because `value` no longer holds the rows and the table renders empty without an error. Start with the provider, the presets and the DataTable, then run the tests, since those three areas catch most of the problems.
