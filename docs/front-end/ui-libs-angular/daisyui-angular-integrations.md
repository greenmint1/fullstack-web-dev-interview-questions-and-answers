# daisyUI (Angular Integrations) Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 interview questions and answers about daisyUI in Angular applications: 50 easy, 50 moderate and 50 advanced. The answers target daisyUI 5.8.3 on Tailwind CSS 4, with Angular 22 as the framework. daisyUI is a CSS component library, not an Angular component library, so most answers show how its classes are used in Angular templates and how the Angular side fits in.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is daisyUI, and how is it different from an Angular component library such as Angular Material?](#1-what-is-daisyui-and-how-is-it-different-from-an-angular-component-library-such-as-angular-material)
- [2: Is there an official daisyUI package for Angular?](#2-is-there-an-official-daisyui-package-for-angular)
- [3: What does a project need in order to use daisyUI with Angular?](#3-what-does-a-project-need-in-order-to-use-daisyui-with-angular)
- [4: How do you create a new Angular project that is ready for daisyUI?](#4-how-do-you-create-a-new-angular-project-that-is-ready-for-daisyui)
- [5: Which file tells the Angular CLI to run the Tailwind PostCSS plugin, and what goes in it?](#5-which-file-tells-the-angular-cli-to-run-the-tailwind-postcss-plugin-and-what-goes-in-it)
- [6: Where do the Tailwind and daisyUI imports go in an Angular project?](#6-where-do-the-tailwind-and-daisyui-imports-go-in-an-angular-project)
- [7: Why is there no tailwind.config.js in a daisyUI 5 setup?](#7-why-is-there-no-tailwindconfigjs-in-a-daisyui-5-setup)
- [8: How do you use a daisyUI button in an Angular template?](#8-how-do-you-use-a-daisyui-button-in-an-angular-template)
- [9: What is the naming pattern for daisyUI classes?](#9-what-is-the-naming-pattern-for-daisyui-classes)
- [10: How do you combine a color modifier and a size modifier on one element?](#10-how-do-you-combine-a-color-modifier-and-a-size-modifier-on-one-element)
- [11: Which color modifiers does daisyUI provide, and what do they map to?](#11-which-color-modifiers-does-daisyui-provide-and-what-do-they-map-to)
- [12: What is the difference between a daisyUI component class and a Tailwind utility class?](#12-what-is-the-difference-between-a-daisyui-component-class-and-a-tailwind-utility-class)
- [13: How do you build a basic card in an Angular component template?](#13-how-do-you-build-a-basic-card-in-an-angular-component-template)
- [14: What is a badge, and how do you show a success badge next to a heading?](#14-what-is-a-badge-and-how-do-you-show-a-success-badge-next-to-a-heading)
- [15: How do you style a text input with daisyUI?](#15-how-do-you-style-a-text-input-with-daisyui)
- [16: What does the fieldset class do in a daisyUI form?](#16-what-does-the-fieldset-class-do-in-a-daisyui-form)
- [17: How do you add a checkbox or toggle bound to an Angular form control?](#17-how-do-you-add-a-checkbox-or-toggle-bound-to-an-angular-form-control)
- [18: How do you show a loading spinner while an Angular request runs?](#18-how-do-you-show-a-loading-spinner-while-an-angular-request-runs)
- [19: What is a join group, and how do you group buttons with it?](#19-what-is-a-join-group-and-how-do-you-group-buttons-with-it)
- [20: What does the data-theme attribute do in an Angular app?](#20-what-does-the-data-theme-attribute-do-in-an-angular-app)
- [21: Which themes are enabled by default in daisyUI 5?](#21-which-themes-are-enabled-by-default-in-daisyui-5)
- [22: How do you enable a few extra daisyUI themes in styles.css?](#22-how-do-you-enable-a-few-extra-daisyui-themes-in-stylescss)
- [23: How do you add a tooltip with daisyUI and Angular?](#23-how-do-you-add-a-tooltip-with-daisyui-and-angular)
- [24: How do you build a navbar in an Angular header component?](#24-how-do-you-build-a-navbar-in-an-angular-header-component)
- [25: How do you show a status message with an alert?](#25-how-do-you-show-a-status-message-with-an-alert)
- [26: How do you show a user avatar with a placeholder when there is no image?](#26-how-do-you-show-a-user-avatar-with-a-placeholder-when-there-is-no-image)
- [27: How do you make a layout respond to screen width in an Angular template?](#27-how-do-you-make-a-layout-respond-to-screen-width-in-an-angular-template)
- [28: How do you bind a daisyUI select to an Angular form control?](#28-how-do-you-bind-a-daisyui-select-to-an-angular-form-control)
- [29: How do you make a textarea that shows an error style when the Angular control is invalid?](#29-how-do-you-make-a-textarea-that-shows-an-error-style-when-the-angular-control-is-invalid)
- [30: How do you show a multi-step wizard with the steps component?](#30-how-do-you-show-a-multi-step-wizard-with-the-steps-component)
- [31: How do you bind a daisyUI progress bar to a value from an Angular signal?](#31-how-do-you-bind-a-daisyui-progress-bar-to-a-value-from-an-angular-signal)
- [32: How do you show key numbers with the stat component?](#32-how-do-you-show-key-numbers-with-the-stat-component)
- [33: How do you show a placeholder while a list is loading?](#33-how-do-you-show-a-placeholder-while-a-list-is-loading)
- [34: How do you build a sidebar menu for an Angular app?](#34-how-do-you-build-a-sidebar-menu-for-an-angular-app)
- [35: How do you show a breadcrumb trail that uses Angular routing?](#35-how-do-you-show-a-breadcrumb-trail-that-uses-angular-routing)
- [36: How do you build a collapsible FAQ item without JavaScript?](#36-how-do-you-build-a-collapsible-faq-item-without-javascript)
- [37: How do you show a keyboard shortcut in an Angular help panel?](#37-how-do-you-show-a-keyboard-shortcut-in-an-angular-help-panel)
- [38: How do you separate two sections of an Angular page with a divider?](#38-how-do-you-separate-two-sections-of-an-angular-page-with-a-divider)
- [39: How do you build a simple hero section for a landing page?](#39-how-do-you-build-a-simple-hero-section-for-a-landing-page)
- [40: What changed about footer layout between daisyUI 4 and daisyUI 5?](#40-what-changed-about-footer-layout-between-daisyui-4-and-daisyui-5)
- [41: How do you bind a daisyUI range slider to a signal in Angular?](#41-how-do-you-bind-a-daisyui-range-slider-to-a-signal-in-angular)
- [42: How do you swap between two icons when a checkbox changes?](#42-how-do-you-swap-between-two-icons-when-a-checkbox-changes)
- [43: How do you show a toast notification in the corner of the screen?](#43-how-do-you-show-a-toast-notification-in-the-corner-of-the-screen)
- [44: How do you build a mobile bottom navigation bar with daisyUI?](#44-how-do-you-build-a-mobile-bottom-navigation-bar-with-daisyui)
- [45: How do you make a striped table for a list of rows in an Angular template?](#45-how-do-you-make-a-striped-table-for-a-list-of-rows-in-an-angular-template)
- [46: How do you show a small online or offline status dot next to a name?](#46-how-do-you-show-a-small-online-or-offline-status-dot-next-to-a-name)
- [47: How do you make a card with a frosted glass look?](#47-how-do-you-make-a-card-with-a-frosted-glass-look)
- [48: How do you make an icon-only button in an Angular app that still has an accessible name?](#48-how-do-you-make-an-icon-only-button-in-an-angular-app-that-still-has-an-accessible-name)
- [49: How do you check which daisyUI version is installed in an Angular project?](#49-how-do-you-check-which-daisyui-version-is-installed-in-an-angular-project)
- [50: What does the btn-outline modifier do, and how does it differ from btn-ghost?](#50-what-does-the-btn-outline-modifier-do-and-how-does-it-differ-from-btn-ghost)

### Moderate Questions (51-100)

- [51: What are the main ways to use daisyUI in an Angular app?](#51-what-are-the-main-ways-to-use-daisyui-in-an-angular-app)
- [52: How do you build a typed Angular button wrapper that maps inputs to daisyUI classes?](#52-how-do-you-build-a-typed-angular-button-wrapper-that-maps-inputs-to-daisyui-classes)
- [53: Why keep daisyUI class names as complete strings in a map instead of building them from a prefix?](#53-why-keep-daisyui-class-names-as-complete-strings-in-a-map-instead-of-building-them-from-a-prefix)
- [54: How do you set classes on the host element of an Angular wrapper component?](#54-how-do-you-set-classes-on-the-host-element-of-an-angular-wrapper-component)
- [55: How do you build a reusable daisyUI card with content projection?](#55-how-do-you-build-a-reusable-daisyui-card-with-content-projection)
- [56: How do you open a modal with the native dialog element and daisyUI's modal classes?](#56-how-do-you-open-a-modal-with-the-native-dialog-element-and-daisyuis-modal-classes)
- [57: How do you close a native dialog when the user clicks the backdrop?](#57-how-do-you-close-a-native-dialog-when-the-user-clicks-the-backdrop)
- [58: What happens when the user presses Escape in a dialog opened with showModal()?](#58-what-happens-when-the-user-presses-escape-in-a-dialog-opened-with-showmodal)
- [59: How do you return a value from a daisyUI modal to the Angular code that opened it?](#59-how-do-you-return-a-value-from-a-daisyui-modal-to-the-angular-code-that-opened-it)
- [60: When should you use a daisyUI modal instead of the Angular CDK Dialog?](#60-when-should-you-use-a-daisyui-modal-instead-of-the-angular-cdk-dialog)
- [61: How do you style a CDK Dialog with daisyUI classes?](#61-how-do-you-style-a-cdk-dialog-with-daisyui-classes)
- [62: How do you build a drawer (side navigation) with daisyUI in an Angular layout?](#62-how-do-you-build-a-drawer-side-navigation-with-daisyui-in-an-angular-layout)
- [63: How do you control a daisyUI drawer from an Angular signal?](#63-how-do-you-control-a-daisyui-drawer-from-an-angular-signal)
- [64: How do you close a drawer automatically after the user navigates to a new page?](#64-how-do-you-close-a-drawer-automatically-after-the-user-navigates-to-a-new-page)
- [65: How do you build a dropdown with daisyUI in an Angular component?](#65-how-do-you-build-a-dropdown-with-daisyui-in-an-angular-component)
- [66: What are the accessibility limits of a daisyUI dropdown?](#66-what-are-the-accessibility-limits-of-a-daisyui-dropdown)
- [67: How do you combine Angular Aria menu behavior with daisyUI classes?](#67-how-do-you-combine-angular-aria-menu-behavior-with-daisyui-classes)
- [68: How do you build tabs with daisyUI and bind the active tab to a signal?](#68-how-do-you-build-tabs-with-daisyui-and-bind-the-active-tab-to-a-signal)
- [69: How do you choose a daisyUI tab variant for a settings page?](#69-how-do-you-choose-a-daisyui-tab-variant-for-a-settings-page)
- [70: How do you combine daisyUI tab styling with Angular Aria tabs?](#70-how-do-you-combine-daisyui-tab-styling-with-angular-aria-tabs)
- [71: How do you style validation errors on a native input with the daisyUI validator classes?](#71-how-do-you-style-validation-errors-on-a-native-input-with-the-daisyui-validator-classes)
- [72: Why do daisyUI validator styles not appear for some Angular reactive form errors?](#72-why-do-daisyui-validator-styles-not-appear-for-some-angular-reactive-form-errors)
- [73: How do you connect a daisyUI error hint to its input for screen readers?](#73-how-do-you-connect-a-daisyui-error-hint-to-its-input-for-screen-readers)
- [74: How do you build a theme service in Angular that stores the user's choice?](#74-how-do-you-build-a-theme-service-in-angular-that-stores-the-users-choice)
- [75: What does the theme-controller class do, and when do you use it instead of a service?](#75-what-does-the-theme-controller-class-do-and-when-do-you-use-it-instead-of-a-service)
- [76: Why does a class like btn-${color} built from a variable sometimes have no style in an Angular app?](#76-why-does-a-class-like-btn-color-built-from-a-variable-sometimes-have-no-style-in-an-angular-app)
- [77: How does Tailwind find the daisyUI class names used in Angular templates?](#77-how-does-tailwind-find-the-daisyui-class-names-used-in-angular-templates)
- [78: What is the difference between [class], [class.name] and [ngClass] for daisyUI modifiers?](#78-what-is-the-difference-between-class-classname-and-ngclass-for-daisyui-modifiers)
- [79: How do you use an icon library inside a daisyUI button?](#79-how-do-you-use-an-icon-library-inside-a-daisyui-button)
- [80: How do you position a daisyUI dropdown panel with the Angular CDK overlay?](#80-how-do-you-position-a-daisyui-dropdown-panel-with-the-angular-cdk-overlay)
- [81: How do you set the z-index and backdrop of a CDK Dialog that uses daisyUI styles?](#81-how-do-you-set-the-z-index-and-backdrop-of-a-cdk-dialog-that-uses-daisyui-styles)
- [82: How do you apply daisyUI tab styles to the Angular Aria tab directives?](#82-how-do-you-apply-daisyui-tab-styles-to-the-angular-aria-tab-directives)
- [83: How do you use Angular Aria listbox or combobox with daisyUI form controls?](#83-how-do-you-use-angular-aria-listbox-or-combobox-with-daisyui-form-controls)
- [84: Why is showModal() better than setting the open attribute on a dialog?](#84-why-is-showmodal-better-than-setting-the-open-attribute-on-a-dialog)
- [85: How do you return focus to the button that opened a daisyUI modal?](#85-how-do-you-return-focus-to-the-button-that-opened-a-daisyui-modal)
- [86: How do you announce a daisyUI toast to screen readers in Angular?](#86-how-do-you-announce-a-daisyui-toast-to-screen-readers-in-angular)
- [87: How do you test that a daisyUI class is applied in an Angular component test?](#87-how-do-you-test-that-a-daisyui-class-is-applied-in-an-angular-component-test)
- [88: How do you test theme switching with Playwright in an Angular app?](#88-how-do-you-test-theme-switching-with-playwright-in-an-angular-app)
- [89: Why does a daisyUI style not apply inside an Angular component with emulated encapsulation?](#89-why-does-a-daisyui-style-not-apply-inside-an-angular-component-with-emulated-encapsulation)
- [90: How do you use @apply with daisyUI tokens inside Angular component styles?](#90-how-do-you-use-apply-with-daisyui-tokens-inside-angular-component-styles)
- [91: How do you reduce the size of the daisyUI CSS that ships in an Angular build?](#91-how-do-you-reduce-the-size-of-the-daisyui-css-that-ships-in-an-angular-build)
- [92: What does the include option do, and what could break if you use it?](#92-what-does-the-include-option-do-and-what-could-break-if-you-use-it)
- [93: How does the prefix option help when daisyUI shares a page with another CSS library?](#93-how-does-the-prefix-option-help-when-daisyui-shares-a-page-with-another-css-library)
- [94: How do you combine daisyUI with Angular Material on one page?](#94-how-do-you-combine-daisyui-with-angular-material-on-one-page)
- [95: What is Tailwind's preflight, and why does it matter in an Angular app?](#95-what-is-tailwinds-preflight-and-why-does-it-matter-in-an-angular-app)
- [96: How do you make a daisyUI toggle work as an Angular form control?](#96-how-do-you-make-a-daisyui-toggle-work-as-an-angular-form-control)
- [97: How do you build a daisyUI input wrapper with model() for two-way binding?](#97-how-do-you-build-a-daisyui-input-wrapper-with-model-for-two-way-binding)
- [98: How do you pass daisyUI variant inputs through a wrapper without losing type safety?](#98-how-do-you-pass-daisyui-variant-inputs-through-a-wrapper-without-losing-type-safety)
- [99: When should you add a wrapper component around daisyUI classes instead of writing the classes in each template?](#99-when-should-you-add-a-wrapper-component-around-daisyui-classes-instead-of-writing-the-classes-in-each-template)
- [100: What are the trade-offs of using daisyUI with Angular compared with a component library such as Angular Material?](#100-what-are-the-trade-offs-of-using-daisyui-with-angular-compared-with-a-component-library-such-as-angular-material)

### Advanced Questions (101-150)

- [101: How is daisyUI built, and what does its CSS look like after the Tailwind build?](#101-how-is-daisyui-built-and-what-does-its-css-look-like-after-the-tailwind-build)
- [102: How do cascade layers affect the way daisyUI styles override each other in an Angular app?](#102-how-do-cascade-layers-affect-the-way-daisyui-styles-override-each-other-in-an-angular-app)
- [103: What are the trade-offs of daisyUI theming with CSS variables compared with Sass variables?](#103-what-are-the-trade-offs-of-daisyui-theming-with-css-variables-compared-with-sass-variables)
- [104: Why can daisyUI colors look different in an Angular build than on the daisyUI site?](#104-why-can-daisyui-colors-look-different-in-an-angular-build-than-on-the-daisyui-site)
- [105: How do you measure the real cost of daisyUI in an Angular production build?](#105-how-do-you-measure-the-real-cost-of-daisyui-in-an-angular-production-build)
- [106: How do you avoid a flash of the wrong theme when an Angular app is server-side rendered?](#106-how-do-you-avoid-a-flash-of-the-wrong-theme-when-an-angular-app-is-server-side-rendered)
- [107: How do you avoid a hydration mismatch when a daisyUI theme is set only in the browser?](#107-how-do-you-avoid-a-hydration-mismatch-when-a-daisyui-theme-is-set-only-in-the-browser)
- [108: How does a daisyUI theme service stay correct in a zoneless Angular app?](#108-how-does-a-daisyui-theme-service-stay-correct-in-a-zoneless-angular-app)
- [109: How do you check that a daisyUI theme meets contrast requirements?](#109-how-do-you-check-that-a-daisyui-theme-meets-contrast-requirements)
- [110: How do daisyUI modal animations respect the user's motion settings?](#110-how-do-daisyui-modal-animations-respect-the-users-motion-settings)
- [111: What is a popover attribute, and how does daisyUI's modal CSS handle it?](#111-what-is-a-popover-attribute-and-how-does-daisyuis-modal-css-handle-it)
- [112: How do you handle keyboard and screen reader behavior for a CSS-only drawer?](#112-how-do-you-handle-keyboard-and-screen-reader-behavior-for-a-css-only-drawer)
- [113: What accessibility work does a daisyUI tab set still need?](#113-what-accessibility-work-does-a-daisyui-tab-set-still-need)
- [114: How do you prevent a user-controlled theme name from breaking the page?](#114-how-do-you-prevent-a-user-controlled-theme-name-from-breaking-the-page)
- [115: Does daisyUI or Angular need inline styles, and how does that affect a strict Content Security Policy?](#115-does-daisyui-or-angular-need-inline-styles-and-how-does-that-affect-a-strict-content-security-policy)
- [116: What happens when an Angular component uses ViewEncapsulation.ShadowDom with daisyUI classes?](#116-what-happens-when-an-angular-component-uses-viewencapsulationshadowdom-with-daisyui-classes)
- [117: How do you upgrade an Angular app from daisyUI 4 to daisyUI 5?](#117-how-do-you-upgrade-an-angular-app-from-daisyui-4-to-daisyui-5)
- [118: How do you find daisyUI 4 class names that were removed in templates?](#118-how-do-you-find-daisyui-4-class-names-that-were-removed-in-templates)
- [119: How do you migrate a form that used daisyUI 4 form-control markup to daisyUI 5?](#119-how-do-you-migrate-a-form-that-used-daisyui-4-form-control-markup-to-daisyui-5)
- [120: How do you migrate the menu active and disabled item classes to daisyUI 5?](#120-how-do-you-migrate-the-menu-active-and-disabled-item-classes-to-daisyui-5)
- [121: What should you check when migrating a daisyUI theme file that uses the v4 config?](#121-what-should-you-check-when-migrating-a-daisyui-theme-file-that-uses-the-v4-config)
- [122: How do you migrate an Angular app from Tailwind 3 to Tailwind 4 while keeping daisyUI?](#122-how-do-you-migrate-an-angular-app-from-tailwind-3-to-tailwind-4-while-keeping-daisyui)
- [123: How do you publish an Angular library whose components use daisyUI classes?](#123-how-do-you-publish-an-angular-library-whose-components-use-daisyui-classes)
- [124: How do you support many brand themes in one Angular app?](#124-how-do-you-support-many-brand-themes-in-one-angular-app)
- [125: What is the risk of a daisyUI theme that sets only some of its color variables?](#125-what-is-the-risk-of-a-daisyui-theme-that-sets-only-some-of-its-color-variables)
- [126: How do you decide which daisyUI components to include in an Angular design system?](#126-how-do-you-decide-which-daisyui-components-to-include-in-an-angular-design-system)
- [127: How does Tailwind's scanning affect build time in a large Angular monorepo?](#127-how-does-tailwinds-scanning-affect-build-time-in-a-large-angular-monorepo)
- [128: How do you animate a daisyUI modal's open state on a native dialog in Angular?](#128-how-do-you-animate-a-daisyui-modals-open-state-on-a-native-dialog-in-angular)
- [129: What does @starting-style do for daisyUI components, and what browsers support it?](#129-what-does-starting-style-do-for-daisyui-components-and-what-browsers-support-it)
- [130: How do you use the prefers-color-scheme setting with daisyUI themes in an Angular app?](#130-how-do-you-use-the-prefers-color-scheme-setting-with-daisyui-themes-in-an-angular-app)
- [131: How do you set color-scheme for a custom daisyUI theme, and why does it matter?](#131-how-do-you-set-color-scheme-for-a-custom-daisyui-theme-and-why-does-it-matter)
- [132: How do you make sure a daisyUI theme works with oklch() and color-mix() colors in old browsers?](#132-how-do-you-make-sure-a-daisyui-theme-works-with-oklch-and-color-mix-colors-in-old-browsers)
- [133: How do you write end-to-end tests that cover every daisyUI theme in an Angular app?](#133-how-do-you-write-end-to-end-tests-that-cover-every-daisyui-theme-in-an-angular-app)
- [134: How do you run accessibility checks for daisyUI components in an Angular app?](#134-how-do-you-run-accessibility-checks-for-daisyui-components-in-an-angular-app)
- [135: How do you structure daisyUI theme files in an Angular project?](#135-how-do-you-structure-daisyui-theme-files-in-an-angular-project)
- [136: How do you keep TypeScript and daisyUI class names in sync?](#136-how-do-you-keep-typescript-and-daisyui-class-names-in-sync)
- [137: What is the cost of using a large number of daisyUI classes on one element?](#137-what-is-the-cost-of-using-a-large-number-of-daisyui-classes-on-one-element)
- [138: How do you migrate an Angular app from Bootstrap to daisyUI without a full rewrite?](#138-how-do-you-migrate-an-angular-app-from-bootstrap-to-daisyui-without-a-full-rewrite)
- [139: How do you decide between daisyUI component classes and Tailwind utilities alone?](#139-how-do-you-decide-between-daisyui-component-classes-and-tailwind-utilities-alone)
- [140: How would you add a high-contrast theme to an Angular app that already has three daisyUI themes?](#140-how-would-you-add-a-high-contrast-theme-to-an-angular-app-that-already-has-three-daisyui-themes)
- [141: How do you make a form with Angular signal-based state work with daisyUI validator styles?](#141-how-do-you-make-a-form-with-angular-signal-based-state-work-with-daisyui-validator-styles)
- [142: How do you pass a theme from an Angular server render into the client without a flash?](#142-how-do-you-pass-a-theme-from-an-angular-server-render-into-the-client-without-a-flash)
- [143: How do you debug a page where daisyUI styles appear only after a delay?](#143-how-do-you-debug-a-page-where-daisyui-styles-appear-only-after-a-delay)
- [144: Why does a daisyUI modal stay open after a route change in an Angular app?](#144-why-does-a-daisyui-modal-stay-open-after-a-route-change-in-an-angular-app)
- [145: Why does a daisyUI drawer stay open on mobile after the user clicks a link?](#145-why-does-a-daisyui-drawer-stay-open-on-mobile-after-the-user-clicks-a-link)
- [146: Why does the daisyUI validator hint show before the user types anything?](#146-why-does-the-daisyui-validator-hint-show-before-the-user-types-anything)
- [147: Why does a daisyUI dock hide the last items of a page on mobile?](#147-why-does-a-daisyui-dock-hide-the-last-items-of-a-page-on-mobile)
- [148: How do you keep a daisyUI version up to date without breaking an Angular app?](#148-how-do-you-keep-a-daisyui-version-up-to-date-without-breaking-an-angular-app)
- [149: How do you divide responsibility between daisyUI and Angular Aria in a custom combobox?](#149-how-do-you-divide-responsibility-between-daisyui-and-angular-aria-in-a-custom-combobox)
- [150: How would you design the daisyUI layer of a large Angular design system?](#150-how-would-you-design-the-daisyui-layer-of-a-large-angular-design-system)

---

# Easy Questions (1-50)

## 1: What is daisyUI, and how is it different from an Angular component library such as Angular Material?

daisyUI is a Tailwind CSS plugin that adds component classes such as `btn`, `card` and `modal` to your CSS. You put these classes on plain HTML elements in your Angular templates. Angular Material is a set of Angular components with TypeScript logic, inputs, outputs and their own templates. With daisyUI you get the styling only. Behavior such as focus handling, keyboard support or state management is your job, or comes from a native element or a separate Angular library.

## 2: Is there an official daisyUI package for Angular?

No. daisyUI is published as the `daisyui` npm package, and its install page describes Angular as a Tailwind setup. There is no `@daisyui/angular` package on npm. In a project you only need `daisyui` plus Tailwind, and you use the class names directly in templates.

## 3: What does a project need in order to use daisyUI with Angular?

You need Tailwind CSS 4, the PostCSS plugin for Tailwind, and the daisyUI package. The Angular CLI runs PostCSS for global styles, so the Tailwind PostCSS plugin must be configured. Then the global stylesheet imports Tailwind and enables the daisyUI plugin.

## 4: How do you create a new Angular project that is ready for daisyUI?

Create the project with the plain CSS option, so the CLI does not add Sass or other preprocessors. Then install the packages.

```bash
ng new my-project --style css
cd my-project
npm install daisyui@latest tailwindcss@latest @tailwindcss/postcss@latest postcss@latest --force
```

## 5: Which file tells the Angular CLI to run the Tailwind PostCSS plugin, and what goes in it?

The file is `.postcssrc.json` at the project root. The Angular build reads it and runs the listed plugins on your styles. The minimal content is shown below.

```json
{
  "plugins": {
    "@tailwindcss/postcss": {}
  }
}
```

## 6: Where do the Tailwind and daisyUI imports go in an Angular project?

They go in the global stylesheet, `src/styles.css`, which the CLI includes in the app build. Tailwind 4 is CSS first, so both lines live in that file.

```css
@import "tailwindcss";
@plugin "daisyui";
```

## 7: Why is there no tailwind.config.js in a daisyUI 5 setup?

Tailwind CSS 4 moved configuration into CSS. The `@plugin` at-rule loads daisyUI, and options are written inside a block after it. daisyUI 4 used `plugins: [require("daisyui")]` in `tailwind.config.js`. The v5 upgrade guide says to remove that block and move the plugin into the CSS file.

## 8: How do you use a daisyUI button in an Angular template?

Put the component class on a native `button` element. Angular does not need to know about daisyUI, so there is no import and no component to add.

```html
<button class="btn btn-primary">Save</button>
```

## 9: What is the naming pattern for daisyUI classes?

A component has a base class, such as `btn`, `card` or `badge`. Modifiers add a suffix with a hyphen, such as `btn-primary` for a color or `btn-lg` for a size. Parts of a component use their own class names, such as `card-body` and `card-title`. Modifiers are always added next to the base class, never on their own.

## 10: How do you combine a color modifier and a size modifier on one element?

You add both classes to the same element. The modifiers do not conflict, because one changes the color and the other changes the size.

```html
<button class="btn btn-secondary btn-sm">Filter</button>
<button class="btn btn-accent btn-lg">Start trial</button>
```

## 11: Which color modifiers does daisyUI provide, and what do they map to?

The common color modifiers are `primary`, `secondary`, `accent`, `neutral`, `info`, `success`, `warning`, `error` and `ghost` for buttons. Each color reads a CSS custom property from the active theme, such as `--color-primary` or `--color-error`. Because the colors are variables, the same class gives a different color in a different theme.

## 12: What is the difference between a daisyUI component class and a Tailwind utility class?

A component class such as `card` or `btn` bundles several styles for one UI piece. A utility class such as `w-full`, `mt-4` or `flex` sets a single CSS property. You commonly combine them, for example `btn btn-primary w-full`. Utilities come from Tailwind, and component classes come from the daisyUI plugin.

## 13: How do you build a basic card in an Angular component template?

Use `card`, with `card-body` for the padded content area, `card-title` for the heading and `card-actions` for buttons. The structure is plain HTML.

```html
<div class="card bg-base-100 shadow-sm w-80">
  <div class="card-body">
    <h2 class="card-title">New features</h2>
    <p>Signals are now stable.</p>
    <div class="card-actions justify-end">
      <button class="btn btn-primary">Read more</button>
    </div>
  </div>
</div>
```

## 14: What is a badge, and how do you show a success badge next to a heading?

A badge is a small label. Use `badge` with a color modifier such as `badge-success`. Put it inside the heading element so it stays on the same line.

```html
<h3>Order status <span class="badge badge-success">Paid</span></h3>
```

## 15: How do you style a text input with daisyUI?

Add the `input` class to an `input` element. In daisyUI 5 the border is part of the default style, so `input-bordered` is no longer needed. A validation color is added with `input-error` or `input-success`.

```html
<input class="input input-primary" type="text" placeholder="Name" />
```

## 16: What does the fieldset class do in a daisyUI form?

`fieldset` groups a set of form controls. Its title is set with `fieldset-legend`. In daisyUI 5 the old `form-control` and `label-text` classes were removed and `fieldset` replaces them. The usual Angular pattern wraps an input inside a `fieldset` and a `label`.

```html
<fieldset class="fieldset">
  <legend class="fieldset-legend">Email</legend>
  <input class="input" type="email" formControlName="email" />
</fieldset>
```

## 17: How do you add a checkbox or toggle bound to an Angular form control?

Add the daisyUI class to the native checkbox input. Angular's form directives still control the value, so the class only changes the appearance.

```html
<input type="checkbox" class="toggle toggle-primary" formControlName="notify" />
<input type="checkbox" class="checkbox" [formControl]="acceptTerms" />
```

## 18: How do you show a loading spinner while an Angular request runs?

Use the `loading` class with a size or style modifier such as `loading-spinner`. Render it with `@if`, so the spinner appears only while the request is in flight.

```html
@if (isLoading()) {
<span class="loading loading-spinner loading-md" aria-hidden="true"></span>
}
```

## 19: What is a join group, and how do you group buttons with it?

`join` places the child elements next to each other and joins their borders and corners. Each child gets the `join-item` class. The v4 `btn-group` class was removed in v5, so `join` is the replacement.

```html
<div class="join">
  <button class="btn join-item">Day</button>
  <button class="btn join-item">Week</button>
  <button class="btn join-item">Month</button>
</div>
```

## 20: What does the data-theme attribute do in an Angular app?

It sets the active daisyUI theme for the element it is on and its children. Themes are CSS variable sets. Putting `data-theme` on the `html` element changes the whole page. Putting it on a smaller element changes only that part of the page.

```html
<html lang="en" data-theme="light"></html>
```

## 21: Which themes are enabled by default in daisyUI 5?

The daisyUI themes page says `light` and `dark` are enabled by default. You can add more themes with the `themes` option inside the `@plugin "daisyui"` block. Setting `themes: all;` enables all of the built-in themes, which makes the CSS larger.

## 22: How do you enable a few extra daisyUI themes in styles.css?

Pass a comma-separated list to the `themes` option. The option is written in a block after the plugin name. The `--default` flag marks the theme for the default setup, and `--prefersdark` marks the theme used when the system is in dark mode.

```css
@import "tailwindcss";
@plugin "daisyui" {
  themes:
    light --default,
    dark --prefersdark,
    cupcake,
    dracula;
}
```

## 23: How do you add a tooltip with daisyUI and Angular?

Use the `tooltip` class with a `data-tip` attribute that holds the text. daisyUI renders the tooltip with CSS, so no Angular code is needed for a static tip. For a tip that changes, bind the attribute.

```html
<button class="btn tooltip" data-tip="Saves the form">Save</button>
<button class="btn tooltip" [attr.data-tip]="tipText()">Info</button>
```

## 24: How do you build a navbar in an Angular header component?

Use `navbar` as the container and `navbar-start`, `navbar-center` and `navbar-end` as its sections. Put links and buttons inside those sections. The header can then be a standalone Angular component that uses `routerLink` for navigation.

```html
<div class="navbar bg-base-100 shadow-sm">
  <div class="navbar-start"><a class="btn btn-ghost text-xl">Shop</a></div>
  <div class="navbar-end"><button class="btn btn-primary">Sign in</button></div>
</div>
```

## 25: How do you show a status message with an alert?

Use the `alert` class with a status modifier such as `alert-success` or `alert-error`. Add `role="alert"` so screen readers announce the message when it appears. Render the alert with `@if` so it is removed when the message is cleared.

```html
@if (message()) {
<div role="alert" class="alert alert-success">
  <span>{{ message() }}</span>
</div>
}
```

## 26: How do you show a user avatar with a placeholder when there is no image?

Use the `avatar` class on a wrapper, and add `avatar-placeholder` to a wrapper that holds initials. In daisyUI 5 the old `placeholder` class was renamed. Use `avatar-online` or `avatar-offline` for the status dot.

```html
<div class="avatar avatar-placeholder avatar-online">
  <div class="bg-neutral text-neutral-content w-12 rounded-full">
    <span>{{ initials() }}</span>
  </div>
</div>
```

## 27: How do you make a layout respond to screen width in an Angular template?

daisyUI does not add breakpoint classes of its own for layout. You use Tailwind's responsive prefixes, such as `md:` and `lg:`, on utility classes or on component modifiers. For example, a footer can stack on small screens and lay out horizontally from a breakpoint.

```html
<footer class="footer md:footer-horizontal">
  <nav><a class="link">About</a></nav>
</footer>
```

## 28: How do you bind a daisyUI select to an Angular form control?

Put the `select` class on a native `select` element and bind it with `formControlName` or `[formControl]`. Angular handles the value, and the class only sets the look. Use `select-error` when the control is invalid.

```html
<select class="select select-primary" formControlName="country">
  @for (c of countries; track c.code) {
  <option [value]="c.code">{{ c.name }}</option>
  }
</select>
```

## 29: How do you make a textarea that shows an error style when the Angular control is invalid?

Add the `textarea` class and bind `textarea-error` to the invalid state. Use `[class.textarea-error]` with a signal or with the form control state.

```html
<textarea
  class="textarea"
  [class.textarea-error]="notes.invalid && notes.touched"
  [formControl]="notes"
></textarea>
```

## 30: How do you show a multi-step wizard with the steps component?

Use `steps` on a container and a `step` element for each stage. Add `step-primary` to the stages that are done, and bind the class to the current step held in a signal.

```html
<ul class="steps">
  @for (label of labels; track label; let i = $index) {
  <li class="step" [class.step-primary]="i <= currentStep()">{{ label }}</li>
  }
</ul>
```

## 31: How do you bind a daisyUI progress bar to a value from an Angular signal?

Use the `progress` class with a `progress-primary` modifier. Set the native `value` and `max` attributes from the signal. Because the component uses a native `progress` element, screen readers get the value without extra ARIA.

```html
<progress
  class="progress progress-primary w-full"
  [value]="percent()"
  max="100"
></progress>
```

## 32: How do you show key numbers with the stat component?

Put a `stat` block inside a `stats` container. Use `stat-title`, `stat-value` and `stat-desc` for the parts. Bind the value from a signal, so it updates in the view.

```html
<div class="stats shadow">
  <div class="stat">
    <div class="stat-title">Open orders</div>
    <div class="stat-value">{{ openOrders() }}</div>
    <div class="stat-desc">Updated just now</div>
  </div>
</div>
```

## 33: How do you show a placeholder while a list is loading?

Use the `skeleton` class on empty elements that have the size of the final content. Render the skeleton with `@if` while the data is loading, and switch to the real content when the signal has a value. This keeps the layout from jumping.

```html
@if (items() === undefined) {
<div class="skeleton h-4 w-64"></div>
<div class="skeleton h-4 w-48 mt-2"></div>
} @else { @for (item of items(); track item.id) {
<p>{{ item.name }}</p>
} }
```

## 34: How do you build a sidebar menu for an Angular app?

Use `menu` on a `ul` and wrap each link in an `li`. Use `menu-active` on the link for the current route, and `menu-disabled` for items that cannot be clicked. The `menu` class in daisyUI 5 replaced the old `active` and `disabled` item classes.

```html
<ul class="menu bg-base-200 w-56 rounded-box">
  <li><a routerLink="/" routerLinkActive="menu-active">Home</a></li>
  <li><a routerLink="/orders" routerLinkActive="menu-active">Orders</a></li>
  <li><span class="menu-disabled">Reports</span></li>
</ul>
```

## 35: How do you show a breadcrumb trail that uses Angular routing?

Use the `breadcrumbs` class on a `nav` and put the list inside a `ul`. Each crumb can be a `routerLink` to a parent route. Build the crumb list from route data, so the trail stays in sync with the URL.

```html
<nav class="breadcrumbs text-sm">
  <ul>
    <li><a routerLink="/">Home</a></li>
    <li><a routerLink="/orders">Orders</a></li>
    <li>{{ orderId() }}</li>
  </ul>
</nav>
```

## 36: How do you build a collapsible FAQ item without JavaScript?

daisyUI supports the native `details` and `summary` elements with the `collapse` class. Use `collapse-arrow` for the arrow icon. The browser handles opening and closing, so no Angular code is needed for a static FAQ.

```html
<details class="collapse collapse-arrow bg-base-200">
  <summary class="collapse-title font-semibold">
    How do I reset my password?
  </summary>
  <div class="collapse-content text-sm">Use the link on the sign-in page.</div>
</details>
```

## 37: How do you show a keyboard shortcut in an Angular help panel?

Use the `kbd` element for each key. Put the keys inside separate `kbd` tags, so each key looks like a key cap.

```html
<p>Press <kbd class="kbd">Ctrl</kbd> + <kbd class="kbd">K</kbd> to search.</p>
```

## 38: How do you separate two sections of an Angular page with a divider?

Use the `divider` class on an empty element between the sections. Add text inside the divider to label the section. The divider uses the base content color, so it works in every theme.

```html
<div class="divider">or</div>
```

## 39: How do you build a simple hero section for a landing page?

Use the `hero` class on a section, and wrap the text in `hero-content`. Add `min-h-screen` or a fixed height when the hero should fill the viewport. Place buttons inside the content block.

```html
<section class="hero min-h-96 bg-base-200">
  <div class="hero-content text-center">
    <div class="max-w-md">
      <h1 class="text-5xl font-bold">Ship faster</h1>
      <button class="btn btn-primary mt-6">Get started</button>
    </div>
  </div>
</section>
```

## 40: What changed about footer layout between daisyUI 4 and daisyUI 5?

In daisyUI 5 the footer is vertical by default. To keep the older horizontal layout, add `footer-horizontal`. You can also set it for a breakpoint with a Tailwind prefix, such as `md:footer-horizontal`. Check the layout of any footer you copy from an old template.

## 41: How do you bind a daisyUI range slider to a signal in Angular?

Use the `range` class with a `range-primary` modifier on an `input` of type `range`. Bind the value with `[value]` and read changes with `(input)`. Update the signal from the event, not from the template expression.

```html
<input
  type="range"
  min="0"
  max="100"
  class="range range-primary"
  [value]="volume()"
  (input)="volume.set(+$any($event.target).value)"
/>
```

## 42: How do you swap between two icons when a checkbox changes?

Use the `swap` class on a label, and put a checkbox inside it. Mark the two states with `swap-on` and `swap-off`. The checkbox state controls which icon shows, so you can bind it with Angular forms or leave it unbound for a visual toggle.

```html
<label class="swap">
  <input type="checkbox" [formControl]="isMenuOpen" />
  <span class="swap-on">Close</span>
  <span class="swap-off">Menu</span>
</label>
```

## 43: How do you show a toast notification in the corner of the screen?

Use the `toast` container with a placement modifier such as `toast-end` and `toast-top`. Put an `alert` inside it for each message. Render messages from a notification service, so one service controls all toasts. Remove a message after a timeout, or let the user close it.

```html
<div class="toast toast-end toast-top">
  @for (n of notifications(); track n.id) {
  <div class="alert alert-success"><span>{{ n.text }}</span></div>
  }
</div>
```

## 44: How do you build a mobile bottom navigation bar with daisyUI?

Use the `dock` class for the bar, and put a link in each item. Add `dock-active` to the link for the current route. In daisyUI 5 the `dock` class replaced `bottom-nav`, and `dock-active` replaced `btm-nav-active`.

```html
<div class="dock">
  <a routerLink="/" routerLinkActive="dock-active">Home</a>
  <a routerLink="/search" routerLinkActive="dock-active">Search</a>
  <a routerLink="/profile" routerLinkActive="dock-active">Profile</a>
</div>
```

## 45: How do you make a striped table for a list of rows in an Angular template?

Use the `table` class on a `table` element, and add the `table-zebra` modifier for striped rows. Render the rows with `@for`, and track each row by its id.

```html
<table class="table table-zebra">
  <thead>
    <tr>
      <th>Name</th>
      <th>Role</th>
    </tr>
  </thead>
  <tbody>
    @for (user of users(); track user.id) {
    <tr>
      <td>{{ user.name }}</td>
      <td>{{ user.role }}</td>
    </tr>
    }
  </tbody>
</table>
```

## 46: How do you show a small online or offline status dot next to a name?

Use the `status` class with a color modifier such as `status-success` or `status-error`. A status is a small dot, so it works well inside a list row or beside an avatar. Set the text meaning in a visually hidden label for screen readers.

```html
<span class="status status-success" aria-hidden="true"></span>
<span class="sr-only">Online</span>
```

## 47: How do you make a card with a frosted glass look?

Add the `glass` class to an element with a background image or a colored area behind it. The glass style uses a blur and a semi-transparent surface, so it needs content behind it to show the effect.

```html
<div class="card glass w-80 bg-cover bg-center">
  <div class="card-body">
    <h2 class="card-title">Weekly digest</h2>
  </div>
</div>
```

## 48: How do you make an icon-only button in an Angular app that still has an accessible name?

Use `btn-circle` or `btn-square` with an `aria-label`. The class sets the shape and size. The label is needed because the button has no visible text.

```html
<button
  class="btn btn-circle btn-ghost"
  aria-label="Close dialog"
  (click)="close()"
>
  <span aria-hidden="true">X</span>
</button>
```

## 49: How do you check which daisyUI version is installed in an Angular project?

Run `npm ls daisyui` in the project root. The output shows the version that the lock file resolved. You can also open `node_modules/daisyui/package.json`. Check this when a class does not work, because some classes changed between daisyUI 4 and daisyUI 5.

```bash
npm ls daisyui
```

## 50: What does the btn-outline modifier do, and how does it differ from btn-ghost?

`btn-outline` draws a border in the button color and keeps the background transparent. `btn-ghost` removes both the border and the background until hover, so it is good for low-emphasis actions such as icon buttons in a toolbar. Both work with a color modifier, for example `btn btn-outline btn-primary`.

# Moderate Questions (51-100)

## 51: What are the main ways to use daisyUI in an Angular app?

You can use the classes directly in templates, which is the most common approach. You can also wrap the classes in your own Angular components, so the class strings live in one place. A third option is to write component CSS that uses Tailwind's `@apply` with daisyUI tokens. Most teams combine the first two. Direct classes are simplest, and wrappers help when many screens need the same variants.

## 52: How do you build a typed Angular button wrapper that maps inputs to daisyUI classes?

Use `input()` signals for the variant, size and state, and a `computed()` that returns the class list. Keep the full class names in a map, so Tailwind's scanner can find them. The host element is a native `button`, so the component still works with forms and keyboard focus.

```ts
import { Component, computed, input } from "@angular/core";

export type ButtonVariant =
  "primary" | "secondary" | "accent" | "ghost" | "error";
export type ButtonSize = "xs" | "sm" | "md" | "lg";

const VARIANT_CLASS: Record<ButtonVariant, string> = {
  primary: "btn-primary",
  secondary: "btn-secondary",
  accent: "btn-accent",
  ghost: "btn-ghost",
  error: "btn-error",
};

const SIZE_CLASS: Record<ButtonSize, string> = {
  xs: "btn-xs",
  sm: "btn-sm",
  md: "",
  lg: "btn-lg",
};

@Component({
  selector: "app-button",
  template: `
    <button
      type="button"
      class="btn"
      [class]="classes()"
      [disabled]="disabled()"
      [attr.aria-busy]="loading()"
    >
      <ng-content />
    </button>
  `,
})
export class AppButtonComponent {
  readonly variant = input<ButtonVariant>("primary");
  readonly size = input<ButtonSize>("md");
  readonly disabled = input(false);
  readonly loading = input(false);

  protected readonly classes = computed(() =>
    [
      VARIANT_CLASS[this.variant()],
      SIZE_CLASS[this.size()],
      this.loading() ? "loading" : "",
    ]
      .filter(Boolean)
      .join(" "),
  );
}
```

## 53: Why keep daisyUI class names as complete strings in a map instead of building them from a prefix?

Tailwind 4 finds classes by scanning your source files for complete class names. A name such as `'btn-' + color` never appears in the source as a whole word, so Tailwind does not generate its CSS. The map keeps every full name visible in the file. The mistake is hard to spot, because the class is present in the HTML but has no style.

## 54: How do you set classes on the host element of an Angular wrapper component?

Use the `host` property in the `@Component` metadata with a `[class]` binding to a computed value, or use `@HostBinding`. The host element gets the daisyUI classes, which makes the component's root behave like the daisyUI element. Use this when the wrapper itself is the styled element, such as a card or a badge.

```ts
import { Component, computed, input } from "@angular/core";

@Component({
  selector: "app-badge",
  template: `<ng-content />`,
  host: { "[class]": "hostClasses()" },
})
export class AppBadgeComponent {
  readonly tone = input<"success" | "error">("success");
  protected readonly hostClasses = computed(() => `badge badge-${this.tone()}`);
}
```

The string `badge-${this.tone()}` is only safe because both possible names, `badge-success` and `badge-error`, appear in full in the source. If you add a new tone, list the full class names somewhere in the source, or use a map.

## 55: How do you build a reusable daisyUI card with content projection?

Use `ng-content` for the body, and use a named slot with `select` for the title and another for the actions. The card component holds the daisyUI structure, and each page fills in its own content. This keeps the card markup in one place while the content stays flexible.

```ts
import { Component } from "@angular/core";

@Component({
  selector: "app-card",
  template: `
    <div class="card bg-base-100 shadow-sm">
      <div class="card-body">
        <h2 class="card-title"><ng-content select="[card-title]" /></h2>
        <ng-content />
        <div class="card-actions justify-end">
          <ng-content select="[card-actions]" />
        </div>
      </div>
    </div>
  `,
})
export class AppCardComponent {}
```

Usage: `<app-card><span card-title>Plan</span><p>Details</p><button card-actions class="btn">Pick</button></app-card>`

## 56: How do you open a modal with the native dialog element and daisyUI's modal classes?

Use a `dialog` element with the `modal` class, and put the content in `modal-box`. Open it with `showModal()` from a template reference, not with a plain `open` attribute, because `showModal()` puts the dialog in the top layer and makes the page behind it inert. The daisyUI CSS shows the dialog when it has the `open` attribute, so the native API and the styling match.

```ts
import { Component, ElementRef, viewChild } from "@angular/core";

@Component({
  selector: "app-delete-modal",
  template: `
    <button class="btn btn-error" (click)="dialog().nativeElement.showModal()">
      Delete
    </button>

    <dialog #dialog class="modal">
      <div class="modal-box">
        <h3 class="text-lg font-bold">Delete this project?</h3>
        <p class="py-4">This cannot be undone.</p>
        <div class="modal-action">
          <button class="btn" (click)="dialog().nativeElement.close()">
            Cancel
          </button>
          <button class="btn btn-error" (click)="confirm()">Delete</button>
        </div>
      </div>
    </dialog>
  `,
})
export class AppDeleteModalComponent {
  readonly dialog = viewChild.required<ElementRef<HTMLDialogElement>>("dialog");

  confirm(): void {
    this.dialog().nativeElement.close();
  }
}
```

## 57: How do you close a native dialog when the user clicks the backdrop?

The dialog element covers the page, so a click on the backdrop has the dialog itself as its target. Check `event.target` against the dialog element. Clicks inside the modal box have a child as the target, so they are not counted as backdrop clicks.

```ts
onDialogClick(event: MouseEvent, dialog: HTMLDialogElement): void {
  if (event.target === dialog) {
    dialog.close();
  }
}
```

```html
<dialog #dialog class="modal" (click)="onDialogClick($event, dialog)">
  <div class="modal-box">...</div>
</dialog>
```

## 58: What happens when the user presses Escape in a dialog opened with showModal()?

The browser fires a `cancel` event and then closes the dialog. You can listen to `cancel` and call `event.preventDefault()` to keep the dialog open, for example while a form is saving. Listen to the `close` event to clean up state, since it runs for every way the dialog closes, including Escape, `close()` and form submission with `method="dialog"`.

## 59: How do you return a value from a daisyUI modal to the Angular code that opened it?

Wrap the dialog in a service method that returns a `Promise`. The dialog's `close` event resolves the promise with the value that was set in `returnValue`, which the caller reads after awaiting. This keeps the calling code simple and avoids passing callbacks through inputs.

```ts
async confirmDelete(dialog: HTMLDialogElement): Promise<boolean> {
  dialog.returnValue = '';
  dialog.showModal();
  await new Promise<void>((resolve) => dialog.addEventListener('close', () => resolve(), { once: true }));
  return dialog.returnValue === 'confirm';
}
```

Use `dialog.close('confirm')` from the confirm button to set the value.

## 60: When should you use a daisyUI modal instead of the Angular CDK Dialog?

The daisyUI modal gives you styling and leaves behavior to the native dialog element. The CDK Dialog from `@angular/cdk/dialog` gives you a service, a `DialogRef`, a component portal and an overlay container, so it fits apps that open dialogs from many places. Choose the native dialog with daisyUI for a few simple dialogs. Choose the CDK Dialog when you need Angular injection in the dialog content or a shared dialog stack.

## 61: How do you style a CDK Dialog with daisyUI classes?

The CDK `DialogConfig` accepts `panelClass` and `backdropClass`, which take a class name or an array of names. Pass daisyUI classes for the box and the backdrop. The panel is rendered in the CDK overlay container, so use global classes such as `modal-box` and avoid component-scoped styles.

```ts
import { Component, inject } from "@angular/core";
import { Dialog } from "@angular/cdk/dialog";

@Component({
  selector: "app-projects",
  template: `<button class="btn btn-error" (click)="confirmDelete()">
    Delete
  </button>`,
})
export class AppProjectsComponent {
  private readonly dialog = inject(Dialog);

  confirmDelete(): void {
    this.dialog.open(ConfirmComponent, {
      panelClass: ["bg-base-100", "rounded-box", "shadow-xl", "p-6"],
      backdropClass: ["bg-black/40"],
    });
  }
}
```

## 62: How do you build a drawer (side navigation) with daisyUI in an Angular layout?

The daisyUI drawer uses a hidden checkbox. Put a `drawer` wrapper, then a `drawer-toggle` checkbox with an id, a `drawer-content` area for the page, and a `drawer-side` with a `drawer-overlay` label for the backdrop. Clicking a label for the checkbox opens the drawer without JavaScript.

```html
<div class="drawer lg:drawer-open">
  <input id="nav-drawer" type="checkbox" class="drawer-toggle" />
  <div class="drawer-content">
    <label
      for="nav-drawer"
      class="btn btn-ghost lg:hidden"
      aria-label="Open menu"
      >Menu</label
    >
    <router-outlet />
  </div>
  <div class="drawer-side">
    <label
      for="nav-drawer"
      aria-label="Close menu"
      class="drawer-overlay"
    ></label>
    <ul class="menu bg-base-200 min-h-full w-64">
      <li><a routerLink="/">Home</a></li>
    </ul>
  </div>
</div>
```

## 63: How do you control a daisyUI drawer from an Angular signal?

Bind the checkbox's `checked` property to a signal, and update the signal when the checkbox changes. This lets other parts of the app open or close the drawer, for example after a route change. Keep the checkbox as the source of truth for the visual state, and set it through the signal.

```ts
readonly navOpen = signal(false);

onToggle(event: Event): void {
  this.navOpen.set((event.target as HTMLInputElement).checked);
}
```

```html
<input
  id="nav-drawer"
  type="checkbox"
  class="drawer-toggle"
  [checked]="navOpen()"
  (change)="onToggle($event)"
/>
```

## 64: How do you close a drawer automatically after the user navigates to a new page?

Subscribe to the router's `NavigationEnd` event and set the drawer signal to false. The drawer closes on every route change, and the mobile menu does not stay open over the new page. Use `takeUntilDestroyed()` or `toSignal()` to tidy up the subscription.

```ts
import { inject, signal } from '@angular/core';
import { Router, NavigationEnd } from '@angular/router';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';

readonly navOpen = signal(false);
private readonly router = inject(Router);

constructor() {
  this.router.events
    .pipe(takeUntilDestroyed())
    .subscribe((e) => {
      if (e instanceof NavigationEnd) this.navOpen.set(false);
    });
}
```

## 65: How do you build a dropdown with daisyUI in an Angular component?

Use `dropdown` on a wrapper, a trigger button, and `dropdown-content` for the panel. The panel is shown from CSS, and `dropdown-open` forces it to stay open. For an Angular-controlled dropdown, bind `dropdown-open` to a signal, and close it when the user clicks outside or presses Escape.

```html
<div class="dropdown" [class.dropdown-open]="open()">
  <button class="btn" (click)="open.set(!open())" [attr.aria-expanded]="open()">
    Options
  </button>
  <ul
    class="dropdown-content menu bg-base-100 rounded-box z-10 w-52 p-2 shadow"
  >
    <li><a (click)="open.set(false)">Edit</a></li>
    <li><a (click)="open.set(false)">Delete</a></li>
  </ul>
</div>
```

## 66: What are the accessibility limits of a daisyUI dropdown?

daisyUI provides only the look and the open and closed styling. It does not add `aria-expanded`, `role="menu"`, arrow-key navigation or focus management. You add the ARIA attributes and the key handling. For a real menu, `@angular/aria` provides `ngMenu`, `ngMenuTrigger` and `ngMenuItem` directives that handle these patterns, and you can keep the daisyUI classes on the markup.

## 67: How do you combine Angular Aria menu behavior with daisyUI classes?

Apply the Angular Aria directives to the structure and add the daisyUI classes to the same elements. The directives handle roles, focus and keyboard behavior, and the classes handle the look. Check the Angular Aria docs for the exact host structure before you copy the markup, since the directive names and inputs are the part that must match the library version.

## 68: How do you build tabs with daisyUI and bind the active tab to a signal?

Use `tabs` with a variant such as `tabs-border`, `tabs-box` or `tabs-lift`. Mark the active button with `tab-active`, and set `role` and `aria-selected` so assistive technology knows the state. Keep the selected tab in a signal and render the panel with `@switch` or `@if`.

```html
<div role="tablist" class="tabs tabs-border">
  @for (t of tabs; track t.id) {
  <button
    role="tab"
    class="tab"
    [class.tab-active]="active() === t.id"
    [attr.aria-selected]="active() === t.id"
    (click)="active.set(t.id)"
  >
    {{ t.label }}
  </button>
  }
</div>
```

## 69: How do you choose a daisyUI tab variant for a settings page?

Use `tabs-border` for a plain underline style, `tabs-box` for a segmented control, and `tabs-lift` for tabs that look attached to the panel below. In daisyUI 5 these names replace `tabs-bordered`, `tabs-boxed` and `tabs-lifted`. For a settings page, `tabs-border` gives the least visual weight and works well on narrow screens.

## 70: How do you combine daisyUI tab styling with Angular Aria tabs?

Use the `ngTabList`, `ngTab` and `ngTabPanel` directives from `@angular/aria/tabs` for the behavior, and add the daisyUI classes to the tab list and to each tab. The directives set the ARIA roles and handle arrow keys and selection. daisyUI supplies the appearance, so the two do not conflict. Confirm the exact inputs in the Angular Aria tabs guide before you rely on them.

## 71: How do you style validation errors on a native input with the daisyUI validator classes?

Add the `validator` class to the input and place a `validator-hint` element right after it. daisyUI shows the hint and colors the input when the browser marks the input as `:user-invalid`. The browser's own constraints, such as `required`, `type="email"` and `minlength`, drive the state. Show the hint only after the user has interacted with the field.

```html
<input
  type="email"
  class="input validator"
  required
  placeholder="you@example.com"
/>
<p class="validator-hint">Enter a valid email address.</p>
```

## 72: Why do daisyUI validator styles not appear for some Angular reactive form errors?

The `validator` classes react to native constraint validation, not to Angular's `ValidatorFn` results. A custom Angular validator sets `ng-invalid` on the element, and the daisyUI validator ignores that class. The fix is to bind `aria-invalid` from the form state, since daisyUI's CSS also reacts to `aria-invalid` set to `true`. Pair it with `validator-hint`.

```html
<input
  class="input"
  formControlName="username"
  [attr.aria-invalid]="username.invalid && username.touched ? 'true' : null"
/>
<p class="validator-hint">Username must be at least 3 characters.</p>
```

## 73: How do you connect a daisyUI error hint to its input for screen readers?

Give the hint an `id` and set `aria-describedby` on the input to the same id. Screen readers read the hint when the input gets focus. Set `aria-invalid` too, so the error state is exposed, not just shown in color.

```html
<input
  id="email"
  class="input validator"
  type="email"
  required
  aria-describedby="email-hint"
/>
<p id="email-hint" class="validator-hint">Enter a valid email address.</p>
```

## 74: How do you build a theme service in Angular that stores the user's choice?

Keep the theme name in a signal, write it to `data-theme` on the document element, and persist it to `localStorage`. Read the stored value once when the service starts. Inject `DOCUMENT` instead of using the global `document`, which keeps the code portable to server rendering.

```ts
import { DOCUMENT, Injectable, effect, inject, signal } from "@angular/core";

@Injectable({ providedIn: "root" })
export class ThemeService {
  private readonly doc = inject(DOCUMENT);
  readonly theme = signal<string>("light");

  constructor() {
    effect(() => {
      this.doc.documentElement.setAttribute("data-theme", this.theme());
    });
  }

  set(name: string): void {
    this.theme.set(name);
  }
}
```

## 75: What does the theme-controller class do, and when do you use it instead of a service?

`theme-controller` is a daisyUI class for a checkbox or radio input whose `value` is a theme name. When the input is checked, daisyUI applies that theme through CSS, using `:root:has(...)`, with no JavaScript. The docs note that this also works from the CDN. Use it for a simple static switcher. Use a service when you must save the choice, read it on the server or react to it in other code.

```html
<input type="checkbox" class="toggle theme-controller" value="dark" />
```

## 76: Why does a class like btn-${color} built from a variable sometimes have no style in an Angular app?

Tailwind 4 generates CSS only for class names it can find as complete strings in your source files. A name that is assembled at runtime is not found, so no CSS is written for it. Write each full name in the source, for example in a lookup object, and then bind the lookup result. This is the same reason the wrapper in the earlier answer uses a map.

## 77: How does Tailwind find the daisyUI class names used in Angular templates?

Tailwind 4 scans the project automatically, and it reads `.html` and `.ts` files, among others, outside the paths in `.gitignore`. It writes CSS for each class it finds that daisyUI or Tailwind defines. If the templates are in another package in a monorepo, add a `@source` line to the stylesheet so Tailwind scans that folder as well. Check the output CSS when a class is missing.

## 78: What is the difference between [class], [class.name] and [ngClass] for daisyUI modifiers?

`[class.name]="condition"` adds or removes one class, which fits a single modifier such as `[class.btn-active]="isOn()"`. `[class]="string"` sets the dynamic part of the class attribute and merges with the static classes in the template. `[ngClass]` takes a string, an array or an object, and it works the same way. In Angular 22 with signals, `[class.name]` is the clearest choice for one or two modifiers.

## 79: How do you use an icon library inside a daisyUI button?

Place the icon element inside the `btn` with the text, and add `aria-hidden="true"` to the icon so it is not read twice. If the button has no text, set an `aria-label` on the button. Size the icon with Tailwind utilities, such as `size-5`, rather than with a daisyUI class. Icon components usually accept a size input, so check that before you add a utility class.

## 80: How do you position a daisyUI dropdown panel with the Angular CDK overlay?

The CDK `Overlay` moves the panel to the overlay container at the end of the body, so it is no longer inside the component. Component-scoped CSS does not reach it, but global daisyUI classes do, because they are in the global stylesheet. Use `dropdown-content` and a utility like `z-10` on the panel, and use the CDK connected position strategy to place it. Choose this over the CSS-only dropdown when the panel must escape a container with `overflow: hidden`.

## 81: How do you set the z-index and backdrop of a CDK Dialog that uses daisyUI styles?

The CDK overlay has its own stacking order, so set z-index only when another fixed element overlaps it. Use `backdropClass` for the backdrop color and `panelClass` for the panel box, both with daisyUI or Tailwind classes. Keep the dialog's own styles global, because the panel is rendered outside the component's template.

## 82: How do you apply daisyUI tab styles to the Angular Aria tab directives?

Put `ngTabList` on the container, `ngTab` on each tab and `ngTabPanel` on each panel, then add daisyUI classes like `tabs`, `tabs-border` and `tab` to the same elements. The directives set roles and selection state. Use `tab-active` for the selected state only if you do not rely on the directive's `aria-selected` styling. Check the Angular Aria tabs guide, since its selector names are part of the public API.

## 83: How do you use Angular Aria listbox or combobox with daisyUI form controls?

Keep the form control styling on the visible input with `input` or `select` classes, and put the listbox or combobox directives on the popup and the input. The directives manage `aria-activedescendant`, arrow keys and selection. daisyUI supplies the look of the input and the menu panel, with `menu` classes on the list. Test the keyboard flow with a real screen reader, since the ARIA roles are only as good as the markup around them.

## 84: Why is showModal() better than setting the open attribute on a dialog?

The `open` attribute shows the dialog as a normal element, so the page behind it stays interactive and focus is not trapped. `showModal()` adds the dialog to the top layer, makes the page behind it inert, and traps focus inside it. The daisyUI modal CSS shows the dialog with either `open` or `showModal()`, but only `showModal()` gives the behavior users expect from a modal.

## 85: How do you return focus to the button that opened a daisyUI modal?

A native dialog opened with `showModal()` returns focus to the previously focused element when it closes, as long as the element still exists. Check this in your app, because a button that is removed or re-rendered while the dialog is open cannot receive focus again. If the opener is removed, focus the nearest stable element yourself in the `close` handler.

## 86: How do you announce a daisyUI toast to screen readers in Angular?

Put the toast container in a live region with `role="status"` for polite messages, or use `role="alert"` for urgent ones. The CDK `LiveAnnouncer` from `@angular/cdk/a11y` can announce a message without a visible region. Use the announcer for messages that disappear before a screen reader reads them, and keep the visible toast for sighted users.

```ts
import { LiveAnnouncer } from "@angular/cdk/a11y";
import { inject } from "@angular/core";

const announcer = inject(LiveAnnouncer);
announcer.announce("Settings saved", "polite");
```

## 87: How do you test that a daisyUI class is applied in an Angular component test?

Use `TestBed` and query the element with `DebugElement`, then check `classList` with `classList.contains`. Test the logic that picks the class, such as "error input gets `input-error`". Do not test the computed CSS in unit tests, because the unit test runner does not load the Tailwind build. Check the visual result in an end-to-end test instead.

```ts
it("adds the error class when the control is invalid", () => {
  fixture.componentRef.setInput("invalid", true);
  fixture.detectChanges();
  const input: HTMLInputElement = fixture.nativeElement.querySelector("input");
  expect(input.classList.contains("input-error")).toBe(true);
});
```

## 88: How do you test theme switching with Playwright in an Angular app?

Load the page, select a theme through the UI, and assert the `data-theme` attribute on the `html` element. Use `expect(page.locator('html')).toHaveAttribute('data-theme', 'dark')` so the check waits for the change. Also check a computed background color, which proves that the CSS variables changed and not only the attribute.

```ts
import { expect, test } from "@playwright/test";

test("switches to the dark theme", async ({ page }) => {
  await page.goto("/");
  await page.getByRole("button", { name: "Dark" }).click();
  await expect(page.locator("html")).toHaveAttribute("data-theme", "dark");
});
```

## 89: Why does a daisyUI style not apply inside an Angular component with emulated encapsulation?

Global daisyUI classes are in the global stylesheet, so they apply to any element in the page, including elements in component templates. The problem is usually elsewhere: the class is missing from the Tailwind output, the class is in a string Tailwind cannot see, or a component style overrides it with higher specificity. Check the generated CSS and the computed styles in the browser devtools before you change the component.

## 90: How do you use @apply with daisyUI tokens inside Angular component styles?

Tailwind 4 requires a `@reference` line at the top of a stylesheet that is not the global one, so `@apply` can resolve the utilities. Import the Tailwind theme in that reference line, and use the daisyUI color variables in your rules. This keeps component CSS tied to the theme. Use it for a few rules that the templates cannot express cleanly.

```css
@reference "tailwindcss";

.summary {
  @apply rounded-box bg-base-200 p-4;
  color: var(--color-base-content);
}
```

## 91: How do you reduce the size of the daisyUI CSS that ships in an Angular build?

The `include` and `exclude` options in the `@plugin "daisyui"` block limit which component styles are included. The `themes` option limits the themes. Keep the full list of components you use, and test every page after you change it. The full daisyUI stylesheet is large before compression, and gzip brings it down a lot, so measure your production build before you optimize.

```css
@plugin "daisyui" {
  include: button, input, card, modal, drawer;
  themes:
    light --default,
    dark --prefersdark;
}
```

## 92: What does the include option do, and what could break if you use it?

`include` tells daisyUI to generate only the listed component classes, and everything else is left out. A class that is not listed, such as `dropdown`, is missing even if the template uses it, so the page looks unstyled. Use a short list only after you have checked every component the templates and dynamic classes use.

## 93: How does the prefix option help when daisyUI shares a page with another CSS library?

`prefix` adds a string to the start of every daisyUI class, for example `prefix: "d-";` turns `btn` into `d-btn`. This avoids collisions with class names from another library, such as a shared design system that also uses `btn`. The trade-off is that every template and every example must use the prefixed names, and a copied snippet will not work until you rename its classes.

## 94: How do you combine daisyUI with Angular Material on one page?

Both libraries are global CSS, so both can change the same elements. Tailwind's preflight resets margins, fonts and borders, which can change Material's typography and spacing. Keep daisyUI classes on your own markup, not on Material's internal elements. Use the `prefix` option or limit `include` if the overlap is large. Test the page after each change, since the two libraries use different color variables.

## 95: What is Tailwind's preflight, and why does it matter in an Angular app?

Preflight is a base stylesheet that resets default browser styles, such as margins on headings, the box model and default borders on inputs. It is included when you import `tailwindcss`. daisyUI depends on this baseline, so removing it changes how the components look. When an Angular library has its own base styles, check the order and the resets, because preflight can override them.

## 96: How do you make a daisyUI toggle work as an Angular form control?

Implement `ControlValueAccessor`, and bind the checkbox's `checked` property and its change event to the value. The toggle keeps the daisyUI class, and Angular's form API sees a normal value. Mark the value as touched on blur, so the validation state updates.

```ts
import { Component, forwardRef, signal } from "@angular/core";
import { ControlValueAccessor, NG_VALUE_ACCESSOR } from "@angular/forms";

@Component({
  selector: "app-toggle",
  template: `
    <input
      type="checkbox"
      class="toggle toggle-primary"
      [checked]="checked()"
      [disabled]="disabled()"
      (change)="onChange($any($event.target).checked)"
      (blur)="onTouched()"
    />
  `,
  providers: [
    {
      provide: NG_VALUE_ACCESSOR,
      useExisting: forwardRef(() => AppToggleComponent),
      multi: true,
    },
  ],
})
export class AppToggleComponent implements ControlValueAccessor {
  readonly checked = signal(false);
  readonly disabled = signal(false);
  private onChange: (value: boolean) => void = () => {};
  onTouched: () => void = () => {};

  writeValue(value: boolean): void {
    this.checked.set(!!value);
  }
  registerOnChange(fn: (value: boolean) => void): void {
    this.onChange = fn;
  }
  registerOnTouched(fn: () => void): void {
    this.onTouched = fn;
  }
  setDisabledState(isDisabled: boolean): void {
    this.disabled.set(isDisabled);
  }
}
```

## 97: How do you build a daisyUI input wrapper with model() for two-way binding?

Use `model()` for the value, so a parent can write `[(value)]="name"` on the wrapper. Bind the native input to `value()` and set the model from the input event. The wrapper keeps the daisyUI classes on the native input, and the parent gets a typed signal-based API.

```ts
import { Component, model, input } from "@angular/core";

@Component({
  selector: "app-text-field",
  template: `
    <input
      class="input w-full"
      [class.input-error]="error()"
      [value]="value()"
      (input)="value.set($any($event.target).value)"
    />
  `,
})
export class AppTextFieldComponent {
  readonly value = model("");
  readonly error = input(false);
}
```

## 98: How do you pass daisyUI variant inputs through a wrapper without losing type safety?

Declare a union type for each variant, like `ButtonVariant` in the wrapper, and use it as the type of the `input()`. Then the template gets a compile error if a page passes `'warning'` for a variant the map does not support. Keep the map typed as `Record<ButtonVariant, string>`, so TypeScript fails when a variant has no class.

## 99: When should you add a wrapper component around daisyUI classes instead of writing the classes in each template?

Add a wrapper when the same class combination repeats in many templates, when the variants must be typed, or when behavior such as `aria-busy` or loading state must be applied the same way. Skip the wrapper for one-off layouts, since the extra component adds indirection. A useful rule is to wrap after the third use of the same class string.

## 100: What are the trade-offs of using daisyUI with Angular compared with a component library such as Angular Material?

daisyUI gives you a small CSS layer, readable HTML and full control of the markup, with no component runtime. You must provide the behavior, the ARIA roles and the keyboard support yourself, or add Angular Aria or CDK. Angular Material gives you components with behavior, tests and accessibility work included, but it ties the look to Material's theme system. Choose daisyUI when the design is custom and the team can own the accessibility work. Choose Material when you need many complex components out of the box.

# Advanced Questions (101-150)

## 101: How is daisyUI built, and what does its CSS look like after the Tailwind build?

daisyUI is a Tailwind plugin. Its source defines each component as Tailwind utilities and layers, and the build writes plain CSS. The output for `daisyui.css` in version 5.8.3 puts the component rules in the `utilities` layer and nests them in `daisyui` sub-layers, such as `daisyui.l1.l2`. Each modifier is a selector like `.btn-primary`, and each theme is a set of CSS variables. This means the classes are ordinary CSS, and you can read the generated file when you debug a style.

## 102: How do cascade layers affect the way daisyUI styles override each other in an Angular app?

Tailwind 4 puts its output in `@layer` blocks, and daisyUI's component rules sit in their own layers inside `utilities`. Styles in a later or more specific layer win over earlier layers, regardless of selector specificity. Your own unlayered CSS beats layered CSS. This is why a plain rule in `styles.css` can override a daisyUI button color without `!important`, and why a utility class can override a component's padding.

## 103: What are the trade-offs of daisyUI theming with CSS variables compared with Sass variables?

A CSS variable is read at runtime, so switching a theme changes `data-theme` and the browser repaints, with no class regeneration and no new stylesheet. Sass variables are fixed at build time, so each theme would need its own compiled CSS. The cost of variables is that they are resolved in the browser, and an invalid value fails silently. Check the computed value in devtools when a theme color looks wrong.

## 104: Why can daisyUI colors look different in an Angular build than on the daisyUI site?

daisyUI uses modern CSS features, such as `color-mix()` and `oklch()`. Angular's production build adds fallbacks for older browsers by default, based on the browserslist. The install page says this can change how some colors render. The fix is to set a browserslist such as `"> 1%"` or to enable the Tailwind `optimize` option. Check the built CSS, not the dev server output, to see which setting applies.

## 105: How do you measure the real cost of daisyUI in an Angular production build?

Run `ng build` and look at the size of the generated CSS in the output. Gzip the CSS file and compare the size with and without your `include` list. Measure the size of your shipped styles, not the package size, since the package contains every theme and component. Report both the raw and the gzipped size, because the gzipped number is what the browser transfers.

## 106: How do you avoid a flash of the wrong theme when an Angular app is server-side rendered?

The server must render `data-theme` on the `html` element with the same value the client will use. If the choice is stored only in `localStorage`, the server cannot read it, so the first paint uses the default theme and then switches. Store the choice in a cookie, read it on the server through a request-scoped injection token, and set the attribute during rendering. A small inline script in `index.html` can also set the attribute before Angular starts. Wrap its `localStorage` read in a try block, since some browser modes throw on access.

## 107: How do you avoid a hydration mismatch when a daisyUI theme is set only in the browser?

Hydration compares the server HTML with the DOM the client creates. If a theme service writes `data-theme` in the browser only, the attribute differs, and Angular may report a mismatch on the root element if bindings depend on it. Guard browser-only code with `isPlatformBrowser`, and set the attribute from a value that both sides know. Do not let the `@if` branches in your template depend on a browser-only theme value during the first render.

```ts
import { DOCUMENT, PLATFORM_ID, inject } from "@angular/core";
import { isPlatformBrowser } from "@angular/common";

const doc = inject(DOCUMENT);
const isBrowser = isPlatformBrowser(inject(PLATFORM_ID));

if (isBrowser) {
  const saved = localStorage.getItem("theme");
  if (saved) doc.documentElement.setAttribute("data-theme", saved);
}
```

## 108: How does a daisyUI theme service stay correct in a zoneless Angular app?

A signal-based theme service does not need zone.js. Setting a signal schedules the template that reads it, and an `effect()` writes the attribute to the document. Avoid writing to the DOM from a callback that Angular does not know about, because no change detection runs for it. Keep all theme writes in the service and all reads in signals.

## 109: How do you check that a daisyUI theme meets contrast requirements?

Pair each background token with its `-content` token, such as `--color-primary` with `--color-primary-content`. Check the text and background pairs against WCAG 2.2 contrast ratios, which are 4.5:1 for normal text and 3:1 for large text and UI components. Run an automated checker such as axe on every page in every theme, since a theme can pass on one page and fail on another. daisyUI does not guarantee contrast for your custom colors.

## 110: How do daisyUI modal animations respect the user's motion settings?

The daisyUI modal CSS wraps its transitions in `@media (prefers-reduced-motion: no-preference)`, so users who ask for reduced motion do not get the fade and slide. An Angular component can also add its own animation, and you should wrap that in the same media query. Test with the operating system setting turned on, since it changes the result without any code change.

## 111: What is a popover attribute, and how does daisyUI's modal CSS handle it?

The HTML `popover` attribute creates a top-layer popup that the browser controls with the Popover API. The daisyUI modal CSS includes rules for elements with `[popover]`, and it styles `:popover-open` and the backdrop. This lets a `div` with `class="modal"` and `popover` act as a modal without the `dialog` element. The dialog element is still the better default, because it has built-in focus and Escape behavior, and the Popover API needs more manual work.

## 112: How do you handle keyboard and screen reader behavior for a CSS-only drawer?

The drawer uses a hidden checkbox, so the checkbox must be focusable and have a clear name. The label that opens the drawer needs `aria-label` when it has no text, and the overlay label needs its own name. Move focus into the drawer when it opens, and return focus to the trigger when it closes. Use `aria-expanded` on the trigger, since the checkbox does not announce its state as a disclosure.

## 113: What accessibility work does a daisyUI tab set still need?

daisyUI tabs are styled buttons or links, and they do not add `role="tablist"`, `role="tab"`, `aria-selected`, arrow-key movement or panel links. Add those attributes, and make the selected tab focusable while the others are not. Connect each tab to its panel with `aria-controls` and `aria-labelledby`. Angular Aria's tab directives can provide this behavior, and the daisyUI classes stay on the same elements.

## 114: How do you prevent a user-controlled theme name from breaking the page?

Never bind a raw value from the URL, a cookie or user input to `data-theme`. Check the value against an allow list of theme names first, and fall back to the default when it is not on the list. This prevents a broken theme and also closes the door on unexpected attribute values. The attribute is safe from script injection when Angular binds it, but the allow list keeps the UI predictable.

```ts
const ALLOWED_THEMES = ["light", "dark", "cupcake"] as const;
type Theme = (typeof ALLOWED_THEMES)[number];

export function parseTheme(value: string | null): Theme {
  return (ALLOWED_THEMES as readonly string[]).includes(value ?? "")
    ? (value as Theme)
    : "light";
}
```

## 115: Does daisyUI or Angular need inline styles, and how does that affect a strict Content Security Policy?

daisyUI itself needs no inline style attributes, because its classes live in the stylesheet. Angular uses inline styles for `[style]` bindings and some component features, and a strict CSP without `style-src 'unsafe-inline'` can block them. Keep dynamic values in CSS variables set through a small number of bindings, and check the console for CSP violations after you add a strict policy. Test every theme under the same policy.

## 116: What happens when an Angular component uses ViewEncapsulation.ShadowDom with daisyUI classes?

The shadow root has its own style scope, so the global daisyUI stylesheet does not apply inside it unless you copy the styles into the shadow root. The component looks unstyled even though the class is correct in the template. Use the default emulated encapsulation for components that use daisyUI, or add the styles to the shadow root with `styles` and `@import`. Use `ViewEncapsulation.None` only when you accept global CSS side effects.

## 117: How do you upgrade an Angular app from daisyUI 4 to daisyUI 5?

First update Tailwind to version 4, and move the daisyUI setup from `tailwind.config.js` to `@plugin "daisyui";` in the CSS file. The daisyUI upgrade guide says to run `npx @tailwindcss/upgrade` after you remove the daisyUI block from the config file. Then search the templates for the classes that were renamed or removed, and update them. Run the app and check each page, since the upgrade changes the look of several components.

## 118: How do you find daisyUI 4 class names that were removed in templates?

Search the Angular templates for each removed class. Use `grep` or the editor's search with a list such as `input-bordered`, `select-bordered`, `form-control`, `label-text`, `btn-group`, `input-group`, `card-bordered`, `card-compact`, `tabs-bordered`, `tabs-boxed`, `tabs-lifted`, `bottom-nav` and `btm-nav`. Replace each one with its v5 class from the upgrade guide. Do not rely on a global find and replace for `btn-group`, since a custom class with the same prefix can exist in the project.

```bash
grep -rnE "input-bordered|select-bordered|form-control|label-text|btn-group|input-group|card-bordered|card-compact|tabs-bordered|tabs-boxed|tabs-lifted|bottom-nav|btm-nav" src/
```

## 119: How do you migrate a form that used daisyUI 4 form-control markup to daisyUI 5?

Replace the `form-control` wrapper with `fieldset`, and replace the `label-text` span with a `label` or a `fieldset-legend`. Remove the `input-bordered` class, since the border is now the default. Add `input-ghost` only if the input must have no border. Check the form in each state, including the error state from Angular validation, because the layout of the label changed.

## 120: How do you migrate the menu active and disabled item classes to daisyUI 5?

In daisyUI 5 the item classes are `menu-active`, `menu-focus` and `menu-disabled`. The old `active`, `focus` and `disabled` classes on the item are not styled the same way. Bind `menu-active` with `routerLinkActive` as shown in the menu answer, and use `menu-disabled` for disabled entries. Test the sidebar in each route, because a missed class leaves a route unmarked.

## 121: What should you check when migrating a daisyUI theme file that uses the v4 config?

In v4 the themes were listed in `tailwind.config.js` with a `daisyui.themes` array, and custom themes were objects in that array. In v5 each theme is either named in the `themes` option of the `@plugin` block or declared with its own `@plugin "daisyui/theme"` block. Move each custom theme into a block, and convert its color names to the v5 variables, such as `--color-base-100` and `--color-primary-content`. Compare the rendered pages with a screenshot before and after.

## 122: How do you migrate an Angular app from Tailwind 3 to Tailwind 4 while keeping daisyUI?

Upgrade both packages together, because daisyUI 5 targets Tailwind 4. Use the Tailwind upgrade tool to move the configuration and the CSS imports, then update the PostCSS setup to `@tailwindcss/postcss`. Replace the `@tailwind base`, `@tailwind components` and `@tailwind utilities` lines with `@import "tailwindcss";`. Run a production build and check for missing styles, because some utilities were renamed in Tailwind 4.

## 123: How do you publish an Angular library whose components use daisyUI classes?

The library's templates contain class names, but Tailwind only generates CSS for classes it scans. Consumers must scan the library's source, so they add a `@source` line that points to the library folder in their stylesheet. Document that line, and set the `prefix` option if your classes could collide with the consumer's classes. Do not ship a partial CSS file unless the library's consumers do not use Tailwind at all.

## 124: How do you support many brand themes in one Angular app?

Declare each brand as a `@plugin "daisyui/theme"` block at build time, and switch between them with `data-theme`. For themes that are not known at build time, set the daisyUI color variables on the `html` element at runtime from a server response, and validate every value first. Runtime variables are flexible, but they are not checked at build time, so a bad value only shows up in the browser. Build-time themes are safer for brands that are fixed in advance.

## 125: What is the risk of a daisyUI theme that sets only some of its color variables?

The themes docs say that values you do not set are inherited only when you customize a built-in theme by its name. A new theme block with a few colors has no such base, so the colors you leave out can be missing, and buttons and cards can lose their background or text color. Set the base, primary, content and status colors in a new theme, or start from a built-in theme by using its name. Check each page after you change one color.

## 126: How do you decide which daisyUI components to include in an Angular design system?

Start from the list of components the templates actually use, and include those in the `include` option. Add the components that the design system's own wrappers use, since a class in a wrapper is still needed even when no page shows it. Keep the list in the stylesheet next to the `@plugin` line, and review it when a new component is added. Measure the production CSS before and after to confirm the saving.

## 127: How does Tailwind's scanning affect build time in a large Angular monorepo?

Tailwind scans every file that it finds in the project, so a large folder of generated files or build output slows the build. Limit the scan with `@source not` or by keeping generated files out of the source folders. Add a `@source` line only for the folders that contain class names. Measure the build time with and without the change, since scanning cost depends on the number of files.

## 128: How do you animate a daisyUI modal's open state on a native dialog in Angular?

The daisyUI modal CSS uses `@starting-style` for the open transition, so the dialog animates from its hidden state when `showModal()` runs. You do not need to add a class from Angular. Avoid toggling the `open` attribute with an Angular binding, because it skips the top layer and the starting style, and the animation changes. Use `showModal()` and `close()` from the template or the component.

## 129: What does @starting-style do for daisyUI components, and what browsers support it?

`@starting-style` gives the browser the style an element has before its first style update, so a transition can run from that state when the element appears. daisyUI uses it so that the modal can animate in when it is shown from the top layer. Check the current browser support table before you rely on it, because it is a newer CSS feature and the fallback is an instant change without a transition.

## 130: How do you use the prefers-color-scheme setting with daisyUI themes in an Angular app?

The `prefersdark` flag in the `@plugin` block marks a theme as the one to use when the system is in dark mode. The page then follows the operating system without JavaScript. If the user has also chosen a theme in the app, the app's own `data-theme` setting overrides the system default, so the saved choice always wins. Test both paths, since the system setting can change while the app is open.

## 131: How do you set color-scheme for a custom daisyUI theme, and why does it matter?

The `color-scheme` property in the `@plugin "daisyui/theme"` block tells the browser whether the theme is light or dark. The browser uses it for native controls such as scrollbars, form fields and the default date picker. A dark theme with a light `color-scheme` shows bright native controls on a dark page. Set it on every custom theme, and check the scrollbars and form controls in that theme.

## 132: How do you make sure a daisyUI theme works with oklch() and color-mix() colors in old browsers?

daisyUI's colors and some component shades depend on modern color functions. The browserslist and the Tailwind optimize option change what Angular outputs for older browsers. A theme that uses only hex or rgb values is easier to support, but you lose the perceptual color system. Choose the browser target that your analytics support, then check the production build in that browser.

## 133: How do you write end-to-end tests that cover every daisyUI theme in an Angular app?

Read the list of themes from one source, such as the same constant used by the theme service, and loop over it in a Playwright test. For each theme, set `data-theme` through the UI and take a screenshot of the main pages. Compare the screenshots with stored baselines, and run an accessibility scan on each theme. A list in one place keeps the tests and the app in sync.

```ts
import { test, expect } from "@playwright/test";
import { THEMES } from "../src/app/theme/themes";

for (const theme of THEMES) {
  test(`renders ${theme}`, async ({ page }) => {
    await page.goto(`/?theme=${theme}`);
    await expect(page.locator("html")).toHaveAttribute("data-theme", theme);
    await expect(page).toHaveScreenshot(`home-${theme}.png`);
  });
}
```

The `?theme=` query is an app feature that you must add for the test, and the `THEMES` import is your own constant.

## 134: How do you run accessibility checks for daisyUI components in an Angular app?

Use an automated checker, such as axe with the Playwright integration, on each page and each theme. The checker finds missing labels, low contrast and wrong ARIA attributes. It does not find focus order problems, screen reader wording or a drawer that traps focus badly, so add manual tests for the modal, the drawer and the tabs. Record which checks run in CI, so a theme change does not quietly skip them.

## 135: How do you structure daisyUI theme files in an Angular project?

Keep the theme declarations in a separate stylesheet, such as `src/styles/themes.css`, and import it from `styles.css` after the Tailwind and daisyUI lines. Each custom theme gets its own `@plugin "daisyui/theme"` block, and the file has a short comment for each brand. Keep component overrides in the main stylesheet, so the theme file only defines tokens. This makes the theme easy to review.

## 136: How do you keep TypeScript and daisyUI class names in sync?

Define the names once in a typed `const` object, and derive the union type from its keys with `keyof typeof`. The templates then use the typed object, and TypeScript flags a typo or a missing variant. The class names are still strings in the source, so Tailwind finds them. Use `satisfies` when you want the object's literal type kept and the values checked.

```ts
const SEVERITY = {
  info: "alert-info",
  success: "alert-success",
  warning: "alert-warning",
  error: "alert-error",
} as const satisfies Record<string, string>;

export type Severity = keyof typeof SEVERITY;
```

## 137: What is the cost of using a large number of daisyUI classes on one element?

Every class adds a style rule that the browser must match, but the cost is small for a normal page. The real cost is maintenance: a long class string is hard to read and hard to change. Move repeated groups into a wrapper component or a named class in the stylesheet with `@apply`. Measure the page with the browser's performance panel before you refactor for speed.

## 138: How do you migrate an Angular app from Bootstrap to daisyUI without a full rewrite?

Start with the global base, then move one component at a time. Replace Bootstrap's grid with Tailwind utilities on the page layout, and swap the buttons, cards and alerts for their daisyUI equivalents. Run both stylesheets during the move, and use the `prefix` option on daisyUI if the class names overlap. Remove Bootstrap only after every page is checked, because the two frameworks reset the same base styles.

## 139: How do you decide between daisyUI component classes and Tailwind utilities alone?

Use component classes when the UI piece has many states and parts, such as a modal, a tab set or a menu. Use utilities for layout and one-off styling, such as spacing or a grid. Component classes give consistent states and themes, while utilities give full control with more markup. Most Angular apps use both, with the component class on the outer element and utilities for the layout around it.

## 140: How would you add a high-contrast theme to an Angular app that already has three daisyUI themes?

Declare a new `@plugin "daisyui/theme"` block with a name such as `high-contrast`. Set the base and content colors to values with a contrast ratio that passes WCAG AAA for body text, and set a clear focus color. Add it to the theme list and the theme picker, and test it with the operating system's contrast setting. Run the accessibility scan on every page in this theme, since a theme with high contrast can still have low-contrast component states.

## 141: How do you make a form with Angular signal-based state work with daisyUI validator styles?

Read the error state from the form state, and bind `aria-invalid` and the hint's visibility from that state. The `validator` class works best with native constraints, so add `required` and the right `type` on each input, and keep the Angular rule as the source of truth for the message. Show the hint after the user leaves the field, and keep the same message in the hint for screen readers. Test the form with the keyboard and with a screen reader.

## 142: How do you pass a theme from an Angular server render into the client without a flash?

Read the saved theme on the server, render it on the `html` element, and let the client take over from the same value. If the server does not know the theme, it renders the default, and the client switches after hydration, which causes a flash. Store the choice in a cookie so the server has it on the first request. Check the first paint in a slow network profile, since a flash is easy to miss on a fast connection.

## 143: How do you debug a page where daisyUI styles appear only after a delay?

A delay often means the stylesheet loads after the content, which is a flash of unstyled content. Check the network tab for the CSS file and its size, and confirm that the stylesheet is in the document head and not added late by a script. In development the styles can also arrive after the first render with the dev server, so compare with a production build. Fix the cause in the build or the head, not by hiding the page.

## 144: Why does a daisyUI modal stay open after a route change in an Angular app?

The dialog is still open because nothing closes it when the route changes. Its `close()` method runs only when a button calls it, and a `showModal()` dialog stays in the top layer until it closes. Close the dialog in a router listener or in the component's `ngOnDestroy`, and check that the component that opened the dialog is destroyed. Keep the open state in a signal, so the close logic is in one place.

## 145: Why does a daisyUI drawer stay open on mobile after the user clicks a link?

The drawer is controlled by a checkbox, and clicking a link does not change the checkbox. Set the checkbox to unchecked when the route changes, as shown in the drawer answer, or on each link click. Check that the label for the overlay still works after the fix. A common cause is a `routerLink` inside the drawer with no matching state update.

## 146: Why does the daisyUI validator hint show before the user types anything?

The hint shows when the input is `:user-invalid`, `:has(:user-invalid)` or has `aria-invalid` set to a value other than `false`. An empty required field can be invalid before the user touches it, so the hint shows on load. Bind the hint to a touched state, or set `aria-invalid` only after the first blur. Do not remove the hint, since it is the only text that explains the error.

## 147: Why does a daisyUI dock hide the last items of a page on mobile?

The `dock` is fixed to the bottom of the screen, so content under it is covered. Add bottom padding to the page that matches the dock's height, or use a layout that places the dock in a flex column below the content. Test on a real phone size, and check that the padding works with the safe-area inset on devices with a home indicator.

## 148: How do you keep a daisyUI version up to date without breaking an Angular app?

Pin the version in `package.json` and update it deliberately. Read the release notes and the upgrade guide for each minor version, because class renames can happen in a minor release. daisyUI publishes `alpha` and `beta` tags on npm as well as `latest`, so install from `latest` for production. Run the visual tests for each theme after the update, and keep the Tailwind version in step with the daisyUI requirement.

## 149: How do you divide responsibility between daisyUI and Angular Aria in a custom combobox?

daisyUI has no combobox, so the design must come from your classes. Angular Aria provides a `ngCombobox` directive with the input and popup behavior, and daisyUI styles the input and the listbox. Test the combination with the keyboard, the screen reader and the mobile layout. The team owns the result, so put the keyboard tests and the ARIA checks in the definition of done.

## 150: How would you design the daisyUI layer of a large Angular design system?

Put the theme tokens in one stylesheet, the component classes and their usage rules in documented wrappers, and the layout utilities in the templates. Use the `include` option for the components in use, the `prefix` option if the system must share a page with other CSS, and a `@source` line for each package that holds templates. Add a visual test for each theme, an accessibility scan for each page, and a rule that pages use wrappers for repeated class strings. Review the design system each time daisyUI or Tailwind changes a major version.
