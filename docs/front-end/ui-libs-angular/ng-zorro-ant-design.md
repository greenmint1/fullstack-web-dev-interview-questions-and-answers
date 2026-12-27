# NG-ZORRO (Ant Design) Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 interview questions and answers about NG-ZORRO, the Angular implementation of the Ant Design system. The questions are split into 50 easy, 50 moderate and 50 advanced. The answers target `ng-zorro-antd` 22.2.1, which supports Angular 22 and uses standalone components, signal inputs and zoneless-friendly code.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is NG-ZORRO, and how does it relate to Ant Design?](#1-what-is-ng-zorro-and-how-does-it-relate-to-ant-design)
- [2: Which Angular version does ng-zorro-antd 22 support?](#2-which-angular-version-does-ng-zorro-antd-22-support)
- [3: How do you add NG-ZORRO to an existing Angular project?](#3-how-do-you-add-ng-zorro-to-an-existing-angular-project)
- [4: What options does the ng add schematic accept?](#4-what-options-does-the-ng-add-schematic-accept)
- [5: How do you use a single component in a standalone Angular component?](#5-how-do-you-use-a-single-component-in-a-standalone-angular-component)
- [6: Do you still need NgModules to use NG-ZORRO?](#6-do-you-still-need-ngmodules-to-use-ng-zorro)
- [7: What does the nz-button attribute do, and what values does nzType accept?](#7-what-does-the-nz-button-attribute-do-and-what-values-does-nztype-accept)
- [8: How do you show a loading state on a button?](#8-how-do-you-show-a-loading-state-on-a-button)
- [9: How do you display an icon with NG-ZORRO?](#9-how-do-you-display-an-icon-with-ng-zorro)
- [10: How do you register icons so nz-icon can find them?](#10-how-do-you-register-icons-so-nz-icon-can-find-them)
- [11: What does nz-space do?](#11-what-does-nz-space-do)
- [12: How does the 24-column grid work in NG-ZORRO?](#12-how-does-the-24-column-grid-work-in-ng-zorro)
- [13: How do you build a page shell with a sidebar?](#13-how-do-you-build-a-page-shell-with-a-sidebar)
- [14: What is the purpose of nz-menu, and how does its mode work?](#14-what-is-the-purpose-of-nz-menu-and-how-does-its-mode-work)
- [15: How do you create tabs with NG-ZORRO?](#15-how-do-you-create-tabs-with-ng-zorro)
- [16: How do you show a status message for a user action?](#16-how-do-you-show-a-status-message-for-a-user-action)
- [17: How is NzNotificationService different from NzMessageService?](#17-how-is-nznotificationservice-different-from-nzmessageservice)
- [18: How do you open a modal dialog with NG-ZORRO?](#18-how-do-you-open-a-modal-dialog-with-ng-zorro)
- [19: What does a drawer do, and how is it different from a modal?](#19-what-does-a-drawer-do-and-how-is-it-different-from-a-modal)
- [20: How do you open a drawer with NzDrawerService?](#20-how-do-you-open-a-drawer-with-nzdrawerservice)
- [21: What is nz-table, and what are its main inputs?](#21-what-is-nz-table-and-what-are-its-main-inputs)
- [22: How do you add a sortable column to nz-table?](#22-how-do-you-add-a-sortable-column-to-nz-table)
- [23: How do you add a filter to a table column?](#23-how-do-you-add-a-filter-to-a-table-column)
- [24: How do you select rows in nz-table?](#24-how-do-you-select-rows-in-nz-table)
- [25: How do you enable pagination in nz-table for data that is already in memory?](#25-how-do-you-enable-pagination-in-nz-table-for-data-that-is-already-in-memory)
- [26: How do you bind a text input to a form value with NG-ZORRO?](#26-how-do-you-bind-a-text-input-to-a-form-value-with-ng-zorro)
- [27: What does nzStatus do on an input?](#27-what-does-nzstatus-do-on-an-input)
- [28: How do you build a search box with an icon and a search button?](#28-how-do-you-build-a-search-box-with-an-icon-and-a-search-button)
- [29: How do you use nz-input-number?](#29-how-do-you-use-nz-input-number)
- [30: How do you create a select box with a list of options?](#30-how-do-you-create-a-select-box-with-a-list-of-options)
- [31: What select modes does nz-select support?](#31-what-select-modes-does-nz-select-support)
- [32: How do you add a checkbox or a group of checkboxes?](#32-how-do-you-add-a-checkbox-or-a-group-of-checkboxes)
- [33: How do you create radio buttons?](#33-how-do-you-create-radio-buttons)
- [34: How do you create a date picker and a range picker?](#34-how-do-you-create-a-date-picker-and-a-range-picker)
- [35: How do you use a switch component?](#35-how-do-you-use-a-switch-component)
- [36: What does nz-form-item do?](#36-what-does-nz-form-item-do)
- [37: How do you show a validation error message in a form?](#37-how-do-you-show-a-validation-error-message-in-a-form)
- [38: How do you mark a field as required in an NG-ZORRO form?](#38-how-do-you-mark-a-field-as-required-in-an-ng-zorro-form)
- [39: What does the nz-form-control validatingTip do?](#39-what-does-the-nz-form-control-validatingtip-do)
- [40: How do you put an icon inside a button?](#40-how-do-you-put-an-icon-inside-a-button)
- [41: How do you create a basic card?](#41-how-do-you-create-a-basic-card)
- [42: What does nz-tag do?](#42-what-does-nz-tag-do)
- [43: How do you show an alert message?](#43-how-do-you-show-an-alert-message)
- [44: How do you show a loading spinner over part of the page?](#44-how-do-you-show-a-loading-spinner-over-part-of-the-page)
- [45: How do you show a progress bar?](#45-how-do-you-show-a-progress-bar)
- [46: How do you show a step-by-step process?](#46-how-do-you-show-a-step-by-step-process)
- [47: How do you show a badge with a count?](#47-how-do-you-show-a-badge-with-a-count)
- [48: How do you show an avatar?](#48-how-do-you-show-an-avatar)
- [49: How do you show an empty state when a list has no items?](#49-how-do-you-show-an-empty-state-when-a-list-has-no-items)
- [50: How do you show a tooltip on a button?](#50-how-do-you-show-a-tooltip-on-a-button)

### Moderate Questions (51-100)

- [51: Which stylesheet files does ng-zorro-antd ship, and what is each one for?](#51-which-stylesheet-files-does-ng-zorro-antd-ship-and-what-is-each-one-for)
- [52: How do you turn on the dark theme?](#52-how-do-you-turn-on-the-dark-theme)
- [53: How do you change the primary color without a Less build?](#53-how-do-you-change-the-primary-color-without-a-less-build)
- [54: How do you change the primary color for one section of a page?](#54-how-do-you-change-the-primary-color-for-one-section-of-a-page)
- [55: How do you make the whole app use compact spacing?](#55-how-do-you-make-the-whole-app-use-compact-spacing)
- [56: How do you set a global default for component inputs with provideNzConfig?](#56-how-do-you-set-a-global-default-for-component-inputs-with-providenzconfig)
- [57: What does nzDuration control for a message, and how do you change it for one call?](#57-what-does-nzduration-control-for-a-message-and-how-do-you-change-it-for-one-call)
- [58: How do you set the locale for the whole app?](#58-how-do-you-set-the-locale-for-the-whole-app)
- [59: How do you change the language at runtime?](#59-how-do-you-change-the-language-at-runtime)
- [60: Why does NG-ZORRO 22 need a date adapter, and which ones exist?](#60-why-does-ng-zorro-22-need-a-date-adapter-and-which-ones-exist)
- [61: How do you use the native date adapter instead of date-fns?](#61-how-do-you-use-the-native-date-adapter-instead-of-date-fns)
- [62: Can you change the date format of nz-date-picker?](#62-can-you-change-the-date-format-of-nz-date-picker)
- [63: How do you register a set of icons that the app needs?](#63-how-do-you-register-a-set-of-icons-that-the-app-needs)
- [64: How do you load icons from an iconfont script instead of bundling them?](#64-how-do-you-load-icons-from-an-iconfont-script-instead-of-bundling-them)
- [65: How do you set a fixed height on a table body with a vertical scroll bar?](#65-how-do-you-set-a-fixed-height-on-a-table-body-with-a-vertical-scroll-bar)
- [66: How do you render a very large table efficiently?](#66-how-do-you-render-a-very-large-table-efficiently)
- [67: How do you switch an nz-table to server-side paging?](#67-how-do-you-switch-an-nz-table-to-server-side-paging)
- [68: How do you handle sorting and filtering on the server with nz-table?](#68-how-do-you-handle-sorting-and-filtering-on-the-server-with-nz-table)
- [69: How do you choose between nz-table pagination types?](#69-how-do-you-choose-between-nz-table-pagination-types)
- [70: How do you show a summary row under a table?](#70-how-do-you-show-a-summary-row-under-a-table)
- [71: How do you use nz-form with Angular reactive forms?](#71-how-do-you-use-nz-form-with-angular-reactive-forms)
- [72: How do you show an error state on an nz-select inside a form?](#72-how-do-you-show-an-error-state-on-an-nz-select-inside-a-form)
- [73: How does nzNoColon change the form labels?](#73-how-does-nznocolon-change-the-form-labels)
- [74: How do you open a modal and get a value back from it?](#74-how-do-you-open-a-modal-and-get-a-value-back-from-it)
- [75: How do you pass data into a modal's content component?](#75-how-do-you-pass-data-into-a-modals-content-component)
- [76: How do you build a checkable tree with nz-tree?](#76-how-do-you-build-a-checkable-tree-with-nz-tree)
- [77: How do you use nz-tree-select with a list of nodes?](#77-how-do-you-use-nz-tree-select-with-a-list-of-nodes)
- [78: How do you use nz-cascader for a multi-level choice?](#78-how-do-you-use-nz-cascader-for-a-multi-level-choice)
- [79: How do you load cascader children only when the user opens a branch?](#79-how-do-you-load-cascader-children-only-when-the-user-opens-a-branch)
- [80: How do you build a transfer list with nz-transfer?](#80-how-do-you-build-a-transfer-list-with-nz-transfer)
- [81: How do you upload files with nz-upload?](#81-how-do-you-upload-files-with-nz-upload)
- [82: How do you send uploads through HttpClient instead of a URL?](#82-how-do-you-send-uploads-through-httpclient-instead-of-a-url)
- [83: How do you add a date and time picker that also selects the time?](#83-how-do-you-add-a-date-and-time-picker-that-also-selects-the-time)
- [84: How do you use nz-time-picker on its own?](#84-how-do-you-use-nz-time-picker-on-its-own)
- [85: What does nz-auto-complete do, and how is it different from nz-select?](#85-what-does-nz-auto-complete-do-and-how-is-it-different-from-nz-select)
- [86: How do you show a mention list while the user types @ in a text area?](#86-how-do-you-show-a-mention-list-while-the-user-types--in-a-text-area)
- [87: How do you build a carousel that changes slides on its own?](#87-how-do-you-build-a-carousel-that-changes-slides-on-its-own)
- [88: How do you create an accordion with nz-collapse?](#88-how-do-you-create-an-accordion-with-nz-collapse)
- [89: How do you make an element stick to the top of the screen with nz-affix?](#89-how-do-you-make-an-element-stick-to-the-top-of-the-screen-with-nz-affix)
- [90: How do you build a page header with a title, a subtitle and breadcrumbs?](#90-how-do-you-build-a-page-header-with-a-title-a-subtitle-and-breadcrumbs)
- [91: How do you show key and value details with nz-descriptions?](#91-how-do-you-show-key-and-value-details-with-nz-descriptions)
- [92: How do you show a number with a title and a prefix using nz-statistic?](#92-how-do-you-show-a-number-with-a-title-and-a-prefix-using-nz-statistic)
- [93: How do you show a result page after an action with nz-result?](#93-how-do-you-show-a-result-page-after-an-action-with-nz-result)
- [94: How do you show a placeholder while content loads with nz-skeleton?](#94-how-do-you-show-a-placeholder-while-content-loads-with-nz-skeleton)
- [95: How do you ask the user to confirm an action inline with nz-popconfirm?](#95-how-do-you-ask-the-user-to-confirm-an-action-inline-with-nz-popconfirm)
- [96: How do you add a dropdown menu to a button?](#96-how-do-you-add-a-dropdown-menu-to-a-button)
- [97: How do you show a segmented control with nz-segmented?](#97-how-do-you-show-a-segmented-control-with-nz-segmented)
- [98: How do you make a resizable split layout with nz-splitter?](#98-how-do-you-make-a-resizable-split-layout-with-nz-splitter)
- [99: How do you show a watermark on a page with nz-watermark?](#99-how-do-you-show-a-watermark-on-a-page-with-nz-watermark)
- [100: How do you show a QR code with nz-qrcode?](#100-how-do-you-show-a-qr-code-with-nz-qrcode)

### Advanced Questions (101-150)

- [101: How does NG-ZORRO's global config work internally?](#101-how-does-ng-zorros-global-config-work-internally)
- [102: How do you give nz-spin a custom loading indicator?](#102-how-do-you-give-nz-spin-a-custom-loading-indicator)
- [103: Does NG-ZORRO 22 support zoneless applications?](#103-does-ng-zorro-22-support-zoneless-applications)
- [104: How do you check that a component works with zoneless change detection?](#104-how-do-you-check-that-a-component-works-with-zoneless-change-detection)
- [105: How does NG-ZORRO support server-side rendering?](#105-how-does-ng-zorro-support-server-side-rendering)
- [106: What causes hydration problems with NG-ZORRO components?](#106-what-causes-hydration-problems-with-ng-zorro-components)
- [107: How do you avoid a flash of wrong theme during SSR?](#107-how-do-you-avoid-a-flash-of-wrong-theme-during-ssr)
- [108: What performance cost does nz-table have with large data sets?](#108-what-performance-cost-does-nz-table-have-with-large-data-sets)
- [109: What does nzVirtualForTrackBy do, and why does it matter?](#109-what-does-nzvirtualfortrackby-do-and-why-does-it-matter)
- [110: How do you keep the table selection when the data is replaced from the server?](#110-how-do-you-keep-the-table-selection-when-the-data-is-replaced-from-the-server)
- [111: How do you test NG-ZORRO components without animations?](#111-how-do-you-test-ng-zorro-components-without-animations)
- [112: How do you test icons in unit tests?](#112-how-do-you-test-icons-in-unit-tests)
- [113: How do you test a modal that a component opens with NzModalService?](#113-how-do-you-test-a-modal-that-a-component-opens-with-nzmodalservice)
- [114: What does nzCloseOnNavigation do when the route changes?](#114-what-does-nzcloseonnavigation-do-when-the-route-changes)
- [115: How do you run code after NG-ZORRO renders its overlays?](#115-how-do-you-run-code-after-ng-zorro-renders-its-overlays)
- [116: How does NzDrawerService work alongside NzModalService when overlays are nested?](#116-how-does-nzdrawerservice-work-alongside-nzmodalservice-when-overlays-are-nested)
- [117: When does a message or notification close on its own, and what are the defaults?](#117-when-does-a-message-or-notification-close-on-its-own-and-what-are-the-defaults)
- [118: How do you make a custom icon with the same API as built-in icons?](#118-how-do-you-make-a-custom-icon-with-the-same-api-as-built-in-icons)
- [119: What is NzIconPatchService for?](#119-what-is-nziconpatchservice-for)
- [120: How do you disable the ripple effect on buttons?](#120-how-do-you-disable-the-ripple-effect-on-buttons)
- [121: How do you set the date adapter so that date pickers format dates in a custom way?](#121-how-do-you-set-the-date-adapter-so-that-date-pickers-format-dates-in-a-custom-way)
- [122: How do you unit test a component that has a date picker, now that v22 needs an adapter?](#122-how-do-you-unit-test-a-component-that-has-a-date-picker-now-that-v22-needs-an-adapter)
- [123: What does the ng update step change for NG-ZORRO 22?](#123-what-does-the-ng-update-step-change-for-ng-zorro-22)
- [124: What is the Node.js requirement for NG-ZORRO 22?](#124-what-is-the-nodejs-requirement-for-ng-zorro-22)
- [125: Why does the migration guide ask you to update @angular/cdk separately?](#125-why-does-the-migration-guide-ask-you-to-update-angularcdk-separately)
- [126: How is the NG-ZORRO Less source organized?](#126-how-is-the-ng-zorro-less-source-organized)
- [127: What is the difference between ng-zorro-antd.less and ng-zorro-antd.variable.less?](#127-what-is-the-difference-between-ng-zorro-antdless-and-ng-zorro-antdvariableless)
- [128: How do you override the NG-ZORRO Less variables, such as the primary color, at build time?](#128-how-do-you-override-the-ng-zorro-less-variables-such-as-the-primary-color-at-build-time)
- [129: Why should you not style NG-ZORRO internals with ::ng-deep?](#129-why-should-you-not-style-ng-zorro-internals-with-ng-deep)
- [130: How does NG-ZORRO inject its theme styles when a strict CSP is in place?](#130-how-does-ng-zorro-inject-its-theme-styles-when-a-strict-csp-is-in-place)
- [131: What is the risk of putting user text in an nz-table cell as HTML?](#131-what-is-the-risk-of-putting-user-text-in-an-nz-table-cell-as-html)
- [132: How does NG-ZORRO support keyboard use in a modal?](#132-how-does-ng-zorro-support-keyboard-use-in-a-modal)
- [133: What accessibility checks should you run on an NG-ZORRO form?](#133-what-accessibility-checks-should-you-run-on-an-ng-zorro-form)
- [134: What does the ng generate ng-zorro-antd:sidemenu schematic give you?](#134-what-does-the-ng-generate-ng-zorro-antdsidemenu-schematic-give-you)
- [135: What does the add-icon-assets schematic do?](#135-what-does-the-add-icon-assets-schematic-do)
- [136: What do the ng-update migration rules cover?](#136-what-do-the-ng-update-migration-rules-cover)
- [137: How do secondary entry points help with bundle size?](#137-how-do-secondary-entry-points-help-with-bundle-size)
- [138: How does the dynamicIcon option change the icon setup?](#138-how-does-the-dynamicicon-option-change-the-icon-setup)
- [139: Why does an nz-space-compact group look wrong when children have different heights?](#139-why-does-an-nz-space-compact-group-look-wrong-when-children-have-different-heights)
- [140: How do you show validation status from a form control in a custom component?](#140-how-do-you-show-validation-status-from-a-form-control-in-a-custom-component)
- [141: How do you turn off the automatic form tips for a whole form?](#141-how-do-you-turn-off-the-automatic-form-tips-for-a-whole-form)
- [142: How do you define a custom validation message for the whole app?](#142-how-do-you-define-a-custom-validation-message-for-the-whole-app)
- [143: How do you handle many table rows with nzVirtualMinBufferPx and nzVirtualMaxBufferPx?](#143-how-do-you-handle-many-table-rows-with-nzvirtualminbufferpx-and-nzvirtualmaxbufferpx)
- [144: What is the trade-off between nzFrontPagination and server-side paging?](#144-what-is-the-trade-off-between-nzfrontpagination-and-server-side-paging)
- [145: How do you approach a page that must show a large dashboard with several statistics?](#145-how-do-you-approach-a-page-that-must-show-a-large-dashboard-with-several-statistics)
- [146: How do you migrate a project from NgModule imports to standalone imports?](#146-how-do-you-migrate-a-project-from-ngmodule-imports-to-standalone-imports)
- [147: How do you choose between NG-ZORRO and Angular Material for a new internal tool?](#147-how-do-you-choose-between-ng-zorro-and-angular-material-for-a-new-internal-tool)
- [148: How do you give table columns stable widths so the layout does not shift?](#148-how-do-you-give-table-columns-stable-widths-so-the-layout-does-not-shift)
- [149: A nz-form-control does not show its error after a submit. What do you check?](#149-a-nz-form-control-does-not-show-its-error-after-a-submit-what-do-you-check)
- [150: What should you check before you upgrade NG-ZORRO to a new major version?](#150-what-should-you-check-before-you-upgrade-ng-zorro-to-a-new-major-version)

---

# Easy Questions (1-50)

## 1: What is NG-ZORRO, and how does it relate to Ant Design?

NG-ZORRO is an Angular UI component library that implements the Ant Design visual language and interaction rules. Ant Design is the original React library, and NG-ZORRO ports its components to Angular with the same names, sizes and visual defaults. The package name on npm is `ng-zorro-antd`. It ships more than 70 components, including tables, forms, modals, drawers and layout components.

## 2: Which Angular version does ng-zorro-antd 22 support?

The 22.x line targets Angular 22. The package declares peer dependencies on @angular/core, @angular/common, @angular/forms, @angular/router and @angular/platform-browser at ^22.0.0, and it depends on @angular/cdk at ^22.0.0. It also needs rxjs ^6.5.3 or ^7.4.0. The major version of NG-ZORRO follows the major version of Angular, so an Angular 21 project should stay on the 21 line.

## 3: How do you add NG-ZORRO to an existing Angular project?

The quickest path is the Angular CLI schematic. Run ng add `ng-zorro-antd` in the project root. The schematic installs the package, adds the global styles and sets up the app config. You can also install it by hand with npm install `ng-zorro-antd` and then add the stylesheet to the styles array in angular.json.

```bash
ng add ng-zorro-antd
```

## 4: What options does the ng add schematic accept?

The schematic accepts several flags. skipPackageJson leaves package.json alone, skipInstall skips npm install, dynamicIcon turns on dynamic loading of icons, theme sets up a custom theme file, and locale adds a locale to the app config, with en_US as the default. The dynamicIcon, theme and locale options also ask a question in the terminal when you run the command without them.

```bash
ng add ng-zorro-antd --locale=en_US --dynamicIcon=true --skipInstall
```

## 5: How do you use a single component in a standalone Angular component?

Each component has its own entry point under `ng-zorro-antd`, such as `ng-zorro-antd/button`. Import the component class in the imports array of a standalone component. You do not need an NgModule.

```ts
import { Component } from "@angular/core";
import { NzButtonComponent } from "ng-zorro-antd/button";

@Component({
  selector: "app-save",
  imports: [NzButtonComponent],
  template: `<button nz-button nzType="primary">Save</button>`,
})
export class SaveComponent {}
```

## 6: Do you still need NgModules to use NG-ZORRO?

No. Every component is standalone, so you import the class you need directly. The NgModule exports such as `NzButtonModule` and `NzTableModule` still exist for older code bases. Mention them only as legacy when you review a project that still uses NgModules.

## 7: What does the nz-button attribute do, and what values does nzType accept?

The `nz-button` attribute selector turns a native button into an Ant Design styled button. The `nzType` input takes the values primary, default, dashed, text and link. The `nzDanger`, `nzGhost` and `nzBlock` inputs change the color, background and width. `nzSize` accepts the sizes large, default and small.

```html
<button nz-button nzType="primary" nzSize="large">Create</button>
<button nz-button nzType="dashed" nzDanger>Delete</button>
<button nz-button nzType="default" nzBlock>Full width</button>
```

## 8: How do you show a loading state on a button?

Set the `nzLoading` input on the `nz-button` element. While it is true, the button shows a spinner and blocks clicks. Bind it to a signal or a boolean field so the state follows the request.

```ts
import { Component, signal } from "@angular/core";
import { NzButtonComponent } from "ng-zorro-antd/button";

@Component({
  selector: "app-submit",
  imports: [NzButtonComponent],
  template: `<button
    nz-button
    nzType="primary"
    [nzLoading]="saving()"
    (click)="save()"
  >
    Submit
  </button>`,
})
export class SubmitComponent {
  readonly saving = signal(false);

  save(): void {
    this.saving.set(true);
    setTimeout(() => this.saving.set(false), 1000);
  }
}
```

## 9: How do you display an icon with NG-ZORRO?

Use the `nz-icon` component from `ng-zorro-antd/icon`, or the `nz-icon` attribute on an element. The `nzType` input takes the icon name, such as search or user. The `nzTheme` input takes outline, fill or twotone. Icons must be registered first, which the next question covers.

```html
<nz-icon nzType="search" nzTheme="outline" />
<nz-icon nzType="check-circle" nzTheme="fill" />
```

## 10: How do you register icons so nz-icon can find them?

Use `provideNzIcons` with the icon definitions from @ant-design/icons-angular/icons. Put the provider in the app config. Each definition is an exported constant such as SearchOutline or UserOutline. Only icons you list are bundled, which keeps the build small.

```ts
import { ApplicationConfig } from "@angular/core";
import { provideNzIcons } from "ng-zorro-antd/icon";
import { SearchOutline, UserOutline } from "@ant-design/icons-angular/icons";

export const appConfig: ApplicationConfig = {
  providers: [provideNzIcons([SearchOutline, UserOutline])],
};
```

## 11: What does nz-space do?

`nz-space` puts a set of children in a row or column with an even gap. The `nzDirection` input chooses horizontal or vertical. `nzSize` sets the gap, `nzAlign` sets cross-axis alignment, `nzSplit` adds a separator between items, and `nzWrap` lets items flow onto a new line.

```html
<nz-space nzDirection="horizontal" nzSize="small" [nzWrap]="true">
  <button *nzSpaceItem nz-button nzType="primary">Save</button>
  <button *nzSpaceItem nz-button>Cancel</button>
</nz-space>
```

## 12: How does the 24-column grid work in NG-ZORRO?

The grid uses `nz-row` and `nz-col`. Each row is split into 24 units, and a column takes a span of those units with `nzSpan`. The `nzGutter` input on the row sets the spacing. Breakpoint inputs such as `nzXs`, `nzSm`, `nzMd`, `nzLg` and `nzXl` change the span at each screen width.

```html
<div nz-row [nzGutter]="16">
  <div nz-col nzXs="24" nzMd="12" nzLg="8">Card A</div>
  <div nz-col nzXs="24" nzMd="12" nzLg="8">Card B</div>
  <div nz-col nzXs="24" nzMd="24" nzLg="8">Card C</div>
</div>
```

## 13: How do you build a page shell with a sidebar?

Use `nz-layout` with `nz-header`, `nz-sider` and `nz-content`. The sider can collapse through the `nzCollapsible` input and the `nzCollapsed` input for the starting state. The `nzCollapsedWidth` input sets the width of the collapsed sider.

```html
<nz-layout>
  <nz-sider nzCollapsible [(nzCollapsed)]="collapsed" nzWidth="220px"
    >Menu</nz-sider
  >
  <nz-layout>
    <nz-header>Header</nz-header>
    <nz-content>Page body</nz-content>
  </nz-layout>
</nz-layout>
```

## 14: What is the purpose of nz-menu, and how does its mode work?

`nz-menu` renders navigation items with `nz-menu-item`, `nz-submenu` and `nz-menu-group`. The `nzMode` input takes vertical, horizontal or inline. The `nzTheme` input takes light or dark, and `nzInlineCollapsed` collapses an inline menu to icons only. Menu items can also set `nzSelected` to highlight the current route.

```html
<ul nz-menu nzMode="inline" nzTheme="light">
  <li nz-menu-item nzSelected>Dashboard</li>
  <li nz-submenu nzTitle="Settings">
    <ul>
      <li nz-menu-item>Profile</li>
    </ul>
  </li>
</ul>
```

## 15: How do you create tabs with NG-ZORRO?

Wrap `nz-tab` elements in an `nz-tabs` element. Each `nz-tab` takes a `nzTitle`, and the content goes inside the tab. `nzType` accepts line, card and editable-card, and `nzSize` sets the size. Listen to `nzSelectedIndexChange` when you need the current index.

```html
<nz-tabs nzType="card" (nzSelectedIndexChange)="onTab($event)">
  <nz-tab nzTitle="Overview">Overview content</nz-tab>
  <nz-tab nzTitle="Details">Details content</nz-tab>
</nz-tabs>
```

## 16: How do you show a status message for a user action?

Use the `NzMessageService` for short, temporary messages at the top of the page. Inject it with inject() and call success, error, info, warning or loading. Each call returns a message reference, and the default duration comes from the global message config.

```ts
import { Component, inject } from "@angular/core";
import { NzMessageService } from "ng-zorro-antd/message";

@Component({
  selector: "app-save-note",
  template: `<button nz-button (click)="save()">Save</button>`,
})
export class SaveNoteComponent {
  private readonly message = inject(NzMessageService);

  save(): void {
    this.message.success("Note saved");
  }
}
```

## 17: How is NzNotificationService different from NzMessageService?

Messages are short and appear at the top of the screen. Notifications are larger boxes with a title and a description, and they appear in a corner of the screen until closed. Use `NzNotificationService.create` or one of its helper methods such as success, error and info. The first argument is the title and the second is the description.

## 18: How do you open a modal dialog with NG-ZORRO?

Use `NzModalService.create`, or confirm for a short yes or no question. Pass `nzTitle`, `nzContent` and `nzOnOk`. The service returns an `NzModalRef` that you can use to close the modal or listen to afterClose. Use `NZ_MODAL_DATA` to read the data you pass to the modal content.

```ts
import { Component, inject } from "@angular/core";
import { NzModalService } from "ng-zorro-antd/modal";

@Component({
  selector: "app-delete",
  template: `<button nz-button nzDanger (click)="confirmDelete()">
    Delete
  </button>`,
})
export class DeleteComponent {
  private readonly modal = inject(NzModalService);

  confirmDelete(): void {
    this.modal.confirm({
      nzTitle: "Delete this item?",
      nzContent: "This cannot be undone.",
      nzOkDanger: true,
      nzOnOk: () => console.log("deleted"),
    });
  }
}
```

## 19: What does a drawer do, and how is it different from a modal?

A drawer slides in from an edge of the screen. The `nzPlacement` input takes left, right, top or bottom, and `nzSize` takes default or large. A modal sits in the middle of the screen and blocks the page. Drawers suit side panels and forms that need the page visible behind them.

## 20: How do you open a drawer with NzDrawerService?

Call `NzDrawerService.create` with `nzTitle`, `nzContent`, `nzPlacement` and `nzData`. The drawer content reads the data through the `NZ_DRAWER_DATA` token. The returned `NzDrawerRef` has a close method, and afterClose emits the result when the drawer closes.

```ts
import { Component, inject } from "@angular/core";
import { NzDrawerService } from "ng-zorro-antd/drawer";

@Component({
  selector: "app-open-details",
  template: `<button nz-button (click)="open()">Details</button>`,
})
export class OpenDetailsComponent {
  private readonly drawer = inject(NzDrawerService);

  open(): void {
    const ref = this.drawer.create({
      nzTitle: "Order details",
      nzPlacement: "right",
      nzWidth: 480,
      nzContent: DetailsContentComponent,
      nzData: { id: 42 },
    });
    ref.afterClose.subscribe(() => console.log("closed"));
  }
}
```

## 21: What is nz-table, and what are its main inputs?

`nz-table` is the data table component. The main input is `nzData`, which takes the rows as an array. `nzPageSize` and `nzPageIndex` control pagination, and `nzTotal` is the total row count for server-side paging. `nzLoading` shows a loading overlay, and `nzBordered` draws borders around cells.

```html
<nz-table #basicTable [nzData]="rows" [nzBordered]="true" [nzLoading]="loading">
  <thead>
    <tr>
      <th>Name</th>
      <th>Age</th>
    </tr>
  </thead>
  <tbody>
    @for (row of basicTable.data; track row.id) {
    <tr>
      <td>{{ row.name }}</td>
      <td>{{ row.age }}</td>
    </tr>
    }
  </tbody>
</nz-table>
```

## 22: How do you add a sortable column to nz-table?

Give the th element an `nzColumnKey` and an `nzSortFn`. The `nzSortFn` function takes two rows and returns a number, the same as a normal sort comparator. For server-side sorting, set `nzSortFn` to true, which turns off the built-in comparison, and read the `nzQueryParams` output to request sorted data. Use `nzSortDirections` to control the order of the sort states.

```html
<th nzColumnKey="age" [nzSortFn]="sortAge">Age</th>
```

```ts
sortAge = (a: { age: number }, b: { age: number }): number => a.age - b.age;
```

## 23: How do you add a filter to a table column?

Set `nzFilters` on the th element to a list of options with text and value. The `nzFilterFn` input decides whether a row matches the selected filters. The `nzFilterMultiple` input allows more than one selected value, and it is true by default.

```html
<th
  nzColumnKey="status"
  [nzFilters]="statusFilters"
  [nzFilterFn]="filterStatus"
  [nzFilterMultiple]="false"
>
  Status
</th>
```

## 24: How do you select rows in nz-table?

Add `nzShowCheckbox` on a td element in the body row, and keep a list of selected keys. Add a header checkbox on the first th. The `nz-table-selection` component is used for header selection controls. Bind the row checkbox to the `nzChecked` input and listen to `nzCheckedChange` to track changes.

```html
<tr *ngFor="let row of basicTable.data">
  <td [nzChecked]="isChecked(row)" (nzCheckedChange)="toggle(row, $event)"></td>
  <td>{{ row.name }}</td>
</tr>
```

## 25: How do you enable pagination in nz-table for data that is already in memory?

Leave `nzFrontPagination` on its default of true. `nz-table` then slices the data that you pass to `nzData` into pages. Set `nzPageSize` for the number of rows per page. Use `nzShowSizeChanger` to let users change the size and `nzPageSizeOptions` to set the choices.

```html
<nz-table
  #pagedTable
  [nzData]="rows"
  [nzPageSize]="10"
  [nzShowSizeChanger]="true"
  [nzPageSizeOptions]="[10, 20, 50]"
>
  <thead>
    <tr>
      <th>Name</th>
    </tr>
  </thead>
  <tbody>
    @for (row of pagedTable.data; track row.id) {
    <tr>
      <td>{{ row.name }}</td>
    </tr>
    }
  </tbody>
</nz-table>
```

## 26: How do you bind a text input to a form value with NG-ZORRO?

Use the `nz-input` directive on a native input element, with a template or reactive forms binding. The input picks up the Angular form control and the NG-ZORRO styles. Use `nzSize` to set the height and `nzStatus` to show an error state.

```html
<input nz-input placeholder="Full name" [(ngModel)]="name" />
<input nz-input nzSize="large" nzStatus="error" [formControl]="emailControl" />
```

## 27: What does nzStatus do on an input?

`nzStatus` sets the visual state of the input. The values are an empty string for the normal state, error for red borders, and warning for yellow borders. Use it to show validation results without extra CSS. It is independent of the form status that `nz-form-item` shows.

## 28: How do you build a search box with an icon and a search button?

Use `nz-input-group` with `nzSuffix` or `nzSearch`. The `nz-input-search` element adds a search button that emits `nzSearch` when the user presses Enter or clicks the button. Bind the `nzSearch` output to a handler in your component.

```html
<nz-input-group [nzSuffix]="suffixIcon">
  <input type="text" nz-input placeholder="Search" />
</nz-input-group>
<ng-template #suffixIcon>
  <nz-icon nzType="search" />
</ng-template>
```

## 29: How do you use nz-input-number?

`nz-input-number` is a numeric input with step buttons. Bind it with ngModel or a form control. The `nzMin`, `nzMax` and `nzStep` inputs set the range and the step size. Use `nzPrecision` to set the number of decimal places.

```html
<nz-input-number
  [(ngModel)]="quantity"
  [nzMin]="1"
  [nzMax]="10"
  [nzStep]="1"
></nz-input-number>
```

## 30: How do you create a select box with a list of options?

Use `nz-select` with `nz-option` children, or with a `nzOptions`-style list in your template. Each option has a `nzLabel` and a `nzValue`. Bind the selected value with ngModel and use `nzPlaceHolder` to show a hint when nothing is selected.

```html
<nz-select [(ngModel)]="city" nzPlaceHolder="Pick a city" nzAllowClear>
  @for (c of cities; track c.code) {
  <nz-option [nzLabel]="c.name" [nzValue]="c.code"></nz-option>
  }
</nz-select>
```

## 31: What select modes does nz-select support?

The `nzMode` input takes default for a single value, multiple for many values shown as tags, and tags for free text values typed by the user. The `nzShowSearch` input turns on typing to filter the list. The `nzAllowClear` input adds a clear button.

## 32: How do you add a checkbox or a group of checkboxes?

Use the `nz-checkbox` component for one box, and the `nz-checkbox-group` component for a list. Bind a single box with ngModel. For a group, pass `nzOptions` as an array of label and value objects, and bind the selected values to ngModel.

```html
<label nz-checkbox [(ngModel)]="agreed">I agree to the terms</label>
<nz-checkbox-group
  [(ngModel)]="roles"
  [nzOptions]="roleOptions"
></nz-checkbox-group>
```

## 33: How do you create radio buttons?

Use `nz-radio-group` with `nz-radio` children, or with a list of options. Each `nz-radio` has a value that the group uses for binding. Set `nzButtonStyle` when you want a button look for the choices.

```html
<nz-radio-group [(ngModel)]="size">
  <label nz-radio nzValue="small">Small</label>
  <label nz-radio nzValue="large">Large</label>
</nz-radio-group>
```

## 34: How do you create a date picker and a range picker?

Use `nz-date-picker` for one date and `nz-range-picker` for a start and end date. Bind them with ngModel. The date library needs an adapter, which is covered in a later question. The picker shows dates in the format set by `nzFormat`.

```html
<nz-date-picker [(ngModel)]="startDate" nzFormat="yyyy-MM-dd"></nz-date-picker>
<nz-range-picker [(ngModel)]="range"></nz-range-picker>
```

## 35: How do you use a switch component?

Use `nz-switch` with ngModel. The `nzCheckedChildren` and `nzUnCheckedChildren` inputs set the text or icon for each state. Use `nzLoading` to show a spinner while the change is saved, and `nzDisabled` to lock the control.

```html
<nz-switch
  [(ngModel)]="enabled"
  nzCheckedChildren="On"
  nzUnCheckedChildren="Off"
></nz-switch>
```

## 36: What does nz-form-item do?

`nz-form-item` is a row inside a form. It groups an `nz-form-label` and an `nz-form-control`. The `nz-form` directive on the parent sets the layout with `nzLayout`, which takes horizontal, vertical or inline. Use `nzNoColon` to remove the colon after labels.

```html
<form nz-form [nzLayout]="'vertical'">
  <nz-form-item>
    <nz-form-label nzFor="email" nzRequired>Email</nz-form-label>
    <nz-form-control nzErrorTip="Enter a valid email">
      <input nz-input id="email" [formControl]="email" />
    </nz-form-control>
  </nz-form-item>
</form>
```

## 37: How do you show a validation error message in a form?

Put `nzErrorTip` on `nz-form-control`. The message shows when the control is invalid and has been touched. Set `nzHasFeedback` on the control to show an icon for the status. The status comes from `nzValidateStatus`, which can read the form control directly.

```html
<nz-form-control nzHasFeedback nzErrorTip="Name is required">
  <input nz-input [formControl]="nameControl" />
</nz-form-control>
```

## 38: How do you mark a field as required in an NG-ZORRO form?

Add the `nzRequired` attribute on `nz-form-label`. This shows a red asterisk next to the label. The required mark does not add validation by itself. Add a Validators.required rule to the control so the form also checks the value.

```ts
import { Validators, FormControl } from '@angular/forms';

readonly name = new FormControl('', { nonNullable: true, validators: [Validators.required] });
```

## 39: What does the nz-form-control validatingTip do?

`nzValidatingTip` is shown while an asynchronous validator is still running. It gives the user a message such as "Checking name..." while the server responds. Use it with an async validator on the control, and clear it when the validator finishes.

## 40: How do you put an icon inside a button?

Put an `nz-icon` element inside the button, next to the text. The icon name must be one that is registered with `provideNzIcons`. For icons hosted in an iconfont script, call `NzIconService.fetchFromIconfont` with the scriptUrl option.

```html
<button nz-button nzType="primary">
  <nz-icon nzType="save" />
  Save
</button>
```

## 41: How do you create a basic card?

Use `nz-card` with `nzTitle` and `nzExtra`. The `nzBordered` input draws a border, `nzHoverable` adds a shadow on hover, and `nzSize` sets the padding. Put any content inside the card body.

```html
<nz-card nzTitle="Revenue" nzExtra="Last 30 days" [nzBordered]="true">
  <p>Total: 12,400</p>
</nz-card>
```

## 42: What does nz-tag do?

`nz-tag` shows a short label, which is often a status or category. The `nzColor` input takes a preset color such as green, red or blue, or a hex value. `nzMode` can be default, closeable or checkable. `nzOnClose` fires when the close icon is clicked.

```html
<nz-tag nzColor="green">Active</nz-tag>
<nz-tag nzColor="#722ed1" nzMode="closeable" (nzOnClose)="remove()"
  >Beta</nz-tag
>
```

## 43: How do you show an alert message?

Use `nz-alert` with `nzType` set to success, info, warning or error. `nzMessage` is the title and `nzDescription` is the body. `nzShowIcon` adds an icon, and `nzCloseable` adds a close button that emits `nzOnClose`.

```html
<nz-alert
  nzType="warning"
  nzMessage="Trial ends soon"
  nzDescription="Your trial ends in three days."
  [nzShowIcon]="true"
  [nzCloseable]="true"
></nz-alert>
```

## 44: How do you show a loading spinner over part of the page?

Wrap the content in `nz-spin` and bind `nzSpinning`. The spinner covers the wrapped content while the flag is true. Use `nzTip` for a message under the spinner, and `nzDelay` to wait before the spinner shows, which avoids flicker for fast requests.

```html
<nz-spin [nzSpinning]="loading" nzTip="Loading orders..." [nzDelay]="200">
  <div>Order list goes here</div>
</nz-spin>
```

## 45: How do you show a progress bar?

Use `nz-progress` with `nzPercent`. The `nzStatus` input can be success, exception, active or normal. `nzType` takes line, circle or dashboard. `nzShowInfo` hides the percentage text when it is false.

```html
<nz-progress [nzPercent]="60" nzStatus="active"></nz-progress>
<nz-progress nzType="circle" [nzPercent]="85"></nz-progress>
```

## 46: How do you show a step-by-step process?

Use `nz-steps` with one `nz-step` child for each stage. `nzCurrent` sets the active index, which starts at 0. Each step can have `nzTitle`, `nzDescription` and `nzStatus`. Use `nzDirection` to change between horizontal and vertical layouts.

```html
<nz-steps [nzCurrent]="current">
  <nz-step nzTitle="Account"></nz-step>
  <nz-step nzTitle="Details"></nz-step>
  <nz-step nzTitle="Done"></nz-step>
</nz-steps>
```

## 47: How do you show a badge with a count?

Wrap a child element in `nz-badge` and set `nzCount`. The badge only shows when the count is above zero by default. Use `nzShowZero` to show a zero count, `nzOverflowCount` to cap the number, and `nzStatus` for a dot without a number.

```html
<nz-badge [nzCount]="unread" [nzOverflowCount]="99">
  <button nz-button>Inbox</button>
</nz-badge>
```

## 48: How do you show an avatar?

Use `nz-avatar` with `nzIcon`, `nzText` or `nzSrc`. `nzSize` accepts a number or a preset size such as large, default and small. `nzShape` takes circle or square. `nzSrc` shows an image instead of the icon or text.

```html
<nz-avatar nzIcon="user" nzSize="large"></nz-avatar>
<nz-avatar nzSrc="assets/ada.png" nzShape="square"></nz-avatar>
<nz-avatar nzText="DM"></nz-avatar>
```

## 49: How do you show an empty state when a list has no items?

Use `nz-empty`. Set `nzNotFoundContent` to text or a template for the message. `nzNotFoundImage` takes default, simple, or a custom image or template. To change the empty text for the whole app, set the empty key in `provideNzConfig`.

```html
<nz-empty nzNotFoundImage="simple" nzNotFoundContent="No orders yet"></nz-empty>
```

```ts
import { provideNzConfig } from "ng-zorro-antd/core/config";

export const appConfig = {
  providers: [provideNzConfig({ empty: { nzDefaultEmptyContent: "No data" } })],
};
```

## 50: How do you show a tooltip on a button?

Put the `nz-tooltip` directive on the element and set `nzTooltipTitle`. The tooltip opens on hover by default. `nzTooltipPlacement` sets the side, and `nzTooltipTrigger` changes the trigger to click or focus.

```html
<button nz-button nz-tooltip nzTooltipTitle="Save changes">
  <nz-icon nzType="save" />
</button>
```

# Moderate Questions (51-100)

## 51: Which stylesheet files does ng-zorro-antd ship, and what is each one for?

The package ships a default theme (`ng-zorro-antd.css` and .min.css), a dark theme (`ng-zorro-antd.dark.css`), a compact theme (`ng-zorro-antd.compact.css`), an Aliyun theme (`ng-zorro-antd.aliyun.css`) and a variable build (`ng-zorro-antd.variable.css`). Each theme also has a Less source file with the same base name. Pick one and load it once in the global styles, not in each component. Loading two themes at once makes the last one win for shared selectors.

## 52: How do you turn on the dark theme?

Load the dark stylesheet in place of the default one. In angular.json, change the styles entry to `ng-zorro-antd.dark.min.css`, or import `ng-zorro-antd.dark.less` in your global Less file. Do not load both files, because the default colors will leak through.

```json
"styles": ["node_modules/ng-zorro-antd/ng-zorro-antd.dark.min.css", "src/styles.css"]
```

## 53: How do you change the primary color without a Less build?

Use `ng-zorro-antd.variable.css`, which declares CSS custom properties such as --ant-primary-color on the html element. Override the property in your own global stylesheet. Every component that reads the variable updates, including hover and active states that the theme derives from it.

```css
html {
  --ant-primary-color: #1da57a;
}
```

## 54: How do you change the primary color for one section of a page?

The variable build sets the tokens on the html element. A custom property set on a container element overrides them for everything inside it. Related tokens such as `--ant-primary-color-hover` are separate properties, so override them as well. The page needs `ng-zorro-antd.variable.css` loaded for this to work.

```css
.admin-panel {
  --ant-primary-color: #722ed1;
  --ant-primary-color-hover: #854bd9;
}
```

## 55: How do you make the whole app use compact spacing?

Load `ng-zorro-antd.compact.min.css` in place of the default. The compact theme reduces the font size, padding and component heights. It is a full theme, so you use it instead of the default stylesheet and not on top of it.

## 56: How do you set a global default for component inputs with provideNzConfig?

Pass an `NzConfig` object to `provideNzConfig` in the app config. Each key matches a component name in camel case, such as table, modal, drawer, message or button. The value is an object with the same input names as the component. The defaults apply when a template does not set the input. Inputs set in the template always win.

```ts
import { ApplicationConfig } from "@angular/core";
import { provideNzConfig } from "ng-zorro-antd/core/config";

export const appConfig: ApplicationConfig = {
  providers: [
    provideNzConfig({
      button: { nzSize: "small" },
      modal: { nzMaskClosable: false },
      drawer: { nzMaskClosable: false },
      table: { nzBordered: true, nzSize: "small" },
      message: { nzDuration: 4000, nzMaxStack: 3 },
    }),
  ],
};
```

## 57: What does nzDuration control for a message, and how do you change it for one call?

`nzDuration` is the number of milliseconds a message stays open. The default is 3000. A value of 0 or less turns off the automatic close, because the component starts its timer only when the value is above zero. Pass the option to one call to change a single message, or set the message key in `provideNzConfig` to change every message.

```ts
this.message.success("Saved", { nzDuration: 5000 });
```

## 58: How do you set the locale for the whole app?

Import a locale object from `ng-zorro-antd/i18n`, such as en_US or zh_CN, and pass it to `provideNzI18n` in the app config. The locale changes the built-in texts, such as the pagination labels, the modal OK and Cancel buttons, and the date pickers. Your own labels stay as you wrote them.

```ts
import { ApplicationConfig } from "@angular/core";
import { en_US, provideNzI18n } from "ng-zorro-antd/i18n";

export const appConfig: ApplicationConfig = {
  providers: [provideNzI18n(en_US)],
};
```

## 59: How do you change the language at runtime?

Inject `NzI18nService` and call setLocale with another locale object. The service sends the change to every component that reads the locale. Use this for a language switcher. Date formatting may also need a new date adapter locale, so set it too when you support date pickers.

```ts
import { Component, inject } from "@angular/core";
import { NzI18nService, zh_CN } from "ng-zorro-antd/i18n";

@Component({
  selector: "app-language-switch",
  template: `<button nz-button (click)="useChinese()">中文</button>`,
})
export class LanguageSwitchComponent {
  private readonly i18n = inject(NzI18nService);

  useChinese(): void {
    this.i18n.setLocale(zh_CN);
  }
}
```

## 60: Why does NG-ZORRO 22 need a date adapter, and which ones exist?

NG-ZORRO 22 does not ship a default date adapter. DatePicker, RangePicker, Calendar and TimePicker need one, or they will not work. Two helpers are available. `provideNzDateFnsAdapter` uses date-fns v4 and accepts a date-fns locale. `provideNzNativeDateAdapter` uses the browser Intl API and does not need extra packages. Provide one in the app config.

```ts
import { ApplicationConfig } from "@angular/core";
import { provideNzDateFnsAdapter } from "ng-zorro-antd/core/time";
import { en_US } from "date-fns/locale";

export const appConfig: ApplicationConfig = {
  providers: [provideNzDateFnsAdapter({ locale: en_US })],
};
```

## 61: How do you use the native date adapter instead of date-fns?

Call `provideNzNativeDateAdapter` in the app config, and pass a locale string such as en-US in the config. This adapter formats dates with Intl.DateTimeFormat, so it needs no extra npm package. Choose it when you want a smaller bundle and the browser formatting is enough.

## 62: Can you change the date format of nz-date-picker?

Yes. Set the `nzFormat` input on `nz-date-picker`. The format string follows the adapter. The example below shows an ISO style date. You can also set a default for the whole app with the date-picker key in `provideNzConfig`.

```html
<nz-date-picker [(ngModel)]="due" nzFormat="yyyy-MM-dd"></nz-date-picker>
```

## 63: How do you register a set of icons that the app needs?

Import each icon definition from @ant-design/icons-angular/icons and pass the array to `provideNzIcons` in the app config. Icon definitions are constants such as SearchOutline, UserOutline and BarsOutline. NG-ZORRO then finds them by name when `nz-icon` uses `nzType`.

## 64: How do you load icons from an iconfont script instead of bundling them?

Inject `NzIconService` and call fetchFromIconfont with the scriptUrl of your iconfont file. The service loads the script and makes the icons available by name. This suits icons that come from a design team's icon font. Keep the script URL in configuration so the value can change per environment.

```ts
import { Component, inject, OnInit } from "@angular/core";
import { NzIconService } from "ng-zorro-antd/icon";

@Component({
  selector: "app-root",
  template: `<nz-icon nzType="brand-logo" />`,
})
export class AppRootComponent implements OnInit {
  private readonly iconService = inject(NzIconService);

  ngOnInit(): void {
    this.iconService.fetchFromIconfont({
      scriptUrl: "https://example.com/iconfont.js",
    });
  }
}
```

## 65: How do you set a fixed height on a table body with a vertical scroll bar?

Set `nzScroll` on `nz-table` with a y value, such as 300px. The header stays fixed and the body scrolls. Add an x value to scroll sideways when the columns are wider than the container. Give the column widths in `nzWidthConfig` when you need stable layout.

```html
<nz-table [nzData]="rows" [nzScroll]="{ x: '900px', y: '300px' }">
  <thead>
    <tr>
      <th nzWidth="200px">Name</th>
      <th nzWidth="120px">Age</th>
      <th>Address</th>
    </tr>
  </thead>
  <tbody>
    @for (row of rows; track row.id) {
    <tr>
      <td>{{ row.name }}</td>
      <td>{{ row.age }}</td>
      <td>{{ row.address }}</td>
    </tr>
    }
  </tbody>
</nz-table>
```

## 66: How do you render a very large table efficiently?

Use `nz-table` with `nzVirtualItemSize` set to the row height, and turn on the `nz-virtual-scroll` directive on the body. Pass `nzVirtualForTrackBy` so Angular can reuse the rows. Keep the rows at a fixed height, because the virtual list uses that height to calculate the position of each row. Use pagination for small pages and virtual scroll for long lists that must stay on one page.

## 67: How do you switch an nz-table to server-side paging?

Set `nzFrontPagination` to false. Set `nzTotal` to the total number of rows from the server. Keep `nzPageIndex` and `nzPageSize` in your component, and fetch the rows for the current page when `nzPageIndexChange` or `nzPageSizeChange` emits. The table only displays the rows you pass in `nzData`.

```html
<nz-table
  [nzData]="rows()"
  [nzFrontPagination]="false"
  [nzTotal]="total()"
  [(nzPageIndex)]="pageIndex"
  [(nzPageSize)]="pageSize"
  (nzPageIndexChange)="load()"
  (nzPageSizeChange)="load()"
>
  <thead>
    <tr>
      <th>Name</th>
    </tr>
  </thead>
  <tbody>
    <tr *ngFor="let r of rows()">
      <td>{{ r.name }}</td>
    </tr>
  </tbody>
</nz-table>
```

## 68: How do you handle sorting and filtering on the server with nz-table?

Turn off the built-in comparison by setting `nzSortFn` and `nzFilterFn` to true on the th elements. Listen to `nzQueryParams`, which emits the current page index, page size, sort order and filters. Send those values to the server and replace `nzData` with the response.

```ts
import { Component, signal } from "@angular/core";
import { NzTableQueryParams } from "ng-zorro-antd/table";

@Component({
  selector: "app-users-table",
  template: `
    <nz-table
      [nzData]="users()"
      [nzFrontPagination]="false"
      (nzQueryParams)="onQuery($event)"
    >
      <thead>
        <tr>
          <th nzColumnKey="name" [nzSortFn]="true">Name</th>
        </tr>
      </thead>
      <tbody>
        <tr *ngFor="let u of users()">
          <td>{{ u.name }}</td>
        </tr>
      </tbody>
    </nz-table>
  `,
})
export class UsersTableComponent {
  readonly users = signal<{ name: string }[]>([]);

  onQuery(params: NzTableQueryParams): void {
    // Send params.pageIndex, params.pageSize and params.sort to the API here.
  }
}
```

## 69: How do you choose between nz-table pagination types?

The `nzPaginationType` input takes default or small. The default style shows the full pager with page numbers. The small style is a compact pager for tight spaces. Set `nzPaginationPosition` to choose top, bottom or both. Set `nzHideOnSinglePage` to hide the pager when there is only one page.

## 70: How do you show a summary row under a table?

Add a tfoot element with the `nzSummary` attribute inside `nz-table`. NG-ZORRO matches the tfoot[`nzSummary`] selector and styles it as a summary row. Put the totals in a row inside it, and compute them from the same data that feeds `nzData`.

```html
<nz-table [nzData]="rows" [nzScroll]="{ y: '240px' }">
  <thead>
    <tr>
      <th>Item</th>
      <th>Price</th>
    </tr>
  </thead>
  <tbody>
    @for (r of rows; track r.id) {
    <tr>
      <td>{{ r.name }}</td>
      <td>{{ r.price }}</td>
    </tr>
    }
  </tbody>
  <tfoot nzSummary>
    <tr>
      <td>Total</td>
      <td>{{ total }}</td>
    </tr>
  </tfoot>
</nz-table>
```

## 71: How do you use nz-form with Angular reactive forms?

Add the `nz-form` directive to a form element, and bind it to a FormGroup. Put each field in an `nz-form-item` with an `nz-form-label` for the text and an `nz-form-control` for the input. Set `nzErrorTip` on the control. The layout is set by `nzLayout` on the form, which takes horizontal, vertical or inline.

```ts
import { Component } from "@angular/core";
import { FormBuilder, ReactiveFormsModule, Validators } from "@angular/forms";
import {
  NzFormControlComponent,
  NzFormDirective,
  NzFormItemComponent,
  NzFormLabelComponent,
} from "ng-zorro-antd/form";
import { NzInputDirective } from "ng-zorro-antd/input";
import { NzButtonComponent } from "ng-zorro-antd/button";

@Component({
  selector: "app-signup",
  imports: [
    ReactiveFormsModule,
    NzFormDirective,
    NzFormItemComponent,
    NzFormLabelComponent,
    NzFormControlComponent,
    NzInputDirective,
    NzButtonComponent,
  ],
  template: `
    <form nz-form [formGroup]="form" nzLayout="vertical" (ngSubmit)="submit()">
      <nz-form-item>
        <nz-form-label nzRequired nzFor="email">Email</nz-form-label>
        <nz-form-control nzErrorTip="Enter a valid email">
          <input nz-input id="email" formControlName="email" />
        </nz-form-control>
      </nz-form-item>
      <button nz-button nzType="primary">Sign up</button>
    </form>
  `,
})
export class SignupComponent {
  readonly form = new FormBuilder().nonNullable.group({
    email: ["", [Validators.required, Validators.email]],
  });

  submit(): void {
    if (this.form.valid) console.log(this.form.getRawValue());
  }
}
```

## 72: How do you show an error state on an nz-select inside a form?

Bind `nzStatus` on the `nz-select` to `error` while the control is invalid. The select then shows a red border. Put the message in an `nz-form-control` with `nzErrorTip`, so the text sits in the same place as the other fields.

```html
<nz-form-control nzErrorTip="Pick a team">
  <nz-select
    formControlName="team"
    nzPlaceHolder="Pick a team"
    [nzStatus]="teamInvalid ? 'error' : ''"
  ></nz-select>
</nz-form-control>
```

## 73: How does nzNoColon change the form labels?

Set `nzNoColon` on the `nz-form` directive to remove the colon that normally follows each label. The same option is available in the global form config through `provideNzConfig`. Use it for vertical layouts, where the label sits above the input and the colon looks out of place.

## 74: How do you open a modal and get a value back from it?

Use `NzModalService.create` with a content component, then subscribe to the afterClose observable of the returned `NzModalRef`. Inside the content component, inject `NzModalRef` and call close with the result. The value you pass to close becomes the value that afterClose emits.

```ts
import { Component, inject } from "@angular/core";
import { NzModalRef } from "ng-zorro-antd/modal";
import { NzButtonComponent } from "ng-zorro-antd/button";

@Component({
  selector: "app-rename-dialog",
  imports: [NzButtonComponent],
  template: ` <button nz-button (click)="ref.close('Renamed')">Save</button> `,
})
export class RenameDialogComponent {
  readonly ref = inject(NzModalRef);
}
```

## 75: How do you pass data into a modal's content component?

Pass the data in the `nzData` option of `NzModalService.create`. The content component reads it through the `NZ_MODAL_DATA` token, which is provided for the modal. This keeps the content component reusable, because it does not need to know where the data comes from.

```ts
import { Component, inject } from "@angular/core";
import { NZ_MODAL_DATA } from "ng-zorro-antd/modal";

@Component({
  selector: "app-user-card",
  template: `<p>Editing {{ data.name }}</p>`,
})
export class UserCardComponent {
  readonly data = inject<{ name: string }>(NZ_MODAL_DATA);
}
```

## 76: How do you build a checkable tree with nz-tree?

Use `nz-tree` with `nzData` for the nodes and `nzCheckable` to show check boxes. Bind the checked keys with `nzCheckedKeys` and listen to `nzCheckedKeysChange` to save the selection. Each node needs a key and a title. Child nodes go in a children array.

```ts
import { Component, signal } from "@angular/core";
import { NzTreeComponent } from "ng-zorro-antd/tree";
import { NzTreeNodeOptions } from "ng-zorro-antd/core/tree";

@Component({
  selector: "app-permissions",
  imports: [NzTreeComponent],
  template: `
    <nz-tree
      [nzData]="nodes"
      nzCheckable
      [nzCheckedKeys]="checked()"
      (nzCheckedKeysChange)="checked.set($event)"
    ></nz-tree>
  `,
})
export class PermissionsComponent {
  readonly checked = signal<string[]>([]);
  readonly nodes: NzTreeNodeOptions[] = [
    {
      title: "Admin",
      key: "admin",
      children: [{ title: "Users", key: "users", isLeaf: true }],
    },
  ];
}
```

## 77: How do you use nz-tree-select with a list of nodes?

Use `nz-tree-select` and bind the tree to `nzNodes`. The value is the selected key or keys, and `nzMultiple` lets the user pick more than one node. `nzCheckable` shows the check boxes, and `nzShowSearch` lets the user type to filter.

```html
<nz-tree-select
  [nzNodes]="nodes"
  [(ngModel)]="selectedKey"
  nzPlaceHolder="Pick a team"
  [nzShowSearch]="true"
></nz-tree-select>
```

## 78: How do you use nz-cascader for a multi-level choice?

Give `nz-cascader` a `nzOptions` array of nested items, each with a label, a value and optional children. The user picks one item in each level. `nzChangeOnSelect` lets the value change when the user selects a parent, not only a leaf. For data that loads on demand, set `nzLoadData`, which gets the selected node and returns a promise or observable of its children.

```ts
readonly regions = [
  {
    value: 'eu',
    label: 'Europe',
    children: [{ value: 'de', label: 'Germany' }]
  }
];
```

## 79: How do you load cascader children only when the user opens a branch?

Use `nzLoadData` instead of putting every child into `nzOptions` up front. NG-ZORRO calls the function with the clicked node. Your function fetches the children, sets them on the node, and returns the result. While the promise is pending, the cascader shows its loading state.

```ts
loadChildren = (node: {
  value: string;
  isLeaf?: boolean;
  children?: unknown[];
}): Promise<void> => {
  return fetch(`/api/regions/${node["value"]}`)
    .then((r) => r.json())
    .then((children) => {
      node.children = children;
      node.isLeaf = children.length === 0;
    });
};
```

## 80: How do you build a transfer list with nz-transfer?

Use `nz-transfer` with `nzDataSource` for all items, `nzTargetKeys` for the keys on the right side, and `nzTitles` for the two headers. The `nzChange` output reports a TransferChange object with the from and to directions and the list of moved items. Use it to update your own list of target keys. Each item needs a key and a title.

```html
<nz-transfer
  [nzDataSource]="items"
  [nzTargetKeys]="targetKeys"
  [nzTitles]="['Available', 'Selected']"
  [nzShowSearch]="true"
  (nzChange)="onTransfer($event)"
></nz-transfer>
```

## 81: How do you upload files with nz-upload?

Use `nz-upload` with `nzAction`, which is the URL that receives each file. `nzMultiple` lets the user pick several files, and `nzAccept` limits the file types. `nzBeforeUpload` runs before each file is sent, and returning false stops the upload. Use `nzListType` to choose a picture or text list.

```html
<nz-upload
  nzAction="/api/files"
  nzListType="picture-card"
  [nzMultiple]="true"
  nzAccept="image/*"
  [nzBeforeUpload]="checkSize"
>
  <button nz-button><nz-icon nzType="upload" /> Select files</button>
</nz-upload>
```

## 82: How do you send uploads through HttpClient instead of a URL?

Set `nzCustomRequest`. NG-ZORRO calls it with the file and the progress callbacks, and it expects a Subscription back. Use HttpClient.post with reportProgress and call the progress callback in the stream. This keeps the auth headers from the interceptor chain.

```ts
import { inject } from '@angular/core';
import { HttpClient, HttpEventType } from '@angular/common/http';
import { NzUploadXHRArgs } from 'ng-zorro-antd/upload';

readonly http = inject(HttpClient);

customRequest = (item: NzUploadXHRArgs) => {
  const form = new FormData();
  form.append('file', item.postFile as Blob);
  return this.http
    .post('/api/files', form, { reportProgress: true, observe: 'events' })
    .subscribe({
      next: (event) => {
        if (event.type === HttpEventType.UploadProgress && event.total) {
          item.onProgress?.({ percent: (event.loaded / event.total) * 100 }, item.file);
        }
        if (event.type === HttpEventType.Response) item.onSuccess?.(event.body, item.file, event);
      },
      error: (err) => item.onError?.(err, item.file)
    });
};
```

## 83: How do you add a date and time picker that also selects the time?

Set `nzShowTime` on `nz-date-picker`. The time panel uses `nzMinuteStep` for its minute steps. Pass a format that includes the time, such as yyyy-MM-dd HH:mm, so the value shows both parts.

```html
<nz-date-picker
  [(ngModel)]="appointment"
  [nzShowTime]="true"
  nzFormat="yyyy-MM-dd HH:mm"
></nz-date-picker>
```

## 84: How do you use nz-time-picker on its own?

Use `nz-time-picker` with ngModel and a time format. `nzMinuteStep` sets the minute steps, and `nzDisabledHours` lets you block times. Use it for a single time of day, not a date and time together.

```html
<nz-time-picker
  [(ngModel)]="startTime"
  nzFormat="HH:mm"
  [nzMinuteStep]="15"
></nz-time-picker>
```

## 85: What does nz-auto-complete do, and how is it different from nz-select?

`nz-auto-complete` is a text input with suggestions. The user can type any value, and the suggestion list is only a help. `nz-select` restricts the value to the options in the list, unless you set the tags mode. Use `nz-auto-option` children for the suggestions, and bind the input to `nzAutocomplete`. Filter the list in your component as the value changes.

```html
<input nz-input [nzAutocomplete]="auto" [(ngModel)]="query" />
<nz-autocomplete #auto>
  @for (item of suggestions; track item) {
  <nz-auto-option [nzValue]="item">{{ item }}</nz-auto-option>
  }
</nz-autocomplete>
```

## 86: How do you show a mention list while the user types @ in a text area?

Use `nz-mention` around a textarea, with `nzSuggestions` for the list of names. Listen to `nzOnSearch` for the text typed after the trigger, and `nzOnSelect` for the chosen entry. Use the search output to fetch matches from an API when the list is large.

```html
<nz-mention
  [nzSuggestions]="people"
  (nzOnSearch)="search($event)"
  (nzOnSelect)="picked($event)"
>
  <textarea nz-input rows="3"></textarea>
</nz-mention>
```

## 87: How do you build a carousel that changes slides on its own?

Set `nzAutoPlay` on `nz-carousel` and use `nzAutoPlaySpeed` to set the interval in milliseconds. `nzDots` shows the dots under the slides and `nzEffect` sets the transition. Each slide is an element with a `nz-carousel-content` attribute. The carousel loops by default when the strategy allows it.

```html
<nz-carousel [nzAutoPlay]="true" [nzDots]="true">
  <div nz-carousel-content>Slide one</div>
  <div nz-carousel-content>Slide two</div>
</nz-carousel>
```

## 88: How do you create an accordion with nz-collapse?

Wrap `nz-collapse-panel` elements in an `nz-collapse`. Set `nzAccordion` to open only one panel at a time. Each panel uses `nzHeader` for its title and `nzActive` to open by default. Listen to `nzActiveChange` to track which panel is open.

```html
<nz-collapse nzAccordion>
  <nz-collapse-panel nzHeader="Shipping" [nzActive]="true">
    Shipping details go here.
  </nz-collapse-panel>
  <nz-collapse-panel nzHeader="Returns">
    Return policy goes here.
  </nz-collapse-panel>
</nz-collapse>
```

## 89: How do you make an element stick to the top of the screen with nz-affix?

Wrap the element in `nz-affix` and set `nzOffsetTop` to the distance from the top of the viewport. When the page scrolls past that point, the element becomes fixed. Listen to `nzChange` to know when the state changes. Use `nzTarget` if the scroll happens in a container other than the window.

```html
<nz-affix [nzOffsetTop]="64">
  <button nz-button nzType="primary">Save</button>
</nz-affix>
```

## 90: How do you build a page header with a title, a subtitle and breadcrumbs?

Use `nz-page-header` with `nzTitle` and `nzSubtitle`. Put an `nz-breadcrumb` in the `nz-breadcrumb` content slot. Use `nzBackIcon` to show the back button, and listen to `nzBack` for the click.

```html
<nz-page-header nzTitle="Orders" nzSubtitle="Last 30 days" (nzBack)="goBack()">
  <nz-breadcrumb nz-page-header-breadcrumb>
    <nz-breadcrumb-item>Home</nz-breadcrumb-item>
    <nz-breadcrumb-item>Orders</nz-breadcrumb-item>
  </nz-breadcrumb>
</nz-page-header>
```

## 91: How do you show key and value details with nz-descriptions?

Use `nz-descriptions` with `nzTitle`, and put one `nz-descriptions-item` per field. `nzColumn` sets how many items appear per row. `nzLayout` can be horizontal or vertical. `nzBordered` draws borders between the cells.

```html
<nz-descriptions nzTitle="Customer" [nzColumn]="2" [nzBordered]="true">
  <nz-descriptions-item nzTitle="Name">Ada Lovelace</nz-descriptions-item>
  <nz-descriptions-item nzTitle="Plan">Pro</nz-descriptions-item>
</nz-descriptions>
```

## 92: How do you show a number with a title and a prefix using nz-statistic?

Use `nz-statistic` with `nzTitle` and `nzValue`. `nzPrefix` and `nzSuffix` add text or an icon around the value. `nzValueStyle` sets the style of the number. For a countdown, use `nz-countdown` with `nzValue` set to a future time.

```html
<nz-statistic
  nzTitle="Revenue"
  [nzValue]="12400"
  nzPrefix="$"
  [nzValueStyle]="{ color: '#3f8600' }"
></nz-statistic>
```

## 93: How do you show a result page after an action with nz-result?

Use `nz-result` with the `nzStatus` input. The values are success, error, info, warning, 403, 404, 500 and so on. Set `nzTitle` and `nzSubTitle` for the text, and put buttons in an `nz-result-extra` element. The matching `nz-result-not-found` and `nz-result-server-error` components give a ready-made page for 404 and 500.

```html
<nz-result
  nzStatus="success"
  nzTitle="Order placed"
  nzSubTitle="Order number 2041"
>
  <div nz-result-extra>
    <button nz-button nzType="primary">View order</button>
  </div>
</nz-result>
```

## 94: How do you show a placeholder while content loads with nz-skeleton?

Use `nz-skeleton` and set `nzActive` to animate it. `nzAvatar` and `nzTitle` show shapes for the avatar and the heading, and `nzParagraph` sets the number of text rows. Wrap the real content with an *ngIf or a @if block and show the skeleton while the data is empty.

```html
@if (loading) {
<nz-skeleton
  [nzActive]="true"
  [nzAvatar]="true"
  [nzParagraph]="{ rows: 3 }"
></nz-skeleton>
} @else {
<p>{{ profile.bio }}</p>
}
```

## 95: How do you ask the user to confirm an action inline with nz-popconfirm?

Put `nz-popconfirm` on a button, and set `nzTitle` for the question. Listen to `nzOnConfirm` for the yes answer and `nzOnCancel` for the no answer. Use `nzOkText` and `nzCancelText` to change the labels on the buttons. The popup stays next to the trigger, so it suits a small action like deleting a row.

```html
<button
  nz-button
  nzDanger
  nz-popconfirm
  nzPopconfirmTitle="Delete this row?"
  (nzOnConfirm)="deleteRow()"
>
  Delete
</button>
```

## 96: How do you add a dropdown menu to a button?

Use `nz-dropdown` on the trigger, and `nz-dropdown-menu` for the panel. Bind the panel to the trigger with the `nz-dropdown` directive, passing the menu reference. The `nzTrigger` input sets whether the menu opens on click or hover. Use `nz-menu` inside the dropdown panel for the items.

```html
<button nz-button nz-dropdown [nzDropdownMenu]="menu" nzTrigger="click">
  Actions
</button>
<nz-dropdown-menu #menu="nzDropdownMenu">
  <ul nz-menu>
    <li nz-menu-item>Edit</li>
    <li nz-menu-item>Duplicate</li>
  </ul>
</nz-dropdown-menu>
```

## 97: How do you show a segmented control with nz-segmented?

Use `nz-segmented` with `nzOptions`, which is a list of labels and values. Bind the selected value with ngModel. The control looks like a set of connected buttons and suits a view switch, such as list and grid. Set `nzSize` to change its size.

```html
<nz-segmented [nzOptions]="['List', 'Grid']" [(ngModel)]="view"></nz-segmented>
```

## 98: How do you make a resizable split layout with nz-splitter?

Use `nz-splitter` with one `nz-splitter-panel` for each area. Set `nzLayout` to the direction of the split. Each panel can have `nzMin` and `nzMax` to set the size limits, and the user drags the bar between them.

```html
<nz-splitter nzLayout="horizontal">
  <nz-splitter-panel nzMin="20%" nzMax="50%">Sidebar</nz-splitter-panel>
  <nz-splitter-panel>Main content</nz-splitter-panel>
</nz-splitter>
```

## 99: How do you show a watermark on a page with nz-watermark?

Use `nz-watermark` with `nzContent`, which takes one line of text or a list of lines. `nzRotate` sets the angle, `nzGap` sets the spacing between marks, and `nzFont` sets the font size and color. The watermark covers the element it wraps and stays on top of the content.

```html
<nz-watermark [nzContent]="['Confidential', 'Internal only']" [nzRotate]="-22">
  <div style="height: 400px">Page content</div>
</nz-watermark>
```

## 100: How do you show a QR code with nz-qrcode?

Use `nz-qrcode` with `nzValue`, which is the text to encode. `nzSize` sets the width in pixels, and `nzLevel` sets the error correction level. The `nzIcon` input can place a logo at the center of the code.

```html
<nz-qrcode
  [nzValue]="'https://example.com/invite/42'"
  [nzSize]="180"
></nz-qrcode>
```

# Advanced Questions (101-150)

## 101: How does NG-ZORRO's global config work internally?

The config is an injection token, `NZ_CONFIG`, that holds one `NzConfig` object. `provideNzConfig` provides that token. `NzConfigService` reads the object and emits a change when it is updated. Components read their defaults from it through helpers such as WithConfig and getValueWithConfig. A value set on a component input always wins over the global default.

## 102: How do you give nz-spin a custom loading indicator?

`nzIndicator` takes a `TemplateRef`, and the spin shows that template in place of the default indicator. Define the template once in a shared component, so every page uses the same indicator.

```html
<ng-template #brandIndicator>
  <img src="assets/spinner.gif" width="32" height="32" alt="" />
</ng-template>

<nz-spin [nzSpinning]="loading" [nzIndicator]="brandIndicator">
  <div>Content</div>
</nz-spin>
```

## 103: Does NG-ZORRO 22 support zoneless applications?

Yes. The README lists zoneless and OnPush support as features. The components use signals and the OnPush change detection strategy, so they update when their inputs or signals change, not on every zone tick. Your own code still needs to call signal setters or markForCheck when it changes state outside a template event. Test the app with provideZonelessChangeDetection to find missing updates.

## 104: How do you check that a component works with zoneless change detection?

Enable zoneless change detection in the app config and run the tests with the same provider. Look for values that change in a setTimeout, a subscription or a third-party callback but do not appear on screen. Those usually need a signal, async pipe or ChangeDetectorRef.markForCheck call. The NG-ZORRO components are not the problem in most cases, but a custom template that reads a plain field often is.

## 105: How does NG-ZORRO support server-side rendering?

The README lists server-side rendering as supported. Angular Universal or the built-in SSR of Angular runs the components on the server first and sends HTML to the browser. Avoid code that touches window, document or the DOM in a constructor, because the server has neither. Check any direct DOM calls with isPlatformBrowser, and move them into ngAfterViewInit or an effect that runs in the browser only.

## 106: What causes hydration problems with NG-ZORRO components?

Hydration fails when the server HTML does not match what the browser renders. A common cause is a value that depends on the time, a random id, or a locale that differs between the server and the browser. Date pickers are a frequent source of mismatch when the date adapter formats dates differently on each side. Use the same locale and adapter on both sides and avoid random values in the first render.

## 107: How do you avoid a flash of wrong theme during SSR?

Load the same stylesheet on the server and in the browser, and set the theme class on the html element in the server response. A late theme switch changes the colors after the first paint, which looks like a flash. Keep the theme choice in a cookie or a server value so the first render has the right colors.

## 108: What performance cost does nz-table have with large data sets?

`nz-table` renders every row it receives unless you use virtual scroll. Each row becomes DOM nodes, and each cell can have its own directives for sorting, filtering and selection. For more than a few hundred rows, use the virtual scroll setup, with `nzVirtualItemSize` and a track-by function. Keep row objects stable so Angular can reuse the rows when the data changes.

## 109: What does nzVirtualForTrackBy do, and why does it matter?

`nzVirtualForTrackBy` is a track-by function for the rows that the virtual list renders. Without it, every new array reference can force the list to rebuild its rows. With a stable key such as the row id, the list keeps the existing DOM nodes and only changes what moved. This keeps scroll and selection state correct when the data updates.

```ts
trackRow = (_index: number, row: { id: number }): number => row.id;
```

```html
<nz-table [nzData]="rows" [nzVirtualForTrackBy]="trackRow"></nz-table>
```

## 110: How do you keep the table selection when the data is replaced from the server?

Store the selected ids in a signal that holds a `Set`, outside the row objects. When new rows arrive, compute each row's checked state from that set. Do not keep the checked flag only on the row object, because a fresh array from the server drops it.

```ts
import { Component, signal } from "@angular/core";
import { NzTableComponent } from "ng-zorro-antd/table";

@Component({
  selector: "app-selectable-users",
  imports: [NzTableComponent],
  template: `
    <nz-table [nzData]="rows()">
      <tbody>
        @for (row of rows(); track row.id) {
          <tr>
            <td
              [nzChecked]="selected().has(row.id)"
              (nzCheckedChange)="toggle(row.id, $event)"
            ></td>
            <td>{{ row.name }}</td>
          </tr>
        }
      </tbody>
    </nz-table>
  `,
})
export class SelectableUsersComponent {
  readonly rows = signal<{ id: number; name: string }[]>([]);
  readonly selected = signal(new Set<number>());

  toggle(id: number, checked: boolean): void {
    const next = new Set(this.selected());
    if (checked) {
      next.add(id);
    } else {
      next.delete(id);
    }
    this.selected.set(next);
  }
}
```

## 111: How do you test NG-ZORRO components without animations?

Use `provideNzNoAnimation` in the test setup. It turns off the component animations, so the tests do not wait for transitions. The `NZ_NO_ANIMATION_CLASS` token exists as well, for components that check it. Keep the animations on in one end-to-end test, so real timing bugs still show up.

```ts
import { TestBed } from "@angular/core/testing";
import { provideNzNoAnimation } from "ng-zorro-antd/core/animation";

TestBed.configureTestingModule({
  providers: [provideNzNoAnimation()],
});
```

## 112: How do you test icons in unit tests?

Use `provideNzIconsTesting` from `ng-zorro-antd/icon/testing`. It is the icon test setup the package provides, so the test module does not need its own icon wiring. Check the icon type that a component passes, such as `nzType`="save", in the test rather than the rendered SVG.

```ts
import { TestBed } from "@angular/core/testing";
import { provideNzIconsTesting } from "ng-zorro-antd/icon/testing";

TestBed.configureTestingModule({
  providers: [provideNzIconsTesting()],
});
```

## 113: How do you test a modal that a component opens with NzModalService?

Inject `NzModalService` in the test and spy on create or confirm. Return a fake `NzModalRef` with an afterClose observable that emits the result you want. This tests the code that reacts to the result, without rendering the real modal. Use a real modal in one integration test to check the template.

```ts
import { TestBed } from "@angular/core/testing";
import { of } from "rxjs";
import { NzModalService } from "ng-zorro-antd/modal";

const modal = TestBed.inject(NzModalService);
spyOn(modal, "create").and.returnValue({ afterClose: of(true) } as never);
```

## 114: What does nzCloseOnNavigation do when the route changes?

When it is true, the modal closes if the router navigates to another page. The default comes from the modal key of `NzConfig`, and each `create` call can override it with the `nzCloseOnNavigation` option. Turn it off for a form that must stay open during a redirect, and handle unsaved changes in a route guard instead.

```ts
this.modal.create({
  nzTitle: "Edit profile",
  nzContent: ProfileFormComponent,
  nzCloseOnNavigation: false,
});
```

## 115: How do you run code after NG-ZORRO renders its overlays?

The modal content is attached after the service call returns, so DOM code that runs right after `NzModalService.create` can find nothing yet. Wait for the content to render before you focus an element or measure it, for example in ngAfterViewInit of the content component. The `NZ_AFTER_NEXT_RENDER` token is exported by the package for the same purpose, and its typings are the place to check its exact contract before use.

## 116: How does NzDrawerService work alongside NzModalService when overlays are nested?

Both services create overlays through the Angular CDK, so a drawer can open on top of a modal, or the other way round. The modal options include `nzZIndex`, which sets the stacking order when the default order is wrong. `NzModalService` also has `closeAll`, which closes every modal it opened. The drawer service has no matching call in its typings, so close a drawer through its `NzDrawerRef`.

```ts
this.modal.create({
  nzTitle: "Confirm",
  nzZIndex: 1100,
  nzContent: ConfirmComponent,
});
```

## 117: When does a message or notification close on its own, and what are the defaults?

A message closes after its `nzDuration`, which defaults to 3000 ms. A notification closes after its `nzDuration`, which defaults to 4500 ms. For a message, a value of 0 or less stops the automatic close. Both global configs and each call accept `nzDuration`, so an error can stay on screen longer than a success.

```ts
import { provideNzConfig } from "ng-zorro-antd/core/config";

export const appConfig = {
  providers: [
    provideNzConfig({
      message: { nzDuration: 4000 },
      notification: { nzDuration: 6000 },
    }),
  ],
};
```

## 118: How do you make a custom icon with the same API as built-in icons?

Create an IconDefinition object with a name, an optional theme, and the icon field, which holds the SVG markup as a string. Register it with `provideNzIcons`, and `nz-icon` then accepts the name like any built-in icon. The type comes from @ant-design/icons-angular. Use a name that does not match a built-in icon, so you do not replace one by accident.

## 119: What is NzIconPatchService for?

`NzIconPatchService` lets you replace or add icons after the app has started. The token `NZ_ICONS_PATCH` takes the extra icon definitions, and `provideNzIconsPatch` registers them. Use it when a plugin or a lazy feature needs icons that the app did not load at startup.

## 120: How do you disable the ripple effect on buttons?

The wave effect is a directive that runs when a user clicks a button. Set `provideNzWave` with disabled set to true in the app config. The same value can be changed in tests or for users who prefer less motion. This is a global switch, so it applies to every component that uses the wave directive.

```ts
import { provideNzWave } from "ng-zorro-antd/core/wave";

providers: [provideNzWave({ disabled: true })];
```

## 121: How do you set the date adapter so that date pickers format dates in a custom way?

Provide an adapter with `provideNzNativeDateAdapter` or `provideNzDateFnsAdapter`, or provide your own adapter for the `NZ_DATE_ADAPTER` token. The adapter defines how a value is parsed and formatted, and the date picker calls it for every display and input. `NZ_DATE_CONFIG` holds other defaults, such as the first day of the week.

```ts
import { ApplicationConfig } from "@angular/core";
import { provideNzNativeDateAdapter } from "ng-zorro-antd/core/time";

export const appConfig: ApplicationConfig = {
  providers: [provideNzNativeDateAdapter({ locale: "de-DE" })],
};
```

## 122: How do you unit test a component that has a date picker, now that v22 needs an adapter?

The date picker needs an adapter in the test setup as well as in the app. Without one it does not work in the test, just as it does not work in the app. Provide the native adapter in `TestBed`, so the test does not depend on the date-fns package. Use fixed dates in the test, so the result does not change with the current day.

```ts
import { TestBed } from "@angular/core/testing";
import { provideNzNativeDateAdapter } from "ng-zorro-antd/core/time";

TestBed.configureTestingModule({
  providers: [provideNzNativeDateAdapter({ locale: "en-US" })],
});
```

## 123: What does the ng update step change for NG-ZORRO 22?

Run ng update `ng-zorro-antd`. The update applies migration rules for renamed classes, inputs and outputs, and for the date adapter. The rules sit under schematics/ng-update in the package. Read any warnings the command prints, because some changes need manual edits. Delete package-lock.json and work on a branch before the update, as the migration guide advises.

```bash
ng update ng-zorro-antd
```

## 124: What is the Node.js requirement for NG-ZORRO 22?

The v22 migration guide lists Node.js 22.22.3 or later, 24.15.0 or later, or 26.0.0 or later. These are the versions that the Angular 22 toolchain supports. Check the Node version on the build machine and in CI before you upgrade the library, or the build fails with an unclear error.

## 125: Why does the migration guide ask you to update @angular/cdk separately?

NG-ZORRO depends on @angular/cdk, and the CDK version must match the major version of Angular. The guide says to run ng update @angular/cdk in a project that uses the CDK. Skipping this step can leave the overlays and the virtual scroll on an older API. Update Angular first, then NG-ZORRO, then the CDK, and test the overlays after each step.

## 126: How is the NG-ZORRO Less source organized?

The style folder holds the theme. style/themes/default.less defines the Less variables, such as @primary-color and @font-size-base. style/core holds the component styles that read those variables. The top-level `ng-zorro-antd.less` file imports the entry, and the dark, compact and aliyun files swap the variable set. Changing a variable in a Less build changes every component that uses it.

## 127: What is the difference between ng-zorro-antd.less and ng-zorro-antd.variable.less?

`ng-zorro-antd.less` compiles the colors and sizes into the output at build time. `ng-zorro-antd.variable.less` adds CSS custom properties, such as --ant-primary-color, on the html element. The variable build lets you change a token at runtime without a rebuild. Choose the Less build when you need full control of the Less variables, and the variable build when the theme must change without a new build.

## 128: How do you override the NG-ZORRO Less variables, such as the primary color, at build time?

The NG-ZORRO docs show the override as a `modifyVars` object that is passed to the Less compiler. Keys are the Less variable names without the `@` sign. The values replace the defaults in `style/themes/default.less`, such as `primary-color`, and the components then build with the new colors. Keep the override in the build config, not in the component styles. How the object reaches the Less compiler depends on your builder, so check its Less options.

```js
// Less compiler options (the docs show this for a webpack less-loader setup)
modifyVars: {
  'primary-color': '#1DA57A',
  'border-radius-base': '2px'
}
```

## 129: Why should you not style NG-ZORRO internals with ::ng-deep?

`::ng-deep` turns off view encapsulation for the selector, so the rule can reach inside the component. That works, but the rule then leaks to any element that matches, and the selector breaks when NG-ZORRO renames an internal class. Prefer the public inputs, the theme tokens and the global stylesheet. The safer pattern is a class on your own wrapper, with one global rule that targets a public class.

```css
/* styles.css, global stylesheet */
.order-card .ant-card-body {
  padding: 12px;
}
```

## 130: How does NG-ZORRO inject its theme styles when a strict CSP is in place?

registerTheme takes a cspNonce argument. The function writes the theme style into the page, and it adds the nonce so the browser accepts the inline style under a strict Content Security Policy. Pass the nonce from your server template. Without the nonce, a strict policy blocks the style and the components lose their look.

## 131: What is the risk of putting user text in an nz-table cell as HTML?

Angular escapes text in an interpolation, so `{{ value }}` shows user text as plain text. The risk comes from `innerHTML` bindings, which Angular sanitizes but which are still best avoided for untrusted data. Keep user text in interpolation, and keep HTML in components that you control. The same rule holds for values passed to `nzTitle` or `nzContent` that come from the server.

```html
<td>{{ row.note }}</td>
```

## 132: How does NG-ZORRO support keyboard use in a modal?

The modal options include `nzKeyboard`, which closes the modal on Escape when it is true. `nzMaskClosable` controls closing from a click on the backdrop. `nzAutofocus` chooses which button gets focus when the modal opens. Check that the close control in your own content is reachable with Tab.

```ts
this.modal.create({
  nzTitle: "Delete item",
  nzContent: ConfirmDeleteComponent,
  nzKeyboard: true,
  nzMaskClosable: false,
  nzAutofocus: "cancel",
});
```

## 133: What accessibility checks should you run on an NG-ZORRO form?

Give each `nz-form-label` an `nzFor` value that matches the id of the input, so the label is linked to the field. Set `nzErrorTip` so the error text is in the DOM next to the field. Test with a keyboard and a screen reader, and check that the `nzRequired` mark is not the only sign of a required field. Angular's own accessibility tools and the browser accessibility tree show the labels and errors.

```html
<nz-form-label nzFor="email" nzRequired>Email</nz-form-label>
<nz-form-control nzErrorTip="Enter a valid email">
  <input nz-input id="email" formControlName="email" />
</nz-form-control>
```

## 134: What does the ng generate ng-zorro-antd:sidemenu schematic give you?

It generates a starter page with a side menu layout, built from `nz-layout`, `nz-sider` and `nz-menu`. The topnav schematic makes a top navigation layout instead. The blank schematic gives an empty page with the layout chrome. Use them as a starting point, then move the generated code into your own feature structure.

```bash
ng generate ng-zorro-antd:sidemenu
ng generate ng-zorro-antd:topnav
```

## 135: What does the add-icon-assets schematic do?

The add-icon-assets schematic copies icon assets into the project, so the icons can be served from the app instead of loaded from a CDN. Run it when the app must work offline or under a strict network policy. Check the generated files and the Angular assets setting in angular.json after you run it.

```bash
ng generate ng-zorro-antd:add-icon-assets
```

## 136: What do the ng-update migration rules cover?

The ng-update step includes migrations for class names, input names, output names and import specifiers. Each one renames a symbol in the code of the project when a major version removes or changes it. There are also template rules for components such as the table, modal, form and tooltip. The upgrade checks warn about patterns the schematic cannot change safely, and you fix those by hand.

## 137: How do secondary entry points help with bundle size?

Each component has its own entry point, such as `ng-zorro-antd/table` and `ng-zorro-antd/modal`. The package.json exports map sends each import to its own file. Import only the components you use, and the bundler leaves the rest out. Importing from a shared path makes the bundle bigger, because the bundler then has to include more code.

```ts
import { NzTableComponent } from "ng-zorro-antd/table";
import { NzButtonComponent } from "ng-zorro-antd/button";
```

## 138: How does the dynamicIcon option change the icon setup?

The ng add option dynamicIcon turns on dynamic loading of icons, which the schematic describes as the icon loading mode. Choose it when the app uses many icons and you do not want to list them all. A bundled set with `provideNzIcons` is explicit, so you can see exactly which icons ship, and it grows with the number of icons you list.

## 139: Why does an nz-space-compact group look wrong when children have different heights?

`nz-space-compact` joins its children into one control, and it sets the same size on each child through the `NZ_SPACE_COMPACT_SIZE` token. Mixed heights usually come from children that set their own size or from custom styles on one child. Give every child the same size, remove the extra margin on the children, and check the rendered height in the browser.

```html
<nz-space-compact>
  <input nz-input [(ngModel)]="from" />
  <button nz-button nzType="primary">Go</button>
</nz-space-compact>
```

## 140: How do you show validation status from a form control in a custom component?

Use the `NzFormStatusService` to join the status of the parent `nz-form-item` to your component. Set `nzStatus` on the input inside the component, with the value error or warning. Keep the error text in `nz-form-control`, so the form layout stays the same for custom and built-in inputs.

## 141: How do you turn off the automatic form tips for a whole form?

Set `nzDisableAutoTips` on the `nz-form` directive. The auto tips show a message for common validation errors, such as required fields, based on the `nzAutoTips` map. Use `provideNzConfig` with the form key to set the messages for the whole app, and `nzDisableAutoTips` to turn the feature off for one form.

## 142: How do you define a custom validation message for the whole app?

Set the `nzAutoTips` map in the form key of `provideNzConfig`. The map has a language key for each error name, such as required, and the message as the value. Apply it to every form in the app. A form can still override the map with its own `nzAutoTips` input.

```ts
import { provideNzConfig } from "ng-zorro-antd/core/config";

providers: [
  provideNzConfig({
    form: {
      nzAutoTips: {
        en_US: { required: "This field is required" },
      },
    },
  }),
];
```

## 143: How do you handle many table rows with nzVirtualMinBufferPx and nzVirtualMaxBufferPx?

These inputs set how many pixels of rows the virtual list renders above and below the visible area. A bigger buffer reduces blank areas during fast scrolling, and costs more DOM nodes. A smaller buffer uses less memory and can show blank rows when the user scrolls quickly. Tune both values with the row height and test with real data.

## 144: What is the trade-off between nzFrontPagination and server-side paging?

With front pagination, the table holds all rows and slices them in the browser. This is simple and gives instant page changes, but the full data set must fit in memory and arrive in one call. Server-side paging sends only the current page and needs `nzTotal` and a query handler. Use front pagination for small, stable lists, and server-side paging when the data set is large or changes often.

## 145: How do you approach a page that must show a large dashboard with several statistics?

Use `nz-layout` for the page frame, `nz-row` and `nz-col` with `nzXs` and `nzLg` for the grid, and one `nz-card` per panel. Show numbers with `nz-statistic`, and load each panel separately so one slow request does not block the page. Use `nz-skeleton` for panels that are still loading.

```html
<div nz-row [nzGutter]="16">
  <div nz-col nzXs="24" nzLg="6">
    <nz-card
      ><nz-statistic nzTitle="Orders" [nzValue]="orders()"></nz-statistic
    ></nz-card>
  </div>
  <div nz-col nzXs="24" nzLg="6">
    <nz-card
      ><nz-statistic nzTitle="Revenue" [nzValue]="revenue()"></nz-statistic
    ></nz-card>
  </div>
</div>
```

## 146: How do you migrate a project from NgModule imports to standalone imports?

Replace each NgModule import, such as `NzButtonModule`, with the standalone component or directive it exports, such as `NzButtonComponent`. Update the imports array of each standalone component and the imports of each NgModule. Run the build after each file, because the compiler reports the missing symbols. The NgModules still exist, so a partial migration works.

## 147: How do you choose between NG-ZORRO and Angular Material for a new internal tool?

Choose NG-ZORRO when you want the Ant Design look, a large set of enterprise components and a built-in table with sorting, filtering and selection. Choose Angular Material when the team wants Material Design, the official Angular team's support path, and CDK building blocks for custom components. Check the licensing, the theme approach and the team's existing design language before you decide. Either choice works with signals and standalone components.

## 148: How do you give table columns stable widths so the layout does not shift?

Pass one list with `nzWidthConfig`, which takes a width string for each column, or set `nzWidth` on each `th`. Set `nzScroll` with an `x` value when the total width is larger than the container, so the table scrolls sideways instead of squeezing the columns. Stable widths also stop the columns from jumping when new rows load.

```html
<nz-table
  [nzData]="rows"
  [nzWidthConfig]="['200px', '120px', '160px']"
  [nzScroll]="{ x: '600px' }"
></nz-table>
```

## 149: A nz-form-control does not show its error after a submit. What do you check?

Check that the control is invalid and touched, because the error shows only after the user interacts with the field. Call markAsTouched on each control in the group before you read the errors, or use a submit handler that marks the whole form. Confirm that `nzErrorTip` is set on the `nz-form-control` that wraps the input. Then check `nzValidateStatus`, which can read the form control directly.

```ts
submit(): void {
  this.form.markAllAsTouched();
  if (this.form.invalid) return;
  console.log(this.form.getRawValue());
}
```

## 150: What should you check before you upgrade NG-ZORRO to a new major version?

Read the migration guide for that version and the changelog, then check the Angular version and the Node.js version against the listed minimum. Run ng update `ng-zorro-antd` on a branch, and read every warning it prints. Set the date adapter if the app uses date controls, and run the tests with the animations turned off and on. Finally, check the theme, the locale and each table and form on screen, because visual changes do not always fail a test.
