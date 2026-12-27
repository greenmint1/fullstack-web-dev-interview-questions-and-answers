# Taiga UI Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target Taiga UI 5.38.0, the `@taiga-ui` v5 packages, and Angular 19 or later. Code samples use standalone components, signals, `inject()` and the new control flow syntax.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Taiga UI and who builds it?](#1-what-is-taiga-ui-and-who-builds-it)
- [2: Which packages do you install to start with Taiga UI v5?](#2-which-packages-do-you-install-to-start-with-taiga-ui-v5)
- [3: Which Angular versions does Taiga UI v5 support?](#3-which-angular-versions-does-taiga-ui-v5-support)
- [4: What is the difference between @taiga-ui/core and @taiga-ui/kit?](#4-what-is-the-difference-between-taiga-uicore-and-taiga-uikit)
- [5: What does @taiga-ui/cdk contain?](#5-what-does-taiga-uicdk-contain)
- [6: What is @taiga-ui/layout used for?](#6-what-is-taiga-uilayout-used-for)
- [7: What is @taiga-ui/legacy and when should a new project avoid it?](#7-what-is-taiga-uilegacy-and-when-should-a-new-project-avoid-it)
- [8: Which package provides the Taiga icon set?](#8-which-package-provides-the-taiga-icon-set)
- [9: What does @taiga-ui/styles give you?](#9-what-does-taiga-uistyles-give-you)
- [10: What is @taiga-ui/i18n for?](#10-what-is-taiga-uii18n-for)
- [11: What does provideTaiga() do?](#11-what-does-providetaiga-do)
- [12: What are the default options of provideTaiga()?](#12-what-are-the-default-options-of-providetaiga)
- [13: Why does Taiga UI add a data-tui-version attribute to its elements?](#13-why-does-taiga-ui-add-a-data-tui-version-attribute-to-its-elements)
- [14: How do you add a basic labeled text input?](#14-how-do-you-add-a-basic-labeled-text-input)
- [15: What is the role of the tuiLabel attribute?](#15-what-is-the-role-of-the-tuilabel-attribute)
- [16: How do you connect a Taiga textfield to a reactive form?](#16-how-do-you-connect-a-taiga-textfield-to-a-reactive-form)
- [17: What are the default appearance and size of a Taiga textfield?](#17-what-are-the-default-appearance-and-size-of-a-taiga-textfield)
- [18: How do you change the size of one textfield?](#18-how-do-you-change-the-size-of-one-textfield)
- [19: How do you hide the clear button of a textfield?](#19-how-do-you-hide-the-clear-button-of-a-textfield)
- [20: How do you use the tuiButton directive?](#20-how-do-you-use-the-tuibutton-directive)
- [21: What is the tuiAppearance directive and where does it apply?](#21-what-is-the-tuiappearance-directive-and-where-does-it-apply)
- [22: How do you show a hint next to an element?](#22-how-do-you-show-a-hint-next-to-an-element)
- [23: What does the tuiHintDirection input control?](#23-what-does-the-tuihintdirection-input-control)
- [24: What is the purpose of the tuiHintDescribe attribute?](#24-what-is-the-purpose-of-the-tuihintdescribe-attribute)
- [25: What does the @tui.name icon syntax mean?](#25-what-does-the-tuiname-icon-syntax-mean)
- [26: How do you open a dialog with TuiDialogService?](#26-how-do-you-open-a-dialog-with-tuidialogservice)
- [27: What does the label option do in a dialog?](#27-what-does-the-label-option-do-in-a-dialog)
- [28: What are the default dialog options?](#28-what-are-the-default-dialog-options)
- [29: How do you pass data into a dialog and read it back?](#29-how-do-you-pass-data-into-a-dialog-and-read-it-back)
- [30: What does the tuiDialog directive do?](#30-what-does-the-tuidialog-directive-do)
- [31: How do you show a notification (alert) with TuiNotificationService?](#31-how-do-you-show-a-notification-alert-with-tuinotificationservice)
- [32: Which appearances can a Taiga notification use?](#32-which-appearances-can-a-taiga-notification-use)
- [33: What is the default auto-close time of a notification?](#33-what-is-the-default-auto-close-time-of-a-notification)
- [34: How many notifications can show at once?](#34-how-many-notifications-can-show-at-once)
- [35: What does tui-root do and why does a Taiga app need it?](#35-what-does-tui-root-do-and-why-does-a-taiga-app-need-it)
- [36: What is the role of the TuiDropdownDirective?](#36-what-is-the-role-of-the-tuidropdowndirective)
- [37: How do you control whether a dropdown is open?](#37-how-do-you-control-whether-a-dropdown-is-open)
- [38: What does tuiDropdownAlign control?](#38-what-does-tuidropdownalign-control)
- [39: What does tuiDropdownLimitWidth do?](#39-what-does-tuidropdownlimitwidth-do)
- [40: How do you use the tuiHint content as a template?](#40-how-do-you-use-the-tuihint-content-as-a-template)
- [41: What does the tuiHintHideDelay option do?](#41-what-does-the-tuihinthidedelay-option-do)
- [42: What are the textfield appearance and size tokens called?](#42-what-are-the-textfield-appearance-and-size-tokens-called)
- [43: How do you change the default textfield size for a whole app?](#43-how-do-you-change-the-default-textfield-size-for-a-whole-app)
- [44: How do you let a textfield act as a select?](#44-how-do-you-let-a-textfield-act-as-a-select)
- [45: What is the tuiIcons directive used for in a textfield?](#45-what-is-the-tuiicons-directive-used-for-in-a-textfield)
- [46: How do you show an avatar with initials or an image?](#46-how-do-you-show-an-avatar-with-initials-or-an-image)
- [47: What is a tuiBadge used for?](#47-what-is-a-tuibadge-used-for)
- [48: What does tuiChip render?](#48-what-does-tuichip-render)
- [49: How do you show a loading state with Taiga UI?](#49-how-do-you-show-a-loading-state-with-taiga-ui)
- [50: Which Taiga package gives you the date picker input?](#50-which-taiga-package-gives-you-the-date-picker-input)

### Moderate Questions (51-100)

- [51: How do you import Taiga UI components into a standalone component?](#51-how-do-you-import-taiga-ui-components-into-a-standalone-component)
- [52: How do you add a phone number input?](#52-how-do-you-add-a-phone-number-input)
- [53: How do you use the date input with a reactive form?](#53-how-do-you-use-the-date-input-with-a-reactive-form)
- [54: What is the difference between tuiInputDate and tuiInputMonth?](#54-what-is-the-difference-between-tuiinputdate-and-tuiinputmonth)
- [55: How do you collect a time value?](#55-how-do-you-collect-a-time-value)
- [56: How does the number input work?](#56-how-does-the-number-input-work)
- [57: How do you build a multi-select field?](#57-how-do-you-build-a-multi-select-field)
- [58: How do you let users type and pick from a list?](#58-how-do-you-let-users-type-and-pick-from-a-list)
- [59: How do you add a chip input for multiple values?](#59-how-do-you-add-a-chip-input-for-multiple-values)
- [60: How do you make a range slider?](#60-how-do-you-make-a-range-slider)
- [61: How do you use a Taiga textarea with a character limit?](#61-how-do-you-use-a-taiga-textarea-with-a-character-limit)
- [62: How do you use radio buttons in a form?](#62-how-do-you-use-radio-buttons-in-a-form)
- [63: How do you group tabs and switch content?](#63-how-do-you-group-tabs-and-switch-content)
- [64: How do you build a step-by-step wizard?](#64-how-do-you-build-a-step-by-step-wizard)
- [65: How do you create an accordion?](#65-how-do-you-create-an-accordion)
- [66: How do you render a breadcrumb trail?](#66-how-do-you-render-a-breadcrumb-trail)
- [67: How do you add a pagination control to a table?](#67-how-do-you-add-a-pagination-control-to-a-table)
- [68: How do you show a tree of nested items?](#68-how-do-you-show-a-tree-of-nested-items)
- [69: What do the Taiga add-on packages add on top of the core, kit and layout packages?](#69-what-do-the-taiga-add-on-packages-add-on-top-of-the-core-kit-and-layout-packages)
- [70: How do you show a validation error message?](#70-how-do-you-show-a-validation-error-message)
- [71: How do you change the dark mode of a Taiga app?](#71-how-do-you-change-the-dark-mode-of-a-taiga-app)
- [72: How do you set the theme mode for the whole app at startup?](#72-how-do-you-set-the-theme-mode-for-the-whole-app-at-startup)
- [73: Which CSS variables can you override to change colors and spacing?](#73-which-css-variables-can-you-override-to-change-colors-and-spacing)
- [74: How does the data-tui-version attribute affect custom CSS?](#74-how-does-the-data-tui-version-attribute-affect-custom-css)
- [75: How do you use the tuiAppearance directive to style your own element?](#75-how-do-you-use-the-tuiappearance-directive-to-style-your-own-element)
- [76: How do you define your own appearance name?](#76-how-do-you-define-your-own-appearance-name)
- [77: How do you change an icon mapping for your own icon set?](#77-how-do-you-change-an-icon-mapping-for-your-own-icon-set)
- [78: How do you change where Taiga loads its assets from?](#78-how-do-you-change-where-taiga-loads-its-assets-from)
- [79: How do you add a language to a Taiga app?](#79-how-do-you-add-a-language-to-a-taiga-app)
- [80: How do you add an input mask beyond the built-in phone and number inputs?](#80-how-do-you-add-an-input-mask-beyond-the-built-in-phone-and-number-inputs)
- [81: How do you show a component inside a Taiga dialog?](#81-how-do-you-show-a-component-inside-a-taiga-dialog)
- [82: What is PolymorpheusComponent and why does Taiga use it?](#82-what-is-polymorpheuscomponent-and-why-does-taiga-use-it)
- [83: How do you render content that might be a string, a template or a component?](#83-how-do-you-render-content-that-might-be-a-string-a-template-or-a-component)
- [84: How do you set default dialog options for the whole app?](#84-how-do-you-set-default-dialog-options-for-the-whole-app)
- [85: How do you set default notification options for the whole app?](#85-how-do-you-set-default-notification-options-for-the-whole-app)
- [86: Can the notification position be changed?](#86-can-the-notification-position-be-changed)
- [87: How do you limit how many toasts or notifications show at once?](#87-how-do-you-limit-how-many-toasts-or-notifications-show-at-once)
- [88: How do you reduce motion for users who ask for it?](#88-how-do-you-reduce-motion-for-users-who-ask-for-it)
- [89: What does TUI_ANIMATIONS_SPEED control?](#89-what-does-tui_animations_speed-control)
- [90: What does the TUI_TEXTFIELD_OPTIONS token change?](#90-what-does-the-tui_textfield_options-token-change)
- [91: How do you test a component that uses Taiga UI?](#91-how-do-you-test-a-component-that-uses-taiga-ui)
- [92: How do you test that a dialog returns the value you expect?](#92-how-do-you-test-that-a-dialog-returns-the-value-you-expect)
- [93: How does Taiga handle the tui-root wrapper in tests?](#93-how-does-taiga-handle-the-tui-root-wrapper-in-tests)
- [94: How do you make a skeleton loading state?](#94-how-do-you-make-a-skeleton-loading-state)
- [95: How do you show a title and subtitle block?](#95-how-do-you-show-a-title-and-subtitle-block)
- [96: How do you lay out a list of rows with label and value?](#96-how-do-you-lay-out-a-list-of-rows-with-label-and-value)
- [97: How do you group buttons so they share a border?](#97-how-do-you-group-buttons-so-they-share-a-border)
- [98: How do you add a link that looks like a Taiga link?](#98-how-do-you-add-a-link-that-looks-like-a-taiga-link)
- [99: When should you pick Taiga UI over a component library with a native theme API, such as Angular Material?](#99-when-should-you-pick-taiga-ui-over-a-component-library-with-a-native-theme-api-such-as-angular-material)
- [100: What are the main trade-offs of mixing Taiga UI with other UI libraries in one app?](#100-what-are-the-main-trade-offs-of-mixing-taiga-ui-with-other-ui-libraries-in-one-app)

### Advanced Questions (101-150)

- [101: How does Taiga UI render a dialog without placing it inside your component's DOM?](#101-how-does-taiga-ui-render-a-dialog-without-placing-it-inside-your-components-dom)
- [102: How does the notification queue work internally?](#102-how-does-the-notification-queue-work-internally)
- [103: What does Taiga do to the page while a modal dialog is open?](#103-what-does-taiga-do-to-the-page-while-a-modal-dialog-is-open)
- [104: Why does the modal close path wait for animations and then remove the element by hand?](#104-why-does-the-modal-close-path-wait-for-animations-and-then-remove-the-element-by-hand)
- [105: Does Taiga UI v5 still need the Angular animations package?](#105-does-taiga-ui-v5-still-need-the-angular-animations-package)
- [106: How do Taiga components take inputs in v5?](#106-how-do-taiga-components-take-inputs-in-v5)
- [107: How does the textfield options token inherit values from a parent?](#107-how-does-the-textfield-options-token-inherit-values-from-a-parent)
- [108: How does Taiga avoid touching window and storage directly?](#108-how-does-taiga-avoid-touching-window-and-storage-directly)
- [109: How do you make the dark mode token work during server rendering?](#109-how-do-you-make-the-dark-mode-token-work-during-server-rendering)
- [110: Why do many Taiga components use OnPush change detection?](#110-why-do-many-taiga-components-use-onpush-change-detection)
- [111: What does ViewEncapsulation.None mean for Taiga's styles?](#111-what-does-viewencapsulationnone-mean-for-taigas-styles)
- [112: How is Taiga UI tree-shaken, and how do you keep the bundle small?](#112-how-is-taiga-ui-tree-shaken-and-how-do-you-keep-the-bundle-small)
- [113: What does the TuiIcon component do with the icon resolver?](#113-what-does-the-tuiicon-component-do-with-the-icon-resolver)
- [114: How does Taiga treat string content in dialogs and dropdowns?](#114-how-does-taiga-treat-string-content-in-dialogs-and-dropdowns)
- [115: What is the risk of passing user input as a template context to a Taiga dialog?](#115-what-is-the-risk-of-passing-user-input-as-a-template-context-to-a-taiga-dialog)
- [116: How do Taiga hints help screen reader users?](#116-how-do-taiga-hints-help-screen-reader-users)
- [117: How does Taiga handle focus inside portals?](#117-how-does-taiga-handle-focus-inside-portals)
- [118: How does Taiga support reduced motion and font scaling?](#118-how-does-taiga-support-reduced-motion-and-font-scaling)
- [119: What is the apis option in provideTaiga(), and why does it matter?](#119-what-is-the-apis-option-in-providetaiga-and-why-does-it-matter)
- [120: What does the scrollbars option change?](#120-what-does-the-scrollbars-option-change)
- [121: How do you run a v4 to v5 migration?](#121-how-do-you-run-a-v4-to-v5-migration)
- [122: Why must all Taiga packages share the same version?](#122-why-must-all-taiga-packages-share-the-same-version)
- [123: How should you use the legacy package during a migration?](#123-how-should-you-use-the-legacy-package-during-a-migration)
- [124: What changes when you move from NgModule imports to standalone imports in Taiga?](#124-what-changes-when-you-move-from-ngmodule-imports-to-standalone-imports-in-taiga)
- [125: How do you test a custom dialog that closes when the app navigates away?](#125-how-do-you-test-a-custom-dialog-that-closes-when-the-app-navigates-away)
- [126: How do you ask for a yes or no confirmation before a delete action?](#126-how-do-you-ask-for-a-yes-or-no-confirmation-before-a-delete-action)
- [127: What does required do in a dialog, and how does it differ from dismissible?](#127-what-does-required-do-in-a-dialog-and-how-does-it-differ-from-dismissible)
- [128: How do you stop a dialog from closing when the user clicks the close button?](#128-how-do-you-stop-a-dialog-from-closing-when-the-user-clicks-the-close-button)
- [129: Can a dialog open another dialog?](#129-can-a-dialog-open-another-dialog)
- [130: How do you show a notification for every failed HTTP request?](#130-how-do-you-show-a-notification-for-every-failed-http-request)
- [131: How do you move all notifications to the bottom start corner?](#131-how-do-you-move-all-notifications-to-the-bottom-start-corner)
- [132: How do you open a dropdown on hover instead of on click?](#132-how-do-you-open-a-dropdown-on-hover-instead-of-on-click)
- [133: How do you keep a dropdown visible when its host is inside a scroll container?](#133-how-do-you-keep-a-dropdown-visible-when-its-host-is-inside-a-scroll-container)
- [134: How do you show a hint only when a label is truncated?](#134-how-do-you-show-a-hint-only-when-a-label-is-truncated)
- [135: How do you control a hint from your own state instead of hover?](#135-how-do-you-control-a-hint-from-your-own-state-instead-of-hover)
- [136: How do you change the dark mode from a button?](#136-how-do-you-change-the-dark-mode-from-a-button)
- [137: How do you change Taiga's theme colors at build time instead of at runtime?](#137-how-do-you-change-taigas-theme-colors-at-build-time-instead-of-at-runtime)
- [138: How do you add a custom Maskito mask to a Taiga text input?](#138-how-do-you-add-a-custom-maskito-mask-to-a-taiga-text-input)
- [139: How do you change the default date format for every date input?](#139-how-do-you-change-the-default-date-format-for-every-date-input)
- [140: How do you change the number format for every number input?](#140-how-do-you-change-the-number-format-for-every-number-input)
- [141: How do you set the list of countries for the phone input?](#141-how-do-you-set-the-list-of-countries-for-the-phone-input)
- [142: How do you build your own overlay on top of the CDK portal?](#142-how-do-you-build-your-own-overlay-on-top-of-the-cdk-portal)
- [143: What is TuiPopupService and when do you use it directly?](#143-what-is-tuipopupservice-and-when-do-you-use-it-directly)
- [144: How do you close every open dialog when the user signs out?](#144-how-do-you-close-every-open-dialog-when-the-user-signs-out)
- [145: How do you use the confirm service for a standard yes or no prompt?](#145-how-do-you-use-the-confirm-service-for-a-standard-yes-or-no-prompt)
- [146: How do you make a Taiga dropdown accessible for keyboard users?](#146-how-do-you-make-a-taiga-dropdown-accessible-for-keyboard-users)
- [147: How do you keep the labels of a form readable in other languages?](#147-how-do-you-keep-the-labels-of-a-form-readable-in-other-languages)
- [148: What should you check before you choose Taiga UI for a large enterprise app?](#148-what-should-you-check-before-you-choose-taiga-ui-for-a-large-enterprise-app)
- [149: What is the biggest risk when you upgrade Taiga UI across a major version?](#149-what-is-the-biggest-risk-when-you-upgrade-taiga-ui-across-a-major-version)
- [150: How would you explain the Taiga UI package layers to a new team member?](#150-how-would-you-explain-the-taiga-ui-package-layers-to-a-new-team-member)

---

# Easy Questions (1-50)

## 1: What is Taiga UI and who builds it?

Taiga UI is an open source component library for Angular. It is built by the Taiga Family team and published under the Apache-2.0 license on npm as a set of `@taiga-ui` packages. It ships form controls, layout blocks, dialogs, alerts, dropdowns, hints, icons and a theme based on CSS variables.

## 2: Which packages do you install to start with Taiga UI v5?

The minimum set is `@taiga-ui/core`, `@taiga-ui/cdk` and the theme in `@taiga-ui/styles`. Most projects also add `@taiga-ui/kit` for advanced inputs, `@taiga-ui/icons` for the icon set and `@taiga-ui/i18n` for translated texts. All packages should use the same version, because `@taiga-ui/core` pins its siblings to the exact version.

```bash
npm i @taiga-ui/core@5.38.0 @taiga-ui/cdk@5.38.0 @taiga-ui/kit@5.38.0 @taiga-ui/icons@5.38.0 @taiga-ui/styles@5.38.0 @taiga-ui/i18n@5.38.0
```

## 3: Which Angular versions does Taiga UI v5 support?

The v5 packages list `@angular/core`, `@angular/common`, `@angular/forms`, `@angular/router` and `@angular/platform-browser` as peer dependencies with the range `>=19.0.0`. That means Angular 19 is the lowest supported version, and newer majors are allowed by the peer range. Taiga UI v4 and older lines are for older Angular versions, so check the peer range before you pick a version.

## 4: What is the difference between @taiga-ui/core and @taiga-ui/kit?

`@taiga-ui/core` holds the base building blocks: buttons, textfields, labels, notifications, dialogs, dropdowns, hints, icons, loaders and the root wrapper. `@taiga-ui/kit` holds more specialized controls such as date and time inputs, phone input, combo box, multi-select, pagination, tabs, stepper and avatars. Core is the layer you almost always need, and kit adds the richer form controls on top.

## 5: What does @taiga-ui/cdk contain?

`@taiga-ui/cdk` is the low-level layer. It has directives, pipes, portals, observables and utilities that core and kit build on, such as the portal system used by dialogs and alerts, and the `TuiPortal` base class. Apps usually import from cdk when they build custom components or portals. Cdk has no visual styling of its own.

## 6: What is @taiga-ui/layout used for?

`@taiga-ui/layout` adds app-level layout blocks. These include the navigation and header components, a card, a surface, a search field, a floating container, a progressive blur effect and a PDF viewer. Use it when you build an app shell with a sidebar, header and content area, and skip it for small widgets.

## 7: What is @taiga-ui/legacy and when should a new project avoid it?

`@taiga-ui/legacy` keeps components that were replaced in v5, such as the older carousel, dialog, mobile dialog and PDF viewer. It exists so that you can move an app from v4 to v5 in steps. A new project should use the current core and kit components and avoid legacy, because the legacy components are not the recommended path.

## 8: Which package provides the Taiga icon set?

The `@taiga-ui/icons` package ships SVG files for the icon set. Icons are referenced with a name that starts with `@tui.`, for example `@tui.info` or `@tui.circle-check`. The icons are loaded from the assets folder by default, so you must copy them into your build with the Angular assets setting.

## 9: What does @taiga-ui/styles give you?

`@taiga-ui/styles` contains the CSS theme, fonts and the Less and SCSS helpers. You include the compiled theme stylesheet once in your global styles, for example `node_modules/@taiga-ui/styles/taiga-ui-theme.css`. Without that stylesheet, Taiga components render without their colors, typography and spacing.

## 10: What is @taiga-ui/i18n for?

`@taiga-ui/i18n` provides translated strings for the built-in texts, such as button labels, validation messages and calendar month names. It exports one token per language, for example `TUI_ENGLISH_LANGUAGE` and `TUI_GERMAN_LANGUAGE`. You switch the language by providing the matching language token in the app config.

## 11: What does provideTaiga() do?

`provideTaiga()` from `@taiga-ui/core` is the single provider function that configures Taiga UI for the whole app. It sets up the event plugins, the document-level CSS variables for animation duration and scroll behavior, and the dark mode token. You add it to the providers array of `appConfig` once.

```ts
import { ApplicationConfig } from "@angular/core";
import { provideTaiga } from "@taiga-ui/core";

export const appConfig: ApplicationConfig = {
  providers: [provideTaiga()],
};
```

## 12: What are the default options of provideTaiga()?

The defaults are `apis: 'stable'`, `fontScaling: true` and `scrollbars: 'custom'`. Font scaling follows the operating system text size. Custom scrollbars replace the native scrollbar on the document. The `mode` option sets the initial light or dark theme, and `themeColors` sets the browser toolbar color on mobile devices.

## 13: Why does Taiga UI add a data-tui-version attribute to its elements?

Taiga UI writes the package version into a `data-tui-version` attribute on its host elements, and its CSS selectors match that attribute. The version check keeps the styles scoped to the matching release, which helps when two versions of the library end up in one page. You do not need to set the attribute yourself.

## 14: How do you add a basic labeled text input?

Wrap an `input` with `tuiInput` inside `tui-textfield`, and add a `label` with the `tuiLabel` attribute. The label floats above the value once the user types, so you only need one visible text. The element names come from the core textfield component.

```html
<tui-textfield>
  <label tuiLabel>Email</label>
  <input tuiInput type="email" placeholder="name@example.com" />
</tui-textfield>
```

## 15: What is the role of the tuiLabel attribute?

The `tuiLabel` attribute marks an element as the label of the enclosing `tui-textfield`. The textfield reads that label, moves it into the floating position, and connects it to the input for accessibility. Taiga's stylesheet targets `label[tuiLabel]` and `legend[tuiLabel]` for the same purpose.

## 16: How do you connect a Taiga textfield to a reactive form?

Add `formControlName` or `[formControl]` to the `input` with `tuiInput`. Taiga's form accessor takes over the value, so you read and write it the same way as a native input. Import `ReactiveFormsModule` or the standalone form directives in the component.

```ts
import { Component } from "@angular/core";
import { FormControl, ReactiveFormsModule } from "@angular/forms";
import { TuiInput, TuiLabel, TuiTextfield } from "@taiga-ui/core";

@Component({
  selector: "app-email",
  imports: [ReactiveFormsModule, TuiInput, TuiLabel, TuiTextfield],
  template: `
    <tui-textfield>
      <label tuiLabel>Email</label>
      <input tuiInput [formControl]="email" />
    </tui-textfield>
  `,
})
export class EmailComponent {
  protected readonly email = new FormControl("", { nonNullable: true });
}
```

## 17: What are the default appearance and size of a Taiga textfield?

The default appearance is `textfield` and the default size is `l`. The textfield also shows a clear button by default, because the `cleaner` option is on. You can change these with the `tuiTextfieldAppearance`, `tuiTextfieldSize` and `tuiTextfieldCleaner` attributes, or with the global options token.

## 18: How do you change the size of one textfield?

Set the `tuiTextfieldSize` attribute on the `tui-textfield` element. The accepted sizes in the stylesheet are `s`, `m` and `l`, and the default is `l`. The size changes the height, padding and label font together.

```html
<tui-textfield tuiTextfieldSize="s">
  <label tuiLabel>Search</label>
  <input tuiInput />
</tui-textfield>
```

## 19: How do you hide the clear button of a textfield?

Set `tuiTextfieldCleaner` to `false` on the `tui-textfield`. This removes the clear button that appears when the field has a value. Use this for fields where a reset would lose data, such as a long comment.

```html
<tui-textfield [tuiTextfieldCleaner]="false">
  <label tuiLabel>Comment</label>
  <input tuiInput />
</tui-textfield>
```

## 20: How do you use the tuiButton directive?

Add the `tuiButton` attribute to a `button`, `a` or `label` element. The default appearance is `primary`, and Taiga applies the button styles, focus rings and disabled states. Use a real `button` for actions, and an `a` element for navigation.

```html
<button type="button" tuiButton (click)="save()">Save</button>
```

## 21: What is the tuiAppearance directive and where does it apply?

`tuiAppearance` is the shared directive that applies the Taiga visual state to a host, such as the background, border, hover and focus colors. Core components use it internally, and you can add it to your own elements to get the same look. It reads its look from the appearance name and the state attributes that the stylesheet defines.

```html
<div tuiAppearance="flat" class="card">Your content here</div>
```

## 22: How do you show a hint next to an element?

Put the `tuiHint` directive on the element, and bind the text or template to it. Hints appear when the user hovers or focuses the host. The directive is in core and works with plain text or a template.

```html
<button type="button" tuiButton [tuiHint]="'Copy link'" tuiHintDirection="top">
  Copy
</button>
```

## 23: What does the tuiHintDirection input control?

`tuiHintDirection` sets the side where the hint opens, such as `top`, `bottom`, `left` or `right`. Set it when the default position covers a control that the user needs to see.

## 24: What is the purpose of the tuiHintDescribe attribute?

`tuiHintDescribe` tells the hint to describe the host for assistive technology, so the hint text becomes the accessible description. Use it when the hint gives extra information and the element has no visible text that explains it. Without it, the hint is only shown visually.

```html
<button
  type="button"
  tuiButton
  [tuiHint]="'Exports the report as CSV'"
  tuiHintDescribe
>
  Export
</button>
```

## 25: What does the @tui.name icon syntax mean?

An icon name that starts with `@tui.` points to a file in the Taiga icon pack. Taiga's default resolver removes the `@tui.` prefix and maps the rest to an SVG path under the assets folder. For example, `@tui.search` resolves to `search.svg`. The helper `tuiIconResolverProvider` lets you change that mapping.

## 26: How do you open a dialog with TuiDialogService?

Inject `TuiDialogService` and call `open()` with the content and an options object. The method returns an observable that emits the value passed to `completeWith()` when the dialog closes. The service is `providedIn: 'root'`, so you need no extra provider.

```ts
import { Component, inject } from "@angular/core";
import { TuiButton, TuiDialogService } from "@taiga-ui/core";

@Component({
  selector: "app-delete",
  imports: [TuiButton],
  template: `<button type="button" tuiButton (click)="ask()">Delete</button>`,
})
export class DeleteComponent {
  private readonly dialogs = inject(TuiDialogService);

  protected ask(): void {
    this.dialogs
      .open<boolean>("Delete this item?", { label: "Confirm" })
      .subscribe((confirmed) => console.log(confirmed));
  }
}
```

## 27: What does the label option do in a dialog?

The `label` option sets the dialog title. It defaults to an empty string, so the title area is hidden when you omit it. Use a short noun phrase such as `Confirm` or `Edit profile`, and put the details in the content.

## 28: What are the default dialog options?

The defaults are `appearance: 'taiga'`, `size: 'm'`, `closable: true`, `dismissible: true`, `required: false`, `label: ''` and `data: undefined`. `closable` shows the close button, and `dismissible` lets a click on the backdrop or the Escape key close the dialog. `required` blocks closing and makes the dialog report an error on close.

## 29: How do you pass data into a dialog and read it back?

Pass data with the `data` option, and read it in the dialog component through the polymorpheus context. The context also has `completeWith()`, which closes the dialog and sends the result to the caller. This is how the opener gets a value.

```ts
import { Component } from "@angular/core";
import { TuiButton } from "@taiga-ui/core";
import { injectContext } from "@taiga-ui/polymorpheus";

@Component({
  selector: "app-rename-dialog",
  imports: [TuiButton],
  template: `
    <p>Current name: {{ context.data }}</p>
    <button type="button" tuiButton (click)="context.completeWith('New name')">
      Save
    </button>
  `,
})
export class RenameDialogComponent {
  protected readonly context = injectContext<{
    data: string;
    completeWith(value: string): void;
  }>();
}
```

The opener passes the value with `open('', { data: 'Old name' })`.

## 30: What does the tuiDialog directive do?

`ng-template[tuiDialog]` declares a dialog in the template instead of opening it from code. You bind the open state with `[(tuiDialog)]` and the template content is shown while the value is `true`. Use it for a dialog that belongs to one component and is controlled by a signal.

## 31: How do you show a notification (alert) with TuiNotificationService?

Inject `TuiNotificationService` and call `open()` with a string or template, plus options such as `label` and `appearance`. The service adds the notification to the top-right stack and closes it automatically after `autoClose` milliseconds. Subscribe to the returned observable if you need to know when it closes.

```ts
import { Component, inject } from "@angular/core";
import { TuiNotificationService } from "@taiga-ui/core";

@Component({ selector: "app-save", template: "" })
export class SaveComponent {
  private readonly notifications = inject(TuiNotificationService);

  protected saved(): void {
    this.notifications
      .open("Your changes were saved.", {
        label: "Saved",
        appearance: "positive",
      })
      .subscribe();
  }
}
```

## 32: Which appearances can a Taiga notification use?

The notification component maps five appearances to icons: `info`, `positive`, `negative`, `warning` and `neutral`. Each one picks a matching icon from the `@tui` set, for example `positive` shows `@tui.circle-check`. The default appearance is `info`.

## 33: What is the default auto-close time of a notification?

The default `autoClose` value is 3000 milliseconds. Set `autoClose` to a larger number for messages the user must read. The `closable` option, which defaults to `true`, adds a close button so the user can dismiss the notification early.

```ts
this.notifications
  .open("Upload finished.", { label: "Done", autoClose: 5000 })
  .subscribe();
```

## 34: How many notifications can show at once?

The `TUI_NOTIFICATION_CONCURRENCY` token sets the limit, and its default value is 5. Notifications over the limit wait in a queue and show when a slot is free. You can change the limit by providing a new value for that token in the app config.

## 35: What does tui-root do and why does a Taiga app need it?

`tui-root` is the wrapper element that holds the Taiga portal layers for dialogs, alerts, dropdowns and hints. Its `firstElementChild` is also the element that Taiga marks as `inert` while a modal is open. Put it once in the root component template around the app content.

## 36: What is the role of the TuiDropdownDirective?

`TuiDropdownDirective` opens a floating panel anchored to a host element. The host is any element with the `tuiDropdown` attribute, and the panel content is a template or a string. The directive handles positioning, closing on outside clicks and the keyboard.

```html
<ng-template #menu>
  <button type="button" tuiOption>Profile</button>
  <button type="button" tuiOption>Sign out</button>
</ng-template>

<button type="button" tuiButton [tuiDropdown]="menu">Account</button>
```

## 37: How do you control whether a dropdown is open?

Use the `tuiDropdownOpen` input with `tuiDropdownOpenChange`, or the two-way form `[(tuiDropdownOpen)]`. Bind a signal or boolean property to it when you need to open the panel from code. The panel closes again when the user clicks outside or presses Escape, and that change is reported back to your property.

```html
<button type="button" tuiButton [tuiDropdown]="menu" [(tuiDropdownOpen)]="open">
  Menu
</button>
```

## 38: What does tuiDropdownAlign control?

`tuiDropdownAlign` sets how the panel lines up with its host. It belongs to `TuiDropdownOptionsDirective`, which also reads `tuiDropdownDirection`, `tuiDropdownOffset` and `tuiDropdownMaxHeight`. Put these attributes on the host element when one dropdown needs a different placement from the default.

## 39: What does tuiDropdownLimitWidth do?

`tuiDropdownLimitWidth` makes the dropdown panel stay within the width of its host element. Use it for select-like fields where the list should not be wider than the input. Without it, the panel sizes itself to its content.

## 40: How do you use the tuiHint content as a template?

The `tuiHint` input accepts a string or a template. When you pass a template, Taiga renders it inside the hint popup, so you can add formatting or links. Use a template only when plain text is not enough, because it is more work to keep accessible.

```html
<ng-template #tip> <b>Tip:</b> press Enter to save. </ng-template>

<button type="button" tuiButton [tuiHint]="tip">Save</button>
```

## 41: What does the tuiHintHideDelay option do?

`tuiHintHideDelay` sets how long the hint stays open after the pointer leaves the host. `tuiHintShowDelay` sets the delay before the hint opens. Raise the show delay when a row of buttons would otherwise flash hints as the pointer passes over them.

```html
<button
  type="button"
  tuiButton
  [tuiHint]="'Bold'"
  [tuiHintShowDelay]="300"
  [tuiHintHideDelay]="100"
>
  B
</button>
```

## 42: What are the textfield appearance and size tokens called?

The textfield reads its options from `TUI_TEXTFIELD_OPTIONS`, which has three signals: `appearance` (default `textfield`), `size` (default `l`) and `cleaner` (default `true`). The `tuiTextfieldOptionsProvider()` helper creates a provider for a subtree. Inside a subtree, the provider starts from the values of the parent.

## 43: How do you change the default textfield size for a whole app?

Add a `tuiTextfieldOptionsProvider` to the app config, and pass the new values in an object. The provider is a factory that reads from the parent options, so the change applies to every textfield in the app. Child components can still override it with the attributes.

```ts
import { ApplicationConfig } from "@angular/core";
import { provideTaiga, tuiTextfieldOptionsProvider } from "@taiga-ui/core";

export const appConfig: ApplicationConfig = {
  providers: [provideTaiga(), tuiTextfieldOptionsProvider({ size: "m" })],
};
```

## 44: How do you let a textfield act as a select?

Add a `select` element inside `tui-textfield`, or use the `input[tuiSelect]` directive with a list of options. The field then opens a dropdown on click and shows the chosen value in the input.

## 45: What is the tuiIcons directive used for in a textfield?

The textfield projects a `tui-icon` child into its end slot, so an icon placed inside `tui-textfield` shows after the input and the clear button. The textfield styles start and end icons with the `tuiIcons` host directive. The icon name uses the same `@tui.` format as other icons.

## 46: How do you show an avatar with initials or an image?

Add the `tuiAvatar` attribute to an element and set its content to the initials or to an image. The `TuiAvatar` component draws a round background, and the text is sized by the component. Use `TuiAvatarStack` or `TuiAvatarOutline` for groups of avatars.

```html
<span tuiAvatar>AK</span>
```

## 47: What is a tuiBadge used for?

The `tuiBadge` attribute adds a small colored label to an element, such as a count or a status. It is part of the core badge component and follows the same appearance rules as the other components. Use it for short values, not for sentences.

```html
<span tuiBadge>12</span>
```

## 48: What does tuiChip render?

The `tuiChip` attribute styles an element as a compact chip, a pill-shaped label that often carries a remove action. Input chips that accept typed values are a separate component, `TuiInputChipDirective`, which uses `input[tuiInputChip]`. Use a plain chip for a read-only tag.

```html
<span tuiChip>Angular</span>
```

## 49: How do you show a loading state with Taiga UI?

Core provides the `TuiLoader` component, which shows a spinner. For buttons, the `tuiButton` directive has a `loading` input, which shows the spinner inside the button and disables clicks while it runs. Use the button state for actions and the loader for whole sections.

```html
<button type="button" tuiButton [loading]="saving()" (click)="save()">
  Save
</button>
```

## 50: Which Taiga package gives you the date picker input?

The date picker input is in `@taiga-ui/kit` as `TuiInputDate`, which is applied with `input[tuiInputDate]`. A date input uses the `TUI_DATE_FORMAT` and `TUI_DATE_TEXTS` tokens for its formatting and labels. Import the directive into your standalone component together with the kit package.

# Moderate Questions (51-100)

## 51: How do you import Taiga UI components into a standalone component?

Add each component, directive or pipe to the `imports` array of the component. Taiga components are standalone, so you do not need an `NgModule`. Import only what the template uses, because the library is tree-shakable.

```ts
import { Component } from "@angular/core";
import { TuiButton, TuiLabel, TuiTextfield } from "@taiga-ui/core";
import { TuiInputDate } from "@taiga-ui/kit";

@Component({
  selector: "app-booking",
  imports: [TuiButton, TuiLabel, TuiTextfield, TuiInputDate],
  templateUrl: "./booking.html",
})
export class BookingComponent {}
```

## 52: How do you add a phone number input?

Use the `input[tuiInputPhone]` directive from `@taiga-ui/kit` on an input inside `tui-textfield`. It formats the number with a mask while the user types. For a country picker with the flag and dial code, use `input[tuiInputPhoneInternational]`, which uses the `TuiInputPhoneInternationalComponent` and a countries list.

```html
<tui-textfield>
  <label tuiLabel>Phone</label>
  <input tuiInputPhone formControlName="phone" />
</tui-textfield>
```

## 53: How do you use the date input with a reactive form?

The `input[tuiInputDate]` directive turns a text field into a date picker with a calendar popup. Bind it to a form control like any other input, and the control holds the date value. Use `input[tuiInputDateRange]` for a start and end date, and `input[tuiInputDateTime]` when the user also picks a time.

```html
<tui-textfield>
  <label tuiLabel>Start date</label>
  <input tuiInputDate [formControl]="startDate" />
</tui-textfield>
```

## 54: What is the difference between tuiInputDate and tuiInputMonth?

`tuiInputDate` picks one day and shows a calendar of days. `tuiInputMonth` picks a month and shows a calendar of months, with `tuiInputYear` as the matching year picker. Pick the directive that matches the precision of the data, so the stored value does not need to be trimmed later.

```html
<tui-textfield>
  <label tuiLabel>Billing month</label>
  <input tuiInputMonth formControlName="month" />
</tui-textfield>
```

## 55: How do you collect a time value?

Add `input[tuiInputTime]` to a textfield. The time directive shows a time picker with hours and minutes, and its display follows the `TUI_TIME_FORMAT` token. That token holds a read-only signal of `dayPeriod` and `separators` settings, which `tuiTimeFormatProvider()` sets. Use it for a single time, and combine it with a date input when you need a date and time together.

```html
<tui-textfield>
  <label tuiLabel>Reminder time</label>
  <input tuiInputTime formControlName="time" />
</tui-textfield>
```

## 56: How does the number input work?

`input[tuiInputNumber]` formats a number with the locale separators and optional step buttons. It is in `@taiga-ui/kit`, and its `TuiInputNumberDirective` uses the `TUI_NUMBER_FORMAT` token for separators and decimal digits. For values beyond the safe integer range, the package also provides a `bigint` variant.

```html
<tui-textfield>
  <label tuiLabel>Quantity</label>
  <input tuiInputNumber [formControl]="quantity" />
</tui-textfield>
```

## 57: How do you build a multi-select field?

Use the `TuiMultiSelect` components from `@taiga-ui/kit`. Each option is a `button[tuiOption][tuiMultiSelectOption]` inside the dropdown template. The field keeps a list of the chosen values, and groups use `[tuiMultiSelectGroup]`.

## 58: How do you let users type and pick from a list?

Use `input[tuiComboBox]` with a list of items in a dropdown. The combo box filters the list as the user types and shows the matching options. Use `TuiFilterByInputPipe` from core when you need to filter a list in your own template.

```html
<tui-textfield>
  <label tuiLabel>City</label>
  <input tuiComboBox [formControl]="city" />
</tui-textfield>
```

## 59: How do you add a chip input for multiple values?

Use `input[tuiInputChip]` with `TuiInputChipDirective`. The user types a value and presses Enter to turn it into a chip, and the chips form a list in the control. Use it for tags or email recipients, and use a multi-select for a fixed set of options.

```html
<tui-textfield>
  <label tuiLabel>Tags</label>
  <input tuiInputChip [formControl]="tags" />
</tui-textfield>
```

## 60: How do you make a range slider?

Use `input[type=range][tuiSlider]` for a single thumb. The `keySteps` input is a different feature: it limits the slider to a list of allowed positions. For two thumbs, a minimum and a maximum value, use the `tui-range` component. It takes `min`, `max` and `step` inputs and writes a pair of numbers to its form control.

```html
<tui-range [min]="0" [max]="500" [step]="10" [formControl]="priceRange" />
```

```ts
import { Component } from "@angular/core";
import { FormControl, ReactiveFormsModule } from "@angular/forms";
import { TuiRange } from "@taiga-ui/kit";

@Component({
  selector: "app-price-filter",
  imports: [ReactiveFormsModule, TuiRange],
  templateUrl: "./price-filter.html",
})
export class PriceFilterComponent {
  protected readonly priceRange = new FormControl<[number, number]>([50, 250], {
    nonNullable: true,
  });
}
```

## 61: How do you use a Taiga textarea with a character limit?

Add the `tuiTextarea` directive to a `textarea`, and set the `limit` attribute. Taiga's `textarea[tuiTextarea][limit]` selector reads that attribute to apply the length limit. Use the native `maxlength` only if you do not need Taiga's limit behavior.

```html
<textarea tuiTextarea [limit]="200" formControlName="note"></textarea>
```

## 62: How do you use radio buttons in a form?

Bind each `input[type=radio]` to the same form control with `formControlName` or `[formControl]`, and give each radio its own value. Taiga has a `TuiRadioList` component for a grouped list. Use the native attribute pattern when you need a simple set of choices.

```html
<label
  ><input type="radio" value="monthly" formControlName="plan" /> Monthly</label
>
<label
  ><input type="radio" value="yearly" formControlName="plan" /> Yearly</label
>
```

## 63: How do you group tabs and switch content?

Use the `button[tuiTab]` or `a[tuiTab]` elements inside a tabs component. With `routerLink` and `routerLinkActive`, the tab acts as a route link. The tab bar comes from `TuiTabsHorizontal` or `TuiTabsVertical`.

```html
<nav tuiTabs>
  <a tuiTab routerLink="overview" routerLinkActive="active-tab">Overview</a>
  <a tuiTab routerLink="settings" routerLinkActive="active-tab">Settings</a>
</nav>
```

## 64: How do you build a step-by-step wizard?

Use the `TuiStepperComponent` with `button[tuiStep]` or `a[tuiStep]` items. Each step is one part of the wizard, and the stepper shows which step is active and which are done. Keep the step content in your own component, and switch it with a signal that stores the active index.

## 65: How do you create an accordion?

Use a `button` with the `tuiAccordion` attribute as the header of each panel. The header toggles the panel when the user clicks it. `TuiAccordionComponent` is the component behind that behavior. Use an accordion when the user checks one section at a time, and a tab bar when the sections are peers.

```html
<button type="button" tuiAccordion>Shipping details</button>
```

## 66: How do you render a breadcrumb trail?

Use the `TuiBreadcrumbs` component from Taiga UI. Its `TuiBreadcrumbs` class is in the component set, and each step of the trail is a link except the current page, which should stay plain text.

## 67: How do you add a pagination control to a table?

Use the `TuiPagination` component from Taiga UI. It shows the page controls, and your component keeps the current page and slices the rows. The pagination component does not slice the data for you.

## 68: How do you show a tree of nested items?

Use the `TuiTreeComponent`, with `TuiTreeItem` and `TuiTreeChildren` for each node. The `tuiTreeController` directive handles expand and collapse. Keep the tree data in a signal, and derive the visible nodes from it.

## 69: What do the Taiga add-on packages add on top of the core, kit and layout packages?

Taiga ships extra packages for specific needs, on top of the core, kit and layout packages. `@taiga-ui/addon-table` has table helpers such as a generic filter and row and table checkbox directives. `@taiga-ui/addon-charts` has chart support with hover state and hint integration. `@taiga-ui/addon-mobile` has mobile dropdown sheets, a mobile calendar and a virtual-for integration. `@taiga-ui/addon-commerce` has commerce form helpers, including masked inputs and commerce language strings. Install only the add-ons you use, and match the 5.38.0 version of the core packages.

```bash
npm i @taiga-ui/addon-table@5.38.0 @taiga-ui/addon-mobile@5.38.0
```

## 70: How do you show a validation error message?

Use the `TuiErrorComponent` from `@taiga-ui/core` to render the message for a control. It maps Angular error keys to text. The mapping comes from the `TUI_VALIDATION_ERRORS` token, so you can change the wording in one place.

```ts
import { ApplicationConfig } from "@angular/core";
import { provideTaiga, tuiValidationErrorsProvider } from "@taiga-ui/core";

export const appConfig: ApplicationConfig = {
  providers: [
    provideTaiga(),
    tuiValidationErrorsProvider({
      required: "This field is required.",
    }),
  ],
};
```

## 71: How do you change the dark mode of a Taiga app?

Taiga stores the theme in the `TUI_DARK_MODE` token. The token reads the `prefers-color-scheme` media query on first load, and it saves the user's choice in local storage under the `TUI_DARK_MODE_KEY` key. Inject the token to read the current value, and set it to switch the theme.

```ts
import { Component, inject } from "@angular/core";
import { TUI_DARK_MODE } from "@taiga-ui/core";

@Component({ selector: "app-theme", template: "" })
export class ThemeComponent {
  protected readonly darkMode = inject(TUI_DARK_MODE);
}
```

## 72: How do you set the theme mode for the whole app at startup?

Pass the `mode` option to `provideTaiga()`. The option sets the first mode when the user has no saved choice, and the value follows the system setting when you leave it out. Use it for an app that must always start in light mode.

```ts
import { ApplicationConfig } from "@angular/core";
import { provideTaiga } from "@taiga-ui/core";

export const appConfig: ApplicationConfig = {
  providers: [provideTaiga({ mode: "light" })],
};
```

## 73: Which CSS variables can you override to change colors and spacing?

Taiga reads its colors, radii, heights and type scale from CSS custom properties with the `--tui-` prefix. Examples from the stylesheet are `--tui-text-primary`, `--tui-text-secondary`, `--tui-background-elevation-1`, `--tui-radius-l`, `--tui-height-l` and `--tui-padding-l`. Override them on `:root` for a global change, or on one element for a local change.

```css
:root {
  --tui-radius-l: 0.5rem;
}

.compact-form {
  --tui-padding-l: 0.5rem;
}
```

## 74: How does the data-tui-version attribute affect custom CSS?

The theme wraps the version check in `:where()`, which adds no specificity. A plain class selector in your own stylesheet therefore beats the library rule without `!important`. Keep overrides in one file so you can review them when you upgrade.

## 75: How do you use the tuiAppearance directive to style your own element?

Add `tuiAppearance` to a `div`, `a` or `button`. The directive applies the background, border, hover and focus styles from the theme. Use it when you want a Taiga look on an element that is not a Taiga component.

```html
<div tuiAppearance class="card">Your content here</div>
```

## 76: How do you define your own appearance name?

`TUI_APPEARANCE_OPTIONS` is an `InjectionToken<TuiAppearanceOptions>`. `TuiAppearanceOptions` has one field, `appearance`, which is used when the `tuiAppearance` attribute has no value. Set it with `tuiAppearanceOptionsProvider()`, and pass a name from the `Appearance` type, such as `flat`.

```ts
import { ApplicationConfig } from "@angular/core";
import { provideTaiga, tuiAppearanceOptionsProvider } from "@taiga-ui/core";

export const appConfig: ApplicationConfig = {
  providers: [
    provideTaiga(),
    tuiAppearanceOptionsProvider({ appearance: "flat" }),
  ],
};
```

## 77: How do you change an icon mapping for your own icon set?

Use `tuiIconResolverProvider` to replace the default resolver. The resolver takes an icon name and returns a URL. The default resolver maps `@tui.name` to `assets/.../name.svg`, so a custom resolver can point to a CDN or a different folder.

```ts
import { ApplicationConfig } from "@angular/core";
import { provideTaiga, tuiIconResolverProvider } from "@taiga-ui/core";

export const appConfig: ApplicationConfig = {
  providers: [
    provideTaiga(),
    tuiIconResolverProvider((icon: string) => `/assets/icons/${icon}.svg`),
  ],
};
```

## 78: How do you change where Taiga loads its assets from?

Use `tuiAssetsPathProvider` to set the base path. Taiga uses the `TUI_ASSETS_PATH` token to build the icon URLs. Set it when the app is served from a subfolder, or when the assets come from a CDN.

```ts
import { ApplicationConfig } from "@angular/core";
import { provideTaiga, tuiAssetsPathProvider } from "@taiga-ui/core";

export const appConfig: ApplicationConfig = {
  providers: [
    provideTaiga(),
    tuiAssetsPathProvider("https://cdn.example.com/taiga-assets"),
  ],
};
```

## 79: How do you add a language to a Taiga app?

Install `@taiga-ui/i18n` and register the switcher in the app config with `tuiLanguageSwitcher()`. The function takes a loader that returns the module for a language. Taiga reads the export named `TUI_<LANGUAGE>_LANGUAGE` from that module, for example `TUI_GERMAN_LANGUAGE`, and it stores the choice in local storage. Call `setLanguage()` on `TuiLanguageSwitcherService` to switch at runtime.

```ts
import { ApplicationConfig, inject } from "@angular/core";
import { provideTaiga } from "@taiga-ui/core";
import {
  TuiLanguageSwitcherService,
  tuiLanguageSwitcher,
} from "@taiga-ui/i18n";

export const appConfig: ApplicationConfig = {
  providers: [
    provideTaiga(),
    tuiLanguageSwitcher(
      (language) => import(`@taiga-ui/i18n/languages/${language}`),
    ),
  ],
};

// Later, for example in a settings component:
// inject(TuiLanguageSwitcherService).setLanguage('german');
```

## 80: How do you add an input mask beyond the built-in phone and number inputs?

Taiga uses Maskito for its masked inputs. The kit directives use the `[maskito]` directive together with `[tuiUnmaskHandler]`. For a custom mask, install `@maskito/core` and `@maskito/angular` at the versions that match the kit's `^5.6.1` range, and apply the `maskito` directive to the input with your mask options. Keep the mask logic in one place so the form value and the displayed value stay in sync.

## 81: How do you show a component inside a Taiga dialog?

Pass the component class to `open()` with `PolymorpheusComponent`, and Taiga creates it inside the dialog with the injector you give it. The helper `tuiDialog(component, options)` does the same thing and returns a function that takes the data. Both forms return an observable from the dialog service.

```ts
import { Component, Injector, inject } from "@angular/core";
import { TuiButton, TuiDialogService } from "@taiga-ui/core";
import { PolymorpheusComponent } from "@taiga-ui/polymorpheus";
import { SettingsDialogComponent } from "./settings-dialog.component";

@Component({
  selector: "app-settings-opener",
  imports: [TuiButton],
  template: `<button type="button" tuiButton (click)="open()">
    Settings
  </button>`,
})
export class SettingsOpenerComponent {
  private readonly dialogs = inject(TuiDialogService);
  private readonly injector = inject(Injector);

  protected open(): void {
    this.dialogs
      .open(new PolymorpheusComponent(SettingsDialogComponent, this.injector), {
        label: "Settings",
      })
      .subscribe();
  }
}
```

## 82: What is PolymorpheusComponent and why does Taiga use it?

`PolymorpheusComponent` is a wrapper from `@taiga-ui/polymorpheus` that holds a component class, an injector and optional inputs. Taiga uses it so one API can accept a string, a template, a component or a function as content. The `polymorpheusOutlet` directive renders whichever form it receives.

## 83: How do you render content that might be a string, a template or a component?

Use the `polymorpheusOutlet` directive with the content value and the context. The directive checks the type of the value and renders a string as text, a template as a view, and a component as a new instance. Pass the data the content needs in `polymorpheusOutletContext`.

```html
<ng-container
  *polymorpheusOutlet="content as text; context: { $implicit: item }"
>
  {{ text }}
</ng-container>
```

## 84: How do you set default dialog options for the whole app?

Use `tuiDialogOptionsProvider` in the app config with the options you want as the new defaults. Taiga merges your values with its own defaults, so you only set the fields that differ. Use this for a consistent dialog size or label style.

```ts
import { ApplicationConfig } from "@angular/core";
import { provideTaiga, tuiDialogOptionsProvider } from "@taiga-ui/core";

export const appConfig: ApplicationConfig = {
  providers: [provideTaiga(), tuiDialogOptionsProvider({ dismissible: false })],
};
```

## 85: How do you set default notification options for the whole app?

Use `tuiNotificationOptionsProvider` in the app config. It changes the defaults such as `autoClose`, `inline`, `block` and `closable`. Individual calls to `open()` can still override any of them.

## 86: Can the notification position be changed?

Yes. The default notification sits at `block: 'start'` and `inline: 'end'`, which is the top corner on the reading side. Set `block` and `inline` in `tuiNotificationOptionsProvider`, or pass them to `open()` for one message.

## 87: How do you limit how many toasts or notifications show at once?

Provide `TUI_NOTIFICATION_CONCURRENCY` with a number. The default is 5, and the alert service caps the value at 5 in its code. Extra notifications wait in a queue, and they show when an older one closes.

## 88: How do you reduce motion for users who ask for it?

Taiga reads the reduced motion preference through the `TUI_REDUCED_MOTION` token. When it is set, `provideTaiga()` writes `auto` to the `--tui-scroll-behavior` CSS variable, so page scrolling no longer animates smoothly. Check that your own animations also respect the same preference.

## 89: What does TUI_ANIMATIONS_SPEED control?

`TUI_ANIMATIONS_SPEED` sets the speed of the built-in transitions. `provideTaiga()` reads it and writes the resulting duration to the `--tui-duration` CSS variable on the document. Change the token when you want faster or slower motion across the app.

## 90: What does the TUI_TEXTFIELD_OPTIONS token change?

It holds the appearance, size and cleaner settings for every textfield. It is a set of signals, so a change updates the open fields. Use `tuiTextfieldOptionsProvider` to set it for a subtree, and keep the global setup for app-wide defaults.

## 91: How do you test a component that uses Taiga UI?

Add `provideTaiga()` to the providers of `TestBed`, and import the standalone Taiga components the template uses. Dialogs and notifications render into the portal layer, so query them from the document rather than from the fixture. Call `fixture.detectChanges()` after you open a portal, then query the document for the rendered content.

## 92: How do you test that a dialog returns the value you expect?

Open the dialog from the component under test, then find the button inside the dialog content and click it. The dialog completes with the value you pass to `completeWith()`, and your test subscribes to the observable from `open()`. Assert on the emitted value and then on the component state.

## 93: How does Taiga handle the tui-root wrapper in tests?

Portals render into the `tui-root` element. Taiga's own modal code looks for the closest `tui-root`, so a test host should include `<tui-root>` around the component under test, the same as the app shell does.

## 94: How do you make a skeleton loading state?

Add the `tuiSkeleton` directive to an element while data loads. It shows an animated placeholder in the shape of the element. Remove the directive when the data is ready, and keep the element size stable so the layout does not jump.

```html
<div tuiSkeleton class="invoice-row"></div>
```

## 95: How do you show a title and subtitle block?

Use `tuiTitle` for the heading and `tuiSubheader` for the secondary text. Add `compact` to the subheader for a denser layout. Both are attribute directives, so they work on plain elements.

```html
<h2 tuiTitle>Invoices</h2>
<p tuiSubheader>Last 30 days</p>
```

## 96: How do you lay out a list of rows with label and value?

Use the `tuiCell` directive on each row. Cells share a row layout with an icon, a title and a value. The `tuiCellStretch` and `tuiCellResponsive` attributes change how the cell grows and collapses on small screens.

```html
<div tuiCell>
  <span>Plan</span>
  <span>Pro</span>
</div>
```

## 97: How do you group buttons so they share a border?

Put the buttons inside an element with the `tuiButtonGroup` attribute. The group styles the buttons as one set, so use it for a toolbar of related actions.

```html
<div tuiButtonGroup>
  <button type="button" tuiButton>Edit</button>
  <button type="button" tuiButton>Delete</button>
</div>
```

## 98: How do you add a link that looks like a Taiga link?

Add the `tuiLink` attribute to an `a` element or a `button`. The link keeps the Taiga link color and the focus ring. Use a real `a` element with `href` or `routerLink` when the link navigates.

```html
<a tuiLink href="/terms">Terms of use</a>
```

## 99: When should you pick Taiga UI over a component library with a native theme API, such as Angular Material?

Pick Taiga UI when you want a full set of form inputs such as date, time, phone and combo box with one visual system, and you are fine with its CSS variable theme. Angular Material is maintained by the Angular team and themes through Sass mixins. Compare the input set and the theming approach before you commit, because moving between them later means rewriting every form.

## 100: What are the main trade-offs of mixing Taiga UI with other UI libraries in one app?

Two libraries mean two sets of tokens, two focus styles, two icon sets and two portal systems. Overlays and dialogs from each library can stack in the wrong order, and the typography can drift. Keep one library for shared controls, and wrap any second library in a small set of components with the same spacing and colors.

# Advanced Questions (101-150)

## 101: How does Taiga UI render a dialog without placing it inside your component's DOM?

Dialogs use the portal layer from `@taiga-ui/cdk`. `TuiDialogService.open()` builds a `TuiPortal` observable, which adds a `TuiDialogComponent` to the popup service. The popup service renders it into the `tui-root` host, so the dialog lives at the top of the document and not inside the component that opened it. That is why the dialog keeps working when the opener is destroyed or hidden by an `overflow: hidden` container.

## 102: How does the notification queue work internally?

`TuiAlertService` keeps a map of the notifications on screen and a set of queued ones. The `concurrency` value is capped at 5 by a `Math.min` call, so no setting can show more than five at once. When a notification closes, the service takes the next item from the queue and adds it to the popup service.

## 103: What does Taiga do to the page while a modal dialog is open?

When a modal is added, the modal service sets the `inert` attribute on the first child of `tui-root`. That makes the page behind the dialog unreachable by keyboard and screen readers. On close, the service waits for the enter and leave animations to finish, removes the `inert` attribute and destroys the popup reference.

## 104: Why does the modal close path wait for animations and then remove the element by hand?

The close code uses `getAnimations()` and `Promise.allSettled()` to wait for the leave animation before it removes the element. The source comments say that under zoneless change detection with `provideAnimations`, the Angular animation engine can queue the removal and never flush it. Taiga then removes the element directly. If you use a custom dialog container with its own animations, follow the same pattern and test with zoneless enabled.

## 105: Does Taiga UI v5 still need the Angular animations package?

No. The v5 core peer list has `@angular/core`, `@angular/common`, `@angular/forms`, `@angular/router`, `@angular/platform-browser`, `rxjs`, the `@ng-web-apis` packages, `@taiga-ui/polymorpheus` and `@taiga-ui/event-plugins`. `@angular/animations` is not in that list. You can still use `provideAnimations()` for your own code, but Taiga's own transitions do not depend on it.

## 106: How do Taiga components take inputs in v5?

Most Taiga components use signal inputs created with `input()`, for example `tuiDialogOptions` on the dialog directive, and the textfield reads its options as signals. Signal inputs are read by calling them, such as `this.size()`. They also work with zoneless change detection, because the component updates when the signal changes.

## 107: How does the textfield options token inherit values from a parent?

`tuiTextfieldOptionsProvider` injects `TUI_TEXTFIELD_OPTIONS` with `Optional`, `SkipSelf` and the token itself. Each level starts from the signals of its parent, then applies its own values. A child textfield therefore sees the app-wide size unless one of its ancestors overrides it.

```ts
import { Component } from "@angular/core";
import {
  TuiInput,
  TuiLabel,
  TuiTextfield,
  tuiTextfieldOptionsProvider,
} from "@taiga-ui/core";

@Component({
  selector: "app-compact-panel",
  imports: [TuiInput, TuiLabel, TuiTextfield],
  providers: [tuiTextfieldOptionsProvider({ size: "s" })],
  template: `
    <tui-textfield>
      <label tuiLabel>Code</label>
      <input tuiInput />
    </tui-textfield>
  `,
})
export class CompactPanelComponent {}
```

## 108: How does Taiga avoid touching window and storage directly?

Taiga reads the browser objects through tokens from `@ng-web-apis`, such as `WA_WINDOW` and `WA_LOCAL_STORAGE`. The dark mode token uses them to read `matchMedia` and the saved theme. This lets the library run where those globals are missing, and lets you replace them in tests or in server rendering.

## 109: How do you make the dark mode token work during server rendering?

The dark mode token calls `matchMedia` and reads local storage when it is created, so a server render needs an answer for both. Provide the `@ng-web-apis` platform tokens with fake or server values, and set the mode explicitly with `provideTaiga({ mode })` so the first render matches the client. Check the SSR section of the Taiga docs for the version you use, because the exact setup depends on your server.

## 110: Why do many Taiga components use OnPush change detection?

The textfield component is `OnPush`, as shown in its component metadata. Change detection then runs only when an input signal changes, a template event fires or an async pipe emits. This keeps large forms cheap, and it matches the signal-based inputs.

## 111: What does ViewEncapsulation.None mean for Taiga's styles?

Some Taiga components use `ViewEncapsulation.None`, so their styles are global CSS, not scoped to the component. The selectors include the component tag name and the `data-tui-version` attribute, which keeps them specific. Do not expect to style the inside of a Taiga component with a component-scoped selector of your own.

## 112: How is Taiga UI tree-shaken, and how do you keep the bundle small?

Each package is split into entry points, such as `@taiga-ui/core/components` and `@taiga-ui/core/portals`, and the root index re-exports them. Bundlers can drop the parts you do not import. Import only the components your templates use, and avoid importing the legacy package in new code.

```ts
import { TuiButton } from "@taiga-ui/core";
import { TuiInputDate } from "@taiga-ui/kit";
```

## 113: What does the TuiIcon component do with the icon resolver?

`TuiIcon` takes an icon name and asks the icon resolver for the URL. The default resolver is created from `TUI_ASSETS_PATH`, and it maps `@tui.name` to an SVG file. Each icon is one HTTP request, so for an app with many icons, serve the icon folder with caching and consider a custom resolver that points to a sprite.

## 114: How does Taiga treat string content in dialogs and dropdowns?

Strings are rendered as text, not as HTML. The `polymorpheusOutlet` directive writes a string value into the view with text interpolation, so markup inside the string is shown as plain characters. Use a template when you need HTML, and sanitize any user input that goes into a template.

## 115: What is the risk of passing user input as a template context to a Taiga dialog?

The context values are plain data, so the risk is in the template you write, not in Taiga's rendering. If a template binds user content with `[innerHTML]`, the usual Angular sanitizer rules apply. Keep user data in interpolations and let Angular escape it.

## 116: How do Taiga hints help screen reader users?

The `tuiHintDescribe` attribute connects the hint text to the host element as its accessible description. Without it, the hint is visual only, so a control with no visible text gets no description. Give every icon-only button a label, and use the hint as extra detail.

## 117: How does Taiga handle focus inside portals?

Taiga uses active zones, and the textfield listens to the `tuiActiveZoneChange` event to mark the control as touched when focus leaves its zone. This means a dropdown or hint that opens from the field does not count as leaving the field. Keep the focus order of your own forms in mind when you add a portal, because focus moves into the portal content.

## 118: How does Taiga support reduced motion and font scaling?

The `TUI_REDUCED_MOTION` token tells Taiga when the user asks for less motion, and `provideTaiga()` then sets smooth scrolling to `auto`. The `fontScaling` option, which defaults to `true`, lets text follow the operating system text size on supported devices. Test both settings, because a layout that fits at one text size may clip at a larger one.

```ts
import { ApplicationConfig } from "@angular/core";
import { provideTaiga } from "@taiga-ui/core";

export const appConfig: ApplicationConfig = {
  providers: [provideTaiga({ fontScaling: false })],
};
```

## 119: What is the apis option in provideTaiga(), and why does it matter?

The `apis` option controls experimental APIs. It defaults to `stable`, and `apis.all` enables all experimental APIs. The `apis.liquidGlass` flag turns on the liquid glass effect and is off by default. Keep the default in production unless you accept that experimental APIs can change between minor versions.

```ts
import { ApplicationConfig } from "@angular/core";
import { provideTaiga } from "@taiga-ui/core";

export const appConfig: ApplicationConfig = {
  providers: [
    provideTaiga({
      apis: "stable",
      fontScaling: true,
      scrollbars: "custom",
    }),
  ],
};
```

## 120: What does the scrollbars option change?

The `scrollbars` option accepts `'custom'` or `'native'`. With the default `'custom'`, `provideTaiga()` replaces the native scrollbar of the document with Taiga's scrollbar. Set `'native'` when a full page must keep the browser scrollbar, and test the layout in both modes, because the custom scrollbar changes the scroll container.

## 121: How do you run a v4 to v5 migration?

Taiga ships an `updateToV5` schematic in the `@taiga-ui/cdk` package, registered in its `migration.json`. Run the Angular update command for the Taiga packages so the schematic can rewrite imports and APIs. Then install the v5 packages at the same version, and run your tests. The Taiga v5 migration guide lists the manual steps that the schematic does not cover.

## 122: Why must all Taiga packages share the same version?

`@taiga-ui/core` lists `@taiga-ui/cdk`, `@taiga-ui/i18n` and `@taiga-ui/styles` as peers pinned to the exact version `5.38.0`. A mismatch leaves the CSS and the component code out of step, and the tokens may not match. Keep every `@taiga-ui` package on one version in `package.json`.

```json
{
  "dependencies": {
    "@taiga-ui/cdk": "5.38.0",
    "@taiga-ui/core": "5.38.0",
    "@taiga-ui/i18n": "5.38.0",
    "@taiga-ui/icons": "5.38.0",
    "@taiga-ui/kit": "5.38.0",
    "@taiga-ui/styles": "5.38.0"
  }
}
```

## 123: How should you use the legacy package during a migration?

The legacy package holds the older carousel, dialog, mobile dialog and PDF viewer components, so the app can keep running while you move code. Import legacy components only where they are still in use, and replace them one feature at a time. Remove the legacy package once no template imports it.

## 124: What changes when you move from NgModule imports to standalone imports in Taiga?

Taiga components are standalone, so the older NgModule imports are replaced by an `imports` array on each component. In a v4 app that used NgModules, you import the components where they are used, or keep a shared barrel file for the app. Test each route after the move, because a missing import shows as an unknown element at runtime.

## 125: How do you test a custom dialog that closes when the app navigates away?

By default, `TUI_DIALOGS_CLOSE` is driven by router `ActivationStart` events. In the test, provide the token with a `Subject` and emit on it to close open dialogs without a navigation. The dialog component listens to that token and to `TuiDialogCloseService`, and it completes the context when an event arrives. Assert that your component handles the result, or the cancel path, the same way in both cases.

```ts
import { TestBed } from "@angular/core/testing";
import { Subject } from "rxjs";
import { TUI_DIALOGS_CLOSE, provideTaiga } from "@taiga-ui/core";

const closeDialogs$ = new Subject<true>();

TestBed.configureTestingModule({
  providers: [
    provideTaiga(),
    { provide: TUI_DIALOGS_CLOSE, useValue: closeDialogs$ },
  ],
});

// In a test:
closeDialogs$.next(true);
```

## 126: How do you ask for a yes or no confirmation before a delete action?

Open a dialog with a string or template as the content, and pass `boolean` as the result type. The button inside the dialog calls `completeWith(true)` or `completeWith(false)`, and the opener reads the value from the observable. Use `dismissible: false` if the user must choose a button and cannot close the dialog with the backdrop or Escape.

```ts
this.dialogs
  .open<boolean>("This cannot be undone.", {
    label: "Delete item?",
    dismissible: false,
  })
  .subscribe((confirmed) => {
    if (confirmed) {
      this.delete();
    }
  });
```

## 127: What does required do in a dialog, and how does it differ from dismissible?

`dismissible` controls whether the backdrop click and the Escape key can close the dialog. `required` goes further: when the dialog tries to close, the context calls `error()` on the observable with a required error, so the opener must handle the error path. Use `required: true` for a step that the user must finish, such as accepting terms before continuing.

```ts
this.dialogs
  .open<boolean>(TermsComponent, { required: true, label: "Terms" })
  .subscribe({
    next: (accepted) => this.accepted.set(accepted),
    error: () => this.accepted.set(false),
  });
```

## 128: How do you stop a dialog from closing when the user clicks the close button?

Set `closable: false` in the options, which hides the close button. Keep `dismissible: false` too if backdrop clicks should not close it. The user then needs a button inside the content to finish, and that button calls `completeWith()`.

## 129: Can a dialog open another dialog?

Yes. A dialog can inject `TuiDialogService` and open a second dialog, and the second one stacks on top of the first. Each modal sets `inert` on the root sibling while it is open, and the attribute is removed when the modal closes. Test the close order, because the outer dialog must still be able to receive its result.

## 130: How do you show a notification for every failed HTTP request?

Add an interceptor that catches errors and opens a notification with the negative appearance. Keep the interceptor thin, and skip the message for requests that the caller handles on its own. The `TuiNotificationService` queue limits how many messages show at once.

```ts
import { HttpErrorResponse, HttpInterceptorFn } from "@angular/common/http";
import { inject } from "@angular/core";
import { catchError, throwError } from "rxjs";
import { TuiNotificationService } from "@taiga-ui/core";

export const errorInterceptor: HttpInterceptorFn = (req, next) => {
  const notifications = inject(TuiNotificationService);

  return next(req).pipe(
    catchError((error: HttpErrorResponse) => {
      notifications
        .open(`Request failed with status ${error.status}.`, {
          label: "Network error",
          appearance: "negative",
        })
        .subscribe();

      return throwError(() => error);
    }),
  );
};
```

## 131: How do you move all notifications to the bottom start corner?

Provide `tuiNotificationOptionsProvider` in the app config with `block` and `inline` values. The default is `block: 'start'` and `inline: 'end'`, so changing both moves the stack. Set the options per call to move only one message.

```ts
import { ApplicationConfig } from "@angular/core";
import { provideTaiga, tuiNotificationOptionsProvider } from "@taiga-ui/core";

export const appConfig: ApplicationConfig = {
  providers: [
    provideTaiga(),
    tuiNotificationOptionsProvider({ block: "end", inline: "start" }),
  ],
};
```

## 132: How do you open a dropdown on hover instead of on click?

Add the `tuiDropdownHover` attribute next to `tuiDropdown` on the host. The panel then opens when the pointer enters the host, and closes when the pointer leaves. Use hover for menus that are only a shortcut, and keep a click path for touch users.

```html
<button type="button" tuiButton tuiDropdownHover [tuiDropdown]="menu">
  Account
</button>
```

## 133: How do you keep a dropdown visible when its host is inside a scroll container?

Use the fixed positioning behavior. The textfield uses the `TuiDropdownFixed` host directive, which keeps the panel attached to the viewport, not to the scrolled parent. Without it, a panel can be clipped by an `overflow: hidden` ancestor.

## 134: How do you show a hint only when a label is truncated?

Use the `tuiHintOverflow` directive on the element with the clipped text. Its name and selector point to this use, so check its behavior in your version's docs before you rely on it. Pair it with a truncated text style, so the full text is available on hover.

## 135: How do you control a hint from your own state instead of hover?

Use the `tuiHintManual` attribute with `tuiHint`. The `tuiHintManual` selector switches the hint away from its default hover trigger, and your component decides when it shows. Confirm the input that controls visibility in your version before you bind it. Use it for a tour or a guided step where the hint must appear at a specific time.

## 136: How do you change the dark mode from a button?

Inject `TUI_DARK_MODE` and call the signal to read the current value. Set the new value through the token's setter, and Taiga saves the choice in local storage under the dark mode key. The token value is `true` for dark mode and `false` for light mode.

```ts
import { Component, inject } from "@angular/core";
import { TuiButton, TUI_DARK_MODE } from "@taiga-ui/core";

@Component({
  selector: "app-theme-toggle",
  imports: [TuiButton],
  template: `
    <button type="button" tuiButton (click)="toggle()">
      {{ darkMode() ? "Light mode" : "Dark mode" }}
    </button>
  `,
})
export class ThemeToggleComponent {
  protected readonly darkMode = inject(TUI_DARK_MODE);

  protected toggle(): void {
    this.darkMode.set(!this.darkMode());
  }
}
```

## 137: How do you change Taiga's theme colors at build time instead of at runtime?

Import the `@taiga-ui/styles` theme sources from your own Less or SCSS entry file, and set your variables before the import. The styles package ships `theme`, `variables`, `mixins` and `utils` folders, so the variables are defined there and you can override them in your entry file. Keep the override file small, and test the light and dark themes after each change.

## 138: How do you add a custom Maskito mask to a Taiga text input?

Install the Maskito Angular package and add the `maskito` directive with a mask options object to the input. Taiga's kit directives use the `[tuiUnmaskHandler]` attribute to pass the unmasked value to the form control. For your own mask, do the same: the displayed value has separators, and the control gets the raw value.

## 139: How do you change the default date format for every date input?

Provide `tuiDateFormatProvider` in the app config with your format value. Every date input reads the `TUI_DATE_FORMAT` token, so the change applies to the date, date range and date time inputs that use it. Check the value type in the date package before you write the provider, because it depends on the format class your version uses.

## 140: How do you change the number format for every number input?

Provide `tuiNumberFormatProvider` in the app config. The number input reads the `TUI_NUMBER_FORMAT` token for the decimal and group separators. Use the same locale across the app so amounts and inputs match.

## 141: How do you set the list of countries for the phone input?

The international phone input reads the `TUI_COUNTRIES` token. Provide a list of country codes and names in the app config to limit the choices, for example to the markets where you sell. Use `TuiSortCountriesPipe` if you need the list sorted by name in the current language.

## 142: How do you build your own overlay on top of the CDK portal?

Extend `TuiPortal` from `@taiga-ui/cdk`, set the `component` and `options` properties, and call `open()`. The base class wraps the content in a `PolymorpheusComponent`, adds the component to the popup service and returns an observable. This is the same pattern that `TuiDialogService` and `TuiNotificationService` use.

```ts
import { Injectable, inject } from "@angular/core";
import { TuiPortal } from "@taiga-ui/cdk/portals";
import { TuiPopupService } from "@taiga-ui/core/portals/popup";
import { MyOverlayComponent } from "./my-overlay.component";

@Injectable({ providedIn: "root" })
export class MyOverlayService extends TuiPortal {
  constructor() {
    super(inject(TuiPopupService));
    this.component = MyOverlayComponent;
  }
}
```

The `TuiPortal` base class has a `component` property that your subclass sets, as `TuiModalService` does in the Taiga source. Check the generic types in your version before you add type parameters.

## 143: What is TuiPopupService and when do you use it directly?

`TuiPopupService` is the low-level service that adds a component to the popup layer under `tui-root`. Taiga's dialog, notification and dropdown services call it for you. Use it directly only when you build a new kind of portal, because you then own the removal and the z-order of the popup.

## 144: How do you close every open dialog when the user signs out?

By default, `TUI_DIALOGS_CLOSE` emits on every router `ActivationStart` event, so dialogs close when the user navigates. For sign-out, provide the token with your own `Subject` and emit on it. Each open dialog then completes its context, the same as a navigation.

```ts
import { ApplicationConfig } from "@angular/core";
import { TUI_DIALOGS_CLOSE, provideTaiga } from "@taiga-ui/core";
import { Subject } from "rxjs";

export const closeAllDialogs$ = new Subject<true>();

export const appConfig: ApplicationConfig = {
  providers: [
    provideTaiga(),
    { provide: TUI_DIALOGS_CLOSE, useValue: closeAllDialogs$ },
  ],
};
```

Then call `closeAllDialogs$.next(true)` from your sign-out code. Keep a single provider, because a second provider replaces the router default for the whole app.

## 145: How do you use the confirm service for a standard yes or no prompt?

Use `TuiConfirmService` from Taiga UI for the prompt. Taiga defines the confirm options in the `TUI_CONFIRM_OPTIONS` token and the button words in the `TUI_CONFIRM_WORDS` token. Read the default values in your version, then override them through those tokens to keep the wording consistent across the app.

## 146: How do you make a Taiga dropdown accessible for keyboard users?

Taiga's dropdown code includes the `tuiDropdownA11y` directive, which carries the accessibility behavior of the panel. Keep the trigger a real button, give it visible text or a label, and put the menu items in the template as `tuiOption` buttons so they can be tabbed to. Test with the keyboard only, because the open, close and move actions depend on the focus order.

## 147: How do you keep the labels of a form readable in other languages?

Install the i18n package and provide the language token for each language you support. Labels in your own templates still need translation through your own i18n setup, because the i18n package only covers Taiga's built-in texts. Leave room for longer words, because German and Russian labels are often longer than English labels.

## 148: What should you check before you choose Taiga UI for a large enterprise app?

Check the peer Angular range, the license (Apache-2.0), the release cadence on the npm and GitHub pages, and the set of components your screens need. Confirm the form inputs you depend on, such as date range, phone and combo box, because those are the hardest to replace later. Run a small spike on your main form and your dialog flow before you commit.

## 149: What is the biggest risk when you upgrade Taiga UI across a major version?

The biggest risk is that the components look right but their behavior changed, such as the default dialog size, the notification placement or the textfield size. Run the schematic, then compare each screen before and after the upgrade. Pin every `@taiga-ui` package to the same version, and read the changelog for the components you use.

## 150: How would you explain the Taiga UI package layers to a new team member?

Start with `@taiga-ui/cdk` as the base with portals and utilities, then `@taiga-ui/core` with the everyday components, and `@taiga-ui/kit` with the richer inputs. Add `@taiga-ui/layout` for app shells, `@taiga-ui/icons` and `@taiga-ui/styles` for visuals, and `@taiga-ui/i18n` for translated texts. Keep `@taiga-ui/legacy` out of new code, and wire everything with `provideTaiga()` in the app config.
