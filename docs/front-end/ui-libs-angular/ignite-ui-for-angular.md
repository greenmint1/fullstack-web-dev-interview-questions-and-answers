# Ignite UI for Angular Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 questions on Ignite UI for Angular, split 50 easy, 50 moderate and 50 advanced. The answers target `igniteui-angular` version 22.3.4, which is the current release that matches Angular 22. Where the library is dual licensed or has a premium part, the answer says so.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Ignite UI for Angular, and who maintains it?](#1-what-is-ignite-ui-for-angular-and-who-maintains-it)
- [2: Which Angular version does igniteui-angular 22 support?](#2-which-angular-version-does-igniteui-angular-22-support)
- [3: How do you add Ignite UI for Angular to an existing Angular project?](#3-how-do-you-add-ignite-ui-for-angular-to-an-existing-angular-project)
- [4: What import paths does the library offer?](#4-what-import-paths-does-the-library-offer)
- [5: What does the igx prefix mean in Ignite UI for Angular?](#5-what-does-the-igx-prefix-mean-in-ignite-ui-for-angular)
- [6: How do you add the pre-built theme CSS to an app?](#6-how-do-you-add-the-pre-built-theme-css-to-an-app)
- [7: Which design systems and modes does the pre-built theme cover?](#7-which-design-systems-and-modes-does-the-pre-built-theme-cover)
- [8: How do you style a button with Ignite UI?](#8-how-do-you-style-a-button-with-ignite-ui)
- [9: How do you build a labeled text field with igx-input-group?](#9-how-do-you-build-a-labeled-text-field-with-igx-input-group)
- [10: How do you add a prefix, suffix or hint to an input group?](#10-how-do-you-add-a-prefix-suffix-or-hint-to-an-input-group)
- [11: What is the difference between igx-combo and igx-select?](#11-what-is-the-difference-between-igx-combo-and-igx-select)
- [12: How do you bind data to igx-combo?](#12-how-do-you-bind-data-to-igx-combo)
- [13: How do you read the value from igx-date-picker?](#13-how-do-you-read-the-value-from-igx-date-picker)
- [14: What is the igx-calendar component used for?](#14-what-is-the-igx-calendar-component-used-for)
- [15: How do you open and close an igx-dialog from code?](#15-how-do-you-open-and-close-an-igx-dialog-from-code)
- [16: Which grid components does the library provide?](#16-which-grid-components-does-the-library-provide)
- [17: How do you define columns for igx-grid?](#17-how-do-you-define-columns-for-igx-grid)
- [18: What does autoGenerate do on igx-grid?](#18-what-does-autogenerate-do-on-igx-grid)
- [19: Why must the grid have a height?](#19-why-must-the-grid-have-a-height)
- [20: How does igx-grid handle sorting and filtering by default?](#20-how-does-igx-grid-handle-sorting-and-filtering-by-default)
- [21: How do you show a paginator under a grid?](#21-how-do-you-show-a-paginator-under-a-grid)
- [22: How do you customize how a grid cell looks?](#22-how-do-you-customize-how-a-grid-cell-looks)
- [23: How do you customize a grid column header?](#23-how-do-you-customize-a-grid-column-header)
- [24: Are igx components standalone?](#24-are-igx-components-standalone)
- [25: How do you use the legacy NgModule imports?](#25-how-do-you-use-the-legacy-ngmodule-imports)
- [26: What is the purpose of igx-grid-lite?](#26-what-is-the-purpose-of-igx-grid-lite)
- [27: How do you set up igx-grid-lite with manual columns?](#27-how-do-you-set-up-igx-grid-lite-with-manual-columns)
- [28: What are the ig CLI commands in Ignite UI?](#28-what-are-the-ig-cli-commands-in-ignite-ui)
- [29: What is the igx-tabs component?](#29-what-is-the-igx-tabs-component)
- [30: What is igx-toast and how do you show one?](#30-what-is-igx-toast-and-how-do-you-show-one)
- [31: What is igx-snackbar and how does it differ from igx-toast?](#31-what-is-igx-snackbar-and-how-does-it-differ-from-igx-toast)
- [32: What is igx-banner used for?](#32-what-is-igx-banner-used-for)
- [33: How do you make an accordion with igx-accordion?](#33-how-do-you-make-an-accordion-with-igx-accordion)
- [34: What does igx-card provide?](#34-what-does-igx-card-provide)
- [35: What is igx-chip and how is it used?](#35-what-is-igx-chip-and-how-is-it-used)
- [36: What is igx-carousel?](#36-what-is-igx-carousel)
- [37: What is igx-stepper?](#37-what-is-igx-stepper)
- [38: What does igx-paginator do outside a grid?](#38-what-does-igx-paginator-do-outside-a-grid)
- [39: What is igx-switch?](#39-what-is-igx-switch)
- [40: What is igx-radio-group used for?](#40-what-is-igx-radio-group-used-for)
- [41: What is igx-slider and how do you bind its value?](#41-what-is-igx-slider-and-how-do-you-bind-its-value)
- [42: What is igx-avatar?](#42-what-is-igx-avatar)
- [43: What is igx-badge?](#43-what-is-igx-badge)
- [44: What is igx-progress-bar and what is the circular version?](#44-what-is-igx-progress-bar-and-what-is-the-circular-version)
- [45: What is the igx-navbar component?](#45-what-is-the-igx-navbar-component)
- [46: What is igx-navigation-drawer?](#46-what-is-igx-navigation-drawer)
- [47: What is igxDrag and igxDrop used for?](#47-what-is-igxdrag-and-igxdrop-used-for)
- [48: What is the igx-bottom-nav component?](#48-what-is-the-igx-bottom-nav-component)
- [49: What is the igxMask directive?](#49-what-is-the-igxmask-directive)
- [50: Which Ignite UI component handles a date and time input?](#50-which-ignite-ui-component-handles-a-date-and-time-input)

### Moderate Questions (51-100)

- [51: How do you use igx-input-group with reactive forms?](#51-how-do-you-use-igx-input-group-with-reactive-forms)
- [52: What validators can you set on igx-column in a grid?](#52-what-validators-can-you-set-on-igx-column-in-a-grid)
- [53: How do you turn on cell editing in igx-grid?](#53-how-do-you-turn-on-cell-editing-in-igx-grid)
- [54: What is the difference between rowEditable and batchEditing?](#54-what-is-the-difference-between-roweditable-and-batchediting)
- [55: How do you use grid transactions to commit or undo changes?](#55-how-do-you-use-grid-transactions-to-commit-or-undo-changes)
- [56: How do you add a new row from code in igx-grid?](#56-how-do-you-add-a-new-row-from-code-in-igx-grid)
- [57: How do you delete rows in igx-grid and get notified?](#57-how-do-you-delete-rows-in-igx-grid-and-get-notified)
- [58: How do you get the value that the user typed before the change is saved?](#58-how-do-you-get-the-value-that-the-user-typed-before-the-change-is-saved)
- [59: What does the primaryKey input do in igx-grid?](#59-what-does-the-primarykey-input-do-in-igx-grid)
- [60: How do you enable multiple row selection in igx-grid?](#60-how-do-you-enable-multiple-row-selection-in-igx-grid)
- [61: How does igx-grid decide where sorting and filtering run?](#61-how-does-igx-grid-decide-where-sorting-and-filtering-run)
- [62: What filter modes does igx-grid offer?](#62-what-filter-modes-does-igx-grid-offer)
- [63: How do you set up remote paging with igx-grid?](#63-how-do-you-set-up-remote-paging-with-igx-grid)
- [64: How does remote virtualization differ from remote paging?](#64-how-does-remote-virtualization-differ-from-remote-paging)
- [65: How do you use the dataPreLoad event in igx-grid?](#65-how-do-you-use-the-datapreload-event-in-igx-grid)
- [66: What is the igxGridState directive for?](#66-what-is-the-igxgridstate-directive-for)
- [67: How do you set up a hierarchical grid with a row island?](#67-how-do-you-set-up-a-hierarchical-grid-with-a-row-island)
- [68: How do you show nested data in an igx-tree-grid?](#68-how-do-you-show-nested-data-in-an-igx-tree-grid)
- [69: How do you configure an igx-pivot-grid?](#69-how-do-you-configure-an-igx-pivot-grid)
- [70: Which aggregate functions does IgxPivotNumericAggregate provide?](#70-which-aggregate-functions-does-igxpivotnumericaggregate-provide)
- [71: What does the igx-pivot-data-selector do?](#71-what-does-the-igx-pivot-data-selector-do)
- [72: How do you use the excel style filter in a grid?](#72-how-do-you-use-the-excel-style-filter-in-a-grid)
- [73: How do you export grid data to CSV, Excel or PDF?](#73-how-do-you-export-grid-data-to-csv-excel-or-pdf)
- [74: Why does igx-grid show a blank area when it has no height?](#74-why-does-igx-grid-show-a-blank-area-when-it-has-no-height)
- [75: How do you set a default page size for a paginator in igx-grid?](#75-how-do-you-set-a-default-page-size-for-a-paginator-in-igx-grid)
- [76: How do you filter a long list in igx-combo and set its height?](#76-how-do-you-filter-a-long-list-in-igx-combo-and-set-its-height)
- [77: How do you let users add a new item to an igx-combo?](#77-how-do-you-let-users-add-a-new-item-to-an-igx-combo)
- [78: How do you add a header or footer to an igx-combo drop-down?](#78-how-do-you-add-a-header-or-footer-to-an-igx-combo-drop-down)
- [79: How do you cancel a selection in igx-combo?](#79-how-do-you-cancel-a-selection-in-igx-combo)
- [80: How do you set a minimum and maximum date in igx-date-picker?](#80-how-do-you-set-a-minimum-and-maximum-date-in-igx-date-picker)
- [81: How do you show two months and week numbers in igx-date-picker?](#81-how-do-you-show-two-months-and-week-numbers-in-igx-date-picker)
- [82: How do you change how a date is displayed in igx-date-picker?](#82-how-do-you-change-how-a-date-is-displayed-in-igx-date-picker)
- [83: How do you localize igx-date-picker to another language?](#83-how-do-you-localize-igx-date-picker-to-another-language)
- [84: How does igx-calendar differ from igx-date-range-picker?](#84-how-does-igx-calendar-differ-from-igx-date-range-picker)
- [85: How do you create a reusable overlay with IgxOverlayService?](#85-how-do-you-create-a-reusable-overlay-with-igxoverlayservice)
- [86: What does an OverlaySettings object control?](#86-what-does-an-overlaysettings-object-control)
- [87: How do you close an overlay when the user clicks outside it?](#87-how-do-you-close-an-overlay-when-the-user-clicks-outside-it)
- [88: What events does IgxOverlayService emit?](#88-what-events-does-igxoverlayservice-emit)
- [89: How do you attach a tooltip-like toggle with the igxToggle directive?](#89-how-do-you-attach-a-tooltip-like-toggle-with-the-igxtoggle-directive)
- [90: How do you set a theme color with Sass in Ignite UI?](#90-how-do-you-set-a-theme-color-with-sass-in-ignite-ui)
- [91: How do you set the typography of an Ignite UI Sass theme?](#91-how-do-you-set-the-typography-of-an-ignite-ui-sass-theme)
- [92: What do the --ig-size, --ig-spacing and --ig-radius-factor variables do?](#92-what-do-the---ig-size---ig-spacing-and---ig-radius-factor-variables-do)
- [93: How do you use palette CSS variables in your own styles?](#93-how-do-you-use-palette-css-variables-in-your-own-styles)
- [94: What is the difference between the tokens mixin and css-vars?](#94-what-is-the-difference-between-the-tokens-mixin-and-css-vars)
- [95: How do you make a component-level theme for igx-avatar?](#95-how-do-you-make-a-component-level-theme-for-igx-avatar)
- [96: How do you turn on enhanced accessibility in the theme?](#96-how-do-you-turn-on-enhanced-accessibility-in-the-theme)
- [97: How do you make an igx-grid keyboard friendly?](#97-how-do-you-make-an-igx-grid-keyboard-friendly)
- [98: How do you test a component that uses igx-grid in unit tests?](#98-how-do-you-test-a-component-that-uses-igx-grid-in-unit-tests)
- [99: What should you check when an igx component looks unstyled in production?](#99-what-should-you-check-when-an-igx-component-looks-unstyled-in-production)
- [100: When would you choose Ignite UI for Angular over Angular Material?](#100-when-would-you-choose-ignite-ui-for-angular-over-angular-material)

### Advanced Questions (101-150)

- [101: How do the grid's data inputs work with Angular change detection?](#101-how-do-the-grids-data-inputs-work-with-angular-change-detection)
- [102: Why might igx-grid not update after a push to the array?](#102-why-might-igx-grid-not-update-after-a-push-to-the-array)
- [103: How does virtualization keep the grid fast with large data?](#103-how-does-virtualization-keep-the-grid-fast-with-large-data)
- [104: When should you use remote virtualization instead of loading all rows?](#104-when-should-you-use-remote-virtualization-instead-of-loading-all-rows)
- [105: What is the cost of putting an igx-combo over a 100,000 item list?](#105-what-is-the-cost-of-putting-an-igx-combo-over-a-100000-item-list)
- [106: How do you keep the bundle small when you only use a few components?](#106-how-do-you-keep-the-bundle-small-when-you-only-use-a-few-components)
- [107: What is the role of igniteui-webcomponents and igniteui-grid-lite?](#107-what-is-the-role-of-igniteui-webcomponents-and-igniteui-grid-lite)
- [108: What does a dual license mean for an Angular team shipping a commercial product?](#108-what-does-a-dual-license-mean-for-an-angular-team-shipping-a-commercial-product)
- [109: How does the licensed package differ from the open source package?](#109-how-does-the-licensed-package-differ-from-the-open-source-package)
- [110: How do you update Ignite UI for Angular to a new major version?](#110-how-do-you-update-ignite-ui-for-angular-to-a-new-major-version)
- [111: What does an import migration in the package's migrations folder do?](#111-what-does-an-import-migration-in-the-packages-migrations-folder-do)
- [112: How do you handle a breaking change in igx-grid column configuration after an upgrade?](#112-how-do-you-handle-a-breaking-change-in-igx-grid-column-configuration-after-an-upgrade)
- [113: How do you avoid an accidental downgrade when you add the CLI?](#113-how-do-you-avoid-an-accidental-downgrade-when-you-add-the-cli)
- [114: How would you migrate from the older NgModule imports to standalone imports?](#114-how-would-you-migrate-from-the-older-ngmodule-imports-to-standalone-imports)
- [115: How do you localize grid text such as the paging and filter labels?](#115-how-do-you-localize-grid-text-such-as-the-paging-and-filter-labels)
- [116: How do you set the locale for the whole app?](#116-how-do-you-set-the-locale-for-the-whole-app)
- [117: How do you protect an app from XSS when you use a custom grid cell or formatter?](#117-how-do-you-protect-an-app-from-xss-when-you-use-a-custom-grid-cell-or-formatter)
- [118: How does igx-grid support screen readers?](#118-how-does-igx-grid-support-screen-readers)
- [119: What accessibility checks should you run on Ignite UI forms?](#119-what-accessibility-checks-should-you-run-on-ignite-ui-forms)
- [120: How do you debug a combo that does not show its items?](#120-how-do-you-debug-a-combo-that-does-not-show-its-items)
- [121: How do you debug a date picker that shows the wrong date?](#121-how-do-you-debug-a-date-picker-that-shows-the-wrong-date)
- [122: How do you handle time zones in igx-date-picker values?](#122-how-do-you-handle-time-zones-in-igx-date-picker-values)
- [123: How would you design a grid for editing many rows and saving them in one request?](#123-how-would-you-design-a-grid-for-editing-many-rows-and-saving-them-in-one-request)
- [124: What are the trade-offs between a grid with transactions and a form-based edit screen?](#124-what-are-the-trade-offs-between-a-grid-with-transactions-and-a-form-based-edit-screen)
- [125: How do you export a pivot grid with its aggregated values?](#125-how-do-you-export-a-pivot-grid-with-its-aggregated-values)
- [126: How do you group rows by a column in igx-grid?](#126-how-do-you-group-rows-by-a-column-in-igx-grid)
- [127: How do you show totals under a grid with a summary row?](#127-how-do-you-show-totals-under-a-grid-with-a-summary-row)
- [128: How do you pin columns to the left or right of igx-grid?](#128-how-do-you-pin-columns-to-the-left-or-right-of-igx-grid)
- [129: How do you merge identical cells in a grid?](#129-how-do-you-merge-identical-cells-in-a-grid)
- [130: What does the advanced filtering dialog give users?](#130-what-does-the-advanced-filtering-dialog-give-users)
- [131: How do you save and restore the grid state between page visits?](#131-how-do-you-save-and-restore-the-grid-state-between-page-visits)
- [132: How do you let users reorder columns by dragging?](#132-how-do-you-let-users-reorder-columns-by-dragging)
- [133: How do you add a chat component to an app?](#133-how-do-you-add-a-chat-component-to-an-app)
- [134: How do you choose between igx-grid-lite and igx-grid for a new project?](#134-how-do-you-choose-between-igx-grid-lite-and-igx-grid-for-a-new-project)
- [135: How do you move a project from pre-built CSS to a Sass theme?](#135-how-do-you-move-a-project-from-pre-built-css-to-a-sass-theme)
- [136: What is the palette generator migration in version 22.3?](#136-what-is-the-palette-generator-migration-in-version-223)
- [137: How do you set up dark mode with the pre-built themes?](#137-how-do-you-set-up-dark-mode-with-the-pre-built-themes)
- [138: How do you tune the look of one grid without changing the whole app?](#138-how-do-you-tune-the-look-of-one-grid-without-changing-the-whole-app)
- [139: How do you handle a grid that needs to show different data for each user role?](#139-how-do-you-handle-a-grid-that-needs-to-show-different-data-for-each-user-role)
- [140: How do you run a long export without freezing the browser?](#140-how-do-you-run-a-long-export-without-freezing-the-browser)
- [141: How do you migrate a grid from another vendor to igx-grid?](#141-how-do-you-migrate-a-grid-from-another-vendor-to-igx-grid)
- [142: How do you test an igx-grid feature that depends on user scrolling?](#142-how-do-you-test-an-igx-grid-feature-that-depends-on-user-scrolling)
- [143: How would you debug a grid that flickers when the data updates?](#143-how-would-you-debug-a-grid-that-flickers-when-the-data-updates)
- [144: How do you handle the Ignite UI CLI when you start a new project?](#144-how-do-you-handle-the-ignite-ui-cli-when-you-start-a-new-project)
- [145: What is the best way to structure a large app that uses many Ignite UI components?](#145-what-is-the-best-way-to-structure-a-large-app-that-uses-many-ignite-ui-components)
- [146: How do you decide between a paginator and virtualization for a grid?](#146-how-do-you-decide-between-a-paginator-and-virtualization-for-a-grid)
- [147: What happens if the Angular version and the igniteui-angular version do not match?](#147-what-happens-if-the-angular-version-and-the-igniteui-angular-version-do-not-match)
- [148: How do you check whether a component is open source or commercial?](#148-how-do-you-check-whether-a-component-is-open-source-or-commercial)
- [149: What questions should you ask before you pick Ignite UI for a project?](#149-what-questions-should-you-ask-before-you-pick-ignite-ui-for-a-project)
- [150: How would you explain Ignite UI for Angular's strengths and risks to a team lead?](#150-how-would-you-explain-ignite-ui-for-angulars-strengths-and-risks-to-a-team-lead)

---

# Easy Questions (1-50)

## 1: What is Ignite UI for Angular, and who maintains it?

Ignite UI for Angular is a set of Angular-native UI components made by Infragistics. The main npm package is `igniteui-angular`. It covers form controls, layout, navigation, dialogs, date pickers, combos and several data grids. The package is dual licensed, so some parts are MIT and the rest need a commercial Infragistics license.

## 2: Which Angular version does igniteui-angular 22 support?

The package declares Angular 22 as its peer dependency for `@angular/core`, `@angular/common`, `@angular/forms` and `@angular/animations`. It also needs `igniteui-webcomponents` (~7.5.0) and `igniteui-grid-lite` (~0.12.0). Use the version that matches your Angular major, because the peer ranges are strict.

## 3: How do you add Ignite UI for Angular to an existing Angular project?

Run `ng add igniteui-angular` in the project root. The package ships an `ng-add` schematic that sets up the library and the Ignite UI CLI. After that you can use the `ig` commands, such as `ig add`.

```bash
ng add igniteui-angular
```

## 4: What import paths does the library offer?

The root entry point is `igniteui-angular`, but the package also has per-feature subpath entry points. Grid code uses paths such as `igniteui-angular/grids/grid`, and form controls use paths such as `igniteui-angular/combo` or `igniteui-angular/date-picker`. Subpath imports help tree shaking because the bundle only pulls in the feature you use.

```typescript
import { IgxGridComponent } from "igniteui-angular/grids/grid";
import { IgxColumnComponent } from "igniteui-angular/grids/core";
import { IgxComboComponent } from "igniteui-angular/combo";
import { IgxDatePickerComponent } from "igniteui-angular/date-picker";
```

## 5: What does the igx prefix mean in Ignite UI for Angular?

The prefix marks the library's public names. Components use the `igx-` tag, such as `igx-grid`, `igx-combo` or `igx-dialog`. Directives use an `igx` camel-case attribute, such as `igxButton`, `igxInput` or `igxLabel`. Services and classes use the `Igx` prefix, such as `IgxOverlayService`.

## 6: How do you add the pre-built theme CSS to an app?

Add the CSS file to the `styles` array in `angular.json`. The default light Material theme is `igniteui-angular.css`. The dark version is `igniteui-angular-dark.css`, and both live under `node_modules/igniteui-angular/styles/`.

```json
{
  "projects": {
    "my-app": {
      "architect": {
        "build": {
          "options": {
            "styles": [
              "node_modules/igniteui-angular/styles/igniteui-angular.css"
            ]
          }
        }
      }
    }
  }
}
```

## 7: Which design systems and modes does the pre-built theme cover?

The library has four design systems: Material (the default), Bootstrap, Fluent and Indigo. Each one has a light and a dark CSS file, such as `igniteui-fluent-light.css` and `igniteui-indigo-dark.css`. Pick one design system for the whole app so that spacing and typography stay consistent.

## 8: How do you style a button with Ignite UI?

Add the `igxButton` directive to a native `button` element. The directive is standalone and comes from the `igniteui-angular/button` path in the typings. Ignite UI also provides `igxIconButton` for icon-only buttons.

```typescript
import { Component } from "@angular/core";
import { IgxButtonDirective } from "igniteui-angular/directives";

@Component({
  selector: "app-save",
  imports: [IgxButtonDirective],
  template: `<button igxButton (click)="save()">Save</button>`,
})
export class SaveComponent {
  save() {
    console.log("saved");
  }
}
```

## 9: How do you build a labeled text field with igx-input-group?

Wrap a native input in `igx-input-group`, then add the `igxInput` directive to the input and `igxLabel` to a label element. The group draws the outline, label and underline for you. This is the standard way to get a Material-style field in the library.

```html
<igx-input-group>
  <label igxLabel for="name">Full name</label>
  <input igxInput id="name" type="text" name="name" [(ngModel)]="name" />
</igx-input-group>
```

## 10: How do you add a prefix, suffix or hint to an input group?

Project the content with the `igx-prefix` and `igx-suffix` elements, or with the `igxPrefix` and `igxSuffix` attributes. Use `igx-hint` for helper or error text under the field. The input group reads these slots through content projection.

```html
<igx-input-group>
  <igx-prefix><igx-icon>search</igx-icon></igx-prefix>
  <input igxInput type="search" name="q" />
  <igx-suffix>kg</igx-suffix>
  <igx-hint>Type at least three characters</igx-hint>
</igx-input-group>
```

## 11: What is the difference between igx-combo and igx-select?

`igx-select` is a single-selection dropdown, similar to a native select with a custom panel. `igx-combo` lets you search, filter and select many items, and it supports a footer, a header and an add-item action. Use `igx-combo` when the list is long or users need to pick several values.

## 12: How do you bind data to igx-combo?

Pass an array to `[data]`, then set `valueKey` to the property that identifies each item and `displayKey` to the text to show. When the list has primitive values you can skip both keys. The combo emits `selectionChanged` and `selectionChanging` events when the user changes the selection.

```typescript
import { Component } from "@angular/core";
import { IgxComboComponent } from "igniteui-angular/combo";

interface Country {
  id: number;
  name: string;
}

@Component({
  selector: "app-country-picker",
  imports: [IgxComboComponent],
  template: `
    <igx-combo
      [data]="countries"
      valueKey="id"
      displayKey="name"
      placeholder="Pick countries"
    ></igx-combo>
  `,
})
export class CountryPickerComponent {
  countries: Country[] = [
    { id: 1, name: "Georgia" },
    { id: 2, name: "Armenia" },
  ];
}
```

## 13: How do you read the value from igx-date-picker?

Bind the value with `[(value)]`, which uses a `Date`. The component also emits a `valueChange` event. Use `displayFormat` to control how the picked date is shown in the input, for example `displayFormat="EE/M/yy"`.

```html
<igx-date-picker
  [(value)]="startDate"
  displayFormat="dd/MM/yyyy"
  label="Start date"
></igx-date-picker>
```

## 14: What is the igx-calendar component used for?

`igx-calendar` is a standalone month calendar. It shows days, months and years, and you can choose a single date or a range. The date picker uses the same calendar internally, so it is useful when you want the calendar inline on the page.

## 15: How do you open and close an igx-dialog from code?

Give the dialog a template reference variable, then call `open()`, `close()` or `toggle()` on it. The dialog is an overlay, so it sits above the page until you close it. Use `igx-dialog-title` and `igx-dialog-actions` for the header and the buttons.

```typescript
import { Component, viewChild } from "@angular/core";
import { IgxDialogComponent } from "igniteui-angular/dialog";
import { IgxButtonDirective } from "igniteui-angular/directives";

@Component({
  selector: "app-delete",
  imports: [IgxDialogComponent, IgxButtonDirective],
  template: `
    <button igxButton (click)="dialog().open()">Delete</button>
    <igx-dialog #dialog leftButtonLabel="Cancel" rightButtonLabel="Delete">
      <igx-dialog-title>Delete item</igx-dialog-title>
      <p>This cannot be undone.</p>
    </igx-dialog>
  `,
})
export class DeleteComponent {
  dialog = viewChild.required<IgxDialogComponent>("dialog");
}
```

## 16: Which grid components does the library provide?

Ignite UI for Angular has five grid tags: `igx-grid`, `igx-hierarchical-grid`, `igx-tree-grid`, `igx-pivot-grid` and `igx-grid-lite`. The first four come from the commercial grids packages in the main package. `igx-grid-lite` is a lightweight wrapper around the `igniteui-grid-lite` web component, and it is covered by the MIT license.

## 17: How do you define columns for igx-grid?

Put `igx-column` elements inside `igx-grid`, and set `field` to the property name in each row. Use `dataType` so that sorting and filtering treat the value correctly. Column width and header text are also set on `igx-column`.

```html
<igx-grid [data]="products" primaryKey="id" height="400px" width="100%">
  <igx-column
    field="name"
    header="Product"
    [sortable]="true"
    [filterable]="true"
  ></igx-column>
  <igx-column
    field="price"
    header="Price"
    dataType="number"
    width="120px"
  ></igx-column>
</igx-grid>
```

## 18: What does autoGenerate do on igx-grid?

Setting `[autoGenerate]="true"` creates one column for each property found in the first data item. This is handy for prototypes. In production apps, define the columns yourself so that the order, types and headers are stable.

## 19: Why must the grid have a height?

The grid uses virtualization, so it needs a fixed or bounded height to know how many rows to render. Set the `height` input, for example `height="500px"`, or give the parent a fixed size. Without a height the grid cannot show its scrollbar correctly.

## 20: How does igx-grid handle sorting and filtering by default?

Sorting and filtering run in the browser on the full `data` array. Each column controls them with `sortable` and `filterable` inputs. Use the `sorting`, `sortingDone`, `filtering` and `filteringDone` events if you need to react to a change.

## 21: How do you show a paginator under a grid?

Place `igx-paginator` inside the grid as its last child. Set `perPage` for the page size. The grid then shows only one page of rows at a time, and the paginator handles the navigation.

```html
<igx-grid [data]="orders" primaryKey="id" height="400px">
  <igx-column field="id" header="Order"></igx-column>
  <igx-column field="total" header="Total" dataType="number"></igx-column>
  <igx-paginator [perPage]="10"></igx-paginator>
</igx-grid>
```

## 22: How do you customize how a grid cell looks?

Add an `ng-template` with the `igxCell` directive inside an `igx-column`. The template gets the row and cell context, so you can read `let-value` from the cell data. This keeps the grid's virtualization and keyboard support while you change the markup.

```html
<igx-column field="status" header="Status">
  <ng-template igxCell let-value>
    <span [class.done]="value === 'Done'">{{ value }}</span>
  </ng-template>
</igx-column>
```

## 23: How do you customize a grid column header?

Use an `ng-template` with the `igxHeader` directive inside `igx-column`. The template replaces the default header text. Sorting and filter icons are still managed by the column.

```html
<igx-column field="price">
  <ng-template igxHeader>
    <strong>Unit price</strong>
  </ng-template>
</igx-column>
```

## 24: Are igx components standalone?

Yes. Components such as `IgxGridComponent`, `IgxComboComponent` and `IgxDialogComponent` are standalone, so you add them to the `imports` array of your component. NgModules still exist, such as `IgxGridModule`, for older apps. Standalone imports are the default for new code.

## 25: How do you use the legacy NgModule imports?

Import the module class in the module that declares your components. This is the older style and you will see it in many tutorials and existing apps. New code should import the standalone component or directive instead.

```typescript
import { NgModule } from "@angular/core";
import { IgxGridModule } from "igniteui-angular/grids/grid";

@NgModule({
  imports: [IgxGridModule],
})
export class ProductsModule {}
```

## 26: What is the purpose of igx-grid-lite?

`igx-grid-lite` is a small grid for simple tables. It wraps the `igniteui-grid-lite` web component and is covered by the MIT license. Its column elements are `igx-grid-lite-column`, and it supports `data` and `autoGenerate` in the same way as the full grid.

## 27: How do you set up igx-grid-lite with manual columns?

Add `igx-grid-lite-column` children and set `field` and `header` on each one. Set `dataType="number"` for numeric columns. Use this when you want a basic grid without the license-bound features.

```html
<igx-grid-lite [data]="people">
  <igx-grid-lite-column
    field="firstName"
    header="First name"
  ></igx-grid-lite-column>
  <igx-grid-lite-column
    field="age"
    header="Age"
    dataType="number"
  ></igx-grid-lite-column>
</igx-grid-lite>
```

## 28: What are the ig CLI commands in Ignite UI?

The `igniteui-cli` package installs the `ig` and `igniteui` binaries. The `ig new` command creates a new project, and `ig add` adds a component or template to an existing project. The CLI is separate from the library, so you update it with `ng update igniteui-cli`.

```bash
ig new my-app --framework=angular --type=basic --theme=material
ig add grid grid-demo
```

## 29: What is the igx-tabs component?

`igx-tabs` is a tabbed navigation component. The typings and compiled code expose the `igx-tab-item`, `igx-tab-header` and `igx-tab-content` elements for the tab parts. It is a good choice for switching between related views without changing the route.

## 30: What is igx-toast and how do you show one?

`igx-toast` is a short message that appears on top of the page and then hides itself. It extends the library's notifications base class, and its `open(message, settings)` method shows the message. Call it after a save or an error, and use the `toggle()` method to flip the visibility.

## 31: What is igx-snackbar and how does it differ from igx-toast?

`igx-snackbar` shows a short message at the bottom of the screen, usually with an action button such as Undo. It works like a Material snackbar. Use it when the message should offer a follow-up action, and use `igx-toast` for plain status messages.

## 32: What is igx-banner used for?

`igx-banner` shows a persistent message at the top of a page or section, such as a warning about a network outage or a notice that a feature is new. It has an optional action area and a close button. The banner stays until the user dismisses it.

## 33: How do you make an accordion with igx-accordion?

Use `igx-accordion` as the container and `igx-expansion-panel` for each section. Put the title in `igx-expansion-panel-header` and the content in `igx-expansion-panel-body`. The panel opens and closes on click or keyboard input.

```html
<igx-accordion>
  <igx-expansion-panel>
    <igx-expansion-panel-header>Shipping</igx-expansion-panel-header>
    <igx-expansion-panel-body>Ships in two days.</igx-expansion-panel-body>
  </igx-expansion-panel>
</igx-accordion>
```

## 34: What does igx-card provide?

`igx-card` is a container with a header, media, content and actions area. The card has child tags such as `igx-card-header`, `igx-card-content` and `igx-card-actions`. It is useful for product tiles and dashboard widgets.

## 35: What is igx-chip and how is it used?

`igx-chip` is a small element that shows a value, such as a tag or a filter. It can be removable, which emits an event when the user closes it. Chips are often used together with `igx-chips-area` to show a set of selected filters.

## 36: What is igx-carousel?

`igx-carousel` shows one slide at a time, with previous and next buttons and indicators. Each slide is an `igx-slide` element. Use it for image galleries or onboarding steps.

## 37: What is igx-stepper?

`igx-stepper` shows a multi-step process, such as a checkout or a form wizard. Each step is an `igx-step` with its own content. The stepper can be linear, so users must finish one step before the next.

## 38: What does igx-paginator do outside a grid?

`igx-paginator` also works on its own, next to a list or a custom table. You set `totalRecords` and `perPage`, then listen to the `pagingDone` event. The paginator reports the new page, and your code loads the matching data.

## 39: What is igx-switch?

`igx-switch` is an on and off control that works like a checkbox with a sliding track. Bind it with `[(ngModel)]` or a reactive form control. Use it for settings that take effect at once.

## 40: What is igx-radio-group used for?

`igx-radio-group` groups `igx-radio` buttons so that only one can be selected. Bind the group with `ngModel` or `formControl`, and the selected value goes to the group. It is the Ignite UI equivalent of a set of native radio inputs.

## 41: What is igx-slider and how do you bind its value?

`igx-slider` lets users pick a number within a range. Its range is set with the `min` and `max` inputs. Bind the chosen number with `[(ngModel)]`.

```html
<igx-slider [min]="0" [max]="100" [(ngModel)]="volume"></igx-slider>
```

## 42: What is igx-avatar?

`igx-avatar` shows a user image, initials or an icon in a circle or square. It is a small display component, often used in navbars, lists and comment threads. Set its `initials`, `src` or `icon` input to choose what to show.

## 43: What is igx-badge?

`igx-badge` shows a small number or dot on another element, such as an unread count on an icon. It is a display-only component. Place it next to the icon, or on top of it with the right CSS.

## 44: What is igx-progress-bar and what is the circular version?

`igx-linear-bar` is the linear progress bar and `igx-circular-bar` is the round version. Both take a `value` between 0 and 100. Use them to show upload or loading progress.

## 45: What is the igx-navbar component?

`igx-navbar` is a top bar with a title, actions and an optional navigation drawer toggle. The title goes in `igx-navbar-title` and buttons go in `igx-navbar-action`. It is the usual header for mobile-style layouts.

## 46: What is igx-navigation-drawer?

`igx-navigation-drawer` is a side panel for navigation links. It can be pinned, collapsed to a mini view, or shown as an overlay. The `igxNavToggle` and `igxNavClose` directives open and close it from a button.

## 47: What is igxDrag and igxDrop used for?

`igxDrag` makes an element draggable and `igxDrop` marks a valid drop target. They work together to implement drag and drop in custom layouts. Both directives are in the MIT-licensed list in the package LICENSE file.

## 48: What is the igx-bottom-nav component?

`igx-bottom-nav` is a navigation bar fixed to the bottom of the screen, which is common on mobile layouts. Each entry is an `igx-bottom-nav-item`. It is useful when the app has three to five main sections.

## 49: What is the igxMask directive?

`igxMask` gives an input a fixed input pattern, such as a phone number or a date. It sets the mask with a string, for example `igxMask="000-000-0000"`. The input only accepts characters that fit the mask.

## 50: Which Ignite UI component handles a date and time input?

`igxDateTimeEditor` is a directive that you add to a plain `igxInput`. It handles date and time values with a format string, and it works with `ngModel` or reactive forms. Use it when you need a typed date field instead of the popup calendar.

```html
<igx-input-group>
  <input
    igxInput
    igxDateTimeEditor
    [igxDateTimeEditor]="'dd/MM/yyyy'"
    name="due"
    [(ngModel)]="dueDate"
  />
</igx-input-group>
```

# Moderate Questions (51-100)

## 51: How do you use igx-input-group with reactive forms?

Bind the native input to a control with `formControlName` or `[formControl]`, the same way you would with a plain input. The `igxInput` directive gives it the Ignite UI look, and the group shows the label and hint text. Use `igx-hint` and read the control's `errors` in the template to show validation messages.

```typescript
import { Component } from "@angular/core";
import {
  FormControl,
  FormGroup,
  ReactiveFormsModule,
  Validators,
} from "@angular/forms";
import {
  IgxInputGroupComponent,
  IgxInputDirective,
  IgxLabelDirective,
  IgxHintDirective,
} from "igniteui-angular/input-group";
// Check the exact export list for your version. The three directives are defined in input-group.

@Component({
  selector: "app-signup",
  imports: [
    ReactiveFormsModule,
    IgxInputGroupComponent,
    IgxInputDirective,
    IgxLabelDirective,
    IgxHintDirective,
  ],
  template: `
    <form [formGroup]="form">
      <igx-input-group>
        <label igxLabel for="email">Email</label>
        <input igxInput id="email" type="email" formControlName="email" />
        @if (form.controls.email.invalid && form.controls.email.touched) {
          <igx-hint>Enter a valid email</igx-hint>
        }
      </igx-input-group>
    </form>
  `,
})
export class SignupComponent {
  form = new FormGroup({
    email: new FormControl("", {
      nonNullable: true,
      validators: [Validators.required, Validators.email],
    }),
  });
}
```

## 52: What validators can you set on igx-column in a grid?

The grid has column-level validator attributes that map to Angular validators. The typings list `required`, `email`, `min`, `max`, `minlength`, `maxlength` and `pattern` on `igx-column`. They run when a cell is edited, so you do not need a separate form for the grid.

```html
<igx-column field="email" [required]="true" [email]="true"></igx-column>
<igx-column field="age" dataType="number" [min]="18" [max]="99"></igx-column>
```

## 53: How do you turn on cell editing in igx-grid?

Set `editable` on each column that users may change, then give the grid a `primaryKey` so it can find each row. Editing works inline by default, and the grid emits `cellEdit` and `cellEditDone` events around each change. Use `rowEditable` if you want the whole row to open for editing with an overlay.

```html
<igx-grid [data]="tasks" primaryKey="id" [rowEditable]="true" height="400px">
  <igx-column field="id" [editable]="false"></igx-column>
  <igx-column field="title" [editable]="true"></igx-column>
</igx-grid>
```

## 54: What is the difference between rowEditable and batchEditing?

`rowEditable` opens a row for editing and shows Done and Cancel actions for that row. `batchEditing` keeps every change in a pending state across many rows until you commit them, which suits bulk updates. Both features record their changes through the grid's transactions service.

## 55: How do you use grid transactions to commit or undo changes?

Read `grid.transactions` through a template reference or `viewChild`. Call `getAggregatedChanges(true)` to get the merged list of added, updated and deleted rows. Call `commit(data)` to apply the changes to your data, and `undo()` or `redo()` to step through the history, using `canUndo` and `canRedo` to enable the buttons.

```typescript
import { Component, viewChild } from "@angular/core";
import { IgxGridComponent } from "igniteui-angular/grids/grid";

@Component({
  selector: "app-tasks",
  imports: [IgxGridComponent],
  template: `<igx-grid
    #grid
    [data]="tasks"
    primaryKey="id"
    [batchEditing]="true"
  ></igx-grid>`,
})
export class TasksComponent {
  grid = viewChild.required<IgxGridComponent>("grid");
  tasks = [{ id: 1, title: "Write tests" }];

  save() {
    // true merges the add, update and delete entries into one change per row
    const changes = this.grid().transactions.getAggregatedChanges(true);
    console.log(changes.length, "pending changes");
    this.grid().transactions.commit(this.tasks);
  }
}
```

## 56: How do you add a new row from code in igx-grid?

Add the row to your data source, and set `primaryKey` so the grid can track it. The grid fires `rowAdd` before the change, so you can cancel it, and `rowAdded` after it. Use `rowAddText` in a template when you want to change the text of the add-row button.

## 57: How do you delete rows in igx-grid and get notified?

The grid emits `rowDelete` before a row is removed, and `rowDeleted` after. `rowDelete` is cancelable, so you can stop the delete while you ask the user to confirm. Use `rowDeleted` for follow-up work such as calling your API.

## 58: How do you get the value that the user typed before the change is saved?

Listen to the `cellEdit` event, which fires while the cell value is being changed. Use `cellEditDone` when the edit is committed and you need the final value. The event args carry the row and the cell, so read the value from the row data there.

## 59: What does the primaryKey input do in igx-grid?

`primaryKey` names the property that uniquely identifies each row. The grid uses it to keep selection, editing, transactions and row expansion stable when the data array changes. Without it, the grid falls back to the array index, which breaks as soon as rows are added or removed.

## 60: How do you enable multiple row selection in igx-grid?

Set `rowSelection` to `GridSelectionMode.multiple`, imported from `igniteui-angular/grids/core`. The other modes are `single` and `none`. The grid keeps the selected keys in `rowSelection`, and the `selectedRowsChange` event reports changes.

```typescript
import { Component } from "@angular/core";
import { GridSelectionMode } from "igniteui-angular/grids/core";
import { IgxGridComponent } from "igniteui-angular/grids/grid";

@Component({
  selector: "app-select-rows",
  imports: [IgxGridComponent],
  template: `<igx-grid
    [data]="rows"
    primaryKey="id"
    [rowSelection]="mode"
    height="300px"
  ></igx-grid>`,
})
export class SelectRowsComponent {
  mode = GridSelectionMode.multiple;
  rows = [
    { id: 1, name: "Ana" },
    { id: 2, name: "Ben" },
  ];
}
```

## 61: How does igx-grid decide where sorting and filtering run?

By default both run on the client over the full `data` array. To move work to the server, handle the `sorting`, `filtering` or `paging` events and request the data your way. Set `pagingMode` to `GridPagingMode.Remote` for paging. This is the right choice once the dataset grows beyond what the browser can sort or filter quickly.

## 62: What filter modes does igx-grid offer?

The `FilterMode` enum includes `excelStyleFilter` in the compiled code, which adds an Excel-like filter panel to each column header. The default mode is the quick filter, which shows a filter row above the data. Set `filterMode` on the grid to switch between them.

## 63: How do you set up remote paging with igx-grid?

Import `GridPagingMode` from `igniteui-angular/grids/core` and set `[pagingMode]` to `GridPagingMode.Remote`. Load each page from your API in the `pagingDone` handler of the paginator, and pass the total row count to `totalRecords`. The grid then shows whatever page of data you pass in.

```typescript
import { Component, inject, signal } from "@angular/core";
import { GridPagingMode } from "igniteui-angular/grids/core";
import { IgxGridComponent } from "igniteui-angular/grids/grid";
import {
  IgxPaginatorComponent,
  IPageEventArgs,
} from "igniteui-angular/paginator";
import { ProductService } from "./product.service";

@Component({
  selector: "app-remote-products",
  imports: [IgxGridComponent, IgxPaginatorComponent],
  template: `
    <igx-grid
      [data]="rows()"
      primaryKey="id"
      [pagingMode]="mode"
      height="400px"
    >
      <igx-paginator
        [perPage]="perPage"
        [totalRecords]="total()"
        (pagingDone)="load($event.current)"
      ></igx-paginator>
    </igx-grid>
  `,
})
export class RemoteProductsComponent {
  private api = inject(ProductService);
  mode = GridPagingMode.Remote;
  perPage = 20;
  rows = signal<unknown[]>([]);
  total = signal(0);

  constructor() {
    this.load(0);
  }

  load(page: number) {
    this.api.page(page, this.perPage).subscribe((res) => {
      this.rows.set(res.items);
      this.total.set(res.total);
    });
  }
}
```

## 64: How does remote virtualization differ from remote paging?

Paging loads one page at a time, and the paginator decides which page to request. Virtualization renders only the rows in view and keeps the scroll height for the full data set. For remote virtualization, listen to the `dataPreLoad` event, which the grid emits when it needs a new chunk of rows, and load that range from your server.

## 65: How do you use the dataPreLoad event in igx-grid?

Bind `(dataPreLoad)` on the grid. The payload is an `IForOfState` object that describes the range of rows the grid is asking for. Fetch those rows from your API, then update the data source so the grid renders them.

```html
<igx-grid
  [data]="rows"
  primaryKey="id"
  height="500px"
  (dataPreLoad)="loadChunk($event)"
>
  <igx-column field="name"></igx-column>
</igx-grid>
```

## 66: What is the igxGridState directive for?

The `igxGridState` directive saves and restores the grid's view, such as sorting, filtering, paging, column order and column widths. It emits a `stateParsed` event with the state object, so you can store it in local storage or a database. Put it on the grid and pass the saved state back when the page loads.

## 67: How do you set up a hierarchical grid with a row island?

Use `igx-hierarchical-grid` for the parent rows and add an `igx-row-island` element for each child level. Give each island a `key` that names the child array property, and set `primaryKey` on the island too. This is the standard way to show orders with their line items.

```html
<igx-hierarchical-grid [data]="orders" primaryKey="id" height="500px">
  <igx-column field="id" header="Order"></igx-column>
  <igx-row-island key="items">
    <igx-column field="sku" header="SKU"></igx-column>
    <igx-column field="qty" header="Quantity" dataType="number"></igx-column>
  </igx-row-island>
</igx-hierarchical-grid>
```

## 68: How do you show nested data in an igx-tree-grid?

Use `igx-tree-grid` and set `primaryKey` for each node. Set `childDataKey` to the name of the property that holds each node's child rows. Set `hasChildrenKey` when the flag that says a node has children has a different name in your data. The grid draws the tree with indentation and expand icons.

```html
<igx-tree-grid
  [data]="folders"
  primaryKey="id"
  childDataKey="children"
  height="400px"
>
  <igx-column field="name" header="Name"></igx-column>
  <igx-column field="size" header="Size" dataType="number"></igx-column>
</igx-tree-grid>
```

## 69: How do you configure an igx-pivot-grid?

Set `pivotConfiguration` with `rows`, `columns` and `values` arrays. Each value uses `member`, an `aggregate` from `IgxPivotNumericAggregate` such as `sum`, `min`, `max` or `average`, and an optional `displayName`. The grid computes the summary table from the flat data.

```typescript
import { Component } from "@angular/core";
import { IgxPivotNumericAggregate } from "igniteui-angular/grids/core";
import { IgxPivotGridComponent } from "igniteui-angular/grids/pivot-grid";

@Component({
  selector: "app-sales-pivot",
  imports: [IgxPivotGridComponent],
  template: `<igx-pivot-grid
    [data]="sales"
    [pivotConfiguration]="config"
    height="500px"
  ></igx-pivot-grid>`,
})
export class SalesPivotComponent {
  sales = [{ region: "EU", product: "Chairs", amount: 120 }];
  config = {
    rows: [{ memberName: "region", enabled: true }],
    columns: [{ memberName: "product", enabled: true }],
    values: [
      {
        member: "amount",
        aggregate: IgxPivotNumericAggregate.sum,
        displayName: "Total",
      },
    ],
  };
}
```

## 70: Which aggregate functions does IgxPivotNumericAggregate provide?

The class exposes static aggregates named `sum`, `min`, `max` and `average`, plus an `aggregators` list used by the pivot UI. Pass one of them as the `aggregate` of an `IPivotValue`. You can also list several in `aggregateList` so the user can switch between them in the value chip.

## 71: What does the igx-pivot-data-selector do?

`igx-pivot-data-selector` is a panel where users drag fields to rows, columns, values and filters. It works with the pivot grid so users can change the layout without code. The pivot grid emits `dimensionsChange` and `valuesChange` events when the layout changes.

## 72: How do you use the excel style filter in a grid?

Set `filterMode` to `FilterMode.excelStyleFilter`, imported from `igniteui-angular/grids/core`. Each filterable column then opens a panel with value checkboxes, search, sort and conditional filter options. The panel comes from the built-in `igx-excel-style-*` components, which you can replace with templates.

## 73: How do you export grid data to CSV, Excel or PDF?

The library provides `IgxCsvExporterService`, `IgxExcelExporterService` and `IgxPdfExporterService`. Each has its own options class, such as `IgxCsvExporterOptions`. You can also add the `igx-grid-toolbar-exporter` component to the grid toolbar so users click a button to export.

## 74: Why does igx-grid show a blank area when it has no height?

The grid virtualizes rows, so it needs a height to compute how many rows fit. If the parent has no fixed height, the grid collapses to zero and shows nothing. Give the grid a height input or a parent with a known height, and check that the parent uses `display: flex` or a fixed size if you use a flex layout.

## 75: How do you set a default page size for a paginator in igx-grid?

Set `perPage` on the `igx-paginator` element. The grid uses the value as the initial page size and shows the page size choices in the dropdown. For a remote grid, keep `perPage` in the same signal or variable as the request size so the API and the grid agree.

## 76: How do you filter a long list in igx-combo and set its height?

The combo has a built-in search box, so filtering is on by default for text-based data. Use `searchPlaceholder` to change its hint text, and set `autoFocusSearch` if the search box should take focus when the list opens. Use `itemsMaxHeight` to limit how tall the drop-down gets.

```html
<igx-combo
  [data]="cities"
  valueKey="id"
  displayKey="name"
  searchPlaceholder="Find a city"
  [itemsMaxHeight]="320"
></igx-combo>
```

## 77: How do you let users add a new item to an igx-combo?

Add an `igx-combo-add-item` element, or use the `igxComboAddItem` directive, inside the combo. When the user picks it, the combo emits an event and you add the value to your data. This keeps the combo bound to your list instead of storing a local copy.

## 78: How do you add a header or footer to an igx-combo drop-down?

Use `ng-template` with the `igxComboHeader` or `igxComboFooter` directive inside `igx-combo`. The template appears above or below the item list. Use `igxComboEmpty` to show a custom message when the search returns no items.

## 79: How do you cancel a selection in igx-combo?

The combo emits `selectionChanging` before a selection is applied, so use it when you need to check or veto the change. Use `selectionChanged` after the change is applied when you only need to react to the final selection.

## 80: How do you set a minimum and maximum date in igx-date-picker?

Set `minValue` and `maxValue` to `Date` values. Dates outside that range cannot be picked in the calendar. Use `disabledDates` for a list of specific dates or ranges that must stay blocked.

```typescript
import { Component } from "@angular/core";
import { IgxDatePickerComponent } from "igniteui-angular/date-picker";

@Component({
  selector: "app-booking",
  imports: [IgxDatePickerComponent],
  template: `<igx-date-picker
    label="Check-in"
    [minValue]="today"
    [maxValue]="maxDate"
  ></igx-date-picker>`,
})
export class BookingComponent {
  today = new Date();
  maxDate = new Date(this.today.getFullYear() + 1, 11, 31);
}
```

## 81: How do you show two months and week numbers in igx-date-picker?

Set `displayMonthsCount` to 2 to show two months in the popup. Set `showWeekNumbers` to true to add a week number column. Use `hideOutsideDays` to hide the days from the neighboring months.

## 82: How do you change how a date is displayed in igx-date-picker?

Use `displayFormat` for the text in the input, such as `dd/MM/yyyy`. Use the `formatter` input when you need full control, because it receives a `Date` and returns the string you want. The formatter is for the value shown in the input, not for the calendar.

## 83: How do you localize igx-date-picker to another language?

Set the `locale` input to a locale string such as `de` or `fr`. The date picker uses it to name months and weekdays and to choose date order. Set the `todayButtonLabel` and `cancelButtonLabel` inputs when you need text in the same language as the rest of the UI.

## 84: How does igx-calendar differ from igx-date-range-picker?

`igx-calendar` is an inline calendar that you show on the page. `igx-date-range-picker` is a form control with two inputs, one for the start and one for the end, and a shared popup calendar. Use the range picker when the user must select a start and end date in a form.

## 85: How do you create a reusable overlay with IgxOverlayService?

Inject `IgxOverlayService`, then call `attach` with a component type or an element to register it. Call `show(id, settings)` to open the overlay and `hide(id)` to close it. Call `detach(id)` when you are done so the overlay is removed from the DOM.

```typescript
import { Component, inject, ViewContainerRef } from "@angular/core";
import { IgxOverlayService } from "igniteui-angular/core";
import { MenuContentComponent } from "./menu-content.component";

@Component({
  selector: "app-menu",
  template: `<button (click)="openMenu()">Menu</button>`,
})
export class MenuComponent {
  private overlay = inject(IgxOverlayService);
  private vcr = inject(ViewContainerRef);
  private id?: string;

  openMenu() {
    this.id ??= this.overlay.attach(MenuContentComponent, this.vcr);
    this.overlay.show(
      this.id,
      IgxOverlayService.createRelativeOverlaySettings(
        this.vcr.element.nativeElement,
      ),
    );
  }
}
```

## 86: What does an OverlaySettings object control?

`OverlaySettings` sets where the overlay appears and how it behaves. The main fields are `target`, `positionStrategy`, `scrollStrategy`, `modal`, `closeOnOutsideClick` and `closeOnEscape`. Use the static helpers `createRelativeOverlaySettings` and `createAbsoluteOverlaySettings` to build common settings.

## 87: How do you close an overlay when the user clicks outside it?

Set `closeOnOutsideClick: true` in the `OverlaySettings` you pass to `show`. Set `modal: true` if you also want a backdrop that blocks the page behind it. Use `closeOnEscape: true` so the Esc key closes it too.

## 88: What events does IgxOverlayService emit?

The service exposes `opening`, `opened`, `closing`, `closed`, `contentAppending`, `contentAppended` and `animationStarting`. The `opening` event is cancelable, so you can stop the overlay from opening. Use `opened` and `closed` for focus management or analytics after the change.

## 89: How do you attach a tooltip-like toggle with the igxToggle directive?

Use the `igxToggle` directive on the content you want to show, and control it through the `IgxToggleDirective` API. It implements the same open, close and toggle methods used by the dialog and the navigation drawer. Use it when you need a custom popup that does not need a full overlay service call.

## 90: How do you set a theme color with Sass in Ignite UI?

Import the theming entry point with `@use 'igniteui-angular/theming' as *;`, then build a palette with the `palette()` function and pass it to `theme()` with a schema. The `core()` mixin must come once before the theme. Use the `$light-material-schema` or `$dark-material-schema` variables for the schema.

```scss
@use "igniteui-angular/theming" as *;

$brand: palette(
  $primary: #1976d2,
  $secondary: #ff9800,
  $surface: #fafafa,
);

@include core();
@include theme($palette: $brand, $schema: $light-material-schema);
```

## 91: How do you set the typography of an Ignite UI Sass theme?

Call the `typography()` mixin with `$font-family` and `$type-scale`. Use the library's `$material-typeface` and `$material-type-scale` variables to start from the default Material type scale, or pass your own font. Call it before `core()` so the font applies to the whole app.

## 92: What do the --ig-size, --ig-spacing and --ig-radius-factor variables do?

They are layout variables for the components. `--ig-size` takes 1 for small, 2 for medium and 3 for large. `--ig-spacing` controls internal padding, where 1 is the default, 0.5 is compact and 2 is spacious. `--ig-radius-factor` sets the border radius, where 0 is square and 1 is the maximum rounding.

```css
:root {
  --ig-size: 1;
  --ig-spacing: 0.75;
  --ig-radius-factor: 0.5;
}
```

## 93: How do you use palette CSS variables in your own styles?

Reference the generated tokens with `var(--ig-<family>-<shade>)`, such as `var(--ig-primary-500)` and its matching contrast color `var(--ig-primary-500-contrast)`. Use `hsl(from var(--ig-primary-500) h s l / 0.12)` for tints. This keeps custom styles in sync with the theme when the palette changes.

```css
.card-header {
  background: var(--ig-primary-500);
  color: var(--ig-primary-500-contrast);
}
```

## 94: What is the difference between the tokens mixin and css-vars?

`tokens($theme)` emits the component theme as CSS custom properties inside the selector where you include it. `css-vars($theme, $scope)` emits the variables for a whole theme, and you can give it a scope selector. Use `tokens` to restyle one component, and `css-vars` when you want the variables available app-wide.

## 95: How do you make a component-level theme for igx-avatar?

Create a theme with the `avatar-theme()` function, passing a schema and the colors you want. Then call `@include tokens($custom-avatar)` inside the selector that wraps the avatar. This changes only the avatars under that selector.

```scss
@use "igniteui-angular/theming" as *;

$custom-avatar: avatar-theme(
  $schema: $light-material-schema,
  $background: var(--ig-primary-500),
  $color: var(--ig-primary-500-contrast),
);

.sidebar {
  @include tokens($custom-avatar);
}
```

## 96: How do you turn on enhanced accessibility in the theme?

Pass `$enhanced-accessibility: true` to the `core()` mixin. The core mixin also takes `$print-layout`, which defaults to true. Turn on the enhanced mode when you need stronger focus and contrast styles for users with low vision or motor needs, then test it with a screen reader.

```scss
@include core($print-layout: true, $enhanced-accessibility: true);
```

## 97: How do you make an igx-grid keyboard friendly?

The grid has built-in keyboard navigation for cells and rows. The grids core package exports key sets such as `HORIZONTAL_NAV_KEYS`, `ROW_EXPAND_KEYS` and `ROW_COLLAPSE_KEYS`, which list the keys the grid handles. Listen to `gridKeydown` if you need to add a custom shortcut, and test every feature with the keyboard alone.

## 98: How do you test a component that uses igx-grid in unit tests?

Import the standalone grid in the test bed and provide the data with a simple component. Query the rendered cells through `fixture.nativeElement` and check the text. Keep the test focused on your code, and avoid checking the grid's internal DOM classes, which can change between versions.

```typescript
import { TestBed } from "@angular/core/testing";
import { ProductsComponent } from "./products.component";

it("renders the product rows", () => {
  const fixture = TestBed.createComponent(ProductsComponent);
  fixture.detectChanges();
  const cells = fixture.nativeElement.querySelectorAll("igx-grid-cell");
  expect(cells.length).toBeGreaterThan(0);
});
```

## 99: What should you check when an igx component looks unstyled in production?

First confirm that the theme CSS is in the `styles` array in `angular.json`, or that the Sass build includes `core()` and `theme()`. Then check that the `igniteui-angular` package version matches the Angular version, because mismatched peer versions cause missing styles and runtime errors. Finally, check that the build did not drop the CSS because of a wrong path.

## 100: When would you choose Ignite UI for Angular over Angular Material?

Choose Ignite UI when you need a full grid family with editing, transactions, pivoting and hierarchical data, or a wide set of form and layout controls in one package. Angular Material is simpler and fully open source, so it fits teams that only need common controls. Ignite UI has a commercial license for many components, so check the license for each feature you need before you commit.

# Advanced Questions (101-150)

## 101: How do the grid's data inputs work with Angular change detection?

The grid reads `data` as an array and watches for changes that the template passes in. When you add or replace rows, assign a new array reference so the grid notices the change, for example `this.rows = [...this.rows, row]`. Mutating the same array in place can leave the grid out of date, so prefer new references when the source is a signal or an input.

## 102: Why might igx-grid not update after a push to the array?

The most common cause is a mutated array with the same reference, which the grid does not see as new. Another cause is a `primaryKey` that is missing or duplicated, so the grid cannot match old and new rows. Check both, and log the array reference and the key values in a test to confirm what the grid receives.

## 103: How does virtualization keep the grid fast with large data?

The grid renders only the rows and columns in the visible viewport, plus a small buffer. It reuses DOM nodes as the user scrolls instead of creating one node per data row. This keeps the DOM small, so the grid can handle large row counts. The scroll height still reflects the full data set.

## 104: When should you use remote virtualization instead of loading all rows?

Use it when the full dataset is too big to send to the browser, or when the server already sorts and filters the data. The grid asks for the rows in view through `dataPreLoad`, so the browser only holds the chunks it needs. The trade-off is that sorting, filtering and selection across pages must also run on the server, which adds API work.

## 105: What is the cost of putting an igx-combo over a 100,000 item list?

The combo filters its items on the client, so a large array increases memory use and the time to filter the list. Keep the data in memory in mind, and measure the filter time in a real browser before you decide the list is fine. For very large lists, use a server search with a debounced input and pass only the matching items to `[data]`.

## 106: How do you keep the bundle small when you only use a few components?

Import from the subpath entry points, such as `igniteui-angular/combo` or `igniteui-angular/grids/grid`, instead of the root barrel. Import only the standalone components you use. Check the production build with a bundle analyzer, because the grid entry points are large compared with a simple form control.

## 107: What is the role of igniteui-webcomponents and igniteui-grid-lite?

They are peer dependencies that power some of the newer components. `igx-grid-lite` wraps the `igniteui-grid-lite` web component, and the package pins it with `~0.12.0`. Install the peer dependencies, because a missing one stops the wrapper from rendering.

## 108: What does a dual license mean for an Angular team shipping a commercial product?

The package has an MIT part and a commercial part. The components listed in the MIT section of the LICENSE file are free under MIT. Everything else, including the grids, pivot grid, tree grid and hierarchical grid, falls under the Infragistics Commercial License. A commercial product that uses the commercial parts needs a paid license.

## 109: How does the licensed package differ from the open source package?

The licensed package is published under the `@infragistics/igniteui-angular` scope, and its Sass and CSS paths use that name, such as `node_modules/@infragistics/igniteui-angular/styles/igniteui-angular.css`. The Sass API is the same. Use the scoped path when you have a license, and keep the open source path for MIT-only projects.

## 110: How do you update Ignite UI for Angular to a new major version?

Run `ng update` to see which packages have new versions. Then run `ng update igniteui-angular` and `ng update igniteui-cli` to apply the migrations the package ships. The migrations live in the package under `migrations/`, with folders such as `update-22_0_0`, `update-22_2_0` and `update-22_3_0_palette-generator`. The `ng update` run applies the migrations that match your version range.

```bash
ng update
ng update igniteui-angular
ng update igniteui-cli
```

## 111: What does an import migration in the package's migrations folder do?

The name shows the version the migration belongs to and, after the underscore, the topic. Read its `index.js` to see exactly what it changes before you run it, since the migration rewrites your files. Run upgrades on a clean git branch, then build and test.

## 112: How do you handle a breaking change in igx-grid column configuration after an upgrade?

Read the migration folder for the target version and the release notes, then search the codebase for the old property names. Update the `igx-column` attributes and the grid events that changed. Add a test for the grid's sorting and editing paths, since these are the areas most often affected.

## 113: How do you avoid an accidental downgrade when you add the CLI?

Keep `igniteui-angular` and `igniteui-cli` on matching major versions. Pin the versions in `package.json` and commit the lockfile so every developer gets the same tree. Check the peer dependencies of the new version before running `ng update`, because a mismatch with the Angular version breaks the build.

## 114: How would you migrate from the older NgModule imports to standalone imports?

Replace each module import with the standalone component or directive in the `imports` array of the component that uses it. Remove the module from the `imports` array of its NgModule once no component needs it. Do this one feature area at a time, and run the test suite after each step.

## 115: How do you localize grid text such as the paging and filter labels?

The grid's built-in text is set through the `resourceStrings` input on the grid and on row islands. Pass an object that overrides the keys you need, such as the labels for the paginator and the filter menu. Use the `localeChange` event to react when the active locale changes, for example to reload labels.

## 116: How do you set the locale for the whole app?

Provide `LOCALE_ID` in the application config so the library and the rest of Angular use the same default locale. The library reads this token in several places. Set the `locale` input on a single date picker when one control needs a different language from the rest of the page.

```typescript
import { ApplicationConfig, LOCALE_ID } from "@angular/core";

export const appConfig: ApplicationConfig = {
  providers: [{ provide: LOCALE_ID, useValue: "de-DE" }],
};
```

## 117: How do you protect an app from XSS when you use a custom grid cell or formatter?

Angular escapes interpolated text by default, so keep the cell content in `{{ }}` interpolation. Avoid `innerHTML` bindings and `DomSanitizer.bypassSecurityTrust*` calls in cell templates, because they allow raw markup from the data. If a formatter returns HTML, sanitize it first, since the grid does not sanitize what your formatter returns.

## 118: How does igx-grid support screen readers?

The grid supports keyboard navigation between cells and rows, and it sets semantic markup for them. Turn on `$enhanced-accessibility` in the Sass `core()` mixin for stronger focus and contrast. Test with a screen reader, because your custom templates are not covered by the built-in markup.

## 119: What accessibility checks should you run on Ignite UI forms?

Each `igx-input-group` needs a label that the `igxLabel` directive connects to the input. Errors and hints should be text that a screen reader can read, not just a color change. Run an automated audit, then test the keyboard path through every form, including the combo and the date picker popups.

## 120: How do you debug a combo that does not show its items?

Check that `data` is an array and not `undefined` when the component first renders. Check that `valueKey` and `displayKey` match the property names in your objects. Log the `data` input in the `ngOnInit` hook, and check the console for errors from the drop-down overlay.

## 121: How do you debug a date picker that shows the wrong date?

Check whether the value is a `Date` object and not a string. Check the time zone, because a date created from a string in UTC can show as the previous day in a local zone. Set `displayFormat` explicitly to rule out a locale formatting mismatch.

## 122: How do you handle time zones in igx-date-picker values?

The picker works in local time by default, so store dates in UTC on the server and convert them when you bind the control. Create the value from parts, such as `new Date(year, month, day)`, to avoid a shift from parsing a date-only string. Test with a non-UTC time zone before you ship.

## 123: How would you design a grid for editing many rows and saving them in one request?

Set `batchEditing` on the grid and give it a `primaryKey`. Use `transactions.getAggregatedChanges(true)` to build one payload with the added, updated and deleted rows, then call `commit` once the server accepts it. Show a count of pending changes, and provide undo through `transactions.undo()` so users can recover from mistakes.

## 124: What are the trade-offs between a grid with transactions and a form-based edit screen?

Transactions give you a grid that edits in place, with undo, redo and a change log, and that suits spreadsheet-like work. A form screen gives you full control over validation, layout and the save flow, and it is easier to test. Use the grid for many small edits and a form for one record with complex rules.

## 125: How do you export a pivot grid with its aggregated values?

The pivot grid exports the data that the current pivot layout shows, using the exporter services and their options. Confirm the export matches the on-screen aggregation by comparing a small sample. For a large pivot, export the flat source data and rebuild the summary on the server if the layout is too complex for the exporter.

## 126: How do you group rows by a column in igx-grid?

Set `groupable` on the grid and on the columns that should group, then let the user drag a column header into the group-by area. The grid adds a group row for each value and shows the expand and collapse icons. You can also set the grouping in code with `groupingExpressionsChange` and the grid's grouping API.

## 127: How do you show totals under a grid with a summary row?

Use the `igx-grid-summary-row` component for the summary and set a summary template on the columns that need totals. The summary row sits below the data, so the totals stay in view while the user scrolls. Keep summary calculations on the client only when the data is local, because remote summaries need a server endpoint.

## 128: How do you pin columns to the left or right of igx-grid?

Use the column pinning feature: pin a column with the column's `pin` method, or with the pinning action from the `igx-grid-toolbar-pinning` component. Pinned columns stay in place while the rest of the grid scrolls horizontally. Keep the number of pinned columns small on narrow screens, so the scrollable area stays usable.

## 129: How do you merge identical cells in a grid?

Use `GridCellMergeMode` from the grids core package. The `always` mode merges adjacent cells that have the same value in a column. Use this for grouped reports where the repeated value would otherwise clutter the table.

## 130: What does the advanced filtering dialog give users?

`igx-advanced-filtering-dialog` lets users build complex filter expressions with AND and OR groups, similar to a query builder. The library also ships `igx-query-builder` for filter expressions outside a grid. Use the advanced dialog when the grid users need multi-condition filters that the quick filter cannot express.

## 131: How do you save and restore the grid state between page visits?

Use the `igxGridState` directive on the grid and listen to `stateParsed` to get the state object. Store it in local storage or your user settings API, then pass it back the next time the grid loads. The state covers the view settings, such as sorting, filtering and column layout, so the user sees the same grid.

## 132: How do you let users reorder columns by dragging?

Column moving is built into the grid's header drag support, so users can drag column headers to a new position. Confirm the enable setting for your version in the grids docs before you rely on it. Listen to `columnMovingStart`, `columnMoving` and `columnMovingEnd` if you need to save the new order or block a move.

## 133: How do you add a chat component to an app?

Use `igx-chat` for the message list and the input area. Bind the messages to the chat, and handle the events it emits to add new messages to your own data. The chat has its own context directives for message, attachment and input templates, which you use to customize each part.

## 134: How do you choose between igx-grid-lite and igx-grid for a new project?

Use `igx-grid-lite` when you need a simple read-only or light-editing table under the MIT license. Use `igx-grid` when you need transactions, grouping, pinning, paging, remote data or the tree and pivot variants. Plan the license cost early, because switching later means rewriting column templates and event handlers.

## 135: How do you move a project from pre-built CSS to a Sass theme?

Remove the pre-built CSS file from the `styles` array in `angular.json`. Create a `styles.scss` file that imports the theming entry point, builds a palette, and includes `core()` and `theme()`. Compare the colors before and after with a visual test, because the default Material palette may differ from the look you had.

## 136: What is the palette generator migration in version 22.3?

The `update-22_3_0_palette-generator` folder in the package is a migration that ships with the 22.3 line. Run it through `ng update` when you move to that version, then read its `index.js` to confirm which theme files it changes. Review the palette changes in your visual tests afterward.

## 137: How do you set up dark mode with the pre-built themes?

Use the dark CSS file, such as `igniteui-angular-dark.css`, or the Bootstrap or Fluent dark variants, and switch between light and dark CSS with a class or a second stylesheet. In Sass, build a dark palette with a dark surface and pass a dark schema such as `$dark-material-schema` to `theme()`. Keep the two palettes in one place so they stay in step.

## 138: How do you tune the look of one grid without changing the whole app?

Add a class to the grid and scope your CSS or the component tokens under that class. Use `tokens()` with a grid or component theme inside the selector, or override the `--ig-*` variables only inside the grid's wrapper element. This avoids global side effects on the other components.

## 139: How do you handle a grid that needs to show different data for each user role?

Filter the data on the server, and keep the grid's `data` input to what that role may see. Do not rely on hiding columns in the UI for security, because the data is already in the browser. Use the column visibility API only to change the layout for an allowed user.

## 140: How do you run a long export without freezing the browser?

Export in the browser with the exporter services for small grids, and show a loading state while the export runs. For large datasets, export on the server and return a file, because building a large workbook in the browser uses a lot of memory. The grid emits `exportStarted` and `exportEnded` events so you can show and hide the progress indicator.

## 141: How do you migrate a grid from another vendor to igx-grid?

Map the other grid's columns to `igx-column` settings, such as field, width, sorting and filtering. Move each custom cell renderer to an `igxCell` template, and move each event to the matching igx-grid event. Migrate one screen at a time, and keep the old grid behind a feature flag until the new one passes your tests.

## 142: How do you test an igx-grid feature that depends on user scrolling?

Use a fixed grid height and a known row count in the test, then scroll the grid programmatically before you check the rendered rows. Run the test in a real browser with Playwright or Cypress, because jsdom does not lay out the virtualized rows. Keep these tests few, and cover the rest with unit tests of your own logic.

## 143: How would you debug a grid that flickers when the data updates?

Check whether you replace the whole array on every change, which forces the grid to rebuild its rows. Use `trackBy`-style identity through `primaryKey`, so the grid can reuse the rows it already has. Profile the update in the browser performance panel before changing the grid settings.

## 144: How do you handle the Ignite UI CLI when you start a new project?

Use `ig new` with `--framework=angular`, `--type` and `--theme` to create the project with the Ignite UI setup and a theme. Use `ig add` to create a component or template inside the project, such as a grid demo. Keep the CLI version in step with the library version to avoid template drift.

```bash
ig new analytics --framework=angular --type=<proj-type> --theme=<theme>
ig add grid sales-grid
```

## 145: What is the best way to structure a large app that uses many Ignite UI components?

Group the feature code by domain, and import each component in the feature that uses it. Put shared theme settings in one Sass file and share the grid templates through a small library folder. This keeps each feature's bundle small and makes an upgrade touch fewer files.

## 146: How do you decide between a paginator and virtualization for a grid?

Use a paginator when users think in pages, such as orders per page, or when the API returns fixed pages. Use virtualization when users scroll through one long list and expect all the rows to be one continuous view. Remote virtualization needs a chunked API, while remote paging needs page numbers, so pick the mode that matches your backend.

## 147: What happens if the Angular version and the igniteui-angular version do not match?

The peer dependency ranges show the Angular major that each version supports. A mismatch usually causes an install warning, then build errors, missing styles or runtime failures in the components. Align the major versions, then run `ng update` so the migrations match the new version.

## 148: How do you check whether a component is open source or commercial?

Look at the MIT list in the LICENSE file that ships in the package. Components and directives named there, such as `igx-combo`, `igx-date-picker`, `igx-dialog` and `igxDrag`, are MIT. Everything else falls under the Infragistics Commercial License, including the grids, so check the list before you rely on a feature in a product.

## 149: What questions should you ask before you pick Ignite UI for a project?

Ask which grid features you need, such as editing, pivoting, remote data or export, and whether the license cost fits your product. Ask how the team will upgrade the library, and which Angular versions you must support. Check the maintenance pace in the release history, and confirm that the migrations for your target version exist in the package.

## 150: How would you explain Ignite UI for Angular's strengths and risks to a team lead?

The strengths are a large set of Angular components, a full grid family with editing and transactions, and a Sass and CSS-variable theme system. The risks are the commercial license for many parts, the size of the grid code, and the need to follow the migrations on each major release. Recommend a short spike with the real data before you commit, and measure the bundle size and the license terms with the team.
