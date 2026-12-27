# Flowbite Angular Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 questions on Flowbite Angular: 50 easy, 50 moderate and 50 advanced. The answers target flowbite-angular 21.0.0, which peers on Angular 21 and Tailwind CSS 4. Where a point comes from the package source rather than the official docs, the answer says so.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is flowbite-angular and how does it relate to Flowbite?](#1-what-is-flowbite-angular-and-how-does-it-relate-to-flowbite)
- [2: Which Angular version does flowbite-angular 21 support?](#2-which-angular-version-does-flowbite-angular-21-support)
- [3: Which packages do you install with flowbite-angular?](#3-which-packages-do-you-install-with-flowbite-angular)
- [4: What peer dependencies does flowbite-angular 21 declare?](#4-what-peer-dependencies-does-flowbite-angular-21-declare)
- [5: How do you set up Tailwind CSS so flowbite-angular classes are generated?](#5-how-do-you-set-up-tailwind-css-so-flowbite-angular-classes-are-generated)
- [6: What does the @source line do in the stylesheet?](#6-what-does-the-source-line-do-in-the-stylesheet)
- [7: Does flowbite-angular have an ng add schematic?](#7-does-flowbite-angular-have-an-ng-add-schematic)
- [8: How do you use a flowbite-angular component in a standalone component?](#8-how-do-you-use-a-flowbite-angular-component-in-a-standalone-component)
- [9: What is the difference between the root entry point and a component entry point like flowbite-angular/button?](#9-what-is-the-difference-between-the-root-entry-point-and-a-component-entry-point-like-flowbite-angularbutton)
- [10: Which subpath entry points does the package expose?](#10-which-subpath-entry-points-does-the-package-expose)
- [11: How do you add a primary button and a link styled as a button?](#11-how-do-you-add-a-primary-button-and-a-link-styled-as-a-button)
- [12: Which color keys does the button color input accept?](#12-which-color-keys-does-the-button-color-input-accept)
- [13: How do you build a card with a header and body?](#13-how-do-you-build-a-card-with-a-header-and-body)
- [14: How do you show an alert with a dismiss button?](#14-how-do-you-show-an-alert-with-a-dismiss-button)
- [15: How do you add a badge to a button or a label?](#15-how-do-you-add-a-badge-to-a-button-or-a-label)
- [16: What is the flowbiteIndicator directive for?](#16-what-is-the-flowbiteindicator-directive-for)
- [17: How do you build a breadcrumb trail?](#17-how-do-you-build-a-breadcrumb-trail)
- [18: How do you make a button group?](#18-how-do-you-make-a-button-group)
- [19: What selectors make up the table component?](#19-what-selectors-make-up-the-table-component)
- [20: How do you render table rows from an array?](#20-how-do-you-render-table-rows-from-an-array)
- [21: How do you attach a tooltip to an element?](#21-how-do-you-attach-a-tooltip-to-an-element)
- [22: What does the clipboard component do?](#22-what-does-the-clipboard-component-do)
- [23: How do you build a form field with a label, input and helper text?](#23-how-do-you-build-a-form-field-with-a-label-input-and-helper-text)
- [24: What does the flowbiteFormControl directive do?](#24-what-does-the-flowbiteformcontrol-directive-do)
- [25: How do you add a theme toggle button to the page?](#25-how-do-you-add-a-theme-toggle-button-to-the-page)
- [26: How do you build a sidebar with flowbite-angular?](#26-how-do-you-build-a-sidebar-with-flowbite-angular)
- [27: How do you build a responsive navbar with a mobile toggle?](#27-how-do-you-build-a-responsive-navbar-with-a-mobile-toggle)
- [28: How do you build a tabs component?](#28-how-do-you-build-a-tabs-component)
- [29: What is the difference between flowbiteButton on a button and on an anchor?](#29-what-is-the-difference-between-flowbitebutton-on-a-button-and-on-an-anchor)
- [30: Which inputs does the modal accept?](#30-which-inputs-does-the-modal-accept)
- [31: Which directives make up a modal?](#31-which-directives-make-up-a-modal)
- [32: Which directives make up a dropdown?](#32-which-directives-make-up-a-dropdown)
- [33: What does the customTheme input do?](#33-what-does-the-customtheme-input-do)
- [34: Which colors can you pass to a component?](#34-which-colors-can-you-pass-to-a-component)
- [35: Which sizes does flowbite-angular define?](#35-which-sizes-does-flowbite-angular-define)
- [36: What is the flowbite-icon component for?](#36-what-is-the-flowbite-icon-component-for)
- [37: How do you register icons so flowbite-icon can find them?](#37-how-do-you-register-icons-so-flowbite-icon-can-find-them)
- [38: Which icon entry points does the package provide?](#38-which-icon-entry-points-does-the-package-provide)
- [39: What is the default localStorage key for the theme?](#39-what-is-the-default-localstorage-key-for-the-theme)
- [40: What are the two dark mode strategies in the Theme config?](#40-what-are-the-two-dark-mode-strategies-in-the-theme-config)
- [41: What is the default theme configuration?](#41-what-is-the-default-theme-configuration)
- [42: How do you provide a global configuration for one component?](#42-how-do-you-provide-a-global-configuration-for-one-component)
- [43: What does createTheme do?](#43-what-does-createtheme-do)
- [44: What do mergeDeep and cloneDeep do?](#44-what-do-mergedeep-and-clonedeep-do)
- [45: Which helpers does the root entry point export?](#45-which-helpers-does-the-root-entry-point-export)
- [46: Which Angular CDK module does the clipboard component use?](#46-which-angular-cdk-module-does-the-clipboard-component-use)
- [47: What does the flowbiteLabel directive do?](#47-what-does-the-flowbitelabel-directive-do)
- [48: What is the flowbiteHelper directive for?](#48-what-is-the-flowbitehelper-directive-for)
- [49: Why does flowbite-angular depend on ng-primitives?](#49-why-does-flowbite-angular-depend-on-ng-primitives)
- [50: How do you make a striped table?](#50-how-do-you-make-a-striped-table)

### Moderate Questions (51-100)

- [51: How do you change the colors of every button in the app?](#51-how-do-you-change-the-colors-of-every-button-in-the-app)
- [52: What is the difference between baseTheme and customTheme in a component config?](#52-what-is-the-difference-between-basetheme-and-customtheme-in-a-component-config)
- [53: How do you replace the whole base theme for one component type?](#53-how-do-you-replace-the-whole-base-theme-for-one-component-type)
- [54: How do you change the localStorage key the theme toggle uses?](#54-how-do-you-change-the-localstorage-key-the-theme-toggle-uses)
- [55: How do you set up class-based dark mode with the Theme directive?](#55-how-do-you-set-up-class-based-dark-mode-with-the-theme-directive)
- [56: How do you use attribute-based dark mode instead of a class?](#56-how-do-you-use-attribute-based-dark-mode-instead-of-a-class)
- [57: Why can the page turn dark on a first visit even when the default theme is light?](#57-why-can-the-page-turn-dark-on-a-first-visit-even-when-the-default-theme-is-light)
- [58: How do you build a modal with a header, body and footer?](#58-how-do-you-build-a-modal-with-a-header-body-and-footer)
- [59: How do you change where a modal opens or how big it is?](#59-how-do-you-change-where-a-modal-opens-or-how-big-it-is)
- [60: How do you open and close a sidebar with a signal?](#60-how-do-you-open-and-close-a-sidebar-with-a-signal)
- [61: How do you use the fixed and open inputs on a navbar?](#61-how-do-you-use-the-fixed-and-open-inputs-on-a-navbar)
- [62: How do you change the look of the theme toggle with customTheme?](#62-how-do-you-change-the-look-of-the-theme-toggle-with-customtheme)
- [63: What does the flush option do on an accordion?](#63-what-does-the-flush-option-do-on-an-accordion)
- [64: How do you use the pagination components?](#64-how-do-you-use-the-pagination-components)
- [65: How do you add an icon-only item to a navbar?](#65-how-do-you-add-an-icon-only-item-to-a-navbar)
- [66: How do you show a table with rows from a signal?](#66-how-do-you-show-a-table-with-rows-from-a-signal)
- [67: How do you put an icon inside a button?](#67-how-do-you-put-an-icon-inside-a-button)
- [68: How do you show a tooltip on a button?](#68-how-do-you-show-a-tooltip-on-a-button)
- [69: How do you build a dropdown menu with items?](#69-how-do-you-build-a-dropdown-menu-with-items)
- [70: How do you copy text with the clipboard component?](#70-how-do-you-copy-text-with-the-clipboard-component)
- [71: Can you use flowbite-angular components in a zoneless app?](#71-can-you-use-flowbite-angular-components-in-a-zoneless-app)
- [72: How do you test a flowbite-angular component with TestBed?](#72-how-do-you-test-a-flowbite-angular-component-with-testbed)
- [73: How do you make a button that navigates?](#73-how-do-you-make-a-button-that-navigates)
- [74: What is the difference between a badge and an indicator?](#74-what-is-the-difference-between-a-badge-and-an-indicator)
- [75: How do you style one instance of a component with customTheme?](#75-how-do-you-style-one-instance-of-a-component-with-customtheme)
- [76: What is the main trade-off between flowbite-angular components and Flowbite's data-attribute JavaScript in an Angular app?](#76-what-is-the-main-trade-off-between-flowbite-angular-components-and-flowbites-data-attribute-javascript-in-an-angular-app)
- [77: Can you put Flowbite data attributes such as data-modal-target in an Angular template?](#77-can-you-put-flowbite-data-attributes-such-as-data-modal-target-in-an-angular-template)
- [78: When and where should you call initFlowbite in an Angular app?](#78-when-and-where-should-you-call-initflowbite-in-an-angular-app)
- [79: Why does initFlowbite miss elements that Angular renders later?](#79-why-does-initflowbite-miss-elements-that-angular-renders-later)
- [80: Why can the core Flowbite JavaScript and flowbite-angular fight over the same element?](#80-why-can-the-core-flowbite-javascript-and-flowbite-angular-fight-over-the-same-element)
- [81: How do you import the core Flowbite init function in an Angular project?](#81-how-do-you-import-the-core-flowbite-init-function-in-an-angular-project)
- [82: How do you add the core Flowbite Tailwind plugin in a Tailwind v4 stylesheet?](#82-how-do-you-add-the-core-flowbite-tailwind-plugin-in-a-tailwind-v4-stylesheet)
- [83: How do you pick a Flowbite theme in the core package?](#83-how-do-you-pick-a-flowbite-theme-in-the-core-package)
- [84: Do you need the core Flowbite plugin to use flowbite-angular?](#84-do-you-need-the-core-flowbite-plugin-to-use-flowbite-angular)
- [85: What does the flowbite-angular @source line add that the core @source does not?](#85-what-does-the-flowbite-angular-source-line-add-that-the-core-source-does-not)
- [86: What does the warning "No icon named ... was found" mean, and how do you fix it?](#86-what-does-the-warning-no-icon-named--was-found-mean-and-how-do-you-fix-it)
- [87: When is the role="img" on flowbite-icon a problem?](#87-when-is-the-roleimg-on-flowbite-icon-a-problem)
- [88: How does flowbite-icon insert the SVG on the client?](#88-how-does-flowbite-icon-insert-the-svg-on-the-client)
- [89: How do you set a default for every flowbite-icon in the app?](#89-how-do-you-set-a-default-for-every-flowbite-icon-in-the-app)
- [90: Does the modal return focus to the trigger when it closes?](#90-does-the-modal-return-focus-to-the-trigger-when-it-closes)
- [91: How do you avoid layout shift when the sidebar opens?](#91-how-do-you-avoid-layout-shift-when-the-sidebar-opens)
- [92: Does the tooltip open for keyboard users?](#92-does-the-tooltip-open-for-keyboard-users)
- [93: How do you style a custom component so it follows the dark theme?](#93-how-do-you-style-a-custom-component-so-it-follows-the-dark-theme)
- [94: How do you read the saved theme in code outside the Flowbite components?](#94-how-do-you-read-the-saved-theme-in-code-outside-the-flowbite-components)
- [95: How do you use flowbite icons next to another icon set?](#95-how-do-you-use-flowbite-icons-next-to-another-icon-set)
- [96: What changes when you upgrade flowbite-angular from the 20 line to 21?](#96-what-changes-when-you-upgrade-flowbite-angular-from-the-20-line-to-21)
- [97: What happens if @angular/cdk is on the wrong major version?](#97-what-happens-if-angularcdk-is-on-the-wrong-major-version)
- [98: How do you test that a modal opens and closes in a unit test?](#98-how-do-you-test-that-a-modal-opens-and-closes-in-a-unit-test)
- [99: How does the per-component entry point help with bundle size?](#99-how-does-the-per-component-entry-point-help-with-bundle-size)
- [100: How do you check how much flowbite-angular adds to your bundle?](#100-how-do-you-check-how-much-flowbite-angular-adds-to-your-bundle)

### Advanced Questions (101-150)

- [101: How is theme state shared across a component tree?](#101-how-is-theme-state-shared-across-a-component-tree)
- [102: How does a component config resolve its defaults?](#102-how-does-a-component-config-resolve-its-defaults)
- [103: What is ng-primitives and how does flowbite-angular use it?](#103-what-is-ng-primitives-and-how-does-flowbite-angular-use-it)
- [104: Why does flowbite-angular pin tailwind-merge to 2.5.5 as a peer?](#104-why-does-flowbite-angular-pin-tailwind-merge-to-255-as-a-peer)
- [105: How does the flowbite-icon component render on the server?](#105-how-does-the-flowbite-icon-component-render-on-the-server)
- [106: How do you avoid hydration mismatches with flowbite-icon?](#106-how-do-you-avoid-hydration-mismatches-with-flowbite-icon)
- [107: Does the Theme directive work with server-side rendering?](#107-does-the-theme-directive-work-with-server-side-rendering)
- [108: How do you prevent a flash of the wrong theme on SSR pages?](#108-how-do-you-prevent-a-flash-of-the-wrong-theme-on-ssr-pages)
- [109: How do custom classes merge with the built-in classes of a component?](#109-how-do-custom-classes-merge-with-the-built-in-classes-of-a-component)
- [110: How do the state-based classes such as data-focus and data-hover work?](#110-how-do-the-state-based-classes-such-as-data-focus-and-data-hover-work)
- [111: How do you add a new color variant to a component?](#111-how-do-you-add-a-new-color-variant-to-a-component)
- [112: What is the structure of a color entry in a theme?](#112-what-is-the-structure-of-a-color-entry-in-a-theme)
- [113: How do you clean up custom listeners that you add next to flowbite-angular components?](#113-how-do-you-clean-up-custom-listeners-that-you-add-next-to-flowbite-angular-components)
- [114: What is the trade-off of OnPush and signals in these components?](#114-what-is-the-trade-off-of-onpush-and-signals-in-these-components)
- [115: Why does the Icon component use ViewEncapsulation.None?](#115-why-does-the-icon-component-use-viewencapsulationnone)
- [116: What security risk comes from the svg input and innerHTML?](#116-what-security-risk-comes-from-the-svg-input-and-innerhtml)
- [117: Is it safe to pass user-provided SVG to flowbite-icon?](#117-is-it-safe-to-pass-user-provided-svg-to-flowbite-icon)
- [118: How do you show user text in an alert or card without an XSS risk?](#118-how-do-you-show-user-text-in-an-alert-or-card-without-an-xss-risk)
- [119: How does the clipboard component behave on an insecure origin?](#119-how-does-the-clipboard-component-behave-on-an-insecure-origin)
- [120: Does flowbite-angular support right-to-left layouts?](#120-does-flowbite-angular-support-right-to-left-layouts)
- [121: How does the table component handle large datasets?](#121-how-does-the-table-component-handle-large-datasets)
- [122: How do you test accessibility of a flowbite-angular page?](#122-how-do-you-test-accessibility-of-a-flowbite-angular-page)
- [123: Is flowbite-angular actively maintained?](#123-is-flowbite-angular-actively-maintained)
- [124: How do the package versions map to Angular versions?](#124-how-do-the-package-versions-map-to-angular-versions)
- [125: How does flowbite-angular compare with Flowbite React?](#125-how-does-flowbite-angular-compare-with-flowbite-react)
- [126: When would you choose flowbite-angular over Angular Material or PrimeNG?](#126-when-would-you-choose-flowbite-angular-over-angular-material-or-primeng)
- [127: Why does flowbite-angular need both ng-primitives and @angular/cdk?](#127-why-does-flowbite-angular-need-both-ng-primitives-and-angularcdk)
- [128: How would you write a themed wrapper component that takes a color input?](#128-how-would-you-write-a-themed-wrapper-component-that-takes-a-color-input)
- [129: How do you apply brand colors to both light and dark mode?](#129-how-do-you-apply-brand-colors-to-both-light-and-dark-mode)
- [130: How do you keep the theme across subdomains?](#130-how-do-you-keep-the-theme-across-subdomains)
- [131: How do you make a multi-step form with validation?](#131-how-do-you-make-a-multi-step-form-with-validation)
- [132: How do you convert a Flowbite HTML template that uses data attributes into Angular?](#132-how-do-you-convert-a-flowbite-html-template-that-uses-data-attributes-into-angular)
- [133: How do you debug a component that looks unstyled in a production build?](#133-how-do-you-debug-a-component-that-looks-unstyled-in-a-production-build)
- [134: Why is a flowbite-icon missing in a unit test but present in the app?](#134-why-is-a-flowbite-icon-missing-in-a-unit-test-but-present-in-the-app)
- [135: Why does dark mode not apply after you add the theme toggle?](#135-why-does-dark-mode-not-apply-after-you-add-the-theme-toggle)
- [136: Why does the theme toggle show the wrong state after a server render?](#136-why-does-the-theme-toggle-show-the-wrong-state-after-a-server-render)
- [137: What happens when localStorage is blocked in the browser?](#137-what-happens-when-localstorage-is-blocked-in-the-browser)
- [138: How do you audit the dependency tree of flowbite-angular?](#138-how-do-you-audit-the-dependency-tree-of-flowbite-angular)
- [139: What license does flowbite-angular use?](#139-what-license-does-flowbite-angular-use)
- [140: When should you not use flowbite-angular?](#140-when-should-you-not-use-flowbite-angular)
- [141: How do you pin flowbite-angular for a long-lived product?](#141-how-do-you-pin-flowbite-angular-for-a-long-lived-product)
- [142: What should you check before you adopt flowbite-angular in production?](#142-what-should-you-check-before-you-adopt-flowbite-angular-in-production)
- [143: How do you write tests for flowbite-angular pages in CI?](#143-how-do-you-write-tests-for-flowbite-angular-pages-in-ci)
- [144: Why is the Theme a directive and not a service?](#144-why-is-the-theme-a-directive-and-not-a-service)
- [145: Does the theme toggle update when another browser tab changes the theme?](#145-does-the-theme-toggle-update-when-another-browser-tab-changes-the-theme)
- [146: When is the core Flowbite JavaScript a better choice than flowbite-angular?](#146-when-is-the-core-flowbite-javascript-a-better-choice-than-flowbite-angular)
- [147: How would you wrap flowbite-angular components in an internal design system?](#147-how-would-you-wrap-flowbite-angular-components-in-an-internal-design-system)
- [148: What does the ng-icons peer version mean for icon upgrades?](#148-what-does-the-ng-icons-peer-version-mean-for-icon-upgrades)
- [149: How do you keep Tailwind from dropping the flowbite-angular classes in production?](#149-how-do-you-keep-tailwind-from-dropping-the-flowbite-angular-classes-in-production)
- [150: What would you check in a code review of a flowbite-angular change?](#150-what-would-you-check-in-a-code-review-of-a-flowbite-angular-change)

---

# Easy Questions (1-50)

## 1: What is flowbite-angular and how does it relate to Flowbite?

flowbite-angular is an open source set of Angular components styled with Tailwind CSS utility classes. It follows the design of Flowbite, the Tailwind component library, but it is a separate npm package with its own Angular components. The core flowbite package provides the Tailwind plugin and the vanilla JavaScript behavior, and flowbite-angular does not depend on it at runtime.

## 2: Which Angular version does flowbite-angular 21 support?

flowbite-angular 21.0.0 declares a peer dependency of @angular/core and @angular/cdk in the range `>=21.0.0 <22.0.0`. Install it in an Angular 21 project. The 20.x line declares the same kind of range for Angular 20, so do not mix major versions.

## 3: Which packages do you install with flowbite-angular?

The README installs three packages in one command: `npm i flowbite-angular ng-primitives @ng-icons/core`. Tailwind CSS is also needed, and the peer list adds `tailwindcss` and `@tailwindcss/postcss` at `^4.0.0`. The README shows `npm i tailwindcss` as the first step.

```bash
npm i tailwindcss @tailwindcss/postcss
npm i flowbite-angular ng-primitives @ng-icons/core
```

## 4: What peer dependencies does flowbite-angular 21 declare?

The package declares these peers: @angular/core and @angular/cdk (`>=21.0.0 <22.0.0`), ng-primitives and @ng-primitives/state (`^0.90.0`), @ng-icons/core (`^31.3.0`), tailwindcss and @tailwindcss/postcss (`^4.0.0`), tailwind-merge (pinned to `2.5.5`), and rxjs (`^7.4.0`). Its only regular dependency is tslib.

## 5: How do you set up Tailwind CSS so flowbite-angular classes are generated?

Import Tailwind in your global stylesheet, then tell Tailwind to scan the flowbite-angular package. Without the `@source` line, Tailwind does not see the class names inside the library.

```css
/* src/styles.css */
@import "tailwindcss";

@source "node_modules/flowbite-angular";
```

## 6: What does the @source line do in the stylesheet?

In Tailwind CSS 4, `@source` adds a path to the files Tailwind scans for class names. flowbite-angular builds its class strings in TypeScript, so Tailwind needs to read those files to emit the utilities. If a component looks unstyled, check that the `@source` path points at the installed package.

## 7: Does flowbite-angular have an ng add schematic?

No. The package.json has no `schematics` or `ng-add` entry, so `ng add flowbite-angular` does not do setup for you. Install the packages with npm, then add the Tailwind import and the `@source` line by hand.

## 8: How do you use a flowbite-angular component in a standalone component?

Import the component's class from its own entry point and add it to the `imports` array. Components are standalone by default in Angular 21, so the decorator does not need a flag.

```ts
import { Component } from "@angular/core";
import { Button } from "flowbite-angular/button";

@Component({
  selector: "app-save",
  imports: [Button],
  template: `<button flowbiteButton color="primary">Save</button>`,
})
export class SaveComponent {}
```

## 9: What is the difference between the root entry point and a component entry point like flowbite-angular/button?

The package defines a root export and one subpath export per component, such as `flowbite-angular/button`, `flowbite-angular/modal` and `flowbite-angular/icon`. Importing from the component subpath keeps the bundle small, because each entry point is a separate ES module. The root entry point exports helpers such as `createTheme`, `mergeDeep` and `colorToTheme`.

## 10: Which subpath entry points does the package expose?

The package.json exports map lists these component entry points: accordion, alert, badge, breadcrumb, button, button-group, card, clipboard, dropdown, form, icon, indicator, modal, navbar, pagination, sidebar, tab, table, theme-toggle and tooltip. Icons live under `icon/brand`, `icon/outline/*` and `icon/solid/*`.

## 11: How do you add a primary button and a link styled as a button?

The button directive is `flowbiteButton`. It works on a `button` element and on an `a` element, as the compiled selector `button[flowbiteButton], a[flowbiteButton]` shows. Use `color` and `size` inputs to pick the variant.

```html
<button flowbiteButton color="primary" size="lg">Create account</button>
<a flowbiteButton color="default" href="/docs">Read the docs</a>
```

## 12: Which color keys does the button color input accept?

The button color input is typed as `keyof FlowbiteBaseButtonColors`, which picks from the default, info, failure, success, warning and primary keys of the theme colors. Use one of these keys rather than a raw CSS class. Pass `outline` or `pill` as boolean inputs to change the shape.

## 13: How do you build a card with a header and body?

Use the three card directives: `flowbiteCard` on the wrapper, `flowbiteCardHeader` and `flowbiteCardContent`. The directives add the Tailwind classes, so you only write the text and images.

```html
<div flowbiteCard>
  <div flowbiteCardHeader>Plan</div>
  <div flowbiteCardContent>
    <p>Includes support and updates for one year.</p>
  </div>
</div>
```

## 14: How do you show an alert with a dismiss button?

An alert uses `div[flowbiteAlert]` with an inner `flowbiteAlertContent` block. The close control is `flowbiteAlertButton` on a `button` or an `a` element. The dismiss behavior is in your code, so hide the alert with an `@if` on a signal you control.

```ts
import { Component, signal } from "@angular/core";
import { Alert, AlertButton, AlertContent } from "flowbite-angular/alert";

@Component({
  selector: "app-notice",
  imports: [Alert, AlertButton, AlertContent],
  template: `
    @if (visible()) {
      <div flowbiteAlert>
        <div flowbiteAlertContent>Your export is ready.</div>
        <button flowbiteAlertButton (click)="visible.set(false)">Close</button>
      </div>
    }
  `,
})
export class NoticeComponent {
  readonly visible = signal(true);
}
```

The alert directives are `div[flowbiteAlert]`, `div[flowbiteAlertContent]` and `button[flowbiteAlertButton]` (or an anchor). The dismiss logic is not built in, so the page hides the alert with an `@if` on a signal you control.

## 15: How do you add a badge to a button or a label?

The badge is a `span` with the `flowbiteBadge` directive. For a clickable badge, use `flowbiteBadgeButton` on a button or `flowbiteBadgeLink` on an anchor. Badges are small, so keep the text short.

```html
<span flowbiteBadge>New</span>
<button flowbiteBadgeButton>Filter: Active</button>
```

## 16: What is the flowbiteIndicator directive for?

The indicator is a `span` with `flowbiteIndicator`. It draws a small status dot or count marker, usually on top of an icon or avatar. Put it inside a parent with `position: relative` so the marker can be placed.

## 17: How do you build a breadcrumb trail?

The breadcrumb uses `nav[flowbiteBreadcrumb]`, an `ol[flowbiteBreadcrumbContent]` and one `li[flowbiteBreadcrumbItem]` per step. The list items are what the user sees as the path, so put the current page last and link only the earlier steps.

```html
<nav flowbiteBreadcrumb aria-label="Breadcrumb">
  <ol flowbiteBreadcrumbContent>
    <li flowbiteBreadcrumbItem><a href="/">Home</a></li>
    <li flowbiteBreadcrumbItem><a href="/products">Products</a></li>
    <li flowbiteBreadcrumbItem>Keyboard</li>
  </ol>
</nav>
```

## 18: How do you make a button group?

Wrap the buttons in a `div` with the `flowbiteButtonGroup` directive. The group class is `ButtonGroup`, and it lays the buttons out as one control. Keep every button in the group on the same `size` so the heights match.

## 19: What selectors make up the table component?

The table uses `table[flowbiteTable]`, then `tr[flowbiteTableHead]`, `tr[flowbiteTableBody]` and `tr[flowbiteTableFoot]` for the rows. The table component takes inputs such as `striped`, `color` and `customTheme`. Keep the header row inside `thead` so screen readers can read the column names.

## 20: How do you render table rows from an array?

Use the Angular `@for` block inside the body row wrapper. This keeps the markup in plain Angular syntax and does not need a library helper.

```ts
import { Component } from "@angular/core";
import { Table, TableBody, TableHead } from "flowbite-angular/table";

@Component({
  selector: "app-users",
  imports: [Table, TableBody, TableHead],
  template: `
    <table flowbiteTable>
      <thead>
        <tr flowbiteTableHead>
          <th>Name</th>
          <th>Role</th>
        </tr>
      </thead>
      <tbody>
        @for (user of users; track user.id) {
          <tr flowbiteTableBody>
            <td>{{ user.name }}</td>
            <td>{{ user.role }}</td>
          </tr>
        }
      </tbody>
    </table>
  `,
})
export class UsersComponent {
  readonly users = [{ id: 1, name: "Ada", role: "Admin" }];
}
```

The compiled selectors put the row directives on `tr`: `tr[flowbiteTableHead]` and `tr[flowbiteTableBody]`. The table itself takes a `striped` input, so use the typings to confirm its type before you set it.

## 21: How do you attach a tooltip to an element?

A tooltip has two parts. The `Tooltip` directive (`[flowbiteTooltip]`) styles the bubble. The trigger is `[ngpTooltipTrigger]` from ng-primitives, which takes a template reference that holds the bubble. The clipboard component in this package uses this exact pattern.

```html
<button flowbiteButton [ngpTooltipTrigger]="tip">Copy</button>
<ng-template #tip>
  <div flowbiteTooltip>Copy to clipboard</div>
</ng-template>
```

## 22: What does the clipboard component do?

The clipboard component is a `div[flowbiteClipboard]` that copies a value to the clipboard. It has `id` and `value` inputs, and it uses `@angular/cdk/clipboard` to write the text. Give it a `value` string that is already safe for the user to copy.

## 23: How do you build a form field with a label, input and helper text?

Use `div[flowbiteFormField]` for the wrapper, `label[flowbiteLabel]` for the label, `flowbiteFormControl` on the input, and `flowbiteHelper` for the hint text. The form field directives come from ng-primitives form-field, so the label and helper are linked for screen readers.

```html
<div flowbiteFormField>
  <label flowbiteLabel for="email">Email</label>
  <input flowbiteFormControl id="email" type="email" />
  <p flowbiteHelper>We never share your email.</p>
</div>
```

## 24: What does the flowbiteFormControl directive do?

It marks an input as a styled form control. The directive comes from the form entry point, and its compiled config and state tokens show it is themed the same way as the other components. Use it inside the form field wrapper so the label and helper directives sit around it. The form component's `color`, `size` and `mode` inputs control its look.

## 25: How do you add a theme toggle button to the page?

Put the `flowbiteTheme` directive on a root element or as a host directive, then add a `button[flowbiteThemeToggle]`. The toggle flips the page between light and dark, and it saves the choice in localStorage. The toggle component lives in the `flowbite-angular/theme-toggle` entry point.

```ts
import { Component } from "@angular/core";
import { Theme, ThemeToggle } from "flowbite-angular/theme-toggle";

@Component({
  selector: "app-root",
  hostDirectives: [Theme],
  imports: [ThemeToggle],
  template: `<button
    flowbiteThemeToggle
    aria-label="Toggle dark mode"
  ></button>`,
})
export class AppComponent {}
```

The `Theme` class has the selector `[flowbiteTheme]` and the `ThemeToggle` class matches `button[flowbiteThemeToggle]`. Both live in the `flowbite-angular/theme-toggle` entry point.

## 26: How do you build a sidebar with flowbite-angular?

The sidebar is an `aside[flowbiteSidebar]`. Inside it you put a `div[flowbiteSidebarContent]`, and each link is `a[flowbiteSidebarItem]` or `button[flowbiteSidebarItem]`. The `Sidebar` class has an `open` input, so a signal you own controls whether it is open.

```ts
import { Component, signal } from "@angular/core";
import {
  Sidebar,
  SidebarContent,
  SidebarItem,
  SidebarToggle,
} from "flowbite-angular/sidebar";

@Component({
  selector: "app-shell",
  imports: [Sidebar, SidebarContent, SidebarItem, SidebarToggle],
  template: `
    <button flowbiteSidebarToggle (click)="open.set(!open())">Menu</button>
    <aside flowbiteSidebar [open]="open()">
      <div flowbiteSidebarContent>
        <a flowbiteSidebarItem href="/home">Home</a>
        <a flowbiteSidebarItem href="/reports">Reports</a>
      </div>
    </aside>
  `,
})
export class ShellComponent {
  readonly open = signal(false);
}
```

## 27: How do you build a responsive navbar with a mobile toggle?

The navbar is `nav[flowbiteNavbar]`. It has a brand link with `a[flowbiteNavbarBrand]`, links with `flowbiteNavbarItem`, and a `button[flowbiteNavbarToggle]` that shows on small screens. The inner list lives in `div[flowbiteNavbarContent]`. The `Navbar` class takes `open` and `fixed` inputs.

```html
<nav flowbiteNavbar [fixed]="true">
  <a flowbiteNavbarBrand href="/">Acme</a>
  <button flowbiteNavbarToggle (click)="open.set(!open())">Menu</button>
  <div flowbiteNavbarContent>
    <a flowbiteNavbarItem href="/pricing">Pricing</a>
    <a flowbiteNavbarItem href="/docs">Docs</a>
  </div>
</nav>
```

The `open` signal is yours to define in the component. Bind it with `[open]="open()"` on the navbar, as you would for the sidebar.

## 28: How do you build a tabs component?

Tabs use `ul[flowbiteTabList]` for the strip, `li[flowbiteTabButton]` for each tab label, and `[flowbiteTab]` plus `[flowbiteTabContent]` for the panels. The classes are `TabList`, `TabButton`, `Tab` and `TabContent`. The behavior comes from the ng-primitives tabs primitive, which the compiled module imports.

## 29: What is the difference between flowbiteButton on a button and on an anchor?

The directive matches `button[flowbiteButton]` and `a[flowbiteButton]`, so one directive styles both. Use a `button` for actions that change state on the page, and use an `a` with an `href` for navigation. Screen readers and keyboard users expect the same element type that the action needs.

## 30: Which inputs does the modal accept?

The `Modal` class has `size`, `position` and `customTheme` inputs. Its default config sets `size` to `md` and `customTheme` to an empty object. The size type is the `FlowbiteSizes` union, which runs from `xs` to `5xl`.

```html
<div flowbiteModal size="lg" position="center">
  <!-- modal content -->
</div>
```

Check the typings for the exact `position` values before you use them, because the position type has its own union.

## 31: Which directives make up a modal?

A modal is built from `div[flowbiteModal]` (or `section[flowbiteModal]`), `[flowbiteModalOverlay]`, `[flowbiteModalContent]`, `h1` to `h6` with `[flowbiteModalHeader]`, and `div[flowbiteModalFooter]`. The overlay and dialog behavior comes from the ng-primitives dialog primitive. Keep the header as a real heading so the dialog title is announced.

## 32: Which directives make up a dropdown?

The dropdown trigger wrapper is `div[flowbiteDropdown]`. The menu is `ul[flowbiteDropdownContent]`, and each entry is `li[flowbiteDropdownItem]`. The classes are `Dropdown`, `DropdownContent` and `DropdownItem`, and the menu behavior comes from the ng-primitives menu primitive.

## 33: What does the customTheme input do?

Every component has a `customTheme` input. It takes a partial theme object that overrides the classes from the base theme for that one instance. Use it for a single button or card that needs a different look, and use a provider when the change should apply to the whole app.

## 34: Which colors can you pass to a component?

Components accept a `color` input typed from the `FlowbiteColors` keys. The core keys are `default`, `info`, `failure`, `success`, `warning` and `primary`. The full color list also includes `dark`, `light`, `blue`, `cyan`, `gray`, `green`, `indigo`, `lime`, `pink`, `purple`, `red`, `teal` and `yellow`. Each color maps to a `light` and a `dark` class string.

## 35: Which sizes does flowbite-angular define?

The `FlowbiteSizes` interface has the keys `xs`, `sm`, `md`, `lg`, `xl`, `2xl`, `3xl`, `4xl` and `5xl`. Components such as the button and the modal accept a `size` input that uses these keys. Use the same size on related controls, such as a button next to an input, so the heights line up.

## 36: What is the flowbite-icon component for?

`flowbite-icon` is a component that renders an SVG icon inside a `display: inline-block` host. You pass an icon name through the `name` input, or pass raw SVG through the `svg` input. The icon is looked up through the ng-icons registry, so the icon must be registered first.

## 37: How do you register icons so flowbite-icon can find them?

Import the icon constants from a flowbite-angular icon entry point and register them with `provideIcons` from `@ng-icons/core`. The name you use in the template is the key of the object you pass in.

```ts
import { Component } from "@angular/core";
import { provideIcons } from "@ng-icons/core";
import { Icon } from "flowbite-angular/icon";
import { moon, sun } from "flowbite-angular/icon/outline/weather";

@Component({
  selector: "app-theme-icon",
  imports: [Icon],
  providers: [provideIcons({ moon, sun })],
  template: `<flowbite-icon name="moon" />`,
})
export class ThemeIconComponent {}
```

The theme toggle source uses this same pattern with `moon` and `sun`.

## 38: Which icon entry points does the package provide?

The package exports `icon/brand`, `icon/outline`, `icon/solid`, and one entry point per group under each: `icon/outline/arrows`, `icon/outline/e-commerce`, `icon/outline/emoji`, `icon/outline/files-folders`, `icon/outline/general`, `icon/outline/media`, `icon/outline/text`, `icon/outline/user`, `icon/outline/weather`, and the matching `icon/solid/*` groups. Import only the groups you use, so the icon bundle stays small.

## 39: What is the default localStorage key for the theme?

The `Theme` directive uses `fba-color-theme` as its default `localStorageKey`. The value stored there is the string `light` or `dark`. Change the key with the `localStorageKey` input or with `provideFlowbiteThemeConfig` if your app already uses that key name.

## 40: What are the two dark mode strategies in the Theme config?

The `type` option takes either `{ type: 'class' }` or `{ type: 'attr', name: 'data-theme' }`. With `class`, the directive adds or removes a `dark` class on the `html` element. With `attr`, it sets the named attribute on `html` to `light` or `dark`.

## 41: What is the default theme configuration?

The default config is `theme: 'light'`, `localStorageKey: 'fba-color-theme'` and `type: { type: 'class' }`. Any value you pass to `provideFlowbiteThemeConfig` is merged over these defaults, so you only pass the keys you want to change.

## 42: How do you provide a global configuration for one component?

Each component has a `provide<Name>Config` function that returns a provider. The function merges your object over the default config for that component. The modal config is a good example: its default sets `size` to `md`, and you can override it for the whole app.

```ts
import { ApplicationConfig } from "@angular/core";
import { provideFlowbiteModalConfig } from "flowbite-angular/modal";

export const appConfig: ApplicationConfig = {
  providers: [provideFlowbiteModalConfig({ size: "lg" })],
};
```

## 43: What does createTheme do?

`createTheme` is exported from the root `flowbite-angular` entry point. It takes a theme object with keys such as `host`, `color` and `size`, and returns a theme that a component config can use as `baseTheme`. The component defaults call it to build their class maps, so you can reuse it to write your own themed component.

## 44: What do mergeDeep and cloneDeep do?

They are helpers exported from the root entry point. `mergeDeep` combines nested objects, which is how a custom theme can override only some keys of a base theme. `cloneDeep` makes a deep copy, so you can change a theme object without mutating the shared default.

## 45: Which helpers does the root entry point export?

The root `flowbite-angular` module exports `cloneDeep`, `colorToTheme`, `createTheme`, `isObject` and `mergeDeep`. Import them from `flowbite-angular` when you build a custom theme or a config. Component code should use the subpath imports instead of the root barrel.

## 46: Which Angular CDK module does the clipboard component use?

The clipboard component imports from `@angular/cdk/clipboard`. That means the CDK package must be installed at a version in the peer range, which is `>=21.0.0 <22.0.0` for flowbite-angular 21. The component writes the value to the clipboard with the CDK's clipboard service.

## 47: What does the flowbiteLabel directive do?

`label[flowbiteLabel]` styles a form label with the theme's label classes. It comes from the form entry point. Pair it with a `for` attribute that matches the input's `id`, as you would with any label.

## 48: What is the flowbiteHelper directive for?

`[flowbiteHelper]` styles the short hint text that sits under a form control. Put it inside the form field wrapper, after the control. Give the helper text an `id` and link it from the input with `aria-describedby` so screen readers read it with the field.

## 49: Why does flowbite-angular depend on ng-primitives?

ng-primitives supplies the headless behavior: keyboard handling, focus state, ARIA roles and the open and close logic for dialogs, menus, tabs and tooltips. flowbite-angular adds the Tailwind classes on top. This split means you get the accessibility work from one library and the look from another.

## 50: How do you make a striped table?

The table component has a `striped` input typed as a boolean, set on the `table[flowbiteTable]` element. Keep the rows on `tr[flowbiteTableBody]` so the body styles apply.

# Moderate Questions (51-100)

## 51: How do you change the colors of every button in the app?

Provide a button config at the application level. Pass a `baseTheme` built with `createTheme`, or a `customTheme` object that overrides only the classes you want. The config is merged over the defaults, so the components you do not touch keep their look.

```ts
import { ApplicationConfig } from "@angular/core";
import { provideFlowbiteButtonConfig } from "flowbite-angular/button";

export const appConfig: ApplicationConfig = {
  providers: [
    provideFlowbiteButtonConfig({
      customTheme: {
        color: {
          primary: {
            light: "bg-brand-600 text-white",
            dark: "dark:bg-brand-500 dark:text-white",
          },
        },
      },
    }),
  ],
};
```

Check the exact shape of `customTheme` in the button typings, since the key names come from the theme object and must match.

## 52: What is the difference between baseTheme and customTheme in a component config?

A component config has two keys. `baseTheme` is the full set of class maps the component ships with, for example the `flowbiteModalTheme` object. `customTheme` is a partial object that the component merges over the base theme. Replace `baseTheme` when you want a new look for every instance, and use `customTheme` for small changes.

## 53: How do you replace the whole base theme for one component type?

Build a theme object with `createTheme` and pass it as `baseTheme` in the provider. Start from the default theme's shape so every key the component reads is still there. Missing keys will leave the class lookups empty.

```ts
import { createTheme } from "flowbite-angular";
import { provideFlowbiteCardConfig } from "flowbite-angular/card";

const brandCard = createTheme({
  host: {
    base: "rounded-2xl border border-gray-200 bg-white shadow-sm",
    dark: "dark:border-gray-700 dark:bg-gray-800",
  },
});

export const cardProviders = [
  provideFlowbiteCardConfig({ baseTheme: brandCard }),
];
```

The `createTheme` call is shown here as the way to build a theme object. Check the card's theme type for the exact keys before you copy this.

## 54: How do you change the localStorage key the theme toggle uses?

Pass `localStorageKey` to the `Theme` directive as an input, or set it in `provideFlowbiteThemeConfig`. Use this when the app already has a key with the same name, or when several apps share one origin. The default key is `fba-color-theme`.

```ts
import { ApplicationConfig } from "@angular/core";
import { provideFlowbiteThemeConfig } from "flowbite-angular/theme-toggle";

export const appConfig: ApplicationConfig = {
  providers: [provideFlowbiteThemeConfig({ localStorageKey: "acme-theme" })],
};
```

## 55: How do you set up class-based dark mode with the Theme directive?

Use the default config, which sets `type: { type: 'class' }`. Add the `Theme` directive to the root component as a host directive, and the directive will add or remove the `dark` class on `html`. Then write your own styles with the `dark:` prefix, and make sure Tailwind's `dark` variant matches the class.

```ts
import { Component } from "@angular/core";
import { Theme } from "flowbite-angular/theme-toggle";

@Component({
  selector: "app-root",
  hostDirectives: [Theme],
  template: `<router-outlet />`,
})
export class AppComponent {}
```

## 56: How do you use attribute-based dark mode instead of a class?

Set the `type` option to `{ type: 'attr', name: 'data-theme' }`. The directive then writes the theme name, `light` or `dark`, to that attribute on `html`. Your CSS selects on the attribute, for example with a custom Tailwind variant that matches `[data-theme=dark]`.

```ts
import { ApplicationConfig } from "@angular/core";
import { provideFlowbiteThemeConfig } from "flowbite-angular/theme-toggle";

export const appConfig: ApplicationConfig = {
  providers: [
    provideFlowbiteThemeConfig({ type: { type: "attr", name: "data-theme" } }),
  ],
};
```

## 57: Why can the page turn dark on a first visit even when the default theme is light?

The `Theme` directive reads localStorage in `afterNextRender`. When nothing is stored, the value is `undefined`, and `toggleTheme(undefined)` flips the current theme. A default of `light` therefore becomes `dark` on the first load. Set the default to `dark` if you want a dark first visit, or store an explicit value on first load. This follows from the directive's code, so test it in your app.

## 58: How do you build a modal with a header, body and footer?

Use the modal directives on a `div[flowbiteModal]` with an overlay, a content block, a header and a footer. The `Modal` class has `size` and `position` inputs. Put the title in a heading element with `flowbiteModalHeader`, so the dialog title is available to assistive technology.

```html
<div flowbiteModalOverlay></div>
<div flowbiteModal size="md">
  <div flowbiteModalContent>
    <h3 flowbiteModalHeader>Delete project</h3>
    <div>This cannot be undone.</div>
    <div flowbiteModalFooter>
      <button flowbiteButton color="failure">Delete</button>
      <button flowbiteButton color="default" outline="true">Cancel</button>
    </div>
  </div>
</div>
```

The open and close state comes from the ng-primitives dialog primitive. Check how the dialog is opened in the modal typings before you wire it to a trigger.

## 59: How do you change where a modal opens or how big it is?

Set the `position` and `size` inputs on the modal. The defaults come from the modal config, where the size is `md`. Use a global provider to change the default for the whole app, and use the input for one modal.

```html
<div flowbiteModal position="top-center" size="2xl">
  <!-- content -->
</div>
```

Check the `position` union in the typings, because the valid values are listed there.

## 60: How do you open and close a sidebar with a signal?

Create a signal for the open state, bind it to the sidebar's `open` input, and toggle it from a button. The `Sidebar` component reads the input as a signal, so the template updates when the signal changes.

```ts
import { Component, signal } from "@angular/core";
import {
  Sidebar,
  SidebarContent,
  SidebarToggle,
} from "flowbite-angular/sidebar";

@Component({
  selector: "app-layout",
  imports: [Sidebar, SidebarContent, SidebarToggle],
  template: `
    <button flowbiteSidebarToggle (click)="isOpen.set(!isOpen())">
      Toggle
    </button>
    <aside flowbiteSidebar [open]="isOpen()">
      <div flowbiteSidebarContent>Menu</div>
    </aside>
  `,
})
export class LayoutComponent {
  readonly isOpen = signal(false);
}
```

## 61: How do you use the fixed and open inputs on a navbar?

The `fixed` input pins the navbar to the top of the viewport. The `open` input controls the collapsed menu on small screens, and you usually bind it to the same signal that the toggle button updates. Keep the navbar outside any scroll container so the fixed position works.

```html
<nav flowbiteNavbar [fixed]="true" [open]="menuOpen()">
  <a flowbiteNavbarBrand href="/">Acme</a>
  <button flowbiteNavbarToggle (click)="menuOpen.set(!menuOpen())">Menu</button>
  <div flowbiteNavbarContent>
    <a flowbiteNavbarItem href="/pricing">Pricing</a>
  </div>
</nav>
```

## 62: How do you change the look of the theme toggle with customTheme?

The theme toggle has a base theme with a color map. Its keys are `default`, `info`, `failure`, `success`, `warning` and `primary`, and each one has a light and a dark class string. Pass a `customTheme` object on the toggle to override only the classes you need for one instance.

```html
<button
  flowbiteThemeToggle
  [customTheme]="{ host: { base: 'rounded-full' } }"
  aria-label="Toggle dark mode"
></button>
```

Check the typings for the exact `customTheme` shape before you override colors.

## 63: What does the flush option do on an accordion?

The `Accordion` class has a boolean `flush` input. When it is on, the accordion adds `border-b` and `bg-transparent` classes, with transparent hover and dark backgrounds, instead of the full `border` it uses when flush is off. Use it when the accordion sits inside a card or a section that already has its own frame.

```html
<div flowbiteAccordion [flush]="true">
  <div flowbiteAccordionItem>
    <h2 flowbiteAccordionTitle>Shipping</h2>
    <div flowbiteAccordionContent>Ships in two days.</div>
  </div>
</div>
```

The accordion items use the ng-primitives accordion primitive for the open and close state.

## 64: How do you use the pagination components?

Pagination uses `nav[flowbitePagination]` with the directives `button[flowbitePaginationPrevious]`, `button[flowbitePaginationNext]`, `button[flowbitePaginationFirst]`, `button[flowbitePaginationLast]` and `button[flowbitePaginationButton]` for each page number. Keep the current page in a signal and update it on click. The component does not fetch data, so your code decides the page count.

```ts
import { Component, computed, signal } from "@angular/core";
import {
  Pagination,
  PaginationButton,
  PaginationNext,
  PaginationPrevious,
} from "flowbite-angular/pagination";

@Component({
  selector: "app-pages",
  imports: [Pagination, PaginationButton, PaginationNext, PaginationPrevious],
  template: `
    <nav flowbitePagination>
      <button flowbitePaginationPrevious (click)="page.set(page() - 1)">
        Previous
      </button>
      <button flowbitePaginationButton (click)="page.set(1)">1</button>
      <button flowbitePaginationNext (click)="page.set(page() + 1)">
        Next
      </button>
    </nav>
  `,
})
export class PagesComponent {
  readonly page = signal(1);
}
```

Clamp the page value to the valid range in your own code, because the directives do not stop the user from going below 1.

## 65: How do you add an icon-only item to a navbar?

Use the `NavbarIconItem` class on a `button[flowbiteNavbarIconItem]` or an `a[flowbiteNavbarIconItem]`. Put a `flowbite-icon` inside it, and give the element an `aria-label`, because the icon alone has no text for a screen reader.

```ts
import { Component } from "@angular/core";
import { Navbar, NavbarIconItem } from "flowbite-angular/navbar";
import { Icon } from "flowbite-angular/icon";
import { provideIcons } from "@ng-icons/core";
import { moon } from "flowbite-angular/icon/outline/weather";

@Component({
  selector: "app-top-bar",
  imports: [Navbar, NavbarIconItem, Icon],
  providers: [provideIcons({ moon })],
  template: `
    <nav flowbiteNavbar>
      <a flowbiteNavbarIconItem href="/theme" aria-label="Appearance">
        <flowbite-icon name="moon" />
      </a>
    </nav>
  `,
})
export class TopBarComponent {}
```

## 66: How do you show a table with rows from a signal?

Store the rows in a signal and read them in the template with `@for`. Give each row a stable `track` key, so Angular reuses rows when the signal changes. Keep the `tr[flowbiteTableBody]` directive on the row element.

```ts
import { Component, signal } from "@angular/core";
import { Table, TableBody, TableHead } from "flowbite-angular/table";

@Component({
  selector: "app-orders",
  imports: [Table, TableBody, TableHead],
  template: `
    <table flowbiteTable>
      <thead>
        <tr flowbiteTableHead>
          <th>Order</th>
          <th>Status</th>
        </tr>
      </thead>
      <tbody>
        @for (order of orders(); track order.id) {
          <tr flowbiteTableBody>
            <td>{{ order.id }}</td>
            <td>{{ order.status }}</td>
          </tr>
        }
      </tbody>
    </table>
  `,
})
export class OrdersComponent {
  readonly orders = signal([{ id: "A1", status: "Paid" }]);
}
```

## 67: How do you put an icon inside a button?

Place a `flowbite-icon` inside the button and give it a `name` that you registered with `provideIcons`. Add an `aria-label` to the button when the icon is the only content, because the icon host has `role="img"` and no text.

```html
<button flowbiteButton color="default" aria-label="Open settings">
  <flowbite-icon name="moon" />
</button>
```

The `moon` name must be registered with `provideIcons` first (see the icon registration question). If the name is missing, the icon component logs a warning and renders nothing.

## 68: How do you show a tooltip on a button?

Use the same two parts: put `[ngpTooltipTrigger]` on the button and point it at an `ng-template` that holds a `div[flowbiteTooltip]`. Keep the tooltip text short, and do not put the only label of a control in the tooltip, because touch users may not see it.

```html
<button flowbiteButton [ngpTooltipTrigger]="tip">Export</button>
<ng-template #tip>
  <div flowbiteTooltip>Export as CSV</div>
</ng-template>
```

## 69: How do you build a dropdown menu with items?

The dropdown uses `div[flowbiteDropdown]` as the wrapper, `ul[flowbiteDropdownContent]` for the menu, and `li[flowbiteDropdownItem]` for each item. The menu behavior comes from the ng-primitives menu primitive. Use real buttons or links for the items, so the keyboard navigation works.

```html
<div flowbiteDropdown>
  <button flowbiteButton color="default">Options</button>
  <ul flowbiteDropdownContent>
    <li flowbiteDropdownItem><a href="/profile">Profile</a></li>
    <li flowbiteDropdownItem><button>Sign out</button></li>
  </ul>
</div>
```

Check the dropdown typings for how the open state is connected to the trigger button in your version.

## 70: How do you copy text with the clipboard component?

Add `div[flowbiteClipboard]` with a `value` input that holds the text to copy. The component uses the CDK clipboard service. Give it an `id` when more than one clipboard is on the page, so you can tell them apart.

```html
<div flowbiteClipboard id="api-key" value="pk_test_example"></div>
```

Use a value the user is allowed to copy. Do not bind a secret token into the page just to copy it.

## 71: Can you use flowbite-angular components in a zoneless app?

The compiled components use signal inputs (`input()`) and `OnPush` change detection, which fits zoneless apps. The theme directive uses `afterNextRender`. Test your app in zoneless mode before you ship.

## 72: How do you test a flowbite-angular component with TestBed?

Import the standalone component in the test and render it with `TestBed.createComponent`. Query the directive selectors, such as `[flowbiteCard]`, to check that the structure is right. Check the classes only for behavior you care about, because the Tailwind classes can change between releases.

```ts
import { TestBed } from "@angular/core/testing";
import { CardComponent } from "./card.component";

it("renders a card header", () => {
  const fixture = TestBed.createComponent(CardComponent);
  fixture.detectChanges();
  expect(
    fixture.nativeElement.querySelector("[flowbiteCardHeader]"),
  ).toBeTruthy();
});
```

## 73: How do you make a button that navigates?

Use an anchor with the `flowbiteButton` directive. The directive matches `a[flowbiteButton]`, so the element keeps its link behavior and gets the button style. Use `routerLink` on the anchor for in-app navigation.

```html
<a flowbiteButton color="primary" routerLink="/checkout">Go to checkout</a>
```

## 74: What is the difference between a badge and an indicator?

A badge is a `span[flowbiteBadge]` with text, such as a label or a count. An indicator is a `span[flowbiteIndicator]` that marks a state, usually as a dot on top of another element. Use a badge when the user needs to read the text, and use an indicator when a color or a dot is enough.

## 75: How do you style one instance of a component with customTheme?

Pass a `customTheme` object to that instance. Only the keys in the object change, and every other class comes from the base theme. This is the right tool for a single button or card, while a provider is better for the whole app.

```html
<button
  flowbiteButton
  color="primary"
  [customTheme]="{ host: { base: 'uppercase tracking-wide' } }"
>
  Subscribe
</button>
```

Check the button typings for the exact keys, because `customTheme` follows the theme object shape.

## 76: What is the main trade-off between flowbite-angular components and Flowbite's data-attribute JavaScript in an Angular app?

flowbite-angular components are Angular components. Their state lives in signals and inputs, so the template and the component stay in sync. Data-attribute JavaScript runs outside Angular, so it can miss elements that Angular renders later and it does not know about your component state. For an Angular app, the components are the normal choice, and the data attributes are a fallback for markup you copy from the Flowbite HTML examples.

## 77: Can you put Flowbite data attributes such as data-modal-target in an Angular template?

Angular accepts them as plain attributes, so the markup compiles. Nothing happens on its own, though, because the handlers come from the core `flowbite` JavaScript, and that code only runs when you call its init functions. The core init functions attach listeners to the elements that exist at the moment they run.

```html
<button
  data-modal-target="defaultModal"
  data-modal-toggle="defaultModal"
  type="button"
>
  Open
</button>
```

## 78: When and where should you call initFlowbite in an Angular app?

Call it once the elements exist, for example in `afterNextRender` in a component that renders them. Calling it in the constructor is too early, because the template is not in the DOM yet. Call it again after route changes if the new page has new data attribute elements.

```ts
import { Component, afterNextRender } from "@angular/core";
import { initFlowbite } from "flowbite";

@Component({
  selector: "app-legacy-widgets",
  template: `<button data-dropdown-toggle="menu" type="button">Menu</button>`,
})
export class LegacyWidgetsComponent {
  constructor() {
    afterNextRender(() => initFlowbite());
  }
}
```

## 79: Why does initFlowbite miss elements that Angular renders later?

The core init functions call `document.querySelectorAll` with the data attribute selector when they run, then attach listeners to the matches they found. Elements added after that call have no listeners. Run the init again after the new elements render, or use a flowbite-angular component for those elements instead.

## 80: Why can the core Flowbite JavaScript and flowbite-angular fight over the same element?

Both systems listen for clicks and keyboard events, so one element with a flowbite-angular directive and a data attribute can open and close twice, or get in a bad state. Pick one system per element. Use the flowbite-angular directive for Angular-owned UI, and use data attributes only for plain markup you do not control. Test the combination in your app before you ship.

## 81: How do you import the core Flowbite init function in an Angular project?

Install the `flowbite` package and import `initFlowbite` from it. The core README shows the same pattern for other frameworks, with a call to `initFlowbite()` after the markup is mounted.

```bash
npm install flowbite
```

```ts
import { initFlowbite } from "flowbite";
```

## 82: How do you add the core Flowbite Tailwind plugin in a Tailwind v4 stylesheet?

Import Tailwind, then load the Flowbite plugin and point Tailwind at the package source. The core README uses the `@plugin` and `@source` at-rules for this. The plugin adds the Flowbite utilities and theme colors that the core JavaScript components expect.

```css
@import "tailwindcss";
@plugin "flowbite/plugin";
@source "node_modules/flowbite";
```

## 83: How do you pick a Flowbite theme in the core package?

The core README gives theme files under `flowbite/src/themes`, such as `default`, `minimal`, `enterprise`, `playful` and `mono`. Import one of them in your stylesheet after the Tailwind import. You import only one theme, because each one sets the same theme variables.

```css
@import "tailwindcss";
@import "flowbite/src/themes/default";
```

## 84: Do you need the core Flowbite plugin to use flowbite-angular?

No. The flowbite-angular package.json lists no `flowbite` dependency or peer dependency. You need the Tailwind setup and the `@source "node_modules/flowbite-angular"` line, and the components work without the core plugin. Add the core plugin only when you also use the data attribute markup from the core docs.

## 85: What does the flowbite-angular @source line add that the core @source does not?

Each `@source` line tells Tailwind which package to scan for class names. The core line covers the core package, and the flowbite-angular line covers the Angular component files, which contain the class strings built by `createTheme`. If you skip the Angular line, the components render without their utilities.

## 86: What does the warning "No icon named ... was found" mean, and how do you fix it?

The `flowbite-icon` component logs this warning when the name you passed is not in the ng-icons registry. The warning text says you may need to import the icon, which is the fix: register the icon with `provideIcons` in the component's providers or the app config. Check the name for a typo too, because icon keys are case sensitive.

## 87: When is the role="img" on flowbite-icon a problem?

The icon host is given `role="img"`, which tells screen readers the element is an image. An icon that is only decoration should be hidden from assistive technology, and you can set `aria-hidden="true"` on the component. An icon that carries meaning, such as the only label of a button, needs an `aria-label`, or the button needs visible text.

```html
<flowbite-icon name="moon" aria-hidden="true" />
<button flowbiteButton aria-label="Dark mode">
  <flowbite-icon name="moon" />
</button>
```

## 88: How does flowbite-icon insert the SVG on the client?

On the client, the component creates a `template` element, sets its `innerHTML` to the SVG after running the ng-icons pre-processor, and then moves the SVG into the host. It also rewrites the IDs in the SVG so two icons on one page do not clash. The `NgIconPreProcessorToken` and `NgIconPostProcessorToken` tokens let you hook into the process.

## 89: How do you set a default for every flowbite-icon in the app?

Provide a config with `provideFlowbiteIconConfig`. The config type has `baseTheme`, a `color` that defaults to `default`, and a `customTheme` that defaults to an empty object. The provider merges your object over these defaults. Use the provider when every icon should share a style, and use the `color` input for one icon.

```ts
import { ApplicationConfig } from "@angular/core";
import { provideFlowbiteIconConfig } from "flowbite-angular/icon";

export const appConfig: ApplicationConfig = {
  providers: [provideFlowbiteIconConfig({ customTheme: {} })],
};
```

## 90: Does the modal return focus to the trigger when it closes?

The modal's open and close logic comes from the ng-primitives dialog primitive, so focus handling is part of that primitive. Check the return-focus behavior in the browser with the keyboard, and confirm it against the ng-primitives dialog docs.

## 91: How do you avoid layout shift when the sidebar opens?

Reserve the sidebar space in your layout, for example with a grid column that changes width, instead of letting the sidebar push the content. Changing `display` on the content causes a reflow each time. Test the open and close transitions on a slow device, because a layout shift is easy to miss on a fast laptop.

## 92: Does the tooltip open for keyboard users?

The trigger is `NgpTooltipTrigger` from ng-primitives, and the package uses it in its clipboard tooltip. The trigger exposes show and hide delay inputs, so the timing can be tuned. Keyboard focus behavior comes from ng-primitives, so make sure the trigger element can receive focus (a native button does), and test with the Tab key in your app.

## 93: How do you style a custom component so it follows the dark theme?

Add the `dark:` variant to the classes you write, and use the same light and dark color pattern that the flowbite-angular themes use. The theme toggle sets the `dark` class on `html` by default, so Tailwind's dark variant matches it when the variant is set to the class strategy.

```html
<section
  class="rounded-lg bg-white p-4 text-gray-900 dark:bg-gray-800 dark:text-white"
>
  <h2 class="text-lg font-semibold">Usage</h2>
</section>
```

## 94: How do you read the saved theme in code outside the Flowbite components?

Read the same localStorage key the `Theme` directive writes. The default key is `fba-color-theme`, and the stored value is `light` or `dark`. Guard the read, because the browser can block storage in some privacy modes.

```ts
function savedTheme(): "light" | "dark" | null {
  try {
    const value = localStorage.getItem("fba-color-theme");
    return value === "light" || value === "dark" ? value : null;
  } catch {
    return null;
  }
}
```

## 95: How do you use flowbite icons next to another icon set?

Register each set with its own `provideIcons` call. The `name` in the template selects the icon from the registry, so the two sets can share one `flowbite-icon` component as long as their names do not clash. Use a prefix such as `brand-` on your own icons to avoid clashes.

```ts
import { provideIcons } from "@ng-icons/core";
import { moon } from "flowbite-angular/icon/outline/weather";
import { yourBrandLogo } from "./icons/brand-icons";

// in the component or app config providers:
providers: [provideIcons({ moon }), provideIcons({ yourBrandLogo })];
```

The `./icons/brand-icons` file is a placeholder for your own icon constants. Any other ng-icons set works the same way: install it separately, since flowbite-angular does not provide it.

## 96: What changes when you upgrade flowbite-angular from the 20 line to 21?

The peers move from Angular 20 to Angular 21, so upgrade Angular first, then install `flowbite-angular@21`. The peer list also moves `@angular/cdk` to the 21 range and keeps the Tailwind 4 and ng-primitives peers. The package has no changelog in the npm tarball, so read the release notes on GitHub for any breaking changes before you upgrade.

## 97: What happens if @angular/cdk is on the wrong major version?

npm reports a peer dependency conflict. Install the CDK at the same major as Angular, which is 21 for flowbite-angular 21, so the clipboard and other CDK-based parts load the same code as Angular core. Mixed majors can break at runtime, so treat the npm warning as an error.

## 98: How do you test that a modal opens and closes in a unit test?

Render the component that holds the modal, then check for the `[flowbiteModal]` element after the open action. Trigger the open action through the same button a user would press, and check that the element is gone after close. Check the open state through the DOM, because the modal's internal state is not part of the public API.

```ts
it("shows the modal after the open button is clicked", () => {
  const fixture = TestBed.createComponent(ReportsComponent);
  fixture.detectChanges();
  fixture.nativeElement.querySelector("#open").click();
  fixture.detectChanges();
  expect(fixture.nativeElement.querySelector("[flowbiteModal]")).toBeTruthy();
});
```

## 99: How does the per-component entry point help with bundle size?

Each component is a separate ES module, and the package declares `sideEffects: false`. A bundler can drop the components you do not import. Import from `flowbite-angular/button` instead of a barrel, and keep the icon groups you use in separate imports.

## 100: How do you check how much flowbite-angular adds to your bundle?

Build the app for production and run a bundle analyzer, such as the source-map explorer, on the output. Look for the `flowbite-angular` chunks and for icon groups you did not expect. If a large icon group appears, replace its imports with the one or two icons you use.

# Advanced Questions (101-150)

## 101: How is theme state shared across a component tree?

The `Theme` directive and the components use ng-primitives state tokens. The compiled code calls `createStateToken`, `createStateProvider` and `createStateInjector` from `ng-primitives/state`, then provides the state with a provider on each directive. A child component can inject the same state, so it reads the theme without a global service. This is how a toggle and a page can stay in step without shared mutable globals.

## 102: How does a component config resolve its defaults?

Each component injects its config token with `inject(Token, { optional: true }) ?? defaultConfig`. If the app provides nothing, the default object is used. If the app provides a config, the provider spreads the default object first and your object second, so your keys win and the rest stay at their defaults. This is a shallow merge in the provider, so a nested key you override replaces the whole nested object.

```ts
// the provider pattern in the compiled modal module
const provideFlowbiteModalConfig = (config) => [
  {
    provide: FlowbiteModalConfigToken,
    useValue: { ...defaultFlowbiteModalConfig, ...config },
  },
];
```

## 103: What is ng-primitives and how does flowbite-angular use it?

ng-primitives is a set of headless Angular building blocks for accessibility and interaction. flowbite-angular imports them for accordion, button, dialog, form field, input, interactions, menu, pagination, tabs, tooltip and state. The flowbite-angular components wrap these primitives and add the Tailwind classes. You need ng-primitives installed at the peer version, `^0.90.0` for flowbite-angular 21.

## 104: Why does flowbite-angular pin tailwind-merge to 2.5.5 as a peer?

The peer dependency is an exact version, `2.5.5`, not a range. The package uses `twMerge` to combine class strings, so a different major of tailwind-merge can change how conflicting utilities resolve. The package source does not explain the choice, so treat the pin as a compatibility decision made by the maintainers. In an app, install the pinned version and check the lockfile when you upgrade.

## 105: How does the flowbite-icon component render on the server?

On the server, `Icon` sets the host's `innerHTML` to the SVG string directly, then adds a `data-ng-icon-ssr` attribute to the host. The comment in the source says the DOM-based insert used on the client does not work on the server. The server output is plain markup, so the page shows the icon before any JavaScript runs.

## 106: How do you avoid hydration mismatches with flowbite-icon?

On the client, the icon checks whether the host already has `data-ng-icon-ssr`. If the server SVG equals the client SVG, the component skips the re-insert. If they differ, the component removes the server markup and inserts its own. Keep the icon name the same on the server and the client, and register the same icon set in both, so the markup matches and no re-render is needed.

## 107: Does the Theme directive work with server-side rendering?

Yes, because the directive only touches localStorage inside `afterNextRender`, which runs in the browser. The server never calls `localStorage.getItem`, so the server render does not crash. The cost is that the page first renders with the configured default theme and changes after hydration.

## 108: How do you prevent a flash of the wrong theme on SSR pages?

The `Theme` directive applies the class after render, so the first paint can show the default theme. A common fix is a small inline script in the document head that reads the saved value and sets the `dark` class before the body paints. This is a standard approach for any theme toggle, not something the package provides, so test it with your SSR setup.

```html
<script>
  (function () {
    try {
      var t = localStorage.getItem("fba-color-theme");
      if (t === "dark") document.documentElement.classList.add("dark");
    } catch (e) {}
  })();
</script>
```

## 109: How do custom classes merge with the built-in classes of a component?

The components build their class strings with `createTheme` and combine them with `twMerge`. When a custom class conflicts with a built-in class, such as two background colors, the later class wins in the merged string. Use `customTheme` or your own class attribute, and check the result in the browser, because the merge order follows tailwind-merge rules.

## 110: How do the state-based classes such as data-focus and data-hover work?

The theme objects use variant prefixes like `data-focus:` and `data-hover:` and `data-disabled:`. These match `data-*` attributes that the ng-primitives interaction directives appear to set on the element, which the compiled code imports from `ng-primitives/interactions`. Confirm the attribute names in the ng-primitives docs. Your own styles can use the same attributes, for example `data-disabled:opacity-50`, so a custom element follows the component states.

## 111: How do you add a new color variant to a component?

Add a key to the component's `color` map in a custom `baseTheme`, with a `light` and a `dark` class string. Then use that key as the `color` input. The color input is typed from the theme keys, so the TypeScript type needs to be updated too. Check the type declaration for the component, because a color key that is not in the type fails to compile.

## 112: What is the structure of a color entry in a theme?

Each color maps to a `ColorToTheme` object with a `light` string and a `dark` string. The `FlowbiteStateColors` interface groups the state colors `default`, `info`, `failure`, `success` and `warning`, and `FlowbiteColors` adds the palette colors such as `primary`, `blue` and `teal`. The `light` string applies in light mode and the `dark` string applies with the `dark:` prefix.

## 113: How do you clean up custom listeners that you add next to flowbite-angular components?

The components are standard Angular directives and components, so their listeners follow the normal destroy lifecycle. Check each component's teardown in its source before you rely on it. For your own code, register the cleanup with `DestroyRef`, for example `inject(DestroyRef).onDestroy(() => unlisten())`. Do not rely on the component staying alive, because routes and `@if` blocks destroy components often.

## 114: What is the trade-off of OnPush and signals in these components?

The `Icon` component uses `ChangeDetectionStrategy.OnPush`, and the other components take signal inputs. Updates are cheap, because a change re-renders only the affected components. The cost is that a plain mutable object passed as an input does not trigger an update, so pass a new object or use a signal.

## 115: Why does the Icon component use ViewEncapsulation.None?

The `Icon` component is declared with `ViewEncapsulation.None` and a style rule `:host ::ng-deep svg`. This lets the component size the SVG that it inserts through `innerHTML`, which is not part of the component's own template. The trade-off is that the style is global in effect, so keep the selector scoped to the icon host.

## 116: What security risk comes from the svg input and innerHTML?

The icon writes SVG strings into the DOM with `innerHTML`. An SVG can carry script through event attributes or `foreignObject`, so an untrusted string in the `svg` input is an XSS risk. Only pass SVG that your build created, and never pass user content into the `svg` input.

## 117: Is it safe to pass user-provided SVG to flowbite-icon?

No. Angular's sanitizer does not clean the string you pass to the `svg` input, because the icon writes it through its own DOM code. If you must show user SVG, sanitize it first with a library such as DOMPurify using the SVG profile, and treat the output as the only accepted input. Prefer named icons from the registry.

## 118: How do you show user text in an alert or card without an XSS risk?

Use interpolation, such as `{{ message }}`, which Angular escapes by default. Avoid `[innerHTML]` with user content, or sanitize the content first. If you must render HTML from users, use a sanitizer library before the binding, because `DomSanitizer.bypassSecurityTrustHtml` skips Angular's protection and should be used only for content you trust.

## 119: How does the clipboard component behave on an insecure origin?

The component uses the CDK clipboard service, which depends on the browser's clipboard API. The browser may block that API on pages that are not served over a secure context. Check the behavior on your HTTP staging host, and show an error message when the copy fails.

## 120: Does flowbite-angular support right-to-left layouts?

The core Flowbite README has an RTL section, but do not assume that every flowbite-angular component follows it. Set `dir="rtl"` on the document and test each component in an RTL layout before you commit to it. Look for any component that uses fixed left or right positioning, such as the sidebar, because those need logical-property classes.

## 121: How does the table component handle large datasets?

The table takes a `data` input and renders the rows you give it. The compiled code does not show row virtualization, so a table with thousands of rows renders every row. Paginate on the server or in your signal, or use the CDK virtual scroll for long lists, and measure the render time in the browser.

## 122: How do you test accessibility of a flowbite-angular page?

Run an automated checker such as axe on the rendered page, then test the keyboard path by hand. Check that every icon-only button has a name, that the dialog title is announced, and that the color pairs meet contrast rules. The ng-primitives behavior covers the ARIA roles for dialog, menu and tabs, but your text and color choices are still yours to check.

## 123: Is flowbite-angular actively maintained?

The npm registry shows 21.0.0 as the latest version, published on January 13, 2026, and 20.1.3 before it, published in December 2025. As of December 2026, that is about eleven months with no new npm release. Treat the library as slow-moving, and look at the recent commits and open issues in its GitHub repository before you adopt it.

## 124: How do the package versions map to Angular versions?

The 20.x line peers on Angular 20, and the 21.x line peers on Angular 21, based on the `@angular/core` ranges in each package. Match the major version of flowbite-angular to the major version of Angular, and keep `@angular/cdk` at the same major. This answer checked the peers of 20.1.3 and 21.0.0 only, so check older lines before you pin them.

## 125: How does flowbite-angular compare with Flowbite React?

Both come from the Flowbite project and use Tailwind classes, but they are separate packages with different peers. flowbite-angular 21 peers on Angular 21, ng-primitives and ng-icons. Flowbite React 0.12.17, the latest version on npm, peers on React 18 or 19 and Tailwind 3 or 4. The Angular package wraps headless primitives. This answer checked the peer dependencies of both packages but did not compare their component APIs, so check both component docs before you plan a migration.

## 126: When would you choose flowbite-angular over Angular Material or PrimeNG?

Choose flowbite-angular when the design is Tailwind-first and you want the Flowbite look with classes you can edit directly. Angular Material and PrimeNG bring their own theming systems, so they fit better when the team already uses those systems or needs a large set of data widgets. The choice comes down to the styling model, because both sides cover the common controls. Pick the one that matches how the team writes CSS.

## 127: Why does flowbite-angular need both ng-primitives and @angular/cdk?

ng-primitives supplies the headless behavior for most components, such as dialog, menu, tabs and tooltip. The CDK is used directly by the clipboard component, which imports from `@angular/cdk/clipboard`. Both are peer dependencies, so the app installs them at the same time, and their versions have to match the Angular major.

## 128: How would you write a themed wrapper component that takes a color input?

Create a component that accepts a color key and passes it to a flowbite-angular component. Type the input with the component's color type, so only valid keys compile. This keeps the brand choice in one place and the rest of the app uses your wrapper.

```ts
import { Component, input } from "@angular/core";
import { Button } from "flowbite-angular/button";

type ButtonColor =
  "default" | "info" | "failure" | "success" | "warning" | "primary";

@Component({
  selector: "app-action",
  imports: [Button],
  template: `<button flowbiteButton [color]="color()"><ng-content /></button>`,
})
export class ActionComponent {
  readonly color = input<ButtonColor>("primary");
}
```

## 129: How do you apply brand colors to both light and dark mode?

Provide a button or theme config where each color has a `light` class string and a `dark` class string. The light string sets the default look, and the dark string uses the `dark:` prefix so it applies when the theme is dark. Test the contrast of the text on the background in both modes, because a brand color that works on white can fail on dark gray.

## 130: How do you keep the theme across subdomains?

localStorage is scoped to one origin, so `app.example.com` and `docs.example.com` keep separate values. Use a cookie scoped to the parent domain if the theme must follow the user, and read that cookie in the inline script before paint. The `Theme` directive reads only localStorage, so a cookie needs a small custom step.

## 131: How do you make a multi-step form with validation?

flowbite-angular gives the field, label, control and helper markup, but it does not validate. Use Angular reactive forms or signal-based state for the values and the errors, then show the error in the helper element and set `aria-invalid` on the control. Keep the validation rules in your component, so the form logic is testable without the UI.

## 132: How do you convert a Flowbite HTML template that uses data attributes into Angular?

Replace each data-attribute component with its flowbite-angular directive or component. For example, a `data-modal-target` button becomes a button that sets a signal, and the modal becomes a `div[flowbiteModal]` under an `@if`. Remove the core init calls once no data attributes remain, so the two systems do not both own the same element.

## 133: How do you debug a component that looks unstyled in a production build?

Check that Tailwind scanned the file that holds the classes. The most common cause is a missing `@source "node_modules/flowbite-angular"` line in the stylesheet. Another cause is a class string built at runtime from parts, such as `'bg-' + color`, which Tailwind cannot see, so write full class names in the source.

## 134: Why is a flowbite-icon missing in a unit test but present in the app?

The icon looks up its name in the ng-icons registry, and the TestBed module does not have the app's `provideIcons` call. Add the same `provideIcons` call to the test's providers. The icon component logs a warning in this case, so check the console output in the test run.

## 135: Why does dark mode not apply after you add the theme toggle?

Check three things. The `Theme` directive must be on an element that is on the page, such as the root component as a host directive. The `type` config must match the CSS: class mode needs a dark variant that matches the `dark` class. Attribute mode needs a variant that matches the attribute value. Finally, the stylesheet must include the `@source` line so the dark classes exist in the build.

## 136: Why does the theme toggle show the wrong state after a server render?

The server renders the default theme, and the directive changes the class after hydration. The user sees a flash of the default theme, and the toggle icon can briefly show the wrong state. Fix it with an inline script that sets the class before paint, as shown in the SSR question, and keep the toggle's initial state in line with that script.

## 137: What happens when localStorage is blocked in the browser?

The `setTheme` method wraps `localStorage.setItem` in a try block and logs a warning on failure. The read path, `getLocalStorageTheme`, calls `localStorage.getItem` without a try block. A blocked read could therefore throw during the first render. If your users run in strict privacy modes, check the read path in your own testing, and consider a fallback for the first render.

## 138: How do you audit the dependency tree of flowbite-angular?

Run `npm audit` and read the peer and dependency list in the lockfile. flowbite-angular has few runtime dependencies, with tslib as its only regular dependency. The peers, such as ng-primitives, @ng-icons/core and tailwind-merge, bring their own dependency trees, so check those too. Keep the lockfile in source control, and review the diff whenever a peer version changes.

## 139: What license does flowbite-angular use?

The package's LICENSE file is MIT and copyright Themesberg. The Flowbite icon sets may carry their own terms. Check the license of any icon set you copy or redistribute before you ship it in a product.

## 140: When should you not use flowbite-angular?

Avoid it when the team needs a large, actively maintained component suite with fast releases, because the npm record shows no release between January and December 2026. Also avoid it when the project does not use Tailwind CSS, since the components depend on Tailwind classes. And avoid it for an Angular version other than 21 unless you accept the older peer range.

## 141: How do you pin flowbite-angular for a long-lived product?

Use an exact version in `package.json`, such as `21.0.0`, and commit the lockfile. Pin the peers too, including `tailwind-merge` at `2.5.5`, because the package pins it exactly. Upgrade on a schedule with a test run, and read the release notes before you change the version.

## 142: What should you check before you adopt flowbite-angular in production?

Check the Angular and Tailwind versions against the peer list, confirm the `@source` line, and verify the dark mode setup on a real page. Test keyboard use and screen reader names for dialogs, menus and icon-only buttons. Check the maintenance record of the package, and write down the fallback plan if the package stops getting releases.

## 143: How do you write tests for flowbite-angular pages in CI?

Use unit tests for the logic and a browser test for the flows that matter, such as opening a modal and changing the theme. Run the unit tests on every commit, and run the browser tests on the main branch or before a release. Keep the selectors on the directive attributes, so a class rename does not break the tests.

## 144: Why is the Theme a directive and not a service?

The Theme class is a directive that matches `[flowbiteTheme]`, so it can sit on the element that owns the theme in the template. Its state uses ng-primitives state tokens, which the component tree can inject without a global root service. Per-subtree state makes two theme scopes on one page plausible, but test that before you rely on it.

## 145: Does the theme toggle update when another browser tab changes the theme?

The compiled theme toggle module writes the value to localStorage when the theme changes, and it reads the value after the first render. It has no `storage` event listener. Other open tabs may keep their old theme until reload, so add a `storage` event listener if your app needs live sync. Test this in two tabs before you rely on it.

## 146: When is the core Flowbite JavaScript a better choice than flowbite-angular?

The core JavaScript fits a page that has no Angular, or one that has a few static widgets to add. It also fits when the design team already writes Flowbite HTML and copies it into a template. In an Angular app, the components are the better default, because their state and change detection work with the rest of the app.

## 147: How would you wrap flowbite-angular components in an internal design system?

Create a thin component library that exports your own selectors and passes the brand values to the flowbite-angular config. Keep the flowbite-angular imports inside that library, so app teams never import the raw package. This lets you change the underlying library later with a smaller change.

## 148: What does the ng-icons peer version mean for icon upgrades?

flowbite-angular declares `@ng-icons/core` at `^31.3.0`, so the app installs a version in that range. An icon upgrade in ng-icons can change how the registry and processors behave, so test the icon pages after you change that version. The icon names stay the same, because they come from the flowbite-angular icon packages.

## 149: How do you keep Tailwind from dropping the flowbite-angular classes in production?

Tailwind v4 generates only the classes it finds in the files listed by `@source`. Keep the `@source "node_modules/flowbite-angular"` line in the main stylesheet, and do not build class names by string concatenation in your own code. Check the production CSS for a class you use, such as `bg-primary-600`, to confirm it was generated.

## 150: What would you check in a code review of a flowbite-angular change?

Check that each component is imported from its own entry point, and that the directive names match the compiled selectors. Check that icons are registered and that each icon-only control has a name. Check the dark mode classes on new markup, and check that no data attribute is mixed with a flowbite-angular directive on the same element. Finally, check the Angular and peer versions in `package.json` against the peer list.
