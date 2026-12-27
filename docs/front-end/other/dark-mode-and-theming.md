# Dark Mode and Theming Interview Questions and Answers

_Last updated: December 9, 2026_

150 interview questions about dark mode and theming on the web, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers target modern browsers and current CSS features such as `color-scheme`, `light-dark()`, registered custom properties (`@property`) and the `prefers-color-scheme` media feature. JavaScript examples use plain browser APIs and Node.js-friendly patterns where a server is involved.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is dark mode?](#1-what-is-dark-mode)
- [2: What is a theme in a web app?](#2-what-is-a-theme-in-a-web-app)
- [3: What does the prefers-color-scheme media feature do?](#3-what-does-the-prefers-color-scheme-media-feature-do)
- [4: How does JavaScript read the user's color scheme preference?](#4-how-does-javascript-read-the-users-color-scheme-preference)
- [5: What is the color-scheme CSS property?](#5-what-is-the-color-scheme-css-property)
- [6: What does color-scheme: light dark mean?](#6-what-does-color-scheme-light-dark-mean)
- [7: What does color-scheme: only light do?](#7-what-does-color-scheme-only-light-do)
- [8: What is light-dark() in CSS?](#8-what-is-light-dark-in-css)
- [9: Why does light-dark() not work without color-scheme?](#9-why-does-light-dark-not-work-without-color-scheme)
- [10: What are CSS custom properties?](#10-what-are-css-custom-properties)
- [11: How do you set a fallback value for var()?](#11-how-do-you-set-a-fallback-value-for-var)
- [12: Why are CSS custom properties a good fit for theming?](#12-why-are-css-custom-properties-a-good-fit-for-theming)
- [13: How do you switch a theme with a class on the root element?](#13-how-do-you-switch-a-theme-with-a-class-on-the-root-element)
- [14: How do you switch a theme with a data attribute?](#14-how-do-you-switch-a-theme-with-a-data-attribute)
- [15: What is a theme toggle?](#15-what-is-a-theme-toggle)
- [16: How do you save the user's theme choice?](#16-how-do-you-save-the-users-theme-choice)
- [17: What is the difference between system and explicit theme choices?](#17-what-is-the-difference-between-system-and-explicit-theme-choices)
- [18: How do you apply the theme on the root element with JavaScript?](#18-how-do-you-apply-the-theme-on-the-root-element-with-javascript)
- [19: What is a flash of wrong theme?](#19-what-is-a-flash-of-wrong-theme)
- [20: How do you avoid a flash of wrong theme?](#20-how-do-you-avoid-a-flash-of-wrong-theme)
- [21: Why should the theme script be inline and not in an external file?](#21-why-should-the-theme-script-be-inline-and-not-in-an-external-file)
- [22: What is the color-scheme property useful for besides light and dark colors?](#22-what-is-the-color-scheme-property-useful-for-besides-light-and-dark-colors)
- [23: What is the difference between prefers-color-scheme and color-scheme?](#23-what-is-the-difference-between-prefers-color-scheme-and-color-scheme)
- [24: Why do dark mode pages sometimes show a white background on overscroll?](#24-why-do-dark-mode-pages-sometimes-show-a-white-background-on-overscroll)
- [25: What does the meta tag with name color-scheme do?](#25-what-does-the-meta-tag-with-name-color-scheme-do)
- [26: What is a design token?](#26-what-is-a-design-token)
- [27: What is the difference between a base color and a semantic color token?](#27-what-is-the-difference-between-a-base-color-and-a-semantic-color-token)
- [28: Why should components use semantic tokens instead of raw colors?](#28-why-should-components-use-semantic-tokens-instead-of-raw-colors)
- [29: What are system colors in CSS?](#29-what-are-system-colors-in-css)
- [30: Why do images sometimes look wrong in dark mode?](#30-why-do-images-sometimes-look-wrong-in-dark-mode)
- [31: How do you show a different logo in dark mode with CSS?](#31-how-do-you-show-a-different-logo-in-dark-mode-with-css)
- [32: How do you make an inline SVG icon follow the text color?](#32-how-do-you-make-an-inline-svg-icon-follow-the-text-color)
- [33: What does currentColor mean?](#33-what-does-currentcolor-mean)
- [34: How does box-shadow work in dark mode?](#34-how-does-box-shadow-work-in-dark-mode)
- [35: What is the minimum contrast ratio for normal text under WCAG AA?](#35-what-is-the-minimum-contrast-ratio-for-normal-text-under-wcag-aa)
- [36: How do you check color contrast?](#36-how-do-you-check-color-contrast)
- [37: Why is pure black (#000000) on pure white (#ffffff) not always the best choice?](#37-why-is-pure-black-000000-on-pure-white-ffffff-not-always-the-best-choice)
- [38: Why are pure black backgrounds used on OLED screens?](#38-why-are-pure-black-backgrounds-used-on-oled-screens)
- [39: What is the meta theme-color tag for?](#39-what-is-the-meta-theme-color-tag-for)
- [40: What is a theme provider in a React app?](#40-what-is-a-theme-provider-in-a-react-app)
- [41: What is a CSS-only theme switch using the checkbox hack?](#41-what-is-a-css-only-theme-switch-using-the-checkbox-hack)
- [42: How do you make a theme toggle accessible?](#42-how-do-you-make-a-theme-toggle-accessible)
- [43: What is the difference between aria-pressed and aria-checked on a theme toggle?](#43-what-is-the-difference-between-aria-pressed-and-aria-checked-on-a-theme-toggle)
- [44: Why should the theme toggle show its current state?](#44-why-should-the-theme-toggle-show-its-current-state)
- [45: What is the difference between a toggle and a three-option theme selector?](#45-what-is-the-difference-between-a-toggle-and-a-three-option-theme-selector)
- [46: What is the prefers-contrast media feature?](#46-what-is-the-prefers-contrast-media-feature)
- [47: What is forced-colors mode?](#47-what-is-forced-colors-mode)
- [48: Why should you not use only color to show state?](#48-why-should-you-not-use-only-color-to-show-state)
- [49: What is the prefers-reduced-motion media feature and why does it matter for theming?](#49-what-is-the-prefers-reduced-motion-media-feature-and-why-does-it-matter-for-theming)
- [50: What is a brand color and why does it need a dark version?](#50-what-is-a-brand-color-and-why-does-it-need-a-dark-version)

### Moderate Questions (51-100)

- [51: How do you write a theme with light-dark() for many tokens?](#51-how-do-you-write-a-theme-with-light-dark-for-many-tokens)
- [52: What is the difference between light-dark() and a prefers-color-scheme media query?](#52-what-is-the-difference-between-light-dark-and-a-prefers-color-scheme-media-query)
- [53: How do you make light-dark() follow a manual theme toggle?](#53-how-do-you-make-light-dark-follow-a-manual-theme-toggle)
- [54: What is a scoped dark section on a light page?](#54-what-is-a-scoped-dark-section-on-a-light-page)
- [55: How do custom properties inherit?](#55-how-do-custom-properties-inherit)
- [56: Why can a custom property that uses var() ignore a value set on a child element?](#56-why-can-a-custom-property-that-uses-var-ignore-a-value-set-on-a-child-element)
- [57: What is @property and why is it useful for themes?](#57-what-is-property-and-why-is-it-useful-for-themes)
- [58: What does the syntax descriptor of @property do?](#58-what-does-the-syntax-descriptor-of-property-do)
- [59: What does the inherits descriptor of @property control?](#59-what-does-the-inherits-descriptor-of-property-control)
- [60: How do you animate a theme change in CSS?](#60-how-do-you-animate-a-theme-change-in-css)
- [61: What is the View Transitions API and how can it help with a theme switch?](#61-what-is-the-view-transitions-api-and-how-can-it-help-with-a-theme-switch)
- [62: Why check for document.startViewTransition before using it?](#62-why-check-for-documentstartviewtransition-before-using-it)
- [63: How does Tailwind CSS handle dark mode by default?](#63-how-does-tailwind-css-handle-dark-mode-by-default)
- [64: How do you set up class-based dark mode in Tailwind CSS v4?](#64-how-do-you-set-up-class-based-dark-mode-in-tailwind-css-v4)
- [65: How do you set up class-based dark mode in Tailwind CSS v3?](#65-how-do-you-set-up-class-based-dark-mode-in-tailwind-css-v3)
- [66: What is the next-themes library?](#66-what-is-the-next-themes-library)
- [67: How does a Next.js app avoid a theme flash with server rendering?](#67-how-does-a-nextjs-app-avoid-a-theme-flash-with-server-rendering)
- [68: Why does suppressHydrationWarning only work on the element itself?](#68-why-does-suppresshydrationwarning-only-work-on-the-element-itself)
- [69: How do you avoid a hydration mismatch with a theme toggle in React?](#69-how-do-you-avoid-a-hydration-mismatch-with-a-theme-toggle-in-react)
- [70: What is a cookie-based theme and why use one for SSR?](#70-what-is-a-cookie-based-theme-and-why-use-one-for-ssr)
- [71: How do you read a theme cookie in a Node.js server?](#71-how-do-you-read-a-theme-cookie-in-a-nodejs-server)
- [72: Should a theme cookie be HttpOnly?](#72-should-a-theme-cookie-be-httponly)
- [73: How do you set the theme cookie from the client?](#73-how-do-you-set-the-theme-cookie-from-the-client)
- [74: What is a design token pipeline?](#74-what-is-a-design-token-pipeline)
- [75: What is the W3C Design Tokens format?](#75-what-is-the-w3c-design-tokens-format)
- [76: What is the difference between a light theme and a dark theme in terms of elevation?](#76-what-is-the-difference-between-a-light-theme-and-a-dark-theme-in-terms-of-elevation)
- [77: How do you keep a dark theme readable for long text?](#77-how-do-you-keep-a-dark-theme-readable-for-long-text)
- [78: Why do dark themes need less saturated colors?](#78-why-do-dark-themes-need-less-saturated-colors)
- [79: How do you test a theme for contrast automatically?](#79-how-do-you-test-a-theme-for-contrast-automatically)
- [80: How does Playwright test dark mode without changing the operating system?](#80-how-does-playwright-test-dark-mode-without-changing-the-operating-system)
- [81: What is multi-brand theming?](#81-what-is-multi-brand-theming)
- [82: How do you structure tokens for multi-brand theming?](#82-how-do-you-structure-tokens-for-multi-brand-theming)
- [83: How do you combine brand and theme (light and dark) without writing every combination?](#83-how-do-you-combine-brand-and-theme-light-and-dark-without-writing-every-combination)
- [84: What is a risk of too many theme combinations?](#84-what-is-a-risk-of-too-many-theme-combinations)
- [85: How do you load only the CSS for the active brand?](#85-how-do-you-load-only-the-css-for-the-active-brand)
- [86: What is the problem with storing a theme in a global JavaScript variable?](#86-what-is-the-problem-with-storing-a-theme-in-a-global-javascript-variable)
- [87: How do you sync a theme across browser tabs?](#87-how-do-you-sync-a-theme-across-browser-tabs)
- [88: Why might the storage event not fire in the same tab?](#88-why-might-the-storage-event-not-fire-in-the-same-tab)
- [89: How do you handle the system option when the OS setting changes while the page is open?](#89-how-do-you-handle-the-system-option-when-the-os-setting-changes-while-the-page-is-open)
- [90: What is a CSS reset for dark mode?](#90-what-is-a-css-reset-for-dark-mode)
- [91: How do you handle third-party widgets that do not support dark mode?](#91-how-do-you-handle-third-party-widgets-that-do-not-support-dark-mode)
- [92: What is the filter: invert() approach to dark mode and why is it a poor choice?](#92-what-is-the-filter-invert-approach-to-dark-mode-and-why-is-it-a-poor-choice)
- [93: What is the difference between a theme and a density setting?](#93-what-is-the-difference-between-a-theme-and-a-density-setting)
- [94: How do you let designers change theme values without changing code?](#94-how-do-you-let-designers-change-theme-values-without-changing-code)
- [95: What is the risk of hard-coding colors in JavaScript components?](#95-what-is-the-risk-of-hard-coding-colors-in-javascript-components)
- [96: How do CSS-in-JS libraries support theming?](#96-how-do-css-in-js-libraries-support-theming)
- [97: Why might a CSS-in-JS theme cause re-renders?](#97-why-might-a-css-in-js-theme-cause-re-renders)
- [98: What is the CSS custom property approach versus a JavaScript theme object?](#98-what-is-the-css-custom-property-approach-versus-a-javascript-theme-object)
- [99: How do you prevent a theme change from breaking an open modal or dialog?](#99-how-do-you-prevent-a-theme-change-from-breaking-an-open-modal-or-dialog)
- [100: What should a team check before shipping a new dark theme?](#100-what-should-a-team-check-before-shipping-a-new-dark-theme)

### Advanced Questions (101-150)

- [101: How does the used color scheme get decided for an element?](#101-how-does-the-used-color-scheme-get-decided-for-an-element)
- [102: How do you opt a nested element out of a dark section?](#102-how-do-you-opt-a-nested-element-out-of-a-dark-section)
- [103: How can the server use the user's color scheme preference during SSR?](#103-how-can-the-server-use-the-users-color-scheme-preference-during-ssr)
- [104: What caching problem does a theme cookie create?](#104-what-caching-problem-does-a-theme-cookie-create)
- [105: How do you keep the inline theme script working with a strict Content Security Policy?](#105-how-do-you-keep-the-inline-theme-script-working-with-a-strict-content-security-policy)
- [106: Why does a nonce-based inline script need a new nonce per request?](#106-why-does-a-nonce-based-inline-script-need-a-new-nonce-per-request)
- [107: How can you derive a dark variant of a brand color with relative color syntax?](#107-how-can-you-derive-a-dark-variant-of-a-brand-color-with-relative-color-syntax)
- [108: Why use OKLCH for generating theme palettes?](#108-why-use-oklch-for-generating-theme-palettes)
- [109: How do you build a set of dark surfaces with color-mix()?](#109-how-do-you-build-a-set-of-dark-surfaces-with-color-mix)
- [110: How do cascade layers help with theme overrides?](#110-how-do-cascade-layers-help-with-theme-overrides)
- [111: What goes wrong when theme variables are defined in several stylesheets?](#111-what-goes-wrong-when-theme-variables-are-defined-in-several-stylesheets)
- [112: Do CSS custom properties cross the Shadow DOM boundary?](#112-do-css-custom-properties-cross-the-shadow-dom-boundary)
- [113: How do you theme a web component without leaking styles?](#113-how-do-you-theme-a-web-component-without-leaking-styles)
- [114: How expensive is changing a theme with CSS variables on :root?](#114-how-expensive-is-changing-a-theme-with-css-variables-on-root)
- [115: What is the difference between WCAG 2 contrast and APCA?](#115-what-is-the-difference-between-wcag-2-contrast-and-apca)
- [116: Are disabled controls required to meet contrast rules?](#116-are-disabled-controls-required-to-meet-contrast-rules)
- [117: How should SVG icons behave in forced colors mode?](#117-how-should-svg-icons-behave-in-forced-colors-mode)
- [118: How do you handle printing in a dark theme?](#118-how-do-you-handle-printing-in-a-dark-theme)
- [119: How can a service worker show a stale theme?](#119-how-can-a-service-worker-show-a-stale-theme)
- [120: How do you handle a theme in React Server Components?](#120-how-do-you-handle-a-theme-in-react-server-components)
- [121: What is the trade-off of a theme provider that holds theme state in React?](#121-what-is-the-trade-off-of-a-theme-provider-that-holds-theme-state-in-react)
- [122: How do you debug a dark mode bug that only shows in Safari?](#122-how-do-you-debug-a-dark-mode-bug-that-only-shows-in-safari)
- [123: How do you emulate dark mode in Chrome DevTools?](#123-how-do-you-emulate-dark-mode-in-chrome-devtools)
- [124: What is a common cause of a dark mode bug in embedded code editors and charts?](#124-what-is-a-common-cause-of-a-dark-mode-bug-in-embedded-code-editors-and-charts)
- [125: How would you design a theme system for a white-label SaaS product?](#125-how-would-you-design-a-theme-system-for-a-white-label-saas-product)
- [126: How do you migrate a large codebase from hard-coded colors to tokens?](#126-how-do-you-migrate-a-large-codebase-from-hard-coded-colors-to-tokens)
- [127: Which stylelint rules help enforce theme tokens?](#127-which-stylelint-rules-help-enforce-theme-tokens)
- [128: How do you deprecate a design token?](#128-how-do-you-deprecate-a-design-token)
- [129: What contrast rules apply to focus rings?](#129-what-contrast-rules-apply-to-focus-rings)
- [130: What contrast rules apply to borders that define a control?](#130-what-contrast-rules-apply-to-borders-that-define-a-control)
- [131: How do you handle images with transparent backgrounds in dark mode?](#131-how-do-you-handle-images-with-transparent-backgrounds-in-dark-mode)
- [132: What is the risk of CSS filter on large parts of a page?](#132-what-is-the-risk-of-css-filter-on-large-parts-of-a-page)
- [133: How do you theme a third-party editor, such as Monaco or CodeMirror?](#133-how-do-you-theme-a-third-party-editor-such-as-monaco-or-codemirror)
- [134: How do you respect a user's dark mode in email newsletters?](#134-how-do-you-respect-a-users-dark-mode-in-email-newsletters)
- [135: How do you apply dark mode to a native mobile wrapper, such as a web view?](#135-how-do-you-apply-dark-mode-to-a-native-mobile-wrapper-such-as-a-web-view)
- [136: How do you control the theme in an Electron app?](#136-how-do-you-control-the-theme-in-an-electron-app)
- [137: How do you handle a user-chosen accent color in a themed app?](#137-how-do-you-handle-a-user-chosen-accent-color-in-a-themed-app)
- [138: How does color interpolation affect gradients in dark mode?](#138-how-does-color-interpolation-affect-gradients-in-dark-mode)
- [139: What is wide gamut color and how does it fit into theming?](#139-what-is-wide-gamut-color-and-how-does-it-fit-into-theming)
- [140: How do you test a theme across many devices and browsers?](#140-how-do-you-test-a-theme-across-many-devices-and-browsers)
- [141: How do you decide between a class, a data attribute and a media query for the theme?](#141-how-do-you-decide-between-a-class-a-data-attribute-and-a-media-query-for-the-theme)
- [142: How do you make a theme change safe for screen readers?](#142-how-do-you-make-a-theme-change-safe-for-screen-readers)
- [143: How do you version a design token package in a monorepo?](#143-how-do-you-version-a-design-token-package-in-a-monorepo)
- [144: How do you avoid a theme mismatch between micro-frontends?](#144-how-do-you-avoid-a-theme-mismatch-between-micro-frontends)
- [145: How would you handle a flash of wrong theme in a streaming SSR app?](#145-how-would-you-handle-a-flash-of-wrong-theme-in-a-streaming-ssr-app)
- [146: How do you handle theme changes in a long-running SPA without reloading?](#146-how-do-you-handle-theme-changes-in-a-long-running-spa-without-reloading)
- [147: Why should you avoid applying a theme with inline styles on every element?](#147-why-should-you-avoid-applying-a-theme-with-inline-styles-on-every-element)
- [148: What is the role of the color-scheme value in native form controls?](#148-what-is-the-role-of-the-color-scheme-value-in-native-form-controls)
- [149: How do you validate user-provided themes or tokens at runtime?](#149-how-do-you-validate-user-provided-themes-or-tokens-at-runtime)
- [150: How would you explain the full theming architecture of a large product to a new engineer?](#150-how-would-you-explain-the-full-theming-architecture-of-a-large-product-to-a-new-engineer)

---

# Easy Questions (1-50)

## 1: What is dark mode?

Dark mode is a color scheme with a dark background and light text. Users turn it on to reduce glare in dim rooms, to save battery on OLED screens, or because they find it easier on the eyes. On the web, a page can support dark mode by changing its colors when the user asks for it or when their system is set to dark.

## 2: What is a theme in a web app?

A theme is a set of visual decisions that a site or app applies everywhere: colors, fonts, spacing, border radius and shadows. Dark mode is one theme. Other examples are high contrast themes or brand themes for different customers. Good theming changes values in one place, so the components do not need to know which theme is active.

## 3: What does the prefers-color-scheme media feature do?

It tells CSS whether the user's operating system or browser is set to a light or dark appearance. The values are `light` and `dark`. You use it in a media query to pick styles that match the user's setting.

```css
body {
  background: white;
  color: #1a1a1a;
}

@media (prefers-color-scheme: dark) {
  body {
    background: #121212;
    color: #f0f0f0;
  }
}
```

## 4: How does JavaScript read the user's color scheme preference?

Use `window.matchMedia()` with the same query you would write in CSS. The result has a `matches` property, and you can listen for changes with the `change` event.

```js
const darkQuery = window.matchMedia("(prefers-color-scheme: dark)");

console.log(darkQuery.matches); // true when the system is in dark mode

darkQuery.addEventListener("change", (event) => {
  console.log(event.matches ? "Switched to dark" : "Switched to light");
});
```

## 5: What is the color-scheme CSS property?

`color-scheme` tells the browser which color schemes an element supports. When you set it, the browser uses matching defaults for things it draws itself, such as the scrollbars, form controls, the canvas background and the default text color. Without it, a page can have dark text on a dark native scrollbar, or a white input on a dark page.

```css
:root {
  color-scheme: light dark;
}
```

## 6: What does color-scheme: light dark mean?

It says the page supports both light and dark schemes. The browser picks one based on the user's preference: dark when the user prefers dark, and light when the user prefers light. The first keyword is the default when the user has no preference, so `color-scheme: dark light` would default to dark in that case.

## 7: What does color-scheme: only light do?

It tells the browser to use the light scheme only, even if the system is set to dark. Form controls, scrollbars and default colors stay light. Use this when your page has no dark styles and you want to avoid dark native controls on a dark system.

## 8: What is light-dark() in CSS?

`light-dark()` is a CSS color function that takes two colors. It returns the first one when the used color scheme is light and the second one when it is dark. It needs `color-scheme` to be set on the element (or an ancestor) to work. It is supported in current versions of all major browsers.

```css
:root {
  color-scheme: light dark;
  --text: light-dark(#1a1a1a, #f0f0f0);
  --surface: light-dark(#ffffff, #1e1e1e);
}

body {
  color: var(--text);
  background: var(--surface);
}
```

## 9: Why does light-dark() not work without color-scheme?

`light-dark()` picks the value based on the used color scheme of the element. The used color scheme comes from the `color-scheme` property. If that property is not set, the element uses the light scheme, so you always get the first color. Setting `color-scheme: light dark` on `:root` fixes this.

## 10: What are CSS custom properties?

Custom properties are variables you define with two dashes, such as `--brand-color`. You read them with `var()`. They inherit through the DOM and can be changed at any level, so a component can override one value without touching the rest of the code. They are the main tool for theming in CSS.

```css
:root {
  --brand: #2563eb;
}

.button {
  background: var(--brand);
}
```

## 11: How do you set a fallback value for var()?

Pass the fallback as the second argument. The fallback is used when the custom property is not set on the element or its ancestors.

```css
.card {
  background: var(--card-surface, #ffffff);
}
```

## 12: Why are CSS custom properties a good fit for theming?

They are read at render time. If you change a value on `:root` or on a parent element, every element that uses it updates without a new stylesheet. JavaScript can also change them with `document.documentElement.style.setProperty()`, so a theme toggle does not need to re-render components.

## 13: How do you switch a theme with a class on the root element?

Add a class such as `dark` to `<html>` and define variables for each class. Components only read the variables, so they work with any theme.

```css
:root {
  --bg: #ffffff;
  --text: #1a1a1a;
}

:root.dark {
  --bg: #121212;
  --text: #f0f0f0;
}

body {
  background: var(--bg);
  color: var(--text);
}
```

## 14: How do you switch a theme with a data attribute?

Put the theme name on a `data-` attribute, such as `data-theme="dark"`, and select it in CSS. Many design systems prefer this over a class name because it is clear what it means and it does not clash with other classes.

```html
<html data-theme="dark"></html>
```

```css
[data-theme="dark"] {
  --bg: #121212;
  --text: #f0f0f0;
}
```

## 15: What is a theme toggle?

A theme toggle is a control, usually a button or switch, that lets the user pick light or dark mode. It should show the current state, be keyboard accessible and save the choice. If the user has not picked one, the site should follow the system setting.

## 16: How do you save the user's theme choice?

Store it in `localStorage` under a key such as `theme`, with values like `light`, `dark` or `system`. Read the stored value when the page loads and apply it before the first paint. Keep in mind that `localStorage` is per origin, so it does not carry across subdomains.

```js
const stored = localStorage.getItem("theme"); // 'light', 'dark', 'system' or null
```

## 17: What is the difference between system and explicit theme choices?

An explicit choice is the user picking light or dark on your site. The system choice means the site follows `prefers-color-scheme`. Some sites store "system" as a third option, so the site stops overriding the operating system setting. Store the choice so you can tell these cases apart.

## 18: How do you apply the theme on the root element with JavaScript?

Set the attribute on `document.documentElement`. This is the `<html>` element, and CSS rules on `:root` read from it.

```js
function applyTheme(theme) {
  document.documentElement.dataset.theme = theme;
}

applyTheme("dark");
```

## 19: What is a flash of wrong theme?

A flash of wrong theme, sometimes called FOUC or theme flicker, happens when the page first paints in the default theme and then switches to the user's saved theme after JavaScript runs. Users see a bright flash on a dark page, which looks broken and can be painful for dark mode users.

## 20: How do you avoid a flash of wrong theme?

Run a small inline script in the `<head>` before the body renders. It reads the saved theme and sets the attribute on `<html>` right away. Because the script blocks parsing, the first paint already uses the right colors.

```html
<head>
  <script>
    (function () {
      var theme = localStorage.getItem("theme") || "system";
      var dark =
        theme === "dark" ||
        (theme === "system" &&
          window.matchMedia("(prefers-color-scheme: dark)").matches);
      document.documentElement.dataset.theme = dark ? "dark" : "light";
    })();
  </script>
</head>
```

## 21: Why should the theme script be inline and not in an external file?

An external script must be downloaded before it runs, which can happen after the first paint. An inline script in the `<head>` runs as the parser reaches it, so it sets the theme before the browser draws the body. Keep the script small so it does not slow the page down.

## 22: What is the color-scheme property useful for besides light and dark colors?

It controls the default look of built-in UI. Scrollbars, form fields, the default `canvas` background and the default text color all follow the scheme. Setting `color-scheme: dark` on the root makes these match your dark design without styling every input by hand.

## 23: What is the difference between prefers-color-scheme and color-scheme?

`prefers-color-scheme` is a media feature. It reports what the user wants. `color-scheme` is a CSS property. It tells the browser which schemes your page supports, so the browser can style its own parts to match. You often use both: a media query for your own styles, and `color-scheme` for the built-in parts.

## 24: Why do dark mode pages sometimes show a white background on overscroll?

The browser paints the canvas behind the page white when no background is set, and that area shows when the user scrolls past the content on some devices. Setting `color-scheme: dark` on `:root` or setting a background on `html` fixes this, since the canvas takes the color of the root element's background.

## 25: What does the meta tag with name color-scheme do?

It is an HTML alternative to the CSS property. It tells the browser early, before the stylesheet loads, which schemes the page supports, so the initial background is correct. Use it together with the CSS property for the first paint.

```html
<meta name="color-scheme" content="light dark" />
```

## 26: What is a design token?

A design token is a named value that stores one design decision, such as `color-brand-primary` or `space-4`. Tokens let you change a value in one place and have it apply across the product. In dark mode, the same token name points to a different value for each theme.

## 27: What is the difference between a base color and a semantic color token?

A base (or primitive) token is a raw value, such as `blue-600` or `gray-900`. A semantic token describes a purpose, such as `text-primary` or `surface-raised`. Components use semantic tokens. The semantic token points to a base token, and the mapping changes between light and dark themes.

```css
:root {
  --blue-600: #2563eb;
  --gray-900: #111827;
  --gray-50: #f9fafb;

  --text-primary: var(--gray-900);
  --accent: var(--blue-600);
}
```

## 28: Why should components use semantic tokens instead of raw colors?

A button that uses `--text-primary` works in light and dark themes without any changes. A button that uses `#111827` directly is wrong in dark mode and needs its own override. Semantic tokens keep component styles stable and make new themes cheap to add.

## 29: What are system colors in CSS?

System colors are keywords such as `Canvas`, `CanvasText`, `Field`, `FieldText` and `Highlight`. The browser maps them to the colors of the current scheme and the user's operating system. They are useful for forms and high contrast modes because they adapt without any code.

```css
body {
  background: Canvas;
  color: CanvasText;
}
```

## 30: Why do images sometimes look wrong in dark mode?

Photos and logos designed for a white background can look harsh or disappear on a dark background. A logo with dark text may become invisible. Common fixes are providing a second logo for dark mode, adding a subtle background behind transparent images, or lowering brightness on large photos.

## 31: How do you show a different logo in dark mode with CSS?

Use two `<img>` elements or an inline SVG and hide one with `prefers-color-scheme` or the theme attribute. Using `<picture>` with a `media` attribute also works for the built-in preference.

```html
<picture>
  <source srcset="logo-dark.svg" media="(prefers-color-scheme: dark)" />
  <img src="logo-light.svg" alt="Company logo" />
</picture>
```

## 32: How do you make an inline SVG icon follow the text color?

Set the SVG `fill` or `stroke` to `currentColor`. The icon then uses the `color` of its parent, so it changes with the theme without extra rules.

```html
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" aria-hidden="true">
  <path d="M5 12h14" />
</svg>
```

## 33: What does currentColor mean?

`currentColor` is a keyword that stands for the computed value of the `color` property on the element. In a border, a fill or a shadow, it uses the text color. It is a good way to keep decorative parts in sync with the theme.

## 34: How does box-shadow work in dark mode?

Shadows that look good on white are often invisible on dark backgrounds. Dark surfaces usually rely on lighter surface colors or subtle borders to show depth, not on dark shadows. Many dark themes use a lighter surface for raised cards and a thin border to separate elements.

## 35: What is the minimum contrast ratio for normal text under WCAG AA?

WCAG 2.2 AA asks for a contrast ratio of at least 4.5 to 1 for normal text and 3 to 1 for large text (18pt or 14pt bold and larger). Icons and important UI component borders need at least 3 to 1. These rules apply to both light and dark themes.

## 36: How do you check color contrast?

Use a contrast checker tool, such as the one in browser devtools, or calculate the ratio from the luminance of the two colors. In devtools, select an element and the color picker shows the contrast ratio and whether it passes AA and AAA. Check both themes, since a color that passes on white may fail on a dark surface.

## 37: Why is pure black (#000000) on pure white (#ffffff) not always the best choice?

Pure black and pure white have the highest contrast, but the strong difference can cause glare and eye strain for some users, especially with astigmatism. Many designs use off-white text (such as `#e6e6e6`) on dark gray backgrounds (such as `#121212`) for dark mode. These still pass contrast requirements.

## 38: Why are pure black backgrounds used on OLED screens?

On OLED screens, black pixels are turned off, so a black background uses less power. This can save battery on phones. Some designers use true black for this reason, but very dark grays are often easier to read and keep depth between layers.

## 39: What is the meta theme-color tag for?

It sets the color of the browser UI, such as the address bar on mobile and the tab color in some desktop browsers. You can give one color for each scheme with the `media` attribute, so the browser chrome matches your page.

```html
<meta
  name="theme-color"
  content="#ffffff"
  media="(prefers-color-scheme: light)"
/>
<meta
  name="theme-color"
  content="#121212"
  media="(prefers-color-scheme: dark)"
/>
```

## 40: What is a theme provider in a React app?

It is a component that holds the current theme in context and passes it to child components. It also provides a way to change the theme. Child components read the theme with a hook, so they do not need the theme passed as a prop through every level.

## 41: What is a CSS-only theme switch using the checkbox hack?

A hidden checkbox and a `:checked` selector can switch a theme without JavaScript. The label toggles the checkbox, and CSS uses `:has()` or a sibling selector to change variables. It works, but it cannot save the choice, and it is harder to keep accessible, so most sites use JavaScript for the toggle.

## 42: How do you make a theme toggle accessible?

Use a real `<button>` with an accessible name that says what it does, such as "Dark mode". Use `aria-pressed` for a toggle button, or update the label to say the action. Make sure it can be reached with the keyboard and that focus is visible in both themes.

```html
<button type="button" aria-pressed="false" id="theme-toggle">Dark mode</button>
```

## 43: What is the difference between aria-pressed and aria-checked on a theme toggle?

`aria-pressed` is for toggle buttons, where the button stays in a pressed or not pressed state. `aria-checked` is for checkbox, radio or switch roles. Pick the role that matches the control, and do not use both on one element.

## 44: Why should the theme toggle show its current state?

Users need to know which theme is active. A toggle that does not show its state can confuse people, especially when the site follows the system setting. Use `aria-pressed`, a visible icon or label that changes, or a radio group with light, dark and system options.

## 45: What is the difference between a toggle and a three-option theme selector?

A two-state toggle only switches between light and dark. A three-option selector also offers "system", which follows the operating system. The three-option version is more respectful of user settings, but it needs more space in the interface and a clear label for each choice.

## 46: What is the prefers-contrast media feature?

It reports whether the user asked for more or less contrast in the operating system. The values include `more`, `less` and `no-preference`. Use it to add stronger borders and clearer text colors for users who need them.

```css
@media (prefers-contrast: more) {
  :root {
    --border: #000000;
  }
}
```

## 47: What is forced-colors mode?

Forced colors mode, controlled by the `forced-colors` media feature, is used by Windows High Contrast mode and similar settings. The browser replaces most colors with a small palette chosen by the user. Your custom background images and shadows may disappear. Use system colors and borders so the content stays visible.

```css
@media (forced-colors: active) {
  .button {
    border: 1px solid ButtonText;
  }
}
```

## 48: Why should you not use only color to show state?

Some users have color blindness or cannot see small color differences. A link or error that is shown only by color can be missed. Add an icon, text or an underline so the state is clear in every theme.

## 49: What is the prefers-reduced-motion media feature and why does it matter for theming?

It tells you the user asked to reduce motion. Theme switches often animate colors. Under this setting, skip or shorten the animation, so people who get motion sickness are not affected by a slow fade between themes.

```css
@media (prefers-reduced-motion: reduce) {
  :root {
    transition: none;
  }
}
```

## 50: What is a brand color and why does it need a dark version?

A brand color is the main color that identifies the product, such as a logo blue. Brand colors often look too bright or too heavy on dark backgrounds. A dark theme usually needs a lighter or less saturated variant of the brand color so buttons and links keep enough contrast without glowing.

# Moderate Questions (51-100)

## 51: How do you write a theme with light-dark() for many tokens?

Set `color-scheme` on `:root` once, then write each token with `light-dark()`. Components read the tokens, and the browser picks the right value. This avoids repeating a media query for every rule.

```css
:root {
  color-scheme: light dark;

  --surface: light-dark(#ffffff, #1c1c1e);
  --surface-raised: light-dark(#f5f5f7, #2c2c2e);
  --text: light-dark(#1c1c1e, #f2f2f7);
  --text-muted: light-dark(#636366, #aeaeb2);
  --border: light-dark(#d1d1d6, #3a3a3c);
}
```

## 52: What is the difference between light-dark() and a prefers-color-scheme media query?

Both produce different values for light and dark. `light-dark()` uses the used color scheme, which comes from `color-scheme` and any explicit override (such as `color-scheme: dark` on a section). A media query only checks the system preference, so it cannot respond to a theme set on the page. Use `light-dark()` when the page has its own theme switch.

## 53: How do you make light-dark() follow a manual theme toggle?

Set `color-scheme` on the element that has the toggle, based on the user's choice. Then `light-dark()` on that element and its children uses the chosen scheme. Set `color-scheme: normal` or leave it unset to follow the system again.

```css
[data-theme="light"] {
  color-scheme: light;
}

[data-theme="dark"] {
  color-scheme: dark;
}
```

## 54: What is a scoped dark section on a light page?

You can make one part of a page dark, such as a footer or a hero, without changing the rest. Set `color-scheme: dark` on that section. Any `light-dark()` tokens inside it resolve to the dark values, and built-in form controls inside it match.

```css
.hero-dark {
  color-scheme: dark;
  background: var(--surface);
  color: var(--text);
}
```

## 55: How do custom properties inherit?

Custom properties inherit by default, like most properties. A child element gets the value from its parent unless it sets its own. This lets you scope a theme to a section and override only the tokens that differ.

## 56: Why can a custom property that uses var() ignore a value set on a child element?

A custom property is resolved on the element where it is declared. If `:root` says `--a: var(--b)`, then `--a` takes the value of `--b` on `:root`. A child that sets its own `--b` changes `--b` for the child, but `--a` on the child is inherited from `:root` as an already resolved value. To get per-element values, declare the dependent property on the child too.

```css
:root {
  --brand: #2563eb;
  --accent: var(--brand);
}

.promo {
  --brand: #db2777; /* --accent still resolves to #2563eb here, because it is inherited */
}

.promo {
  --accent: var(--brand); /* redeclare here to pick up the new --brand */
}
```

## 57: What is @property and why is it useful for themes?

`@property` registers a custom property with a type (through `syntax`), an initial value and whether it inherits. A registered color can be animated smoothly. Without registration, the browser cannot tween a custom property, so a theme switch jumps instead of fading.

```css
@property --surface {
  syntax: "<color>";
  inherits: true;
  initial-value: #ffffff;
}

:root {
  transition: --surface 300ms ease;
}
```

## 58: What does the syntax descriptor of @property do?

It tells the browser what kind of value the property accepts, such as `<color>`, `<length>` or `<number>`. The browser uses it to check values and to animate them. If a value does not match the syntax, the browser treats it as invalid and uses the inherited or initial value.

## 59: What does the inherits descriptor of @property control?

It sets whether the registered property inherits to child elements by default. With `inherits: false`, a child gets the initial value unless it sets the property itself. For theme tokens you usually want `inherits: true`.

## 60: How do you animate a theme change in CSS?

Register the color tokens with `@property`, then add a `transition` on the root or the theme element. When the theme attribute changes, the color tokens fade instead of jumping. Respect `prefers-reduced-motion` by removing the transition under that setting.

```css
@media (prefers-reduced-motion: no-preference) {
  :root {
    transition:
      --surface 250ms ease,
      --text 250ms ease;
  }
}
```

## 61: What is the View Transitions API and how can it help with a theme switch?

The View Transitions API lets the browser capture the page before and after a change, then animate between them. A theme switch can run inside `document.startViewTransition()`, which gives a smooth cross-fade without animating every element by hand.

```js
function setTheme(theme) {
  if (!document.startViewTransition) {
    document.documentElement.dataset.theme = theme;
    return;
  }
  document.startViewTransition(() => {
    document.documentElement.dataset.theme = theme;
  });
}
```

## 62: Why check for document.startViewTransition before using it?

Not all browsers support the View Transitions API. Without the check, the call throws a TypeError in unsupported browsers and the theme never changes. The fallback sets the attribute directly, so the theme still works.

## 63: How does Tailwind CSS handle dark mode by default?

In Tailwind CSS v4, the `dark:` variant uses the `prefers-color-scheme` media query by default. In v3 the default was also the media query, and `darkMode: 'class'` was the option for a class-based switch.

## 64: How do you set up class-based dark mode in Tailwind CSS v4?

Define a custom variant in your CSS file that matches the `dark` class or a `data-theme` attribute. The `dark:` utilities then apply when that selector matches.

```css
@import "tailwindcss";

@custom-variant dark (&:where(.dark, .dark *));
```

## 65: How do you set up class-based dark mode in Tailwind CSS v3?

Set `darkMode: 'class'` in `tailwind.config.js`. Then add the `dark` class to an ancestor, usually `<html>`, and use `dark:` utilities on elements.

```js
// tailwind.config.js
module.exports = {
  darkMode: "class",
  content: ["./src/**/*.{html,js,jsx,ts,tsx}"],
};
```

## 66: What is the next-themes library?

`next-themes` is a small library for React apps, especially Next.js. It stores the theme, syncs it across tabs, follows the system setting and injects a script to set the class before the first paint. It supports both class and data-attribute strategies.

## 67: How does a Next.js app avoid a theme flash with server rendering?

The server does not know the user's saved theme or system setting. The usual fix is an inline script in the document `<head>` that sets the attribute before paint, plus `suppressHydrationWarning` on `<html>` if the server and client attributes differ.

```jsx
// app/layout.jsx
export default function RootLayout({ children }) {
  return (
    <html lang="en" suppressHydrationWarning>
      <head>
        <script dangerouslySetInnerHTML={{ __html: themeScript }} />
      </head>
      <body>{children}</body>
    </html>
  );
}
```

Here `themeScript` is a string that holds the same logic as the inline script in the earlier answer.

## 68: Why does suppressHydrationWarning only work on the element itself?

It tells React to skip the attribute mismatch check on that one element, not on its children. It is meant for small cases such as the `class` or `data-theme` attribute on `<html>`. Using it on large trees hides real bugs, so keep it narrow.

## 69: How do you avoid a hydration mismatch with a theme toggle in React?

Do not read `localStorage` or `matchMedia` during the first render. Render the same output on the server and the first client render, then update the theme in an effect. Alternatively, use a `mounted` flag to hide the icon until the client has run.

```jsx
import { useEffect, useState } from "react";

export function ThemeIcon() {
  const [mounted, setMounted] = useState(false);

  useEffect(() => setMounted(true), []);

  if (!mounted) return <span aria-hidden="true" className="icon-placeholder" />;
  return <button type="button">Toggle theme</button>;
}
```

## 70: What is a cookie-based theme and why use one for SSR?

A cookie is sent with every request, so the server can read the user's theme choice and render the correct `class` or `data-theme` on `<html>` in the first HTML response. This removes most of the flash, because the server already sends the right colors. The downside is that the system setting cannot be read on the server, so "system" still needs a script or a client-side check.

## 71: How do you read a theme cookie in a Node.js server?

Parse the `Cookie` header or use a middleware that does it for you. Then add the theme to the HTML template. Here is a plain Node.js example using the built-in `http` module.

```js
import http from "node:http";

http
  .createServer((req, res) => {
    const cookie = req.headers.cookie || "";
    const match = cookie.match(/(?:^|;\s*)theme=(light|dark)/);
    const theme = match ? match[1] : "light";

    res.setHeader("Content-Type", "text/html; charset=utf-8");
    res.end(
      `<!doctype html><html data-theme="${theme}"><body>Hello</body></html>`,
    );
  })
  .listen(3000);
```

## 72: Should a theme cookie be HttpOnly?

No. The client script needs to change the cookie when the user toggles the theme, so it has to be readable from JavaScript. The theme is not secret, so there is no security reason to make it HttpOnly. Set `SameSite=Lax` and a long `Max-Age` so it persists.

## 73: How do you set the theme cookie from the client?

Write it with `document.cookie`, including a path and a max age. Use the same name the server reads.

```js
function saveThemeCookie(theme) {
  document.cookie = `theme=${theme}; path=/; max-age=31536000; SameSite=Lax`;
}
```

## 74: What is a design token pipeline?

A design token pipeline takes tokens from a source of truth, such as a JSON file or a design tool export, and generates code for each platform. For web, it creates CSS variables or JavaScript objects. Tools such as Style Dictionary can build light and dark sets from one source file.

## 75: What is the W3C Design Tokens format?

The W3C Design Tokens Community Group format defines a standard JSON structure for tokens, with `$value` and `$type` fields. Tools can read it and produce CSS, JavaScript or native code. Using a shared format makes it easier to move tokens between design and engineering tools.

## 76: What is the difference between a light theme and a dark theme in terms of elevation?

In light themes, depth is usually shown with shadows, where higher elements cast darker shadows. In dark themes, shadows are hard to see, so higher surfaces get a lighter background. Material Design uses this approach with a small overlay of white on dark surfaces to show elevation.

## 77: How do you keep a dark theme readable for long text?

Use an off-white text color, not pure white, and keep line length moderate. Increase line height a little and avoid thin font weights, since light text on dark backgrounds can look thinner than the same text on white. Check contrast for muted text too, since it often fails first.

## 78: Why do dark themes need less saturated colors?

Saturated colors look more intense on dark backgrounds and can vibrate or cause eye strain. Lowering saturation and lightness for accents and status colors keeps them readable without glowing. Re-check success, warning and error colors in dark mode, since they are common sources of low contrast.

## 79: How do you test a theme for contrast automatically?

Use an automated checker in the test suite, such as axe-core with Playwright or Cypress, and run it in both themes. For tokens, a script can compute the contrast ratio for each text and background pair and fail the build when a pair is below the target.

```js
import { test, expect } from "@playwright/test";
import AxeBuilder from "@axe-core/playwright";

test("dark theme has no contrast violations", async ({ page }) => {
  await page.emulateMedia({ colorScheme: "dark" });
  await page.goto("http://localhost:3000");

  const results = await new AxeBuilder({ page })
    .withTags(["wcag2aa"])
    .analyze();

  expect(results.violations.filter((v) => v.id === "color-contrast")).toEqual(
    [],
  );
});
```

## 80: How does Playwright test dark mode without changing the operating system?

Use `page.emulateMedia({ colorScheme: 'dark' })`. It sets the `prefers-color-scheme` value for that page, so tests can check both themes in one run.

## 81: What is multi-brand theming?

Multi-brand theming lets one codebase serve several brands, each with its own colors, fonts and logos. The components stay the same, and each brand provides a set of tokens. Usually there is a shared base and a small brand override file for each customer or product line.

## 82: How do you structure tokens for multi-brand theming?

Use three layers: primitive tokens (raw values), semantic tokens (purpose, such as `--text-primary`), and brand tokens that map primitives to a brand. Components only use semantic tokens. Adding a brand means adding one file that maps the same semantic names to new primitive values.

```css
/* brand-acme.css */
[data-brand="acme"] {
  --primitive-blue: #0d9488;
  --primitive-gray-900: #0f172a;
  --accent: var(--primitive-blue);
  --text-primary: var(--primitive-gray-900);
}
```

## 83: How do you combine brand and theme (light and dark) without writing every combination?

Keep brand and mode separate. The brand sets primitive colors, and the mode sets which semantic tokens map to which primitives. Use two attributes, such as `data-brand` and `data-theme`, and write the mode rules once. Each brand then only needs its own primitive values.

```css
[data-theme="dark"] {
  --surface: #0f172a;
  --text-primary: #f8fafc;
}

[data-theme="light"] {
  --surface: #ffffff;
  --text-primary: #0f172a;
}
```

## 84: What is a risk of too many theme combinations?

Each brand times each mode is a combination you have to test. Contrast can break in one combination while the others pass. Keep the number of brands and modes small, use automated contrast checks for each combination, and avoid brand-specific component code.

## 85: How do you load only the CSS for the active brand?

Use separate CSS files per brand and load the one that matches the domain, the user or a server setting. This keeps the bundle small. The trade-off is one extra request, so preload the file or inline the variables for the first paint.

```html
<link rel="stylesheet" href="/themes/acme.css" id="brand-theme" />
```

## 86: What is the problem with storing a theme in a global JavaScript variable?

The page may render before the variable is set, and server-rendered markup does not know about it. It also makes state hard to share across tabs. Store the theme in the DOM (on `<html>`) and in a cookie or storage, so CSS can read it and the server can render it.

## 87: How do you sync a theme across browser tabs?

Listen to the `storage` event on `window`. It fires in other tabs when `localStorage` changes, so you can apply the new theme in each tab.

```js
window.addEventListener("storage", (event) => {
  if (event.key === "theme" && event.newValue) {
    document.documentElement.dataset.theme = resolveTheme(event.newValue);
  }
});
```

Here `resolveTheme` is a helper that turns `system` into `light` or `dark`.

## 88: Why might the storage event not fire in the same tab?

The `storage` event fires only in other documents that share the storage, not in the tab that made the change. In the same tab, update the page yourself after you write the value.

## 89: How do you handle the system option when the OS setting changes while the page is open?

If the user chose "system", listen to the `change` event on the `matchMedia` query and re-apply the theme. If the user picked an explicit theme, ignore the change.

```js
const query = window.matchMedia("(prefers-color-scheme: dark)");

query.addEventListener("change", () => {
  if (localStorage.getItem("theme") === "system") {
    document.documentElement.dataset.theme = query.matches ? "dark" : "light";
  }
});
```

## 90: What is a CSS reset for dark mode?

It is a small set of base rules that sets `color-scheme`, the background and text colors on `html` and `body`, and sensible defaults for form controls and images. It makes dark pages consistent before any component styles load.

```css
html {
  color-scheme: light dark;
  background: var(--surface);
  color: var(--text-primary);
}

img,
video {
  max-width: 100%;
}
```

## 91: How do you handle third-party widgets that do not support dark mode?

Wrap them in a container that sets a light background, or use the widget's theme option if it has one. An iframe's document does not inherit the page's `color-scheme`, so the widget inside must handle dark mode itself. Test each widget in dark mode before shipping.

## 92: What is the filter: invert() approach to dark mode and why is it a poor choice?

It flips every color on the page with a CSS filter. It is quick to add, but it also inverts images, videos and brand colors, and it can make the page look wrong. It is a fallback for content you cannot restyle, not a replacement for a real dark theme.

## 93: What is the difference between a theme and a density setting?

A theme changes colors and sometimes fonts. Density changes spacing and element size, such as compact or comfortable layouts. Both are good candidates for tokens, and both can be set with attributes on `<html>` or a container. Keep them separate so each can change without affecting the other.

## 94: How do you let designers change theme values without changing code?

Store tokens in a shared file or design tool, export them to JSON, and build CSS from them in your build step. Designers change the source, the build generates the CSS, and the code does not need edits for a color change. Review the generated output in pull requests.

## 95: What is the risk of hard-coding colors in JavaScript components?

Inline colors in JSX or style objects bypass the theme. They do not update when the theme changes and often break in dark mode. Use CSS variables in the style, such as `style={{ color: 'var(--text-primary)' }}`, so the value follows the theme.

## 96: How do CSS-in-JS libraries support theming?

Most provide a theme context. The app wraps the tree in a provider with a theme object, and styles read values from it. For example, styled-components uses `ThemeProvider` and Emotion uses `ThemeProvider` from `@emotion/react`. CSS variables can be used with these libraries too, which reduces the need to rerender on theme change.

```jsx
import { ThemeProvider } from "styled-components";

const darkTheme = { surface: "#121212", text: "#f0f0f0" };

export function App({ dark, children }) {
  return (
    <ThemeProvider theme={dark ? darkTheme : lightTheme}>
      {children}
    </ThemeProvider>
  );
}
```

Here `lightTheme` is the matching object for light mode.

## 97: Why might a CSS-in-JS theme cause re-renders?

If the theme comes from React context, every component that reads it re-renders when the value changes. Setting a CSS variable on the root updates the color without a React render. For large apps, using variables for colors and context only for structure reduces the work.

## 98: What is the CSS custom property approach versus a JavaScript theme object?

A CSS variable is resolved by the browser and needs no JavaScript on each element. A JavaScript object gives you typed values and logic, but it needs a render or a class on each component. Use variables for colors that change with the theme, and use the object for rules that need logic.

## 99: How do you prevent a theme change from breaking an open modal or dialog?

Modals usually use the same tokens, so they update with the page. Check that the dialog's backdrop and border still contrast in dark mode. Also check that focus styles remain visible, since focus rings often use a fixed color.

## 100: What should a team check before shipping a new dark theme?

Check contrast for text, icons and borders in both themes. Test native controls such as inputs, selects and scrollbars. Check images and logos, third-party widgets, focus styles and status colors. Test the theme toggle with the keyboard, check that the first paint has no flash, and run automated contrast tests.

# Advanced Questions (101-150)

## 101: How does the used color scheme get decided for an element?

The browser computes a used color scheme for each element from its `color-scheme` value, the user's preference and the value inherited from its parent. The used scheme decides what `light-dark()` returns and which default colors and native controls the browser draws. If a parent is set to `dark` and a child sets `color-scheme: light`, the child uses light and its children inherit that.

## 102: How do you opt a nested element out of a dark section?

Set `color-scheme: light` on the nested element. Its `light-dark()` values then resolve to the light option, and its built-in controls, such as inputs and scrollbars, switch to light too. Its children inherit the light scheme unless they set their own value.

```css
.dark-section {
  color-scheme: dark;
}

.light-card {
  color-scheme: light;
}
```

## 103: How can the server use the user's color scheme preference during SSR?

Modern Chromium browsers send a `Sec-CH-Prefers-Color-Scheme` client hint, but only after the server asks with an `Accept-CH` response header. The server can then read the header and render the right class on `<html>` in the first response. Add `Vary: Sec-CH-Prefers-Color-Scheme` so caches store each variant separately. Other browsers do not send this hint yet, so keep a cookie or script fallback.

```js
import http from "node:http";

http
  .createServer((req, res) => {
    res.setHeader("Accept-CH", "Sec-CH-Prefers-Color-Scheme");
    res.setHeader("Vary", "Sec-CH-Prefers-Color-Scheme");

    const pref =
      req.headers["sec-ch-prefers-color-scheme"] === "dark" ? "dark" : "light";
    res.setHeader("Content-Type", "text/html; charset=utf-8");
    res.end(`<!doctype html><html class="${pref}"><body>Hi</body></html>`);
  })
  .listen(3000);
```

## 104: What caching problem does a theme cookie create?

If a CDN or shared cache stores the HTML without knowing the page depends on the cookie, one user's theme can be served to another user. Add `Vary: Cookie` to responses that depend on the theme cookie, or move the theme to a separate request for the stylesheet or a small script. Without the header, a cache can serve the wrong theme to every visitor.

## 105: How do you keep the inline theme script working with a strict Content Security Policy?

A strict CSP blocks inline scripts unless they match a hash or a nonce. For a fixed script, compute a SHA-256 hash of its exact text and add it to `script-src`. For a script generated per request, use a nonce and set the same value on the script tag.

```js
import crypto from "node:crypto";

const themeScript = `(function(){var t=localStorage.getItem('theme')||'system';
document.documentElement.dataset.theme=t==='dark'||(t==='system'&&matchMedia('(prefers-color-scheme: dark)').matches)?'dark':'light';})();`;

const hash = crypto.createHash("sha256").update(themeScript).digest("base64");
const cspHeader = `script-src 'sha256-${hash}'`;
```

The hash must be computed from the same string the browser receives, including whitespace.

## 106: Why does a nonce-based inline script need a new nonce per request?

A nonce is only secret if it changes for each response. If the same nonce is reused, an attacker who sees one page can inject a script that uses it. Generate a random value with `crypto.randomBytes` for each request, put it in the CSP header and on the script tag.

## 107: How can you derive a dark variant of a brand color with relative color syntax?

Use `oklch(from ...)` with `calc()` to change lightness or chroma from an existing token. This keeps the hue of the brand while adjusting the other channels. It is useful for hover and dark-theme variants without a separate hard-coded value.

```css
:root {
  --accent: oklch(0.62 0.19 260);
  --accent-hover: oklch(from var(--accent) calc(l - 0.06) c h);
}

[data-theme="dark"] {
  --accent: oklch(from var(--accent) calc(l + 0.08) calc(c * 0.8) h);
}
```

## 108: Why use OKLCH for generating theme palettes?

OKLCH separates lightness, chroma and hue in a way that is closer to human perception than HSL. Equal steps in `L` look like equal steps in brightness, so a palette generated by changing only lightness has consistent contrast steps. In HSL, the same change in lightness can look very different across hues.

## 109: How do you build a set of dark surfaces with color-mix()?

`color-mix()` blends two colors in a chosen color space. Mixing a surface color with white at a small percentage gives a raised surface in dark mode, and the result follows the theme tokens.

```css
[data-theme="dark"] {
  --surface: #121212;
  --surface-raised: color-mix(in oklab, var(--surface), white 8%);
}
```

## 110: How do cascade layers help with theme overrides?

`@layer` lets you put theme rules in a named layer with a known order. Rules in later layers win over earlier ones no matter their selector specificity. This avoids specificity wars when a third-party stylesheet or a component sets its own colors.

```css
@layer reset, base, theme, components, overrides;

@layer theme {
  [data-theme="dark"] {
    --surface: #121212;
  }
}
```

## 111: What goes wrong when theme variables are defined in several stylesheets?

The winning value depends on load order and specificity, which can change as the bundle changes. A component stylesheet can set a token that the theme file should own, and the page looks right in one build and wrong in another. Keep token definitions in one place, and use layers to make the order explicit.

## 112: Do CSS custom properties cross the Shadow DOM boundary?

Yes. Custom properties inherit into shadow trees, so a web component can read a token from the page, and the page can set a token that a component uses. This is the main way to theme web components. For styles inside the shadow tree that need to be overridden from outside, the component can expose named parts with `part` attributes, and the page can style them with `::part()`.

```html
<my-card>
  <!-- inside the component's shadow root: <div part="header">...</div> -->
</my-card>
```

```css
my-card::part(header) {
  background: var(--surface-raised);
}
```

## 113: How do you theme a web component without leaking styles?

Read tokens with `var()` inside the shadow root, and avoid setting global variables inside the component. Expose only the tokens that consumers should change. Keep the component's own defaults in a `:host` rule, so a page can override them with normal inheritance.

## 114: How expensive is changing a theme with CSS variables on :root?

Changing a custom property on `:root` makes the browser recompute styles for the elements that use it. The cost depends on how many elements read the variable and how much work their styles cause. Layout is not always affected, but paint is. For very large DOM trees, a theme change can take noticeable time, so measure it with the Performance panel.

## 115: What is the difference between WCAG 2 contrast and APCA?

WCAG 2 uses a simple ratio based on relative luminance and gives the 4.5:1 and 3:1 thresholds used in the current standard. APCA (Advanced Perceptual Contrast Algorithm) is a newer model that accounts for polarity, font size and weight. It is part of the WCAG 3 draft and is not the normative requirement today. Use WCAG 2 for compliance, and APCA as an extra check for light text on dark backgrounds.

## 116: Are disabled controls required to meet contrast rules?

WCAG exempts inactive user interface components from the contrast requirement. A disabled button does not need 4.5:1 text contrast. Still, users must be able to tell that the control is disabled, so the disabled state should look different from the enabled state in both themes.

## 117: How should SVG icons behave in forced colors mode?

In forced colors mode, the browser replaces colors with system colors. SVGs that use `fill` or `stroke` with fixed hex colors can lose their meaning, while `currentColor` maps to a system color. Use `currentColor` for icons, and add `forced-color-adjust` only when a specific element needs to keep its own colors.

## 118: How do you handle printing in a dark theme?

Dark backgrounds use a lot of ink and often print poorly. Add a print stylesheet that sets light colors for the page, or use `color-scheme: light` inside `@media print`. Check that text contrast holds on paper, since light gray text on white can disappear.

```css
@media print {
  :root {
    color-scheme: light;
    --surface: #ffffff;
    --text: #000000;
  }
}
```

## 119: How can a service worker show a stale theme?

If the service worker caches the HTML shell, the cached page can use the theme from the time it was saved. A cookie-based theme or a script that reads `localStorage` on each load fixes this, because the cached HTML does not carry the theme. Avoid caching the document with a theme baked in, or use a network-first strategy for the shell.

## 120: How do you handle a theme in React Server Components?

Server components cannot use React context or hooks such as `useState`. Read the theme from a cookie on the server, for example with `cookies()` from `next/headers` in Next.js, and pass it to the layout. Client components then handle the toggle and write the cookie.

```jsx
import { cookies } from "next/headers";

export default async function RootLayout({ children }) {
  const cookieStore = await cookies();
  const theme = cookieStore.get("theme")?.value === "dark" ? "dark" : "light";

  return (
    <html lang="en" data-theme={theme}>
      <body>{children}</body>
    </html>
  );
}
```

## 121: What is the trade-off of a theme provider that holds theme state in React?

Every component that reads the context re-renders when the value changes, and the first render cannot know the theme on the server without extra work. It is simple for small apps, but large trees can see a noticeable update. Moving colors to CSS variables and keeping only logic in React reduces the cost.

## 122: How do you debug a dark mode bug that only shows in Safari?

Reproduce the bug on the same device and version first, then compare computed styles in Safari Web Inspector against Chrome DevTools. Check which `light-dark()` values, `color-scheme` settings and `@property` registrations the browser applies. Test with the Rendering emulation for `prefers-color-scheme` in Chrome as a first step, and confirm in the real browser before fixing.

## 123: How do you emulate dark mode in Chrome DevTools?

Open the Rendering panel, find "Emulate CSS media feature prefers-color-scheme", and choose dark. You can also use the command menu and search for "Rendering". This changes the media query value for the page without changing the OS setting.

## 124: What is a common cause of a dark mode bug in embedded code editors and charts?

Canvas-based charts and editors do not read CSS variables automatically. Their colors are set in JavaScript, so they stay in the old theme after a switch. Read the tokens with `getComputedStyle` and redraw the chart when the theme changes.

```js
function readToken(name) {
  return getComputedStyle(document.documentElement)
    .getPropertyValue(name)
    .trim();
}

const textColor = readToken("--text-primary");
```

## 125: How would you design a theme system for a white-label SaaS product?

Use a three-layer token model: primitives, semantic tokens and per-tenant brand values. Store tenant brand values in a small JSON file or database row, and generate CSS variables on the server with a stable cache key. Validate each tenant's colors for contrast when they are saved. Keep the component library unchanged, so new tenants need only data, not code.

## 126: How do you migrate a large codebase from hard-coded colors to tokens?

Add a token layer first, then replace colors in batches by component. Use a stylelint rule to flag raw color values, and a codemod to map known hex values to tokens. Review visual changes with screenshots in both themes to catch values that do not map cleanly.

## 127: Which stylelint rules help enforce theme tokens?

The `declaration-property-value-disallowed-list` rule can block raw color values on properties such as `color` and `background-color`. Pair it with a list of allowed token patterns, so the rule passes for `var(--text-primary)` and fails for `#111827`. This keeps new code on the token system.

```json
{
  "rules": {
    "declaration-property-value-disallowed-list": {
      "color": ["/^#/"],
      "background-color": ["/^#/"]
    }
  }
}
```

## 128: How do you deprecate a design token?

Keep the old token name as an alias that points to the new token, mark it as deprecated in the token source, and log a warning in the build or linter. Remove it in a major release after the consumers have migrated. Changing a value silently breaks dark mode for every consumer that relied on the old meaning.

## 129: What contrast rules apply to focus rings?

WCAG 2.2 requires a focus indicator with a contrast of at least 3:1 against adjacent colors. A focus ring that is a dark gray on a dark surface can disappear. Use a token for focus that is tested in both themes, and make it thick enough to see.

## 130: What contrast rules apply to borders that define a control?

If a border is the only visual cue for a control such as a text input, it must have at least 3:1 contrast against the background. Dark mode borders are often too faint, so check them in the theme, not only the text colors.

## 131: How do you handle images with transparent backgrounds in dark mode?

A transparent PNG or SVG takes the color of the page behind it. Dark logos disappear on dark backgrounds, and light logos disappear on light ones. Provide a variant for each theme, or add a subtle backdrop shape behind the image so its edges stay visible.

## 132: What is the risk of CSS filter on large parts of a page?

A filter, such as `filter: invert()` or `brightness()`, creates a new compositing layer and can be slow on large or animated content. It also changes the look of images and text unexpectedly. Prefer tokens and image variants over filters for theme changes.

## 133: How do you theme a third-party editor, such as Monaco or CodeMirror?

Both have their own theme APIs, so you cannot rely on CSS variables alone for every part of the editor. Map your tokens into the editor's theme definition, and switch the editor theme when the page theme changes. Check the editor's gutter, selection and cursor colors, since they are often set by the editor and not by your CSS.

## 134: How do you respect a user's dark mode in email newsletters?

Email clients handle `prefers-color-scheme` inconsistently, and many ignore it or invert colors on their own. Use simple colors with high contrast, avoid background images, and test in several clients. Some clients change colors on their own, so use transparent images with clear edges.

## 135: How do you apply dark mode to a native mobile wrapper, such as a web view?

The web view follows the OS setting only if the app passes it through. Set the native appearance on the wrapper, then sync the theme to the page with a bridge message or a query parameter. The page's `prefers-color-scheme` may not match the app's setting, so pick one source of truth.

## 136: How do you control the theme in an Electron app?

Electron's `nativeTheme` module sets the theme for the app. Set `nativeTheme.themeSource` to `'light'`, `'dark'` or `'system'`, and listen to the `updated` event to respond to changes. The renderer can read the value from the main process through IPC.

```js
const { app, BrowserWindow, nativeTheme } = require("electron");

app.whenReady().then(() => {
  nativeTheme.themeSource = "dark";
  new BrowserWindow({ width: 800, height: 600 });
});

nativeTheme.on("updated", () => {
  console.log(nativeTheme.shouldUseDarkColors);
});
```

## 137: How do you handle a user-chosen accent color in a themed app?

Pick a color from the user's input, convert it to OKLCH, then clamp its lightness so text on top of it still meets contrast. Check the result against the surface colors for both themes. Reject or adjust colors that fail, and show the user a preview.

## 138: How does color interpolation affect gradients in dark mode?

Gradients interpolate in sRGB by default, and the middle of a gradient can look muddy. You can choose the color space with `in`, such as `linear-gradient(in oklch, ...)`, to keep colors bright. This matters on dark surfaces where a gray middle can look dull.

```css
.hero {
  background: linear-gradient(in oklch, #2563eb, #db2777);
}
```

## 139: What is wide gamut color and how does it fit into theming?

Displays with the Display P3 gamut can show more saturated colors than sRGB. You can define a color with `color(display-p3 ...)` and wrap it in `@supports` so browsers without support keep the sRGB value. Wide gamut accents can look striking on dark surfaces, but always test contrast with the sRGB value, since users on standard screens see that version.

Do not use a duplicate declaration on a custom property for the fallback. Custom property values are not validated, so the second declaration always wins, even where the browser cannot draw it.

```css
.button {
  background: #2563eb;
}

@supports (color: color(display-p3 0 0 1)) {
  .button {
    background: color(display-p3 0.15 0.39 0.92);
  }
}
```

## 140: How do you test a theme across many devices and browsers?

Use automated screenshots in both schemes with a visual regression tool, and run them across the browsers you support. Add contrast checks to the same run, and include a few real devices for OLED and forced colors. Keep a small list of known differences, so reviewers know which ones are expected.

## 141: How do you decide between a class, a data attribute and a media query for the theme?

Use a media query for the system default, a data attribute or class for the user's explicit choice, and CSS variables for the values. This keeps each part simple. A data attribute is clear for theme names, while a class works well with utility frameworks that expect one.

## 142: How do you make a theme change safe for screen readers?

Visual changes do not announce themselves, so a theme switch needs a label change or a status message, such as "Dark mode on". Avoid moving focus when the theme changes, and make sure the toggle keeps its keyboard focus after the switch.

## 143: How do you version a design token package in a monorepo?

Treat the token package as a public API. Use semantic versioning, changelogs and deprecation periods. A change that renames a token or changes its meaning is a breaking change. Build the CSS in the package and publish it, so apps consume a stable file.

## 144: How do you avoid a theme mismatch between micro-frontends?

Each micro-frontend loads its own CSS, so token values can drift. Share the token source through a package or a single CSS file loaded by the shell. The shell sets the theme attribute on `<html>`, and each micro-frontend reads the same variables.

## 145: How would you handle a flash of wrong theme in a streaming SSR app?

Put the theme script in the first chunk of HTML, before any streamed content, so it runs before the body renders. Set the theme attribute in the shell layout rather than in a component that streams later. Check that the CSS for the root tokens is in the head and not loaded after the content.

## 146: How do you handle theme changes in a long-running SPA without reloading?

Update the attribute on `<html>`, save the choice, and let CSS variables update the page. Avoid re-running all data fetching or re-mounting components. Test the page with a large DOM to check the cost of the update, and use transitions only where they help.

## 147: Why should you avoid applying a theme with inline styles on every element?

Inline styles set a value on each element, so changing the theme means updating every element. They also override stylesheet rules and make later changes hard. Setting tokens once on `:root` or on the theme attribute is simpler and cheaper.

## 148: What is the role of the color-scheme value in native form controls?

Native controls such as checkboxes, date pickers and scrollbars use the used color scheme to choose their colors. Setting `color-scheme: dark` on a section makes the controls dark without any custom CSS. This is useful for date pickers that would otherwise show a white popup on a dark page.

## 149: How do you validate user-provided themes or tokens at runtime?

Parse each color with a CSS color parser, reject values that are not valid colors, and compute contrast against the surfaces for each theme. Use a whitelist of token names, so user input cannot set arbitrary variables or inject styles. Apply values with `style.setProperty()` instead of building CSS strings.

```js
const ALLOWED = new Set(["--accent", "--surface"]);

function applyUserToken(name, value) {
  if (!ALLOWED.has(name)) return false;
  if (!CSS.supports("color", value)) return false;
  document.documentElement.style.setProperty(name, value);
  return true;
}
```

## 150: How would you explain the full theming architecture of a large product to a new engineer?

Start with the source of truth: primitive and semantic tokens, stored in one place and built into CSS. Explain the attributes that choose the mode and brand, how the first paint is set by an inline script or the server, and how the user's choice is stored. Then cover the component rules, the testing for contrast and visuals, and the process for adding a brand or changing a token.
