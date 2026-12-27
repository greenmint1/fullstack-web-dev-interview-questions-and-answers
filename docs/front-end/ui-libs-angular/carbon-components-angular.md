# Carbon Components Angular Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 Carbon Components Angular interview questions with answers: 50 easy, 50 moderate and 50 advanced. The answers target `carbon-components-angular` 6.0.1, which is built for Angular 20 to 22, and `@carbon/styles` 1.x (the Carbon v11 Sass package). Code examples use TypeScript and HTML with standalone components and the Angular control flow syntax.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Carbon Components Angular?](#1-what-is-carbon-components-angular)
- [2: Which packages do you install to use Carbon Components Angular?](#2-which-packages-do-you-install-to-use-carbon-components-angular)
- [3: Which Angular versions does Carbon Components Angular 6 support?](#3-which-angular-versions-does-carbon-components-angular-6-support)
- [4: How do you set up Carbon styles in a new Angular project?](#4-how-do-you-set-up-carbon-styles-in-a-new-angular-project)
- [5: Why does the Carbon setup need a module.d.ts file?](#5-why-does-the-carbon-setup-need-a-moduledts-file)
- [6: Are Carbon Components Angular components standalone in version 6?](#6-are-carbon-components-angular-components-standalone-in-version-6)
- [7: How do you use a standalone Carbon component in a component?](#7-how-do-you-use-a-standalone-carbon-component-in-a-component)
- [8: What are the cds- and ibm- selector prefixes?](#8-what-are-the-cds--and-ibm--selector-prefixes)
- [9: How do you import a component through its NgModule?](#9-how-do-you-import-a-component-through-its-ngmodule)
- [10: What does cdsTheme do on a container?](#10-what-does-cdstheme-do-on-a-container)
- [11: What is the difference between the white, g10, g90 and g100 themes?](#11-what-is-the-difference-between-the-white-g10-g90-and-g100-themes)
- [12: What does cdsLayer do?](#12-what-does-cdslayer-do)
- [13: How does the Carbon grid work in Angular?](#13-how-does-the-carbon-grid-work-in-angular)
- [14: What is the default grid layout in @carbon/styles 1.x?](#14-what-is-the-default-grid-layout-in-carbonstyles-1x)
- [15: How do you show an icon with cdsIcon?](#15-how-do-you-show-an-icon-with-cdsicon)
- [16: What accessibility inputs does cdsIcon take?](#16-what-accessibility-inputs-does-cdsicon-take)
- [17: What does IconService do?](#17-what-does-iconservice-do)
- [18: How do you register a custom icon with IconService?](#18-how-do-you-register-a-custom-icon-with-iconservice)
- [19: What does cds-search render?](#19-what-does-cds-search-render)
- [20: How do you show a notification in Carbon Components Angular?](#20-how-do-you-show-a-notification-in-carbon-components-angular)
- [21: Which notification types does Carbon Components Angular support?](#21-which-notification-types-does-carbon-components-angular-support)
- [22: What is the difference between an inline notification, a toast and an actionable notification?](#22-what-is-the-difference-between-an-inline-notification-a-toast-and-an-actionable-notification)
- [23: How do you show a Carbon pagination control?](#23-how-do-you-show-a-carbon-pagination-control)
- [24: How do you open a Carbon modal dialog?](#24-how-do-you-open-a-carbon-modal-dialog)
- [25: What do cds-modal-header, cds-modal-content and cds-modal-footer do?](#25-what-do-cds-modal-header-cds-modal-content-and-cds-modal-footer-do)
- [26: What is cds-placeholder for?](#26-what-is-cds-placeholder-for)
- [27: How do you open a dialog with cds-dialog?](#27-how-do-you-open-a-dialog-with-cds-dialog)
- [28: How do you build tabs with Carbon Components Angular?](#28-how-do-you-build-tabs-with-carbon-components-angular)
- [29: What is the Carbon cds-tag component?](#29-what-is-the-carbon-cds-tag-component)
- [30: How do you use a checkbox group with cds-checkbox?](#30-how-do-you-use-a-checkbox-group-with-cds-checkbox)
- [31: How do you group radio buttons with cds-radio-group?](#31-how-do-you-group-radio-buttons-with-cds-radio-group)
- [32: When do you use the cds-toggle component?](#32-when-do-you-use-the-cds-toggle-component)
- [33: What is the difference between cds-loading and cds-inline-loading?](#33-what-is-the-difference-between-cds-loading-and-cds-inline-loading)
- [34: How do you show a loading placeholder with skeleton components?](#34-how-do-you-show-a-loading-placeholder-with-skeleton-components)
- [35: How do you build breadcrumbs with cds-breadcrumb?](#35-how-do-you-build-breadcrumbs-with-cds-breadcrumb)
- [36: What is cds-accordion used for?](#36-what-is-cds-accordion-used-for)
- [37: How do you show progress with cds-progress-bar?](#37-how-do-you-show-progress-with-cds-progress-bar)
- [38: What is the difference between cds-select and cds-dropdown?](#38-what-is-the-difference-between-cds-select-and-cds-dropdown)
- [39: What is cds-combo-box for?](#39-what-is-cds-combo-box-for)
- [40: How do you add a date picker with cds-date-picker?](#40-how-do-you-add-a-date-picker-with-cds-date-picker)
- [41: What does cds-number do?](#41-what-does-cds-number-do)
- [42: What is the Carbon cds-slider used for?](#42-what-is-the-carbon-cds-slider-used-for)
- [43: How do you show a tooltip with cds-tooltip?](#43-how-do-you-show-a-tooltip-with-cds-tooltip)
- [44: What is cds-toggletip and how does it differ from a tooltip?](#44-what-is-cds-toggletip-and-how-does-it-differ-from-a-tooltip)
- [45: What does cds-code-snippet render?](#45-what-does-cds-code-snippet-render)
- [46: What is the cds-content-switcher component?](#46-what-is-the-cds-content-switcher-component)
- [47: What is cds-structured-list for?](#47-what-is-cds-structured-list-for)
- [48: What are the Carbon tile components?](#48-what-are-the-carbon-tile-components)
- [49: What does cds-file-uploader do?](#49-what-does-cds-file-uploader-do)
- [50: What are the main pieces of the Carbon UI shell?](#50-what-are-the-main-pieces-of-the-carbon-ui-shell)

### Moderate Questions (51-100)

- [51: How does TableModel hold the data for a cds-table?](#51-how-does-tablemodel-hold-the-data-for-a-cds-table)
- [52: How do you render custom content in a table cell?](#52-how-do-you-render-custom-content-in-a-table-cell)
- [53: How does sorting work on a Carbon table?](#53-how-does-sorting-work-on-a-carbon-table)
- [54: How do you turn on row selection in a Carbon table?](#54-how-do-you-turn-on-row-selection-in-a-carbon-table)
- [55: How do you make expandable rows in a Carbon table?](#55-how-do-you-make-expandable-rows-in-a-carbon-table)
- [56: How do you connect pagination to a TableModel?](#56-how-do-you-connect-pagination-to-a-tablemodel)
- [57: How do you handle server-side paging with TableModel?](#57-how-do-you-handle-server-side-paging-with-tablemodel)
- [58: How do you add a search field and actions above a Carbon table?](#58-how-do-you-add-a-search-field-and-actions-above-a-carbon-table)
- [59: What is the isDataGrid input on the table for?](#59-what-is-the-isdatagrid-input-on-the-table-for)
- [60: How do you add, remove and move columns on a table model?](#60-how-do-you-add-remove-and-move-columns-on-a-table-model)
- [61: How do you read the selected rows from a table model?](#61-how-do-you-read-the-selected-rows-from-a-table-model)
- [62: How do you bind cds-number with reactive forms?](#62-how-do-you-bind-cds-number-with-reactive-forms)
- [63: How do you use ModalService.show to open an alert modal?](#63-how-do-you-use-modalserviceshow-to-open-an-alert-modal)
- [64: Why does AlertModalData.content need care?](#64-why-does-alertmodaldatacontent-need-care)
- [65: How do you open your own component in a modal?](#65-how-do-you-open-your-own-component-in-a-modal)
- [66: How do you use the placeholder service in a lazy-loaded feature?](#66-how-do-you-use-the-placeholder-service-in-a-lazy-loaded-feature)
- [67: What options does showNotification take?](#67-what-options-does-shownotification-take)
- [68: How do you add buttons to an actionable notification?](#68-how-do-you-add-buttons-to-an-actionable-notification)
- [69: How do you set the language of Carbon text?](#69-how-do-you-set-the-language-of-carbon-text)
- [70: How do you override one Carbon label without changing the whole language?](#70-how-do-you-override-one-carbon-label-without-changing-the-whole-language)
- [71: What does IconService.configure do?](#71-what-does-iconserviceconfigure-do)
- [72: What errors does the icon system throw for a missing icon?](#72-what-errors-does-the-icon-system-throw-for-a-missing-icon)
- [73: How do you switch a whole app between the light and dark themes?](#73-how-do-you-switch-a-whole-app-between-the-light-and-dark-themes)
- [74: How do you customize the Carbon theme in Sass?](#74-how-do-you-customize-the-carbon-theme-in-sass)
- [75: Why do the README examples remove the tilde from $font-path?](#75-why-do-the-readme-examples-remove-the-tilde-from-font-path)
- [76: How do you set up a TestBed test for a component that uses Carbon components?](#76-how-do-you-set-up-a-testbed-test-for-a-component-that-uses-carbon-components)
- [77: How do you test code that opens a modal through ModalService?](#77-how-do-you-test-code-that-opens-a-modal-through-modalservice)
- [78: How do you test that a notification was shown?](#78-how-do-you-test-that-a-notification-was-shown)
- [79: How do you test translated text from I18n?](#79-how-do-you-test-translated-text-from-i18n)
- [80: How do you give a Carbon table an accessible name?](#80-how-do-you-give-a-carbon-table-an-accessible-name)
- [81: How do you label a Carbon modal for screen readers?](#81-how-do-you-label-a-carbon-modal-for-screen-readers)
- [82: What accessibility inputs does the side navigation have?](#82-what-accessibility-inputs-does-the-side-navigation-have)
- [83: How do you make side navigation items use the router?](#83-how-do-you-make-side-navigation-items-use-the-router)
- [84: How do you show the mobile menu button?](#84-how-do-you-show-the-mobile-menu-button)
- [85: How do header menus differ from header navigation?](#85-how-do-header-menus-differ-from-header-navigation)
- [86: When do you use DialogService and when do you use ModalService?](#86-when-do-you-use-dialogservice-and-when-do-you-use-modalservice)
- [87: When do you use cds-toggletip and when do you use cds-tooltip?](#87-when-do-you-use-cds-toggletip-and-when-do-you-use-cds-tooltip)
- [88: Why do Carbon layers matter when you nest components?](#88-why-do-carbon-layers-matter-when-you-nest-components)
- [89: What does the $css--reset Sass option do?](#89-what-does-the-css--reset-sass-option-do)
- [90: What does the $prefix Sass option change?](#90-what-does-the-prefix-sass-option-change)
- [91: What are the Carbon feature flags in Sass?](#91-what-are-the-carbon-feature-flags-in-sass)
- [92: How do Carbon components work with OnPush change detection?](#92-how-do-carbon-components-work-with-onpush-change-detection)
- [93: How do you add row actions to a Carbon table?](#93-how-do-you-add-row-actions-to-a-carbon-table)
- [94: What is a context menu in Carbon Components Angular?](#94-what-is-a-context-menu-in-carbon-components-angular)
- [95: When do you use cds-menu-button and cds-combo-button?](#95-when-do-you-use-cds-menu-button-and-cds-combo-button)
- [96: How do you show a tree of items with Carbon?](#96-how-do-you-show-a-tree-of-items-with-carbon)
- [97: What is the cds-ai-label component?](#97-what-is-the-cds-ai-label-component)
- [98: How do you show validation errors for a cds-number in a form?](#98-how-do-you-show-validation-errors-for-a-cds-number-in-a-form)
- [99: How does a table update after you change one row?](#99-how-does-a-table-update-after-you-change-one-row)
- [100: How do you choose between pagination and lazy loading in a Carbon table?](#100-how-do-you-choose-between-pagination-and-lazy-loading-in-a-carbon-table)

### Advanced Questions (101-150)

- [101: What changed when Carbon Components Angular moved to standalone components?](#101-what-changed-when-carbon-components-angular-moved-to-standalone-components)
- [102: What happened to the Event, i18n and icon service providers in v6?](#102-what-happened-to-the-event-i18n-and-icon-service-providers-in-v6)
- [103: What is a safe upgrade path from v5 to v6?](#103-what-is-a-safe-upgrade-path-from-v5-to-v6)
- [104: How do you migrate ibm- selectors to cds- selectors?](#104-how-do-you-migrate-ibm--selectors-to-cds--selectors)
- [105: What changes in the Sass build when you move from carbon-components to @carbon/styles?](#105-what-changes-in-the-sass-build-when-you-move-from-carbon-components-to-carbonstyles)
- [106: Why do Sass variables like $ibm-blue-60 stop working in v11?](#106-why-do-sass-variables-like-ibm-blue-60-stop-working-in-v11)
- [107: Which config options were removed in v11?](#107-which-config-options-were-removed-in-v11)
- [108: How does the grid default change affect an existing layout?](#108-how-does-the-grid-default-change-affect-an-existing-layout)
- [109: What is the scss/compat entry point for?](#109-what-is-the-scsscompat-entry-point-for)
- [110: How do v10 class names compare with the v11 names?](#110-how-do-v10-class-names-compare-with-the-v11-names)
- [111: How do you keep the bundle small with Carbon Components Angular?](#111-how-do-you-keep-the-bundle-small-with-carbon-components-angular)
- [112: How do you keep a large table fast?](#112-how-do-you-keep-a-large-table-fast)
- [113: What does the icon cache do for performance?](#113-what-does-the-icon-cache-do-for-performance)
- [114: Is Carbon Components Angular safe to use in server-side rendering?](#114-is-carbon-components-angular-safe-to-use-in-server-side-rendering)
- [115: How do you guard browser-only Carbon code with DocumentService?](#115-how-do-you-guard-browser-only-carbon-code-with-documentservice)
- [116: Why is rendering cell content with templates safer than building HTML strings?](#116-why-is-rendering-cell-content-with-templates-safer-than-building-html-strings)
- [117: What focus behavior should you check when a Carbon modal opens?](#117-what-focus-behavior-should-you-check-when-a-carbon-modal-opens)
- [118: How do you make a Carbon table usable with a screen reader?](#118-how-do-you-make-a-carbon-table-usable-with-a-screen-reader)
- [119: How do you check color contrast with Carbon themes?](#119-how-do-you-check-color-contrast-with-carbon-themes)
- [120: How do you wrap Carbon components in your own design system layer?](#120-how-do-you-wrap-carbon-components-in-your-own-design-system-layer)
- [121: Where should the root cdsTheme live in an app?](#121-where-should-the-root-cdstheme-live-in-an-app)
- [122: How does ThemeDirective use layers internally?](#122-how-does-themedirective-use-layers-internally)
- [123: How do you test table sorting without rendering the DOM?](#123-how-do-you-test-table-sorting-without-rendering-the-dom)
- [124: How do you change the sort order of a TableModel for a custom type?](#124-how-do-you-change-the-sort-order-of-a-tablemodel-for-a-custom-type)
- [125: How do you handle a table with fifty thousand rows?](#125-how-do-you-handle-a-table-with-fifty-thousand-rows)
- [126: How do you build an inline edit in a table cell?](#126-how-do-you-build-an-inline-edit-in-a-table-cell)
- [127: How do you show a multi-step flow with Carbon?](#127-how-do-you-show-a-multi-step-flow-with-carbon)
- [128: How do you show HTTP errors as Carbon notifications?](#128-how-do-you-show-http-errors-as-carbon-notifications)
- [129: How do you build a theme switch that follows the system setting?](#129-how-do-you-build-a-theme-switch-that-follows-the-system-setting)
- [130: How does PlaceholderService track where to render components?](#130-how-does-placeholderservice-track-where-to-render-components)
- [131: Why is BaseModalService.modalList a static field?](#131-why-is-basemodalservicemodallist-a-static-field)
- [132: How do you customize how a TableModel sorts values?](#132-how-do-you-customize-how-a-tablemodel-sorts-values)
- [133: How does the table keyboard navigation depend on the adapter?](#133-how-does-the-table-keyboard-navigation-depend-on-the-adapter)
- [134: How does the notification service pick a timeout for a smart notification?](#134-how-does-the-notification-service-pick-a-timeout-for-a-smart-notification)
- [135: Why can a nested layer look wrong after a theme change?](#135-why-can-a-nested-layer-look-wrong-after-a-theme-change)
- [136: What should you check before you accept icon descriptors from an API?](#136-what-should-you-check-before-you-accept-icon-descriptors-from-an-api)
- [137: How do you handle a peer dependency conflict after an Angular upgrade?](#137-how-do-you-handle-a-peer-dependency-conflict-after-an-angular-upgrade)
- [138: How do you move from an old Carbon Angular version to v6?](#138-how-do-you-move-from-an-old-carbon-angular-version-to-v6)
- [139: What changes when an app used the old carbon-components Sass package?](#139-what-changes-when-an-app-used-the-old-carbon-components-sass-package)
- [140: Which @carbon/styles version should a v6 app use?](#140-which-carbonstyles-version-should-a-v6-app-use)
- [141: Is Carbon Components Angular still actively maintained?](#141-is-carbon-components-angular-still-actively-maintained)
- [142: Does Carbon Components Angular keep up with the latest Angular releases?](#142-does-carbon-components-angular-keep-up-with-the-latest-angular-releases)
- [143: When should a team choose Carbon Components Angular over Angular Material?](#143-when-should-a-team-choose-carbon-components-angular-over-angular-material)
- [144: How does Carbon Components Angular compare with @carbon/react?](#144-how-does-carbon-components-angular-compare-with-carbonreact)
- [145: How do you audit a Carbon Angular page for accessibility?](#145-how-do-you-audit-a-carbon-angular-page-for-accessibility)
- [146: How do you keep a large Carbon form responsive?](#146-how-do-you-keep-a-large-carbon-form-responsive)
- [147: How do you move a Bootstrap page to Carbon?](#147-how-do-you-move-a-bootstrap-page-to-carbon)
- [148: How do you run two design systems on one page without style conflicts?](#148-how-do-you-run-two-design-systems-on-one-page-without-style-conflicts)
- [149: A Carbon component does not render. What do you check first?](#149-a-carbon-component-does-not-render-what-do-you-check-first)
- [150: What do you check before you ship a Carbon Components Angular release?](#150-what-do-you-check-before-you-ship-a-carbon-components-angular-release)

---

# Easy Questions (1-50)

## 1: What is Carbon Components Angular?

It is the Angular implementation of the IBM Carbon Design System. The package `carbon-components-angular` gives you Angular components such as `cds-table`, `cds-modal`, `cds-tag` and `cds-header`, and the matching Sass comes from `@carbon/styles`. The components use Carbon class names and design tokens, so an app that uses them looks like other Carbon products. The project is maintained by IBM and the Carbon team, and it is released on npm and GitHub.

## 2: Which packages do you install to use Carbon Components Angular?

Install the component package and the styles package. The README also suggests the icon package, which you need for `cdsIcon`.

```bash
npm i --save carbon-components-angular @carbon/styles @carbon/icons
```

The package has `@carbon/styles` as a peer dependency at `^1.97.0`, so the styles version must match that range or newer.

## 3: Which Angular versions does Carbon Components Angular 6 support?

Version 6.0.1 lists `@angular/common`, `@angular/core`, `@angular/forms` and `@angular/router` as peer dependencies at `^20.0.0 || ^21.0.0 || ^22.0.0`. It also needs `rxjs` 7.4 or newer. The README matrix lists Angular 14 to 22 for the v5 line, so check the matrix before you upgrade an old app. The v6 release notes say Node was bumped to v22.

## 4: How do you set up Carbon styles in a new Angular project?

Import the Carbon config first, then the styles, then apply the theme to the root element. The config sets Sass options such as `$use-flexbox-grid` and `$font-path`. The README uses the Angular CLI with `--style=scss`.

```scss
// src/styles.scss
@use "@carbon/styles/scss/config" with (
  $use-flexbox-grid: true,
  $font-path: "@ibm/plex"
);

@use "@carbon/styles";

html {
  @include styles.theme(styles.$white);
}
```

## 5: Why does the Carbon setup need a module.d.ts file?

`@carbon/icons` ships untyped module paths, so TypeScript cannot resolve imports like `@carbon/icons/es/...` without a declaration. The README adds one line to a `.d.ts` file in `src`. The declaration tells the compiler to accept any path under that package.

```ts
// src/module.d.ts
declare module "@carbon/icons/*";
```

## 6: Are Carbon Components Angular components standalone in version 6?

Yes. Every component in the fesm2022 bundle is compiled with `standalone: true`, and version 6 moved the components to standalone (the release notes say the move came with the Angular 20 upgrade). You can import a component class directly into the `imports` array of your own component. The `*Module` classes such as `TableModule` are still exported for apps that use NgModules.

## 7: How do you use a standalone Carbon component in a component?

Import the class from its entry point and add it to `imports`. Each feature has its own sub-path, such as `carbon-components-angular/table` or `carbon-components-angular/tag`. The example imports the tag components and uses them in the template.

```ts
import { Component } from "@angular/core";
import { Tag } from "carbon-components-angular/tag";

@Component({
  selector: "app-labels",
  imports: [Tag],
  template: `<cds-tag>Released</cds-tag>`,
})
export class LabelsComponent {}
```

## 8: What are the cds- and ibm- selector prefixes?

Each component registers two selectors: one with the `cds` prefix and one with the `ibm` prefix. For example, `cds-modal, ibm-modal` and `[cdsTable], [ibmTable]` both match. The Sass config option `$prefix` defaults to `cds`, so the CSS class names start with `cds--`. New code should use `cds-` selectors so the markup matches the styles.

## 9: How do you import a component through its NgModule?

Import the `*Module` class from the same sub-path. This is the older pattern, and you still meet it in apps that were built before standalone components. The module re-exports the components it declares, so the template can use them.

```ts
import { Component } from "@angular/core";
import { TableModule } from "carbon-components-angular/table";

@Component({
  selector: "app-legacy-table",
  imports: [TableModule],
  template: `<cds-table></cds-table>`,
})
export class LegacyTableComponent {}
```

## 10: What does cdsTheme do on a container?

The `ThemeDirective` (selector `[cdsTheme], [ibmTheme]`) applies one of the Carbon themes to the element it sits on. The type is `"white" | "g10" | "g90" | "g100"`. Use it when one part of the page needs a different theme from the rest, for example a dark panel inside a light page.

```html
<div cdsTheme="g100">
  <cds-tile>Dark tile inside a dark theme</cds-tile>
</div>
```

## 11: What is the difference between the white, g10, g90 and g100 themes?

They are the four Carbon UI themes. `white` is the default light theme, `g10` is a light gray surface, `g90` is a dark gray surface and `g100` is the darkest surface. The type is `ThemeType` in the package typings. The theme sets the colors that Carbon components read, so a component does not need its own color code.

## 12: What does cdsLayer do?

The `LayerDirective` (selector `[cdsLayer], [ibmLayer]`) sets the Carbon layer for the element, which controls the background and the color of components inside it. Carbon has layers 1 to 3 above the page background, and each layer uses a different shade. Nest the directive to step up one layer at a time. Put `cdsLayer` on a wrapper and the controls inside it pick up the right tokens.

## 13: How does the Carbon grid work in Angular?

The grid uses three directives: `cdsGrid` (`GridDirective`), `cdsRow` (`RowDirective`) and `cdsCol` (`ColumnDirective`). The grid container wraps the rows, a row holds the columns, and each column sits inside a row. The `condensed` input on the grid and on the row removes the gutters. The layout classes come from the Sass package, so they match the Carbon CSS.

```html
<div cdsGrid>
  <div cdsRow>
    <div cdsCol>Main</div>
    <div cdsCol>Side</div>
  </div>
</div>
```

## 14: What is the default grid layout in @carbon/styles 1.x?

The default grid is CSS Grid with 16 columns, as the Carbon v11 migration guide says. The flexbox grid is still there, and you turn it on with `$use-flexbox-grid: true` in the config. The flag defaults to `false` in the styles package, so a new app gets the CSS Grid layout unless it sets the flag.

## 15: How do you show an icon with cdsIcon?

Use the `IconDirective` on an element with the icon name, and set `size` if you need a size other than the default. The directive reads the icon descriptor from `@carbon/icons` through the `IconService`. You can also use the `ibmIcon` setter, which is the same input under the other prefix.

```html
<svg cdsIcon="add" size="20" title="Add item"></svg>
```

## 16: What accessibility inputs does cdsIcon take?

The directive has `title`, `ariaLabel`, `ariaLabelledBy`, `ariaHidden` and `isFocusable`. Set `title` or `ariaLabel` on an icon that carries meaning. Set `ariaHidden` on a decorative icon so screen readers skip it. Set `isFocusable` only when the icon itself is a control.

## 17: What does IconService do?

`IconService` stores icon descriptors and returns them to `IconDirective`. The service has `register`, `registerAll` and `registerAs` methods for adding icon descriptors, and `get(name, size)` to read one. Version 6 makes the service `providedIn: 'root'`, so you no longer add it to providers by hand. You can register a custom icon by passing a descriptor object in the same shape as the icons in `@carbon/icons`.

## 18: How do you register a custom icon with IconService?

Call `register` or `registerAs` once at app start, with an icon descriptor. The descriptor is the object shape that `@carbon/icons` uses. After that, `cdsIcon` finds the icon by name. Register icons before the first component renders them, so the cache has them ready.

```ts
import { inject, provideAppInitializer } from "@angular/core";
import { IconService } from "carbon-components-angular/icon";

export const appConfig = {
  providers: [
    provideAppInitializer(() => {
      // companyLogo is a descriptor object in the same shape as the @carbon/icons exports
      inject(IconService).registerAs("company-logo", companyLogo);
    }),
  ],
};
```

## 19: What does cds-search render?

`cds-search` (`Search`, selector `cds-search, ibm-search`) renders the Carbon search field. It has a `theme` input so it can match the page theme. Use it when the user types to filter a list or table. Wire the value to your own filter code, because the component does not filter data by itself.

## 20: How do you show a notification in Carbon Components Angular?

Inject `NotificationService` and call `showNotification` with a content object. The object needs `type` and `title`, and `message` is optional. The method returns a `Notification` instance you can close later. An inline notification goes into the target you pass or into the body.

```ts
import { Component, inject } from "@angular/core";
import { NotificationService } from "carbon-components-angular/notification";

@Component({
  selector: "app-save",
  template: `<button (click)="save()">Save</button>`,
})
export class SaveComponent {
  private notifications = inject(NotificationService);

  save() {
    this.notifications.showNotification({
      type: "success",
      title: "Saved",
      message: "Your changes are stored.",
      duration: 3000,
    });
  }
}
```

## 21: Which notification types does Carbon Components Angular support?

The `NotificationType` union in the typings is `"error" | "info" | "info-square" | "success" | "warning" | "warning-alt"`. Note that a doc comment in the package says `"danger"` is valid, but the type union does not include it. Use `error` in TypeScript code, because the compiler rejects `danger`.

## 22: What is the difference between an inline notification, a toast and an actionable notification?

An inline notification sits in the page flow and stays until the user closes it. A toast floats over the page and closes on its own after a timeout. An actionable notification has buttons or links in it. The service has `showNotification`, `showToast` and `showActionable` for these three, and each one takes a different component class as its last argument.

## 23: How do you show a Carbon pagination control?

Use `cds-pagination` for a full table pagination bar, or `cds-pagination-nav` for page numbers only. Both take a `PaginationModel`, and `TableModel` implements that interface. The model holds `currentPage`, `pageLength` and `totalDataLength`. When the user picks a page, set `model.currentPage` after your code loads the page.

## 24: How do you open a Carbon modal dialog?

Use `cds-modal` with the `open` input, or use `ModalService.show` for a ready-made alert modal. The `size` input takes `"xs" | "sm" | "md" | "lg"`, and `theme` takes `"default" | "danger"`. The modal needs a `cds-placeholder` element in the host template when you open it through the service, because the service renders the modal there.

## 25: What do cds-modal-header, cds-modal-content and cds-modal-footer do?

They are the parts of a Carbon modal. `cds-modal-header` renders the label, title and close button. `cdsModalContent` (on a `div`) holds the body. `cds-modal-footer` holds the buttons at the bottom. The `cds-modal` element sets the layout, the size and the overlay, so you put these parts inside it in that order.

## 26: What is cds-placeholder for?

`cds-placeholder` (`Placeholder`, selector `cds-placeholder, ibm-placeholder`) is an empty host element that marks where dynamic content goes. The `PlaceholderService` renders modals, notifications and other created components inside it. The placeholder registers its view container with the service when it starts, so a service call can find it. A page that opens a modal through `ModalService` needs one placeholder in its template.

## 27: How do you open a dialog with cds-dialog?

`cds-dialog` (`Dialog`) is the Carbon dialog element, and the `DialogDirective` (selector `[cdsDialog], [ibmDialog]`) attaches dialog behavior to an element, and `DialogService` is the service that opens a dialog from code. Import them from `carbon-components-angular/dialog`. Check the typings for the exact service method names in your version.

## 28: How do you build tabs with Carbon Components Angular?

Use `cds-tabs` as the container and `cds-tab` for each tab. The package also has `cds-tab-header-group`, `cds-tab-headers` and `cds-tabs-vertical` for different layouts, and `TabsModule` covers the same components for NgModule apps. Keep each tab label short.

## 29: What is the Carbon cds-tag component?

`cds-tag` (`Tag`) shows a short label or status value. The package also has `cds-tag-selectable` for tags the user can toggle, `cds-tag-filter` for a filter tag and `cds-tag-operational` for a tag that can be removed. Each one is a separate component, so you import only the variant you use. Tags fit short labels such as categories or statuses, not long text.

## 30: How do you use a checkbox group with cds-checkbox?

Use `cds-checkbox` for one option, and `cds-checkbox-group` to group several checkboxes. Use the group for the shared label and layout, and keep each checkbox as its own control. Import `Checkbox` from `carbon-components-angular/checkbox`.

## 31: How do you group radio buttons with cds-radio-group?

Put `cds-radio` items inside `cds-radio-group`. Radio buttons share one value, so the user can pick only one option. Import `Radio` from `carbon-components-angular/radio`, and check the typings for the group class before you import it.

## 32: When do you use the cds-toggle component?

Use `cds-toggle` for a switch that turns one setting on or off right away. A checkbox is better for a choice that is confirmed later with a submit button. The `Toggle` class is in its own module, `carbon-components-angular/toggle`. In v6 the toggle no longer extends the checkbox class, which the release notes call out as a change for code that depended on that base class.

## 33: What is the difference between cds-loading and cds-inline-loading?

`cds-loading` is the spinner for a whole area of the page, such as a region that loads data. `cds-inline-loading` is a small status row for an action, such as a save in progress. Both come from `carbon-components-angular/loading` and `carbon-components-angular/inline-loading`. Pick the smaller one when the user is still looking at the control that started the action.

## 34: How do you show a loading placeholder with skeleton components?

Use `cds-skeleton-text` for text lines, `cds-skeleton-placeholder` for a block, and `cds-skeleton-icon` for an icon. The skeleton shows the layout of the content before the data arrives, so the page does not jump. Show the skeleton while the request is pending, then replace it with the real content. The `SkeletonModule` covers the same components in NgModule apps.

## 35: How do you build breadcrumbs with cds-breadcrumb?

Put a `cds-breadcrumb-item` inside `cds-breadcrumb` for each step, and set the link on each item. The last item is the current page, so it has no link. Breadcrumbs show the path from the top of the site to the current page. Use them on pages that are two or more levels deep.

## 36: What is cds-accordion used for?

`cds-accordion` groups `cds-accordion-item` panels that show and hide content. Each item has a title that the user clicks to open or close the panel. Use an accordion for sections of a page that the user reads one at a time, such as settings groups or FAQ entries. Keep the titles short, because the title is the only text visible when the panel is closed.

## 37: How do you show progress with cds-progress-bar?

`cds-progress-bar` shows the completion of a task that has a known total. Use `cds-progress-indicator` instead when the task has steps, like a checkout flow with several stages. The bar is the right choice for one upload or one long job. Show the percentage or the amount in text beside the bar, so the value does not rely on color.

## 38: What is the difference between cds-select and cds-dropdown?

`cds-select` is the Carbon select field, and `cds-dropdown` is the Carbon dropdown with a list of items. Pick the one your design calls for, and check the typings for the inputs each one takes before you bind a value. The `Dropdown` component in version 6 closes when it is disabled, as the release notes say.

## 39: What is cds-combo-box for?

`cds-combo-box` is a text field with a list of options that the user can type to filter. Use it when the list is long and the user knows part of the value, such as a country or a user name. It is a combination of a text input and a dropdown, so it needs both a label and a list of items. Import it from `carbon-components-angular/combobox`.

## 40: How do you add a date picker with cds-date-picker?

`cds-date-picker` (`DatePicker`) is the Carbon date field with a calendar popup, and `cds-date-picker-input` is the input element that goes inside it. The picker uses the flatpickr library for the calendar, which is a runtime dependency listed in the package. Import the `DatePicker` class from `carbon-components-angular/datepicker`, and the input from `carbon-components-angular/datepicker-input`.

## 41: What does cds-number do?

`cds-number` (`NumberComponent`, exported as `Number` and `NumberComponent`) is a number input with increase and decrease buttons. It has a `readonly` input for a value that the user cannot change. The class implements `ControlValueAccessor`, so you can bind it with reactive forms. Import it from `carbon-components-angular/number-input`.

## 42: What is the Carbon cds-slider used for?

`cds-slider` is a range input where the user picks a value by dragging a handle. Use it for a value on a continuous or stepped scale, such as volume or a price range. Import it from `carbon-components-angular/slider`.

## 43: How do you show a tooltip with cds-tooltip?

`cds-tooltip` (`Tooltip`) shows a short text when the user hovers over or focuses an element. The package also has `cds-tooltip-definition` for a term with a definition below it. Use tooltips for short hints, not for required content, because keyboard and touch users can miss them. The module exports `DEFAULT_TOOLTIP_CONFIG`, which holds the default options.

## 44: What is cds-toggletip and how does it differ from a tooltip?

`cds-toggletip` shows a small panel when the user clicks its trigger. A tooltip shows on hover or focus, and a toggletip stays open until the user closes it. Use a toggletip when the content is longer or has links or buttons. The component comes from `carbon-components-angular/toggletip`.

## 45: What does cds-code-snippet render?

`cds-code-snippet` shows a block of code that the reader can copy. Use it in docs or setup pages where the reader copies a command. Import it from `carbon-components-angular/code-snippet`.

## 46: What is the cds-content-switcher component?

`cds-content-switcher` is a segmented control that switches between two or more views. It looks like a row of buttons with one selected at a time. Use it when the views are peers and the user switches between them often, such as a list view and a grid view. Tabs are better when each view is a full section with its own heading.

## 47: What is cds-structured-list for?

`cds-structured-list` shows rows of data with a header and columns, such as a list of files, users or machines. It is simpler than a data table. Use it for short lists where each row has a few fields. Its parts are `cds-list-header`, `cds-list-row` and `cds-list-column`.

## 48: What are the Carbon tile components?

The package has five tile types: `cds-tile`, `cds-clickable-tile`, `cds-selection-tile`, `cds-expandable-tile` and `cds-tile-group`. A plain tile holds content. A clickable tile acts as a link or button for the whole card. A selection tile has a checkbox or radio in it, and an expandable tile opens to show more text. A tile group lays the tiles out together.

## 49: What does cds-file-uploader do?

`cds-file-uploader` is the Carbon control for selecting one or more files. Each chosen file is shown as a `cds-file` item. Use it for forms that need uploads, and send the files with your own upload code.

## 50: What are the main pieces of the Carbon UI shell?

The UI shell is the page frame: a top `cds-header` with `cds-header-navigation`, `cds-header-global` and `cds-header-item` parts, and a `cds-sidenav` that holds `cds-sidenav-item` and `cds-sidenav-menu` links. The `cds-hamburger` button opens the side navigation on small screens. The `HeaderModule` and the `PanelModule` cover the same pieces for NgModule apps. Import the components from `carbon-components-angular/ui-shell`.

# Moderate Questions (51-100)

## 51: How does TableModel hold the data for a cds-table?

`TableModel` is the data model behind the Carbon table. You set `model.data` to a two-dimensional array of `TableItem` objects, where each inner array is one row. The model also keeps the header, the row selection, the expanded state and the pagination values, so the table reads everything from one object. Change rows through the model's helpers, such as `addRow`, `deleteRow` and `selectRow`, so its state stays in sync.

```ts
import { Component } from "@angular/core";
import {
  Table,
  TableModel,
  TableHeaderItem,
  TableItem,
} from "carbon-components-angular/table";

@Component({
  selector: "app-users",
  imports: [Table],
  template: `<cds-table [model]="model"></cds-table>`,
})
export class UsersComponent {
  model = new TableModel();

  constructor() {
    this.model.header = [
      new TableHeaderItem({ data: "Name" }),
      new TableHeaderItem({ data: "Role" }),
    ];
    this.model.data = [
      [new TableItem({ data: "Ada" }), new TableItem({ data: "Admin" })],
      [new TableItem({ data: "Lin" }), new TableItem({ data: "Editor" })],
    ];
  }
}
```

## 52: How do you render custom content in a table cell?

Set the `template` on a `TableItem` to an `ng-template`, and read the item data through the `let-data` variable. The table renders the template for that cell, so you can show links, badges or other markup. The `template` field is a `TemplateRef`, so you pass the template reference from the component's `ViewChild` or from a template variable.

````ts
import { Component, OnInit, TemplateRef, ViewChild } from '@angular/core';
import { TableItem, TableModel } from 'carbon-components-angular/table';

@Component({ /* selector, imports and template omitted */ })
export class UsersLinkComponent implements OnInit {
  @ViewChild('linkCell', { static: true }) linkCell!: TemplateRef<unknown>;
  model = new TableModel();

  ngOnInit() {
    this.model.data = [
      [new TableItem({ data: { name: 'Ada', link: '/users/1' }, template: this.linkCell })],
    ];
  }
}```

```html
<ng-template #linkCell let-data="data">
  <a [routerLink]="data.link">{{ data.name }}</a>
</ng-template>
````

## 53: How does sorting work on a Carbon table?

Sorting is on each `TableHeaderItem`. The model's `sort(index)` method sorts by a column, and `cycleSortState(index)` moves the column through ascending, descending and unsorted. The `sortable` input on the table turns sorting on or off for all columns. A header item can also carry its own `sortable` flag, so you can turn sorting off for one column only.

## 54: How do you turn on row selection in a Carbon table?

Put a checkbox column in the table with `cdsTableCheckbox` on each row and `cdsTableHeadCheckbox` in the header. The model tracks the selected rows in `rowsSelected`, and `selectRow(index, value)` and `selectAll(value)` change them from code. The model emits `rowsSelectedChange` with the count, and `selectAllChange` when the header checkbox changes.

## 55: How do you make expandable rows in a Carbon table?

Set the `expandedData` on the first `TableItem` in a row to the content you want to show when the row opens. Add `cdsTableHeadExpand` in the header and `cdsTableExpandButton` in the row, so the user has a button to open the row. The model has `expandRow(index, value)` and `expandAllRows(value)` to change the state from code, and `isRowExpanded(index)` to read it.

## 56: How do you connect pagination to a TableModel?

Set `model.pageLength` to the number of rows per page and `model.currentPage` to the page the user is on. Give the same model to `cds-pagination`, as the package docs say, so the two components show the same view of the data. When the user picks a page, the pagination updates `currentPage`, and the table shows that slice of the data.

```html
<cds-table [model]="model"></cds-table>
<cds-pagination [model]="model"></cds-pagination>
```

## 57: How do you handle server-side paging with TableModel?

Set `totalDataLength` to the full row count from the server, and set `isLoading` to `true` while a request runs. Then load only the current page and set `data` to that slice. The table shows a loading state while the flag is set, and the pagination uses the total count to size the page list. This keeps the browser from holding the whole data set.

```ts
this.model.totalDataLength = response.total;
this.model.data = response.rows.map((r) => [new TableItem({ data: r.name })]);
this.model.isLoading = false;
```

## 58: How do you add a search field and actions above a Carbon table?

Put a `cds-table-container` around the table, and add a `cds-table-toolbar` above it. Inside the toolbar, use `cds-table-toolbar-search` for the search field, `cds-table-toolbar-content` for the buttons on the right, and `cds-table-toolbar-actions` for action buttons. Bind the toolbar to the same `TableModel` with `[model]`, so the toolbar can read the selection.

## 59: What is the isDataGrid input on the table for?

`isDataGrid` turns the table into a data grid with keyboard navigation. The data grid mode adds keyboard handling for moving between cells, and the package exports `DataGridInteractionModel` for the focus state. Use it when the user must move through many cells with the keyboard, such as a spreadsheet-like view. For a plain report, keep the default table, because it has less focus handling to get right.

## 60: How do you add, remove and move columns on a table model?

The model has `addColumn(column, index)`, `deleteColumn(index)` and `moveColumn(indexFrom, indexTo)`. Each one changes the header and every row, so you call them on the model, not on the DOM. Add the matching `TableHeaderItem` when you add a column, or the header and the data will not line up. Use `addRow` and `deleteRow` for rows in the same way.

## 61: How do you read the selected rows from a table model?

Call `selectedRowsCount()` for the number, and read `rowsSelected` for the boolean array, where each index matches a row. Subscribe to `rowsSelectedChange` when you need to react to a change. To get the row data, use `model.row(index)`, which returns the `TableItem` array for that row.

## 62: How do you bind cds-number with reactive forms?

`NumberComponent` implements `ControlValueAccessor`, so it works with `formControlName` and `[formControl]` once you import `ReactiveFormsModule`. The component writes its value through the form control. Use the `readonly` input for a value that should show but not change. Validators on the form control apply to the number like any other input.

```ts
import { Component } from "@angular/core";
import { ReactiveFormsModule, FormControl } from "@angular/forms";
import { NumberComponent } from "carbon-components-angular/number-input";

@Component({
  imports: [ReactiveFormsModule, NumberComponent],
  template: `<cds-number [formControl]="quantity"></cds-number>`,
})
export class QuantityComponent {
  quantity = new FormControl(1, { nonNullable: true });
}
```

## 63: How do you use ModalService.show to open an alert modal?

Inject `ModalService` and call `show` with an `AlertModalData` object. The object has `type`, `label`, `title`, `content`, `buttons` and an optional `close` callback. Each button has `text`, `type` and a `click` function. The service renders the modal into the `cds-placeholder` element of the page, so that element must be in the template.

```ts
this.modal.show({
  type: "danger",
  title: "Delete project?",
  content: "This cannot be undone.",
  buttons: [
    { text: "Cancel", type: "secondary", click: () => {} },
    { text: "Delete", type: "danger", click: () => this.delete() },
  ],
});
```

## 64: Why does AlertModalData.content need care?

The alert modal renders `content` with `[innerHTML]` in its template, so a string with HTML is shown as markup. The package comment says the content "could include HTML tags". If any part of the string comes from a user or an API, sanitize it first or pass plain text. Angular's built-in sanitizer strips the unsafe parts when you bind the value through `innerHTML`, but do not rely on that for untrusted data without a review.

## 65: How do you open your own component in a modal?

Use `BaseModalService.create` with the `component` and the `inputs` you want to pass, then close it with `destroy`. The `create` method returns a `ComponentRef`, so you can read the instance. Use `destroy()` with no argument to close the top modal, or pass the index of a specific one. Use `cds-modal` with the `open` input when the modal is part of a template, and the service when you want the code to open it.

## 66: How do you use the placeholder service in a lazy-loaded feature?

Pass an `EnvironmentInjector` to `createComponent` in `PlaceholderService`, so the created component finds providers from the feature module. The `BaseModalService` doc comment describes the same pattern: services from the root still reach the feature, but providers from the feature need the environment injector. Without it, the created component cannot inject providers that only the feature module supplies.

## 67: What options does showNotification take?

The content object takes `type`, `title`, `message`, `target`, `duration`, `smart`, `showClose`, `lowContrast`, `closeLabel` and a `template`. The `target` is a CSS selector for the element that gets the notification, and the default is the body. Set `smart` to `true` to use the calculated smart timeout, and `duration` adds to that value. Set `showClose` to `false` to hide the close button.

## 68: How do you add buttons to an actionable notification?

Use `showActionable` with an `actions` array. Each action has `text` and a `click` handler, which can be a function or a `Subject`. The handler gets the `event` and the `action`. Actionable notifications also take `links`, and the `variant` input picks `inline` or `toast` layout.

```ts
this.notifications.showActionable({
  type: "warning",
  title: "Connection lost",
  message: "Changes are saved on this device only.",
  actions: [{ text: "Retry", click: () => this.retry() }],
});
```

## 69: How do you set the language of Carbon text?

Inject `I18n` and call `setLocale` with an ISO 639-1 language code, such as `'de'`. The optional second argument is an object of strings that overrides the defaults. `getLocaleObservable` returns an observable that updates when the locale changes. The `I18n` service is `providedIn: 'root'` in version 6, so you inject it directly.

```ts
import { inject } from "@angular/core";
import { I18n } from "carbon-components-angular/i18n";

const i18n = inject(I18n);
i18n.setLocale("de", { modal: { close: "Schließen" } });
```

## 70: How do you override one Carbon label without changing the whole language?

Use `I18n.getOverridable(path)` to get an `Overridable` object for a key, then call `override(value)` with a string or an observable. The override wins over the locale string for that key. Use the `replace` function or the `ReplacePipe` to fill variables into a translated string. Overrides are the right tool when one label needs a different wording in your app.

## 71: What does IconService.configure do?

`configure` takes an options object with a `cache` property, which is an `IconCache`. The cache holds icons that the service has already read, so the app does not look them up again. The package exports `IconMemoryCache` for an in-memory cache. Configure the cache once at startup, before the first icon is drawn.

## 72: What errors does the icon system throw for a missing icon?

The icon module exports `IconNameNotFoundError` and `IconSizeNotFoundError`. The first is thrown when the name is not in the registered icons, and the second when the requested size is not available for that icon. Check the name and the size you pass to `cdsIcon`, and register the missing size with `IconService` if you need it. Use a real icon name from `@carbon/icons`.

## 73: How do you switch a whole app between the light and dark themes?

Bind `cdsTheme` on a wrapper element to a signal or property, and change the value when the user picks a theme. The theme types are `white`, `g10`, `g90` and `g100`, so use `g100` for dark. Set the same theme on the root element in the global styles too, so the page background matches the components.

```html
<div [cdsTheme]="theme()">
  <router-outlet />
</div>
```

## 74: How do you customize the Carbon theme in Sass?

Use `@include styles.theme(...)` on the root element and pass the theme map you want. The mixin takes theme arguments through `$args...`, so you pick a base theme such as `styles.$white` or `styles.$g100`, then change the tokens you need. Set the Sass config for things such as `$prefix` before you import the styles, because the config must come first in the file.

## 75: Why do the README examples remove the tilde from $font-path?

The default value of `$font-path` in the Carbon config is `'~@ibm/plex'`. The README says to drop the tilde, because it is required for Vite, which Angular 16 and later use, so the README sets `$font-path: '@ibm/plex'`. If your fonts fail to load, check the font requests in the browser network tab and match the path to your build tool.

## 76: How do you set up a TestBed test for a component that uses Carbon components?

Import the standalone Carbon classes into the test component or into `TestBed.configureTestingModule`. Then create the fixture and call `detectChanges`. Because the components are standalone, you do not need to import a whole NgModule, which keeps the test setup short. Check the rendered output by querying the element selector, such as `cds-table`.

```ts
import { TestBed } from "@angular/core/testing";
import { Tag } from "carbon-components-angular/tag";
import { LabelsComponent } from "./labels.component";

it("renders a tag", () => {
  TestBed.configureTestingModule({ imports: [LabelsComponent, Tag] });
  const fixture = TestBed.createComponent(LabelsComponent);
  fixture.detectChanges();
  expect(fixture.nativeElement.querySelector("cds-tag")).toBeTruthy();
});
```

## 77: How do you test code that opens a modal through ModalService?

Add a `cds-placeholder` element to the test host template. The service looks for that placeholder when you call `show` or `create`, so without it the modal has nowhere to render. In the test, you can spy on `ModalService.show` to check the arguments without rendering the modal. This keeps the test focused on your code.

```ts
const modal = TestBed.inject(ModalService);
const spy = spyOn(modal, "show");
component.confirmDelete();
expect(spy).toHaveBeenCalledWith(jasmine.objectContaining({ type: "danger" }));
```

## 78: How do you test that a notification was shown?

Inject `NotificationService` in the test and spy on `showNotification`. Check the content object that your code sent, such as the `type` and the `title`. The spy avoids the timers and the DOM work of a real toast, so the test runs fast and does not depend on the timeout.

## 79: How do you test translated text from I18n?

Call `setLocale` in `beforeEach` with a small set of strings for the test. The Carbon components read from the same `I18n` service, so the expected text is the one you passed. Reset the locale in `afterEach` if other tests depend on the default strings.

## 80: How do you give a Carbon table an accessible name?

Set `ariaLabelledby` on `cds-table` to the id of a visible heading. A table with a caption or a heading has a clear name for screen readers. If there is no visible heading, use a visually hidden element with that id. The table header cells must keep their text, because screen readers announce it when the user moves between cells.

```html
<h2 id="users-title">Team members</h2>
<cds-table [model]="model" ariaLabelledby="users-title"></cds-table>
```

## 81: How do you label a Carbon modal for screen readers?

Set the `ariaLabel` input on `cds-modal`, which the modal uses as its accessible name. The alert modal service passes the title through this input in its own template. Also keep the close button in `cds-modal-header`, because it is the first control a keyboard user reaches. Choose a label that says what the dialog is for.

## 82: What accessibility inputs does the side navigation have?

`cds-sidenav` has an `ariaLabel` input for the navigation landmark, so screen readers can tell it apart from other navigation. The header has a `skipTo` input for the skip link at the top of the page. Use the skip link so keyboard users can jump past the header to the main content. Keep the labels short and unique on each page.

## 83: How do you make side navigation items use the router?

Set `useRouter` on the `cds-sidenav-menu` so its items use Angular routing. The package exports `RouterLinkExtendedDirective`, which extends Angular's `RouterLink` for the Carbon items. Use `cds-sidenav-item` with an `href` for plain links, and check the typings for the router-related inputs in your version.

```html
<cds-sidenav ariaLabel="Main">
  <cds-sidenav-menu [useRouter]="true">
    <cds-sidenav-item href="/projects">All projects</cds-sidenav-item>
  </cds-sidenav-menu>
</cds-sidenav>
```

## 84: How do you show the mobile menu button?

Use `cds-hamburger` in the header and bind its `active` input to the open state of the side navigation. The button is visible on small screens, and the side navigation slides in when the user clicks it. Keep the `active` value in sync with the navigation, so the icon and the panel agree.

## 85: How do header menus differ from header navigation?

`cds-header-navigation` is the row of top-level links in the header. `cds-header-menu` is a dropdown inside the header with a `title`, and it holds `cds-header-item` links. `cds-header-global` holds the icons on the right side, such as search or the user menu. Use the navigation for the main sections and the menu for a group of related links.

## 86: When do you use DialogService and when do you use ModalService?

`ModalService` shows the Carbon modal with a ready alert layout or your own component, and it needs a `cds-placeholder` in the page. `DialogService` is for the Carbon dialog pattern that you attach to an element with `cdsDialog`. Choose the modal service for confirmations and forms that block the page. Choose the dialog when the dialog belongs to one element, such as a menu that opens a panel.

## 87: When do you use cds-toggletip and when do you use cds-tooltip?

A tooltip shows on hover or keyboard focus and disappears when the user moves away. A toggletip opens on click and stays open until the user closes it. Use a tooltip for a short hint on an icon button. Use a toggletip for content with links or controls, because the user can move into it and read it at their own pace.

## 88: Why do Carbon layers matter when you nest components?

A layer sets the background shade for the controls inside it, so a field on a card gets a shade that is different from the card. Without the right layer, fields can look the same as the background and lose their edges. Use `cdsLayer` on a card, and put the form fields inside it. Nest layers only as deep as the design needs, because each step changes the colors of every control inside it.

## 89: What does the $css--reset Sass option do?

`$css--reset` controls whether the Carbon styles include the global CSS reset. The default is `true` in `@carbon/styles`, which sets margins and box sizes for every element on the page. Set it to `false` when another stylesheet already resets the page, and the reset would conflict with it. Test the page after you change the flag, because the margins and fonts can shift.

## 90: What does the $prefix Sass option change?

`$prefix` sets the prefix on every CSS class that Carbon generates. The default is `cds`, so the classes start with `cds--`. The Angular selectors use the `cds-` and `ibm-` prefixes separately, so changing the Sass prefix does not change the element names. Change the prefix only when the app needs to avoid a clash with other styles, and keep it the same in every file that uses Carbon classes.

## 91: What are the Carbon feature flags in Sass?

The feature flags live in the `scss/feature-flags` file of `@carbon/styles`, as the v11 migration guide says. A flag turns on a changed style, so you can try it before it becomes the default. Read that file for the flag names in your version, because they change between releases, and load it before you import the styles.

## 92: How do Carbon components work with OnPush change detection?

Version 6 moved many components to `ChangeDetectionStrategy.OnPush`, according to the release notes. With OnPush, a component updates when its inputs change or when an event fires inside it. If you change a value that the component reads from outside, such as an object you mutate in place, the view may not update. Replace the object or the array with a new reference when you change it, so the input changes.

```ts
this.model.data = [...this.model.data, newRow];
```

## 93: How do you add row actions to a Carbon table?

Use `cds-overflow-menu` in the last cell of each row, with a `cds-overflow-menu-pane` that holds `cds-overflow-menu-option` items. The overflow menu shows an icon button, and the options appear when the user opens it. Give each option a handler that uses the row data from the model. Keep the number of actions small, because the menu hides them behind one click.

## 94: What is a context menu in Carbon Components Angular?

`cds-context-menu` is a menu that opens at a point on the page, such as a right-click position. The menu holds `cds-context-menu-group` sections, `cds-context-menu-item` entries and `cds-context-menu-divider` lines. Use it for actions on a large area, such as a canvas or a file list. Put the same actions on a visible button too, because touch and keyboard users need another way in.

## 95: When do you use cds-menu-button and cds-combo-button?

`cds-menu-button` is a button that opens a menu of actions, and `cds-combo-button` is a button with a second part that opens a menu. The combo button keeps the main action on the first part, so one click does the common job. Use the menu button when all actions are equal, and the combo button when one action is the default. Both come from their own entries in the package.

## 96: How do you show a tree of items with Carbon?

Use `cds-tree-view` as the container and `cds-tree-node` for each item. The package exports `TreeViewComponent` and `TreeViewService`, and the service holds shared tree state. Use a tree for hierarchical data such as folders or categories. Keep the depth shallow, because each level adds indentation and the users must expand each node to find items.

## 97: What is the cds-ai-label component?

`cds-ai-label` (`AILabelComponent`) marks content that an AI system wrote or changed. It has an optional popover, which the `AILabelPopoverDirective` opens to explain the label. The table container also has an `aiEnabled` input, which turns on AI-related parts of the table. Use the label near generated text, so users know its source.

## 98: How do you show validation errors for a cds-number in a form?

Add `Validators.required` or `Validators.min` to the `FormControl` that you bind to `cds-number`. The form control holds the error state, and you show the message below the field from `control.errors`. Put the message in text next to the field, not only in a color, so screen reader users also hear it. Show the error only after the user touches the field or submits the form.

```html
@if (quantity.invalid && quantity.touched) {
<p>Enter a quantity of at least 1.</p>
}
```

## 99: How does a table update after you change one row?

Call a model helper, such as `model.addRow`, `model.deleteRow` or `model.selectRow`, so the model updates its own state. Or set `model.data` to a new array, which the table reads on its next render. Avoid editing a `TableItem` in place and expecting the view to refresh, because the table may not know the value changed. Replacing the array gives the table a clear signal to redraw.

## 100: How do you choose between pagination and lazy loading in a Carbon table?

Use `cds-pagination` with the full data in memory when the set is small, because the user can jump to any page and the sorting works on everything. Use lazy loading with `totalDataLength` and `isLoading` when the data lives on the server and is too big to load at once. Lazy loading makes the first page fast, but a sort or filter may need a server request. Pick the model that fits your data size and your server.

# Advanced Questions (101-150)

## 101: What changed when Carbon Components Angular moved to standalone components?

Version 6 compiles every component as standalone, so a consumer imports the class it uses and the app no longer needs a large module for each feature. The `*Module` classes stay exported, so an NgModule app can still import them. In your own code, prefer the standalone classes, and treat the modules as a bridge for older code.

## 102: What happened to the Event, i18n and icon service providers in v6?

The release notes list the removal of the Event, i18n and icon service providers. The typings mark `IconService`, `I18n` and `DocumentService` as `providedIn: 'root'` and say you no longer need to provide them by hand. When you upgrade, remove those entries from your `providers` arrays and inject the services directly.

## 103: What is a safe upgrade path from v5 to v6?

Move the Angular app to version 20 or later first, because the v6 peer range starts there. Upgrade Node to 22, as the release notes say. Then update the package and its peers, and build the app to find compile errors. Check that the toggle no longer extends the checkbox base, that disabled dropdowns close, and that the removed providers are gone. Run the visual and keyboard checks after the build passes.

## 104: How do you migrate ibm- selectors to cds- selectors?

Each component accepts both prefixes, so the app keeps working while you migrate. Change one feature folder at a time, and search the templates for `ibm-` and `ibmX` directives. A regular expression on the template files is quick, but review the diff, because the `ibmTheme` and `ibmLayer` names look similar to other names. Keep the change in its own commit so you can revert it.

## 105: What changes in the Sass build when you move from carbon-components to @carbon/styles?

The v11 styles use Dart Sass with `@use`, so the old `@import` lines and the `node-sass` compiler must go. The paths shorten from the `globals/scss` form to `scss/...`, for example `@use '@carbon/styles/scss/theme';`. The package also requires the `sass` package as a peer. Update the build config and run one build before you change the rest of the styles.

## 106: Why do Sass variables like $ibm-blue-60 stop working in v11?

The v11 migration removes the `$ibm-*` and `$carbon-*` color variables and the `$carbon--colors` map. The replacement is the module namespace, such as `colors.$blue-50`, which comes from `@carbon/styles/scss/colors`. Find the old names with a search of your `.scss` files, then map each one to the new token. A colors migration table in the Carbon docs lists the matches.

## 107: Which config options were removed in v11?

The migration guide lists `$css--helpers`, `$css--body` and `$css--use-layer` as removed. The 1.122 config still has `$prefix` and `$css--reset`, and the feature flags moved to `scss/feature-flags`. Remove the removed options from your `with (...)` block, because Sass fails on unknown names. Check the current `_config.scss` in the installed package, since the options change between releases.

## 108: How does the grid default change affect an existing layout?

In v11 the default grid is CSS Grid with 16 columns. A layout built on the old flexbox grid can shift, because the column widths and gutters are calculated in a different way. To keep the old behavior for now, set `$use-flexbox-grid: true` in the config, which the README uses in its setup example. Move to the CSS Grid layout one page at a time, and compare the screenshots.

## 109: What is the scss/compat entry point for?

The v11 migration guide describes a compatibility layer for moving from v10. The styles package includes a `compat` folder, which holds helper themes and tokens for code that still uses the older names. Use it as a bridge, and move the code to the current tokens over time. Do not treat it as the final design, because it keeps old names alive.

## 110: How do v10 class names compare with the v11 names?

Carbon v10 used the `bx--` class prefix, and v11 uses `cds--`. The Angular selectors follow the same change, with `cds-` as the main prefix and `ibm-` as the older alias. If an app has custom CSS that targets `bx--` classes, change those selectors before you switch the styles. Search the app for the old prefix, because a missed selector fails without an error.

## 111: How do you keep the bundle small with Carbon Components Angular?

Import each feature from its own sub-path, such as `carbon-components-angular/table` or `carbon-components-angular/modal`. The package.json `exports` map gives each entry its own file, so a bundler can drop the features you do not use. Avoid importing from the root `carbon-components-angular` entry for a single component, because the root import is larger.

## 112: How do you keep a large table fast?

Keep the data set on the server, and send one page at a time with `totalDataLength` and `isLoading`. Avoid putting a complex template in every cell, because each cell creates work on each render. Use `TableItem.template` only for the cells that need it. Measure the page with the browser profiler before you change the data model.

## 113: What does the icon cache do for performance?

The `IconService` keeps icon descriptors in a cache, so it does not read the same icon again on every render. `configure({ cache })` lets you pick the cache, and the package exports `IconMemoryCache` for the default in-memory case. An app with many icons benefits most, because each icon is looked up once. Register the icons your app uses at startup, so the first render does not pay the cost.

## 114: Is Carbon Components Angular safe to use in server-side rendering?

Check the SSR behavior in your version before you ship. Some parts expect a browser, and the date picker depends on flatpickr, which expects a browser DOM. Guard browser-only code with `isPlatformBrowser`, and test the server render in a build that runs on Node. The README does not describe an SSR setup, so treat any SSR support as something to confirm in your own build.

## 115: How do you guard browser-only Carbon code with DocumentService?

The package exports `DocumentService`, which the typings mark as `providedIn: 'root'`, so it is available to inject without a provider. Inject `PLATFORM_ID` and check `isPlatformBrowser` before you touch the window or the document in your own code. Keep these checks in one place, such as a small helper, so the rule is easy to find.

## 116: Why is rendering cell content with templates safer than building HTML strings?

Angular templates escape values by default, so a name with angle brackets is shown as text. A `TableItem` with a `template` lets you bind the data through `{{ }}` and `[routerLink]`, which Angular checks. Building an HTML string and passing it to the cell would send the markup to the DOM as is. Prefer templates for any cell that shows user data.

## 117: What focus behavior should you check when a Carbon modal opens?

Open the modal with a visible trigger, and check that focus moves to the dialog and returns to the trigger when the modal closes. The `cds-modal` sets the accessible name through `ariaLabel`, so the screen reader announces the dialog. Test the Escape key, and the overlay click, which the alert modal handles through its `overlaySelected` output. Confirm the behavior in your version with a keyboard test, since focus rules depend on the exact markup.

## 118: How do you make a Carbon table usable with a screen reader?

Give the table a name with `ariaLabelledby`, and keep the header cells as real header cells. Label each row checkbox with the row name, so the user knows which row they are changing. Announce the result of a sort or a bulk action in a live region, because a visual change alone is silent. Test with a screen reader and the keyboard, not only with an automated checker.

## 119: How do you check color contrast with Carbon themes?

Carbon's theme tokens are built to pair text and background colors for each theme. The risk comes from custom colors, such as a brand color on a `g90` surface, so check those pairs with a contrast tool. Keep custom colors to the accent parts, such as a link or a badge, and use the theme tokens for text and borders. Test every theme your app ships, including `g100`.

## 120: How do you wrap Carbon components in your own design system layer?

Create small wrapper components in your app, such as `AppButton` or `AppTable`, that set the Carbon inputs your team agrees on. The wrapper hides the choices the team does not want, and it is the one place to change when Carbon changes. Keep the wrapper thin, because a wrapper that copies every input becomes a second API to maintain. Export the wrappers from one barrel file.

## 121: Where should the root cdsTheme live in an app?

Put `cdsTheme` on the root element of the app shell, so every page and dialog inherits the theme. The `ThemeDirective` applies the theme to the element and to the layers inside it. Set the theme on the root in the global styles too, so the page background matches. A separate theme on one section is fine, but nest it inside the shell, not around it.

## 122: How does ThemeDirective use layers internally?

The directive holds a `layerChildren` query of `LayerDirective` instances and checks it after content is checked. That is how the theme and its layers stay in step. If you nest a layer inside a theme, the layers below it follow the theme through this link. A bug in the query shows up as a wrong background, so check the rendered colors when you change the nesting.

## 123: How do you test table sorting without rendering the DOM?

Create a `TableModel`, set the header and the data, and call `sort(index)` or `cycleSortState(index)`. Then check the sort state on the header and the row order with `model.row(index)`. This tests the model logic in plain TypeScript, so the test runs fast and needs no fixture. Add one DOM test for the header click, so the wiring is covered too.

```ts
const model = new TableModel();
model.header = [new TableHeaderItem({ data: "Name" })];
model.data = [[new TableItem({ data: "b" })], [new TableItem({ data: "a" })]];
model.cycleSortState(0);
expect(model.header[0].ascending || model.header[0].descending).toBe(true);
```

## 124: How do you change the sort order of a TableModel for a custom type?

The model exposes `compare(one, two)` and `filter(item)` as methods. Subclass `TableModel` and override `compare` to return a negative, zero or positive number, based on the values you want. Use the subclass wherever the table reads its data. Keep the override small, because the sort runs on every change to the rows.

## 125: How do you handle a table with fifty thousand rows?

Do not render all the rows at once. Load one page at a time from the server, and set `totalDataLength` so the pagination shows the full range. Sort and filter on the server for this size, because the browser cannot sort fifty thousand rows quickly. If the users need to scroll the whole set, measure the cost first, and then pick a virtual scrolling approach that fits your Angular version.

## 126: How do you build an inline edit in a table cell?

Put a `cds-number` or another form control in a cell template, and show the plain value until the user clicks the cell. Store the editing state in the row data, so the template can switch between the two views. Commit the change to the model when the user leaves the field, and keep the Escape key as the cancel path. Give the edit control a label, because the cell alone does not tell a screen reader what the field is for.

## 127: How do you show a multi-step flow with Carbon?

Use `cds-progress-indicator` to show the steps and the current step. Keep the step state in one place, such as a signal in the flow component, and render the matching form below the indicator. Let the user go back to a finished step, and validate each step before the next one opens. A single long form is simpler when the steps do not depend on each other.

## 128: How do you show HTTP errors as Carbon notifications?

Write a functional HTTP interceptor that calls `NotificationService.showNotification` with type `error` when a request fails. Use the status code and the message from the server in the notification body, and avoid showing raw stack traces. Skip the notification for requests that the page handles itself, and mark those with a flag in the request context. The interceptor should rethrow the error, so the calling code still sees the failure.

## 129: How do you build a theme switch that follows the system setting?

Read `prefers-color-scheme` on start, and use the saved choice from `localStorage` when the user has picked a theme. Store the value in a signal, and bind it to `[cdsTheme]` on the app shell. Update the root styles at the same time, so the page background matches the theme. Listen to the media query change event, but do not override a choice the user made.

```ts
const theme = signal<"white" | "g100">(
  matchMedia("(prefers-color-scheme: dark)").matches ? "g100" : "white",
);
```

## 130: How does PlaceholderService track where to render components?

The service keeps one main `ViewContainerRef` and a map of extra containers keyed by an id. A `cds-placeholder` registers its container through `registerViewContainerRef`, with its id when it has one. When you call `createComponent` with an id, the service inserts the component into the matching container. Use ids when a page has more than one placeholder, so each modal lands in the right place.

## 131: Why is BaseModalService.modalList a static field?

The service keeps the list of open modals in a static `modalList`, so every instance of the service sees the same stack. That is how `destroy()` with no argument can close the top modal from any part of the app. The trade-off is shared state across instances, so tests and separate apps in one page can see each other's modals. Clear the list in your test teardown, and check the stack before you assert.

## 132: How do you customize how a TableModel sorts values?

Subclass `TableModel` and override `compare(one: TableItem, two: TableItem): number`. Return a negative number when `one` comes first, a positive number when `two` comes first, and zero when they are equal. The model calls `compare` for each sort, so a dates or numbers sort needs a parse step in the override. Keep the comparison pure, because the model may call it many times for one sort.

## 133: How does the table keyboard navigation depend on the adapter?

The data grid uses a `TableAdapter` interface to read cells and rows, and the package provides `TableDomAdapter` for the standard table. The adapter maps a cell to its row and column index, which the keyboard model needs to move the focus. A custom table that renders cells differently can implement the same adapter, so the keyboard model keeps working. Keep the adapter in sync with the DOM when rows change.

## 134: How does the notification service pick a timeout for a smart notification?

The service calls `getSmartTimeout` with the content object, and the timeout is added to the `duration` you set. The smart value depends on the notification content, so a long message stays longer on the screen. Read the implementation in your version before you rely on an exact time. Set `smart` to `false` and a fixed `duration` when the timing must be exact, such as in a test.

## 135: Why can a nested layer look wrong after a theme change?

Layers read their background from the theme that wraps them, so a layer placed outside the theme uses the page theme, not its own. A theme set on a child does not change a layer that sits above it. Check the nesting order in the template when the colors look wrong. Move the theme to the outer element, and keep the layers inside it.

## 136: What should you check before you accept icon descriptors from an API?

An icon descriptor is data that the app renders, so treat remote data as untrusted. Validate the name and the size before you register the descriptor, and do not register markup that you have not checked. If the icons come from your design system, bundle them with the app, and avoid fetching them at runtime. This keeps the icon set reviewable.

## 137: How do you handle a peer dependency conflict after an Angular upgrade?

Check the peer range of `carbon-components-angular` in the installed package, which lists Angular 20, 21 and 22 at the time of this version. If your app uses another Angular version, pick a Carbon version whose peer range covers it, or wait for a release that does. Do not force the install with flags as the fix, because the mismatch shows up later as runtime errors. Keep `@carbon/styles` on a version that matches the peer range as well.

## 138: How do you move from an old Carbon Angular version to v6?

The README matrix lists the Carbon Components Angular lines and the Angular versions each one supports. Move through the versions in order where the gap is large, and read the release notes for each major line. Plan a separate change for the Angular upgrade, the Carbon upgrade and the styles upgrade. Test after each step, so a failure is easy to trace to one change.

## 139: What changes when an app used the old carbon-components Sass package?

The README now sets up the styles from `@carbon/styles`, and it gives the `config` and `styles` entry points. Older guides import `carbon-components` in `src/styles.scss`, and that path is not the current setup. Replace the import with the `@use` lines from the README, and check the `font-path` and the flexbox grid flag. Remove any `node-sass` build step, since the v11 styles use Dart Sass.

## 140: Which @carbon/styles version should a v6 app use?

The package's peer range is `^1.97.0`, so any 1.x release from 1.97 on satisfies it. The current styles package in the npm registry is 1.122.0. Use the newest 1.x release that your build accepts, and install the same version for the styles and the components. Check the Carbon release notes if a styles update changes a token that your app uses.

## 141: Is Carbon Components Angular still actively maintained?

Yes. The release list on GitHub shows v6.0.0 and several v5 patch releases in November, and the README marks v5 and v6 as the lines with active support. The v6.0.0 release notes describe the Angular 20 upgrade and the move to Node 22. Check the release page before you adopt it, because the newest release is the best guide to the current state.

## 142: Does Carbon Components Angular keep up with the latest Angular releases?

The v6 peer range covers Angular 20, 21 and 22, so the library tracks recent Angular majors. The README matrix shows v5 supporting the same newer majors, and v6 added Angular 20. Before you adopt a brand-new Angular major, check the peer range in the latest release. A major that is not in the range needs a Carbon release first.

## 143: When should a team choose Carbon Components Angular over Angular Material?

Choose Carbon when the product follows the IBM Carbon design language, or when the team already uses `@carbon/styles` in other apps. Carbon gives a set of data-heavy components, such as the data table, the UI shell and the notifications, with one token system. Choose Angular Material when you want its design language and its own theming API. The team should compare the components the product needs, not the count of components.

## 144: How does Carbon Components Angular compare with @carbon/react?

`@carbon/react` is the React package for the same design system, and the v11 migration guide says it already includes the Sass that `@carbon/styles` ships. The Angular package has its own components, selectors and services, so the APIs do not match. The shared part is the design tokens and the styles. A team that uses both can keep one design language across the two frameworks.

## 145: How do you audit a Carbon Angular page for accessibility?

Start with the keyboard: tab through the page, open each modal, and check the focus order and the Escape key. Then check the labels, such as `ariaLabel` on modals and side navigation, and `ariaLabelledby` on tables. Run an automated checker for the basics, then use a screen reader on the main flows. Record each issue with the component name and the version, so the fix is easy to find.

## 146: How do you keep a large Carbon form responsive?

Use OnPush components for the form parts, and keep the form state in one place. Avoid recalculating validation on each keystroke for the whole form, and validate on blur or on submit for slow checks. Give each field a stable `track` key in `@for`, so Angular does not rebuild fields that did not change. Measure the form with the browser profiler, and fix the slow part first.

## 147: How do you move a Bootstrap page to Carbon?

Map the Bootstrap layout to the Carbon grid first, because the grid classes and spacing differ. Replace the buttons, inputs and cards with the Carbon components one section at a time, and keep the old page working until the new one passes review. Check the color tokens, since Carbon's themes use their own palette. Test each section with the keyboard and a screen reader before you remove the old markup.

## 148: How do you run two design systems on one page without style conflicts?

Set a different Sass `$prefix` for one of them, if you build its styles yourself, so the class names do not collide. Scope the Carbon theme to a container with `cdsTheme`, so the tokens apply only inside it. Check for global resets, because `$css--reset` changes the margins for the whole page. Test the page after each change, since shared element selectors can still clash.

## 149: A Carbon component does not render. What do you check first?

Check the imports first, because standalone components must appear in the `imports` array of the component that uses them. Then check the styles: the Sass config must come before the styles import, and the theme must be applied to the root. For a modal or a notification, check that the `cds-placeholder` is in the template. Finally, check the console for an error about a missing icon or a missing provider.

## 150: What do you check before you ship a Carbon Components Angular release?

Check the Angular, Carbon components and `@carbon/styles` versions against the peer ranges. Run the build with the config and the styles in place, and check that every icon name and every removed token is resolved. Test the keyboard path, the focus in each modal, and the labels on tables and navigation. Test the main pages in the light and the dark theme, and measure the bundle size for the features you import.
