# CSS Grid and Flexbox Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about CSS Grid and Flexbox: 50 easy, 50 moderate and 50 advanced. The answers target modern browsers and the current CSS specs. Where a feature is still new or only partly supported (subgrid, Grid Lanes), the answer says so.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is the difference between CSS Grid and Flexbox?](#1-what-is-the-difference-between-css-grid-and-flexbox)
- [2: How do you turn an element into a flex container?](#2-how-do-you-turn-an-element-into-a-flex-container)
- [3: How do you turn an element into a grid container?](#3-how-do-you-turn-an-element-into-a-grid-container)
- [4: What is the default flex direction?](#4-what-is-the-default-flex-direction)
- [5: What does justify-content do in a flex container?](#5-what-does-justify-content-do-in-a-flex-container)
- [6: What does align-items do in a flex container?](#6-what-does-align-items-do-in-a-flex-container)
- [7: What is the difference between justify-content and align-content?](#7-what-is-the-difference-between-justify-content-and-align-content)
- [8: What does flex-wrap do?](#8-what-does-flex-wrap-do)
- [9: What does flex-grow do?](#9-what-does-flex-grow-do)
- [10: What does flex-shrink do?](#10-what-does-flex-shrink-do)
- [11: What does flex-basis do?](#11-what-does-flex-basis-do)
- [12: What is the flex shorthand, and what are its default values?](#12-what-is-the-flex-shorthand-and-what-are-its-default-values)
- [13: What does the order property do in flexbox?](#13-what-does-the-order-property-do-in-flexbox)
- [14: Does order change the tab order for keyboard users?](#14-does-order-change-the-tab-order-for-keyboard-users)
- [15: What does gap do in Flexbox?](#15-what-does-gap-do-in-flexbox)
- [16: What is the difference between gap, row-gap and column-gap?](#16-what-is-the-difference-between-gap-row-gap-and-column-gap)
- [17: How do you center a single child both horizontally and vertically with Flexbox?](#17-how-do-you-center-a-single-child-both-horizontally-and-vertically-with-flexbox)
- [18: How do you center an item with CSS Grid?](#18-how-do-you-center-an-item-with-css-grid)
- [19: What does grid-template-columns do?](#19-what-does-grid-template-columns-do)
- [20: What does the fr unit mean?](#20-what-does-the-fr-unit-mean)
- [21: What is grid-template-rows?](#21-what-is-grid-template-rows)
- [22: What does the repeat() function do?](#22-what-does-the-repeat-function-do)
- [23: What is a grid line?](#23-what-is-a-grid-line)
- [24: How do you make a grid item span two columns?](#24-how-do-you-make-a-grid-item-span-two-columns)
- [25: What is the gap in CSS Grid, and what is its default?](#25-what-is-the-gap-in-css-grid-and-what-is-its-default)
- [26: What is the difference between auto-placement and manual placement in Grid?](#26-what-is-the-difference-between-auto-placement-and-manual-placement-in-grid)
- [27: What does grid-column-start and grid-row-end mean?](#27-what-does-grid-column-start-and-grid-row-end-mean)
- [28: What is grid-template-areas?](#28-what-is-grid-template-areas)
- [29: What does grid-area do?](#29-what-does-grid-area-do)
- [30: What is an implicit grid track?](#30-what-is-an-implicit-grid-track)
- [31: What does grid-auto-flow do?](#31-what-does-grid-auto-flow-do)
- [32: What does the minmax() function do?](#32-what-does-the-minmax-function-do)
- [33: What is the auto keyword in a grid track?](#33-what-is-the-auto-keyword-in-a-grid-track)
- [34: What does justify-items do in a grid container?](#34-what-does-justify-items-do-in-a-grid-container)
- [35: What is the difference between justify-content and justify-items in Grid?](#35-what-is-the-difference-between-justify-content-and-justify-items-in-grid)
- [36: What does place-content do?](#36-what-does-place-content-do)
- [37: What does the align-self property do?](#37-what-does-the-align-self-property-do)
- [38: What is the difference between auto-fill and auto-fit?](#38-what-is-the-difference-between-auto-fill-and-auto-fit)
- [39: When would you use a responsive grid with no media queries?](#39-when-would-you-use-a-responsive-grid-with-no-media-queries)
- [40: What does the fit-content() function do?](#40-what-does-the-fit-content-function-do)
- [41: What does min-width: auto do to a flex item?](#41-what-does-min-width-auto-do-to-a-flex-item)
- [42: How do you make a flex item push to the far end of the container?](#42-how-do-you-make-a-flex-item-push-to-the-far-end-of-the-container)
- [43: What is the initial value of the align-items property in Grid and Flexbox?](#43-what-is-the-initial-value-of-the-align-items-property-in-grid-and-flexbox)
- [44: Does display: flex on a parent change how its children are displayed?](#44-does-display-flex-on-a-parent-change-how-its-children-are-displayed)
- [45: What is the difference between display: flex and display: inline-flex?](#45-what-is-the-difference-between-display-flex-and-display-inline-flex)
- [46: Can you nest a grid inside a flex item?](#46-can-you-nest-a-grid-inside-a-flex-item)
- [47: What is the difference between margin and gap for spacing flex items?](#47-what-is-the-difference-between-margin-and-gap-for-spacing-flex-items)
- [48: What does aspect-ratio do with a grid item?](#48-what-does-aspect-ratio-do-with-a-grid-item)
- [49: What is the difference between a flex line and a grid track?](#49-what-is-the-difference-between-a-flex-line-and-a-grid-track)
- [50: Why might a grid item overflow its cell?](#50-why-might-a-grid-item-overflow-its-cell)

### Moderate Questions (51-100)

- [51: How do you build a holy grail layout with CSS Grid?](#51-how-do-you-build-a-holy-grail-layout-with-css-grid)
- [52: How would you make a sticky footer with Flexbox?](#52-how-would-you-make-a-sticky-footer-with-flexbox)
- [53: How do you build a responsive card grid that stacks on small screens?](#53-how-do-you-build-a-responsive-card-grid-that-stacks-on-small-screens)
- [54: How do you make a grid item take the full width of the grid without a fixed count of columns?](#54-how-do-you-make-a-grid-item-take-the-full-width-of-the-grid-without-a-fixed-count-of-columns)
- [55: What are named grid lines and when are they useful?](#55-what-are-named-grid-lines-and-when-are-they-useful)
- [56: What does the minmax(0, 1fr) pattern fix?](#56-what-does-the-minmax0-1fr-pattern-fix)
- [57: What is the difference between auto and 1fr for a track?](#57-what-is-the-difference-between-auto-and-1fr-for-a-track)
- [58: How do you align a grid item to the baseline of text in another item?](#58-how-do-you-align-a-grid-item-to-the-baseline-of-text-in-another-item)
- [59: How do you make a flex row that wraps items but keeps their equal widths?](#59-how-do-you-make-a-flex-row-that-wraps-items-but-keeps-their-equal-widths)
- [60: What is the difference between flex: 1 1 200px and width: 200px?](#60-what-is-the-difference-between-flex-1-1-200px-and-width-200px)
- [61: How does align-content work with flex-wrap?](#61-how-does-align-content-work-with-flex-wrap)
- [62: Why does a flex item with long text sometimes not wrap?](#62-why-does-a-flex-item-with-long-text-sometimes-not-wrap)
- [63: How do you make an image fill a flex item without changing its aspect ratio?](#63-how-do-you-make-an-image-fill-a-flex-item-without-changing-its-aspect-ratio)
- [64: What is the difference between justify-content and place-content in a flex container?](#64-what-is-the-difference-between-justify-content-and-place-content-in-a-flex-container)
- [65: How do you create a grid with rows that are as tall as their content, and a row that fills the rest?](#65-how-do-you-create-a-grid-with-rows-that-are-as-tall-as-their-content-and-a-row-that-fills-the-rest)
- [66: How do you make a grid with equal-height cards?](#66-how-do-you-make-a-grid-with-equal-height-cards)
- [67: What does grid-auto-rows: minmax(120px, auto) do?](#67-what-does-grid-auto-rows-minmax120px-auto-do)
- [68: How do you change the order of items in a grid without changing the HTML?](#68-how-do-you-change-the-order-of-items-in-a-grid-without-changing-the-html)
- [69: Why can an auto-fit grid with only one item look odd?](#69-why-can-an-auto-fit-grid-with-only-one-item-look-odd)
- [70: How do you make a flex container scroll horizontally, like a carousel?](#70-how-do-you-make-a-flex-container-scroll-horizontally-like-a-carousel)
- [71: What is the difference between grid-column: span 2 and grid-column: 2 / 4?](#71-what-is-the-difference-between-grid-column-span-2-and-grid-column-2--4)
- [72: How do you use grid for a masonry-like layout today?](#72-how-do-you-use-grid-for-a-masonry-like-layout-today)
- [73: What does the grid-row property do when used with span?](#73-what-does-the-grid-row-property-do-when-used-with-span)
- [74: What does justify-self do?](#74-what-does-justify-self-do)
- [75: How do you center a fixed-width element inside a grid cell?](#75-how-do-you-center-a-fixed-width-element-inside-a-grid-cell)
- [76: What is subgrid and how does it work?](#76-what-is-subgrid-and-how-does-it-work)
- [77: What is the browser support status of subgrid?](#77-what-is-the-browser-support-status-of-subgrid)
- [78: What happens when you use subgrid and the child spans fewer tracks than the parent has?](#78-what-happens-when-you-use-subgrid-and-the-child-spans-fewer-tracks-than-the-parent-has)
- [79: What is the difference between subgrid and display: contents?](#79-what-is-the-difference-between-subgrid-and-display-contents)
- [80: What is the grid-template-columns value masonry and what is its status?](#80-what-is-the-grid-template-columns-value-masonry-and-what-is-its-status)
- [81: How do you write a fallback for native masonry?](#81-how-do-you-write-a-fallback-for-native-masonry)
- [82: What does the grid-template shorthand do?](#82-what-does-the-grid-template-shorthand-do)
- [83: What is the grid shorthand and when should you avoid it?](#83-what-is-the-grid-shorthand-and-when-should-you-avoid-it)
- [84: How do you align items at the start of a grid with auto-sized columns?](#84-how-do-you-align-items-at-the-start-of-a-grid-with-auto-sized-columns)
- [85: What is the difference between display: grid and display: block for a list of items?](#85-what-is-the-difference-between-display-grid-and-display-block-for-a-list-of-items)
- [86: How do you make a flex item stay the same size no matter how many items there are?](#86-how-do-you-make-a-flex-item-stay-the-same-size-no-matter-how-many-items-there-are)
- [87: What does the align-self property do for a flex item that needs a different cross-axis alignment?](#87-what-does-the-align-self-property-do-for-a-flex-item-that-needs-a-different-cross-axis-alignment)
- [88: How does writing mode affect flex and grid layouts?](#88-how-does-writing-mode-affect-flex-and-grid-layouts)
- [89: How do you limit the number of columns in an auto-fit grid?](#89-how-do-you-limit-the-number-of-columns-in-an-auto-fit-grid)
- [90: How do container queries work with grid and flex layouts?](#90-how-do-container-queries-work-with-grid-and-flex-layouts)
- [91: What is the difference between row-gap and margin-block in a grid?](#91-what-is-the-difference-between-row-gap-and-margin-block-in-a-grid)
- [92: How do you make a sidebar layout that collapses on mobile with Flexbox?](#92-how-do-you-make-a-sidebar-layout-that-collapses-on-mobile-with-flexbox)
- [93: How do you debug a grid layout in the browser?](#93-how-do-you-debug-a-grid-layout-in-the-browser)
- [94: How do you debug a flex layout in the browser?](#94-how-do-you-debug-a-flex-layout-in-the-browser)
- [95: What is the difference between grid-template-areas and grid-area in naming?](#95-what-is-the-difference-between-grid-template-areas-and-grid-area-in-naming)
- [96: How do you handle a grid item that must be placed by a column count that changes?](#96-how-do-you-handle-a-grid-item-that-must-be-placed-by-a-column-count-that-changes)
- [97: What is the difference between min-content and max-content in a track?](#97-what-is-the-difference-between-min-content-and-max-content-in-a-track)
- [98: How do you make a flex item equal in width to its siblings, even when the content is different?](#98-how-do-you-make-a-flex-item-equal-in-width-to-its-siblings-even-when-the-content-is-different)
- [99: What does the place-items shorthand do?](#99-what-does-the-place-items-shorthand-do)
- [100: How do you decide between Grid and Flexbox for a layout?](#100-how-do-you-decide-between-grid-and-flexbox-for-a-layout)

### Advanced Questions (101-150)

- [101: How does the browser size flex items during the flex algorithm?](#101-how-does-the-browser-size-flex-items-during-the-flex-algorithm)
- [102: Why does flex-shrink weight by flex-basis as well as the shrink factor?](#102-why-does-flex-shrink-weight-by-flex-basis-as-well-as-the-shrink-factor)
- [103: How does the grid track sizing algorithm work?](#103-how-does-the-grid-track-sizing-algorithm-work)
- [104: What is the difference between an intrinsic and an extrinsic size in grid?](#104-what-is-the-difference-between-an-intrinsic-and-an-extrinsic-size-in-grid)
- [105: Why does a percentage height inside a grid or flex item sometimes not work?](#105-why-does-a-percentage-height-inside-a-grid-or-flex-item-sometimes-not-work)
- [106: How does align-items: stretch interact with a fixed height on a flex item?](#106-how-does-align-items-stretch-interact-with-a-fixed-height-on-a-flex-item)
- [107: How do you use the CSS order property safely in production code?](#107-how-do-you-use-the-css-order-property-safely-in-production-code)
- [108: What are implicit and explicit grids, and how does the spec define them?](#108-what-are-implicit-and-explicit-grids-and-how-does-the-spec-define-them)
- [109: How does auto-placement handle items that span multiple tracks?](#109-how-does-auto-placement-handle-items-that-span-multiple-tracks)
- [110: What does grid-auto-flow: dense change at the algorithm level?](#110-what-does-grid-auto-flow-dense-change-at-the-algorithm-level)
- [111: How does gap interact with fr units in a grid?](#111-how-does-gap-interact-with-fr-units-in-a-grid)
- [112: What is the difference between a grid item and a grid area?](#112-what-is-the-difference-between-a-grid-item-and-a-grid-area)
- [113: How does subgrid interact with gap?](#113-how-does-subgrid-interact-with-gap)
- [114: How does subgrid affect the sizing of the parent grid?](#114-how-does-subgrid-affect-the-sizing-of-the-parent-grid)
- [115: How does display: contents change the accessibility tree?](#115-how-does-display-contents-change-the-accessibility-tree)
- [116: What is the difference between the CSS Grid Lanes and the earlier masonry value?](#116-what-is-the-difference-between-the-css-grid-lanes-and-the-earlier-masonry-value)
- [117: How do you measure and fix layout thrashing caused by flex or grid?](#117-how-do-you-measure-and-fix-layout-thrashing-caused-by-flex-or-grid)
- [118: How can CSS containment help grid or flex performance?](#118-how-can-css-containment-help-grid-or-flex-performance)
- [119: What is content-visibility and how does it help large grids?](#119-what-is-content-visibility-and-how-does-it-help-large-grids)
- [120: How do you handle a grid that must rearrange for print?](#120-how-do-you-handle-a-grid-that-must-rearrange-for-print)
- [121: How does writing-mode affect grid placement and flex direction?](#121-how-does-writing-mode-affect-grid-placement-and-flex-direction)
- [122: What is the role of min-width and min-height in grid and flex layouts?](#122-what-is-the-role-of-min-width-and-min-height-in-grid-and-flex-layouts)
- [123: How do you prevent a grid from overflowing the viewport on narrow screens?](#123-how-do-you-prevent-a-grid-from-overflowing-the-viewport-on-narrow-screens)
- [124: How do you make a dense dashboard with tiles of different sizes?](#124-how-do-you-make-a-dense-dashboard-with-tiles-of-different-sizes)
- [125: How does the browser calculate the intrinsic size of a flex container for an auto-sized parent?](#125-how-does-the-browser-calculate-the-intrinsic-size-of-a-flex-container-for-an-auto-sized-parent)
- [126: How do you build a design-system grid that works with both Grid and Flexbox components?](#126-how-do-you-build-a-design-system-grid-that-works-with-both-grid-and-flexbox-components)
- [127: How do you handle a grid where items must keep equal heights and each row can differ?](#127-how-do-you-handle-a-grid-where-items-must-keep-equal-heights-and-each-row-can-differ)
- [128: What happens to an auto-sized track when a child changes its size after first paint?](#128-what-happens-to-an-auto-sized-track-when-a-child-changes-its-size-after-first-paint)
- [129: How do you animate a grid track size without causing jank?](#129-how-do-you-animate-a-grid-track-size-without-causing-jank)
- [130: Why might flex or grid layout differ between browsers in edge cases?](#130-why-might-flex-or-grid-layout-differ-between-browsers-in-edge-cases)
- [131: How do you make sure a layout works without JavaScript?](#131-how-do-you-make-sure-a-layout-works-without-javascript)
- [132: How do you test grid and flex layouts across screen sizes?](#132-how-do-you-test-grid-and-flex-layouts-across-screen-sizes)
- [133: How do you use grid and flex in a server-rendered app without layout shift?](#133-how-do-you-use-grid-and-flex-in-a-server-rendered-app-without-layout-shift)
- [134: How do you handle right-to-left layouts in grids that use fixed column positions?](#134-how-do-you-handle-right-to-left-layouts-in-grids-that-use-fixed-column-positions)
- [135: How do you build a grid that adapts to both a content count and a viewport width?](#135-how-do-you-build-a-grid-that-adapts-to-both-a-content-count-and-a-viewport-width)
- [136: What is the difference between auto-fill and auto-fit with max-content tracks?](#136-what-is-the-difference-between-auto-fill-and-auto-fit-with-max-content-tracks)
- [137: What does the align-tracks property do?](#137-what-does-the-align-tracks-property-do)
- [138: How does the flex-flow shorthand work?](#138-how-does-the-flex-flow-shorthand-work)
- [139: How does the CSS grid-template-columns: subgrid pattern handle named lines?](#139-how-does-the-css-grid-template-columns-subgrid-pattern-handle-named-lines)
- [140: How do you handle a grid where the number of columns depends on the content, not the width?](#140-how-do-you-handle-a-grid-where-the-number-of-columns-depends-on-the-content-not-the-width)
- [141: What is the difference between grid-row: auto and grid-row: 1 in auto-placement?](#141-what-is-the-difference-between-grid-row-auto-and-grid-row-1-in-auto-placement)
- [142: What is the difference between a stacking context and a grid overlap?](#142-what-is-the-difference-between-a-stacking-context-and-a-grid-overlap)
- [143: How do you build an accessible responsive navigation with Flexbox?](#143-how-do-you-build-an-accessible-responsive-navigation-with-flexbox)
- [144: How do you prevent a flex or grid layout from causing horizontal scroll on iOS Safari?](#144-how-do-you-prevent-a-flex-or-grid-layout-from-causing-horizontal-scroll-on-ios-safari)
- [145: Why is margin collapsing not applied in flex and grid containers?](#145-why-is-margin-collapsing-not-applied-in-flex-and-grid-containers)
- [146: How do you choose between auto placement and explicit grid-area for a large page layout?](#146-how-do-you-choose-between-auto-placement-and-explicit-grid-area-for-a-large-page-layout)
- [147: How do you test a subgrid fallback?](#147-how-do-you-test-a-subgrid-fallback)
- [148: How do you handle a layout that mixes flex and grid in a component library?](#148-how-do-you-handle-a-layout-that-mixes-flex-and-grid-in-a-component-library)
- [149: How do you debug a grid item that is placed in the wrong cell?](#149-how-do-you-debug-a-grid-item-that-is-placed-in-the-wrong-cell)
- [150: How would you design the layout system for a large product with many teams?](#150-how-would-you-design-the-layout-system-for-a-large-product-with-many-teams)

---

# Easy Questions (1-50)

## 1: What is the difference between CSS Grid and Flexbox?

Flexbox is a one-dimensional layout system. It lays items out in a single row or a single column. CSS Grid is a two-dimensional layout system. It controls rows and columns at the same time. Flexbox is a good fit for toolbars, nav bars and lists of items. Grid is a good fit for page layouts and card galleries where rows and columns both matter.

## 2: How do you turn an element into a flex container?

Set `display: flex` on the parent. Its direct children become flex items. The parent is the flex container.

```css
.toolbar {
  display: flex;
}
```

## 3: How do you turn an element into a grid container?

Set `display: grid` on the parent. Its direct children become grid items. You can also use `display: inline-grid` if the grid should sit inline with text.

```css
.layout {
  display: grid;
}
```

## 4: What is the default flex direction?

The default is `flex-direction: row`. The items sit side by side from left to right in left-to-right writing modes. `column` stacks them from top to bottom.

```css
.stack {
  display: flex;
  flex-direction: column;
}
```

## 5: What does justify-content do in a flex container?

It aligns items along the main axis. The main axis is the row when `flex-direction` is `row`, and the column when it is `column`. Common values are `flex-start`, `center`, `space-between`, `space-around` and `space-evenly`.

## 6: What does align-items do in a flex container?

It aligns items along the cross axis. The cross axis is perpendicular to the main axis. The default value is `stretch`, which makes items fill the height of a row. Other values are `flex-start`, `flex-end`, `center` and `baseline`.

## 7: What is the difference between justify-content and align-content?

`justify-content` spreads items along the main axis. `align-content` spreads lines of items along the cross axis. `align-content` only has an effect when there is more than one line of items, which happens when `flex-wrap` is set to `wrap` or when the grid has several rows with extra space.

## 8: What does flex-wrap do?

By default, flex items try to fit on one line and may shrink. `flex-wrap: wrap` lets items move to a new line when they run out of room. Each new line is a separate flex line.

```css
.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}
```

## 9: What does flex-grow do?

`flex-grow` sets how much an item grows when there is free space in the container. The default is `0`, which means no growth. If every item has `flex-grow: 1`, they share the free space equally.

## 10: What does flex-shrink do?

`flex-shrink` sets how much an item shrinks when the items are too big for the container. The default is `1`. A value of `0` stops the item from shrinking.

## 11: What does flex-basis do?

`flex-basis` sets the starting size of a flex item along the main axis before free space is shared out. It works like `width` for a row layout, but flex layout may still grow or shrink the item. The default is `auto`, which uses the item's `width` or `height` if it has one.

## 12: What is the flex shorthand, and what are its default values?

`flex` combines `flex-grow`, `flex-shrink` and `flex-basis`. The order is `flex: grow shrink basis`. The common shorthand values are `flex: 1` (grow 1, shrink 1, basis 0%), `flex: auto` (grow 1, shrink 1, basis auto) and `flex: none` (grow 0, shrink 0, basis auto).

```css
.sidebar {
  flex: 0 0 240px;
}

.content {
  flex: 1;
}
```

## 13: What does the order property do in flexbox?

`order` changes the visual order of flex items. Items with a lower `order` value come first. The default is `0`. Items with the same `order` keep their source order.

```css
.badge {
  order: -1;
}
```

## 14: Does order change the tab order for keyboard users?

Yes, it can cause a problem. `order` changes what people see, but keyboard focus still follows the source order in the HTML. This can make focus jump around the screen. Keep the visual order close to the source order, or fix the HTML instead.

## 15: What does gap do in Flexbox?

`gap` adds space between flex items. It only adds space between items, not at the outer edges of the container. Before `gap` was supported in flexbox, people used margins on items. Flexbox `gap` is widely available: Chrome 84, Firefox 63 and Safari 14.1 and later support it.

```css
.nav {
  display: flex;
  gap: 16px;
}
```

## 16: What is the difference between gap, row-gap and column-gap?

`gap` sets both the row gap and the column gap. `row-gap` sets only the space between rows. `column-gap` sets only the space between columns. You can write `gap: 16px 24px` to set the row gap to 16px and the column gap to 24px.

## 17: How do you center a single child both horizontally and vertically with Flexbox?

Make the parent a flex container, then set `justify-content: center` and `align-items: center`. The parent needs a height for the vertical centering to be visible.

```css
.center {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
}
```

## 18: How do you center an item with CSS Grid?

You can use `place-items: center` on the grid container. It is a shorthand for `align-items` and `justify-items`. The child is centered in its grid area.

```css
.center {
  display: grid;
  place-items: center;
  min-height: 100vh;
}
```

## 19: What does grid-template-columns do?

It defines the column tracks of a grid. Each value creates one column. The values can be fixed lengths, percentages, `fr` units, or keywords such as `auto`.

```css
.grid {
  display: grid;
  grid-template-columns: 200px 1fr 1fr;
}
```

## 20: What does the fr unit mean?

`fr` stands for a fraction of the free space in the grid container. After fixed-size tracks take their space, the remaining space is split by the `fr` values. `1fr 2fr` gives the second track twice as much room as the first.

## 21: What is grid-template-rows?

It defines the row tracks of a grid. It works like `grid-template-columns` but for rows. If the grid has more items than rows you defined, extra rows are created automatically.

```css
.grid {
  display: grid;
  grid-template-rows: auto 1fr auto;
}
```

## 22: What does the repeat() function do?

`repeat()` writes a repeated track list so you do not have to type it out. `repeat(3, 1fr)` is the same as `1fr 1fr 1fr`.

```css
.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
}
```

## 23: What is a grid line?

Grid lines are the dividing lines between rows and columns. They are numbered from 1. A column track sits between two column lines. You can also name lines, for example `[sidebar-start]`, and use those names for placement.

## 24: How do you make a grid item span two columns?

Use `grid-column` with a start line and an end line, or a start line and a `span` value. The two forms below do the same thing.

```css
.wide {
  grid-column: 1 / 3;
}

.wide-alt {
  grid-column: 1 / span 2;
}
```

## 25: What is the gap in CSS Grid, and what is its default?

The grid `gap` (also written `row-gap` and `column-gap`) sets the space between tracks. The default is `0`. Unlike the old `grid-gap` name, the modern name is `gap`. The `grid-gap` name still works as an alias, but new code should use `gap`.

```css
.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
}
```

## 26: What is the difference between auto-placement and manual placement in Grid?

With auto-placement, the browser puts each item in the next free cell. You do not set any position. With manual placement, you set `grid-column` and `grid-row` on an item, so it goes to a specific cell or area. Items you do not place manually still get auto-placed around the ones you did.

## 27: What does grid-column-start and grid-row-end mean?

They are longhand properties for the start and end lines of an item. `grid-column-start: 2` starts at column line 2. `grid-row-end: 4` ends at row line 4. The shorthands `grid-column` and `grid-row` set the start and end together.

## 28: What is grid-template-areas?

It lets you name regions of the grid with text and place items by name. Each string is one row. Repeated names form a rectangular area. A period (`.`) marks an empty cell.

```css
.page {
  display: grid;
  grid-template-columns: 200px 1fr;
  grid-template-areas:
    "header header"
    "nav    main"
    "footer footer";
}

.header {
  grid-area: header;
}

.main {
  grid-area: main;
}
```

## 29: What does grid-area do?

`grid-area` places an item in a named area, or sets its start and end lines as a shorthand. It can take a name from `grid-template-areas`, or four values in the order `row-start / column-start / row-end / column-end`.

## 30: What is an implicit grid track?

An implicit track is a row or column that the browser creates when items do not fit in the tracks you defined. You control them with `grid-auto-rows` and `grid-auto-columns`. For example, `grid-auto-rows: 120px` makes each extra row 120px tall.

## 31: What does grid-auto-flow do?

It controls how auto-placed items fill the grid. The default is `row`, which fills one row at a time. `column` fills one column at a time. Adding `dense` makes the browser fill earlier gaps with later items that fit.

```css
.gallery {
  display: grid;
  grid-auto-flow: row dense;
}
```

## 32: What does the minmax() function do?

`minmax(min, max)` sets a track size range. The track is at least `min` and at most `max`. For example, `minmax(200px, 1fr)` makes a column at least 200px wide that can grow to fill the space.

## 33: What is the auto keyword in a grid track?

`auto` sizes the track to fit its content. It also stretches to take free space when there is any. Its exact size depends on the items inside it and on the other tracks.

## 34: What does justify-items do in a grid container?

It aligns items inside their grid cells along the inline (row) axis. The default is `stretch`. Other values are `start`, `end`, `center` and `baseline`. `align-items` does the same job along the block (column) axis.

## 35: What is the difference between justify-content and justify-items in Grid?

`justify-items` aligns each item inside its own cell. `justify-content` moves the whole grid track layout inside the container when the tracks do not fill it. Use `justify-content` when there is extra space around the tracks, and `justify-items` when items should sit differently inside their cells.

## 36: What does place-content do?

`place-content` is a shorthand for `align-content` and `justify-content`. It is useful for moving the whole grid of tracks to the center of the container when the tracks are smaller than the container.

## 37: What does the align-self property do?

`align-self` overrides the parent's `align-items` for one item. It works in both flex and grid containers. `justify-self` does the same thing for grid items along the inline axis.

```css
.card:first-child {
  align-self: start;
}
```

## 38: What is the difference between auto-fill and auto-fit?

Both create as many columns as fit the container. With `auto-fill`, empty tracks are kept, so the items stay the same size and leave empty space. With `auto-fit`, empty tracks collapse to zero width, so the items stretch to use the space.

```css
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 16px;
}
```

## 39: When would you use a responsive grid with no media queries?

You can use `repeat(auto-fit, minmax(min, 1fr))`. The grid picks as many columns as fit the width, so the layout responds to the container without breakpoints. This is useful for card lists.

```css
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr));
  gap: 1rem;
}
```

## 40: What does the fit-content() function do?

`fit-content(limit)` works like `minmax(auto, max-content)`, but it is capped at `limit`. The track grows with its content, up to the limit. It is handy for a track that should be as wide as its content but no wider than some size.

## 41: What does min-width: auto do to a flex item?

By default, a flex item cannot shrink below the width of its content. This is the `min-width: auto` behavior. If a long word or a wide image overflows, the item stays wide. Setting `min-width: 0` on the item lets it shrink, and you can then handle overflow with `overflow` or `text-overflow`.

```css
.flex-item {
  min-width: 0;
}
```

## 42: How do you make a flex item push to the far end of the container?

Give it `margin-left: auto` (or `margin-inline-start: auto`). Auto margins take up the free space, so the item moves to the end. This is a common way to put one item on the right side of a nav bar.

```css
.nav .logout {
  margin-left: auto;
}
```

## 43: What is the initial value of the align-items property in Grid and Flexbox?

The initial value is `normal`. In flex containers and most grid containers, `normal` behaves like `stretch` for items that have no fixed size. In practice most layouts see the same result as `stretch`.

## 44: Does display: flex on a parent change how its children are displayed?

Yes. The children become flex items, and the `display` value they had before is ignored for layout. Floats and `vertical-align` have no effect on flex items. The children are still block-level or inline-level boxes inside, though.

## 45: What is the difference between display: flex and display: inline-flex?

`display: flex` creates a block-level flex container. It takes the full width of its parent. `display: inline-flex` creates an inline-level container. It sits in a line of text and is only as wide as its content.

## 46: Can you nest a grid inside a flex item?

Yes. A flex item can itself be a grid container. This is a common pattern. Flexbox handles one row of components, and each component uses Grid for its own internal layout.

```css
.toolbar {
  display: flex;
  gap: 1rem;
}

.toolbar .panel {
  display: grid;
  grid-template-columns: 1fr auto;
}
```

## 47: What is the difference between margin and gap for spacing flex items?

`gap` only adds space between items, so the outer edges stay flush with the container. Margins add space on every side of an item, including the outer edges, unless you write them with selectors such as `:not(:last-child)`. Use `gap` when you only need spacing between items.

## 48: What does aspect-ratio do with a grid item?

`aspect-ratio` keeps an item's width and height in a set ratio. In a grid cell, it lets you create square or 16:9 tiles without a padding hack. Combined with `object-fit: cover` on an image, it keeps the image shape steady.

```css
.tile {
  aspect-ratio: 1 / 1;
}

.tile img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
```

## 49: What is the difference between a flex line and a grid track?

A flex line is a row or column of flex items that is created when items wrap. Each line is sized on its own, and the cross size of each line depends on its items. A grid track is a fixed column or row defined for the whole grid. All items in the same track share its size.

## 50: Why might a grid item overflow its cell?

A grid item overflows when its content is wider or taller than the track it sits in. Common causes are a fixed width on the item, a long word, or a `min-width` that is larger than the track. The fix is usually to let the track size to content with `minmax(0, 1fr)` or `auto`, or to set `min-width: 0` on the item.

---

# Moderate Questions (51-100)

## 51: How do you build a holy grail layout with CSS Grid?

Use a grid with a header, a footer, a sidebar and a main column. Define the areas with `grid-template-areas` and place each element with `grid-area`. The layout stays simple to read in the CSS.

```css
.layout {
  display: grid;
  min-height: 100vh;
  grid-template-columns: 220px 1fr 180px;
  grid-template-rows: auto 1fr auto;
  grid-template-areas:
    "header header header"
    "left   main   right"
    "footer footer footer";
}
```

## 52: How would you make a sticky footer with Flexbox?

Make the body a flex column with a minimum height of the viewport. Then give the main element `flex: 1`. The main area grows to fill the free space, and the footer stays at the bottom even when the content is short.

```css
body {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  margin: 0;
}

main {
  flex: 1;
}
```

## 53: How do you build a responsive card grid that stacks on small screens?

Use `repeat(auto-fit, minmax(...))` with a sensible minimum width. The browser then fits as many columns as possible and wraps the rest onto new rows without any media queries.

## 54: How do you make a grid item take the full width of the grid without a fixed count of columns?

Use `grid-column: 1 / -1`. The negative index `-1` refers to the last grid line, so the item spans from the first line to the last. This works regardless of how many columns the grid has.

```css
.full-width {
  grid-column: 1 / -1;
}
```

## 55: What are named grid lines and when are they useful?

You can name a line inside the brackets, for example `[content-start]`. You can then place items with `grid-column: content-start / content-end`. Names make placement easier to read than numbers, especially in large grids. Each name can also appear more than once, and then the numbered suffix is used (for example `content-start 2`).

```css
.grid {
  display: grid;
  grid-template-columns:
    [full-start] 1fr
    [content-start] 3fr [content-end]
    1fr [full-end];
}

.article {
  grid-column: content-start / content-end;
}
```

## 56: What does the minmax(0, 1fr) pattern fix?

A `1fr` track has an automatic minimum of its content size. A wide child can push the track wider than `1fr`. Writing `minmax(0, 1fr)` sets the minimum to zero, so the track stays equal in size and the content has to scroll or wrap instead.

## 57: What is the difference between auto and 1fr for a track?

`1fr` shares free space equally with other `fr` tracks, and its minimum is the content size. `auto` sizes to the content of the track and then stretches if there is free space. An `auto` track is often narrower than a `fr` track when the content is small.

## 58: How do you align a grid item to the baseline of text in another item?

Set `align-self: baseline` on the items. Items in the same row then line up their first lines of text. This is useful for a row of cards where some titles wrap to two lines and others do not.

## 59: How do you make a flex row that wraps items but keeps their equal widths?

Use `flex-wrap: wrap` and give each item a set width, such as `flex: 0 0 calc(33.333% - 1rem)`. The `gap` value then keeps the spacing consistent. Using `flex: 1 1 200px` lets items grow to fill each line, but the last line may look uneven.

## 60: What is the difference between flex: 1 1 200px and width: 200px?

`width: 200px` sets the size, but the item can still shrink if the container is small. `flex: 1 1 200px` sets the starting size to 200px and lets the item grow or shrink to fill the free space. The flex version adapts to the available room.

## 61: How does align-content work with flex-wrap?

`align-content` spreads the lines of a wrapping flex container along the cross axis when there is extra space. Lines are packed together by default in most cases. With `align-content: space-between`, the first line sits at the top and the last at the bottom. With `stretch`, the lines grow to fill the space.

## 62: Why does a flex item with long text sometimes not wrap?

By default, a flex item's `min-width` is `auto`, which equals its min-content width. A long unbroken word can keep the item wide. Also, `white-space: nowrap` stops text from wrapping. Setting `min-width: 0` or using `overflow-wrap: anywhere` on the text solves most cases.

## 63: How do you make an image fill a flex item without changing its aspect ratio?

Set the image to `width: 100%` and `height: auto` for a fixed width. To fill a box of set size, use `width: 100%` and `height: 100%`, then add `object-fit: cover`. `object-fit` crops the image instead of stretching it.

## 64: What is the difference between justify-content and place-content in a flex container?

`justify-content` aligns the items along the main axis. In a flex container, `place-content` is a shorthand that sets `align-content` and `justify-content` together. In a flex row with one line, `align-content` has little effect, so `justify-content` is usually the one that matters.

## 65: How do you create a grid with rows that are as tall as their content, and a row that fills the rest?

Use `grid-template-rows: auto 1fr`. The first row is only as tall as its content. The second row takes the rest of the height. This is a common setup for a header and a scrollable body inside a fixed-height panel.

## 66: How do you make a grid with equal-height cards?

Grid items stretch by default, so cards in the same row share the row height when `align-items` or `align-self` is `stretch`. Make the card itself a flex column so its footer can sit at the bottom.

```css
.card {
  display: flex;
  flex-direction: column;
}

.card .body {
  flex: 1;
}
```

## 67: What does grid-auto-rows: minmax(120px, auto) do?

It sets the height of implicit rows. Each row is at least 120px and grows with its content. This is useful for a dashboard where tiles should not get too short.

## 68: How do you change the order of items in a grid without changing the HTML?

You can place items with `grid-column` and `grid-row`, or use `grid-area` with named areas. Items keep their source order in the DOM, but they land in the cells you choose. Be careful with this for keyboard users and screen readers, since the reading order can differ from the visual order.

## 69: Why can an auto-fit grid with only one item look odd?

With `auto-fit`, the empty tracks collapse, so the one item stretches to the full width of its track. That track is still sized by `minmax(min, 1fr)`, so a single card can end up very wide. If you want the cards to keep a fixed width, use `auto-fill` or set a `max-width` on the item.

## 70: How do you make a flex container scroll horizontally, like a carousel?

Set `display: flex`, `overflow-x: auto` and `gap`. Give each item `flex: 0 0 auto` or a fixed width, so items do not shrink. Add `scroll-snap-type: x mandatory` on the container and `scroll-snap-align: start` on items for smooth snapping.

```css
.carousel {
  display: flex;
  gap: 1rem;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
}

.carousel > * {
  flex: 0 0 80%;
  scroll-snap-align: start;
}
```

## 71: What is the difference between grid-column: span 2 and grid-column: 2 / 4?

`span 2` says the item covers two tracks, starting from wherever the auto-placement puts it. `2 / 4` says the item starts at line 2 and ends at line 4, which is also two tracks. The second form is exact and stays fixed. The first form is flexible and works well with auto-placement.

## 72: How do you use grid for a masonry-like layout today?

Native masonry (Grid Lanes) is not yet stable across browsers. A common workaround is multi-column layout with `column-count`. Items flow down each column, which gives a masonry-like look. The downside is that the reading order runs down the columns, not across the rows. Another option is a small JavaScript library that places items by their measured height.

```css
.masonry {
  column-count: 3;
  column-gap: 1rem;
}

.masonry > * {
  break-inside: avoid;
  margin-bottom: 1rem;
}
```

## 73: What does the grid-row property do when used with span?

`grid-row: span 2` makes an item cover two rows. This is handy for a tall tile in a grid of same-height tiles. Combined with `grid-auto-flow: dense`, other items can fill the gaps around it.

## 74: What does justify-self do?

`justify-self` aligns a single grid item along the inline axis inside its grid area. It overrides `justify-items` for that item. Values include `start`, `end`, `center`, `stretch` and `normal`.

## 75: How do you center a fixed-width element inside a grid cell?

Use `justify-self: center` and `align-self: center` on the item, or `place-self: center`. The element keeps its fixed width and is centered in the cell.

```css
.badge {
  width: 120px;
  place-self: center;
}
```

## 76: What is subgrid and how does it work?

Subgrid lets a nested grid use the tracks of its parent grid. The child item spans some of the parent's tracks, and its own children line up with those tracks. You turn it on with `grid-template-columns: subgrid` or `grid-template-rows: subgrid`. This is useful for card layouts where titles, bodies and buttons must line up across cards.

## 77: What is the browser support status of subgrid?

Subgrid is Baseline Newly Available. Chrome 117 and later support it, along with the other major engines. Older or niche browsers may not. Use `@supports` to add a fallback for browsers that do not support it, such as a simple grid with no line alignment.

```css
.card-body {
  display: grid;
  grid-row: span 3;
}

@supports (grid-template-rows: subgrid) {
  .card-body {
    grid-template-rows: subgrid;
  }
}
```

## 78: What happens when you use subgrid and the child spans fewer tracks than the parent has?

The child only uses the tracks it spans. Its own grid lines map to the parent's lines in that span. If the child spans only one column, its tracks follow the parent's track sizes for that column. This is the core behavior that makes subgrid useful.

## 79: What is the difference between subgrid and display: contents?

`display: contents` removes an element's box, so its children join the parent's grid. This loses the element's own box, which affects accessibility and styling. Subgrid keeps the box and lets the nested grid use the parent's tracks. Subgrid is the better choice when the element still needs its own styles.

## 80: What is the grid-template-columns value masonry and what is its status?

The `masonry` value was an early experiment in the CSS Grid spec. It was replaced by the CSS Grid Lanes spec, which uses `display: grid-lanes`. Grid Lanes is still a draft. Safari has shipped it in recent versions. Chrome and Firefox do not have stable support yet, so treat it as progressive enhancement.

## 81: How do you write a fallback for native masonry?

Use `@supports` to test for the feature, then use a normal grid or columns as the fallback. Keep the fallback layout usable even when the masonry layout does not appear.

```css
.gallery {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
}

@supports (display: grid-lanes) {
  .gallery {
    display: grid-lanes;
  }
}
```

## 82: What does the grid-template shorthand do?

`grid-template` sets `grid-template-rows`, `grid-template-columns` and `grid-template-areas` together. The `/` character separates the rows from the columns. You can use it to write a full grid in one line, but the longhand properties are clearer in most code.

```css
.grid {
  grid-template: auto 1fr / 200px 1fr;
}
```

## 83: What is the grid shorthand and when should you avoid it?

`grid` is a shorthand for `grid-template`, `grid-auto-flow`, `grid-auto-rows` and `grid-auto-columns`. It resets all of them, so use it only when you want to set the whole grid at once. Avoid it when you only need to change one part, because it can reset values you did not mean to change.

## 84: How do you align items at the start of a grid with auto-sized columns?

Set `justify-content: start` on the container. The tracks stay at their sized widths and gather at the left edge (or right edge in right-to-left writing). Without this, the tracks may spread out over the container.

## 85: What is the difference between display: grid and display: block for a list of items?

Block layout stacks children top to bottom with no control over columns. Grid lets you place items in rows and columns with `gap`, alignment and sizing rules. Grid is better for a list that should look like a table or a set of tiles, while block is simpler for plain text flow.

## 86: How do you make a flex item stay the same size no matter how many items there are?

Set `flex: 0 0 <size>` on each item. The item does not grow or shrink. In a wrapping row, every item keeps the same size and the row fills up before wrapping.

## 87: What does the align-self property do for a flex item that needs a different cross-axis alignment?

`align-self` changes the cross-axis alignment for one flex item only. For example, one item in a row can use `align-self: flex-end` while the others stay at the default. This is useful for a logo or a button that must sit at a different height than the other items.

## 88: How does writing mode affect flex and grid layouts?

`flex-direction: row` and `grid` column tracks follow the inline direction of the writing mode. In a right-to-left language, the row starts from the right side. Using logical properties such as `margin-inline-start` and `padding-block` keeps the layout correct in both directions.

## 89: How do you limit the number of columns in an auto-fit grid?

Use `minmax` with a maximum that is a fixed width, or wrap the grid in a container with `max-width`. The `auto-fit` grid then fills the container width, and the container limits the number of columns.

```css
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr));
  max-width: 1200px;
  margin-inline: auto;
}
```

## 90: How do container queries work with grid and flex layouts?

You can set `container-type: inline-size` on a parent, then use `@container` rules to change a grid or flex layout based on that parent's width. This is better than media queries for components that appear in different places on a page.

```css
.card-list {
  container-type: inline-size;
}

@container (min-width: 600px) {
  .card-list {
    grid-template-columns: repeat(2, 1fr);
  }
}
```

## 91: What is the difference between row-gap and margin-block in a grid?

`row-gap` only adds space between rows. `margin-block` on an item adds space around that item, which affects the outer edges too. Use `row-gap` for consistent spacing between tracks. Use margins when a single item needs extra space.

## 92: How do you make a sidebar layout that collapses on mobile with Flexbox?

Make the layout a flex row with `flex-wrap: wrap`. Give the sidebar and the main content a starting size with `flex-basis`. When the two basis values do not fit in the container, the main content wraps below the sidebar and grows to the full width.

```css
.layout {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}

.sidebar {
  flex: 1 1 200px;
}

.main {
  flex: 3 1 400px;
}
```

## 93: How do you debug a grid layout in the browser?

Open DevTools and select the grid container in the Elements panel. Use the grid badge to show the grid lines, track sizes and area names. Chrome, Edge and Firefox all have grid overlay tools that show line numbers and named areas.

## 94: How do you debug a flex layout in the browser?

Select the flex container in the Elements panel and turn on the flex overlay. It shows the main and cross axes, item sizes and the free space. Chrome DevTools also lets you change `justify-content`, `align-items` and `gap` live to see the effect.

## 95: What is the difference between grid-template-areas and grid-area in naming?

`grid-template-areas` is set on the container and defines the layout as a set of named regions. `grid-area` is set on each item and assigns it to one of those regions by name. Both must use the same names, or the item will not be placed.

## 96: How do you handle a grid item that must be placed by a column count that changes?

Use `grid-column: span N` with a `repeat(auto-fit, ...)` container, or wrap the items in a container query. The span stays the same, and the browser handles the rest of the placement as the columns change.

## 97: What is the difference between min-content and max-content in a track?

`min-content` is the smallest width an element can take without overflowing, such as the longest word in a text block. `max-content` is the width an element would take on one line with no wrapping. Grid and flex use these values when they size tracks and items with `auto`, `fit-content` or `min-content`.

## 98: How do you make a flex item equal in width to its siblings, even when the content is different?

Use `flex: 1 1 0` (or `flex: 1`) on each item. Setting the basis to `0` ignores the content size when sharing free space, so all items get the same width. Add `min-width: 0` if the content could otherwise push items wider.

## 99: What does the place-items shorthand do?

`place-items` sets `align-items` and `justify-items` in one declaration. `place-items: center` centers every item in its grid cell along both axes. It is a shorthand, so writing `place-items: start end` sets the block and inline values in that order.

## 100: How do you decide between Grid and Flexbox for a layout?

Use Flexbox for one-dimensional layouts, such as a row of buttons, a nav bar or the items inside a card. Use Grid for two-dimensional layouts, where rows and columns must line up across the whole page or a set of cards. Many real pages use both: Grid for the page structure and Flexbox for the components inside it.

---

# Advanced Questions (101-150)

## 101: How does the browser size flex items during the flex algorithm?

The browser first computes each item's hypothetical main size from `flex-basis` and its min and max sizes. It then works out the free space in each flex line. If the items are too big, it shrinks them using `flex-shrink` weighted by their basis. If there is free space, it grows items using `flex-grow`. The result is clamped by `min-width` and `max-width`, and the algorithm repeats for any item that hits a limit.

## 102: Why does flex-shrink weight by flex-basis as well as the shrink factor?

When items shrink, the amount each one gives up is its `flex-shrink` value multiplied by its base size. A large item shrinks more than a small item with the same `flex-shrink`. This keeps items that started large from becoming the same size as small ones, which matches what most authors expect.

## 103: How does the grid track sizing algorithm work?

The browser resolves track sizes in a set order. It first handles fixed sizes and percentages. Then it sizes `auto` and content-based tracks using their min-content and max-content contributions. Finally, it distributes free space to `fr` tracks. The `fr` step only runs with a definite container size, which is why `fr` can behave differently inside an auto-sized container.

## 104: What is the difference between an intrinsic and an extrinsic size in grid?

An extrinsic size comes from a fixed value, such as `200px` or a percentage of a definite container. An intrinsic size comes from content, such as `auto`, `min-content`, `max-content` or `fit-content()`. Intrinsic tracks depend on the content inside them, so the layout is recalculated when content changes.

## 105: Why does a percentage height inside a grid or flex item sometimes not work?

Percentage heights need a definite height on the containing block. A grid or flex item with `height: auto` does not give its children a definite height by default. Setting the item's height directly, or making it a grid or flex container with `align-self: stretch`, lets the percentage resolve. Some browsers treat stretched items as definite, which the spec allows.

## 106: How does align-items: stretch interact with a fixed height on a flex item?

`stretch` only applies when the item has `auto` for that cross-axis size. If the item has a fixed `height` in a row flex container, the item keeps that height and `align-items: stretch` has no effect on it. This is a common reason that items do not fill a row's height as expected.

## 107: How do you use the CSS order property safely in production code?

Use `order` only for visual changes that do not affect reading order, such as moving a button to the top on mobile. Keep the DOM order logical so keyboard users and screen readers follow the same sequence. Test with a keyboard and a screen reader after making changes.

## 108: What are implicit and explicit grids, and how does the spec define them?

The explicit grid is the set of tracks defined by `grid-template-rows` and `grid-template-columns`. The implicit grid holds tracks the browser creates for items that fall outside the explicit grid. Their size is set with `grid-auto-rows` and `grid-auto-columns`. Items placed by line number beyond the explicit grid create implicit tracks, which can cause layouts to grow unexpectedly.

## 109: How does auto-placement handle items that span multiple tracks?

The auto-placement algorithm places items with a fixed position first. It then places items with a definite row or column and a span. Items with only a span are placed last, in the order given by `grid-auto-flow`. This two-pass order explains why an item with `grid-column: span 2` can land in a different place than you expect when other items have fixed positions.

## 110: What does grid-auto-flow: dense change at the algorithm level?

Without `dense`, the auto-placement cursor only moves forward, so earlier gaps are left empty. With `dense`, the cursor goes back to the start of the grid for each item and fills any earlier gap that fits. This can reorder visible items relative to the source order, which affects accessibility.

## 111: How does gap interact with fr units in a grid?

The `gap` takes space out of the grid container before `fr` tracks are sized. The remaining free space is then split across the `fr` tracks. This means the track widths change when `gap` changes, even if the track values stay the same.

## 112: What is the difference between a grid item and a grid area?

A grid item is the element that is a direct child of a grid container. A grid area is the rectangle of cells an item occupies. Several items can overlap in one area, and you can use `z-index` to decide which one is on top. Items with no placement fill the next free area during auto-placement.

## 113: How does subgrid interact with gap?

By default, a subgrid uses the parent's track sizes, and its own `gap` can differ from the parent's `gap`. The child's gap adds space inside its own grid, so alignment across cards may need the same gap value on both levels. A common fix is to use the same gap value on the parent and on the subgrid, so the lines match up.

## 114: How does subgrid affect the sizing of the parent grid?

The parent grid still sizes its tracks from all items, including the content of the subgrid items. Each subgrid item contributes to the sizes of the tracks it spans. This is how titles, bodies and buttons in different cards can line up across rows: the parent tracks are sized to fit the tallest item in each row.

## 115: How does display: contents change the accessibility tree?

`display: contents` removes the element's box from the layout, and older browsers removed its semantics from the accessibility tree. Modern browsers fixed this for many elements, but buttons, lists and tables were long affected. Test with a screen reader before using `display: contents` on semantic elements.

## 116: What is the difference between the CSS Grid Lanes and the earlier masonry value?

The early experiment used `masonry` as a track value, such as `grid-template-columns: masonry`. The newer Grid Lanes spec uses `display: grid-lanes` instead. Grid Lanes has an explicit lane track model and a different placement algorithm based on item order and size. The syntax is still changing across drafts, so check the current spec and browser release notes before using it.

## 117: How do you measure and fix layout thrashing caused by flex or grid?

Layout thrashing happens when JavaScript reads a layout value (such as `offsetHeight`) and then writes a style, repeatedly in one frame. Read all the values first, batch the style writes, and use `requestAnimationFrame` for updates. Modern grid and flex layouts are fast, but deep nesting with many forced reflows still causes slow frames.

## 118: How can CSS containment help grid or flex performance?

`contain: layout` or `contain: content` tells the browser that the element's internal layout does not affect the rest of the page. This lets the browser skip work when the content changes. It is useful for large grids of cards or long lists where each card is independent.

```css
.card {
  contain: layout paint;
}
```

## 119: What is content-visibility and how does it help large grids?

`content-visibility: auto` lets the browser skip rendering off-screen items until they are near the viewport. Pair it with `contain-intrinsic-size` so the scroll height stays stable. This speeds up pages with hundreds of grid items.

```css
.grid-item {
  content-visibility: auto;
  contain-intrinsic-size: auto 300px;
}
```

## 120: How do you handle a grid that must rearrange for print?

Use an `@media print` block to set `grid-template-columns: 1fr` and `display: block` on the wrapper if the layout should flatten. Hide decorative tracks with `display: none`. Check the printed output, because some browsers use a different page width when printing.

## 121: How does writing-mode affect grid placement and flex direction?

A vertical writing mode, such as `writing-mode: vertical-rl`, swaps the inline and block axes. A grid's row and column tracks then follow the new inline and block directions. Using logical properties (`inline-size`, `block-size`, `margin-block-start`) keeps the layout correct across writing modes.

## 122: What is the role of min-width and min-height in grid and flex layouts?

They set the lower limit for an item's size and override the automatic minimum. In grid, `min-width: 0` on an item allows it to shrink below its content size. In flex, the same value on the item lets it shrink below the `auto` minimum. Missing these values is a common cause of overflow in nested layouts.

## 123: How do you prevent a grid from overflowing the viewport on narrow screens?

Use `minmax(0, 1fr)` for the track, `min-width: 0` on items, and `overflow-wrap: anywhere` on long text. Check that images use `max-width: 100%`. Also avoid fixed widths on large elements such as tables, which may need their own scroll container.

## 124: How do you make a dense dashboard with tiles of different sizes?

Use a fixed grid with `grid-auto-rows` and `grid-auto-flow: dense`. Give large tiles `grid-column: span 2` or `grid-row: span 2`. Keep a limited set of tile sizes so the gaps stay small. Test with real content, since the placement changes as items grow or shrink.

## 125: How does the browser calculate the intrinsic size of a flex container for an auto-sized parent?

The browser uses the max-content size of the items, which is the sum of their max-content widths plus gaps in a row. This sum can be larger than the parent, so the container may overflow. Setting `flex-wrap: wrap` or a width on the container changes the result. Browsers differ in edge cases, so test this in each engine.

## 126: How do you build a design-system grid that works with both Grid and Flexbox components?

Set a grid on the page shell with named areas and a shared `gap` token, such as `--space-4`. Put Flexbox inside each component for its internal row or column. Keep the spacing tokens in one place so both layout systems use the same scale. Document the rules so teams do not mix margins and gaps in the same component.

## 127: How do you handle a grid where items must keep equal heights and each row can differ?

Let each row size to its content with `grid-auto-rows: auto`. Items stretch to the row height by default. Use `align-items: stretch` on the container and a flex column on each item to push the footer to the bottom. The row height is the height of the tallest item in that row.

## 128: What happens to an auto-sized track when a child changes its size after first paint?

The track is resized in the next layout pass. Grid does not cache the size between frames, so the layout follows the new content. Animating the size of a track can cause layout work on every frame, which is slower than animating `transform` or `opacity`. Prefer transforms for motion and grid for structure.

## 129: How do you animate a grid track size without causing jank?

Animating `grid-template-columns` runs layout on each frame, which is expensive. A common approach is to animate a wrapper with `transform` or to use a fixed-size track with `overflow: hidden`. Use the `grid-template-rows` transition from `0fr` to `1fr` for expand and collapse effects. Test the frame rate in DevTools' Performance panel.

```css
.panel {
  display: grid;
  grid-template-rows: 0fr;
  transition: grid-template-rows 300ms ease;
}

.panel.open {
  grid-template-rows: 1fr;
}

.panel > .inner {
  overflow: hidden;
}
```

## 130: Why might flex or grid layout differ between browsers in edge cases?

Each browser implements the spec with its own bug fixes and older code paths. Edge cases include percentage sizing in nested flex items, `min-content` contributions, and `align-content` with empty lines. Use feature tests, check the spec tests in the CSS Working Group repo, and test the real UI in each target engine.

## 131: How do you make sure a layout works without JavaScript?

Layout with Grid and Flexbox runs in CSS, so it works without JavaScript. Do not hide content behind JavaScript that sets the layout. Use real elements in the HTML, and use JavaScript only to add behavior such as sorting or toggling, so the page still makes sense if the script fails.

## 132: How do you test grid and flex layouts across screen sizes?

Write visual regression tests with Playwright or a similar tool. Capture screenshots at the target widths, such as 320px, 768px and 1280px. Compare them with stored baselines. Add tests for overflow by checking that `document.documentElement.scrollWidth` is not larger than the viewport.

```js
import { test, expect } from "@playwright/test";

test("no horizontal overflow at 320px", async ({ page }) => {
  await page.setViewportSize({ width: 320, height: 800 });
  await page.goto("http://localhost:3000/cards");
  const overflow = await page.evaluate(
    () => document.documentElement.scrollWidth > window.innerWidth,
  );
  expect(overflow).toBe(false);
});
```

## 133: How do you use grid and flex in a server-rendered app without layout shift?

Give the container its final size in the CSS, such as a set `min-height`, or use `aspect-ratio` on media items. Reserve space for images with `width` and `height` attributes. This stops the grid from reflowing after the images load, which would count as cumulative layout shift.

## 134: How do you handle right-to-left layouts in grids that use fixed column positions?

Use logical placement and avoid physical properties. `grid-column` already follows the writing direction. Replace `left` and `right` with `inset-inline-start` and `inset-inline-end`, and use `margin-inline-start` instead of `margin-left`. Test the page with `dir="rtl"` on the root element.

## 135: How do you build a grid that adapts to both a content count and a viewport width?

Use `repeat(auto-fill, minmax(min, 1fr))` for the column count and `grid-auto-rows` for the row height. Then use container queries to change the item layout inside each card. This gives a flexible column count from the viewport and a layout inside each card that depends on the card width.

## 136: What is the difference between auto-fill and auto-fit with max-content tracks?

With `auto-fill`, the empty tracks remain and keep their size, so items may not stretch to fill the row. With `auto-fit`, the empty tracks collapse, so the existing items stretch. When the tracks are sized with `max-content`, the difference shows up as extra blank space or extra stretch, depending on the choice.

## 137: What does the align-tracks property do?

`align-tracks` is a newer property in the CSS Box Alignment spec. It sets alignment for each track in a grid, so you can give different alignment to each row or column. It is not broadly supported yet, so check current support before using it.

## 138: How does the flex-flow shorthand work?

`flex-flow` sets `flex-direction` and `flex-wrap` in one declaration. `flex-flow: row wrap` is the same as setting both properties separately. Use it when both values are set together, which is common in nav bars and tag lists.

## 139: How does the CSS grid-template-columns: subgrid pattern handle named lines?

A subgrid can add its own named lines on top of the parent's lines. The child's names are added to the parent's lines with the same name. This lets you align items by name across nested grids. Keep the names in one place so they stay consistent across the components.

## 140: How do you handle a grid where the number of columns depends on the content, not the width?

Use a fixed grid with `grid-template-columns: repeat(N, 1fr)` where N is set by a CSS custom property, such as `--cols`. Set `--cols` in a `style` attribute from the server or JavaScript. This keeps the grid logic in CSS while the data controls the count.

```css
.grid {
  display: grid;
  grid-template-columns: repeat(var(--cols, 3), 1fr);
  gap: 1rem;
}
```

## 141: What is the difference between grid-row: auto and grid-row: 1 in auto-placement?

`auto` lets the placement algorithm pick the row. `1` fixes the item to row line 1, so the item is pinned. With fixed rows, items placed with a number may overlap others if they share the same cells. Use `auto` for normal flow and numbers only when an item must sit in one place.

## 142: What is the difference between a stacking context and a grid overlap?

Grid items can overlap by sharing a cell or by spanning cells. Grid items accept `z-index` even when their `position` is `static`, so a higher `z-index` puts an item on top of the others in the same cells. Items without a `z-index` paint in source order. Keep the overlap rare, since overlapping items are hard to click and read.

## 143: How do you build an accessible responsive navigation with Flexbox?

Use a `nav` element with a flex list of links. Use `flex-wrap: wrap` so the links move to a new line on narrow screens. Keep the focus order the same as the visual order. For a mobile menu that opens and closes, use a button with `aria-expanded` and toggle a class that changes the flex direction.

## 144: How do you prevent a flex or grid layout from causing horizontal scroll on iOS Safari?

Avoid widths larger than `100vw` and check for elements that overflow the container. Use `min-width: 0` on flex and grid children. Watch for `100vw` on a page with a vertical scrollbar, since it includes the scrollbar width. Use `100%` or `width: auto` when possible.

## 145: Why is margin collapsing not applied in flex and grid containers?

Margins of flex and grid items do not collapse with their container or with siblings. The layout algorithm does not use the block formatting context rules for these items. If you move a layout from block to grid, the spacing may increase because the margins no longer collapse. Test the spacing after the change.

## 146: How do you choose between auto placement and explicit grid-area for a large page layout?

Use named areas for the page shell, such as header, nav, main and footer, because the regions are few and stable. Use auto-placement for repeating items, such as product cards, because the count changes. Mixing the two is fine, but keep explicit placement for the parts that define the page structure.

## 147: How do you test a subgrid fallback?

Use `@supports (grid-template-rows: subgrid)` to write the subgrid rule. Test the fallback in a browser without subgrid, or force the fallback in a test by setting a class that does not use subgrid. Check that the fallback still looks correct, even if the alignment across cards is less exact.

## 148: How do you handle a layout that mixes flex and grid in a component library?

Expose layout primitives as components, such as `Stack` (flex column), `Cluster` (flex row with wrap) and `Grid` (CSS grid with a column count prop). Use them inside pages so the layout rules live in one place. Keep the props simple and avoid passing raw CSS values through many layers.

## 149: How do you debug a grid item that is placed in the wrong cell?

Check that the parent is a grid container and the item is a direct child. Check the line numbers and names with DevTools' grid overlay. Look for an unexpected `grid-column` or `grid-row` value on the item or a parent rule. If the item uses `order`, check the source order too, because auto-placement follows the DOM order.

## 150: How would you design the layout system for a large product with many teams?

Set a small set of layout rules and tokens for spacing, breakpoints and container widths. Use Grid for page structure and Flexbox for components. Add container queries so components respond to their own width. Keep the layout primitives in a shared library, write tests for overflow and alignment, and check the result in every target browser.
