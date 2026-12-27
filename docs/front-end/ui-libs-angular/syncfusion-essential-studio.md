# Syncfusion Essential Studio for Angular Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 Syncfusion Essential Studio for Angular interview questions with answers: 50 easy, 50 moderate and 50 advanced. The answers target the 36.1 release line, with the grid package at 36.1.31 and the other Angular packages at 36.1.28 to 36.1.30. The code uses standalone components, `inject()`, `input()` and the `@if` and `@for` control flow, and it marks legacy NgModule code as legacy.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Syncfusion Essential Studio for Angular?](#1-what-is-syncfusion-essential-studio-for-angular)
- [2: Which npm packages do you install for the Syncfusion grid?](#2-which-npm-packages-do-you-install-for-the-syncfusion-grid)
- [3: What is the difference between ej2-base and ej2-angular-base?](#3-what-is-the-difference-between-ej2-base-and-ej2-angular-base)
- [4: What is the selector for the Syncfusion grid?](#4-what-is-the-selector-for-the-syncfusion-grid)
- [5: Which classes do you import for a standalone grid component?](#5-which-classes-do-you-import-for-a-standalone-grid-component)
- [6: Why does a grid feature such as paging need a service in providers?](#6-why-does-a-grid-feature-such-as-paging-need-a-service-in-providers)
- [7: What is GridAllModule?](#7-what-is-gridallmodule)
- [8: How do you declare the columns of a Syncfusion grid?](#8-how-do-you-declare-the-columns-of-a-syncfusion-grid)
- [9: What does the field property do on a grid column?](#9-what-does-the-field-property-do-on-a-grid-column)
- [10: How do you bind an array of objects to the grid?](#10-how-do-you-bind-an-array-of-objects-to-the-grid)
- [11: How do you turn on paging in the grid?](#11-how-do-you-turn-on-paging-in-the-grid)
- [12: How do you enable column sorting?](#12-how-do-you-enable-column-sorting)
- [13: How do you enable filtering in the grid?](#13-how-do-you-enable-filtering-in-the-grid)
- [14: How do you group rows by a column?](#14-how-do-you-group-rows-by-a-column)
- [15: How do you add a toolbar with built-in actions to the grid?](#15-how-do-you-add-a-toolbar-with-built-in-actions-to-the-grid)
- [16: How do you turn on row selection?](#16-how-do-you-turn-on-row-selection)
- [17: How do you turn on inline editing in the grid?](#17-how-do-you-turn-on-inline-editing-in-the-grid)
- [18: How do you listen to grid events in Angular?](#18-how-do-you-listen-to-grid-events-in-angular)
- [19: How do you bind a value to a Syncfusion DropDownList?](#19-how-do-you-bind-a-value-to-a-syncfusion-dropdownlist)
- [20: How do you format a number with a NumericTextBox?](#20-how-do-you-format-a-number-with-a-numerictextbox)
- [21: Which component does Syncfusion provide for a text box?](#21-which-component-does-syncfusion-provide-for-a-text-box)
- [22: How do you pick a date with Syncfusion?](#22-how-do-you-pick-a-date-with-syncfusion)
- [23: What is the difference between a chart and an accumulation chart?](#23-what-is-the-difference-between-a-chart-and-an-accumulation-chart)
- [24: What is the Syncfusion scheduler component?](#24-what-is-the-syncfusion-scheduler-component)
- [25: What is the Syncfusion rich text editor?](#25-what-is-the-syncfusion-rich-text-editor)
- [26: How do you register a Syncfusion license key?](#26-how-do-you-register-a-syncfusion-license-key)
- [27: What is the Syncfusion Community License?](#27-what-is-the-syncfusion-community-license)
- [28: How do you change the language of the built-in text in a grid?](#28-how-do-you-change-the-language-of-the-built-in-text-in-a-grid)
- [29: How do you make a Syncfusion control work right to left?](#29-how-do-you-make-a-syncfusion-control-work-right-to-left)
- [30: What is the pager component, and how is it different from grid paging?](#30-what-is-the-pager-component-and-how-is-it-different-from-grid-paging)
- [31: How do you add a slider to a form?](#31-how-do-you-add-a-slider-to-a-form)
- [32: What control does Syncfusion offer for file uploads?](#32-what-control-does-syncfusion-offer-for-file-uploads)
- [33: How do you limit input to a pattern with Syncfusion?](#33-how-do-you-limit-input-to-a-pattern-with-syncfusion)
- [34: What is the difference between a MultiSelect and a ComboBox?](#34-what-is-the-difference-between-a-multiselect-and-a-combobox)
- [35: What is an AutoComplete component used for?](#35-what-is-an-autocomplete-component-used-for)
- [36: What is the ListBox component?](#36-what-is-the-listbox-component)
- [37: When would you use a DropDownTree?](#37-when-would-you-use-a-dropdowntree)
- [38: How do you add a color picker to an Angular form?](#38-how-do-you-add-a-color-picker-to-an-angular-form)
- [39: How do you show a star rating with Syncfusion?](#39-how-do-you-show-a-star-rating-with-syncfusion)
- [40: What is the Mention component?](#40-what-is-the-mention-component)
- [41: How do you set the width and height of a grid?](#41-how-do-you-set-the-width-and-height-of-a-grid)
- [42: How do you set the text alignment of a grid column?](#42-how-do-you-set-the-text-alignment-of-a-grid-column)
- [43: How do you hide a column from the grid without removing it from the data?](#43-how-do-you-hide-a-column-from-the-grid-without-removing-it-from-the-data)
- [44: How do you let users show and hide columns at runtime?](#44-how-do-you-let-users-show-and-hide-columns-at-runtime)
- [45: How do you freeze columns on the left side of the grid?](#45-how-do-you-freeze-columns-on-the-left-side-of-the-grid)
- [46: How do you export grid data to Excel?](#46-how-do-you-export-grid-data-to-excel)
- [47: How do you print the grid?](#47-how-do-you-print-the-grid)
- [48: What does the Dialog edit mode do in the grid?](#48-what-does-the-dialog-edit-mode-do-in-the-grid)
- [49: How do you apply a Syncfusion theme to an Angular app?](#49-how-do-you-apply-a-syncfusion-theme-to-an-angular-app)
- [50: What is Theme Studio?](#50-what-is-theme-studio)

### Moderate Questions (51-100)

- [51: What is DataManager in Syncfusion?](#51-what-is-datamanager-in-syncfusion)
- [52: How do you bind a grid to an OData V4 service?](#52-how-do-you-bind-a-grid-to-an-odata-v4-service)
- [53: When would you pick WebApiAdaptor, UrlAdaptor or JsonAdaptor?](#53-when-would-you-pick-webapiadaptor-urladaptor-or-jsonadaptor)
- [54: How do you build a query with Query in ej2-data?](#54-how-do-you-build-a-query-with-query-in-ej2-data)
- [55: How do you use a custom server with the Syncfusion DataManager?](#55-how-do-you-use-a-custom-server-with-the-syncfusion-datamanager)
- [56: What is RemoteSaveAdaptor used for?](#56-what-is-remotesaveadaptor-used-for)
- [57: How do you connect grid editing to a DataManager?](#57-how-do-you-connect-grid-editing-to-a-datamanager)
- [58: How do you use a custom template in a grid column?](#58-how-do-you-use-a-custom-template-in-a-grid-column)
- [59: How do you create a custom editor for one column?](#59-how-do-you-create-a-custom-editor-for-one-column)
- [60: How do you validate values when the user edits a grid cell?](#60-how-do-you-validate-values-when-the-user-edits-a-grid-cell)
- [61: How do you show related lookup values in a grid column?](#61-how-do-you-show-related-lookup-values-in-a-grid-column)
- [62: How do you add a summary row with totals to a grid?](#62-how-do-you-add-a-summary-row-with-totals-to-a-grid)
- [63: How do you show details under a grid row?](#63-how-do-you-show-details-under-a-grid-row)
- [64: How do you add a custom right-click menu to the grid?](#64-how-do-you-add-a-custom-right-click-menu-to-the-grid)
- [65: How do you add the column menu to each column header?](#65-how-do-you-add-the-column-menu-to-each-column-header)
- [66: How do you turn on virtual scrolling for a big grid?](#66-how-do-you-turn-on-virtual-scrolling-for-a-big-grid)
- [67: How is infinite scrolling different from virtual scrolling?](#67-how-is-infinite-scrolling-different-from-virtual-scrolling)
- [68: How do you let users drag rows to reorder them?](#68-how-do-you-let-users-drag-rows-to-reorder-them)
- [69: How do you allow column resizing and reordering?](#69-how-do-you-allow-column-resizing-and-reordering)
- [70: How do you keep the grid state after a page reload?](#70-how-do-you-keep-the-grid-state-after-a-page-reload)
- [71: How do you bind events to the Syncfusion scheduler?](#71-how-do-you-bind-events-to-the-syncfusion-scheduler)
- [72: How do you choose the initial view of the scheduler?](#72-how-do-you-choose-the-initial-view-of-the-scheduler)
- [73: How do you customize the cells of the scheduler?](#73-how-do-you-customize-the-cells-of-the-scheduler)
- [74: How do you add drag and drop and resizing to scheduler events?](#74-how-do-you-add-drag-and-drop-and-resizing-to-scheduler-events)
- [75: How do you build a basic Syncfusion chart with data?](#75-how-do-you-build-a-basic-syncfusion-chart-with-data)
- [76: How do you choose between Material 3, Bootstrap 5, Fluent and Tailwind themes?](#76-how-do-you-choose-between-material-3-bootstrap-5-fluent-and-tailwind-themes)
- [77: How do you turn on a dark theme?](#77-how-do-you-turn-on-a-dark-theme)
- [78: How do you import only the styles for one component?](#78-how-do-you-import-only-the-styles-for-one-component)
- [79: What are CSS variables in Syncfusion themes, and why do they help?](#79-what-are-css-variables-in-syncfusion-themes-and-why-do-they-help)
- [80: How do you keep Angular change detection in sync with a grid?](#80-how-do-you-keep-angular-change-detection-in-sync-with-a-grid)
- [81: When should you call refresh on a Syncfusion grid?](#81-when-should-you-call-refresh-on-a-syncfusion-grid)
- [82: What is immutable mode in the grid?](#82-what-is-immutable-mode-in-the-grid)
- [83: How do you reduce DOM size in a large grid?](#83-how-do-you-reduce-dom-size-in-a-large-grid)
- [84: How do you show a currency symbol for numbers in a grid?](#84-how-do-you-show-a-currency-symbol-for-numbers-in-a-grid)
- [85: How does the grid protect against unsafe HTML in cells?](#85-how-does-the-grid-protect-against-unsafe-html-in-cells)
- [86: How does keyboard navigation work in the grid?](#86-how-does-keyboard-navigation-work-in-the-grid)
- [87: How do you make the Syncfusion grid accessible?](#87-how-do-you-make-the-syncfusion-grid-accessible)
- [88: How do you show a total record count below a grid?](#88-how-do-you-show-a-total-record-count-below-a-grid)
- [89: How do you pick a chart type for a set of values?](#89-how-do-you-pick-a-chart-type-for-a-set-of-values)
- [90: How do you export a chart image?](#90-how-do-you-export-a-chart-image)
- [91: How do you allow a user to pick several values from a long list?](#91-how-do-you-allow-a-user-to-pick-several-values-from-a-long-list)
- [92: What does the recurrence editor do in the scheduler?](#92-what-does-the-recurrence-editor-do-in-the-scheduler)
- [93: How do you use the scheduler for a read-only calendar?](#93-how-do-you-use-the-scheduler-for-a-read-only-calendar)
- [94: How do you decide between the grid and a plain HTML table?](#94-how-do-you-decide-between-the-grid-and-a-plain-html-table)
- [95: What is the difference between the grid and the pager components?](#95-what-is-the-difference-between-the-grid-and-the-pager-components)
- [96: How do you keep Syncfusion components consistent across an app?](#96-how-do-you-keep-syncfusion-components-consistent-across-an-app)
- [97: How do you test a component that uses a Syncfusion grid?](#97-how-do-you-test-a-component-that-uses-a-syncfusion-grid)
- [98: How do you handle a grid event that fires on every change?](#98-how-do-you-handle-a-grid-event-that-fires-on-every-change)
- [99: How do you change the data in the grid after a user adds a row?](#99-how-do-you-change-the-data-in-the-grid-after-a-user-adds-a-row)
- [100: How do you decide when to use a server-side grid instead of client-side data?](#100-how-do-you-decide-when-to-use-a-server-side-grid-instead-of-client-side-data)

### Advanced Questions (101-150)

- [101: How does an ej2-angular wrapper connect to the underlying ej2 control?](#101-how-does-an-ej2-angular-wrapper-connect-to-the-underlying-ej2-control)
- [102: What is the role of the ej2-base Component class?](#102-what-is-the-role-of-the-ej2-base-component-class)
- [103: Why does a Syncfusion control fail during server-side rendering?](#103-why-does-a-syncfusion-control-fail-during-server-side-rendering)
- [104: How do you use the grid in a zoneless Angular app?](#104-how-do-you-use-the-grid-in-a-zoneless-angular-app)
- [105: How do you tree-shake Syncfusion packages to reduce bundle size?](#105-how-do-you-tree-shake-syncfusion-packages-to-reduce-bundle-size)
- [106: What does the Syncfusion package exports map tell you?](#106-what-does-the-syncfusion-package-exports-map-tell-you)
- [107: Why must all Syncfusion packages use matching versions?](#107-why-must-all-syncfusion-packages-use-matching-versions)
- [108: How do you upgrade Syncfusion packages to a new major release?](#108-how-do-you-upgrade-syncfusion-packages-to-a-new-major-release)
- [109: What Angular versions does Syncfusion support?](#109-what-angular-versions-does-syncfusion-support)
- [110: How do you handle a Syncfusion license error in production?](#110-how-do-you-handle-a-syncfusion-license-error-in-production)
- [111: How do you protect a grid that loads data from a server from injection through query strings?](#111-how-do-you-protect-a-grid-that-loads-data-from-a-server-from-injection-through-query-strings)
- [112: How do you keep a grid secure when it shows user-generated HTML?](#112-how-do-you-keep-a-grid-secure-when-it-shows-user-generated-html)
- [113: How do you protect API keys for Syncfusion features that call external services?](#113-how-do-you-protect-api-keys-for-syncfusion-features-that-call-external-services)
- [114: How do you debug a grid that shows no rows?](#114-how-do-you-debug-a-grid-that-shows-no-rows)
- [115: How do you debug a template that does not render inside a grid?](#115-how-do-you-debug-a-template-that-does-not-render-inside-a-grid)
- [116: What causes a Syncfusion control to render at the wrong size?](#116-what-causes-a-syncfusion-control-to-render-at-the-wrong-size)
- [117: How do you measure and reduce grid render time?](#117-how-do-you-measure-and-reduce-grid-render-time)
- [118: How do you choose between client-side and server-side paging for a big table?](#118-how-do-you-choose-between-client-side-and-server-side-paging-for-a-big-table)
- [119: How do you test grid behavior with a DataManager in unit tests?](#119-how-do-you-test-grid-behavior-with-a-datamanager-in-unit-tests)
- [120: How do you handle Syncfusion events in an OnPush component?](#120-how-do-you-handle-syncfusion-events-in-an-onpush-component)
- [121: What is the cost of putting a Syncfusion control inside a list of many items?](#121-what-is-the-cost-of-putting-a-syncfusion-control-inside-a-list-of-many-items)
- [122: How do you migrate from the older ej-style NgModule imports to standalone imports?](#122-how-do-you-migrate-from-the-older-ej-style-ngmodule-imports-to-standalone-imports)
- [123: How do you lazy load a Syncfusion feature in an Angular route?](#123-how-do-you-lazy-load-a-syncfusion-feature-in-an-angular-route)
- [124: How do you support multiple themes in one app?](#124-how-do-you-support-multiple-themes-in-one-app)
- [125: What is a good strategy for a large app that uses many Syncfusion controls?](#125-what-is-a-good-strategy-for-a-large-app-that-uses-many-syncfusion-controls)
- [126: How do you export a grid to PDF, and what should you check first?](#126-how-do-you-export-a-grid-to-pdf-and-what-should-you-check-first)
- [127: How do you build an audit trail of grid edits?](#127-how-do-you-build-an-audit-trail-of-grid-edits)
- [128: How do you give each customer its own brand colors in one app?](#128-how-do-you-give-each-customer-its-own-brand-colors-in-one-app)
- [129: How do you let a grid keep working offline?](#129-how-do-you-let-a-grid-keep-working-offline)
- [130: How do you show a grouped table that loads its groups on demand?](#130-how-do-you-show-a-grouped-table-that-loads-its-groups-on-demand)
- [131: How do you show master-detail rows where each parent row has its own child grid?](#131-how-do-you-show-master-detail-rows-where-each-parent-row-has-its-own-child-grid)
- [132: How do you run a custom sort order on a column?](#132-how-do-you-run-a-custom-sort-order-on-a-column)
- [133: How do you change how a column value looks without changing the data?](#133-how-do-you-change-how-a-column-value-looks-without-changing-the-data)
- [134: How do you save many grid edits at once instead of row by row?](#134-how-do-you-save-many-grid-edits-at-once-instead-of-row-by-row)
- [135: How do you make the grid show dates and times correctly across time zones?](#135-how-do-you-make-the-grid-show-dates-and-times-correctly-across-time-zones)
- [136: How do you render a chart with a very large number of points?](#136-how-do-you-render-a-chart-with-a-very-large-number-of-points)
- [137: How do you make a Syncfusion chart accessible?](#137-how-do-you-make-a-syncfusion-chart-accessible)
- [138: Should you store rich text from the Syncfusion editor as HTML?](#138-should-you-store-rich-text-from-the-syncfusion-editor-as-html)
- [139: How do you keep the Syncfusion license key out of the public repository?](#139-how-do-you-keep-the-syncfusion-license-key-out-of-the-public-repository)
- [140: How do you find out which Syncfusion packages change your bundle size?](#140-how-do-you-find-out-which-syncfusion-packages-change-your-bundle-size)
- [141: How do you convert a plain HTML table into a Syncfusion grid with minimal risk?](#141-how-do-you-convert-a-plain-html-table-into-a-syncfusion-grid-with-minimal-risk)
- [142: What is the difference between ejs-documenteditor and ejs-documenteditorcontainer?](#142-what-is-the-difference-between-ejs-documenteditor-and-ejs-documenteditorcontainer)
- [143: How do you handle a grid with many columns on a small screen?](#143-how-do-you-handle-a-grid-with-many-columns-on-a-small-screen)
- [144: How do you export the document from the Document Editor?](#144-how-do-you-export-the-document-from-the-document-editor)
- [145: How do you keep the scheduler's time zone and week start right for each user?](#145-how-do-you-keep-the-schedulers-time-zone-and-week-start-right-for-each-user)
- [146: What is the first thing to check when a Syncfusion control looks unstyled after an upgrade?](#146-what-is-the-first-thing-to-check-when-a-syncfusion-control-looks-unstyled-after-an-upgrade)
- [147: How do you load and save a document in SFDT format?](#147-how-do-you-load-and-save-a-document-in-sfdt-format)
- [148: How does the Document Editor use a server for DOCX files?](#148-how-does-the-document-editor-use-a-server-for-docx-files)
- [149: How do you find duplicate Syncfusion package versions in a project?](#149-how-do-you-find-duplicate-syncfusion-package-versions-in-a-project)
- [150: How do you customize the Document Editor toolbar?](#150-how-do-you-customize-the-document-editor-toolbar)

---

# Easy Questions (1-50)

## 1: What is Syncfusion Essential Studio for Angular?

Essential Studio for Angular is a set of UI components from Syncfusion Inc. It includes data grids, charts, schedulers, rich text editors, form inputs, date pickers and dropdowns. Each Angular component is a thin wrapper around a JavaScript control from the `@syncfusion/ej2-*` packages, so the same features are available in other frameworks too.

## 2: Which npm packages do you install for the Syncfusion grid?

Install `@syncfusion/ej2-angular-grids`. It depends on `@syncfusion/ej2-grids`, `@syncfusion/ej2-angular-base`, `@syncfusion/ej2-base` and `tslib`, so you do not need to install those yourself. Keep the Syncfusion packages on matching release lines.

```bash
npm install @syncfusion/ej2-angular-grids@36.1.31
```

## 3: What is the difference between ej2-base and ej2-angular-base?

`@syncfusion/ej2-base` is the core runtime that all Syncfusion controls share. It holds the base `Component` class, event handling and localization helpers. `@syncfusion/ej2-angular-base` is the Angular layer. It provides `ComponentBase` and related helpers that connect the JavaScript control to Angular inputs, outputs and change detection.

## 4: What is the selector for the Syncfusion grid?

The grid selector is `ejs-grid`. You bind data and settings to it with input bindings, and you listen to its events with output bindings.

```html
<ejs-grid [dataSource]="orders" [allowPaging]="true">
  <e-columns>
    <e-column field="orderId" headerText="Order ID" width="120"></e-column>
    <e-column field="customer" headerText="Customer" width="200"></e-column>
  </e-columns>
</ejs-grid>
```

## 5: Which classes do you import for a standalone grid component?

The grid is a standalone component, so you import `GridComponent` directly and add the column directives to the `imports` array. The `ColumnsDirective` and `ColumnDirective` classes match the `<e-columns>` and `<e-column>` tags.

```ts
import { Component, ChangeDetectionStrategy } from "@angular/core";
import {
  ColumnDirective,
  ColumnsDirective,
  GridComponent,
} from "@syncfusion/ej2-angular-grids";

@Component({
  selector: "app-orders",
  imports: [GridComponent, ColumnsDirective, ColumnDirective],
  templateUrl: "./orders.html",
})
export class OrdersComponent {
  orders = [{ orderId: 10248, customer: "Vinet", freight: 32.38 }];
}
```

## 6: Why does a grid feature such as paging need a service in providers?

Grid features are opt-in. Each feature lives in a service class, such as `PageService` for paging, `SortService` for sorting or `FilterService` for filtering. You list the services you use in the `providers` array of the component so Angular creates them for the grid. Without the service, setting the matching input, such as `allowPaging`, has no effect.

```ts
import { Component } from "@angular/core";
import {
  GridComponent,
  PageService,
  SortService,
} from "@syncfusion/ej2-angular-grids";

@Component({
  selector: "app-orders",
  imports: [GridComponent],
  providers: [PageService, SortService],
  templateUrl: "./orders.html",
})
export class OrdersComponent {}
```

## 7: What is GridAllModule?

`GridAllModule` is an NgModule that bundles every grid service and component. It exists so older NgModule-based apps can import the whole grid in one line. This is legacy in modern Angular. For new standalone code, list only the services you use in `providers`, which keeps the bundle smaller.

## 8: How do you declare the columns of a Syncfusion grid?

Put `<e-column>` elements inside an `<e-columns>` wrapper that sits inside `<ejs-grid>`. Each column can set `field`, `headerText`, `width`, `textAlign`, `type`, `format`, `isPrimaryKey` and many more properties. The `field` value must match a property name in your data objects.

```html
<ejs-grid [dataSource]="orders">
  <e-columns>
    <e-column
      field="orderId"
      headerText="Order ID"
      width="120"
      textAlign="Right"
      isPrimaryKey="true"
    ></e-column>
    <e-column
      field="orderDate"
      headerText="Order Date"
      type="date"
      format="yMd"
      width="150"
    ></e-column>
    <e-column
      field="freight"
      headerText="Freight"
      format="C2"
      width="120"
    ></e-column>
  </e-columns>
</ejs-grid>
```

## 9: What does the field property do on a grid column?

The `field` property tells the grid which key in each data row to read for that column. The grid also uses it for sorting, filtering and editing. If you omit `field`, the column shows no data unless you supply a `template`.

## 10: How do you bind an array of objects to the grid?

Bind the array to the `dataSource` input. The grid accepts a plain array, a `DataManager` instance or a remote data source. A plain array works for small, local data sets.

```ts
import { Component } from "@angular/core";
import { GridComponent } from "@syncfusion/ej2-angular-grids";

@Component({
  selector: "app-products",
  imports: [GridComponent],
  templateUrl: "./products.html",
})
export class ProductsComponent {
  products = [
    { id: 1, name: "Keyboard", price: 45 },
    { id: 2, name: "Mouse", price: 19 },
  ];
}
```

## 11: How do you turn on paging in the grid?

Set `allowPaging` to `true`, add `PageService` to `providers`, and set the page size with `pageSettings`. The grid renders a pager below the rows by default.

```html
<ejs-grid
  [dataSource]="products"
  [allowPaging]="true"
  [pageSettings]="{ pageSize: 10 }"
>
  <e-columns>
    <e-column field="name" headerText="Name"></e-column>
    <e-column field="price" headerText="Price" format="C2"></e-column>
  </e-columns>
</ejs-grid>
```

## 12: How do you enable column sorting?

Set `allowSorting` to `true` on the grid and add `SortService` to `providers`. Clicking a column header then cycles through ascending, descending and no sort. You can preset sorting with the `sortSettings` input.

## 13: How do you enable filtering in the grid?

Set `allowFiltering` to `true` and add `FilterService` to `providers`. The filter type is set in `filterSettings`, and the default is a menu-style filter on each column. Set `type` to `Excel`, `Menu`, `CheckBox` or `FilterBar` to change the look.

```html
<ejs-grid
  [dataSource]="products"
  [allowFiltering]="true"
  [filterSettings]="{ type: 'Excel' }"
>
  <e-columns>
    <e-column field="name" headerText="Name"></e-column>
  </e-columns>
</ejs-grid>
```

## 14: How do you group rows by a column?

Set `allowGrouping` to `true`, add `GroupService` to `providers`, and list the fields to group by in `groupSettings`. Users can also drag a header into the group drop area when the group drop area is shown.

## 15: How do you add a toolbar with built-in actions to the grid?

Pass the toolbar items as an array to the `toolbar` input. Built-in items include `'Add'`, `'Edit'`, `'Delete'`, `'Update'`, `'Cancel'`, `'Search'`, `'ExcelExport'`, `'PdfExport'`, `'CsvExport'`, `'Print'` and `'ColumnChooser'`. Add `ToolbarService` to `providers` so the toolbar works.

```ts
import { Component } from "@angular/core";
import {
  EditService,
  GridComponent,
  ToolbarService,
} from "@syncfusion/ej2-angular-grids";

@Component({
  selector: "app-products",
  imports: [GridComponent],
  providers: [ToolbarService, EditService],
  templateUrl: "./products.html",
})
export class ProductsComponent {
  toolbar = ["Add", "Edit", "Delete", "Update", "Cancel", "Search"];
}
```

## 16: How do you turn on row selection?

Set `allowSelection` to `true` and add `SelectionService` to `providers`. You can change the behavior with `selectionSettings`, for example by setting the selection mode to a single row or multiple rows.

## 17: How do you turn on inline editing in the grid?

Add `EditService` to `providers`, set `allowEditing` in `editSettings`, and set `allowEditing` on each column that users may change. The `mode` setting picks the edit style, and the defaults are `Normal` for inline rows.

```html
<ejs-grid
  [dataSource]="products"
  [editSettings]="{ allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Normal' }"
>
  <e-columns>
    <e-column
      field="id"
      headerText="ID"
      isPrimaryKey="true"
      [allowEditing]="false"
    ></e-column>
    <e-column field="name" headerText="Name"></e-column>
  </e-columns>
</ejs-grid>
```

## 18: How do you listen to grid events in Angular?

Use Angular output bindings with the event name. The grid emits events such as `actionBegin`, `actionComplete`, `cellSelected`, `cellSave` and `beforeDataBound`. The event argument tells you the action type and gives the data that changed.

```html
<ejs-grid
  [dataSource]="products"
  [allowSorting]="true"
  (actionComplete)="onActionComplete($event)"
>
  <e-columns>
    <e-column field="name" headerText="Name"></e-column>
  </e-columns>
</ejs-grid>
```

## 19: How do you bind a value to a Syncfusion DropDownList?

Use `ejs-dropdownlist`. Set `dataSource` to your array and `fields` to map the text and value keys. Bind the selected key with `[value]` and read changes from the `change` output.

```ts
import { Component } from "@angular/core";
import { DropDownListComponent } from "@syncfusion/ej2-angular-dropdowns";

@Component({
  selector: "app-country",
  imports: [DropDownListComponent],
  template: `
    <ejs-dropdownlist
      [dataSource]="countries"
      [fields]="{ text: 'name', value: 'code' }"
      [value]="selectedCode"
      placeholder="Select a country"
    ></ejs-dropdownlist>
  `,
})
export class CountryComponent {
  countries = [
    { name: "Georgia", code: "GE" },
    { name: "Germany", code: "DE" },
  ];
  selectedCode = "GE";
}
```

## 20: How do you format a number with a NumericTextBox?

Use `ejs-numerictextbox` from `@syncfusion/ej2-angular-inputs`. Set `format` to a standard number format string such as `'C2'` for currency with two decimals, and set `min`, `max` and `value` to limit the input.

```html
<ejs-numerictextbox
  [value]="price"
  format="C2"
  [min]="0"
  [max]="1000"
  [step]="0.5"
></ejs-numerictextbox>
```

## 21: Which component does Syncfusion provide for a text box?

The text box is `ejs-textbox` from `@syncfusion/ej2-angular-inputs`. It supports a `placeholder`, a floating label and validation styles. For multi-line text, use `ejs-textarea` from the same package.

## 22: How do you pick a date with Syncfusion?

Use `ejs-datepicker` for a single date input with a calendar popup. Use `ejs-calendar` for an inline calendar, `ejs-timepicker` for a time value, `ejs-datetimepicker` for both, and `ejs-daterangepicker` for a start and end date. All of these come from `@syncfusion/ej2-angular-calendars`.

## 23: What is the difference between a chart and an accumulation chart?

`ejs-chart` draws cartesian charts with X and Y axes, such as line, column and area charts. `ejs-accumulationchart` draws circular charts such as pie and donut charts. Both take a `dataSource` and are imported from `@syncfusion/ej2-angular-charts`.

```html
<ejs-chart [primaryXAxis]="{ valueType: 'Category' }" [enableAnimation]="true">
  <!-- series are configured on the chart as described in the chart docs -->
</ejs-chart>
```

## 24: What is the Syncfusion scheduler component?

The scheduler is `ejs-schedule`. It shows events in day, week, work week, month, year and agenda views. You choose the starting view with `currentView` and describe events with `eventSettings`. It comes from `@syncfusion/ej2-angular-schedule`.

## 25: What is the Syncfusion rich text editor?

The rich text editor is `ejs-richtexteditor` from `@syncfusion/ej2-angular-richtexteditor`. It gives users a toolbar for bold, lists, links, images and tables, and it returns HTML. Sanitize that HTML on the server before you store or display it.

## 26: How do you register a Syncfusion license key?

Call `registerLicense` once, before any Syncfusion component renders. It comes from `@syncfusion/ej2-base`. A common place is `main.ts`, before `bootstrapApplication`. Keep the key in an environment setting or a secret store, not in source control.

```ts
import { registerLicense } from "@syncfusion/ej2-base";
import { bootstrapApplication } from "@angular/platform-browser";
import { AppComponent } from "./app/app.component";

registerLicense("YOUR_LICENSE_KEY");

bootstrapApplication(AppComponent);
```

## 27: What is the Syncfusion Community License?

The Community License lets qualifying small companies and individuals use Essential Studio without a paid license. Eligibility depends on company revenue, team size and similar criteria that Syncfusion sets and changes over time. Check the official Syncfusion license page before you rely on it, because the terms are not fixed in code and an app that does not qualify still needs a paid license.

## 28: How do you change the language of the built-in text in a grid?

Set the `locale` input on the component and load the matching locale strings with `L10n` from `@syncfusion/ej2-base`. The `L10n` class holds the text for pager labels, filter menus and dialog buttons. Load the strings once at startup, then set the locale on each control.

```ts
import { L10n } from "@syncfusion/ej2-base";

L10n.load({
  "de-DE": {
    grid: {
      EmptyRecord: "Keine Datensätze gefunden",
    },
  },
});
```

```html
<ejs-grid [dataSource]="products" locale="de-DE">
  <e-columns>
    <e-column field="name" headerText="Name"></e-column>
  </e-columns>
</ejs-grid>
```

## 29: How do you make a Syncfusion control work right to left?

Set `enableRtl` to `true` on the control. It flips the layout, text direction and icon positions so that the control works for Arabic, Hebrew and other right-to-left languages. You also need to set the `dir` attribute on the page root for the rest of the layout.

```html
<ejs-grid [dataSource]="products" [enableRtl]="true">
  <e-columns>
    <e-column field="name" headerText="Name"></e-column>
  </e-columns>
</ejs-grid>
```

## 30: What is the pager component, and how is it different from grid paging?

`ejs-pager` is a standalone pager control from `@syncfusion/ej2-angular-grids`. You can attach it to data that you page yourself, so you are not forced to use the grid. Inside a grid, paging is turned on with `allowPaging` and the grid draws its own pager. The standalone pager takes a `totalRecordsCount` and `pageSize` and raises a page change event.

## 31: How do you add a slider to a form?

Use `ejs-slider` from `@syncfusion/ej2-angular-inputs`. Set `min`, `max`, `value` and `step` to control the range and the snapping.

```html
<ejs-slider [min]="0" [max]="100" [value]="40" [step]="5"></ejs-slider>
```

## 32: What control does Syncfusion offer for file uploads?

The uploader is `ejs-uploader` from `@syncfusion/ej2-angular-inputs`. It supports drag and drop, multiple files, file type restrictions and progress display. Use its events to track each upload and to react when the file list changes.

## 33: How do you limit input to a pattern with Syncfusion?

Use `ejs-maskedtextbox` from `@syncfusion/ej2-angular-inputs`. It takes a `mask` string where each character defines what the user may type at that position, such as digits or letters. It is useful for phone numbers, dates and product codes.

## 34: What is the difference between a MultiSelect and a ComboBox?

`ejs-multiselect` lets the user pick several values from a list, and it shows each picked value as a chip. `ejs-combobox` lets the user type a value and pick from a filtered list, and it usually holds one value. Both come from `@syncfusion/ej2-angular-dropdowns` and both take `dataSource` and `fields`.

## 35: What is an AutoComplete component used for?

`ejs-autocomplete` shows suggestions as the user types. It filters the `dataSource` on each keystroke and lets the user pick a suggestion or keep the typed text. It comes from `@syncfusion/ej2-angular-dropdowns`.

## 36: What is the ListBox component?

`ejs-listbox` shows a scrollable list of items. It supports single or multiple selection, drag and drop between two lists, and item templates. It comes from `@syncfusion/ej2-angular-dropdowns`.

## 37: When would you use a DropDownTree?

Use `ejs-dropdowntree` when the options form a hierarchy, such as folders, departments or categories. The user expands nodes inside the popup and picks one or more items. It comes from `@syncfusion/ej2-angular-dropdowns`.

## 38: How do you add a color picker to an Angular form?

Syncfusion color picker is an attribute component, so you put `ejs-colorpicker` on a native `<input>` element. The input keeps its normal form behavior, and the color picker opens when the user clicks the input. It comes from `@syncfusion/ej2-angular-inputs`.

```html
<input type="text" ejs-colorpicker value="#1976d2" />
```

## 39: How do you show a star rating with Syncfusion?

The rating control is an attribute component too. Put `ejs-rating` on an input or a host element. The rating shows stars that the user can click, and it reports the selected value through its events. It comes from `@syncfusion/ej2-angular-inputs`.

## 40: What is the Mention component?

`ejs-mention` lets users type a trigger character, such as `@`, and then pick a matching item from a list. It is common in comments and chat boxes. It comes from `@syncfusion/ej2-angular-dropdowns`.

## 41: How do you set the width and height of a grid?

Set the `width` and `height` inputs on `ejs-grid`. You can pass a number of pixels or a CSS string such as `'100%'`. A fixed height with many rows also helps when you turn on virtual scrolling, because the grid needs a bounded viewport.

```html
<ejs-grid [dataSource]="products" width="100%" height="400"></ejs-grid>
```

## 42: How do you set the text alignment of a grid column?

Set `textAlign` on the `e-column` element. Valid values are `Left`, `Right`, `Center` and `Justify`. For numbers, right alignment is usually easier to scan.

```html
<e-column
  field="price"
  headerText="Price"
  textAlign="Right"
  format="C2"
></e-column>
```

## 43: How do you hide a column from the grid without removing it from the data?

Set `visible` to `false` on that column. The grid keeps the column definition and the data, so you can show it again later. If you want users to pick the visible columns, turn on the column chooser instead.

## 44: How do you let users show and hide columns at runtime?

Set `showColumnChooser` to `true` on the grid and add `ColumnChooserService` to `providers`. The column chooser opens as a dialog that lists every column with a checkbox. You can also add the `'ColumnChooser'` item to the toolbar.

```ts
import { Component } from "@angular/core";
import {
  ColumnChooserService,
  GridComponent,
  ToolbarService,
} from "@syncfusion/ej2-angular-grids";

@Component({
  selector: "app-products",
  imports: [GridComponent],
  providers: [ColumnChooserService, ToolbarService],
  templateUrl: "./products.html",
})
export class ProductsComponent {
  toolbar = ["ColumnChooser"];
}
```

## 45: How do you freeze columns on the left side of the grid?

Use the `frozenColumns` input on the grid, which sets the number of columns that stay visible while the user scrolls sideways. You can also freeze a single column with `freeze` on the column. Frozen columns work best with a fixed grid width.

## 46: How do you export grid data to Excel?

Set `allowExcelExport` to `true` and add `ExcelExportService` to `providers`. You can also add the `'ExcelExport'` toolbar item so users click a button. Call `excelExport()` on the grid from code when you want to start the export yourself.

```ts
import { Component, ViewChild } from "@angular/core";
import {
  ExcelExportService,
  GridComponent,
  ToolbarService,
} from "@syncfusion/ej2-angular-grids";

@Component({
  selector: "app-products",
  imports: [GridComponent],
  providers: [ExcelExportService, ToolbarService],
  templateUrl: "./products.html",
})
export class ProductsComponent {
  @ViewChild(GridComponent) grid?: GridComponent;
  toolbar = ["ExcelExport"];

  exportToExcel(): void {
    this.grid?.excelExport();
  }
}
```

## 47: How do you print the grid?

Add the `'Print'` item to the `toolbar` array. The grid opens the browser print dialog with the visible rows. You can also call the `print()` method on the grid from code.

## 48: What does the Dialog edit mode do in the grid?

Set `mode` to `Dialog` in `editSettings`, and the grid opens a popup form for adding or editing a row. The `Normal` mode edits rows in place, and the `Batch` mode keeps changes until the user saves them together. The `Cell` mode edits a single cell at a time.

```html
<ejs-grid
  [dataSource]="products"
  [editSettings]="{ allowEditing: true, allowAdding: true, mode: 'Dialog' }"
>
  <e-columns>
    <e-column field="name" headerText="Name"></e-column>
  </e-columns>
</ejs-grid>
```

## 49: How do you apply a Syncfusion theme to an Angular app?

Install the theme package that matches the look you want, such as `@syncfusion/ej2-material3-theme` for Material 3 or `@syncfusion/ej2-bootstrap5-theme` for Bootstrap 5. Then import its stylesheet once in your global styles. The official docs show the Material 3 import like this.

```css
@import "@syncfusion/ej2-material3-theme/styles/material3.css";
```

## 50: What is Theme Studio?

Theme Studio is a visual tool in the Syncfusion docs and site that lets you change colors, fonts and sizes of an existing theme. You export the result as CSS or SCSS, and you can import an earlier settings file to continue editing. It saves time when a brand palette differs from the default theme.

# Moderate Questions (51-100)

## 51: What is DataManager in Syncfusion?

`DataManager` from `@syncfusion/ej2-data` is the data layer that the grid and other controls use to read and write data. You give it a local array or a remote `url` and an `adaptor`. It runs the query you build, such as filtering, sorting and paging, against the source. Pass the instance to a control's `dataSource` input.

```ts
import { DataManager } from "@syncfusion/ej2-data";

export const ordersData = new DataManager({
  json: [{ orderId: 1, customer: "Vinet" }],
});
```

## 52: How do you bind a grid to an OData V4 service?

Create a `DataManager` with the service `url` and an `ODataV4Adaptor`. The grid sends `$filter`, `$orderby`, `$skip`, `$top` and `$count` to the server, so the server does the work. Set `requiresCount` on the query so the grid gets the total row count for paging.

```ts
import { Component } from "@angular/core";
import { DataManager, ODataV4Adaptor, Query } from "@syncfusion/ej2-data";
import {
  GridComponent,
  PageService,
  SortService,
} from "@syncfusion/ej2-angular-grids";

@Component({
  selector: "app-orders",
  imports: [GridComponent],
  providers: [PageService, SortService],
  templateUrl: "./orders.html",
})
export class OrdersComponent {
  orders = new DataManager({
    url: "https://example.com/odata/Orders",
    adaptor: new ODataV4Adaptor(),
  });
  query = new Query().requiresCount();
}
```

## 53: When would you pick WebApiAdaptor, UrlAdaptor or JsonAdaptor?

`WebApiAdaptor` talks to an ASP.NET Web API endpoint and expects the response shape that Syncfusion defines for it. `UrlAdaptor` sends the query to a plain URL endpoint. `JsonAdaptor` works with an array of objects that is already loaded in the browser, so it runs the query on the client. Pick the adaptor that matches the response shape of your backend.

## 54: How do you build a query with Query in ej2-data?

Create a `Query` and chain the methods you need, such as `where`, `sortBy`, `search`, `group`, `take` and `skip`. `requiresCount()` asks for the total record count. Pass the query as the `query` input of the grid or run it through a `DataManager`. Each call adds one operation to the query in order.

```ts
import { Query } from "@syncfusion/ej2-data";

const query = new Query()
  .where("price", "greaterThan", 20)
  .sortBy("name", "ascending")
  .take(10)
  .requiresCount();
```

## 55: How do you use a custom server with the Syncfusion DataManager?

Use `CustomDataAdaptor` when your data does not fit the built-in adaptors. You write a class that extends it and implements the read and write logic against the `Query` object that the grid sends. The grid still gets the same query object, so the logic only changes in one place.

## 56: What is RemoteSaveAdaptor used for?

`RemoteSaveAdaptor` sends insert, update and delete requests to a server when the user edits data in a grid. It works together with a `DataManager` that reads from the same endpoint. Use it when you want the grid editing UI but your backend owns the save logic.

## 57: How do you connect grid editing to a DataManager?

Give the grid a `DataManager` as its `dataSource`, and set `editSettings` with `allowEditing`, `allowAdding` and `allowDeleting`. The grid calls the adaptor's insert, update and remove methods after each change. Handle `actionFailure` to show server errors to the user.

## 58: How do you use a custom template in a grid column?

You can bind a template to the column with a property binding, `[template]="statusTemplate"`, where `statusTemplate` is an `ng-template` reference in the same component. You can also nest an `ng-template` whose reference name is exactly `template` inside `e-column`. Both forms work, because the `ColumnDirective` declares `template` as an input and also reads a nested template through a content query named `template`. The template receives the row data through `let-data`.

```html
<ejs-grid [dataSource]="orders">
  <e-columns>
    <e-column
      field="status"
      headerText="Status"
      [template]="statusTemplate"
    ></e-column>
  </e-columns>
</ejs-grid>

<ng-template #statusTemplate let-data>
  <span class="badge">{{ data.status }}</span>
</ng-template>
```

## 59: How do you create a custom editor for one column?

Set `editType` on the column to one of the built-in edit types: `defaultEdit`, `dropDownEdit`, `booleanEdit`, `datePickerEdit`, `dateTimePickerEdit` or `numericEdit`. For full control, supply `editTemplate`, either as a nested `<ng-template #editTemplate let-data>` inside `e-column` or with `[editTemplate]="ref"`. Pair the column with `validationRules` to block bad values before they save.

## 60: How do you validate values when the user edits a grid cell?

Add `validationRules` to the column. The rules follow the Syncfusion form validator rule names, such as `required`, and they are checked before the cell saves. If a rule fails, the grid shows an error tip and does not save the change.

```html
<e-column
  field="price"
  headerText="Price"
  [validationRules]="{ required: true }"
></e-column>
```

## 61: How do you show related lookup values in a grid column?

Use `ForeignKeyService` in `providers`, and set `foreignKeyField` and `foreignKeyValue` on the column together with `dataSource` on the column. The grid shows the text from the related table instead of the raw key. It is a good fit for category names and customer names.

## 62: How do you add a summary row with totals to a grid?

Add `AggregateService` to `providers` and describe the totals in the `aggregates` input. Each aggregate has a `columns` list with a `type`, such as `Sum`, `Average`, `Count`, `Min` or `Max`, and a `footerTemplate` that formats the value.

```html
<ejs-grid [dataSource]="orders" [aggregates]="aggregates">
  <e-columns>
    <e-column field="freight" headerText="Freight" format="C2"></e-column>
  </e-columns>
</ejs-grid>
```

```ts
aggregates = [
  {
    columns: [
      {
        type: "Sum",
        field: "freight",
        format: "C2",
        footerTemplate: "Total: ${Sum}",
      },
    ],
  },
];
```

## 63: How do you show details under a grid row?

Add `DetailRowService` to `providers` and give the grid a `detailTemplate`. You can nest `<ng-template #detailTemplate let-data>` inside `ejs-grid`, or bind it with `[detailTemplate]="ref"`. The grid draws an expand button on each row, and the template renders below the row. Use it for order lines, comments or other child data.

## 64: How do you add a custom right-click menu to the grid?

Set `contextMenuItems` to the items you want, add `ContextMenuService` to `providers`, and handle the `contextMenuClick` output. The built-in items include copy and export entries, and custom items use the `text` and `target` fields. The menu opens when the user right-clicks a row or a column header.

## 65: How do you add the column menu to each column header?

Set `showColumnMenu` to `true` on the grid, and add `ColumnMenuService` to `providers`. The menu gives sort, filter, group and column chooser options. Use `columnMenuItems` to choose which items appear.

## 66: How do you turn on virtual scrolling for a big grid?

Set `enableVirtualization` to `true` and add `VirtualScrollService` to `providers`. The grid only renders the rows that are visible and loads the rest as the user scrolls. Give the grid a fixed `height` so the scroll area has a size.

```html
<ejs-grid
  [dataSource]="rows"
  [enableVirtualization]="true"
  height="400"
  [rowHeight]="32"
>
  <e-columns>
    <e-column field="id" headerText="ID"></e-column>
  </e-columns>
</ejs-grid>
```

## 67: How is infinite scrolling different from virtual scrolling?

Infinite scrolling loads the next batch of rows from the data source when the user reaches the bottom, and the rows stay in the grid. Virtual scrolling keeps a fixed number of rendered rows and moves them as the user scrolls. Enable infinite scrolling with `enableInfiniteScrolling` and add `InfiniteScrollService`. Use it for feeds and logs where users read down a long list.

## 68: How do you let users drag rows to reorder them?

Set `allowRowDragAndDrop` to `true` and add `RowDDService` to `providers`. Users drag a row by its handle and drop it at a new position. Handle the `rowDrop` output to save the new order.

## 69: How do you allow column resizing and reordering?

Set `allowResizing` and `allowReordering` to `true` on the grid. Add `ResizeService` and `ReorderService` to `providers`. Users can then drag column borders to resize and drag headers to move columns.

## 70: How do you keep the grid state after a page reload?

Set `enablePersistence` to `true` on the grid. The grid stores its paging, sorting, filtering and column state in local storage under an id, and restores it on the next load. Give each grid a unique `id` so their states do not clash.

## 71: How do you bind events to the Syncfusion scheduler?

Set `eventSettings` with a `dataSource` array and a `fields` map that names the id, subject, start and end properties. The scheduler draws each event in the current view. Use the `actionComplete` output to save changes after the user drags or edits an event.

```ts
import { Component } from "@angular/core";
import { ScheduleComponent } from "@syncfusion/ej2-angular-schedule";

@Component({
  selector: "app-planner",
  imports: [ScheduleComponent],
  templateUrl: "./planner.html",
})
export class PlannerComponent {
  currentView = "Week";
  eventSettings = {
    dataSource: [
      {
        Id: 1,
        Subject: "Team sync",
        StartTime: new Date(2027, 0, 4, 9),
        EndTime: new Date(2027, 0, 4, 10),
      },
    ],
    fields: {
      id: "Id",
      subject: { name: "Subject" },
      startTime: { name: "StartTime" },
      endTime: { name: "EndTime" },
    },
  };
}
```

## 72: How do you choose the initial view of the scheduler?

Set `currentView` to one of the view names, such as `Day`, `Week`, `WorkWeek`, `Month`, `Year` or `Agenda`. You can change it at runtime from code, and the scheduler redraws the events for that range. Set `startHour` and `endHour` to limit the visible hours in day and week views.

## 73: How do you customize the cells of the scheduler?

Define a `cellTemplate` to change what each time slot shows. Nest `<ng-template #cellTemplate let-data>` inside `ejs-schedule`, or bind a template reference with `[cellTemplate]="ref"`. The same two forms work for `cellHeaderTemplate`, `dateHeaderTemplate` and `editorTemplate`, which replaces the default event editor with your own form.

## 74: How do you add drag and drop and resizing to scheduler events?

Set `allowDragAndDrop` and `allowResizing` to `true` on `ejs-schedule`. Users can then move events to a new time slot and stretch them to change the duration. Listen to the scheduler's action events to save the new times.

## 75: How do you build a basic Syncfusion chart with data?

Use `ejs-chart` with a `dataSource` array and the axes you need, then add series to show the data. Set `primaryXAxis` and `primaryYAxis` for the axis types, and set `enableAnimation` to control animation. The chart package is `@syncfusion/ej2-angular-charts`.

```ts
import { Component } from "@angular/core";
import { ChartComponent } from "@syncfusion/ej2-angular-charts";

@Component({
  selector: "app-sales-chart",
  imports: [ChartComponent],
  templateUrl: "./sales-chart.html",
})
export class SalesChartComponent {
  sales = [
    { month: "Jan", revenue: 12000 },
    { month: "Feb", revenue: 15400 },
  ];
  primaryXAxis = { valueType: "Category" };
}
```

## 76: How do you choose between Material 3, Bootstrap 5, Fluent and Tailwind themes?

Pick the theme that matches your design system, because the theme packages change colors, spacing and component shapes. Material 3 suits Material-style apps, Bootstrap 5 suits teams that already use Bootstrap, Fluent suits Microsoft-style products, and Tailwind suits apps that already use Tailwind utility classes. Install only one base theme, because the component styles from two themes conflict.

## 77: How do you turn on a dark theme?

Check the theme docs for your version before you pick a file. The `@syncfusion/ej2-material3-theme` 36.1.30 package does not ship a `material3-dark.css` file, so do not load a dark file by that name. Use the dark mode switch that the docs describe for your theme, and keep one base theme loaded so the component styles do not conflict.

## 78: How do you import only the styles for one component?

Syncfusion theme packages split their styles per component, so you can import just the components you use and keep the CSS small. The docs show the form `@import "@syncfusion/ej2-<theme-name>-theme/styles/<component-name>/index.css";`. This works well when you need only a grid and a date picker in a large app.

```css
@import "@syncfusion/ej2-material3-theme/styles/grid/index.css";
```

## 79: What are CSS variables in Syncfusion themes, and why do they help?

Syncfusion themes expose their colors, fonts and sizes as CSS variables, so you can change a value at one place and every matching component picks it up. This makes brand colors easy to apply without a full Sass build. Use Theme Studio or the CSS variables docs to find the names that your theme version exposes.

## 80: How do you keep Angular change detection in sync with a grid?

Syncfusion components watch their inputs, so update the data by assigning a new array to `dataSource` rather than changing items in place. With signals, pass the signal value into the binding, for example `[dataSource]="rows()"`. After a change that the grid does not see, call `refresh()` on the grid through a `@ViewChild` reference.

```ts
import { Component, ViewChild, signal } from "@angular/core";
import { GridComponent } from "@syncfusion/ej2-angular-grids";

@Component({
  selector: "app-live-grid",
  imports: [GridComponent],
  templateUrl: "./live-grid.html",
})
export class LiveGridComponent {
  @ViewChild(GridComponent) grid?: GridComponent;
  rows = signal([{ id: 1, status: "Open" }]);

  replaceRows(): void {
    this.rows.set([{ id: 1, status: "Closed" }]);
    this.grid?.refresh();
  }
}
```

## 81: When should you call refresh on a Syncfusion grid?

Call `refresh()` when you change the data or the layout in a way that the grid does not track by itself, such as mutating row objects in place or changing a column property from code. For normal input changes, Angular bindings already update the grid. Avoid calling `refresh()` in loops, because each call re-renders the visible rows.

## 82: What is immutable mode in the grid?

Set `enableImmutableMode` to `true` when you want the grid to treat each row as a new value. The grid then updates only the rows that changed, which helps large tables and works well with signal-based state. It also makes it safer to share data objects between components.

## 83: How do you reduce DOM size in a large grid?

Turn on `enableDomVirtualization` for rows and `enableColumnVirtualization` for columns, and set a fixed grid height. The grid then keeps only the visible cells in the DOM. Keep column templates light, because each template adds DOM nodes for every rendered row.

## 84: How do you show a currency symbol for numbers in a grid?

Set `currencyCode` on the grid or use a column `format` such as `C2`. The `currencyCode` input tells the grid which currency symbol to use for currency formats. Keep the currency code as an ISO value such as `EUR` or `USD`.

```html
<ejs-grid [dataSource]="invoices" currencyCode="EUR">
  <e-columns>
    <e-column field="total" headerText="Total" format="C2"></e-column>
  </e-columns>
</ejs-grid>
```

## 85: How does the grid protect against unsafe HTML in cells?

The grid has an `enableHtmlSanitizer` input, which cleans HTML before it writes to cells. Keep the sanitizer on when cell values come from users or from an API. Do not disable it just to render markup, and use templates for rich cell content instead.

## 86: How does keyboard navigation work in the grid?

Keep the `allowKeyboard` input on so users can move between cells with the arrow keys. The `enableHeaderFocus` input lets keyboard focus land on column headers too. Test both with a screen reader, because the focus order follows the DOM order of your columns.

## 87: How do you make the Syncfusion grid accessible?

Give every column a clear `headerText`, keep color contrast high in the chosen theme, and use the built-in keyboard support. Add visible labels to filter and search inputs and avoid hiding important state only in color. Check the grid with a screen reader, because some custom templates need extra ARIA attributes.

## 88: How do you show a total record count below a grid?

Use `pageSettings` with paging enabled, and read the total from the grid after data loads. For remote data, return the count from the server and set `requiresCount` on the query. The count is what the pager uses to build its page links.

## 89: How do you pick a chart type for a set of values?

Use line charts for trends over time, column or bar charts to compare categories, and pie or donut charts through `ejs-accumulationchart` for a few parts of one whole. Avoid pie charts with many slices, because the eye cannot compare them well. Choose the chart type before you style it.

## 90: How do you export a chart image?

Set `allowExport` and `enableExport` on the chart so users can export it. Check the chart docs for the formats your version supports. Turn export off on charts that the user should not copy, for example when the data is private.

## 91: How do you allow a user to pick several values from a long list?

Use `ejs-multiselect` with `dataSource` and `fields`, and turn on the filter so users can type to narrow the list. For a hierarchy, use `ejs-dropdowntree` instead. For very long lists, load items from the server as the user types, rather than sending all items to the page.

## 92: What does the recurrence editor do in the scheduler?

`ejs-recurrenceeditor` is a standalone control from `@syncfusion/ej2-angular-schedule`. It lets users set repeat rules such as daily, weekly or monthly, with an end date or count. You can use it on its own or inside your own event editor, and the rule it produces follows the iCalendar recurrence format.

## 93: How do you use the scheduler for a read-only calendar?

Turn off `allowDragAndDrop`, `allowResizing` and inline editing, and set the `eventSettings` to a read-only data set. Keep the views you need, such as `Month` or `Agenda`. This works well for a team calendar that people only read.

## 94: How do you decide between the grid and a plain HTML table?

Use the grid when users need sorting, paging, filtering, editing or export on a large data set. A plain table is enough for a short list that never changes or has no interaction. The grid adds bundle size and styling work, so do not use it for a few static rows.

## 95: What is the difference between the grid and the pager components?

The grid includes its own pager when paging is on. The standalone `ejs-pager` lets you paginate any data source, such as a custom list or a set of cards, and it does not need a table. Use the standalone pager when the grid is not the right component for the view.

## 96: How do you keep Syncfusion components consistent across an app?

Keep all Syncfusion packages on the same release line, set one theme for the app, and share the global `registerLicense` call. Put common settings, such as locale and default `format` values, in one service or constant. Consistent settings prevent a dark date picker next to a light grid, for example.

## 97: How do you test a component that uses a Syncfusion grid?

Import the Syncfusion module or components into your test bed, then query the rendered DOM for the grid class names or the component instance through `ViewChild`. Stub remote data with a fake `DataManager` or a local array. Check the output of user actions, such as clicks on a button, rather than the internal grid state.

## 98: How do you handle a grid event that fires on every change?

Keep the handler short and avoid heavy work inside it. Debounce the save call or move the save to an explicit button. Check the `requestType` field in the event argument, so you run logic only for the action you need.

## 99: How do you change the data in the grid after a user adds a row?

Use the grid's `actionComplete` output and check the `requestType` field for the action that finished. Then update your own array with the new record, and assign it back to `dataSource`. This keeps your app state and the grid in step.

## 100: How do you decide when to use a server-side grid instead of client-side data?

Use client-side data when the row count is small, such as a few thousand rows, because the grid handles sorting and filtering in the browser. Use server-side data with `DataManager` and an OData or custom adaptor when the table has hundreds of thousands of rows or when the data is secured. The trade-off is more API work and more latency on each interaction.

# Advanced Questions (101-150)

## 101: How does an ej2-angular wrapper connect to the underlying ej2 control?

Each Angular component extends `ComponentBase` from `@syncfusion/ej2-angular-base`. On init, the wrapper creates the ej2 control, such as `Grid`, and copies Angular input values into its model. Output bindings subscribe to the control's events and turn them into Angular events. When an input changes, the wrapper calls the control's setter so the DOM updates without a full re-render.

## 102: What is the role of the ej2-base Component class?

`Component` from `@syncfusion/ej2-base` is the base class for every ej2 control. It handles the model, the property change notifications, event binding and the destroy lifecycle. Because all controls share this base, features such as persistence, localization and RTL work the same way across the suite.

## 103: Why does a Syncfusion control fail during server-side rendering?

Syncfusion controls read and write the DOM and the window object while they initialize, and the server does not have either one. Render these components only in the browser. Guard the code with `isPlatformBrowser` from `@angular/common`, or defer the control until the client takes over. Put the import of `registerLicense` in a browser-only path too.

```ts
import { Component, PLATFORM_ID, inject } from "@angular/core";
import { isPlatformBrowser } from "@angular/common";

@Component({
  selector: "app-chart-host",
  templateUrl: "./chart-host.html",
})
export class ChartHostComponent {
  readonly showChart = isPlatformBrowser(inject(PLATFORM_ID));
}
```

## 104: How do you use the grid in a zoneless Angular app?

Syncfusion inputs trigger updates through Angular bindings, so a zoneless app still works when data changes come through signals or explicit `markForCheck` calls. The grid's own events run outside the Angular zone in some paths. When an event handler changes state the template reads, update it with a signal or call `ChangeDetectorRef.markForCheck()` so the view refreshes.

## 105: How do you tree-shake Syncfusion packages to reduce bundle size?

Import only the component classes and the services you use. The packages declare `sideEffects: false` and expose ES module entry points, so a bundler can drop unused code. Avoid importing `GridAllModule` or whole-suite barrels, because they pull in every service and component.

## 106: What does the Syncfusion package exports map tell you?

The grid package has an `exports` field that points the root import to an ES module file and to type declarations. Modern bundlers use that map to pick the right file. If your build tool does not support `exports`, you may see import errors, so update the tool before you work around the map.

## 107: Why must all Syncfusion packages use matching versions?

The wrapper packages, the core ej2 packages and the data layer depend on each other through version ranges, such as `~36.1.28` for `ej2-base`. Mixed versions can break event names, input names or internal APIs. Upgrade all `@syncfusion/*` packages together, using the same release line in `package.json`.

## 108: How do you upgrade Syncfusion packages to a new major release?

Read the release notes and the upgrade guide for each major line you skip. Update all `@syncfusion/*` packages to the same version, then run the build and the tests. Check renamed inputs, removed events and theme class names, since those are the usual breaking changes. Upgrade one major line at a time when you are many versions behind.

## 109: What Angular versions does Syncfusion support?

The installation guide says Syncfusion supports the latest official Angular release and the versions that are in long-term support. The docs name Angular 20, 21 and 22 at the time of writing, so check the page before you rely on that list. Older Angular releases may need older Syncfusion lines, and the compatibility page lists the minimum version for each Angular release, so check it before you upgrade Angular and Syncfusion together.

## 110: How do you handle a Syncfusion license error in production?

Check that `registerLicense` runs before the first component renders, and that the key matches the product and version you installed. A missing or invalid key shows a banner or console message on the page. Store the key in your build or secret config so each environment gets the right key without editing code.

## 111: How do you protect a grid that loads data from a server from injection through query strings?

Validate every filter, sort and page parameter on the server, and do not pass raw query values into SQL or a search index. The `DataManager` adaptor sends the query as structured parameters, so your server must map them to safe operations. Limit the page size and the number of allowed sort fields on the server, so one request cannot read the whole table.

## 112: How do you keep a grid secure when it shows user-generated HTML?

Keep `enableHtmlSanitizer` on, so the grid strips unsafe script and event attributes before it writes cell values. Sanitize the same content on the server when you store it. Use templates with Angular bindings for any markup you control, because Angular escapes text inside templates by default.

## 113: How do you protect API keys for Syncfusion features that call external services?

Do not put secret keys in browser code. Route calls through your own backend, which holds the secret and forwards only the approved requests. The license key is the one value that goes in the client, and it is meant to be public. Keep other keys, such as map or export service keys, on the server side.

## 114: How do you debug a grid that shows no rows?

Check that `dataSource` is an array or a `DataManager` that has data, and that each `field` matches a property name exactly, including case. Check that the required services are in `providers`, and that the paging or filter query does not hide all rows. Log the value you pass to `dataSource` before the grid renders.

## 115: How do you debug a template that does not render inside a grid?

First check which form you used. A nested template works only when its reference name matches the property the grid reads: `#template` for a column's `template`, `#editTemplate` for `editTemplate`, and `#detailTemplate` for `detailTemplate`. With a property binding, check that the bound reference exists in the component and is defined when the grid initializes. Log the `let-data` value to confirm the field names.

## 116: What causes a Syncfusion control to render at the wrong size?

Most size problems come from a parent element with no height, a hidden container at init, or a CSS rule that sets the grid width to zero. Set an explicit `width` and `height`, and call `refresh()` or the control's resize method after a tab or dialog opens. Charts and grids measure their container when they render, so hidden tabs need a refresh when shown.

## 117: How do you measure and reduce grid render time?

Turn on virtualization for large sets, keep cell templates simple, and avoid recomputing data inside templates. Use `enableImmutableMode` so only changed rows redraw. Profile with the browser performance tab, because the cost usually comes from many template bindings and not from the grid engine itself.

## 118: How do you choose between client-side and server-side paging for a big table?

Client-side paging works when the full data set fits in browser memory and loads fast. Server-side paging keeps memory low and suits tables with hundreds of thousands of rows, but each action becomes a request. Set `requiresCount` on the server query so the pager knows the total, and handle request errors with `actionFailure`.

## 119: How do you test grid behavior with a DataManager in unit tests?

Create a `DataManager` with a local `json` array in the test, and pass it as the `dataSource`. Trigger a sort or filter through the public API, then wait for the grid to finish its action before you assert the result. Replace remote adaptors with local data so the tests do not depend on a network.

## 120: How do you handle Syncfusion events in an OnPush component?

OnPush components skip checks unless an input or an event marks them dirty. Syncfusion events run through Angular outputs, so a handler that changes a bound property will update the view. If a change comes from a timer or a third-party callback, call `markForCheck()` or update a signal the template reads.

## 121: What is the cost of putting a Syncfusion control inside a list of many items?

Each control creates its own DOM, event listeners and internal model, so a list of hundreds of grids or charts is slow. Use one control with a data source for each group, or use a virtual list. Destroy controls that leave the screen, because Syncfusion controls keep listeners until they are destroyed.

## 122: How do you migrate from the older ej-style NgModule imports to standalone imports?

Replace `GridModule` or `ChartModule` imports with the component and directive classes you use, such as `GridComponent` and `ColumnDirective`. Move each service into the component's `providers` list. Keep `GridAllModule` only during the transition, because it hides which services you really need.

## 123: How do you lazy load a Syncfusion feature in an Angular route?

Put the component that uses the Syncfusion control in a lazy route with `loadComponent`. Angular then loads the Syncfusion code only when the user opens that route. This keeps the first page small, especially when the app has a grid and a chart on different pages.

```ts
import { Routes } from "@angular/router";

export const routes: Routes = [
  {
    path: "orders",
    loadComponent: () =>
      import("./orders/orders.component").then((m) => m.OrdersComponent),
  },
];
```

## 124: How do you support multiple themes in one app?

Load one theme stylesheet per theme and switch them with a class or a link swap at runtime. Keep the switch in one service so every Syncfusion control changes together. Check the theme docs for the dark mode switch in your version, because the 36.1.30 Material 3 package does not ship a separate dark stylesheet file.

## 125: What is a good strategy for a large app that uses many Syncfusion controls?

Standardize on one release line, one theme and one locale setup. Import only the controls you need in each lazy feature, and keep shared settings in a service. Review license scope and bundle size on every upgrade, and test the grid, scheduler and charts in the browsers your users run.

## 126: How do you export a grid to PDF, and what should you check first?

Add `PdfExportService` to `providers`, set `allowPdfExport` to `true`, and call `pdfExport()` on the grid, or use the `'PdfExport'` toolbar item. Check that the columns and the data you export are the ones users see, because the export follows the current view. Test the output with long text, since PDF cells cut or wrap text differently from the screen.

## 127: How do you build an audit trail of grid edits?

Listen to `actionComplete` and read `requestType` from the event argument. Record the action, the primary key and the changed values in your own log, and send that log to the server. Do not depend on the grid alone for audit data, because the grid holds only the current view of the data.

## 128: How do you give each customer its own brand colors in one app?

Load the base theme once, then set brand values through the theme's CSS variables on a container element that wraps each tenant's screens. The controls inside pick up the new values without a second stylesheet. Test contrast for each palette, because a valid brand color can still fail accessibility rules on a grid header.

## 129: How do you let a grid keep working offline?

Create the `DataManager` with `offline: true`, which loads the data into the browser and runs queries locally. Save edits to local storage or IndexedDB, then sync them when the network returns. Plan for conflicts, because the server copy can change while the user works offline.

## 130: How do you show a grouped table that loads its groups on demand?

Add `LazyLoadGroupService` to `providers` and set `allowGrouping` with `groupSettings`. The grid asks the data source for the rows of a group only when the user expands it. This is useful when the groups hold many rows and most of them stay closed.

## 131: How do you show master-detail rows where each parent row has its own child grid?

Use the `childGrid` input on the parent grid, and pass the child grid's settings and columns. Each parent row then expands to show its own child rows. For simple detail views, `detailTemplate` with `DetailRowService` is lighter, because it gives you full control over the layout.

## 132: How do you run a custom sort order on a column?

Set `sortComparer` on the column to a function that receives both values and returns a negative, zero or positive number. Use it when the default alphabetical or numeric sort is wrong, such as sorting a priority column of `High`, `Medium` and `Low`. Keep the comparer fast, because the grid calls it many times during a sort.

```html
<e-column
  field="priority"
  headerText="Priority"
  [sortComparer]="comparePriority"
></e-column>
```

```ts
private readonly rank: Record<string, number> = { High: 0, Medium: 1, Low: 2 };

comparePriority = (a: string, b: string): number => this.rank[a] - this.rank[b];
```

## 133: How do you change how a column value looks without changing the data?

Set `formatter` on the column to a function that returns the text or HTML to show, and keep the stored value unchanged. This works for display rules such as showing `Yes` for `true`. Use a template instead when you need buttons or other interactive elements.

## 134: How do you save many grid edits at once instead of row by row?

Set `mode` to `Batch` in `editSettings`, which keeps changes in the grid until the user clicks the Update button. Handle `beforeBatchSave` to check or change the pending changes, and `batchAdd`, `batchDelete` and `batchCancel` for the matching actions. Batch mode fits forms where users edit many rows and then save once.

## 135: How do you make the grid show dates and times correctly across time zones?

Store dates as UTC in the API, and convert them to the user's local time only for display. Set the column `type` to `date` or `dateTime` so the grid parses the value as a date and does not sort it as text. Check the `format` string against the user's locale, because the same pattern can read differently in different countries.

## 136: How do you render a chart with a very large number of points?

Turn on `enableCanvas` so the chart draws on a canvas instead of SVG, and use the `boostSettings` input to speed up large line and scatter series. Reduce the point count with sampling on the server for views that are too dense to read. Test the chart in the lowest-power device you support.

## 137: How do you make a Syncfusion chart accessible?

Set the `accessibility` input to describe the chart and its series for screen readers. Give each chart a clear `title` and `description`, and do not rely on color alone to tell series apart. Provide the same numbers in a table nearby for users who cannot read the chart.

## 138: Should you store rich text from the Syncfusion editor as HTML?

Storing HTML is the simplest option, because the editor returns HTML and you can display it again without a converter. The cost is that HTML from users can contain unsafe markup, so sanitize it on the server before you store or render it. If you need search or other formats, convert the HTML to plain text or a structured model at save time.

## 139: How do you keep the Syncfusion license key out of the public repository?

Read the key from a build-time environment variable or a secret manager, and call `registerLicense` with that value during startup. The key still reaches the browser, because the check runs there, so treat it as a value that can be read by users. Never commit a file that holds a key, and rotate the key if it leaks.

## 140: How do you find out which Syncfusion packages change your bundle size?

Run `ng build --stats-json` and inspect the output with a bundle viewer, then look for the Syncfusion modules that are larger than you expect. Check that each `@syncfusion/*` package still has `sideEffects: false` in its `package.json`, because a package that does not declare it cannot be tree-shaken. Most large bundles come from importing a whole module, such as `GridAllModule`, instead of the services you use.

## 141: How do you convert a plain HTML table into a Syncfusion grid with minimal risk?

Keep the same data source and map each table column to an `e-column` with the same `field` and header text. Add features one at a time, such as sorting, then paging, then filtering, and test each change. This keeps the old behavior easy to compare with the new grid.

## 142: What is the difference between ejs-documenteditor and ejs-documenteditorcontainer?

`DocumentEditorComponent`, with the selector `ejs-documenteditor`, renders the editing surface only. `DocumentEditorContainerComponent`, with the selector `ejs-documenteditorcontainer`, wraps the editor with a toolbar and an optional properties pane. Both come from `@syncfusion/ej2-angular-documenteditor`. Use the container for a full editing screen, and the bare component for an embedded view.

```html
<ejs-documenteditorcontainer
  [enableToolbar]="true"
  [showPropertiesPane]="false"
></ejs-documenteditorcontainer>
```

## 143: How do you handle a grid with many columns on a small screen?

Use `enableAdaptiveUI` to switch the grid to a layout that suits phones, and use `hideAtMedia` on less important columns. Freeze the key column with `frozenColumns` so users keep their place while they scroll sideways. Test the grid at the smallest width you support.

## 144: How do you export the document from the Document Editor?

Call `save(fileName, formatType)` to download the file, or `saveAsBlob(formatType)` to get a `Promise<Blob>` that you can upload. `exportAsPdf(fileName)` writes a PDF, and `print()` opens the print dialog. The format values in the typings include `Docx`, `Txt` and `Sfdt`.

```ts
import { Component, ViewChild } from "@angular/core";
import { DocumentEditorComponent } from "@syncfusion/ej2-angular-documenteditor";

@Component({
  selector: "app-contract",
  imports: [DocumentEditorComponent],
  templateUrl: "./contract.html",
})
export class ContractComponent {
  @ViewChild(DocumentEditorComponent) editor?: DocumentEditorComponent;

  async upload(): Promise<void> {
    const blob = await this.editor?.saveAsBlob("Docx");
    // send blob to your API
  }
}
```

## 145: How do you keep the scheduler's time zone and week start right for each user?

Store event times in UTC, and convert them to the user's time zone before you bind them to `eventSettings`. Set `firstDayOfWeek` on the scheduler if you need a week that does not start on Sunday. Test daylight saving changes, because events that fall in the gap can shift by an hour.

## 146: What is the first thing to check when a Syncfusion control looks unstyled after an upgrade?

Check that the theme package version matches the component package version, and that the stylesheet is still imported in the global styles. Many unstyled-control bugs come from an old theme file that no longer matches the new component class names. Clear the build cache and rebuild after any theme change.

## 147: How do you load and save a document in SFDT format?

SFDT is the Syncfusion document text format, a JSON representation of the document. Call `serialize()` to get the SFDT string for storage, and `open(sfdt)` to load one. `open` also accepts a `Blob` or a `File`, and `openAsync` returns a promise when you need to wait for the load to finish.

```ts
import { Component, ViewChild } from "@angular/core";
import { DocumentEditorComponent } from "@syncfusion/ej2-angular-documenteditor";

@Component({
  selector: "app-contract",
  imports: [DocumentEditorComponent],
  templateUrl: "./contract.html",
})
export class ContractComponent {
  @ViewChild(DocumentEditorComponent) editor?: DocumentEditorComponent;

  save(): string | undefined {
    return this.editor?.serialize();
  }

  load(sfdt: string): void {
    this.editor?.open(sfdt);
  }
}
```

## 148: How does the Document Editor use a server for DOCX files?

The editor reads files in the browser when client-side import is enabled in `documentEditorSettings`. Otherwise, DOCX parsing and other document services run on a server at `serviceUrl`. The `serverActionSettings` object maps each server action, such as `import`, `spellCheck` or `restrictEditing`, to a server endpoint. The npm package contains only the client, so you must host the matching web service yourself.

```html
<ejs-documenteditor [serviceUrl]="serviceUrl"></ejs-documenteditor>
```

## 149: How do you find duplicate Syncfusion package versions in a project?

Run `npm ls @syncfusion/ej2-base` to list every copy of the core package and the path that pulls it in. Two different versions mean a mismatch that can break events and inputs. Fix it by pinning all `@syncfusion/*` packages to one release line, then run `npm ls` again to confirm one version.

## 150: How do you customize the Document Editor toolbar?

Use `ejs-documenteditorcontainer` and set `enableToolbar` to control whether the toolbar shows. The `toolbarItems` input takes built-in toolbar item values or custom item objects, which the container type calls `CustomToolbarItemModel`. Check the typings for your version before you rely on a specific item name.
