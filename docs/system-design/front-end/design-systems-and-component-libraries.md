# System Design with Design Systems and Component Libraries Interview Questions and Answers

_Last updated: December 13, 2026_

This file has 150 interview questions and answers on designing, building and running a design system and component library: 50 easy, 50 moderate and 50 advanced. The questions are framed as system design problems, so the answers cover architecture, trade-offs, scale and failure modes more than syntax. Code targets React 19 and TypeScript, the W3C Design Tokens Community Group (DTCG) format, Style Dictionary 4, CSS custom properties with cascade layers, Storybook 9 or later and Playwright.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a design system, and how does it differ from a component library?](#1-what-is-a-design-system-and-how-does-it-differ-from-a-component-library)
- [2: What layers make up a design system?](#2-what-layers-make-up-a-design-system)
- [3: What are design tokens and why do they exist?](#3-what-are-design-tokens-and-why-do-they-exist)
- [4: What is the difference between primitive tokens and semantic tokens?](#4-what-is-the-difference-between-primitive-tokens-and-semantic-tokens)
- [5: What problems does a component library solve for product teams?](#5-what-problems-does-a-component-library-solve-for-product-teams)
- [6: How do CSS custom properties work as a theming mechanism?](#6-how-do-css-custom-properties-work-as-a-theming-mechanism)
- [7: What does a design token look like in the W3C DTCG format?](#7-what-does-a-design-token-look-like-in-the-w3c-dtcg-format)
- [8: What role does Style Dictionary play in a token pipeline?](#8-what-role-does-style-dictionary-play-in-a-token-pipeline)
- [9: Where should the single source of truth for a design system live?](#9-where-should-the-single-source-of-truth-for-a-design-system-live)
- [10: What is the difference between a styled and a headless component library?](#10-what-is-the-difference-between-a-styled-and-a-headless-component-library)
- [11: What does composition over configuration mean for component APIs?](#11-what-does-composition-over-configuration-mean-for-component-apis)
- [12: What is a compound component and when do you use one?](#12-what-is-a-compound-component-and-when-do-you-use-one)
- [13: What is controlled versus uncontrolled state in a component?](#13-what-is-controlled-versus-uncontrolled-state-in-a-component)
- [14: How do variants, sizes and states differ in a component API?](#14-how-do-variants-sizes-and-states-differ-in-a-component-api)
- [15: Why publish a design system as a versioned package instead of copying code between repos?](#15-why-publish-a-design-system-as-a-versioned-package-instead-of-copying-code-between-repos)
- [16: What does semantic versioning mean for a component library?](#16-what-does-semantic-versioning-mean-for-a-component-library)
- [17: What counts as a breaking change in a component library?](#17-what-counts-as-a-breaking-change-in-a-component-library)
- [18: What is tree shaking and why does a library care about it?](#18-what-is-tree-shaking-and-why-does-a-library-care-about-it)
- [19: What is the difference between ESM and CommonJS output for a library?](#19-what-is-the-difference-between-esm-and-commonjs-output-for-a-library)
- [20: What does the exports field in package.json do for a library?](#20-what-does-the-exports-field-in-packagejson-do-for-a-library)
- [21: What is Storybook and what role does it play in a design system?](#21-what-is-storybook-and-what-role-does-it-play-in-a-design-system)
- [22: What is a story in Storybook?](#22-what-is-a-story-in-storybook)
- [23: What is visual regression testing?](#23-what-is-visual-regression-testing)
- [24: What does accessibility baked in mean for a component library?](#24-what-does-accessibility-baked-in-mean-for-a-component-library)
- [25: Why should a library rarely need custom ARIA roles and states?](#25-why-should-a-library-rarely-need-custom-aria-roles-and-states)
- [26: What is a focus trap and why does a dialog need one?](#26-what-is-a-focus-trap-and-why-does-a-dialog-need-one)
- [27: What is a monorepo and why do design system teams often use one?](#27-what-is-a-monorepo-and-why-do-design-system-teams-often-use-one)
- [28: What is a changeset and how does it help with releases?](#28-what-is-a-changeset-and-how-does-it-help-with-releases)
- [29: What is dark mode in the context of design tokens?](#29-what-is-dark-mode-in-the-context-of-design-tokens)
- [30: What is multi-brand theming?](#30-what-is-multi-brand-theming)
- [31: What should a component documentation page contain?](#31-what-should-a-component-documentation-page-contain)
- [32: What is design system governance?](#32-what-is-design-system-governance)
- [33: What does an open contribution model look like for a design system?](#33-what-does-an-open-contribution-model-look-like-for-a-design-system)
- [34: Which adoption metrics matter for a design system?](#34-which-adoption-metrics-matter-for-a-design-system)
- [35: What is a deprecation policy?](#35-what-is-a-deprecation-policy)
- [36: What is the color-scheme property and what does it do for native controls?](#36-what-is-the-color-scheme-property-and-what-does-it-do-for-native-controls)
- [37: What is Shadow DOM and why does it matter for a library shipped to many frameworks?](#37-what-is-shadow-dom-and-why-does-it-matter-for-a-library-shipped-to-many-frameworks)
- [38: What are Web Components?](#38-what-are-web-components)
- [39: What is the polymorphic as prop?](#39-what-is-the-polymorphic-as-prop)
- [40: What is asChild in Radix and what problem does it solve?](#40-what-is-aschild-in-radix-and-what-problem-does-it-solve)
- [41: How does a design system differ from a style guide?](#41-how-does-a-design-system-differ-from-a-style-guide)
- [42: What does a ref forward and why do form and popover components need one?](#42-what-does-a-ref-forward-and-why-do-form-and-popover-components-need-one)
- [43: What is the data-attribute styling pattern and why do headless libraries use it?](#43-what-is-the-data-attribute-styling-pattern-and-why-do-headless-libraries-use-it)
- [44: What is a design token category, and which categories should a system define first?](#44-what-is-a-design-token-category-and-which-categories-should-a-system-define-first)
- [45: What is the difference between theming at the component level and at the system level?](#45-what-is-the-difference-between-theming-at-the-component-level-and-at-the-system-level)
- [46: What are logical CSS properties and why do they matter for RTL support?](#46-what-are-logical-css-properties-and-why-do-they-matter-for-rtl-support)
- [47: What role do Figma variables play in a token workflow?](#47-what-role-do-figma-variables-play-in-a-token-workflow)
- [48: What is a codemod?](#48-what-is-a-codemod)
- [49: What is a release channel (latest, next, beta) for a library?](#49-what-is-a-release-channel-latest-next-beta-for-a-library)
- [50: What is an escape hatch and why is overuse a warning sign?](#50-what-is-an-escape-hatch-and-why-is-overuse-a-warning-sign)

### Moderate Questions (51-100)

- [51: How would you design a token pipeline from Figma to code, end to end?](#51-how-would-you-design-a-token-pipeline-from-figma-to-code-end-to-end)
- [52: How do you structure token tiers (primitive, semantic, component) and why?](#52-how-do-you-structure-token-tiers-primitive-semantic-component-and-why)
- [53: How do you avoid a flash of the wrong theme on server-rendered pages?](#53-how-do-you-avoid-a-flash-of-the-wrong-theme-on-server-rendered-pages)
- [54: How do you implement dark mode with color-scheme and light-dark()?](#54-how-do-you-implement-dark-mode-with-color-scheme-and-light-dark)
- [55: How do you write a Style Dictionary config for CSS and TypeScript outputs?](#55-how-do-you-write-a-style-dictionary-config-for-css-and-typescript-outputs)
- [56: How do you handle token aliases and references in DTCG format?](#56-how-do-you-handle-token-aliases-and-references-in-dtcg-format)
- [57: How do you design a Button API that scales without prop explosion?](#57-how-do-you-design-a-button-api-that-scales-without-prop-explosion)
- [58: Should you build a dialog from scratch or on a headless primitive?](#58-should-you-build-a-dialog-from-scratch-or-on-a-headless-primitive)
- [59: How does copy-into-repo (the shadcn/ui model) compare with npm package distribution?](#59-how-does-copy-into-repo-the-shadcnui-model-compare-with-npm-package-distribution)
- [60: How do you build an accessible Select (combobox) component?](#60-how-do-you-build-an-accessible-select-combobox-component)
- [61: How do you implement controllable state in a custom hook?](#61-how-do-you-implement-controllable-state-in-a-custom-hook)
- [62: How do you make a library work across Server and Client Components?](#62-how-do-you-make-a-library-work-across-server-and-client-components)
- [63: Why does runtime CSS-in-JS conflict with React Server Components?](#63-why-does-runtime-css-in-js-conflict-with-react-server-components)
- [64: How do you choose a CSS strategy for a component library?](#64-how-do-you-choose-a-css-strategy-for-a-component-library)
- [65: How do you use cascade layers to control override order?](#65-how-do-you-use-cascade-layers-to-control-override-order)
- [66: How do you configure the build for ESM and CJS output, types and sideEffects?](#66-how-do-you-configure-the-build-for-esm-and-cjs-output-types-and-sideeffects)
- [67: How do you type variant props so autocomplete is good?](#67-how-do-you-type-variant-props-so-autocomplete-is-good)
- [68: How do you write stories that double as interaction tests with play functions?](#68-how-do-you-write-stories-that-double-as-interaction-tests-with-play-functions)
- [69: How do you set up visual regression with Chromatic or Playwright?](#69-how-do-you-set-up-visual-regression-with-chromatic-or-playwright)
- [70: How do you reduce flakiness in visual tests?](#70-how-do-you-reduce-flakiness-in-visual-tests)
- [71: How do you run accessibility checks in CI with axe?](#71-how-do-you-run-accessibility-checks-in-ci-with-axe)
- [72: How do you organize a monorepo with Turborepo or Nx for a design system?](#72-how-do-you-organize-a-monorepo-with-turborepo-or-nx-for-a-design-system)
- [73: How do you use changesets in a release workflow?](#73-how-do-you-use-changesets-in-a-release-workflow)
- [74: How do you publish with npm provenance and a dist-tag strategy?](#74-how-do-you-publish-with-npm-provenance-and-a-dist-tag-strategy)
- [75: How do you plan a breaking change in a major version?](#75-how-do-you-plan-a-breaking-change-in-a-major-version)
- [76: How do you write a codemod for a renamed prop with jscodeshift?](#76-how-do-you-write-a-codemod-for-a-renamed-prop-with-jscodeshift)
- [77: How do you deprecate a component or prop without breaking consumers?](#77-how-do-you-deprecate-a-component-or-prop-without-breaking-consumers)
- [78: How do you version the tokens package separately from the components?](#78-how-do-you-version-the-tokens-package-separately-from-the-components)
- [79: How do you build an icon library with tree shaking and sprites?](#79-how-do-you-build-an-icon-library-with-tree-shaking-and-sprites)
- [80: How do you support RTL layouts with logical properties?](#80-how-do-you-support-rtl-layouts-with-logical-properties)
- [81: How do you build a form field wrapper that wires ARIA automatically?](#81-how-do-you-build-a-form-field-wrapper-that-wires-aria-automatically)
- [82: How do you make toasts and live regions accessible?](#82-how-do-you-make-toasts-and-live-regions-accessible)
- [83: How do you implement multi-brand theming for a white-label product?](#83-how-do-you-implement-multi-brand-theming-for-a-white-label-product)
- [84: How do you document components with props tables and do and don't examples?](#84-how-do-you-document-components-with-props-tables-and-do-and-dont-examples)
- [85: How do you run an RFC process for new components?](#85-how-do-you-run-an-rfc-process-for-new-components)
- [86: How do you decide what belongs in the design system versus product code?](#86-how-do-you-decide-what-belongs-in-the-design-system-versus-product-code)
- [87: How do you measure adoption across many repos?](#87-how-do-you-measure-adoption-across-many-repos)
- [88: How do you detect and reduce overrides in product code?](#88-how-do-you-detect-and-reduce-overrides-in-product-code)
- [89: How do you run design reviews of components in pull requests with visual diffs?](#89-how-do-you-run-design-reviews-of-components-in-pull-requests-with-visual-diffs)
- [90: How do you build a Web Component version of a Button with Lit?](#90-how-do-you-build-a-web-component-version-of-a-button-with-lit)
- [91: What are the trade-offs of a React-only library versus Web Components with Lit?](#91-what-are-the-trade-offs-of-a-react-only-library-versus-web-components-with-lit)
- [92: How do you handle framework-specific event names and form participation when wrapping components for Vue or Angular?](#92-how-do-you-handle-framework-specific-event-names-and-form-participation-when-wrapping-components-for-vue-or-angular)
- [93: What should a library declare as a peer dependency and what should it bundle?](#93-what-should-a-library-declare-as-a-peer-dependency-and-what-should-it-bundle)
- [94: How do you design default styles so consumers can override them predictably?](#94-how-do-you-design-default-styles-so-consumers-can-override-them-predictably)
- [95: How do you design keyboard navigation for a menu (roving tabindex vs aria-activedescendant)?](#95-how-do-you-design-keyboard-navigation-for-a-menu-roving-tabindex-vs-aria-activedescendant)
- [96: How do you test a component across React versions in CI?](#96-how-do-you-test-a-component-across-react-versions-in-ci)
- [97: How do you debug a component that looks different in one consuming app?](#97-how-do-you-debug-a-component-that-looks-different-in-one-consuming-app)
- [98: How do you debug duplicate library copies causing hook errors?](#98-how-do-you-debug-duplicate-library-copies-causing-hook-errors)
- [99: How do you handle font loading and typography tokens across brands?](#99-how-do-you-handle-font-loading-and-typography-tokens-across-brands)
- [100: How do you choose between slots and props for icons and content?](#100-how-do-you-choose-between-slots-and-props-for-icons-and-content)

### Advanced Questions (101-150)

- [101: Design a design system for 20 product teams. What do you build first, and how do you staff and govern it?](#101-design-a-design-system-for-20-product-teams-what-do-you-build-first-and-how-do-you-staff-and-govern-it)
- [102: How would you design one token pipeline that serves web, iOS and Android?](#102-how-would-you-design-one-token-pipeline-that-serves-web-ios-and-android)
- [103: How would you design a multi-brand, multi-theme system for 10 brands with light, dark and high contrast?](#103-how-would-you-design-a-multi-brand-multi-theme-system-for-10-brands-with-light-dark-and-high-contrast)
- [104: How would you structure a package graph in a monorepo to keep builds fast at scale?](#104-how-would-you-structure-a-package-graph-in-a-monorepo-to-keep-builds-fast-at-scale)
- [105: How would you design remote caching for a large design system monorepo?](#105-how-would-you-design-remote-caching-for-a-large-design-system-monorepo)
- [106: How would you set cadence and consumer communication for a library used by 200 internal apps?](#106-how-would-you-set-cadence-and-consumer-communication-for-a-library-used-by-200-internal-apps)
- [107: How do you run a major version migration across 20 teams with different release cadences?](#107-how-do-you-run-a-major-version-migration-across-20-teams-with-different-release-cadences)
- [108: How do you stop a breaking change from reaching production in consumer apps?](#108-how-do-you-stop-a-breaking-change-from-reaching-production-in-consumer-apps)
- [109: How would you run a canary or next channel that consumers opt into?](#109-how-would-you-run-a-canary-or-next-channel-that-consumers-opt-into)
- [110: How would you design a visual regression pipeline for 2,000 stories?](#110-how-would-you-design-a-visual-regression-pipeline-for-2000-stories)
- [111: How do you handle a component whose accessibility fails only in one browser or screen reader?](#111-how-do-you-handle-a-component-whose-accessibility-fails-only-in-one-browser-or-screen-reader)
- [112: How do you design a public component API that stays stable for years?](#112-how-do-you-design-a-public-component-api-that-stays-stable-for-years)
- [113: How do you design a theme runtime that avoids re-rendering the whole React tree on theme change?](#113-how-do-you-design-a-theme-runtime-that-avoids-re-rendering-the-whole-react-tree-on-theme-change)
- [114: How do nested CSS custom property overrides behave, and what are the failure modes?](#114-how-do-nested-css-custom-property-overrides-behave-and-what-are-the-failure-modes)
- [115: How do you secure a design system's npm supply chain?](#115-how-do-you-secure-a-design-systems-npm-supply-chain)
- [116: How do you prevent XSS through component props that accept rich content or URLs?](#116-how-do-you-prevent-xss-through-component-props-that-accept-rich-content-or-urls)
- [117: How do you handle CSP for a library that injects styles at runtime?](#117-how-do-you-handle-csp-for-a-library-that-injects-styles-at-runtime)
- [118: How do you decide between building a design system and adopting an existing one?](#118-how-do-you-decide-between-building-a-design-system-and-adopting-an-existing-one)
- [119: How do you design adoption incentives and handle teams that refuse to migrate?](#119-how-do-you-design-adoption-incentives-and-handle-teams-that-refuse-to-migrate)
- [120: Design the internals of a DataTable used across 30 screens with sorting, selection, virtualization and theming.](#120-design-the-internals-of-a-datatable-used-across-30-screens-with-sorting-selection-virtualization-and-theming)
- [121: How do you make a virtualized list accessible?](#121-how-do-you-make-a-virtualized-list-accessible)
- [122: How do you design a date picker that is accessible and localizable?](#122-how-do-you-design-a-date-picker-that-is-accessible-and-localizable)
- [123: How do you budget and enforce bundle size of a design system in CI?](#123-how-do-you-budget-and-enforce-bundle-size-of-a-design-system-in-ci)
- [124: What causes a component library to hurt Core Web Vitals, and how do you prevent it?](#124-what-causes-a-component-library-to-hurt-core-web-vitals-and-how-do-you-prevent-it)
- [125: How do you keep components hydration-safe when they read theme or media queries?](#125-how-do-you-keep-components-hydration-safe-when-they-read-theme-or-media-queries)
- [126: How do streaming SSR and Suspense affect a component library's styling and hydration?](#126-how-do-streaming-ssr-and-suspense-affect-a-component-librarys-styling-and-hydration)
- [127: How do you choose between one monolithic package and per-component packages?](#127-how-do-you-choose-between-one-monolithic-package-and-per-component-packages)
- [128: How do you design a Figma-to-code sync that will not silently drift?](#128-how-do-you-design-a-figma-to-code-sync-that-will-not-silently-drift)
- [129: How do you design a token rename and deprecation process across Figma, code and native platforms?](#129-how-do-you-design-a-token-rename-and-deprecation-process-across-figma-code-and-native-platforms)
- [130: How do you structure contributor ownership with a core team and embedded contributors, including CODEOWNERS and review SLAs?](#130-how-do-you-structure-contributor-ownership-with-a-core-team-and-embedded-contributors-including-codeowners-and-review-slas)
- [131: How do you handle an incident caused by a bad release of a design system package?](#131-how-do-you-handle-an-incident-caused-by-a-bad-release-of-a-design-system-package)
- [132: How do you roll back a bad release of a design system package?](#132-how-do-you-roll-back-a-bad-release-of-a-design-system-package)
- [133: How do you keep the design system documentation site fresh?](#133-how-do-you-keep-the-design-system-documentation-site-fresh)
- [134: How do you evaluate the effect of the design system on delivery speed and quality, without vanity metrics?](#134-how-do-you-evaluate-the-effect-of-the-design-system-on-delivery-speed-and-quality-without-vanity-metrics)
- [135: How do you test keyboard interaction regressions across components?](#135-how-do-you-test-keyboard-interaction-regressions-across-components)
- [136: How do you handle localization of design system copy and pluralization?](#136-how-do-you-handle-localization-of-design-system-copy-and-pluralization)
- [137: How do you design an icon and illustration pipeline for many brands?](#137-how-do-you-design-an-icon-and-illustration-pipeline-for-many-brands)
- [138: How do you keep framework-specific code isolated in a multi-framework library?](#138-how-do-you-keep-framework-specific-code-isolated-in-a-multi-framework-library)
- [139: Scenario: A team reports that your Modal breaks their page after an upgrade. How do you debug it?](#139-scenario-a-team-reports-that-your-modal-breaks-their-page-after-an-upgrade-how-do-you-debug-it)
- [140: Scenario: Dark mode shows wrong colors in an embedded third-party widget. How do you fix it?](#140-scenario-dark-mode-shows-wrong-colors-in-an-embedded-third-party-widget-how-do-you-fix-it)
- [141: Scenario: A token change causes a contrast failure in one brand. How do you prevent it in the pipeline?](#141-scenario-a-token-change-causes-a-contrast-failure-in-one-brand-how-do-you-prevent-it-in-the-pipeline)
- [142: Scenario: Product teams fork a component and diverge. How do you respond?](#142-scenario-product-teams-fork-a-component-and-diverge-how-do-you-respond)
- [143: Scenario: A major release breaks 12 consumers at once. Walk through the response.](#143-scenario-a-major-release-breaks-12-consumers-at-once-walk-through-the-response)
- [144: Scenario: Design asks for a new component within a week. How do you decide what to ship?](#144-scenario-design-asks-for-a-new-component-within-a-week-how-do-you-decide-what-to-ship)
- [145: How do you expose machine-readable metadata (custom elements manifest, component docs JSON) for tooling and AI assistants?](#145-how-do-you-expose-machine-readable-metadata-custom-elements-manifest-component-docs-json-for-tooling-and-ai-assistants)
- [146: Scenario: A React Native app and a web app share tokens but not components. What are the trade-offs?](#146-scenario-a-react-native-app-and-a-web-app-share-tokens-but-not-components-what-are-the-trade-offs)
- [147: How do you design a permissions-aware or feature-flagged variant of a component without forking it?](#147-how-do-you-design-a-permissions-aware-or-feature-flagged-variant-of-a-component-without-forking-it)
- [148: How do you handle a design system's dependence on a third-party headless library that gets abandoned?](#148-how-do-you-handle-a-design-systems-dependence-on-a-third-party-headless-library-that-gets-abandoned)
- [149: How do you provide a safe migration path from a legacy in-house library to a new one that runs side by side?](#149-how-do-you-provide-a-safe-migration-path-from-a-legacy-in-house-library-to-a-new-one-that-runs-side-by-side)
- [150: Scenario: Adoption is at 15 percent a year after launch. Diagnose and fix.](#150-scenario-adoption-is-at-15-percent-a-year-after-launch-diagnose-and-fix)

---

# Easy Questions (1-50)

## 1: What is a design system, and how does it differ from a component library?

A design system is the full set of agreements a product uses to look and behave consistently: design principles, design tokens (color, spacing, type, motion), components, patterns for common flows, usage guidelines, accessibility rules and the process for changing all of it. A component library is one artifact inside that system, the code that implements the components. You can have a component library without a design system (a folder of buttons), but a design system without code is just a style guide that teams have to re-implement by hand.

## 2: What layers make up a design system?

A practical split has four layers. The foundation layer holds design tokens and the rules for them. The component layer holds reusable UI primitives and composed components, such as Button, Dialog and DataTable. The pattern layer holds guidance for flows, such as a login form or a bulk-edit screen. The governance and tooling layer holds documentation, Storybook, tests, release automation and the contribution process. Each layer depends only on the layers below it, which keeps changes contained.

## 3: What are design tokens and why do they exist?

Design tokens are named values that store design decisions, such as `color.brand.primary` or `space.4`, so that the decision is written once and used everywhere. A token is platform-neutral in its source form. A build step turns it into CSS custom properties for the web, Swift or Kotlin constants for native apps, or a JSON file for other tools. The main benefit is that rebranding, dark mode and density changes become value changes instead of code search-and-replace operations.

## 4: What is the difference between primitive tokens and semantic tokens?

Primitive tokens (also called global or reference tokens) hold raw values with no intent attached, for example `color.blue.600 = #1d4ed8`. Semantic tokens (also called alias or decision tokens) describe the purpose, for example `color.action.primary.background` pointing at `{color.blue.600}`. Components should consume only semantic tokens. That way a brand change or a dark theme swaps the alias target and no component code changes. Primitives are for the theme author, and semantics are for everyone else.

## 5: What problems does a component library solve for product teams?

A shared library removes repeated work, so teams stop rebuilding the same date picker or modal with slightly different bugs. It also gives one place to fix accessibility problems, which then ship to every product at once. It makes the UI look consistent without a designer reviewing every pixel. Finally, it gives new engineers a known vocabulary of components, which speeds up onboarding and code review.

## 6: How do CSS custom properties work as a theming mechanism?

CSS custom properties (variables) are declared on a selector and inherited by descendants, and they can be read with `var()` and changed at runtime. A theme is a set of variable values scoped to a selector, such as `:root` or `[data-theme="dark"]`. Components reference the variable and never the raw color, so switching the theme only changes the attribute on an ancestor. Unlike Sass variables, custom properties exist in the browser at runtime, so theme switching does not need a new CSS build.

```css
:root {
  --color-surface: #ffffff;
  --color-text: #111827;
}

[data-theme="dark"] {
  --color-surface: #0b1220;
  --color-text: #e5e7eb;
}

.card {
  background: var(--color-surface);
  color: var(--color-text);
}
```

## 7: What does a design token look like in the W3C DTCG format?

The Design Tokens Community Group format stores each token as a JSON object with a `$value` and a `$type`, plus an optional `$description`. Groups are plain nested objects, and a value can reference another token with curly braces. The 2025.10 stable version of the specification standardized this shape, which lets Figma plugins, Style Dictionary and other tools exchange tokens without custom parsers.

```json
{
  "color": {
    "blue": {
      "600": { "$type": "color", "$value": "#1d4ed8" }
    },
    "action": {
      "primary": {
        "$type": "color",
        "$value": "{color.blue.600}",
        "$description": "Background of the main call-to-action button"
      }
    }
  }
}
```

## 8: What role does Style Dictionary play in a token pipeline?

Style Dictionary is a build tool that reads token files, resolves references and transforms the values for each target platform. You describe the outputs as platforms, each with a list of transforms (such as converting colors or units) and a format (such as a CSS file, a JavaScript module or Swift code). It runs in CI so the generated files are never edited by hand. In version 4 it is ESM-first and reads DTCG-style `$value` tokens directly.

## 9: Where should the single source of truth for a design system live?

The token source files should live in one versioned location, usually a folder in the design system monorepo, and be the only place a value is typed by hand. Figma variables are a design-side source that syncs into that repo, and the repo is the source of truth for code. Generated outputs are committed or published as build artifacts, never edited directly. The rule that matters is that every consumer can trace a rendered color back to one token and one commit.

## 10: What is the difference between a styled and a headless component library?

A styled library ships components with default visuals, such as Material UI or Radix Themes. A headless library ships behavior, state, keyboard handling and accessibility wiring with no styles, such as Radix Primitives, React Aria and Headless UI. Headless libraries let a design system apply its own look without fighting default styles, which is why many teams build their visual layer on top of a headless base. The cost is that the team owns more styling and more component documentation.

## 11: What does composition over configuration mean for component APIs?

Configuration means a component takes a long list of props that toggle behavior, such as `showIcon`, `iconLeft`, `iconRight` and `iconOnly`. Composition means the component exposes small parts that consumers assemble, such as `<Dialog.Root>`, `<Dialog.Trigger>` and `<Dialog.Content>`. Composition scales better because adding a new layout does not require a new prop, and it lets consumers place the parts where their design needs them.

## 12: What is a compound component and when do you use one?

A compound component is a parent component that shares state with child components it renders, usually through React context. Tabs, Menu and Select are common examples, where `Tabs.List`, `Tabs.Trigger` and `Tabs.Content` only work together. Use one when the children need shared state, keyboard navigation or ARIA relationships that would be hard to express through props alone. Keep the number of parts small, and throw a clear error when a part is used outside its parent.

## 13: What is controlled versus uncontrolled state in a component?

An uncontrolled component owns its own state, so a consumer sets only an initial value (`defaultValue`) and reads changes through a callback. A controlled component gets its state from the consumer through a prop (`value`) and reports changes through `onValueChange`. A good library supports both. The rule is that a component should never switch between the two modes during its lifetime, because that causes confusing bugs.

## 14: How do variants, sizes and states differ in a component API?

A variant is a visual or semantic style, such as `primary`, `secondary` or `danger` on a Button. A size is a scale step, such as `sm`, `md` or `lg`, that changes spacing and type. A state is a runtime condition, such as hover, focus, disabled, loading or selected, which usually comes from user interaction rather than a prop. Keep these separate in the API. Variants and sizes are props, while states should be derived from the element's state and exposed as `data-*` attributes or ARIA attributes.

## 15: Why publish a design system as a versioned package instead of copying code between repos?

Copying code forks it, and each fork drifts. A versioned package gives every consumer the same implementation at a known version, so a bug fix or accessibility improvement reaches everyone when they upgrade. It also makes changes visible, because a version bump has a changelog and a diff. Copying is only acceptable at the very start, or with an explicit "copy and own" model such as shadcn/ui, where the trade-off is made on purpose.

## 16: What does semantic versioning mean for a component library?

Semantic versioning uses MAJOR.MINOR.PATCH. A patch release fixes bugs without changing the public API. A minor release adds components, props or variants in a backward-compatible way. A major release removes or changes something a consumer could depend on, such as renaming a prop or changing a default. The version number is a promise to consumers, so the team must classify every change honestly, including changes to default styles that look visual only.

## 17: What counts as a breaking change in a component library?

Renaming or removing an exported component, prop or type is breaking. Changing the default value of a prop, changing the DOM structure in a way that breaks selectors or tests, and changing the order of children or the element type rendered are often breaking too. Removing a CSS class or a token name is breaking for teams that reference it directly. Adding a required prop is breaking, while adding an optional one is not. The safest approach is to document the public surface and test against it.

## 18: What is tree shaking and why does a library care about it?

Tree shaking is a bundler optimization that removes exported code a consumer never imports. It works well with ES modules, which are statically analyzable, so the bundler can see which exports are used. A library helps by shipping ESM, marking side-effect-free files in `package.json` with `"sideEffects": false`, and avoiding a single huge barrel file that pulls in everything. Without these, a consumer who imports one button may ship the whole library.

## 19: What is the difference between ESM and CommonJS output for a library?

ESM (ECMAScript modules) uses `import` and `export` and is statically analyzable, so bundlers can tree shake it. CommonJS uses `require()` and `module.exports` and is loaded at runtime, which bundlers cannot shrink as easily. Modern libraries publish ESM as the primary format and often add a CommonJS build for older Node.js tooling. Shipping only CommonJS to a modern front-end app usually costs bundle size and sometimes causes duplicate module instances.

## 20: What does the exports field in package.json do for a library?

The `exports` field defines the entry points a package makes public and maps import paths to files. It lets a library hide internal files, offer subpath imports such as `my-ds/button`, and choose different files for `import`, `require` and type checking. Consumers cannot reach files outside the map, which protects the internal structure. It is the modern way to control the public surface of a package.

```json
{
  "name": "@acme/ui",
  "type": "module",
  "sideEffects": ["*.css"],
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js"
    },
    "./button": {
      "types": "./dist/button.d.ts",
      "import": "./dist/button.js"
    },
    "./styles.css": "./dist/styles.css"
  }
}
```

## 21: What is Storybook and what role does it play in a design system?

Storybook is a tool that renders components in isolation, outside any product, so each component can be developed, documented and tested on its own. In a design system it acts as the living catalog: designers and engineers see every variant, state and theme, and consumers read the usage docs next to a live example. It also runs interaction tests and hosts the visual regression baseline. Teams usually deploy it as a static site so anyone can browse it.

## 22: What is a story in Storybook?

A story is one named render of a component with a specific set of arguments, such as "Primary, disabled". Stories use the Component Story Format (CSF), where a default export describes the component and named exports describe each story. Each story becomes a URL and a test target. Writing stories for each important state turns them into documentation and regression coverage at the same time.

```tsx
import type { Meta, StoryObj } from "@storybook/react-vite";
import { Button } from "./button";

const meta = {
  title: "Components/Button",
  component: Button,
  args: { children: "Save" },
} satisfies Meta<typeof Button>;

export default meta;
type Story = StoryObj<typeof meta>;

export const Primary: Story = { args: { variant: "primary" } };
export const Disabled: Story = { args: { variant: "primary", disabled: true } };
```

## 23: What is visual regression testing?

Visual regression testing takes a screenshot of a component or page, compares it against an approved baseline, and fails the build when pixels change beyond a threshold. It catches problems that unit tests miss, such as a padding change, a broken theme token or a font that failed to load. Tools include Chromatic, which runs against Storybook stories, and Playwright's `toHaveScreenshot()` for page-level tests. The main challenge is handling intentional changes, which means reviewing and approving new baselines.

## 24: What does accessibility baked in mean for a component library?

It means accessibility is part of the component's default behavior, so a consumer gets it without extra work. A Dialog traps focus, returns focus on close, closes on Escape and sets the right ARIA attributes. A Checkbox has a label association, a keyboard toggle and an accessible state. The consumer should only need to supply a meaningful label and content. Accessibility that depends on every product team remembering a checklist is usually skipped under deadline pressure.

## 25: Why should a library rarely need custom ARIA roles and states?

ARIA roles, states and properties describe how assistive technology should present an element, and the WAI-ARIA Authoring Practices define standard patterns for widgets such as menus, comboboxes and tabs. Inventing a custom role or an unusual attribute breaks the expectations screen reader users have. A library should use native elements first (`<button>`, `<dialog>`, `<input type="checkbox">`), and add ARIA only when a pattern requires it, following the authoring practices exactly.

## 26: What is a focus trap and why does a dialog need one?

A focus trap keeps keyboard focus inside a region while it is open, so Tab and Shift+Tab cycle through the dialog's controls instead of reaching the page behind it. A modal dialog needs one because a screen reader or keyboard user would otherwise act on content the modal is covering. The trap must also move focus into the dialog on open and return it to the trigger on close. Radix Dialog and React Aria handle this for you, and the native `<dialog>` element with `showModal()` provides modal focus behavior in the browser.

## 27: What is a monorepo and why do design system teams often use one?

A monorepo is one repository that holds several packages, such as tokens, components, icons, documentation and codemods, managed by a workspace tool like pnpm workspaces. Design system packages change together, so keeping them in one repo makes cross-package changes atomic and testable. Tools such as Turborepo and Nx add task caching and dependency-aware builds. The trade-off is that the repo grows, so build and test speed becomes a design concern.

## 28: What is a changeset and how does it help with releases?

A changeset is a small file committed with a pull request that records which packages change and whether the change is a major, minor or patch bump, plus a human-readable summary. The `@changesets/cli` tool reads these files at release time, computes the new versions for each package, updates dependents and writes the changelog. This keeps version decisions in code review rather than in someone's head on release day.

## 29: What is dark mode in the context of design tokens?

Dark mode is a second set of semantic token values, not a set of inverted colors. The semantic token `color.surface.default` maps to white in light mode and to a dark gray in dark mode, and components stay unchanged. Good dark themes also adjust elevation, borders, shadows and the saturation of brand colors, because those values do not look right when simply flipped. Dark mode is a theme, so it should be tested with the same visual regression suite as light mode.

## 30: What is multi-brand theming?

Multi-brand theming lets one component library render several brands, each with its own colors, type, radius and density, from the same component code. The brands override the same semantic tokens or a brand layer of primitives. Components stay brand-neutral, and each brand is a separate token output, such as one CSS file per brand. The design must avoid putting brand names in component code, because that couples every component to every brand.

## 31: What should a component documentation page contain?

A good page explains what the component is for and when not to use it, shows a live example, lists the props with types and defaults, and documents the keyboard and screen reader behavior. It includes do and don't examples, accessibility notes and links to related components. Interactive stories should be embedded so readers see the real component, not a screenshot. The page should be generated from the source where possible, such as prop types from TypeScript, so it does not drift.

## 32: What is design system governance?

Governance is the set of rules that decides what the system accepts, who decides, and how decisions are recorded. It covers the core team's responsibilities, the criteria for adding a component, the process for breaking changes, the deprecation policy, and how disagreements are settled. Governance also sets service levels, such as how fast a pull request is reviewed. Without it, the system grows by whoever writes the loudest request, and the result is inconsistent and hard to maintain.

## 33: What does an open contribution model look like for a design system?

In an open model, any engineer in the company can propose a change, write the code and open a pull request, while a core team reviews and approves. Contributors follow a contribution guide, use the same templates and tests, and attach a changeset. The core team keeps ownership of tokens and core primitives, and contributors own specific components they build. This spreads the workload and makes the system reflect real product needs, while keeping quality with the core team.

## 34: Which adoption metrics matter for a design system?

Useful metrics include adoption rate (the share of UI rendered with system components), component coverage (which system components each product uses), override rate (how often product code overrides system styles), version currency (how many consumers run the latest major) and contribution rate from outside the core team. Vanity metrics such as the number of stories or the number of Figma components say little about real use. Measure them from code, for example with an AST scan, rather than asking teams to self-report.

## 35: What is a deprecation policy?

A deprecation policy states how a component, prop or token is marked as going away, how long it stays available, and what replaces it. A typical policy marks the item with a `@deprecated` JSDoc tag, logs a development warning that names the replacement, documents a migration path, and removes it only in the next major version. Many teams set a minimum window, such as one minor release or six months, so consumers have time to move.

## 36: What is the color-scheme property and what does it do for native controls?

The CSS `color-scheme` property tells the browser which color schemes a page supports, so native UI such as scrollbars, form controls and the default canvas render in the matching palette. Setting `color-scheme: light dark` on the root lets the browser pick the right defaults, and a theme-specific value on `[data-theme="dark"]` keeps native controls in sync with a manual toggle. It should be set alongside the custom property values, not instead of them.

## 37: What is Shadow DOM and why does it matter for a library shipped to many frameworks?

Shadow DOM attaches a separate DOM subtree to an element, with its own scope for styles and IDs. Styles inside the shadow root do not leak out, and page styles do not leak in, unless an inherited property like `color` or a custom property passes through. That isolation is valuable for a library consumed by many apps with different CSS, but it also means global CSS and some form behavior do not apply. Libraries that ship Web Components must decide whether to use shadow roots at all.

## 38: What are Web Components?

Web Components are a set of browser standards for defining custom elements (`customElements.define`), encapsulated markup with Shadow DOM, and reusable templates. They are part of the platform, so they work in any framework or in plain HTML. A design system can ship a button as a custom element, such as `<acme-button>`, and any app can use it. Lit is a small library that makes writing Web Components less verbose, and Stencil is another option for compiling them.

## 39: What is the polymorphic as prop?

The `as` prop lets a consumer change the element a component renders while keeping its styles and behavior, for example `<Button as="a" href="/docs">`. The library types it so the extra props of the new element are allowed, which is why polymorphic typing is hard. It is useful for links that look like buttons, but it can break accessibility if the consumer picks an element that does not match the behavior, so it should be used with care.

## 40: What is asChild in Radix and what problem does it solve?

`asChild` tells a Radix component not to render its default element and instead merge its props and behavior onto its single child. For example, `<Dialog.Trigger asChild><MyButton /></Dialog.Trigger>` attaches the trigger behavior to `MyButton` without wrapping it in an extra `<button>`. This avoids invalid nesting, such as a button inside a button, and keeps the DOM clean. The child must forward its ref and props, which is why custom components must spread props and accept a ref.

## 41: How does a design system differ from a style guide?

A style guide documents how the brand should look, such as colors, fonts and logo use, usually as a static document. A design system includes that guidance and also the reusable implementation: tokens, components, tests and tooling that make the guidance executable. A style guide tells a designer what to do, while a design system lets an engineer ship the result without rebuilding it. Many systems start as a style guide and grow into a system when code reuse becomes necessary.

## 42: What does a ref forward and why do form and popover components need one?

A ref is a handle to a DOM node. Forwarding a ref means the component passes the ref to the element it renders, so a parent can focus it, measure it or attach a library such as a popover positioner. Form components need it for `input.focus()` and for form libraries that read values. In React 19, `ref` is a regular prop for function components, so `forwardRef` is no longer required, although older codebases still use it.

## 43: What is the data-attribute styling pattern and why do headless libraries use it?

Headless libraries expose component state as `data-*` attributes, such as `data-state="open"`, `data-disabled` and `data-highlighted`, so the consumer can style each state with CSS selectors. The styling layer does not need to know the component's internal JavaScript state, and the same attributes work with any CSS approach. Because these attributes are part of the public API, changing their names is a breaking change.

```css
.menu-item[data-highlighted] {
  background: var(--color-surface-hover);
}

.menu-item[data-disabled] {
  opacity: 0.5;
  pointer-events: none;
}
```

## 44: What is a design token category, and which categories should a system define first?

A token category groups tokens by purpose, such as color, space, typography, radius, elevation, border, motion and z-index. Start with color, space and typography, because almost every component needs them and they cause the most visual inconsistency. Radius, elevation and motion come next, and they are easier to add later. Defining categories early also helps Figma variable collections and code outputs match each other.

## 45: What is the difference between theming at the component level and at the system level?

System-level theming changes the global tokens that every component reads, such as the brand color or the density. Component-level theming changes the tokens a single component reads, such as the background of only the Card, usually through a component token layer like `card.background`. System theming covers most needs. Component tokens are useful when one component must differ from the rest, but too many of them multiply the number of values a designer has to maintain.

## 46: What are logical CSS properties and why do they matter for RTL support?

Logical properties describe layout in terms of the writing flow, such as `margin-inline-start` and `padding-block` instead of `margin-left` and `padding-top`. When a page switches to right-to-left, the logical values follow the direction automatically, so components do not need a separate RTL stylesheet. A design system that uses physical properties has to maintain mirrored styles, which is error-prone. Logical properties are supported in all current browsers.

## 47: What role do Figma variables play in a token workflow?

Figma variables store design tokens inside a Figma file, with modes for light and dark themes and collections for primitives and semantics. Designers use them so components and previews reflect the same values as the code. A sync step, often through an export plugin or a script, writes them into the token source files in the repo. Figma variables are a design-side view of the tokens, so the repo should remain the authority for code, with a clear rule for which side wins when they disagree.

## 48: What is a codemod?

A codemod is a script that rewrites source code automatically, usually by parsing it into an AST and changing matching nodes. Design systems use codemods to migrate consumers across breaking changes, such as renaming a prop or replacing a removed component. jscodeshift is a common tool for JavaScript and TypeScript, and ast-grep is a faster option for pattern-based rewrites. A good codemod is idempotent, reports what it could not change, and is tested on fixtures.

## 49: What is a release channel (latest, next, beta) for a library?

A release channel is an npm dist-tag that points to a version. The `latest` tag is the default for `npm install`, and a `next` or `beta` tag points to prerelease builds that consumers opt into explicitly, such as `npm install @acme/ui@next`. Channels let a team test a major version in a real app before it becomes the default. Publishing a prerelease for each merged change gives early adopters a steady stream of feedback before a release.

## 50: What is an escape hatch and why is overuse a warning sign?

An escape hatch is a way for consumers to bypass the system's constraints, such as a `style` prop, a `className` that overrides everything, or a `!important` rule in product CSS. Escape hatches are needed for the cases the system did not anticipate. When many teams use them often, it signals that the component is missing a variant, the API is too rigid, or the token set lacks a value the product needs. Track override usage, and treat repeated overrides as a backlog of missing features.

# Moderate Questions (51-100)

## 51: How would you design a token pipeline from Figma to code, end to end?

Start with a token source in DTCG format, edited through a Figma export plugin or a sync script, and committed to the design system repo. A CI job runs Style Dictionary to produce CSS variables, TypeScript constants and any native outputs, then runs tests that check every semantic token resolves and has the right type. The generated package is published with a changeset, and the components package depends on it. Designers see the same values in Figma variables. The key controls are one reviewed source, a generated output that is never edited by hand, and a check that fails the build on unresolved references.

## 52: How do you structure token tiers (primitive, semantic, component) and why?

Tier one holds primitives, the raw palette and scale values. Tier two holds semantic tokens that describe intent, such as `color.text.muted` or `space.inset.md`. Tier three, optional, holds component tokens such as `button.primary.background`, which alias the semantic tier. Components read tier two or three only. Each tier adds a place to change a theme or a single component without touching the rest. Do not create tier three until a component needs it, because each extra layer adds indirection that designers and engineers must follow.

## 53: How do you avoid a flash of the wrong theme on server-rendered pages?

The theme must be known before the browser paints. A small inline script in the document head reads the saved preference, falls back to `prefers-color-scheme`, and sets an attribute such as `data-theme` on `<html>` before the stylesheet applies. The server can also read a cookie and render the correct attribute directly, which avoids the script for most visits. The script must be allowed by the page's Content Security Policy, using a nonce or hash.

```html
<script>
  (function () {
    var saved = localStorage.getItem("theme");
    var dark =
      saved === "dark" ||
      (!saved && matchMedia("(prefers-color-scheme: dark)").matches);
    document.documentElement.dataset.theme = dark ? "dark" : "light";
  })();
</script>
```

## 54: How do you implement dark mode with color-scheme and light-dark()?

The CSS `light-dark(light, dark)` function returns one of two values depending on the computed `color-scheme` of the element it is used on. Set `color-scheme` per theme so the function and native controls agree. A manual toggle then only changes `data-theme`, and no component knows which theme is active.

```css
:root {
  --surface: light-dark(#ffffff, #0b1220);
  --text: light-dark(#111827, #e5e7eb);
}

[data-theme="light"] {
  color-scheme: light;
}
[data-theme="dark"] {
  color-scheme: dark;
}
```

## 55: How do you write a Style Dictionary config for CSS and TypeScript outputs?

Define one platform per output and point `source` at the token files. Style Dictionary 4 is ESM-first, so the config is a `.mjs` file that creates a `StyleDictionary` instance and awaits `buildAllPlatforms()`. The CSS output uses a variables format on `:root`, and the TypeScript output uses a declarations format, so product code gets autocomplete for token names. Keep transforms in the platform config so each target can differ.

```js
// style-dictionary.config.mjs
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
          options: { selector: ":root" },
        },
      ],
    },
    ts: {
      transformGroup: "js",
      buildPath: "dist/",
      files: [
        {
          destination: "tokens.ts",
          format: "typescript/es6-declarations",
        },
      ],
    },
  },
});

await sd.buildAllPlatforms();
```

## 56: How do you handle token aliases and references in DTCG format?

A DTCG alias is a string wrapped in curly braces, such as `"{color.blue.600}"`, that points to another token by its path. The build tool resolves the reference and emits either the final value or a CSS `var()` reference, depending on the output format. Two failure modes matter. A circular reference or a reference to a missing token should fail the build. A reference to a token of a different `$type` should also fail. Validation should run in CI, not at runtime.

## 57: How do you design a Button API that scales without prop explosion?

Model the axes that really vary: `variant` (intent), `size` and `density`, plus a small set of boolean states such as `loading`. Put the rest in composition: icons as children or slots instead of `iconLeft` and `iconRight` props. Constrain combinations with a variant function like CVA so unsupported pairs are type errors. Avoid a prop for each visual tweak, because each one becomes a long-term API commitment. If a consumer needs something the API lacks, the escape hatch should be a documented extension point, not a new boolean.

```tsx
import { cva, type VariantProps } from "class-variance-authority";

const button = cva("btn", {
  variants: {
    variant: {
      primary: "btn-primary",
      secondary: "btn-secondary",
      danger: "btn-danger",
    },
    size: { sm: "btn-sm", md: "btn-md", lg: "btn-lg" },
  },
  defaultVariants: { variant: "primary", size: "md" },
});

type ButtonProps = React.ButtonHTMLAttributes<HTMLButtonElement> &
  VariantProps<typeof button> & { loading?: boolean };

export function Button({
  variant,
  size,
  loading,
  className,
  ...props
}: ButtonProps) {
  return (
    <button
      className={button({ variant, size, className })}
      aria-busy={loading || undefined}
      {...props}
    />
  );
}
```

## 58: Should you build a dialog from scratch or on a headless primitive?

Build on a headless primitive unless the team has a specific reason not to. Radix Dialog, React Aria and the native `<dialog>` element already handle focus trapping, scroll locking, Escape handling, portal rendering and ARIA wiring, which are hard to get right and easy to break. Building from scratch means owning all of that, plus the test matrix across screen readers and browsers. The team then styles the primitive with its own tokens. Building from scratch only makes sense for a component the primitives do not model, such as a unique canvas-based control.

## 59: How does copy-into-repo (the shadcn/ui model) compare with npm package distribution?

shadcn/ui copies component source into the consumer's repo through a CLI, so the team owns and edits the code, and styles come from its own Tailwind setup. npm distribution keeps the code in a versioned package that the consumer upgrades. Copying gives maximum flexibility and no upgrade pressure, but fixes and accessibility improvements do not arrive automatically, and versions drift across apps. Packages give a single upgrade path and semver guarantees, at the cost of a public API that is harder to change. Many companies combine them: a package for tokens and primitives, and copyable recipes for product-specific variations.

## 60: How do you build an accessible Select (combobox) component?

Follow the WAI-ARIA combobox pattern, not a custom one. The input or trigger has the `combobox` role with `aria-expanded`, `aria-controls` pointing at the listbox, and `aria-activedescendant` for the highlighted option, or the focus moves into the options. Arrow keys move the highlight, Enter selects, Escape closes, and typing filters the list. The popup should be positioned so it does not cover the focused control. A headless primitive such as React Aria's `useComboBox` implements this, and the design system then styles it. Tests should check keyboard interaction and the announced state, not only the rendered output.

## 61: How do you implement controllable state in a custom hook?

A controllable hook takes an optional controlled value and an optional default, and returns the current value and a setter. When the controlled prop is defined, the hook returns it and never updates internal state. When it is undefined, the hook uses internal state. The setter calls the change callback in both modes. This lets one component serve both usage styles without branching in every handler.

```tsx
import { useCallback, useState } from "react";

export function useControllableState<T>(
  value: T | undefined,
  defaultValue: T,
  onChange?: (next: T) => void,
) {
  const [internal, setInternal] = useState(defaultValue);
  const isControlled = value !== undefined;
  const current = isControlled ? value : internal;

  const setValue = useCallback(
    (next: T) => {
      if (!isControlled) setInternal(next);
      onChange?.(next);
    },
    [isControlled, onChange],
  );

  return [current, setValue] as const;
}
```

## 62: How do you make a library work across Server and Client Components?

Mark the entry points that use hooks, context or browser APIs with the `"use client"` directive, so the framework knows to ship them as client code. Leave pure presentational components without the directive so they can render on the server, if they do not depend on client state. Keep the boundary as low as possible, because each client module pulls its dependencies into the client bundle. Test the library in a server-rendering app, not only in a plain client-side test environment, since many failures only appear during server rendering.

## 63: Why does runtime CSS-in-JS conflict with React Server Components?

Runtime CSS-in-JS libraries generate style rules and insert them into the document during rendering, and they often rely on React context to pass the theme. Server Components do not have context and do not run in the browser, so the styles either leak into the server output without being collected or the library must be used only inside client components. Streaming makes this harder, because styles must be emitted before the markup that uses them. This is why many teams moved to build-time CSS, such as CSS Modules, vanilla-extract or utility classes, which produce static stylesheets.

## 64: How do you choose a CSS strategy for a component library?

Decide based on who consumes the library and where it renders. Build-time CSS (CSS Modules, vanilla-extract, Tailwind output) produces static files, has no runtime cost, works with Server Components and is easy under a strict CSP. Utility-first CSS fits teams that already use it, but it puts class names in consumer markup. Runtime CSS-in-JS offers dynamic styles from JavaScript, at the cost of runtime work and SSR and CSP complexity. For most design systems, build-time output driven by CSS custom properties is the safest default.

## 65: How do you use cascade layers to control override order?

`@layer` groups styles into named layers, and the browser resolves conflicts by layer order before it looks at specificity. Declare the order once at the top, so the design system's base and component styles sit below the application's overrides. This removes the need for high-specificity selectors or `!important` to win a fight with the library.

```css
@layer reset, tokens, base, components, overrides;

@layer components {
  .btn {
    padding-inline: var(--space-4);
    background: var(--color-action-primary);
  }
}

@layer overrides {
  .checkout .btn {
    border-radius: 999px;
  }
}
```

## 66: How do you configure the build for ESM and CJS output, types and sideEffects?

Build each module into a separate file rather than one bundle, so consumers can tree shake and deep-import. Tools such as tsup, Rollup or Vite library mode can emit ESM and CJS from one config, and `tsc --emitDeclarationOnly` generates the `.d.ts` files. Mark CSS as a side effect in `sideEffects` so it is not removed. Check the output with a tool such as `publint` and `@arethetypeswrong/cli`, which catch broken `exports` maps and type resolution.

## 67: How do you type variant props so autocomplete is good?

Derive the prop types from the variant definition instead of writing them twice. With CVA, `VariantProps<typeof button>` produces a union of the allowed values for each variant. Extend the native element props with `ComponentPropsWithoutRef` or the DOM attribute types so consumers keep the standard attributes. Use discriminated unions when two props must be used together, for example an icon-only button that requires an `aria-label`. Types should fail when a consumer omits the accessible name.

## 68: How do you write stories that double as interaction tests with play functions?

A story can include a `play` function that drives the component with the user event helpers and asserts the result. This means the same story documents a behavior and fails the test run when the behavior breaks. Keep play functions short, and use role-based queries such as `getByRole` so they test what assistive technology sees. Run the tests through Storybook's test runner in CI.

```tsx
import type { Meta, StoryObj } from "@storybook/react-vite";
import { expect, fn, userEvent, within } from "storybook/test";
import { Button } from "./button";

const meta = { title: "Components/Button", component: Button } satisfies Meta<
  typeof Button
>;
export default meta;
type Story = StoryObj<typeof meta>;

export const ClickCount: Story = {
  args: { children: "Save", onClick: fn() },
  play: async ({ canvasElement, args }) => {
    const canvas = within(canvasElement);
    await userEvent.click(canvas.getByRole("button", { name: "Save" }));
    await expect(args.onClick).toHaveBeenCalled();
  },
};
```

## 69: How do you set up visual regression with Chromatic or Playwright?

Chromatic takes every story, renders it in a cloud browser, and compares the screenshots with the approved baselines. Reviewers accept or reject each change in a web UI, and the baseline updates on acceptance. Playwright's `toHaveScreenshot()` does the same for pages or components in your own infrastructure, storing baselines in the repo or in a shared store. Pick one tool for each scope, and keep baselines for each browser and operating system you support, because fonts and anti-aliasing differ between them.

```ts
import { expect, test } from "@playwright/test";

test("primary button in dark theme", async ({ page }) => {
  await page.goto(
    "/iframe.html?id=components-button--primary&globals=theme:dark",
  );
  await expect(page.locator("#storybook-root")).toHaveScreenshot(
    "button-dark.png",
  );
});
```

## 70: How do you reduce flakiness in visual tests?

Most flakiness comes from timing and environment. Wait for fonts with `document.fonts.ready`, disable animations and transitions in the test setup, and freeze dates, random IDs and avatars with fixed data. Run tests in the same container image locally and in CI so rendering matches. Mask regions that legitimately change, such as timestamps, instead of raising the global threshold. Retry only to diagnose, and track the flake rate so a new flaky story does not slip through.

## 71: How do you run accessibility checks in CI with axe?

Run axe-core against each story or page in the test suite and fail on violations of the agreed impact level. `@axe-core/playwright` provides an `AxeBuilder` that analyzes the current page and returns violations. axe only detects the subset of WCAG failures that can be checked by machine, such as missing names and low contrast, so it complements manual and keyboard testing rather than replacing them. Keep a documented list of accepted exceptions, each with an owner and a date.

```ts
import AxeBuilder from "@axe-core/playwright";
import { expect, test } from "@playwright/test";

test("dialog has no detectable accessibility violations", async ({ page }) => {
  await page.goto("/iframe.html?id=components-dialog--open");
  const results = await new AxeBuilder({ page })
    .withTags(["wcag2a", "wcag2aa"])
    .analyze();
  expect(results.violations).toEqual([]);
});
```

## 72: How do you organize a monorepo with Turborepo or Nx for a design system?

Split the repo into packages by ownership and release cadence: tokens, primitives, components, icons, docs and codemods. Internal packages reference each other with the `workspace:*` protocol in pnpm. Turborepo or Nx defines tasks such as `build`, `test` and `lint`, with a dependency graph so a change to tokens rebuilds only what depends on tokens. Cache outputs both locally and remotely. Keep the number of packages reasonable, because every package adds a release and a changelog.

## 73: How do you use changesets in a release workflow?

Every pull request that changes a published package includes a changeset file that names the package and the bump type. A bot or a CI check can fail a pull request that has no changeset. On the release branch, `changeset version` applies the bumps and updates changelogs, and `changeset publish` publishes the changed packages. Reviewers check the summary text, because it becomes the public changelog that consumers read.

## 74: How do you publish with npm provenance and a dist-tag strategy?

Publish from CI rather than a laptop, and use `npm publish --provenance` so the package records the workflow that built it, which helps consumers verify where it came from. Use `latest` for stable releases, `next` for prereleases from the main branch, and a named tag for experiments. Keep the CI token scoped and short-lived, and require two-factor authentication for owners. Never let a prerelease take the `latest` tag by accident, because every consumer would receive it on the next install.

## 75: How do you plan a breaking change in a major version?

Start with an RFC that lists the change, the reason, the consumers affected and the migration path. Ship the replacement in a minor release first and deprecate the old API with a warning that names the replacement. Provide a codemod for the mechanical part and a written guide for the rest. Test the major release in a few pilot consumers through a `next` channel, then publish the major with the changelog and a support window for the previous major. The point is that consumers see the change coming for weeks before it breaks.

## 76: How do you write a codemod for a renamed prop with jscodeshift?

Parse the source with jscodeshift, find the JSX elements of the component you care about, rename the matching attributes, and return the new source only when something changed. Returning `undefined` tells the runner to skip the file, which keeps reports accurate. Run it on a branch with `--dry` first, then with the TSX parser so type annotations survive. Add a fixture test for each rule so the codemod does not regress as the API changes.

```js
// codemods/rename-button-color.js
export default function transformer(file, api) {
  const j = api.jscodeshift;
  const root = j(file.source);
  let changed = false;

  root
    .find(j.JSXOpeningElement, { name: { name: "Button" } })
    .forEach((path) => {
      j(path)
        .find(j.JSXAttribute, { name: { name: "color" } })
        .forEach((attr) => {
          attr.node.name.name = "tone";
          changed = true;
        });
    });

  return changed ? root.toSource() : undefined;
}
```

Run it with `npx jscodeshift -t codemods/rename-button-color.js src --parser=tsx --dry --print`.

## 77: How do you deprecate a component or prop without breaking consumers?

Mark the old API with a `@deprecated` JSDoc tag that names the replacement, so editors show a strikethrough and point to the new API. Log a one-time development warning, and keep the old behavior working in the current major version. Publish the replacement in a minor release first, so the migration can happen before the removal. Document the removal date in the changelog, and remove the API only in the next major version, with a codemod if the change is mechanical.

## 78: How do you version the tokens package separately from the components?

Tokens change on a different rhythm from components. A brand refresh can change hundreds of values without any component API change, and a new component may need no new tokens. Publishing tokens as their own package with its own changesets lets products upgrade the look independently and pin a token version when they need stability. The components package declares the token range it needs as a dependency. Removing or renaming a token is a major change to the token package, even if no component changes.

## 79: How do you build an icon library with tree shaking and sprites?

Each icon should be its own module that exports a component, so a bundler can drop unused icons. Generate these modules from SVG files in CI, normalize the SVG (strip IDs, set `viewBox`, use `currentColor` for fill) and export them through per-icon subpath entries. An SVG sprite is an alternative for many icons that are used on many pages, because the browser caches one file. Icons should be decorative by default, with `aria-hidden="true"`, and get a label only when they carry meaning on their own.

## 80: How do you support RTL layouts with logical properties?

Write styles with logical properties (`margin-inline`, `inset-inline-start`, `border-start-end-radius`), set `dir="rtl"` on the document or on a subtree, and let the browser mirror the layout. Icons that have direction, such as arrows, need an explicit flip rule keyed off `:dir(rtl)`, because not every icon should mirror. Text alignment, numbers and punctuation follow the Unicode bidirectional algorithm, so test with real Arabic or Hebrew copy. Keep the RTL checks in the visual regression suite as their own story set.

## 81: How do you build a form field wrapper that wires ARIA automatically?

A field wrapper generates a stable ID with `useId`, passes it to the label's `htmlFor` and the control's `id`, and sets `aria-describedby` to the description and error elements when they exist. When there is an error, it sets `aria-invalid="true"` on the control and renders the message in a region that screen readers announce. Consumers should not wire these by hand. The wrapper can use a context so the control reads the IDs without extra props.

```tsx
import { createContext, useContext, useId } from "react";

const FieldContext = createContext<{
  id: string;
  describedBy?: string;
  invalid: boolean;
} | null>(null);

export function Field({
  invalid = false,
  hasDescription = false,
  children,
}: {
  invalid?: boolean;
  hasDescription?: boolean;
  children: React.ReactNode;
}) {
  const id = useId();
  const describedBy =
    [hasDescription && `${id}-desc`, invalid && `${id}-error`]
      .filter(Boolean)
      .join(" ") || undefined;
  return (
    <FieldContext.Provider value={{ id, describedBy, invalid }}>
      {children}
    </FieldContext.Provider>
  );
}

export function useField() {
  const ctx = useContext(FieldContext);
  if (!ctx) throw new Error("useField must be used inside <Field>");
  return ctx;
}
```

## 82: How do you make toasts and live regions accessible?

A toast is a status message, so it belongs in a live region. Keep one persistent container in the DOM with `role="status"` for polite messages or `role="alert"` for urgent ones, and insert text into it rather than creating the container on demand, because screen readers often miss a region that appears with its message. Toasts must not steal focus. Give users a way to pause or dismiss them, and keep them on screen long enough to read, with a longer timeout when the toast has an action.

## 83: How do you implement multi-brand theming for a white-label product?

Build each brand's token set as a separate output, with the same semantic token names and different primitive values. Load the brand's stylesheet according to a runtime or build-time setting, for example a `data-brand` attribute on `<html>` that selects one of several CSS files. Components never import brand code. Brands may also differ in assets, fonts and copy, so keep those in configuration that the app injects. Test every brand against the same visual regression suite, and check contrast for each one, because brand colors often fail WCAG contrast on the default background.

## 84: How do you document components with props tables and do and don't examples?

Generate the props table from the component's TypeScript types or a manifest produced by the build, so the table always matches the code. Write the usage guidance by hand: when to use the component, when to choose a neighbor, and the accessibility notes. Show do and don't examples as paired stories with a short reason for each. Keep the examples in the live documentation so they are tested, and link each prop to its tokens when the value comes from the theme.

## 85: How do you run an RFC process for new components?

An RFC is a short written proposal with the problem, the proposed API, alternatives considered, accessibility requirements and the design. It is reviewed in a fixed window by the core team and a few consumers, with a clear decision and a recorded reason. Accepted RFCs become an issue with an owner and a milestone, and rejected ones are kept so the same idea is not proposed again without new information. The process should be light for small additions and heavier for new patterns, so teams do not wait weeks for a tooltip.

## 86: How do you decide what belongs in the design system versus product code?

Promote a pattern to the system when at least two or three products need it, when getting it wrong has accessibility or brand consequences, and when the API can be stated in a sentence. Keep it in product code when it reflects one product's business logic, when the design is still changing rapidly, or when it depends on product data. A useful test is to ask what would break if the component changed for one product. Revisit the decision as usage grows, because product code that copies across teams is a sign that a component is missing.

## 87: How do you measure adoption across many repos?

Scan each repo's source with an AST-based tool to count imports from the design system and count the usage of non-system equivalents, such as raw buttons or custom modals. Run the scan in CI or nightly, store the results by repo and by team, and chart the adoption rate over time. Pair the numbers with the package version each repo uses, so you can see which teams are behind. Use the data to find which components to improve, not to rank teams in public.

## 88: How do you detect and reduce overrides in product code?

Count the places where product code passes a `style` prop, uses `!important`, or targets internal class names of system components. A lint rule can flag internal selectors and inline styles, and a CSS audit can find `!important` outside the layers. For each common override, find the missing variant or token and add it to the system, then track the override count falling. Overrides that remain should have a reason recorded next to them, so reviewers can tell a deliberate escape from a workaround.

## 89: How do you run design reviews of components in pull requests with visual diffs?

Attach visual diffs to the pull request automatically, using Chromatic or a Storybook CI job that comments the changed stories. Designers review the diffs and approve or request changes, and the approval becomes part of the review requirement. Reviewers can open the Storybook build from the pull request to try keyboard interaction and the dark theme. This keeps design review inside the normal engineering flow, so a visual change cannot merge without someone who owns the design approving it.

## 90: How do you build a Web Component version of a Button with Lit?

Extend `LitElement`, define the element with `customElements.define` through the `@customElement` decorator, and render a native `<button>` in a shadow root. Expose attributes as reactive properties with `reflect` when the attribute should mirror the property. Use `static formAssociated = true` and `ElementInternals` if the element must take part in a form, and use `slot` for projected content. Use CSS custom properties for theming, because they pass through the shadow boundary.

```ts
import { LitElement, css, html } from "lit";
import { customElement, property } from "lit/decorators.js";

@customElement("acme-button")
export class AcmeButton extends LitElement {
  static styles = css`
    button {
      background: var(--color-action-primary, #1d4ed8);
      color: var(--color-text-inverse, #ffffff);
      border-radius: var(--radius-md, 6px);
    }
  `;

  @property({ type: Boolean, reflect: true }) disabled = false;

  render() {
    return html`<button ?disabled=${this.disabled}><slot></slot></button>`;
  }
}
```

## 91: What are the trade-offs of a React-only library versus Web Components with Lit?

A React library fits well when every consumer uses React and the team wants React idioms such as hooks, context and refs. It is simpler to write and test, but Vue, Angular and plain HTML consumers must either wrap it or cannot use it. Web Components with Lit run in any framework, and their theming through custom properties crosses the shadow boundary. The costs are weaker integration with React's data flow, more work for events and forms, and a shadow boundary that complicates some global CSS and testing. Many teams choose React first and add a Web Component build later for the consumers that need it.

## 92: How do you handle framework-specific event names and form participation when wrapping components for Vue or Angular?

Custom elements dispatch DOM events, so the wrapper has to map them to the framework's event binding. Vue uses `@change` and Angular uses `(change)`, and both work with standard events when the event name is stable. Use `CustomEvent` with a clear name and `detail` for data. Form participation requires `formAssociated` and `ElementInternals`, because a custom element does not join a form by default. Test the wrapper in each framework's test setup, since a DOM event that works in plain HTML may not reach a framework's event handler under a different name.

## 93: What should a library declare as a peer dependency and what should it bundle?

Declare React, and any other library that the app must share, as a `peerDependencies` entry, so the consumer's app provides one copy. Bundle or depend on internal helpers that are not shared with the app, such as a small utility, so they do not leak into the consumer's dependency tree. Use a wide peer range, such as `^18.2.0 || ^19.0.0`, so the library installs in both majors during migrations. Test against each supported peer version in CI.

## 94: How do you design default styles so consumers can override them predictably?

Put defaults in a low cascade layer and expose customization through custom properties and variants, not through selectors that are hard to override. Keep specificity low: one class per component, with no element selectors that match descendants inside it. Document which properties are public and which are internal. When a consumer needs a change the tokens cannot express, the library should provide a documented slot or class hook rather than asking consumers to match the internal DOM.

## 95: How do you design keyboard navigation for a menu (roving tabindex vs aria-activedescendant)?

Both patterns let arrow keys move between items. With roving tabindex, each item is focusable, the active item has `tabindex="0"` and the others have `tabindex="-1"`, and the code moves real focus with `element.focus()`. With `aria-activedescendant`, focus stays on the container and the container names the highlighted item by ID. Roving tabindex works well for toolbars and grids where items have their own controls, and `aria-activedescendant` is simpler for combobox-like lists where the input must keep focus. Either way, Home, End and typeahead should work, and the active item should be visible.

## 96: How do you test a component across React versions in CI?

Use a matrix job in CI that installs each supported React version, such as 18 and 19, and runs the unit and story tests. Keep the test setup in one place so the matrix changes only the installed versions. Check the peer dependency declarations as well, because a wrong range passes locally and fails in the consumer. Add a smoke test that renders the library in a Next.js or Vite app, since build tooling and server rendering can differ from a test runner.

## 97: How do you debug a component that looks different in one consuming app?

First confirm the component version with the lockfile and the rendered class names. Then compare the computed styles in the failing app and in Storybook, using browser devtools, to find which rule wins. Common causes are a global reset that targets the element, a different `color-scheme`, a missing theme attribute, a stylesheet that loads after the library's stylesheet and a duplicate copy of the CSS from another package. Cascade layers and `:where()` in the library help prevent these conflicts.

## 98: How do you debug duplicate library copies causing hook errors?

The "Invalid hook call" error often means two copies of React are loaded, for example one from the app and one bundled into a library. Run `npm ls react` to list every installed copy and find which package brings it. Make React a peer dependency of the library, and fix the version mismatch so one copy is installed. In a bundler, `resolve.dedupe` in Vite or the equivalent setting in webpack forces one copy. Check for linked packages in a monorepo that resolve to a different `node_modules`.

## 99: How do you handle font loading and typography tokens across brands?

Define font families as tokens, and load each brand's font files with `@font-face` using `font-display: swap` so text appears immediately with a fallback. Use `size-adjust`, `ascent-override` and similar descriptors on the fallback font to reduce layout shift when the web font arrives. Keep the type scale in tokens so the same scale applies to every brand, and let brands override only the family and the weights they actually ship. Subset the font files per language to reduce payload.

## 100: How do you choose between slots and props for icons and content?

Use a prop when the value is simple, has a fixed type and the component needs to read it, such as a `label` string. Use a slot or a child when the content is arbitrary markup, such as an icon, a badge or a custom layout, because the component cannot know its shape ahead of time. For icons, accept an element rather than an icon name, so the consumer can pass any icon from any library without the component importing them. Keep accessibility in mind: a slot that holds an icon-only control must still require an accessible name.

# Advanced Questions (101-150)

## 101: Design a design system for 20 product teams. What do you build first, and how do you staff and govern it?

Start with an audit of the existing UI across the 20 teams, counting the most-repeated patterns, the variant drift and the accessibility failures. Build the foundation first: tokens, theming, and the five or six primitives every product needs (Button, Input, Dialog, Menu, Select, Toast). Ship them to two pilot teams before announcing anything, and fix what breaks. A realistic staffing for this scope is a core team of four to six engineers and one or two designers, plus named contributors from the larger teams, with a sponsor who can settle priority disputes. Governance starts with a contribution guide, an RFC path for new components, a changelog that consumers actually read, and service levels for reviews. Adoption is earned through pilots and a migration tool, not a mandate, so measure it per team and invest where it lags.

## 102: How would you design one token pipeline that serves web, iOS and Android?

Keep one canonical DTCG source and transform it per platform with Style Dictionary, which has built-in outputs for CSS, Android XML and Swift or Objective-C. Each platform owns its transform config, but all of them read the same token names, so the semantic layer is shared. Generate native packages (an npm package, a Swift Package, an Android library) in CI, and version them together so a token release is one event. Keep the platform-specific values, such as font metrics or shadow models, in a platform layer that the shared source can reference. The design risk is that native platforms cannot express everything the web can, such as some gradients, so the source should only contain values all targets can render, with explicit platform overrides.

## 103: How would you design a multi-brand, multi-theme system for 10 brands with light, dark and high contrast?

Separate three axes: brand, mode and density or contrast. Brand changes primitives such as hue, radius and typeface. Mode changes semantic aliases for light, dark and high contrast. Each combination is a theme that the build resolves into one CSS file, or the build emits a shared base plus small override files that load by attribute, such as `data-brand` and `data-theme`. Ten brands times three modes is 30 combinations, so generate them from the source instead of storing them by hand. Enforce a contrast check for every generated combination, and fail the build when a semantic text color drops below the target ratio on its background. High contrast should be a mode with its own semantic values, not a filter applied after the fact, because filters break images and focus rings.

## 104: How would you structure a package graph in a monorepo to keep builds fast at scale?

Keep the graph shallow and acyclic: tokens at the bottom, then primitives, then components, then product-facing bundles. Each package should declare only the dependencies it uses, so a change to one component rebuilds that component and its dependents, not the whole library. Avoid barrel files that re-export everything, because they make the bundler and the type checker process unrelated code. Use TypeScript project references so the compiler reuses output for unchanged packages. Measure the critical path with the task runner's graph and fix the slowest link first, which is often a single large package or a generated file.

## 105: How would you design remote caching for a large design system monorepo?

Task runners such as Turborepo and Nx hash each task's inputs (source files, dependencies, environment variables and config), and reuse cached outputs when the hash matches. A remote cache shares those outputs across developers and CI runners, so a green build on one machine saves time everywhere. The main risks are hashing too little, which serves stale outputs, and hashing too much, which misses the cache on every change. Declare outputs and inputs carefully, exclude generated files from inputs, and pass environment variables that change the output into the hash. Treat the cache as an optimization that must never change the result, and run occasional cold builds to prove it.

## 106: How would you set cadence and consumer communication for a library used by 200 internal apps?

Set a predictable release train, such as a minor release every two weeks and a major release no more than twice a year, so consumers can plan. Publish a changelog on each release with the summary, the consumer impact and the upgrade command, and post it in the channels where developers actually read. Track version currency per app, and set a support window so the previous major gets security and critical fixes for a fixed period. Notify owners of apps on unsupported versions by name rather than through a broad announcement. Predictability and clear impact notes matter more to consumers than the release frequency itself.

## 107: How do you run a major version migration across 20 teams with different release cadences?

Stage the migration. Ship the new major to a `next` channel and migrate two pilot teams with the codemod, and fix the gaps they find. Publish a migration guide with a checklist and a time estimate. Track each team's status in a shared board, and give each team a target date that fits its cadence, rather than one global deadline. Keep the old major supported for a published window, and make the codemod idempotent so a team can run it more than once. Teams with slow cadences need the most help, so offer a pairing session and do part of the work for them when the change is mechanical.

## 108: How do you stop a breaking change from reaching production in consumer apps?

Test the library against real consumers before release. Run a nightly job that installs the candidate build into a set of representative apps, builds them and runs their own tests, and report failures to the library owners before publishing. Use visual regression on the consumer's critical pages where possible. Use a `next` tag so consumers opt in, and let consumers pin exact versions in the lockfile so an update is a deliberate change they review. Document the breaking change in the changelog with the failing pattern, so consumers can search for it. The goal is that breaking changes are found in the candidate build, not in production.

## 109: How would you run a canary or next channel that consumers opt into?

Publish each merged change to a `next` dist-tag, and let a small set of canary apps install it automatically on a schedule. The canary apps run their normal test suites and report failures to a dashboard. Promote a version to `latest` only after the canary set passes for a set period. Consumers who opt in get early fixes and bear the risk, which is a fair trade for early adopters. Make rollback easy by keeping the previous version published and documented, so a bad canary can be reverted in one lockfile change.

## 110: How would you design a visual regression pipeline for 2,000 stories?

Run tests in parallel across several workers or shards, and cache browser instances. Use change-based testing so only stories affected by a diff are captured, which is what Chromatic calls TurboSnap. Stabilize the environment with fixed fonts, a fixed viewport, and disabled animations, so the rate of false positives stays low. Group related stories into one test where the setup is shared, and skip stories that are pure documentation. Watch the cost per run and the review queue size, because a noisy pipeline gets ignored. A reviewer should see a bounded number of diffs per pull request, and any story that needs many diffs should be split.

## 111: How do you handle a component whose accessibility fails only in one browser or screen reader?

Reproduce the failure with the exact browser and assistive technology version, since behavior varies by combination. Check whether the problem is in the component or in the platform, for example a known VoiceOver quirk with a particular ARIA pattern, and consult the headless library's documentation, because those libraries often test these combinations. Fix the component by using the most standard pattern that works everywhere, not by adding browser-specific code, unless the workaround is isolated and documented. Add a regression test that covers the behavior at the level where it broke, and record the known limitation in the component docs if no fix exists.

## 112: How do you design a public component API that stays stable for years?

Expose the smallest surface that solves the real use cases, and treat every prop as a commitment. Prefer composition for layout, so new layouts do not need new props. Use string unions for variants instead of booleans, because a new variant is additive while a new boolean combination is hard to reason about. Avoid exposing internal state or DOM structure that consumers will rely on in tests. Name things by purpose, not appearance, so a rebrand does not require a rename. Review each new API in an RFC against the question of how it will be extended in two years.

## 113: How do you design a theme runtime that avoids re-rendering the whole React tree on theme change?

Keep theme values in CSS custom properties, so a theme change updates the stylesheet and the browser recalculates styles without React re-rendering anything. Components should consume the theme through CSS, and React should only hold the theme name, such as `light` or `dark`, in a small store. If a component needs a JavaScript value, read it through a store subscription with `useSyncExternalStore`, so only components that read that value update. Avoid a single context whose value object changes on every theme update, because every consumer re-renders. Measure with the React profiler after a theme switch to confirm the number of re-rendered components.

## 114: How do nested CSS custom property overrides behave, and what are the failure modes?

A custom property's value is computed on the element where it is declared, and a `var()` inside it is resolved at that point. If `:root` declares `--surface-alt: var(--surface)`, then a nested `[data-theme="dark"]` that overrides only `--surface` does not change `--surface-alt` for its children, because the children inherit the already-computed `--surface-alt` from `:root`. The fix is to redeclare every dependent property in the nested theme, or to avoid chained aliases across a theme boundary. Registered custom properties through `@property` add a type and an initial value, which help with animation but do not change this inheritance rule. Generate the theme files from the source so this cannot be forgotten.

## 115: How do you secure a design system's npm supply chain?

Require two-factor authentication for every publisher and use trusted publishing from CI, where the registry accepts a short-lived token that the CI provider issues for one workflow. Publish with provenance so consumers can verify the build origin. Keep the lockfile committed, review dependency updates, and pin the build tooling. Limit install scripts in the repo and in consumer guidance, and scan dependencies for known vulnerabilities and malicious packages. Generate a software bill of materials for each release so a security team can answer which apps contain a vulnerable package. Restrict who can publish to the scope, and remove publish rights when someone leaves the team.

## 116: How do you prevent XSS through component props that accept rich content or URLs?

React escapes text children, so plain text is safe. The risk comes from props that accept HTML strings or URLs. Never pass untrusted HTML to `dangerouslySetInnerHTML`. If a component must accept rich text, sanitize it with a vetted library such as DOMPurify before rendering, and document the allowed tags. For URL props, such as `href` on a link component, reject `javascript:` and `data:` schemes unless the consumer opts in, because React passes the value through to the attribute. Test these cases with a fixture that includes malicious inputs.

## 117: How do you handle CSP for a library that injects styles at runtime?

A strict Content Security Policy can block inline `<style>` elements and `style` attributes in HTML strings. Setting styles through the CSSOM, such as `element.style.setProperty` or React's `style` prop, is not blocked, which is why runtime CSS-in-JS can still work under some policies. A library that inserts `<style>` tags needs a nonce that the server provides through the `nonce` attribute, or it must use adopted stylesheets with `CSSStyleSheet`. The better default is build-time CSS, which is a static file the policy allows with a single `link` tag. Test the library under the same CSP as the production app.

## 118: How do you decide between building a design system and adopting an existing one?

Start with the constraints: how many products, how distinct their brands are, how strict the accessibility and compliance rules are, and whether the company has engineers who can own a library for years. Adopting an open-source system such as Material, Chakra or a Radix-based kit gets you accessible components quickly, at the cost of a generic look and a dependency on another team's roadmap. Building gives control and a brand fit, at the cost of staff and time. A middle path is to adopt a headless primitive library and build the visual layer and tokens. Make the decision based on the maintenance cost over three years, not on the first release.

## 119: How do you design adoption incentives and handle teams that refuse to migrate?

Make the system the easiest way to build: a generator, a template or a migration codemod should be faster than copying old code. Show the benefits with data, such as fewer accessibility bugs or faster releases, and share wins from pilot teams. Give migration time on the roadmap, not as extra work. When a team refuses, first understand the reason, because it is often a missing component or a bug in the system. Escalate through the engineering leadership only after the reasons are fixed and the migration path is clear. Forcing adoption without these steps produces overrides and resentment that cost more than the migration.

## 120: Design the internals of a DataTable used across 30 screens with sorting, selection, virtualization and theming.

Split the table into a headless core and a styled view. The core is a hook that takes rows, columns, sort state, selection state and a row identity function, and returns derived rows and handlers. The view renders header cells, rows and cells with semantic tokens and `data-*` attributes for state. Sorting and selection should be controlled by default, so screens can persist state in the URL or the store. Virtualization uses a windowing library and a fixed row height, and the view must keep the total height correct so scrolling works. Columns are defined as objects with an ID, a header, an accessor and optional cell renderers, which keeps the API typed and testable. Put the table's contract in one place so 30 screens share one set of behaviors.

## 121: How do you make a virtualized list accessible?

A virtualized list renders only the visible rows, so the browser does not know the full count. Set `aria-rowcount` on a grid or table with the total number of rows and `aria-rowindex` on each rendered row, so assistive technology reports the true position. Keep focus stable when rows are unmounted, by moving focus to a persistent element or restoring it after the scroll, because removing a focused row drops focus to the body. Keyboard navigation must scroll the focused row into view before moving focus. Test with a screen reader on a list of more than a thousand items.

## 122: How do you design a date picker that is accessible and localizable?

Use the native `<input type="date">` when the design allows it, because the browser handles keyboard entry, mobile pickers and localization. For a custom calendar, follow the WAI-ARIA date picker dialog pattern: a grid with roving focus, arrow keys to move by day and week, Page Up and Page Down for months, and an announced month label. Format dates with `Intl.DateTimeFormat` and the locale from the app, and derive week start days and numerals from the locale too. Store values as ISO strings or `Temporal`-style plain dates, not as local-time `Date` objects, to avoid time zone shifts. Libraries such as React Aria handle most of this, and the design system should build on them.

## 123: How do you budget and enforce bundle size of a design system in CI?

Set a budget per entry point and per component, measured as gzipped size of the ESM output for a typical import. Run a build in CI that imports each public entry point into a minimal app, measures the size with a tool such as size-limit, and fails when a budget is exceeded. Record the size on each pull request so the reviewer sees the change. When a budget is exceeded, the fix is often a dependency choice, such as a large date library, or a missing `sideEffects` flag, rather than a smaller component. Budgets should be part of the design review, because a heavy component delays every product that imports it.

## 124: What causes a component library to hurt Core Web Vitals, and how do you prevent it?

Common causes include large JavaScript bundles that delay interactivity, which hurts Interaction to Next Paint, and components that render late or change size after load, which causes layout shift. Icons and images without dimensions cause shifts, and client-only components that render an empty placeholder on the server delay the content. Prevent these by setting explicit dimensions on media and skeletons that match the final size, shipping server-renderable markup where possible, keeping client components small, and lazy-loading heavy overlays. Measure with real user data from the Chrome User Experience Report or your own analytics, not only in lab tests.

## 125: How do you keep components hydration-safe when they read theme or media queries?

Hydration fails when the server output differs from the first client render. A component that reads `localStorage`, `window.matchMedia` or the current theme during render will produce different markup on the two sides. The fix is to render a stable default on the server and the first client render, then update in an effect after hydration, or to read the theme from a cookie that the server also knows. Let CSS handle the visual theme wherever possible, so the markup does not depend on the value at all. Test hydration in a server-rendered app and watch the console for hydration warnings in CI.

## 126: How do streaming SSR and Suspense affect a component library's styling and hydration?

Streaming sends HTML in chunks, and Suspense boundaries let a page show a fallback while slow content loads. A component library must keep its styles available before the first chunk that uses them, so build-time CSS in the document head is the safest choice, while styles injected during rendering can arrive too late and cause a flash. Components that suspend should render a fallback with the same dimensions to avoid layout shift. Hydration happens per boundary, so a component that depends on a browser-only value must sit inside a boundary that tolerates the difference. Test streaming with a slow network throttle to see the fallback states.

## 127: How do you choose between one monolithic package and per-component packages?

One package is simple to install, version and document, and its tree shaking works well when the build emits separate modules with a correct `sideEffects` flag. Per-component packages give consumers precise dependency control and make versioning per component possible, but they multiply the release work and make cross-component upgrades harder. Most teams start with one package and separate subpath entries, and split only when a component has a different owner, a different release cadence or a heavy dependency that should not install for everyone. Splitting is a one-way door for consumers, so decide carefully.

## 128: How do you design a Figma-to-code sync that will not silently drift?

Treat the sync as a generator with a diff, not a copy. A script reads Figma variables through the API, converts them to DTCG, and opens a pull request with the changes, so every value change goes through review. CI checks that every token in code exists in Figma and fails on orphaned or renamed values. Keep a mapping file that links each Figma variable to a token path, so renames are explicit. Run the sync on a schedule and on demand, and show a dashboard of drift between the two sources so issues are visible before they reach products.

## 129: How do you design a token rename and deprecation process across Figma, code and native platforms?

Renames are breaking for every platform, so give them the same treatment as an API change. Add the new token name as an alias of the old value, and mark the old name deprecated in the generated outputs. Emit a warning from the lint setup or the build when product code uses the deprecated name, and provide a codemod that renames the usage. Update Figma variables in the same release, and keep both names until every platform has shipped. Remove the old name only in a major token release, after the usage count reaches zero in the adoption scan.

## 130: How do you structure contributor ownership with a core team and embedded contributors, including CODEOWNERS and review SLAs?

Use a CODEOWNERS file to assign each package and sensitive path to an owner group: the core team owns tokens and primitives, and component owners own their components. Embedded contributors from product teams can open pull requests on any path, and the owner group reviews them. Set a review target, such as one business day for a first response, and track it on a dashboard. Escalate stalled reviews to the core team lead, and rotate the owner group so knowledge spreads. Document the criteria for becoming a maintainer, so contributors know how to grow into the role.

## 131: How do you handle an incident caused by a bad release of a design system package?

Treat it like a production incident. Declare the incident, name an owner, and post a status note in the channels consumers watch, with the affected versions and the workaround. Identify the first bad version from the changelog and the consumer error reports, then decide between rollback and a forward fix based on how fast a fix can ship. Post the mitigation in each affected app's release channel if you can reach them. After the incident, write a short review that covers what the tests missed and which check will catch the same class of problem next time, such as a new canary app or a snapshot test.

## 132: How do you roll back a bad release of a design system package?

A rollback in npm is usually a new patch that restores the old behavior, because versions are immutable and cannot be replaced. Move the `latest` dist-tag back to the last good version so new installs get it, and deprecate the bad version with a message that names the fix. Consumers with a lockfile keep the bad version until they update, so tell them the exact command. Unpublishing is restricted, has a time limit and breaks installs, so avoid it. Keep the last good version ready to republish as a patch if the fix is a revert.

## 133: How do you keep the design system documentation site fresh?

Generate as much of it as possible from source: the props tables, the story list and the token reference come from the build. Make documentation part of the definition of done, enforced by a check that each new component has a docs page and at least one story. Deploy the site from the main branch on every merge, so it cannot lag behind the code. Assign a documentation owner who reviews content quarterly and removes stale guidance. Track page views and search queries, because queries that return nothing show what teams are looking for.

## 134: How do you evaluate the effect of the design system on delivery speed and quality, without vanity metrics?

Choose outcome metrics that the system can plausibly affect: time to build a standard screen, the number of accessibility defects found after release, the share of UI covered by the system, and the rate of visual bugs reported by users. Compare teams that adopted early with those that did not, controlling for product complexity, and treat the result as directional. Avoid counting stories, components or pull requests, because they reward activity. Survey developers on friction every quarter, and treat low satisfaction as a signal to fix the system's worst gap, not as a communication problem.

## 135: How do you test keyboard interaction regressions across components?

Write interaction tests that drive the component with the keyboard only: Tab into it, arrow through the options, press Enter or Space, and check focus and the announced state after each step. Keep a shared table of keyboard expectations for each pattern, such as Escape closes a dialog and Home moves to the first item, and generate one test per row for every component that uses the pattern. Run the tests in a real browser, because jsdom does not implement focus and layout the same way. Add the table to the docs so engineers know the expected behavior too.

## 136: How do you handle localization of design system copy and pluralization?

Components should not hardcode English strings in their output. Accept labels as props with defaults supplied through a message catalog keyed by locale, and let the app provide its catalog through a provider. Use `Intl.PluralRules` and `Intl.NumberFormat` for plural forms and numbers, instead of string concatenation, because word order and plural rules differ by language. Keep the default strings in the catalog format the product uses, so translators use one tool. Test with a long language and a right-to-left language, because layouts break on text length and direction, not only on translation.

## 137: How do you design an icon and illustration pipeline for many brands?

Store the source SVGs in one repo, and have a build step normalize them, remove brand-specific colors and expose them as components that use `currentColor`. Brand-specific illustrations need a separate set, with an override mechanism that the build resolves per brand, so the same illustration name maps to a different file. Keep the icon size and stroke tokens shared. Optimize the SVG output with a tool such as SVGO, and check that the optimized files still render the same in a visual test. Version the icon package on its own, because icon changes are frequent and small.

## 138: How do you keep framework-specific code isolated in a multi-framework library?

Put the framework-independent core, such as tokens, state machines and accessibility logic, in a package that depends on no UI framework. Build framework adapters in separate packages, such as React, Vue and a Web Component wrapper, that import the core and render it with their own idioms. Keep the adapters thin, so a bug fix in the core reaches every framework. Test each adapter in its own test setup, and make the public contract in the core, not in any adapter, the source of truth. This prevents React-specific assumptions from leaking into the shared logic.

## 139: Scenario: A team reports that your Modal breaks their page after an upgrade. How do you debug it?

Ask for the exact versions before and after the upgrade, and reproduce the problem in a minimal app with the new version. Check the changelog and the release diff for changes to the modal's markup, styles, z-index, portal target or scroll lock, since a change in any of these commonly breaks a page's layout. Look for the team's custom CSS that targets an internal class or a removed element, and for a second copy of the library causing a duplicate portal. If the change was a bug, fix it with a patch release and add a test that covers the case. If the change was intended, decide with the team whether a migration note or a codemod is needed, and whether the release was major enough to call out.

## 140: Scenario: Dark mode shows wrong colors in an embedded third-party widget. How do you fix it?

The widget is probably rendered in an iframe or in a shadow root, which does not inherit the page's `data-theme` attribute or its CSS custom properties from outside the boundary. Confirm this in devtools by checking whether the widget's document has the custom properties at all. If it is an iframe, pass the theme in the URL or through `postMessage`, and set `color-scheme` inside it. If it is a shadow root, the theme must be set on a host element inside the shadow tree, or the properties must be passed in as inherited values. If the vendor cannot accept the theme, provide a fallback that matches the light palette so the widget at least stays readable.

## 141: Scenario: A token change causes a contrast failure in one brand. How do you prevent it in the pipeline?

The pipeline should check contrast for every semantic text and background pair in every brand and mode, not only in the default. Generate a matrix of combinations from the token source, compute the contrast ratio with the WCAG formula, and fail the build when a text pair falls below 4.5 to 1 for normal text or 3 to 1 for large text. Attach the failing pairs to the pull request with the suggested alternative token. Also add the same check to the visual regression suite, because a passing ratio can still look wrong on an image background. Run the check on the generated CSS, so the actual output is what gets verified.

## 142: Scenario: Product teams fork a component and diverge. How do you respond?

First find out why they forked. A fork usually means the component lacked a variant, had a bug the team could not wait on, or had an API that did not fit their layout. Talk to the team and capture the real need as an issue or an RFC, then add the missing capability to the system if it is general. Offer a migration path from the fork, and set a date for the fork to be retired. Do not respond by forbidding forks outright, because that pushes the team to hide the copy. Track forks in the adoption scan, so the core team sees them early.

## 143: Scenario: A major release breaks 12 consumers at once. Walk through the response.

Stop the damage first by moving `latest` back to the previous major, so new installs stop receiving the release, and post an incident note with the affected versions and the workaround. Contact the 12 consumers directly with the exact error and the fix, and offer pairing for the hardest one. Find out why the test matrix missed the failure, and add the failing pattern to the consumer tests and the canary set. Publish a patch or a migration guide with a codemod, and set a new target for the consumers to move. Write a short review that names the gap in the process, such as no canary coverage for that screen type, and track the action items to completion.

## 144: Scenario: Design asks for a new component within a week. How do you decide what to ship?

Separate the request into the need and the component. Ask what the product flow requires, and check whether an existing component can meet it with composition or a new variant, because that is usually faster and keeps the API small. If a new component is required, ship the smallest version that meets the accessibility requirements and the design, and document the rest as follow-up work. Use a headless primitive so the behavior is correct from the start. Be clear with design about what will be in the first release and what will wait, and get the reviewers agreed on the scope before the work starts.

## 145: How do you expose machine-readable metadata (custom elements manifest, component docs JSON) for tooling and AI assistants?

Generate a manifest from the source at build time, such as a Custom Elements Manifest for Web Components or a JSON file from TypeScript docgen for React components. The manifest lists each component, its props, types, defaults, slots, events and deprecation notes. Editors, linters, codemods and documentation sites read the same file, so they stay in sync. The same data can feed an assistant that generates product code, which reduces invented props. Version the manifest with the package and fail the build when a public prop has no description, because the description is what the tools show to the user.

## 146: Scenario: A React Native app and a web app share tokens but not components. What are the trade-offs?

Sharing tokens gives consistent color, spacing and type across platforms without forcing a shared component model, which fits the reality that native and web interactions differ. The token pipeline emits native constants and CSS from the same source, so a brand change reaches both. The cost is that each platform maintains its own components, behavior and accessibility work, so the same bug may be fixed twice. A shared component library through React Native Web is possible but adds coupling and performance trade-offs. Most teams share tokens and the design rules, and keep components platform-specific until the duplication becomes costly.

## 147: How do you design a permissions-aware or feature-flagged variant of a component without forking it?

Keep the component's public API the same and add the behavior through a prop or a context that the app provides, for example a `disabled` prop derived from a permission check, or a `variant` that the feature flag selects. Avoid putting permission logic inside the component, because the component cannot know the product's rules. For a feature that changes the layout, use slots so the app decides what renders. Remove the flag once the feature ships, and track the flag's presence in the adoption scan so forks do not hide behind flags.

## 148: How do you handle a design system's dependence on a third-party headless library that gets abandoned?

Limit how much of the public API exposes the third-party types, so a replacement does not break consumers. Wrap the primitive in your own components, and keep the wrapper's props stable, so the library underneath can change without a major release. Watch the upstream's maintenance signals, such as release frequency, open accessibility issues and the maintainers' responses. If the library stalls, the plan is to fork the minimal part you use or move to an alternative, using the test suite for keyboard and ARIA behavior to confirm parity. The keyboard and screen reader tests are the most valuable asset in this situation.

## 149: How do you provide a safe migration path from a legacy in-house library to a new one that runs side by side?

Install both libraries in the same app and migrate one component at a time, with the new library behind a feature flag or a per-route switch. Use a shared token layer so the two libraries look the same during the transition, which avoids a visible change on each page. Keep the legacy library's public surface frozen, so no new features are added to it. Track migrated and unmigrated usages in the adoption scan, and remove the legacy package only when its usage is zero. Set a deadline per product, and make the side-by-side period short, because two libraries doubles bundle size and confuses developers.

## 150: Scenario: Adoption is at 15 percent a year after launch. Diagnose and fix.

Start with data, not opinions. Check which teams use the system and which do not, what they build instead, and whether the missing components, the bundle size, the setup cost or the performance are the cause. Interview a few teams from each group, and look at the migration effort for an existing screen. Common causes are that the system lacks components the teams need, migration is expensive, the documentation is hard to find, or it was launched without a pilot. Fix the largest cause first, such as adding the missing components, providing a codemod, and running a pilot with a high-visibility team, then measure adoption again each quarter.
