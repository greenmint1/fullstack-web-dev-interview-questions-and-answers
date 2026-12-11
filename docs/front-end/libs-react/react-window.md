# react-window Interview Questions and Answers

_Last updated: December 11, 2026_

This file has 150 questions and answers about react-window, the library for rendering large lists and grids by only mounting the rows and cells that are visible: 50 easy, 50 moderate and 50 advanced. The answers target react-window 2.x (2.5.5 was the latest release on npm when this file was written, and it needs React 18 or 19). Where the v1 API (FixedSizeList, VariableSizeList, FixedSizeGrid, itemData and react-virtualized-auto-sizer) appears only where migration or older code makes it relevant, and those answers call it legacy.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is react-window?](#1-what-is-react-window)
- [2: What problem does list virtualization solve?](#2-what-problem-does-list-virtualization-solve)
- [3: How does windowing work conceptually?](#3-how-does-windowing-work-conceptually)
- [4: How do you install react-window?](#4-how-do-you-install-react-window)
- [5: Which React versions does react-window 2 support?](#5-which-react-versions-does-react-window-2-support)
- [6: What is the difference between a list and a grid in react-window?](#6-what-is-the-difference-between-a-list-and-a-grid-in-react-window)
- [7: What does react-window 2 export?](#7-what-does-react-window-2-export)
- [8: What does the List component require as props?](#8-what-does-the-list-component-require-as-props)
- [9: What is rowCount and why is it needed?](#9-what-is-rowcount-and-why-is-it-needed)
- [10: What is rowComponent?](#10-what-is-rowcomponent)
- [11: What props does rowComponent receive by default?](#11-what-props-does-rowcomponent-receive-by-default)
- [12: Why must the row component apply the style prop?](#12-why-must-the-row-component-apply-the-style-prop)
- [13: What is rowProps and how is it different from props passed to the element?](#13-what-is-rowprops-and-how-is-it-different-from-props-passed-to-the-element)
- [14: What is rowHeight and which formats does it accept?](#14-what-is-rowheight-and-which-formats-does-it-accept)
- [15: What is a fixed size list?](#15-what-is-a-fixed-size-list)
- [16: What is a variable size list?](#16-what-is-a-variable-size-list)
- [17: What is a dynamic size list?](#17-what-is-a-dynamic-size-list)
- [18: What does overscanCount do?](#18-what-does-overscancount-do)
- [19: What is the default overscanCount?](#19-what-is-the-default-overscancount)
- [20: How do you give a List a height?](#20-how-do-you-give-a-list-a-height)
- [21: Why does a List render nothing when it has no height?](#21-why-does-a-list-render-nothing-when-it-has-no-height)
- [22: What is the Grid component?](#22-what-is-the-grid-component)
- [23: What props does Grid require?](#23-what-props-does-grid-require)
- [24: What is cellComponent and what props does it receive?](#24-what-is-cellcomponent-and-what-props-does-it-receive)
- [25: How do columnWidth and rowHeight work on Grid?](#25-how-do-columnwidth-and-rowheight-work-on-grid)
- [26: What is cellProps?](#26-what-is-cellprops)
- [27: What is the difference between cellProps and the index props like columnIndex?](#27-what-is-the-difference-between-cellprops-and-the-index-props-like-columnindex)
- [28: How do you set a column width as a percentage in a Grid?](#28-how-do-you-set-a-column-width-as-a-percentage-in-a-grid)
- [29: How do you scroll a List to a specific row?](#29-how-do-you-scroll-a-list-to-a-specific-row)
- [30: What is listRef and how do you create one with useListRef?](#30-what-is-listref-and-how-do-you-create-one-with-uselistref)
- [31: What does useListCallbackRef do?](#31-what-does-uselistcallbackref-do)
- [32: What is the element getter on the imperative API?](#32-what-is-the-element-getter-on-the-imperative-api)
- [33: How do you scroll a Grid to a cell?](#33-how-do-you-scroll-a-grid-to-a-cell)
- [34: What is onRowsRendered?](#34-what-is-onrowsrendered)
- [35: What is onCellsRendered?](#35-what-is-oncellsrendered)
- [36: What does the align option in scrollToRow accept?](#36-what-does-the-align-option-in-scrolltorow-accept)
- [37: What does the behavior option accept in scrollToRow?](#37-what-does-the-behavior-option-accept-in-scrolltorow)
- [38: What is defaultHeight used for?](#38-what-is-defaultheight-used-for)
- [39: What is the defaultScrollOffset prop?](#39-what-is-the-defaultscrolloffset-prop)
- [40: What is rowKey and why do you use it?](#40-what-is-rowkey-and-why-do-you-use-it)
- [41: Why should rowKey be memoized with useCallback?](#41-why-should-rowkey-be-memoized-with-usecallback)
- [42: What key does a List use for rows by default?](#42-what-key-does-a-list-use-for-rows-by-default)
- [43: What is the tagName prop?](#43-what-is-the-tagname-prop)
- [44: How do you apply a className and style to a List?](#44-how-do-you-apply-a-classname-and-style-to-a-list)
- [45: What does the children prop of List render?](#45-what-does-the-children-prop-of-list-render)
- [46: What is the scrollElement prop?](#46-what-is-the-scrollelement-prop)
- [47: What does scrollElement "window" do?](#47-what-does-scrollelement-window-do)
- [48: How do you pass an ancestor element to scrollElement?](#48-how-do-you-pass-an-ancestor-element-to-scrollelement)
- [49: What does onResize on List do?](#49-what-does-onresize-on-list-do)
- [50: What is getScrollbarSize used for?](#50-what-is-getscrollbarsize-used-for)

### Moderate Questions (51-100)

- [51: Why should you memoize row components?](#51-why-should-you-memoize-row-components)
- [52: Why does an inline rowComponent cause problems?](#52-why-does-an-inline-rowcomponent-cause-problems)
- [53: How do changes to rowProps affect rendering?](#53-how-do-changes-to-rowprops-affect-rendering)
- [54: How do you pass a data array through rowProps?](#54-how-do-you-pass-a-data-array-through-rowprops)
- [55: Which keys are forbidden in rowProps?](#55-which-keys-are-forbidden-in-rowprops)
- [56: How do you type a row component in TypeScript?](#56-how-do-you-type-a-row-component-in-typescript)
- [57: How do you type the rowProps value for a List?](#57-how-do-you-type-the-rowprops-value-for-a-list)
- [58: What is CellComponentProps for?](#58-what-is-cellcomponentprops-for)
- [59: How do you render a list of 10,000 rows with fixed height?](#59-how-do-you-render-a-list-of-10000-rows-with-fixed-height)
- [60: How does useDynamicRowHeight work?](#60-how-does-usedynamicrowheight-work)
- [61: What is the DynamicRowHeight object?](#61-what-is-the-dynamicrowheight-object)
- [62: What are initialRowHeights in useDynamicRowHeight?](#62-what-are-initialrowheights-in-usedynamicrowheight)
- [63: When should you change the key of useDynamicRowHeight?](#63-when-should-you-change-the-key-of-usedynamicrowheight)
- [64: How does the dynamic height cache measure rows?](#64-how-does-the-dynamic-height-cache-measure-rows)
- [65: How do you choose a good defaultRowHeight?](#65-how-do-you-choose-a-good-defaultrowheight)
- [66: How does a variable height function work?](#66-how-does-a-variable-height-function-work)
- [67: How do you scroll to an item and center it?](#67-how-do-you-scroll-to-an-item-and-center-it)
- [68: What is the difference between align "start" and "smart"?](#68-what-is-the-difference-between-align-start-and-smart)
- [69: How do you animate a scroll to a row?](#69-how-do-you-animate-a-scroll-to-a-row)
- [70: Why does smooth scrolling behave differently in dynamic lists?](#70-why-does-smooth-scrolling-behave-differently-in-dynamic-lists)
- [71: How do you scroll to the last row?](#71-how-do-you-scroll-to-the-last-row)
- [72: How do you keep a scrolled-to row visible under a sticky header?](#72-how-do-you-keep-a-scrolled-to-row-visible-under-a-sticky-header)
- [73: How do you build a sticky header row above a List?](#73-how-do-you-build-a-sticky-header-row-above-a-list)
- [74: How do you build a sticky first column in a Grid?](#74-how-do-you-build-a-sticky-first-column-in-a-grid)
- [75: How do you size a List to fill its container?](#75-how-do-you-size-a-list-to-fill-its-container)
- [76: How does onResize help with sizing?](#76-how-does-onresize-help-with-sizing)
- [77: How do you make a List scroll with the page?](#77-how-do-you-make-a-list-scroll-with-the-page)
- [78: How do you use a scrollable ancestor with scrollElement?](#78-how-do-you-use-a-scrollable-ancestor-with-scrollelement)
- [79: How do you add infinite loading to a List?](#79-how-do-you-add-infinite-loading-to-a-list)
- [80: What does isRowLoaded do?](#80-what-does-isrowloaded-do)
- [81: What should loadMoreRows return?](#81-what-should-loadmorerows-return)
- [82: What do minimumBatchSize and threshold control?](#82-what-do-minimumbatchsize-and-threshold-control)
- [83: How does useInfiniteLoader connect to the list?](#83-how-does-useinfiniteloader-connect-to-the-list)
- [84: How do you render a placeholder row while loading?](#84-how-do-you-render-a-placeholder-row-while-loading)
- [85: How do you use the InfiniteLoader render prop instead of the hook?](#85-how-do-you-use-the-infiniteloader-render-prop-instead-of-the-hook)
- [86: How do you handle errors in loadMoreRows?](#86-how-do-you-handle-errors-in-loadmorerows)
- [87: How do you handle sorting or filtering with dynamic heights?](#87-how-do-you-handle-sorting-or-filtering-with-dynamic-heights)
- [88: How do you use useIsScrolling in a list?](#88-how-do-you-use-useisscrolling-in-a-list)
- [89: How do you keep the scroll position when the data changes?](#89-how-do-you-keep-the-scroll-position-when-the-data-changes)
- [90: When should you use defaultScrollOffset instead of scrollToRow?](#90-when-should-you-use-defaultscrolloffset-instead-of-scrolltorow)
- [91: How do you build a headless table with useVirtualizer?](#91-how-do-you-build-a-headless-table-with-usevirtualizer)
- [92: What does useVirtualizer return?](#92-what-does-usevirtualizer-return)
- [93: How do you position the items returned by useVirtualizer?](#93-how-do-you-position-the-items-returned-by-usevirtualizer)
- [94: How do you handle keyboard navigation in a virtualized list?](#94-how-do-you-handle-keyboard-navigation-in-a-virtualized-list)
- [95: How do you make list rows accessible?](#95-how-do-you-make-list-rows-accessible)
- [96: How do you test react-window in jsdom?](#96-how-do-you-test-react-window-in-jsdom)
- [97: How do you mock ResizeObserver for tests?](#97-how-do-you-mock-resizeobserver-for-tests)
- [98: How do you test that a list scrolls to a row?](#98-how-do-you-test-that-a-list-scrolls-to-a-row)
- [99: How do you query rows in a react-window test?](#99-how-do-you-query-rows-in-a-react-window-test)
- [100: How do you test a scroll event on a list?](#100-how-do-you-test-a-scroll-event-on-a-list)

### Advanced Questions (101-150)

- [101: How does react-window decide which rows to render?](#101-how-does-react-window-decide-which-rows-to-render)
- [102: What is the cost of a large overscanCount?](#102-what-is-the-cost-of-a-large-overscancount)
- [103: How do fixed and variable heights get their offsets?](#103-how-do-fixed-and-variable-heights-get-their-offsets)
- [104: Why are dynamic heights more expensive than fixed heights?](#104-why-are-dynamic-heights-more-expensive-than-fixed-heights)
- [105: Why do scroll updates not re-render the whole list?](#105-why-do-scroll-updates-not-re-render-the-whole-list)
- [106: How do scroll events reach the list?](#106-how-do-scroll-events-reach-the-list)
- [107: How does the style prop position rows?](#107-how-does-the-style-prop-position-rows)
- [108: How do you profile a virtualized list?](#108-how-do-you-profile-a-virtualized-list)
- [109: How do you tune overscanCount for expensive rows?](#109-how-do-you-tune-overscancount-for-expensive-rows)
- [110: Why should row components do as little work as possible?](#110-why-should-row-components-do-as-little-work-as-possible)
- [111: How do you use React.memo with a custom comparison on rows?](#111-how-do-you-use-reactmemo-with-a-custom-comparison-on-rows)
- [112: Should scroll-driven state updates use startTransition?](#112-should-scroll-driven-state-updates-use-starttransition)
- [113: How does useIsScrolling reduce work, and what is the scrollend fallback?](#113-how-does-useisscrolling-reduce-work-and-what-is-the-scrollend-fallback)
- [114: How does react-window support right-to-left layouts?](#114-how-does-react-window-support-right-to-left-layouts)
- [115: How do you server render a List?](#115-how-do-you-server-render-a-list)
- [116: What are the main differences between react-window 1 and 2?](#116-what-are-the-main-differences-between-react-window-1-and-2)
- [117: How do you migrate FixedSizeList to List?](#117-how-do-you-migrate-fixedsizelist-to-list)
- [118: How do you migrate the children render function?](#118-how-do-you-migrate-the-children-render-function)
- [119: What replaces itemData in v2?](#119-what-replaces-itemdata-in-v2)
- [120: What replaces the class instance ref in v2?](#120-what-replaces-the-class-instance-ref-in-v2)
- [121: What replaces itemCount and itemSize?](#121-what-replaces-itemcount-and-itemsize)
- [122: What replaces resetAfterIndex in VariableSizeList?](#122-what-replaces-resetafterindex-in-variablesizelist)
- [123: What replaces FixedSizeGrid and VariableSizeGrid?](#123-what-replaces-fixedsizegrid-and-variablesizegrid)
- [124: What replaces react-virtualized-auto-sizer?](#124-what-replaces-react-virtualized-auto-sizer)
- [125: Did the accessibility attributes change in v2?](#125-did-the-accessibility-attributes-change-in-v2)
- [126: Did the scroll alignment values change in v2?](#126-did-the-scroll-alignment-values-change-in-v2)
- [127: How do you migrate a VariableSizeList with estimated sizes?](#127-how-do-you-migrate-a-variablesizelist-with-estimated-sizes)
- [128: How does react-window compare with react-virtualized?](#128-how-does-react-window-compare-with-react-virtualized)
- [129: How does react-window compare with @tanstack/react-virtual?](#129-how-does-react-window-compare-with-tanstackreact-virtual)
- [130: When would you pick TanStack Virtual over react-window?](#130-when-would-you-pick-tanstack-virtual-over-react-window)
- [131: When would you pick react-window over TanStack Virtual?](#131-when-would-you-pick-react-window-over-tanstack-virtual)
- [132: Can react-window handle a table layout?](#132-can-react-window-handle-a-table-layout)
- [133: Which react-window component should you start with?](#133-which-react-window-component-should-you-start-with)
- [134: How do you choose between fixed, function and dynamic row heights?](#134-how-do-you-choose-between-fixed-function-and-dynamic-row-heights)
- [135: What does a List do with rowHeight given as a percentage?](#135-what-does-a-list-do-with-rowheight-given-as-a-percentage)
- [136: How do you handle images inside rows that load late?](#136-how-do-you-handle-images-inside-rows-that-load-late)
- [137: How do you handle row height changes caused by async content?](#137-how-do-you-handle-row-height-changes-caused-by-async-content)
- [138: How do you build a virtualized table with a sticky header?](#138-how-do-you-build-a-virtualized-table-with-a-sticky-header)
- [139: What are the SEO and browser find trade-offs of virtualization?](#139-what-are-the-seo-and-browser-find-trade-offs-of-virtualization)
- [140: How do you implement drag and drop reordering in a virtualized list?](#140-how-do-you-implement-drag-and-drop-reordering-in-a-virtualized-list)
- [141: How do you handle a window resize with fixed row heights?](#141-how-do-you-handle-a-window-resize-with-fixed-row-heights)
- [142: How do you combine react-window with TanStack Query infinite queries?](#142-how-do-you-combine-react-window-with-tanstack-query-infinite-queries)
- [143: A list stutters while scrolling. What do you check first?](#143-a-list-stutters-while-scrolling-what-do-you-check-first)
- [144: scrollToRow lands on the wrong row in a dynamic height list. Why?](#144-scrolltorow-lands-on-the-wrong-row-in-a-dynamic-height-list-why)
- [145: How do you keep the scroll position in a chat log when older messages load at the top?](#145-how-do-you-keep-the-scroll-position-in-a-chat-log-when-older-messages-load-at-the-top)
- [146: Why is a list blank after server rendering and hydration?](#146-why-is-a-list-blank-after-server-rendering-and-hydration)
- [147: How do you handle a dataset with a million rows?](#147-how-do-you-handle-a-dataset-with-a-million-rows)
- [148: How do you test accessibility in a virtualized list?](#148-how-do-you-test-accessibility-in-a-virtualized-list)
- [149: What security risks come with rendering rows from user content?](#149-what-security-risks-come-with-rendering-rows-from-user-content)
- [150: How would you design a virtualized data grid for an admin app?](#150-how-would-you-design-a-virtualized-data-grid-for-an-admin-app)

---

# Easy Questions (1-50)

## 1: What is react-window?

react-window is a small React library for virtualized rendering. Instead of mounting thousands of DOM nodes, it mounts only the rows or cells that fit in the viewport plus a few extra items on each side. The package is maintained by Brian Vaughn and ships `List`, `Grid` and a set of hooks in version 2.

## 2: What problem does list virtualization solve?

Rendering a very long list means creating a DOM node, running React reconciliation and laying out every item, even if the user only sees twenty of them. That makes the initial render slow, memory usage high and scrolling janky. Virtualization keeps the number of mounted nodes roughly constant, so the cost depends on the viewport size and not on the data size.

## 3: How does windowing work conceptually?

The component knows the total number of items, the size of each item and the current scroll offset. From those numbers it calculates which index range is visible, renders only that range, and offsets each rendered item with an absolute position so the scrollbar still reflects the full height. As the user scrolls, the visible range is recalculated and items are mounted or unmounted.

## 4: How do you install react-window?

Install the package from npm with your package manager. The types are bundled, so there is no separate `@types` package to add.

```bash
npm install react-window
```

## 5: Which React versions does react-window 2 support?

The peer dependencies declare React 18 and 19 for `react` and `react-dom`, and `@types/react` 18.2.6 or 19 for TypeScript projects. The package is published as ES modules with a CommonJS build, so it works with modern bundlers as well as older Node setups.

## 6: What is the difference between a list and a grid in react-window?

`List` virtualizes one dimension: rows stacked vertically. `Grid` virtualizes two dimensions, rows and columns, so it suits spreadsheets, calendars and large tables. Both share the same ideas (a count, a size and a render component), but `Grid` needs a column count and a column width as well.

## 7: What does react-window 2 export?

The main exports are `List`, `Grid`, `useListRef`, `useListCallbackRef`, `useGridRef`, `useGridCallbackRef`, `useDynamicRowHeight`, `useIsScrolling`, `useVirtualizer`, `getScrollbarSize` and the TypeScript helper types such as `RowComponentProps` and `CellComponentProps`. The v1 components `FixedSizeList`, `VariableSizeList` and `FixedSizeGrid` are not exported by the v2 package.

## 8: What does the List component require as props?

A `List` needs at least `rowComponent`, `rowCount`, `rowHeight` and `rowProps`. `rowComponent` is the function that renders one row, `rowCount` is the number of rows, `rowHeight` describes how tall each row is, and `rowProps` holds extra values passed to every row.

```jsx
import { List } from "react-window";

function Names({ names }) {
  return (
    <List
      rowComponent={NameRow}
      rowCount={names.length}
      rowHeight={32}
      rowProps={{ names }}
      style={{ height: 400 }}
    />
  );
}

function NameRow({ index, style, names }) {
  return <div style={style}>{names[index]}</div>;
}
```

## 9: What is rowCount and why is it needed?

`rowCount` tells the list how many items exist in total. The library uses it to size the scrollable area and to clamp the visible range, so it must match your data. If the total is unknown, as in an infinite feed, you can pass a large estimate and update it as data loads.

## 10: What is rowComponent?

`rowComponent` is the React component the list calls for each visible row. It is a prop, not a child, so you pass the component itself, for example `rowComponent={Row}`. The component receives `index`, `style` and `ariaAttributes` from the library, along with any values from `rowProps`.

## 11: What props does rowComponent receive by default?

The row component receives `index` (the zero-based position of the row), `style` (an object with absolute position and size that you must apply to the root element), and `ariaAttributes` (an object with `role: "listitem"`, `aria-posinset` and `aria-setsize`). Everything in `rowProps` is spread in alongside these.

## 12: Why must the row component apply the style prop?

The `style` object contains the `position`, `top` and `height` values that place the row at the correct offset inside the scrollable area. If the root element of the row ignores `style`, every row renders at the same position and the list looks broken. Spread `ariaAttributes` on the same root element so screen readers get the right list position information.

```jsx
function Row({ index, style, ariaAttributes, items }) {
  return (
    <div style={style} {...ariaAttributes} className="row">
      {items[index].label}
    </div>
  );
}
```

## 13: What is rowProps and how is it different from props passed to the element?

`rowProps` is an object that the list passes to every row component, and the library re-renders rows when its values change. It is the only way to hand data to a row when you do not want to create a new component for each render. It must not contain the reserved keys `ariaAttributes`, `index` or `style`, because the library supplies those itself.

## 14: What is rowHeight and which formats does it accept?

`rowHeight` describes the height of each row. It accepts a number of pixels, a percentage string such as `"100%"` that is relative to the list's own height, a function `(index, rowProps) => number` that returns pixels, or a dynamic height cache created with `useDynamicRowHeight`. The format you choose decides how much work the list does to calculate offsets.

## 15: What is a fixed size list?

A fixed size list has every row the same height, so `rowHeight` is a single number. The library can calculate the offset of any row with simple arithmetic, which is the cheapest option. It is the right choice for uniform rows such as table-like lists or chat rows with a known height.

## 16: What is a variable size list?

A variable size list has rows of different heights that you can calculate ahead of time, for example from the length of the text or the type of the item. You express this by passing a function as `rowHeight`. The library calls the function for offsets, so keep the function fast and free of side effects.

## 17: What is a dynamic size list?

A dynamic size list has rows whose height is only known after they render, such as rows with wrapped text, images or user-generated content. You create a cache with `useDynamicRowHeight` and pass it as `rowHeight`. The list renders rows at an estimated height, measures them with a `ResizeObserver` and updates the layout.

## 18: What does overscanCount do?

`overscanCount` is the number of extra rows or cells rendered above and below the visible area. Rendering a few extra items reduces blank flashes when the user scrolls quickly. The default is 3, and raising it costs more DOM nodes and more rendering work on each scroll.

## 19: What is the default overscanCount?

The default `overscanCount` is 3 for both `List` and `Grid`, according to the library's type documentation. Increase it when rows are cheap and fast scrolling shows blank gaps, and keep it low when each row is expensive to render.

## 20: How do you give a List a height?

A `List` fills the height that its `style` prop or its parent gives it, so you must set a height. The simplest option is an inline height on `style`, such as `style={{ height: 400 }}`. You can also give a flex or grid child a definite height and let the list fill it, but the list cannot size itself to content.

## 21: Why does a List render nothing when it has no height?

A list with zero height has no visible area, so the library renders no rows. This is the most common first-day problem with react-window. Give the list an explicit height through `style`, or make its parent a container with a height that is known when the list mounts.

## 22: What is the Grid component?

`Grid` renders a two-dimensional virtualized area. It has `rowCount`, `columnCount`, `rowHeight`, `columnWidth` and a `cellComponent` that renders each cell. Only the cells inside the visible rectangle, plus overscan, are mounted.

## 23: What props does Grid require?

A `Grid` requires `cellComponent`, `cellProps`, `columnCount`, `columnWidth`, `rowCount` and `rowHeight`. `cellProps` can be an empty object when the cell component needs no extra data. The grid must also have a height and width, either through `style` or through its parent.

```jsx
import { Grid } from "react-window";

function Sheet({ rows, columns }) {
  return (
    <Grid
      cellComponent={Cell}
      cellProps={{ rows }}
      columnCount={columns.length}
      columnWidth={120}
      rowCount={rows.length}
      rowHeight={28}
      style={{ height: 500, width: 800 }}
    />
  );
}

function Cell({ columnIndex, rowIndex, style, rows }) {
  return <div style={style}>{rows[rowIndex][columnIndex]}</div>;
}
```

## 24: What is cellComponent and what props does it receive?

`cellComponent` is the component that renders one cell in a `Grid`. The library passes `columnIndex`, `rowIndex`, `style` and `ariaAttributes`, plus every key from `cellProps`. Apply `style` to the root element so the cell is placed correctly.

## 25: How do columnWidth and rowHeight work on Grid?

Both accept a number of pixels, a percentage string relative to the grid's size, or a function. The function form receives an index and the `cellProps` object, so you can compute sizes from your data. Use numbers when all cells share a size, because they are the cheapest to calculate.

## 26: What is cellProps?

`cellProps` is the grid equivalent of `rowProps`. It is an object of values that the library passes to every cell component, and the grid re-renders cells when its values change. Do not put `ariaAttributes`, `columnIndex`, `rowIndex` or `style` in it.

## 27: What is the difference between cellProps and the index props like columnIndex?

`columnIndex` and `rowIndex` identify a cell's position and change as the user scrolls, because the library reuses the cell that sits at a given position. `cellProps` holds the data or callbacks that stay the same for all cells until you change them. Keep the data in `cellProps` and derive the value for each cell from the indexes.

## 28: How do you set a column width as a percentage in a Grid?

Pass a string such as `"25%"` to `columnWidth`. The percentage is relative to the grid's current width, so the grid must have a measured width before the percentage can resolve. On the server, add a `defaultWidth` so the first render knows how many columns to draw.

## 29: How do you scroll a List to a specific row?

Create a ref with `useListRef`, pass it to the list as `listRef`, and call `scrollToRow` on the ref's current value. The method accepts `{ index, align, behavior }`. The ref gives you imperative control without rendering the list again.

```jsx
import { List, useListRef } from "react-window";

function Inbox({ messages, jumpTo }) {
  const listRef = useListRef(null);

  return (
    <>
      <button
        onClick={() =>
          listRef.current?.scrollToRow({ index: jumpTo, align: "center" })
        }
      >
        Jump
      </button>
      <List
        listRef={listRef}
        rowComponent={MessageRow}
        rowCount={messages.length}
        rowHeight={48}
        rowProps={{ messages }}
        style={{ height: 480 }}
      />
    </>
  );
}
```

## 30: What is listRef and how do you create one with useListRef?

`listRef` is the prop that connects a `List` to its imperative API. `useListRef` returns a typed ref object that you pass to `listRef`. The imperative API has a `scrollToRow` method and an `element` getter that returns the outermost DOM node, or `null` when the list is not mounted.

## 31: What does useListCallbackRef do?

`useListCallbackRef` returns a `useState` tuple, the current imperative API (or `null` before mount) and a setter that you pass to `listRef` as a callback ref. Because the setter is state, the component re-renders when the list mounts, so you can, for example, enable a button only after the list is ready. Use `useListRef` when you only need to call methods inside event handlers.

## 32: What is the element getter on the imperative API?

The `element` getter returns the list's outermost HTML element if it is mounted, and `null` otherwise. You can use it to read the element's size, attach a listener or find out whether the list has mounted yet. Do not cache the element across renders, because it can change when the list remounts.

## 33: How do you scroll a Grid to a cell?

Use the grid ref and call `scrollToCell` with `rowIndex`, `columnIndex` and optional alignments. The grid also has `scrollToRow` and `scrollToColumn` for single-axis moves. Each method throws a `RangeError` if you pass an index outside the grid.

```jsx
gridRef.current?.scrollToCell({
  rowIndex: 120,
  columnIndex: 4,
  rowAlign: "center",
  columnAlign: "start",
  behavior: "smooth",
});
```

## 34: What is onRowsRendered?

`onRowsRendered` is a callback that the list calls when the visible range changes. It receives two objects, one with the visible `startIndex` and `stopIndex` and one with the same values including overscan. It is the hook that infinite loading and analytics use to know what the user is looking at.

## 35: What is onCellsRendered?

`onCellsRendered` is the grid version of `onRowsRendered`. It reports the visible and overscanned ranges for rows and columns through `rowStartIndex`, `rowStopIndex`, `columnStartIndex` and `columnStopIndex`. Use it when you need to know which cells are on screen.

## 36: What does the align option in scrollToRow accept?

`align` accepts `"auto"`, `"center"`, `"end"`, `"smart"` and `"start"`. These match the alignment options of the browser's `scrollIntoView`. `"start"` puts the row at the top of the viewport and `"center"` puts it in the middle, which is usually the best choice for a highlighted search result.

## 37: What does the behavior option accept in scrollToRow?

`behavior` accepts `"auto"`, `"instant"` or `"smooth"`. `"instant"` jumps straight to the row, and `"smooth"` animates the scroll. For dynamic height lists the library animates smooth scrolls itself, so the destination can be corrected as rows are measured.

## 38: What is defaultHeight used for?

`defaultHeight` is the viewport height, in pixels, that the list uses before it can measure its real height. It matters during server rendering, where nothing can be measured, because the value decides how many rows are included in the HTML. Set it to the height you expect the list to have.

## 39: What is the defaultScrollOffset prop?

`defaultScrollOffset` sets the initial vertical scroll position of a `List` when it first mounts. It is applied once, so changing it later does not scroll the list. When you pass `scrollElement`, the library ignores `defaultScrollOffset`, so use `scrollToRow` instead.

## 40: What is rowKey and why do you use it?

`rowKey` returns a React key for each row. By default the list uses the row index, which is fine for static data but causes stateful rows to be reused for the wrong item when the list is sorted or filtered. A key based on the item's id keeps each row's state with its data.

```jsx
const rowKey = useCallback((index, data) => data.items[index].id, [data.items]);
```

## 41: Why should rowKey be memoized with useCallback?

The library calls `rowKey` during render, so the prop cannot be memoized automatically. An inline function gets a new identity on every render, which makes the list do more work than necessary. Wrap the function in `useCallback` and list its real dependencies.

## 42: What key does a List use for rows by default?

By default a `List` uses the row index as the React key. This keeps the DOM stable as the user scrolls, because the same index is reused for the same position. Provide `rowKey` when rows have identity that should survive sorting, filtering or insertion.

## 43: What is the tagName prop?

`tagName` sets the HTML element that the list renders as its root, such as `"ul"`. The default is `"div"`. Changing it lets you match semantic markup, but make sure the children you render are valid inside that element, for example `li` inside `ul`.

## 44: How do you apply a className and style to a List?

Pass `className` for CSS classes and `style` for inline styles. The `style` prop also sets the list's dimensions, so include `height` and, if needed, `width`. Other standard `div` attributes such as `id`, `aria-label` and `data-*` attributes are accepted as well, since `ListProps` extends `HTMLAttributes`.

## 45: What does the children prop of List render?

The `children` prop renders content inside the list but above the rows, which is where overlays, tooltips or a sticky header can go. It is not a render function for rows. Use `rowComponent` to render each row.

## 46: What is the scrollElement prop?

`scrollElement` tells the list which element scrolls, when that element is not the list itself. It accepts `"window"`, an HTML element, or `null` until the element has mounted. Use it when the list sits inside a page that scrolls as a whole, or inside an ancestor with its own scrollbar.

## 47: What does scrollElement "window" do?

Setting `scrollElement` to `"window"` makes the list scroll with the page. The list renders at its full height and only mounts the rows inside the viewport. This is a good fit for long feeds that sit between other page content, such as a header and footer.

## 48: How do you pass an ancestor element to scrollElement?

Store the element in state with a callback ref, then pass the state value to `scrollElement`. The value is `null` on the first render, so the list renders nothing special until the element is available. Do not read the element from a ref object during render, because it will be `null` at that point.

```jsx
function Feed({ items }) {
  const [scroller, setScroller] = useState(null);

  return (
    <div ref={setScroller} style={{ height: 600, overflowY: "auto" }}>
      <List
        scrollElement={scroller}
        rowComponent={ItemRow}
        rowCount={items.length}
        rowHeight={60}
        rowProps={{ items }}
      />
    </div>
  );
}
```

## 49: What does onResize on List do?

`onResize` is called when the list's own outer element changes size. It receives the new size and the previous size. Use it to recalculate something that depends on the viewport, such as the number of columns in a responsive gallery, or to scroll an item back into view after a resize.

## 50: What is getScrollbarSize used for?

`getScrollbarSize` returns the width of the browser's vertical scrollbar in pixels. Layouts often need it to avoid a horizontal jump when a list gains or loses a scrollbar. Pass `true` to force a fresh measurement, and an optional document when your code runs in an iframe.

# Moderate Questions (51-100)

## 51: Why should you memoize row components?

The list re-renders rows when their props change, and it can also re-render them as the parent updates. A row wrapped in `React.memo` skips work when its own props are equal, which keeps scrolling smooth for expensive rows. Memoization helps most when rows contain charts, editors or many child components.

```jsx
const Row = memo(function Row({ index, style, items }) {
  return <div style={style}>{items[index].title}</div>;
});
```

## 52: Why does an inline rowComponent cause problems?

If you define the row component inside another component's render function, React sees a new component type on every render. It unmounts the old rows and mounts new ones, which loses any local state and makes scrolling slow. Define `rowComponent` at module scope, or wrap it in `useCallback` only when it truly depends on parent values.

## 53: How do changes to rowProps affect rendering?

The list compares the values of `rowProps` and re-renders the visible rows when they change. Passing a new object with the same values does not force a full re-render if the values are shallowly equal, but changing any value does. Keep `rowProps` small and stable so only the rows that need to change are updated.

## 54: How do you pass a data array through rowProps?

Put the array into `rowProps` under a clear key, and read it in the row component by index. This keeps the row component generic and avoids creating closures per row. Memoize the object if its identity would otherwise change on every render.

```jsx
const rowProps = useMemo(() => ({ items, onSelect }), [items, onSelect]);

<List
  rowComponent={ItemRow}
  rowCount={items.length}
  rowHeight={44}
  rowProps={rowProps}
/>;
```

## 55: Which keys are forbidden in rowProps?

`rowProps` must not contain `ariaAttributes`, `index` or `style`. The library provides those values itself, and passing your own would conflict with its positioning and accessibility attributes. The type `ExcludeForbiddenKeys` in the package enforces this at compile time.

## 56: How do you type a row component in TypeScript?

Use the `RowComponentProps` helper type, which takes the shape of your extra props and returns the full props of the row component. This keeps `index`, `style` and `ariaAttributes` correctly typed without repeating them. Declare the extra props as a separate type and reuse it in `rowProps`.

```tsx
import type { RowComponentProps } from "react-window";

type RowExtras = { items: Item[]; onSelect: (id: string) => void };

function ItemRow({
  index,
  style,
  items,
  onSelect,
}: RowComponentProps<RowExtras>) {
  const item = items[index];
  return (
    <div style={style} onClick={() => onSelect(item.id)}>
      {item.title}
    </div>
  );
}
```

## 57: How do you type the rowProps value for a List?

The `List` infers its generic `RowProps` type from `rowProps` and from the `rowComponent` you pass. If inference fails, annotate the `rowProps` object with the same extra props type you used for the row component. Mismatched types are caught at the JSX call site, which is where you want the error.

## 58: What is CellComponentProps for?

`CellComponentProps` does for grids what `RowComponentProps` does for lists. It gives the props type of a cell component, including `columnIndex`, `rowIndex`, `style` and `ariaAttributes`, and it accepts a generic for your extra `cellProps`. Use it when the cell component lives in another file.

## 59: How do you render a list of 10,000 rows with fixed height?

Pass a number for `rowHeight` and keep the row component light. The list calculates offsets with arithmetic and mounts only about twenty rows at a time, so the data size barely affects performance. Make sure the list has a height and that each row uses the `style` object it receives.

## 60: How does useDynamicRowHeight work?

`useDynamicRowHeight` creates a cache of measured heights. You pass its return value as `rowHeight`, and the list renders each row, measures it with a `ResizeObserver` and stores the height. The cache is created with a `defaultRowHeight` that is used until a row is measured.

```jsx
import { List, useDynamicRowHeight } from "react-window";

function Comments({ comments }) {
  const rowHeight = useDynamicRowHeight({
    defaultRowHeight: 80,
    key: comments.length,
  });

  return (
    <List
      rowComponent={CommentRow}
      rowCount={comments.length}
      rowHeight={rowHeight}
      rowProps={{ comments }}
      style={{ height: 600 }}
    />
  );
}
```

## 61: What is the DynamicRowHeight object?

`DynamicRowHeight` is the object that `useDynamicRowHeight` returns. It has methods such as `getAverageRowHeight`, `getRowHeight`, `setRowHeight` and `observeRowElements`, which the list uses internally. You rarely call these methods yourself, but they are useful for tests and for custom measurement logic.

## 62: What are initialRowHeights in useDynamicRowHeight?

`initialRowHeights` is an array or a `Map` of known heights, keyed by row index. The cache uses these values in place of the default until rows are measured. This makes server-rendered lists and initial scroll positions more accurate when you can estimate heights from the data.

## 63: When should you change the key of useDynamicRowHeight?

Change the `key` when the list shows a different set of data, such as after sorting, filtering or switching a tab. The key clears all measured heights, so stale values from the old data do not leak into the new layout. Choose a key that changes only when the data set changes, not on every render.

## 64: How does the dynamic height cache measure rows?

The list passes each rendered row element to the cache, which observes it with a `ResizeObserver`. When the observed height changes, the cache stores it and the list recalculates offsets for the rows below. Measurements happen after render, so the first paint can use estimates that are corrected shortly after.

## 65: How do you choose a good defaultRowHeight?

Pick the height of a typical row, because the default is used for every row that has not been measured yet. An accurate estimate keeps the scrollbar thumb stable and avoids large jumps when real heights arrive. If your rows vary a lot, add `initialRowHeights` based on content length.

## 66: How does a variable height function work?

Pass a function as `rowHeight` that receives the index and the row props and returns a number of pixels. The list calls it for every row when it calculates offsets, so keep it fast and deterministic. It is the best option when you can compute each height from data without rendering.

```jsx
const rowHeight = (index, { items }) =>
  items[index].body.length > 200 ? 120 : 48;
```

## 67: How do you scroll to an item and center it?

Call `scrollToRow` with `align: "center"`. The item is placed in the middle of the viewport when the scroll range allows it, which makes it easy to see in context. Use `"start"` when you want the item at the top, for example after navigating to a section heading.

## 68: What is the difference between align "start" and "smart"?

`"start"` always aligns the row to the top of the viewport. `"smart"` only scrolls if the row is not already visible, and then chooses the alignment that brings it into view with the least movement. Use `"smart"` for keyboard navigation, where you want focus to move without a large jump.

## 69: How do you animate a scroll to a row?

Pass `behavior: "smooth"` to `scrollToRow`. The browser animates the scroll for fixed height lists. For dynamic height lists, the library animates the scroll itself so it can correct the destination as rows are measured on the way.

## 70: Why does smooth scrolling behave differently in dynamic lists?

With unmeasured rows the target offset is an estimate, so the browser's own smooth scroll would stop at the wrong place. The library animates the scroll step by step, measures rows as they come into view and adjusts the target. This is slightly more work, but the final position is accurate.

## 71: How do you scroll to the last row?

Call `scrollToRow` with `index: rowCount - 1` and `align: "end"`. Guard the call when `rowCount` is zero, because an index of minus one is invalid and the method throws a `RangeError`. This pattern is common for chat logs and terminal output.

## 72: How do you keep a scrolled-to row visible under a sticky header?

Add `scroll-padding-top` to the scrolling element equal to the header's height. The imperative scroll methods respect the CSS `scroll-padding` of the element, the same way the browser's `scrollIntoView` does. Without it, the target row can end up hidden behind the header.

```css
.list-scroller {
  scroll-padding-top: 48px;
}
```

## 73: How do you build a sticky header row above a List?

Render the header outside the list, in a container with a fixed position at the top of the scrolling area, and keep the column widths in sync with the rows. For a `Grid`, you can also render a separate header grid that shares the same `columnWidth` and scrolls horizontally with the body. Avoid putting the header inside the virtualized rows, because it would scroll away.

## 74: How do you build a sticky first column in a Grid?

Render a second column of cells in a separate, narrower grid that scrolls vertically in sync with the main grid. Use the `onCellsRendered` or scroll callbacks to keep the two grids aligned, or put the same row offsets in both. Keep the sticky column's cell component small, because it renders on every vertical scroll.

## 75: How do you size a List to fill its container?

Measure the container with a `ResizeObserver`, store the height in state, and pass it to `style`. A custom hook is the cleanest way to do this. The v1 package `react-virtualized-auto-sizer` did this job for you, but react-window 2 expects you to supply the dimensions.

```jsx
function useElementSize() {
  const [node, setNode] = useState(null);
  const [height, setHeight] = useState(0);

  useLayoutEffect(() => {
    if (!node) return;
    const observer = new ResizeObserver(([entry]) =>
      setHeight(entry.contentRect.height),
    );
    observer.observe(node);
    return () => observer.disconnect();
  }, [node]);

  return { ref: setNode, height };
}
```

## 76: How does onResize help with sizing?

The `onResize` prop on `List` reports the list's new size and the previous size whenever the outer element changes. You can use it instead of a separate observer when the list is the only element you need to measure. It is a good place to recalculate how many columns fit or to keep the focused row visible after a resize.

## 77: How do you make a List scroll with the page?

Set `scrollElement="window"` and give the list a height that represents the full content, or let it render at its natural height. The list mounts only the rows that intersect the viewport and measures its own position as the page scrolls. `defaultScrollOffset` is ignored in this mode, so use `scrollToRow` for programmatic navigation.

## 78: How do you use a scrollable ancestor with scrollElement?

Store the ancestor element in state through a ref callback and pass it to `scrollElement`. The list then measures its position inside that element, and `scrollToRow` scrolls the ancestor. This is the pattern to use when a panel, modal or split view has its own scrollbar.

## 79: How do you add infinite loading to a List?

Use the `react-window-infinite-loader` package. Its `useInfiniteLoader` hook returns an `onRowsRendered` callback that you pass to the list. The hook calls `loadMoreRows` when the visible range gets close to unloaded rows.

```jsx
import { List } from "react-window";
import { useInfiniteLoader } from "react-window-infinite-loader";

function Feed({ items, hasNext, fetchPage }) {
  const rowCount = hasNext ? items.length + 1 : items.length;

  const onRowsRendered = useInfiniteLoader({
    isRowLoaded: (index) => index < items.length,
    loadMoreRows: fetchPage,
    rowCount,
  });

  return (
    <List
      onRowsRendered={onRowsRendered}
      rowComponent={FeedRow}
      rowCount={rowCount}
      rowHeight={72}
      rowProps={{ items }}
      style={{ height: 600 }}
    />
  );
}
```

## 80: What does isRowLoaded do?

`isRowLoaded` receives a row index and returns `true` when the data for that row is already in memory. The loader uses it to find which ranges still need data. Keep it cheap, because the loader calls it for many indexes during each scroll.

## 81: What should loadMoreRows return?

`loadMoreRows` receives a `startIndex` and a `stopIndex` and must return a Promise that resolves when those rows are available. The loader uses the promise to avoid requesting the same range twice. Reject the promise or handle errors inside the function so the loader does not wait forever.

## 82: What do minimumBatchSize and threshold control?

`minimumBatchSize` is the smallest number of rows requested in one call, with a default of 10. `threshold` is how close to the unloaded area the visible range must get before a request starts, with a default of 15. Raise the batch size to reduce request count and lower the threshold to load later and use less bandwidth.

## 83: How does useInfiniteLoader connect to the list?

The hook returns a function with the same signature as the list's `onRowsRendered` callback. You pass that function to the list, and every time the visible range changes the loader checks whether more rows are needed. The loader does not render anything itself, so you keep full control of the list.

## 84: How do you render a placeholder row while loading?

Inside the row component, check whether the item at `index` exists, and render a skeleton or spinner when it does not. Keep the `rowCount` at the total you expect, so the scrollbar size stays steady. This avoids layout jumps when the new page arrives.

```jsx
function FeedRow({ index, style, items }) {
  const item = items[index];
  return (
    <div style={style}>{item ? item.title : <div className="skeleton" />}</div>
  );
}
```

## 85: How do you use the InfiniteLoader render prop instead of the hook?

The `InfiniteLoader` component takes the same options as the hook and a `children` function that receives `onRowsRendered`. It suits class-based code or code that already uses render props. The hook is the more common choice in function components because it avoids an extra level of nesting.

## 86: How do you handle errors in loadMoreRows?

Catch the error inside `loadMoreRows`, store it in state and show a retry control below the list. If you let the promise reject without a handler, the loader stops tracking that range and the user sees a stuck placeholder. Retrying means calling the same fetch again for the failed range.

## 87: How do you handle sorting or filtering with dynamic heights?

Change the `key` you pass to `useDynamicRowHeight` whenever the sort or filter changes, so the cache discards heights measured for the old order. Pair that with a stable `rowKey` based on item ids, so rows keep their state when they move. Without both, rows can show the wrong heights and the wrong state after a change.

## 88: How do you use useIsScrolling in a list?

`useIsScrolling` takes the scroll target and returns a boolean that is `true` while the user is scrolling. You pass it through `rowProps` so rows can render a cheap placeholder during fast scrolls and the full content once scrolling stops. This keeps expensive rows from rendering on every frame of a fling.

```jsx
const [listApi, setListApi] = useListCallbackRef(null);
const isScrolling = useIsScrolling(listApi?.element ?? null);

<List
  listRef={setListApi}
  rowProps={{ items, isScrolling }} /* ...other props */
/>;
```

## 89: How do you keep the scroll position when the data changes?

Keep the scroll offset in the list by not remounting it, and make sure the new data keeps stable keys through `rowKey`. When you prepend items, adjust the scroll position by the height of the inserted rows, or the user jumps. A `scrollToRow` call that targets the item the user was looking at restores the position reliably.

## 90: When should you use defaultScrollOffset instead of scrollToRow?

Use `defaultScrollOffset` when the list first mounts and you know the pixel position to restore, for example after navigating back to a page. Use `scrollToRow` when the user takes an action, such as clicking a link to a row, because that call works at any time. `defaultScrollOffset` is applied once, so changing it later does nothing.

## 91: How do you build a headless table with useVirtualizer?

`useVirtualizer` calculates which items to render and where, without rendering any DOM for you. You pass the item count, the scrolling element and an item size, then map over `virtualizer.items` to render rows of a `table`, a custom layout or any other markup. This is the option for cases where `List` and `Grid` are too opinionated.

## 92: What does useVirtualizer return?

It returns an object with `items`, an array of items to render with their `index`, `offset` and `size`; `totalSize`, the estimated full height in pixels; `visibleRange`, the start and stop indexes without overscan; `scrollToIndex`; and `measureElement`, a ref callback you attach to rows with dynamic sizes. The items are positioned relative to the start of the element's content, and you decide how to place them.

## 93: How do you position the items returned by useVirtualizer?

Give the container a height equal to `totalSize`, then position each item with `transform: translateY(offset px)` or an absolute `top`. Keep the rendered elements in a fragment or a relative wrapper so the browser's layout matches the calculated offsets. Attach `measureElement` to each item when its size comes from content.

```jsx
import { useState } from "react";
import { useVirtualizer } from "react-window";

function VirtualTable({ rows }) {
  const [scroller, setScroller] = useState(null);
  const virtualizer = useVirtualizer({
    count: rows.length,
    element: scroller,
    itemSize: 36,
    overscanCount: 5,
  });

  return (
    <div ref={setScroller} style={{ height: 400, overflowY: "auto" }}>
      <div style={{ height: virtualizer.totalSize, position: "relative" }}>
        {virtualizer.items.map((item) => (
          <div
            key={item.index}
            style={{
              position: "absolute",
              top: 0,
              transform: `translateY(${item.offset}px)`,
              height: item.size,
            }}
          >
            {rows[item.index].name}
          </div>
        ))}
      </div>
    </div>
  );
}
```

The element is stored in state through a callback ref, so the hook receives the real scroll element once it mounts.

## 94: How do you handle keyboard navigation in a virtualized list?

Keep the focused index in state, and on arrow keys update it and call `scrollToRow` with `align: "smart"` so the new row scrolls into view only when needed. Moving focus to the newly rendered row must happen after the scroll, so use a `requestAnimationFrame` or an effect that waits for the row to mount. Otherwise focus is set to an element that does not exist yet.

## 95: How do you make list rows accessible?

The library sets `role="listitem"`, `aria-posinset` and `aria-setsize` on each row through `ariaAttributes`, so screen readers can report the position in the full set. Spread those attributes on the row's root element, and give the list container an accessible name with `aria-label` or `aria-labelledby`. Avoid adding `role` values that conflict with the ones the library sets.

## 96: How do you test react-window in jsdom?

jsdom has no layout engine, so every element reports a size of zero and the list renders no rows by default. Pass `defaultHeight` (and `defaultWidth` for a `Grid`) so the component renders a known number of items on the first pass, and stub `ResizeObserver` because jsdom does not implement it. Tests can then query the rendered rows and assert on their content.

```jsx
import { render, screen } from "@testing-library/react";
import { List } from "react-window";

test("renders the first rows", () => {
  render(
    <List
      defaultHeight={200}
      rowComponent={Row}
      rowCount={1000}
      rowHeight={40}
      rowProps={{ labels: Array.from({ length: 1000 }, (_, i) => `Row ${i}`) }}
    />,
  );

  expect(screen.getByText("Row 0")).toBeInTheDocument();
});
```

## 97: How do you mock ResizeObserver for tests?

Define a small class with `observe`, `unobserve` and `disconnect` methods that do nothing, and assign it to `global.ResizeObserver` before the tests run. Libraries that call `observe` in an effect will then work in jsdom. If a test needs a real size change, call the callback you captured in the mock with a fake entry.

```js
class ResizeObserverStub {
  observe() {}
  unobserve() {}
  disconnect() {}
}

globalThis.ResizeObserver = ResizeObserverStub;
```

## 98: How do you test that a list scrolls to a row?

Create the ref with `useListRef` in a small test harness, render a button that calls `scrollToRow`, and check the rows that appear in the DOM afterwards. jsdom does not perform real layout, so assert on which rows are rendered, not on pixel positions. Keep these tests focused on your own logic rather than on the library's scroll math.

## 99: How do you query rows in a react-window test?

Rows have `role="listitem"` from `ariaAttributes`, so `screen.getAllByRole("listitem")` returns the rendered rows. Query by accessible name or text where possible, because the index-based `key` and `style` values are internal details. Counting the rendered rows is a good check that virtualization is active.

## 100: How do you test a scroll event on a list?

Fire a scroll event on the list element with `fireEvent.scroll` and set the `scrollTop` value first so the library reads a new offset. Then check that the rows for the new range are present. Use `waitFor` if the update happens after a state change, and keep the scroll value consistent with the list's `rowHeight` to get predictable results.

```jsx
import { fireEvent, waitFor } from "@testing-library/react";

// Render the List with data-testid="list" so the test can find the scroll container.
const list = screen.getByTestId("list");
list.scrollTop = 4000;
fireEvent.scroll(list, { target: { scrollTop: 4000 } });

await waitFor(() => expect(screen.getByText("Row 100")).toBeInTheDocument());
```

# Advanced Questions (101-150)

## 101: How does react-window decide which rows to render?

The list keeps track of its own size and scroll offset. With that information it works out the first and last visible indexes, expands the range by `overscanCount` on each side, and renders only those rows. Rows outside the range are unmounted, so the React tree size depends on the viewport, not on the number of rows.

## 102: What is the cost of a large overscanCount?

Every overscanned row is a mounted React element with its own DOM nodes and effects, so a large overscan increases memory, initial render time and the work done during each scroll frame. A small value is enough for cheap rows, but expensive rows (images, editors, charts) justify a smaller overscan and better memoization. Measure before raising the number.

## 103: How do fixed and variable heights get their offsets?

With a fixed number, the offset of row `i` is `i * rowHeight`, which is a single multiplication. With a function, the library needs the height of every row before it, so it computes and caches the running offsets, which costs more when `rowCount` is large. Dynamic height caches add measurement and invalidation on top of that.

## 104: Why are dynamic heights more expensive than fixed heights?

The list must render rows, measure them with a `ResizeObserver`, store the results and recalculate offsets when a measurement changes. Each measurement can move every row below it, which causes a layout pass. Predictable sizes avoid all of this, so the library recommends a number or a function whenever you can compute the size ahead of time.

## 105: Why do scroll updates not re-render the whole list?

The list only updates its state when the visible range changes, which is far less often than scroll events fire. Within that range, rows are re-rendered only when their props change, so a memoized row with stable `rowProps` is skipped. This is why stable props matter more than the number of scroll events.

## 106: How do scroll events reach the list?

The list listens for scroll events on its scroll element and reads the new offset. Because scroll events can fire many times per frame, the work is kept small: the library compares the new range with the old one and only then asks React to update. Anything heavier in your own scroll listeners will still run at that high frequency, so keep them cheap.

## 107: How does the style prop position rows?

The library gives each row an absolutely positioned `style` with the row's offset and height, which keeps the scrollable area at its full size while only a few rows are in the DOM. Your row must apply that object to its root element, because the layout depends on it. Adding your own `position` or `top` on the same element overrides the library's values and breaks the layout.

## 108: How do you profile a virtualized list?

Use the React DevTools Profiler to see which rows re-render during a scroll, and the browser's Performance panel to see scripting, style and layout time per frame. Count the mounted rows with the DOM inspector to confirm virtualization is active. If rows re-render on every scroll, look at `rowProps` identity and the row component's memoization first.

## 109: How do you tune overscanCount for expensive rows?

Start with the default, then reduce it if scrolling is slow and increase it if blank gaps appear during fast flings. For expensive rows, combine a small overscan with `useIsScrolling` so the heavy content renders after scrolling stops. Test on a low-end device or a throttled CPU, because a fast laptop hides the problem.

## 110: Why should row components do as little work as possible?

Each visible row runs its render function on every update, and a single slow row multiplies across the viewport. Move expensive calculations into `useMemo` at the list level and pass the results through `rowProps`. Keep row components presentational where you can, and avoid creating objects or functions in the render body.

## 111: How do you use React.memo with a custom comparison on rows?

Pass a second argument to `memo` that compares only the props that matter for the row, such as the item's id and version. This avoids re-rendering when an unrelated field in `rowProps` changes. Be careful that the comparison still covers every prop that affects the output, or the row will show stale data.

```jsx
const Row = memo(
  function Row({ index, style, items }) {
    return <div style={style}>{items[index].title}</div>;
  },
  (prev, next) =>
    prev.index === next.index &&
    prev.items[prev.index] === next.items[next.index],
);
```

## 112: Should scroll-driven state updates use startTransition?

Scroll updates should feel immediate, so they are usually a poor fit for `startTransition`, which can delay them. Transitions work better for secondary updates, such as a filter that re-renders a large list after the user types. Test both approaches, because the right choice depends on how expensive the row render is.

## 113: How does useIsScrolling reduce work, and what is the scrollend fallback?

`useIsScrolling` returns `true` while the element scrolls and `false` afterwards, so rows can render a placeholder during a fling. It ends scrolling when the browser fires `scrollend`, and in browsers without that event it waits for a set number of milliseconds with no scroll events. The default delay is 150 ms, and you can change it through the `delay` option.

## 114: How does react-window support right-to-left layouts?

Pass `dir="rtl"` to the list or grid so the library positions cells from the right edge. The directionality of an ancestor cannot be detected during server rendering, so you must set `dir` explicitly for server-rendered RTL grids. Test scrolling direction and the sticky elements, because the browser's scroll origin also changes.

## 115: How do you server render a List?

Provide `defaultHeight` so the server knows how many rows to render, because nothing can be measured on the server. Percentage heights also need a `defaultHeight` or a pixel height on `style`. Keep the server output and the first client render identical, so hydration does not report a mismatch, and expect the client to adjust the rows after mount.

## 116: What are the main differences between react-window 1 and 2?

Version 2 replaces the component-per-layout API (`FixedSizeList`, `VariableSizeList`, `FixedSizeGrid`, `VariableSizeGrid`) with two components, `List` and `Grid`, that take a `rowComponent` or `cellComponent` and a `rowHeight` or `columnWidth` value. It removes `itemData` in favor of `rowProps` and `cellProps`, replaces the class instance ref with a hook-based imperative ref, and moves row layout decisions into a single `rowHeight` prop. The v1 `react-virtualized-auto-sizer` helper is not part of v2.

## 117: How do you migrate FixedSizeList to List?

Replace `FixedSizeList` with `List`, change `itemCount` to `rowCount`, change `itemSize` to `rowHeight`, and move `children` to `rowComponent`. Pass the data that the row needs through `rowProps` instead of `itemData`. The rest of the logic, such as scroll handling and the row's `style` object, stays the same.

```jsx
// v1 (legacy)
<FixedSizeList height={400} itemCount={items.length} itemSize={40} itemData={items} width="100%">
  {Row}
</FixedSizeList>

// v2
<List rowComponent={Row} rowCount={items.length} rowHeight={40} rowProps={{ items }} style={{ height: 400 }} />
```

## 118: How do you migrate the children render function?

In v1 the row was passed as a child function or component and received `index`, `style` and `data`. In v2 the row is passed as `rowComponent` and receives `index`, `style` and `ariaAttributes`, plus the values from `rowProps` spread as ordinary props. Destructure your data from props instead of reading `data`.

## 119: What replaces itemData in v2?

`rowProps` replaces `itemData`. The value is an object whose keys are spread into each row's props, so you read `items` directly instead of `data.items`. The v1 pattern of memoizing `itemData` with `useMemo` still applies, because `rowProps` is compared to decide when to re-render rows.

## 120: What replaces the class instance ref in v2?

v1 used `ref` on the list component and called `scrollToItem` on the instance. v2 uses `listRef` with `useListRef` or `useListCallbackRef`, and the imperative methods live on that ref's value. The new method is `scrollToRow`, so you pass `{ index, align, behavior }` instead of positional arguments.

## 121: What replaces itemCount and itemSize?

`itemCount` became `rowCount` and `itemSize` became `rowHeight`. For `Grid`, the counterparts are `columnCount` and `columnWidth` alongside `rowCount` and `rowHeight`. The values accept the same types as before, and a function still receives the index and the extra props.

## 122: What replaces resetAfterIndex in VariableSizeList?

v1 needed `resetAfterIndex` to tell the list that cached offsets were stale. In v2 a function `rowHeight` is evaluated from your data, so changing the data changes the result on the next render. For heights that come from rendering, use `useDynamicRowHeight` and change its `key` when the data set changes, which clears the cache.

## 123: What replaces FixedSizeGrid and VariableSizeGrid?

Both are replaced by `Grid`. Fixed sizes use numbers for `columnWidth` and `rowHeight`, and variable sizes use functions. Rename `columnCount` and `rowCount` where needed, and rename the cell renderer prop to `cellComponent`.

## 124: What replaces react-virtualized-auto-sizer?

react-window 2 does not provide an auto-sizer component. Measure the container yourself with a `ResizeObserver`, or use the `onResize` callback on `List` and `Grid`, and pass the measured size to `style`. A small hook that wraps `ResizeObserver` replaces the auto-sizer in most codebases.

## 125: Did the accessibility attributes change in v2?

Yes, v2 supplies `ariaAttributes` to each row and cell with roles and position information, such as `role="listitem"` and `aria-posinset`. v1 did not give rows those attributes, so screen readers reported less context. When you migrate, spread `ariaAttributes` onto the root element of each row and cell to get the new behavior.

## 126: Did the scroll alignment values change in v2?

The five alignment values stay the same: `"auto"`, `"center"`, `"end"`, `"smart"` and `"start"`. What changed is the method shape. v1 called `scrollToItem({ align, index })` on the instance, and v2 calls `scrollToRow({ align, index, behavior })` on the imperative ref. v2 also adds `behavior` for smooth scrolling.

## 127: How do you migrate a VariableSizeList with estimated sizes?

Start by checking whether the sizes can be computed from data. If they can, use a `rowHeight` function. If they must be measured after render, use `useDynamicRowHeight` with a `defaultRowHeight` close to the typical size, and pass `initialRowHeights` for any heights you already know.

## 128: How does react-window compare with react-virtualized?

react-virtualized is an older, larger library with a wide set of components, including `Table`, `Collection`, `MultiGrid`, `WindowScroller`, `AutoSizer` and `CellMeasurer`. react-window keeps only the core virtualization pieces, with a much smaller API surface. Choose react-virtualized when you need its built-in table or multi-grid behavior and an established codebase already uses it, and choose react-window for lighter, hook-friendly lists and grids.

## 129: How does react-window compare with @tanstack/react-virtual?

react-window ships ready-made `List` and `Grid` components that handle layout, positioning and the imperative API. TanStack Virtual is headless: it calculates the visible items and leaves all markup to you. TanStack Virtual suits custom layouts and frameworks beyond React, while react-window suits the common case of a list or grid that needs to be working quickly.

## 130: When would you pick TanStack Virtual over react-window?

Pick TanStack Virtual when you need full control over the DOM, such as a table with sticky columns, complex nested rows or markup that must follow a design system exactly. It also fits teams that already use TanStack Table or TanStack Query and want one ecosystem. react-window is simpler when a plain list or grid is enough.

## 131: When would you pick react-window over TanStack Virtual?

Pick react-window when you want a working list or grid with little code, and the built-in `rowComponent` and `cellComponent` model fits your data. Its props are explicit about sizes, so it is easy to read in a review. It also covers the common `scrollElement` and `window` scrolling cases without extra wiring.

## 132: Can react-window handle a table layout?

Yes, in two ways. You can use `Grid` for a fixed or resizable table with a sticky header rendered outside the grid. Or you can use `useVirtualizer` and render a `table` or your own rows around its items. The second way keeps semantic table markup, but you must handle the positioning and sticky header yourself.

## 133: Which react-window component should you start with?

Start with `List` when the data is one-dimensional, because it is the simplest component and covers most lists. Use `Grid` when both rows and columns need virtualization, such as spreadsheets. Reach for `useVirtualizer` only when neither component fits the markup you need.

## 134: How do you choose between fixed, function and dynamic row heights?

Use a fixed number when all rows share a height, a function when each height can be derived from data, and `useDynamicRowHeight` only when heights depend on rendered content such as wrapped text or images. Each step adds cost and complexity. Choose the simplest option that gives correct heights.

## 135: What does a List do with rowHeight given as a percentage?

A percentage string is relative to the list's own height, so the row fills a fraction of the visible area. This suits a small set of tall items, like a full-screen carousel. It cannot be resolved on the server without `defaultHeight`, and it makes little sense for large lists because the offsets depend on the viewport.

## 136: How do you handle images inside rows that load late?

Give each image an explicit width and height, or a fixed aspect ratio box, so the row's size is known before the image arrives. This keeps the row height stable and avoids a visible jump. If the height must come from the image, use `useDynamicRowHeight` and let the row re-measure after the load event.

## 137: How do you handle row height changes caused by async content?

Reserve space with a placeholder of the expected size, then swap in the real content. With dynamic heights, the list measures the row again through its `ResizeObserver`, so the layout updates when the content changes size. Large jumps near the viewport are visible, so reserve space wherever you can.

## 138: How do you build a virtualized table with a sticky header?

Render the header row outside the scrolling body with `position: sticky` or a separate fixed element, and give the body a `Grid` or `useVirtualizer` with the same column widths. Keep the two in sync by sharing one width array. Scroll the header horizontally with the body if the table scrolls sideways.

## 139: What are the SEO and browser find trade-offs of virtualization?

Virtualization removes off-screen rows from the DOM, so search engines and the browser's find command only see the rows that are mounted. Content that must be indexed or searched, such as a long article, should not be virtualized. For internal tools, provide your own search that scrolls to matches with `scrollToRow`.

## 140: How do you implement drag and drop reordering in a virtualized list?

Keep the order in state, and pick a drag library that can work with rows that are unmounted while off screen, since a row being dragged must stay mounted. Reorder the data array and let `rowKey` keep each row's identity stable so the moved row keeps its state. If you need auto-scroll near the edges, drive it with `scrollToRow` or the scroll element directly.

## 141: How do you handle a window resize with fixed row heights?

Fixed heights stay valid on resize because only the width changes, but the number of columns in a `Grid` or the content width of rows may change. Use `onResize` or a `ResizeObserver` to recalculate the column count and reflow the data. Keep the row height fixed so the scroll offsets do not change.

## 142: How do you combine react-window with TanStack Query infinite queries?

Flatten the pages into one array, set `rowCount` to the loaded length plus one when `hasNextPage` is true, and call `fetchNextPage` from `loadMoreRows`. The `isRowLoaded` check tells the loader which indexes already have data. Return the promise from `fetchNextPage` so the loader can wait for it, and keep the loader's batch size in mind so each request fetches a useful page.

```jsx
const { data, fetchNextPage, hasNextPage } = useInfiniteQuery(options);
const items = data?.pages.flatMap((page) => page.items) ?? [];
const rowCount = hasNextPage ? items.length + 1 : items.length;

const onRowsRendered = useInfiniteLoader({
  isRowLoaded: (index) => index < items.length,
  loadMoreRows: async () => {
    await fetchNextPage();
  },
  rowCount,
});
```

## 143: A list stutters while scrolling. What do you check first?

Start with the React Profiler to see whether rows re-render on every scroll, then look at `rowProps` identity and any unmemoized children in the row. Next, check the Performance panel for long scripting tasks, which point to expensive row render code, or long layout tasks, which point to a dynamic height layout or CSS that forces reflow. Reduce overscan only after the row work is cheap.

## 144: scrollToRow lands on the wrong row in a dynamic height list. Why?

Unmeasured rows use the default height, so the estimated offset of a distant row can be wrong until the rows between it and the viewport are measured. The library corrects this for smooth scrolling, but an instant jump uses the estimate. Provide better `initialRowHeights` from known content, or scroll with `behavior: "smooth"` and let the list correct the destination.

## 145: How do you keep the scroll position in a chat log when older messages load at the top?

Record the item at the top of the viewport and its offset before the fetch. After the older messages are prepended, call `scrollToRow` with the new index of that item and `align: "start"`, then adjust by the stored offset so the user sees the same content. Trigger the load from `onRowsRendered` when the first visible index is near zero.

## 146: Why is a list blank after server rendering and hydration?

The server cannot measure the element, so a list with percentage heights or no `defaultHeight` renders zero rows. The client then renders the real rows after measuring, which can look like a blank flash or a hydration warning if the markup differs. Pass `defaultHeight` and fixed row heights so the server and client render the same first screen.

## 147: How do you handle a dataset with a million rows?

react-window keeps the DOM small, but the data still lives in memory. Fetch in pages or use a server-side window for huge sets, and keep only the loaded records in state. Use stable `rowKey` values and a cheap `rowHeight` function, and move sorting and filtering to the server when the set is too large to process in the browser.

## 148: How do you test accessibility in a virtualized list?

Check that `aria-setsize` matches the full count and that `aria-posinset` values are correct for the rendered rows, even though only some rows exist in the DOM. Test with a screen reader or an accessibility tool to confirm the announced position. Give the list a clear label and make sure keyboard focus is not lost when rows unmount.

## 149: What security risks come with rendering rows from user content?

Virtualization does not change the usual XSS rules, so escape or sanitize user content in each row and avoid `dangerouslySetInnerHTML` unless the content is sanitized. Rows that render links or images from user input need the same checks as any other UI. Review row components the same way you review any component that handles untrusted data.

## 150: How would you design a virtualized data grid for an admin app?

Use `Grid` with a fixed row height and a `columnWidth` array from configuration, and keep the cell component small. Fetch data in pages through a loader and keep sorting and filtering on the server, with a stable `rowKey` for each record. Add a sticky header, keyboard navigation through `scrollToCell`, and accessible labels, then measure scroll performance with realistic data before shipping.
