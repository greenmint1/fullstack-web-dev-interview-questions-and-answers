# daisyUI Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 interview questions and answers about daisyUI: 50 easy, 50 moderate and 50 advanced. The answers target daisyUI 5.8.3 with Tailwind CSS v4. daisyUI is a CSS-only Tailwind plugin, so the React examples use plain `className` strings, not component imports. Where a React wrapper library is discussed, the answers say what its status is.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is daisyUI and how does it differ from a React component library?](#1-what-is-daisyui-and-how-does-it-differ-from-a-react-component-library)
- [2: Is daisyUI a React library?](#2-is-daisyui-a-react-library)
- [3: What does daisyUI need to work?](#3-what-does-daisyui-need-to-work)
- [4: How do you install daisyUI with Tailwind CSS v4?](#4-how-do-you-install-daisyui-with-tailwind-css-v4)
- [5: How do you enable daisyUI in a Tailwind v4 CSS file?](#5-how-do-you-enable-daisyui-in-a-tailwind-v4-css-file)
- [6: What is the class naming pattern in daisyUI?](#6-what-is-the-class-naming-pattern-in-daisyui)
- [7: How do you render a daisyUI button in React?](#7-how-do-you-render-a-daisyui-button-in-react)
- [8: What does btn-primary do?](#8-what-does-btn-primary-do)
- [9: Which button sizes and shapes does daisyUI offer?](#9-which-button-sizes-and-shapes-does-daisyui-offer)
- [10: What are the button style variants btn-outline, btn-ghost, btn-soft and btn-link?](#10-what-are-the-button-style-variants-btn-outline-btn-ghost-btn-soft-and-btn-link)
- [11: How do you set a theme in daisyUI?](#11-how-do-you-set-a-theme-in-daisyui)
- [12: Which themes ship with daisyUI 5?](#12-which-themes-ship-with-daisyui-5)
- [13: What is the default theme and how is it set in daisyUI 5?](#13-what-is-the-default-theme-and-how-is-it-set-in-daisyui-5)
- [14: What are the semantic color names in daisyUI?](#14-what-are-the-semantic-color-names-in-daisyui)
- [15: How do you show a badge in React?](#15-how-do-you-show-a-badge-in-react)
- [16: How do you build a card in JSX?](#16-how-do-you-build-a-card-in-jsx)
- [17: How do you build a text input with daisyUI?](#17-how-do-you-build-a-text-input-with-daisyui)
- [18: How do you build a select dropdown?](#18-how-do-you-build-a-select-dropdown)
- [19: What are fieldset and legend used for in daisyUI forms?](#19-what-are-fieldset-and-legend-used-for-in-daisyui-forms)
- [20: What is the label class for?](#20-what-is-the-label-class-for)
- [21: How do you show an alert in React?](#21-how-do-you-show-an-alert-in-react)
- [22: How do you show a loading spinner?](#22-how-do-you-show-a-loading-spinner)
- [23: What is a toggle in daisyUI?](#23-what-is-a-toggle-in-daisyui)
- [24: How do checkboxes and radio buttons work in daisyUI?](#24-how-do-checkboxes-and-radio-buttons-work-in-daisyui)
- [25: What is a range slider in daisyUI?](#25-what-is-a-range-slider-in-daisyui)
- [26: How do you show progress in daisyUI?](#26-how-do-you-show-progress-in-daisyui)
- [27: How do you build a navbar layout in daisyUI?](#27-how-do-you-build-a-navbar-layout-in-daisyui)
- [28: What is the menu component?](#28-what-is-the-menu-component)
- [29: How do you build tabs in daisyUI?](#29-how-do-you-build-tabs-in-daisyui)
- [30: What is join used for?](#30-what-is-join-used-for)
- [31: What is the kbd component?](#31-what-is-the-kbd-component)
- [32: What is the divider component?](#32-what-is-the-divider-component)
- [33: What are the stat and stats components?](#33-what-are-the-stat-and-stats-components)
- [34: How do you make an avatar in daisyUI?](#34-how-do-you-make-an-avatar-in-daisyui)
- [35: How do you show a tooltip in daisyUI?](#35-how-do-you-show-a-tooltip-in-daisyui)
- [36: How do you mix daisyUI classes with Tailwind utility classes?](#36-how-do-you-mix-daisyui-classes-with-tailwind-utility-classes)
- [37: How do you add conditional classes in React?](#37-how-do-you-add-conditional-classes-in-react)
- [38: How do you use daisyUI theme colors with Tailwind utilities?](#38-how-do-you-use-daisyui-theme-colors-with-tailwind-utilities)
- [39: What is the skeleton component?](#39-what-is-the-skeleton-component)
- [40: How do you style a table in daisyUI?](#40-how-do-you-style-a-table-in-daisyui)
- [41: What is the steps component?](#41-what-is-the-steps-component)
- [42: What is the breadcrumbs component?](#42-what-is-the-breadcrumbs-component)
- [43: What is the footer component?](#43-what-is-the-footer-component)
- [44: What is the hero component?](#44-what-is-the-hero-component)
- [45: How do you show a toast in daisyUI?](#45-how-do-you-show-a-toast-in-daisyui)
- [46: What are the badge variants badge-outline and badge-soft?](#46-what-are-the-badge-variants-badge-outline-and-badge-soft)
- [47: What are the card border variants card-border and card-dash?](#47-what-are-the-card-border-variants-card-border-and-card-dash)
- [48: What does the rating component do?](#48-what-does-the-rating-component-do)
- [49: Which size modifiers do most daisyUI components share?](#49-which-size-modifiers-do-most-daisyui-components-share)
- [50: What is the swap component?](#50-what-is-the-swap-component)

### Moderate Questions (51-100)

- [51: How do you configure daisyUI themes in a Tailwind v4 project?](#51-how-do-you-configure-daisyui-themes-in-a-tailwind-v4-project)
- [52: How do you make dark mode follow the OS setting?](#52-how-do-you-make-dark-mode-follow-the-os-setting)
- [53: How do you define a custom theme in daisyUI 5?](#53-how-do-you-define-a-custom-theme-in-daisyui-5)
- [54: What are the theme CSS variables in daisyUI 5?](#54-what-are-the-theme-css-variables-in-daisyui-5)
- [55: How do you use theme variables directly in CSS or inline styles?](#55-how-do-you-use-theme-variables-directly-in-css-or-inline-styles)
- [56: How do you build a theme switcher in React with the theme-controller class?](#56-how-do-you-build-a-theme-switcher-in-react-with-the-theme-controller-class)
- [57: How do you store the theme choice with React state and localStorage?](#57-how-do-you-store-the-theme-choice-with-react-state-and-localstorage)
- [58: How do you avoid a theme flash with Next.js server rendering?](#58-how-do-you-avoid-a-theme-flash-with-nextjs-server-rendering)
- [59: What does the prefix option do?](#59-what-does-the-prefix-option-do)
- [60: How do include and exclude reduce CSS size?](#60-how-do-include-and-exclude-reduce-css-size)
- [61: What does the root option do?](#61-what-does-the-root-option-do)
- [62: What changed in the install steps from daisyUI 4 to daisyUI 5?](#62-what-changed-in-the-install-steps-from-daisyui-4-to-daisyui-5)
- [63: What are the daisyUI 4 to 5 changes for card classes?](#63-what-are-the-daisyui-4-to-5-changes-for-card-classes)
- [64: What are the daisyUI 4 to 5 changes for tabs?](#64-what-are-the-daisyui-4-to-5-changes-for-tabs)
- [65: Why were the input-bordered, select-bordered and textarea-bordered classes removed?](#65-why-were-the-input-bordered-select-bordered-and-textarea-bordered-classes-removed)
- [66: What replaces btn-group and input-group in daisyUI 5?](#66-what-replaces-btn-group-and-input-group-in-daisyui-5)
- [67: What replaces form-control, label-text and label-text-alt in daisyUI 5?](#67-what-replaces-form-control-label-text-and-label-text-alt-in-daisyui-5)
- [68: How do the menu item state classes change in daisyUI 5?](#68-how-do-the-menu-item-state-classes-change-in-daisyui-5)
- [69: What is the dock component and what replaced bottom-nav?](#69-what-is-the-dock-component-and-what-replaced-bottom-nav)
- [70: How do you use a native <dialog> with the daisyUI modal class?](#70-how-do-you-use-a-native-dialog-with-the-daisyui-modal-class)
- [71: How do you close a daisyUI modal with a form?](#71-how-do-you-close-a-daisyui-modal-with-a-form)
- [72: How do you open a daisyUI modal from React state?](#72-how-do-you-open-a-daisyui-modal-from-react-state)
- [73: How does the popover attribute relate to daisyUI dropdowns and modals?](#73-how-does-the-popover-attribute-relate-to-daisyui-dropdowns-and-modals)
- [74: How do you build a dropdown in React with daisyUI?](#74-how-do-you-build-a-dropdown-in-react-with-daisyui)
- [75: How do you build a drawer layout in React?](#75-how-do-you-build-a-drawer-layout-in-react)
- [76: How do you build a collapse or accordion in React?](#76-how-do-you-build-a-collapse-or-accordion-in-react)
- [77: How do you show a stack of toast messages in React?](#77-how-do-you-show-a-stack-of-toast-messages-in-react)
- [78: How do you build a responsive navbar with a mobile menu in daisyUI?](#78-how-do-you-build-a-responsive-navbar-with-a-mobile-menu-in-daisyui)
- [79: How do you connect a daisyUI form to react-hook-form?](#79-how-do-you-connect-a-daisyui-form-to-react-hook-form)
- [80: How do you show validation state with daisyUI?](#80-how-do-you-show-validation-state-with-daisyui)
- [81: How do you make a join layout responsive?](#81-how-do-you-make-a-join-layout-responsive)
- [82: How should loading and disabled states work on a daisyUI button?](#82-how-should-loading-and-disabled-states-work-on-a-daisyui-button)
- [83: How do you use the swap component as a toggle icon in React?](#83-how-do-you-use-the-swap-component-as-a-toggle-icon-in-react)
- [84: How do you build pagination with daisyUI in React?](#84-how-do-you-build-pagination-with-daisyui-in-react)
- [85: How do you build a wizard with the steps component in React?](#85-how-do-you-build-a-wizard-with-the-steps-component-in-react)
- [86: How do you make daisyUI tabs accessible in React?](#86-how-do-you-make-daisyui-tabs-accessible-in-react)
- [87: How do you use the countdown and stat components with React state?](#87-how-do-you-use-the-countdown-and-stat-components-with-react-state)
- [88: How do you use daisyUI variants like is-drawer-open in Tailwind v4?](#88-how-do-you-use-daisyui-variants-like-is-drawer-open-in-tailwind-v4)
- [89: How do you set up daisyUI in a Next.js App Router project?](#89-how-do-you-set-up-daisyui-in-a-nextjs-app-router-project)
- [90: How do you set up daisyUI in a Vite and React project?](#90-how-do-you-set-up-daisyui-in-a-vite-and-react-project)
- [91: How do you test React components that use daisyUI classes?](#91-how-do-you-test-react-components-that-use-daisyui-classes)
- [92: How do you debug a daisyUI style that does not apply?](#92-how-do-you-debug-a-daisyui-style-that-does-not-apply)
- [93: Why does a daisyUI class not apply when a Tailwind v4 project is missing @plugin?](#93-why-does-a-daisyui-class-not-apply-when-a-tailwind-v4-project-is-missing-plugin)
- [94: How do you make a responsive table in daisyUI?](#94-how-do-you-make-a-responsive-table-in-daisyui)
- [95: How do you show a chat conversation with daisyUI chat bubbles?](#95-how-do-you-show-a-chat-conversation-with-daisyui-chat-bubbles)
- [96: How do you show a notification count with the indicator component?](#96-how-do-you-show-a-notification-count-with-the-indicator-component)
- [97: How do you handle dark mode with the Tailwind dark: variant compared with daisyUI themes?](#97-how-do-you-handle-dark-mode-with-the-tailwind-dark-variant-compared-with-daisyui-themes)
- [98: How do you build a file input with daisyUI in React?](#98-how-do-you-build-a-file-input-with-daisyui-in-react)
- [99: How do you use the rating component with React state?](#99-how-do-you-use-the-rating-component-with-react-state)
- [100: How do you show a loading skeleton that matches a card layout?](#100-how-do-you-show-a-loading-skeleton-that-matches-a-card-layout)

### Advanced Questions (101-150)

- [101: How does daisyUI generate its CSS?](#101-how-does-daisyui-generate-its-css)
- [102: How does the Tailwind layer order affect daisyUI overrides?](#102-how-does-the-tailwind-layer-order-affect-daisyui-overrides)
- [103: Why does daisyUI use CSS custom properties for theming?](#103-why-does-daisyui-use-css-custom-properties-for-theming)
- [104: How does the theme-controller :has() selector work, and what are its limits?](#104-how-does-the-theme-controller-has-selector-work-and-what-are-its-limits)
- [105: What browser features does daisyUI 5 depend on?](#105-what-browser-features-does-daisyui-5-depend-on)
- [106: How does the dropdown use CSS anchor positioning, and where can it fail?](#106-how-does-the-dropdown-use-css-anchor-positioning-and-where-can-it-fail)
- [107: How does the modal use transitions and @starting-style?](#107-how-does-the-modal-use-transitions-and-starting-style)
- [108: How do you respect prefers-reduced-motion with daisyUI?](#108-how-do-you-respect-prefers-reduced-motion-with-daisyui)
- [109: What are the accessibility limits of daisyUI?](#109-what-are-the-accessibility-limits-of-daisyui)
- [110: How do you add focus trapping to a daisyUI modal in React?](#110-how-do-you-add-focus-trapping-to-a-daisyui-modal-in-react)
- [111: How do you make a daisyUI tabs component keyboard accessible?](#111-how-do-you-make-a-daisyui-tabs-component-keyboard-accessible)
- [112: How do you make a daisyUI dropdown keyboard accessible?](#112-how-do-you-make-a-daisyui-dropdown-keyboard-accessible)
- [113: How do you check color contrast in a custom daisyUI theme?](#113-how-do-you-check-color-contrast-in-a-custom-daisyui-theme)
- [114: Why do the -content color tokens matter for readability?](#114-why-do-the--content-color-tokens-matter-for-readability)
- [115: How do you build a typed React wrapper for a daisyUI button?](#115-how-do-you-build-a-typed-react-wrapper-for-a-daisyui-button)
- [116: How do you build a typed Alert wrapper with class-variance-authority?](#116-how-do-you-build-a-typed-alert-wrapper-with-class-variance-authority)
- [117: How do you build a generic Card component with slots?](#117-how-do-you-build-a-generic-card-component-with-slots)
- [118: How do you wrap a native <dialog> in a typed React component?](#118-how-do-you-wrap-a-native-dialog-in-a-typed-react-component)
- [119: How do you build a typed Select wrapper that forwards refs?](#119-how-do-you-build-a-typed-select-wrapper-that-forwards-refs)
- [120: How do refs work for daisyUI wrappers in React 19?](#120-how-do-refs-work-for-daisyui-wrappers-in-react-19)
- [121: What is react-daisyui, and what is its status?](#121-what-is-react-daisyui-and-what-is-its-status)
- [122: What are the trade-offs between react-daisyui and writing daisyUI classes directly?](#122-what-are-the-trade-offs-between-react-daisyui-and-writing-daisyui-classes-directly)
- [123: Why might react-daisyui not work with daisyUI 5 out of the box?](#123-why-might-react-daisyui-not-work-with-daisyui-5-out-of-the-box)
- [124: How do you reduce daisyUI CSS size in a production build?](#124-how-do-you-reduce-daisyui-css-size-in-a-production-build)
- [125: How do you measure the impact of daisyUI on your bundle?](#125-how-do-you-measure-the-impact-of-daisyui-on-your-bundle)
- [126: How does the prefix option help in a micro-frontend setup?](#126-how-does-the-prefix-option-help-in-a-micro-frontend-setup)
- [127: How do you share a custom daisyUI theme across several apps?](#127-how-do-you-share-a-custom-daisyui-theme-across-several-apps)
- [128: How do you avoid a theme flash without using cookies?](#128-how-do-you-avoid-a-theme-flash-without-using-cookies)
- [129: How do you override daisyUI styles safely?](#129-how-do-you-override-daisyui-styles-safely)
- [130: How does Tailwind v4's @source affect daisyUI class scanning in a monorepo?](#130-how-does-tailwind-v4s-source-affect-daisyui-class-scanning-in-a-monorepo)
- [131: How do you make sure Tailwind scans React component files for daisyUI classes?](#131-how-do-you-make-sure-tailwind-scans-react-component-files-for-daisyui-classes)
- [132: Why do dynamic class names built from template strings break, and how do you fix them?](#132-why-do-dynamic-class-names-built-from-template-strings-break-and-how-do-you-fix-them)
- [133: How do you migrate a daisyUI 4 project that uses Tailwind v3 to daisyUI 5?](#133-how-do-you-migrate-a-daisyui-4-project-that-uses-tailwind-v3-to-daisyui-5)
- [134: How do you handle SSR hydration with data-theme on <html>?](#134-how-do-you-handle-ssr-hydration-with-data-theme-on-html)
- [135: How do toast containers and portals interact?](#135-how-do-toast-containers-and-portals-interact)
- [136: Can daisyUI components be used in React Server Components?](#136-can-daisyui-components-be-used-in-react-server-components)
- [137: How do you prevent layout shift with daisyUI skeletons?](#137-how-do-you-prevent-layout-shift-with-daisyui-skeletons)
- [138: What are the performance costs of many daisyUI components in a long list?](#138-what-are-the-performance-costs-of-many-daisyui-components-in-a-long-list)
- [139: How do you build a design token layer on top of daisyUI themes?](#139-how-do-you-build-a-design-token-layer-on-top-of-daisyui-themes)
- [140: How do you handle right-to-left layouts with daisyUI?](#140-how-do-you-handle-right-to-left-layouts-with-daisyui)
- [141: How do you support forced-colors and high-contrast modes?](#141-how-do-you-support-forced-colors-and-high-contrast-modes)
- [142: When should you choose daisyUI over a headless accessibility library like Radix?](#142-when-should-you-choose-daisyui-over-a-headless-accessibility-library-like-radix)
- [143: How do you test daisyUI visual changes?](#143-how-do-you-test-daisyui-visual-changes)
- [144: How does the daisyUI validator class work with native form validation?](#144-how-does-the-daisyui-validator-class-work-with-native-form-validation)
- [145: How do you use several daisyUI themes on one page?](#145-how-do-you-use-several-daisyui-themes-on-one-page)
- [146: Scenario: a designer asks for a brand theme. How do you build it?](#146-scenario-a-designer-asks-for-a-brand-theme-how-do-you-build-it)
- [147: Scenario: a team has 300 components on daisyUI 4. How do you plan the migration?](#147-scenario-a-team-has-300-components-on-daisyui-4-how-do-you-plan-the-migration)
- [148: Scenario: a Next.js app has a dark mode flash on every page load. How do you fix it?](#148-scenario-a-nextjs-app-has-a-dark-mode-flash-on-every-page-load-how-do-you-fix-it)
- [149: Scenario: a team wants a shared component library built on daisyUI. What design decisions matter?](#149-scenario-a-team-wants-a-shared-component-library-built-on-daisyui-what-design-decisions-matter)
- [150: Scenario: when is daisyUI the wrong choice for a project?](#150-scenario-when-is-daisyui-the-wrong-choice-for-a-project)

---

# Easy Questions (1-50)

## 1: What is daisyUI and how does it differ from a React component library?

daisyUI is a component library for Tailwind CSS. It adds named classes such as `btn`, `card` and `badge` through a Tailwind plugin, and it ships only CSS. A React component library like MUI ships JavaScript components with props and state. With daisyUI you write the markup yourself and apply the classes to plain HTML elements.

```tsx
export function SaveButton() {
  return <button className="btn btn-primary">Save</button>;
}
```

## 2: Is daisyUI a React library?

No. daisyUI has no React code, no components to import and no runtime JavaScript for the UI. It works in any framework that renders HTML, including React, Vue, Svelte and plain HTML. React code only uses it by putting its class names in `className`. Any behavior, such as opening a menu or managing focus, has to come from your React code or from native HTML.

## 3: What does daisyUI need to work?

daisyUI 5 is a plugin for Tailwind CSS v4. It does not work as a standalone stylesheet, because its component styles read Tailwind's theme tokens and use Tailwind's `@layer` setup. daisyUI 5 is not compatible with Tailwind v3 configuration files. If a project still uses Tailwind v3, it has to be upgraded first or it has to stay on daisyUI 4.

## 4: How do you install daisyUI with Tailwind CSS v4?

Install both packages, then load them in your main CSS file. Tailwind v4 does not use a `tailwind.config.js` file for plugins.

```bash
npm i -D tailwindcss @tailwindcss/vite daisyui@latest
```

The Vite setup adds the Tailwind plugin to `vite.config.ts`. The CSS file then imports Tailwind and the daisyUI plugin, as shown in the next question.

## 5: How do you enable daisyUI in a Tailwind v4 CSS file?

Add the plugin with `@plugin` below the Tailwind import. The directive is a CSS feature, so it goes in the stylesheet and not in a JavaScript config.

```css
/* src/index.css */
@import "tailwindcss";
@plugin "daisyui";
```

Import this file once at the root of the React app, for example in `src/main.tsx`.

```tsx
import "./index.css";
```

## 6: What is the class naming pattern in daisyUI?

Each component has a base class, such as `btn`, and modifier classes that extend it. Modifiers follow the pattern `<component>-<modifier>`, such as `btn-primary`, `btn-lg` or `btn-outline`. You can combine several modifiers on one element. Because the names are plain strings, a modifier that does not exist fails silently and produces no styles, so the names must be checked against the docs or the CSS.

```tsx
<button className="btn btn-outline btn-secondary btn-lg">Continue</button>
```

## 7: How do you render a daisyUI button in React?

Use a native `<button>` and put the classes in `className`. daisyUI does not add a React `Button` component, so state, loading and disabled behavior come from React and native attributes.

```tsx
type SubmitProps = { pending: boolean };

export function Submit({ pending }: SubmitProps) {
  return (
    <button type="submit" className="btn btn-primary" disabled={pending}>
      {pending ? <span className="loading loading-spinner" /> : null}
      Save changes
    </button>
  );
}
```

## 8: What does btn-primary do?

It sets the button background and text color from the theme's `--color-primary` and `--color-primary-content` tokens. It also sets hover and focus states for that color. Changing the active theme changes the color without changing the markup. This is why the theme name matters more than the hex value in daisyUI code.

## 9: Which button sizes and shapes does daisyUI offer?

Sizes are `btn-xs`, `btn-sm`, `btn-md` (default), `btn-lg` and `btn-xl`. Shape modifiers include `btn-wide`, `btn-block` and `btn-circle`. For an icon button, `btn-circle` gives a round button, and a size class sets the diameter.

```tsx
<button className="btn btn-circle btn-ghost btn-sm" aria-label="Close">
  ✕
</button>
```

## 10: What are the button style variants btn-outline, btn-ghost, btn-soft and btn-link?

They change how the button looks while keeping the same color family. `btn-outline` draws a border, `btn-ghost` removes the background until hover, `btn-soft` uses a tinted background and `btn-link` looks like a text link. Each one pairs with a color, so `btn-soft btn-info` is a soft blue button.

## 11: How do you set a theme in daisyUI?

Set the `data-theme` attribute on `<html>` or on any ancestor element. Each theme is a CSS block that defines the color tokens for that attribute value. Setting `data-theme` on a subtree lets one part of the page use a different theme.

```tsx
export function App({ theme }: { theme: string }) {
  return (
    <html lang="en" data-theme={theme}>
      <body className="bg-base-100 text-base-content">{/* page */}</body>
    </html>
  );
}
```

In a real app, set the attribute on `document.documentElement` from React effect code or from the root layout, not from a child component.

## 12: Which themes ship with daisyUI 5?

daisyUI 5 ships more than 30 built-in themes, including `light`, `dark`, `cupcake`, `bumblebee`, `emerald`, `corporate`, `synthwave`, `retro`, `cyberpunk`, `valentine`, `halloween`, `forest`, `aqua`, `dracula`, `nord` and `luxury`. The full list is in the `theme/` folder of the package and on the themes page of the docs. Names are plain strings, so a typo in `data-theme` silently falls back to the default theme.

## 13: What is the default theme and how is it set in daisyUI 5?

By default, the plugin registers `light` as the default theme and `dark` for users whose system prefers dark mode. You change this in the `@plugin` options. The `--default` flag marks the default theme, and `--prefersdark` marks the theme used when the OS prefers dark mode.

```css
@import "tailwindcss";
@plugin "daisyui" {
  themes:
    light --default,
    dark --prefersdark;
}
```

## 14: What are the semantic color names in daisyUI?

The main names are `primary`, `secondary`, `accent`, `neutral`, `info`, `success`, `warning` and `error`. Each has a `-content` partner, such as `primary-content`, which is the text color to use on top of it. There are also surface colors: `base-100`, `base-200`, `base-300` and `base-content`. Using these names instead of raw colors lets the same component adapt to every theme.

## 15: How do you show a badge in React?

Add the `badge` class to a span or other inline element and add a color or style modifier. Badges are for short labels and counts. Keep the text short so the badge fits.

```tsx
<span className="badge badge-success">Paid</span>
<span className="badge badge-outline badge-warning">Pending</span>
```

## 16: How do you build a card in JSX?

A card uses `card` on the outer element, `card-body` for padding, and `card-title` for the heading. An optional `figure` holds an image. Keep the structure semantic too: use `<article>` or `<section>` for the outer element when the content stands on its own.

```tsx
export function ProductCard({ name, price }: { name: string; price: string }) {
  return (
    <article className="card bg-base-100 shadow-sm">
      <div className="card-body">
        <h2 className="card-title">{name}</h2>
        <p>{price}</p>
        <div className="card-actions justify-end">
          <button className="btn btn-primary">Buy</button>
        </div>
      </div>
    </article>
  );
}
```

## 17: How do you build a text input with daisyUI?

Put the `input` class on an `<input>` element and wrap it in a `fieldset` with a `label` for the visible text. In daisyUI 5, inputs have a border by default, so you do not add `input-bordered`. Use `input-ghost` if you want to remove the border.

```tsx
<fieldset className="fieldset">
  <label className="label" htmlFor="email">
    Email
  </label>
  <input
    id="email"
    type="email"
    className="input"
    placeholder="you@example.com"
  />
</fieldset>
```

## 18: How do you build a select dropdown?

Use the `select` class on a native `<select>`. daisyUI styles the native control, so the browser keeps keyboard and screen reader behavior. Do not replace it with a `div` unless you need a custom listbox, in which case you also have to write the ARIA roles yourself.

```tsx
<select className="select" defaultValue="" aria-label="Country">
  <option value="" disabled>
    Pick a country
  </option>
  <option>Georgia</option>
  <option>Portugal</option>
</select>
```

## 19: What are fieldset and legend used for in daisyUI forms?

daisyUI 5 uses the `fieldset` class to group form controls, and `legend` gives the group a visible title. This replaces the older `form-control` wrapper, which daisyUI 5 removed. Because the group is a native `<fieldset>`, screen readers announce the legend when focus enters the group.

```tsx
<fieldset className="fieldset">
  <legend className="fieldset-legend">Billing address</legend>
  <input className="input" placeholder="Street" />
  <p className="label">Used for invoices</p>
</fieldset>
```

## 20: What is the label class for?

The `label` class styles small text next to a form control. It is used for a field label or helper text, and it sits inside a `fieldset`. Pair the visible text with a real `htmlFor` link so the label is announced with the input.

## 21: How do you show an alert in React?

Use the `alert` class with a status modifier such as `alert-info`, `alert-success`, `alert-warning` or `alert-error`. Add `role="alert"` when the message appears after a user action, so screen readers announce it.

```tsx
export function SaveResult({ ok }: { ok: boolean }) {
  return (
    <div
      role="alert"
      className={ok ? "alert alert-success" : "alert alert-error"}
    >
      <span>{ok ? "Saved." : "Could not save. Try again."}</span>
    </div>
  );
}
```

## 22: How do you show a loading spinner?

Add `loading` with a shape modifier. `loading loading-spinner` is the spinner, and other shapes such as `loading-dots` and `loading-ring` are available. The class is purely visual, so add visible text or an `aria-label` for people who use screen readers.

```tsx
<span
  className="loading loading-spinner loading-md"
  role="status"
  aria-label="Loading"
/>
```

## 23: What is a toggle in daisyUI?

A toggle is a checkbox styled as a switch. Use `toggle` on an `<input type="checkbox">` and add a color modifier such as `toggle-primary`. It keeps the native checkbox semantics, so you control its checked state in React as you would any checkbox.

```tsx
const [enabled, setEnabled] = useState(false);

<label className="label cursor-pointer gap-3">
  <span>Email alerts</span>
  <input
    type="checkbox"
    className="toggle toggle-primary"
    checked={enabled}
    onChange={(e) => setEnabled(e.target.checked)}
  />
</label>;
```

## 24: How do checkboxes and radio buttons work in daisyUI?

Use the `checkbox` class on a checkbox input and the `radio` class on a radio input. Both are native inputs with a daisyUI skin, so `name`, `checked`, `onChange` and keyboard behavior work as usual. Group radios with the same `name` attribute, which the browser uses to handle arrow-key selection.

```tsx
<input type="radio" name="plan" className="radio radio-primary" value="free" defaultChecked />
<input type="radio" name="plan" className="radio radio-primary" value="pro" />
```

## 25: What is a range slider in daisyUI?

The `range` class styles a native `<input type="range">`. Pair it with a color modifier such as `range-primary`. Because it is a native control, you read the value from `e.target.value` in React and handle keyboard arrows without extra code.

```tsx
const [volume, setVolume] = useState(40);

<input
  type="range"
  min={0}
  max={100}
  value={volume}
  onChange={(e) => setVolume(Number(e.target.value))}
  className="range range-primary"
  aria-label="Volume"
/>;
```

## 26: How do you show progress in daisyUI?

Use the `progress` class on a native `<progress>` element and set its `value` and `max` attributes. This is the right choice when the value is known. The `radial-progress` class draws a circular version. For unknown progress, use `loading` instead.

```tsx
<progress
  className="progress progress-success w-56"
  value={70}
  max={100}
  aria-label="Upload progress"
/>
```

## 27: How do you build a navbar layout in daisyUI?

Use the `navbar` class on a `<nav>` element with `navbar-start`, `navbar-center` and `navbar-end` for the three regions. Put the logo or brand in `navbar-start`, links in `navbar-center` and actions in `navbar-end`. Use a `menu` inside the navbar for the links.

```tsx
export function SiteNav() {
  return (
    <nav className="navbar bg-base-100 shadow-sm">
      <div className="navbar-start">
        <a className="btn btn-ghost text-xl" href="/">
          Shop
        </a>
      </div>
      <div className="navbar-end">
        <a className="btn btn-primary" href="/cart">
          Cart
        </a>
      </div>
    </nav>
  );
}
```

## 28: What is the menu component?

The `menu` class styles a list of links or buttons. Its items are `li` elements with an `a` or `button` inside. In daisyUI 5, the item state classes are `menu-active`, `menu-focus` and `menu-disabled`. The older `active` and `disabled` item classes were removed in v5.

```tsx
<ul className="menu bg-base-200 rounded-box w-56">
  <li>
    <a className="menu-active" href="/">
      Home
    </a>
  </li>
  <li>
    <a href="/orders">Orders</a>
  </li>
</ul>
```

## 29: How do you build tabs in daisyUI?

Use the `tabs` class on a container, and `tab` on each item. Style modifiers include `tabs-box`, `tabs-border` and `tabs-lift`. In daisyUI 5, the old `tabs-boxed`, `tabs-bordered` and `tabs-lifted` names were renamed. Mark the active item with `tab-active`.

```tsx
<div role="tablist" className="tabs tabs-box">
  <button role="tab" className="tab tab-active" aria-selected="true">
    Details
  </button>
  <button role="tab" className="tab" aria-selected="false">
    Reviews
  </button>
</div>
```

## 30: What is join used for?

`join` groups items so they look like one control, such as a set of buttons or an input with a button attached. Put `join` on the container and `join-item` on each child. daisyUI 5 removed `btn-group` and `input-group`, so `join` replaces both.

```tsx
<div className="join">
  <input className="input join-item" placeholder="Search" />
  <button className="btn btn-primary join-item">Go</button>
</div>
```

## 31: What is the kbd component?

`kbd` styles keyboard shortcuts, such as a key cap. Use it for hints in menus or docs. Use a native `<kbd>` element so screen readers can read the key name.

```tsx
<p>
  Press <kbd className="kbd">Ctrl</kbd> + <kbd className="kbd">K</kbd> to
  search.
</p>
```

## 32: What is the divider component?

`divider` draws a line with optional text in the middle. It works between sections of a card or a menu. daisyUI only draws the line, so it is a visual cue. If the line separates two sections of a page, the markup should also make the break clear, for example with a heading or a `<hr>`.

```tsx
<div className="divider">OR</div>
```

## 33: What are the stat and stats components?

`stats` is a row container. Each `stat` has a `stat-title`, a `stat-value` and an optional `stat-desc`. daisyUI 5 made the `stats` background transparent, so add `bg-base-100` if the group needs a background.

```tsx
<div className="stats bg-base-100 shadow-sm">
  <div className="stat">
    <div className="stat-title">Orders</div>
    <div className="stat-value">1,204</div>
    <div className="stat-desc">+12% this week</div>
  </div>
</div>
```

## 34: How do you make an avatar in daisyUI?

Put `avatar` on a wrapper and add an image or a placeholder inside. Use `avatar-online` or `avatar-offline` for a status dot. Set the size on the wrapper with width and height classes. For a text placeholder, use `avatar-placeholder` with a `bg-*` color and a `div` that holds initials.

```tsx
<div className="avatar avatar-online">
  <div className="w-12 rounded-full">
    <img src="/ana.jpg" alt="Ana Lewis" />
  </div>
</div>
```

## 35: How do you show a tooltip in daisyUI?

Add the `tooltip` class to a wrapper and put the text in the `data-tip` attribute. The tooltip is shown on hover and focus. Because the text is only in a CSS pseudo-element, it is not always read by screen readers, so do not use it as the only label for an icon button.

```tsx
<div className="tooltip" data-tip="Delete item">
  <button className="btn btn-square btn-ghost" aria-label="Delete item">
    🗑
  </button>
</div>
```

## 36: How do you mix daisyUI classes with Tailwind utility classes?

daisyUI component classes and Tailwind utilities can be on the same element. Utilities work as usual, for example `w-full` or `mt-4`. When both set the same property, the order in the CSS decides, and daisyUI component styles are in a lower layer, so a utility usually wins. Use utilities for layout and spacing and daisyUI for the component look.

```tsx
<button className="btn btn-primary w-full mt-4">Checkout</button>
```

## 37: How do you add conditional classes in React?

Use a helper such as `clsx` or `className` expressions. Do not build class names with string concatenation that Tailwind cannot scan, for example `"btn-" + size`. Build the full class names in an object or a switch statement so the complete names appear in the source.

```tsx
import clsx from "clsx";

const sizes = { sm: "btn-sm", lg: "btn-lg" } as const;

export function Action({
  size,
  active,
}: {
  size: "sm" | "lg";
  active: boolean;
}) {
  return (
    <button
      className={clsx("btn btn-primary", sizes[size], active && "btn-active")}
    >
      Go
    </button>
  );
}
```

## 38: How do you use daisyUI theme colors with Tailwind utilities?

daisyUI registers theme colors as Tailwind colors. So classes like `bg-primary`, `text-primary-content`, `bg-base-200` and `border-base-300` work on any element. They read the active theme's CSS variables, so the color changes with `data-theme`.

```tsx
<div className="bg-base-200 text-base-content border border-base-300 p-4 rounded-box">
  Panel that follows the theme
</div>
```

## 39: What is the skeleton component?

`skeleton` draws an animated placeholder block while content loads. It is a plain class on any element with a size. Add it to the element that will be replaced, for example a `div` with a height. It is a visual cue only, so keep a `role="status"` or `aria-busy` on the container if the loading state matters to assistive technology.

```tsx
<div className="flex flex-col gap-4 w-52" aria-busy="true">
  <div className="skeleton h-32 w-full" />
  <div className="skeleton h-4 w-28" />
  <div className="skeleton h-4 w-full" />
</div>
```

## 40: How do you style a table in daisyUI?

Add `table` to a native `<table>`. A wrapper with `overflow-x-auto` makes wide tables scroll on small screens. The row hover effect is no longer a `hover` class in v5, so add a `hover:bg-base-300` class on the rows if you need it.

```tsx
<div className="overflow-x-auto">
  <table className="table">
    <thead>
      <tr>
        <th>Name</th>
        <th>Role</th>
      </tr>
    </thead>
    <tbody>
      <tr className="hover:bg-base-300">
        <td>Ana</td>
        <td>Admin</td>
      </tr>
    </tbody>
  </table>
</div>
```

## 41: What is the steps component?

`steps` shows a sequence of stages, such as a checkout flow. Each `step` can have a color modifier such as `step-primary` to mark it as complete. Use an ordered list in your markup when the steps are a real sequence, and set `aria-current="step"` on the current one.

```tsx
<ul className="steps">
  <li className="step step-primary">Cart</li>
  <li className="step step-primary">Shipping</li>
  <li className="step" aria-current="step">
    Payment
  </li>
</ul>
```

## 42: What is the breadcrumbs component?

`breadcrumbs` renders a trail of links in a horizontal row. Use a `<nav aria-label="Breadcrumb">` wrapper with an `<ol>` of links so the structure is announced correctly. The last item is the current page, so mark it with `aria-current="page"`.

```tsx
<nav aria-label="Breadcrumb" className="breadcrumbs text-sm">
  <ul>
    <li>
      <a href="/">Home</a>
    </li>
    <li>
      <a href="/shop">Shop</a>
    </li>
    <li aria-current="page">Shoes</li>
  </ul>
</nav>
```

## 43: What is the footer component?

`footer` lays out a set of link groups at the bottom of a page. In daisyUI 5, footers are vertical by default. Add `footer-horizontal` at a breakpoint, such as `md:footer-horizontal`, to get a row layout on wider screens.

```tsx
<footer className="footer md:footer-horizontal bg-base-200 p-10">
  <nav>
    <h6 className="footer-title">Services</h6>
    <a className="link link-hover">Branding</a>
  </nav>
</footer>
```

## 44: What is the hero component?

`hero` is a centered block with a large heading and optional text and actions. Use `hero-content` for the inner container. A `hero` can take a background image with an inline style or a utility class. Keep the heading inside a real heading element so the page outline stays correct.

```tsx
<section className="hero min-h-[60vh] bg-base-200">
  <div className="hero-content text-center">
    <div className="max-w-md">
      <h1 className="text-5xl font-bold">Ship faster</h1>
      <p className="py-6">Templates for your next project.</p>
      <button className="btn btn-primary">Get started</button>
    </div>
  </div>
</section>
```

## 45: How do you show a toast in daisyUI?

`toast` is a fixed container for stacked alerts, placed with position modifiers such as `toast-top` and `toast-end`. Put `alert` elements inside it. daisyUI does not manage the timing or the list of messages, so React state has to add and remove the alerts.

```tsx
<div className="toast toast-top toast-end">
  <div className="alert alert-success">
    <span>Saved.</span>
  </div>
</div>
```

## 46: What are the badge variants badge-outline and badge-soft?

`badge-outline` draws a border with no fill. `badge-soft` uses a tinted background with colored text. Both combine with a color, such as `badge-soft badge-success`. Use the soft style for status labels in dense tables and the solid style for counts that need attention.

```tsx
<span className="badge badge-soft badge-info">Beta</span>
```

## 47: What are the card border variants card-border and card-dash?

In daisyUI 5, `card-border` draws a solid border around the card, which replaces the old `card-bordered` class. `card-dash` draws a dashed border. Both are modifiers on the `card` element. Use them when a card needs an outline without a shadow.

```tsx
<div className="card card-border bg-base-100">
  <div className="card-body">
    <p>Outlined card</p>
  </div>
</div>
```

## 48: What does the rating component do?

`rating` shows a set of star inputs. It is built from radio inputs with the class `rating` on a wrapper and `mask mask-star-2` on each input. Use radio inputs for the value so keyboard arrows and form submission work. Give the group a visible or hidden label.

```tsx
<div className="rating rating-md" role="radiogroup" aria-label="Rating">
  {[1, 2, 3, 4, 5].map((n) => (
    <input
      key={n}
      type="radio"
      name="stars"
      className="mask mask-star-2 bg-orange-400"
      aria-label={`${n} stars`}
      value={n}
    />
  ))}
</div>
```

## 49: Which size modifiers do most daisyUI components share?

Many components accept size modifiers such as `xs`, `sm`, `md`, `lg` and `xl`, written as `<component>-<size>`. Examples are `btn-sm`, `input-lg` and `toggle-xs`. Check the component page for the sizes it supports. Without a size modifier, the component uses its default size. Keep sizes consistent across a screen so the layout does not look uneven.

## 50: What is the swap component?

`swap` toggles between two elements, such as a menu icon and a close icon. Add the `swap` class on a label and put the two icons inside. Add a `swap-active` class to show the second element. In practice, a checkbox inside the label controls the state, so the component works without JavaScript.

```tsx
<label className="swap swap-rotate" aria-label="Toggle menu">
  <input type="checkbox" />
  <span className="swap-on">✕</span>
  <span className="swap-off">☰</span>
</label>
```

# Moderate Questions (51-100)

## 51: How do you configure daisyUI themes in a Tailwind v4 project?

Pass a `themes` option to the `@plugin "daisyui"` block in your CSS file. The value is a comma-separated list, and each entry can carry the `--default` or `--prefersdark` flag. This replaces the `daisyui.themes` key in `tailwind.config.js`, which daisyUI 5 does not read.

```css
@import "tailwindcss";
@plugin "daisyui" {
  themes:
    light --default,
    dark --prefersdark,
    cupcake,
    emerald;
}
```

Listing only the themes you use also reduces the CSS size, since each theme is a separate block of variables.

## 52: How do you make dark mode follow the OS setting?

Use the `--prefersdark` flag on the dark theme. The plugin then wraps that theme in a `@media (prefers-color-scheme: dark)` rule for `:root:not([data-theme])`. If the page sets `data-theme` explicitly, that value wins over the OS preference.

```css
@plugin "daisyui" {
  themes:
    light --default,
    dark --prefersdark;
}
```

## 53: How do you define a custom theme in daisyUI 5?

Use a second `@plugin` block with the path `daisyui/theme`. Give it a `name`, mark it with `default` if needed, and set the color tokens as options. Each token is a CSS custom property name without the leading `--` in the option list, in the form `--color-primary` written as `--color-primary: oklch(...)`.

```css
@plugin "daisyui/theme" {
  name: "brand";
  default: true;
  color-scheme: light;
  --color-base-100: oklch(99% 0.005 90);
  --color-base-content: oklch(22% 0.02 260);
  --color-primary: oklch(55% 0.2 262);
  --color-primary-content: oklch(98% 0.01 262);
  --radius-box: 0.75rem;
}
```

Every token that the theme does not set falls back to the base values, so define at least the core colors.

## 54: What are the theme CSS variables in daisyUI 5?

A theme is a set of CSS custom properties on the theme selector. The color tokens are `--color-base-100` to `--color-base-300`, `--color-base-content`, and each semantic color with its `-content` pair. The non-color tokens are `--radius-selector`, `--radius-field`, `--radius-box`, `--size-selector`, `--size-field`, `--border`, `--depth` and `--noise`. Components read these tokens, so changing one token changes every component that uses it.

## 55: How do you use theme variables directly in CSS or inline styles?

Read them with `var()`. This is useful for a canvas, a chart or a third-party widget that needs a raw color. Reading the variable at runtime keeps the color in sync with the active theme.

```tsx
export function Sparkline() {
  return (
    <svg viewBox="0 0 100 20" aria-hidden="true">
      <polyline
        points="0,15 50,5 100,12"
        fill="none"
        stroke="var(--color-primary)"
        strokeWidth={2}
      />
    </svg>
  );
}
```

## 56: How do you build a theme switcher in React with the theme-controller class?

A `theme-controller` input sets the theme with no JavaScript. The `value` of the input must match the theme name. The CSS uses `:has()` to apply the theme when the input is checked. This works well for a simple switcher, but React state is needed if the choice must be saved or read by other code.

```tsx
export function ThemeSwitch() {
  return (
    <label className="swap swap-rotate" aria-label="Toggle dark mode">
      <input type="checkbox" className="theme-controller" value="dark" />
      <span className="swap-off">☀</span>
      <span className="swap-on">☾</span>
    </label>
  );
}
```

## 57: How do you store the theme choice with React state and localStorage?

Keep the theme name in state, write it to `document.documentElement` with `data-theme`, and save it to `localStorage`. Read the saved value in an effect on mount, because `localStorage` does not exist on the server. Guard the read so the first render does not throw when the code runs during SSR.

```tsx
import { useEffect, useState } from "react";

const KEY = "theme";

export function useTheme() {
  const [theme, setTheme] = useState("light");

  useEffect(() => {
    const saved = localStorage.getItem(KEY);
    if (saved) setTheme(saved);
  }, []);

  useEffect(() => {
    document.documentElement.setAttribute("data-theme", theme);
    localStorage.setItem(KEY, theme);
  }, [theme]);

  return { theme, setTheme };
}
```

## 58: How do you avoid a theme flash with Next.js server rendering?

The server does not know the user's saved theme, so it renders the default and the page flashes when the client applies the saved one. Read the theme from a cookie in the root layout and set `data-theme` on `<html>` during the server render. This works because the cookie is sent with the first request.

```tsx
// app/layout.tsx
import { cookies } from "next/headers";

export default async function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  const cookieStore = await cookies();
  const theme = cookieStore.get("theme")?.value ?? "light";

  return (
    <html lang="en" data-theme={theme}>
      <body className="bg-base-100 text-base-content">{children}</body>
    </html>
  );
}
```

## 59: What does the prefix option do?

`prefix` adds a string to every daisyUI class name, for example `prefix: "d-"` turns `btn` into `d-btn`. This avoids collisions when daisyUI is used next to another CSS library or in a micro-frontend. Every class in your markup must then use the prefixed name, including the theme controller class.

```css
@plugin "daisyui" {
  prefix: "d-";
}
```

```tsx
<button className="d-btn d-btn-primary">Save</button>
```

## 60: How do include and exclude reduce CSS size?

`include` keeps only the listed component names, and `exclude` removes the listed names. Use them when the app uses a small set of components. Names are the same as the CSS module names, such as `btn` or `modal`. Excluding a component that the app still uses removes its styles silently, so check the rendered pages after you change the list.

```css
@plugin "daisyui" {
  include: button, card, badge, input, modal;
}
```

## 61: What does the root option do?

`root` changes the selector that theme variables are attached to. The default is `:root`, which means the whole document. Set it to a narrower selector when a theme should only apply inside one part of the page, for example a widget container. In that case the theme-controller selector follows the same root.

```css
@plugin "daisyui" {
  root: ".widget-root";
  themes: light --default;
}
```

## 62: What changed in the install steps from daisyUI 4 to daisyUI 5?

daisyUI 4 was configured in `tailwind.config.js` with `plugins: [require("daisyui")]` and a `daisyui` key for themes. daisyUI 5 requires Tailwind v4, so the setup moves to CSS. Remove the JavaScript config, install `daisyui@latest`, and add `@plugin "daisyui";` below `@import "tailwindcss";`. The Tailwind upgrade tool, `npx @tailwindcss/upgrade`, can handle the Tailwind side of the change.

## 63: What are the daisyUI 4 to 5 changes for card classes?

`card-bordered` was renamed to `card-border`, and `card-compact` was renamed to `card-sm`. The old names no longer apply any style, so a card can look flat after the upgrade with no error in the console. Search the codebase for the old names as part of the migration.

```diff
- <div className="card card-bordered card-compact">
+ <div className="card card-border card-sm">
```

## 64: What are the daisyUI 4 to 5 changes for tabs?

`tabs-bordered` became `tabs-border`, `tabs-lifted` became `tabs-lift`, and `tabs-boxed` became `tabs-box`. The old names are gone in v5, so tabs lose their styling. The rename is a plain search and replace in the markup.

```diff
- <div className="tabs tabs-boxed">
+ <div className="tabs tabs-box">
```

## 65: Why were the input-bordered, select-bordered and textarea-bordered classes removed?

daisyUI 5 draws a border on inputs, selects and textareas by default, so the modifier is no longer needed. The old classes are removed, and `input-ghost`, `select-ghost` and `textarea-ghost` now remove the border when you want a borderless field. Remove the old class names when you upgrade, since they no longer do anything.

```diff
- <input className="input input-bordered w-full max-w-xs" />
+ <input className="input" />
```

## 66: What replaces btn-group and input-group in daisyUI 5?

The `join` class on a container and `join-item` on each child replace both. The container draws the joined layout, and the children take their borders and radii from their position. This is the same pattern for buttons and for an input with a button attached.

```tsx
<div className="join">
  <button className="btn join-item">Left</button>
  <button className="btn join-item">Right</button>
</div>
```

## 67: What replaces form-control, label-text and label-text-alt in daisyUI 5?

daisyUI 5 uses `fieldset` for the group, `legend` or `label` for text, and a plain `label` element for the control label. The `label-text` wrapper is gone, so the text goes directly inside the `label` element. This also makes the markup closer to native form HTML.

```diff
- <div className="form-control">
-   <label className="label"><span className="label-text">Name</span></label>
-   <input className="input input-bordered" />
- </div>
+ <fieldset className="fieldset">
+   <label className="label" htmlFor="name">Name</label>
+   <input id="name" className="input" />
+ </fieldset>
```

## 68: How do the menu item state classes change in daisyUI 5?

The item states are now `menu-active`, `menu-focus` and `menu-disabled`. The old item classes `active`, `focus` and `disabled` were removed from the menu, so an item that uses them loses its state styling. The `disabled` class was also removed in general, so use `aria-disabled="true"` or the `disabled` attribute on the control.

```tsx
<ul className="menu w-56">
  <li>
    <a className="menu-active" aria-current="page" href="/home">
      Home
    </a>
  </li>
  <li>
    <button className="menu-disabled" aria-disabled="true">
      Billing
    </button>
  </li>
</ul>
```

## 69: What is the dock component and what replaced bottom-nav?

`dock` is a fixed bar at the bottom of the screen, used for mobile navigation. It replaces `bottom-nav` in daisyUI 5, and its size classes are `dock-xs` through `dock-lg`, with `dock-active` marking the current item. Use it for three to five primary destinations, and keep the labels visible for accessibility.

```tsx
<div className="dock">
  <button className="dock-active" aria-current="page">
    <span>Home</span>
  </button>
  <button>
    <span>Search</span>
  </button>
</div>
```

## 70: How do you use a native <dialog> with the daisyUI modal class?

The `modal` class styles a native `<dialog>` element, so the browser provides the top layer, the backdrop and the Escape key. Open it with `showModal()` in a ref and close it with `close()`. The `modal-box` class is the visible panel inside the dialog.

```tsx
import { useRef } from "react";

export function ConfirmDialog() {
  const ref = useRef<HTMLDialogElement>(null);

  return (
    <>
      <button
        className="btn btn-error"
        onClick={() => ref.current?.showModal()}
      >
        Delete
      </button>
      <dialog ref={ref} className="modal">
        <div className="modal-box">
          <h3 className="text-lg font-bold">Delete this file?</h3>
          <p className="py-4">This cannot be undone.</p>
          <div className="modal-action">
            <form method="dialog">
              <button className="btn">Cancel</button>
            </form>
          </div>
        </div>
      </dialog>
    </>
  );
}
```

## 71: How do you close a daisyUI modal with a form?

A `<form method="dialog">` inside the dialog closes it when a submit button is pressed. The browser closes the dialog and sets `returnValue` to the button value, so no JavaScript is needed for the close. Read `ref.current.returnValue` in an `onClose` handler when the caller needs the result.

```tsx
<dialog className="modal" onClose={() => console.log("closed")}>
  <div className="modal-box">
    <form method="dialog">
      <button className="btn btn-primary" value="ok">
        OK
      </button>
    </form>
  </div>
</dialog>
```

## 72: How do you open a daisyUI modal from React state?

The `modal-open` class forces the modal visible without calling `showModal()`. This works for a plain `div`, but it skips the native dialog behavior, so the Escape key and focus handling are not set up. Prefer `showModal()` on a `<dialog>`, and use `modal-open` only when the modal must stay in the DOM with a fixed state.

```tsx
<div
  className={isOpen ? "modal modal-open" : "modal"}
  role="dialog"
  aria-modal="true"
>
  <div className="modal-box">{/* content */}</div>
</div>
```

## 73: How does the popover attribute relate to daisyUI dropdowns and modals?

daisyUI 5 styles elements that have the HTML `popover` attribute. A modal, for example, has `[popover]` and `:popover-open` rules in the CSS. Using the native `popover` attribute with `popovertarget` gives you light dismiss and top-layer placement without JavaScript. Check the browser support you need, because the Popover API is newer than the rest of the page.

```tsx
<button popoverTarget="menu-panel" className="btn">Menu</button>
<ul id="menu-panel" popover="auto" className="menu bg-base-100 rounded-box w-56 shadow-sm">
  <li><a href="/profile">Profile</a></li>
</ul>
```

## 74: How do you build a dropdown in React with daisyUI?

The `dropdown` class wraps a trigger and a `dropdown-content` panel. The panel shows when the trigger has focus or when the dropdown is marked open. Set `tabIndex` on the trigger so a click focuses it. For a menu with interactive controls, the popover pattern in the previous answer is more reliable than focus alone.

```tsx
<div className="dropdown">
  <div tabIndex={0} role="button" className="btn m-1">
    Options
  </div>
  <ul
    tabIndex={0}
    className="dropdown-content menu bg-base-100 rounded-box z-10 w-52 p-2 shadow-sm"
  >
    <li>
      <a>Edit</a>
    </li>
    <li>
      <a>Delete</a>
    </li>
  </ul>
</div>
```

## 75: How do you build a drawer layout in React?

The drawer uses a hidden checkbox, `drawer-toggle`, plus `drawer-content` and `drawer-side` siblings. Checking the box opens the side panel. The variants `is-drawer-open` and `is-drawer-close` (Tailwind variants registered by daisyUI) let utilities react to the state without JavaScript.

```tsx
<div className="drawer lg:drawer-open">
  <input id="nav-drawer" type="checkbox" className="drawer-toggle" />
  <div className="drawer-content">
    <label
      htmlFor="nav-drawer"
      className="btn btn-primary drawer-button lg:hidden"
    >
      Menu
    </label>
    <main>{/* page */}</main>
  </div>
  <div className="drawer-side">
    <label
      htmlFor="nav-drawer"
      aria-label="Close menu"
      className="drawer-overlay"
    />
    <ul className="menu bg-base-200 min-h-full w-64 p-4">
      <li>
        <a>Home</a>
      </li>
    </ul>
  </div>
</div>
```

## 76: How do you build a collapse or accordion in React?

The `collapse` class wraps a title and content. Use a `collapse-arrow` or `collapse-plus` modifier for the indicator. Put `collapse-open` on the element to force it open from React state, or use a native `<details>` element, which opens with no JavaScript.

```tsx
export function FaqItem({
  question,
  answer,
}: {
  question: string;
  answer: string;
}) {
  return (
    <details className="collapse collapse-arrow bg-base-200">
      <summary className="collapse-title font-medium">{question}</summary>
      <div className="collapse-content text-sm">{answer}</div>
    </details>
  );
}
```

## 77: How do you show a stack of toast messages in React?

Keep the messages in a list in React state, and render one `alert` per message inside a single `toast` container. Remove each message with a timer in an effect, and clean up the timer when the component unmounts. daisyUI only positions the container, so all timing and queuing is your code.

```tsx
import { useEffect, useState } from "react";

type Msg = { id: number; text: string };

export function Toasts({
  items,
  onDone,
}: {
  items: Msg[];
  onDone: (id: number) => void;
}) {
  useEffect(() => {
    const timers = items.map((m) => setTimeout(() => onDone(m.id), 4000));
    return () => timers.forEach(clearTimeout);
  }, [items, onDone]);

  return (
    <div className="toast toast-end toast-bottom" role="status">
      {items.map((m) => (
        <div key={m.id} className="alert alert-info">
          <span>{m.text}</span>
        </div>
      ))}
    </div>
  );
}
```

## 78: How do you build a responsive navbar with a mobile menu in daisyUI?

Use a `dropdown` on small screens and show the full links at `lg` and above with `hidden lg:flex`. The menu trigger is a button with `aria-label`, and the mobile links live inside `dropdown-content`. This keeps the markup simple, but the mobile dropdown needs keyboard checks because focus behavior depends on the trigger being focusable.

```tsx
export function ResponsiveNav() {
  return (
    <nav className="navbar bg-base-100">
      <div className="navbar-start">
        <div className="dropdown lg:hidden">
          <div
            tabIndex={0}
            role="button"
            className="btn btn-ghost"
            aria-label="Open menu"
          >
            ☰
          </div>
          <ul
            tabIndex={0}
            className="menu dropdown-content bg-base-100 rounded-box z-10 w-52 p-2 shadow"
          >
            <li>
              <a href="/shop">Shop</a>
            </li>
            <li>
              <a href="/about">About</a>
            </li>
          </ul>
        </div>
      </div>
      <div className="navbar-center hidden lg:flex">
        <ul className="menu menu-horizontal px-1">
          <li>
            <a href="/shop">Shop</a>
          </li>
          <li>
            <a href="/about">About</a>
          </li>
        </ul>
      </div>
    </nav>
  );
}
```

## 79: How do you connect a daisyUI form to react-hook-form?

Use the same `input`, `select` and `fieldset` classes with the `register` props. Read the error from `formState.errors` and show it with the `input-error` class and a `label` message. Keep the error text linked to the input with `aria-describedby`, so screen readers announce it.

```tsx
import { useForm } from "react-hook-form";

type FormValues = { email: string };

export function EmailForm() {
  const {
    register,
    handleSubmit,
    formState: { errors },
  } = useForm<FormValues>();

  return (
    <form onSubmit={handleSubmit((v) => console.log(v))}>
      <fieldset className="fieldset">
        <label className="label" htmlFor="email">
          Email
        </label>
        <input
          id="email"
          className={errors.email ? "input input-error" : "input"}
          aria-invalid={Boolean(errors.email)}
          aria-describedby={errors.email ? "email-error" : undefined}
          {...register("email", { required: "Email is required" })}
        />
        {errors.email && (
          <p id="email-error" className="label text-error">
            {errors.email.message}
          </p>
        )}
      </fieldset>
      <button className="btn btn-primary mt-4" type="submit">
        Send
      </button>
    </form>
  );
}
```

## 80: How do you show validation state with daisyUI?

Use the `input-error`, `input-success` or `input-warning` classes on the field. daisyUI 5 also has a `validator` class that works with native constraint validation, so the browser's `:invalid` state drives the look. Pair `validator` with `validator-hint` to show the message only when the field is invalid.

```tsx
<fieldset className="fieldset">
  <label className="label" htmlFor="zip">
    ZIP code
  </label>
  <input id="zip" className="input validator" pattern="[0-9]{5}" required />
  <p className="validator-hint">Enter 5 digits</p>
</fieldset>
```

## 81: How do you make a join layout responsive?

A `join` is a row by default, so it can overflow on narrow screens. Add a responsive modifier such as `join-vertical md:join-horizontal` to stack the items on mobile. Use the same pattern for a search bar with a button, so the button sits below the input on small screens.

```tsx
<div className="join join-vertical md:join-horizontal">
  <input className="input join-item" placeholder="Search" />
  <button className="btn btn-primary join-item">Search</button>
</div>
```

## 82: How should loading and disabled states work on a daisyUI button?

Show the spinner inside the button and set `disabled` while the request is pending. Do not rely on `btn-disabled` alone, because that class only changes the look and the button can still be clicked from the keyboard if it lacks the attribute. Keep the label visible so the user knows the action is still running.

```tsx
<button className="btn btn-primary" disabled={saving}>
  {saving && <span className="loading loading-spinner" />}
  {saving ? "Saving" : "Save"}
</button>
```

## 83: How do you use the swap component as a toggle icon in React?

Use a checkbox inside the `swap` label, and bind its `checked` state to React. The `swap-active` class appears when the checkbox is checked, which shows the second icon. Put a clear `aria-label` on the label, because the icons alone do not say what the control does.

```tsx
export function FavoriteToggle({
  on,
  onChange,
}: {
  on: boolean;
  onChange: (v: boolean) => void;
}) {
  return (
    <label className="swap text-2xl" aria-label="Favorite">
      <input
        type="checkbox"
        checked={on}
        onChange={(e) => onChange(e.target.checked)}
      />
      <span className="swap-off">♡</span>
      <span className="swap-on">♥</span>
    </label>
  );
}
```

## 84: How do you build pagination with daisyUI in React?

Use a `join` of buttons, one per page, and mark the current page with `btn-active`. Set `aria-current="page"` on the active button and an `aria-label` on each button. Disable the previous and next buttons at the ends of the range.

```tsx
export function Pager({
  page,
  pages,
  onChange,
}: {
  page: number;
  pages: number;
  onChange: (p: number) => void;
}) {
  return (
    <nav aria-label="Pagination" className="join">
      <button
        className="btn join-item"
        disabled={page === 1}
        onClick={() => onChange(page - 1)}
      >
        «
      </button>
      {Array.from({ length: pages }, (_, i) => i + 1).map((n) => (
        <button
          key={n}
          className={n === page ? "btn join-item btn-active" : "btn join-item"}
          aria-current={n === page ? "page" : undefined}
          aria-label={`Page ${n}`}
          onClick={() => onChange(n)}
        >
          {n}
        </button>
      ))}
      <button
        className="btn join-item"
        disabled={page === pages}
        onClick={() => onChange(page + 1)}
      >
        »
      </button>
    </nav>
  );
}
```

## 85: How do you build a wizard with the steps component in React?

Keep the current step index in React state and mark completed steps with `step-primary`. Only the steps before the current one are marked complete, and the current step gets `aria-current="step"`. Render the form fields for the active step from a list, so the steps and the content stay in sync.

```tsx
const labels = ["Account", "Address", "Review"];

export function Wizard({ current }: { current: number }) {
  return (
    <ul className="steps w-full">
      {labels.map((label, i) => (
        <li
          key={label}
          className={i <= current ? "step step-primary" : "step"}
          aria-current={i === current ? "step" : undefined}
        >
          {label}
        </li>
      ))}
    </ul>
  );
}
```

## 86: How do you make daisyUI tabs accessible in React?

The `tabs` classes only style the items, so the ARIA roles and keyboard behavior are your job. Use `role="tablist"` on the container, `role="tab"` and `aria-selected` on each tab, and `role="tabpanel"` on the content. Arrow-key navigation needs handling in React, and the active tab should also be `tabIndex={0}` while the others use `-1`.

```tsx
export function Tabs({
  active,
  setActive,
}: {
  active: number;
  setActive: (i: number) => void;
}) {
  const names = ["Details", "Reviews"];
  return (
    <>
      <div role="tablist" className="tabs tabs-border">
        {names.map((name, i) => (
          <button
            key={name}
            role="tab"
            className={i === active ? "tab tab-active" : "tab"}
            aria-selected={i === active}
            tabIndex={i === active ? 0 : -1}
            onClick={() => setActive(i)}
          >
            {name}
          </button>
        ))}
      </div>
      <div role="tabpanel" className="p-4">
        {names[active]} content
      </div>
    </>
  );
}
```

## 87: How do you use the countdown and stat components with React state?

Use a `countdown` with a number in a CSS variable, such as `style={{ "--value": seconds }}`, and update the state every second. daisyUI reads the variable for the digits. Keep the update in a `useEffect` interval and clear it on unmount. The `stat` component is only layout, so bind its `stat-value` text to React state.

```tsx
import { useEffect, useState } from "react";

export function Timer() {
  const [s, setS] = useState(60);

  useEffect(() => {
    const id = setInterval(() => setS((v) => (v > 0 ? v - 1 : 0)), 1000);
    return () => clearInterval(id);
  }, []);

  return (
    <span className="countdown font-mono text-2xl" aria-live="off">
      <span
        style={{ "--value": s } as React.CSSProperties}
        aria-label={`${s} seconds`}
      >
        {s}
      </span>
    </span>
  );
}
```

## 88: How do you use daisyUI variants like is-drawer-open in Tailwind v4?

daisyUI registers custom variants with Tailwind. `is-drawer-open:` and `is-drawer-close:` apply utilities only when the drawer's checkbox is checked or unchecked. This avoids a JavaScript state for simple layout changes, such as hiding a label when the drawer is closed.

```tsx
<label htmlFor="nav-drawer" className="btn is-drawer-open:hidden">
  Close
</label>
```

## 89: How do you set up daisyUI in a Next.js App Router project?

Import the global CSS file in the root layout, which holds `@import "tailwindcss";` and `@plugin "daisyui";`. Next.js bundles the CSS for the whole app, so every page has the classes. Put `data-theme` on `<html>` in the same layout, since that element is rendered on the server.

```tsx
// app/layout.tsx
import "./globals.css";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en" data-theme="light">
      <body className="min-h-dvh bg-base-100 text-base-content">
        {children}
      </body>
    </html>
  );
}
```

## 90: How do you set up daisyUI in a Vite and React project?

Add the Tailwind Vite plugin, then import a CSS file that loads Tailwind and daisyUI. The plugin scans your source files, so the classes used in `.tsx` files are generated. Restart the dev server after you add a new `@plugin` block, since the Vite cache may keep the old CSS.

```ts
// vite.config.ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({ plugins: [react(), tailwindcss()] });
```

## 91: How do you test React components that use daisyUI classes?

Tests should check behavior and accessible names, not class names. Use Testing Library queries such as `getByRole("button", { name: "Save" })`. If a test checks a class, it should check a state class that the component sets from props, such as `btn-disabled`, and not the visual details. daisyUI itself does not run in the test environment, so the CSS is not checked by Jest or Vitest.

```tsx
import { render, screen } from "@testing-library/react";

test("save button is disabled while saving", () => {
  render(
    <button className="btn btn-primary" disabled>
      Save
    </button>,
  );
  expect(screen.getByRole("button", { name: "Save" })).toBeDisabled();
});
```

## 92: How do you debug a daisyUI style that does not apply?

First check that the class name is spelled as daisyUI 5 names it. Then check that `@plugin "daisyui"` is in the CSS file that the app loads, and that the class appears in the built CSS. In the browser devtools, look at the computed style and the `@layer` order. A class that is not in the built CSS usually means Tailwind did not scan the file.

## 93: Why does a daisyUI class not apply when a Tailwind v4 project is missing @plugin?

Tailwind v4 generates only utilities it knows about, and it knows about daisyUI component classes only after the plugin is loaded. Without `@plugin "daisyui";`, the class names such as `btn` are just unknown strings, so no CSS is written and nothing fails loudly. Add the plugin line to the main CSS file and rebuild.

## 94: How do you make a responsive table in daisyUI?

Wrap the `table` in an element with `overflow-x-auto`, so wide tables scroll inside their container. Hide less important columns on small screens with `hidden md:table-cell`. Keep the first column visible if the row identifies the item.

```tsx
<div className="overflow-x-auto">
  <table className="table">
    <thead>
      <tr>
        <th>Name</th>
        <th className="hidden md:table-cell">Email</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Ana</td>
        <td className="hidden md:table-cell">ana@example.com</td>
      </tr>
    </tbody>
  </table>
</div>
```

## 95: How do you show a chat conversation with daisyUI chat bubbles?

Use `chat` on each message, with `chat-start` for messages from others and `chat-end` for the current user. Put the text in `chat-bubble`, and add a color such as `chat-bubble-primary` for the current user. Render the list from state and keep the scroll position in an effect.

```tsx
type Msg = { id: string; mine: boolean; text: string };

export function Messages({ items }: { items: Msg[] }) {
  return (
    <div className="flex flex-col gap-2">
      {items.map((m) => (
        <div
          key={m.id}
          className={m.mine ? "chat chat-end" : "chat chat-start"}
        >
          <div
            className={
              m.mine ? "chat-bubble chat-bubble-primary" : "chat-bubble"
            }
          >
            {m.text}
          </div>
        </div>
      ))}
    </div>
  );
}
```

## 96: How do you show a notification count with the indicator component?

Wrap the button in an `indicator` and put the count in an `indicator-item` badge. The badge sits on the corner of the wrapped element. Keep the count text in the badge, and add an `aria-label` to the button that includes the number, since the visual badge alone is not announced in a useful way.

```tsx
<div className="indicator">
  <span className="indicator-item badge badge-secondary">3</span>
  <button className="btn" aria-label="Notifications, 3 unread">
    Inbox
  </button>
</div>
```

## 97: How do you handle dark mode with the Tailwind dark: variant compared with daisyUI themes?

The Tailwind `dark:` variant follows the `prefers-color-scheme` media query by default, or a class you configure. daisyUI themes change the color tokens through `data-theme`, so most components adapt without any `dark:` classes. Use daisyUI themes for colors and use `dark:` only for a custom element that uses raw colors. Mixing both can produce two sources of truth, so pick one approach for each part of the page.

## 98: How do you build a file input with daisyUI in React?

Use `file-input` on a native `<input type="file">`. The browser opens the file picker, so keyboard and screen reader behavior are kept. Read the selected file from `e.target.files` and store the result in state. The file input also has ghost and color modifiers, such as `file-input-ghost` and `file-input-primary`.

```tsx
export function AvatarPicker({ onPick }: { onPick: (file: File) => void }) {
  return (
    <fieldset className="fieldset">
      <legend className="fieldset-legend">Profile photo</legend>
      <input
        type="file"
        accept="image/*"
        className="file-input file-input-primary"
        onChange={(e) => {
          const file = e.target.files?.[0];
          if (file) onPick(file);
        }}
      />
    </fieldset>
  );
}
```

## 99: How do you use the rating component with React state?

The rating uses radio inputs that share one `name`. Bind the group to React state with `checked` and an `onChange` handler. Give the group an accessible name, and keep the radio inputs so keyboard users can move through the stars with the arrow keys.

```tsx
export function StarRating({
  value,
  onChange,
}: {
  value: number;
  onChange: (n: number) => void;
}) {
  return (
    <div className="rating" role="radiogroup" aria-label="Rating">
      {[1, 2, 3, 4, 5].map((n) => (
        <input
          key={n}
          type="radio"
          name="rating"
          className="mask mask-star-2 bg-amber-400"
          aria-label={`${n} stars`}
          checked={value === n}
          onChange={() => onChange(n)}
        />
      ))}
    </div>
  );
}
```

## 100: How do you show a loading skeleton that matches a card layout?

Render a skeleton that has the same size and spacing as the real card. This keeps the page from shifting when the content arrives. Use `skeleton` blocks with the same height classes as the final content, and set `aria-busy` on the container while the data loads.

```tsx
export function CardSkeleton() {
  return (
    <div className="card bg-base-100 w-80 shadow-sm" aria-busy="true">
      <div className="card-body gap-3">
        <div className="skeleton h-6 w-40" />
        <div className="skeleton h-4 w-full" />
        <div className="skeleton h-4 w-3/4" />
      </div>
    </div>
  );
}
```

# Advanced Questions (101-150)

## 101: How does daisyUI generate its CSS?

daisyUI is a Tailwind plugin, so its CSS is written when Tailwind builds the stylesheet. The plugin adds base styles, component classes and utilities to Tailwind's pipeline. Component styles are nested inside `@layer` blocks named `daisyui`, so they sit in the Tailwind component layer and can be overridden by utilities. Because the output is plain CSS, you can read the built file to see exactly which rules a class produces.

## 102: How does the Tailwind layer order affect daisyUI overrides?

Tailwind v4 uses cascade layers, and the order is base, components, then utilities. daisyUI's component rules live in a daisyUI layer inside the component area, so a utility class such as `bg-red-500` beats `btn-primary` when both set the same property. If you add your own CSS and want it to beat daisyUI, put it in a layer declared after `daisyui`, or raise the specificity with a utility. Avoid `!important` as the first fix, since it makes later changes hard to reason about.

## 103: Why does daisyUI use CSS custom properties for theming?

Custom properties are resolved at runtime, so changing `data-theme` on any ancestor updates every component under it without a new stylesheet. The alternative, generating one class per color per theme, would multiply the CSS size by the number of themes. Custom properties also let JavaScript read the same values with `getComputedStyle`, which keeps canvas and chart colors in sync.

## 104: How does the theme-controller :has() selector work, and what are its limits?

The theme-controller rule uses `:root:has(input.theme-controller[value=dark]:checked)`. When a checked theme-controller input exists in the document, the root gets the theme's variables. The limit is that `:has()` only looks at the subtree of `:root`, and it needs a supported browser, so the rule does nothing in older browsers. Also, a theme-controller input in the page changes the whole document, not a subtree. If you need a scoped switch, use `data-theme` set from React or the `root` option.

## 105: What browser features does daisyUI 5 depend on?

daisyUI 5 uses modern CSS, including `oklch()` colors for the theme tokens, `:has()` for the theme controller, `@starting-style` for entry transitions on the modal, and CSS anchor positioning for the dropdown placement (`position-area`). Browsers without these features still render the base layout, but some animations, positions and theme switches will not work. Check the browser list you support before you rely on the dropdown or on the theme controller.

## 106: How does the dropdown use CSS anchor positioning, and where can it fail?

The dropdown content is placed with CSS anchor positioning rules such as `position-area` and the `--anchor-*` variables. This keeps the panel next to its trigger without a JavaScript positioning library. It can fail in older browsers, and it does not handle collisions with the viewport edge the way Floating UI does. For a menu near the screen edge or inside a scroll container, test the placement or use a popover with a positioning library.

## 107: How does the modal use transitions and @starting-style?

The modal's open and close states are animated with `transition` on `visibility`, `opacity` and the background color, and `@starting-style` gives the first frame of an element that is just shown. This lets a `<dialog>` fade in without a JavaScript timer. Because the transitions are on the element and not on a wrapper, a parent with `display: none` can break the animation. Keep the modal in the DOM and toggle its state, instead of mounting and unmounting it.

## 108: How do you respect prefers-reduced-motion with daisyUI?

daisyUI wraps its transitions in `@media (prefers-reduced-motion: no-preference)` in the modal and other animated components. So the built-in motion turns off for users who set reduced motion. Your own animations need the same check. Use Tailwind's `motion-safe:` and `motion-reduce:` variants on utilities you add, so the page follows the same preference.

```tsx
<div className="card motion-safe:transition-transform motion-safe:hover:-translate-y-1">
  Lift on hover, only when motion is allowed
</div>
```

## 109: What are the accessibility limits of daisyUI?

daisyUI is only CSS. It does not add ARIA roles, labels, keyboard handlers, focus traps or live regions. A `dropdown` made from `div`s is not announced as a menu, a `tooltip` is not read as a label, and a `tabs` set has no arrow-key behavior by default. Use native elements (`button`, `input`, `dialog`, `details`) where possible, and add the ARIA and keyboard work yourself when you use `div`s.

## 110: How do you add focus trapping to a daisyUI modal in React?

A native `<dialog>` opened with `showModal()` traps focus within the modal in current browsers, so most apps need no extra code. If the modal is a `div` with `modal-open`, the focus is not trapped and you have to write it. Use a library such as `focus-trap-react` or the native dialog, and return focus to the trigger on close. Test the Tab and Shift+Tab behavior by hand, since automated tests do not always catch focus loss.

```tsx
const trigger = useRef<HTMLButtonElement>(null);

function close(dialog: HTMLDialogElement) {
  dialog.close();
  trigger.current?.focus();
}
```

## 111: How do you make a daisyUI tabs component keyboard accessible?

Use `role="tablist"`, `role="tab"`, `aria-selected` and `aria-controls`, and move focus with the Left and Right arrow keys in an `onKeyDown` handler. Only the selected tab should be in the tab order, using `tabIndex={0}`, and the others use `-1`. The `tabs` CSS does not do any of this, so the React code must.

```tsx
function onKeyDown(
  e: React.KeyboardEvent,
  i: number,
  count: number,
  select: (n: number) => void,
) {
  if (e.key === "ArrowRight") select((i + 1) % count);
  if (e.key === "ArrowLeft") select((i - 1 + count) % count);
}
```

## 112: How do you make a daisyUI dropdown keyboard accessible?

The focus-based `dropdown` opens when the trigger gets focus, so Tab reaches it. For a menu with buttons, use a native `popover` or a `details` element, which the browser handles with Escape and light dismiss. If you keep the focus pattern, add `aria-haspopup`, `aria-expanded` and an Escape key handler, and move focus into the list when the menu opens.

## 113: How do you check color contrast in a custom daisyUI theme?

Check each pair of a color and its `-content` partner, for example `primary` and `primary-content`, and the text color on each surface, `base-content` on `base-100`. WCAG AA needs a 4.5:1 ratio for normal text and 3:1 for large text and UI borders. Use a contrast tool in your build or design review, and test every theme you ship, since a theme can pass for light backgrounds and fail for dark ones. Also test the disabled state, which lowers the contrast by design.

## 114: Why do the -content color tokens matter for readability?

Each semantic color has a matching `-content` token for the text or icon on top of it, so the text color follows the background. If you use `bg-primary` with a hard-coded text color, the text may fail contrast in a theme where the primary color is light. Pairing `bg-primary` with `text-primary-content` keeps the contrast tied to the theme author's choice.

## 115: How do you build a typed React wrapper for a daisyUI button?

A typed wrapper turns the modifiers into a union of string literals and maps them to class names. The component then accepts only valid variants, and TypeScript flags a typo such as `"primay"` at compile time. Keep the map in one place, so the names match the daisyUI 5 classes you ship.

```tsx
import type { ButtonHTMLAttributes } from "react";

type Variant = "primary" | "secondary" | "accent" | "ghost" | "error";
type Size = "xs" | "sm" | "md" | "lg";

const variantClass: Record<Variant, string> = {
  primary: "btn-primary",
  secondary: "btn-secondary",
  accent: "btn-accent",
  ghost: "btn-ghost",
  error: "btn-error",
};

const sizeClass: Record<Size, string> = {
  xs: "btn-xs",
  sm: "btn-sm",
  md: "",
  lg: "btn-lg",
};

type ButtonProps = ButtonHTMLAttributes<HTMLButtonElement> & {
  variant?: Variant;
  size?: Size;
};

export function Button({
  variant = "primary",
  size = "md",
  className,
  ...rest
}: ButtonProps) {
  const cls = ["btn", variantClass[variant], sizeClass[size], className]
    .filter(Boolean)
    .join(" ");
  return <button className={cls} {...rest} />;
}
```

## 116: How do you build a typed Alert wrapper with class-variance-authority?

`class-variance-authority` (cva) defines the variants as data and returns the class string. It generates the union types from the variant map, so you do not write them twice. Use it when a component has several variant groups, such as status and size. The cva call runs at render time and only adds a few bytes of JavaScript.

```tsx
import { cva, type VariantProps } from "class-variance-authority";

const alert = cva("alert", {
  variants: {
    status: {
      info: "alert-info",
      success: "alert-success",
      warning: "alert-warning",
      error: "alert-error",
    },
  },
  defaultVariants: { status: "info" },
});

type AlertProps = React.HTMLAttributes<HTMLDivElement> &
  VariantProps<typeof alert>;

export function Alert({ status, className, ...rest }: AlertProps) {
  return (
    <div role="alert" className={alert({ status, className })} {...rest} />
  );
}
```

## 117: How do you build a generic Card component with slots?

Expose named slots as props, such as `title`, `actions` and `children`, and map them to the daisyUI parts `card-title`, `card-actions` and `card-body`. Slots keep the structure fixed, so every card in the app has the same spacing and order. Accept `ReactNode` for each slot so callers can pass text or components.

```tsx
import type { ReactNode } from "react";

type CardProps = {
  title?: ReactNode;
  actions?: ReactNode;
  children: ReactNode;
  bordered?: boolean;
};

export function Card({
  title,
  actions,
  children,
  bordered = false,
}: CardProps) {
  return (
    <article
      className={
        bordered ? "card card-border bg-base-100" : "card bg-base-100 shadow-sm"
      }
    >
      <div className="card-body">
        {title && <h2 className="card-title">{title}</h2>}
        {children}
        {actions && <div className="card-actions justify-end">{actions}</div>}
      </div>
    </article>
  );
}
```

## 118: How do you wrap a native <dialog> in a typed React component?

Use `forwardRef` or the React 19 ref prop to get the dialog element, and expose `open` and `close` methods through `useImperativeHandle` when the parent needs them. Call `showModal()` in an effect when the `open` prop becomes true, and call `close()` when it becomes false. Listen for the `close` event to sync React state when the user presses Escape.

```tsx
import { useEffect, useRef, type ReactNode } from "react";

export function Modal({
  open,
  onClose,
  children,
}: {
  open: boolean;
  onClose: () => void;
  children: ReactNode;
}) {
  const ref = useRef<HTMLDialogElement>(null);

  useEffect(() => {
    const d = ref.current;
    if (!d) return;
    if (open && !d.open) d.showModal();
    if (!open && d.open) d.close();
  }, [open]);

  return (
    <dialog ref={ref} className="modal" onClose={onClose}>
      <div className="modal-box">{children}</div>
    </dialog>
  );
}
```

## 119: How do you build a typed Select wrapper that forwards refs?

Accept the native select props, forward the ref so libraries like react-hook-form can read the value, and add a `label` and an error message from props. Use `React.ComponentPropsWithRef` to type the element. The wrapper adds only class names and the label structure, so form libraries still see a native control.

```tsx
import type { ComponentPropsWithRef } from "react";

type SelectProps = ComponentPropsWithRef<"select"> & {
  label: string;
  error?: string;
};

export function Select({
  label,
  error,
  id,
  className,
  children,
  ...rest
}: SelectProps) {
  const selectId = id ?? label.toLowerCase().replace(/\s+/g, "-");
  return (
    <fieldset className="fieldset">
      <label className="label" htmlFor={selectId}>
        {label}
      </label>
      <select
        id={selectId}
        className={["select", error && "select-error", className]
          .filter(Boolean)
          .join(" ")}
        {...rest}
      >
        {children}
      </select>
      {error && <p className="label text-error">{error}</p>}
    </fieldset>
  );
}
```

## 120: How do refs work for daisyUI wrappers in React 19?

In React 19, `ref` is a normal prop on function components, so you no longer need `forwardRef` for a new component. Pass it down to the native element. The ref type is the element type, such as `HTMLInputElement`. Older code that uses `forwardRef` still works, but new wrappers should use the prop form.

```tsx
type InputProps = React.ComponentPropsWithRef<"input">;

export function TextField({ ref, ...rest }: InputProps) {
  return <input ref={ref} className="input" {...rest} />;
}
```

## 121: What is react-daisyui, and what is its status?

react-daisyui is a community package that wraps daisyUI classes in React components such as `Button` and `Modal`. As of this writing the latest npm release is 5.0.5, and its last update in the registry is from September 2024. Its peer dependency lists `daisyui` `^4.12.10`, which is the daisyUI 4 line. That means it does not declare support for daisyUI 5, and its components may not match the v5 class names. It is not an official daisyUI project. Check its repository before you depend on it, and confirm the release date and open issues yourself.

## 122: What are the trade-offs between react-daisyui and writing daisyUI classes directly?

A wrapper gives typed props and fewer class strings to remember, which helps a team that wants a consistent API. The cost is a second dependency that must track daisyUI releases, and the wrapper's props may hide the real class names that daisyUI documents. Writing classes directly keeps the markup close to the docs and costs nothing extra, but each team has to keep its own consistent variants. For a v5 project, a small typed wrapper that you own is usually safer than a package that is behind on the release line.

## 123: Why might react-daisyui not work with daisyUI 5 out of the box?

The classes that a wrapper adds are fixed strings, and daisyUI 5 renamed or removed several of them, such as `card-bordered`, `tabs-boxed`, `input-bordered` and `btn-group`. A wrapper built for v4 therefore emits class names that do nothing in v5. The peer dependency also points at daisyUI 4, so installing with daisyUI 5 may print a warning or fail with strict peer rules. Read the component source and test each component you use.

## 124: How do you reduce daisyUI CSS size in a production build?

Use `include` or `exclude` in the `@plugin` options, and list only the themes you ship. Tailwind also generates only the utilities it finds in your source files, so keep `@source` paths narrow. Measure the result by checking the built CSS file size before and after the change, and compare gzip sizes, since that is what the browser downloads.

```css
@plugin "daisyui" {
  include: button, card, badge, input, modal, navbar;
  themes: light --default;
}
```

## 125: How do you measure the impact of daisyUI on your bundle?

Build the app and check the size of the emitted CSS file, for example with `ls -l` on the build output or the Vite build report. Then compare the gzip size with the plugin included and excluded, and check the number of themes. Report the number in your review, so the team can see the cost of a new theme or component. Do not guess the size from memory, because it changes with each daisyUI release.

## 126: How does the prefix option help in a micro-frontend setup?

When two micro-frontends share a page, each can use daisyUI with a different prefix, such as `a-` and `b-`, so their class names do not collide. Each bundle generates only its own prefixed classes. The trade-off is that the theme also has to use the same prefix in its theme-controller and root setup, so the shared theme must be agreed on by all teams.

## 127: How do you share a custom daisyUI theme across several apps?

Put the `@plugin "daisyui/theme"` block in a shared CSS file, such as `packages/ui/theme.css`, and import it from each app's stylesheet with `@import`. Each app then loads the same tokens. Keep the theme file small, since every app downloads it. Version the file along with the design tokens, so a change to a token is a deliberate release.

```css
/* app/globals.css */
@import "tailwindcss";
@import "@acme/ui/theme.css";
@plugin "daisyui";
```

## 128: How do you avoid a theme flash without using cookies?

Add a small inline script in the `<head>` that reads `localStorage` and sets `data-theme` on `<html>` before the first paint. The script must run before the body renders, so it blocks paint for a few milliseconds. Keep the script tiny and do not import a library for it. Cookies and server rendering are cleaner in frameworks that support them, but an inline script works in any static page.

```html
<script>
  (function () {
    var t = localStorage.getItem("theme") || "light";
    document.documentElement.setAttribute("data-theme", t);
  })();
</script>
```

## 129: How do you override daisyUI styles safely?

Put your overrides in a Tailwind layer declared after daisyUI, or use utility classes on the element. Avoid writing selectors with high specificity against daisyUI class names, because they are hard to override later. Prefer changing the theme tokens or the `--radius-*` and `--border` variables, since that changes every component at once.

```css
@import "tailwindcss";
@plugin "daisyui";

@layer components {
  .my-card {
    border-radius: var(--radius-box);
  }
}
```

Custom component rules in a `components` layer still sit below utilities, so a `class` utility on the element can override them.

## 130: How does Tailwind v4's @source affect daisyUI class scanning in a monorepo?

Tailwind v4 scans the project folder automatically, and it skips ignored paths. In a monorepo, a shared UI package outside the app folder is not scanned by default, so its daisyUI classes can be missing from the app's CSS. Add an `@source` directive that points at the shared package, so Tailwind includes its class names in the app build.

```css
@import "tailwindcss";
@source "../../packages/ui/src";
@plugin "daisyui";
```

## 131: How do you make sure Tailwind scans React component files for daisyUI classes?

Tailwind reads the class names as plain text from your source files, so every class must appear as a complete string in the code. The source files are scanned by default in a standard app. If a file sits outside that folder, add an `@source` directive as in the last question. Check the output CSS after each build to confirm the class is present.

## 132: Why do dynamic class names built from template strings break, and how do you fix them?

Tailwind does not run your JavaScript, so it cannot know the value of `variant`. It only sees the text `btn-` in the source and generates nothing for the full class. The fix is to write every full class name in a lookup table or a union map, as in the typed button example. The complete names then appear in the source file, and Tailwind generates them.

```tsx
const variantClass = {
  primary: "btn-primary",
  error: "btn-error",
} as const;

<button className={`btn ${variantClass[variant]}`} />;
```

## 133: How do you migrate a daisyUI 4 project that uses Tailwind v3 to daisyUI 5?

First upgrade Tailwind to v4 with `npx @tailwindcss/upgrade`, and check the build. Then move the theme settings from `tailwind.config.js` into the CSS `@plugin` block, and remove the old plugin line. Finally, search the code for the daisyUI 4 class names listed in the upgrade guide, such as `input-bordered`, `card-bordered` and `btn-group`, and replace them. Test each page, because the old names fail silently.

## 134: How do you handle SSR hydration with data-theme on <html>?

If the server renders one `data-theme` and the client reads another from `localStorage` during the first render, React reports a hydration mismatch. Keep the first client render identical to the server output, and apply the saved theme in an effect or in the inline script from question 128. Do not read `window` or `localStorage` during render for the attribute.

## 135: How do toast containers and portals interact?

A `toast` is a fixed element, so it stays in the viewport while the page scrolls. If you render it inside a container with `transform`, `filter` or `overflow: hidden`, the fixed position is calculated from that container, and the toast can be clipped. Render the toast container directly under `document.body` with a React portal, so no ancestor breaks the fixed positioning.

```tsx
import { createPortal } from "react-dom";

export function ToastPortal({ children }: { children: React.ReactNode }) {
  return createPortal(
    <div className="toast toast-top toast-end">{children}</div>,
    document.body,
  );
}
```

## 136: Can daisyUI components be used in React Server Components?

Yes, for components that do not need state or event handlers. daisyUI classes are strings in the markup, so a server component can render `<div className="card">` with no client JavaScript. Interactive parts, such as a dialog that calls `showModal()`, need a client component with `"use client"`. Keep the boundary as small as possible, so the server sends most of the markup.

## 137: How do you prevent layout shift with daisyUI skeletons?

Skeletons prevent layout shift only when their size matches the final content. Use the same height and width classes on the skeleton as on the real element, and reserve space for images with an explicit `aspect-*` class. Measure the shift with the browser's Performance panel or the Layout Instability metric in Lighthouse, and compare the result before and after the change.

## 138: What are the performance costs of many daisyUI components in a long list?

daisyUI classes are cheap at render time because they are just class strings. The cost comes from the number of DOM nodes and the styles they match, not from the classes themselves. A list of thousands of rows with cards, badges and tooltips can be slow to render and scroll, so use virtualization for long lists and keep each row's markup small.

## 139: How do you build a design token layer on top of daisyUI themes?

Define the brand values once, as design tokens, and map them to daisyUI's theme variables in one theme file. Components then use semantic class names such as `btn-primary`, and the brand only changes the mapping. Keep the tokens in one place, and generate the theme file from them if the team uses a design tool, so the two stay in sync.

## 140: How do you handle right-to-left layouts with daisyUI?

Set `dir="rtl"` on `<html>` or a container, and use Tailwind's logical utilities, such as `ms-*` and `me-*`, instead of `ml-*` and `mr-*`. daisyUI components mostly follow the document direction, but some icons and arrows need manual flipping. Test the direction on each component you use, especially the drawer, the dropdown and the steps.

```tsx
<html lang="ar" dir="rtl" data-theme="light">
  <body>
    <button className="btn btn-primary ms-2">Next</button>
  </body>
</html>
```

## 141: How do you support forced-colors and high-contrast modes?

Forced-colors mode replaces most colors with system colors, so custom backgrounds and shadows can disappear. Use borders, such as `card-border` or `input` with its border, so the outline still shows. Test the page with the Windows high-contrast mode or the `forced-colors` emulation in devtools, and check that focus rings and icons are still visible.

## 142: When should you choose daisyUI over a headless accessibility library like Radix?

Choose daisyUI when you need consistent visual styles and the widgets are simple, such as buttons, cards and forms that use native controls. Choose a headless library such as Radix or React Aria when a widget needs complex keyboard and focus behavior, such as a combobox or a nested menu. The two can be combined: use the headless library for the behavior and daisyUI classes for the look.

## 143: How do you test daisyUI visual changes?

Take screenshots of key pages and components in each theme and compare them with the stored images. A visual regression tool such as Playwright's screenshot assertions can run in CI, and it catches a missing class or a theme token change. Run the test in light and dark themes, because a color change can fail one theme and pass another.

## 144: How does the daisyUI validator class work with native form validation?

The `validator` class styles the input according to the browser's constraint validation state, such as `:invalid` after a `required` or `pattern` attribute fails. The `validator-hint` element shows the message when the field is invalid. The browser still runs the constraints, so the form submit event is blocked by the native check. Add a custom message with `setCustomValidity` when the native text is not clear enough.

```tsx
<input className="input validator" type="email" required />
<p className="validator-hint">Enter a valid email address</p>
```

## 145: How do you use several daisyUI themes on one page?

Set `data-theme` on separate containers. Each container gets its own variables, so a header can be dark while the body is light. Components inside a container read the theme of their nearest ancestor with the attribute. This is useful for a preview panel or a code sample that should look different from the rest of the page.

```tsx
<section data-theme="dark" className="bg-base-100 text-base-content p-6">
  <button className="btn btn-primary">Dark section</button>
</section>
```

## 146: Scenario: a designer asks for a brand theme. How do you build it?

Start from the brand's main colors and create a custom theme with `@plugin "daisyui/theme"`. Set the base surfaces and the content colors first, then the semantic colors, and check the contrast of each pair. Set the radius and border tokens so the components match the brand's shape. Share the theme in a preview page with every component, and test light and dark variants before you sign off.

## 147: Scenario: a team has 300 components on daisyUI 4. How do you plan the migration?

Start with a list of every daisyUI 4 class name used in the code, found with a search. Upgrade Tailwind and daisyUI in a branch, and move the theme config to CSS. Replace the renamed classes in batches by component type, and run visual tests after each batch. Keep the old and new names out of the same file, so reviewers can see each change clearly.

## 148: Scenario: a Next.js app has a dark mode flash on every page load. How do you fix it?

The flash happens when the server renders the default theme and the client applies the saved one after the page loads. Store the theme in a cookie, read it in the root layout, and set `data-theme` on `<html>` on the server, as shown in question 58. If the theme is stored only in the browser, add the inline script from question 128 to the document head. Then test with a hard reload and a slow network to confirm the flash is gone.

## 149: Scenario: a team wants a shared component library built on daisyUI. What design decisions matter?

Decide on the public API first, usually a small set of typed props that map to daisyUI variants. Keep native elements under the hood so forms, refs and accessibility still work. Document which daisyUI classes each wrapper uses, and pin the daisyUI version so an upgrade is a planned change. Add tests for the props and visual checks for each theme.

## 150: Scenario: when is daisyUI the wrong choice for a project?

daisyUI is the wrong choice when the project does not use Tailwind CSS, or when it needs complex widgets with full keyboard and focus support, such as date pickers or rich comboboxes, without extra work. It is also a poor fit when the team wants typed component props and behavior out of the box, since daisyUI gives only classes. In those cases a component library with behavior, or a headless library with your own styles, is usually the better choice.
