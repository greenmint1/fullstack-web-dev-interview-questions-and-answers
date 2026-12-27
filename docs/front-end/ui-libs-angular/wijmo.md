# Wijmo Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 questions on Wijmo used with Angular: 50 easy, 50 moderate and 50 advanced. It targets Wijmo 5.20262 (the 2026 v1 release, build 5.20262.60) and the `@mescius` npm scope. Code samples use standalone Angular components with signals and the `wj-` component tags from the `@mescius/wijmo.angular2.*` packages.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Wijmo, and what does it include for Angular developers?](#1-what-is-wijmo-and-what-does-it-include-for-angular-developers)
- [2: Which npm packages do you install to use FlexGrid in an Angular app?](#2-which-npm-packages-do-you-install-to-use-flexgrid-in-an-angular-app)
- [3: What is the @mescius/wijmo.angular2.all package?](#3-what-is-the-mesciuswijmoangular2all-package)
- [4: Why does Wijmo use separate npm packages for each module?](#4-why-does-wijmo-use-separate-npm-packages-for-each-module)
- [5: Which package provides the CSS and themes for Wijmo?](#5-which-package-provides-the-css-and-themes-for-wijmo)
- [6: How do you add Wijmo styles to an Angular project?](#6-how-do-you-add-wijmo-styles-to-an-angular-project)
- [7: How do you use the FlexGrid component in a standalone Angular component?](#7-how-do-you-use-the-flexgrid-component-in-a-standalone-angular-component)
- [8: What does binding do on a wj-flex-grid-column?](#8-what-does-binding-do-on-a-wj-flex-grid-column)
- [9: What is the header input of a column?](#9-what-is-the-header-input-of-a-column)
- [10: What does autoGenerateColumns do on FlexGrid?](#10-what-does-autogeneratecolumns-do-on-flexgrid)
- [11: How do you format a number in a Wijmo column?](#11-how-do-you-format-a-number-in-a-wijmo-column)
- [12: How do you set the width of a column?](#12-how-do-you-set-the-width-of-a-column)
- [13: How do you make a column read-only?](#13-how-do-you-make-a-column-read-only)
- [14: How do you turn off sorting on the grid?](#14-how-do-you-turn-off-sorting-on-the-grid)
- [15: What does selectionMode control?](#15-what-does-selectionmode-control)
- [16: How do you read the selected rows or items?](#16-how-do-you-read-the-selected-rows-or-items)
- [17: How do you get a reference to a FlexGrid in Angular code?](#17-how-do-you-get-a-reference-to-a-flexgrid-in-angular-code)
- [18: What is autoSizeColumns and when do you call it?](#18-what-is-autosizecolumns-and-when-do-you-call-it)
- [19: What is the wj-flex-grid-column-group element?](#19-what-is-the-wj-flex-grid-column-group-element)
- [20: What is a CollectionView, and why is it used with Wijmo?](#20-what-is-a-collectionview-and-why-is-it-used-with-wijmo)
- [21: How do you get the CollectionView of a FlexGrid?](#21-how-do-you-get-the-collectionview-of-a-flexgrid)
- [22: How do you sort data in code through a CollectionView?](#22-how-do-you-sort-data-in-code-through-a-collectionview)
- [23: How do you filter rows in a CollectionView?](#23-how-do-you-filter-rows-in-a-collectionview)
- [24: What does currentItem mean in a CollectionView?](#24-what-does-currentitem-mean-in-a-collectionview)
- [25: How do you show a Wijmo ComboBox in Angular?](#25-how-do-you-show-a-wijmo-combobox-in-angular)
- [26: How do you display dates in a Wijmo grid column?](#26-how-do-you-display-dates-in-a-wijmo-grid-column)
- [27: How do you freeze columns and rows in FlexGrid?](#27-how-do-you-freeze-columns-and-rows-in-flexgrid)
- [28: What is stickyHeaders in FlexGrid?](#28-what-is-stickyheaders-in-flexgrid)
- [29: What does headersVisibility control?](#29-what-does-headersvisibility-control)
- [30: How do you show alternating row colors?](#30-how-do-you-show-alternating-row-colors)
- [31: What is the group panel?](#31-what-is-the-group-panel)
- [32: What happens if you forget to import wijmo.styles CSS?](#32-what-happens-if-you-forget-to-import-wijmostyles-css)
- [33: Which Wijmo theme files are included in the styles package?](#33-which-wijmo-theme-files-are-included-in-the-styles-package)
- [34: How do you customize the theme colors?](#34-how-do-you-customize-the-theme-colors)
- [35: What does setLicenseKey do?](#35-what-does-setlicensekey-do)
- [36: What happens when there is no license key?](#36-what-happens-when-there-is-no-license-key)
- [37: What is the Angular wj- prefix?](#37-what-is-the-angular-wj--prefix)
- [38: Why are Wijmo Angular inputs and outputs written in camel case in templates?](#38-why-are-wijmo-angular-inputs-and-outputs-written-in-camel-case-in-templates)
- [39: How do you respond to a grid selection change in Angular?](#39-how-do-you-respond-to-a-grid-selection-change-in-angular)
- [40: What is WjInputNumber used for?](#40-what-is-wjinputnumber-used-for)
- [41: What input types does Wijmo provide for dates?](#41-what-input-types-does-wijmo-provide-for-dates)
- [42: What does wj-input-mask do?](#42-what-does-wj-input-mask-do)
- [43: How do you show a multi-select drop-down in Wijmo?](#43-how-do-you-show-a-multi-select-drop-down-in-wijmo)
- [44: What is wj-list-box used for?](#44-what-is-wj-list-box-used-for)
- [45: What is wj-menu?](#45-what-is-wj-menu)
- [46: What is a FlexChart in Wijmo?](#46-what-is-a-flexchart-in-wijmo)
- [47: How do you make a simple column chart in Angular?](#47-how-do-you-make-a-simple-column-chart-in-angular)
- [48: How do you set the chart type in FlexChart?](#48-how-do-you-set-the-chart-type-in-flexchart)
- [49: What is a FlexPie?](#49-what-is-a-flexpie)
- [50: What is a LinearGauge or RadialGauge in Wijmo?](#50-what-is-a-lineargauge-or-radialgauge-in-wijmo)

### Moderate Questions (51-100)

- [51: What is a cell template in Wijmo, and how do you add one in Angular?](#51-what-is-a-cell-template-in-wijmo-and-how-do-you-add-one-in-angular)
- [52: Which cellType values can a cell template target?](#52-which-celltype-values-can-a-cell-template-target)
- [53: What context variables does a cell template receive?](#53-what-context-variables-does-a-cell-template-receive)
- [54: What is the difference between a cell template and formatItem?](#54-what-is-the-difference-between-a-cell-template-and-formatitem)
- [55: How do you use formatItem to color negative numbers?](#55-how-do-you-use-formatitem-to-color-negative-numbers)
- [56: What is the itemFormatter property, and how does it differ from formatItem?](#56-what-is-the-itemformatter-property-and-how-does-it-differ-from-formatitem)
- [57: How do you show a drop-down in one grid column?](#57-how-do-you-show-a-drop-down-in-one-grid-column)
- [58: How do you validate a cell edit before it is saved?](#58-how-do-you-validate-a-cell-edit-before-it-is-saved)
- [59: What is the beginningEdit event for?](#59-what-is-the-beginningedit-event-for)
- [60: What is the difference between cellEditEnding and cellEditEnded?](#60-what-is-the-difference-between-celleditending-and-celleditended)
- [61: How do you add a new row to a grid bound to a CollectionView?](#61-how-do-you-add-a-new-row-to-a-grid-bound-to-a-collectionview)
- [62: What does trackChanges do on a CollectionView?](#62-what-does-trackchanges-do-on-a-collectionview)
- [63: How do you group rows by a column in code?](#63-how-do-you-group-rows-by-a-column-in-code)
- [64: How do you add paging to a CollectionView?](#64-how-do-you-add-paging-to-a-collectionview)
- [65: What is wj-flex-grid-filter?](#65-what-is-wj-flex-grid-filter)
- [66: How do you show a sparkline in a grid cell?](#66-how-do-you-show-a-sparkline-in-a-grid-cell)
- [67: What does CellMaker.makeLink do?](#67-what-does-cellmakermakelink-do)
- [68: How do you make a tree grid in FlexGrid?](#68-how-do-you-make-a-tree-grid-in-flexgrid)
- [69: How do you merge cells that have the same value?](#69-how-do-you-merge-cells-that-have-the-same-value)
- [70: What does allowResizing and allowDragging do?](#70-what-does-allowresizing-and-allowdragging-do)
- [71: How do you let users copy grid cells to the clipboard?](#71-how-do-you-let-users-copy-grid-cells-to-the-clipboard)
- [72: How do you read the value of a cell in code?](#72-how-do-you-read-the-value-of-a-cell-in-code)
- [73: How do you apply a theme change at run time?](#73-how-do-you-apply-a-theme-change-at-run-time)
- [74: Why should you call dispose on Wijmo controls created in code?](#74-why-should-you-call-dispose-on-wijmo-controls-created-in-code)
- [75: What is lazyRender on FlexGrid?](#75-what-is-lazyrender-on-flexgrid)
- [76: How does [(ngModel)] work with Wijmo input controls?](#76-how-does-ngmodel-work-with-wijmo-input-controls)
- [77: Can you bind a Wijmo input to a reactive form control?](#77-can-you-bind-a-wijmo-input-to-a-reactive-form-control)
- [78: How do you add a button to a grid column without writing a template?](#78-how-do-you-add-a-button-to-a-grid-column-without-writing-a-template)
- [79: How do you change the culture used for numbers and dates?](#79-how-do-you-change-the-culture-used-for-numbers-and-dates)
- [80: What is wijmo.culture.Globalize used for?](#80-what-is-wijmocultureglobalize-used-for)
- [81: Why do some formatted numbers look wrong after a culture change?](#81-why-do-some-formatted-numbers-look-wrong-after-a-culture-change)
- [82: How do you add an axis title to a FlexChart?](#82-how-do-you-add-an-axis-title-to-a-flexchart)
- [83: How do you show data labels on a FlexChart?](#83-how-do-you-show-data-labels-on-a-flexchart)
- [84: How do you set the legend position?](#84-how-do-you-set-the-legend-position)
- [85: How do you change the colors of a FlexChart series?](#85-how-do-you-change-the-colors-of-a-flexchart-series)
- [86: How do you let the user select a data point in a chart?](#86-how-do-you-let-the-user-select-a-data-point-in-a-chart)
- [87: How do you make a pie chart in Angular?](#87-how-do-you-make-a-pie-chart-in-angular)
- [88: How do you bind a value to a LinearGauge?](#88-how-do-you-bind-a-value-to-a-lineargauge)
- [89: What is a BulletGraph, and how does it differ from a LinearGauge?](#89-what-is-a-bulletgraph-and-how-does-it-differ-from-a-lineargauge)
- [90: How do you export a FlexGrid to Excel?](#90-how-do-you-export-a-flexgrid-to-excel)
- [91: How do you export a FlexGrid to PDF?](#91-how-do-you-export-a-flexgrid-to-pdf)
- [92: How do you load an Excel file into a FlexGrid?](#92-how-do-you-load-an-excel-file-into-a-flexgrid)
- [93: What is FlexGridXlsxConverter.saveAsync for?](#93-what-is-flexgridxlsxconvertersaveasync-for)
- [94: What is a PivotEngine?](#94-what-is-a-pivotengine)
- [95: How do you make a pivot table in Angular?](#95-how-do-you-make-a-pivot-table-in-angular)
- [96: What is the viewDefinition property on a pivot engine?](#96-what-is-the-viewdefinition-property-on-a-pivot-engine)
- [97: How does a PivotGrid differ from a FlexGrid?](#97-how-does-a-pivotgrid-differ-from-a-flexgrid)
- [98: What is a FlexSheet?](#98-what-is-a-flexsheet)
- [99: How do you load a FlexSheet with formulas enabled?](#99-how-do-you-load-a-flexsheet-with-formulas-enabled)
- [100: How do you style a column's cells with CSS classes?](#100-how-do-you-style-a-columns-cells-with-css-classes)

### Advanced Questions (101-150)

- [101: How does FlexGrid handle large data sets?](#101-how-does-flexgrid-handle-large-data-sets)
- [102: What is the difference between passing an array and a CollectionView to itemsSource?](#102-what-is-the-difference-between-passing-an-array-and-a-collectionview-to-itemssource)
- [103: How do you apply many changes to a CollectionView without redrawing after each one?](#103-how-do-you-apply-many-changes-to-a-collectionview-without-redrawing-after-each-one)
- [104: Why does FlexGrid need a new array reference to update in Angular?](#104-why-does-flexgrid-need-a-new-array-reference-to-update-in-angular)
- [105: What is an ObservableArray, and when is it useful?](#105-what-is-an-observablearray-and-when-is-it-useful)
- [106: Does Wijmo work with zoneless Angular?](#106-does-wijmo-work-with-zoneless-angular)
- [107: Which Angular version does the Wijmo 2026 v1 wrapper need?](#107-which-angular-version-does-the-wijmo-2026-v1-wrapper-need)
- [108: Can Wijmo render on the server with Angular SSR?](#108-can-wijmo-render-on-the-server-with-angular-ssr)
- [109: What causes a hydration mismatch with Wijmo?](#109-what-causes-a-hydration-mismatch-with-wijmo)
- [110: Is it safe to show HTML from the server in a grid cell?](#110-is-it-safe-to-show-html-from-the-server-in-a-grid-cell)
- [111: How do you make a grid accessible to screen readers?](#111-how-do-you-make-a-grid-accessible-to-screen-readers)
- [112: How do keyboard users move through a FlexGrid?](#112-how-do-keyboard-users-move-through-a-flexgrid)
- [113: What does Wijmo's license cover?](#113-what-does-wijmos-license-cover)
- [114: How does the license key check work?](#114-how-does-the-license-key-check-work)
- [115: What is the GrapeCity to MESCIUS rename, and what do you need to change?](#115-what-is-the-grapecity-to-mescius-rename-and-what-do-you-need-to-change)
- [116: Why must all Wijmo packages use the same version?](#116-why-must-all-wijmo-packages-use-the-same-version)
- [117: How do you upgrade Wijmo across a major Angular version?](#117-how-do-you-upgrade-wijmo-across-a-major-angular-version)
- [118: Are the Angular wrappers standalone components?](#118-are-the-angular-wrappers-standalone-components)
- [119: How do you export a very large grid without freezing the page?](#119-how-do-you-export-a-very-large-grid-without-freezing-the-page)
- [120: What does PdfWebWorker do?](#120-what-does-pdfwebworker-do)
- [121: How do you keep chart updates fast when data arrives often?](#121-how-do-you-keep-chart-updates-fast-when-data-arrives-often)
- [122: What is DirectiveCellFactory in the Angular grid package?](#122-what-is-directivecellfactory-in-the-angular-grid-package)
- [123: How do you replace the cell factory for a custom cell type?](#123-how-do-you-replace-the-cell-factory-for-a-custom-cell-type)
- [124: What does getCellElement return, and when do you use it?](#124-what-does-getcellelement-return-and-when-do-you-use-it)
- [125: What is preserveSelectedState on FlexGrid?](#125-what-is-preserveselectedstate-on-flexgrid)
- [126: How do you add server-side paging to a FlexGrid?](#126-how-do-you-add-server-side-paging-to-a-flexgrid)
- [127: How do you sort on the server instead of in the browser?](#127-how-do-you-sort-on-the-server-instead-of-in-the-browser)
- [128: How do you save only the edited rows of a grid?](#128-how-do-you-save-only-the-edited-rows-of-a-grid)
- [129: How do you validate a whole form of edits before saving?](#129-how-do-you-validate-a-whole-form-of-edits-before-saving)
- [130: How do you provide a custom editor for one column?](#130-how-do-you-provide-a-custom-editor-for-one-column)
- [131: How do you group column headers, and collapse them?](#131-how-do-you-group-column-headers-and-collapse-them)
- [132: How do you keep a column order and width after a page reload?](#132-how-do-you-keep-a-column-order-and-width-after-a-page-reload)
- [133: How do you test a Wijmo grid with unit tests?](#133-how-do-you-test-a-wijmo-grid-with-unit-tests)
- [134: How do you test edits end to end?](#134-how-do-you-test-edits-end-to-end)
- [135: What is the common cause of memory leaks with Wijmo?](#135-what-is-the-common-cause-of-memory-leaks-with-wijmo)
- [136: How do you show the user's selection count in the page?](#136-how-do-you-show-the-users-selection-count-in-the-page)
- [137: How do you print a FlexGrid?](#137-how-do-you-print-a-flexgrid)
- [138: How do you put a chart and a grid side by side and keep them in sync?](#138-how-do-you-put-a-chart-and-a-grid-side-by-side-and-keep-them-in-sync)
- [139: How do you handle a huge number of chart series?](#139-how-do-you-handle-a-huge-number-of-chart-series)
- [140: What is legendToggle on a chart?](#140-what-is-legendtoggle-on-a-chart)
- [141: How do you update a chart in real time?](#141-how-do-you-update-a-chart-in-real-time)
- [142: How do you show a gauge inside a grid cell?](#142-how-do-you-show-a-gauge-inside-a-grid-cell)
- [143: How does the Wijmo theme CSS load order matter?](#143-how-does-the-wijmo-theme-css-load-order-matter)
- [144: How do you use Wijmo with tree-shaking in a standalone app?](#144-how-do-you-use-wijmo-with-tree-shaking-in-a-standalone-app)
- [145: How do you lazy load a page with a Wijmo grid?](#145-how-do-you-lazy-load-a-page-with-a-wijmo-grid)
- [146: How do you read the current cell in a template event?](#146-how-do-you-read-the-current-cell-in-a-template-event)
- [147: How do you copy a selection to the clipboard with a custom format?](#147-how-do-you-copy-a-selection-to-the-clipboard-with-a-custom-format)
- [148: How do you mark a column as required?](#148-how-do-you-mark-a-column-as-required)
- [149: How do you use Wijmo from plain JavaScript inside an Angular app?](#149-how-do-you-use-wijmo-from-plain-javascript-inside-an-angular-app)
- [150: What are the trade-offs of choosing Wijmo for an Angular project?](#150-what-are-the-trade-offs-of-choosing-wijmo-for-an-angular-project)

---

# Easy Questions (1-50)

## 1: What is Wijmo, and what does it include for Angular developers?

Wijmo is a commercial UI component library from MESCIUS. It has a data grid (FlexGrid), input controls, charts, gauges, a pivot engine, a spreadsheet control (FlexSheet), and export libraries for Excel and PDF. The core is framework-free JavaScript. For Angular, Wijmo ships wrapper packages that expose each control as a `wj-` element, such as `<wj-flex-grid>`.

## 2: Which npm packages do you install to use FlexGrid in an Angular app?

Install the Angular wrapper for the grid. It depends on the core and grid packages, so they install with it.

```bash
npm install @mescius/wijmo.angular2.grid @mescius/wijmo.styles
```

The `@mescius/wijmo.angular2.all` package is a meta package that pulls in every Angular wrapper. Use it when you want all controls and do not care about bundle size.

## 3: What is the @mescius/wijmo.angular2.all package?

It is a meta package with no code of its own. It depends on the core library and on every `@mescius/wijmo.angular2.*` wrapper, including grid, input, chart, gauge, olap and sheet. It is convenient for evaluation. For production, install only the packages you use, because each control adds to your bundle.

## 4: Why does Wijmo use separate npm packages for each module?

Each module, such as `wijmo.grid`, `wijmo.input` or `wijmo.chart`, is its own package with its own version. This lets you ship only the controls your app uses. The version numbers match across all Wijmo packages, so you should install the same version of each one, for example `5.20262.60`.

## 5: Which package provides the CSS and themes for Wijmo?

`@mescius/wijmo.styles`. It contains `wijmo.css`, `wijmo-core.css`, and a `themes` folder with files such as `wijmo.theme.material.css`, `wijmo.theme.dark.css` and `wijmo.theme.highcontrast.css`. The package also has SCSS sources in `wijmo.scss` and `misc/_variables.scss`.

## 6: How do you add Wijmo styles to an Angular project?

Add the CSS file to the `styles` array in `angular.json`, or import it in your global stylesheet.

```json
{
  "projects": {
    "app": {
      "architect": {
        "build": {
          "options": {
            "styles": [
              "node_modules/@mescius/wijmo.styles/wijmo.css",
              "node_modules/@mescius/wijmo.styles/themes/wijmo.theme.material.css",
              "src/styles.css"
            ]
          }
        }
      }
    }
  }
}
```

## 7: How do you use the FlexGrid component in a standalone Angular component?

Import `WjFlexGrid` and `WjFlexGridColumn` from the grid wrapper, and list them in the component's `imports`. Set `[itemsSource]` to an array. Each `<wj-flex-grid-column>` maps one property of the item with `binding` and sets its title with `header`.

```typescript
import { Component } from "@angular/core";
import { WjFlexGrid, WjFlexGridColumn } from "@mescius/wijmo.angular2.grid";

@Component({
  selector: "app-sales-grid",
  imports: [WjFlexGrid, WjFlexGridColumn],
  template: `
    <wj-flex-grid [itemsSource]="rows">
      <wj-flex-grid-column binding="country" header="Country" [width]="180" />
      <wj-flex-grid-column binding="sales" header="Sales" format="n0" />
    </wj-flex-grid>
  `,
})
export class SalesGridComponent {
  rows = [
    { country: "Germany", sales: 1200 },
    { country: "Japan", sales: 980 },
  ];
}
```

## 8: What does binding do on a wj-flex-grid-column?

It names the property of each data item that the column shows. A nested path such as `address.city` also works. If you leave `binding` out, the column has no data source, and it shows nothing unless you set a cell template.

## 9: What is the header input of a column?

It sets the text in the column header. The value is a plain string. The `name` input is a separate value that you can use to look up the column later with `grid.getColumn(name)`.

## 10: What does autoGenerateColumns do on FlexGrid?

When it is `true`, the grid builds columns from the properties of the first item in `itemsSource`. It is the default. Set it to `false` when you list the columns yourself with `<wj-flex-grid-column>`, because that gives you control over order, width and formatting.

```html
<wj-flex-grid [itemsSource]="rows" [autoGenerateColumns]="false">
  <wj-flex-grid-column binding="sales" header="Sales" format="c2" />
</wj-flex-grid>
```

## 11: How do you format a number in a Wijmo column?

Set the `format` input on the column. Wijmo uses its own format strings, which are close to Excel formats. For example, `n0` shows a whole number with a thousands separator, `n2` shows two decimals, `c2` shows a currency value, and `p1` shows a percentage with one decimal.

## 12: How do you set the width of a column?

Use the `width` input. A number is a fixed size in pixels. The string `*` makes the column share the remaining space, and `2*` gives it twice the share of a `*` column. You can also limit it with `minWidth` and `maxWidth`.

## 13: How do you make a column read-only?

Set `[isReadOnly]="true"` on the column. To make the whole grid read-only, set `[isReadOnly]="true"` on `<wj-flex-grid>`. The grid-level setting wins over the column settings for editing.

## 14: How do you turn off sorting on the grid?

Set `[allowSorting]="false"` on `<wj-flex-grid>`. To turn sorting off for a single column, set `[allowSorting]="false"` on that `<wj-flex-grid-column>`. Leave it on to let the user click a header to sort.

## 15: What does selectionMode control?

It controls how a user can select cells or rows. The enum is `SelectionMode`, and it has values such as `None`, `Cell`, `CellRange`, `Row`, `RowRange` and `ListBox`. Set `selectionMode` to `Row` or `RowRange` to select whole rows.

```typescript
import { SelectionMode } from "@mescius/wijmo.grid";

rowsMode = SelectionMode.RowRange;
```

```html
<wj-flex-grid [itemsSource]="rows" [selectionMode]="rowsMode"></wj-flex-grid>
```

## 16: How do you read the selected rows or items?

Read `grid.selectedItems` to get the data objects for the selected rows. Read `grid.selectedRows` to get the `Row` objects. In an Angular template, get a reference to the grid with a template variable or `@ViewChild`, then read those properties. Listen to `(selectionChanged)` to react when the selection changes.

## 17: How do you get a reference to a FlexGrid in Angular code?

Use `viewChild` with the component class that the wrapper exports, which is `WjFlexGrid`. The wrapper extends `wijmo.grid.FlexGrid`, so you can call every core method on it.

```typescript
import { Component, viewChild, AfterViewInit } from "@angular/core";
import { WjFlexGrid } from "@mescius/wijmo.angular2.grid";

@Component({
  selector: "app-grid-tools",
  imports: [WjFlexGrid],
  template: `<wj-flex-grid #grid [itemsSource]="rows"></wj-flex-grid>`,
})
export class GridToolsComponent implements AfterViewInit {
  grid = viewChild.required<WjFlexGrid>("grid");
  rows = [{ id: 1, name: "Ada" }];

  ngAfterViewInit(): void {
    this.grid().autoSizeColumns();
  }
}
```

## 18: What is autoSizeColumns and when do you call it?

`autoSizeColumns()` resizes every column to fit its content and header. Call it after the data loads, or after the grid is first displayed. It measures the rendered content, so call it after the grid is in the DOM. Use `autoSizeColumn(index)` for a single column.

## 19: What is the wj-flex-grid-column-group element?

It groups several columns under one shared header. It is used for multi-level headers. Put `<wj-flex-grid-column>` elements inside it, and give the group a `header`.

## 20: What is a CollectionView, and why is it used with Wijmo?

`CollectionView` is a Wijmo wrapper around an array. It adds sorting, filtering, grouping, paging, current item tracking and edit tracking. Controls such as FlexGrid, ComboBox and ListBox bind to a collection view. You can pass a plain array, and the grid wraps it in a `CollectionView` for you. You can also create one yourself when you need to call its methods.

```typescript
import { CollectionView } from "@mescius/wijmo";

const view = new CollectionView(this.rows, { trackChanges: true });
```

## 21: How do you get the CollectionView of a FlexGrid?

Read `grid.collectionView`. The grid sets this property when `itemsSource` is assigned. If you pass a `CollectionView` as `itemsSource`, the grid uses that same object. This is useful when you need to sort or filter the data from outside the grid.

## 22: How do you sort data in code through a CollectionView?

Add a `SortDescription` to `view.sortDescriptions`. The constructor takes the property name and a boolean for ascending order. Call `view.sortDescriptions.clear()` first if you want only one sort.

```typescript
import { CollectionView, SortDescription } from "@mescius/wijmo";

const view = new CollectionView(this.rows);
view.sortDescriptions.clear();
view.sortDescriptions.push(new SortDescription("sales", false));
```

## 23: How do you filter rows in a CollectionView?

Set `view.filter` to a function that returns `true` for rows to keep. The function receives each item. After you change the filter, Wijmo refreshes the view on its own.

```typescript
view.filter = (item: any) => item.sales > 500;
```

To remove the filter, set `view.filter = null`.

## 24: What does currentItem mean in a CollectionView?

It is the item that has focus in the collection, which is the selected item for single-selection controls. Set `view.moveCurrentTo(item)` to change it, or `view.moveCurrentToPosition(index)` to move by index. Listen to `view.currentChanged` to react when it changes.

## 25: How do you show a Wijmo ComboBox in Angular?

Import `WjComboBox` from `@mescius/wijmo.angular2.input`. Set `[itemsSource]` to the list, `displayMemberPath` to the label property, and `selectedValuePath` to the value property. Bind the selected value with `[(ngModel)]`.

```typescript
import { Component } from "@angular/core";
import { FormsModule } from "@angular/forms";
import { WjComboBox } from "@mescius/wijmo.angular2.input";

@Component({
  selector: "app-country-picker",
  imports: [FormsModule, WjComboBox],
  template: `
    <wj-combo-box
      [itemsSource]="countries"
      displayMemberPath="name"
      selectedValuePath="code"
      [(ngModel)]="countryCode"
    >
    </wj-combo-box>
  `,
})
export class CountryPickerComponent {
  countries = [
    { name: "Germany", code: "DE" },
    { name: "Japan", code: "JP" },
  ];
  countryCode = "DE";
}
```

## 26: How do you display dates in a Wijmo grid column?

Set `dataType` on the column to `Date` and set `format` to a date pattern, such as `d` for a short date. The grid converts the value and formats it for the current culture.

```html
<wj-flex-grid-column
  binding="shipped"
  header="Shipped"
  dataType="Date"
  format="d"
/>
```

## 27: How do you freeze columns and rows in FlexGrid?

Set `frozenColumns` and `frozenRows` to the number of columns and rows to keep fixed at the left and top. Frozen columns stay visible while the user scrolls horizontally.

```html
<wj-flex-grid
  [itemsSource]="rows"
  [frozenColumns]="2"
  [frozenRows]="1"
></wj-flex-grid>
```

## 28: What is stickyHeaders in FlexGrid?

It is a boolean that keeps the column headers visible when the user scrolls down. The default is `false`. Turn it on for long tables. Use `stickyGroupHeaders` to keep group header rows visible too.

## 29: What does headersVisibility control?

It picks which header areas are shown. The enum is `HeadersVisibility`, with values such as `None`, `Column`, `Row`, `All`. Use `Column` to show only the column headers, and `None` to hide them all.

## 30: How do you show alternating row colors?

Set `[showAlternatingRows]="true"` on `<wj-flex-grid>` to turn it on. Use `alternatingRowStep` to set how many rows share one color. The colors come from the theme CSS variables.

## 31: What is the group panel?

The group panel is a bar where users drag column headers to group rows. It is a separate control in the `wijmo.grid.grouppanel` package, with its own Angular wrapper in `@mescius/wijmo.angular2.grid.grouppanel`. Install that package if you want the panel, and place it above the grid.

## 32: What happens if you forget to import wijmo.styles CSS?

The controls render without the Wijmo styles, so they do not look like Wijmo's design. Always load `wijmo.css` and one theme file.

## 33: Which Wijmo theme files are included in the styles package?

The `themes` folder has files such as `wijmo.theme.material.css`, `wijmo.theme.cleanlight.css`, `wijmo.theme.cleandark.css`, `wijmo.theme.dark.css`, `wijmo.theme.highcontrast.css`, `wijmo.theme.flatly.css` and `wijmo.theme.darkly.css`. Load only one theme file at a time.

## 34: How do you customize the theme colors?

Wijmo themes are built from SCSS variables such as `$wj-bkg`, `$wj-txt`, `$wj-link`, `$wj-hdr-bkg` and `$wj-accent-bkg`. These are defined with `!default` in `@mescius/wijmo.styles/misc/_variables.scss`. Import the Wijmo SCSS in your own stylesheet and set the variables before the import. This is the supported way to change colors.

```scss
$wj-accent-bkg: #0b6e4f;
$wj-hdr-bkg: #f4f7f5;

@import "node_modules/@mescius/wijmo.styles/wijmo.scss";
```

## 35: What does setLicenseKey do?

It registers your Wijmo license key with the library. Call it once, early in the app start-up, before the controls are created. Wijmo checks only that the key is internally consistent. It does not send the key anywhere.

```typescript
import { setLicenseKey } from "@mescius/wijmo";

setLicenseKey("YOUR-LICENSE-KEY");
```

Keep the key in your build or server configuration, not in a public repository.

## 36: What happens when there is no license key?

Wijmo does not stop working, but it shows an evaluation notice and asks you to buy a license. Wijmo is commercially licensed per developer, and shipping an app to others needs a redistribution license as well.

## 37: What is the Angular wj- prefix?

It is the element name prefix for the Angular wrapper components. Each Wijmo control has a `wj-` element, such as `wj-flex-grid`, `wj-combo-box`, `wj-input-number` or `wj-flex-chart`. The wrapper binds Angular inputs and outputs to the properties and events of the underlying Wijmo control.

## 38: Why are Wijmo Angular inputs and outputs written in camel case in templates?

They follow the names of the Wijmo properties, such as `[itemsSource]`, `[allowSorting]` and `[selectionMode]`. Events use the Wijmo event name, such as `(formatItem)`, `(selectionChanged)` and `(cellEditEnded)`. Angular generates the event bindings from the Wijmo event list, so the names match the Wijmo API docs.

## 39: How do you respond to a grid selection change in Angular?

Bind the `(selectionChanged)` event on `<wj-flex-grid>`. The handler gets a `CellRangeEventArgs` object. Read `grid.selectedItems` to get the selected data objects.

```typescript
onSelectionChanged(): void {
  const first = this.grid().selectedItems[0];
  console.log(first);
}
```

```html
<wj-flex-grid
  #grid
  [itemsSource]="rows"
  (selectionChanged)="onSelectionChanged()"
></wj-flex-grid>
```

## 40: What is WjInputNumber used for?

It is a numeric input with a Wijmo format. Set `[value]`, `min`, `max`, `step` and `format`. It accepts typed values, and it formats them when focus leaves. It is in the `@mescius/wijmo.angular2.input` package.

```typescript
import { FormsModule } from "@angular/forms";
import { WjInputNumber } from "@mescius/wijmo.angular2.input";

@Component({
  selector: "app-quantity",
  imports: [FormsModule, WjInputNumber],
  template: `<wj-input-number
    [(ngModel)]="quantity"
    [min]="1"
    [max]="100"
    [step]="1"
    format="n0"
  ></wj-input-number>`,
})
export class QuantityComponent {
  quantity = 1;
}
```

## 41: What input types does Wijmo provide for dates?

`wj-input-date` for a date with a drop-down calendar, `wj-input-time` for a time, `wj-input-date-time` for both, and `wj-input-date-range` for a start and end date. The `wj-calendar` element shows the calendar on its own. All of these are in `@mescius/wijmo.angular2.input`.

## 42: What does wj-input-mask do?

It is a text input with a fixed input pattern, such as a phone number or a product code. Set its `mask` property with characters such as `0` for a digit and `L` for a letter. Wijmo checks each typed character against the mask.

## 43: How do you show a multi-select drop-down in Wijmo?

Use `wj-multi-select`. Set `[itemsSource]`, `displayMemberPath` and `checkedMemberPath`. It shows a check box for each item, and the user picks several values. Read the `checkedItems` property to get the checked values.

## 44: What is wj-list-box used for?

It shows a list of items in a box. Bind `[itemsSource]` and set `displayMemberPath` to choose the text shown for each item. Use `wj-multi-select-list-box` when the user must pick several items from the list at once.

## 45: What is wj-menu?

It is a menu control. You build it from `<wj-menu-item>` and `<wj-menu-separator>` elements, with the `header` and `(click)` events on each item. It can also be used as a context menu through the `wjContextMenu` directive.

## 46: What is a FlexChart in Wijmo?

FlexChart is the main chart control in Wijmo. It draws column, bar, line, area, scatter and other chart types from a data array. The Angular element is `wj-flex-chart`, and each data series is a `wj-flex-chart-series` child. It is in `@mescius/wijmo.chart`, and its Angular wrapper is `@mescius/wijmo.angular2.chart`.

## 47: How do you make a simple column chart in Angular?

Set `[itemsSource]` to the data, `bindingX` to the category property, and add one `wj-flex-chart-series` for each value property. Set `chartType` to `ChartType.Column` if you need a different default.

```typescript
import { Component } from "@angular/core";
import { WjFlexChart, WjFlexChartSeries } from "@mescius/wijmo.angular2.chart";

@Component({
  selector: "app-sales-chart",
  imports: [WjFlexChart, WjFlexChartSeries],
  template: `
    <wj-flex-chart [itemsSource]="data" bindingX="month" header="Monthly sales">
      <wj-flex-chart-series binding="sales" name="Sales" />
      <wj-flex-chart-series binding="returns" name="Returns" />
    </wj-flex-chart>
  `,
})
export class SalesChartComponent {
  data = [
    { month: "Jan", sales: 120, returns: 8 },
    { month: "Feb", sales: 140, returns: 5 },
  ];
}
```

## 48: How do you set the chart type in FlexChart?

Set the `chartType` property to a value of the `ChartType` enum. The enum has values such as `Column`, `Bar`, `Line`, `LineSymbols`, `Area` and `Scatter`. Each series can override the chart type with its own `chartType` input.

## 49: What is a FlexPie?

FlexPie is a pie or doughnut chart. It is the `wj-flex-pie` element in the chart Angular package. It reads the same `itemsSource` and `binding` inputs as the other chart types, and it uses `wj-flex-pie-data-label` for labels.

## 50: What is a LinearGauge or RadialGauge in Wijmo?

These are gauge controls for showing one value against a range. `wj-linear-gauge` draws a horizontal or vertical bar, and `wj-radial-gauge` draws a dial. Both are in `@mescius/wijmo.gauge`, with Angular wrappers in `@mescius/wijmo.angular2.gauge`. Set `value`, `min`, `max`, and `ranges` to show the reading and the color bands.

# Moderate Questions (51-100)

## 51: What is a cell template in Wijmo, and how do you add one in Angular?

A cell template is an Angular template that renders the content of a cell. Place an `<ng-template wjFlexGridCellTemplate>` inside a `<wj-flex-grid-column>`, or use a `cellType` input to target a specific area of the grid. The template gets a `cell` context variable that holds the grid cell info.

```html
<wj-flex-grid [itemsSource]="rows">
  <wj-flex-grid-column binding="name" header="Name" />
  <wj-flex-grid-column binding="status" header="Status" [width]="120">
    <ng-template
      wjFlexGridCellTemplate
      cellType="Cell"
      let-cell="cell"
      let-row="row"
    >
      <span [class.ok]="row.dataItem.status === 'Active'"
        >{{ row.dataItem.status }}</span
      >
    </ng-template>
  </wj-flex-grid-column>
</wj-flex-grid>
```

## 52: Which cellType values can a cell template target?

The `CellType` enum includes `Cell`, `ColumnHeader`, `RowHeader`, `ColumnFooter`, `TopLeft` and `BottomLeft`. Set the `cellType` attribute on the template to the panel you want to change. Use `Cell` for the data area.

## 53: What context variables does a cell template receive?

The template context has `cell` (the HTML element of the cell), `column` and `row`. Use `let-cell="cell"` and `let-row="row"` to read them. The data object for the row is `row.dataItem`, and you can add classes to `cell` directly.

## 54: What is the difference between a cell template and formatItem?

A cell template is an Angular view that Wijmo renders for each cell, and it supports bindings and components. The `formatItem` event is a Wijmo event that runs when a cell is painted, and you change the cell element directly, for example by adding a CSS class. Use `formatItem` for simple styling, and use a template when you need Angular components, bindings or pipes inside the cell.

## 55: How do you use formatItem to color negative numbers?

Bind the `(formatItem)` event on the grid. The handler receives a `FormatItemEventArgs` with `panel`, `row`, `col` and `cell`. Check the value in the data, then add a CSS class to `e.cell`. Wijmo calls `formatItem` each time a cell is drawn, so keep the handler fast.

```typescript
import { FormatItemEventArgs } from '@mescius/wijmo.grid';

onFormatItem(e: FormatItemEventArgs): void {
  if (e.panel.cellType !== 'Cell') return;
  const value = e.panel.getCellData(e.row, e.col, false);
  e.cell.classList.toggle('negative', typeof value === 'number' && value < 0);
}
```

## 56: What is the itemFormatter property, and how does it differ from formatItem?

`itemFormatter` is a function property that Wijmo calls for each cell. It gets `(panel, row, col, cell)`. Only one itemFormatter can be set at a time. The `formatItem` event is a notification, so you can attach several handlers. Both run during the same paint, and both are called for each cell.

## 57: How do you show a drop-down in one grid column?

Set `dataMap` on the column to a `DataMap` object that maps values to display text. Wijmo shows a drop-down with the mapped items. The `dataMap` input takes an array or a `DataMap` instance. Use `dataMapEditor` if you need a custom editor.

```typescript
import { DataMap } from "@mescius/wijmo";

statusMap = new DataMap(
  [
    { value: "A", text: "Active" },
    { value: "I", text: "Inactive" },
  ],
  "value",
  "text",
);
```

```html
<wj-flex-grid-column binding="status" header="Status" [dataMap]="statusMap" />
```

## 58: How do you validate a cell edit before it is saved?

Set `itemValidator` on the grid. Wijmo calls it with the row and column index of the cell being tested, and it returns an error message string or `null`. When it returns a message, the edit is blocked. Set `showErrors` to `true` to show the message on the cell.

```typescript
import { FlexGrid, IItemValidator } from "@mescius/wijmo.grid";

validate: IItemValidator = (row: number, col: number): string | null => {
  const grid = this.grid();
  const item = grid.rows[row].dataItem;
  const binding = grid.columns[col].binding;
  if (binding === "sales" && item.sales < 0) return "Sales cannot be negative";
  return null;
};
```

## 59: What is the beginningEdit event for?

It fires before a cell enters edit mode. It is a cancelable event, so the handler can set `e.cancel = true` to stop the edit. Use it to block editing of certain rows, for example rows that are locked after approval.

## 60: What is the difference between cellEditEnding and cellEditEnded?

`cellEditEnding` fires before the new value is written. The handler can cancel the edit by setting `e.cancel = true`. `cellEditEnded` fires after the value is written. Use `cellEditEnded` to save changes or update totals.

## 61: How do you add a new row to a grid bound to a CollectionView?

Call `view.addNew()`. It creates a new item with `newItemCreator` if you have set one, or an empty object otherwise. The new row appears in the grid, and it is not in the source array until you call `view.commitNew()`. Call `view.cancelNew()` to discard it.

```typescript
view = new CollectionView<Order>(this.orders, {
  newItemCreator: () => ({ id: 0, customer: '', total: 0 }),
});

addOrder(): void {
  this.view.addNew();
}
```

## 62: What does trackChanges do on a CollectionView?

When `trackChanges` is `true`, the view records items that were added, removed or edited. The lists are in `view.itemsAdded`, `view.itemsRemoved` and `view.itemsEdited`. Use these lists to send only the changed rows to a server.

```typescript
const view = new CollectionView(this.orders, { trackChanges: true });
const changed = [...view.itemsAdded, ...view.itemsEdited];
```

## 63: How do you group rows by a column in code?

Add a `PropertyGroupDescription` to `view.groupDescriptions`. Pass the property name to its constructor. The grid shows a group row for each distinct value, and the user can collapse each group.

```typescript
import { CollectionView, PropertyGroupDescription } from "@mescius/wijmo";

const view = new CollectionView(this.orders);
view.groupDescriptions.push(new PropertyGroupDescription("region"));
```

## 64: How do you add paging to a CollectionView?

Set `pageSize` to the number of items per page. Change the page with `pageIndex`, or call `moveToNextPage()` and `moveToPreviousPage()`. Show the page controls with `wj-collection-view-pager` from the input package, bound to the same view.

```html
<wj-collection-view-pager [cv]="view"></wj-collection-view-pager>
<wj-flex-grid [itemsSource]="view"></wj-flex-grid>
```

## 65: What is wj-flex-grid-filter?

It is the Angular wrapper for `FlexGridFilter`. It adds a filter button to each column header, and a filter editor where the user picks values, conditions or a range. Add it as a child element of the grid, and it works with the grid's collection view. It is in the `@mescius/wijmo.angular2.grid.filter` package.

## 66: How do you show a sparkline in a grid cell?

Use `CellMaker.makeSparkline` from `@mescius/wijmo.grid.cellmaker`. It returns a cell template function. Assign that function to the column's `cellTemplate` property. The `type` option picks the sparkline type, and the default is `Line`.

```typescript
import { CellMaker } from "@mescius/wijmo.grid.cellmaker";

trendCell = CellMaker.makeSparkline({ type: "Line" });
```

```html
<wj-flex-grid-column
  binding="trend"
  header="Trend"
  [cellTemplate]="trendCell"
/>
```

## 67: What does CellMaker.makeLink do?

It returns a cell template that renders a link in the cell, configured through its options object. It saves you from writing an Angular template for a simple link column.

## 68: How do you make a tree grid in FlexGrid?

Set `childItemsPath` on the grid to the property that holds the child items, such as `children`. Set `treeIndent` to control the indent for each level. Set `treeColumnIndex` to pick the column that shows the tree arrows. Users expand and collapse nodes with the arrow.

```html
<wj-flex-grid
  [itemsSource]="tree"
  childItemsPath="children"
  [treeColumnIndex]="0"
  [treeIndent]="20"
></wj-flex-grid>
```

## 69: How do you merge cells that have the same value?

Set `allowMerging` on the grid, and set `allowMerging` on each column that should merge. Wijmo merges adjacent cells that have the same value. Use `mergeManager` to control the merge rules, such as merging only within a group.

## 70: What does allowResizing and allowDragging do?

`allowResizing` lets the user drag the edge of a column or row header to change its size. `allowDragging` lets the user drag a column or row to reorder it. Both are set on the grid, and both accept values such as `Columns`, `Rows`, `Both` and `None`.

## 71: How do you let users copy grid cells to the clipboard?

Keep `autoClipboard` set to `true`, which is the default. Wijmo copies the selected cells as tab-separated text when the user presses Ctrl+C or Cmd+C. Listen to the `copying` event to change the text, or cancel the copy. Set `copyHeaders` to include the column headers.

## 72: How do you read the value of a cell in code?

Call `grid.getCellData(row, col, formatted)`. The `col` argument can be an index or a binding name. Pass `true` for `formatted` to get the text shown in the cell, or `false` to get the raw value. To write a value, call `grid.setCellData(row, col, value)`.

## 73: How do you apply a theme change at run time?

Swap the stylesheet link in the page, or change the class on the body that each theme uses. Wijmo reads its colors from CSS, so the grid updates after the new stylesheet loads. Keep one theme file loaded at a time, or the rules will mix.

## 74: Why should you call dispose on Wijmo controls created in code?

Wijmo controls attach event listeners and DOM nodes to the page. If you create a control in code and remove it, call its `dispose()` method. This frees the listeners and avoids leaks. Components created with the Angular `wj-` elements are disposed by the wrapper when Angular destroys them.

## 75: What is lazyRender on FlexGrid?

It is a boolean that defers drawing the grid until it is visible in the page. It helps when the grid sits inside a tab or a hidden panel. Without it, Wijmo may measure a hidden grid and get the wrong sizes.

## 76: How does [(ngModel)] work with Wijmo input controls?

The Angular wrappers for input controls take part in `ngModel`. Each control has a `wjModelProperty` input that names the Wijmo property which the model value is written to. For `wj-combo-box` the default is `selectedValue`. Check the property name for each control in the API docs, and set it when the default is not the value you want.

```typescript
import { FormsModule } from "@angular/forms";
import { WjInputDate } from "@mescius/wijmo.angular2.input";

@Component({
  selector: "app-ship-date",
  imports: [FormsModule, WjInputDate],
  template: `<wj-input-date [(ngModel)]="shipDate" format="d"></wj-input-date>`,
})
export class ShipDateComponent {
  shipDate = new Date(2026, 11, 27);
}
```

## 77: Can you bind a Wijmo input to a reactive form control?

Use `[formControl]` only if the wrapper implements `ControlValueAccessor`, and check that in the typings of the package you use. The `ngModel` binding is the path documented for the Wijmo Angular inputs. If you use reactive forms, bind the value through `(valueChanged)` or the control's own change event, and call `setValue` on the `FormControl` in the handler. Keep one source of truth per field.

## 78: How do you add a button to a grid column without writing a template?

Use `CellMaker.makeButton` from `@mescius/wijmo.grid.cellmaker`. It returns a cell template function, so you assign it to the column `cellTemplate` property. Set `text` for the label, and `click` for the handler, which receives the mouse event and the cell context. The button has `tabindex` set to -1 by default, so it is skipped in tab order. Set `attributes` to change that.

```typescript
import { Component } from "@angular/core";
import { WjFlexGrid, WjFlexGridColumn } from "@mescius/wijmo.angular2.grid";
import { CellMaker } from "@mescius/wijmo.grid.cellmaker";

@Component({
  selector: "app-orders",
  imports: [WjFlexGrid, WjFlexGridColumn],
  template: `
    <wj-flex-grid [itemsSource]="orders">
      <wj-flex-grid-column binding="id" header="ID" [isReadOnly]="true" />
      <wj-flex-grid-column header="Action" [cellTemplate]="removeCell" />
    </wj-flex-grid>
  `,
})
export class OrdersComponent {
  orders = [{ id: 1 }, { id: 2 }];
  removeCell = CellMaker.makeButton({
    text: "Remove",
    click: (e: MouseEvent, ctx: any) => console.log("remove", ctx.item.id),
  });
}
```

## 79: How do you change the culture used for numbers and dates?

Call `changeCulture` from `@mescius/wijmo` with a culture code such as `'de'` or `'ja'`. It returns a Promise, so await it before you render the controls that show numbers or dates. The default culture is American English. Set the culture before you create the controls, so that they format with the new culture from the start.

```typescript
import { changeCulture } from '@mescius/wijmo';

async setLocale(code: string): Promise<void> {
  await changeCulture(code);
  this.grid().refresh();
}
```

## 80: What is wijmo.culture.Globalize used for?

It is the object that holds the number and date formatting rules for the current culture. You can read `Globalize.calendar` to change how two-digit years are parsed. The default threshold makes `"30"` parse as 1930, and the threshold can be changed by assigning a new value to the calendar.

## 81: Why do some formatted numbers look wrong after a culture change?

Formatting strings like `n2` follow the active culture, so a value that looks right in English may use a comma as the decimal separator in German. Store the raw number in your data, and let Wijmo format it on display. Do not parse displayed text back into numbers yourself, because that breaks for other cultures.

## 82: How do you add an axis title to a FlexChart?

Use a `wj-flex-chart-axis` child element with `wjProperty="axisY"` and set its `title`. The `Axis` class has `title`, `min`, `max`, `format`, `majorGrid` and `reversed` inputs. Set `min` and `max` to fix the scale, or leave them out for automatic scaling.

```html
<wj-flex-chart [itemsSource]="data" bindingX="month">
  <wj-flex-chart-axis
    wjProperty="axisY"
    title="Revenue (USD)"
    format="n0"
    [min]="0"
  />
  <wj-flex-chart-series binding="revenue" name="Revenue" />
</wj-flex-chart>
```

## 83: How do you show data labels on a FlexChart?

Add a `wj-flex-chart-data-label` child element inside the chart. Set its properties, such as its position, to control where the labels appear. The element is in the Angular chart package, and it labels the series in the same chart. Check the `DataLabel` API reference for the full list of options.

## 84: How do you set the legend position?

Add a `wj-flex-chart-legend` child element and set its `position` input to a `Position` value, such as `Bottom`, `Right` or `None` to hide the legend. The `Legend` class also has a `position` property, so the same setting is available in code.

## 85: How do you change the colors of a FlexChart series?

Set the `palette` input on the chart to an array of color strings. Each series takes the next color in the palette. To color one series, set its `style` input to an object with `fill` and `stroke`.

```html
<wj-flex-chart
  [itemsSource]="data"
  bindingX="month"
  [palette]="['#0b6e4f', '#f2a541']"
>
  <wj-flex-chart-series binding="sales" name="Sales" />
  <wj-flex-chart-series
    binding="returns"
    name="Returns"
    [style]="{ fill: '#c0392b' }"
  />
</wj-flex-chart>
```

## 86: How do you let the user select a data point in a chart?

Set the chart's `selectionMode` property to a `SelectionMode` value. Use the selection in code to link the chart to a grid, so that picking a bar highlights a row.

## 87: How do you make a pie chart in Angular?

Use `wj-flex-pie`. Set `[itemsSource]`, `binding` to the numeric property, and `bindingName` to the label property. Set `innerRadius` to make a doughnut chart. Use `selectedItemOffset` to pull the selected slice out of the pie.

```html
<wj-flex-pie
  [itemsSource]="shares"
  binding="value"
  bindingName="region"
  [innerRadius]="0.5"
/>
```

## 88: How do you bind a value to a LinearGauge?

Set `[value]` to the current reading, and set `min` and `max` for the scale. Use the `ranges` input to add colored bands, such as green for good values and red for bad ones. The gauge redraws when the value changes.

## 89: What is a BulletGraph, and how does it differ from a LinearGauge?

`wj-bullet-graph` is a gauge that shows a measured value, a target value and comparison ranges in one bar. A LinearGauge shows only the value against the range. Use the bullet graph when you need to show performance against a target.

## 90: How do you export a FlexGrid to Excel?

Use `FlexGridXlsxConverter.save` from `@mescius/wijmo.grid.xlsx`. It takes the grid, an options object and a file name. The options include `includeColumnHeaders`, `includeRowHeaders` and `includeCellStyles`. The file is written in the browser, so no server is needed.

```typescript
import { FlexGridXlsxConverter } from '@mescius/wijmo.grid.xlsx';

exportExcel(): void {
  FlexGridXlsxConverter.save(this.grid(), { includeColumnHeaders: true }, 'orders.xlsx');
}
```

## 91: How do you export a FlexGrid to PDF?

Use `FlexGridPdfConverter.export` from `@mescius/wijmo.grid.pdf`. It takes the grid, a file name, and optional settings. It renders the visible grid, including the headers, into a PDF that the browser downloads.

```typescript
import { FlexGridPdfConverter } from '@mescius/wijmo.grid.pdf';

exportPdf(): void {
  FlexGridPdfConverter.export(this.grid(), 'orders.pdf');
}
```

## 92: How do you load an Excel file into a FlexGrid?

Use `FlexGridXlsxConverter.load(grid, workbook, options)`. The workbook can be a base64 string, an `ArrayBuffer`, a `Blob`, or a Wijmo `Workbook`. Use `loadAsync` for large files so the page does not freeze, because it takes callbacks for success and failure.

## 93: What is FlexGridXlsxConverter.saveAsync for?

It saves the grid to a workbook without blocking the page. It takes a callback that gets the base64 content, and it can report progress. Use it for large grids, where `save` would hold the browser busy for a long time.

## 94: What is a PivotEngine?

It is the engine that turns a flat array into a pivot table. You add field names to its `rowFields`, `columnFields`, `valueFields` and `filterFields` collections, and it computes the totals. It is in the `@mescius/wijmo.olap` package. The engine itself has no UI, and the grid or panel displays its output.

## 95: How do you make a pivot table in Angular?

Use `wj-pivot-grid` with `[itemsSource]` set to the array of data. Add a `wj-pivot-panel` so the user can drag fields into rows, columns and values. The Angular wrappers are in `@mescius/wijmo.angular2.olap`.

```typescript
import { PivotEngine } from "@mescius/wijmo.olap";

engine = new PivotEngine({ itemsSource: this.sales });
```

```html
<wj-pivot-panel [engine]="engine" /> <wj-pivot-grid [itemsSource]="engine" />
```

## 96: What is the viewDefinition property on a pivot engine?

It is a string that stores the current pivot layout, including the fields, totals and sort settings. Save it to local storage to keep the user's view between visits, and set it back to restore the view. Read the engine's API reference for the string format.

## 97: How does a PivotGrid differ from a FlexGrid?

`PivotGrid` extends `FlexGrid`, so it has the same selection, styling and event model. The difference is that the data is generated by a pivot engine, which builds the row and column headers and the totals. Use a plain FlexGrid when you show records, and a PivotGrid when you summarize them.

## 98: What is a FlexSheet?

FlexSheet is a spreadsheet control built on FlexGrid. It supports multiple sheets, formulas, cell styling, freezing panes and filters. The Angular element is `wj-flex-sheet`, in `@mescius/wijmo.angular2.grid.sheet`. Use it when the user must edit data with formulas, not when you only display records.

## 99: How do you load a FlexSheet with formulas enabled?

Set `enableFormulas` to `true`. Put a formula string such as `=SUM(B2:B10)` in a cell, and FlexSheet evaluates it. Use `sheet.setCellData(row, col, value)` to set cells from code. Use `addUnboundSheet` to add a sheet that is not bound to an array.

## 100: How do you style a column's cells with CSS classes?

Set the `cssClass` input on a column to add a class to its body cells. Use `cssClassAll` to add a class to every cell in the column, including headers and footers. Target these classes in your global stylesheet, and keep the selector specific so it does not clash with Wijmo's own rules.

# Advanced Questions (101-150)

## 101: How does FlexGrid handle large data sets?

FlexGrid draws only the rows and columns that are visible, plus a small margin. This is called virtualization. The `virtualizationThreshold` property sets the number of rows (or columns) at which the grid starts to virtualize. Below the threshold, the grid renders every row. Keep the threshold in mind when you measure performance, because the cost changes at that point.

## 102: What is the difference between passing an array and a CollectionView to itemsSource?

With a plain array, the grid creates a `CollectionView` for you, and you cannot reach it easily. With your own `CollectionView`, you can sort, filter, group and track changes from code, and the grid follows those changes. Share one view when several controls must show the same filtered data.

## 103: How do you apply many changes to a CollectionView without redrawing after each one?

Wrap the changes in `view.deferUpdate(() => { ... })`. Wijmo refreshes the view once when the callback ends, rather than after each change. Use it when you add, remove or re-sort many items in one step.

```typescript
this.view.deferUpdate(() => {
  this.view.sortDescriptions.clear();
  this.view.sortDescriptions.push(new SortDescription("region", true));
  this.view.groupDescriptions.push(new PropertyGroupDescription("region"));
});
```

## 104: Why does FlexGrid need a new array reference to update in Angular?

Wijmo's `itemsSource` setter is called only when Angular sees a changed input. If you change the items in place with `push` on a plain array, the binding does not change, so the grid may not update. Assign a new array, or use an `ObservableArray` from Wijmo, which raises change notifications for each add and remove.

## 105: What is an ObservableArray, and when is it useful?

`ObservableArray` is a Wijmo array class that raises `collectionChanged` when items are added, removed or replaced. Wijmo controls listen to it, so the grid updates after a `push` without a new array reference. It fits data that changes often, such as a live feed.

## 106: Does Wijmo work with zoneless Angular?

Wijmo 2026 v1 states compatibility with Angular zoneless change detection, and the Angular wrapper needs Angular 20.3.18 or later for that. Check your own code: data changes made outside Angular's signal or event flow may need `ChangeDetectorRef.markForCheck()` or a signal update to refresh the view.

## 107: Which Angular version does the Wijmo 2026 v1 wrapper need?

The 2026 v1 release states a minimum of Angular 20.3.18, and that earlier Angular versions are no longer supported by that build. The release also states a separate build for Angular 21. Older Wijmo builds support older Angular majors, and build 5.20231.900 is the line where the wrapper moved to Angular 15 and later. Check the release notes for the build you install.

## 108: Can Wijmo render on the server with Angular SSR?

Wijmo controls read the DOM and measure elements, so they need a browser. Render them only on the client. In Angular SSR, guard the grid or chart with `isPlatformBrowser`, or use `@defer` with a client-only trigger, and show a placeholder on the server. Do not call Wijmo APIs during server rendering.

```typescript
import { Component, PLATFORM_ID, inject } from "@angular/core";
import { isPlatformBrowser } from "@angular/common";

@Component({
  selector: "app-orders",
  template: `@if (isBrowser) {
    <wj-flex-grid [itemsSource]="orders"></wj-flex-grid>
  }`,
})
export class OrdersComponent {
  isBrowser = isPlatformBrowser(inject(PLATFORM_ID));
  orders = [{ id: 1 }];
}
```

## 109: What causes a hydration mismatch with Wijmo?

The server renders a grid placeholder, and the browser builds the Wijmo DOM. If the server markup differs from the browser markup, Angular reports a hydration mismatch. Avoid it by not hydrating Wijmo controls at all. Render them only after the app starts in the browser, as in the previous answer.

## 110: Is it safe to show HTML from the server in a grid cell?

Not by default. By default a column shows its value as text. If you set `isContentHtml` to `true` on a column, Wijmo writes the value as HTML, which opens an XSS risk when the data comes from users. Sanitize the value first with Angular's `DomSanitizer`, or keep the default text mode.

## 111: How do you make a grid accessible to screen readers?

Set `ariaLabel` on the grid to name it, and set `ariaLabelledBy` on inputs to link them to a visible label. Keep the header row in place so that screen readers can announce column names. Test with a screen reader and keyboard only, and check the focus order when you use `tabOrder`.

## 112: How do keyboard users move through a FlexGrid?

Arrow keys move the selection between cells. Tab and Enter move the selection too, and their behavior comes from the `keyActionTab` and `keyActionEnter` properties. These take a `KeyAction` value: `None`, `MoveDown`, `MoveAcross` or `Cycle`. When you edit cells, Enter with `MoveDown` moves to the cell below after the edit.

```html
<wj-flex-grid
  [itemsSource]="rows"
  [keyActionEnter]="keyAction.MoveDown"
  [keyActionTab]="keyAction.Cycle"
></wj-flex-grid>
```

## 113: What does Wijmo's license cover?

Wijmo is licensed per developer. A developer license lets you build with Wijmo. A redistribution license covers the apps you ship to end users, and it is sold separately. The terms are in the `COMMERCIAL-LICENSE.pdf` file in each package and on the MESCIUS licensing page. Read them before you ship.

## 114: How does the license key check work?

`setLicenseKey` checks that the key is internally consistent. Wijmo does not send the key or other licensing data to a server. This means the license check is local to the app. Register the key before the first control is created, and keep the key out of public source code.

## 115: What is the GrapeCity to MESCIUS rename, and what do you need to change?

The Wijmo npm packages were published under `@grapecity` and are now published under `@mescius`. Wijmo 2024 v1 started the move, and the 2026 v1 announcement says to migrate to the `@mescius` scope. Update `package.json`, and change the import paths in your code from `@grapecity/wijmo.*` to `@mescius/wijmo.*`. The package names after the scope stay the same, so `@grapecity/wijmo.grid` becomes `@mescius/wijmo.grid`.

## 116: Why must all Wijmo packages use the same version?

Each Wijmo package depends on the core package and on the others at an exact version. Mixing versions, such as `@mescius/wijmo.grid` at one build and `@mescius/wijmo.angular2.grid` at another, can break at run time. Install the same version across the set, or install the `@mescius/wijmo.angular2.all` meta package, which keeps them aligned.

## 117: How do you upgrade Wijmo across a major Angular version?

Upgrade Angular first, then install the Wijmo build that supports the new Angular version. Check the release notes for the Angular version range. Update all `@mescius` packages at the same time, and rebuild. Then run your tests, because Angular changes can affect how the wrapper components bind inputs.

## 118: Are the Angular wrappers standalone components?

Yes. In the current `@mescius/wijmo.angular2.grid` and `@mescius/wijmo.angular2.chart` packages, the components are standalone, so you import them in the `imports` array of your component. The packages still export NgModules, such as `WjGridModule`, for apps that use NgModule-based code. Use the module only in code that still needs it.

## 119: How do you export a very large grid without freezing the page?

Use `FlexGridXlsxConverter.saveAsync`, which runs in batches and can report progress. For PDF, `PdfWebWorker` runs the PDF export in a Web Worker, so the main thread stays responsive. Both give progress callbacks. Show a progress indicator while they run.

## 120: What does PdfWebWorker do?

It moves the PDF export work into a Web Worker, a background thread in the browser. The main page keeps responding while the PDF is built. `PdfWebWorkerClient` sends the job to the worker and receives the result when it finishes. Use it for big grids and long reports.

## 121: How do you keep chart updates fast when data arrives often?

Batch the data changes, and update the `itemsSource` once per batch instead of once per message. Turn off animations for frequent updates if the chart allows it. Keep the number of plotted points low by aggregating the data before you pass it to the chart, because drawing cost grows with the number of points.

## 122: What is DirectiveCellFactory in the Angular grid package?

It is a class that creates cells for the Angular cell templates, so that the grid can render Angular views in cells. You do not create it yourself in normal use, because `wjFlexGridCellTemplate` uses it. Knowing it helps when you read the grid's cell rendering code or debug a template problem.

## 123: How do you replace the cell factory for a custom cell type?

Subclass `CellFactory`, override the method that draws the cell type you need, and assign the instance to the grid's `cellFactory` property. This is advanced code that depends on the internal cell rendering API. Prefer a cell template or `formatItem` when they cover the need.

## 124: What does getCellElement return, and when do you use it?

It returns the DOM element for a cell, given a row and a column index. Use it to read or set classes, or to run a test that checks the rendered content. Do not change the element's content in ways that Wijmo does not know about, because Wijmo may redraw it.

## 125: What is preserveSelectedState on FlexGrid?

It keeps the selected rows selected when the data is reloaded or re-sorted. Without it, the grid can lose the selection after a refresh. Set it to `true` when you refresh the data in place and the user expects to keep the same selection.

## 126: How do you add server-side paging to a FlexGrid?

Do not load all rows. Use a `CollectionView` whose `itemsSource` holds only the current page, and set its `totalItemCount` to the total from the server. Then call the server when `pageIndex` changes. For server data you manage the request yourself, and you feed the result back into the view.

## 127: How do you sort on the server instead of in the browser?

Read the `sortDescriptions` of the `CollectionView` when the user clicks a header, send them to the server with the page request, and reload the data. Turn off local sorting for that view with `canSort` set to `false`, so that the grid does not sort the loaded page a second time. Keep the server result order as the source of truth.

## 128: How do you save only the edited rows of a grid?

Create the `CollectionView` with `trackChanges: true`. When the user saves, read `view.itemsEdited` and `view.itemsAdded`, and `view.itemsRemoved` for deleted rows. Send those lists to the server, then call `view.clearChanges()` after the server confirms the save.

## 129: How do you validate a whole form of edits before saving?

Set `itemValidator` on the grid to check each cell, and keep `showErrors` on so that the user sees the problems. Before the save, loop over the changed items, check each rule, and stop the save if any rule fails. Use the same rules on the server, because client checks do not protect your data.

## 130: How do you provide a custom editor for one column?

Set `dataMapEditor` on the column, or set `editor` to an object that Wijmo uses to show the edit control. `dataMapEditor` is the option for drop-down editing that uses a `DataMap`. Use `mask` and `inputType` for simple text formats, and `isRequired` to flag empty values.

## 131: How do you group column headers, and collapse them?

Use a `wj-flex-grid-column-group` element to group columns under a shared header. Set `isCollapsed` on the group to start it collapsed, and `collapseTo` to choose the column that stays visible when the group is collapsed. The grid fires `columnGroupCollapsedChanging` and `columnGroupCollapsedChanged` events when the user toggles a group.

## 132: How do you keep a column order and width after a page reload?

Save the state of the grid with `grid.columnLayout`, which is a string that holds the column order, widths and visibility. Store it in local storage, and set `grid.columnLayout` back on load. Set it after the columns exist, otherwise the layout does not match the columns.

## 133: How do you test a Wijmo grid with unit tests?

Test the data and the rules in plain TypeScript where you can, because they need no DOM. For the grid itself, use a browser-based test runner such as Karma or Playwright, and check the rendered output with `getCellElement` or `getCellData`. jsdom does not do the layout that Wijmo needs for sizes, so avoid asserting pixel sizes there.

## 134: How do you test edits end to end?

Use Playwright or Cypress to click a cell, type a value, and press Enter. Then check the value with `grid.getCellData` through a test hook, or check the DOM text. Wait for the grid to settle before you assert, because Wijmo redraws after edits.

## 135: What is the common cause of memory leaks with Wijmo?

Controls created in code and not disposed keep their event listeners and DOM nodes. Call `dispose()` on controls you create in code when you remove them, and unsubscribe from Wijmo events in `ngOnDestroy` if you attach handlers yourself. The Angular `wj-` components clean up their own controls when Angular destroys them.

## 136: How do you show the user's selection count in the page?

Listen to `(selectionChanged)` on the grid and read `grid.selectedRows.length`, or `grid.selectedItems.length` for data objects. Update a signal with the count, and show it in the template. Keep the handler small, because the event fires on every move of the selection.

## 137: How do you print a FlexGrid?

Render the grid to a PDF with `FlexGridPdfConverter.export`, then print that file. Printing the on-screen grid directly can cut off columns that are scrolled out of view. The PDF path renders the full grid, so it is the more reliable choice for printed reports.

## 138: How do you put a chart and a grid side by side and keep them in sync?

Bind both to the same `CollectionView` or array. When the user selects a row in the grid, update the chart's selection, or filter the chart data from the same view. Keep one source of truth, so the two controls cannot drift apart.

## 139: How do you handle a huge number of chart series?

Put the series in an `@for` loop over the list, and give each one a stable `binding`. Use a legend that the user can toggle with `legendToggle`, and turn off series the user does not need. Too many series in one chart make the legend and the colors hard to read, so consider splitting the chart.

## 140: What is legendToggle on a chart?

It is a boolean on the chart that lets the user click a legend entry to hide or show the matching series. Use it when many series share one chart and the user needs to focus on a few.

## 141: How do you update a chart in real time?

Push new data into the array in batches, then reassign `itemsSource` or use an `ObservableArray` so the chart redraws. Limit the window of data you keep, such as the last 500 points, to keep drawing fast. Throttle redraws to a fixed rate, for example once per animation frame.

## 142: How do you show a gauge inside a grid cell?

Use a cell template that renders a `wj-linear-gauge` or `wj-radial-gauge` in the cell. Bind its `value` to the row's data with `row.dataItem`. Keep the gauge small, and avoid many gauges per screen, because each one is a separate control with its own drawing work.

## 143: How does the Wijmo theme CSS load order matter?

Load `wijmo.css` first, then one theme file, then your own styles. Your overrides must come after the theme to win. If your styles load first, the theme rules replace them, and your colors do not show.

## 144: How do you use Wijmo with tree-shaking in a standalone app?

Import only the named wrapper classes you use, such as `WjFlexGrid` and `WjFlexGridColumn`, from the wrapper package, and avoid importing the meta package. Angular and esbuild can then drop the unused controls. Check the bundle size with your build's analysis tool after each change.

## 145: How do you lazy load a page with a Wijmo grid?

Put the page in a lazy route with `loadComponent`. Wijmo loads with that chunk, so the grid and its code stay out of the first bundle. Keep the page's imports complete, because a missing wrapper import shows as an unknown element at run time.

## 146: How do you read the current cell in a template event?

The grid event args include the row and column of the event. Use `grid.selection` to read the current selection range, and `grid.getCellData(row, col, false)` to read the value of the active cell. Do not keep a reference to a cell element across redraws, because the grid can replace it.

## 147: How do you copy a selection to the clipboard with a custom format?

Listen to the `copying` event, which is cancelable, and change the text there. Or set `autoClipboard` to `false`, and write your own copy handler that builds the text from `grid.selectedItems`. Use the `copyHeaders` setting to control header text in the copied output.

## 148: How do you mark a column as required?

Set `isRequired` to `true` on the column. Wijmo uses it in edit mode, and with `showErrors` it shows the problem on the cell. Keep the same rule on the server, because the client check is only a convenience.

## 149: How do you use Wijmo from plain JavaScript inside an Angular app?

Import the core and grid packages directly, create the control with `new FlexGrid(element, options)`, and set its properties in code. Call `dispose()` when the element leaves the page. This is useful for a legacy widget or a third-party component, but in an Angular app prefer the `wj-` wrapper, because the wrapper manages change detection and cleanup for you.

## 150: What are the trade-offs of choosing Wijmo for an Angular project?

Wijmo offers a large set of enterprise controls, including a grid with fast virtualization, charts, gauges, a pivot engine, a spreadsheet control, and export libraries, all in one vendor. The costs are the commercial license per developer, a single vendor for updates and support, and a styling system that you need to learn. Check that the Angular version range matches your app, and prototype the grid features you rely on before you commit.
