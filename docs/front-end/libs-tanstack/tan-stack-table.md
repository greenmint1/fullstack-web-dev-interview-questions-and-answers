# TanStack Table Interview Questions and Answers

_Last updated: December 6, 2026_

This file has 120 interview questions and answers about TanStack Table: 40 easy, 40 moderate and 40 advanced. The answers target TanStack Table v9 (the 9.3 line, with `@tanstack/table-core` and the React adapter `@tanstack/react-table`). Where a v8 API comes up, the answer says so, since many blog posts and older codebases still use it.

## Table of Contents

- [Easy Questions (1-40)](#easy-questions-1-40)
- [Moderate Questions (41-80)](#moderate-questions-41-80)
- [Advanced Questions (81-120)](#advanced-questions-81-120)

### Easy Questions (1-40)

- [1: What is TanStack Table?](#1-what-is-tanstack-table)
- [2: What does headless mean in this context?](#2-what-does-headless-mean-in-this-context)
- [3: Which package do you install for a React app?](#3-which-package-do-you-install-for-a-react-app)
- [4: What is the difference between table-core and the React adapter?](#4-what-is-the-difference-between-table-core-and-the-react-adapter)
- [5: Which version does this file cover, and what changed in v9?](#5-which-version-does-this-file-cover-and-what-changed-in-v9)
- [6: What is useTable?](#6-what-is-usetable)
- [7: What are the minimum inputs to useTable?](#7-what-are-the-minimum-inputs-to-usetable)
- [8: What does tableFeatures do?](#8-what-does-tablefeatures-do)
- [9: What is a column definition?](#9-what-is-a-column-definition)
- [10: What is accessorKey?](#10-what-is-accessorkey)
- [11: What is an accessorFn?](#11-what-is-an-accessorfn)
- [12: What does createColumnHelper do?](#12-what-does-createcolumnhelper-do)
- [13: What is a display column?](#13-what-is-a-display-column)
- [14: What is a group column?](#14-what-is-a-group-column)
- [15: How do you get the header rows to render?](#15-how-do-you-get-the-header-rows-to-render)
- [16: How do you get the rows to render?](#16-how-do-you-get-the-rows-to-render)
- [17: What does row.getAllCells return?](#17-what-does-rowgetallcells-return)
- [18: What is table.FlexRender?](#18-what-is-tableflexrender)
- [19: What is flexRender and is it still supported?](#19-what-is-flexrender-and-is-it-still-supported)
- [20: How do you render the cell value?](#20-how-do-you-render-the-cell-value)
- [21: Why does the data reference need to be stable?](#21-why-does-the-data-reference-need-to-be-stable)
- [22: What is a row id, and what is getRowId for?](#22-what-is-a-row-id-and-what-is-getrowid-for)
- [23: What is the core row model?](#23-what-is-the-core-row-model)
- [24: Does the table sort, filter or page by default?](#24-does-the-table-sort-filter-or-page-by-default)
- [25: What are features in v9?](#25-what-are-features-in-v9)
- [26: How do you turn on sorting?](#26-how-do-you-turn-on-sorting)
- [27: What is the table state?](#27-what-is-the-table-state)
- [28: What is initialState?](#28-what-is-initialstate)
- [29: What does table.state give you in React?](#29-what-does-tablestate-give-you-in-react)
- [30: What is a header group?](#30-what-is-a-header-group)
- [31: What is a column id and when do you need one?](#31-what-is-a-column-id-and-when-do-you-need-one)
- [32: Why do rendered rows and cells need keys?](#32-why-do-rendered-rows-and-cells-need-keys)
- [33: What does header.isPlaceholder mean?](#33-what-does-headerisplaceholder-mean)
- [34: Where should you define features and columns?](#34-where-should-you-define-features-and-columns)
- [35: Is TanStack Table only for React?](#35-is-tanstack-table-only-for-react)
- [36: What is the difference between a cell and a row?](#36-what-is-the-difference-between-a-cell-and-a-row)
- [37: How do you read a value from a row in custom code?](#37-how-do-you-read-a-value-from-a-row-in-custom-code)
- [38: What does row.original contain?](#38-what-does-roworiginal-contain)
- [39: Can you use TanStack Table with a plain fetch call?](#39-can-you-use-tanstack-table-with-a-plain-fetch-call)
- [40: What are the three main parts of a table setup in v9?](#40-what-are-the-three-main-parts-of-a-table-setup-in-v9)

### Moderate Questions (41-80)

- [41: How do you make a header sort when clicked?](#41-how-do-you-make-a-header-sort-when-clicked)
- [42: What does column.getIsSorted return?](#42-what-does-columngetissorted-return)
- [43: How do you choose a sort function for a column?](#43-how-do-you-choose-a-sort-function-for-a-column)
- [44: How do you write a custom sort function?](#44-how-do-you-write-a-custom-sort-function)
- [45: What is enableSortingRemoval?](#45-what-is-enablesortingremoval)
- [46: What is enableMultiSort?](#46-what-is-enablemultisort)
- [47: What does sortUndefined do?](#47-what-does-sortundefined-do)
- [48: How do you add a search box that filters all columns?](#48-how-do-you-add-a-search-box-that-filters-all-columns)
- [49: How do you filter one column?](#49-how-do-you-filter-one-column)
- [50: Which filter functions come with the library?](#50-which-filter-functions-come-with-the-library)
- [51: What is the filtered row model slot?](#51-what-is-the-filtered-row-model-slot)
- [52: How do you add pagination?](#52-how-do-you-add-pagination)
- [53: Which methods do you use for paging controls?](#53-which-methods-do-you-use-for-paging-controls)
- [54: How do you get the total number of pages?](#54-how-do-you-get-the-total-number-of-pages)
- [55: What does autoResetPageIndex do?](#55-what-does-autoresetpageindex-do)
- [56: How do you group rows by a column?](#56-how-do-you-group-rows-by-a-column)
- [57: How do aggregations work?](#57-how-do-aggregations-work)
- [58: How do you enable row selection?](#58-how-do-you-enable-row-selection)
- [59: How do you build a select-all checkbox that shows the partial state?](#59-how-do-you-build-a-select-all-checkbox-that-shows-the-partial-state)
- [60: What is the difference between enableRowSelection and enableMultiRowSelection?](#60-what-is-the-difference-between-enablerowselection-and-enablemultirowselection)
- [61: How do you make rows expand to show more content?](#61-how-do-you-make-rows-expand-to-show-more-content)
- [62: How do you show nested rows?](#62-how-do-you-show-nested-rows)
- [63: How do you pin columns to the edge of the table?](#63-how-do-you-pin-columns-to-the-edge-of-the-table)
- [64: What CSS is needed for pinned columns?](#64-what-css-is-needed-for-pinned-columns)
- [65: What changed for pinning between v8 and v9?](#65-what-changed-for-pinning-between-v8-and-v9)
- [66: How do you pin rows?](#66-how-do-you-pin-rows)
- [67: How do you let users resize columns?](#67-how-do-you-let-users-resize-columns)
- [68: Why are there two sizing features?](#68-why-are-there-two-sizing-features)
- [69: How do you read the table width in CSS?](#69-how-do-you-read-the-table-width-in-css)
- [70: How do you hide a column?](#70-how-do-you-hide-a-column)
- [71: How do you let users reorder columns?](#71-how-do-you-let-users-reorder-columns)
- [72: What does manualPagination do?](#72-what-does-manualpagination-do)
- [73: How do you do server-side sorting and filtering?](#73-how-do-you-do-server-side-sorting-and-filtering)
- [74: How do you use TanStack Query with a table?](#74-how-do-you-use-tanstack-query-with-a-table)
- [75: How do you virtualize a large table?](#75-how-do-you-virtualize-a-large-table)
- [76: What is the difference between useTable and createTableHook?](#76-what-is-the-difference-between-usetable-and-createtablehook)
- [77: How do you control table state from outside the table?](#77-how-do-you-control-table-state-from-outside-the-table)
- [78: How do you save the table state in the URL?](#78-how-do-you-save-the-table-state-in-the-url)
- [79: How do you reset the table?](#79-how-do-you-reset-the-table)
- [80: How do you get the rows the user selected?](#80-how-do-you-get-the-rows-the-user-selected)

### Advanced Questions (81-120)

- [81: What changed in the v9 architecture compared with v8?](#81-what-changed-in-the-v9-architecture-compared-with-v8)
- [82: Why did the row models move into feature slots?](#82-why-did-the-row-models-move-into-feature-slots)
- [83: What is stockFeatures and when should you avoid it?](#83-what-is-stockfeatures-and-when-should-you-avoid-it)
- [84: Why does the order of features in tableFeatures matter?](#84-why-does-the-order-of-features-in-tablefeatures-matter)
- [85: What did the v8 to v9 migration do to the instance methods?](#85-what-did-the-v8-to-v9-migration-do-to-the-instance-methods)
- [86: What does the switch from left and right to start and end affect?](#86-what-does-the-switch-from-left-and-right-to-start-and-end-affect)
- [87: How does the selection indeterminate state change in v9?](#87-how-does-the-selection-indeterminate-state-change-in-v9)
- [88: How does state ownership work in v9?](#88-how-does-state-ownership-work-in-v9)
- [89: What is the relationship between TanStack Table and TanStack Store?](#89-what-is-the-relationship-between-tanstack-table-and-tanstack-store)
- [90: Why is the default useTable subscription a performance question?](#90-why-is-the-default-usetable-subscription-a-performance-question)
- [91: How does the React Compiler affect table rendering?](#91-how-does-the-react-compiler-affect-table-rendering)
- [92: What is the RowData constraint change?](#92-what-is-the-rowdata-constraint-change)
- [93: How do you write a custom aggregation function in v9?](#93-how-do-you-write-a-custom-aggregation-function-in-v9)
- [94: What is maxAggregationDepth?](#94-what-is-maxaggregationdepth)
- [95: How do you write a custom feature?](#95-how-do-you-write-a-custom-feature)
- [96: What do tableMeta and columnMeta do in tableFeatures?](#96-what-do-tablemeta-and-columnmeta-do-in-tablefeatures)
- [97: How do you use the core without a framework?](#97-how-do-you-use-the-core-without-a-framework)
- [98: What is the row model pipeline order?](#98-what-is-the-row-model-pipeline-order)
- [99: What do manual modes mean for the pipeline?](#99-what-do-manual-modes-mean-for-the-pipeline)
- [100: How does row identity affect selection and expansion?](#100-how-does-row-identity-affect-selection-and-expansion)
- [101: What are the cell selection features?](#101-what-are-the-cell-selection-features)
- [102: What is cell spanning?](#102-what-is-cell-spanning)
- [103: How does faceting work?](#103-how-does-faceting-work)
- [104: How do you move row processing into a Web Worker?](#104-how-do-you-move-row-processing-into-a-web-worker)
- [105: What is the memory cost of the default setup?](#105-what-is-the-memory-cost-of-the-default-setup)
- [106: How do you test a table without rendering it?](#106-how-do-you-test-a-table-without-rendering-it)
- [107: How do you keep a huge table fast?](#107-how-do-you-keep-a-huge-table-fast)
- [108: How do you migrate a v8 table without rewriting everything?](#108-how-do-you-migrate-a-v8-table-without-rewriting-everything)
- [109: What are the most common causes of a broken v9 migration?](#109-what-are-the-most-common-causes-of-a-broken-v9-migration)
- [110: How do you handle a controlled slice that has no update path?](#110-how-do-you-handle-a-controlled-slice-that-has-no-update-path)
- [111: How do you connect the table to server data with a cursor instead of a page number?](#111-how-do-you-connect-the-table-to-server-data-with-a-cursor-instead-of-a-page-number)
- [112: How do you update one cell in an editable table?](#112-how-do-you-update-one-cell-in-an-editable-table)
- [113: How do you put the sort and page in the URL and keep them in sync?](#113-how-do-you-put-the-sort-and-page-in-the-url-and-keep-them-in-sync)
- [114: How do you make the table accessible?](#114-how-do-you-make-the-table-accessible)
- [115: How do you decide between client and server processing?](#115-how-do-you-decide-between-client-and-server-processing)
- [116: How do you tell whether a bug is in the table or in your data?](#116-how-do-you-tell-whether-a-bug-is-in-the-table-or-in-your-data)
- [117: When should you choose TanStack Table over a full data grid?](#117-when-should-you-choose-tanstack-table-over-a-full-data-grid)
- [118: How does TanStack Table compare with AG Grid and MUI X Data Grid?](#118-how-does-tanstack-table-compare-with-ag-grid-and-mui-x-data-grid)
- [119: How do you combine TanStack Table with TanStack Virtual for wide tables?](#119-how-do-you-combine-tanstack-table-with-tanstack-virtual-for-wide-tables)
- [120: What should a senior developer check before shipping a table?](#120-what-should-a-senior-developer-check-before-shipping-a-table)

---

# Easy Questions (1-40)

## 1: What is TanStack Table?

It is a headless table library. It takes your data and column definitions and works out the rows, cells, headers and table state for you. It does not draw anything. You write the HTML, CSS and events yourself, so the table looks the way your design needs.

## 2: What does headless mean in this context?

The library gives you logic and data, not markup. There are no built-in `<table>` tags, styles or pagination buttons. You loop over the model it gives you and render each part with your own components.

## 3: Which package do you install for a React app?

Install `@tanstack/react-table`. It re-exports everything from `@tanstack/table-core`, so you do not need to install the core package on its own.

```bash
npm install @tanstack/react-table
```

## 4: What is the difference between table-core and the React adapter?

`@tanstack/table-core` holds the framework-neutral logic: row models, features, sorting, filtering and state. `@tanstack/react-table` adds the React pieces, such as the `useTable` hook and the `FlexRender` helper. Other frameworks have their own adapters on top of the same core.

## 5: Which version does this file cover, and what changed in v9?

It covers v9. The latest npm release at the time of writing is 9.3.1. In v9 the old `useReactTable` hook is replaced by `useTable`. Features are opt-in: you list the ones you use in `tableFeatures()`. Row model options such as `getSortedRowModel()` are replaced by feature slots such as `sortedRowModel: createSortedRowModel()`. v8 code still works only through a temporary `useLegacyTable` bridge.

## 6: What is useTable?

It is the React hook that creates a table instance. You pass it an options object with `features`, `columns` and `data`, and it returns the table object you use for rendering and actions.

```jsx
import { useTable } from "@tanstack/react-table";

const table = useTable({ features, columns, data });
```

## 7: What are the minimum inputs to useTable?

The v9 hook needs `features`, `columns` and `data`. Every table also needs the features object, even when it is empty. Use `tableFeatures({})` for a basic table with no optional features.

## 8: What does tableFeatures do?

It declares which optional features and row model slots the table uses. It returns a features object that you pass to `useTable`. It also keeps type inference working for the registered sort, filter and aggregation functions.

```js
import { tableFeatures } from "@tanstack/react-table";

const features = tableFeatures({});
```

## 9: What is a column definition?

It is a plain object that describes one column. The most common fields are an accessor (the data key or a function), a `header` and a `cell` renderer. An `id` is needed when the column has no data key.

```js
const columns = [
  { accessorKey: "name", header: "Name" },
  { accessorKey: "age", header: "Age" },
];
```

## 10: What is accessorKey?

It is a string that tells the table which property of each row holds the value. It can use dot notation for nested data, such as `address.city`.

## 11: What is an accessorFn?

It is a function that gets the row and returns the value for that column. Use it when the value is computed, or when the data needs formatting before sorting or filtering.

```js
{
  id: 'fullName',
  accessorFn: (row) => `${row.firstName} ${row.lastName}`,
  header: 'Full name',
}
```

## 12: What does createColumnHelper do?

It builds column definitions with the right types, so you do not write them by hand. In TypeScript the helper also infers the value type from the data. The helper has `accessor`, `display`, `group` and `columns` methods.

```js
import { createColumnHelper } from "@tanstack/react-table";

const helper = createColumnHelper();
const columns = helper.columns([
  helper.accessor("name", { header: "Name" }),
  helper.accessor("age", { header: "Age" }),
]);
```

## 13: What is a display column?

It is a column that does not read a value from the data. Action buttons, row numbers and checkboxes are common examples. A display column needs an `id`.

```js
const actions = helper.display({
  id: "actions",
  header: "Actions",
  cell: ({ row }) => (
    <button onClick={() => remove(row.original)}>Delete</button>
  ),
});
```

## 14: What is a group column?

It is a header that spans other columns. You use it to build grouped headers, such as a "Contact" header above "Email" and "Phone". The group has its own header and a list of child columns.

## 15: How do you get the header rows to render?

Call `table.getHeaderGroups()`. It returns one header group per header row. Each group has a `headers` array. Skip a header when `header.isPlaceholder` is true, because that header only fills space for a column that spans several rows.

## 16: How do you get the rows to render?

Call `table.getRowModel().rows`. This is the final list of rows after every active feature has run, such as sorting or pagination. Render this list, not the raw `data` array, or the sorting and paging will not show.

## 17: What does row.getAllCells return?

It returns one cell for every column in the table, in order. It ignores column visibility. Use `row.getVisibleCells()` when you need to respect hidden columns, but that method needs `columnVisibilityFeature`.

## 18: What is table.FlexRender?

It is a component that renders a header, cell or footer using its column definition. You pass it one of `header`, `cell` or `footer` as a prop.

```jsx
<td>
  <table.FlexRender cell={cell} />
</td>
```

## 19: What is flexRender and is it still supported?

`flexRender` is a plain function that renders a column's `cell` or `header` value. It still works in v9, but `table.FlexRender` (or the standalone `FlexRender` component) is the recommended way because it is shorter and keeps the typed context.

## 20: How do you render the cell value?

Call `cell.getValue()` in a custom cell renderer, or let the default renderer show the value. The renderer receives a context object with `getValue`, `row`, `column` and `table`.

```jsx
const columns = [
  {
    accessorKey: "price",
    header: "Price",
    cell: ({ getValue }) => `$${getValue().toFixed(2)}`,
  },
];
```

## 21: Why does the data reference need to be stable?

The table caches its row models. If you pass a new array on every render, for example `data={response.data ?? []}`, the cache is thrown away each time and the table does extra work. Keep `data` in state, or in a memo, or at module scope.

## 22: What is a row id, and what is getRowId for?

A row id identifies a row across renders. By default the id comes from the row's index in `data`. That breaks when rows are added, removed or reordered, because the state (such as selected rows) then points at the wrong rows. Pass `getRowId: (row) => row.id` to use a stable key from your data.

## 23: What is the core row model?

It is the first step that turns your `data` into rows. It runs automatically, so v9 has no `getCoreRowModel()` option to add. Filtering, sorting and pagination are added on top of it only when you register their features.

## 24: Does the table sort, filter or page by default?

No. The core table only renders the data you give it. You opt in to each behavior by registering its feature and its row model slot in `tableFeatures()`.

## 25: What are features in v9?

Features are opt-in modules. Examples are `rowSortingFeature`, `columnFilteringFeature`, `rowPaginationFeature` and `rowSelectionFeature`. You import only the ones you need, which keeps the bundle smaller.

## 26: How do you turn on sorting?

Register `rowSortingFeature`, plus the sorted row model slot. Then connect a header click to the column's sorting handler.

```jsx
import {
  createSortedRowModel,
  rowSortingFeature,
  tableFeatures,
} from '@tanstack/react-table'

const features = tableFeatures({
  rowSortingFeature,
  sortedRowModel: createSortedRowModel(),
})

<th onClick={header.column.getToggleSortingHandler()}>
  <table.FlexRender header={header} />
</th>
```

## 27: What is the table state?

It is the set of values the table tracks, such as sorting, filters, page index, page size, selected rows and column visibility. Each part is called a slice. The state lives inside the table, and you can read it with `table.state` in React.

## 28: What is initialState?

It sets the starting values for state slices when the table is created. For example, `initialState: { pagination: { pageIndex: 0, pageSize: 25 } }` starts on page one with 25 rows. Use `state` instead when you want to control a slice yourself.

## 29: What does table.state give you in React?

It is the current table state, read through the hook. By default `useTable` subscribes to all the state, so the component re-renders when any slice changes. You can pass a selector as the second argument to narrow that down.

## 30: What is a header group?

It is one row of header cells. A table with grouped columns has more than one header group, one for each level of nesting. Most simple tables have one header group.

## 31: What is a column id and when do you need one?

It is the unique string name for a column. The table takes it from `accessorKey` when it can. You must set it yourself for display columns, group columns and any column that uses `accessorFn`.

## 32: Why do rendered rows and cells need keys?

React needs a stable key for each item in a list. Use `row.id` for rows, `cell.id` for cells and `header.id` for headers. Do not use the array index, because it changes when rows are sorted.

## 33: What does header.isPlaceholder mean?

It is true for a header that only fills space in a grouped header. These headers should render an empty cell, not the header content. Checking it avoids duplicate headers.

## 34: Where should you define features and columns?

Define them at module scope or in a memo, not inside the component body. That keeps the same references between renders, so the table does not rebuild its row models on every render.

## 35: Is TanStack Table only for React?

No. The core is framework-neutral. There are adapters for Vue, Solid, Svelte, Angular, Preact, Lit, Alpine and others. The React adapter is one of them, and the concepts are the same across adapters.

## 36: What is the difference between a cell and a row?

A row is one record from `data`. A cell is one value in that row for one column. A row has one cell per column. Use `row.getAllCells()` to get them.

## 37: How do you read a value from a row in custom code?

Use `row.getValue(columnId)` with the column id, or `row.original` to get the raw object from `data`. Use `row.original` when you need fields that are not in any column.

## 38: What does row.original contain?

It is the original object from your `data` array, unchanged. Use it in click handlers, for example to pass the item to an edit form.

## 39: Can you use TanStack Table with a plain fetch call?

Yes. TanStack Table does not fetch data. You fetch it with `fetch`, Axios, or a data library such as TanStack Query, and then pass the array to `data`.

## 40: What are the three main parts of a table setup in v9?

The features object from `tableFeatures()`, the column definitions and the data. You pass all three to `useTable`, and then render `getHeaderGroups()` and `getRowModel().rows`.

# Moderate Questions (41-80)

## 41: How do you make a header sort when clicked?

Give the header an `onClick` that calls `header.column.getToggleSortingHandler()`. Only columns that can sort react to it. Check `column.getCanSort()` before you show a sort icon.

```jsx
<th
  onClick={header.column.getToggleSortingHandler()}
  aria-sort={
    header.column.getIsSorted() === "asc"
      ? "ascending"
      : header.column.getIsSorted() === "desc"
        ? "descending"
        : "none"
  }
>
  <table.FlexRender header={header} />
</th>
```

## 42: What does column.getIsSorted return?

It returns `false` when the column is not sorted, `'asc'` for ascending or `'desc'` for descending. Use it to pick the arrow icon for the header.

## 43: How do you choose a sort function for a column?

Register the sort functions you need in the `sortFns` slot, and then refer to them by name in the column definition with `sortFn`. Built-in functions such as `sortFn_alphanumeric` and `sortFn_text` are exported from the package.

```js
import {
  createSortedRowModel,
  rowSortingFeature,
  sortFn_alphanumeric,
  tableFeatures,
} from "@tanstack/react-table";

const features = tableFeatures({
  rowSortingFeature,
  sortedRowModel: createSortedRowModel(),
  sortFns: { alphanumeric: sortFn_alphanumeric },
});

const columns = [{ accessorKey: "code", sortFn: "alphanumeric" }];
```

## 44: How do you write a custom sort function?

A sort function takes two rows and a column id, and returns a number like a compare function. Return the ascending comparison only. The table flips the result itself when the user picks descending order, so do not reverse it in the function.

```js
const byLength = (rowA, rowB, columnId) =>
  rowA.getValue(columnId).length - rowB.getValue(columnId).length;
```

## 45: What is enableSortingRemoval?

It controls whether the sort can be removed. When removal is allowed, the click cycle goes from ascending to descending and then back to no sort. Set it to `false` when the table must always have an active sort.

## 46: What is enableMultiSort?

It lets the user sort by more than one column at a time. The state keeps the sort order as a list, so the first entry is the main sort. The event options decide which key press adds a column to the sort.

## 47: What does sortUndefined do?

It sets where rows with an `undefined` value go when sorting. Set it on the column, for example `sortUndefined: 'last'`, so missing values do not jump to the top.

## 48: How do you add a search box that filters all columns?

Register `columnFilteringFeature` and `globalFilteringFeature`, plus the filtered row model slot. Then call `table.setGlobalFilter(value)` from the input's change handler. Global filtering needs column filtering to be registered first.

```jsx
<input
  value={table.state.globalFilter ?? ""}
  onChange={(e) => table.setGlobalFilter(e.target.value)}
/>
```

## 49: How do you filter one column?

Call `column.setFilterValue(value)` on that column. For example, `table.getColumn('status').setFilterValue('active')`. Clear it with `column.setFilterValue(undefined)`.

## 50: Which filter functions come with the library?

There are built-in functions such as `filterFn_includesString`, `filterFn_equals`, `filterFn_greaterThan`, `filterFn_inNumberRange` and `filterFn_inDateRange`. Import the ones you use and register them in the `filterFns` slot. You can also write your own.

## 51: What is the filtered row model slot?

It is the feature slot that runs the filters and produces the filtered rows. You add it with `filteredRowModel: createFilteredRowModel()`. Without it the filter state changes, but the rows do not change.

## 52: How do you add pagination?

Register `rowPaginationFeature` and the paginated row model slot. Then use the table methods to move between pages and change the page size.

```js
import {
  createPaginatedRowModel,
  rowPaginationFeature,
  tableFeatures,
} from "@tanstack/react-table";

const features = tableFeatures({
  rowPaginationFeature,
  paginatedRowModel: createPaginatedRowModel(),
});
```

## 53: Which methods do you use for paging controls?

Use `table.nextPage()`, `table.previousPage()`, `table.setPageIndex(index)` and `table.setPageSize(size)`. Use `table.getCanNextPage()` and `table.getCanPreviousPage()` to disable buttons at the ends.

## 54: How do you get the total number of pages?

Call `table.getPageCount()`. It is computed from the row count and the page size. For server paging, pass the total with `rowCount` or `pageCount` instead.

## 55: What does autoResetPageIndex do?

It sends the table back to page one when the data or the filters change. This is usually what users expect after a search. Set it to `false` when the page should stay where it is, and handle the case where that page no longer has rows.

## 56: How do you group rows by a column?

Register `columnGroupingFeature` and the grouped row model slot. Then call `column.toggleGrouping()` on the column. Grouped rows show their children, and you can add aggregated values for them.

## 57: How do aggregations work?

An aggregation turns the values in a group into one value, such as a sum or a count. Register `rowAggregationFeature` and the built-in functions you need, such as `aggregationFn_sum` or `aggregationFn_count`. Then set `aggregationFn` on the column.

## 58: How do you enable row selection?

Register `rowSelectionFeature`. Then toggle a row with `row.toggleSelected()` or with the handler from `row.getToggleSelectedHandler()`. Read the selected rows with `table.getSelectedRowModel()`.

```jsx
<input
  type="checkbox"
  checked={row.getIsSelected()}
  onChange={row.getToggleSelectedHandler()}
/>
```

## 59: How do you build a select-all checkbox that shows the partial state?

Use `table.getToggleAllRowsSelectedHandler()` for the click. For the checked and indeterminate states, use `table.getIsAllRowsSelected()` and `table.getIsSomeRowsSelected()`. In v9, "some selected" also includes the case where all rows are selected, so the indeterminate state needs the extra check:

```js
const indeterminate =
  table.getIsSomeRowsSelected() && !table.getIsAllRowsSelected();
```

## 60: What is the difference between enableRowSelection and enableMultiRowSelection?

`enableRowSelection` turns selection on or off, either for the whole table or for each row with a function. `enableMultiRowSelection` decides whether more than one row can be selected at the same time. Set it to `false` for radio-style selection.

## 61: How do you make rows expand to show more content?

Register `rowExpandingFeature` and the expanded row model slot. Then call `row.toggleExpanded()` in a button. Use `row.getCanExpand()` to show the button only for rows that have something to show.

## 62: How do you show nested rows?

Give each parent row a `subRows` array in your data, or use the `getSubRows` option to read children from a different field. Expanded rows then show their children in the row model.

## 63: How do you pin columns to the edge of the table?

Register `columnPinningFeature`. Then call `column.pin('start')` or `column.pin('end')`. In v9 the names are logical, so `start` is the left side in left-to-right layouts and the right side in right-to-left layouts.

## 64: What CSS is needed for pinned columns?

The table only stores the pinned state. Your CSS makes the pinned cells stick. Use `position: sticky` with `inset-inline-start` or `inset-inline-end` (the logical versions of `left` and `right`), and set the offset from `column.getStart()` or `column.getAfter()`.

## 65: What changed for pinning between v8 and v9?

In v8 you used `left` and `right`. In v9 you use `start` and `end`. The method names changed too, for example `getStartVisibleCells()` replaces `getLeftVisibleCells()`. The table-level pinning switch is also split into `enableColumnPinning` and `enableRowPinning`.

## 66: How do you pin rows?

Register `rowPinningFeature`. Pin a row with `row.pin('top')` or `row.pin('bottom')`. Read the groups with `table.getTopRows()`, `table.getCenterRows()` and `table.getBottomRows()`. `keepPinnedRows` controls whether pinned rows stay visible when a filter hides them.

## 67: How do you let users resize columns?

Register `columnSizingFeature` and `columnResizingFeature`, in that order. Then attach `header.getResizeHandler()` to a drag handle element. Give each column its width with the `size`, `minSize` and `maxSize` options.

## 68: Why are there two sizing features?

`columnSizingFeature` gives you the sizes, offsets and total width. `columnResizingFeature` adds the drag handle and the interaction state. It cannot be used alone, so register sizing first.

## 69: How do you read the table width in CSS?

Call `table.getTotalSize()` and set it as the width on the table element. Set each cell width with `cell.column.getSize()` or `header.getSize()`. The table calculates the numbers; your markup applies them.

## 70: How do you hide a column?

Register `columnVisibilityFeature`. Then call `column.toggleVisibility()` or `table.setColumnVisibility({ age: false })`. Use `column.getIsVisible()` to set the checkbox state in a column picker.

## 71: How do you let users reorder columns?

Register `columnOrderingFeature`. Set the order with `table.setColumnOrder(['name', 'email', 'age'])`. Read the current order from the state. Drag and drop itself is up to your UI code.

## 72: What does manualPagination do?

It tells the table that the data you pass is already one page. The table then skips its own slicing. You must also pass the total count with `rowCount` or `pageCount`, or the next and last buttons will be wrong.

## 73: How do you do server-side sorting and filtering?

Set `manualSorting: true` and `manualFiltering: true`. Send the current sorting and filter state to the server, and pass the rows it returns as `data`. The table will show those rows in the order you give. Do not also sort them on the client.

## 74: How do you use TanStack Query with a table?

Put the table state that the server needs in the query key, such as the page index, page size, sorting and filters. Pass the rows from the query result as `data`, with `manualPagination` and the total count. Use `placeholderData: keepPreviousData` so the old page stays visible while the next page loads.

## 75: How do you virtualize a large table?

Use a virtualizer such as `useVirtualizer` from `@tanstack/react-virtual`. Give it the length of `table.getRowModel().rows`. Then render only the rows it returns from `getVirtualItems()`. Virtualize the final rows from the table, not the raw `data` array.

## 76: What is the difference between useTable and createTableHook?

`useTable` makes one table where you pass everything. `createTableHook` makes a factory that binds shared features, defaults and registered components once. Use it when many tables in the app should share the same setup. It returns its own `useAppTable` hook and typed helpers.

## 77: How do you control table state from outside the table?

Pass the slice in `state`, and pass its matching setter in the change callback, such as `onPaginationChange`. Keep both together. A callback alone does not keep the table in sync, and a value alone does not update the table when the user acts.

```jsx
const [pagination, setPagination] = useState({ pageIndex: 0, pageSize: 20 });

const table = useTable({
  features,
  columns,
  data,
  state: { pagination },
  onPaginationChange: setPagination,
});
```

## 78: How do you save the table state in the URL?

Keep the slice in your router's search params and pass it to `state`. Update the params in the change callback, for example `onSortingChange`. This keeps the sort and page after a refresh. The table does not write to the URL by itself.

## 79: How do you reset the table?

Call `table.reset()` to reset the internal state of the table. You can also reset one part, such as `table.resetSorting()`, `table.resetRowSelection()` or `table.resetGlobalFilter()`. Externally owned state is not changed by `table.reset()`.

## 80: How do you get the rows the user selected?

Call `table.getSelectedRowModel()`. It returns the selected rows as a model with the usual `rows` array. Use `table.getSelectedRowIds()` when you need only the ids. Both use the row ids from `getRowId`, so set that option when the data can change.

# Advanced Questions (81-120)

## 81: What changed in the v9 architecture compared with v8?

In v8 every stock feature and row model was bundled into the table, and you turned them on with table options such as `getSortedRowModel()`. In v9 nothing optional is included by default. You list each feature and each row model slot in `tableFeatures()`, and the table only carries the code you use. Methods that were on each object are now on shared prototypes.

## 82: Why did the row models move into feature slots?

Slots tie each row model to its feature, so the types can tell which methods exist. They also let the bundler remove the row models you do not register. A slot such as `sortedRowModel: createSortedRowModel()` is the v9 replacement for the old `getSortedRowModel()` option.

## 83: What is stockFeatures and when should you avoid it?

`stockFeatures` is an object with every built-in feature. It gives you a v8-like API surface, which makes it useful as a temporary step while migrating. Avoid it in production code, because it includes every feature and loses the tree shaking that is the point of v9. Replace it with an explicit list of the features you use.

## 84: Why does the order of features in tableFeatures matter?

Some features depend on others. Filtering needs `columnFilteringFeature` before `globalFilteringFeature`, and column resizing needs `columnSizingFeature` first. Row model slots also need their feature. Put each prerequisite before the things that depend on it, so the types and the error messages stay clear.

## 85: What did the v8 to v9 migration do to the instance methods?

Row, cell, column and header methods now live on shared prototypes. Destructuring them, passing them as bare callbacks, or spreading the objects no longer keeps the method bound. For example, `const { getValue } = row` breaks. Call the method on the instance, or wrap it in an arrow function.

```js
// breaks in v9
const { getValue } = row;

// works
const value = row.getValue("name");
```

## 86: What does the switch from left and right to start and end affect?

It affects every pinning method, state key and CSS rule that used the physical names. The logical names follow the text direction, so the same code works in left-to-right and right-to-left layouts. The CSS side must use the logical properties too, such as `inset-inline-start`. Test both directions when pinning is on.

## 87: How does the selection indeterminate state change in v9?

`getIsSomeRowsSelected()` and `getIsSomePageRowsSelected()` now return true when at least one row is selected, including when all rows are selected. Code that used them to mean "some but not all" must add `!table.getIsAllRowsSelected()` to get the same result.

## 88: How does state ownership work in v9?

There are three ways. The table can own a slice internally, which is the default. You can control a slice with `state` and its change callback. Or you can hand the table a writable TanStack Store atom for that slice with `atoms`. When both an atom and `state` provide the same slice, the atom wins. `table.reset()` only resets the internal slices, not the externally owned atoms.

## 89: What is the relationship between TanStack Table and TanStack Store?

The table keeps its state in TanStack Store atoms. `table.atoms.<slice>.get()` and `table.store.state` return the current values, but reading them in a React render does not subscribe the component. For that, use `table.state` from the hook, `table.Subscribe`, or `useSelector` from `@tanstack/react-store`.

## 90: Why is the default useTable subscription a performance question?

By default the table subscribes its owner to all of its state, so any change re-renders that component. That is simple and correct. For a large table, pass a selector to `useTable`, or move a `table.Subscribe` boundary down the tree, so only the part that reads a changing value re-renders.

## 91: How does the React Compiler affect table rendering?

The compiler can memoize child components. If a child calls a table builder method, such as `row.getVisibleCells()`, and the parent does not pass a changing prop, the child can skip updates. The fix is to put the subscription inside that child, or pass the selected value down as a prop.

## 92: What is the RowData constraint change?

In v9 every row must be a record (an object) or an array, to match the stricter `RowData` type. Primitive rows, such as an array of numbers or strings, need to be wrapped in an object first, for example `{ value: 5 }`.

## 93: How do you write a custom aggregation function in v9?

Use `constructAggregationFn` and return an object with an `aggregate` function. The function gets a context object instead of the old positional arguments. You can also add a `merge` function for parent rows that combine the results of their children. The old `(columnId, leafRows, childRows)` form is no longer supported.

```js
import { constructAggregationFn } from "@tanstack/react-table";

const averageAge = constructAggregationFn({
  aggregate: ({ rows }) => {
    const total = rows.reduce((sum, row) => sum + row.getValue("age"), 0);
    return total / rows.length;
  },
});
```

## 94: What is maxAggregationDepth?

It sets how deep into the sub rows the aggregation looks when it picks which rows to use. The default is `0`. `1` uses only the direct children. `Infinity` uses the terminal rows. Use `column.getAggregationValue({ rows, maxDepth })` when you need a total with its own depth.

## 95: How do you write a custom feature?

A custom feature is a module that adds methods, state or options to the table, rows or columns. It is registered in `tableFeatures()` like a stock feature. Add type slots for `tableMeta` and `columnMeta` if the feature needs typed data for the app. The custom-features reference in the package's skills folder covers the full contract.

## 96: What do tableMeta and columnMeta do in tableFeatures?

They are type-only slots. They tell TypeScript which fields the app puts on the table's meta object and on each column's meta object. The values are removed at runtime. Use them instead of global declaration merging, which can clash across tables.

## 97: How do you use the core without a framework?

Use `constructTable` from `@tanstack/table-core`. It returns a table instance with no adapter. For reactive reads outside a framework, pass the `storeReactivityBindings()` from `@tanstack/table-core/store-reactivity-bindings` as a feature. This is useful for tests, server code and other frameworks.

```js
import { constructTable, tableFeatures } from "@tanstack/table-core";

const features = tableFeatures({});
const table = constructTable({
  features,
  columns,
  data,
  getRowId: (row) => row.id,
});

const names = table.getRowModel().rows.map((row) => row.getValue("name"));
```

## 98: What is the row model pipeline order?

Rows move through the models in a fixed order: the filtered model first, then grouped, sorted, expanded and finally paginated. Each stage reads the output of the one before it. A server stage that is set to manual must already have done its work before the rows reach the table, or the table will process them again.

## 99: What do manual modes mean for the pipeline?

A manual option, such as `manualSorting` or `manualFiltering`, tells the table to skip that stage and trust the rows it receives. The data must already be sorted, filtered or paged. Mixing server and client stages on the same stage causes double work or wrong results, so decide the owner of each stage on purpose.

## 100: How does row identity affect selection and expansion?

The state stores ids, not row objects. If the default index id is used and the data is reordered, the selection moves to the wrong rows. Set `getRowId` to a field that stays the same for each record, such as a database id.

## 101: What are the cell selection features?

`cellSelectionFeature` lets users select a range of cells, not only rows. The state has the selected cell ids and the focused cell. You read them with `table.getSelectedCellIds()` and change them with `table.setCellSelection()`. Keyboard and mouse handling is the renderer's job.

## 102: What is cell spanning?

`cellSpanningFeature` lets one cell cover several rows or columns. A cell reports its span with `cell.getRowSpan()` and `cell.getColSpan()`. Cells under a span report `cell.getIsCovered()`, and your markup should skip rendering them.

## 103: How does faceting work?

`columnFacetingFeature` builds lists of values for each column, such as the unique values for a status filter, and the min and max for a range. Register the faceted row model slot and the faceting feature, then read the values with `column.getFacetedUniqueValues()` or `column.getFacetedMinMaxValues()`. Use these to show counts next to filter options.

## 104: How do you move row processing into a Web Worker?

The package has `createTableWorker` and `createWorkerRowModel` for this. The worker runs the row model work, and the main thread gets the result. Each side of the split needs its own setup, so read the worker reference in the package before you wire it up.

## 105: What is the memory cost of the default setup?

Each feature adds its state, methods and row model work. A table with only sorting does not pay for filtering. The main cost is recomputing the row models, so the biggest wins come from stable data and columns, narrow subscriptions and virtualization of the final rows.

## 106: How do you test a table without rendering it?

Use `constructTable` with the same features and columns, feed it sample data, and check `table.getRowModel().rows` or the state after you call the actions. This keeps tests fast and does not depend on React. Test the React rendering separately.

## 107: How do you keep a huge table fast?

Keep `data` and `columns` stable. Do sort, filter and paging on the server for large sets. Virtualize the rows you render. Narrow the subscriptions so only the parts that change re-render. Avoid building new objects inside cell renderers.

## 108: How do you migrate a v8 table without rewriting everything?

Use `useLegacyTable` from `@tanstack/react-table/legacy`. It works like the v8 hook and bundles every feature, so it is a temporary bridge. Move one table at a time to `useTable` with explicit features, then remove the legacy import. The bundle will be larger until you finish.

## 109: What are the most common causes of a broken v9 migration?

Calling a feature API, such as sorting or pinning methods, when its feature was never registered in `tableFeatures()`. The old `getCoreRowModel()` and `get*RowModel()` options left in place. Destructured methods that lost their binding. `left` and `right` used in state or CSS. Sorting names still using `sortingFn`. A new `data` array created on each render.

## 110: How do you handle a controlled slice that has no update path?

If you pass `state.sorting` without `onSortingChange`, the table cannot change the sort, and the UI looks stuck. Pair every controlled value with its matching change callback, and test that both the value and the updater form work.

## 111: How do you connect the table to server data with a cursor instead of a page number?

Table pagination works on page indexes and counts. For cursor paging, keep the cursor in your own state, fetch the next block, and pass only that block with `manualPagination`. Set `rowCount` only when you know the total. Otherwise the next and last buttons can be wrong, so you may want to hide them.

## 112: How do you update one cell in an editable table?

Do not mutate the row object. Create a new `data` array where only the changed row is a new object, and pass it back to `useTable`. The table then rebuilds the row models with the new value. Keep the change function in `tableMeta` if many cells need it.

## 113: How do you put the sort and page in the URL and keep them in sync?

Read the values from the router's search params, pass them to `state`, and write them back in the change callbacks. Keep the router as the owner of those slices, so the back button and refresh keep working. Do not copy the values into a second state variable, or the two can drift apart.

## 114: How do you make the table accessible?

The table gives you the state, but the markup is your job. Use real `table`, `thead`, `tbody`, `th` and `td` elements. Set `aria-sort` on sortable headers, make the sort control a button, and label selection checkboxes. Test keyboard use for every action.

## 115: How do you decide between client and server processing?

Use client processing when the full data set is small enough to load, such as a few thousand rows. Use server processing when the data is large, changes often, or has to be filtered by rules that only the database knows. Server processing needs the manual flags, the total count and a clear owner for each stage.

## 116: How do you tell whether a bug is in the table or in your data?

Log `table.getCoreRowModel().rows` and the final `table.getRowModel().rows`. If the core rows are wrong, the data or the columns are wrong. If the core rows are right but the final rows are wrong, check the state and which features are registered.

## 117: When should you choose TanStack Table over a full data grid?

Choose it when you want full control over markup and styling, you already have a design system, and you are happy to build the UI pieces such as the pager and the filter inputs. Choose a full grid, such as AG Grid, when you need built-in editing, large feature sets, and a ready-made look.

## 118: How does TanStack Table compare with AG Grid and MUI X Data Grid?

TanStack Table is headless. It gives you logic and typed models, and your team builds the markup and styles. AG Grid and MUI X Data Grid are full components that come with their own markup and styles. The full grids are usually faster to start with. TanStack Table fits better when the table has to match an existing design system closely.

## 119: How do you combine TanStack Table with TanStack Virtual for wide tables?

Virtualize columns as well as rows when a table has too many columns to render at once. Use the widths from `column.getSize()` to place each visible column, and let the virtualizer decide which columns are in view. The table still owns the column order, sizes and pinning. The virtualizer only decides what to draw.

## 120: What should a senior developer check before shipping a table?

Check that the data and columns are stable. Confirm each stage has one owner, either the server or the client. Make sure every controlled slice has an update path. Test sorting, filtering, paging, selection and any pinning or resizing in both text directions. Keep the markup accessible, and confirm the bundle only includes the features you register.
