# TanStack Virtual Interview Questions and Answers

_Last updated: December 6, 2026_

This file has 120 questions and answers about TanStack Virtual: 40 easy, 40 moderate and 40 advanced. The answers cover the 3.x releases of `@tanstack/react-virtual` and `@tanstack/virtual-core` as published on npm in December 2026. Code examples use the React adapter.

## Table of Contents

- [Easy Questions (1-40)](#easy-questions-1-40)
- [Moderate Questions (41-80)](#moderate-questions-41-80)
- [Advanced Questions (81-120)](#advanced-questions-81-120)

### Easy Questions (1-40)

- [1: What is TanStack Virtual?](#1-what-is-tanstack-virtual)
- [2: What problem does list virtualization solve?](#2-what-problem-does-list-virtualization-solve)
- [3: Which frameworks does TanStack Virtual support?](#3-which-frameworks-does-tanstack-virtual-support)
- [4: What packages make up TanStack Virtual?](#4-what-packages-make-up-tanstack-virtual)
- [5: How do you install TanStack Virtual for React?](#5-how-do-you-install-tanstack-virtual-for-react)
- [6: What does "headless" mean for TanStack Virtual?](#6-what-does-headless-mean-for-tanstack-virtual)
- [7: What is the Virtualizer?](#7-what-is-the-virtualizer)
- [8: What does useVirtualizer return?](#8-what-does-usevirtualizer-return)
- [9: Which options does useVirtualizer require?](#9-which-options-does-usevirtualizer-require)
- [10: What does the count option do?](#10-what-does-the-count-option-do)
- [11: Why does getScrollElement return a function?](#11-why-does-getscrollelement-return-a-function)
- [12: What does estimateSize do?](#12-what-does-estimatesize-do)
- [13: Why does the scroll container need a fixed height?](#13-why-does-the-scroll-container-need-a-fixed-height)
- [14: What does getVirtualItems return?](#14-what-does-getvirtualitems-return)
- [15: Which fields does a virtual item have?](#15-which-fields-does-a-virtual-item-have)
- [16: What does getTotalSize return?](#16-what-does-gettotalsize-return)
- [17: How do you place each rendered item?](#17-how-do-you-place-each-rendered-item)
- [18: What is overscan?](#18-what-is-overscan)
- [19: Why would you raise the overscan value?](#19-why-would-you-raise-the-overscan-value)
- [20: What key does an item use by default?](#20-what-key-does-an-item-use-by-default)
- [21: How do you give items stable keys?](#21-how-do-you-give-items-stable-keys)
- [22: What does the horizontal option do?](#22-what-does-the-horizontal-option-do)
- [23: How do you virtualize a grid?](#23-how-do-you-virtualize-a-grid)
- [24: When do you use useWindowVirtualizer?](#24-when-do-you-use-usewindowvirtualizer)
- [25: How does useWindowVirtualizer differ from useVirtualizer?](#25-how-does-usewindowvirtualizer-differ-from-usevirtualizer)
- [26: What does measureElement do?](#26-what-does-measureelement-do)
- [27: Why does measureElement need data-index?](#27-why-does-measureelement-need-data-index)
- [28: What is the difference between fixed and dynamic item sizes?](#28-what-is-the-difference-between-fixed-and-dynamic-item-sizes)
- [29: What does the gap option do?](#29-what-does-the-gap-option-do)
- [30: What is scrollMargin used for?](#30-what-is-scrollmargin-used-for)
- [31: How do you scroll to a specific item?](#31-how-do-you-scroll-to-a-specific-item)
- [32: How do you scroll to a specific pixel offset?](#32-how-do-you-scroll-to-a-specific-pixel-offset)
- [33: Why does the virtualizer keep the DOM small?](#33-why-does-the-virtualizer-keep-the-dom-small)
- [34: What is the basic markup structure of a virtual list?](#34-what-is-the-basic-markup-structure-of-a-virtual-list)
- [35: Is TanStack Virtual a UI component library?](#35-is-tanstack-virtual-a-ui-component-library)
- [36: How does TanStack Virtual relate to the other TanStack libraries?](#36-how-does-tanstack-virtual-relate-to-the-other-tanstack-libraries)
- [37: What happens when the count option changes?](#37-what-happens-when-the-count-option-changes)
- [38: Where should you create the scroll container ref?](#38-where-should-you-create-the-scroll-container-ref)
- [39: How do you read the current scroll position?](#39-how-do-you-read-the-current-scroll-position)
- [40: What is the difference between the item index and the item key?](#40-what-is-the-difference-between-the-item-index-and-the-item-key)

### Moderate Questions (41-80)

- [41: How do you handle items with different heights?](#41-how-do-you-handle-items-with-different-heights)
- [42: Why does estimateSize still matter when items are measured?](#42-why-does-estimatesize-still-matter-when-items-are-measured)
- [43: What causes the scrollbar to jump while scrolling?](#43-what-causes-the-scrollbar-to-jump-while-scrolling)
- [44: How can you improve the estimate for variable rows?](#44-how-can-you-improve-the-estimate-for-variable-rows)
- [45: How do you scroll to the bottom of the list?](#45-how-do-you-scroll-to-the-bottom-of-the-list)
- [46: How do you check whether the user is near the end?](#46-how-do-you-check-whether-the-user-is-near-the-end)
- [47: How do you build infinite scrolling with TanStack Virtual?](#47-how-do-you-build-infinite-scrolling-with-tanstack-virtual)
- [48: What options does scrollToIndex accept?](#48-what-options-does-scrolltoindex-accept)
- [49: What does scrollBy do?](#49-what-does-scrollby-do)
- [50: When do you call measure?](#50-when-do-you-call-measure)
- [51: What does resizeItem do?](#51-what-does-resizeitem-do)
- [52: How can you use isScrolling in the UI?](#52-how-can-you-use-isscrolling-in-the-ui)
- [53: What does the onChange option do?](#53-what-does-the-onchange-option-do)
- [54: What does rangeExtractor do?](#54-what-does-rangeextractor-do)
- [55: Why should keys follow the data and not the position?](#55-why-should-keys-follow-the-data-and-not-the-position)
- [56: What do paddingStart and paddingEnd do?](#56-what-do-paddingstart-and-paddingend-do)
- [57: What is the difference between paddingStart and scrollPaddingStart?](#57-what-is-the-difference-between-paddingstart-and-scrollpaddingstart)
- [58: What does the lanes option do?](#58-what-does-the-lanes-option-do)
- [59: What does useFlushSync do?](#59-what-does-useflushsync-do)
- [60: What is directDomUpdates for?](#60-what-is-directdomupdates-for)
- [61: What are the rules for directDomUpdates?](#61-what-are-the-rules-for-directdomupdates)
- [62: What is the difference between the transform and position modes?](#62-what-is-the-difference-between-the-transform-and-position-modes)
- [63: What is initialOffset for?](#63-what-is-initialoffset-for)
- [64: What is initialRect for?](#64-what-is-initialrect-for)
- [65: How do you test a virtualized list in Jest or Vitest?](#65-how-do-you-test-a-virtualized-list-in-jest-or-vitest)
- [66: What does the debug option do?](#66-what-does-the-debug-option-do)
- [67: What is a common mistake with scroll containers?](#67-what-is-a-common-mistake-with-scroll-containers)
- [68: Why is a big overscan value a problem?](#68-why-is-a-big-overscan-value-a-problem)
- [69: How do you combine TanStack Virtual with TanStack Table?](#69-how-do-you-combine-tanstack-virtual-with-tanstack-table)
- [70: How do you combine TanStack Virtual with paged data?](#70-how-do-you-combine-tanstack-virtual-with-paged-data)
- [71: How do screen readers handle virtualized lists?](#71-how-do-screen-readers-handle-virtualized-lists)
- [72: What happens to keyboard focus when a row unmounts?](#72-what-happens-to-keyboard-focus-when-a-row-unmounts)
- [73: How do you handle content that loads after first render?](#73-how-do-you-handle-content-that-loads-after-first-render)
- [74: How does followOnAppend help in chat views?](#74-how-does-followonappend-help-in-chat-views)
- [75: What does isScrollingResetDelay control?](#75-what-does-isscrollingresetdelay-control)
- [76: What does useScrollendEvent do?](#76-what-does-usescrollendevent-do)
- [77: How do you keep row components fast?](#77-how-do-you-keep-row-components-fast)
- [78: How do you put a virtualized list inside a modal?](#78-how-do-you-put-a-virtualized-list-inside-a-modal)
- [79: How does a virtualized table keep its header visible?](#79-how-does-a-virtualized-table-keep-its-header-visible)
- [80: How do you decide whether to virtualize a list at all?](#80-how-do-you-decide-whether-to-virtualize-a-list-at-all)

### Advanced Questions (81-120)

- [81: How does the virtualizer find the visible range?](#81-how-does-the-virtualizer-find-the-visible-range)
- [82: What does useCachedMeasurements do?](#82-what-does-usecachedmeasurements-do)
- [83: What is initialMeasurementsCache for?](#83-what-is-initialmeasurementscache-for)
- [84: What are observeElementRect and observeElementOffset?](#84-what-are-observeelementrect-and-observeelementoffset)
- [85: What is scrollToFn for?](#85-what-is-scrolltofn-for)
- [86: What does useAnimationFrameWithResizeObserver change?](#86-what-does-useanimationframewithresizeobserver-change)
- [87: How does anchorTo help with live feeds?](#87-how-does-anchorto-help-with-live-feeds)
- [88: How do you keep the scroll position stable when items above the viewport change size?](#88-how-do-you-keep-the-scroll-position-stable-when-items-above-the-viewport-change-size)
- [89: What is the rendering cost of a virtualized list?](#89-what-is-the-rendering-cost-of-a-virtualized-list)
- [90: Why is the estimate-first design a trade-off?](#90-why-is-the-estimate-first-design-a-trade-off)
- [91: How do you handle server-side rendering?](#91-how-do-you-handle-server-side-rendering)
- [92: What causes hydration mismatches in virtual lists?](#92-what-causes-hydration-mismatches-in-virtual-lists)
- [93: What trade-offs come with useFlushSync?](#93-what-trade-offs-come-with-useflushsync)
- [94: How do directDomUpdates and React state work together?](#94-how-do-directdomupdates-and-react-state-work-together)
- [95: How do lanes work with measurement?](#95-how-do-lanes-work-with-measurement)
- [96: How would you build a virtualized grid with sticky column headers and row headers?](#96-how-would-you-build-a-virtualized-grid-with-sticky-column-headers-and-row-headers)
- [97: How do you keep the scroll position when older items are prepended to a chat?](#97-how-do-you-keep-the-scroll-position-when-older-items-are-prepended-to-a-chat)
- [98: How do you restore scroll position when a user returns to a list?](#98-how-do-you-restore-scroll-position-when-a-user-returns-to-a-list)
- [99: How do you prevent duplicate fetches in infinite scrolling?](#99-how-do-you-prevent-duplicate-fetches-in-infinite-scrolling)
- [100: How do you deep link to an item in a long list?](#100-how-do-you-deep-link-to-an-item-in-a-long-list)
- [101: How do you reorder items with drag and drop?](#101-how-do-you-reorder-items-with-drag-and-drop)
- [102: How do you animate items in a virtualized list?](#102-how-do-you-animate-items-in-a-virtualized-list)
- [103: How do sticky elements interact with transform positioning?](#103-how-do-sticky-elements-interact-with-transform-positioning)
- [104: How does TanStack Virtual compare with react-window?](#104-how-does-tanstack-virtual-compare-with-react-window)
- [105: How does TanStack Virtual compare with react-virtuoso?](#105-how-does-tanstack-virtual-compare-with-react-virtuoso)
- [106: How do you test virtualized rows in a component test?](#106-how-do-you-test-virtualized-rows-in-a-component-test)
- [107: How do you measure performance problems in a virtual list?](#107-how-do-you-measure-performance-problems-in-a-virtual-list)
- [108: What breaks when the scroll container is inside a flex layout?](#108-what-breaks-when-the-scroll-container-is-inside-a-flex-layout)
- [109: How do you handle a resizing window?](#109-how-do-you-handle-a-resizing-window)
- [110: How do you clean up when the component unmounts?](#110-how-do-you-clean-up-when-the-component-unmounts)
- [111: Why is TanStack Virtual headless?](#111-why-is-tanstack-virtual-headless)
- [112: When is virtualization the wrong choice?](#112-when-is-virtualization-the-wrong-choice)
- [113: How do you make a virtualized grid accessible?](#113-how-do-you-make-a-virtualized-grid-accessible)
- [114: How do you tune overscan for a real app?](#114-how-do-you-tune-overscan-for-a-real-app)
- [115: How do you handle a list whose rows load their own data?](#115-how-do-you-handle-a-list-whose-rows-load-their-own-data)
- [116: How does the window virtualizer handle content above the list?](#116-how-does-the-window-virtualizer-handle-content-above-the-list)
- [117: What is the risk of changing options after mount?](#117-what-is-the-risk-of-changing-options-after-mount)
- [118: How do you debug a list that jumps while scrolling?](#118-how-do-you-debug-a-list-that-jumps-while-scrolling)
- [119: What should you check when items near the end of the list are blank?](#119-what-should-you-check-when-items-near-the-end-of-the-list-are-blank)
- [120: How would you review a teammate's virtualized list before it ships?](#120-how-would-you-review-a-teammates-virtualized-list-before-it-ships)

---

# Easy Questions (1-40)

## 1: What is TanStack Virtual?

TanStack Virtual is a small library for rendering large lists and grids. It only renders the items that are visible on screen, plus a few extra items above and below. The rest of the list exists only as numbers in memory. This keeps the DOM small even when the data has tens of thousands of rows.

## 2: What problem does list virtualization solve?

Rendering 10,000 rows at once creates 10,000 DOM nodes. The browser has to lay them out, paint them and keep them in memory. Scrolling gets slow and the page can freeze. Virtualization keeps the number of DOM nodes close to the number of rows that fit on screen.

## 3: Which frameworks does TanStack Virtual support?

The project ships adapters for React, Vue, Svelte, Solid, Lit and Angular. All of them sit on top of the same framework-agnostic core. The React adapter is the one most teams use, and the code examples in this file use it.

## 4: What packages make up TanStack Virtual?

The core package is `@tanstack/virtual-core`. It holds the `Virtualizer` class and the logic for offsets, sizes and scrolling. The React adapter is `@tanstack/react-virtual`. It wraps the core with hooks. The adapter depends on the core, so you usually only install the adapter.

## 5: How do you install TanStack Virtual for React?

Install the adapter with your package manager. The core comes in as a dependency.

```bash
npm install @tanstack/react-virtual
```

## 6: What does "headless" mean for TanStack Virtual?

Headless means the library renders no markup and no styles. It only computes which items are visible and where they should sit. You write the list markup, the CSS and the row components yourself. This makes it easy to fit into any design system.

## 7: What is the Virtualizer?

The Virtualizer is the object that does the work. It knows the number of items, the size of each item, the scroll position and the size of the scroll container. From those values it returns the list of items to render. In React you get it from `useVirtualizer`.

## 8: What does useVirtualizer return?

It returns a `Virtualizer` instance. You call methods on it, such as `getVirtualItems()` and `getTotalSize()`, and read properties such as `scrollOffset`. It keeps itself in sync with the scroll container, so you do not need to subscribe to scroll events yourself.

## 9: Which options does useVirtualizer require?

Three options are required: `count`, `getScrollElement` and `estimateSize`. Everything else is optional. Without these three, the virtualizer cannot know how many items exist, where to read the scroll position from, or how tall each item is.

## 10: What does the count option do?

`count` is the total number of items in the list. The virtualizer uses it to compute the total height and to decide which indexes can be visible. When your data changes length, update `count` to match. Pass `data.length` for a plain array.

## 11: Why does getScrollElement return a function?

The scroll element is a DOM node that React has not created yet when the hook runs. A function lets the virtualizer read the ref later, when it needs the element. A typical value is `() => parentRef.current`, where `parentRef` is a `useRef` attached to the scroll container.

## 12: What does estimateSize do?

`estimateSize` takes an item index and returns a guessed size in pixels. The virtualizer uses it to place items before they have been measured. For fixed rows, the value is exact. For variable rows, it is a starting guess that gets corrected as real measurements arrive.

## 13: Why does the scroll container need a fixed height?

The scroll container has to be a box with a limited height and `overflow: auto` or `overflow: scroll`. Without a limit, the container grows to fit all items and there is nothing to scroll. The virtualizer reads the container size to decide how many items fit.

## 14: What does getVirtualItems return?

It returns an array of the items that should be rendered right now. Each entry describes one item. You map over this array in your JSX and render a row for each entry.

## 15: Which fields does a virtual item have?

Each virtual item has `key`, `index`, `start` and `size`. The `index` is the position in your data. The `start` is the offset from the top of the list in pixels. The `size` is the height of the item in pixels. The `key` is a stable identifier for React's reconciliation.

## 16: What does getTotalSize return?

It returns the total height of all items added together, in pixels. Set this value as the height of an inner wrapper. The wrapper gives the scroll container the right scrollbar size, even though most items are not in the DOM.

## 17: How do you place each rendered item?

Give each item `position: absolute`, then move it with `transform: translateY(...)` using `virtualItem.start`. The wrapper needs `position: relative`. Here is a basic example.

```tsx
import { useRef } from "react";
import { useVirtualizer } from "@tanstack/react-virtual";

export function FixedList({ items }: { items: string[] }) {
  const parentRef = useRef<HTMLDivElement>(null);

  const virtualizer = useVirtualizer({
    count: items.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 35,
    overscan: 5,
  });

  return (
    <div ref={parentRef} style={{ height: 400, overflow: "auto" }}>
      <div style={{ height: virtualizer.getTotalSize(), position: "relative" }}>
        {virtualizer.getVirtualItems().map((virtualItem) => (
          <div
            key={virtualItem.key}
            style={{
              position: "absolute",
              top: 0,
              left: 0,
              width: "100%",
              height: virtualItem.size,
              transform: `translateY(${virtualItem.start}px)`,
            }}
          >
            {items[virtualItem.index]}
          </div>
        ))}
      </div>
    </div>
  );
}
```

## 18: What is overscan?

Overscan is the number of extra items rendered above and below the visible area. It hides blank gaps when the user scrolls fast. The default value is 1. Higher values render more DOM nodes, so raise it only when you see flashes of empty space.

## 19: Why would you raise the overscan value?

Fast scrolling can outrun the rendering. A bigger overscan keeps a few rows ready off screen, so the user does not see empty space for a moment. Keep the value small. Each extra item costs a DOM node and a React render.

## 20: What key does an item use by default?

By default, the item key is its index. That works when the list only changes at the end. When items are added, removed or reordered in the middle, index keys make React reuse the wrong component instances.

## 21: How do you give items stable keys?

Pass a `getItemKey` option. It takes an index and returns a value that identifies the item, usually a database id. Stable keys keep row state, such as focus or input text, attached to the right data when the list changes.

```tsx
const virtualizer = useVirtualizer({
  count: items.length,
  getScrollElement: () => parentRef.current,
  estimateSize: () => 35,
  getItemKey: (index) => items[index].id,
});
```

## 22: What does the horizontal option do?

Setting `horizontal: true` makes the virtualizer work on the x axis. Items are placed left to right instead of top to bottom. The scroll container then needs a fixed width and `overflow: auto`.

## 23: How do you virtualize a grid?

A grid needs two directions. The usual approach is one vertical virtualizer for the rows and one horizontal virtualizer for the columns inside each visible row. Each cell is placed with the row's `start` and the column's `start`.

## 24: When do you use useWindowVirtualizer?

Use `useWindowVirtualizer` when the whole page scrolls instead of a box inside the page. It uses `window` as the scroll element, so you do not pass `getScrollElement`. This suits feeds and long article lists that use the page scrollbar.

## 25: How does useWindowVirtualizer differ from useVirtualizer?

The main difference is the scroll element. `useWindowVirtualizer` fixes it to `window`, so `getScrollElement` is not an option you need to supply. The rest of the API, such as `count`, `estimateSize` and `getVirtualItems`, works the same way.

## 26: What does measureElement do?

`measureElement` tells the virtualizer the real size of a rendered item. You attach it as a `ref` to each item. The virtualizer reads the size, stores it, and updates the layout. Without it, the virtualizer keeps using the estimate from `estimateSize`.

## 27: Why does measureElement need data-index?

The virtualizer reads the item's index from a `data-index` attribute on the element. Without the attribute, it cannot match a measured size to the right item. The attribute name is set by the `indexAttribute` option, which defaults to `data-index`.

## 28: What is the difference between fixed and dynamic item sizes?

Fixed items all have the same height, so `estimateSize` returns the exact value and no measuring is needed. Dynamic items vary in height, such as chat messages or cards with text. For dynamic items, you attach `measureElement` so the virtualizer can learn the real sizes.

## 29: What does the gap option do?

`gap` adds space between items in pixels. The virtualizer includes it in the offsets and in `getTotalSize`, so the spacing stays part of the calculated layout.

## 30: What is scrollMargin used for?

`scrollMargin` is the distance, in pixels, from the top of the scroll element to the start of the virtualized list. Use it when other content sits above the list inside the same scroll area. Without it, the offsets are off by that amount. The item positions include the margin, so the rows line up with the list where it actually starts.

## 31: How do you scroll to a specific item?

Call `virtualizer.scrollToIndex(index)`. The method scrolls the container until the item is in view. It takes an optional second argument with more settings. You can call it from an event handler or from an effect.

## 32: How do you scroll to a specific pixel offset?

Call `virtualizer.scrollToOffset(offset)`. The offset is in pixels from the start of the list. Use it when you know the position but not the index, for example when restoring a saved scroll position.

## 33: Why does the virtualizer keep the DOM small?

Only the items returned by `getVirtualItems()` become DOM nodes. When the user scrolls, items leave the visible range and React unmounts them. New items enter and mount. The rest of the list stays as numbers, so memory use and layout cost stay flat as the list grows.

## 34: What is the basic markup structure of a virtual list?

There are three layers. The outer element is the scroll container with a fixed height and `overflow: auto`. The inner element has `position: relative` and a height from `getTotalSize()`. Each rendered row inside it is absolutely positioned and moved with `transform`.

## 35: Is TanStack Virtual a UI component library?

No. It does not export a list component or any styles. It exports hooks and a core class. You build the markup yourself. This is why it fits into existing component libraries and why the list looks the way your design says.

## 36: How does TanStack Virtual relate to the other TanStack libraries?

It is one of several libraries under the TanStack name. It works alone. It pairs well with TanStack Table for large tables and TanStack Query for paged data, but you can use it in a project that uses neither.

## 37: What happens when the count option changes?

The virtualizer uses the new count on the next render. Items past the new end are no longer returned. The total size updates to match. If you append data, the new items show up as the user scrolls to them.

## 38: Where should you create the scroll container ref?

Create it with `useRef<HTMLDivElement>(null)` in the same component that calls `useVirtualizer`. Attach it to the element that scrolls. Pass it to `getScrollElement` as a function that returns `ref.current`.

## 39: How do you read the current scroll position?

Read the `scrollOffset` property on the virtualizer instance. It holds the current offset in pixels. You can also read `isScrolling` to know whether the user is scrolling at this moment. Both are useful for saving state or changing the UI while scrolling.

## 40: What is the difference between the item index and the item key?

The index is the item's position in your data, from 0 to `count - 1`. The key is an identifier that React uses to track the component. A key can be any stable value, such as an id. The index can change when items move, but a good key does not.

# Moderate Questions (41-80)

## 41: How do you handle items with different heights?

Attach `measureElement` to each rendered item as its `ref`, and add a `data-index` attribute with `virtualItem.index`. The virtualizer measures each item after it renders and updates the offsets. Do not set a fixed height on the item, or the measurement will not reflect the content.

```tsx
{
  virtualizer.getVirtualItems().map((virtualItem) => (
    <div
      key={virtualItem.key}
      data-index={virtualItem.index}
      ref={virtualizer.measureElement}
      style={{
        position: "absolute",
        top: 0,
        left: 0,
        width: "100%",
        transform: `translateY(${virtualItem.start}px)`,
      }}
    >
      {rows[virtualItem.index].text}
    </div>
  ));
}
```

## 42: Why does estimateSize still matter when items are measured?

The estimate is used before an item is measured. It sets the total height and the initial offsets. If the estimate is far from reality, the scrollbar will jump as items are measured. A good average height makes the scrollbar feel steady.

## 43: What causes the scrollbar to jump while scrolling?

The usual cause is a poor estimate. When the virtualizer measures an item that was estimated too small or too large, every item below it moves. If many items are above the viewport, the scroll position shifts. Use a realistic average in `estimateSize`, and keep the layout of each row predictable.

## 44: How can you improve the estimate for variable rows?

Measure a sample of your data and use the average height. For text, you can estimate from the character count and the column width. For images, estimate from the known aspect ratio if the size is in your data. The closer the estimate, the fewer jumps when real sizes arrive.

## 45: How do you scroll to the bottom of the list?

Call `virtualizer.scrollToEnd()`. It moves the scroll position to the end of the list. This is the method to use in a chat view or a log viewer after new items arrive.

## 46: How do you check whether the user is near the end?

Use `virtualizer.isAtEnd(threshold)` to check whether the scroll position is at the end, within a pixel threshold. `getDistanceFromEnd()` returns the exact distance in pixels. Use these to decide whether to auto-scroll when a new message arrives.

## 47: How do you build infinite scrolling with TanStack Virtual?

Watch the last rendered index. When it gets close to the end of the loaded data, fetch the next page. Guard the fetch so it does not run twice. Here is a version that uses TanStack Query's infinite query fields.

```tsx
import { useEffect } from "react";

const lastIndex = virtualizer.getVirtualItems().at(-1)?.index;

useEffect(() => {
  if (lastIndex === undefined) return;
  const nearEnd = lastIndex >= items.length - 10;
  if (nearEnd && hasNextPage && !isFetchingNextPage) {
    fetchNextPage();
  }
}, [lastIndex, items.length, hasNextPage, isFetchingNextPage, fetchNextPage]);
```

## 48: What options does scrollToIndex accept?

`scrollToIndex` takes the index as its first argument. The optional second argument is an options object that controls how the scroll happens. Check the current API reference for the exact fields before you rely on them in production code.

## 49: What does scrollBy do?

`scrollBy(delta, options?)` moves the scroll position by a number of pixels, relative to the current position. Use it for keyboard paging, such as moving one screen down with the Page Down key.

## 50: When do you call measure?

Call `virtualizer.measure()` when you know every cached size is out of date. Examples are a font change, a theme change that alters row height, or a resize that rewraps text. It clears the cached sizes so the virtualizer measures again on the next render.

## 51: What does resizeItem do?

`resizeItem(index, size)` sets the size of one item by hand. Use it when you know the size of an item without rendering it, for example when a row expands after a user action. It changes the layout the same way a measurement would.

## 52: How can you use isScrolling in the UI?

`isScrolling` is a boolean on the virtualizer instance. It is `true` while the list is moving. Use it to show a lighter placeholder, skip expensive work, or hide a tooltip during a fast scroll. Pair it with the `isScrollingResetDelay` option when you need a steady value.

## 53: What does the onChange option do?

`onChange` runs when the virtualizer's state changes. It receives the instance and a `sync` flag. Use it to react to scroll changes outside React, for example to save the scroll position. Keep the work inside it small, because it runs on every change.

## 54: What does rangeExtractor do?

`rangeExtractor` takes the visible range and returns the list of indexes to render. The default extractor returns the visible indexes plus the overscan. You can replace it to add extra indexes. A common use is keeping a sticky header item rendered even when it is off screen.

## 55: Why should keys follow the data and not the position?

If the keys follow the position, a row that moves to a new place reuses the component of the row that was there before. Its local state, such as a checkbox or an input, then shows the wrong data. Keys tied to the data id keep each component with its own item.

## 56: What do paddingStart and paddingEnd do?

They add empty space at the start and end of the list, in pixels. Use them for a header or footer that sits inside the scroll container. The padding counts toward the total size, so the scrollbar length includes it.

## 57: What is the difference between paddingStart and scrollPaddingStart?

`paddingStart` adds real space to the layout. `scrollPaddingStart` only changes where the virtualizer scrolls to when you call `scrollToIndex`. Use the scroll version when a fixed header covers the top of the container, so the target item does not hide behind it.

## 58: What does the lanes option do?

`lanes` splits the list into several columns that fill independently, similar to a masonry layout. Each item goes into one lane. The `laneAssignmentMode` option decides how lanes are chosen. The value `'estimate'` uses the estimated sizes, and `'measured'` uses the measured sizes.

## 59: What does useFlushSync do?

`useFlushSync` is a hook option, true by default. When it is true, the virtualizer updates React state with `flushSync`, so the rendered items match the scroll position right away. Turning it off lets React batch updates, which can help in heavy lists. Test both settings on your own data.

## 60: What is directDomUpdates for?

`directDomUpdates` lets the virtualizer write positions straight to the DOM during scroll. React does not re-render for each scroll step. It only re-renders when the visible range or the scrolling state changes. This can help very large lists, but it adds rules about how items and the container are styled.

## 61: What are the rules for directDomUpdates?

Items must be `position: absolute`. In transform mode they also need `top: 0` and `left: 0`. Items must not set their own main-axis position. The inner container must use `virtualizer.containerRef` and must not set its own height. Set the option once at mount, because changing it later can leave old inline styles behind.

## 62: What is the difference between the transform and position modes?

The `directDomUpdatesMode` option controls how positions are written. The default `'transform'` mode writes `translate3d`, which is usually smooth for long lists. It creates a stacking context, so fixed-position children can behave differently. The `'position'` mode writes `top` and `left` and needs only `position: absolute`.

## 63: What is initialOffset for?

`initialOffset` sets the scroll position when the list first mounts. It takes a number or a function that receives the instance. Use it to open a list at a saved position, such as returning from a detail page.

## 64: What is initialRect for?

`initialRect` gives the virtualizer a size for the scroll element before it can measure the real one. It helps with server rendering, where no element exists, and with tests that run without layout. Without it, the first render may show no items.

## 65: How do you test a virtualized list in Jest or Vitest?

jsdom does not calculate layout, so the element size is zero and no items render. Pass `initialRect` with a width and height in tests. You can also mock the element's size. This makes the list render a predictable set of items.

## 66: What does the debug option do?

`debug` turns on extra logging from the virtualizer. Use it while you investigate wrong offsets or unexpected item ranges. Turn it off before shipping, because it writes a lot to the console.

## 67: What is a common mistake with scroll containers?

Putting `overflow: auto` on a parent that has no fixed height is the most common one. The container grows with its content, so no scrolling happens and the virtualizer renders everything it thinks is visible. Give the scroll element a height from its own CSS, a flex layout, or the viewport.

## 68: Why is a big overscan value a problem?

Each extra item is a real DOM node and a React component render. A large overscan on a list of complex rows can cost more than the virtualization saves. Measure the frame time with the browser profiler before you raise it.

## 69: How do you combine TanStack Virtual with TanStack Table?

Get the rows from the table model, then pass the row count to the virtualizer. Render only the visible rows from `getVirtualItems()`. Use `row.id` or the table row's id as the key. Sorting and filtering happen in the table, so the virtualizer only sees the final row list.

## 70: How do you combine TanStack Virtual with paged data?

Keep the loaded items in one array and pass its length as `count`. Fetch the next page when the user nears the end, as shown in the infinite scrolling answer. Keep the item keys stable across pages, so the rows already on screen do not remount when a new page arrives.

## 71: How do screen readers handle virtualized lists?

Only the rendered items exist in the DOM, so a screen reader cannot see the full list. Add `aria-setsize` with the total count and `aria-posinset` with the position on each item. Give the scroll container a suitable role, such as `list` with `listitem` children.

## 72: What happens to keyboard focus when a row unmounts?

If the focused row scrolls out of the overscan range, React unmounts it and the focus is lost. Keep the focused index in state. Call `scrollToIndex` for that index and focus the row again when it mounts.

## 73: How do you handle content that loads after first render?

A row can change size after an image or font loads. Call `measure()` after the content settles, or trigger a measurement through the element's `ref` again. Reserve space for images with a width and aspect ratio to limit how often this happens.

## 74: How does followOnAppend help in chat views?

`followOnAppend` keeps the view at the bottom when new items are added, as long as the user is already there. It accepts a boolean or a mode string such as `'smooth'` or `'instant'`. This is the option to use for a chat log instead of writing your own scroll code.

## 75: What does isScrollingResetDelay control?

It sets how long, in milliseconds, the virtualizer waits after the last scroll event before it sets `isScrolling` back to `false`. The default is 150. Raise it if the flag flickers during a slow scroll.

## 76: What does useScrollendEvent do?

When it is `true`, the virtualizer uses the browser's `scrollend` event to know when scrolling has stopped. It is `false` by default. Check browser support for `scrollend` before you turn it on for users on older browsers.

## 77: How do you keep row components fast?

Wrap row components in `React.memo` and pass stable props. Avoid creating new objects or functions inside the map on each render. A row that re-renders for every scroll step costs more than the virtualization saves.

## 78: How do you put a virtualized list inside a modal?

The scroll element is the modal body, so `getScrollElement` returns that element's ref. The modal needs a fixed or max height so the body can scroll. Mount the virtualizer inside the modal component, so it unmounts and cleans up when the modal closes.

## 79: How does a virtualized table keep its header visible?

Keep the header outside the virtualized body or give it sticky positioning inside the same scroll container. If the header is inside the scroll area, use `paddingStart` to make room for it. Set column widths in CSS so the header and rows line up.

## 80: How do you decide whether to virtualize a list at all?

Virtualize when the list is long enough that rendering all rows causes visible lag. Short lists of a few dozen simple rows render faster without the extra logic. Test with the real data and the real row components before you decide.

# Advanced Questions (81-120)

## 81: How does the virtualizer find the visible range?

It keeps an array of item sizes and the offsets they produce. Each item's start is the sum of the sizes before it, plus gaps and padding. When the scroll offset changes, it searches that array for the first and last items that touch the viewport, then adds the overscan. Lookups stay fast even for very long lists.

## 82: What does useCachedMeasurements do?

It is a boolean that is `false` by default. Turn it on only after you measure a real gain on your data. Cached sizes must still match the current content, so pair it with a plan for calling `measure()` when the layout changes.

## 83: What is initialMeasurementsCache for?

It is an array of virtual items with known sizes that the virtualizer starts with. A server or a previous session can supply it, for example to restore layout when the list reopens. It avoids a flash of estimated sizes on the first paint.

## 84: What are observeElementRect and observeElementOffset?

They are hooks into how the virtualizer reads the scroll element. `observeElementRect` reports the element's size. `observeElementOffset` reports the scroll position. The defaults use DOM measurements and scroll events. You override them when the scroll source is not a plain element, for example a custom scroll engine.

## 85: What is scrollToFn for?

`scrollToFn` replaces the function that performs scrolling. The default sets the element's scroll position. A custom function can add smooth scrolling, animation or a different scroll model. It receives the target offset, options with `adjustments` and `behavior`, and the instance.

## 86: What does useAnimationFrameWithResizeObserver change?

It is a boolean that is `false` by default. It changes how the virtualizer schedules its size updates, so the work lines up with animation frames. Measure before and after on your own layout before you keep it on.

## 87: How does anchorTo help with live feeds?

`anchorTo` takes `'start'` or `'end'`. The default `'start'` keeps the top of the view fixed when items change. `'end'` keeps the bottom fixed, which suits a chat log where new messages arrive below and the user reads from the bottom up.

## 88: How do you keep the scroll position stable when items above the viewport change size?

When a measured item above the viewport grows or shrinks, the content below jumps unless the scroll position changes too. The virtualizer exposes `shouldAdjustScrollPositionOnItemSizeChange` on the instance. Assign a function there to decide when a size change should move the scroll position. Keep the logic simple, for example adjusting only for items above the viewport.

## 89: What is the rendering cost of a virtualized list?

The number of rendered items is about the visible count plus twice the overscan. The cost of the virtualizer itself grows with the number of items measured so far. The DOM size stays flat. React work per scroll step depends on how many rows change, so keys and memoization matter most.

## 90: Why is the estimate-first design a trade-off?

It lets the list render without measuring first, which is fast and works with any content. The cost is layout shift when the estimate is wrong. A design that gives every item a known size avoids this, but it limits the content you can show. Pick the approach based on the real data.

## 91: How do you handle server-side rendering?

The server has no element size, so the virtualizer cannot compute the visible range. Pass `initialRect` to render a predictable first set of items. Pass `initialOffset` when the page should open at a certain position. Then the client takes over after hydration.

## 92: What causes hydration mismatches in virtual lists?

If the server renders a different set of items than the client, React reports a mismatch. The cause is usually a size that differs between the server and the browser. Give the server and the client the same `initialRect`, and keep the first render deterministic.

## 93: What trade-offs come with useFlushSync?

With `useFlushSync` on, the rendered rows follow the scroll position in the same frame. That is good for accurate visuals but can block the main thread in heavy lists. With it off, React may batch updates and show a short lag. Choose based on profiling, not on a general rule.

## 94: How do directDomUpdates and React state work together?

With direct DOM updates, the virtualizer writes the positions of visible items during scroll. React only re-renders when the visible range changes. The inner container must use `containerRef`, or the virtualizer cannot size it. This keeps the component tree quiet during fast scrolls.

## 95: How do lanes work with measurement?

With lanes, each item goes into one lane. In `'estimate'` mode, the lane choice uses estimated sizes, so the layout is stable before measuring. In `'measured'` mode, the choice uses real sizes, which packs lanes more evenly but can move items after they are first placed. Pick the mode based on how much movement the design can tolerate.

## 96: How would you build a virtualized grid with sticky column headers and row headers?

Use two virtualizers, one vertical and one horizontal. Render the row header column and the column header row from their own virtual items. Position the body cells with both `start` values. Keep the headers in a separate sticky layer so they stay visible while the body scrolls.

## 97: How do you keep the scroll position when older items are prepended to a chat?

Use stable keys from `getItemKey`, so existing components keep their identity. Then adjust the scroll offset by the height of the new items. The `shouldAdjustScrollPositionOnItemSizeChange` callback and `scrollToIndex` are the tools for this. Without the adjustment, the user sees the view jump to the top.

## 98: How do you restore scroll position when a user returns to a list?

Save `virtualizer.scrollOffset` or the first visible index before the user leaves. When the list mounts again, pass the saved value to `initialOffset`. If the data changed since then, you may need `scrollToIndex` for the saved item instead, because the pixel value may now point to a different row.

## 99: How do you prevent duplicate fetches in infinite scrolling?

Track the in-flight state, such as `isFetchingNextPage` from the query library, and check it before calling the fetch function. Keep the trigger in an effect with the right dependencies. Without the guard, fast scrolling can start several requests for the same page.

## 100: How do you deep link to an item in a long list?

Read the target id from the URL, find its index in the loaded data, and call `scrollToIndex`. If the item is not loaded yet, fetch pages until it is. Do the scroll after the first render, so the virtualizer has the container size.

## 101: How do you reorder items with drag and drop?

Use `getItemKey` with a stable id, so the moved row keeps its component. Reorder the data array, then let the virtualizer update its layout. Measured sizes follow the keys, so a moved dynamic row keeps its height when the key is stable.

## 102: How do you animate items in a virtualized list?

Animate the transform or opacity of rows, not their layout properties. Since the virtualizer sets the position with `transform`, a CSS transition on `transform` will fight with the new offset. Animate an inner element instead, or skip the transition during fast scrolls.

## 103: How do sticky elements interact with transform positioning?

A transform on an item creates a new containing block, so `position: sticky` or `fixed` children may behave differently. This is one reason `directDomUpdatesMode` offers a `'position'` option. Test sticky elements inside rows in the browser you ship to.

## 104: How does TanStack Virtual compare with react-window?

Both virtualize lists. react-window ships list and grid components with fixed-size and variable-size APIs. TanStack Virtual gives you hooks and leaves the markup to you. Choose react-window if you want ready components, and TanStack Virtual if you want full control over markup and styling.

## 105: How does TanStack Virtual compare with react-virtuoso?

react-virtuoso ships ready-made list components with built-in features such as grouping and footers. TanStack Virtual is headless and asks you to build those features yourself. Pick the library based on how much of the UI you want the library to own.

## 106: How do you test virtualized rows in a component test?

Pass `initialRect` so the list has a size. Then query the rendered rows by text or role and check that items outside the visible range are not in the DOM. Also check that `getTotalSize` behaves as expected for the test data.

## 107: How do you measure performance problems in a virtual list?

Use the browser performance panel to find long frames during scroll. In React DevTools, check which rows re-render. Common causes are unstable keys, inline objects passed as props, and a large overscan. Fix the render cost before you change the virtualizer settings.

## 108: What breaks when the scroll container is inside a flex layout?

A flex child can grow past its parent unless it has `min-height: 0` or an explicit height. The container then never overflows and the virtualizer renders every item it thinks is in view. Set the height on the container and check the computed size in the browser.

## 109: How do you handle a resizing window?

The virtualizer watches the scroll element size, so the visible range updates when the container resizes. Items that wrap differently at a new width change size. Call `measure()` after a width change if the rows do not update on their own, or use a resize hook to trigger it.

## 110: How do you clean up when the component unmounts?

The hook removes its listeners and observers when the component unmounts. Do not call `measure` or `scrollToIndex` after unmount, because the element is gone. Check the ref before you use it in your own effects.

## 111: Why is TanStack Virtual headless?

A headless design means the library does not decide how the list looks. Every app has its own components and styles, and a headless library fits all of them. The trade-off is more work for the team, because markup, focus handling and accessibility are the team's job.

## 112: When is virtualization the wrong choice?

Pagination is often better when users want to jump to a page or print the list. Virtualized lists are harder to search with the browser's find feature, because off-screen rows are not in the DOM. Also avoid it for lists small enough to render in full.

## 113: How do you make a virtualized grid accessible?

Use `role="grid"` on the container, `role="row"` on each row and `role="gridcell"` on each cell. Add `aria-rowcount` and `aria-colcount` with the full sizes, and set `aria-rowindex` and `aria-colindex` on rendered cells. Support arrow key navigation and keep one cell focusable at a time.

## 114: How do you tune overscan for a real app?

Start with the default and measure. Raise it only when fast scrolls show empty areas. Lower it when frames are slow and the rows are expensive. The right value depends on the row cost, the scroll speed and the device.

## 115: How do you handle a list whose rows load their own data?

Keep the row size stable while data loads, using a placeholder with the same height. If the row size changes after load, call `measure()` or let `measureElement` pick up the change. Avoid fetching for every row at once, because a fast scroll can start many requests.

## 116: How does the window virtualizer handle content above the list?

Content above the list sits in the page, so the window's scroll offset includes it. Measure the list's offset from the top of the page and pass it as `scrollMargin`. Without it, the first rows render too late or too early.

## 117: What is the risk of changing options after mount?

Options such as `horizontal`, `directDomUpdates` and `lanes` change the layout model. Changing them at runtime can leave old styles or measurements in place. Set these options at mount, or remount the component with a `key` when the mode changes.

## 118: How do you debug a list that jumps while scrolling?

Start with the estimate. Turn on the `debug` option to see what the virtualizer reports, then compare the sizes with what `estimateSize` returns. Check whether keys change between renders, whether images load without reserved space, and whether rows change height after mount. Fix the largest source of drift first.

## 119: What should you check when items near the end of the list are blank?

Check that `count` matches the data length. Check that the scroll element has the height you expect. Check whether `getTotalSize` is correct. If the data loads late, make sure the list renders the loaded rows and does not stop at an old count.

## 120: How would you review a teammate's virtualized list before it ships?

Check the required options, the scroll container height and the key strategy. Confirm that `measureElement` and `data-index` are present for dynamic rows. Test with the largest data set and the slowest device you support. Make sure the scroll position survives navigation and data updates, and that the list is usable with a keyboard and a screen reader.
