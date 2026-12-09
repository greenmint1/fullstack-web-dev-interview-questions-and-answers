# Design Systems Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about design systems: 50 easy, 50 moderate and 50 advanced. The token examples follow the W3C Design Tokens Format Module 2025.10, the first stable version of the spec. Code examples use plain CSS, JavaScript, TypeScript, React and Storybook 9, but most of the ideas apply to any stack.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a design system?](#1-what-is-a-design-system)
- [2: How is a design system different from a component library?](#2-how-is-a-design-system-different-from-a-component-library)
- [3: What are the main parts of a design system?](#3-what-are-the-main-parts-of-a-design-system)
- [4: What are design tokens?](#4-what-are-design-tokens)
- [5: What is the difference between a design token and a raw value?](#5-what-is-the-difference-between-a-design-token-and-a-raw-value)
- [6: What is a primitive token?](#6-what-is-a-primitive-token)
- [7: What is a semantic token?](#7-what-is-a-semantic-token)
- [8: What is a component token?](#8-what-is-a-component-token)
- [9: Why do design systems use layers of tokens?](#9-why-do-design-systems-use-layers-of-tokens)
- [10: What does a design token look like in the W3C format?](#10-what-does-a-design-token-look-like-in-the-w3c-format)
- [11: What does the $type property do in the W3C token format?](#11-what-does-the-type-property-do-in-the-w3c-token-format)
- [12: What is a token alias?](#12-what-is-a-token-alias)
- [13: What is a common naming pattern for tokens?](#13-what-is-a-common-naming-pattern-for-tokens)
- [14: How do tokens reach the browser in CSS?](#14-how-do-tokens-reach-the-browser-in-css)
- [15: How do you declare design tokens as CSS custom properties?](#15-how-do-you-declare-design-tokens-as-css-custom-properties)
- [16: What is the difference between a theme and a mode?](#16-what-is-the-difference-between-a-theme-and-a-mode)
- [17: How do you switch between light and dark themes with CSS?](#17-how-do-you-switch-between-light-and-dark-themes-with-css)
- [18: What does the color-scheme property do?](#18-what-does-the-color-scheme-property-do)
- [19: What is a style guide, and how is it different from a design system?](#19-what-is-a-style-guide-and-how-is-it-different-from-a-design-system)
- [20: What is a pattern library?](#20-what-is-a-pattern-library)
- [21: What does a source of truth mean in a design system?](#21-what-does-a-source-of-truth-mean-in-a-design-system)
- [22: What are Figma variables, and how do they relate to design tokens?](#22-what-are-figma-variables-and-how-do-they-relate-to-design-tokens)
- [23: What is a component API?](#23-what-is-a-component-api)
- [24: What is the difference between a variant and a state?](#24-what-is-the-difference-between-a-variant-and-a-state)
- [25: What is composition in component design?](#25-what-is-composition-in-component-design)
- [26: What is a primitive component?](#26-what-is-a-primitive-component)
- [27: What is Storybook?](#27-what-is-storybook)
- [28: What is a story in Storybook?](#28-what-is-a-story-in-storybook)
- [29: What is semantic versioning?](#29-what-is-semantic-versioning)
- [30: What counts as a breaking change in a design system?](#30-what-counts-as-a-breaking-change-in-a-design-system)
- [31: Why keep a changelog?](#31-why-keep-a-changelog)
- [32: What does accessibility mean for a design system?](#32-what-does-accessibility-mean-for-a-design-system)
- [33: What is the WCAG contrast requirement for normal text?](#33-what-is-the-wcag-contrast-requirement-for-normal-text)
- [34: Why does a design system define a spacing scale?](#34-why-does-a-design-system-define-a-spacing-scale)
- [35: What is a type scale?](#35-what-is-a-type-scale)
- [36: Why is documentation important in a design system?](#36-why-is-documentation-important-in-a-design-system)
- [37: What is a governance model for a design system?](#37-what-is-a-governance-model-for-a-design-system)
- [38: What is adoption in the context of a design system?](#38-what-is-adoption-in-the-context-of-a-design-system)
- [39: What is an icon library in a design system?](#39-what-is-an-icon-library-in-a-design-system)
- [40: What is a design token build pipeline?](#40-what-is-a-design-token-build-pipeline)
- [41: What is Style Dictionary?](#41-what-is-style-dictionary)
- [42: How do you run a basic Style Dictionary build in Node.js?](#42-how-do-you-run-a-basic-style-dictionary-build-in-nodejs)
- [43: What is a breakpoint token?](#43-what-is-a-breakpoint-token)
- [44: What is a motion token?](#44-what-is-a-motion-token)
- [45: What is the difference between a design system and a UI kit?](#45-what-is-the-difference-between-a-design-system-and-a-ui-kit)
- [46: What is a headless component?](#46-what-is-a-headless-component)
- [47: What is visual regression testing?](#47-what-is-visual-regression-testing)
- [48: How do you deprecate a component?](#48-how-do-you-deprecate-a-component)
- [49: What is the difference between a design token and a CSS class?](#49-what-is-the-difference-between-a-design-token-and-a-css-class)
- [50: Why does a design system need a team that owns it?](#50-why-does-a-design-system-need-a-team-that-owns-it)

### Moderate Questions (51-100)

- [51: How do you organize token files in a repository?](#51-how-do-you-organize-token-files-in-a-repository)
- [52: How do you export the same tokens to CSS, JavaScript and iOS?](#52-how-do-you-export-the-same-tokens-to-css-javascript-and-ios)
- [53: How do you add a theme to a token build?](#53-how-do-you-add-a-theme-to-a-token-build)
- [54: How do you support multiple brands from one design system?](#54-how-do-you-support-multiple-brands-from-one-design-system)
- [55: How do you implement dark mode with CSS custom properties?](#55-how-do-you-implement-dark-mode-with-css-custom-properties)
- [56: How do you prevent a flash of the wrong theme on page load?](#56-how-do-you-prevent-a-flash-of-the-wrong-theme-on-page-load)
- [57: How do you scope component tokens to one component?](#57-how-do-you-scope-component-tokens-to-one-component)
- [58: How would you build a Button component with variants in React?](#58-how-would-you-build-a-button-component-with-variants-in-react)
- [59: What is the difference between a compound component and a render prop?](#59-what-is-the-difference-between-a-compound-component-and-a-render-prop)
- [60: How do you build a polymorphic component in React?](#60-how-do-you-build-a-polymorphic-component-in-react)
- [61: How do you type component props with variants in TypeScript?](#61-how-do-you-type-component-props-with-variants-in-typescript)
- [62: How do refs work in React 19 for design system components?](#62-how-do-refs-work-in-react-19-for-design-system-components)
- [63: How do you use CSS cascade layers in a design system?](#63-how-do-you-use-css-cascade-layers-in-a-design-system)
- [64: What are container queries, and where do they help components?](#64-what-are-container-queries-and-where-do-they-help-components)
- [65: How do you write a play function test in Storybook?](#65-how-do-you-write-a-play-function-test-in-storybook)
- [66: How do you add accessibility checks to Storybook?](#66-how-do-you-add-accessibility-checks-to-storybook)
- [67: How do you run visual regression tests in CI?](#67-how-do-you-run-visual-regression-tests-in-ci)
- [68: How do you write a unit test for a design system component?](#68-how-do-you-write-a-unit-test-for-a-design-system-component)
- [69: How do you generate props documentation automatically?](#69-how-do-you-generate-props-documentation-automatically)
- [70: How do you migrate consumers when a token is renamed?](#70-how-do-you-migrate-consumers-when-a-token-is-renamed)
- [71: How do you release breaking changes safely?](#71-how-do-you-release-breaking-changes-safely)
- [72: What is a codemod, and when do design systems use one?](#72-what-is-a-codemod-and-when-do-design-systems-use-one)
- [73: How do you choose between a major and a minor release?](#73-how-do-you-choose-between-a-major-and-a-minor-release)
- [74: How do you manage releases in a monorepo with Changesets?](#74-how-do-you-manage-releases-in-a-monorepo-with-changesets)
- [75: Why do design systems often use a monorepo?](#75-why-do-design-systems-often-use-a-monorepo)
- [76: How do you publish a component package with modern module support?](#76-how-do-you-publish-a-component-package-with-modern-module-support)
- [77: Why use a real button element instead of a div with a click handler?](#77-why-use-a-real-button-element-instead-of-a-div-with-a-click-handler)
- [78: How do you manage focus in a modal dialog?](#78-how-do-you-manage-focus-in-a-modal-dialog)
- [79: How do you connect a form hint to its input?](#79-how-do-you-connect-a-form-hint-to-its-input)
- [80: How do you respect the reduced motion setting?](#80-how-do-you-respect-the-reduced-motion-setting)
- [81: How do you make an icon accessible?](#81-how-do-you-make-an-icon-accessible)
- [82: How do you enforce token usage in code?](#82-how-do-you-enforce-token-usage-in-code)
- [83: How do you measure design system adoption in code?](#83-how-do-you-measure-design-system-adoption-in-code)
- [84: How do you set up a contribution process?](#84-how-do-you-set-up-a-contribution-process)
- [85: What is federated governance, and how does it work day to day?](#85-what-is-federated-governance-and-how-does-it-work-day-to-day)
- [86: How do you support React and Web Components from one token source?](#86-how-do-you-support-react-and-web-components-from-one-token-source)
- [87: How do you keep icon imports small?](#87-how-do-you-keep-icon-imports-small)
- [88: How do you reduce CSS size in a design system?](#88-how-do-you-reduce-css-size-in-a-design-system)
- [89: How would you build a theme provider in React?](#89-how-would-you-build-a-theme-provider-in-react)
- [90: How do you let consumers override styles without breaking the system?](#90-how-do-you-let-consumers-override-styles-without-breaking-the-system)
- [91: How do you support right to left languages in a design system?](#91-how-do-you-support-right-to-left-languages-in-a-design-system)
- [92: How do you format numbers and dates inside components?](#92-how-do-you-format-numbers-and-dates-inside-components)
- [93: How do you test that token values meet contrast rules?](#93-how-do-you-test-that-token-values-meet-contrast-rules)
- [94: How would you calculate a WCAG contrast ratio in JavaScript?](#94-how-would-you-calculate-a-wcag-contrast-ratio-in-javascript)
- [95: What are elevation tokens?](#95-what-are-elevation-tokens)
- [96: How do you plan typography tokens for responsive text?](#96-how-do-you-plan-typography-tokens-for-responsive-text)
- [97: How do you handle design system documentation with MDX in Storybook?](#97-how-do-you-handle-design-system-documentation-with-mdx-in-storybook)
- [98: How do you support design handoff from Figma to code?](#98-how-do-you-support-design-handoff-from-figma-to-code)
- [99: How do you handle design system bugs reported by product teams?](#99-how-do-you-handle-design-system-bugs-reported-by-product-teams)
- [100: What is a good first milestone for a new design system?](#100-what-is-a-good-first-milestone-for-a-new-design-system)

### Advanced Questions (101-150)

- [101: How would you design a token architecture for several brands and platforms?](#101-how-would-you-design-a-token-architecture-for-several-brands-and-platforms)
- [102: What are the trade-offs between runtime CSS variables and build-time static values?](#102-what-are-the-trade-offs-between-runtime-css-variables-and-build-time-static-values)
- [103: How would you design nested theming scopes?](#103-how-would-you-design-nested-theming-scopes)
- [104: How do you keep a component API stable over many years?](#104-how-do-you-keep-a-component-api-stable-over-many-years)
- [105: When should you choose compound components over configuration props?](#105-when-should-you-choose-compound-components-over-configuration-props)
- [106: How do you type a polymorphic component so it is safe?](#106-how-do-you-type-a-polymorphic-component-so-it-is-safe)
- [107: How do you design a headless component with a state machine?](#107-how-do-you-design-a-headless-component-with-a-state-machine)
- [108: How do you implement a roving tabindex for a toolbar?](#108-how-do-you-implement-a-roving-tabindex-for-a-toolbar)
- [109: How do you make a date picker accessible?](#109-how-do-you-make-a-date-picker-accessible)
- [110: How do you handle SSR and hydration with a theme that depends on the user?](#110-how-do-you-handle-ssr-and-hydration-with-a-theme-that-depends-on-the-user)
- [111: How do you handle CSS-in-JS and server rendering for a design system?](#111-how-do-you-handle-css-in-js-and-server-rendering-for-a-design-system)
- [112: How do you support multiple major versions of a design system at once?](#112-how-do-you-support-multiple-major-versions-of-a-design-system-at-once)
- [113: How do you design a deprecation policy with a timeline?](#113-how-do-you-design-a-deprecation-policy-with-a-timeline)
- [114: How do you cut flaky visual regression tests?](#114-how-do-you-cut-flaky-visual-regression-tests)
- [115: How do you design a contribution model that scales?](#115-how-do-you-design-a-contribution-model-that-scales)
- [116: How do you decide between building a design system component and adopting an open-source base?](#116-how-do-you-decide-between-building-a-design-system-component-and-adopting-an-open-source-base)
- [117: What are the trade-offs of copy-paste components compared with an npm package?](#117-what-are-the-trade-offs-of-copy-paste-components-compared-with-an-npm-package)
- [118: How do you sync design tokens between Figma and code with conflicts?](#118-how-do-you-sync-design-tokens-between-figma-and-code-with-conflicts)
- [119: How do you secure the supply chain of a design system package?](#119-how-do-you-secure-the-supply-chain-of-a-design-system-package)
- [120: How do you isolate a design system embedded in a third party site?](#120-how-do-you-isolate-a-design-system-embedded-in-a-third-party-site)
- [121: How do you design theming for a widget that inherits from its host page?](#121-how-do-you-design-theming-for-a-widget-that-inherits-from-its-host-page)
- [122: How do you make large lists performant in design system components?](#122-how-do-you-make-large-lists-performant-in-design-system-components)
- [123: How do you budget bundle size for each component?](#123-how-do-you-budget-bundle-size-for-each-component)
- [124: How do you run accessibility tests in CI?](#124-how-do-you-run-accessibility-tests-in-ci)
- [125: How do you localize text in a design system?](#125-how-do-you-localize-text-in-a-design-system)
- [126: How do you design motion tokens so reduced motion is handled everywhere?](#126-how-do-you-design-motion-tokens-so-reduced-motion-is-handled-everywhere)
- [127: How do you choose an icon delivery strategy at scale?](#127-how-do-you-choose-an-icon-delivery-strategy-at-scale)
- [128: How do you handle a breaking change to a widely used component?](#128-how-do-you-handle-a-breaking-change-to-a-widely-used-component)
- [129: A design system has low adoption across product teams. What would you do?](#129-a-design-system-has-low-adoption-across-product-teams-what-would-you-do)
- [130: Two teams need different button variants. How do you handle that?](#130-two-teams-need-different-button-variants-how-do-you-handle-that)
- [131: A token change broke 200 visual snapshots. How do you triage it?](#131-a-token-change-broke-200-visual-snapshots-how-do-you-triage-it)
- [132: A release shipped a breaking change by mistake. What do you do?](#132-a-release-shipped-a-breaking-change-by-mistake-what-do-you-do)
- [133: How do you support an old browser with a token-based design?](#133-how-do-you-support-an-old-browser-with-a-token-based-design)
- [134: How do you keep design system docs in sync with the code?](#134-how-do-you-keep-design-system-docs-in-sync-with-the-code)
- [135: How do you define the accessibility contract of a component?](#135-how-do-you-define-the-accessibility-contract-of-a-component)
- [136: How do you handle theme specific images and illustrations?](#136-how-do-you-handle-theme-specific-images-and-illustrations)
- [137: How do you design density modes, such as compact and comfortable?](#137-how-do-you-design-density-modes-such-as-compact-and-comfortable)
- [138: How do you decide if a new component belongs in the system?](#138-how-do-you-decide-if-a-new-component-belongs-in-the-system)
- [139: Beyond adoption, what metrics show that a design system is working?](#139-beyond-adoption-what-metrics-show-that-a-design-system-is-working)
- [140: How do you handle a design system used with micro-frontends?](#140-how-do-you-handle-a-design-system-used-with-micro-frontends)
- [141: How do you share one token source with native iOS and Android apps?](#141-how-do-you-share-one-token-source-with-native-ios-and-android-apps)
- [142: How do you check visual parity across platforms?](#142-how-do-you-check-visual-parity-across-platforms)
- [143: How do modern CSS color functions help token design?](#143-how-do-modern-css-color-functions-help-token-design)
- [144: How do you handle dark mode beyond simply inverting colors?](#144-how-do-you-handle-dark-mode-beyond-simply-inverting-colors)
- [145: How do you make design tokens traceable and auditable?](#145-how-do-you-make-design-tokens-traceable-and-auditable)
- [146: How do you deprecate a token that is used in consumer CSS?](#146-how-do-you-deprecate-a-token-that-is-used-in-consumer-css)
- [147: How would you migrate from a legacy design system to a new one?](#147-how-would-you-migrate-from-a-legacy-design-system-to-a-new-one)
- [148: How would you set a roadmap and success criteria for the first year of a design system?](#148-how-would-you-set-a-roadmap-and-success-criteria-for-the-first-year-of-a-design-system)
- [149: How do you handle the design system team's own capacity when requests pile up?](#149-how-do-you-handle-the-design-system-teams-own-capacity-when-requests-pile-up)
- [150: What are the signs that a design system has failed, and how do you recover?](#150-what-are-the-signs-that-a-design-system-has-failed-and-how-do-you-recover)

---

# Easy Questions (1-50)

## 1: What is a design system?

A design system is a shared set of rules, components, tokens and guidelines that teams use to build a product's interface. It gives designers and developers one source of truth for colors, spacing, typography, buttons, forms and patterns. The goal is that a team can build a new screen fast and have it look and behave like the rest of the product.

## 2: How is a design system different from a component library?

A component library is only the code: reusable UI pieces such as buttons, inputs and modals. A design system includes that library, plus the design tokens behind it, the documentation, usage guidelines, accessibility rules and the process for changing it. A component library is one part of a design system, not the whole thing.

## 3: What are the main parts of a design system?

The usual parts are design tokens, a set of base (primitive) components, higher level components, documentation, and guidelines for layout, content and accessibility. Most systems also have a design kit in a tool like Figma, a release process, and a team that owns it. Each part depends on the others, so a change to a token can change many components.

## 4: What are design tokens?

Design tokens are named values that store design decisions. Instead of writing `#1e66f5` everywhere, you write a token such as `color-brand-primary` and use that name in code. Tokens can hold colors, spacing, font sizes, radii, shadows, durations and other values. They are the smallest shared building block of a design system.

## 5: What is the difference between a design token and a raw value?

A raw value is the literal thing, like `16px` or `#1e66f5`. A token gives that value a name that describes its purpose. If the brand color changes, you update one token and every place that uses it follows. Raw values scattered across a codebase make changes slow and error prone.

## 6: What is a primitive token?

A primitive token, sometimes called a global or base token, is a raw value with a name that describes what it is, not where it is used. Examples are `blue-600` or `space-4`. Primitives form the palette and scale that the rest of the system builds on. Components should rarely use primitives directly.

## 7: What is a semantic token?

A semantic token describes the purpose of a value, such as `color-text-danger` or `color-surface-default`. It usually points to a primitive. If you switch from light to dark theme, the semantic token can point to a different primitive, and the components do not need to change. Semantic tokens are the main layer that app code should use.

## 8: What is a component token?

A component token is a token scoped to one component, such as `button-background-primary` or `card-padding`. It usually points to a semantic token. Component tokens let a theme change the look of one component without touching the rest. Not every system needs them, and too many layers can make the system hard to follow.

## 9: Why do design systems use layers of tokens?

Layers separate what a value is from what it means and where it is used. Primitives hold the palette, semantic tokens hold intent, and component tokens hold local choices. This makes theming and rebranding much easier. A new brand can replace the primitive layer while keeping the same semantic and component names.

## 10: What does a design token look like in the W3C format?

The W3C Design Tokens Format Module uses JSON keys that start with a dollar sign. Each token has a `$value` and a `$type`. Groups are plain objects. Here is a small example:

```json
{
  "color": {
    "blue": {
      "600": { "$value": "#1e66f5", "$type": "color" }
    },
    "text": {
      "primary": { "$value": "{color.blue.600}", "$type": "color" }
    }
  },
  "space": {
    "4": { "$value": "16px", "$type": "dimension" }
  }
}
```

The `{color.blue.600}` value is an alias that points to another token.

## 11: What does the $type property do in the W3C token format?

The `$type` property tells tools how to read and convert the `$value`. Types include `color`, `dimension`, `fontFamily`, `fontWeight`, `duration`, `cubicBezier`, `shadow` and others. A build tool can use the type to output the right format for CSS, iOS or Android. Tokens without a type are harder to transform correctly.

## 12: What is a token alias?

An alias is a token whose value refers to another token by path, written in braces, such as `{color.blue.600}`. Aliases let semantic tokens point at primitives. When the primitive changes, every alias that points to it changes too. Build tools resolve aliases when they generate output.

## 13: What is a common naming pattern for tokens?

A common pattern is category, then concept, then variant or state, separated by hyphens or by nesting. Examples are `color-text-muted`, `color-border-focus` or `space-inline-sm`. The name should say what the token is for. Names based on looks, like `blue-light-2`, age badly when the brand changes.

## 14: How do tokens reach the browser in CSS?

Most web design systems expose tokens as CSS custom properties, also called CSS variables. You declare them on a selector such as `:root`, then read them with `var()`. This lets the browser apply a theme at runtime without a rebuild.

## 15: How do you declare design tokens as CSS custom properties?

Declare them on `:root` and use them with `var()`:

```css
:root {
  --color-blue-600: #1e66f5;
  --color-text-primary: var(--color-blue-600);
  --space-4: 16px;
}

.card {
  color: var(--color-text-primary);
  padding: var(--space-4);
}
```

The semantic token points to the primitive, so changing the primitive changes the text color.

## 16: What is the difference between a theme and a mode?

A theme is a full set of token values for a brand or visual style, such as the Acme theme or the Partner theme. A mode is a variation within a theme, such as light or dark, or compact or comfortable density. Many systems combine them: one brand theme with light and dark modes.

## 17: How do you switch between light and dark themes with CSS?

One common approach is to set a data attribute on the root element and override the semantic tokens in a selector for it:

```css
:root {
  --color-surface: #ffffff;
  --color-text: #111827;
}

:root[data-theme="dark"] {
  --color-surface: #0f172a;
  --color-text: #f8fafc;
}
```

Some systems also respond to the user's system setting with `@media (prefers-color-scheme: dark)`.

## 18: What does the color-scheme property do?

The CSS `color-scheme` property tells the browser which color schemes the page supports. Setting `:root { color-scheme: light dark; }` makes built-in controls such as scrollbars, form fields and the default canvas match the active scheme. It does not replace your own tokens. It only affects browser-provided UI.

## 19: What is a style guide, and how is it different from a design system?

A style guide is a document that sets rules for visual style, such as logo use, colors, fonts and tone of voice. A design system goes further. It includes working code, reusable components, tokens and a process for changing them. A style guide tells people what to do, while a design system gives them the parts to do it.

## 20: What is a pattern library?

A pattern library is a collection of common UI patterns, such as a login form, a search bar with filters or an empty state. Patterns combine several components into a solution for a common task. They show how to use the components together. Many design systems have both components and patterns.

## 21: What does a source of truth mean in a design system?

A source of truth is the one place where a value or rule is defined, and everything else is generated or read from it. For tokens, this is often a JSON token file or a design tool's variables. If two places define the same color, they will drift apart. A single source avoids that.

## 22: What are Figma variables, and how do they relate to design tokens?

Figma variables store values such as colors, numbers and strings that you can use in designs. They can have modes, such as light and dark, and they can alias other variables. Teams often treat Figma variables as the design side of their tokens, then sync them with the code tokens through a script or a plugin. The two need a clear owner and a sync process.

## 23: What is a component API?

A component API is the set of props, slots, events and refs that a consumer uses to work with a component. A good API is small, clear and hard to misuse. For a button, that might mean `variant`, `size`, `disabled` and `children`. Changes to the API are a common source of breaking changes.

## 24: What is the difference between a variant and a state?

A variant is a fixed visual or structural option that the consumer picks, such as `primary` or `secondary` on a button. A state is a condition that the component can be in at runtime, such as hover, focus, disabled or loading. Variants are usually props. States often come from user input or from props like `disabled`.

## 25: What is composition in component design?

Composition means building a UI by nesting components instead of adding many props to one component. For example, a `Card` can accept `Card.Header`, `Card.Body` and `Card.Footer` as children. Composition keeps each piece focused and lets consumers arrange them freely.

```jsx
<Card>
  <Card.Header>Invoice 102</Card.Header>
  <Card.Body>Paid on March 3</Card.Body>
</Card>
```

## 26: What is a primitive component?

A primitive component is a low level building block that handles layout or text, such as `Box`, `Stack`, `Inline`, `Text` or `Heading`. Higher level components are built from primitives. Primitives make it easy for teams to build custom layouts while still using tokens for spacing and type.

## 27: What is Storybook?

Storybook is an open source tool for building and documenting UI components in isolation. Each component can have one or more stories, which show it in a specific state. Teams use Storybook as a living catalog, a place to test components, and a source for visual tests. It supports React, Vue, Angular, Web Components and other frameworks.

## 28: What is a story in Storybook?

A story is one example of a component in a specific state, such as a primary button or a disabled button. In Storybook 9 with the Component Story Format 3, a story is an export from a file that describes a component.

```tsx
import type { Meta, StoryObj } from "@storybook/react-vite";
import { Button } from "./button";

const meta = {
  component: Button,
} satisfies Meta<typeof Button>;

export default meta;
type Story = StoryObj<typeof meta>;

export const Primary: Story = {
  args: { variant: "primary", children: "Save" },
};
```

## 29: What is semantic versioning?

Semantic versioning, or semver, is a way to number releases as `MAJOR.MINOR.PATCH`. A patch fixes a bug without changing the public API. A minor adds features in a backward compatible way. A major includes breaking changes. Design systems use semver so consumers know how much effort an upgrade will take.

## 30: What counts as a breaking change in a design system?

A breaking change is any change that forces consumers to edit their code or their output. Examples include removing a prop, renaming a token, changing a default value that alters layout, or changing the DOM structure in a way that breaks selectors. Visual changes can also be breaking if they affect many screens.

## 31: Why keep a changelog?

A changelog lists what changed in each release, grouped by type, such as added, changed, fixed and removed. It helps consumers decide when to upgrade and what to check. Changelogs also help the design system team keep track of its own history. Many teams generate them from commit messages or changesets.

## 32: What does accessibility mean for a design system?

Accessibility means that components work for people using assistive technology, keyboards, screen magnifiers and other tools. A design system should set good defaults, such as real button elements, labels for form fields and visible focus styles. Because every product uses the components, a fix in the system helps every product at once.

## 33: What is the WCAG contrast requirement for normal text?

WCAG 2.2 level AA requires a contrast ratio of at least 4.5 to 1 for normal text and 3 to 1 for large text and key UI parts such as icons and borders. Design systems should check contrast when they define color tokens, not only after the screens are built.

## 34: Why does a design system define a spacing scale?

A spacing scale is a set of fixed steps, such as 4, 8, 12, 16, 24 and 32 pixels. It keeps margins and padding consistent across the product. Teams pick from the scale instead of inventing new values, which makes layouts look more even and speeds up design reviews.

## 35: What is a type scale?

A type scale is a set of font sizes, line heights and weights that the design system uses for text. Examples include `text-sm`, `text-md` and `heading-lg`. A type scale keeps headings and body text consistent and makes it easier to support different screen sizes and user font settings.

## 36: Why is documentation important in a design system?

Documentation tells people what each component is for, how to use its props, when not to use it, and how it behaves with a keyboard or screen reader. Without docs, teams build their own versions of components, and the system loses its value. Good docs also include examples and do and don't guidance.

## 37: What is a governance model for a design system?

A governance model defines who owns the system, who can change it, and how decisions are made. A centralized model has one core team that builds everything. A federated model lets product teams contribute components under shared rules. Most mature systems use a mix of both.

## 38: What is adoption in the context of a design system?

Adoption is how much of the product uses the design system in place of custom code. Teams can measure it by the share of components that come from the system, or by the number of teams that use it. Low adoption usually points to missing components, slow release cycles or poor docs.

## 39: What is an icon library in a design system?

An icon library is a set of icons with a consistent style, size and naming scheme. Teams usually store icons as SVG and expose them as components or through a sprite. The library needs clear rules for size, stroke weight and accessible names so that icons look the same across the product.

## 40: What is a design token build pipeline?

A token build pipeline reads the token source files and generates outputs for each platform, such as CSS variables, JavaScript modules, iOS and Android files. The pipeline usually runs in CI when token files change. It makes sure all platforms get the same values from one source.

## 41: What is Style Dictionary?

Style Dictionary is an open source build tool that transforms design tokens into platform outputs. It reads token files, applies transforms and formats, and writes the results to files. It supports the W3C token format and works with CSS, Sass, JavaScript, iOS and Android outputs.

## 42: How do you run a basic Style Dictionary build in Node.js?

With Style Dictionary 4 or later, you create an instance with a config and call `buildAllPlatforms`. The example below writes a CSS file from JSON token files.

```js
import StyleDictionary from "style-dictionary";

const sd = new StyleDictionary({
  source: ["tokens/**/*.json"],
  platforms: {
    css: {
      transformGroup: "css",
      buildPath: "dist/",
      files: [
        {
          destination: "tokens.css",
          format: "css/variables",
        },
      ],
    },
  },
});

await sd.buildAllPlatforms();
```

## 43: What is a breakpoint token?

A breakpoint token stores a screen width at which the layout changes, such as `breakpoint-md` set to `768px`. Teams use breakpoint tokens to keep media queries consistent. CSS custom properties cannot be used directly inside media query conditions, so many teams keep breakpoints in a token file and use them in build tools or in documentation.

## 44: What is a motion token?

A motion token stores animation values, such as a duration, an easing curve or a delay. Examples are `motion-duration-fast` set to `150ms` and `motion-easing-standard` set to a cubic bezier curve. Motion tokens keep animations consistent, and they make it easier to reduce or remove motion for users who ask for it.

## 45: What is the difference between a design system and a UI kit?

A UI kit is a set of visual components, usually in a design tool, that designers can reuse. A design system includes the kit, the code implementation, tokens, guidelines and governance. A UI kit alone does not keep code and design in sync.

## 46: What is a headless component?

A headless component provides behavior and accessibility without any visual styles. The consumer supplies the markup and styles. Libraries such as Radix UI, React Aria and Ark UI offer headless components. Many design systems build on top of headless components so they can focus on look and feel.

## 47: What is visual regression testing?

Visual regression testing takes screenshots of components or pages and compares them with approved baseline images. If the pixels change beyond a set threshold, the test fails. It catches styling bugs that unit tests miss. Tools such as Chromatic and Playwright's screenshot assertions are common choices.

## 48: How do you deprecate a component?

You mark the component as deprecated in the docs and the code, often with a JSDoc tag and a console warning in development. You name a replacement and give a removal date or release. You also publish a migration guide so consumers can move at their own pace. Removal happens in a major release.

## 49: What is the difference between a design token and a CSS class?

A design token is a value with a name, such as a color or a spacing step. A CSS class is a selector that applies styles to elements. Tokens feed into classes and components, but a token is not a style rule. Some systems use utility classes, which are generated from tokens, as a third option.

## 50: Why does a design system need a team that owns it?

A design system needs ongoing work, such as fixing bugs, answering questions, reviewing contributions, writing docs and releasing new versions. Without a named team, the system goes stale and teams stop trusting it. The team also sets the standards that keep the system consistent over time.

# Moderate Questions (51-100)

## 51: How do you organize token files in a repository?

Many teams split tokens by layer and by category, such as `tokens/primitives/color.json`, `tokens/semantic/light.json` and `tokens/semantic/dark.json`. Each file has a clear owner and a small size. Build configs then list the folders they read. Keeping layers in separate folders makes reviews easier, because a change to a primitive is easy to tell apart from a change to a semantic token.

## 52: How do you export the same tokens to CSS, JavaScript and iOS?

You use one token source and one build config with several platforms. Each platform sets its own transform group and format. Style Dictionary, for example, can write CSS variables, a JavaScript module and a Swift file from the same JSON. The platform names and file layout stay in the config, and the token values are written once.

## 53: How do you add a theme to a token build?

Add a separate token file for each theme or mode, with the same token names and different values. Then build one CSS output per theme, or scope the values with a selector. Keeping names identical across themes is important. If a token exists in one theme but not another, a component can fall back to a wrong value with no error.

## 54: How do you support multiple brands from one design system?

Keep the components and semantic token names shared, and give each brand its own primitive values and optional semantic overrides. Load the brand's CSS on the page, or scope it with a class or data attribute. Test each brand with the same visual tests, so a change that breaks one brand is caught early.

## 55: How do you implement dark mode with CSS custom properties?

Define the semantic tokens on `:root` for light mode, then override them under a data attribute or a media query for dark mode. The components only use the semantic names, so they update without code changes. Check contrast in both modes, because a color that passes on white may fail on a dark background.

## 56: How do you prevent a flash of the wrong theme on page load?

If the theme is set by JavaScript after the page renders, the user may see the wrong colors for a moment. A common fix is a small inline script in the document head that reads the saved preference and sets the data attribute before the body is painted.

```html
<script>
  (function () {
    var saved = localStorage.getItem("theme");
    var system = window.matchMedia("(prefers-color-scheme: dark)").matches
      ? "dark"
      : "light";
    document.documentElement.dataset.theme = saved || system;
  })();
</script>
```

## 57: How do you scope component tokens to one component?

Define the component tokens on the component's own class, and point them at semantic tokens. A consumer can then override one value for one instance without touching the global token.

```css
.button {
  --button-bg: var(--color-brand-default);
  --button-text: var(--color-text-on-brand);
  background: var(--button-bg);
  color: var(--button-text);
}

.button--danger {
  --button-bg: var(--color-danger-default);
}
```

## 58: How would you build a Button component with variants in React?

Keep the variant and size props typed and map them to classes. Pass through the rest of the native button props, and use a real `button` element.

```tsx
import type { ComponentProps } from "react";

type ButtonProps = ComponentProps<"button"> & {
  variant?: "primary" | "secondary" | "danger";
  size?: "sm" | "md" | "lg";
};

export function Button({
  variant = "primary",
  size = "md",
  className,
  type = "button",
  ...props
}: ButtonProps) {
  const classes = ["button", `button--${variant}`, `button--${size}`, className]
    .filter(Boolean)
    .join(" ");
  return <button type={type} className={classes} {...props} />;
}
```

## 59: What is the difference between a compound component and a render prop?

A compound component is a set of related components that share state through context, such as `Tabs`, `Tabs.List` and `Tabs.Panel`. A render prop passes a function as a prop that returns UI, so the consumer controls the rendering. Compound components are easier to read in JSX. Render props give more control over markup but can become hard to follow when nested.

## 60: How do you build a polymorphic component in React?

A polymorphic component can render as a different element, such as a `Text` that renders as `p`, `span` or `h2`, through an `as` prop. The type must follow the element, so that the right props are allowed.

```tsx
import type { ElementType, ComponentPropsWithoutRef } from "react";

type TextProps<T extends ElementType> = {
  as?: T;
  tone?: "default" | "muted";
} & ComponentPropsWithoutRef<T>;

export function Text<T extends ElementType = "p">({
  as,
  tone = "default",
  ...props
}: TextProps<T>) {
  const Tag = as ?? "p";
  return <Tag data-tone={tone} {...props} />;
}
```

## 61: How do you type component props with variants in TypeScript?

Use union types for each variant and derive the props from a single map, so that the type and the styles stay in sync. A `Record` keyed by variant name is a simple way to make sure every variant has a style.

## 62: How do refs work in React 19 for design system components?

In React 19, `ref` is a normal prop for function components, so you no longer need `forwardRef` for most cases. A design system still needs to pass refs to the DOM element for focus management and measurement. Passing `ref` through the props object is enough for that.

```tsx
type InputProps = React.ComponentProps<"input">;

export function TextField({ ref, ...props }: InputProps) {
  return <input ref={ref} {...props} />;
}
```

## 63: How do you use CSS cascade layers in a design system?

Declare the order of layers once, then put each part of the system in its layer. Styles in a later layer win over earlier layers, no matter how specific the selectors are. This lets you keep a reset, tokens, components and app overrides in a fixed order without using `!important`.

```css
@layer reset, tokens, components, utilities;

@layer components {
  .button {
    padding: var(--space-2) var(--space-4);
  }
}
```

## 64: What are container queries, and where do they help components?

Container queries let a component change its layout based on the width of its parent container, not the viewport. This is useful for a card that appears in a wide main column and in a narrow sidebar. You set `container-type: inline-size` on the parent and then use `@container` rules in the component.

## 65: How do you write a play function test in Storybook?

A play function runs after a story renders and simulates user steps. In Storybook 9, you import the testing helpers from `storybook/test`.

```tsx
import { expect, userEvent, within } from "storybook/test";
import type { Meta, StoryObj } from "@storybook/react-vite";
import { Button } from "./button";

const meta = { component: Button } satisfies Meta<typeof Button>;
export default meta;
type Story = StoryObj<typeof meta>;

export const Clicked: Story = {
  args: { children: "Save" },
  play: async ({ canvasElement, args }) => {
    const canvas = within(canvasElement);
    await userEvent.click(canvas.getByRole("button", { name: "Save" }));
    await expect(canvas.getByRole("button")).toBeEnabled();
  },
};
```

## 66: How do you add accessibility checks to Storybook?

Storybook has an accessibility addon that runs axe-based checks on each story and shows violations in the panel. Developers can see issues while they work on a component. Automated checks catch many problems, but they do not replace manual testing with a keyboard and a screen reader.

## 67: How do you run visual regression tests in CI?

You can use a hosted service such as Chromatic, which snapshots each story, or Playwright's screenshot assertions against a running Storybook. In Playwright, you call `toHaveScreenshot` on a page and commit the baseline images. Review the diffs in each pull request before merging.

```js
import { test, expect } from "@playwright/test";

test("button looks right", async ({ page }) => {
  await page.goto("http://localhost:6006/iframe.html?id=button--primary");
  await expect(page).toHaveScreenshot("button-primary.png");
});
```

## 68: How do you write a unit test for a design system component?

Use Testing Library to render the component and query it the way a user would, by role and name. Then assert the behavior, such as a click calling a handler. Avoid testing class names or internal state, since those change often and do not show what the user sees.

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { it, expect, vi } from "vitest";
import { Button } from "./button";

it("calls onClick", async () => {
  const onClick = vi.fn();
  render(<Button onClick={onClick}>Save</Button>);
  await userEvent.click(screen.getByRole("button", { name: "Save" }));
  expect(onClick).toHaveBeenCalledOnce();
});
```

## 69: How do you generate props documentation automatically?

Storybook can read TypeScript types with react-docgen and build a props table for each component. Keep prop descriptions in the code, using JSDoc comments, so the docs update with the component. This avoids a separate list that drifts from the real API.

## 70: How do you migrate consumers when a token is renamed?

Keep the old name as an alias to the new name for at least one major release. The alias keeps existing consumers working. Add a warning in the docs and a lint rule that flags the old name, and publish a codemod or a find and replace guide. Remove the alias in the next major version.

## 71: How do you release breaking changes safely?

Batch breaking changes into a major release, and write a migration guide for each one. Use deprecation warnings in the last minor version before the major release, so teams can fix issues early. Test the upgrade on a sample app or on a few real products before you publish.

## 72: What is a codemod, and when do design systems use one?

A codemod is a script that rewrites source code automatically, usually using a syntax tree. Design systems use codemods for large renames or prop changes. Tools such as jscodeshift can apply the same change across many repositories. A codemod saves time and reduces mistakes in a migration.

## 73: How do you choose between a major and a minor release?

A minor release is right for new features and new props that do not change existing behavior. A major release is needed when an existing prop changes meaning, a default changes layout, a component is removed or a token is renamed without an alias. When in doubt, ask whether a consumer would need to change code to upgrade.

## 74: How do you manage releases in a monorepo with Changesets?

Changesets is a tool that records each change as a small markdown file and then generates versions and changelogs. A developer runs `npx changeset` to describe a change and its semver bump. In the release step, `npx changeset version` updates package versions, and `npx changeset publish` publishes them.

```bash
npx changeset
npx changeset version
npx changeset publish
```

## 75: Why do design systems often use a monorepo?

A monorepo keeps tokens, components, docs and build tools in one repository with shared tooling. Packages can depend on each other through workspaces, so a change to a token and its consumers can go in one pull request. The downside is that build and test times can grow, so tools that cache results and run only affected tasks help.

## 76: How do you publish a component package with modern module support?

Use the `exports` field in `package.json` to give each entry point an ESM and a types path. Mark the package as `"type": "module"` if it ships ESM, and avoid deep imports by listing only the entries you support. Consumers then get correct types and tree shaking.

```json
{
  "name": "@acme/ui",
  "version": "2.4.0",
  "type": "module",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js"
    },
    "./styles.css": "./dist/styles.css"
  }
}
```

## 77: Why use a real button element instead of a div with a click handler?

A native `button` is focusable, responds to Enter and Space, and announces its role to screen readers. A `div` with a click handler needs extra work for all of those, including `tabindex`, key handlers and a role. Using the right element is the simplest way to make a component accessible.

## 78: How do you manage focus in a modal dialog?

The native `dialog` element with `showModal()` traps focus, makes the rest of the page inert and handles the Escape key. You still need to return focus to the trigger when the dialog closes and to give the dialog a clear accessible name.

```js
const dialog = document.querySelector("#confirm");
const trigger = document.querySelector("#open-confirm");

trigger.addEventListener("click", () => dialog.showModal());
dialog.addEventListener("close", () => trigger.focus());
```

## 79: How do you connect a form hint to its input?

Give the hint an id and point the input's `aria-describedby` at it. The screen reader then reads the hint after the label. Also connect the label with `htmlFor` or by wrapping the input.

```tsx
<label htmlFor="email">Email</label>
<input id="email" type="email" aria-describedby="email-hint" />
<p id="email-hint">We will never share your email.</p>
```

## 80: How do you respect the reduced motion setting?

Use the `prefers-reduced-motion` media query to turn off or shorten animations for users who ask for less motion. The best place for this is in the motion tokens, so every component follows the same rule.

```css
:root {
  --motion-duration-fast: 150ms;
}

@media (prefers-reduced-motion: reduce) {
  :root {
    --motion-duration-fast: 0ms;
  }
}
```

## 81: How do you make an icon accessible?

Decorative icons should be hidden from assistive technology with `aria-hidden="true"`. Icons that carry meaning need an accessible name, either through `aria-label` on an element with `role="img"` or through visible text next to the icon. Do not rely on the icon alone to convey an action such as delete.

## 82: How do you enforce token usage in code?

A lint rule can block raw color values and spacing numbers in components, and push teams toward tokens. Stylelint plugins can check CSS, and ESLint rules can check styled code or JavaScript. Start with a warning, fix the existing violations, then turn the rule into an error.

## 83: How do you measure design system adoption in code?

Scan the codebase for imports from the design system package and count them by team or by product. You can also count the number of custom components that duplicate system ones. Track the trend over time, not only the total. A script that runs in CI makes the numbers easy to check.

## 84: How do you set up a contribution process?

Write a short guide for proposing a new component or a change. Ask for a written proposal, which many teams call an RFC, that describes the problem, the API and the accessibility needs. Set up review tiers so small fixes move fast and large changes get wider review. Keep the process simple enough that people will use it.

## 85: What is federated governance, and how does it work day to day?

In a federated model, product teams can build components and submit them to the shared library. A central team reviews them against the system's rules for API design, tokens and accessibility. Owners are named per component, usually in a CODEOWNERS file. This spreads the work, but it needs strong guidelines to keep quality even.

## 86: How do you support React and Web Components from one token source?

Keep the tokens as CSS custom properties, which both React and Web Components can read. For components, you can build the core in Lit and wrap it for React, or write React components that use the same class names and tokens. Web Components use custom elements, which you register with `customElements.define`.

```js
import { LitElement, html, css } from "lit";

class AcmeButton extends LitElement {
  static styles = css`
    button {
      background: var(--color-brand-default);
      color: var(--color-text-on-brand);
    }
  `;

  render() {
    return html`<button><slot></slot></button>`;
  }
}

customElements.define("acme-button", AcmeButton);
```

## 87: How do you keep icon imports small?

Export each icon as a named export from an ES module, so bundlers can tree shake unused icons. Avoid a single barrel file that imports everything at once, or check that your bundler removes the unused exports. Measure the bundle with a tool like size-limit to confirm.

## 88: How do you reduce CSS size in a design system?

Use CSS layers and a small set of tokens, avoid duplicate rules and generate only the utilities that are used. CSS modules or scoped styles can keep rules local to a component. Measure the output size on each release and set a budget, so growth is visible.

## 89: How would you build a theme provider in React?

A theme provider stores the current theme in context and sets the matching data attribute on the root element. Components read the theme through a hook. The provider should also save the choice and react to system changes.

```tsx
import { createContext, useContext, useEffect, useState } from "react";

type Theme = "light" | "dark";
const ThemeContext = createContext<{
  theme: Theme;
  setTheme: (t: Theme) => void;
}>({ theme: "light", setTheme: () => {} });

export function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [theme, setTheme] = useState<Theme>("light");

  useEffect(() => {
    document.documentElement.dataset.theme = theme;
  }, [theme]);

  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

export const useTheme = () => useContext(ThemeContext);
```

## 90: How do you let consumers override styles without breaking the system?

Offer a small set of supported hooks, such as props, slots, component tokens and `className` merging. Avoid asking consumers to target internal class names. Merge classes carefully, so the consumer's class does not silently remove the system's styles.

## 91: How do you support right to left languages in a design system?

Use CSS logical properties such as `margin-inline-start` and `padding-block` instead of left and right. Then the layout flips automatically when the `dir` attribute on the page is `rtl`. Icons that point in a direction may also need a flip, while icons such as checkmarks should not change.

```css
.menu-item {
  padding-inline-start: var(--space-4);
  border-inline-start: 2px solid var(--color-border-focus);
}
```

## 92: How do you format numbers and dates inside components?

Use the `Intl` APIs, such as `Intl.NumberFormat` and `Intl.DateTimeFormat`, with the current locale. Do not hard code separators or month names. Components should accept a locale from context, so that the whole product formats values in the same way.

```js
const price = new Intl.NumberFormat("de-DE", {
  style: "currency",
  currency: "EUR",
}).format(1234.5);
// "1.234,50 €"
```

## 93: How do you test that token values meet contrast rules?

Write a small script that reads the token file, resolves the foreground and background pairs, and calculates the WCAG contrast ratio. Fail the build if any pair is below the minimum. This catches problems when a token changes, before a designer or developer sees the screen.

## 94: How would you calculate a WCAG contrast ratio in JavaScript?

Convert each sRGB channel to linear light, compute the relative luminance, and then compute the ratio as `(L1 + 0.05) / (L2 + 0.05)`, where L1 is the lighter color.

```js
function channel(c) {
  const s = c / 255;
  return s <= 0.03928 ? s / 12.92 : ((s + 0.055) / 1.055) ** 2.4;
}

function luminance([r, g, b]) {
  return 0.2126 * channel(r) + 0.7152 * channel(g) + 0.0722 * channel(b);
}

export function contrastRatio(a, b) {
  const [light, dark] = [luminance(a), luminance(b)].sort((x, y) => y - x);
  return (light + 0.05) / (dark + 0.05);
}

// contrastRatio([255, 255, 255], [0, 0, 0]) === 21
```

## 95: What are elevation tokens?

Elevation tokens define shadows or surface levels that show how far a component sits above the page. Examples are `elevation-1` for a card and `elevation-3` for a menu. In dark mode, shadows are hard to see, so many systems also change the surface color at each level.

## 96: How do you plan typography tokens for responsive text?

Define a fluid type scale with `clamp()`, so text grows smoothly between a minimum and maximum size. Keep the steps in tokens, and do not let each component pick its own font size. Test with browser font size settings to check that layouts still fit.

```css
:root {
  --text-lg: clamp(1.125rem, 1rem + 0.5vw, 1.5rem);
}
```

## 97: How do you handle design system documentation with MDX in Storybook?

Write docs pages in MDX next to the component, so prose, examples and live stories sit together. Use the docs blocks to show a story and its code. Keep the examples small and show the do and don't cases with the reasons.

## 98: How do you support design handoff from Figma to code?

Agree on shared token names, then sync the Figma variables with the token files through a plugin or a script. Give developers a link to the component in Storybook next to the Figma frame. Review differences in a pull request, so design and code changes are reviewed together.

## 99: How do you handle design system bugs reported by product teams?

Ask for a minimal reproduction, a Storybook link or a code sample, and the browser and screen reader in use. Triage the bug by severity and by how many teams it affects. Add a test for the bug before fixing it, so it does not come back.

## 100: What is a good first milestone for a new design system?

A good first milestone is a small, working core: tokens for color, space and type, a handful of primitive and form components, one theme and docs with Storybook. Ship it to one pilot product, collect feedback and fix gaps before you add more components. A small system that teams use is better than a large one that nobody trusts.

# Advanced Questions (101-150)

## 101: How would you design a token architecture for several brands and platforms?

Split tokens into primitives, semantic tokens and component tokens, and keep the names the same across every brand and platform. Each brand supplies its own primitives and a small set of semantic overrides. Platform outputs come from one build with shared transforms. Validate that every brand defines the same semantic names, so a missing token fails in CI rather than in production.

## 102: What are the trade-offs between runtime CSS variables and build-time static values?

Runtime CSS variables let the browser switch themes without a reload and keep a single stylesheet. They cost a little at runtime, and they cannot be used in media queries or some other contexts. Static values are smaller and faster to compute, and they allow the build to check and optimize values. Many systems use CSS variables for themes and static values for things like breakpoints that never change at runtime.

## 103: How would you design nested theming scopes?

A nested scope, such as a dark sidebar inside a light page, can be made by setting a data attribute on a container and redefining the semantic tokens there. Custom properties inherit down the tree, so only the overridden names change. The design needs a clear rule for which tokens can be scoped, and the team should test the nested state, since contrast can differ from the page default.

## 104: How do you keep a component API stable over many years?

Keep props small and named for intent, not for appearance. Avoid boolean props that multiply, such as `isPrimary`, `isLarge` and `isOutlined`, which quickly become a long list. Prefer a single `variant` union and a `size` union, and add escape hatches such as slots or composition for unusual cases. Publish the API contract and treat new props as additive changes.

## 105: When should you choose compound components over configuration props?

Use configuration props when the structure is fixed and small, such as a `Button` with an icon. Use compound components when the consumer needs control over order, content or nesting, such as a menu with custom items. Compound components cost more to document, but they avoid large prop objects that hide the structure of the UI.

## 106: How do you type a polymorphic component so it is safe?

The props must depend on the element chosen. Use a generic type parameter and `ComponentPropsWithoutRef`, and omit props that the component owns, such as `as`, so they do not clash. Test the types with a type checking step, because the generics are easy to break with a small change.

## 107: How do you design a headless component with a state machine?

Model the states and events explicitly, for example `closed`, `open` and `focused`, with clear transitions. Expose the state and handlers through a hook or props, and let the consumer render the markup. Keep the keyboard and ARIA behavior inside the state machine, so every visual version gets the same interactions. Libraries such as Ark UI build on this approach.

## 108: How do you implement a roving tabindex for a toolbar?

In a composite widget such as a toolbar, only one item should be in the tab order at a time. Set `tabindex="0"` on the active item and `tabindex="-1"` on the others. Arrow keys move focus and update the active item. Home and End jump to the first and last item.

```js
function handleKey(event, items, index) {
  const keys = { ArrowRight: 1, ArrowLeft: -1 };
  if (event.key === "Home") return focusAt(items, 0);
  if (event.key === "End") return focusAt(items, items.length - 1);
  if (!(event.key in keys)) return;
  event.preventDefault();
  const next = (index + keys[event.key] + items.length) % items.length;
  focusAt(items, next);
}

function focusAt(items, i) {
  items.forEach((el, n) => (el.tabIndex = n === i ? 0 : -1));
  items[i].focus();
}
```

## 109: How do you make a date picker accessible?

Follow the ARIA grid pattern for the calendar. The grid needs roles for rows and cells, a label for the month, and arrow key navigation between days, with Page Up and Page Down for months. Announce the selected date, and make sure the text input and the calendar both work on their own. Test with a screen reader, since the pattern is complex and easy to get wrong.

## 110: How do you handle SSR and hydration with a theme that depends on the user?

If the server does not know the user's theme, the server HTML will not match the client render. Render a stable default on the server, then update the theme on the client after hydration. For a value read from a media query, `useSyncExternalStore` lets you subscribe to the change and provide a server snapshot, which avoids a mismatch.

```tsx
import { useSyncExternalStore } from "react";

function subscribe(callback: () => void) {
  const mq = window.matchMedia("(prefers-color-scheme: dark)");
  mq.addEventListener("change", callback);
  return () => mq.removeEventListener("change", callback);
}

export function useSystemDark() {
  return useSyncExternalStore(
    subscribe,
    () => window.matchMedia("(prefers-color-scheme: dark)").matches,
    () => false,
  );
}
```

## 111: How do you handle CSS-in-JS and server rendering for a design system?

Runtime CSS-in-JS libraries need to collect styles on the server and send them with the HTML, or they cause a flash or a hydration issue. Build-time approaches, such as CSS modules with static CSS files and CSS variables for themes, avoid that cost. A design system should pick one approach and document how to set it up in each framework.

## 112: How do you support multiple major versions of a design system at once?

Publish each major version under its own package name or dist tag, and keep security and critical fixes in the older branch for a set time. Set a support policy, such as 12 months for the previous major, and tell teams the end date early. Keep the old version's tokens and styles separate, so both can run in one product during a migration.

## 113: How do you design a deprecation policy with a timeline?

Announce the deprecation in a minor release, with a warning in the code and docs. Give a replacement and a migration guide. Keep the deprecated item working for at least one full major cycle, then remove it in the next major. Track which consumers still use it, so you know when it is safe to remove.

## 114: How do you cut flaky visual regression tests?

Flakiness usually comes from fonts loading late, animations still running, or differences between machines. Disable animations in the test setup, wait for fonts to load, and run the tests in the same container image in CI. Set a small pixel threshold for anti-aliasing noise, and mask areas that show dates or random content.

## 115: How do you design a contribution model that scales?

Use CODEOWNERS to name reviewers for each package, and set review tiers by risk. Small fixes can be merged by any maintainer, while new components and token changes need design and accessibility review. Give contributors templates for issues and pull requests, and a clear list of what a complete change includes, such as tests, docs and a changeset.

## 116: How do you decide between building a design system component and adopting an open-source base?

Check whether the component needs your brand look, your own behavior or special accessibility needs. Headless libraries cover the hard parts of behavior such as focus management and ARIA, so a team can focus on styling. Consider the license, the maintenance activity, the bundle size and how well the library fits your token model before you commit.

## 117: What are the trade-offs of copy-paste components compared with an npm package?

Copy-paste components, as popularized by shadcn/ui, give consumers full code ownership and easy customization. They are harder to upgrade, since each project has its own copy, and bug fixes must be pulled by hand. An npm package makes upgrades and fixes easy, but it limits customization to the supported API. Many teams mix the two, with copied primitives and a versioned core.

## 118: How do you sync design tokens between Figma and code with conflicts?

Pick one owner for each token group, and treat the other side as a read only copy. Sync on a schedule or on a pull request, and show a diff for review. When both sides change the same token, the design owner decides, and the decision is written in the pull request. Keep a log of changes so you can trace a value back to its source.

## 119: How do you secure the supply chain of a design system package?

Use two factor authentication for npm, limit who can publish, and publish from CI with provenance using `npm publish --provenance`. Lock dependencies with a lockfile, review new dependencies, and run an audit in CI. Keep the number of runtime dependencies low, since each one adds risk to every consumer.

## 120: How do you isolate a design system embedded in a third party site?

A widget that runs on other people's pages needs isolation from the page's CSS. Shadow DOM keeps the widget's styles inside its own tree, and `:host` and CSS parts let the host page override specific parts on purpose. CSS layers can help when Shadow DOM is not an option, but they do not stop a page's global rules from leaking in.

## 121: How do you design theming for a widget that inherits from its host page?

Custom properties inherit into Shadow DOM, so a widget can read the host page's values when they exist, and use its own defaults when they do not. Define the widget's tokens with fallbacks, such as `var(--brand, #1e66f5)`, so it looks right on any page. Document which custom properties are public.

## 122: How do you make large lists performant in design system components?

Use virtualization for long lists, so only the visible rows are in the DOM. Libraries such as TanStack Virtual handle the math. Keep row components small and memoized, and avoid deep prop changes on every render. Test with the largest data set the product expects.

## 123: How do you budget bundle size for each component?

Set a size limit for each entry point and check it in CI, using a tool such as size-limit. When a pull request exceeds the budget, the author must explain the cost. Track size over time in the release notes, so consumers know what they are adding.

## 124: How do you run accessibility tests in CI?

Use axe-core through the Playwright integration, which scans pages or stories for violations. Fail the build on serious and critical issues, and keep a list of known exceptions with a reason and a date. Automated tools find only part of the issues, so add manual checks for keyboard and screen reader use on each major component.

```js
import { test, expect } from "@playwright/test";
import AxeBuilder from "@axe-core/playwright";

test("button has no a11y violations", async ({ page }) => {
  await page.goto("http://localhost:6006/iframe.html?id=button--primary");
  const results = await new AxeBuilder({ page }).analyze();
  expect(results.violations).toEqual([]);
});
```

## 125: How do you localize text in a design system?

Components should not hard code strings that belong to the product, such as button labels for a date picker. Accept text through props or a translation context, and provide default translations for the system's own strings. Leave room for longer words, since some languages need more space, and avoid text inside images.

## 126: How do you design motion tokens so reduced motion is handled everywhere?

Define the durations and easings as tokens, and set them to zero or a short fade inside a reduced motion query at the root. Every component that reads the tokens then follows the setting automatically. Avoid writing animation values in components, since they will be missed.

## 127: How do you choose an icon delivery strategy at scale?

Options include an icon component per icon, an SVG sprite, or inline SVG generated at build time. A component per icon gives type safety and tree shaking in ESM. A sprite keeps HTML small but needs care with ids and styling. Pick one, measure the size, and document the rules for sizing and color.

## 128: How do you handle a breaking change to a widely used component?

Start with a deprecated new API that sits next to the old one, so teams can move a few screens at a time. Provide a codemod for the common cases, and publish a guide with before and after examples. Measure progress by counting old usages. Remove the old API only when usage is low enough and the team agrees.

## 129: A design system has low adoption across product teams. What would you do?

First, find out why. Talk to teams and check which components they build themselves. Common causes are missing components, slow releases, poor docs and no clear path to add a component. Fix the top few blockers, publish a roadmap, and offer help to a pilot team. Track adoption numbers to show progress.

## 130: Two teams need different button variants. How do you handle that?

Check whether the two needs can be met by a shared variant with a design token or a documented prop. If the difference is in product behavior, let each team keep a local component that composes the system's primitive. Decide on a rule for when a variant moves into the shared library, such as use in three or more products, and record the decision in the docs.

## 131: A token change broke 200 visual snapshots. How do you triage it?

Group the diffs by component and by token, so you can see the cause. Check whether each diff is an intended change or a bug. Approve the intended changes in one batch, and fix any unintended ones before merging. Add a note in the changelog for the visual change, since consumers will see it too.

## 132: A release shipped a breaking change by mistake. What do you do?

Publish a patch that restores the old behavior if possible, then deprecate the bad version with `npm deprecate` and a message that names the safe version. Write a short incident note, explain the impact and the fix, and update the release checks so the same mistake is caught in CI. Do not unpublish a version that other teams depend on, since npm limits unpublishing for good reason.

## 133: How do you support an old browser with a token-based design?

Provide fallback values for custom properties, for example `color: #1e66f5; color: var(--color-brand);`. Use `@supports` to add modern features such as relative color syntax only where they are supported. Define the minimum browser list in the docs and test against it.

## 134: How do you keep design system docs in sync with the code?

Generate props tables from the code, keep examples as stories that are tested, and link each doc page to its component. Run a check in CI that fails when an exported component has no docs or stories. Review docs in the same pull request as the code change.

## 135: How do you define the accessibility contract of a component?

Write down the expected keyboard behavior, the roles and states, the labels the consumer must provide, and the known limits. Put it in the docs and test it with automated and manual checks. Consumers then know which parts they must handle, such as a label for an icon only button.

## 136: How do you handle theme specific images and illustrations?

Use CSS for simple cases, such as swapping an SVG with a `background-image` inside a theme selector. For `img` elements, use `<picture>` with a `prefers-color-scheme` source, or give the SVG `fill` values from tokens. Check the contrast of the image in each theme, and provide alt text that stays the same for both.

## 137: How do you design density modes, such as compact and comfortable?

Treat density as a mode that changes the spacing and sizing tokens, not the components. Components use the spacing tokens, so changing the mode changes the layout across the product. Check touch target size in the compact mode, since WCAG 2.2 has a target size rule with a minimum of 24 by 24 CSS pixels at level AA.

## 138: How do you decide if a new component belongs in the system?

Look for reuse: the component should be needed by at least a few teams or be a core pattern. Check that it cannot be solved by composing existing components, and that it fits the accessibility and API standards. Give it an owner, tests and docs before it ships. Components that serve only one product usually belong in that product.

## 139: Beyond adoption, what metrics show that a design system is working?

Useful metrics include time to build a standard screen, the number of custom components that duplicate system ones, accessibility bug counts, bundle size, and developer satisfaction from surveys. Use them as signals, not as goals on their own. Pair the numbers with stories from teams, since a high adoption rate with poor quality is not a success.

## 140: How do you handle a design system used with micro-frontends?

Micro-frontends can run different versions of the system at the same time, which causes style conflicts and duplicate code. Use CSS layers and namespaced custom properties to limit clashes. Share one version through a runtime module federation or a shared package, and set a version policy so teams do not drift too far apart.

## 141: How do you share one token source with native iOS and Android apps?

Use the token source to generate Swift and Kotlin or XML output through the same build. Keep the names identical, and map the token types to native types, such as colors and dimensions. Test that both platforms show the same values on a set of key screens.

## 142: How do you check visual parity across platforms?

Build a set of reference screens or components, and take screenshots on web, iOS and Android. Compare the values from the tokens with the rendered output, since small differences in rounding or color spaces can show up. Keep the list short, and focus on the components that matter most to users.

## 143: How do modern CSS color functions help token design?

Functions such as `oklch()` and relative color syntax let you derive a token from another. For example, you can make a lighter tint of a brand color in CSS without writing a new hex value. The `oklch` space also gives more even perceived lightness steps, which makes scales easier to design. Check browser support for your target list before relying on them.

## 144: How do you handle dark mode beyond simply inverting colors?

Dark mode needs its own surface levels, since shadows do not show well on dark backgrounds. Use lighter surfaces for higher elevation, reduce the brightness of saturated colors, and check contrast for every semantic pair. Test images and icons too, since they may need a different version.

## 145: How do you make design tokens traceable and auditable?

Add a description and a source to each token, such as the design decision or the brand guideline it comes from. Keep the token files in version control, so every change has an author and a reason. Usage reports can show where each token is used, which helps when you plan a change or a removal.

## 146: How do you deprecate a token that is used in consumer CSS?

Keep the old custom property defined, pointing at the new one, for at least one major version. Add a lint or build warning in the consumer repo where possible, and publish a list of the old and new names. Track usage through a search of consumer code or through analytics on the CSS, then remove the old name when it is no longer used.

## 147: How would you migrate from a legacy design system to a new one?

Move product by product, not all at once. Wrap or map the legacy components to the new ones at the boundary, so both can run in the same page. Migrate the most used components first, and keep the visual tests running on both. Set a date to retire the legacy system, and track the share of screens still on it.

## 148: How would you set a roadmap and success criteria for the first year of a design system?

In the first quarter, deliver tokens, a small core set of components, docs and one pilot product. In the next quarters, add patterns, a governance process and more teams, with a clear rule for what is in scope. Set measurable goals such as adoption by a number of product teams, accessibility checks in CI and a stable release cadence. Review the goals each quarter and drop the ones that do not help.

## 149: How do you handle the design system team's own capacity when requests pile up?

Set a clear intake process with priorities, and share the roadmap so teams can see what is planned. Push simple fixes to contributors and offer office hours instead of answering every question one by one. Say no to requests that do not fit the system's goals, and explain why. Protect time for maintenance, since a large backlog of small bugs erodes trust fast.

## 150: What are the signs that a design system has failed, and how do you recover?

Signs include teams that copy components instead of using them, long delays for fixes, visual drift across products and a shrinking list of contributors. To recover, talk to teams to find the causes, cut scope to the parts people use, fix the top pain points and publish a short plan. Rebuild trust with a reliable release process and clear docs before you add anything new.
