# HeroUI (NextUI) Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target HeroUI v3, published as `@heroui/react` 3.2.9 with `@heroui/styles`, on React 19 and Tailwind CSS v4. HeroUI was previously called NextUI, so the file also covers the `@nextui-org/*` packages, the HeroUI v2 APIs and the migration path from NextUI to v2 and then to v3.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is HeroUI, and what was it called before?](#1-what-is-heroui-and-what-was-it-called-before)
- [2: Which npm packages does a current HeroUI project install?](#2-which-npm-packages-does-a-current-heroui-project-install)
- [3: What does it mean that @nextui-org/react is deprecated?](#3-what-does-it-mean-that-nextui-orgreact-is-deprecated)
- [4: What is the relationship between HeroUI, React Aria and Tailwind CSS?](#4-what-is-the-relationship-between-heroui-react-aria-and-tailwind-css)
- [5: Which React and Tailwind CSS versions does HeroUI v3 need?](#5-which-react-and-tailwind-css-versions-does-heroui-v3-need)
- [6: Does HeroUI v3 need a provider component at the root of the app?](#6-does-heroui-v3-need-a-provider-component-at-the-root-of-the-app)
- [7: Why does the stylesheet import order matter?](#7-why-does-the-stylesheet-import-order-matter)
- [8: What is the smallest working HeroUI v3 example?](#8-what-is-the-smallest-working-heroui-v3-example)
- [9: What does @heroui/styles contain?](#9-what-does-herouistyles-contain)
- [10: What does the Quick Start command npx heroui-cli@latest init do?](#10-what-does-the-quick-start-command-npx-heroui-clilatest-init-do)
- [11: What variants does the Button component have in v3?](#11-what-variants-does-the-button-component-have-in-v3)
- [12: Which sizes does the Button component accept?](#12-which-sizes-does-the-button-component-accept)
- [13: How do you build an icon-only button?](#13-how-do-you-build-an-icon-only-button)
- [14: What does the isPending prop do on a Button?](#14-what-does-the-ispending-prop-do-on-a-button)
- [15: What is a compound component in HeroUI?](#15-what-is-a-compound-component-in-heroui)
- [16: Which parts does a Card have?](#16-which-parts-does-a-card-have)
- [17: What is the structure of a Modal in v3?](#17-what-is-the-structure-of-a-modal-in-v3)
- [18: How do you build a tab set in HeroUI v3?](#18-how-do-you-build-a-tab-set-in-heroui-v3)
- [19: What are the parts of a TextField?](#19-what-are-the-parts-of-a-textfield)
- [20: Why should you use the Label component instead of a plain <label> element?](#20-why-should-you-use-the-label-component-instead-of-a-plain-label-element)
- [21: What does isRequired do on a TextField?](#21-what-does-isrequired-do-on-a-textfield)
- [22: What does the Form component do?](#22-what-does-the-form-component-do)
- [23: How do you add a custom validation rule to a TextField?](#23-how-do-you-add-a-custom-validation-rule-to-a-textfield)
- [24: How do you show a toast notification in HeroUI v3?](#24-how-do-you-show-a-toast-notification-in-heroui-v3)
- [25: What are the parts of a Dropdown menu?](#25-what-are-the-parts-of-a-dropdown-menu)
- [26: What are the parts of a Select in v3?](#26-what-are-the-parts-of-a-select-in-v3)
- [27: How is a Table built in HeroUI v3?](#27-how-is-a-table-built-in-heroui-v3)
- [28: How do you add a tooltip to a button?](#28-how-do-you-add-a-tooltip-to-a-button)
- [29: How does an Avatar show an image with a fallback?](#29-how-does-an-avatar-show-an-image-with-a-fallback)
- [30: What are the parts of a Switch?](#30-what-are-the-parts-of-a-switch)
- [31: How do you make a Checkbox in v3?](#31-how-do-you-make-a-checkbox-in-v3)
- [32: What are the parts of an Accordion?](#32-what-are-the-parts-of-an-accordion)
- [33: What is a Chip used for?](#33-what-is-a-chip-used-for)
- [34: How do you turn on dark mode in HeroUI v3?](#34-how-do-you-turn-on-dark-mode-in-heroui-v3)
- [35: Why do bg-background and text-foreground matter?](#35-why-do-bg-background-and-text-foreground-matter)
- [36: What does the Surface component do?](#36-what-does-the-surface-component-do)
- [37: What is useOverlayState and why use it?](#37-what-is-useoverlaystate-and-why-use-it)
- [38: Which icon library do the HeroUI docs use?](#38-which-icon-library-do-the-heroui-docs-use)
- [39: What does I18nProvider do in a HeroUI project?](#39-what-does-i18nprovider-do-in-a-heroui-project)
- [40: What is Badge.Anchor for?](#40-what-is-badgeanchor-for)
- [41: How do you show a loading spinner?](#41-how-do-you-show-a-loading-spinner)
- [42: What is the Skeleton component for?](#42-what-is-the-skeleton-component-for)
- [43: What are the parts of a Pagination control?](#43-what-are-the-parts-of-a-pagination-control)
- [44: What is the Kbd component for?](#44-what-is-the-kbd-component-for)
- [45: Did HeroUI v2 use a provider at the root?](#45-did-heroui-v2-use-a-provider-at-the-root)
- [46: What Tailwind setup did HeroUI v2 require?](#46-what-tailwind-setup-did-heroui-v2-require)
- [47: What is the difference between the v2 @heroui/react and the v3 @heroui/react?](#47-what-is-the-difference-between-the-v2-herouireact-and-the-v3-herouireact)
- [48: What is the Typography component for?](#48-what-is-the-typography-component-for)
- [49: What does Link.Icon do in a Card footer?](#49-what-does-linkicon-do-in-a-card-footer)
- [50: What replaces Divider in HeroUI v3?](#50-what-replaces-divider-in-heroui-v3)

### Moderate Questions (51-100)

- [51: When should you use AlertDialog instead of Modal?](#51-when-should-you-use-alertdialog-instead-of-modal)
- [52: How do Drawer and Sheet differ?](#52-how-do-drawer-and-sheet-differ)
- [53: How do you style a Next.js Link as a button without losing the link?](#53-how-do-you-style-a-nextjs-link-as-a-button-without-losing-the-link)
- [54: How do you change the look of every button in an app?](#54-how-do-you-change-the-look-of-every-button-in-an-app)
- [55: How do you set a brand color for the whole app?](#55-how-do-you-set-a-brand-color-for-the-whole-app)
- [56: What is the difference between a background token and a foreground token?](#56-what-is-the-difference-between-a-background-token-and-a-foreground-token)
- [57: How do you show a server-side error on a TextField?](#57-how-do-you-show-a-server-side-error-on-a-textfield)
- [58: How do you control a TextField's value?](#58-how-do-you-control-a-textfields-value)
- [59: How do you enable multiple row selection in a Table?](#59-how-do-you-enable-multiple-row-selection-in-a-table)
- [60: What is the difference between ToggleButtonGroup and TagGroup selection?](#60-what-is-the-difference-between-togglebuttongroup-and-taggroup-selection)
- [61: How do you let users remove tags?](#61-how-do-you-let-users-remove-tags)
- [62: When do you choose ComboBox instead of Select?](#62-when-do-you-choose-combobox-instead-of-select)
- [63: How do you set the placement of a Tooltip?](#63-how-do-you-set-the-placement-of-a-tooltip)
- [64: How do you show toasts in different positions?](#64-how-do-you-show-toasts-in-different-positions)
- [65: How do you close a toast from code?](#65-how-do-you-close-a-toast-from-code)
- [66: Which HeroUI components need "use client" in Next.js App Router?](#66-which-heroui-components-need-use-client-in-nextjs-app-router)
- [67: How do you wire next-themes into a HeroUI Next.js app?](#67-how-do-you-wire-next-themes-into-a-heroui-nextjs-app)
- [68: Why does a theme switcher need a mount check?](#68-why-does-a-theme-switcher-need-a-mount-check)
- [69: How do you set the page language and direction?](#69-how-do-you-set-the-page-language-and-direction)
- [70: How do you support a Content Security Policy nonce?](#70-how-do-you-support-a-content-security-policy-nonce)
- [71: How do you build a CheckboxGroup with controlled state?](#71-how-do-you-build-a-checkboxgroup-with-controlled-state)
- [72: How is a DatePicker composed?](#72-how-is-a-datepicker-composed)
- [73: How is a DateRangePicker different from a DatePicker?](#73-how-is-a-daterangepicker-different-from-a-datepicker)
- [74: Which parts make up the ColorPicker?](#74-which-parts-make-up-the-colorpicker)
- [75: How do you animate a HeroUI popover or modal in CSS?](#75-how-do-you-animate-a-heroui-popover-or-modal-in-css)
- [76: How do you put a form inside a Modal and submit it?](#76-how-do-you-put-a-form-inside-a-modal-and-submit-it)
- [77: Why does a Modal trap focus and render outside the page flow?](#77-why-does-a-modal-trap-focus-and-render-outside-the-page-flow)
- [78: How do you close a Modal after a successful save?](#78-how-do-you-close-a-modal-after-a-successful-save)
- [79: When do you use a Popover instead of a Dropdown or a Tooltip?](#79-when-do-you-use-a-popover-instead-of-a-dropdown-or-a-tooltip)
- [80: How do you run an action when a Dropdown item is chosen?](#80-how-do-you-run-an-action-when-a-dropdown-item-is-chosen)
- [81: How do you let several accordion panels stay open at once?](#81-how-do-you-let-several-accordion-panels-stay-open-at-once)
- [82: How do you mark the current page in a Pagination control?](#82-how-do-you-mark-the-current-page-in-a-pagination-control)
- [83: How do you build breadcrumbs for a page?](#83-how-do-you-build-breadcrumbs-for-a-page)
- [84: What is the difference between Disclosure and Accordion?](#84-what-is-the-difference-between-disclosure-and-accordion)
- [85: How do you use a ListBox outside a Select?](#85-how-do-you-use-a-listbox-outside-a-select)
- [86: How do you collect a number with bounds?](#86-how-do-you-collect-a-number-with-bounds)
- [87: How do you limit which dates a Calendar accepts?](#87-how-do-you-limit-which-dates-a-calendar-accepts)
- [88: Why does the name prop matter on a TextField?](#88-why-does-the-name-prop-matter-on-a-textfield)
- [89: What do you gain by using a Card variant instead of a custom class?](#89-what-do-you-gain-by-using-a-card-variant-instead-of-a-custom-class)
- [90: When should you use Surface instead of Card?](#90-when-should-you-use-surface-instead-of-card)
- [91: How does the Toolbar component handle keyboard focus?](#91-how-does-the-toolbar-component-handle-keyboard-focus)
- [92: When do you use a Badge or Chip instead of text?](#92-when-do-you-use-a-badge-or-chip-instead-of-text)
- [93: How do you show a loading state for a section of a page?](#93-how-do-you-show-a-loading-state-for-a-section-of-a-page)
- [94: How do you make a link open in a new tab accessibly?](#94-how-do-you-make-a-link-open-in-a-new-tab-accessibly)
- [95: How do you choose between Typography and plain Tailwind text classes?](#95-how-do-you-choose-between-typography-and-plain-tailwind-text-classes)
- [96: What does type="submit" do on a Button inside a Form?](#96-what-does-typesubmit-do-on-a-button-inside-a-form)
- [97: How do you make a text field required and still show a hint?](#97-how-do-you-make-a-text-field-required-and-still-show-a-hint)
- [98: How do you control the open state of a Drawer?](#98-how-do-you-control-the-open-state-of-a-drawer)
- [99: What is the role of the Description component?](#99-what-is-the-role-of-the-description-component)
- [100: How do you check that a HeroUI component renders the way a test expects?](#100-how-do-you-check-that-a-heroui-component-renders-the-way-a-test-expects)

### Advanced Questions (101-150)

- [101: Why did HeroUI v3 drop Framer Motion, and what changes at runtime?](#101-why-did-heroui-v3-drop-framer-motion-and-what-changes-at-runtime)
- [102: How does tree shaking work for @heroui/react?](#102-how-does-tree-shaking-work-for-herouireact)
- [103: When would you import from a component subpath, such as @heroui/react/button?](#103-when-would-you-import-from-a-component-subpath-such-as-herouireactbutton)
- [104: What does the React 19 requirement mean for an upgrade?](#104-what-does-the-react-19-requirement-mean-for-an-upgrade)
- [105: Which React Aria packages does HeroUI depend on, and why do the ranges matter?](#105-which-react-aria-packages-does-heroui-depend-on-and-why-do-the-ranges-matter)
- [106: Why does @internationalized/date appear in the peer dependencies?](#106-why-does-internationalizeddate-appear-in-the-peer-dependencies)
- [107: Why is HeroUI built with compound components instead of one component with many props?](#107-why-is-heroui-built-with-compound-components-instead-of-one-component-with-many-props)
- [108: How do Tailwind v4 import order and HeroUI styles interact?](#108-how-do-tailwind-v4-import-order-and-heroui-styles-interact)
- [109: How should you override a component's look without fighting specificity?](#109-how-should-you-override-a-components-look-without-fighting-specificity)
- [110: What does @heroui/styles give a non-React project, and what does it leave out?](#110-what-does-herouistyles-give-a-non-react-project-and-what-does-it-leave-out)
- [111: When should you use the prebuilt CSS instead of the Tailwind import?](#111-when-should-you-use-the-prebuilt-css-instead-of-the-tailwind-import)
- [112: How are the theme tokens organized, and why does it matter?](#112-how-are-the-theme-tokens-organized-and-why-does-it-matter)
- [113: What should a custom theme override?](#113-what-should-a-custom-theme-override)
- [114: Which HeroUI components must run on the client in a React Server Components app?](#114-which-heroui-components-must-run-on-the-client-in-a-react-server-components-app)
- [115: What causes hydration mismatches with HeroUI in Next.js, and how do you avoid them?](#115-what-causes-hydration-mismatches-with-heroui-in-nextjs-and-how-do-you-avoid-them)
- [116: Which props must you supply for accessibility in HeroUI?](#116-which-props-must-you-supply-for-accessibility-in-heroui)
- [117: How do keyboard and focus behave in overlays and menus?](#117-how-do-keyboard-and-focus-behave-in-overlays-and-menus)
- [118: How should you handle reduced motion with HeroUI animations?](#118-how-should-you-handle-reduced-motion-with-heroui-animations)
- [119: Why must form validation still run on the server?](#119-why-must-form-validation-still-run-on-the-server)
- [120: How do you handle a strict Content Security Policy with HeroUI?](#120-how-do-you-handle-a-strict-content-security-policy-with-heroui)
- [121: How do you plan a NextUI to HeroUI v3 migration in a large app?](#121-how-do-you-plan-a-nextui-to-heroui-v3-migration-in-a-large-app)
- [122: What does @heroui/codemod do, and what must you still do by hand?](#122-what-does-herouicodemod-do-and-what-must-you-still-do-by-hand)
- [123: How do you map v2 variants such as solid, bordered and flat to v3?](#123-how-do-you-map-v2-variants-such-as-solid-bordered-and-flat-to-v3)
- [124: How do you replace the components that v3 removed?](#124-how-do-you-replace-the-components-that-v3-removed)
- [125: What replaces the v2 hooks such as useSwitch, useInput and useCheckbox?](#125-what-replaces-the-v2-hooks-such-as-useswitch-useinput-and-usecheckbox)
- [126: What does the Autocomplete to Combobox rename change in your code?](#126-what-does-the-autocomplete-to-combobox-rename-change-in-your-code)
- [127: How do you migrate NumberInput to NumberField?](#127-how-do-you-migrate-numberinput-to-numberfield)
- [128: How do you migrate Divider and useDisclosure?](#128-how-do-you-migrate-divider-and-usedisclosure)
- [129: How do you migrate v2 Tailwind color and radius classes?](#129-how-do-you-migrate-v2-tailwind-color-and-radius-classes)
- [130: What is the transition-background class migration?](#130-what-is-the-transition-background-class-migration)
- [131: How do the App Router layouts change during a v2 to v3 migration?](#131-how-do-the-app-router-layouts-change-during-a-v2-to-v3-migration)
- [132: When is it reasonable to stay on HeroUI v2?](#132-when-is-it-reasonable-to-stay-on-heroui-v2)
- [133: What are the trade-offs of an npm component library like HeroUI compared with copying component source into the repo?](#133-what-are-the-trade-offs-of-an-npm-component-library-like-heroui-compared-with-copying-component-source-into-the-repo)
- [134: How do you keep a large Table fast?](#134-how-do-you-keep-a-large-table-fast)
- [135: What is a common mistake with dates in HeroUI date components?](#135-what-is-a-common-mistake-with-dates-in-heroui-date-components)
- [136: How do you support right-to-left layouts?](#136-how-do-you-support-right-to-left-layouts)
- [137: Can you nest overlays, such as a Modal opened from a Drawer?](#137-can-you-nest-overlays-such-as-a-modal-opened-from-a-drawer)
- [138: How do you keep a controlled Select or Dropdown in sync with app state?](#138-how-do-you-keep-a-controlled-select-or-dropdown-in-sync-with-app-state)
- [139: How would you design a component library on top of HeroUI for a company?](#139-how-would-you-design-a-component-library-on-top-of-heroui-for-a-company)
- [140: How do you check which HeroUI version the project actually uses?](#140-how-do-you-check-which-heroui-version-the-project-actually-uses)
- [141: How do you give an AI coding agent correct HeroUI v3 context?](#141-how-do-you-give-an-ai-coding-agent-correct-heroui-v3-context)
- [142: Why does the package ship docs inside it?](#142-why-does-the-package-ship-docs-inside-it)
- [143: What causes "Element type is invalid" errors after a migration?](#143-what-causes-element-type-is-invalid-errors-after-a-migration)
- [144: Why might Tailwind classes from HeroUI examples not appear in your build?](#144-why-might-tailwind-classes-from-heroui-examples-not-appear-in-your-build)
- [145: What is a safe way to show an async form submit with HeroUI?](#145-what-is-a-safe-way-to-show-an-async-form-submit-with-heroui)
- [146: How do you audit HeroUI pages for accessibility?](#146-how-do-you-audit-heroui-pages-for-accessibility)
- [147: Why does HeroUI expose the variant functions from @heroui/styles?](#147-why-does-heroui-expose-the-variant-functions-from-herouistyles)
- [148: Why does HeroUI use semantic variants instead of color names?](#148-why-does-heroui-use-semantic-variants-instead-of-color-names)
- [149: How do you debug a HeroUI style that does not apply?](#149-how-do-you-debug-a-heroui-style-that-does-not-apply)
- [150: How would you plan a move from NextUI v2 to HeroUI v3 for a team with a deadline?](#150-how-would-you-plan-a-move-from-nextui-v2-to-heroui-v3-for-a-team-with-a-deadline)

---

# Easy Questions (1-50)

## 1: What is HeroUI, and what was it called before?

HeroUI is an open source React component library that combines React Aria accessibility with Tailwind CSS styling. It was previously called NextUI. The project was renamed, and the npm packages moved from the `@nextui-org` scope to `@heroui`. The current major version is v3, which is a rewrite with a different component API from v2.

## 2: Which npm packages does a current HeroUI project install?

A v3 project installs two packages: `@heroui/react` for the components and `@heroui/styles` for the design system CSS. Tailwind CSS v4 is also required. Older projects may still list `@heroui/theme` or `@nextui-org/react`, which belong to v2 and NextUI.

```bash
npm i @heroui/styles @heroui/react
```

## 3: What does it mean that @nextui-org/react is deprecated?

The npm package `@nextui-org/react` is marked deprecated with the message to use `@heroui/react` instead. Its last release is 2.6.11, so it receives no new features or fixes. A project that still depends on it should move to `@heroui/react`, either with the `@heroui/codemod` tool or by hand.

## 4: What is the relationship between HeroUI, React Aria and Tailwind CSS?

HeroUI builds its behavior on React Aria, which is maintained by Adobe. React Aria supplies keyboard handling, focus management and ARIA attributes. HeroUI supplies the visual layer on top of that, using Tailwind CSS v4 utilities and its own CSS classes. The components are therefore accessible by default, and you still need to style them.

## 5: Which React and Tailwind CSS versions does HeroUI v3 need?

HeroUI v3 requires React 19 or newer and Tailwind CSS v4 or newer. The package peer dependencies are `react` and `react-dom` at `>=19.0.0` and `tailwindcss` at `>=4.0.0`, together with `react-aria`, `react-aria-components` and `@internationalized/date`. A React 18 project cannot use v3 without upgrading React first.

## 6: Does HeroUI v3 need a provider component at the root of the app?

No. HeroUI v3 does not require a provider. Components work after you install the package and import the stylesheet. The v2 `HeroUIProvider` and the NextUI `NextUIProvider` are gone in v3, so you remove them when you migrate.

## 7: Why does the stylesheet import order matter?

The CSS must import Tailwind first and HeroUI second. Tailwind's layers have to exist before `@heroui/styles` adds its classes, and the import order decides how the layers cascade.

```css
/* app/globals.css */
@import "tailwindcss";
@import "@heroui/styles";
```

## 8: What is the smallest working HeroUI v3 example?

The example imports `Button` from `@heroui/react` and renders it inside a page. No provider or config file is needed. The `variant` prop is optional.

```tsx
import { Button } from "@heroui/react";

export default function HomePage() {
  return (
    <main className="flex min-h-screen items-center justify-center">
      <Button variant="tertiary">Hello HeroUI</Button>
    </main>
  );
}
```

## 9: What does @heroui/styles contain?

`@heroui/styles` holds the design system. It ships the BEM classes for each component, the theme tokens as CSS variables and framework-agnostic variant functions such as `buttonVariants`. It has no React dependency, so Vue, Svelte or plain HTML projects can use it for the visual design. Keyboard and ARIA behavior still comes from React Aria in `@heroui/react`.

## 10: What does the Quick Start command npx heroui-cli@latest init do?

The `heroui-cli` tool creates a new project from a template. The `-t` flag selects the template, such as `app` for Next.js App Router, `pages` for Next.js Pages Router, `vite` or `react-router`. You can pass a project name and package manager as well to skip the prompts. It creates a project that already has the styles import and a sample component.

```bash
npx heroui-cli@latest init my-app -t app -p pnpm
```

## 11: What variants does the Button component have in v3?

The v3 Button variants are `primary`, `secondary`, `tertiary`, `outline`, `ghost`, `danger` and `danger-soft`. The variants are semantic, so they describe the level of emphasis rather than a visual style. The default, when you pass no `variant`, is the primary style.

```tsx
import { Button } from "@heroui/react";

export function Variants() {
  return (
    <div className="flex flex-wrap gap-3">
      <Button>Primary</Button>
      <Button variant="secondary">Secondary</Button>
      <Button variant="tertiary">Tertiary</Button>
      <Button variant="outline">Outline</Button>
      <Button variant="ghost">Ghost</Button>
      <Button variant="danger">Danger</Button>
      <Button variant="danger-soft">Danger Soft</Button>
    </div>
  );
}
```

## 12: Which sizes does the Button component accept?

The Button accepts `size="sm"`, `size="md"` and `size="lg"`. The docs show `md` as the medium size, and you can set the spacing around the button with Tailwind classes on the parent element or on `className`.

```tsx
import { Button } from "@heroui/react";

export function Sizes() {
  return (
    <div className="flex items-center gap-3">
      <Button size="sm">Small</Button>
      <Button size="md">Medium</Button>
      <Button size="lg">Large</Button>
    </div>
  );
}
```

## 13: How do you build an icon-only button?

Set the `isIconOnly` prop, put the icon inside the button and give it an `aria-label`. The label is what a screen reader announces, because the button has no visible text.

```tsx
import { Gear } from "@gravity-ui/icons";
import { Button } from "@heroui/react";

export function SettingsButton() {
  return (
    <Button isIconOnly aria-label="Settings" variant="secondary">
      <Gear />
    </Button>
  );
}
```

## 14: What does the isPending prop do on a Button?

`isPending` puts the button into a loading state. You can pass a render function as the children and read the `isPending` value to swap the label or show a `Spinner`. The example pattern is useful for form submits and uploads.

```tsx
"use client";

import { Button, Spinner } from "@heroui/react";

export function SaveButton() {
  return (
    <Button isPending>
      {({ isPending }) => (
        <>
          {isPending ? <Spinner color="current" size="sm" /> : null}
          Saving...
        </>
      )}
    </Button>
  );
}
```

## 15: What is a compound component in HeroUI?

A compound component is one visual component built from several named parts that you compose in JSX. HeroUI v2 used flat props such as `header` or `footer` on one component. In v3, you write `<Card><Card.Header>...</Card.Header></Card>` and the parts share state through context. This pattern makes markup easier to change without losing accessibility.

## 16: Which parts does a Card have?

A Card has `Card.Header`, `Card.Title`, `Card.Description`, `Card.Content` and `Card.Footer`. You can leave out any part you do not need. The root `Card` accepts a `variant` prop with the values `transparent`, `default`, `secondary` and `tertiary`.

```tsx
import { Button, Card } from "@heroui/react";

export function ProfileCard() {
  return (
    <Card className="w-[320px]">
      <Card.Header>
        <Card.Title>Jane Doe</Card.Title>
        <Card.Description>Product designer</Card.Description>
      </Card.Header>
      <Card.Content>
        <p>Based in Tbilisi. Works on design systems.</p>
      </Card.Content>
      <Card.Footer>
        <Button size="sm" variant="secondary">
          Message
        </Button>
      </Card.Footer>
    </Card>
  );
}
```

## 17: What is the structure of a Modal in v3?

A v3 Modal is a root with the trigger as its first child, then `Modal.Backdrop`, `Modal.Container` and `Modal.Dialog`. The dialog holds `Modal.Header`, `Modal.Heading`, `Modal.Body` and `Modal.Footer`. A `Modal.CloseTrigger` adds a close button. The Modal is interactive, so it needs `"use client"` in Next.js.

```tsx
"use client";

import { Button, Modal } from "@heroui/react";

export function DeleteModal() {
  return (
    <Modal>
      <Button variant="danger">Delete</Button>
      <Modal.Backdrop>
        <Modal.Container>
          <Modal.Dialog>
            <Modal.CloseTrigger />
            <Modal.Header>
              <Modal.Heading>Delete this file?</Modal.Heading>
            </Modal.Header>
            <Modal.Body>
              <p>This action cannot be undone.</p>
            </Modal.Body>
            <Modal.Footer>
              <Button slot="close" variant="secondary">
                Cancel
              </Button>
            </Modal.Footer>
          </Modal.Dialog>
        </Modal.Container>
      </Modal.Backdrop>
    </Modal>
  );
}
```

## 18: How do you build a tab set in HeroUI v3?

You use `Tabs` with `Tabs.ListContainer`, `Tabs.List`, one `Tabs.Tab` per section and a `Tabs.Panel` with a matching `id`. Each tab includes a `Tabs.Indicator`, which draws the selected-state bar. The `List` needs an `aria-label` so screen readers can name the group.

```tsx
import { Tabs } from "@heroui/react";

export function AccountTabs() {
  return (
    <Tabs className="w-full max-w-md">
      <Tabs.ListContainer>
        <Tabs.List aria-label="Account sections">
          <Tabs.Tab id="profile">
            Profile
            <Tabs.Indicator />
          </Tabs.Tab>
          <Tabs.Tab id="security">
            Security
            <Tabs.Indicator />
          </Tabs.Tab>
        </Tabs.List>
      </Tabs.ListContainer>
      <Tabs.Panel className="pt-4" id="profile">
        Profile settings
      </Tabs.Panel>
      <Tabs.Panel className="pt-4" id="security">
        Security settings
      </Tabs.Panel>
    </Tabs>
  );
}
```

## 19: What are the parts of a TextField?

A `TextField` wraps a `Label`, an `Input` or `TextArea`, an optional `Description` and a `FieldError`. The shared parts connect to the field automatically, so the label is associated with the input and the error is announced. You use `TextField` as the wrapper even for a single input.

```tsx
import {
  Description,
  FieldError,
  Input,
  Label,
  TextField,
} from "@heroui/react";

export function EmailField() {
  return (
    <TextField isRequired className="w-full max-w-64" name="email" type="email">
      <Label>Email</Label>
      <Input placeholder="you@example.com" />
      <Description>We send receipts to this address.</Description>
      <FieldError />
    </TextField>
  );
}
```

## 20: Why should you use the Label component instead of a plain <label> element?

The `Label` sits inside the `TextField`, and React Aria connects it to the input, so the input gets an accessible name without you wiring the ids by hand. It also keeps the label styling consistent with the rest of the field. A plain `<label>` outside the `TextField` loses that connection unless you add the ids yourself.

## 21: What does isRequired do on a TextField?

`isRequired` marks the field as required for assistive technology and for form validation. When a required field is empty on submit, the field reports the error through `FieldError`.

## 22: What does the Form component do?

`Form` is a wrapper around a native `<form>` that groups the fields and their validation state. You handle submission with `onSubmit`, and the fields inside it show their errors through `FieldError`. The docs' submit handler calls `e.preventDefault()` and reads the values with `FormData`.

## 23: How do you add a custom validation rule to a TextField?

Pass a `validate` function to the `TextField`. The function receives the current value and returns an error message string, or `null` when the value is valid. The message appears in the `FieldError` element.

```tsx
"use client";

import {
  Button,
  FieldError,
  Form,
  Input,
  Label,
  TextField,
} from "@heroui/react";

export function SignupForm() {
  return (
    <Form className="flex w-80 flex-col gap-4">
      <TextField
        isRequired
        name="password"
        type="password"
        validate={(value) =>
          value.length < 8 ? "Use at least 8 characters" : null
        }
      >
        <Label>Password</Label>
        <Input />
        <FieldError />
      </TextField>
      <Button type="submit">Create account</Button>
    </Form>
  );
}
```

## 24: How do you show a toast notification in HeroUI v3?

Call the `toast()` function from `@heroui/react` with a message and optional settings. The function returns an id, which you can pass to `toast.close(id)` to dismiss the toast early. The toast needs a `Toast.Provider` in the tree to render the notification area.

```tsx
"use client";

import { Button, Toast, toast } from "@heroui/react";

export function SaveNotice() {
  return (
    <>
      <Toast.Provider placement="bottom" />
      <Button
        onPress={() =>
          toast("Changes saved", { description: "Your profile is up to date." })
        }
      >
        Save
      </Button>
    </>
  );
}
```

## 25: What are the parts of a Dropdown menu?

A `Dropdown` has a trigger, usually a `Button`, then a `Dropdown.Popover` that wraps a `Dropdown.Menu`. Each action is a `Dropdown.Item` with a unique `id` and a `textValue`. The `onAction` handler on the menu receives the `id` of the chosen item. An item can use `variant="danger"` to show a destructive action.

```tsx
"use client";

import { Button, Dropdown, Label } from "@heroui/react";

export function FileMenu() {
  return (
    <Dropdown>
      <Button aria-label="File actions" variant="secondary">
        Actions
      </Button>
      <Dropdown.Popover>
        <Dropdown.Menu onAction={(key) => console.log(key)}>
          <Dropdown.Item id="rename" textValue="Rename">
            <Label>Rename</Label>
          </Dropdown.Item>
          <Dropdown.Item id="delete" textValue="Delete" variant="danger">
            <Label>Delete</Label>
          </Dropdown.Item>
        </Dropdown.Menu>
      </Dropdown.Popover>
    </Dropdown>
  );
}
```

## 26: What are the parts of a Select in v3?

A `Select` holds a `Label`, a `Select.Trigger` with `Select.Value` and `Select.Indicator`, and a `Select.Popover` that contains a `ListBox`. Each option is a `ListBox.Item` with an `id` and a `textValue`. The `textValue` is what the list uses for typeahead and screen readers.

```tsx
import { Label, ListBox, Select } from "@heroui/react";

export function StatePicker() {
  return (
    <Select className="w-[256px]" placeholder="Select one">
      <Label>State</Label>
      <Select.Trigger>
        <Select.Value />
        <Select.Indicator />
      </Select.Trigger>
      <Select.Popover>
        <ListBox>
          <ListBox.Item id="ca" textValue="California">
            California
            <ListBox.ItemIndicator />
          </ListBox.Item>
          <ListBox.Item id="tx" textValue="Texas">
            Texas
            <ListBox.ItemIndicator />
          </ListBox.Item>
        </ListBox>
      </Select.Popover>
    </Select>
  );
}
```

## 27: How is a Table built in HeroUI v3?

A `Table` wraps a `Table.ScrollContainer`, which wraps a `Table.Content` with an `aria-label`. Inside the content you place a `Table.Header` with `Table.Column` items and a `Table.Body` with `Table.Row` and `Table.Cell` items. The `isRowHeader` prop on a column marks the column that names each row for screen readers.

```tsx
import { Table } from "@heroui/react";

export function TeamTable() {
  return (
    <Table>
      <Table.ScrollContainer>
        <Table.Content aria-label="Team members" className="min-w-[600px]">
          <Table.Header>
            <Table.Column isRowHeader>Name</Table.Column>
            <Table.Column>Role</Table.Column>
          </Table.Header>
          <Table.Body>
            <Table.Row>
              <Table.Cell>Kate Moore</Table.Cell>
              <Table.Cell>CEO</Table.Cell>
            </Table.Row>
          </Table.Body>
        </Table.Content>
      </Table.ScrollContainer>
    </Table>
  );
}
```

## 28: How do you add a tooltip to a button?

Wrap the trigger element and a `Tooltip.Content` inside a `Tooltip`. The `delay` prop sets the hover delay in milliseconds, and the docs use `delay={0}` in their examples. Tooltips are good for icon buttons, because the tooltip text names the action when the icon alone is unclear.

```tsx
import { CircleInfo } from "@gravity-ui/icons";
import { Button, Tooltip } from "@heroui/react";

export function InfoHint() {
  return (
    <Tooltip delay={0}>
      <Button isIconOnly aria-label="More information" variant="tertiary">
        <CircleInfo />
      </Button>
      <Tooltip.Content>
        <p>More information</p>
      </Tooltip.Content>
    </Tooltip>
  );
}
```

## 29: How does an Avatar show an image with a fallback?

An `Avatar` contains an `Avatar.Image` and an `Avatar.Fallback`. The browser shows the image when it loads, and the fallback shows the initials or a placeholder when the image fails. Always give the image an `alt` text.

```tsx
import { Avatar } from "@heroui/react";

export function UserAvatar({
  src,
  initials,
}: {
  src: string;
  initials: string;
}) {
  return (
    <Avatar>
      <Avatar.Image alt="Profile photo" src={src} />
      <Avatar.Fallback>{initials}</Avatar.Fallback>
    </Avatar>
  );
}
```

## 30: What are the parts of a Switch?

A `Switch` contains a `Switch.Content` with a `Switch.Control` that holds a `Switch.Thumb`. The label text goes inside `Switch.Content`, next to the control. The switch is a toggle for an on or off state, and the label should describe what turning it on does.

```tsx
import { Switch } from "@heroui/react";

export function NotificationSwitch() {
  return (
    <Switch>
      <Switch.Content>
        <Switch.Control>
          <Switch.Thumb />
        </Switch.Control>
        Enable notifications
      </Switch.Content>
    </Switch>
  );
}
```

## 31: How do you make a Checkbox in v3?

A `Checkbox` holds a `Checkbox.Content` that contains a `Checkbox.Control` with a `Checkbox.Indicator` and the label text. The indicator draws the check mark when the box is selected. Give the checkbox a `name` when it takes part in a native form submit.

```tsx
import { Checkbox } from "@heroui/react";

export function TermsCheckbox() {
  return (
    <Checkbox name="terms">
      <Checkbox.Content>
        <Checkbox.Control>
          <Checkbox.Indicator />
        </Checkbox.Control>
        Accept terms and conditions
      </Checkbox.Content>
    </Checkbox>
  );
}
```

## 32: What are the parts of an Accordion?

An `Accordion` holds one or more `Accordion.Item` elements. Each item has an `Accordion.Heading` with an `Accordion.Trigger` and an `Accordion.Indicator`, plus an `Accordion.Panel` that holds an `Accordion.Body`. The trigger toggles the panel, and the indicator usually shows an arrow.

```tsx
import { Accordion } from "@heroui/react";

export function FaqAccordion() {
  return (
    <Accordion>
      <Accordion.Item id="shipping">
        <Accordion.Heading>
          <Accordion.Trigger>
            Shipping time
            <Accordion.Indicator />
          </Accordion.Trigger>
        </Accordion.Heading>
        <Accordion.Panel>
          <Accordion.Body>Orders ship within two business days.</Accordion.Body>
        </Accordion.Panel>
      </Accordion.Item>
    </Accordion>
  );
}
```

## 33: What is a Chip used for?

A `Chip` is a small informational badge for a label, a status or a category, such as "Active" or "Beta". The docs call `Chip` a display element. For a focusable list of tags with selection and removal, use `TagGroup`, which the docs describe as a collection for keyboard navigation and removal.

```tsx
import { Chip } from "@heroui/react";

export function StatusChip() {
  return <Chip>Active</Chip>;
}
```

## 34: How do you turn on dark mode in HeroUI v3?

HeroUI dark mode is driven by CSS. Add the `dark` class or `data-theme="dark"` to the `<html>` element and the components switch to the dark theme. You do not need a provider or a JavaScript theme object for this. Keep the `bg-background` and `text-foreground` classes on the app shell so the page background follows the theme.

```html
<html class="dark" data-theme="dark">
  <body class="bg-background text-foreground">
    <!-- app -->
  </body>
</html>
```

## 35: Why do bg-background and text-foreground matter?

These two tokens are the page canvas and its default text color. HeroUI's theme variables change with the light or dark mode, so the tokens follow the theme automatically. If you hard-code a color like `bg-white`, the page stays white in dark mode.

## 36: What does the Surface component do?

`Surface` is a container that sets a surface-level background and gives its children the matching foreground color. Use it to group form fields or panels on a page. Inputs inside a surface can use `variant="secondary"` for the lower-emphasis style.

```tsx
import { Input, Label, Surface, TextField } from "@heroui/react";

export function SignupPanel() {
  return (
    <Surface className="flex w-full min-w-[340px] flex-col gap-4 rounded-3xl p-6">
      <TextField name="name" variant="secondary">
        <Label>Your name</Label>
        <Input className="w-full" placeholder="John" />
      </TextField>
    </Surface>
  );
}
```

## 37: What is useOverlayState and why use it?

`useOverlayState` is a hook that holds the open state of an overlay, such as a `Modal`, `AlertDialog` or `Drawer`. It returns `isOpen`, `open`, `close`, `toggle` and `setOpen`. It replaces the v2 `useDisclosure` hook, and you pass the state to the overlay's `isOpen` and `onOpenChange` props.

```tsx
"use client";

import { Button, Modal, useOverlayState } from "@heroui/react";

export function ControlledModal() {
  const state = useOverlayState();

  return (
    <>
      <Button onPress={state.open}>Open</Button>
      <Modal.Backdrop isOpen={state.isOpen} onOpenChange={state.setOpen}>
        <Modal.Container>
          <Modal.Dialog>
            <Modal.CloseTrigger />
            <Modal.Body>Controlled by useOverlayState.</Modal.Body>
          </Modal.Dialog>
        </Modal.Container>
      </Modal.Backdrop>
    </>
  );
}
```

## 38: Which icon library do the HeroUI docs use?

The docs import icons from `@gravity-ui/icons`, for example `Gear`, `Plus` and `TrashBin`. Icons are regular React components, so you can pass a `className` such as `size-5` to them. You can also use another icon library such as `@iconify/react`, which the docs show for social sign-in buttons.

## 39: What does I18nProvider do in a HeroUI project?

`I18nProvider` comes from `@heroui/react` and sets the locale that React Aria uses for dates, numbers and some messages. Add it only when the app needs a locale that differs from the one the page already has, because the docs do not require it for basic use. In Next.js, the docs render it in a client component and pass the `lang` value from the root layout.

```tsx
"use client";

import { I18nProvider } from "@heroui/react";

export function LocaleProvider({
  lang,
  children,
}: {
  lang: string;
  children: React.ReactNode;
}) {
  return <I18nProvider locale={lang}>{children}</I18nProvider>;
}
```

## 40: What is Badge.Anchor for?

A `Badge` is a small indicator, such as a notification count, that sits on top of another element. You wrap the marked element and the `Badge` in `Badge.Anchor`, which positions the badge relative to that element. The docs show a count over an `Avatar` this way.

```tsx
import { Avatar, Badge } from "@heroui/react";

export function InboxAvatar() {
  return (
    <Badge.Anchor>
      <Avatar>
        <Avatar.Fallback>JD</Avatar.Fallback>
      </Avatar>
      <Badge color="danger" size="sm">
        5
      </Badge>
    </Badge.Anchor>
  );
}
```

## 41: How do you show a loading spinner?

Import `Spinner` from `@heroui/react` and set the `size` and `color` props. The docs use `color="current"` inside a button, so the spinner takes the button's text color. A spinner communicates an in-progress state, and it should appear next to the content it refers to.

```tsx
import { Spinner } from "@heroui/react";

export function LoadingLine() {
  return (
    <div className="flex items-center gap-2 text-sm">
      <Spinner color="current" size="sm" />
      Loading results
    </div>
  );
}
```

## 42: What is the Skeleton component for?

`Skeleton` is a placeholder that shows the shape of content while the real data loads. It keeps the layout stable, so the page does not jump when the content arrives. Use it for cards, lists and avatars that load from the network.

```tsx
import { Skeleton } from "@heroui/react";

export function CardSkeleton() {
  return (
    <div className="flex w-[320px] flex-col gap-3">
      <Skeleton className="h-40 w-full rounded-xl" />
      <Skeleton className="h-4 w-2/3 rounded" />
    </div>
  );
}
```

## 43: What are the parts of a Pagination control?

A `Pagination` holds a `Pagination.Content` with `Pagination.Previous`, `Pagination.Item`s, a `Pagination.Link` for each page, and `Pagination.Next`. The docs include ellipsis items for long page lists. The component is composable, so you lay out only the parts your screen needs.

```tsx
import { Pagination } from "@heroui/react";

export function ResultsPages() {
  return (
    <Pagination className="justify-center">
      <Pagination.Content>
        <Pagination.Item>
          <Pagination.Previous>
            <Pagination.PreviousIcon />
            Previous
          </Pagination.Previous>
        </Pagination.Item>
        <Pagination.Item>
          <Pagination.Next>
            Next
            <Pagination.NextIcon />
          </Pagination.Next>
        </Pagination.Item>
      </Pagination.Content>
    </Pagination>
  );
}
```

## 44: What is the Kbd component for?

`Kbd` displays a keyboard key or shortcut, such as `⌘ K`. It is visual only, so it does not bind any shortcut. You can place it inside a `Dropdown.Item` as the keyboard slot, as shown in the Dropdown anatomy.

```tsx
import { Kbd } from "@heroui/react";

export function SearchHint() {
  return (
    <p className="text-sm">
      Press <Kbd>⌘</Kbd> <Kbd>K</Kbd> to search
    </p>
  );
}
```

## 45: Did HeroUI v2 use a provider at the root?

Yes. In v2 the app wrapped its tree in `HeroUIProvider` from `@heroui/react`. The NextUI packages used `NextUIProvider` from `@nextui-org/react`. In v3 that provider is removed, and the components work after the styles import.

## 46: What Tailwind setup did HeroUI v2 require?

HeroUI v2 added a Tailwind plugin named `heroui()` to `tailwind.config.js`, which generated the theme colors and component classes. In v3 that plugin is removed. You delete the config file if it only served HeroUI, and you import `tailwindcss` and `@heroui/styles` in the CSS file instead.

## 47: What is the difference between the v2 @heroui/react and the v3 @heroui/react?

Both packages share a name, but the v2 release depended on `framer-motion` and `@heroui/theme`, and it used visual variants such as `solid`, `bordered` and `flat`. The v3 package is a rewrite with CSS-driven animation, compound components and semantic variants like `primary` and `secondary`. The last v2 release on npm is 2.8.10 and the latest v3 release is 3.2.9, so the same package name covers two different APIs.

## 48: What is the Typography component for?

`Typography` is a semantic text primitive for headings, body copy and inline code. It is built on React Aria's `Text` component and gives the text a consistent style. Use it when you want the design system's type scale without writing the Tailwind classes by hand.

```tsx
import { Typography } from "@heroui/react";

export function ArticleHead() {
  return (
    <Typography>
      <h1>Release notes</h1>
      <p>What changed in this version.</p>
    </Typography>
  );
}
```

## 49: What does Link.Icon do in a Card footer?

`Link` is a styled anchor with built-in icon support. `Link.Icon` renders an icon next to the link text, usually an external-link arrow. The docs pair it with `aria-label` and `target="_blank"` when the link opens a new tab, so screen readers announce the new window.

## 50: What replaces Divider in HeroUI v3?

The v3 migration guide renames `Divider` to `Separator`. The `Separator` divides content sections visually. When you migrate, rename the import and the element, and check that any v2 props you passed still exist on `Separator`.

```tsx
import { Separator } from "@heroui/react";

export function Divided() {
  return (
    <div className="flex flex-col gap-4">
      <p>Section one</p>
      <Separator />
      <p>Section two</p>
    </div>
  );
}
```

# Moderate Questions (51-100)

## 51: When should you use AlertDialog instead of Modal?

Use `AlertDialog` for a critical confirmation that needs an explicit answer, such as deleting an account. The docs describe it as a modal dialog for critical confirmations that require user attention and an explicit action. A general `Modal` holds free-form content, such as a form or a details view. Choosing the right one tells assistive technology what kind of interruption the user is facing.

```tsx
"use client";

import { AlertDialog, Button } from "@heroui/react";

export function DeleteConfirm() {
  return (
    <AlertDialog>
      <Button variant="danger">Delete project</Button>
      <AlertDialog.Backdrop>
        <AlertDialog.Container>
          <AlertDialog.Dialog>
            <AlertDialog.Header>
              <AlertDialog.Heading>Delete this project?</AlertDialog.Heading>
            </AlertDialog.Header>
            <AlertDialog.Footer>
              <Button slot="close" variant="secondary">
                Cancel
              </Button>
              <Button slot="close" variant="danger">
                Delete
              </Button>
            </AlertDialog.Footer>
          </AlertDialog.Dialog>
        </AlertDialog.Container>
      </AlertDialog.Backdrop>
    </AlertDialog>
  );
}
```

## 52: How do Drawer and Sheet differ?

A `Drawer` is a slide-out panel for supplementary content and actions. A `Sheet` is a swipeable overlay with native scroll snapping, partial positions and nested sheets. The docs state that adding `Sheet` does not migrate or deprecate `Drawer`, and that `Drawer` keeps its existing API. Check the `sheet` and `drawer` pages to pick the one whose behavior fits your design, because the two overlays have different APIs.

## 53: How do you style a Next.js Link as a button without losing the link?

Use the `buttonVariants` function from `@heroui/styles` and pass its result to the `className` of the framework link. The link keeps its routing behavior, and the class list gives it the button look. The composition guide shows this approach because it works for any element, including framework links that you do not want to replace with `Button`.

```tsx
import { buttonVariants } from "@heroui/styles";
import Link from "next/link";

export function DashboardLink() {
  return (
    <Link
      className={buttonVariants({ variant: "primary", size: "md" })}
      href="/dashboard"
    >
      Dashboard
    </Link>
  );
}
```

## 54: How do you change the look of every button in an app?

Change the CSS variables or the component's BEM classes in global CSS, which affects every instance at once. The theming guide shows overriding tokens like `--accent` in `:root`, after the `@heroui/styles` import. Use the component's classes, such as `.button--primary`, only when a token is not enough. Doing this keeps per-page `className` strings short.

## 55: How do you set a brand color for the whole app?

Override the color variables after the stylesheet imports. The theming guide sets `--accent` and `--success` inside `:root` and uses `oklch()` color values. Because the components read the same tokens, one change updates buttons, focus rings and other accented parts.

```css
/* app/globals.css */
@import "tailwindcss";
@import "@heroui/styles";

:root {
  --accent: oklch(0.7 0.25 260);
  --success: oklch(0.65 0.15 155);
}
```

## 56: What is the difference between a background token and a foreground token?

A token without a suffix, such as `--accent`, is a background color. The matching token with a `-foreground` suffix, such as `--accent-foreground`, is the text color for that background. Always use the pair together, so the text stays readable when you change the background. The theming guide lists this rule as the naming convention for every color.

## 57: How do you show a server-side error on a TextField?

Set `isInvalid` on the `TextField` when the server reports a problem, then render the message in `FieldError`. The docs show `isInvalid` together with `isRequired` and `FieldError`. Clear `isInvalid` when the user edits the value, so the error does not stick after a fix.

```tsx
"use client";

import { FieldError, Input, Label, TextField } from "@heroui/react";
import { useState } from "react";

export function UsernameField({ serverError }: { serverError?: string }) {
  const [value, setValue] = useState("");

  return (
    <TextField
      isInvalid={Boolean(serverError)}
      name="username"
      value={value}
      onChange={setValue}
    >
      <Label>Username</Label>
      <Input />
      <FieldError>{serverError}</FieldError>
    </TextField>
  );
}
```

## 58: How do you control a TextField's value?

Pass `value` and `onChange` to the `TextField`. The `onChange` callback receives the new string, so you can store it with `useState` and read it on submit. The docs use this pattern for `name`, `username` and `bio` fields.

```tsx
"use client";

import { Input, Label, TextField } from "@heroui/react";
import { useState } from "react";

export function NameField() {
  const [name, setName] = useState("");

  return (
    <TextField name="name" value={name} onChange={setName}>
      <Label>Name</Label>
      <Input placeholder="Jane Doe" />
    </TextField>
  );
}
```

## 59: How do you enable multiple row selection in a Table?

Set `selectionMode="multiple"` on the table content, keep the selected ids in state, and pass them as `selectedKeys` with an `onSelectionChange` handler. The table reports a set of keys, so count them with `.size` and map them back to rows. This is the controlled form, and it lets you act on the selection from outside the table.

```tsx
"use client";

import { Table, type Selection } from "@heroui/react";
import { useState } from "react";

export function SelectableTable() {
  const [selectedKeys, setSelectedKeys] = useState<Selection>(new Set());

  return (
    <>
      <p>{selectedKeys === "all" ? "All" : selectedKeys.size} selected</p>
      <Table>
        <Table.ScrollContainer>
          <Table.Content
            aria-label="Invoices"
            selectedKeys={selectedKeys}
            selectionMode="multiple"
            onSelectionChange={setSelectedKeys}
          >
            <Table.Header>
              <Table.Column isRowHeader>Invoice</Table.Column>
              <Table.Column>Amount</Table.Column>
            </Table.Header>
            <Table.Body>
              <Table.Row id="inv-1">
                <Table.Cell>INV-1</Table.Cell>
                <Table.Cell>$120</Table.Cell>
              </Table.Row>
            </Table.Body>
          </Table.Content>
        </Table.ScrollContainer>
      </Table>
    </>
  );
}
```

## 60: What is the difference between ToggleButtonGroup and TagGroup selection?

Both components accept `selectionMode="single"` or `selectionMode="multiple"`. A `ToggleButtonGroup` shows the options as toggle buttons, such as a text alignment picker. A `TagGroup` shows them as tags, and it adds an `onRemove` handler for removable tags. Pick the one that matches the visual the design needs.

## 61: How do you let users remove tags?

Pass an `onRemove` handler to `TagGroup`. The handler receives the keys of the tags that the user removed, and you update your list in response. The tag group handles keyboard navigation for you.

```tsx
"use client";

import { Tag, TagGroup } from "@heroui/react";
import { useState } from "react";

export function TopicTags() {
  const [topics, setTopics] = useState(["design", "react", "tailwind"]);

  return (
    <TagGroup
      aria-label="Topics"
      onRemove={(keys) => setTopics((prev) => prev.filter((t) => !keys.has(t)))}
    >
      {topics.map((topic) => (
        <Tag key={topic} id={topic}>
          {topic}
        </Tag>
      ))}
    </TagGroup>
  );
}
```

## 62: When do you choose ComboBox instead of Select?

Use `Select` when the list is short and the user only picks one option, such as a state name. Use `ComboBox` when the user needs to type to filter a longer list. The docs describe a combo box as a text input with a listbox that filters items to match the query. The migration guide lists `Autocomplete` as renamed to `Combobox`, so check the exports of the version you install.

## 63: How do you set the placement of a Tooltip?

Pass a `placement` prop to `Tooltip.Content`. The docs use `bottom`, `top`, `left` and `right`. Pick a side that keeps the tooltip on screen, and let React Aria flip it if there is no room.

```tsx
import { Button, Tooltip } from "@heroui/react";

export function SidePreview() {
  return (
    <Tooltip delay={0}>
      <Button variant="secondary">Preview</Button>
      <Tooltip.Content placement="right">
        <p>Open the preview pane</p>
      </Tooltip.Content>
    </Tooltip>
  );
}
```

## 64: How do you show toasts in different positions?

Render one `Toast.Provider` per placement, each with its own `placement` and, when you need one, its own `queue`. The `toast()` function sends the message to the queue of the provider that matches. The docs show a set of providers keyed by placement, which keeps the stacking order separate for each corner.

```tsx
"use client";

import { Toast } from "@heroui/react";

const placements = ["top", "bottom"] as const;

export function ToastRegions() {
  return (
    <>
      {placements.map((p) => (
        <Toast.Provider key={p} placement={p} />
      ))}
    </>
  );
}
```

## 65: How do you close a toast from code?

`toast()` returns an id, and `toast.close(id)` removes that toast. Store the id when you create the toast, and call `toast.close` from an action button or a timer. The docs use this pattern for an action button labeled "Dismiss".

## 66: Which HeroUI components need "use client" in Next.js App Router?

Any component that uses state, event handlers or browser APIs needs `"use client"` at the top of its file. The docs mark examples with `onPress`, `useState` or `toast()` as client code. A static layout such as a plain `Card` without handlers can stay a server component, so keep the client boundary as small as you can.

## 67: How do you wire next-themes into a HeroUI Next.js app?

Install `next-themes`, create a client provider with `attribute="class"`, and wrap the app in it from the root layout. Add `suppressHydrationWarning` to `<html>`, because next-themes changes that element before hydration. The docs recommend this setup when you need persistence, system preference and no flash on load.

```tsx
// app/providers.tsx
"use client";

import { ThemeProvider as NextThemesProvider } from "next-themes";

export function Providers({ children }: { children: React.ReactNode }) {
  return (
    <NextThemesProvider
      attribute="class"
      defaultTheme="system"
      enableSystem
      disableTransitionOnChange
    >
      {children}
    </NextThemesProvider>
  );
}
```

## 68: Why does a theme switcher need a mount check?

The active theme is not known on the server, so a button that shows the current theme renders differently on the server and the client. The docs say to delay rendering until mount, usually with a `useEffect` that sets a `mounted` flag. Without the check, React reports a hydration mismatch.

## 69: How do you set the page language and direction?

Set the `lang` and `dir` attributes on `<html>` from the user's locale. The frameworks guide uses `isRTL(lang)` from `@heroui/react` to choose `rtl` or `ltr`. Pass the same locale to `I18nProvider` so React Aria formats dates and numbers to match.

```tsx
import { isRTL } from "@heroui/react";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  const lang = "ar";
  return (
    <html lang={lang} dir={isRTL(lang) ? "rtl" : "ltr"}>
      <body className="bg-background text-foreground">{children}</body>
    </html>
  );
}
```

## 70: How do you support a Content Security Policy nonce?

Add a `<meta property="csp-nonce">` tag to the document head, with the nonce value in its `content` attribute. The frameworks guide says React Aria reads the nonce from this tag. Without it, the inline styles React Aria injects can be blocked by the policy.

## 71: How do you build a CheckboxGroup with controlled state?

Give `CheckboxGroup` a `name`, a `value` array and an `onChange` handler. Each `Checkbox` inside the group reports its own value, and the group reports the full array. Use `isRequired` on the group when the user must pick at least one option.

```tsx
"use client";

import { Checkbox, CheckboxGroup, Label } from "@heroui/react";
import { useState } from "react";

export function SkillPicker() {
  const [selected, setSelected] = useState<string[]>(["react"]);

  return (
    <CheckboxGroup name="skills" value={selected} onChange={setSelected}>
      <Label>Skills</Label>
      <Checkbox value="react">
        <Checkbox.Control>
          <Checkbox.Indicator />
        </Checkbox.Control>
        React
      </Checkbox>
      <Checkbox value="css">
        <Checkbox.Control>
          <Checkbox.Indicator />
        </Checkbox.Control>
        CSS
      </Checkbox>
    </CheckboxGroup>
  );
}
```

## 72: How is a DatePicker composed?

A `DatePicker` is built from a `Label`, a `DateField` for typing the date, a `DatePicker.Trigger` that opens the calendar, and a `DatePicker.Popover` that holds a `Calendar`. The `DateField` handles keyboard entry by segment, and the `Calendar` handles mouse and keyboard selection. Both parts read the same date value.

```tsx
"use client";

import { Calendar, DateField, DatePicker, Label } from "@heroui/react";

export function EventDate() {
  return (
    <DatePicker className="w-72" name="date">
      <Label>Event date</Label>
      <DateField.Group fullWidth>
        <DateField.Input>
          {(segment) => <DateField.Segment segment={segment} />}
        </DateField.Input>
        <DateField.Suffix>
          <DatePicker.Trigger>
            <DatePicker.TriggerIndicator />
          </DatePicker.Trigger>
        </DateField.Suffix>
      </DateField.Group>
      <DatePicker.Popover>
        <Calendar aria-label="Event date">
          <Calendar.Header>
            <Calendar.NavButton slot="previous" />
            <Calendar.NavButton slot="next" />
          </Calendar.Header>
        </Calendar>
      </DatePicker.Popover>
    </DatePicker>
  );
}
```

## 73: How is a DateRangePicker different from a DatePicker?

A `DateRangePicker` uses `RangeCalendar` in its popover, and it holds a start and an end value. The docs describe it as composed from `DateField` and `RangeCalendar`, the same way a `DatePicker` uses `DateField` and `Calendar`. Use it for bookings, reports or any period with a start and end. Check the `date-range-picker` page in the docs for its exact part names before you write the markup, because the range version uses its own composition.

## 74: Which parts make up the ColorPicker?

The `ColorPicker` is a composition of `ColorArea` for the saturation and brightness plane, `ColorSlider` for single channels, `ColorField` for typed values and `ColorSwatch` for a preview. The picker keeps them in sync through a shared color value. You can omit parts you do not need, such as the swatch, and still get a working picker.

## 75: How do you animate a HeroUI popover or modal in CSS?

HeroUI components expose the animation state with data attributes, such as `[data-entering]` and `[data-exiting]`. You write CSS or Tailwind `animate-in` and `animate-out` rules against those attributes. The animation guide shows a `.popover[data-entering]` rule as an example. You do not need Framer Motion, which v2 used for these effects.

```css
.popover[data-entering] {
  @apply animate-in zoom-in-90 fade-in-0 duration-200;
}

.popover[data-exiting] {
  @apply animate-out zoom-out-95 fade-out duration-150;
}
```

## 76: How do you put a form inside a Modal and submit it?

Wrap the `Modal.Body` and the `Modal.Footer` in a `Form`, so the submit button sits inside the form and its `type="submit"` submits the fields. Read the values in the `onSubmit` handler, then close the modal with `slot="close"` on a button or by calling the state's `close`. Keeping the form inside the dialog means the focus trap and the Escape key work as expected.

```tsx
"use client";

import { Button, Form, Input, Label, Modal, TextField } from "@heroui/react";

export function RenameModal() {
  return (
    <Modal>
      <Button variant="secondary">Rename</Button>
      <Modal.Backdrop>
        <Modal.Container>
          <Modal.Dialog>
            <Modal.Header>
              <Modal.Heading>Rename file</Modal.Heading>
            </Modal.Header>
            <Form
              onSubmit={(e) => {
                e.preventDefault();
                const data = new FormData(e.currentTarget);
                console.log(data.get("title"));
              }}
            >
              <Modal.Body>
                <TextField isRequired name="title">
                  <Label>Title</Label>
                  <Input />
                </TextField>
              </Modal.Body>
              <Modal.Footer>
                <Button slot="close" variant="secondary">
                  Cancel
                </Button>
                <Button type="submit">Save</Button>
              </Modal.Footer>
            </Form>
          </Modal.Dialog>
        </Modal.Container>
      </Modal.Backdrop>
    </Modal>
  );
}
```

## 77: Why does a Modal trap focus and render outside the page flow?

A Modal renders through a portal, so it sits above the page in the DOM, and it traps focus inside the dialog while it is open. React Aria handles this, and it restores focus to the trigger when the dialog closes. You do not need to write a focus trap yourself, but you should keep the close control reachable with the keyboard.

## 78: How do you close a Modal after a successful save?

Use a `slot="close"` button for the dismiss action, or control the open state with `useOverlayState` and call `state.close()` after the save finishes. The slot approach handles the close without extra state. The state approach is better when the save is async and the modal must stay open until the server replies.

## 79: When do you use a Popover instead of a Dropdown or a Tooltip?

A `Tooltip` shows a short text hint on hover or focus, and it should not hold controls. A `Dropdown` shows a menu of actions. A `Popover` holds rich content, such as a small form or a filter panel, that the docs describe as a portal triggered by a button or any custom element. Choose the simplest one that fits the content.

## 80: How do you run an action when a Dropdown item is chosen?

Put an `onAction` handler on `Dropdown.Menu`. It receives the `id` of the chosen item, so you can switch on it. Each item should have a stable `id`, because the handler relies on it instead of the label text.

```tsx
"use client";

import { Button, Dropdown, Label } from "@heroui/react";

export function ExportMenu({
  onExport,
}: {
  onExport: (format: string) => void;
}) {
  return (
    <Dropdown>
      <Button variant="secondary">Export</Button>
      <Dropdown.Popover>
        <Dropdown.Menu onAction={(key) => onExport(String(key))}>
          <Dropdown.Item id="csv" textValue="CSV">
            <Label>CSV</Label>
          </Dropdown.Item>
          <Dropdown.Item id="pdf" textValue="PDF">
            <Label>PDF</Label>
          </Dropdown.Item>
        </Dropdown.Menu>
      </Dropdown.Popover>
    </Dropdown>
  );
}
```

## 81: How do you let several accordion panels stay open at once?

Add the `allowsMultipleExpanded` prop to the `Accordion`. Without it, opening one panel closes the others. The docs show this prop on the root element, next to the layout classes.

```tsx
import { Accordion } from "@heroui/react";

export function OpenMany() {
  return (
    <Accordion allowsMultipleExpanded className="w-full max-w-md">
      <Accordion.Item id="a">
        <Accordion.Heading>
          <Accordion.Trigger>
            First
            <Accordion.Indicator />
          </Accordion.Trigger>
        </Accordion.Heading>
        <Accordion.Panel>
          <Accordion.Body>First panel content.</Accordion.Body>
        </Accordion.Panel>
      </Accordion.Item>
    </Accordion>
  );
}
```

## 82: How do you mark the current page in a Pagination control?

Pass `isActive` to the `Pagination.Link` for the current page. The docs use `isActive` on the link for the current number and render the others as normal links. Keep the active state in your own state so the control matches the data you show.

## 83: How do you build breadcrumbs for a page?

Use `Breadcrumbs` with one `Breadcrumbs.Item` per level. Items with an `href` are links, and the last item, which is the current page, has no `href`. The docs show this layout for Home, Products, Electronics and Laptop.

```tsx
import { Breadcrumbs } from "@heroui/react";

export function ProductCrumbs() {
  return (
    <Breadcrumbs>
      <Breadcrumbs.Item href="/">Home</Breadcrumbs.Item>
      <Breadcrumbs.Item href="/products">Products</Breadcrumbs.Item>
      <Breadcrumbs.Item>Laptop</Breadcrumbs.Item>
    </Breadcrumbs>
  );
}
```

## 84: What is the difference between Disclosure and Accordion?

A `Disclosure` is a single collapsible section with a heading, a trigger button and a panel. An `Accordion` groups several items and manages their expanded states together, with the option to allow several open at once. Use `DisclosureGroup` when you need several disclosures that coordinate their states but do not need the accordion layout.

## 85: How do you use a ListBox outside a Select?

A `ListBox` renders the list of options on its own, with `selectionMode` set to `single` or `multiple` and an `aria-label` for the group. Each option is a `ListBox.Item` with an `id`, and you handle the selection through the `ListBox` props.

```tsx
"use client";

import { ListBox } from "@heroui/react";

export function UserList() {
  return (
    <ListBox aria-label="Users" className="w-[220px]" selectionMode="single">
      <ListBox.Item id="ana" textValue="Ana">
        Ana
        <ListBox.ItemIndicator />
      </ListBox.Item>
      <ListBox.Item id="ben" textValue="Ben">
        Ben
        <ListBox.ItemIndicator />
      </ListBox.Item>
    </ListBox>
  );
}
```

## 86: How do you collect a number with bounds?

Use `NumberField` with `minValue`, `maxValue` and a `defaultValue`. The docs build it from a `Label`, a `NumberField.Group`, decrement and increment buttons and a `NumberField.Input`. This replaces the v2 `NumberInput`, which the migration guide renames.

```tsx
import { Label, NumberField } from "@heroui/react";

export function WidthField() {
  return (
    <NumberField defaultValue={1024} minValue={0} name="width">
      <Label>Width</Label>
      <NumberField.Group>
        <NumberField.DecrementButton />
        <NumberField.Input className="w-[120px]" />
        <NumberField.IncrementButton />
      </NumberField.Group>
    </NumberField>
  );
}
```

## 87: How do you limit which dates a Calendar accepts?

Pass `minValue` and `maxValue` to the `Calendar`, and pass `isDateUnavailable` for single days that cannot be picked. The docs show both props on an appointment calendar with an `aria-label`. The value types come from `@internationalized/date`, so the minimum and maximum must use its date objects.

## 88: Why does the name prop matter on a TextField?

The `name` attribute becomes the key in the form data when the form submits. Without a `name`, the value does not appear in `FormData`. The docs' examples give fields names such as `email`, `password` and `fullName` for this reason.

## 89: What do you gain by using a Card variant instead of a custom class?

The `Card` variants are semantic: `default` uses the surface background, `secondary` the second surface and `tertiary` the third. A theme can interpret each variant differently, so you do not hard-code a color per card. Use the variant and keep the custom classes for layout only.

## 90: When should you use Surface instead of Card?

Use `Surface` for a plain container that sets the surface background and foreground colors for its children, such as a form panel. Use `Card` when the content has a clear header, body and footer and benefits from the compound parts. Both set colors for their children, so they can sit inside each other.

## 91: How does the Toolbar component handle keyboard focus?

`Toolbar` is a container for interactive controls with arrow key navigation. Focus moves between the controls with the arrow keys, so the group takes one tab stop. Put buttons and toggles inside it when they belong together, such as text formatting controls.

## 92: When do you use a Badge or Chip instead of text?

Use a `Badge` to add a small indicator to another element, such as a count on an avatar. Use a `Chip` for a standalone label or status, such as "Paid". The docs say the `Chip` is for standalone labels, so an indicator attached to an element belongs to `Badge`.

## 93: How do you show a loading state for a section of a page?

Use `Skeleton` to reserve the shape of the content while data loads, and `Spinner` for a short action in progress. A button can use `isPending` for its own operation. Pick the one that matches the layout: the skeleton avoids layout shift, and the spinner signals an operation without a shape.

## 94: How do you make a link open in a new tab accessibly?

Set `target="_blank"` and `rel="noopener noreferrer"` on the `Link`, add an `aria-label` that says the link opens in a new tab, and include a `Link.Icon` with `aria-hidden="true"`. The docs' Card example follows this pattern. The label tells screen reader users about the new window before they activate the link.

```tsx
import { Link } from "@heroui/react";

export function DocsLink() {
  return (
    <Link
      aria-label="Read the HeroUI docs (opens in new tab)"
      href="https://heroui.com"
      rel="noopener noreferrer"
      target="_blank"
    >
      HeroUI docs
      <Link.Icon aria-hidden="true" />
    </Link>
  );
}
```

## 95: How do you choose between Typography and plain Tailwind text classes?

`Typography` gives a semantic text primitive for headings, body copy and inline code, which keeps the design system's type scale in one place. Plain Tailwind classes give more control for a single screen. Use `Typography` for repeated text roles and Tailwind for one-off layout tweaks.

## 96: What does type="submit" do on a Button inside a Form?

A `Button` with `type="submit"` triggers the form's `onSubmit` handler when the user presses it or hits Enter in a field. The handler gets the form event, so you call `e.preventDefault()` and read the values from `FormData`. Put the submit button inside the `Form` element, because a button outside the form does not submit it.

## 97: How do you make a text field required and still show a hint?

Use `isRequired` on the `TextField` and a `Description` below the input, as in the docs' required example. The description explains the rule, such as the allowed format. The `FieldError` shows the message after a failed submit, so the hint and the error appear in the same place.

## 98: How do you control the open state of a Drawer?

Use `useOverlayState` and pass `isOpen` and `onOpenChange` to the `Drawer.Backdrop`, the same way you do with a `Modal`. The drawer docs also show a `state` prop on the `Drawer` root. The hook gives you `open`, `close` and `toggle` helpers. Keep the state in the component that owns the trigger, so the close action has access to it.

## 99: What is the role of the Description component?

`Description` adds secondary help text that React Aria links to the field with `aria-describedby`. Screen readers read it after the label and before the value. Use it for format hints and short explanations, and keep the main instruction in the label.

## 100: How do you check that a HeroUI component renders the way a test expects?

Query elements by their role and accessible name, which is what React Aria exposes, such as `getByRole("button", {name: "Save"})`. Avoid selectors that depend on HeroUI class names, because those classes can change between versions. For overlays, wait for the dialog role to appear after the trigger click.

```tsx
import { render, screen } from "@testing-library/react";
import { expect, test, vi } from "vitest";
import userEvent from "@testing-library/user-event";
import { Button } from "@heroui/react";

test("button press calls the handler", async () => {
  const onPress = vi.fn();
  render(<Button onPress={onPress}>Save</Button>);
  await userEvent.click(screen.getByRole("button", { name: "Save" }));
  expect(onPress).toHaveBeenCalledTimes(1);
});
```

# Advanced Questions (101-150)

## 101: Why did HeroUI v3 drop Framer Motion, and what changes at runtime?

v2 used `framer-motion` for component animations and listed it as a peer dependency. v3 uses CSS transitions and keyframe animations driven by data attributes, such as `[data-entering]` and `[data-exiting]`. The docs describe the result as CSS-driven animation that runs on the GPU, with no animation runtime in the bundle. You also lose the JavaScript animation API, so motion changes are made in CSS.

## 102: How does tree shaking work for @heroui/react?

The package sets `"sideEffects": false`, which tells bundlers they can drop any module you do not import. Each component has its own entry in the `exports` map, so an import from `@heroui/react` pulls in only what the code uses. Keep imports named, such as `import {Button} from "@heroui/react"`, and avoid patterns that import everything, such as a namespace import, because they make the graph harder to prune.

```tsx
// Named imports keep the graph easy to prune.
import { Button, Card } from "@heroui/react";
```

## 103: When would you import from a component subpath, such as @heroui/react/button?

Subpath imports point straight at one component's built files. They can help a build tool or a custom bundling setup that handles the exports map well. For most Next.js and Vite apps, the root import is enough because `sideEffects` is false. Use subpaths when you have measured a problem and confirmed that your toolchain resolves them correctly.

## 104: What does the React 19 requirement mean for an upgrade?

`@heroui/react` v3 declares `react` and `react-dom` at `>=19.0.0` as peer dependencies, and the quick start lists React 19 as a requirement. A React 18 app must upgrade React first, then add HeroUI. The migration guide says to update React before the HeroUI switch, and it can be done on the old code. The v2 package allowed React 18, so this requirement is a real migration step.

## 105: Which React Aria packages does HeroUI depend on, and why do the ranges matter?

HeroUI declares `react-aria` at `^3.54.0` and `react-aria-components` at `^1.23.0` as peer dependencies. These packages supply the behavior, such as focus, keyboard handling and ARIA roles. Keeping the peer ranges current matters because a mismatched React Aria version can change how a component handles focus or keyboard input. Install the versions your package manager resolves to, and test the overlays and forms after an upgrade.

```json
{
  "peerDependencies": {
    "react": ">=19.0.0",
    "react-dom": ">=19.0.0",
    "react-aria": "^3.54.0",
    "react-aria-components": "^1.23.0",
    "tailwindcss": ">=4.0.0"
  }
}
```

## 106: Why does @internationalized/date appear in the peer dependencies?

Date components use calendar values from `@internationalized/date`, such as `CalendarDate`, instead of the built-in `Date` object. That library models dates without a time zone, so calendars and fields can work with different calendar systems and locales. Your app has to use the same objects for the `value` and `minValue` props on date components, so the package must be installed at a compatible version.

## 107: Why is HeroUI built with compound components instead of one component with many props?

A compound structure lets each part own its own markup and accessibility wiring, and it lets you rearrange parts without a long list of props. The v2 approach packed behavior into props such as `header` and `footer`, which made custom layouts hard to build. The trade-off is more JSX per component, and you must learn the part names. The docs present this as easier customization with native CSS.

```tsx
// v2 style: one component, many props
// <Card header="Title" footer={<Button>Save</Button>}>Body</Card>

// v3 style: compose the parts you need
import { Button, Card } from "@heroui/react";

export function SaveCard() {
  return (
    <Card>
      <Card.Header>
        <Card.Title>Title</Card.Title>
      </Card.Header>
      <Card.Content>Body</Card.Content>
      <Card.Footer>
        <Button>Save</Button>
      </Card.Footer>
    </Card>
  );
}
```

## 108: How do Tailwind v4 import order and HeroUI styles interact?

Tailwind v4 defines its layers when `@import "tailwindcss";` runs, and `@heroui/styles` adds its component classes after that. If you import them in the reverse order, the layer order changes and your utilities can lose to component styles. The docs make the import order a warning, and they say to keep it in the quick start. Check the order first when an override does not apply.

## 109: How should you override a component's look without fighting specificity?

Prefer the design tokens and the `className` prop before you write selectors. Setting a CSS variable such as `--accent` updates every component that reads it, and `className` adds Tailwind utilities for one instance. Write a custom selector against a BEM class only for a rule the tokens and `className` cannot express. Avoid `!important`, because it makes later overrides harder to reason about.

```css
/* app/globals.css */
@import "tailwindcss";
@import "@heroui/styles";

:root {
  --accent: oklch(0.6 0.2 250);
}
```

```tsx
import { Button } from "@heroui/react";

// One instance gets extra utilities without a new selector.
export const Pill = () => <Button className="rounded-full">Pill</Button>;
```

## 110: What does @heroui/styles give a non-React project, and what does it leave out?

It gives the BEM classes, the theme tokens and the variant functions, so a Vue, Svelte or plain HTML page can match the HeroUI look. It does not include React Aria, so keyboard handling, focus management and ARIA attributes are your responsibility. The docs warn about this directly, and they recommend it when you want the visuals without the React runtime.

## 111: When should you use the prebuilt CSS instead of the Tailwind import?

The prebuilt file `@heroui/styles/dist/heroui.min.css` and the CDN bundle contain HeroUI's component classes and theme tokens, but no Tailwind utilities. Use them when the project does not run Tailwind, such as a static site or a legacy page. If your code uses Tailwind classes such as `flex` or `gap-3`, the Tailwind import is required, because the prebuilt file does not include them.

```ts
// Static page without Tailwind: import the prebuilt stylesheet.
import "@heroui/styles/dist/heroui.min.css";
```

## 112: How are the theme tokens organized, and why does it matter?

The tokens are semantic: `--background` for the page, `--surface`, `--surface-secondary` and `--surface-tertiary` for raised layers, `--overlay` for popovers and dialogs, and `--accent` for the brand color. Each background has a matching `-foreground` token. Because components read these names, you change a theme by changing a few values, instead of editing every component. Layering surfaces this way keeps cards and popovers readable in both light and dark mode.

## 113: What should a custom theme override?

A custom theme should start with the brand tokens, such as `--accent`, and then the surfaces, radius and border values. The theming guide lists variables for radius, border width and disabled opacity, and HeroUI provides a themes site for sharing designs. Keep the `-foreground` pairs in sync, so text on each background stays readable. Test the result in both light and dark modes.

```css
/* a custom theme starts from the brand tokens */
:root {
  --accent: oklch(0.62 0.19 25);
  --accent-foreground: oklch(0.99 0 0);
}
```

## 114: Which HeroUI components must run on the client in a React Server Components app?

Any component that uses `onPress`, `useState`, `useOverlayState`, `toast()` or other browser state needs a client boundary. The docs mark those examples with `"use client"`, including Button with a press handler, Modal and Toast. Keep the boundary as low in the tree as you can, and pass data down as props from a server component. This keeps the server output small.

## 115: What causes hydration mismatches with HeroUI in Next.js, and how do you avoid them?

Hydration fails when the server HTML differs from the first client render. Common causes are a theme value read from `localStorage`, a locale read from the browser, and random or time-based values created during render. Delay the theme-dependent UI until mount, pass the locale from the server to `I18nProvider`, and move random values into effects. Setting `suppressHydrationWarning` on `<html>` is needed when next-themes changes it before hydration.

## 116: Which props must you supply for accessibility in HeroUI?

Icon-only buttons need an `aria-label`, as the Button docs show. A `Table.Content` needs an `aria-label` that names the table, and a `Tabs.List` needs an `aria-label` for its group. Link pages that open a new tab should say so in the label. The components handle roles and keyboard behavior, but they cannot know the meaning of an unlabeled icon.

## 117: How do keyboard and focus behave in overlays and menus?

React Aria moves focus into a Modal or AlertDialog when it opens, traps the focus while it is open, and returns focus to the trigger when it closes. Menus such as Dropdown and Select use arrow keys to move between items, and Toolbar uses arrow keys for its controls. Test these paths by hand with the keyboard, because automated checks miss focus order problems.

## 118: How should you handle reduced motion with HeroUI animations?

HeroUI's entrance and exit effects come from CSS, so you can disable them with the same CSS you use for other motion. Wrap your custom animation rules in a `prefers-reduced-motion` media query or use the Tailwind `motion-reduce:` variant. v3 has no global switch for animations, so you must add this rule yourself. The v2 `disableAnimation` prop has no direct replacement.

```css
.popover[data-entering] {
  @apply animate-in fade-in-0 duration-200;
}

@media (prefers-reduced-motion: reduce) {
  .popover[data-entering],
  .popover[data-exiting] {
    animation: none;
  }
}
```

## 119: Why must form validation still run on the server?

The `validate` function on a `TextField` runs in the browser, so a user or a script can skip it. Treat it as a convenience for fast feedback, and repeat the same rules in your API or server action. The server response can then return an error that you show through `isInvalid` and `FieldError`.

## 120: How do you handle a strict Content Security Policy with HeroUI?

Add the nonce that your server generates to a `<meta property="csp-nonce">` tag in the document head. The frameworks guide says React Aria reads it from there, and it applies the nonce to the styles it injects. Generate a new nonce for each response, and do not reuse one across requests.

```tsx
// app/layout.tsx
export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  const nonce = "value-from-your-server";
  return (
    <html lang="en">
      <head>
        <meta property="csp-nonce" content={nonce} />
      </head>
      <body className="bg-background text-foreground">{children}</body>
    </html>
  );
}
```

## 121: How do you plan a NextUI to HeroUI v3 migration in a large app?

Start on a feature branch, because the migration guide states that v2 and v3 cannot coexist in one project. Update React to 19 first, then migrate the component code while keeping typecheck and lint as your checks, since the app will not build in the middle. Switch the packages once the component code is ready, and remove the old provider and Tailwind plugin in the same change. Plan the work per area of the app, and keep the list of replaced components in a checklist.

## 122: What does @heroui/codemod do, and what must you still do by hand?

The `@heroui/codemod` tool renames `@nextui-org/*` packages and APIs to `@heroui/*`. The CLI docs say it does not upgrade a project to HeroUI v3. You still remove the provider, the Tailwind plugin and the v2 hooks, replace removed components, update the token names and check each component's props. Run the codemod first, then go through the migration guide for the rest.

```bash
npx @heroui/codemod
```

## 123: How do you map v2 variants such as solid, bordered and flat to v3?

v2 variants described the visual style, while v3 variants describe emphasis, such as `primary`, `secondary`, `tertiary`, `outline` and `ghost`. There is no one-to-one rule, so decide per button by how important the action is. A primary action such as Save becomes `primary`, a supporting action becomes `secondary` or `tertiary`, and a destructive action uses `danger`. Review the screens after the change, because the look differs even when the intent matches.

## 124: How do you replace the components that v3 removed?

The migration guide lists `Code`, `Image`, `Navbar`, `Ripple`, `Snippet`, `Spacer` and `User` as removed. Replace them with HTML elements and your own markup, for example a native `<img>` instead of `Image`, and a `<nav>` with your own layout instead of `Navbar`. The guide asks you to do the same for in-progress components until v3 versions exist.

```tsx
// Before: import {Image} from "@heroui/react";
// After: a plain element with the alt text kept.
export function Logo({ src, alt }: { src: string; alt: string }) {
  return <img alt={alt} className="h-8 w-auto" src={src} />;
}
```

## 125: What replaces the v2 hooks such as useSwitch, useInput and useCheckbox?

The migration guide says to replace the component hooks with compound components. Use `Switch` with its `Switch.Control` parts, `Input` inside a `TextField`, and `Checkbox` with its parts. For overlay state, replace `useDisclosure` with `useOverlayState`. Import everything from `@heroui/react`, so the hook and component names come from one place.

```tsx
// v2: useSwitch(props) and a custom switch built on the hook
// v3: compose the parts that the Switch component exposes
import { Switch } from "@heroui/react";

export function Notify() {
  return (
    <Switch name="notify">
      <Switch.Content>
        <Switch.Control>
          <Switch.Thumb />
        </Switch.Control>
        Notify me
      </Switch.Content>
    </Switch>
  );
}
```

## 126: What does the Autocomplete to Combobox rename change in your code?

The migration guide lists `Autocomplete` as renamed to `Combobox`. The v3 docs include both an Autocomplete page and a ComboBox page, so read the exports of your installed version before you rename anything. The ComboBox page describes a text input with a filtered listbox, so the rename mainly affects the names and the parts. Test the filtering and the selected value after you change the component, because the parts may differ from v2.

## 127: How do you migrate NumberInput to NumberField?

Rename the import from `NumberInput` to `NumberField`, and move the label into a `Label` element inside the field. The v3 field is built from `NumberField.Group`, `NumberField.DecrementButton`, `NumberField.Input` and `NumberField.IncrementButton`. Check the `minValue` and `maxValue` props and how your code reads the value, because the v3 parts take a different structure.

## 128: How do you migrate Divider and useDisclosure?

Rename `Divider` to `Separator` in the import and in the JSX. Replace `useDisclosure` with `useOverlayState` and call its methods, such as `open`, `close` and `toggle`. Pass its `isOpen` and `setOpen` values to the overlay's `isOpen` and `onOpenChange` props. Run the type checker after the rename, because the old prop names will show up as errors.

## 129: How do you migrate v2 Tailwind color and radius classes?

The migration guide renames several tokens: `bg-primary` becomes `bg-accent`, `bg-secondary` becomes `bg-default`, and `bg-content1` becomes `bg-surface` or `bg-overlay`. The radius and text sizes also change, such as `rounded-small` to `rounded-sm` and `text-tiny` to `text-xs`. Search the project for the old names, replace them in one pass, and review each change, because `bg-content1` maps to two different tokens.

```bash
grep -rn "bg-primary\|bg-secondary\|bg-content1\|text-tiny\|rounded-small" src/
```

## 130: What is the transition-background class migration?

The migration guide maps `.transition-background` to Tailwind's `transition-colors`. Use `transition-colors` in your classes, which transitions color properties, including background color. If a v2 element relied on a transition for other properties, add the Tailwind transition classes that cover them.

## 131: How do the App Router layouts change during a v2 to v3 migration?

In v2 the root layout wrapped the app in `HeroUIProvider`, usually inside a client component. In v3 you delete that provider. If the app needs a locale, you keep a small client component with `I18nProvider`, and the root layout sets `lang` and `dir` on `<html>`. Theme handling stays in a separate provider, such as next-themes, so the layout keeps only what the app actually needs.

```tsx
// app/layout.tsx (v3): no provider, only the locale and direction on <html>
import { isRTL } from "@heroui/react";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  const lang = "en-US";
  return (
    <html lang={lang} dir={isRTL(lang) ? "rtl" : "ltr"}>
      <body className="bg-background text-foreground">{children}</body>
    </html>
  );
}
```

## 132: When is it reasonable to stay on HeroUI v2?

Staying on v2 can make sense when the app cannot move to React 19 or cannot change its styling pipeline yet. The last v2 release on npm is 2.8.10, and it still depends on `framer-motion` and `@heroui/theme`. A v2 app does not get the v3 API, so plan to migrate before you need a new component that exists only in v3. Document the reason in the repository, and set a date for the move.

## 133: What are the trade-offs of an npm component library like HeroUI compared with copying component source into the repo?

A package gives you fixes and new components through a version bump, and it keeps the component source out of your repository. Copied source lets you change anything, but you own every fix. HeroUI is distributed as a package, so upgrades arrive through npm, and you should read the changelog before each minor version. Pick the package route when you want the upgrade path and the team does not need to change the internals.

## 134: How do you keep a large Table fast?

A table with thousands of rows can slow the page if every row renders at once. Use pagination or request only the rows for the current view from the server. The docs also mention infinite scrolling for Table, so check that page for the supported pattern before you write your own. Avoid building row objects inside the render path, because that creates new objects on every render.

## 135: What is a common mistake with dates in HeroUI date components?

The mistake is passing a JavaScript `Date` where the component expects an `@internationalized/date` value such as `CalendarDate`. The components model dates without time zones, so a `Date` with a time part can shift the selected day when it is converted. Convert at the boundary: store the date as a string, parse it with the matching `@internationalized/date` helper, and format it for display.

## 136: How do you support right-to-left layouts?

Set `dir="rtl"` on `<html>` when the locale is right to left, which the frameworks guide does with `isRTL(lang)`. The components read the direction from React Aria, and Tailwind's logical classes such as `ms-*` and `me-*` mirror spacing. Icons that show direction, such as arrows, may need a `rtl:` variant so they point the right way.

## 137: Can you nest overlays, such as a Modal opened from a Drawer?

The docs show nested sheets, so overlays can stack. Open the inner overlay from a control inside the outer one, and keep each overlay's state separate with its own `useOverlayState`. Close the inner one first when the user presses Escape, which React Aria handles for the topmost overlay. Test the focus return path, because focus should go back to the control that opened the inner overlay.

## 138: How do you keep a controlled Select or Dropdown in sync with app state?

Hold the value in your own state and update it from the component's change handler, the same way the docs do for `TextField` and `CheckboxGroup`, which use `value` and `onChange`. Check the select page for that component's value prop before you write the code. For a Dropdown, the action handler runs when the user picks an item, so you keep the list of items in state if the menu changes. Avoid keeping a copy of the value in two places.

## 139: How would you design a component library on top of HeroUI for a company?

Keep HeroUI as the base layer, and wrap the parts your product uses in your own components with the company's names and defaults. Put the brand colors and radius into the theme tokens, not into each component. Document which variants to use for each action type, so the team picks `primary`, `secondary` or `danger` the same way. Review the wrappers when HeroUI releases a new minor version.

```tsx
import { Button } from "@heroui/react";
import type { ComponentProps } from "react";

type ActionProps = ComponentProps<typeof Button>;

export function DangerAction(props: ActionProps) {
  return <Button variant="danger" {...props} />;
}
```

## 140: How do you check which HeroUI version the project actually uses?

Read the installed version from `package.json` and from `node_modules/@heroui/react/package.json`, because the range in `package.json` can resolve to a later patch. The package also ships its docs folder with the matching version, so the component pages in the install match the code. Compare that version with the version your docs or AI tools use before you copy an example.

```bash
npm ls @heroui/react @heroui/styles
```

## 141: How do you give an AI coding agent correct HeroUI v3 context?

HeroUI's CLI has an `agents-md` command. It writes an index of the v3 docs into a markdown file, such as `AGENTS.md`, and the `--react`, `--native` or `--migration` flags choose the content. The CLI guide also lists `llms.txt` and an MCP server as options. Use the index so the agent reads v3 pages, because many v2 examples are online and do not work on v3.

```bash
heroui agents-md --react --output AGENTS.md
```

## 142: Why does the package ship docs inside it?

The docs folder in the package matches the installed version, so an agent or developer can read the exact component page for the code in the project. The guides warn that you should read the page for a component before you use it and not rely on v2 knowledge. Reading the shipped docs avoids a mismatch between an online page and the version in the lockfile.

## 143: What causes "Element type is invalid" errors after a migration?

That error usually means a component is `undefined` at render time. After a v2 to v3 move, the common cause is an import of a removed or renamed name, such as `Divider`, `NumberInput` or `Navbar`. Check the import against the v3 exports and replace it with the new name or with HTML. Run the type checker, because it reports missing exports before the page renders.

## 144: Why might Tailwind classes from HeroUI examples not appear in your build?

Tailwind v4 generates only the classes it finds in your source files. If you build class names from strings at runtime, such as `text-${color}`, Tailwind cannot see them and does not generate the CSS. Write full class names in the source, or map a value to a complete class string. This is a common reason an example works in the docs but not in your project.

```tsx
const tone = {
  primary: "text-accent",
  danger: "text-danger",
} as const;

export function Label({
  kind,
  children,
}: {
  kind: keyof typeof tone;
  children: string;
}) {
  return <span className={tone[kind]}>{children}</span>;
}
```

## 145: What is a safe way to show an async form submit with HeroUI?

Use `isPending` on the submit button, disable the form while the request runs, and show the server result with a `toast()`. Disable the submit path inside the handler too, so a double click does not send two requests. Handle the error case by setting `isInvalid` on the field that failed and by showing the message in `FieldError`.

```tsx
"use client";

import { Button, Form, Input, Label, TextField, toast } from "@heroui/react";
import { useState } from "react";

export function InviteForm() {
  const [pending, setPending] = useState(false);

  async function onSubmit(e: React.FormEvent<HTMLFormElement>) {
    e.preventDefault();
    setPending(true);
    const res = await fetch("/api/invite", {
      method: "POST",
      body: new FormData(e.currentTarget),
    });
    setPending(false);
    toast(res.ok ? "Invite sent" : "Could not send invite");
  }

  return (
    <Form className="flex w-80 flex-col gap-4" onSubmit={onSubmit}>
      <TextField isRequired name="email" type="email">
        <Label>Email</Label>
        <Input />
      </TextField>
      <Button isPending={pending} type="submit">
        Send invite
      </Button>
    </Form>
  );
}
```

## 146: How do you audit HeroUI pages for accessibility?

Run an automated checker such as axe on each page, then test the keyboard path by hand for every overlay and menu. Check that each icon-only button has a label, each table and list group has a name, and each field has a visible label. HeroUI gives correct roles through React Aria, so most failures come from your markup, such as a missing name or a custom element that replaces a component.

## 147: Why does HeroUI expose the variant functions from @heroui/styles?

The variant functions, such as `buttonVariants`, return the class string for a given variant and size. They let you apply the design to any element, including framework links, without rendering the HeroUI component. This is the architecture that makes the styles usable outside React. The cost is that the variant function gives you no behavior, so you must add the keyboard and ARIA parts yourself.

## 148: Why does HeroUI use semantic variants instead of color names?

A semantic variant such as `primary` or `danger` says what the action does. A color name such as `blue` says how it looks, and it breaks when the brand color changes. Semantic names let a theme map `primary` to any color, and they keep the meaning in the code. Review the variant choice in code review, because a `danger` button should always mean a destructive action.

```tsx
import { Button } from "@heroui/react";

export function DeleteAccount() {
  return <Button variant="danger">Delete account</Button>;
}
```

## 149: How do you debug a HeroUI style that does not apply?

Check the import order in the CSS file first, because Tailwind must come before `@heroui/styles`. Then inspect the element in the browser and see which class wins and whether a CSS variable is set. If you used a custom class, confirm that Tailwind generated it by searching the built CSS. Remove the override and reapply it one step at a time to find the rule that conflicts.

## 150: How would you plan a move from NextUI v2 to HeroUI v3 for a team with a deadline?

Start by inventorying the components, hooks, variants and token names the app uses, and run the codemod on a branch to handle the package and API renames. Upgrade React to 19 and move the component code in small areas, with typecheck and lint as the gate, because the app cannot coexist on v2 and v3. Switch the packages, remove the provider and the Tailwind plugin, and fix the visual differences screen by screen. Use the migration guide as the checklist, and keep the release behind a staging check until the team has reviewed every page.
