# Kendo UI for Angular (Telerik) Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. It targets Kendo UI for Angular 27.0.0, which lists Angular 21 to 22 as its peer dependency range. Kendo UI for Angular is a commercial component suite, so the answers also cover the license key, the theme packages and the Telerik and Progress naming.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Kendo UI for Angular?](#1-what-is-kendo-ui-for-angular)
- [2: Is there a separate "Telerik UI for Angular" product?](#2-is-there-a-separate-telerik-ui-for-angular-product)
- [3: Which packages do you install to use the Data Grid?](#3-which-packages-do-you-install-to-use-the-data-grid)
- [4: Which Angular versions does Kendo UI for Angular 27 support?](#4-which-angular-versions-does-kendo-ui-for-angular-27-support)
- [5: Why should all @progress/kendo-angular-* packages share the same version?](#5-why-should-all-progresskendo-angular--packages-share-the-same-version)
- [6: What does @progress/kendo-data-query do?](#6-what-does-progresskendo-data-query-do)
- [7: What is @progress/kendo-licensing for?](#7-what-is-progresskendo-licensing-for)
- [8: How do you add the default theme to an Angular project?](#8-how-do-you-add-the-default-theme-to-an-angular-project)
- [9: What is the difference between the precompiled CSS and the SCSS theme?](#9-what-is-the-difference-between-the-precompiled-css-and-the-scss-theme)
- [10: How do you import the Grid into a standalone component?](#10-how-do-you-import-the-grid-into-a-standalone-component)
- [11: Which element and attribute do you use for a basic grid?](#11-which-element-and-attribute-do-you-use-for-a-basic-grid)
- [12: What does the field input on a column do?](#12-what-does-the-field-input-on-a-column-do)
- [13: What does the kendoGridBinding directive do?](#13-what-does-the-kendogridbinding-directive-do)
- [14: How do you set the width of a column?](#14-how-do-you-set-the-width-of-a-column)
- [15: How do you make a column sortable?](#15-how-do-you-make-a-column-sortable)
- [16: How do you turn on paging?](#16-how-do-you-turn-on-paging)
- [17: How do you turn on filtering?](#17-how-do-you-turn-on-filtering)
- [18: Which data types can a column filter use?](#18-which-data-types-can-a-column-filter-use)
- [19: How do you turn on the column menu?](#19-how-do-you-turn-on-the-column-menu)
- [20: What does the height input do?](#20-what-does-the-height-input-do)
- [21: How do you enable row selection?](#21-how-do-you-enable-row-selection)
- [22: What does the selectionChange output emit?](#22-what-does-the-selectionchange-output-emit)
- [23: How do you show a dropdown in a grid cell for editing?](#23-how-do-you-show-a-dropdown-in-a-grid-cell-for-editing)
- [24: How do you add the Kendo DropDownList to a form?](#24-how-do-you-add-the-kendo-dropdownlist-to-a-form)
- [25: How do you add a text box and a numeric text box?](#25-how-do-you-add-a-text-box-and-a-numeric-text-box)
- [26: How do you use the DatePicker and which module do you import?](#26-how-do-you-use-the-datepicker-and-which-module-do-you-import)
- [27: What does a Kendo button look like in the markup?](#27-what-does-a-kendo-button-look-like-in-the-markup)
- [28: How do you show a modal dialog with Kendo UI?](#28-how-do-you-show-a-modal-dialog-with-kendo-ui)
- [29: What do title, width and actions do on the dialog?](#29-what-do-title-width-and-actions-do-on-the-dialog)
- [30: How do you show a toast message with the notification package?](#30-how-do-you-show-a-toast-message-with-the-notification-package)
- [31: What is kendo-label for?](#31-what-is-kendo-label-for)
- [32: What is the difference between kendo-textbox and kendo-numerictextbox?](#32-what-is-the-difference-between-kendo-textbox-and-kendo-numerictextbox)
- [33: How do you show a basic chart with Kendo Charts?](#33-how-do-you-show-a-basic-chart-with-kendo-charts)
- [34: What is the seriesColors input for?](#34-what-is-the-seriescolors-input-for)
- [35: How do you make a chart respond to zoom and pan?](#35-how-do-you-make-a-chart-respond-to-zoom-and-pan)
- [36: How do you add a scheduler to a page?](#36-how-do-you-add-a-scheduler-to-a-page)
- [37: What does the scheduler's editable input control?](#37-what-does-the-schedulers-editable-input-control)
- [38: Which view types does the scheduler offer?](#38-which-view-types-does-the-scheduler-offer)
- [39: How do you use the rich text editor?](#39-how-do-you-use-the-rich-text-editor)
- [40: What are the schema and plugins inputs on the editor?](#40-what-are-the-schema-and-plugins-inputs-on-the-editor)
- [41: What does the pasteCleanupSettings input do in the editor?](#41-what-does-the-pastecleanupsettings-input-do-in-the-editor)
- [42: How do you use the ComboBox?](#42-how-do-you-use-the-combobox)
- [43: What is the difference between a DropDownList and a ComboBox?](#43-what-is-the-difference-between-a-dropdownlist-and-a-combobox)
- [44: How do you let users choose several items from a list?](#44-how-do-you-let-users-choose-several-items-from-a-list)
- [45: What does ngModel do with a Kendo control?](#45-what-does-ngmodel-do-with-a-kendo-control)
- [46: How do you use Kendo controls with reactive forms?](#46-how-do-you-use-kendo-controls-with-reactive-forms)
- [47: What is the Kendo FormFieldModule for?](#47-what-is-the-kendo-formfieldmodule-for)
- [48: How do you use a switch and a checkbox?](#48-how-do-you-use-a-switch-and-a-checkbox)
- [49: What does the slider component do?](#49-what-does-the-slider-component-do)
- [50: How do you use the Kendo split button and drop-down button?](#50-how-do-you-use-the-kendo-split-button-and-drop-down-button)

### Moderate Questions (51-100)

- [51: How do you set up server-side paging with the grid?](#51-how-do-you-set-up-server-side-paging-with-the-grid)
- [52: What is the DataStateChangeEvent and what fields does it carry?](#52-what-is-the-datastatechangeevent-and-what-fields-does-it-carry)
- [53: Why does the server need to return a total value?](#53-why-does-the-server-need-to-return-a-total-value)
- [54: How do you group rows in the grid?](#54-how-do-you-group-rows-in-the-grid)
- [55: How do you show aggregate values for a group?](#55-how-do-you-show-aggregate-values-for-a-group)
- [56: How do you show extra details under a row?](#56-how-do-you-show-extra-details-under-a-row)
- [57: How do you render a custom cell with a template?](#57-how-do-you-render-a-custom-cell-with-a-template)
- [58: How do you add edit and delete buttons to each row?](#58-how-do-you-add-edit-and-delete-buttons-to-each-row)
- [59: What is in-cell editing and how do you turn it on?](#59-what-is-in-cell-editing-and-how-do-you-turn-it-on)
- [60: How does template-driven editing differ from reactive editing?](#60-how-does-template-driven-editing-differ-from-reactive-editing)
- [61: How does external editing work?](#61-how-does-external-editing-work)
- [62: How do you handle the save and remove events?](#62-how-do-you-handle-the-save-and-remove-events)
- [63: How do you add a toolbar with Add and Excel export buttons?](#63-how-do-you-add-a-toolbar-with-add-and-excel-export-buttons)
- [64: How do you export the grid to Excel?](#64-how-do-you-export-the-grid-to-excel)
- [65: How do you export the grid to PDF?](#65-how-do-you-export-the-grid-to-pdf)
- [66: How do you export to CSV?](#66-how-do-you-export-to-csv)
- [67: How do you allow the user to reorder rows?](#67-how-do-you-allow-the-user-to-reorder-rows)
- [68: How do you allow column reordering and resizing?](#68-how-do-you-allow-column-reordering-and-resizing)
- [69: How do you let users hide columns?](#69-how-do-you-let-users-hide-columns)
- [70: How do you lock or pin a column to the left?](#70-how-do-you-lock-or-pin-a-column-to-the-left)
- [71: What does scrollable="virtual" do?](#71-what-does-scrollablevirtual-do)
- [72: How do you pin rows to the top or bottom of the grid?](#72-how-do-you-pin-rows-to-the-top-or-bottom-of-the-grid)
- [73: How do you style a row based on its data?](#73-how-do-you-style-a-row-based-on-its-data)
- [74: How do you add a custom header or footer template?](#74-how-do-you-add-a-custom-header-or-footer-template)
- [75: How do you test a component that uses the grid?](#75-how-do-you-test-a-component-that-uses-the-grid)
- [76: Which package provides the Kendo theme, and what does it contain?](#76-which-package-provides-the-kendo-theme-and-what-does-it-contain)
- [77: Which precompiled themes come with the default package?](#77-which-precompiled-themes-come-with-the-default-package)
- [78: How do you turn on a dark theme?](#78-how-do-you-turn-on-a-dark-theme)
- [79: How do you change the primary color with SCSS?](#79-how-do-you-change-the-primary-color-with-scss)
- [80: How do you include only the styles for the components you use?](#80-how-do-you-include-only-the-styles-for-the-components-you-use)
- [81: What is the Kendo Meridian theme?](#81-what-is-the-kendo-meridian-theme)
- [82: Is the default theme deprecated?](#82-is-the-default-theme-deprecated)
- [83: How do you migrate from the default theme to Meridian?](#83-how-do-you-migrate-from-the-default-theme-to-meridian)
- [84: What is ThemeBuilder?](#84-what-is-themebuilder)
- [85: What does the Progress Design System Kit provide?](#85-what-does-the-progress-design-system-kit-provide)
- [86: Why do Kendo class names start with k-?](#86-why-do-kendo-class-names-start-with-k-)
- [87: How do you make the grid more compact?](#87-how-do-you-make-the-grid-more-compact)
- [88: What is the dir getter on the grid for?](#88-what-is-the-dir-getter-on-the-grid-for)
- [89: What do you do when the grid shows a license watermark?](#89-what-do-you-do-when-the-grid-shows-a-license-watermark)
- [90: Where does the licensing CLI look for a license key file?](#90-where-does-the-licensing-cli-look-for-a-license-key-file)
- [91: How do you pass the license key in a CI build?](#91-how-do-you-pass-the-license-key-in-a-ci-build)
- [92: What does kendo-ui-license get-key do?](#92-what-does-kendo-ui-license-get-key-do)
- [93: What do the exit codes of the license CLI mean?](#93-what-do-the-exit-codes-of-the-license-cli-mean)
- [94: Does a trial license need a key?](#94-does-a-trial-license-need-a-key)
- [95: How do you change the text of grid messages, such as the pager labels?](#95-how-do-you-change-the-text-of-grid-messages-such-as-the-pager-labels)
- [96: What is the difference between LocalizationService and IntlService?](#96-what-is-the-difference-between-localizationservice-and-intlservice)
- [97: How do you format numbers and dates with Kendo Intl?](#97-how-do-you-format-numbers-and-dates-with-kendo-intl)
- [98: How do you set a right-to-left layout?](#98-how-do-you-set-a-right-to-left-layout)
- [99: How do you define an event model in the scheduler?](#99-how-do-you-define-an-event-model-in-the-scheduler)
- [100: How do you show resources, such as rooms, in the scheduler?](#100-how-do-you-show-resources-such-as-rooms-in-the-scheduler)

### Advanced Questions (101-150)

- [101: How does the grid respond to a change in its data input?](#101-how-does-the-grid-respond-to-a-change-in-its-data-input)
- [102: Why should you update the grid with immutable data?](#102-why-should-you-update-the-grid-with-immutable-data)
- [103: How does virtual scrolling decide which rows to render?](#103-how-does-virtual-scrolling-decide-which-rows-to-render)
- [104: What is the virtualColumns input for?](#104-what-is-the-virtualcolumns-input-for)
- [105: What does the trackBy input do in the grid?](#105-what-does-the-trackby-input-do-in-the-grid)
- [106: How do you keep cell templates cheap?](#106-how-do-you-keep-cell-templates-cheap)
- [107: How do you compare client paging with server paging?](#107-how-do-you-compare-client-paging-with-server-paging)
- [108: When is virtual scrolling better than paging?](#108-when-is-virtual-scrolling-better-than-paging)
- [109: How do you make the scheduler faster with many events?](#109-how-do-you-make-the-scheduler-faster-with-many-events)
- [110: What does kendoEventsOutsideAngular do?](#110-what-does-kendoeventsoutsideangular-do)
- [111: How do Kendo components work in a zoneless Angular app?](#111-how-do-kendo-components-work-in-a-zoneless-angular-app)
- [112: How do you run Kendo components with server-side rendering?](#112-how-do-you-run-kendo-components-with-server-side-rendering)
- [113: What hydration issues can a Kendo grid cause?](#113-what-hydration-issues-can-a-kendo-grid-cause)
- [114: What is the security risk of the editor's HTML output?](#114-what-is-the-security-risk-of-the-editors-html-output)
- [115: Why should you avoid [innerHTML] in grid cell templates?](#115-why-should-you-avoid-innerhtml-in-grid-cell-templates)
- [116: Is the license key a secret?](#116-is-the-license-key-a-secret)
- [117: How accessible is the Kendo grid?](#117-how-accessible-is-the-kendo-grid)
- [118: How do you set up keyboard navigation in the grid?](#118-how-do-you-set-up-keyboard-navigation-in-the-grid)
- [119: How do you localize aria labels and screen reader text?](#119-how-do-you-localize-aria-labels-and-screen-reader-text)
- [120: What changes when you upgrade the Kendo packages to a new major version?](#120-what-changes-when-you-upgrade-the-kendo-packages-to-a-new-major-version)
- [121: How do you move from NgModule-based grids to standalone components?](#121-how-do-you-move-from-ngmodule-based-grids-to-standalone-components)
- [122: What do you change when you move from kendo-ui-license.txt to telerik-license.txt?](#122-what-do-you-change-when-you-move-from-kendo-ui-licensetxt-to-telerik-licensetxt)
- [123: How do you structure grid state in an Angular app?](#123-how-do-you-structure-grid-state-in-an-angular-app)
- [124: How do you keep grid sort and page state in the URL?](#124-how-do-you-keep-grid-sort-and-page-state-in-the-url)
- [125: A grid over 500,000 rows must support filtering and sorting. Which design do you choose?](#125-a-grid-over-500000-rows-must-support-filtering-and-sorting-which-design-do-you-choose)
- [126: How do you handle an optimistic update in an inline-edit grid that fails on the server?](#126-how-do-you-handle-an-optimistic-update-in-an-inline-edit-grid-that-fails-on-the-server)
- [127: How do you export only the filtered and sorted rows to Excel?](#127-how-do-you-export-only-the-filtered-and-sorted-rows-to-excel)
- [128: How do you keep a selection across pages when paging on the server?](#128-how-do-you-keep-a-selection-across-pages-when-paging-on-the-server)
- [129: How does the scheduler handle time zones?](#129-how-does-the-scheduler-handle-time-zones)
- [130: How do you link a chart and a grid so that they show the same filter?](#130-how-do-you-link-a-chart-and-a-grid-so-that-they-show-the-same-filter)
- [131: How do you localize a grid into German?](#131-how-do-you-localize-a-grid-into-german)
- [132: Why might a grid render with no height in a hidden tab?](#132-why-might-a-grid-render-with-no-height-in-a-hidden-tab)
- [133: Why does a grid show no rows even though the data is loaded?](#133-why-does-a-grid-show-no-rows-even-though-the-data-is-loaded)
- [134: Why do Kendo styles look wrong after you add Tailwind or Bootstrap?](#134-why-do-kendo-styles-look-wrong-after-you-add-tailwind-or-bootstrap)
- [135: How do you debug a license warning that appears only in production?](#135-how-do-you-debug-a-license-warning-that-appears-only-in-production)
- [136: Why does a grid's pageSize change not update the rows?](#136-why-does-a-grids-pagesize-change-not-update-the-rows)
- [137: When do you choose a Kendo TreeList instead of a grid with groups?](#137-when-do-you-choose-a-kendo-treelist-instead-of-a-grid-with-groups)
- [138: How does Kendo compare with other Angular grids such as AG Grid or PrimeNG Table?](#138-how-does-kendo-compare-with-other-angular-grids-such-as-ag-grid-or-primeng-table)
- [139: How does a Kendo grid compare with building a table on the Angular CDK?](#139-how-does-a-kendo-grid-compare-with-building-a-table-on-the-angular-cdk)
- [140: What are the trade-offs of the commercial license?](#140-what-are-the-trade-offs-of-the-commercial-license)
- [141: Is there a problem with the Angular 21 to 22 upgrade and Kendo 27?](#141-is-there-a-problem-with-the-angular-21-to-22-upgrade-and-kendo-27)
- [142: How do you move from the default theme to Meridian without breaking styles?](#142-how-do-you-move-from-the-default-theme-to-meridian-without-breaking-styles)
- [143: How do you unit test a save handler that uses a Kendo form?](#143-how-do-you-unit-test-a-save-handler-that-uses-a-kendo-form)
- [144: How do you handle a new event in the scheduler?](#144-how-do-you-handle-a-new-event-in-the-scheduler)
- [145: How do you reduce chart redraws when data updates often?](#145-how-do-you-reduce-chart-redraws-when-data-updates-often)
- [146: How do you add a custom tool to the editor?](#146-how-do-you-add-a-custom-tool-to-the-editor)
- [147: How do you validate a value in an in-cell editor against the server?](#147-how-do-you-validate-a-value-in-an-in-cell-editor-against-the-server)
- [148: Why is cell-level validation not enough for a whole row?](#148-why-is-cell-level-validation-not-enough-for-a-whole-row)
- [149: What should go into the team's Kendo setup notes?](#149-what-should-go-into-the-teams-kendo-setup-notes)
- [150: How would you explain the Kendo UI for Angular choice to a product owner?](#150-how-would-you-explain-the-kendo-ui-for-angular-choice-to-a-product-owner)

---

# Easy Questions (1-50)

## 1: What is Kendo UI for Angular?

It is a commercial UI component library for Angular, published by Progress. Each component ships as its own npm package under the `@progress/kendo-angular-*` scope, such as `@progress/kendo-angular-grid` for the Data Grid or `@progress/kendo-angular-charts` for charts. The packages share one version number, so the Grid, Charts and Inputs packages all use 27.0.0 in this release.

## 2: Is there a separate "Telerik UI for Angular" product?

No separate npm product with that name is published for Angular. The Angular components are the Kendo UI for Angular packages, and Telerik is the brand of the wider Progress developer tools family that the same company sells. Kendo UI for Angular is the name you install, import and license. When an interviewer uses "Telerik UI for Angular", they usually mean the same components, so explain that the packages, docs and license key are all for Kendo UI for Angular.

## 3: Which packages do you install to use the Data Grid?

At minimum you install the Grid package, the data query helpers and the licensing CLI. A typical setup looks like this:

```bash
npm install @progress/kendo-angular-grid@27.0.0 @progress/kendo-data-query @progress/kendo-licensing @progress/kendo-theme-default
```

The Grid package pulls in its own Kendo dependencies, such as buttons, dropdowns, inputs and layout, at the same version. `@progress/kendo-data-query` is a separate package because you also use it on the server and in services. The theme package provides the CSS.

## 4: Which Angular versions does Kendo UI for Angular 27 support?

The Grid 27.0.0 package lists `@angular/core`, `@angular/common`, `@angular/forms` and `@angular/platform-browser` as peer dependencies with the range `21 - 22`. Installing on an older Angular version produces peer dependency errors. Check the peer range of each package before you upgrade Angular, because a Kendo major release can drop an Angular version.

## 5: Why should all @progress/kendo-angular-* packages share the same version?

The packages are built and tested together. The Grid 27.0.0 package declares its sibling packages, such as `@progress/kendo-angular-dropdowns` and `@progress/kendo-angular-inputs`, with an exact `27.0.0` peer version. Mixing versions, for example Grid 27 with Inputs 26, breaks the peer contract and can cause runtime errors. Keep them on one version and upgrade them together.

## 6: What does @progress/kendo-data-query do?

It is a set of pure functions that sort, filter, group and page a plain array. The `process()` function takes an array and a `State` object and returns `{ data, total }`. The Grid uses the same logic internally when you bind it to an array. You also use it on a server or in a unit test to get the same result the grid would show.

```ts
import { process, State } from "@progress/kendo-data-query";

const state: State = {
  skip: 0,
  take: 10,
  sort: [{ field: "name", dir: "asc" }],
  filter: {
    logic: "and",
    filters: [{ field: "status", operator: "eq", value: "active" }],
  },
};

const result = process(users, state); // { data: [...], total: number }
```

## 7: What is @progress/kendo-licensing for?

It is the command line tool that finds, validates and imports your license key file. The package exposes a `kendo-ui-license` binary with commands such as `activate`, `get-key` and `info`. You run `npx kendo-ui-license activate` after install to check the key. The grid itself does not call this package at run time.

## 8: How do you add the default theme to an Angular project?

Install the theme package and add its compiled CSS to the `styles` array in `angular.json`. The `dist/all.css` file contains every component style, so it is the simplest option.

```json
{
  "projects": {
    "app": {
      "architect": {
        "build": {
          "options": {
            "styles": [
              "node_modules/@progress/kendo-theme-default/dist/all.css",
              "src/styles.scss"
            ]
          }
        }
      }
    }
  }
}
```

## 9: What is the difference between the precompiled CSS and the SCSS theme?

The precompiled `dist/all.css` file is the quickest path. You cannot change its variables, so it always has the default colors and sizes. The SCSS entry point, `scss/all.scss`, lets you set variables with `@use ... with (...)` before the styles are compiled. Use the SCSS entry point when you need a custom brand color or font size.

## 10: How do you import the Grid into a standalone component?

Import `GridModule` into the component's `imports` array. Angular standalone components do not need an NgModule, but the Grid package exposes its components through `GridModule`, so one import covers the grid, its columns and its toolbar tools.

```ts
import { Component } from "@angular/core";
import { GridModule } from "@progress/kendo-angular-grid";

@Component({
  selector: "app-products",
  imports: [GridModule],
  templateUrl: "./products.html",
})
export class ProductsComponent {}
```

## 11: Which element and attribute do you use for a basic grid?

The root element is `<kendo-grid>`. Bind the data source with the `kendoGridBinding` directive, which Kendo reads as the `data` input. Each column is a `<kendo-grid-column>` element with a `field` input that names the property to show.

```html
<kendo-grid [kendoGridBinding]="products" [height]="400">
  <kendo-grid-column field="name" title="Product"></kendo-grid-column>
  <kendo-grid-column
    field="price"
    title="Price"
    format="{0:c}"
  ></kendo-grid-column>
</kendo-grid>
```

## 12: What does the field input on a column do?

It names the property path to read from each data item, such as `name` or `address.city`. The grid reads the value for display, sorting and filtering through that path. The `title` input sets the header text. If you leave `title` out, the header is empty, so set it on every visible column.

## 13: What does the kendoGridBinding directive do?

It connects the grid to a data source and handles the paging, sorting, filtering and grouping state. You can bind it to a plain array, to a `GridDataResult` object of the shape `{ data, total }`, or to a remote source. When it gets an array, it processes the data locally. When you pass a `GridDataResult`, the grid shows only what you gave it and you handle the state changes yourself.

## 14: How do you set the width of a column?

Use the `width` input on `<kendo-grid-column>`. A number sets pixels, so `width="180"` gives 180 pixels. Give one or two columns a fixed width and leave the rest to flex so that the grid uses the full container. The `resizable` input on the grid lets users drag the column edges at run time.

## 15: How do you make a column sortable?

Set `sortable` on the grid or on each column. The grid can sort when the value is `true`. For column-level control, the `sortable` input also accepts a `ColumnSortSettings` object, which can set the allowed directions. Sorting state is kept in the `sort` input, which takes an array of `SortDescriptor` objects.

```html
<kendo-grid [kendoGridBinding]="products" [sortable]="true" [sort]="sortState">
  <kendo-grid-column field="name" title="Name"></kendo-grid-column>
</kendo-grid>
```

```ts
import { SortDescriptor } from '@progress/kendo-data-query';

sortState: SortDescriptor[] = [{ field: 'name', dir: 'asc' }];
```

## 16: How do you turn on paging?

Set the `pageable` input to `true` for the default pager, or pass a `PagerSettings` object to tune it. The `pageSize` input sets the number of rows per page. The `buttonCount`, `pageSizes` and `info` options control the pager layout.

```html
<kendo-grid
  [kendoGridBinding]="products"
  [pageable]="{ buttonCount: 5, pageSizes: [10, 25, 50], info: true }"
  [pageSize]="10"
>
</kendo-grid>
```

## 17: How do you turn on filtering?

Set `filterable` on the grid to `true` or to one of the filter modes. Each column then gets a filter row with a filter control. The `filterable` input on a column controls only that column. The `filter` input holds the current `CompositeFilterDescriptor`, which you can read and set in code.

## 18: Which data types can a column filter use?

The column `filter` input takes a `FieldDataType` value, which is `'text'`, `'numeric'`, `'date'` or `'boolean'`. The grid chooses the matching filter operators from this type. Set it when the grid cannot infer the type from the first data item, for example when a date is stored as a string.

## 19: How do you turn on the column menu?

Set `[columnMenu]="true"` on the grid. Each header then has a menu that can sort, filter, lock, hide and autosize the column. You can pass a `ColumnMenuSettings` object instead to turn off items you do not need, for example `sort` or `filter`.

## 20: What does the height input do?

It sets the total height of the grid, including the header and the pager. A number sets pixels, for example `[height]="400"`. Without a height, the grid grows to fit all rows, which disables the internal scrolling. Set a height whenever you want a scrollable body with a fixed header.

## 21: How do you enable row selection?

Set `selectable` on the grid. The simple form is `[selectable]="true"`, which selects a row on click. For more control, pass a `SelectableSettings` object with `mode` set to `'single'` or `'multiple'`, and `checkboxOnly` for a checkbox-only selection.

```html
<kendo-grid
  [kendoGridBinding]="products"
  [selectable]="{ enabled: true, mode: 'multiple', checkboxOnly: true }"
  (selectionChange)="onSelectionChange($event)"
>
</kendo-grid>
```

## 22: What does the selectionChange output emit?

It emits a `SelectionEvent` each time the selection changes. The event lists the selected and deselected items, so you can update your own state. Use `grid.selection` if you need the full list at any time, because it returns the current `GridSelectionItem` array.

## 23: How do you show a dropdown in a grid cell for editing?

You do this with the `editor` input on the column and an edit template. Set `editor` to `'text'`, `'numeric'`, `'date'` or `'boolean'` for the built-in editors. For a custom editor, put a `<ng-template kendoGridEditTemplate>` inside the column and use a dropdown control in it. The edit template receives the form group or the data item as context.

## 24: How do you add the Kendo DropDownList to a form?

Import `DropDownListModule` from `@progress/kendo-angular-dropdowns` and bind the control with `ngModel` or a reactive form control. The `<kendo-dropdownlist>` element takes the `data` input for the list items and `textField` and `valueField` for the labels.

```ts
import { Component } from "@angular/core";
import { FormsModule } from "@angular/forms";
import { DropDownListModule } from "@progress/kendo-angular-dropdowns";

@Component({
  selector: "app-status-picker",
  imports: [FormsModule, DropDownListModule],
  template: `
    <kendo-dropdownlist
      [data]="statuses"
      textField="label"
      valueField="id"
      [(ngModel)]="selectedId"
    />
  `,
})
export class StatusPickerComponent {
  statuses = [
    { id: 1, label: "Active" },
    { id: 2, label: "Archived" },
  ];
  selectedId: number | null = null;
}
```

## 25: How do you add a text box and a numeric text box?

Import `TextBoxModule` and `NumericTextBoxModule` from `@progress/kendo-angular-inputs`. Use `<kendo-textbox>` for text and `<kendo-numerictextbox>` for numbers. Both work with `ngModel` and reactive forms. The package also includes `TextAreaModule`, `MaskedTextBoxModule` and `SwitchModule`.

## 26: How do you use the DatePicker and which module do you import?

Import `DatePickerModule` from `@progress/kendo-angular-dateinputs`. The `<kendo-datepicker>` element takes a `Date` value and works with `ngModel` or a reactive form control. The package also contains `TimePickerModule`, `DateTimePickerModule`, `CalendarModule` and `DateRangeModule` for related inputs.

```ts
import { Component } from "@angular/core";
import { FormsModule } from "@angular/forms";
import { DatePickerModule } from "@progress/kendo-angular-dateinputs";

@Component({
  selector: "app-due-date",
  imports: [FormsModule, DatePickerModule],
  template: `<kendo-datepicker [(ngModel)]="dueDate" />`,
})
export class DueDateComponent {
  dueDate: Date | null = new Date();
}
```

## 27: What does a Kendo button look like in the markup?

The `kendoButton` attribute goes on a native `<button>`, and the button component from `@progress/kendo-angular-buttons` styles it. The main inputs are `themeColor`, `fillMode` and `size`. Import `ButtonModule` from the buttons package to use the attribute.

```html
<button
  kendoButton
  themeColor="primary"
  fillMode="solid"
  size="medium"
  (click)="save()"
>
  Save
</button>
```

## 28: How do you show a modal dialog with Kendo UI?

Use `<kendo-dialog>` from `@progress/kendo-angular-dialog` and control its visibility with an `@if` block. The dialog emits a `close` event when the user clicks the close button or presses Escape. Set `closable` to `false` if you want the user to choose an action.

```html
@if (open) {
<kendo-dialog title="Delete product" width="420" (close)="open = false">
  <p>This action cannot be undone.</p>
  <kendo-dialog-actions>
    <button kendoButton (click)="open = false">Cancel</button>
    <button kendoButton themeColor="error" (click)="remove()">Delete</button>
  </kendo-dialog-actions>
</kendo-dialog>
}
```

## 29: What do title, width and actions do on the dialog?

`title` sets the text in the title bar. `width` and `height` set the size in pixels, and `minWidth`, `maxWidth` and the matching height inputs set the limits. The `actions` input takes an array of button definitions, and the `action` output reports which one the user chose. You can also put a `<kendo-dialog-actions>` element in the content instead.

## 30: How do you show a toast message with the notification package?

Import `NotificationModule` and inject `NotificationService` from `@progress/kendo-angular-notification`. Call `show()` with a `NotificationSettings` object, and the service renders the message in the container. The `hideAfter` setting controls the time in milliseconds and `position` sets the corner. The container is `<kendo-notification-container>`, and the `NotificationModule` must be imported where the service renders.

```ts
import { Component, inject } from "@angular/core";
import { NotificationService } from "@progress/kendo-angular-notification";

@Component({
  selector: "app-saver",
  template: `<button kendoButton (click)="saved()">Save</button>`,
})
export class SaverComponent {
  private notification = inject(NotificationService);

  saved(): void {
    this.notification.show({
      content: "Product saved",
      hideAfter: 3000,
      position: { horizontal: "right", vertical: "top" },
    });
  }
}
```

## 31: What is kendo-label for?

`<kendo-label>` renders a label that links to an input for accessibility. Import `LabelModule` from `@progress/kendo-angular-label`. The `FloatingLabelModule` gives a label that floats above the value when the input has focus or content. Use a label for every input so the control has an accessible name for screen readers.

## 32: What is the difference between kendo-textbox and kendo-numerictextbox?

`kendo-textbox` edits free text and takes a plain string value. `kendo-numerictextbox` edits numbers, handles locale formatting, and has `min`, `max`, `step` and `format` inputs. Both come from `@progress/kendo-angular-inputs`. Use the numeric control for money or quantities, because the text control gives back a string.

## 33: How do you show a basic chart with Kendo Charts?

Import `ChartModule` from `@progress/kendo-angular-charts` and bind a `series` array to `<kendo-chart>`. Each series object has a `type`, a `data` array and a `name`. The `categoryAxis` and `valueAxis` inputs set the axis labels and ranges, and `title` sets the chart title.

```ts
import { Component } from "@angular/core";
import { ChartModule } from "@progress/kendo-angular-charts";

@Component({
  selector: "app-sales-chart",
  imports: [ChartModule],
  template: `<kendo-chart
    [title]="{ text: 'Sales by month' }"
    [series]="series"
    [legend]="{ position: 'bottom' }"
  />`,
})
export class SalesChartComponent {
  series = [{ name: "2026", type: "column", data: [120, 98, 143, 170] }];
}
```

## 34: What is the seriesColors input for?

It sets the palette the chart uses for each series when you do not set a color on the series. Pass an array of CSS colors, and the chart uses them in order. Set a `color` on an individual series when you need a fixed color for it, because that wins over the palette.

## 35: How do you make a chart respond to zoom and pan?

Set the `zoomable` and `pannable` inputs on `<kendo-chart>`. `zoomable` lets users zoom in on a region of the chart, and `pannable` lets them drag the plot area. Enable them when users need to inspect dense data, and make sure the user can get back to the full view.

## 36: How do you add a scheduler to a page?

Import `SchedulerModule` from `@progress/kendo-angular-scheduler` and add a `<kendo-scheduler>` element. Bind an array of events to the `events` input and a date to `selectedDate`. The scheduler needs at least one view, such as `<kendo-scheduler-day-view>`, `<kendo-scheduler-week-view>` or `<kendo-scheduler-month-view>`, inside it.

```html
<kendo-scheduler
  [events]="events"
  [selectedDate]="today"
  [editable]="true"
  (dateChange)="onDateChange($event)"
>
  <kendo-scheduler-day-view></kendo-scheduler-day-view>
  <kendo-scheduler-week-view></kendo-scheduler-week-view>
  <kendo-scheduler-month-view></kendo-scheduler-month-view>
</kendo-scheduler>
```

## 37: What does the scheduler's editable input control?

It turns on event creation and editing in the scheduler UI. When it is on, users can add, edit and delete events through the edit dialog, and the scheduler emits events such as `add` and `create` for you to handle. Leave it off, or set it to `false`, for a read-only calendar.

## 38: Which view types does the scheduler offer?

The package includes day, week, multi-day, multi-week, month, agenda and timeline views. Each one is its own element, such as `<kendo-scheduler-agenda-view>` or `<kendo-scheduler-timeline-view>`. The `selectedViewIndex` input picks the active view by its position in the list. Put only the views you need, because each view adds rendering work.

## 39: How do you use the rich text editor?

Import `EditorModule` from `@progress/kendo-angular-editor`. The `<kendo-editor>` element takes HTML as a string. Use `[(value)]` for two-way binding, because the editor emits a `valueChange` event with the HTML string after each change.

```ts
import { Component } from "@angular/core";
import { FormsModule } from "@angular/forms";
import { EditorModule } from "@progress/kendo-angular-editor";

@Component({
  selector: "app-note-editor",
  imports: [FormsModule, EditorModule],
  template: `<kendo-editor
    [(value)]="html"
    [resizable]="true"
    placeholder="Write a note"
  />`,
})
export class NoteEditorComponent {
  html = "<p>Hello</p>";
}
```

## 40: What are the schema and plugins inputs on the editor?

`schema` controls which HTML tags and attributes the editor keeps when it parses and emits content. `plugins` is the list of toolbar tools and their options. Both change what users can do, so decide them before you store the HTML. For untrusted input, sanitize the output on the server as well, because the editor does not replace a server-side sanitizer.

## 41: What does the pasteCleanupSettings input do in the editor?

It controls what happens to content pasted from Word, web pages or other editors. The settings decide whether the editor removes styles, fonts and unknown tags during the paste. Turn it on when content from different sources makes the stored HTML messy. Test with a real Word paste, because the cleanup rules are the part that most often needs tuning.

## 42: How do you use the ComboBox?

Import `ComboBoxModule` from `@progress/kendo-angular-dropdowns`. A ComboBox lets users type to filter a list and also accepts a free value when you allow it. Bind a `data` array, then set `textField` and `valueField` for the labels and values. Use the combo box when the list is long and the user needs to search it.

## 43: What is the difference between a DropDownList and a ComboBox?

A DropDownList only lets users pick an item from the list, and it has no text input. A ComboBox has a text input, so users can type to filter and can enter a value that is not in the list. Use the DropDownList for short, fixed choices, and the ComboBox for long or open-ended lists.

## 44: How do you let users choose several items from a list?

Use `<kendo-multiselect>` from `MultiSelectModule` in `@progress/kendo-angular-dropdowns`. Bind the selected values with `ngModel` or a form control, and the value is an array of the selected value fields. The package also has `AutoCompleteModule` for a text input with suggestions, and `DropDownTreesModule` for hierarchical data.

## 45: What does ngModel do with a Kendo control?

It connects the Kendo control to Angular forms, so the control value flows in both directions and the form control gets the touched and dirty state. Kendo controls implement `ControlValueAccessor`, so the `FormsModule` directives work the same as with a native input.

## 46: How do you use Kendo controls with reactive forms?

Create a `FormGroup` with `FormControl` instances and bind each control with `formControlName` or `[formControl]`. Import `ReactiveFormsModule` from `@angular/forms` in the component. Kendo's controls work with Angular's own form API, so validators stay in Angular.

```ts
import { Component } from "@angular/core";
import {
  FormControl,
  FormGroup,
  ReactiveFormsModule,
  Validators,
} from "@angular/forms";
import { TextBoxModule } from "@progress/kendo-angular-inputs";

@Component({
  selector: "app-customer-form",
  imports: [ReactiveFormsModule, TextBoxModule],
  template: `
    <form [formGroup]="form">
      <kendo-textbox formControlName="name" placeholder="Name" />
    </form>
  `,
})
export class CustomerFormComponent {
  form = new FormGroup({
    name: new FormControl("", {
      nonNullable: true,
      validators: [Validators.required],
    }),
  });
}
```

## 47: What is the Kendo FormFieldModule for?

It is the module in `@progress/kendo-angular-inputs` for form field layout, the wrapper that places a label, a control and its hint or error text together. Import it when you want Kendo's form field layout. Pair it with `kendo-label` for the label text, and check the rendered output in your app, because the markup for a form field differs from a plain control.

## 48: How do you use a switch and a checkbox?

Import `SwitchModule` and `CheckBoxModule` from `@progress/kendo-angular-inputs`. Both bind with `ngModel` or form controls. The switch shows on and off states and suits settings, while the checkbox suits a selection that is part of a form submission.

## 49: What does the slider component do?

`<kendo-slider>` selects a number in a range by dragging a handle. Import `SliderModule` from `@progress/kendo-angular-inputs`. For a range with two handles, the package also includes `RangeSliderModule`. Bind the value with `ngModel` or a form control, the same way as the other Kendo inputs.

## 50: How do you use the Kendo split button and drop-down button?

Import `SplitButtonModule` and `DropDownButtonModule` from `@progress/kendo-angular-buttons`. A split button has a main action and a menu arrow, and a drop-down button only opens a menu. Both render a menu of items that you define in the template or in a data array. Use them in toolbars where one action is the default and others are secondary.

# Moderate Questions (51-100)

## 51: How do you set up server-side paging with the grid?

Bind the grid to a `GridDataResult` object instead of a full array, and handle the `dataStateChange` event. The grid emits the new `skip`, `take`, `sort`, `filter` and `group` values when the user pages or sorts. You send those values to the server, then assign the page and the total back to the grid. The server must do the paging, or the grid will hold the whole data set in memory.

```ts
import { Component, inject, signal } from "@angular/core";
import {
  GridModule,
  GridDataResult,
  DataStateChangeEvent,
} from "@progress/kendo-angular-grid";
import { State, toDataSourceRequestString } from "@progress/kendo-data-query";
import { HttpClient } from "@angular/common/http";

@Component({
  selector: "app-orders",
  imports: [GridModule],
  templateUrl: "./orders.html",
})
export class OrdersComponent {
  private http = inject(HttpClient);
  readonly view = signal<GridDataResult>({ data: [], total: 0 });
  state: State = { skip: 0, take: 20 };

  load(): void {
    const query = toDataSourceRequestString(this.state);
    this.http
      .get<GridDataResult>(`/api/orders?${query}`)
      .subscribe((result) => this.view.set(result));
  }

  onStateChange(event: DataStateChangeEvent): void {
    this.state = event;
    this.load();
  }
}
```

## 52: What is the DataStateChangeEvent and what fields does it carry?

It is the object the grid emits in `dataStateChange` whenever paging, sorting, filtering or grouping changes. It has `skip`, `take`, `sort`, `filter` and `group` fields, which match the `State` type of `@progress/kendo-data-query`. You can pass it straight to a request builder or to `process()`. Store it in your component so the next request keeps the other settings.

## 53: Why does the server need to return a total value?

The pager needs the total number of records to compute the page count and the "of N" label. A `GridDataResult` has a `data` array and a `total` number, and `total` describes the whole data set, not the current page. If you return only the page length, the pager shows the wrong number of pages and the last page can look empty.

## 54: How do you group rows in the grid?

Set the `group` input to an array of `GroupDescriptor` objects, and enable grouping with `groupable`. Users can also drag a column into the group panel when `groupable` is on. The `groupChange` output tells you when the groups change, so you can keep the state in sync.

```html
<kendo-grid
  [kendoGridBinding]="orders"
  [group]="groups"
  [groupable]="true"
  (groupChange)="groups = $event"
>
  <kendo-grid-column field="region" title="Region"></kendo-grid-column>
  <kendo-grid-column field="total" title="Total"></kendo-grid-column>
</kendo-grid>
```

```ts
import { GroupDescriptor } from '@progress/kendo-data-query';

groups: GroupDescriptor[] = [{ field: 'region' }];
```

## 55: How do you show aggregate values for a group?

Use `aggregateBy` from `@progress/kendo-data-query` with an array of `AggregateDescriptor` objects, one for each field and function. The result is an object with the totals, which the group footer template displays. Put the aggregates in a `kendoGridGroupFooterTemplate` so each group shows its own sum or count.

```ts
import { aggregateBy, AggregateDescriptor } from "@progress/kendo-data-query";

const aggregates: AggregateDescriptor[] = [
  { field: "total", aggregate: "sum" },
  { field: "total", aggregate: "average" },
];

const totals = aggregateBy(orders, aggregates);
```

## 56: How do you show extra details under a row?

Put a `<ng-template kendoGridDetailTemplate>` inside `<kendo-grid>` and read the row through the template's `let-dataItem` context. Set `detailRowHeight` if the detail row has a fixed height. Use the `isDetailExpanded` input or the `detailExpand` and `detailCollapse` outputs when you need to control which rows are open.

```html
<kendo-grid [kendoGridBinding]="orders" [detailRowHeight]="120">
  <kendo-grid-column field="id" title="Order"></kendo-grid-column>
  <ng-template kendoGridDetailTemplate let-dataItem>
    <p>Shipped to {{ dataItem.address }}</p>
  </ng-template>
</kendo-grid>
```

## 57: How do you render a custom cell with a template?

Add `<ng-template kendoGridCellTemplate let-dataItem>` inside the column element. Angular passes the row's data item as the context, so you can render badges, links or buttons. Keep the template small, because the grid renders it for every visible row.

```html
<kendo-grid-column field="status" title="Status">
  <ng-template kendoGridCellTemplate let-dataItem>
    <span class="badge">{{ dataItem.status }}</span>
  </ng-template>
</kendo-grid-column>
```

## 58: How do you add edit and delete buttons to each row?

Add a `<kendo-grid-command-column>` and place the command directives inside it. The `kendoGridEditCommand`, `kendoGridRemoveCommand`, `kendoGridSaveCommand` and `kendoGridCancelCommand` directives add the buttons that work with the editing mode. Set `width` on the command column so the buttons do not wrap.

```html
<kendo-grid-command-column title="Actions" [width]="180">
  <ng-template kendoGridCellTemplate>
    <button kendoGridEditCommand>Edit</button>
    <button kendoGridRemoveCommand>Remove</button>
    <button kendoGridSaveCommand>Save</button>
    <button kendoGridCancelCommand>Cancel</button>
  </ng-template>
</kendo-grid-command-column>
```

## 59: What is in-cell editing and how do you turn it on?

In-cell editing opens an editor only in the cell the user clicks, and the other cells stay as text. Add the `kendoGridInCellEditing` directive to the grid and pass a function that creates a `FormGroup` for each row. The directive emits `save`, `cancel` and `remove` events that you use to update your data.

```html
<kendo-grid
  [kendoGridBinding]="products"
  [kendoGridInCellEditing]="createFormGroup"
  (save)="onSave($event)"
>
  <kendo-grid-column field="name" title="Name"></kendo-grid-column>
  <kendo-grid-column
    field="price"
    title="Price"
    editor="numeric"
  ></kendo-grid-column>
</kendo-grid>
```

```ts
import { FormGroup, FormControl, Validators } from "@angular/forms";
createFormGroup = (item: any) =>
  new FormGroup({
    name: new FormControl(item.name, Validators.required),
    price: new FormControl(item.price, Validators.min(0)),
  });
```

## 60: How does template-driven editing differ from reactive editing?

Template-driven editing uses the `kendoGridTemplateEditing` directive, and the grid binds the cell editors with Angular template `ngModel`. Reactive editing uses `kendoGridReactiveEditing` with a `createFormGroup` function, so validation lives in the form group. Choose reactive editing for validation rules and unit tests, and template-driven editing for simple forms with few rules.

## 61: How does external editing work?

The `kendoGridExternalEditing` directive lets you edit a row in your own form instead of in the grid. You pass `createFormGroup`, and optional `formSettings` and `dialogSettings` inputs, and the grid opens your form in a dialog. The grid still emits `edit`, `save` and `cancel`, so the data flow stays the same as the other modes.

## 62: How do you handle the save and remove events?

Each event carries the `dataItem` and an `isNew` flag, and the `save` event also has the `formGroup` when you use a form-based mode. Use `isNew` to choose between an insert call and an update call on your server. Apply the change to your data and then reassign the array, so the grid refreshes.

```ts
onSave(event: SaveEvent): void {
  const { dataItem, isNew, formGroup } = event;
  if (formGroup?.invalid) return;
  const value = formGroup?.value ?? dataItem;
  if (isNew) {
    this.api.create(value).subscribe(() => this.reload());
  } else {
    this.api.update(dataItem.id, value).subscribe(() => this.reload());
  }
}
```

## 63: How do you add a toolbar with Add and Excel export buttons?

Put a `<ng-template kendoGridToolbarTemplate>` inside the grid and add the tool directives inside it. The `kendoGridAddTool` and `kendoGridExcelTool` directives render the built-in buttons, and `kendoGridPDFTool` and `kendoGridCSVTool` render the other export buttons. Each tool uses the grid's own command, so it works with the current editing mode.

## 64: How do you export the grid to Excel?

Add the `kendoGridExcelTool` to the toolbar, or call the grid's Excel export from code. The grid emits `excelExport` with an `ExcelExportEvent`, and the export package builds the file. You control the columns and the rows through the export options, so you can export the filtered and sorted view or all the data.

## 65: How do you export the grid to PDF?

Use the `kendoGridPDFTool` in the toolbar or handle the `pdfExport` output. The PDF export needs the `@progress/kendo-angular-pdf-export` package, which the grid lists as a dependency at the same version. The export uses the page layout and fonts you set in the PDF options, so test wide grids to check that the columns fit the page.

## 66: How do you export to CSV?

Add `kendoGridCSVTool` to the toolbar or handle the `csvExport` output. The CSV export runs in the browser, so it does not need a server call. Use it for large data sets with simple columns, because it skips the styling and layout work that Excel and PDF export do.

## 67: How do you allow the user to reorder rows?

Set `[rowReorderable]="true"` on the grid and add a `<ng-template kendoGridRowDragHandleTemplate>` that shows the drag handle. The `rowReorder` output emits when the user drops a row. Apply the move to your array in the handler, because the grid does not change your data for you.

## 68: How do you allow column reordering and resizing?

Set `reorderable` and `resizable` on the grid. `reorderable` lets users drag a header to a new place, and `resizable` lets them drag the edges to change the width. Use `resizable="constrained"` to keep the other columns the same width, or leave the default to let the table grow. The `columnReorder` and `columnResize` outputs tell you the new layout so you can save it.

## 69: How do you let users hide columns?

Add the `kendoGridColumnChooserTool` to the toolbar, or enable `columnMenu` so users can hide columns from each column menu. The `columnVisibilityChange` output reports the change. The `hidden` input on a column sets the starting state, and you should save the state if you want it to survive a page reload.

## 70: How do you lock or pin a column to the left?

Use `columnLockedChange` to track the lock state, and enable column locking through the column menu. Locked columns stay in view when the user scrolls horizontally, which helps with a key column such as the name. Locking works with scrolling, so set a grid width that forces a horizontal scroll when you test it.

## 71: What does scrollable="virtual" do?

It renders only the rows that are visible in the viewport, plus a small buffer. This keeps the DOM small when the data set has thousands of rows. Set `rowHeight` to the height of one row in pixels, because the grid uses it to size the scroll area, and set a fixed `height` on the grid.

```html
<kendo-grid
  [kendoGridBinding]="rows"
  scrollable="virtual"
  [rowHeight]="36"
  [height]="480"
>
  <kendo-grid-column field="id" title="Id"></kendo-grid-column>
</kendo-grid>
```

## 72: How do you pin rows to the top or bottom of the grid?

Bind an array to the `pinnedTopRows` or `pinnedBottomRows` input, and set `pinnable` to allow users to pin rows. The `rowPinChange` output reports when a row is pinned or unpinned. Pinned rows stay in view while the rest of the grid scrolls, so use them for totals or for rows the user needs to watch.

## 73: How do you style a row based on its data?

Set the `rowClass` input to a function that returns class names for each row. The function receives a `RowClassArgs` object with the `dataItem`, and it can return a string, an array of strings or an object of class flags. Keep the function fast, because the grid calls it for every row it renders.

```ts
import { RowClassArgs } from "@progress/kendo-angular-grid";

rowClass = (args: RowClassArgs) => ({
  "row-overdue": args.dataItem.dueDate < new Date(),
});
```

## 74: How do you add a custom header or footer template?

Put a `<ng-template kendoGridHeaderTemplate>` or `<ng-template kendoGridFooterTemplate>` inside the column. These templates render custom content in the header or footer cell, such as a search box or a sum of the column. Use the column's `title` for plain text, and the template only when you need elements the title cannot show.

## 75: How do you test a component that uses the grid?

Import `GridModule` in the test bed and provide the data as a plain array. Query the rendered rows from the DOM, using the `k-table-row` class or a `data-testid` attribute on the cells. Test your own logic, such as the save handler, as ordinary TypeScript calls, and keep the visual checks for an end-to-end test.

```ts
import { TestBed } from "@angular/core/testing";
import { GridModule } from "@progress/kendo-angular-grid";
import { ProductsComponent } from "./products.component";

it("renders one row per product", async () => {
  await TestBed.configureTestingModule({
    imports: [ProductsComponent],
  }).compileComponents();
  const fixture = TestBed.createComponent(ProductsComponent);
  fixture.detectChanges();
  const rows = fixture.nativeElement.querySelectorAll("tr.k-table-row");
  expect(rows.length).toBe(fixture.componentInstance.products.length);
});
```

## 76: Which package provides the Kendo theme, and what does it contain?

The `@progress/kendo-theme-default` package contains the CSS and SCSS for every Kendo component. Its `dist` folder has precompiled CSS files, and its `scss` folder has the source with more than 2000 variables. The components do not include their own styles, so the theme package is a required install alongside the component packages.

## 77: Which precompiled themes come with the default package?

The `dist` folder ships several color themes, including `default-blue`, `default-green`, `default-orange`, `default-purple`, `default-nordic`, `default-dataviz-v4` and `default-ocean-blue`. Each has a matching `.css` and `.scss` file. The `default-main-dark.css` file is the dark variant of the main theme. Pick one of these when you want a ready look without writing SCSS.

## 78: How do you turn on a dark theme?

Load the dark file instead of the light one, for example `node_modules/@progress/kendo-theme-default/dist/default-main-dark.css` in `angular.json`. Use the dark file for the whole app, because mixing light and dark CSS produces mismatched colors. To switch at run time, load both files and toggle a class on the body, but test the focus and contrast states in each mode.

## 79: How do you change the primary color with SCSS?

Import the theme in your global stylesheet with `@use` and pass the variables you want to change in the `with` block. The `$primary` variable drives the main accent color, and component variables such as `$kendo-button-bg` override a single component. Variables are read at compile time, so changes need a rebuild.

```scss
@use "@progress/kendo-theme-default/scss/all.scss" as * with (
  $primary: #0a5bd3,
  $kendo-button-bg: #0a5bd3
);
```

## 80: How do you include only the styles for the components you use?

Import `scss/index.scss` instead of `all.scss`, then call the style mixin for each component. Each component has a mixin named after its class, such as `kendo-button--styles()` and `kendo-grid--styles()`. This keeps the CSS smaller, but you must add a mixin for every component the app uses, or that component loses its styles.

```scss
@use "@progress/kendo-theme-default/scss/index.scss" as *;

@include kendo-button--styles();
@include kendo-grid--styles();
```

## 81: What is the Kendo Meridian theme?

Meridian is the newer theme package, `@progress/kendo-theme-meridian`. The Kendo themes 14.0.0 release made it the recommended starting point for new projects. The package has the same `dist/all.css` and `scss/all.scss` entry points, plus a dark variant, so the import change is small.

## 82: Is the default theme deprecated?

No. The default theme is in maintenance mode, which means it still receives bug fixes, and new components still get styles for it. Maintenance mode does not include large visual redesigns, so the newest look is in Meridian. Existing apps can stay on the default theme, but a new app should start with Meridian.

## 83: How do you migrate from the default theme to Meridian?

Install `@progress/kendo-theme-meridian` and change the theme import in your stylesheet or `angular.json` from the default package to the Meridian package. Then check your custom SCSS variables, because the Meridian variable names differ from the default names. Test every screen that has custom colors, since a variable that no longer exists fails silently and falls back to the Meridian value.

## 84: What is ThemeBuilder?

ThemeBuilder is a web tool from Progress for designing a theme. You choose colors and other styling in a visual editor, and it outputs a theme you can apply to the components. Use it to get a starting set of values quickly, then review the result in your own stylesheet and check contrast yourself. The grid README names it as the fastest way to modify a component's appearance.

## 85: What does the Progress Design System Kit provide?

It is a set of design resources from Progress for teams that want their own product to match the Kendo look. The grid README points to it as the source for customization resources. It is separate from the npm packages, so you get it from the Progress design system docs rather than from npm.

## 86: Why do Kendo class names start with k-?

The theme prefixes its classes with `k-`, such as `k-grid` and `k-hidden`, so they do not clash with other frameworks. The prefix reduces conflicts with Bootstrap or Tailwind on the same page. The theme docs also note that Bootstrap and Tailwind change global box sizing, so you need the `box-sizing: border-box` rule for Kendo components to measure correctly.

## 87: How do you make the grid more compact?

Set the `size` input on the grid to `'small'`, which is one of the two `GridSize` values. The other value is `'medium'`. The `size` setting changes the cell padding and the row height, so test the touch targets after you change it. You can also change the padding through the sizing SCSS variables for a finer result.

## 88: What is the dir getter on the grid for?

It returns the text direction the grid uses, which comes from the localization service. When the app is right-to-left, the grid mirrors its layout and the direction is `rtl`. You rarely set this yourself, because you set the direction through the `RTL` token or the localization service, and the grid reads it.

## 89: What do you do when the grid shows a license watermark?

The watermark means the components did not find a valid license key. Run `npx kendo-ui-license activate` from the project root and read the output for the reason. Then rebuild or restart the dev server and check the browser console for the license warning. If the message stays, run `npx kendo-ui-license info` to see which key the tool found.

## 90: Where does the licensing CLI look for a license key file?

It looks for `telerik-license.txt` or `kendo-ui-license.txt` in the current folder, then in each parent folder, then in `~/.telerik` on Linux and macOS or `%APPDATA%\Telerik` on Windows. The 2025 Q1 release renamed the file to `telerik-license.txt`, so remove an old `kendo-ui-license.txt` if it conflicts. The `TELERIK_LICENSE_PATH` variable can point to a file in a custom location.

## 91: How do you pass the license key in a CI build?

Store the license text in a secret and expose it as the `TELERIK_LICENSE` environment variable, which the CLI reads. The `KENDO_UI_LICENSE` variable works the same way for older setups. Run `npx kendo-ui-license activate` after the install step, so the build fails early when the key is wrong.

```yaml
- name: Activate Kendo license
  run: npx kendo-ui-license activate
  env:
    TELERIK_LICENSE: ${{ secrets.TELERIK_LICENSE }}
```

## 92: What does kendo-ui-license get-key do?

It opens a browser, asks you to sign in to telerik.com, and downloads a new license key file. The command accepts `--output` to save the key to a chosen path, and `--no-browser` for a machine without a browser. The default save location is your home directory, and the command exits with a status code that tells you whether the sign-in worked.

## 93: What do the exit codes of the license CLI mean?

Exit code 0 means success, 1 means no license key was found, and 2 means the key is invalid. Code 3 is an internal error, 4 means authentication failed or timed out, and 5 is a network error. Scripts can read these codes to decide whether to fail the build or continue with a warning.

## 94: Does a trial license need a key?

Yes. A free 30-day trial comes with a license key file, and the trial should use that key so the components run without warnings. Get the key from your Telerik account, the same place as a commercial key. Check the licensing FAQ for what happens after a trial expires, because that behavior is set by Progress and can change.

## 95: How do you change the text of grid messages, such as the pager labels?

Use the `kendoGridLocalizedMessages` directive with a child `kendo-grid-messages` element, and set the properties you want to change, such as `pagerLabel` or `noRecords`. The messages object has defaults for every string, so you only set the strings you need. The directive also works with `LocalizationService` to load a whole language.

```html
<kendo-grid [kendoGridBinding]="products" [pageable]="true">
  <kendo-grid-messages
    noRecords="Nothing to show yet"
    pagerFirstPage="First page"
  ></kendo-grid-messages>
  <kendo-grid-column field="name" title="Name"></kendo-grid-column>
</kendo-grid>
```

## 96: What is the difference between LocalizationService and IntlService?

`LocalizationService` in `@progress/kendo-angular-l10n` provides the text messages for components, such as button labels, and the `RTL` token in the same package sets the direction. `IntlService` in `@progress/kendo-angular-intl` formats and parses numbers and dates for a locale. You usually use both, one for the words and the other for the formats.

## 97: How do you format numbers and dates with Kendo Intl?

Inject `IntlService` and call `formatNumber` or `formatDate` with a format string and a locale. The `CldrIntlService` class loads the CLDR data for a locale, and `cldrServiceFactory` builds it from a locale id. Use the same locale for the grid and the intl service, so the displayed values match.

```ts
import { Component, inject } from "@angular/core";
import { IntlService } from "@progress/kendo-angular-intl";

@Component({ selector: "app-price", template: `{{ label }}` })
export class PriceComponent {
  private intl = inject(IntlService);
  label = this.intl.formatNumber(1234.5, "c2");
}
```

## 98: How do you set a right-to-left layout?

Provide the `RTL` injection token from `@progress/kendo-angular-l10n` with the value `'rtl'`, or set `dir="rtl"` on the document. The Kendo components read the token and mirror their layout, including the grid columns and the menus. Test the pager and the dropdown arrows after you switch, because those controls often show the mirrored state differently.

## 99: How do you define an event model in the scheduler?

Pass an array of event objects to the `events` input and describe the field names with `modelFields`. The `modelFields` object maps the scheduler's fields, such as `start`, `end` and `title`, to the names in your data. Use it when your API returns different property names, so you do not need to rename the fields before you bind them.

```ts
events = [
  {
    id: 1,
    title: "Sprint review",
    starts: new Date(2026, 11, 28, 10),
    ends: new Date(2026, 11, 28, 11),
  },
];

modelFields = { start: "starts", end: "ends" };
```

## 100: How do you show resources, such as rooms, in the scheduler?

Set the `resources` input to an array of resource groups and bind the `group` input to the grouping by resource. Each event then carries a value that matches a resource, so the scheduler places it in the right row or column. Use this for room booking or staff scheduling, where each event belongs to one resource.

# Advanced Questions (101-150)

## 101: How does the grid respond to a change in its data input?

The grid's `data` input, which `kendoGridBinding` feeds, reacts to a new array or `GridDataResult` reference. If you change items inside the same array, the grid may not refresh, so the safe pattern is to assign a new reference after each change. This matters most with `OnPush` components and zoneless apps, where Angular does not check the template on every event.

## 102: Why should you update the grid with immutable data?

Immutable updates give the grid a new reference, which is the signal it needs to refresh rows and reapply sorting and filtering. They also make it easy to find what changed, so you can avoid a full reload. Use `map`, `filter` or a spread to build the new array, instead of `push` or `splice` on the old one.

```ts
updateRow(id: number, patch: Partial<Product>): void {
  this.products.update((rows) => rows.map((row) => (row.id === id ? { ...row, ...patch } : row)));
}
```

## 103: How does virtual scrolling decide which rows to render?

The grid uses the scroll position and the row height to work out which rows are in view, and it renders only those rows. A spacer keeps the scrollbar sized to the full data set. The `rowHeight` input is the pixel height the grid assumes for each row, so it must match what the cells actually render, or the rows drift while the user scrolls.

## 104: What is the virtualColumns input for?

It applies the same virtualization idea to columns, so the grid renders only the columns that are in view. It helps a grid with dozens or hundreds of columns scroll smoothly. Column virtualization adds complexity to locked and spanned columns, so test those combinations before you turn it on in production.

## 105: What does the trackBy input do in the grid?

It takes a `TrackByFunction` that returns a stable key for each row, usually the item id. The grid uses the key to reuse existing DOM rows when the data changes, instead of destroying and creating them. Without `trackBy`, a reload of the same data rebuilds every row, which costs time and resets focus and scroll state.

```ts
trackById = (_index: number, item: Product) => item.id;
```

```html
<kendo-grid [kendoGridBinding]="products" [trackBy]="trackById">
  <kendo-grid-column field="name" title="Name"></kendo-grid-column>
</kendo-grid>
```

## 106: How do you keep cell templates cheap?

Each cell template runs for every visible cell, so calls to methods or pipes inside the template add up quickly. Move the work into a precomputed property on the item, or into a `computed` signal, and read the result in the template. Avoid creating new objects or arrays inside the template, because they break the change check and add garbage.

## 107: How do you compare client paging with server paging?

Client paging sends the whole data set once and the grid pages in memory, which feels fast for a few thousand rows. Server paging sends one page per request, which keeps memory low for large or growing data, but each sort or filter costs a round trip. Choose server paging when the data is large, the rules are complex, or several users change the data.

## 108: When is virtual scrolling better than paging?

Virtual scrolling suits a long scrollable list where users scan the rows in order, and it keeps the page layout simple. Paging suits reports where users jump between pages, and it gives a clear total. Virtual scrolling with server data needs a way to load the rows near the viewport, so it is harder to build than paging.

## 109: How do you make the scheduler faster with many events?

Load only the events for the visible date range, and request new events when the `dateChange` output fires. Remove views you do not use, because each view adds rendering work. Use the `slotDuration` and `slotDivisions` inputs to limit the number of time slots, since large grids of slots are costly to draw.

## 110: What does kendoEventsOutsideAngular do?

It attaches the listeners on the element outside the Angular zone, so events such as scroll or mouse move do not trigger change detection on every tick. You use it for high-frequency events that your own code handles. Run the code that changes component state back inside the zone or with signals, so the view updates.

```html
<div kendoEventsOutsideAngular (mousemove)="trackPointer($event)"></div>
```

## 111: How do Kendo components work in a zoneless Angular app?

Kendo components are regular Angular components, so they update when their inputs receive new values. In a zoneless app, make sure the values come from signals or from new references, and avoid mutating objects that the template reads. Test the grid's sort and filter flows in the zoneless build, because a missed update shows up there first.

## 112: How do you run Kendo components with server-side rendering?

Many Kendo components measure the DOM to lay out rows, popups and charts, and the server has no DOM. Check the SSR section of the docs for your version before you rely on a component during SSR. Keep grids and charts behind a browser check, such as `afterNextRender`, when the page must render on the server.

```ts
import { Component, afterNextRender, signal } from "@angular/core";

@Component({
  selector: "app-chart-host",
  template: `@if (ready()) {
    <ng-content />
  }`,
})
export class ChartHostComponent {
  readonly ready = signal(false);

  constructor() {
    afterNextRender(() => this.ready.set(true));
  }
}
```

## 113: What hydration issues can a Kendo grid cause?

The server HTML and the first client render must match, and a grid that measures its width on the client can render a different layout. Mismatches show up as hydration warnings or a flash of re-rendered content. Render a stable placeholder on the server, then mount the grid after the first client render, so the DOM does not change during hydration.

## 114: What is the security risk of the editor's HTML output?

The editor returns an HTML string, and the string can contain script-like markup if the user pastes or types it. Angular sanitizes values bound with `[innerHTML]`, but the server must also sanitize the HTML before it stores or renders it for other users. Use the editor's `schema` and `pasteCleanupSettings` to limit what the user can keep, and sanitize on the server too.

## 115: Why should you avoid [innerHTML] in grid cell templates?

Cell templates render row data on screen, and binding raw HTML from the server makes any stored script a cross-site scripting risk. Angular blocks unsafe HTML by default, and bypassing its sanitizer with `DomSanitizer.bypassSecurityTrustHtml` removes that protection. Show the text as interpolation, and render rich content only from a sanitized source.

## 116: Is the license key a secret?

Treat it as license material, not as a public value. It ties the build to your Telerik license, so do not commit it to a public repository. Store it in your CI secret store and in a local file that stays out of version control. Follow the Telerik license terms for how many developers and machines may use it.

## 117: How accessible is the Kendo grid?

The grid README states that it targets WCAG 2.2 AA and Section 508, uses WAI-ARIA patterns, and is tested with JAWS and NVDA. It also supports keyboard navigation between cells and rows. Your app still has to supply accessible names, such as column titles and button labels, because the grid cannot know the meaning of a custom template.

## 118: How do you set up keyboard navigation in the grid?

The grid's `navigable` input turns on keyboard navigation between cells and rows. The full list of keyboard shortcuts is in the grid keyboard navigation docs, so check them before you add your own shortcuts. Avoid key bindings on the page that conflict with the grid's shortcuts.

```html
<kendo-grid [kendoGridBinding]="products" [navigable]="true">
  <kendo-grid-column field="name" title="Name"></kendo-grid-column>
</kendo-grid>
```

## 119: How do you localize aria labels and screen reader text?

Use the same localization path as the visible text, so the messages object and the `LocalizationService` cover the labels that screen readers read. For custom buttons in templates, set the `aria-label` yourself, and translate it with your own i18n library. Test with a screen reader in the target language, because a translated label that is too long can break the layout.

## 120: What changes when you upgrade the Kendo packages to a new major version?

Upgrade every `@progress/kendo-angular-*` package to the same version and check the peer range for your Angular version. Read the release notes for removed inputs and renamed directives, and run the test suite on the grid screens. Update the theme package in the same change, because a mismatched theme can drop component styles.

## 121: How do you move from NgModule-based grids to standalone components?

Kendo packages support standalone components, so you import `GridModule` in the component's `imports` array and remove the grid from a shared NgModule. Keep the same `kendoGridBinding` and column markup, because the template syntax does not change. Move one screen at a time and run the screen tests after each move.

## 122: What do you change when you move from kendo-ui-license.txt to telerik-license.txt?

Rename the file in the project or in your home folder, and update any script that reads the old name. The licensing CLI searches for both `telerik-license.txt` and `kendo-ui-license.txt`, so a leftover old file can be picked up, and a stale key can conflict with the new one. Run `npx kendo-ui-license activate` after the change to confirm which key is used, and remove the old `KENDO_UI_LICENSE` variable from CI if you set `TELERIK_LICENSE`.

## 123: How do you structure grid state in an Angular app?

Keep the grid state, such as `skip`, `take`, `sort`, `filter` and `group`, in a feature service with signals. The grid's `dataStateChange` output updates that state, and a `computed` signal builds the query or the processed view. This keeps the state in one place, so tests, URL sync and export can all read it.

```ts
import { Injectable, computed, signal } from "@angular/core";
import { State } from "@progress/kendo-data-query";

@Injectable({ providedIn: "root" })
export class OrdersGridState {
  readonly state = signal<State>({ skip: 0, take: 20 });
  readonly skip = computed(() => this.state().skip ?? 0);

  update(next: State): void {
    this.state.set(next);
  }
}
```

## 124: How do you keep grid sort and page state in the URL?

Read the query parameters on load and convert them to a `State` object, then write the state back with the router when `dataStateChange` fires. Use `replaceUrl` for small changes, so the back button does not record each sort. Validate the parameters, because a manual edit can send an unknown field name to the server.

## 125: A grid over 500,000 rows must support filtering and sorting. Which design do you choose?

Use server-side paging, sorting and filtering, and send the `State` object to an endpoint that runs the query on an indexed column. Return one page with the `total` value. Add virtual scrolling only if users must scroll, because the server still needs to send the rows in order. Test the endpoint with realistic sizes, since the grid only shows what the server returns.

## 126: How do you handle an optimistic update in an inline-edit grid that fails on the server?

Apply the change to the local array first, so the grid feels fast. Keep a copy of the previous row, and restore it in the error handler. Show the failure with a `NotificationService` message, so the user knows the row is back to its saved value.

```ts
saveRow(event: SaveEvent): void {
  const previous = this.products().find((p) => p.id === event.dataItem.id);
  this.products.update((rows) => rows.map((r) => (r.id === event.dataItem.id ? event.dataItem : r)));
  this.api.update(event.dataItem).subscribe({
    error: () => {
      this.products.update((rows) => rows.map((r) => (r.id === previous?.id ? previous : r)));
      this.notification.show({ content: 'Save failed, the change was reverted', hideAfter: 4000 });
    },
  });
}
```

## 127: How do you export only the filtered and sorted rows to Excel?

Export from the grid's current view rather than from the source array. The Excel export takes the data the grid is showing, so a filter and sort already applied are included when you export from the grid. With server paging, the grid only has the current page, so fetch all matching rows from the server with the same `State` and export that result.

## 128: How do you keep a selection across pages when paging on the server?

Store the selected keys in a `Set` of ids in your own state, not in the grid's page rows. The grid's selection only covers the rows it has loaded, so a page change can drop them. Read the set when the user runs a bulk action, and show the count in a toolbar so the user knows what will change.

```ts
readonly selectedIds = signal<Set<number>>(new Set());

onSelectionChange(event: SelectionEvent): void {
  const next = new Set(this.selectedIds());
  for (const item of event.selectedRows) next.add(item.dataItem.id);
  for (const item of event.deselectedRows) next.delete(item.dataItem.id);
  this.selectedIds.set(next);
}
```

## 129: How does the scheduler handle time zones?

The scheduler has a `timezone` input that sets the zone used to display and place events. Store event times in UTC on the server and pass them with the zone name to the scheduler. Test the edges of daylight saving changes, because a one-hour shift often shows up there first.

## 130: How do you link a chart and a grid so that they show the same filter?

Keep the filter in one signal, then pass it to the grid's `filter` input and to the data source behind the chart. Update the signal from the chart's own selection or from the grid's `filterChange` output. Both views then read the same state, so they stay in step without a direct reference between them.

## 131: How do you localize a grid into German?

Load the German messages with `LocalizationService`, and format numbers and dates with `IntlService` using the `de` locale. Import the CLDR data for the locale, then set the locale id on the intl service. Test a number such as 1234.5, because the decimal and grouping separators differ by locale.

```ts
import { Component, inject } from "@angular/core";
import { IntlService } from "@progress/kendo-angular-intl";

@Component({ selector: "app-de-price", template: `{{ price }}` })
export class DePriceComponent {
  private intl = inject(IntlService);
  price = this.intl.formatNumber(1234.5, "c2", "de-DE");
}
```

## 132: Why might a grid render with no height in a hidden tab?

A grid inside a `display: none` element has no width or height to measure, so its virtual scroll and column sizing can be wrong when the tab opens. Render the grid when the tab becomes visible, with an `@if` block, or resize it after the tab opens. This is a layout issue in your markup, so check the parent height before you blame the grid.

## 133: Why does a grid show no rows even though the data is loaded?

The most common causes are a `field` name that does not match the data, an array that was mutated in place, or an `@if` that hides the grid until a later load. Check that the data is an array or a `GridDataResult` with the right `total`. Log the value in the component to see whether the grid receives it.

## 134: Why do Kendo styles look wrong after you add Tailwind or Bootstrap?

Other frameworks change global styles, such as box sizing and resets, which can break the Kendo layout. The Kendo docs ask for `box-sizing: border-box` on all elements, and a reset can override the component's own rules. Load the Kendo theme after the other stylesheets, and check the order when two themes both set the same element.

## 135: How do you debug a license warning that appears only in production?

The production build may use a different environment variable or a different working folder when it activates the key. Compare the build log with the local one, and check that `TELERIK_LICENSE` is set in the production environment. Run `npx kendo-ui-license info` in the same environment to see which key is found and whether it is valid.

## 136: Why does a grid's pageSize change not update the rows?

When you pass a `GridDataResult`, the grid shows the data you gave it, so changing `pageSize` alone does not request new rows. Handle `dataStateChange`, read the new `take` value, and fetch the page again. The `pageSize` input and the `take` value in the state must agree, or the pager and the rows get out of step.

## 137: When do you choose a Kendo TreeList instead of a grid with groups?

Use the TreeList when the data is a true hierarchy, such as folders or an org chart, and each row can have children that load on demand. It has `idField`, `hasChildren` and `fetchChildren` inputs for that case. Use the grid's grouping when you want to group flat rows by a field, because grouping does not need parent and child ids.

## 138: How does Kendo compare with other Angular grids such as AG Grid or PrimeNG Table?

All three cover sorting, filtering and paging, so the decision usually comes down to license cost, the feature list you need, and the styling system. Kendo ships a commercial license with a license key and the theme packages, and it covers charts, scheduler and editor in the same suite. Run a short spike with your real data and your real templates before you commit, because feature lists and licenses change.

## 139: How does a Kendo grid compare with building a table on the Angular CDK?

The CDK table gives you the layout primitives, and you write the sorting, filtering, paging and editing yourself. The Kendo grid already has those features, with keyboard navigation and accessibility support built in, so you write less code and test less. Build on the CDK when you need a very small bundle or a custom design system the grid cannot follow.

## 140: What are the trade-offs of the commercial license?

You get support, the Kendo component set and the theme updates under one license, and you need a valid key in every build that uses the components. You must track license terms, seat counts and renewals, and a lapsed key shows the watermark. Budget for the license as an ongoing cost, not a one-time purchase.

## 141: Is there a problem with the Angular 21 to 22 upgrade and Kendo 27?

The grid 27.0.0 package lists `21 - 22` as its Angular peer range, so both Angular versions are supported by that release. Upgrade Angular first, then install the Kendo packages at 27.0.0 and check the peer install messages. Run the grid screens after the upgrade, because a peer range only states support and does not test your own templates.

## 142: How do you move from the default theme to Meridian without breaking styles?

Switch one theme import on a branch, then compare the main screens before and after. Map each custom variable from the default theme to its Meridian name, and remove the ones that no longer exist. Check dark mode and the form controls too, because they use the same tokens and can look different.

## 143: How do you unit test a save handler that uses a Kendo form?

Test the handler as ordinary TypeScript, with a fake API service and a `FormGroup` you build in the test. Call the handler with a `SaveEvent`-shaped object, and check that the API receives the right value and that invalid forms are rejected. Keep the visual grid tests separate, because a test that depends on the grid DOM breaks when the markup changes.

## 144: How do you handle a new event in the scheduler?

Listen to the `create` output when the user adds an event and send the new event to your API. Use the `add` output if you need the event before the dialog closes, so you can add validation. Replace the temporary event with the saved one once the API responds, so the id is correct for later edits.

## 145: How do you reduce chart redraws when data updates often?

Batch the updates into one new `series` array, and assign it once per tick instead of per data point. Turn off the `transitions` input for a live feed, because the animation costs time on each update. For large series, consider a sparkline or a shorter time window on the server.

## 146: How do you add a custom tool to the editor?

Use the `plugins` input to add a custom tool to the toolbar, and handle its command in the editor. Keep the tool's HTML output inside the `schema`, so the editor keeps the markup when it saves. Test paste and undo with the custom tool, because a tool that changes the DOM directly can break the editor's history.

## 147: How do you validate a value in an in-cell editor against the server?

Use a `FormControl` with an async validator that calls the server, and mark the control as pending while it runs. Block the save until the validator returns, using the `formGroup.invalid` check in the save handler. Debounce the calls, so a fast typist does not send one request per key.

```ts
import { AbstractControl, AsyncValidatorFn } from "@angular/forms";
import { map, timer, switchMap } from "rxjs";

skuUnique =
  (api: ProductApi): AsyncValidatorFn =>
  (control: AbstractControl) =>
    timer(300).pipe(
      switchMap(() => api.skuExists(control.value)),
      map((exists) => (exists ? { duplicate: true } : null)),
    );
```

## 148: Why is cell-level validation not enough for a whole row?

A cell validator sees only its own control, so rules that compare two fields, such as a start date before an end date, need a group validator. Put the check on the `FormGroup` in `createFormGroup`, so the save handler sees the error for the whole row. Show the error next to the row, because the cell that is not valid might not be the one the user is editing.

## 149: What should go into the team's Kendo setup notes?

Record the Kendo version, the Angular peer range, the theme choice, the license file name and the environment variable used in CI. Add the commands for `kendo-ui-license activate` and `info`, so a new developer can check the key. Keep the notes short, because the Kendo docs stay the source for each component's API.

## 150: How would you explain the Kendo UI for Angular choice to a product owner?

Explain what the grid, charts, scheduler and editor replace in the app, and what the team would build without them. Show the license cost, the support terms and the build size from a spike with real data. State the risk, which is a commercial dependency that needs a valid key in every build, and the plan to exit if the license is not renewed.
