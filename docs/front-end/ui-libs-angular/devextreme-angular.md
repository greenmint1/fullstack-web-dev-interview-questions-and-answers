# DevExtreme Angular Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 questions on DevExtreme for Angular: 50 easy, 50 moderate and 50 advanced. The answers target devextreme-angular 26.2.3, which pairs with the devextreme 26.2.3 core package. The Angular peer dependency is 21.0.0 or later.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is DevExtreme, and what does devextreme-angular add to it?](#1-what-is-devextreme-and-what-does-devextreme-angular-add-to-it)
- [2: Which packages do you install to use DevExtreme in an Angular app?](#2-which-packages-do-you-install-to-use-devextreme-in-an-angular-app)
- [3: Which Angular versions does devextreme-angular 26.2 support?](#3-which-angular-versions-does-devextreme-angular-262-support)
- [4: How do you use a DevExtreme component in a standalone Angular component?](#4-how-do-you-use-a-devextreme-component-in-a-standalone-angular-component)
- [5: What is the DxDataGridModule for, and when do you use it?](#5-what-is-the-dxdatagridmodule-for-and-when-do-you-use-it)
- [6: What is the HTML tag name of the DataGrid component?](#6-what-is-the-html-tag-name-of-the-datagrid-component)
- [7: What is the difference between dxi- and dxo- tags in DevExtreme Angular templates?](#7-what-is-the-difference-between-dxi--and-dxo--tags-in-devextreme-angular-templates)
- [8: How do you add the DevExtreme theme CSS to an Angular project?](#8-how-do-you-add-the-devextreme-theme-css-to-an-angular-project)
- [9: How do you bind an array of objects to a DataGrid?](#9-how-do-you-bind-an-array-of-objects-to-a-datagrid)
- [10: Why does the DataGrid need keyExpr?](#10-why-does-the-datagrid-need-keyexpr)
- [11: How do you define columns in a DataGrid?](#11-how-do-you-define-columns-in-a-datagrid)
- [12: How do you turn on sorting, filtering and paging in a DataGrid?](#12-how-do-you-turn-on-sorting-filtering-and-paging-in-a-datagrid)
- [13: What does the searchPanel option do?](#13-what-does-the-searchpanel-option-do)
- [14: How do you handle a DataGrid event in Angular?](#14-how-do-you-handle-a-datagrid-event-in-angular)
- [15: What is the *dxTemplate directive?](#15-what-is-the-dxtemplate-directive)
- [16: How do you render a cell with a custom Angular component?](#16-how-do-you-render-a-cell-with-a-custom-angular-component)
- [17: How do you add a TreeList to an Angular page?](#17-how-do-you-add-a-treelist-to-an-angular-page)
- [18: What is a PivotGrid used for?](#18-what-is-a-pivotgrid-used-for)
- [19: How do you create a Scheduler with a week view?](#19-how-do-you-create-a-scheduler-with-a-week-view)
- [20: How do you build a form with DevExtreme Angular?](#20-how-do-you-build-a-form-with-devextreme-angular)
- [21: How do you show a Popup and control its visibility?](#21-how-do-you-show-a-popup-and-control-its-visibility)
- [22: How do you draw a basic chart with dx-chart?](#22-how-do-you-draw-a-basic-chart-with-dx-chart)
- [23: What does the chart title and legend look like in markup?](#23-what-does-the-chart-title-and-legend-look-like-in-markup)
- [24: What is the DevExtreme license key, and what does it do?](#24-what-is-the-devextreme-license-key-and-what-does-it-do)
- [25: What happens if you run DevExtreme without a license key?](#25-what-happens-if-you-run-devextreme-without-a-license-key)
- [26: How do you set the locale for DevExtreme messages and number formats?](#26-how-do-you-set-the-locale-for-devextreme-messages-and-number-formats)
- [27: What does the dataType option do on a column?](#27-what-does-the-datatype-option-do-on-a-column)
- [28: How do you get a reference to the DataGrid instance from a parent component?](#28-how-do-you-get-a-reference-to-the-datagrid-instance-from-a-parent-component)
- [29: How do you call a method such as refresh on the DataGrid?](#29-how-do-you-call-a-method-such-as-refresh-on-the-datagrid)
- [30: How do you read the selected rows from a DataGrid?](#30-how-do-you-read-the-selected-rows-from-a-datagrid)
- [31: How do you enable row selection in a DataGrid?](#31-how-do-you-enable-row-selection-in-a-datagrid)
- [32: How do you turn on inline row editing in a DataGrid?](#32-how-do-you-turn-on-inline-row-editing-in-a-datagrid)
- [33: Which editing modes does the DataGrid support?](#33-which-editing-modes-does-the-datagrid-support)
- [34: What is a DataSource, and how is it different from a plain array?](#34-what-is-a-datasource-and-how-is-it-different-from-a-plain-array)
- [35: What is ArrayStore?](#35-what-is-arraystore)
- [36: How do you reload the DataGrid after you change the array in the component?](#36-how-do-you-reload-the-datagrid-after-you-change-the-array-in-the-component)
- [37: How do you show a loading indicator while the grid loads data?](#37-how-do-you-show-a-loading-indicator-while-the-grid-loads-data)
- [38: How do you group rows by a column in a DataGrid?](#38-how-do-you-group-rows-by-a-column-in-a-datagrid)
- [39: How do you add a total row to a DataGrid?](#39-how-do-you-add-a-total-row-to-a-datagrid)
- [40: How do you let users resize columns and size them automatically?](#40-how-do-you-let-users-resize-columns-and-size-them-automatically)
- [41: How do you fix a column to the left or right edge while the rest of the grid scrolls?](#41-how-do-you-fix-a-column-to-the-left-or-right-edge-while-the-rest-of-the-grid-scrolls)
- [42: How do you turn on virtual scrolling in a DataGrid?](#42-how-do-you-turn-on-virtual-scrolling-in-a-datagrid)
- [43: How do you use a DevExtreme button in an Angular template?](#43-how-do-you-use-a-devextreme-button-in-an-angular-template)
- [44: How do you bind a DevExtreme select box to a list of objects?](#44-how-do-you-bind-a-devextreme-select-box-to-a-list-of-objects)
- [45: How do you use a date picker from DevExtreme?](#45-how-do-you-use-a-date-picker-from-devextreme)
- [46: Why do DevExtreme inputs need square brackets for booleans and numbers?](#46-why-do-devextreme-inputs-need-square-brackets-for-booleans-and-numbers)
- [47: What happens to a DevExtreme component when its Angular host is destroyed?](#47-what-happens-to-a-devextreme-component-when-its-angular-host-is-destroyed)
- [48: How do you add a button to the DataGrid toolbar?](#48-how-do-you-add-a-button-to-the-datagrid-toolbar)
- [49: How is keyExpr different from the dataField of a column?](#49-how-is-keyexpr-different-from-the-datafield-of-a-column)
- [50: How do you set the width and height of a DataGrid?](#50-how-do-you-set-the-width-and-height-of-a-datagrid)

### Moderate Questions (51-100)

- [51: How do you let the server handle paging, sorting and filtering for a DataGrid?](#51-how-do-you-let-the-server-handle-paging-sorting-and-filtering-for-a-datagrid)
- [52: How do you build a CustomStore for a REST API?](#52-how-do-you-build-a-customstore-for-a-rest-api)
- [53: What does the load method of a CustomStore have to return?](#53-what-does-the-load-method-of-a-customstore-have-to-return)
- [54: How do you connect a DataGrid to an OData v4 service?](#54-how-do-you-connect-a-datagrid-to-an-odata-v4-service)
- [55: Why does the byKey method matter for editing?](#55-why-does-the-bykey-method-matter-for-editing)
- [56: How do you show validation rules on a DataGrid column?](#56-how-do-you-show-validation-rules-on-a-datagrid-column)
- [57: How do you use a lookup column that shows names from a second list?](#57-how-do-you-use-a-lookup-column-that-shows-names-from-a-second-list)
- [58: How do you add a master-detail row to a DataGrid?](#58-how-do-you-add-a-master-detail-row-to-a-datagrid)
- [59: How do you export a DataGrid to Excel?](#59-how-do-you-export-a-datagrid-to-excel)
- [60: How do you export a DataGrid to PDF?](#60-how-do-you-export-a-datagrid-to-pdf)
- [61: Which export options does the DataGrid offer in the markup?](#61-which-export-options-does-the-datagrid-offer-in-the-markup)
- [62: How do you filter a DataGrid by a value from a select box outside the grid?](#62-how-do-you-filter-a-datagrid-by-a-value-from-a-select-box-outside-the-grid)
- [63: What does the headerFilter option add to a column?](#63-what-does-the-headerfilter-option-add-to-a-column)
- [64: How do you save and restore the grid state, such as sort and page?](#64-how-do-you-save-and-restore-the-grid-state-such-as-sort-and-page)
- [65: How do you build a PivotGrid data source from an array?](#65-how-do-you-build-a-pivotgrid-data-source-from-an-array)
- [66: What does the field chooser of a PivotGrid do?](#66-what-does-the-field-chooser-of-a-pivotgrid-do)
- [67: How do you configure chart axes in DevExtreme Angular?](#67-how-do-you-configure-chart-axes-in-devextreme-angular)
- [68: How do you show a tooltip on a chart?](#68-how-do-you-show-a-tooltip-on-a-chart)
- [69: How do you pick the chart series type for a stacked bar chart?](#69-how-do-you-pick-the-chart-series-type-for-a-stacked-bar-chart)
- [70: How do you add a constant line or a reference value to a chart?](#70-how-do-you-add-a-constant-line-or-a-reference-value-to-a-chart)
- [71: How do you open a popup from a button and put a form inside it?](#71-how-do-you-open-a-popup-from-a-button-and-put-a-form-inside-it)
- [72: How do you position a popup at a fixed place on the screen?](#72-how-do-you-position-a-popup-at-a-fixed-place-on-the-screen)
- [73: How do you validate a whole form before you save it?](#73-how-do-you-validate-a-whole-form-before-you-save-it)
- [74: How do you add a form item with a custom editor and a label in dx-form?](#74-how-do-you-add-a-form-item-with-a-custom-editor-and-a-label-in-dx-form)
- [75: How do you group form items into sections?](#75-how-do-you-group-form-items-into-sections)
- [76: How do you write a unit test for a component that renders a DataGrid?](#76-how-do-you-write-a-unit-test-for-a-component-that-renders-a-datagrid)
- [77: How do you change the DevExtreme theme at runtime?](#77-how-do-you-change-the-devextreme-theme-at-runtime)
- [78: What is the difference between the Generic theme and the Material theme files?](#78-what-is-the-difference-between-the-generic-theme-and-the-material-theme-files)
- [79: What is the compact variant of a theme file?](#79-what-is-the-compact-variant-of-a-theme-file)
- [80: How do you customize a theme with SCSS?](#80-how-do-you-customize-a-theme-with-scss)
- [81: How do you change the locale of a DevExtreme app when the user picks a language?](#81-how-do-you-change-the-locale-of-a-devextreme-app-when-the-user-picks-a-language)
- [82: How do date and number formats change with the locale?](#82-how-do-date-and-number-formats-change-with-the-locale)
- [83: How do you format a DataGrid column value with a currency?](#83-how-do-you-format-a-datagrid-column-value-with-a-currency)
- [84: How do you change the text of the built-in DataGrid buttons and messages?](#84-how-do-you-change-the-text-of-the-built-in-datagrid-buttons-and-messages)
- [85: How do you generate the license file as part of a build?](#85-how-do-you-generate-the-license-file-as-part-of-a-build)
- [86: How do you set the license key in the code once the tool has written the file?](#86-how-do-you-set-the-license-key-in-the-code-once-the-tool-has-written-the-file)
- [87: How do you use the DevExtreme config function in code?](#87-how-do-you-use-the-devextreme-config-function-in-code)
- [88: How do you call a DataGrid method from a button in a toolbar?](#88-how-do-you-call-a-datagrid-method-from-a-button-in-a-toolbar)
- [89: How do you keep a DataGrid row in sync when another part of the app changes the data?](#89-how-do-you-keep-a-datagrid-row-in-sync-when-another-part-of-the-app-changes-the-data)
- [90: How do you handle an error from a store in the DataGrid?](#90-how-do-you-handle-an-error-from-a-store-in-the-datagrid)
- [91: How do you run code when the grid finishes drawing?](#91-how-do-you-run-code-when-the-grid-finishes-drawing)
- [92: How do you react to a selection change in a DataGrid?](#92-how-do-you-react-to-a-selection-change-in-a-datagrid)
- [93: What is the difference between onRowClick and onCellClick?](#93-what-is-the-difference-between-onrowclick-and-oncellclick)
- [94: How do you set the focused row in a DataGrid from code?](#94-how-do-you-set-the-focused-row-in-a-datagrid-from-code)
- [95: How do you set default values for new rows?](#95-how-do-you-set-default-values-for-new-rows)
- [96: How do you load data for a Scheduler from a server?](#96-how-do-you-load-data-for-a-scheduler-from-a-server)
- [97: How do you change the first day of the week in a Scheduler?](#97-how-do-you-change-the-first-day-of-the-week-in-a-scheduler)
- [98: How do you limit the Scheduler to working hours?](#98-how-do-you-limit-the-scheduler-to-working-hours)
- [99: How do you use a dx-tree-list with expand and collapse all?](#99-how-do-you-use-a-dx-tree-list-with-expand-and-collapse-all)
- [100: How do you show a row count in the DataGrid footer?](#100-how-do-you-show-a-row-count-in-the-datagrid-footer)

### Advanced Questions (101-150)

- [101: How does DevExtreme Angular decide when to update the widget after an input changes?](#101-how-does-devextreme-angular-decide-when-to-update-the-widget-after-an-input-changes)
- [102: How does the wrapper work with zone.js and with zoneless change detection?](#102-how-does-the-wrapper-work-with-zonejs-and-with-zoneless-change-detection)
- [103: How should you hold state in an OnPush component that uses DevExtreme outputs?](#103-how-should-you-hold-state-in-an-onpush-component-that-uses-devextreme-outputs)
- [104: A DevExtreme component renders as an empty box. What do you check first?](#104-a-devextreme-component-renders-as-an-empty-box-what-do-you-check-first)
- [105: How do you render DevExtreme widgets on the server with @angular/ssr?](#105-how-do-you-render-devextreme-widgets-on-the-server-with-angularssr)
- [106: What is the difference between the server render and the client render of a DevExtreme widget?](#106-what-is-the-difference-between-the-server-render-and-the-client-render-of-a-devextreme-widget)
- [107: What does DxServerTransferStateModule do?](#107-what-does-dxservertransferstatemodule-do)
- [108: Why do SSR and hydration need stable keys in a DataGrid?](#108-why-do-ssr-and-hydration-need-stable-keys-in-a-datagrid)
- [109: How does virtual row rendering differ from virtual scrolling in the DataGrid?](#109-how-does-virtual-row-rendering-differ-from-virtual-scrolling-in-the-datagrid)
- [110: How do you make a DataGrid fast with 100,000 rows?](#110-how-do-you-make-a-datagrid-fast-with-100000-rows)
- [111: What does repaintChangesOnly do, and when should you turn it on?](#111-what-does-repaintchangesonly-do-and-when-should-you-turn-it-on)
- [112: What is the cacheEnabled option on the DataGrid?](#112-what-is-the-cacheenabled-option-on-the-datagrid)
- [113: How do you safely show HTML content in a DataGrid column?](#113-how-do-you-safely-show-html-content-in-a-datagrid-column)
- [114: What security risk does the license key in a web bundle create?](#114-what-security-risk-does-the-license-key-in-a-web-bundle-create)
- [115: How do you check which DevExtreme version your app uses in production?](#115-how-do-you-check-which-devextreme-version-your-app-uses-in-production)
- [116: What changes when you upgrade devextreme-angular from one major version to the next?](#116-what-changes-when-you-upgrade-devextreme-angular-from-one-major-version-to-the-next)
- [117: How do you migrate a jQuery DevExtreme page to the Angular wrapper?](#117-how-do-you-migrate-a-jquery-devextreme-page-to-the-angular-wrapper)
- [118: How do you keep the DataGrid accessible for keyboard users?](#118-how-do-you-keep-the-datagrid-accessible-for-keyboard-users)
- [119: How do you support right to left languages in DevExtreme Angular?](#119-how-do-you-support-right-to-left-languages-in-devextreme-angular)
- [120: How does the Scheduler handle time zones?](#120-how-does-the-scheduler-handle-time-zones)
- [121: How do you create recurring appointments in the Scheduler?](#121-how-do-you-create-recurring-appointments-in-the-scheduler)
- [122: How do you use resources in the Scheduler?](#122-how-do-you-use-resources-in-the-scheduler)
- [123: How does chart aggregation help with large data sets?](#123-how-does-chart-aggregation-help-with-large-data-sets)
- [124: How do you add a custom column to an Excel export?](#124-how-do-you-add-a-custom-column-to-an-excel-export)
- [125: How do you send an authorization header with an ODataStore request?](#125-how-do-you-send-an-authorization-header-with-an-odatastore-request)
- [126: How would you design a DataGrid for a table with a million rows?](#126-how-would-you-design-a-datagrid-for-a-table-with-a-million-rows)
- [127: How do you detect that another user changed a row before you save your edit?](#127-how-do-you-detect-that-another-user-changed-a-row-before-you-save-your-edit)
- [128: How do you record an audit log of grid edits?](#128-how-do-you-record-an-audit-log-of-grid-edits)
- [129: How do you block an edit before the grid sends it to the store?](#129-how-do-you-block-an-edit-before-the-grid-sends-it-to-the-store)
- [130: How do you add drag and drop to reorder rows in a DataGrid?](#130-how-do-you-add-drag-and-drop-to-reorder-rows-in-a-datagrid)
- [131: How do you customize how an appointment looks in the Scheduler?](#131-how-do-you-customize-how-an-appointment-looks-in-the-scheduler)
- [132: How do you connect a PivotGrid to an OLAP cube?](#132-how-do-you-connect-a-pivotgrid-to-an-olap-cube)
- [133: How do you keep the bundle small when you use only a few DevExtreme components?](#133-how-do-you-keep-the-bundle-small-when-you-use-only-a-few-devextreme-components)
- [134: Why must you avoid two copies of the devextreme package in one app?](#134-why-must-you-avoid-two-copies-of-the-devextreme-package-in-one-app)
- [135: How do you test DevExtreme grids in an end to end test?](#135-how-do-you-test-devextreme-grids-in-an-end-to-end-test)
- [136: Why should you avoid creating a new dataSource object in each change detection cycle?](#136-why-should-you-avoid-creating-a-new-datasource-object-in-each-change-detection-cycle)
- [137: How do you use Angular signals as the source of a DevExtreme input?](#137-how-do-you-use-angular-signals-as-the-source-of-a-devextreme-input)
- [138: How do you clean up a store subscription when the page closes?](#138-how-do-you-clean-up-a-store-subscription-when-the-page-closes)
- [139: How do you pass a custom loading state from a CustomStore to the page?](#139-how-do-you-pass-a-custom-loading-state-from-a-customstore-to-the-page)
- [140: How do you handle a long running export without blocking the UI?](#140-how-do-you-handle-a-long-running-export-without-blocking-the-ui)
- [141: How do you show the column chooser in a DataGrid?](#141-how-do-you-show-the-column-chooser-in-a-datagrid)
- [142: Why does the DataGrid column width behave differently in a hidden tab?](#142-why-does-the-datagrid-column-width-behave-differently-in-a-hidden-tab)
- [143: How do you show totals for a group in a DataGrid?](#143-how-do-you-show-totals-for-a-group-in-a-datagrid)
- [144: How do you handle a change in the data that the grid does not know about?](#144-how-do-you-handle-a-change-in-the-data-that-the-grid-does-not-know-about)
- [145: How do you keep a DataGrid responsive while the user types a filter?](#145-how-do-you-keep-a-datagrid-responsive-while-the-user-types-a-filter)
- [146: How do you handle a Scheduler appointment that overlaps with another one?](#146-how-do-you-handle-a-scheduler-appointment-that-overlaps-with-another-one)
- [147: How do you add DevExtreme to an existing Angular app with the CLI?](#147-how-do-you-add-devextreme-to-an-existing-angular-app-with-the-cli)
- [148: How do you build a custom theme with the CLI?](#148-how-do-you-build-a-custom-theme-with-the-cli)
- [149: What is the difference between build-theme and export-theme-vars?](#149-what-is-the-difference-between-build-theme-and-export-theme-vars)
- [150: How do you load a custom theme in an Angular app?](#150-how-do-you-load-a-custom-theme-in-an-angular-app)

---

# Easy Questions (1-50)

## 1: What is DevExtreme, and what does devextreme-angular add to it?

DevExtreme is a suite of UI and visualization components written in JavaScript. The core devextreme package holds the widget logic. The devextreme-angular package wraps those widgets as Angular components, such as `dx-data-grid` and `dx-chart`, so you can bind them with templates, inputs and outputs. You need both packages, and their versions must match.

## 2: Which packages do you install to use DevExtreme in an Angular app?

Install both packages at the same version. The Angular wrapper depends on the core package through a peer dependency.

```bash
npm install devextreme@26.2.3 devextreme-angular@26.2.3
```

## 3: Which Angular versions does devextreme-angular 26.2 support?

The package declares @angular/core, @angular/common and @angular/forms as peer dependencies at version 21.0.0 or later. It also pins devextreme to the exact same version. An older Angular app must upgrade before it can use this release.

## 4: How do you use a DevExtreme component in a standalone Angular component?

Import the component class from the matching subpath of devextreme-angular. The `DataGrid` component is a standalone component, so you add it to the imports array of your component.

```ts
import { Component } from "@angular/core";
import { DxDataGridModule } from "devextreme-angular/ui/data-grid";

@Component({
  selector: "app-orders",
  imports: [DxDataGridModule],
  templateUrl: "./orders.html",
})
export class OrdersComponent {
  orders = [
    { id: 1, customer: "Ada", total: 120 },
    { id: 2, customer: "Linus", total: 75 },
  ];
}
```

## 5: What is the DxDataGridModule for, and when do you use it?

`DxDataGridModule` is the `NgModule` form of the `DataGrid`. Use it in an app or library that still declares components in `NgModules`. The standalone component and the module export the same `DxDataGridComponent` class. New code should import the standalone component directly.

## 6: What is the HTML tag name of the DataGrid component?

The `DataGrid` tag is `dx-data-grid`. Its nested options use two prefixes. The dxi- prefix marks a collection item, such as a column, and the dxo- prefix marks a single object option, such as `paging`.

```html
<dx-data-grid [dataSource]="orders" keyExpr="id"></dx-data-grid>
```

## 7: What is the difference between dxi- and dxo- tags in DevExtreme Angular templates?

A dxi- tag is an item in an array option. For example, `dxi-data-grid-column` adds one entry to the columns array. A dxo- tag sets one object option, such as `dxo-data-grid-paging`. Both kinds map to a property of the widget options.

## 8: How do you add the DevExtreme theme CSS to an Angular project?

Add the theme stylesheet to the styles array in angular.json. The compiled theme files live in the dist/css folder of the devextreme package. Use dx.light.css for the light Generic theme, or a Material or Fluent variant such as dx.material.blue.light.css.

```json
{
  "projects": {
    "my-app": {
      "architect": {
        "build": {
          "options": {
            "styles": [
              "node_modules/devextreme/dist/css/dx.light.css",
              "src/styles.css"
            ]
          }
        }
      }
    }
  }
}
```

## 9: How do you bind an array of objects to a DataGrid?

Bind the array to the `dataSource` input with square brackets. The grid reads each object as one row. Use `keyExpr` to name the unique key property, so the grid can track rows during edits and selection.

```ts
import { Component } from "@angular/core";
import { DxDataGridModule } from "devextreme-angular/ui/data-grid";

@Component({
  selector: "app-products",
  imports: [DxDataGridModule],
  template: `<dx-data-grid
    [dataSource]="products"
    keyExpr="sku"
  ></dx-data-grid>`,
})
export class ProductsComponent {
  products = [{ sku: "A-1", name: "Mug", price: 9.5 }];
}
```

## 10: Why does the DataGrid need keyExpr?

`keyExpr` names the property that uniquely identifies a row. The grid uses it to find a row when you update, remove, select or focus it. Without a key, editing and selection by key do not work reliably. Use a stable id from your data, not the row index.

## 11: How do you define columns in a DataGrid?

Add one `dxi-data-grid-column` element for each column. Set `dataField` to the property name, and caption to the header text. The grid creates columns from the data when you omit them, but explicit columns give you control over order, format and type.

```html
<dx-data-grid [dataSource]="orders" keyExpr="id">
  <dxi-data-grid-column
    dataField="customer"
    caption="Customer"
  ></dxi-data-grid-column>
  <dxi-data-grid-column
    dataField="total"
    caption="Total"
    dataType="number"
    format="currency"
  ></dxi-data-grid-column>
</dx-data-grid>
```

## 12: How do you turn on sorting, filtering and paging in a DataGrid?

Each feature has its own option. Set `sorting`, `filterRow`, `headerFilter` and `paging` as nested options. The dxo- prefix is used for these objects. Set the visible flag or the enabled flag on each one.

```html
<dx-data-grid [dataSource]="orders" keyExpr="id" [showBorders]="true">
  <dxo-data-grid-filter-row [visible]="true"></dxo-data-grid-filter-row>
  <dxo-data-grid-paging [pageSize]="25"></dxo-data-grid-paging>
</dx-data-grid>
```

## 13: What does the searchPanel option do?

`searchPanel` adds a text box above the grid that filters rows across all columns. Enable it with a nested `dxo-data-grid-search-panel` tag and set visible to true. It is a quick global filter. Column filters and the header filter work separately.

## 14: How do you handle a DataGrid event in Angular?

Each DevExtreme event is an Angular output named with the on prefix, such as `onRowClick` or `onSelectionChanged`. Bind it with parentheses, the same as any Angular output. The handler receives the DevExtreme event object, which holds the data, the row and the component.

```html
<dx-data-grid
  [dataSource]="orders"
  keyExpr="id"
  (onRowClick)="openOrder($event.data)"
></dx-data-grid>
```

## 15: What is the *dxTemplate directive?

The *`dxTemplate` directive defines a named template that the DevExtreme component renders. You give it a name with the of keyword, such as *`dxTemplate`="let data of '`cellTemplate`'". The grid then uses the template when a column sets `cellTemplate` to the same name. The template receives the cell data, such as data.value.

```html
<dx-data-grid [dataSource]="orders" keyExpr="id">
  <dxi-data-grid-column
    dataField="total"
    cellTemplate="totalCell"
  ></dxi-data-grid-column>
  <div *dxTemplate="let cell of 'totalCell'">
    <strong>{{ cell.value | currency }}</strong>
  </div>
</dx-data-grid>
```

## 16: How do you render a cell with a custom Angular component?

DevExtreme templates are rendered as Angular embedded views, so you can use Angular bindings, pipes and event bindings inside them. A common pattern is a button in a command column. Use a template and bind (click) to a method on your component.

## 17: How do you add a TreeList to an Angular page?

Use the `dx-tree-list` tag. The data is flat, and each row has a key and a parent key. Set `keyExpr` for the row key and `parentIdExpr` for the parent key, so the tree list can build the hierarchy. The root rows have a parent key that is null or missing.

```html
<dx-tree-list
  [dataSource]="employees"
  keyExpr="id"
  parentIdExpr="managerId"
  [showBorders]="true"
>
  <dxi-tree-list-column dataField="name" caption="Name"></dxi-tree-list-column>
</dx-tree-list>
```

## 18: What is a PivotGrid used for?

A `PivotGrid` summarizes a flat data set into rows, columns and summary values. Users can drag fields between areas, such as row, column, data and filter. Use it for cross tab reports, such as sales by region and quarter. It uses a `PivotGridDataSource`, not a plain array.

## 19: How do you create a Scheduler with a week view?

Use the `dx-scheduler` tag. Add one `dxi-scheduler-view` for each view you need, and set its type. Set the current date and the data source for the appointments.

```html
<dx-scheduler [dataSource]="appointments" [currentDate]="today" [height]="600">
  <dxi-scheduler-view type="week"></dxi-scheduler-view>
  <dxi-scheduler-view type="month"></dxi-scheduler-view>
</dx-scheduler>
```

## 20: How do you build a form with DevExtreme Angular?

Use `dx-form` with `formData` bound to an object. Add one `dxi-form-item` for each field, and set `dataField` to the property name. Form items can also be grouped with `dxi-form-group-item` or put on tabs with `dxi-form-tabbed-item`.

```html
<dx-form [formData]="customer">
  <dxi-form-item
    dataField="name"
    [label]="{ text: 'Full name' }"
  ></dxi-form-item>
  <dxi-form-item dataField="email" [label]="{ text: 'Email' }"></dxi-form-item>
</dx-form>
```

## 21: How do you show a Popup and control its visibility?

Use `dx-popup` and bind visible with two way binding. The popup emits a `visibleChange` output when a user closes it, so the [(visible)] syntax keeps your flag in sync. Add a title and content inside the element.

```html
<dx-popup
  [(visible)]="isOpen"
  [showTitle]="true"
  title="Order details"
  [width]="480"
>
  <p>Order content goes here.</p>
</dx-popup>
```

## 22: How do you draw a basic chart with dx-chart?

Use `dx-chart` with a data source, then add one `dxi-chart-series` for each series. Set `argumentField` for the x axis, and `valueField` for the y value. Set type to a series type such as bar or line.

```html
<dx-chart id="sales" [dataSource]="monthlySales">
  <dxi-chart-series
    valueField="revenue"
    argumentField="month"
    type="bar"
  ></dxi-chart-series>
</dx-chart>
```

## 23: What does the chart title and legend look like in markup?

The title is a nested object, so use `dxo-chart-chart-title` with a text property. The legend is also an object, so use `dxo-chart-legend`. Keep these as dxo- tags, because each one sets one object option.

## 24: What is the DevExtreme license key, and what does it do?

A commercial DevExtreme license is needed for production use. The license key removes the trial messages and the console warnings. You set the key in the global `config` of the core package, not on a component. The key is generated for you with the devextreme-license tool, so do not type it by hand.

## 25: What happens if you run DevExtreme without a license key?

The package allows a 30 day evaluation without a key. During that time the page shows a message and the console shows a warning that the version is unlicensed. After the trial ends, the message says the trial is over, and the console shows error E0124. You cannot redistribute DevExtreme during or after the trial.

## 26: How do you set the locale for DevExtreme messages and number formats?

The localization module exports a `locale` function. Call it once at startup with a `locale` code, such as 'de' or 'fr'. Messages that the widgets show, such as `paging` text, are read from the loaded message bundles. Load your own translations with `loadMessages` before you call `locale`.

```ts
import { loadMessages, locale } from "devextreme/localization";

loadMessages({
  de: { Save: "Speichern" },
});
locale("de");
```

## 27: What does the dataType option do on a column?

`dataType` tells the grid what kind of value the column holds, such as a number or a date. The grid uses it to pick the default filter operators, the sort order and the editor. Set it on the column even when the data is already typed, because the grid cannot always infer the type from the data.

```html
<dxi-data-grid-column
  dataField="shippedOn"
  dataType="date"
  format="shortDate"
></dxi-data-grid-column>
```

## 28: How do you get a reference to the DataGrid instance from a parent component?

Use a view query on the `DxDataGridComponent` class. The component exposes the underlying widget through its `instance` property. The `instance` is the DevExtreme `dxDataGrid` object with its full method list.

```ts
import { Component, viewChild } from "@angular/core";
import {
  DxDataGridComponent,
  DxDataGridModule,
} from "devextreme-angular/ui/data-grid";

@Component({
  selector: "app-orders",
  imports: [DxDataGridModule],
  templateUrl: "./orders.html",
})
export class OrdersComponent {
  grid = viewChild.required(DxDataGridComponent);

  reload(): void {
    this.grid().instance.refresh();
  }
}
```

## 29: How do you call a method such as refresh on the DataGrid?

Call the method on the `instance` property, not on the Angular component. The `instance` is the native DevExtreme object, so every method in its API works. Use `refresh` to reload the data, or `clearSelection` to reset the selected rows.

## 30: How do you read the selected rows from a DataGrid?

Turn on selection first, then call `getSelectedRowsData` on the `instance`. The method returns a promise, so await it. It returns the data objects, not the keys. Use `getSelectedRowKeys` when you only need the keys.

```ts
async exportSelected(): Promise<void> {
  const rows = await this.grid().instance.getSelectedRowsData();
  console.log(rows.length, 'rows selected');
}
```

## 31: How do you enable row selection in a DataGrid?

Add a `dxo-data-grid-selection` tag and set mode. The mode can be none, single or multiple. In multiple mode, a checkbox column appears when you also set `showCheckBoxesMode`.

```html
<dx-data-grid [dataSource]="orders" keyExpr="id">
  <dxo-data-grid-selection mode="multiple"></dxo-data-grid-selection>
</dx-data-grid>
```

## 32: How do you turn on inline row editing in a DataGrid?

Add a `dxo-data-grid-editing` tag, set mode to row, and turn on the allow flags you need. Each allow flag controls one action, such as adding, updating or deleting rows. The grid calls your data store for each change, so the store needs insert, update and remove handlers.

```html
<dx-data-grid [dataSource]="orders" keyExpr="id">
  <dxo-data-grid-editing
    mode="row"
    [allowUpdating]="true"
    [allowAdding]="true"
    [allowDeleting]="true"
  ></dxo-data-grid-editing>
</dx-data-grid>
```

## 33: Which editing modes does the DataGrid support?

The `DataGrid` has five editing modes: batch, cell, row, form and popup. In batch mode the user changes many cells and saves them together. In cell mode each cell saves on its own. Row mode edits one row at a time, form mode opens a form for the row, and popup mode opens the form in a popup window.

## 34: What is a DataSource, and how is it different from a plain array?

`DataSource` is a class from the core devextreme package at devextreme/data/data_source. It wraps a store and adds the state that a grid needs, such as `sorting`, filtering, `paging` and grouping. A plain array works for small data sets. Use `DataSource` with a remote store when the server does the `paging` and filtering.

```ts
import DataSource from "devextreme/data/data_source";

const orders = new DataSource({
  store: [{ id: 1, customer: "Ada" }],
  paginate: true,
  pageSize: 20,
});
```

## 35: What is ArrayStore?

`ArrayStore` is a store that works on an in-memory array, from devextreme/data/array_store. It needs a key name so it can find rows by key. It supports load, `byKey`, insert, update and remove on the array. Use it when the data is already on the client and you still want CRUD methods.

```ts
import ArrayStore from "devextreme/data/array_store";

const store = new ArrayStore({
  key: "id",
  data: [{ id: 1, name: "Mug" }],
});
```

## 36: How do you reload the DataGrid after you change the array in the component?

Assign a new array to the bound property, so Angular detects the change and the wrapper updates the grid. You can also call `refresh` on the `instance` when the array is mutated in place. Replacing the array with a new reference is the simplest signal for Angular and makes the change easy to follow in review.

```ts
addOrder(order: Order): void {
  this.orders = [...this.orders, order];
}
```

## 37: How do you show a loading indicator while the grid loads data?

Use the `dxo-data-grid-load-panel` tag. The grid shows the load panel over the grid while the data source is loading. Turn it on with the enabled input.

```html
<dx-data-grid [dataSource]="orders" keyExpr="id">
  <dxo-data-grid-load-panel [enabled]="true"></dxo-data-grid-load-panel>
</dx-data-grid>
```

## 38: How do you group rows by a column in a DataGrid?

Set `groupIndex` on the column. The value is the position of the group level, starting at 0. The grouping option can then control whether groups start expanded.

```html
<dx-data-grid [dataSource]="orders" keyExpr="id">
  <dxi-data-grid-column
    dataField="region"
    [groupIndex]="0"
  ></dxi-data-grid-column>
  <dxo-data-grid-grouping [autoExpandAll]="false"></dxo-data-grid-grouping>
</dx-data-grid>
```

## 39: How do you add a total row to a DataGrid?

Add a `dxo-data-grid-summary` tag, then add one `dxi-data-grid-total-item` for each column to total. Set the column name and the summary type. The grid computes the total from the rows it has loaded, unless you use remote operations.

```html
<dx-data-grid [dataSource]="orders" keyExpr="id">
  <dxo-data-grid-summary>
    <dxi-data-grid-total-item
      column="total"
      summaryType="sum"
      valueFormat="currency"
    ></dxi-data-grid-total-item>
  </dxo-data-grid-summary>
</dx-data-grid>
```

## 40: How do you let users resize columns and size them automatically?

Set `allowColumnResizing` to true on the grid. Set `columnAutoWidth` to true so the columns fit the available width when the table is narrow. Both are grid level inputs.

```html
<dx-data-grid
  [dataSource]="orders"
  keyExpr="id"
  [allowColumnResizing]="true"
  [columnAutoWidth]="true"
></dx-data-grid>
```

## 41: How do you fix a column to the left or right edge while the rest of the grid scrolls?

Set fixed on the column to true, and `fixedPosition` to left or right. Fixed columns stay visible when the user scrolls horizontally. Use this for an id or a name column in a wide grid.

```html
<dxi-data-grid-column
  dataField="customer"
  [fixed]="true"
  fixedPosition="left"
></dxi-data-grid-column>
```

## 42: How do you turn on virtual scrolling in a DataGrid?

Add a `dxo-data-grid-scrolling` tag and set mode to virtual. The grid then renders only the rows that are in view, which helps with large data sets. The other modes are standard and infinite.

```html
<dx-data-grid [dataSource]="orders" keyExpr="id" [height]="500">
  <dxo-data-grid-scrolling mode="virtual"></dxo-data-grid-scrolling>
</dx-data-grid>
```

## 43: How do you use a DevExtreme button in an Angular template?

Use the `dx-button` tag. Set text, type and `stylingMode` as inputs. Handle clicks with the `onClick` output, which gives you the event object.

```html
<dx-button
  text="Save"
  type="success"
  stylingMode="contained"
  (onClick)="save()"
></dx-button>
```

## 44: How do you bind a DevExtreme select box to a list of objects?

Set `dataSource` to the list, and set `valueExpr` and `displayExpr` to the property names. Use two-way binding on value, so your component gets the selected key. The select box emits a `valueChange` output when the user picks a value.

```html
<dx-select-box
  [dataSource]="countries"
  valueExpr="code"
  displayExpr="name"
  [(value)]="selectedCode"
></dx-select-box>
```

## 45: How do you use a date picker from DevExtreme?

Use `dx-date-box` with type set to date. Bind the value with two-way binding, so the component receives a JavaScript Date. The date box fires `valueChange` when the user picks a date.

```html
<dx-date-box type="date" [(value)]="dueDate"></dx-date-box>
```

## 46: Why do DevExtreme inputs need square brackets for booleans and numbers?

Without brackets, Angular passes the attribute as a string. A string "false" is truthy, so `showBorders`="false" turns the border on. With square brackets, Angular passes a real boolean or number. Use [`showBorders`]="false" for boolean options and [height]="500" for numeric ones.

## 47: What happens to a DevExtreme component when its Angular host is destroyed?

The wrapper disposes the widget in its `ngOnDestroy` hook. Before that, the widget fires the `onDisposing` event, so you can run cleanup code there. You do not need to call dispose yourself in most apps.

## 48: How do you add a button to the DataGrid toolbar?

Add a `dxo-data-grid-toolbar` tag, then add a `dxi-data-grid-toolbar-item` for each control. Set location to before or after, and set widget to `dxButton`. Put the button options in the options object.

```ts
toolbarItems = [
  {
    location: "after",
    widget: "dxButton",
    options: { icon: "refresh", onClick: () => this.grid().instance.refresh() },
  },
];
```

## 49: How is keyExpr different from the dataField of a column?

`keyExpr` names the property that identifies a row, and the grid uses it for row operations. `dataField` names the property that a column displays. A row key can be a column that the user never sees, such as an id. The two values are independent.

## 50: How do you set the width and height of a DataGrid?

Set the width and height inputs on the `dx-data-grid` tag. Use a number for pixels, or a string such as 100% for a percentage. Without a height, the grid grows with its rows, so set one when you use virtual scrolling.

```html
<dx-data-grid
  [dataSource]="orders"
  keyExpr="id"
  width="100%"
  [height]="520"
></dx-data-grid>
```

# Moderate Questions (51-100)

## 51: How do you let the server handle paging, sorting and filtering for a DataGrid?

Use remote operations. Set `remoteOperations` on the grid to true, or to an object that turns on each operation. The grid then sends the load options to the store, and the store returns only the page that the user asked for. Use a store that reads the load options, such as a `CustomStore` or an ODataStore.

```html
<dx-data-grid [dataSource]="store" keyExpr="id">
  <dxo-data-grid-remote-operations
    [paging]="true"
    [sorting]="true"
    [filtering]="true"
  ></dxo-data-grid-remote-operations>
</dx-data-grid>
```

## 52: How do you build a CustomStore for a REST API?

Create a `CustomStore` from devextreme/data/custom_store. Its load method receives the load options, such as skip, take, sort and filter. Return a promise that resolves to an array, or to an object with data and `totalCount`. Add insert, update and remove methods for editing.

```ts
import CustomStore from "devextreme/data/custom_store";
import { lastValueFrom } from "rxjs";
import { HttpClient } from "@angular/common/http";

export function ordersStore(http: HttpClient) {
  return new CustomStore({
    key: "id",
    load: async (options) => {
      const params: Record<string, string> = {
        skip: String(options["skip"] ?? 0),
        take: String(options["take"] ?? 20),
      };
      const res = await lastValueFrom(
        http.get<{ items: unknown[]; total: number }>("/api/orders", {
          params,
        }),
      );
      return { data: res.items, totalCount: res.total };
    },
    insert: (values) => lastValueFrom(http.post("/api/orders", values)),
    remove: (key) => lastValueFrom(http.delete(`/api/orders/${key}`)),
  });
}
```

## 53: What does the load method of a CustomStore have to return?

It returns the rows for the current page, either as an array or as an object with a data array. With remote `paging`, the object form also needs `totalCount`, so the grid can build its pager. The promise can resolve to the result, or the method can return a plain array for a synchronous store.

## 54: How do you connect a DataGrid to an OData v4 service?

Create an ODataStore from devextreme/data/odata/store. Give it the service url, the key name and the version. The store translates grid operations into OData query options, such as $skip, $top and $orderby. Set `withCredentials` when the service needs cookies.

```ts
import ODataStore from "devextreme/data/odata/store";

export const productsStore = new ODataStore({
  url: "https://localhost:5001/odata/Products",
  key: "ProductID",
  version: 4,
  withCredentials: false,
});
```

## 55: Why does the byKey method matter for editing?

`byKey` loads one record by its key. The store calls it when a caller needs a single item, for example to read one row by id. Implement it when your API has a get-by-id endpoint, so that one-item reads do not have to load the whole list.

## 56: How do you show validation rules on a DataGrid column?

Add the rule tags inside the column. The grid runs the rules when the user edits the cell, or when the row is saved. Common tags are `dxi-data-grid-required-rule`, `dxi-data-grid-email-rule` and `dxi-data-grid-string-length-rule`. For server-side checks, use `dxi-data-grid-async-rule`.

```html
<dxi-data-grid-column dataField="email">
  <dxi-data-grid-required-rule
    message="Email is required"
  ></dxi-data-grid-required-rule>
  <dxi-data-grid-email-rule
    message="Enter a valid email"
  ></dxi-data-grid-email-rule>
</dxi-data-grid-column>
```

## 57: How do you use a lookup column that shows names from a second list?

Use a `dxo-data-grid-lookup` tag inside the column. Set its `dataSource`, `valueExpr` and `displayExpr`. The grid stores the key in the row, and it shows the display text to the user. The editor for the column becomes a select box.

```html
<dxi-data-grid-column dataField="categoryId" caption="Category">
  <dxo-data-grid-lookup
    [dataSource]="categories"
    valueExpr="id"
    displayExpr="name"
  ></dxo-data-grid-lookup>
</dxi-data-grid-column>
```

## 58: How do you add a master-detail row to a DataGrid?

Turn on `masterDetail` with the enabled input. Then define a template named `detailTemplate` with *`dxTemplate`. The template receives the parent row as data.data, so you can show child rows or a nested component inside it.

```html
<dx-data-grid [dataSource]="orders" keyExpr="id">
  <dxo-data-grid-master-detail [enabled]="true"></dxo-data-grid-master-detail>
  <div *dxTemplate="let detail of 'detailTemplate'">
    <app-order-lines [orderId]="detail.data.id"></app-order-lines>
  </div>
</dx-data-grid>
```

## 59: How do you export a DataGrid to Excel?

Use the `exportDataGrid` function from devextreme/excel_exporter. Pass the grid `instance` and a worksheet. The worksheet is a sheet from an exceljs workbook that you create. The function returns a promise, so you can save the file when it finishes.

```ts
import { exportDataGrid } from 'devextreme/excel_exporter';
import ExcelJS from 'exceljs';

async exportToExcel(): Promise<void> {
  const workbook = new ExcelJS.Workbook();
  const worksheet = workbook.addWorksheet('Orders');
  await exportDataGrid({ component: this.grid().instance, worksheet, autoFilterEnabled: true });
  const buffer = await workbook.xlsx.writeBuffer();
  // Save the buffer with a Blob and an anchor element.
}
```

## 60: How do you export a DataGrid to PDF?

Use `exportDataGrid` from devextreme/pdf_exporter. The exporter draws into a `jsPDF` document that you create. Pass that document with the grid `instance`. Then call save on the document.

```ts
import { exportDataGrid } from 'devextreme/pdf_exporter';
import { jsPDF } from 'jspdf';

async exportToPdf(): Promise<void> {
  const doc = new jsPDF();
  await exportDataGrid({ jsPDFDocument: doc, component: this.grid().instance });
  doc.save('orders.pdf');
}
```

## 61: Which export options does the DataGrid offer in the markup?

The `dxo-data-grid-export` tag controls the export toolbar behavior. Set enabled to show an export button, and `allowExportSelectedData` to export only the selected rows. Pair the markup with the exporter functions for the file itself, because the grid does not write the file by itself.

## 62: How do you filter a DataGrid by a value from a select box outside the grid?

Use the filter method on the `instance`, or set `filterValue` on the grid. The filter value is an array in the form that the grid understands, such as ['status', '=', 'open']. Pass null or an empty array to clear the filter.

```ts
this.grid().instance.filter(["status", "=", "open"]);
this.grid().instance.clearFilter();
```

## 63: What does the headerFilter option add to a column?

Setting `headerFilter` to visible on the grid adds a filter button to each column header. The user picks values from a list, and the grid builds the filter from those values. Use `dxo-data-grid-header-filter` for this option. It is different from the filter row, which shows one editor under each header.

## 64: How do you save and restore the grid state, such as sort and page?

Use the `stateStoring` option. Set enabled to true and pick a type, such as `localStorage`. The grid saves its state after each change. Set `savingTimeout` to control how often it writes. The state includes column order, sort, filter and page.

```html
<dx-data-grid [dataSource]="orders" keyExpr="id">
  <dxo-data-grid-state-storing
    [enabled]="true"
    type="localStorage"
    storageKey="orders-grid"
  ></dxo-data-grid-state-storing>
</dx-data-grid>
```

## 65: How do you build a PivotGrid data source from an array?

Create a `PivotGridDataSource` from devextreme/ui/pivot_grid/data_source. Set fields, where each field has a `dataField` and an area, such as row, column or data. Set the store to the array. Bind the data source to the `dx-pivot-grid` tag.

```ts
import PivotGridDataSource from "devextreme/ui/pivot_grid/data_source";

export const sales = new PivotGridDataSource({
  fields: [
    { dataField: "region", area: "row" },
    { dataField: "quarter", area: "column" },
    { dataField: "revenue", area: "data", summaryType: "sum" },
  ],
  store: [{ region: "East", quarter: "Q1", revenue: 120 }],
});
```

## 66: What does the field chooser of a PivotGrid do?

The field chooser is a panel that lists every field of the data source. The user drags fields between the row, column, data and filter areas. Turn it on with `dxo-pivot-grid-field-chooser`. The field panel, which shows the areas, is configured with `dxo-pivot-grid-field-panel`.

## 67: How do you configure chart axes in DevExtreme Angular?

The argument axis is the x axis, so use `dxo-chart-argument-axis`. The value axis is the y axis, so use `dxi-chart-value-axis`. Both are nested under the `dx-chart` tag. Set a title, grid lines and a label format on each axis.

```html
<dx-chart [dataSource]="sales">
  <dxo-chart-argument-axis
    [discreteAxisDivisionMode]="'crossLabels'"
  ></dxo-chart-argument-axis>
  <dxi-chart-value-axis [title]="{ text: 'Revenue' }"></dxi-chart-value-axis>
  <dxi-chart-series
    argumentField="month"
    valueField="revenue"
    type="line"
  ></dxi-chart-series>
</dx-chart>
```

## 68: How do you show a tooltip on a chart?

Add a `dxo-chart-tooltip` tag. Set enabled to true to show the tooltip on hover. Set `customizeTooltip` to return the text for each point. The function receives the point, and it returns an object with a text property.

```html
<dx-chart [dataSource]="sales">
  <dxo-chart-tooltip
    [enabled]="true"
    [customizeTooltip]="tooltipText"
  ></dxo-chart-tooltip>
  <dxi-chart-series
    argumentField="month"
    valueField="revenue"
    type="bar"
  ></dxi-chart-series>
</dx-chart>
```

```ts
tooltipText = (point: { argumentText: string; valueText: string }) => ({
  text: `${point.argumentText}: ${point.valueText}`,
});
```

## 69: How do you pick the chart series type for a stacked bar chart?

Set the type of each series to a stacked type, such as stackedbar, and give every series the same stack name. Series with the same stack name stack on top of each other. Mixing types in one chart is allowed, so a line can sit over stacked bars.

## 70: How do you add a constant line or a reference value to a chart?

Add a `dxi-chart-constant-line` tag inside a `dxi-chart-value-axis`. Set value to the number where the line sits, and set the label text in its label object. Use constant lines for targets and thresholds, such as a sales goal.

```html
<dxi-chart-value-axis>
  <dxi-chart-constant-line
    [value]="10000"
    [width]="2"
    color="red"
  ></dxi-chart-constant-line>
</dxi-chart-value-axis>
```

## 71: How do you open a popup from a button and put a form inside it?

Keep a plain boolean flag in your component. A button sets the flag to true, and the popup binds to it with two-way binding. Put the form inside the popup element. Add a Save button in the popup toolbar with `dxi-popup-toolbar-item`.

```html
<dx-button text="New order" (onClick)="isOpen = true"></dx-button>
<dx-popup [(visible)]="isOpen" title="New order" [width]="520" [height]="420">
  <dx-form [formData]="draft"></dx-form>
  <dxi-popup-toolbar-item
    toolbar="bottom"
    location="after"
    widget="dxButton"
    [options]="{ text: 'Save', type: 'default' }"
  ></dxi-popup-toolbar-item>
</dx-popup>
```

## 72: How do you position a popup at a fixed place on the screen?

Use the `dxo-popup-position` tag. Set my and at to point to the sides of the popup and the target, such as center for both. Set of to the element or window it is anchored to. Without a position, the popup centers in the window.

## 73: How do you validate a whole form before you save it?

Wrap the fields in a `dx-validation-group` and set the group on the form or the editor. Call `validate` on the group, or on the validation group `instance`. The method returns a result with `isValid`, and the errors are shown next to each field. Use `dx-validation-summary` to list every error at the top of the form.

```ts
import { Component, viewChild } from "@angular/core";
import { DxValidationGroupComponent } from "devextreme-angular/ui/validation-group";

export class CustomerFormComponent {
  group = viewChild.required(DxValidationGroupComponent);

  save(): void {
    const result = this.group().instance.validate();
    if (result.isValid) {
      // send the form data
    }
  }
}
```

## 74: How do you add a form item with a custom editor and a label in dx-form?

Use `dxi-form-item` with `dataField`, and set label as an object with a text property. Set `editorType` to the editor name, such as `dxTextBox`, `dxDateBox` or `dxSelectBox`. Pass the editor options with `editorOptions`. Labels can be hidden with label visible set to false.

```html
<dx-form [formData]="customer">
  <dxi-form-item
    dataField="birthDate"
    editorType="dxDateBox"
    [editorOptions]="{ type: 'date' }"
    [label]="{ text: 'Birth date' }"
  ></dxi-form-item>
</dx-form>
```

## 75: How do you group form items into sections?

Use `dxi-form-group-item` for a section with a caption. Put the form items inside it. Use `dxi-form-tabbed-item` when the sections should be tabs instead of stacked boxes. Set `colCount` on the group to lay out the fields in columns.

## 76: How do you write a unit test for a component that renders a DataGrid?

Import the standalone component in the `TestBed` setup. DevExtreme renders real DOM, so you can query the rendered rows with the theme class names, such as .`dx-data-row`. Call `fixture.detectChanges`, then wait for the grid to finish rendering before you check the rows.

```ts
import { TestBed } from "@angular/core/testing";
import { OrdersComponent } from "./orders.component";

it("renders one row per order", () => {
  const fixture = TestBed.createComponent(OrdersComponent);
  fixture.detectChanges();
  const rows = fixture.nativeElement.querySelectorAll(".dx-data-row");
  expect(rows.length).toBeGreaterThan(0);
});
```

## 77: How do you change the DevExtreme theme at runtime?

Swap the theme stylesheet. The theme files are plain CSS, so you can replace the href of a link element with the path to another file, such as dx.dark.css. Keep the theme files in the build so they are cached.

## 78: What is the difference between the Generic theme and the Material theme files?

Both come from the same DevExtreme package, in the dist/css folder. Generic files start with dx.light or dx.dark, and Material files start with dx.material followed by a color, such as blue. Pick one theme per app, because two themes loaded together produce conflicting styles.

## 79: What is the compact variant of a theme file?

A compact file has a .compact suffix, such as dx.light.compact.css. It reduces the spacing and the row height of the widgets. Use it for dense data screens, such as a large grid that shows many rows.

## 80: How do you customize a theme with SCSS?

The package ships the theme sources under scss/bundles, with one file for each theme. Import the bundle you want from your global stylesheet with a build tool that compiles SCSS. Override the Sass variables before the import, so the colors and sizes change in the compiled CSS.

## 81: How do you change the locale of a DevExtreme app when the user picks a language?

Call the `locale` function from devextreme/localization with the language code. Load the messages for that language first with `loadMessages`. Call `locale` before the widgets render, because already drawn text can stay in the old language. A page reload after the user picks a language is the simplest fix when the switch happens late.

## 82: How do date and number formats change with the locale?

The date and number formatters read the current `locale`. A format such as `shortDate` on a column shows the date in the order and separators of the active `locale`. Set format on the column, or pass a format object. Do not build date strings yourself, because they will not follow the user's `locale`.

## 83: How do you format a DataGrid column value with a currency?

Set format on the column to currency, or pass an object with type and currency. The formatter uses the active `locale` for the separators. Set precision to control the decimal digits.

```html
<dxi-data-grid-column
  dataField="total"
  dataType="number"
  [format]="{ type: 'currency', currency: 'EUR', precision: 2 }"
></dxi-data-grid-column>
```

## 84: How do you change the text of the built-in DataGrid buttons and messages?

Use the `locale` messages, or use the texts option on the nested tags. The `dxo-data-grid-editing-texts` tag changes the labels of the editing buttons for one grid. Use it when only one grid needs different text, and `loadMessages` when every widget in the app should change together.

## 85: How do you generate the license file as part of a build?

Install the license tool that comes with the core package. The devextreme-license command writes a runtime file that calls `config` with your key. Run the command as a prebuild step, and add the output file to .gitignore, because the file must not be committed.

```json
{
  "scripts": {
    "prebuild": "devextreme-license --out src/devextreme-license.ts --force"
  }
}
```

## 86: How do you set the license key in the code once the tool has written the file?

Import the generated file once, before the app starts. The file calls `config` with the license key. Import it in main.ts, so the key is set before any component renders.

```ts
// main.ts
import "./devextreme-license";
import { bootstrapApplication } from "@angular/platform-browser";
import { AppComponent } from "./app/app.component";

bootstrapApplication(AppComponent);
```

## 87: How do you use the DevExtreme config function in code?

The core `config` function from `devextreme/core/config` sets global options for every widget. It takes an object, and the license key is one of its properties. Call it once at startup, before you create any widget.

```ts
import config from "devextreme/core/config";

config({ licenseKey: "YOUR_KEY_HERE" });
```

## 88: How do you call a DataGrid method from a button in a toolbar?

Use a toolbar item with an `onClick` function that calls the `instance`. The toolbar item runs outside the Angular template, so use an arrow function that holds a reference to the component. Use `viewChild` to find the grid `instance`.

## 89: How do you keep a DataGrid row in sync when another part of the app changes the data?

Push the change through the data store, or call the `instance` method that updates the row. For a plain array, replace the item in the array and assign the array again. For a store, call the store update method, and the grid reloads only that row.

## 90: How do you handle an error from a store in the DataGrid?

Listen to the `onDataErrorOccurred` output. The event fires when a load or a save fails. Show a message to the user from that handler, and log the error. Throw an error from the store method when the server rejects the change.

```html
<dx-data-grid
  [dataSource]="store"
  keyExpr="id"
  (onDataErrorOccurred)="showError($event)"
></dx-data-grid>
```

## 91: How do you run code when the grid finishes drawing?

Listen to the `onContentReady` output. The event fires after each full render, including after `paging` and `sorting`. Use it to set focus, measure the grid, or hide your own loading indicator.

## 92: How do you react to a selection change in a DataGrid?

Listen to the `onSelectionChanged` output. The event data holds the selected keys and the selected rows. Store the selection in a signal, so the rest of the page reacts to it.

```html
<dx-data-grid
  [dataSource]="orders"
  keyExpr="id"
  (onSelectionChanged)="onSelect($event)"
>
  <dxo-data-grid-selection mode="multiple"></dxo-data-grid-selection>
</dx-data-grid>
```

## 93: What is the difference between onRowClick and onCellClick?

`onRowClick` fires when the user clicks anywhere in a data row. `onCellClick` fires for the single cell that was clicked, and its event data includes the column. Use `onCellClick` when only one column should act, such as a link in the name column.

## 94: How do you set the focused row in a DataGrid from code?

Set `focusedRowEnabled` on the grid, then call the `instance` method to focus a row by its key. Listen to `onFocusedRowChanged` to react to the user moving the focus. Keyboard navigation uses the same focus state.

## 95: How do you set default values for new rows?

Use the `onInitNewRow` output to set the values of a new row before the user sees it. The event data holds the row object, and you set its fields there. Use it for default values, such as a status or a date.

## 96: How do you load data for a Scheduler from a server?

Pass a `CustomStore` or an `ArrayStore` to the `dataSource` input. The scheduler reads the appointments from the store, and it asks for a range of dates when the user changes the view. Use the store methods to add, change and delete appointments.

## 97: How do you change the first day of the week in a Scheduler?

Set `firstDayOfWeek` on the scheduler. The value is a number, where 0 is Sunday and 1 is Monday. Set it once for the app, or change it when the user picks a region.

## 98: How do you limit the Scheduler to working hours?

Set `startDayHour` and `endDayHour` on the scheduler. The grid then shows only that range of hours in day and week views. Set them to the hours your business uses, such as 8 to 18.

## 99: How do you use a dx-tree-list with expand and collapse all?

Set `autoExpandAll` to true to open every node when the tree list loads. Call the `expandAll` or `collapseAll` methods on the `instance` later, using the same `instance` access as the `DataGrid`.

## 100: How do you show a row count in the DataGrid footer?

Add a `dxo-data-grid-summary` with a count total item on any column. The total appears in the footer, and it counts the rows that match the current filter. Use a count type rather than a sum when the column holds text.

```html
<dxo-data-grid-summary>
  <dxi-data-grid-total-item
    column="id"
    summaryType="count"
  ></dxi-data-grid-total-item>
</dxo-data-grid-summary>
```

# Advanced Questions (101-150)

## 101: How does DevExtreme Angular decide when to update the widget after an input changes?

Each wrapper component implements `OnChanges` and `DoCheck`. When a bound input changes, the wrapper passes the new value to the widget through the widget option API. A simple option change, such as a new height, updates the existing widget. Check the wrapper's `DoCheck` path first when a change seems to be missed, because it handles changes that Angular does not report through `ngOnChanges`.

## 102: How does the wrapper work with zone.js and with zoneless change detection?

The core package has two zone modes, `ZoneModeWithZone` and `ZonelessMode`. The wrapper checks whether it runs inside an `NgZone`, and it picks the mode from that check. This means zoneless apps are supported in devextreme-angular 26.2, and the wrapper does not need zone.js to run.

```ts
import {
  ApplicationConfig,
  provideZonelessChangeDetection,
} from "@angular/core";

export const appConfig: ApplicationConfig = {
  providers: [provideZonelessChangeDetection()],
};
```

## 103: How should you hold state in an OnPush component that uses DevExtreme outputs?

`OnPush` components only check their template when an input changes or an event from the template fires. State that changes inside a callback from a widget can therefore be missed. Hold that state in signals, and read the signals in the template. A signal update schedules the view for check in both zone and zoneless apps.

```ts
import { ChangeDetectionStrategy, Component, signal } from "@angular/core";
import { DxDataGridModule } from "devextreme-angular/ui/data-grid";

@Component({
  selector: "app-orders-view",
  imports: [DxDataGridModule],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <dx-data-grid
      [dataSource]="orders()"
      keyExpr="id"
      (onSelectionChanged)="picked.set($event.selectedRowsData.length)"
    ></dx-data-grid>
    <p>{{ picked() }} rows selected</p>
  `,
})
export class OrdersViewComponent {
  orders = signal([{ id: 1, total: 40 }]);
  picked = signal(0);
}
```

## 104: A DevExtreme component renders as an empty box. What do you check first?

Check the three things that a widget needs to draw. First, confirm the theme stylesheet is in the styles array of angular.json, because without it the widget has no look. Second, confirm the host element has a height or a width, such as [height]="500" on a `DataGrid`, or a parent with a size. Third, confirm the license key setup runs before the app starts, so the console has no license error.

## 105: How do you render DevExtreme widgets on the server with @angular/ssr?

Import `DxServerModule` from devextreme-angular/server in the server app config. On the server, the module replaces the widget renderer with an Inferno renderer. The widgets render to an HTML string, and that string goes into the page. The browser then starts the widgets again when the client bundle loads.

```ts
import {
  mergeApplicationConfig,
  ApplicationConfig,
  importProvidersFrom,
} from "@angular/core";
import { provideServerRendering } from "@angular/ssr";
import { DxServerModule } from "devextreme-angular/server";
import { appConfig } from "./app.config";

const serverConfig: ApplicationConfig = {
  providers: [provideServerRendering(), importProvidersFrom(DxServerModule)],
};

export const config = mergeApplicationConfig(appConfig, serverConfig);
```

## 106: What is the difference between the server render and the client render of a DevExtreme widget?

The server render produces static markup that looks like the widget, but it has no event handlers. The client then creates the real widget on top of that markup. If the server data and the client data differ, the first client render shows different content. Keep the data the same on both sides, and pass the server data to the browser with `TransferState`.

## 107: What does DxServerTransferStateModule do?

It is a server side helper in the core package that uses Angular `TransferState`. It builds a key for each piece of render state from its arguments. The server writes that state into the page, and the browser can read it on its first render. Use it when you need the browser to match the server output without a second request. Check the typings before you depend on it, because it is an internal helper.

## 108: Why do SSR and hydration need stable keys in a DataGrid?

The server and the client build their rows from the same data, and each row needs a stable key to match. `keyExpr` gives each row that key. Without a stable key, the client can create rows in a different order than the server, and the DOM does not match. Use a stable id, not a random value generated during render.

## 109: How does virtual row rendering differ from virtual scrolling in the DataGrid?

Virtual scrolling is a scrolling mode, set with mode="virtual" on `dxo-data-grid-scrolling`. The scroll mode can be standard, infinite or virtual. The `rowRenderingMode` option on the same scrolling object controls how the rows are drawn. Test the combination with real data, because the best setting depends on row height and column count.

```html
<dx-data-grid [dataSource]="events" keyExpr="id" [height]="500">
  <dxo-data-grid-scrolling
    mode="virtual"
    rowRenderingMode="virtual"
  ></dxo-data-grid-scrolling>
</dx-data-grid>
```

## 110: How do you make a DataGrid fast with 100,000 rows?

Combine three settings. Use remote operations, so the server does the `paging`, `sorting` and filtering. Use virtual scrolling, so the browser renders only the visible rows. Use a fixed height, so the scroll math is simple. Avoid cell templates with many Angular components, because each component adds change detection cost. Measure the change with the browser profiler.

```html
<dx-data-grid
  [dataSource]="store"
  keyExpr="id"
  [height]="600"
  [repaintChangesOnly]="true"
>
  <dxo-data-grid-remote-operations
    [paging]="true"
    [sorting]="true"
    [filtering]="true"
  ></dxo-data-grid-remote-operations>
  <dxo-data-grid-scrolling mode="virtual"></dxo-data-grid-scrolling>
</dx-data-grid>
```

## 111: What does repaintChangesOnly do, and when should you turn it on?

`repaintChangesOnly` tells the grid to update only the rows that changed, instead of redrawing the whole table. It helps when the data changes often, such as in a live feed, because the grid does less work per update. The option is set on the grid.

```html
<dx-data-grid
  [dataSource]="prices"
  keyExpr="symbol"
  [repaintChangesOnly]="true"
></dx-data-grid>
```

## 112: What is the cacheEnabled option on the DataGrid?

`cacheEnabled` lets the grid keep loaded pages in memory, so `paging` back to a page does not call the store again. It applies to remote data. Turn it off when the server data changes outside the grid, because the cache can show old rows until a `refresh`.

```html
<dx-data-grid
  [dataSource]="store"
  keyExpr="id"
  [cacheEnabled]="false"
></dx-data-grid>
```

## 113: How do you safely show HTML content in a DataGrid column?

The `encodeHtml` option on a column controls whether the cell text is treated as HTML. Keep it on for user input, so markup in the data shows as plain text. Render any HTML through a template that uses Angular's sanitizer, not through raw `innerHTML`, so the app stays safe from cross site scripting.

```html
<dxi-data-grid-column
  dataField="note"
  caption="Note"
  [encodeHtml]="true"
></dxi-data-grid-column>
```

## 114: What security risk does the license key in a web bundle create?

The key is part of the client code, so anyone can read it in the browser. The runtime file is built into the bundle for that reason. Treat the key as a license identifier and not as a secret. Keep the generated file out of source control, and check the license terms before you share a build.

## 115: How do you check which DevExtreme version your app uses in production?

Check the installed package version in package.json and in the lock file. The devextreme and devextreme-angular packages must be the same version, because the wrapper depends on the core package API. A mismatch can show up as a missing option or a runtime error in the console.

## 116: What changes when you upgrade devextreme-angular from one major version to the next?

Check the peer dependency range first. Version 26.2 needs Angular 21 or later, so an upgrade of DevExtreme may require an Angular upgrade first. Read the release notes for removed options and renamed events. Then update both packages to the same version, run the build, and test the grid and chart pages.

## 117: How do you migrate a jQuery DevExtreme page to the Angular wrapper?

Map each `jQuery` option to the input with the same name. Map nested option objects to the dxo- tags, and array items to the dxi- tags. Replace the `jQuery` event bindings with the Angular outputs that start with on. Keep the data logic in a service, so the page logic moves into Angular without changing the data layer.

## 118: How do you keep the DataGrid accessible for keyboard users?

The grid supports keyboard navigation through the `keyboardNavigation` option, which is a nested object. Keep it enabled, and set `focusedRowEnabled` when you need a row to be the focus target. Give each action button a text label, so a screen reader can read it. Test the tab order and the arrow key movement in the real browser.

```html
<dx-data-grid [dataSource]="orders" keyExpr="id">
  <dxo-data-grid-keyboard-navigation
    [enabled]="true"
  ></dxo-data-grid-keyboard-navigation>
</dx-data-grid>
```

## 119: How do you support right to left languages in DevExtreme Angular?

Set `rtlEnabled` on the widget or on the grid. The layout then flips the columns and the menus. Set the direction on the document element as well, so the text and the page layout match. Test the popups and the scheduler, because their layout changes the most.

## 120: How does the Scheduler handle time zones?

The scheduler has a `timeZone` option. Set it to an IANA time zone name, such as Europe/Berlin, to show the appointments in that zone. Store the appointments in UTC on the server, and convert them in the view. Mixing local and UTC times in the same store causes shifted appointments.

```html
<dx-scheduler
  [dataSource]="appointments"
  timeZone="Europe/Berlin"
  [currentDate]="today"
></dx-scheduler>
```

## 121: How do you create recurring appointments in the Scheduler?

Add a recurrence rule field to each appointment, and map it with `recurrenceRuleExpr`. The rule uses the `iCalendar` RRULE format, such as FREQ=WEEKLY. The scheduler expands the rule into the instances it shows. Save the rule itself, not every `instance`, so the data stays small.

```ts
// Each appointment stores its rule as an RRULE string.
appointments = [
  {
    text: "Standup",
    startDate: new Date(2027, 0, 4, 9),
    endDate: new Date(2027, 0, 4, 9, 15),
    recurrenceRule: "FREQ=WEEKLY;BYDAY=MO",
  },
];
```

```html
<dx-scheduler
  [dataSource]="appointments"
  recurrenceRuleExpr="recurrenceRule"
  [currentDate]="today"
>
  <dxi-scheduler-view type="week"></dxi-scheduler-view>
</dx-scheduler>
```

## 122: How do you use resources in the Scheduler?

Resources are shared lists, such as rooms or people, that the appointments belong to. Set the resources option with each resource's data source and field expression. Then the scheduler groups the appointments by resource in the day or week view. Keep the resource ids stable, because appointments refer to them.

```ts
rooms = [{ id: 1, text: "Room A", color: "#1e88e5" }];
resources = [{ fieldExpr: "roomId", label: "Room", dataSource: this.rooms }];
```

```html
<dx-scheduler
  [dataSource]="appointments"
  [resources]="resources"
  [currentDate]="today"
></dx-scheduler>
```

## 123: How does chart aggregation help with large data sets?

The `dxo-chart-aggregation` tag groups many points into fewer points before the chart draws them. You set the aggregation method and the interval, such as a day or a month. The chart then draws summaries rather than every raw point. Use it for time series with thousands of rows.

```html
<dx-chart [dataSource]="dailySales">
  <dxo-chart-aggregation [enabled]="true" method="avg"></dxo-chart-aggregation>
  <dxi-chart-series
    argumentField="day"
    valueField="total"
    type="line"
  ></dxi-chart-series>
</dx-chart>
```

## 124: How do you add a custom column to an Excel export?

Use `customizeCell` on the exporter options. The function receives the grid cell and the Excel cell, so you can change the format, the alignment or the value of the Excel cell. Use it to apply a number format that the default export does not know, such as a custom currency.

```ts
await exportDataGrid({
  component: this.grid().instance,
  worksheet,
  customizeCell: ({ gridCell, excelCell }) => {
    if (gridCell?.column?.dataField === "total") {
      excelCell.numFmt = "#,##0.00 €";
    }
  },
});
```

## 125: How do you send an authorization header with an ODataStore request?

Set the `beforeSend` option on the ODataStore. The function receives the request options, which include a headers object, and you can add headers to it. Read the token from a service that the store factory receives, and keep it out of the bundle. Create the store inside a function, because inject only works in an injection context.

```ts
import ODataStore from "devextreme/data/odata/store";
import { AuthService } from "./auth.service";

export function createProductsStore(auth: AuthService): ODataStore {
  return new ODataStore({
    url: "https://localhost:5001/odata/Products",
    key: "ProductID",
    version: 4,
    beforeSend: (options) => {
      options.headers = {
        ...options.headers,
        Authorization: `Bearer ${auth.token()}`,
      };
    },
  });
}
```

## 126: How would you design a DataGrid for a table with a million rows?

Do not send all rows to the browser. Use remote operations, so the server pages, sorts and filters the data. Use a store that reads the load options, such as an ODataStore with $top and $skip, or a `CustomStore` that passes them to your API. Add virtual scrolling for the view, and index the columns you sort and filter on in the database. The browser then holds one page at a time.

```ts
import CustomStore from "devextreme/data/custom_store";

const store = new CustomStore({
  key: "id",
  load: async (options) => {
    // options.skip and options.take hold the requested page.
    const page = await fetchPage(options.skip ?? 0, options.take ?? 50);
    return { data: page.items, totalCount: page.total };
  },
});
```

## 127: How do you detect that another user changed a row before you save your edit?

Send a version value with each row, such as an ETag, a row version or an updated timestamp. The update method of the store sends that value back with the new data. The server rejects the save with a conflict status when the version no longer matches. In the store, throw an error for that status, so the grid shows the error and the user can reload the row.

## 128: How do you record an audit log of grid edits?

Listen to the `onSaved` output. The event fires after the grid saves the changes, and it carries the changed data. Send that data to your audit service from the handler. For a single row, `onRowInserted`, `onRowUpdated` and `onRowRemoved` fire for each change.

```html
<dx-data-grid
  [dataSource]="store"
  keyExpr="id"
  (onRowUpdated)="audit('update', $event)"
  (onRowRemoved)="audit('remove', $event)"
></dx-data-grid>
```

## 129: How do you block an edit before the grid sends it to the store?

Listen to `onRowUpdating`. The event data holds the old and the new values. Set the cancel field of the event to true to stop the update, and show a message to the user. Use this for checks that need the whole row, such as a budget rule.

```html
<dx-data-grid
  [dataSource]="budgets"
  keyExpr="id"
  (onRowUpdating)="checkBudget($event)"
></dx-data-grid>
```

```ts
checkBudget(e: { newData: { amount?: number }; cancel: boolean }): void {
  if ((e.newData.amount ?? 0) > 10000) {
    e.cancel = true;
  }
}
```

## 130: How do you add drag and drop to reorder rows in a DataGrid?

Turn on the `rowDragging` option, or add the `dxo-data-grid-row-dragging` tag, and set `allowReordering` to true. Handle the `onReorder` event to move the item in your data. Update the sort order on the server, because the grid only moves rows on screen.

```html
<dx-data-grid [dataSource]="tasks" keyExpr="id" (onReorder)="onReorder($event)">
  <dxo-data-grid-row-dragging
    [allowReordering]="true"
  ></dxo-data-grid-row-dragging>
</dx-data-grid>
```

## 131: How do you customize how an appointment looks in the Scheduler?

Use the `appointmentTemplate` option with a *`dxTemplate`. The template receives the appointment data, so you can show the title, the owner and a status badge. Keep the template light, because the scheduler renders it for every visible appointment.

```html
<dx-scheduler
  [dataSource]="appointments"
  appointmentTemplate="appointmentTemplate"
  [currentDate]="today"
>
  <div *dxTemplate="let item of 'appointmentTemplate'">
    <strong>{{ item.appointmentData.text }}</strong>
  </div>
</dx-scheduler>
```

## 132: How do you connect a PivotGrid to an OLAP cube?

Use the XMLA store from devextreme/ui/pivot_grid/xmla_store. It sends the pivot requests to an XMLA server, such as an analysis services cube. The pivot grid then shows the cube fields, and the server runs the aggregation. Use it when the data lives in an OLAP model and not in a flat array.

## 133: How do you keep the bundle small when you use only a few DevExtreme components?

Import each component from its own subpath, such as devextreme-angular/ui/data-grid, instead of the root package. The devextreme-angular package declares `sideEffects` as false, so build tools can drop the parts you do not use. Avoid importing the whole devextreme/bundles/dx.all package, because it pulls every widget in.

## 134: Why must you avoid two copies of the devextreme package in one app?

Two copies mean two widget registries and two global configs. A license key set on one copy does not apply to the other, and the components can call the wrong version of a helper. In a monorepo, hoist the package to one version, and check the lock file for duplicates.

## 135: How do you test DevExtreme grids in an end to end test?

Use the class names from the theme, such as .`dx-datagrid` for the grid and .`dx-data-row` for a row, because they are stable across the app. Wait for the grid to finish loading before you read the rows. Use `onContentReady` in the app to set a ready flag that the test can wait for.

```ts
import { test, expect } from "@playwright/test";

test("orders grid shows rows", async ({ page }) => {
  await page.goto("/orders");
  await expect(page.locator(".dx-datagrid .dx-data-row").first()).toBeVisible();
});
```

## 136: Why should you avoid creating a new dataSource object in each change detection cycle?

A new object looks like a change to the wrapper, so the grid reloads its data on every check. That causes extra requests, flicker and lost scroll position. Create the store or the array once, keep the reference, and change it only when the data changes. A getter in the template that builds an array has the same problem.

## 137: How do you use Angular signals as the source of a DevExtreme input?

Read the signal in the template with parentheses, such as [`dataSource`]="orders()". The wrapper receives the current value on each change. Do not pass the signal object itself, because the widget expects an array or a store. For a value that the user changes, update the signal from the output handler.

```ts
import { Component, signal } from "@angular/core";
import { DxDataGridModule } from "devextreme-angular/ui/data-grid";

@Component({
  selector: "app-live-orders",
  imports: [DxDataGridModule],
  template: `<dx-data-grid
    [dataSource]="orders()"
    keyExpr="id"
  ></dx-data-grid>`,
})
export class LiveOrdersComponent {
  orders = signal([{ id: 1, total: 40 }]);
}
```

## 138: How do you clean up a store subscription when the page closes?

Use the `onDisposing` output of the grid, and unsubscribe from your own observables there. The wrapper disposes the widget when the component is destroyed, so the event is the right place for widget related cleanup. Subscriptions from your own services still need to be cleaned up with `takeUntilDestroyed` or `ngOnDestroy`.

## 139: How do you pass a custom loading state from a CustomStore to the page?

Use the `onLoaded` hook of the `CustomStore` when the load finishes, and set your own flag there. Pair it with a loading flag that you set before the request. The page can then show a skeleton or a banner while the grid loads, and the flag stays in your component.

```ts
import { signal } from "@angular/core";
import CustomStore from "devextreme/data/custom_store";

export class OrdersPageComponent {
  loading = signal(true);

  orders = new CustomStore({
    key: "id",
    load: () => fetchOrders(),
    onLoaded: () => this.loading.set(false),
  });
}
```

## 140: How do you handle a long running export without blocking the UI?

Export in the browser with `exportDataGrid`, and keep the call async. Show a progress indicator before the call and hide it in a finally block, so an error still clears it. For very large files, export on the server instead, because the browser has to hold every row in memory.

## 141: How do you show the column chooser in a DataGrid?

Add a `dxo-data-grid-column-chooser` tag and set enabled to true. The user can then open the chooser and show or hide columns. Its title and the search and selection behavior are set in the nested column chooser options.

```html
<dx-data-grid [dataSource]="orders" keyExpr="id">
  <dxo-data-grid-column-chooser [enabled]="true"></dxo-data-grid-column-chooser>
</dx-data-grid>
```

## 142: Why does the DataGrid column width behave differently in a hidden tab?

A grid that starts hidden has no width to measure, so its columns can render too narrow. When the tab shows, the grid must recalculate its layout. Call `repaint` on the `instance` after the tab becomes visible, or set a fixed width on the grid.

## 143: How do you show totals for a group in a DataGrid?

Add a `dxo-data-grid-summary` with a group item. Use the `dxi-data-grid-group-item` tag, set the column and the summary type, and set `showInGroupFooter` or `alignByColumn` as needed. The total appears under each group, and the grid recalculates it when the filter changes.

## 144: How do you handle a change in the data that the grid does not know about?

Call `refresh` on the `instance` after the change, or update the store and let the grid reload. A plain array that you mutate in place needs a new reference or a `refresh` call. A remote store needs the reload, because the grid caches the pages it already loaded.

## 145: How do you keep a DataGrid responsive while the user types a filter?

Debounce the text before it reaches the store. With remote operations, a filter change sends a request, so a request for every key press adds load to the server. Keep the typed text in a signal, wait a short pause after the last key press, and then apply the filter once.

## 146: How do you handle a Scheduler appointment that overlaps with another one?

Decide the rule first, such as one room cannot hold two meetings at once. The scheduler only draws the appointments that exist in its store, so it does not block the overlap by itself. Check overlaps in the save handler and on the server, because a second user can create a conflict from another client.

## 147: How do you add DevExtreme to an existing Angular app with the CLI?

Run the add command from the project root. The CLI runs the install schematic from the devextreme-schematics package. That schematic adds devextreme and devextreme-angular as dependencies, adds devextreme-cli, devextreme-themebuilder and sass-embedded as dev dependencies, and adds the default stylesheet to the styles array in angular.json. The stylesheet it adds is node_modules/devextreme/dist/css/dx.fluent.blue.light.css. If package.json has a build-themes script, the schematic runs it after the install.

```bash
npx devextreme add devextreme-angular
```

## 148: How do you build a custom theme with the CLI?

Export the theme metadata first with export-theme-meta. It writes a JSON file that lists the theme variables for a base theme, such as generic.light. Edit the values in that file, then run build-theme with --input-file set to your JSON and --output-file set to the CSS file. The CLI uses the devextreme-themebuilder package to do the compile step. Use --make-swatch to scope the rules to a swatch class, and --widgets to include only the widgets you use.

```bash
npx devextreme export-theme-meta --base-theme generic.light --output-file src/themes/my-theme.json
npx devextreme build-theme --input-file src/themes/my-theme.json --output-file src/themes/my-theme.css --output-color-scheme my-brand
```

## 149: What is the difference between build-theme and export-theme-vars?

The build-theme command compiles the full CSS for a theme. The export-theme-vars command writes the theme variables as a Less or SCSS file, so your own stylesheet can reuse the palette and sizes. Its output format comes from the extension of --output-file, or from --output-format. Add --base to export only the base variables that the derived variables are built from. Use export-theme-vars when your own styles need the theme values, and build-theme when you need the CSS.

```bash
npx devextreme export-theme-vars --base-theme generic.light --output-format scss --output-file src/styles/theme-vars.scss
```

## 150: How do you load a custom theme in an Angular app?

Add the built CSS file to the styles array in angular.json, in place of the default dx.fluent.blue.light.css entry that the install adds. Build the theme with --make-swatch when you need to scope it to a container. The CLI then prints the swatch class name to add to that container. Keep one unscoped theme loaded per page, because two global themes produce conflicting styles.

```json
{
  "projects": {
    "my-app": {
      "architect": {
        "build": {
          "options": {
            "styles": ["src/themes/my-theme.css", "src/styles.css"]
          }
        }
      }
    }
  }
}
```
