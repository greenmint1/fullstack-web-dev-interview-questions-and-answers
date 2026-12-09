# Virtualized Lists and Infinite Scroll Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions on virtualized lists and infinite scroll: 50 easy, 50 moderate and 50 advanced. Code examples target React 19, react-window 2.x and TanStack Virtual v3, with plain browser APIs such as IntersectionObserver and content-visibility where they fit. Most of the ideas, such as overscan, sentinels and cursor pagination, apply to any library or framework.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is list virtualization?](#1-what-is-list-virtualization)
- [2: Why does rendering a very long list slow down the browser?](#2-why-does-rendering-a-very-long-list-slow-down-the-browser)
- [3: What is windowing?](#3-what-is-windowing)
- [4: What is overscan?](#4-what-is-overscan)
- [5: How is virtualization different from pagination?](#5-how-is-virtualization-different-from-pagination)
- [6: What is infinite scroll?](#6-what-is-infinite-scroll)
- [7: How does infinite scroll differ from a load more button?](#7-how-does-infinite-scroll-differ-from-a-load-more-button)
- [8: What does IntersectionObserver do?](#8-what-does-intersectionobserver-do)
- [9: What is a sentinel element?](#9-what-is-a-sentinel-element)
- [10: What is the difference between offset and cursor pagination?](#10-what-is-the-difference-between-offset-and-cursor-pagination)
- [11: What is a fixed size list?](#11-what-is-a-fixed-size-list)
- [12: What is a variable size list?](#12-what-is-a-variable-size-list)
- [13: Why do virtualized lists need a spacer element?](#13-why-do-virtualized-lists-need-a-spacer-element)
- [14: What is the scroll container in a virtualized list?](#14-what-is-the-scroll-container-in-a-virtualized-list)
- [15: Why must the scroll container have a set height?](#15-why-must-the-scroll-container-have-a-set-height)
- [16: What does estimateSize do in TanStack Virtual?](#16-what-does-estimatesize-do-in-tanstack-virtual)
- [17: What does count do in TanStack Virtual?](#17-what-does-count-do-in-tanstack-virtual)
- [18: What does getVirtualItems return?](#18-what-does-getvirtualitems-return)
- [19: What is getTotalSize used for?](#19-what-is-gettotalsize-used-for)
- [20: What is rowCount in react-window v2?](#20-what-is-rowcount-in-react-window-v2)
- [21: What is rowHeight in react-window v2?](#21-what-is-rowheight-in-react-window-v2)
- [22: What is rowComponent in react-window v2?](#22-what-is-rowcomponent-in-react-window-v2)
- [23: What is rowProps in react-window v2?](#23-what-is-rowprops-in-react-window-v2)
- [24: How does react-window differ from react-virtualized?](#24-how-does-react-window-differ-from-react-virtualized)
- [25: What is AutoSizer?](#25-what-is-autosizer)
- [26: How do you read or set scrollTop?](#26-how-do-you-read-or-set-scrolltop)
- [27: Why should list keys be stable IDs instead of array indexes?](#27-why-should-list-keys-be-stable-ids-instead-of-array-indexes)
- [28: Why are virtual rows usually absolutely positioned with a transform?](#28-why-are-virtual-rows-usually-absolutely-positioned-with-a-transform)
- [29: What is the content-visibility CSS property?](#29-what-is-the-content-visibility-css-property)
- [30: What are skeleton rows and when do you show them?](#30-what-are-skeleton-rows-and-when-do-you-show-them)
- [31: Why show a loading indicator at the bottom of an infinite list?](#31-why-show-a-loading-indicator-at-the-bottom-of-an-infinite-list)
- [32: How does the app know there is no more data to load?](#32-how-does-the-app-know-there-is-no-more-data-to-load)
- [33: What is a scroll event and why does it fire so often?](#33-what-is-a-scroll-event-and-why-does-it-fire-so-often)
- [34: What is a passive event listener?](#34-what-is-a-passive-event-listener)
- [35: What are debouncing and throttling?](#35-what-are-debouncing-and-throttling)
- [36: What is aria-rowcount used for?](#36-what-is-aria-rowcount-used-for)
- [37: Should a virtualized list use list roles or table roles?](#37-should-a-virtualized-list-use-list-roles-or-table-roles)
- [38: What is scroll restoration?](#38-what-is-scroll-restoration)
- [39: What does the history scroll restoration setting control?](#39-what-does-the-history-scroll-restoration-setting-control)
- [40: What is a page size or limit in an API?](#40-what-is-a-page-size-or-limit-in-an-api)
- [41: What is a next cursor?](#41-what-is-a-next-cursor)
- [42: What does lazy loading do for images in a list?](#42-what-does-lazy-loading-do-for-images-in-a-list)
- [43: What does scrollToIndex do?](#43-what-does-scrolltoindex-do)
- [44: What are the main downsides of virtualization?](#44-what-are-the-main-downsides-of-virtualization)
- [45: How is virtualization different from infinite scroll?](#45-how-is-virtualization-different-from-infinite-scroll)
- [46: What are the main user trade-offs of infinite scroll?](#46-what-are-the-main-user-trade-offs-of-infinite-scroll)
- [47: Why does a flex parent matter for a list's height?](#47-why-does-a-flex-parent-matter-for-a-lists-height)
- [48: What should a list show when it has no results?](#48-what-should-a-list-show-when-it-has-no-results)
- [49: What does scrollHeight tell you compared with clientHeight?](#49-what-does-scrollheight-tell-you-compared-with-clientheight)
- [50: Why does the sort order of a feed matter for pagination?](#50-why-does-the-sort-order-of-a-feed-matter-for-pagination)

### Moderate Questions (51-100)

- [51: How do you handle dynamic row heights in TanStack Virtual?](#51-how-do-you-handle-dynamic-row-heights-in-tanstack-virtual)
- [52: What is measureElement in TanStack Virtual?](#52-what-is-measureelement-in-tanstack-virtual)
- [53: Why does the data-index attribute matter for measured rows?](#53-why-does-the-data-index-attribute-matter-for-measured-rows)
- [54: How do wrong estimates make the scroll bar jump?](#54-how-do-wrong-estimates-make-the-scroll-bar-jump)
- [55: How do you handle dynamic row heights in react-window v2?](#55-how-do-you-handle-dynamic-row-heights-in-react-window-v2)
- [56: How do you build infinite scroll with IntersectionObserver in React?](#56-how-do-you-build-infinite-scroll-with-intersectionobserver-in-react)
- [57: How do you stop duplicate page requests while one is in flight?](#57-how-do-you-stop-duplicate-page-requests-while-one-is-in-flight)
- [58: What happens if the sentinel is visible as soon as the list mounts?](#58-what-happens-if-the-sentinel-is-visible-as-soon-as-the-list-mounts)
- [59: How do you write a cursor pagination endpoint in Node.js?](#59-how-do-you-write-a-cursor-pagination-endpoint-in-nodejs)
- [60: What goes wrong with offset pagination when rows change during scroll?](#60-what-goes-wrong-with-offset-pagination-when-rows-change-during-scroll)
- [61: How do you build a chat list that loads older messages upward?](#61-how-do-you-build-a-chat-list-that-loads-older-messages-upward)
- [62: How do you keep the scroll position when items are prepended?](#62-how-do-you-keep-the-scroll-position-when-items-are-prepended)
- [63: How do you restore scroll position after navigating back?](#63-how-do-you-restore-scroll-position-after-navigating-back)
- [64: How do you virtualize a grid with rows and columns?](#64-how-do-you-virtualize-a-grid-with-rows-and-columns)
- [65: How do you use the horizontal option in TanStack Virtual?](#65-how-do-you-use-the-horizontal-option-in-tanstack-virtual)
- [66: How do you handle sticky group headers in a virtual list?](#66-how-do-you-handle-sticky-group-headers-in-a-virtual-list)
- [67: How do you handle keyboard navigation when items are off screen?](#67-how-do-you-handle-keyboard-navigation-when-items-are-off-screen)
- [68: What happens to focus when the focused row is unmounted?](#68-what-happens-to-focus-when-the-focused-row-is-unmounted)
- [69: How does the align option of scrollToIndex work?](#69-how-does-the-align-option-of-scrolltoindex-work)
- [70: How do you jump to a search result in a virtual list?](#70-how-do-you-jump-to-a-search-result-in-a-virtual-list)
- [71: How do you use listRef and scrollToRow in react-window v2?](#71-how-do-you-use-listref-and-scrolltorow-in-react-window-v2)
- [72: How do you use onRowsRendered to prefetch?](#72-how-do-you-use-onrowsrendered-to-prefetch)
- [73: How do you combine useInfiniteQuery with a virtual list?](#73-how-do-you-combine-useinfinitequery-with-a-virtual-list)
- [74: What does getNextPageParam do?](#74-what-does-getnextpageparam-do)
- [75: How do you keep data fresh when items change or get deleted?](#75-how-do-you-keep-data-fresh-when-items-change-or-get-deleted)
- [76: How do you handle errors and retries in infinite scroll?](#76-how-do-you-handle-errors-and-retries-in-infinite-scroll)
- [77: How do you test a virtualized list in jsdom?](#77-how-do-you-test-a-virtualized-list-in-jsdom)
- [78: How do you test infinite scroll end to end with Playwright?](#78-how-do-you-test-infinite-scroll-end-to-end-with-playwright)
- [79: How do you use content-visibility with contain-intrinsic-size?](#79-how-do-you-use-content-visibility-with-contain-intrinsic-size)
- [80: When should you pick content-visibility instead of virtualization?](#80-when-should-you-pick-content-visibility-instead-of-virtualization)
- [81: How does browser find-in-page work with virtualized content?](#81-how-does-browser-find-in-page-work-with-virtualized-content)
- [82: How do aria-setsize and aria-posinset help screen reader users?](#82-how-do-aria-setsize-and-aria-posinset-help-screen-reader-users)
- [83: How do you announce newly loaded items to screen reader users?](#83-how-do-you-announce-newly-loaded-items-to-screen-reader-users)
- [84: How do late-loading images affect row heights?](#84-how-do-late-loading-images-affect-row-heights)
- [85: What SEO problems does infinite scroll create?](#85-what-seo-problems-does-infinite-scroll-create)
- [86: How do you make paginated content crawlable?](#86-how-do-you-make-paginated-content-crawlable)
- [87: How do you add a back to top button to a long list?](#87-how-do-you-add-a-back-to-top-button-to-a-long-list)
- [88: How does useWindowVirtualizer differ from useVirtualizer?](#88-how-does-usewindowvirtualizer-differ-from-usevirtualizer)
- [89: What is scrollMargin used for?](#89-what-is-scrollmargin-used-for)
- [90: How do you virtualize a list inside a modal or dialog?](#90-how-do-you-virtualize-a-list-inside-a-modal-or-dialog)
- [91: How do you virtualize a table with TanStack Table?](#91-how-do-you-virtualize-a-table-with-tanstack-table)
- [92: What does useFlushSync do in TanStack Virtual?](#92-what-does-useflushsync-do-in-tanstack-virtual)
- [93: How do rangeExtractor and isScrolling help during fast scroll?](#93-how-do-rangeextractor-and-isscrolling-help-during-fast-scroll)
- [94: How do you keep client-side data manageable for very large lists?](#94-how-do-you-keep-client-side-data-manageable-for-very-large-lists)
- [95: How do you memoize row components?](#95-how-do-you-memoize-row-components)
- [96: How do you handle row selection without re-rendering every row?](#96-how-do-you-handle-row-selection-without-re-rendering-every-row)
- [97: How do you handle drag and drop reordering in a virtual list?](#97-how-do-you-handle-drag-and-drop-reordering-in-a-virtual-list)
- [98: How do you handle grouped lists with section headers?](#98-how-do-you-handle-grouped-lists-with-section-headers)
- [99: How do you keep the visible item in place when the list resizes?](#99-how-do-you-keep-the-visible-item-in-place-when-the-list-resizes)
- [100: How do you keep a chat list pinned to the bottom when new messages arrive?](#100-how-do-you-keep-a-chat-list-pinned-to-the-bottom-when-new-messages-arrive)

### Advanced Questions (101-150)

- [101: How does a virtualizer find the visible range quickly?](#101-how-does-a-virtualizer-find-the-visible-range-quickly)
- [102: How do measurement caches work, and why does estimate accuracy matter?](#102-how-do-measurement-caches-work-and-why-does-estimate-accuracy-matter)
- [103: What is scroll anchoring, and how does it affect virtual lists?](#103-what-is-scroll-anchoring-and-how-does-it-affect-virtual-lists)
- [104: What is overflow-anchor?](#104-what-is-overflow-anchor)
- [105: How do you avoid layout thrashing when measuring rows?](#105-how-do-you-avoid-layout-thrashing-when-measuring-rows)
- [106: How does ResizeObserver differ from reading offsetHeight?](#106-how-does-resizeobserver-differ-from-reading-offsetheight)
- [107: How do you keep scroll state across client-side route changes?](#107-how-do-you-keep-scroll-state-across-client-side-route-changes)
- [108: How does the browser's native scroll restoration interact with an SPA router?](#108-how-does-the-browsers-native-scroll-restoration-interact-with-an-spa-router)
- [109: How do you handle out-of-order page responses?](#109-how-do-you-handle-out-of-order-page-responses)
- [110: How do you cancel in-flight requests when a query changes?](#110-how-do-you-cancel-in-flight-requests-when-a-query-changes)
- [111: How do you design keyset pagination on the server?](#111-how-do-you-design-keyset-pagination-on-the-server)
- [112: Why does a non-unique sort column need a tie-breaker?](#112-why-does-a-non-unique-sort-column-need-a-tie-breaker)
- [113: How do you index the database for keyset pagination?](#113-how-do-you-index-the-database-for-keyset-pagination)
- [114: How do you avoid duplicates and gaps when rows are deleted between pages?](#114-how-do-you-avoid-duplicates-and-gaps-when-rows-are-deleted-between-pages)
- [115: How do you add live items to a feed while the user is scrolled down?](#115-how-do-you-add-live-items-to-a-feed-while-the-user-is-scrolled-down)
- [116: How do you show a new items banner without moving the scroll?](#116-how-do-you-show-a-new-items-banner-without-moving-the-scroll)
- [117: How do you limit memory growth in a long infinite list?](#117-how-do-you-limit-memory-growth-in-a-long-infinite-list)
- [118: How do you design a page cache eviction policy?](#118-how-do-you-design-a-page-cache-eviction-policy)
- [119: How does startTransition help filter large lists?](#119-how-does-starttransition-help-filter-large-lists)
- [120: How does useDeferredValue work with a search box and a big list?](#120-how-does-usedeferredvalue-work-with-a-search-box-and-a-big-list)
- [121: How do you keep scroll smooth at 60 frames per second on a heavy list?](#121-how-do-you-keep-scroll-smooth-at-60-frames-per-second-on-a-heavy-list)
- [122: How can a Web Worker help with large lists?](#122-how-can-a-web-worker-help-with-large-lists)
- [123: How would you virtualize a spreadsheet with a million rows?](#123-how-would-you-virtualize-a-spreadsheet-with-a-million-rows)
- [124: How do IntersectionObserver rootMargin and threshold affect prefetching?](#124-how-do-intersectionobserver-rootmargin-and-threshold-affect-prefetching)
- [125: How do you measure virtual list performance?](#125-how-do-you-measure-virtual-list-performance)
- [126: How do you find long tasks and frame drops during scroll?](#126-how-do-you-find-long-tasks-and-frame-drops-during-scroll)
- [127: What are the accessibility risks of infinite scroll, and what is the fallback?](#127-what-are-the-accessibility-risks-of-infinite-scroll-and-what-is-the-fallback)
- [128: How do you support the back button and deep links in infinite scroll?](#128-how-do-you-support-the-back-button-and-deep-links-in-infinite-scroll)
- [129: How do you server render the first page of an infinite list?](#129-how-do-you-server-render-the-first-page-of-an-infinite-list)
- [130: How do you avoid hydration mismatches with a client-measured virtualizer?](#130-how-do-you-avoid-hydration-mismatches-with-a-client-measured-virtualizer)
- [131: How do you render the first screen of a virtual list on the server?](#131-how-do-you-render-the-first-screen-of-a-virtual-list-on-the-server)
- [132: How do you print or export all rows of a virtual list?](#132-how-do-you-print-or-export-all-rows-of-a-virtual-list)
- [133: What is overscroll-behavior, and when do you use it?](#133-what-is-overscroll-behavior-and-when-do-you-use-it)
- [134: How does virtualization work inside an iframe or a shadow DOM?](#134-how-does-virtualization-work-inside-an-iframe-or-a-shadow-dom)
- [135: How do you virtualize in Vue or Svelte?](#135-how-do-you-virtualize-in-vue-or-svelte)
- [136: Why can sub-pixel offsets cause visual jitter, and how do you handle it?](#136-why-can-sub-pixel-offsets-cause-visual-jitter-and-how-do-you-handle-it)
- [137: How do you handle an item taller than the viewport?](#137-how-do-you-handle-an-item-taller-than-the-viewport)
- [138: How do you handle variable row widths in a horizontal list?](#138-how-do-you-handle-variable-row-widths-in-a-horizontal-list)
- [139: How do you virtualize a tree with expand and collapse?](#139-how-do-you-virtualize-a-tree-with-expand-and-collapse)
- [140: How do you handle expanded and collapsed sizes in the measurement cache?](#140-how-do-you-handle-expanded-and-collapsed-sizes-in-the-measurement-cache)
- [141: How do you unit test cursor pagination logic without a browser?](#141-how-do-you-unit-test-cursor-pagination-logic-without-a-browser)
- [142: How do you choose between react-window, TanStack Virtual and a full data grid?](#142-how-do-you-choose-between-react-window-tanstack-virtual-and-a-full-data-grid)
- [143: Scenario: a product listing needs filters, infinite scroll and back navigation. How do you design it?](#143-scenario-a-product-listing-needs-filters-infinite-scroll-and-back-navigation-how-do-you-design-it)
- [144: Scenario: a feed janks at 10,000 items. How do you diagnose it?](#144-scenario-a-feed-janks-at-10000-items-how-do-you-diagnose-it)
- [145: Scenario: a server returns 50,000 items with rows of unknown height. How do you plan it?](#145-scenario-a-server-returns-50000-items-with-rows-of-unknown-height-how-do-you-plan-it)
- [146: How do you handle a row whose height changes after a user action?](#146-how-do-you-handle-a-row-whose-height-changes-after-a-user-action)
- [147: How do you keep a selected row mounted when it scrolls out of view?](#147-how-do-you-keep-a-selected-row-mounted-when-it-scrolls-out-of-view)
- [148: How do you prevent layout shift when skeleton rows are replaced by real rows?](#148-how-do-you-prevent-layout-shift-when-skeleton-rows-are-replaced-by-real-rows)
- [149: How do you design the API contract so the client can virtualize without knowing the total count?](#149-how-do-you-design-the-api-contract-so-the-client-can-virtualize-without-knowing-the-total-count)
- [150: How do you roll out a virtualization change safely?](#150-how-do-you-roll-out-a-virtualization-change-safely)

---

# Easy Questions (1-50)

## 1: What is list virtualization?

List virtualization means rendering only the rows the user can see, plus a few extra, instead of creating a DOM node for every item. The scroll bar still reflects the full list, and rows are swapped in and out as the user scrolls. This keeps the DOM small even when the data has tens of thousands of items.

## 2: Why does rendering a very long list slow down the browser?

Every rendered row is a set of DOM nodes that the browser has to lay out, paint and keep in memory. With 50,000 rows the page can hold hundreds of thousands of nodes, which makes style recalculation and layout slow. React also has to diff all of those components on every state change. Virtualization limits the work to the rows on screen, so the cost stays roughly the same as the data grows.

## 3: What is windowing?

Windowing is the core idea behind virtualization. Only a small window of items is rendered, and the window moves as the user scrolls. The window is calculated from the scroll offset, the viewport height and the size of each item. Libraries such as react-window and TanStack Virtual implement windowing for lists, grids and tables.

## 4: What is overscan?

Overscan renders a few extra rows above and below the visible area. If the user scrolls fast, those rows are already in the DOM, so blank gaps don't flash while the library catches up. The cost is a few extra DOM nodes. In TanStack Virtual you set it with the `overscan` option, and a small number such as 5 is common.

## 5: How is virtualization different from pagination?

Pagination splits data into pages that the user moves between with buttons or page numbers. Each new page replaces the last one. Virtualization keeps one long, continuous list and only controls which DOM nodes exist. The two can work together: a virtualized list can read its data from a paginated API and request the next page as the user nears the end.

## 6: What is infinite scroll?

Infinite scroll loads more items automatically when the user gets near the end of the content. There is no page footer or page number. The app asks the server for the next batch and appends it to the list. It works well for feeds and browsing, but it makes it hard to reach the footer and to return to an exact spot later.

## 7: How does infinite scroll differ from a load more button?

Both add the next batch of items to the list. With infinite scroll the load starts on its own when a sentinel element comes into view. With a load more button the user decides when to load. The button gives users control, keeps the footer reachable and is easier to test. Many sites use a button as a fallback when automatic loading fails.

## 8: What does IntersectionObserver do?

IntersectionObserver reports when an element enters or leaves a root area. The root is the viewport by default, or a scrollable ancestor you pass in. It runs outside the scroll path, so it is cheaper than listening to scroll events and measuring positions by hand. You create it with a callback and call `observe` on each element you want to watch.

```js
const observer = new IntersectionObserver((entries) => {
  for (const entry of entries) {
    if (entry.isIntersecting) {
      console.log("visible", entry.target);
    }
  }
});

observer.observe(document.querySelector("#sentinel"));
```

## 9: What is a sentinel element?

A sentinel is an empty element placed after the last item in an infinite list. When an IntersectionObserver reports that the sentinel is visible, the app knows the user is close to the end and fetches the next batch. The sentinel needs a small height, such as 1px, so the observer can detect it reliably.

## 10: What is the difference between offset and cursor pagination?

Offset pagination asks for a page by position, for example limit 20 with offset 40. It is simple, but it breaks when rows are inserted or deleted while the user is reading. Items shift, so some show up twice and others are skipped. Cursor pagination sends an opaque token that marks the last item the client saw, and the server returns the items after it. It stays stable as data changes and performs well when the cursor follows an index.

## 11: What is a fixed size list?

A fixed size list gives every row the same height. The library can find the visible range with simple arithmetic: the first visible index is the scroll offset divided by the row height. It is the fastest and simplest option because it needs no measuring. A numeric `rowHeight` in react-window is the usual example.

## 12: What is a variable size list?

A variable size list has rows of different heights, such as chat messages or cards with wrapped text. The library can't know where row 500 starts until it knows the heights of the rows above it. It starts with estimated heights, measures the rows it renders and updates its offsets. It is harder to get right, and the scroll bar can jump when the estimates are wrong.

## 13: Why do virtualized lists need a spacer element?

The scroll container must be as tall as the full list, so the scroll bar has the right size and position. Only a few rows are in the DOM, so the library sets the height of a wrapper element to the total size of the list. Without that wrapper, the scroll bar would reflect only the rendered rows, and the user could not scroll through the whole data set.

## 14: What is the scroll container in a virtualized list?

The scroll container is the element with a fixed height and `overflow: auto` or `overflow: scroll`. Its scroll offset tells the virtualizer which rows are in view. The virtualizer needs one element that owns scrolling. The browser window can act as the scroll container too, which is why libraries offer a separate window variant.

## 15: Why must the scroll container have a set height?

Without a height, the container grows to fit its content, so it never scrolls. Every row would then render, and the virtualizer would have no viewport to measure. Give the container a height in pixels or viewport units, or make it fill a flex parent. A common pattern is a fixed height of 400px with `overflow: auto`.

## 16: What does estimateSize do in TanStack Virtual?

`estimateSize` returns the expected size of an item by index, in pixels. The virtualizer uses it until it has measured a row. For fixed rows, return the same number every time. For dynamic rows, return a reasonable average, because the estimate sets the initial scroll bar size and the offsets until real measurements replace it.

```js
const virtualizer = useVirtualizer({
  count: rows.length,
  getScrollElement: () => parentRef.current,
  estimateSize: () => 48,
  overscan: 5,
});
```

## 17: What does count do in TanStack Virtual?

`count` is the total number of items the virtualizer should consider. It is used to compute the total size and the last valid index. When data loads in pages, pass the number of items you have so far. If more pages exist, you can add one extra slot for a loader row.

## 18: What does getVirtualItems return?

`getVirtualItems` returns the items that should be rendered right now, including overscan. Each item has an `index`, a `key` and a `start` offset in pixels. You map over the array to render the rows. Use `item.key` as the React key and `item.start` to position the row.

## 19: What is getTotalSize used for?

`getTotalSize` returns the combined height of all items, using estimates for rows that are not measured yet. Set the height of the inner wrapper to this value so the scroll bar matches the full list. If you skip it, the scroll bar will be the wrong length.

## 20: What is rowCount in react-window v2?

`rowCount` is the number of items in the list. It is a prop on the `List` component, and it plays the same role as `itemCount` in react-window v1. Keep it in sync with your data so the scroll bar has the right length.

```jsx
import { List } from "react-window";

function NameRow({ index, style, ariaAttributes, names }) {
  return (
    <div style={style} {...ariaAttributes}>
      {names[index]}
    </div>
  );
}

function Names({ names }) {
  return (
    <List
      style={{ height: 400, width: "100%" }}
      rowCount={names.length}
      rowHeight={36}
      rowComponent={NameRow}
      rowProps={{ names }}
    />
  );
}
```

## 21: What is rowHeight in react-window v2?

`rowHeight` sets the height of each row. A number gives every row the same height in pixels. In v2 it can also be a function that receives the index and `rowProps`, or a cache returned by `useDynamicRowHeight` for rows of different heights. Pick the simplest option that fits your data.

## 22: What is rowComponent in react-window v2?

`rowComponent` is the React component that renders one row. The library passes it `index` and `style`, and you must apply `style` to the row's outer element so the row is positioned correctly. It also receives `ariaAttributes`, which you should spread onto the row element, and any values from `rowProps`.

## 23: What is rowProps in react-window v2?

`rowProps` is an object of extra values passed to every row, such as the data array, selected IDs or callbacks. It replaces the `itemData` pattern from v1. Don't put `index`, `style` or `ariaAttributes` inside it, because the library supplies those. You don't need `useMemo` around `rowProps`, because the library compares it and re-renders rows when it changes.

## 24: How does react-window differ from react-virtualized?

react-virtualized is an older library with many components, including Grid, Table and Collection, and a large API. react-window is smaller and focuses on lists and grids. It leaves things like measuring and layout to you. Both use the same windowing idea. New projects often pick react-window or TanStack Virtual.

## 25: What is AutoSizer?

AutoSizer is a helper component from react-virtualized, also available as the `react-virtualized-auto-sizer` package. It measures its parent and passes the width and height to its child, so a list can fill a flexible container. Use it when the parent size is not known up front. If the container has a fixed or CSS-controlled size, you can set the list's size directly and skip the helper.

## 26: How do you read or set scrollTop?

`scrollTop` is the distance in pixels that an element has been scrolled from the top. You read it from the scroll container and set it to move the scroll position.

```js
const el = document.querySelector("#feed");

console.log(el.scrollTop);
el.scrollTop = 0; // jump to the top
```

## 27: Why should list keys be stable IDs instead of array indexes?

React uses keys to match elements between renders. If you key rows by array index, inserting or removing a row causes React to reuse the wrong DOM nodes and component state. Use a stable ID from your data, such as a database ID. For virtualized rows, TanStack Virtual's `item.key` is already a stable key based on the item's position, so use it for that case.

## 28: Why are virtual rows usually absolutely positioned with a transform?

Each row needs to sit at its own vertical offset inside a tall wrapper. Setting `position: absolute` takes the row out of normal flow, and `transform: translateY(...)` moves it to its start offset. Transforms are cheap for the browser because they don't trigger layout for the rest of the list.

## 29: What is the content-visibility CSS property?

`content-visibility` lets the browser skip rendering work for an element while it is off screen. With `content-visibility: auto`, the browser skips layout and paint for elements that aren't visible, and it still keeps their size if you provide `contain-intrinsic-size`. It can speed up long pages of content without a JavaScript library, but it doesn't reduce the number of DOM nodes the way virtualization does.

## 30: What are skeleton rows and when do you show them?

Skeleton rows are placeholder rows with gray blocks in the shape of real content. Show them while the first page loads or while the next page loads. They make the list feel faster and keep the layout stable, because the space is reserved before the data arrives.

## 31: Why show a loading indicator at the bottom of an infinite list?

When the next batch is loading, users need a sign that more content is coming. Without it, the list looks finished, and users may stop scrolling. A small spinner or a row of skeletons at the bottom works well. Remove the indicator when the request ends, even if it fails, so it doesn't spin forever.

## 32: How does the app know there is no more data to load?

The API usually says so. It might return `nextCursor: null`, a `hasMore: false` flag, or a total count that the client has reached. The client uses that signal to stop observing the sentinel or to disable the load more button. Without that signal, the app keeps requesting pages that come back empty.

## 33: What is a scroll event and why does it fire so often?

The `scroll` event fires every time the scroll position changes, which can be many times per frame during a fast scroll. Handlers that do heavy work on every event can block the main thread and cause jank. Keep scroll handlers small, or use IntersectionObserver or the virtualizer's own state instead of reading layout in a scroll listener.

## 34: What is a passive event listener?

A passive listener tells the browser that the handler will not call `preventDefault`. This lets the browser scroll without waiting for your code to run. Touch and wheel listeners on `window`, `document` and `body` are treated as passive by default in modern browsers. Scroll listeners are not, so set the option yourself when the handler never calls `preventDefault`.

```js
el.addEventListener("scroll", onScroll, { passive: true });
```

## 35: What are debouncing and throttling?

Debouncing runs a function only after calls stop for a set delay. Throttling runs it at most once per time window. A search box usually debounces so it doesn't fire a request for every keystroke. A scroll handler usually throttles or uses requestAnimationFrame so it runs at most once per frame.

## 36: What is aria-rowcount used for?

`aria-rowcount` tells assistive technology how many rows exist in a grid or table, including rows that are not in the DOM. Use `aria-rowcount` on the grid element and `aria-rowindex` on each rendered row, which is 1-based. This helps screen reader users understand where they are in a virtualized table.

## 37: Should a virtualized list use list roles or table roles?

Use the role that matches the content. A simple list of items can use `role="list"` on the container and `role="listitem"` on each row. A data table or grid needs `role="grid"` or `role="table"`, with rows and cells. Either way, the roles should match what the user sees, and the row count should be exposed if the list is virtualized.

## 38: What is scroll restoration?

Scroll restoration brings the user back to the same scroll position after they leave a page and come back. Browsers do it for normal pages. Single page apps often need extra work, because the content loads after the page renders, so the saved position must be applied after the data is ready.

## 39: What does the history scroll restoration setting control?

`history.scrollRestoration` tells the browser whether to restore scroll position on navigation. It takes `'auto'` or `'manual'`. With `'manual'`, the app takes over and restores the position itself. Single page apps often set it to `'manual'` when they need to restore the position of a list after the data loads.

## 40: What is a page size or limit in an API?

A page size, sometimes called a limit, is the number of items the server returns in one response. It controls the request cost and the number of items the client adds at once. A common size is 20 to 50 items. Very small pages cause many requests, and very large pages make each response slow.

## 41: What is a next cursor?

A next cursor is an opaque string the server returns with each page. The client sends it back to ask for the next batch. The server can encode whatever it needs in the cursor, such as the last sort value and ID. The client should treat it as a black box and not parse it.

## 42: What does lazy loading do for images in a list?

The `loading="lazy"` attribute on an `img` tag tells the browser to defer loading the image until it is near the viewport. It is a simple way to reduce network work in a long list. It works without any JavaScript, but it does not reduce the number of DOM nodes, so it is a different tool from virtualization.

```html
<img
  src="/thumbs/42.jpg"
  alt="Product 42"
  width="120"
  height="80"
  loading="lazy"
/>
```

## 43: What does scrollToIndex do?

`scrollToIndex` moves the scroll position so that a given row is visible. In TanStack Virtual, call `virtualizer.scrollToIndex(index)`. In react-window v2, the list ref has a `scrollToRow` method for the same job. It is useful for jumping to a selected item or a search result.

## 44: What are the main downsides of virtualization?

Virtualization hides rows that are off screen, so browser find-in-page and some screen reader paths don't see them. It adds complexity, because you must handle measuring, keyboard focus and scroll position. Dynamic heights can make the scroll bar jump. It also makes printing and exporting harder, since only part of the list is in the DOM.

## 45: How is virtualization different from infinite scroll?

They solve different problems. Virtualization controls how many DOM nodes exist, so the page stays fast with a large list. Infinite scroll controls when data is requested from the server, so the list grows as the user scrolls. You can use one without the other. Many feeds use both: they fetch pages on scroll and virtualize the rows that are loaded.

## 46: What are the main user trade-offs of infinite scroll?

Infinite scroll makes browsing easy, because users never have to click to the next page. It also hides the footer, makes it hard to return to an exact item after a reload and can frustrate users who want to reach a specific part of the list. It can also make it harder to find content with browser search, and it can cause users to scroll far more than they meant to.

## 47: Why does a flex parent matter for a list's height?

A list in a flex column needs `min-height: 0` on its flex child, or the child grows to fit its content and never scrolls. Setting `flex: 1` and `min-height: 0` on the list container lets it take the remaining space and scroll inside it. It is a common cause of lists that appear to have no scroll bar.

```css
.page {
  display: flex;
  flex-direction: column;
  height: 100vh;
}

.list {
  flex: 1;
  min-height: 0;
  overflow: auto;
}
```

## 48: What should a list show when it has no results?

Show an empty state with a short message and, if it helps, an action such as clearing a filter. Don't render an empty scroll container with a spinner that never ends. A clear empty state tells users the list is done, and it is also easier for screen reader users to understand than a blank area.

## 49: What does scrollHeight tell you compared with clientHeight?

`clientHeight` is the visible height of an element, including padding but not the scroll bar. `scrollHeight` is the full height of the content, including the part scrolled out of view. The difference between them tells you how far the element can scroll. Virtualized lists use the total size from the library instead, because the DOM does not contain every row.

## 50: Why does the sort order of a feed matter for pagination?

Pagination only works when the order is stable and predictable. If two items have the same sort value, the server may return them in a different order on each request, and the client sees duplicates or gaps. A deterministic sort, such as created time plus ID, keeps the pages consistent. This is one of the first things to check when a feed shows repeated items.

# Moderate Questions (51-100)

## 51: How do you handle dynamic row heights in TanStack Virtual?

Give the virtualizer a reasonable `estimateSize`, attach `virtualizer.measureElement` as a ref to each rendered row, and add a `data-index` attribute so the virtualizer knows which item was measured. After the first render, the virtualizer reads each row's real height with a ResizeObserver and updates its offsets. Rows that are not rendered keep their estimate until they appear.

## 52: What is measureElement in TanStack Virtual?

`measureElement` is a function that the virtualizer uses as a ref callback. When you pass it to a row element, the virtualizer observes that element and records its height. It is the main tool for variable height rows in TanStack Virtual. You don't need to call it yourself; React calls it when the element mounts.

```jsx
{
  virtualizer.getVirtualItems().map((item) => (
    <div
      key={item.key}
      data-index={item.index}
      ref={virtualizer.measureElement}
      style={{
        position: "absolute",
        top: 0,
        left: 0,
        width: "100%",
        transform: `translateY(${item.start}px)`,
      }}
    >
      {rows[item.index].body}
    </div>
  ));
}
```

## 53: Why does the data-index attribute matter for measured rows?

The virtualizer reads `data-index` from the measured element to know which item the height belongs to. Without it, the library can't match the measurement to an index, and the offsets for the rest of the list become wrong. Set it to the same value as `item.index` on every row you measure.

## 54: How do wrong estimates make the scroll bar jump?

The scroll bar size comes from the total of estimates and measured heights. When a row is measured and turns out taller or shorter than estimated, the total changes, and the scroll bar thumb moves. If the user is near the bottom, the content may shift under the cursor. Use a realistic estimate, and where you can, measure rows before they are needed, such as by rendering a hidden copy.

## 55: How do you handle dynamic row heights in react-window v2?

react-window v2 exports `useDynamicRowHeight`. You call it with a default height for rows that have not been measured, and pass the returned cache object to the `rowHeight` prop of `List`. The library then measures rows as they render and keeps the offsets up to date, so you don't need to write your own height tracking. Check the current docs for the exact options, because the API changed between v1 and v2.

## 56: How do you build infinite scroll with IntersectionObserver in React?

Place a sentinel element after the last row. In an effect, create an observer that calls the fetch function when the sentinel intersects. Pass the scroll container as `root`, so the observer watches the right area, and add a `rootMargin` so the fetch starts before the user hits the bottom. Disconnect the observer in the cleanup function.

```jsx
import { useEffect, useRef } from "react";

function InfiniteFeed({ items, hasMore, loadMore, loading }) {
  const sentinelRef = useRef(null);

  useEffect(() => {
    const sentinel = sentinelRef.current;
    if (!sentinel) return;

    const observer = new IntersectionObserver(
      (entries) => {
        if (entries[0].isIntersecting && hasMore && !loading) {
          loadMore();
        }
      },
      { rootMargin: "200px" },
    );

    observer.observe(sentinel);
    return () => observer.disconnect();
  }, [hasMore, loading, loadMore]);

  return (
    <>
      <ul>
        {items.map((item) => (
          <li key={item.id}>{item.title}</li>
        ))}
      </ul>
      <div ref={sentinelRef} style={{ height: 1 }} />
    </>
  );
}
```

## 57: How do you stop duplicate page requests while one is in flight?

When the sentinel stays visible, the observer can fire several times, and each call starts the same request. Guard the load function with a flag, such as a ref that is set before the request and cleared in `finally`. The same idea works with any data layer that doesn't deduplicate requests on its own.

```js
const loadingRef = useRef(false);

async function loadMore() {
  if (loadingRef.current) return;
  loadingRef.current = true;
  try {
    await fetchNextPage();
  } finally {
    loadingRef.current = false;
  }
}
```

## 58: What happens if the sentinel is visible as soon as the list mounts?

If the first page is short, or the viewport is tall, the sentinel can be visible right away. The observer then fires once on mount, which is correct: the user can see the end, so the app should load more. Problems start if the code only loads when the sentinel changes state. Make sure the observer runs after the first render, and keep loading until the sentinel is off screen or there is no more data.

## 59: How do you write a cursor pagination endpoint in Node.js?

Fetch one more row than the limit. If you get that extra row, there is a next page, and the cursor is built from the last row you return. The query compares the sort key and the ID against the cursor values, so the database can use an index. Below is a sketch with Express and the `pg` package.

```js
import express from "express";
import { pool } from "./db.js";

const app = express();
const LIMIT = 20;

function encodeCursor(row) {
  return Buffer.from(
    JSON.stringify({ t: row.created_at, id: row.id }),
  ).toString("base64url");
}

function decodeCursor(value) {
  return JSON.parse(Buffer.from(value, "base64url").toString("utf8"));
}

app.get("/api/posts", async (req, res) => {
  const cursor = req.query.cursor ? decodeCursor(req.query.cursor) : null;

  const { rows } = await pool.query(
    `SELECT id, title, created_at FROM posts
     WHERE ($1::timestamptz IS NULL OR (created_at, id) < ($1::timestamptz, $2::int))
     ORDER BY created_at DESC, id DESC
     LIMIT $3`,
    [cursor?.t ?? null, cursor?.id ?? null, LIMIT + 1],
  );

  const hasMore = rows.length > LIMIT;
  const items = rows.slice(0, LIMIT);
  const nextCursor = hasMore ? encodeCursor(items[items.length - 1]) : null;

  res.json({ items, nextCursor });
});
```

The decoder should reject bad input with a 400 response, because a tampered cursor would otherwise crash the handler.

## 60: What goes wrong with offset pagination when rows change during scroll?

Offset pagination counts from the start of the data each time. If a new row is added at the top while the user is on page 2, every row shifts down by one, and the first row of page 2 repeats on page 3. Deleted rows cause the opposite problem, where a row is skipped. Cursor pagination avoids this because the cursor points to a specific row, not a position.

## 61: How do you build a chat list that loads older messages upward?

Chat lists grow at the bottom for new messages and at the top for older ones. Put a sentinel at the top, and when it becomes visible, fetch the older page and prepend it. Keep the visible content in place by measuring the height before and after the prepend, then moving `scrollTop` by the difference. Use `useLayoutEffect` for the adjustment so the user doesn't see a jump.

## 62: How do you keep the scroll position when items are prepended?

Save the current `scrollHeight` before the update. After the new items render, add the difference between the new and old `scrollHeight` to `scrollTop`. Run this in `useLayoutEffect`, which runs before the browser paints, so the user never sees the wrong position.

```js
useLayoutEffect(() => {
  const el = listRef.current;
  if (!el || prevHeightRef.current == null) return;

  el.scrollTop += el.scrollHeight - prevHeightRef.current;
  prevHeightRef.current = null;
}, [messages]);

function loadOlder() {
  prevHeightRef.current = listRef.current.scrollHeight;
  fetchOlder();
}
```

## 63: How do you restore scroll position after navigating back?

Save the scroll offset and the list's state, such as the filters and the number of loaded pages, when the user leaves. When the list mounts again, restore the state first, then scroll. With a virtual list, scrolling by pixel offset works only after the rows are measured, so use `virtualizer.scrollToOffset` after the data is ready. Store the values in `sessionStorage` if they should survive a reload.

## 64: How do you virtualize a grid with rows and columns?

Run two virtualizers: one for rows, using row heights, and one for columns, using column widths with the `horizontal` option. Render only the cells in the visible row and column ranges. The grid examples in the TanStack Virtual docs follow this approach. Keep the header row and first column in the rendered set if they need to stay visible.

## 65: How do you use the horizontal option in TanStack Virtual?

Set `horizontal: true` on `useVirtualizer` and give the scroll container a fixed width. The virtualizer then uses `estimateSize` as the width of each item and returns `start` as the left offset. Position items with `left` instead of `top`, and set the inner wrapper's width from `getTotalSize`.

```js
const columns = useVirtualizer({
  horizontal: true,
  count: columnCount,
  getScrollElement: () => scrollRef.current,
  estimateSize: () => 160,
  overscan: 3,
});
```

## 66: How do you handle sticky group headers in a virtual list?

Sticky headers need the header row to stay in the DOM even when it scrolls out of the render range. TanStack Virtual lets you customize which indexes render with a `rangeExtractor` option, which can add the index of the current header to the list. Apply `position: sticky` to that header. Test it with fast scroll, because the header can flicker if it is removed and re-added.

## 67: How do you handle keyboard navigation when items are off screen?

When the user presses the down arrow, move the focus index, call `scrollToIndex` for that index, and then focus the row once it is rendered. Keep the focused index in state, not only in the DOM, so it survives unmounting. A common pattern is to focus the row in an effect that runs after the virtualizer has rendered it.

## 68: What happens to focus when the focused row is unmounted?

If the focused element is removed from the DOM, focus moves to the body, and keyboard users lose their place. Avoid this by keeping the focused row mounted, using `rangeExtractor` to include the focused index, or by recording the focused index and restoring focus to it when the row mounts again. Test with a keyboard, not only with the mouse.

## 69: How does the align option of scrollToIndex work?

`scrollToIndex` accepts an `align` option that controls where the row appears: `'start'` puts it at the top of the viewport, `'center'` puts it in the middle, `'end'` at the bottom, and `'auto'` moves the minimum distance needed. Use `'center'` for search results, because it gives the user context above and below the row.

```js
virtualizer.scrollToIndex(index, { align: "center" });
```

## 70: How do you jump to a search result in a virtual list?

Find the index of the matching item in your data, not in the DOM, because the row may not be rendered. Call `scrollToIndex` with that index and highlight the row once it renders. For large data sets, run the search in a worker or on the server, so typing stays responsive.

## 71: How do you use listRef and scrollToRow in react-window v2?

react-window v2 exports `useListRef`, which gives you a ref to the imperative list API. Call `scrollToRow` on that ref with the row index to move the list. This is the same idea as TanStack's `scrollToIndex`, and it's useful for jump links and search results.

```jsx
import { List, useListRef } from "react-window";

function Jumpable({ rows }) {
  const listRef = useListRef(null);

  return (
    <>
      <button onClick={() => listRef.current?.scrollToRow({ index: 500 })}>
        Go to row 500
      </button>
      <List
        listRef={listRef}
        style={{ height: 400 }}
        rowCount={rows.length}
        rowHeight={40}
        rowComponent={Row}
        rowProps={{ rows }}
      />
    </>
  );
}
```

## 72: How do you use onRowsRendered to prefetch?

`onRowsRendered` in react-window reports the range of rows that are visible. Use it to decide when to request more data. For example, if the visible range nears the end of the loaded data, start the next fetch. Check the exact callback arguments in the docs for your version, because they have changed between releases.

## 73: How do you combine useInfiniteQuery with a virtual list?

Flatten the pages into one array, pass its length as `count`, and render the rows by index. When the last visible index gets close to the end of the array, call `fetchNextPage`. TanStack Query handles caching, retries and the loading flags, and the virtualizer handles what is on screen.

```js
const { data, fetchNextPage, hasNextPage, isFetchingNextPage } =
  useInfiniteQuery({
    queryKey: ["posts"],
    queryFn: ({ pageParam }) => fetchPosts(pageParam),
    initialPageParam: null,
    getNextPageParam: (lastPage) => lastPage.nextCursor,
  });

const rows = data?.pages.flatMap((page) => page.items) ?? [];
const virtualizer = useVirtualizer({
  count: hasNextPage ? rows.length + 1 : rows.length,
  getScrollElement: () => parentRef.current,
  estimateSize: () => 80,
});

const lastItem = virtualizer.getVirtualItems().at(-1);

useEffect(() => {
  if (
    lastItem &&
    lastItem.index >= rows.length - 5 &&
    hasNextPage &&
    !isFetchingNextPage
  ) {
    fetchNextPage();
  }
}, [
  lastItem?.index,
  rows.length,
  hasNextPage,
  isFetchingNextPage,
  fetchNextPage,
]);
```

Keep the fetch call inside an effect, not directly in the render body, so it runs once per change instead of on every render.

## 74: What does getNextPageParam do?

`getNextPageParam` is a TanStack Query option. It receives the last page of data and returns the parameter for the next request, or `undefined` or `null` when there are no more pages. The return value becomes the `pageParam` for the next call to your query function. Returning `undefined` tells TanStack Query that `hasNextPage` is false.

## 75: How do you keep data fresh when items change or get deleted?

Use a real-time channel, such as WebSockets or server-sent events, for changes that matter, and invalidate or update the cache when an event arrives. For simpler cases, refetch on focus or on an interval. When an item is deleted, remove it from the cached pages instead of refetching everything, so the list doesn't jump. Test that the item count and the cursors stay consistent.

## 76: How do you handle errors and retries in infinite scroll?

Show an error row at the bottom with a retry button, not a full page error, because the rows already loaded are still useful. TanStack Query retries failed requests by default, but you can set the number of retries and the backoff. Keep the sentinel observing after an error so the user can retry, and don't call the failed load again in a loop.

## 77: How do you test a virtualized list in jsdom?

jsdom has no layout, so the virtualizer sees zero height and renders almost nothing. Mock the element size, such as `clientHeight` and `getBoundingClientRect`, or set a fixed height in tests. Check the rendered rows against the expected range. For real scroll behavior, run an end to end test in a browser.

## 78: How do you test infinite scroll end to end with Playwright?

Load the page, scroll the last visible row into view, and wait for the next batch of rows to appear. Assert on the row count or on specific text. Use `locator.scrollIntoViewIfNeeded` or `page.mouse.wheel` to trigger the scroll. Also test the no-more-data state and an API error, because those paths are easy to miss.

## 79: How do you use content-visibility with contain-intrinsic-size?

`content-visibility: auto` skips layout and paint for off-screen elements. The browser then doesn't know the element's size, so the scroll bar can jump. `contain-intrinsic-size` gives the browser a placeholder size to use while the element is skipped. Provide the size as an estimate, and use `auto` before it to remember the last real size once the element has rendered.

```css
.feed-item {
  content-visibility: auto;
  contain-intrinsic-size: auto 240px;
}
```

## 80: When should you pick content-visibility instead of virtualization?

Use `content-visibility` for long pages of mostly static content, where each section can keep its DOM and the browser only skips painting. It needs no JavaScript and keeps browser find-in-page and accessibility working. Use virtualization when the list has tens of thousands of rows, when rows are expensive React components, or when you need precise control over the scroll position.

## 81: How does browser find-in-page work with virtualized content?

Find-in-page only searches the DOM. Rows outside the render range are not in the DOM, so the browser can't find them. Mitigate this with a built-in search box for the list, or with a `Ctrl+F` handler that opens your search. Users with a long list often expect find to work, so explain the limit in the UI if you can't solve it.

## 82: How do aria-setsize and aria-posinset help screen reader users?

`aria-setsize` gives the total number of items in a set, and `aria-posinset` gives the item's position in that set. In a virtualized list, the rendered items may be a small part of the full set, so these attributes tell the screen reader how many items exist and where the current one is. Use them on each item, with `role="listitem"` or `role="option"`.

## 83: How do you announce newly loaded items to screen reader users?

Use a live region, such as an element with `aria-live="polite"` and a short message like "20 more items loaded". Keep the message brief, and don't announce every item. Place the region outside the scroll container so it stays in the accessibility tree while the list updates.

## 84: How do late-loading images affect row heights?

When an image loads, the row may grow, and the layout below it shifts. In a virtual list, the library only learns about the new height if the row is measured again. Set `width` and `height` attributes, or use an `aspect-ratio` CSS rule, so the space is reserved before the image loads. Use a ResizeObserver-based measurement so late changes are picked up.

## 85: What SEO problems does infinite scroll create?

Crawlers may load only the first batch, because they don't scroll the page the way users do. Content that appears only after a scroll event is often never indexed. Also, a long single URL with no separate pages gives search engines no clear pages to rank. Provide a crawlable way to reach later content, such as links to paginated URLs.

## 86: How do you make paginated content crawlable?

Give each page its own URL, such as `/posts?page=2` or `/posts/page/2`, and render links to the next and previous pages in plain HTML. Keep the canonical URL consistent, and only use `noindex` on pages that really shouldn't be indexed. Google no longer uses `rel="next"` and `rel="prev"` as indexing signals, so rely on normal links and clear URLs.

## 87: How do you add a back to top button to a long list?

Show the button after the user scrolls a set distance, using a scroll listener or an IntersectionObserver on the top of the list. When clicked, call `scrollTo({ top: 0 })` on the scroll container or `virtualizer.scrollToIndex(0)` for a virtual list. Make sure the button is keyboard reachable and has an accessible name.

## 88: How does useWindowVirtualizer differ from useVirtualizer?

`useVirtualizer` uses an element you provide as the scroll container. `useWindowVirtualizer` uses the browser window as the scroll container. Use the window version for a long page where the list sits in normal page flow with a header above it. It needs `scrollMargin` to account for the content above the list.

## 89: What is scrollMargin used for?

`scrollMargin` tells the virtualizer how far the list starts from the top of the scroll container. If a header or intro sits above the list, the virtualizer needs that offset to calculate which rows are visible. Without it, the first rows render too late and the list looks blank at the top.

## 90: How do you virtualize a list inside a modal or dialog?

The dialog body must be the scroll container, with a fixed height from the dialog layout. Make sure the dialog has `max-height` and the list has `min-height: 0` inside a flex column. Set `overscroll-behavior: contain` so scrolling the list doesn't scroll the page behind the dialog. Keep focus trapped inside the dialog as the list updates.

## 91: How do you virtualize a table with TanStack Table?

TanStack Table provides the rows and columns, and TanStack Virtual renders only the visible rows. Get the row model from the table, pass its length to `count`, and render each row by index with `measureElement` if the rows vary. Keep the header outside the virtual rows, and match the column widths between header and rows.

## 92: What does useFlushSync do in TanStack Virtual?

`useFlushSync` is an option of the React adapter that controls whether the virtualizer applies updates with `flushSync`. When it is enabled, React commits scroll-driven updates right away, which can reduce visible lag. Turn it off only after measuring, because it can cost performance during fast scrolls.

## 93: How do rangeExtractor and isScrolling help during fast scroll?

`isScrolling` is a flag on the virtualizer that is true while the user is scrolling. You can render simple placeholder rows while it is true and full rows when it becomes false, which keeps the scroll smooth. `rangeExtractor` lets you change which indexes are rendered, for example to always keep a sticky header or a selected row in the DOM.

## 94: How do you keep client-side data manageable for very large lists?

Store the data in a normalized form, keyed by ID, and keep the list as an array of IDs. Use memoized selectors to derive filtered and sorted views, so unrelated state changes don't recompute them. Keep rows small, and move large fields into a detail view. Virtualization keeps the DOM small, but the JavaScript heap still holds every item.

## 95: How do you memoize row components?

Wrap the row in `React.memo`, and pass stable props. Callbacks should be stable with `useCallback`, or read from a ref. The row then renders only when its own props change. With react-window v2, `rowProps` is compared by the library, so keep the values inside it stable where you can.

```jsx
import { memo } from "react";

const Row = memo(function Row({ item, selected, onSelect }) {
  return (
    <div
      role="option"
      aria-selected={selected}
      onClick={() => onSelect(item.id)}
    >
      {item.title}
    </div>
  );
});
```

## 96: How do you handle row selection without re-rendering every row?

Store the selected IDs in an external store, and let each row subscribe to whether it is selected. With `useSyncExternalStore`, only rows whose selection changed re-render. Passing a single `selectedIds` array down from the parent makes every row re-render when any selection changes.

## 97: How do you handle drag and drop reordering in a virtual list?

Dragging an item out of the render range makes it unmount, which ends the drag. Keep the dragged row mounted, usually by adding its index to `rangeExtractor`, or render it in an overlay. Auto-scroll when the pointer reaches the top or bottom edge, and compute the drop index from the pointer position and the row offsets.

## 98: How do you handle grouped lists with section headers?

Flatten the groups into one array with header items and row items, then virtualize that array. Each entry has a type, such as `header` or `row`, and the row component switches on it. This lets headers and rows share the same scroll logic, and sticky headers can use the same index approach described earlier.

## 99: How do you keep the visible item in place when the list resizes?

When the container width changes, row heights can change too, so the item at the top of the viewport may move. Record the index of the first visible item before the change, and after the layout updates, call `scrollToIndex` with that index and `align: 'start'`. This keeps the user on the same content after a resize or a font change.

## 100: How do you keep a chat list pinned to the bottom when new messages arrive?

Track whether the user is near the bottom before the new message arrives. If they are, scroll to the newest message after it renders. If they have scrolled up, don't move the list, and show a "new messages" button instead. Use `useLayoutEffect` for the scroll step to avoid flicker, and compare `scrollHeight` against `scrollTop + clientHeight` to decide whether the user is at the bottom.

# Advanced Questions (101-150)

## 101: How does a virtualizer find the visible range quickly?

The virtualizer keeps an array of item offsets. Each offset is the start of an item, which is the sum of the sizes above it. To find the first visible item for a scroll position, it binary searches that array, which takes logarithmic time. The end of the range is found the same way, plus the overscan count. Binary search keeps the lookup fast even with a million items.

## 102: How do measurement caches work, and why does estimate accuracy matter?

The virtualizer stores a measured size per index once a row has rendered. Offsets for later rows are recalculated from those sizes, so every measurement can shift all the rows below it. A poor estimate means many rows are measured late, and the offsets move while the user scrolls. Good estimates reduce the number of corrections and the jumps that come with them.

## 103: What is scroll anchoring, and how does it affect virtual lists?

Scroll anchoring is a browser feature that keeps the content the user is reading in place when content above it changes size. The browser picks an anchor node and adjusts `scrollTop` when its position moves. Virtual lists manage their own offsets, which can fight with anchoring, so the list may jump. Test resizing and late loads, and use the same anchoring rules on your inner wrapper where possible.

## 104: What is overflow-anchor?

`overflow-anchor` is a CSS property that turns scroll anchoring on or off for a scroll container. The default is `auto`. Setting it to `none` disables anchoring for that element, which is useful when your code adjusts scroll position itself and anchoring would apply the change twice.

```css
.virtual-list {
  overflow: auto;
  overflow-anchor: none;
}
```

## 105: How do you avoid layout thrashing when measuring rows?

Layout thrashing happens when code writes styles and then reads layout values in a loop. Each read forces the browser to recalculate the layout. Read all the sizes first, then write all the styles. The virtualizers batch measurements through ResizeObserver, which runs after layout and avoids most forced reflows. Avoid calling `offsetHeight` in a loop inside your own code.

## 106: How does ResizeObserver differ from reading offsetHeight?

Reading `offsetHeight` forces a synchronous layout if the layout is dirty, so calling it during scroll can be slow. ResizeObserver reports size changes after layout, asynchronously, and only when a size actually changes. It is the better tool for keeping measurements current. Use it for changes such as images loading or the container resizing.

## 107: How do you keep scroll state across client-side route changes?

Store the scroll offset, the loaded page count and the filter state in a store that lives above the route, such as a context at the app level or a store module. When the list mounts, read that state and restore it. Clear the state when the user starts a new search, so they don't see stale results. Keep the saved state small, because it sits in memory for the whole session.

## 108: How does the browser's native scroll restoration interact with an SPA router?

The browser saves and restores scroll for full page loads and for history entries. In an SPA, the content is replaced by JavaScript, so the browser may restore the scroll position before the list has data, which sends the user to the wrong place. Set `history.scrollRestoration = 'manual'` and restore the position yourself after the data loads. Check that the router doesn't scroll to the top on every navigation.

## 109: How do you handle out-of-order page responses?

Two requests can finish in the reverse order they were sent. If you append each response as it arrives, the pages land in the wrong order. Store each page under its index or cursor, and build the list by sorting the pages before flattening. TanStack Query keeps pages in the order of their parameters, so the library handles this for you when you use `useInfiniteQuery`.

## 110: How do you cancel in-flight requests when a query changes?

Pass an `AbortSignal` to `fetch`. Create an `AbortController` for each request and call `abort()` in the effect cleanup or when the query changes. This stops a stale search from overwriting the results of the current one.

```js
useEffect(() => {
  const controller = new AbortController();

  fetch(`/api/items?q=${encodeURIComponent(query)}`, {
    signal: controller.signal,
  })
    .then((res) => res.json())
    .then(setItems)
    .catch((err) => {
      if (err.name !== "AbortError") setError(err);
    });

  return () => controller.abort();
}, [query]);
```

## 111: How do you design keyset pagination on the server?

Keyset pagination uses the values of the last row as the starting point for the next query, instead of an offset. The sort order must be total, meaning no two rows can tie, so the cursor points to exactly one position. The database scans the index from that point, so the cost does not grow with the page number. This is the design behind most large feeds.

## 112: Why does a non-unique sort column need a tie-breaker?

If you sort by `created_at` alone and two rows have the same timestamp, the database may return them in any order. A cursor on that timestamp can then skip one row or repeat another. Add a unique column, such as the primary key, as the second sort key. The cursor then compares both values, and each row has a single position.

## 113: How do you index the database for keyset pagination?

Create an index that matches the sort order and the cursor columns. For a feed sorted by newest first with a tie-breaker on ID, the index must cover both columns in the same direction. A Postgres example:

```sql
CREATE INDEX posts_created_at_id_idx ON posts (created_at DESC, id DESC);
```

Use `EXPLAIN ANALYZE` on the paginated query to confirm the planner uses the index and doesn't sort the whole table.

## 114: How do you avoid duplicates and gaps when rows are deleted between pages?

With keyset pagination, deletes don't cause duplicates, because the cursor points to a specific row. The row that was deleted just won't appear, which is usually acceptable. With offset pagination, deletes cause skipped rows. If the client shows a deleted item that is still cached, remove it locally when a delete event arrives, and refetch the affected page if the list must be exact.

## 115: How do you add live items to a feed while the user is scrolled down?

Don't insert new items at the top while the user is reading, because that moves the content under their cursor. Keep a separate queue of new items, count them, and show a "new items" banner. When the user clicks the banner or scrolls to the top, merge the queue into the list. This keeps the reading position stable.

## 116: How do you show a new items banner without moving the scroll?

Keep the new items in a pending array, separate from the rendered list. The banner shows the count from that array and sits in a fixed position above the list. Only merge the pending array when the user asks for it, and then scroll to the top if that is what they expect. Don't change the scroll position while the banner is shown.

## 117: How do you limit memory growth in a long infinite list?

Every loaded page stays in the React tree and in the query cache, so a long session can hold thousands of rows. Use a bidirectional window: keep a range of pages around the viewport, and drop pages far above or below. When the user scrolls back, refetch them. Be careful with this approach, because dropping pages changes the scroll height and can cause jumps, so restore the offset after the change.

## 118: How do you design a page cache eviction policy?

Decide how many pages to keep and what to drop first. A least recently used policy works for most lists: each page has a last-used time, and when the cache is full the oldest page goes. Pages near the current viewport should never be evicted. TanStack Query has a `gcTime` option that removes unused query data after a time, which helps with the same problem at the query level.

## 119: How does startTransition help filter large lists?

`startTransition` marks a state update as non-urgent. When the user types in a search box, the input update stays urgent, so typing feels responsive, and the filtered list update can be interrupted if the user types again. React renders the filtered list in the background and skips work that is no longer needed.

```jsx
import { startTransition, useState } from "react";

function Search({ items }) {
  const [query, setQuery] = useState("");
  const [filtered, setFiltered] = useState(items);

  function onChange(e) {
    const value = e.target.value;
    setQuery(value);
    startTransition(() => {
      setFiltered(items.filter((item) => item.title.includes(value)));
    });
  }

  return (
    <>
      <input value={query} onChange={onChange} />
      <VirtualList rows={filtered} />
    </>
  );
}
```

## 120: How does useDeferredValue work with a search box and a big list?

`useDeferredValue` returns a value that can lag behind the latest one. Pass the deferred query to the expensive filter and the list, and keep the input bound to the immediate value. React shows the old list while it computes the new one, so typing is not blocked. Compare `query` and `deferredQuery` to show a stale indicator if you want one.

```js
const [query, setQuery] = useState("");
const deferredQuery = useDeferredValue(query);
const visible = useMemo(
  () => filterRows(rows, deferredQuery),
  [rows, deferredQuery],
);
```

## 121: How do you keep scroll smooth at 60 frames per second on a heavy list?

A frame has about 16 ms. Scroll work includes computing the visible range, running row renders and layout. Keep row components light, avoid expensive work inside them, and memoize where it helps. Avoid reading layout values in a scroll handler. Use the browser performance tools to find the frames that take too long.

## 122: How can a Web Worker help with large lists?

A worker runs JavaScript off the main thread. You can use it to filter, sort or group large arrays, so the UI thread only renders the result. Send the data once, then send small messages with the query or sort key. Structured clone copies data on each message, so keep messages small and use transferable objects for big buffers.

## 123: How would you virtualize a spreadsheet with a million rows?

Virtualize both rows and columns, with a fixed row height for speed. Keep the data in typed arrays or a column store, not as one object per cell. Load data in chunks from the server, and keep a sparse cache of loaded rows. Use a worker for sorting and filtering. Edits go into a small change set that is saved in batches, so the grid stays responsive.

## 124: How do IntersectionObserver rootMargin and threshold affect prefetching?

`rootMargin` expands or shrinks the root area before intersection is checked. A positive margin, such as `'0px 0px 400px 0px'`, makes the sentinel count as visible before it reaches the viewport, so the next page starts loading earlier. `threshold` controls how much of the target must be visible. For prefetching, a margin is usually more useful than a threshold.

## 125: How do you measure virtual list performance?

Use the React Profiler to see which components re-render during scroll. Use the browser performance panel to record a scroll and look for long frames and layout work. Count the rendered rows and the DOM nodes, because they should stay close to the viewport size plus overscan. Record timings for fetch, render and first paint, and compare them over time.

## 126: How do you find long tasks and frame drops during scroll?

The PerformanceObserver API can report long tasks and long animation frames from the page. Observe the `longtask` type in production to find slow work on real devices.

```js
const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log("long task", Math.round(entry.duration), "ms");
  }
});

observer.observe({ type: "longtask", buffered: true });
```

Pair the logs with the page URL and user actions, so you can see which screen causes the slow frames.

## 127: What are the accessibility risks of infinite scroll, and what is the fallback?

Users of keyboards and screen readers can get stuck, because the focus moves through rows and new content loads without a clear end. The footer may be unreachable. Offer a "load more" button or a pagination control as a fallback, and make the loaded content announced in a live region. Keep the page title and heading structure stable so assistive technology users know where they are.

## 128: How do you support the back button and deep links in infinite scroll?

Put the list state in the URL, such as the query string, the sort order and the current cursor or page. When the user goes back, the router restores the same URL, and the list reloads up to that point. For position, store the scroll offset in history state or in session storage, and restore it after the data loads. Test the back button after loading several pages.

## 129: How do you server render the first page of an infinite list?

Fetch the first page on the server and include it in the HTML, so the user sees content before JavaScript loads. Pass the data to the client as props or as the initial query data. Render the same rows on both sides, and let the client take over for later pages. Don't render the virtual rows on the server if the measured sizes are unknown; render a plain list for the first screen.

## 130: How do you avoid hydration mismatches with a client-measured virtualizer?

The server and client must render the same markup during hydration. A virtualizer that measures the container on the client renders a different number of rows than the server, which causes a mismatch. Render a static list on the server, then switch to the virtualizer after mount. Use a `useEffect` flag or a mounted state to switch.

## 131: How do you render the first screen of a virtual list on the server?

Render a fixed number of rows that fit a typical viewport, using a plain list with the same styles. After hydration, switch to the virtualized list, which picks up the same data and scroll position. This keeps the server HTML useful for crawlers and fast first paint, without guessing measured sizes on the server.

## 132: How do you print or export all rows of a virtual list?

Only the visible rows are in the DOM, so printing the page prints only part of the list. Use a print stylesheet that switches to a plain, non-virtual list, or render the full data in a hidden print container. For export, skip the DOM and generate the file from the data, such as CSV from the rows array on the client or from an API on the server.

## 133: What is overscroll-behavior, and when do you use it?

`overscroll-behavior` controls what happens when the user scrolls past the edge of a scroll container. The browser normally chains the scroll to the parent or the page. Setting `overscroll-behavior: contain` stops the chaining, which keeps a modal list from scrolling the page behind it.

```css
.modal-list {
  overflow: auto;
  overscroll-behavior: contain;
}
```

## 134: How does virtualization work inside an iframe or a shadow DOM?

The virtualizer must use the scroll container inside the same document or shadow root. Measurement uses the element's own layout, so it works inside an iframe. Events and refs can be different inside shadow DOM, and CSS from outside doesn't apply to shadow content. Pass the correct element to `getScrollElement`, and check that the styles for the rows are inside the shadow root.

## 135: How do you virtualize in Vue or Svelte?

TanStack Virtual has adapters for Vue, Svelte, Solid and other frameworks, and the same core handles the offsets. The idea is the same: a count, an estimate, a scroll container and rendering only the items the virtualizer returns. Use the adapter for your framework, and check its docs for the current names of the helper functions.

## 136: Why can sub-pixel offsets cause visual jitter, and how do you handle it?

Offsets are often fractional when they come from measured heights. The browser snaps elements to device pixels, so a row can look blurred or move by one pixel as the user scrolls. Round offsets to whole pixels where it helps, and avoid fractional heights from scaled text. Test on high-density screens, because the problem is more visible there.

## 137: How do you handle an item taller than the viewport?

A row that is taller than the viewport can't be fully visible, so the scroll position may land in the middle of it. The virtualizer still works, but `scrollToIndex` with `'start'` is usually the expected behavior. Make sure the row's height is measured, and that the container's height is not used to cap the row. For very tall content, split it into smaller rows.

## 138: How do you handle variable row widths in a horizontal list?

Use the horizontal option with an `estimateSize` function that returns the width for each index, and measure the rendered items with `measureElement`. Keep each item's width in its own data, so the function can return it. For a chip or tag list, a short average estimate is often close enough.

## 139: How do you virtualize a tree with expand and collapse?

Flatten the visible nodes into an array, with each entry holding its depth and whether it is expanded. Only include children of expanded nodes. The virtualizer then works on the flat array, and each row indents by its depth. When a node is toggled, update the flat array, which changes the count and the offsets.

## 140: How do you handle expanded and collapsed sizes in the measurement cache?

When a node expands, its child rows are added and their sizes change the total. The virtualizer's cache uses the row index as the key, so the measurements for the rows below the change shift. Keep the stable key for each node in the cache when possible, or reset the cache entries below the changed index. Test expand and collapse with a long list.

## 141: How do you unit test cursor pagination logic without a browser?

Move the cursor logic into plain functions, such as encodeCursor, decodeCursor and a function that builds the query. Test them with the built-in `node:test` runner or Vitest. Cover the first page, a middle page, the last page where `nextCursor` is null, an invalid cursor and a tie on the sort column. Keep database tests separate, with a real database if possible.

## 142: How do you choose between react-window, TanStack Virtual and a full data grid?

Use react-window for a small, fixed-layout list or grid when you want a lightweight, stable API. Use TanStack Virtual when you need dynamic heights, horizontal lists, window scrolling, or framework flexibility. A full data grid, such as AG Grid, is better when you need sorting, filtering, editing, column resizing and export out of the box. The trade-off is bundle size and how much of the grid you need.

## 143: Scenario: a product listing needs filters, infinite scroll and back navigation. How do you design it?

Keep filters and the sort order in the URL, so they can be shared and restored. Load pages with a cursor from the server, and cache them with a query key that includes the filters. Use a sentinel or a load more button, with a fallback for screen readers. Save the scroll position in session storage when the user opens a product, and restore it on back navigation. Give each product a normal URL and link to it, so crawlers can reach the detail pages.

## 144: Scenario: a feed janks at 10,000 items. How do you diagnose it?

Start by measuring. Check whether the list is virtualized at all, and count the DOM nodes. Look at the React Profiler for components that re-render on every scroll or on every state change. Check the performance panel for layout and style work, and look for forced reflows caused by reading layout in a loop. Then fix the largest cause first: usually a missing virtualizer, large rows, or a parent that re-renders all rows.

## 145: Scenario: a server returns 50,000 items with rows of unknown height. How do you plan it?

Ask the API to return a height hint for each item, or use the content type to estimate height. Use a variable size virtualizer with those estimates, then measure rows as they render. Load pages of items with a cursor, and keep the total count from the server to size the scroll bar. Test with real data, because the scroll bar jumps are the main risk.

## 146: How do you handle a row whose height changes after a user action?

Expanding text or opening a detail panel changes a row's height in place. Call the virtualizer's measurement again for that row, or let the ResizeObserver pick up the change. Keep the expanded row in view by scrolling to its index with `align: 'start'` if needed. Animate the height only if the measurement is still correct at each step.

## 147: How do you keep a selected row mounted when it scrolls out of view?

A row that leaves the render range is unmounted, and its local state is lost. Keep selection in a store outside the row, so it survives unmounting. For a row that must stay in the DOM, such as a drag source or an open editor, include its index in the rendered range using `rangeExtractor`. Test that the row keeps its state after a scroll away and back.

## 148: How do you prevent layout shift when skeleton rows are replaced by real rows?

Make skeleton rows the same height as the real rows. Give the skeleton the same estimated size, and use the same padding and line heights. If the real rows are taller, the list jumps when they render. Measure the real rows once and compare the skeleton height with a snapshot, or reserve space with `min-height` on the row wrapper.

## 149: How do you design the API contract so the client can virtualize without knowing the total count?

Return a `nextCursor` or `hasMore` flag with each page, and an optional `total` when the server can compute it cheaply. The client can show a scroll bar based on the loaded count and a loader row, and update it as pages arrive. Document the sort order and the cursor format. Keep the response shape the same for every page, so the client code stays simple.

## 150: How do you roll out a virtualization change safely?

Put the change behind a feature flag, and compare the new and old list on the same data. Watch error rates, scroll performance and the number of rendered rows in production. Check keyboard, screen reader and find-in-page behavior, and test scroll restoration and back navigation. Roll out to a small share of users first, then increase the share once the metrics are stable.
