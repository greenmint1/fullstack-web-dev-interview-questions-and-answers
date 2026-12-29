# D3.js Interview Questions and Answers

_Last updated: December 29, 2026_

This file has 150 questions and answers about D3.js: 50 easy, 50 moderate and 50 advanced. The answers target D3 v7 (the 7.9.x line of the `d3` npm package), which is an ES module build that you import with `import * as d3 from "d3"`. Code examples use JavaScript that runs in the browser unless a question says otherwise.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is D3.js?](#1-what-is-d3js)
- [2: How is D3 different from a chart library like Chart.js?](#2-how-is-d3-different-from-a-chart-library-like-chartjs)
- [3: How do you install D3 in a project?](#3-how-do-you-install-d3-in-a-project)
- [4: Is D3 usable without a bundler?](#4-is-d3-usable-without-a-bundler)
- [5: What does d3.select do?](#5-what-does-d3select-do)
- [6: What is the difference between d3.select and d3.selectAll?](#6-what-is-the-difference-between-d3select-and-d3selectall)
- [7: How do you set an attribute on an element with D3?](#7-how-do-you-set-an-attribute-on-an-element-with-d3)
- [8: How do you set inline CSS styles with D3?](#8-how-do-you-set-inline-css-styles-with-d3)
- [9: What is the difference between text and html on a selection?](#9-what-is-the-difference-between-text-and-html-on-a-selection)
- [10: How do you add a new element to an existing element?](#10-how-do-you-add-a-new-element-to-an-existing-element)
- [11: What does selection.insert do?](#11-what-does-selectioninsert-do)
- [12: How do you remove elements with D3?](#12-how-do-you-remove-elements-with-d3)
- [13: What does selection.data do?](#13-what-does-selectiondata-do)
- [14: What is the data join pattern?](#14-what-is-the-data-join-pattern)
- [15: What is the enter selection?](#15-what-is-the-enter-selection)
- [16: What is the exit selection?](#16-what-is-the-exit-selection)
- [17: What does selection.join do?](#17-what-does-selectionjoin-do)
- [18: Why do you need to pass a function to attr or text?](#18-why-do-you-need-to-pass-a-function-to-attr-or-text)
- [19: What is the datum and how is it different from data?](#19-what-is-the-datum-and-how-is-it-different-from-data)
- [20: What is a scale in D3?](#20-what-is-a-scale-in-d3)
- [21: How do you create a linear scale?](#21-how-do-you-create-a-linear-scale)
- [22: What is the difference between domain and range?](#22-what-is-the-difference-between-domain-and-range)
- [23: What is a band scale used for?](#23-what-is-a-band-scale-used-for)
- [24: When do you use scaleOrdinal?](#24-when-do-you-use-scaleordinal)
- [25: What is a time scale?](#25-what-is-a-time-scale)
- [26: What does nice do on a scale?](#26-what-does-nice-do-on-a-scale)
- [27: How do you draw an axis in D3?](#27-how-do-you-draw-an-axis-in-d3)
- [28: What does selection.call do?](#28-what-does-selectioncall-do)
- [29: How do you set the size of an SVG in D3?](#29-how-do-you-set-the-size-of-an-svg-in-d3)
- [30: What is the margin convention used in D3 charts?](#30-what-is-the-margin-convention-used-in-d3-charts)
- [31: How do you read a CSV file with D3?](#31-how-do-you-read-a-csv-file-with-d3)
- [32: What does d3.autoType do?](#32-what-does-d3autotype-do)
- [33: How do you load JSON data with D3?](#33-how-do-you-load-json-data-with-d3)
- [34: What does d3.extent return?](#34-what-does-d3extent-return)
- [35: What do d3.min, d3.max and d3.sum do?](#35-what-do-d3min-d3max-and-d3sum-do)
- [36: What is d3.format used for?](#36-what-is-d3format-used-for)
- [37: How do you format dates with D3?](#37-how-do-you-format-dates-with-d3)
- [38: What is d3.line used for?](#38-what-is-d3line-used-for)
- [39: Why do you use datum instead of data for a line?](#39-why-do-you-use-datum-instead-of-data-for-a-line)
- [40: What is d3.area?](#40-what-is-d3area)
- [41: How do you draw a pie chart with D3?](#41-how-do-you-draw-a-pie-chart-with-d3)
- [42: What does d3.arc do?](#42-what-does-d3arc-do)
- [43: How do you group data by a key in D3?](#43-how-do-you-group-data-by-a-key-in-d3)
- [44: What does d3.rollup do?](#44-what-does-d3rollup-do)
- [45: What is d3.range used for?](#45-what-is-d3range-used-for)
- [46: How do you sort an array with D3?](#46-how-do-you-sort-an-array-with-d3)
- [47: How do you get a color scheme in D3?](#47-how-do-you-get-a-color-scheme-in-d3)
- [48: How do you attach a click handler in D3?](#48-how-do-you-attach-a-click-handler-in-d3)
- [49: How do you get the mouse position inside an SVG with D3?](#49-how-do-you-get-the-mouse-position-inside-an-svg-with-d3)
- [50: How do you run a simple animation with D3?](#50-how-do-you-run-a-simple-animation-with-d3)

### Moderate Questions (51-100)

- [51: Why do you need a key function in data()?](#51-why-do-you-need-a-key-function-in-data)
- [52: How do you update existing elements when data changes?](#52-how-do-you-update-existing-elements-when-data-changes)
- [53: What does selection.merge do?](#53-what-does-selectionmerge-do)
- [54: How do you animate exit elements before removing them?](#54-how-do-you-animate-exit-elements-before-removing-them)
- [55: What does selection.transition return and how do you chain it?](#55-what-does-selectiontransition-return-and-how-do-you-chain-it)
- [56: How do you run code when a transition finishes?](#56-how-do-you-run-code-when-a-transition-finishes)
- [57: What is an easing function and how do you set one?](#57-what-is-an-easing-function-and-how-do-you-set-one)
- [58: What happens when you start a new transition on an element that is already moving?](#58-what-happens-when-you-start-a-new-transition-on-an-element-that-is-already-moving)
- [59: How do you interrupt a running transition?](#59-how-do-you-interrupt-a-running-transition)
- [60: How does d3.interpolate work?](#60-how-does-d3interpolate-work)
- [61: How do you add zoom and pan to a chart?](#61-how-do-you-add-zoom-and-pan-to-a-chart)
- [62: What does zoom.scaleExtent do?](#62-what-does-zoomscaleextent-do)
- [63: How do you make an element draggable with D3?](#63-how-do-you-make-an-element-draggable-with-d3)
- [64: What is d3.brush?](#64-what-is-d3brush)
- [65: What is d3.forceSimulation used for?](#65-what-is-d3forcesimulation-used-for)
- [66: How do you create a basic force-directed graph?](#66-how-do-you-create-a-basic-force-directed-graph)
- [67: What does forceCollide do?](#67-what-does-forcecollide-do)
- [68: How do you fix a node in place in a force simulation?](#68-how-do-you-fix-a-node-in-place-in-a-force-simulation)
- [69: How do you wake a force simulation after a drag?](#69-how-do-you-wake-a-force-simulation-after-a-drag)
- [70: What does d3.geoPath do?](#70-what-does-d3geopath-do)
- [71: What is a projection in D3 geo?](#71-what-is-a-projection-in-d3-geo)
- [72: How do you fit a map to the size of an SVG?](#72-how-do-you-fit-a-map-to-the-size-of-an-svg)
- [73: How do you build a hierarchy from flat data?](#73-how-do-you-build-a-hierarchy-from-flat-data)
- [74: What layouts does D3 provide for hierarchical data?](#74-what-layouts-does-d3-provide-for-hierarchical-data)
- [75: How do you draw a treemap with D3?](#75-how-do-you-draw-a-treemap-with-d3)
- [76: What is d3.stack used for?](#76-what-is-d3stack-used-for)
- [77: How do you make a histogram with D3?](#77-how-do-you-make-a-histogram-with-d3)
- [78: What is the difference between scaleQuantize, scaleQuantile and scaleThreshold?](#78-what-is-the-difference-between-scalequantize-scalequantile-and-scalethreshold)
- [79: When do you use scalePoint?](#79-when-do-you-use-scalepoint)
- [80: How do you control the number of ticks on an axis?](#80-how-do-you-control-the-number-of-ticks-on-an-axis)
- [81: How do you format tick labels on an axis?](#81-how-do-you-format-tick-labels-on-an-axis)
- [82: How do you make a chart responsive to its container size?](#82-how-do-you-make-a-chart-responsive-to-its-container-size)
- [83: How do you build a tooltip in D3?](#83-how-do-you-build-a-tooltip-in-d3)
- [84: What does selection.each do?](#84-what-does-selectioneach-do)
- [85: What does selection.filter do?](#85-what-does-selectionfilter-do)
- [86: What does selection.raise do?](#86-what-does-selectionraise-do)
- [87: What is d3.dispatch?](#87-what-is-d3dispatch)
- [88: How do you compare two colors or parse a color with D3?](#88-how-do-you-compare-two-colors-or-parse-a-color-with-d3)
- [89: How do you draw a line with a curve in D3?](#89-how-do-you-draw-a-line-with-a-curve-in-d3)
- [90: How do you draw a point marker with D3?](#90-how-do-you-draw-a-point-marker-with-d3)
- [91: How do you check if a selection is empty?](#91-how-do-you-check-if-a-selection-is-empty)
- [92: How do you get the DOM node of a selection?](#92-how-do-you-get-the-dom-node-of-a-selection)
- [93: What is d3.selectChildren?](#93-what-is-d3selectchildren)
- [94: How do you create a Sankey diagram with D3?](#94-how-do-you-create-a-sankey-diagram-with-d3)
- [95: What is d3.chord used for?](#95-what-is-d3chord-used-for)
- [96: How do you use D3 with React?](#96-how-do-you-use-d3-with-react)
- [97: How do you test D3 code?](#97-how-do-you-test-d3-code)
- [98: How do you handle a failed CSV load?](#98-how-do-you-handle-a-failed-csv-load)
- [99: What does d3.interpolateString do?](#99-what-does-d3interpolatestring-do)
- [100: Why does a transition on a path's d attribute sometimes look wrong?](#100-why-does-a-transition-on-a-paths-d-attribute-sometimes-look-wrong)

### Advanced Questions (101-150)

- [101: How does a D3 selection store its elements internally?](#101-how-does-a-d3-selection-store-its-elements-internally)
- [102: Where does D3 store the bound data?](#102-where-does-d3-store-the-bound-data)
- [103: How does the data join match items to elements when you pass a key?](#103-how-does-the-data-join-match-items-to-elements-when-you-pass-a-key)
- [104: What is the difference between a duplicate key and a missing key in a data join?](#104-what-is-the-difference-between-a-duplicate-key-and-a-missing-key-in-a-data-join)
- [105: How does D3 schedule transitions internally?](#105-how-does-d3-schedule-transitions-internally)
- [106: What is d3.timer and when should you use it?](#106-what-is-d3timer-and-when-should-you-use-it)
- [107: How would you animate a canvas chart with D3?](#107-how-would-you-animate-a-canvas-chart-with-d3)
- [108: When should you switch from SVG to canvas?](#108-when-should-you-switch-from-svg-to-canvas)
- [109: How do you handle hover on a large canvas scatter plot?](#109-how-do-you-handle-hover-on-a-large-canvas-scatter-plot)
- [110: What is d3.Delaunay used for?](#110-what-is-d3delaunay-used-for)
- [111: How do you reduce the cost of a force simulation with many nodes?](#111-how-do-you-reduce-the-cost-of-a-force-simulation-with-many-nodes)
- [112: What does alphaDecay and velocityDecay control?](#112-what-does-alphadecay-and-velocitydecay-control)
- [113: How do you run a force layout synchronously and avoid animation?](#113-how-do-you-run-a-force-layout-synchronously-and-avoid-animation)
- [114: What can cause a memory leak in a D3 chart?](#114-what-can-cause-a-memory-leak-in-a-d3-chart)
- [115: How do you clean up a D3 chart in a single page app?](#115-how-do-you-clean-up-a-d3-chart-in-a-single-page-app)
- [116: How does zoom store the current transform?](#116-how-does-zoom-store-the-current-transform)
- [117: How do you update the axes when a user zooms?](#117-how-do-you-update-the-axes-when-a-user-zooms)
- [118: Why do you use a copy of the scale when zooming?](#118-why-do-you-use-a-copy-of-the-scale-when-zooming)
- [119: How do you make a D3 chart accessible?](#119-how-do-you-make-a-d3-chart-accessible)
- [120: How do you make a bar chart keyboard navigable?](#120-how-do-you-make-a-bar-chart-keyboard-navigable)
- [121: Why is using html with user data a security risk?](#121-why-is-using-html-with-user-data-a-security-risk)
- [122: How can you render a D3 chart on the server?](#122-how-can-you-render-a-d3-chart-on-the-server)
- [123: What is a hydration mismatch with D3 in a server rendered app?](#123-what-is-a-hydration-mismatch-with-d3-in-a-server-rendered-app)
- [124: How do you handle time zones in a D3 time axis?](#124-how-do-you-handle-time-zones-in-a-d3-time-axis)
- [125: How do you do calendar based bins in D3?](#125-how-do-you-do-calendar-based-bins-in-d3)
- [126: What changed when moving from D3 v5 to v6?](#126-what-changed-when-moving-from-d3-v5-to-v6)
- [127: What changed when moving from D3 v6 to v7?](#127-what-changed-when-moving-from-d3-v6-to-v7)
- [128: How do you replace d3.nest in newer code?](#128-how-do-you-replace-d3nest-in-newer-code)
- [129: Why does D3 import only the modules you use in a modern bundle?](#129-why-does-d3-import-only-the-modules-you-use-in-a-modern-bundle)
- [130: What is a scale's clamp option and when do you use it?](#130-what-is-a-scales-clamp-option-and-when-do-you-use-it)
- [131: How do you invert a scale to get a data value from a pixel position?](#131-how-do-you-invert-a-scale-to-get-a-data-value-from-a-pixel-position)
- [132: What is the difference between scale.nice and scale.domain with explicit values?](#132-what-is-the-difference-between-scalenice-and-scaledomain-with-explicit-values)
- [133: How do you build a dashboard where charts filter each other?](#133-how-do-you-build-a-dashboard-where-charts-filter-each-other)
- [134: How do you show live streaming data in a D3 line chart?](#134-how-do-you-show-live-streaming-data-in-a-d3-line-chart)
- [135: How do you keep a large geographic map fast?](#135-how-do-you-keep-a-large-geographic-map-fast)
- [136: How do you draw a map to canvas with D3?](#136-how-do-you-draw-a-map-to-canvas-with-d3)
- [137: How do you use D3 in a Web Worker?](#137-how-do-you-use-d3-in-a-web-worker)
- [138: How do you avoid layout thrashing when D3 measures text?](#138-how-do-you-avoid-layout-thrashing-when-d3-measures-text)
- [139: Why does my D3 chart show nothing?](#139-why-does-my-d3-chart-show-nothing)
- [140: What does it mean when an attribute is NaN in D3?](#140-what-does-it-mean-when-an-attribute-is-nan-in-d3)
- [141: How do you localize number and date formats in D3?](#141-how-do-you-localize-number-and-date-formats-in-d3)
- [142: How do you use TypeScript with D3?](#142-how-do-you-use-typescript-with-d3)
- [143: When should you not use D3?](#143-when-should-you-not-use-d3)
- [144: How does D3 compare with a React chart library like Recharts?](#144-how-does-d3-compare-with-a-react-chart-library-like-recharts)
- [145: How do you add a new element with an animation when it enters?](#145-how-do-you-add-a-new-element-with-an-animation-when-it-enters)
- [146: How do you animate a value that is not an attribute?](#146-how-do-you-animate-a-value-that-is-not-an-attribute)
- [147: How do you make a force layout with a fixed center and a ring of nodes?](#147-how-do-you-make-a-force-layout-with-a-fixed-center-and-a-ring-of-nodes)
- [148: How do you test an animation in D3?](#148-how-do-you-test-an-animation-in-d3)
- [149: How would you design a D3 component that other developers can reuse?](#149-how-would-you-design-a-d3-component-that-other-developers-can-reuse)
- [150: How do you choose between D3 transitions and CSS transitions?](#150-how-do-you-choose-between-d3-transitions-and-css-transitions)

---

# Easy Questions (1-50)

## 1: What is D3.js?

D3.js (short for Data-Driven Documents) is a JavaScript library for turning data into visual output in the browser. It binds data to DOM elements, usually SVG shapes, and then lets you position, style and animate those elements based on the data. It does not hide the DOM from you the way a chart library does, so you control every mark on the screen.

## 2: How is D3 different from a chart library like Chart.js?

Chart.js gives you a set of ready-made chart types that you configure with options. D3 gives you the building blocks (scales, shapes, layouts, axes, transitions) and you assemble the chart yourself. D3 takes more code to start, but you can make almost any visual, and the output is plain SVG or HTML that you can style with CSS.

## 3: How do you install D3 in a project?

Install the package from npm with `npm install d3`. In modern bundlers and in Node.js you then import what you need.

```js
import * as d3 from "d3";

// Or import only the modules you use to keep the bundle small
import { select, scaleLinear } from "d3";
```

## 4: Is D3 usable without a bundler?

Yes. The package also ships a UMD build that you can load with a script tag from a CDN. It then exposes a global `d3` object.

```html
<script src="https://cdn.jsdelivr.net/npm/d3@7"></script>
<script>
  d3.select("body").append("p").text("Hello from D3");
</script>
```

## 5: What does d3.select do?

`d3.select` takes a CSS selector or a DOM node and returns a selection that wraps the first matching element. The selection gives you methods such as `attr`, `style`, `text` and `on` that apply to that element. If nothing matches, the selection is empty and the methods do nothing.

## 6: What is the difference between d3.select and d3.selectAll?

`d3.select` returns a selection of one element (the first match). `d3.selectAll` returns a selection of every matching element. Methods like `attr` or `style` work on all elements in the selection when you call them.

```js
d3.select("h1").text("Title"); // changes the first h1
d3.selectAll("p").classed("note", true); // adds a class to every p
```

## 7: How do you set an attribute on an element with D3?

Use `selection.attr(name, value)`. The value can be a constant or a function that receives the datum, the index and the group. Calling `attr` with only a name returns the current value.

```js
const circle = d3.select("svg").append("circle");
circle.attr("cx", 50).attr("cy", 50).attr("r", 10);
```

## 8: How do you set inline CSS styles with D3?

Use `selection.style(name, value)` for inline styles. For CSS classes, use `selection.classed(name, boolean)`. Keeping the look in a stylesheet and toggling classes is usually easier to maintain than setting many styles from JavaScript.

```js
d3.select("rect").style("fill", "steelblue").classed("highlight", true);
```

## 9: What is the difference between text and html on a selection?

`selection.text(value)` sets the text content and escapes any HTML, so it is safe for user data. `selection.html(value)` parses the value as HTML. Use `html` only with trusted input, because untrusted markup can lead to cross-site scripting.

## 10: How do you add a new element to an existing element?

Call `selection.append(tagName)`. It creates a new element as the last child of each element in the selection and returns a selection of the new elements, so you can chain more calls on them.

```js
const svg = d3
  .select("body")
  .append("svg")
  .attr("width", 400)
  .attr("height", 300);
const g = svg.append("g").attr("transform", "translate(40, 20)");
```

## 11: What does selection.insert do?

`selection.insert(tagName, before)` adds a new element before an existing child. The `before` argument is a CSS selector or a function that returns the reference child. It is useful when order matters, for example when you want a background rectangle drawn under the other shapes.

## 12: How do you remove elements with D3?

Call `selection.remove()`. It takes the selected elements out of the DOM. To clear all children of an element, you can select them and remove them, or call `selection.selectAll("*").remove()`.

## 13: What does selection.data do?

`selection.data(array)` binds an array to the selected elements. D3 matches each item in the array to an element by index (or by a key function if you give one). After binding, `d.datum` for each element is the item it was matched to, and the selection is split into enter, update and exit parts.

## 14: What is the data join pattern?

The data join is the way D3 keeps DOM elements in sync with an array. You bind data with `selection.data`, then handle three cases: new items that need an element (enter), existing elements that match an item (update), and elements whose item is gone (exit). In D3 v6 and later, `selection.join` handles all three in one call.

## 15: What is the enter selection?

The enter selection holds the data items that have no matching DOM element yet. You get it from `selection.enter()` after calling `data`. You usually call `append` on it to create the missing elements.

```js
d3.select("svg")
  .selectAll("circle")
  .data([10, 20, 30])
  .enter()
  .append("circle")
  .attr("r", (d) => d);
```

## 16: What is the exit selection?

The exit selection holds elements whose data item was removed from the array. You get it from `selection.exit()` after calling `data`. You usually call `remove` on it.

## 17: What does selection.join do?

`selection.join(enter, update, exit)` handles the enter, update and exit steps in one call. The first argument creates new elements, the optional second argument updates existing ones, and the optional third argument animates or removes the leftovers. It returns the merged selection, so you can keep chaining.

```js
d3.select("ul")
  .selectAll("li")
  .data(items)
  .join("li")
  .text((d) => d.name);
```

## 18: Why do you need to pass a function to attr or text?

A function gets the datum (`d`), the index (`i`) and the nodes, so each element can get its own value. Without a function you set one fixed value for every element.

```js
circles.attr("cx", (d, i) => i * 40);
circles.attr("fill", (d) => (d.value > 50 ? "crimson" : "gray"));
```

## 19: What is the datum and how is it different from data?

The datum is the data item attached to one DOM element, and it is stored on the element. You read it with `d` inside callbacks, or with `selection.datum()`. `selection.data(...)` is the method that binds an array to a selection, while `datum` is the single value for each node.

## 20: What is a scale in D3?

A scale maps a value from a data domain to a range on screen. For example, a linear scale maps numbers between 0 and 100 to pixels between 0 and 500. Scales are functions, so you call them with a data value and get the screen position back.

## 21: How do you create a linear scale?

Use `d3.scaleLinear()`, then set the `domain` (input values) and the `range` (output values).

```js
const x = d3.scaleLinear().domain([0, 100]).range([0, 500]);

x(50); // 250
```

## 22: What is the difference between domain and range?

The domain is the set of input values, usually from your data. The range is the set of output values, usually pixel positions or colors. A scale maps values in the domain to values in the range.

## 23: What is a band scale used for?

`d3.scaleBand()` splits a range into evenly spaced bands, one for each category. Bar charts use it for the x position of each bar. Its `bandwidth()` method gives the width of each band.

```js
const x = d3
  .scaleBand()
  .domain(["Mon", "Tue", "Wed"])
  .range([0, 300])
  .padding(0.2);

x("Tue"); // start position of the Tue band
x.bandwidth(); // width of each band
```

## 24: When do you use scaleOrdinal?

Use `d3.scaleOrdinal()` to map discrete values to discrete outputs, such as category names to colors. Give it a list of colors as the range, and it returns the next color for each new value it sees.

```js
const color = d3.scaleOrdinal(d3.schemeTableau10);
color("apples"); // a color from the Tableau 10 scheme
```

## 25: What is a time scale?

`d3.scaleTime()` works like a linear scale, but the domain is made of `Date` objects. It is the usual choice for x axes that show dates or times.

## 26: What does nice do on a scale?

`scale.nice()` extends the domain to round values, so the axis ends on tidy numbers like 0 and 100 instead of 3.7 and 97.2. Call it before you draw axes.

## 27: How do you draw an axis in D3?

Create an axis generator with `d3.axisBottom(scale)`, `d3.axisLeft(scale)`, `d3.axisTop(scale)` or `d3.axisRight(scale)`, then call it on a group element. D3 creates the ticks, labels and the axis line inside that group.

```js
const x = d3.scaleLinear().domain([0, 100]).range([0, 400]);
svg.append("g").attr("transform", "translate(0, 300)").call(d3.axisBottom(x));
```

## 28: What does selection.call do?

`selection.call(fn, ...args)` passes the selection to a function and returns the selection, so you can keep chaining. Axes, zoom behaviors and drag behaviors are all applied with `call`.

## 29: How do you set the size of an SVG in D3?

Set the `width` and `height` attributes on the `svg` element, or set a `viewBox` so the drawing scales with its container. A common pattern is to set `viewBox` to `0 0 width height` and let CSS control the rendered size.

```js
const svg = d3
  .select("body")
  .append("svg")
  .attr("viewBox", [0, 0, 600, 400])
  .attr("width", "100%");
```

## 30: What is the margin convention used in D3 charts?

Many D3 examples define `margin = { top, right, bottom, left }` and create an inner `g` element translated by `(margin.left, margin.top)`. The drawable area is then the outer width minus left and right margins, and the outer height minus top and bottom margins. The axes and marks go inside the inner group, so the labels have room to fit.

```js
const margin = { top: 20, right: 20, bottom: 30, left: 40 };
const width = 640 - margin.left - margin.right;
const height = 400 - margin.top - margin.bottom;
const g = svg
  .append("g")
  .attr("transform", `translate(${margin.left}, ${margin.top})`);
```

## 31: How do you read a CSV file with D3?

Use `d3.csv(url, row)`. It returns a promise that resolves to an array of objects, one per row, with the header names as keys. All values are strings unless you pass a row function that converts them.

```js
const data = await d3.csv("/data/cities.csv", (d) => ({
  name: d.name,
  population: +d.population,
}));
```

## 32: What does d3.autoType do?

`d3.autoType` is a row conversion helper. It turns strings that look like numbers, dates or booleans into those types, and it leaves other strings alone. You can pass it straight to `d3.csv` or `d3.json` as the row function.

```js
const rows = await d3.csv("/data/sales.csv", d3.autoType);
```

## 33: How do you load JSON data with D3?

Use `d3.json(url)`. It fetches the URL, parses the JSON and returns a promise with the result. It uses the browser `fetch` API under the hood.

## 34: What does d3.extent return?

`d3.extent(array, accessor)` returns a two element array with the minimum and maximum values, `[min, max]`. It ignores `undefined`, `NaN` and `null` values, so it is handy for setting scale domains.

```js
const x = d3
  .scaleLinear()
  .domain(d3.extent(data, (d) => d.value))
  .range([0, width]);
```

## 35: What do d3.min, d3.max and d3.sum do?

They return the smallest value, the largest value and the total of an array. Each takes an optional accessor function. `d3.min` and `d3.max` skip `undefined`, `NaN` and `null`.

## 36: What is d3.format used for?

`d3.format(specifier)` returns a function that formats numbers as strings. The specifier follows a small pattern language, for example `",.0f"` gives a rounded number with thousands separators.

```js
const format = d3.format(",.0f");
format(1234567); // "1,234,567"
```

## 37: How do you format dates with D3?

Use `d3.timeFormat(pattern)` to turn a `Date` into a string, and `d3.timeParse(pattern)` to turn a string into a `Date`. The patterns use the same letters as `strftime`, such as `%Y` for the year and `%b` for the abbreviated month.

```js
const parse = d3.timeParse("%Y-%m-%d");
const format = d3.timeFormat("%d %b %Y");
format(parse("2026-12-09")); // "09 Dec 2026"
```

## 38: What is d3.line used for?

`d3.line()` builds a path string from an array of points. You give it x and y accessors, and it returns a function. Pass that function the data array, and it returns the `d` attribute value for an SVG `path`.

```js
const line = d3
  .line()
  .x((d) => x(d.date))
  .y((d) => y(d.value));

svg
  .append("path")
  .datum(data)
  .attr("fill", "none")
  .attr("stroke", "steelblue")
  .attr("d", line);
```

## 39: Why do you use datum instead of data for a line?

A line path is one element for the whole series, so you bind the whole array to one element with `datum`. Binding with `data` would make D3 create one path per item, which is not what you want for a line.

## 40: What is d3.area?

`d3.area()` builds the shape between two lines, such as the region under a line chart. You set the x value, and the y0 and y1 values for the bottom and top edges.

## 41: How do you draw a pie chart with D3?

Create a layout with `d3.pie()`, which turns numbers into start and end angles. Then create an arc generator with `d3.arc()`, which turns each angle pair into an SVG path string.

```js
const pie = d3.pie().value((d) => d.count);
const arc = d3.arc().innerRadius(0).outerRadius(120);

svg
  .selectAll("path")
  .data(pie(data))
  .join("path")
  .attr("d", arc)
  .attr("fill", (d, i) => d3.schemeTableau10[i]);
```

## 42: What does d3.arc do?

`d3.arc()` creates a function that draws an annular sector (a slice of a ring) as an SVG path string. Set `innerRadius` and `outerRadius` to control the ring, and `startAngle` and `endAngle` to control the slice. A pie or donut chart uses it to draw each slice.

## 43: How do you group data by a key in D3?

Use `d3.group(data, keyFn)`. It returns a `Map` from each key to an array of the items with that key. `d3.rollup` does the same but also aggregates each group with a reducer.

```js
const byRegion = d3.group(sales, (d) => d.region);
byRegion.get("North"); // array of rows for the North region
```

## 44: What does d3.rollup do?

`d3.rollup(data, reducer, keyFn)` groups the data and then applies a reducer function to each group. The result is a `Map` of keys to the reducer output. It is useful for totals or averages per category.

```js
const totals = d3.rollup(
  sales,
  (values) => d3.sum(values, (d) => d.amount),
  (d) => d.region,
);
```

## 45: What is d3.range used for?

`d3.range(start, stop, step)` returns an array of numbers from `start` up to, but not including, `stop`. It is handy for generating index lists or sample data.

```js
d3.range(0, 5); // [0, 1, 2, 3, 4]
d3.range(0, 10, 2); // [0, 2, 4, 6, 8]
```

## 46: How do you sort an array with D3?

You can use the native `Array.prototype.sort` with the comparator helpers `d3.ascending` and `d3.descending`. They compare values in ascending or descending order, and they sort `NaN` values to the end.

```js
const sorted = data.slice().sort((a, b) => d3.descending(a.value, b.value));
```

## 47: How do you get a color scheme in D3?

D3 ships with categorical schemes such as `d3.schemeTableau10`, and sequential and diverging interpolators such as `d3.interpolateViridis`. Use a categorical scheme for separate categories, and an interpolator for numbers that go from low to high.

```js
const color = d3.scaleSequential(d3.interpolateBlues).domain([0, 100]);
color(40); // a blue color for 40
```

## 48: How do you attach a click handler in D3?

Call `selection.on("click", handler)`. The handler gets the event as its first argument and the datum as its second. In D3 v6 and later, you read the event from the first argument, not from `d3.event`, which was removed.

```js
circles.on("click", (event, d) => {
  console.log("Clicked", d.name);
});
```

## 49: How do you get the mouse position inside an SVG with D3?

Use `d3.pointer(event, target)`. It returns `[x, y]` relative to the target element, which is usually the `g` group you draw in. Pass the group as the target so the coordinates match your scale domains.

```js
g.on("mousemove", (event) => {
  const [x, y] = d3.pointer(event, g.node());
});
```

## 50: How do you run a simple animation with D3?

Call `selection.transition()` to start a transition, then set the attributes you want to animate. Use `duration` for the length in milliseconds and `delay` to wait before starting.

```js
d3.selectAll("rect")
  .transition()
  .duration(800)
  .delay((d, i) => i * 50)
  .attr("height", (d) => y(d.value));
```

# Moderate Questions (51-100)

## 51: Why do you need a key function in data()?

Without a key, D3 matches data to elements by index. If the array is sorted or an item is removed from the middle, every element after that point gets the wrong datum and animations look wrong. A key function such as `d => d.id` matches each item to the element with the same id, no matter where it sits in the array.

```js
svg
  .selectAll("circle")
  .data(items, (d) => d.id)
  .join("circle");
```

## 52: How do you update existing elements when data changes?

Bind the new array with the same key, then set attributes on the merged selection that `join` returns. The update part runs for every element that already exists, so you can change its position, color or text there.

```js
const circles = svg
  .selectAll("circle")
  .data(items, (d) => d.id)
  .join(
    (enter) => enter.append("circle").attr("r", 0),
    (update) => update,
    (exit) => exit.remove(),
  );

circles.attr("cx", (d) => x(d.value));
```

## 53: What does selection.merge do?

`selection.merge(other)` combines the enter and update selections into one selection, so you can set attributes on all elements in one chain. With `join`, you rarely need `merge` because `join` already returns the merged selection.

## 54: How do you animate exit elements before removing them?

Pass a function as the third argument of `join` that starts a transition on the exiting elements, then removes them when the transition ends. `transition.remove()` removes the element at the end of the transition.

```js
.join(
  enter => enter.append("rect"),
  update => update,
  exit => exit.transition().duration(300)
    .attr("opacity", 0)
    .remove()
);
```

## 55: What does selection.transition return and how do you chain it?

`selection.transition()` returns a transition, which has the same methods as a selection for setting attributes, styles and text. You can chain `duration`, `delay` and `ease` on it. Each call to `attr` or `style` on a transition sets up an interpolation from the current value to the new one.

## 56: How do you run code when a transition finishes?

Use `transition.on("end", fn)`. The callback runs once for each element when its transition completes. Use `transition.on("start", fn)` to run code when it begins.

```js
bars
  .transition()
  .duration(500)
  .attr("height", (d) => innerHeight - y(d.value))
  .on("end", function () {
    d3.select(this).classed("done", true);
  });
```

## 57: What is an easing function and how do you set one?

An easing function changes the speed of a transition over time, so it does not move at a constant rate. Set it with `transition.ease(fn)`. D3 includes easing functions such as `d3.easeCubicOut`, `d3.easeBounceOut` and `d3.easeElasticOut`, and the default is `d3.easeCubic`.

## 58: What happens when you start a new transition on an element that is already moving?

D3 interrupts the active transition on that element and starts the new one from the current state. Transitions with the same name replace each other. If you want two transitions at once on one element, give them different names with `transition(name)`.

```js
rect.transition("fade").style("opacity", 0.3);
rect.transition("grow").attr("height", 120);
```

## 59: How do you interrupt a running transition?

Call `selection.interrupt(name)`. It stops the active transition on those elements and leaves the attributes where they are. Use it when a user action should cancel an animation in progress.

## 60: How does d3.interpolate work?

`d3.interpolate(a, b)` returns a function that takes a number `t` from 0 to 1 and returns a value between `a` and `b`. D3 uses it for transitions, and you can call it yourself to animate custom values such as colors or strings with numbers in them.

```js
const mix = d3.interpolate("#ff0000", "#0000ff");
mix(0.5); // a purple in between the two colors
```

## 61: How do you add zoom and pan to a chart?

Create a zoom behavior with `d3.zoom()`, set a scale extent, handle the `zoom` event, and call the behavior on an SVG element. In the handler, read `event.transform` and apply it to the group that holds your marks. Rescale the axes too, using `event.transform.rescaleX(x)`.

```js
const zoom = d3
  .zoom()
  .scaleExtent([1, 8])
  .on("zoom", (event) => {
    g.attr("transform", event.transform);
  });

svg.call(zoom);
```

## 62: What does zoom.scaleExtent do?

`zoom.scaleExtent([min, max])` limits how far a user can zoom in or out. For example, `[1, 8]` stops the zoom at 1 times and at 8 times the original size.

## 63: How do you make an element draggable with D3?

Create a drag behavior with `d3.drag()`, set its `on("drag", ...)` handler, and call it on the elements. In the handler, `event.x` and `event.y` give the new position, and you can update the element's `cx` and `cy` from them.

```js
const drag = d3.drag().on("drag", (event, d) => {
  d.x = event.x;
  d.y = event.y;
  d3.select(event.sourceEvent.target).attr("cx", d.x).attr("cy", d.y);
});

circles.call(drag);
```

## 64: What is d3.brush?

`d3.brush()` lets the user select a rectangular area of a chart by dragging. It emits events with the selected area, which you can use to filter other charts. Use `d3.brushX()` for a one-dimensional selection along the x axis.

## 65: What is d3.forceSimulation used for?

A force simulation moves nodes on screen by applying physical forces, such as attraction, repulsion and collision, on each tick. It is the usual tool for network graphs and clustered bubble layouts. You add forces with `simulation.force(name, force)` and read the new positions on each `tick` event.

## 66: How do you create a basic force-directed graph?

Create a simulation with `d3.forceSimulation(nodes)`, add a link force and a charge force, and update the positions on each tick.

```js
const simulation = d3
  .forceSimulation(nodes)
  .force(
    "link",
    d3
      .forceLink(links)
      .id((d) => d.id)
      .distance(40),
  )
  .force("charge", d3.forceManyBody().strength(-120))
  .force("center", d3.forceCenter(width / 2, height / 2))
  .on("tick", () => {
    link
      .attr("x1", (d) => d.source.x)
      .attr("y1", (d) => d.source.y)
      .attr("x2", (d) => d.target.x)
      .attr("y2", (d) => d.target.y);
    node.attr("cx", (d) => d.x).attr("cy", (d) => d.y);
  });
```

## 67: What does forceCollide do?

`d3.forceCollide(radius)` keeps nodes from overlapping. It pushes apart any two nodes whose circles would touch, using each node's radius. It is often added to bubble layouts so the bubbles do not stack on top of each other.

## 68: How do you fix a node in place in a force simulation?

Set its `fx` and `fy` properties. A node with a fixed position is not moved by the forces. Set both to `null` to let it move again.

```js
function dragstarted(event, d) {
  d.fx = d.x;
  d.fy = d.y;
}
```

## 69: How do you wake a force simulation after a drag?

Call `simulation.alphaTarget(0.3).restart()` when a drag starts, and `simulation.alphaTarget(0)` when it ends. `alpha` is the simulation's energy level. Raising it keeps the simulation running while the user drags a node.

## 70: What does d3.geoPath do?

`d3.geoPath(projection)` turns GeoJSON features into SVG path strings. You pass the feature to the path generator, and it returns the `d` attribute value. Without a projection, it draws the coordinates as they are.

```js
const projection = d3.geoMercator().fitSize([width, height], countries);
const path = d3.geoPath(projection);

svg.selectAll("path").data(countries.features).join("path").attr("d", path);
```

## 71: What is a projection in D3 geo?

A projection maps longitude and latitude to x and y positions on a flat surface. D3 includes projections such as `d3.geoMercator()`, `d3.geoAlbers()` and `d3.geoOrthographic()`. The orthographic projection gives a globe look, while Mercator keeps angles but distorts area near the poles.

## 72: How do you fit a map to the size of an SVG?

Call `projection.fitSize([width, height], geojson)`. It sets the scale and translation so the whole feature collection fits inside the given box. `fitExtent` does the same with margins.

## 73: How do you build a hierarchy from flat data?

Use `d3.stratify()` with an `id` accessor and a `parentId` accessor. It returns a hierarchy node, and you can then call `.sum()` or `.count()` and pass it to a layout such as `d3.treemap` or `d3.tree`.

```js
const root = d3
  .stratify()
  .id((d) => d.name)
  .parentId((d) => d.parent)(flatData)
  .sum((d) => d.size);
```

## 74: What layouts does D3 provide for hierarchical data?

D3 includes `d3.tree` and `d3.cluster` for node-link diagrams, `d3.treemap` for area-based rectangles, `d3.pack` for circle packing, and `d3.partition` for sunbursts and icicle charts. Each one takes a hierarchy and sets positions on its nodes.

## 75: How do you draw a treemap with D3?

Create a treemap layout, call it on a hierarchy that has summed values, and draw one rectangle for each leaf node.

```js
const treemap = d3.treemap().size([width, height]).padding(2);
const leaves = treemap(root).leaves();

svg
  .selectAll("rect")
  .data(leaves)
  .join("rect")
  .attr("x", (d) => d.x0)
  .attr("y", (d) => d.y0)
  .attr("width", (d) => d.x1 - d.x0)
  .attr("height", (d) => d.y1 - d.y0);
```

## 76: What is d3.stack used for?

`d3.stack()` turns a list of series into stacked values, where each series starts where the one below it ends. It is the standard way to build stacked bar and stacked area charts. Set the keys with `stack.keys()`, and the result has `[y0, y1]` pairs for each data point.

```js
const stack = d3.stack().keys(["apples", "pears", "plums"]);
const series = stack(data); // one array per key, each with [y0, y1] pairs
```

## 77: How do you make a histogram with D3?

Use `d3.bin()` to split numeric values into buckets. It returns an array of bins, and each bin has `x0`, `x1` and the values inside it. Set the thresholds with `.thresholds(n)` or `.domain(...)`.

```js
const bin = d3.bin().thresholds(20);
const bins = bin(values);

const y = d3
  .scaleLinear()
  .domain([0, d3.max(bins, (d) => d.length)])
  .range([height, 0]);
```

## 78: What is the difference between scaleQuantize, scaleQuantile and scaleThreshold?

`scaleQuantize` splits a continuous domain into equal-width buckets and maps each bucket to one range value. `scaleQuantile` splits the data so each bucket holds about the same number of values. `scaleThreshold` lets you set the exact cut points yourself. All three return discrete outputs for continuous input, which makes them good for choropleth colors.

## 79: When do you use scalePoint?

`d3.scalePoint()` is a band scale with no width. Each category gets a single position, which suits line charts or dot plots where you do not need bars. It is set up like `scaleBand` and has `padding` but no `bandwidth`.

## 80: How do you control the number of ticks on an axis?

Call `axis.ticks(count)` to ask for about that many ticks. D3 picks round values near that count. Use `axis.tickValues(array)` when you need exact ticks.

```js
const axis = d3.axisBottom(x).ticks(5);
```

## 81: How do you format tick labels on an axis?

Set `axis.tickFormat(fn)`, where `fn` is a function that takes a value and returns a string. You can use `d3.format` or `d3.timeFormat` for the formatting.

```js
d3.axisLeft(y).tickFormat(d3.format("$,.0f"));
```

## 82: How do you make a chart responsive to its container size?

Measure the container's width when it changes, then rebuild or redraw the chart with the new size. A `ResizeObserver` gives you the width without polling. Keeping the SVG's `viewBox` and letting it scale is the simplest option when you do not need to change the layout.

```js
const observer = new ResizeObserver(([entry]) => {
  const width = entry.contentRect.width;
  draw(width);
});
observer.observe(container);
```

## 83: How do you build a tooltip in D3?

Add an absolutely positioned `div` to the page, show it on `mouseover` and hide it on `mouseout`. Move it to the pointer position with the event's `pageX` and `pageY` values, and set its text from the datum.

```js
const tooltip = d3.select("body").append("div").attr("class", "tooltip");

bars
  .on("mouseover", (event, d) => {
    tooltip
      .style("opacity", 1)
      .html(`<strong>${d.name}</strong>: ${d.value}`)
      .style("left", `${event.pageX + 12}px`)
      .style("top", `${event.pageY - 20}px`);
  })
  .on("mouseout", () => tooltip.style("opacity", 0));
```

Note that the `html` call inserts markup, so only use it with data you trust, or escape the values first.

## 84: What does selection.each do?

`selection.each(fn)` runs a function once for each element in the selection. The function receives the datum, the index and the node. It is useful when you need to run code that does not return a value, or when you need direct access to the DOM node.

## 85: What does selection.filter do?

`selection.filter(selector or fn)` returns a new selection with only the elements that match. You can pass a CSS selector string or a function that returns true for the items you want to keep. Use it to work on a subset without changing the original selection.

## 86: What does selection.raise do?

`selection.raise()` moves the selected elements to the end of their parent, which puts them on top of their siblings in SVG. `lower()` moves them to the start. Use `raise` to bring a hovered bar or node in front of the others.

## 87: What is d3.dispatch?

`d3.dispatch(...names)` creates an event emitter with the names you list. You call `dispatch.call(name, context, args)` to fire an event, and other code subscribes with `dispatch.on(name, fn)`. Many D3 components, such as brushes and simulations, use it internally.

```js
const dispatch = d3.dispatch("select");
dispatch.on("select", (item) => console.log("Selected", item.name));
dispatch.call("select", null, { name: "Oslo" });
```

## 88: How do you compare two colors or parse a color with D3?

`d3.color(value)` parses a CSS color string and returns an object with `r`, `g`, `b` and `opacity`. Call `.formatHex()` or `.formatRgb()` to turn it back into a string. You can also call `.brighter()` and `.darker()` on it.

```js
d3.color("steelblue").darker(0.5).formatHex();
```

## 89: How do you draw a line with a curve in D3?

Set the curve on the line generator with `line.curve(fn)`. D3 includes curves such as `d3.curveLinear` (the default), `d3.curveMonotoneX` for smooth lines that never overshoot, `d3.curveStep` for step charts and `d3.curveCardinal` for smooth lines.

```js
const line = d3
  .line()
  .x((d) => x(d.date))
  .y((d) => y(d.value))
  .curve(d3.curveMonotoneX);
```

## 90: How do you draw a point marker with D3?

Use `d3.symbol()` with a type such as `d3.symbolCircle`, `d3.symbolSquare` or `d3.symbolTriangle`, and a size. Its output is a path string, so you can set it as the `d` attribute of a `path` element.

```js
const symbol = d3.symbol().type(d3.symbolTriangle).size(120);
svg.append("path").attr("d", symbol());
```

## 91: How do you check if a selection is empty?

Call `selection.empty()`. It returns true when the selection has no elements. You can also check `selection.size()`, which returns the count.

## 92: How do you get the DOM node of a selection?

Use `selection.node()` to get the first DOM element, or `selection.nodes()` to get an array of all of them. Use `d3.select(node)` to wrap a DOM node back in a selection.

## 93: What is d3.selectChildren?

`selection.selectChildren(selector)` selects the direct children of each element in the selection, optionally filtered by a selector. It is a cleaner way than `selectAll(":scope > *")` and it was added in D3 v7.

```js
const rows = tbody.selectChildren("tr");
```

## 94: How do you create a Sankey diagram with D3?

The core `d3` bundle does not include Sankey. Use the separate `d3-sankey` package, which computes node and link positions from your graph data. You then draw nodes as rectangles and links as paths using `sankeyLinkHorizontal()`.

```js
import { sankey, sankeyLinkHorizontal } from "d3-sankey";

const { nodes, links } = sankey()
  .nodeWidth(15)
  .nodePadding(10)
  .extent([
    [0, 0],
    [width, height],
  ])({ nodes, links });
```

## 95: What is d3.chord used for?

`d3.chord()` computes the groups and ribbons for a chord diagram, which shows flows between a set of entities in a matrix. Pair it with `d3.ribbon()` to draw the curved bands and `d3.arc()` to draw the outer groups.

## 96: How do you use D3 with React?

React and D3 both want to control the DOM, so split the work. A common approach is to let React render the `svg` element and its container, and use a `ref` with D3 to draw the marks inside it. Keep D3 out of the React render path, and run it in `useEffect` with the cleanup that removes the old marks.

## 97: How do you test D3 code?

Most D3 code can be tested in a browser-like environment such as jsdom, or in a real browser with Playwright. Scales, layouts and formatters are pure functions, so you can unit test them without a DOM. For drawing code, check the attributes on the elements after you run the function.

```js
import { scaleLinear } from "d3";
import { test, expect } from "vitest";

test("maps 50 to the middle of the range", () => {
  const x = scaleLinear().domain([0, 100]).range([0, 400]);
  expect(x(50)).toBe(200);
});
```

## 98: How do you handle a failed CSV load?

`d3.csv` returns a promise, so wrap the call in `try` and `catch`, or use `.catch`. D3 rejects the promise when the request fails or the file cannot be parsed, and you can show a message in the page.

```js
try {
  const rows = await d3.csv("/data/sales.csv", d3.autoType);
  draw(rows);
} catch (error) {
  console.error("Could not load data", error);
}
```

## 99: What does d3.interpolateString do?

`d3.interpolateString(a, b)` interpolates between two strings that contain numbers, such as SVG path data or CSS values like `"10px solid"`. It finds the numbers in both strings and interpolates each one, keeping the text between them. This is what makes transitions on `d` attributes work.

## 100: Why does a transition on a path's d attribute sometimes look wrong?

Interpolation works on the numbers in the string, so both paths must have the same structure, with the same commands and the same number of points. If one path has more points, D3 cannot match them and the shape jumps. Keep the number of points constant, or pad the shorter path with extra points before you animate it.

# Advanced Questions (101-150)

## 101: How does a D3 selection store its elements internally?

A selection holds an array of groups, and each group is an array of DOM nodes (or `null` for gaps). It also keeps a `_parents` array that points to the parent node of each group. Methods like `append` or `select` loop over these groups and return new selections that share the same structure. This is why a selection is cheap to create, and why methods can chain without copying the DOM.

## 102: Where does D3 store the bound data?

D3 sets a property named `__data__` on each DOM node that has data. The `datum` method reads and writes that property. Because it lives on the node, the data stays with the element even when you move or reorder it in the DOM.

## 103: How does the data join match items to elements when you pass a key?

`selection.data(array, key)` builds a map from the key of each existing node to that node, and another map from the key of each new item. It then walks the array and matches items to nodes by key. Items with no matching node go to enter, nodes with no matching item go to exit, and the rest are update. Without a key, it matches by index.

## 104: What is the difference between a duplicate key and a missing key in a data join?

If two items return the same key, D3 treats the second one as unmatched and puts it in enter, so you may see extra elements or stale data. A missing key (`undefined`) causes the same issue. Make sure the key is unique and stable, for example a database id, not an array index or a random value.

## 105: How does D3 schedule transitions internally?

D3 uses `d3.timer` to run a single shared animation loop. Each transition is stored with a start time, a duration and an easing function. On each frame, the timer calls each active transition, which computes the eased time `t` and calls its interpolators. Transitions that finish are removed from the schedule.

## 106: What is d3.timer and when should you use it?

`d3.timer(callback)` runs a callback on every animation frame, based on `requestAnimationFrame`, until you call `timer.stop()`. The callback gets the elapsed time, and it can return true to stop itself. Use it for custom animations that are not simple attribute transitions, such as a canvas render loop.

```js
const timer = d3.timer((elapsed) => {
  draw(elapsed);
  if (elapsed > 5000) timer.stop();
});
```

## 107: How would you animate a canvas chart with D3?

Use `d3.timer` or the built-in interpolators to compute values for each frame, then clear the canvas and redraw. Keep the drawing code in a function that takes the current progress, so you do not need the DOM at all. D3 shape generators such as `d3.line` accept a canvas context through `.context(ctx)`.

```js
const ctx = canvas.node().getContext("2d");
const line = d3
  .line()
  .x((d) => x(d.x))
  .y((d) => y(d.y))
  .context(ctx);

function render(progress) {
  ctx.clearRect(0, 0, width, height);
  ctx.beginPath();
  line(data.slice(0, Math.floor(data.length * progress)));
  ctx.stroke();
}
```

## 108: When should you switch from SVG to canvas?

SVG keeps one DOM node per mark, so the browser slows down once you have many thousands of elements, mainly because of layout and event handling. Canvas draws pixels with no per-mark nodes, so it handles tens of thousands of points well. Switch when the chart has so many marks that frame rate drops, and when you do not need per-element CSS or accessibility.

## 109: How do you handle hover on a large canvas scatter plot?

You cannot attach event listeners to individual canvas pixels. Instead, build a `d3.quadtree` from the points, and on `mousemove` use `tree.find(x, y, radius)` to get the nearest point in the pointer's area. This runs in logarithmic time and keeps hover fast with large data.

```js
const tree = d3
  .quadtree()
  .x((d) => x(d.value))
  .y((d) => y(d.score))
  .addAll(points);

canvas.on("mousemove", (event) => {
  const [mx, my] = d3.pointer(event);
  const nearest = tree.find(mx, my, 10);
});
```

## 110: What is d3.Delaunay used for?

`d3.Delaunay` computes a Delaunay triangulation of a set of points, and its `voronoi` method computes the Voronoi diagram. A Voronoi diagram makes a cell for each point that covers the area closest to it. It is a common way to make hover areas for scatter plots, because each cell can catch the mouse for its nearest point.

```js
const delaunay = d3.Delaunay.from(
  points,
  (d) => x(d.x),
  (d) => y(d.y),
);
const voronoi = delaunay.voronoi([0, 0, width, height]);

svg
  .selectAll("path")
  .data(points)
  .join("path")
  .attr("d", (d, i) => voronoi.renderCell(i));
```

## 111: How do you reduce the cost of a force simulation with many nodes?

Each tick of `forceManyBody` looks at every pair of nodes by default, which is expensive. Set `forceManyBody().theta(0.9)` to use a Barnes-Hut approximation, or limit the distance with `distanceMax`. Also tune `alphaDecay` so the simulation settles sooner, and call `simulation.stop()` after a fixed number of ticks if you do not need animation.

## 112: What does alphaDecay and velocityDecay control?

`alphaDecay` sets how quickly the simulation cools down. The default gives about 300 ticks before the simulation stops. `velocityDecay` is the friction applied to node velocities, so a higher value makes nodes settle faster and move less.

## 113: How do you run a force layout synchronously and avoid animation?

Create the simulation with `d3.forceSimulation(nodes).stop()`, then call `simulation.tick(n)` in a loop. Each call runs one step, and the nodes get their final `x` and `y` values without a rendering loop. Draw the result once after the loop.

```js
const simulation = d3
  .forceSimulation(nodes)
  .force("charge", d3.forceManyBody())
  .force("center", d3.forceCenter(width / 2, height / 2))
  .stop();

for (let i = 0; i < 300; i++) simulation.tick();
```

## 114: What can cause a memory leak in a D3 chart?

Common causes are a force simulation or timer that keeps running after the chart is removed, event listeners on the window or document that are never removed, and a `ResizeObserver` that is still watching a container that no longer exists. Stop the simulation, call `timer.stop()`, call `observer.disconnect()`, and remove the listeners when the component unmounts.

## 115: How do you clean up a D3 chart in a single page app?

Keep references to the timers, simulations, observers and listeners you create. When the view is destroyed, stop them, remove the global listeners, and remove the SVG with `svg.remove()`. A cleanup function returned from React's `useEffect` is a common place for this.

## 116: How does zoom store the current transform?

`d3.zoom` stores a `zoomTransform` on each element it is applied to, as an object with `k` (scale), `x` and `y` (translation). You read it with `d3.zoomTransform(node)`, and you can restore it with `svg.call(zoom.transform, d3.zoomIdentity.translate(x, y).scale(k))`. This is how you reset the zoom or keep it when the data changes.

## 117: How do you update the axes when a user zooms?

In the zoom handler, create a rescaled copy of the scale with `event.transform.rescaleX(x)` and redraw the axis with that copy. The original scale stays the same, so each zoom starts from the full domain.

```js
const zoom = d3.zoom().on("zoom", (event) => {
  const xz = event.transform.rescaleX(x);
  gx.call(d3.axisBottom(xz));
  points.attr("transform", event.transform);
});
```

## 118: Why do you use a copy of the scale when zooming?

`rescaleX` returns a new scale with a new domain and leaves the original scale alone. If you changed the original scale's domain on every zoom event, the next zoom would start from the already zoomed domain and the view would drift. Keeping the base scale unchanged means each zoom is computed from the full data range.

## 119: How do you make a D3 chart accessible?

Give the SVG a `role="img"` and an `aria-label` that summarizes the chart, or use `role="graphics-document"` with `<title>` and `<desc>` elements for longer text. Add a data table or a text summary for screen reader users, and make interactive elements focusable with `tabindex` and handle the keyboard events, not only mouse events. Keep color contrast high and do not rely on color alone to encode meaning.

```js
svg
  .attr("role", "img")
  .attr("aria-label", "Bar chart of monthly sales for 2026");
```

## 120: How do you make a bar chart keyboard navigable?

Set `tabindex` on each bar, handle `keydown` for the arrow keys to move focus, and show a tooltip or highlight when a bar gets focus. Keep the tab order in the same order as the data, and make the focus style visible.

## 121: Why is using html with user data a security risk?

`selection.html` parses the string as HTML, so any `<script>` or event handler attribute in it can run in the page. If a label or tooltip includes user text, that text can run code in other users' browsers. Use `text` for plain values, and build nested markup with `append` calls when you need structure.

## 122: How can you render a D3 chart on the server?

Run D3 in Node.js with a DOM implementation such as jsdom, create the SVG in a fake document, and then serialize it. For text-only layouts, you can skip the DOM and use the pure functions such as scales, shape generators and layouts. Many server renderers do the layout in Node and send the SVG markup to the client.

```js
import { JSDOM } from "jsdom";
import * as d3 from "d3";

const dom = new JSDOM("<body></body>");
const body = d3.select(dom.window.document.body);
const svg = body.append("svg").attr("width", 300).attr("height", 150);
svg.append("circle").attr("cx", 50).attr("cy", 50).attr("r", 20);
console.log(body.html());
```

## 123: What is a hydration mismatch with D3 in a server rendered app?

When the server sends the chart markup and the client draws it again, the two can disagree in size or order. React then warns about a mismatch. A common fix is to render the chart only on the client, after mount, so the server sends an empty container and the client fills it in.

## 124: How do you handle time zones in a D3 time axis?

`d3.timeFormat` and `d3.scaleTime` work in the local time zone of the browser. If you need the same output for every user, use the UTC versions: `d3.utcFormat`, `d3.utcParse`, `d3.scaleUtc` and `d3.utcDay`. Pick one approach for the whole chart, so the ticks and tooltips do not show different days.

## 125: How do you do calendar based bins in D3?

Use `d3.timeDay`, `d3.timeWeek`, `d3.timeMonth` and the other time intervals with `interval.range(start, stop)` to get all the dates in a period. You can then group the data by date with `d3.rollup` and use `d3.timeWeek.count` or `d3.timeWeek.floor` to place each value into its cell. This is the usual way to build a calendar heatmap.

## 126: What changed when moving from D3 v5 to v6?

The biggest change was that D3 v6 made the event API explicit. Event handlers receive the event as the first argument, so `d3.event` was removed. `d3.mouse` and `d3.touch` were replaced by `d3.pointer` and `d3.pointers`. Loading functions such as `d3.csv` and `d3.json` became promise based, and the old callback style was removed. Several helpers for collections were removed too, such as `d3.nest` (use `d3.group`) and `d3.keys` (use `Object.keys`).

## 127: What changed when moving from D3 v6 to v7?

D3 v7 is published as an ES module package, which makes it easier to import with bundlers and modern Node.js. The selection methods `selectChild` and `selectChildren` were added. The `selection.on` listener signature stayed the same, so most v6 code runs unchanged, but the package now requires browsers that support ES2015 and later. Check the official CHANGES file for the full list before you upgrade a large project.

## 128: How do you replace d3.nest in newer code?

Use `d3.group` for a nested grouping and `d3.rollup` for a grouping with a reducer. Both return `Map` objects, not plain objects, so use `.get(key)` and `.entries()` where you used property access before. For deeper nesting, pass several key functions to `d3.group`.

```js
const byYearAndRegion = d3.group(
  rows,
  (d) => d.year,
  (d) => d.region,
);
```

## 129: Why does D3 import only the modules you use in a modern bundle?

The `d3` package is a set of smaller packages such as `d3-selection`, `d3-scale` and `d3-shape`. With ES modules and tree shaking, a bundler only includes the functions you import from `d3`. Importing `import * as d3 from "d3"` in a bundle can make the size larger in some setups, so it is better to import named functions when bundle size matters.

## 130: What is a scale's clamp option and when do you use it?

`scale.clamp(true)` forces outputs to stay inside the range, so a value above the domain maximum returns the range maximum instead of a value outside the chart. It is useful for color scales and for any scale where out of range values would draw outside the plot area.

## 131: How do you invert a scale to get a data value from a pixel position?

Use `scale.invert(pixel)` on a continuous scale such as `scaleLinear` or `scaleTime`. It returns the data value for that position. Band and ordinal scales have no inverse, so for those you find the index from the pixel position yourself.

```js
svg.on("mousemove", (event) => {
  const [px] = d3.pointer(event, g.node());
  const value = x.invert(px);
});
```

## 132: What is the difference between scale.nice and scale.domain with explicit values?

`nice` extends the domain to round values chosen by D3, based on the number of ticks it would draw. An explicit domain uses exactly the values you give. Use `nice` when you want clean axis ends, and an explicit domain when the values must match a fixed scale across several charts.

## 133: How do you build a dashboard where charts filter each other?

Use brushing and linking. Each chart listens for brush events, computes a filtered subset of the data, and redraws the other charts with that subset. Keep the full dataset in one place, and store the current filter as state. Use `d3.dispatch` or a small store so the charts do not need to know about each other directly.

## 134: How do you show live streaming data in a D3 line chart?

Keep a fixed window of recent points in an array. When a new point arrives, push it, drop the oldest point, update the x scale domain to the new window, and redraw the line with a transition. Keeping the window size fixed keeps the render cost constant.

```js
function pushPoint(point) {
  data.push(point);
  if (data.length > 200) data.shift();
  x.domain(d3.extent(data, (d) => d.time));
  path.datum(data).attr("d", line);
}
```

## 135: How do you keep a large geographic map fast?

Use TopoJSON instead of GeoJSON when you can, because the shared borders are stored once and the files are smaller. Simplify the geometry before you load it, reduce the number of decimal places, and draw with canvas when there are many shapes. Use `d3.geoPath` with a canvas context for the best speed on big maps.

## 136: How do you draw a map to canvas with D3?

Create the path generator with a canvas context and call it for each feature inside a function that draws the whole map. Clear the canvas before each draw, and redraw the map when the zoom or projection changes.

```js
const context = canvas.node().getContext("2d");
const path = d3.geoPath(projection, context);

function draw() {
  context.clearRect(0, 0, width, height);
  context.beginPath();
  path(countries);
  context.stroke();
}
```

## 137: How do you use D3 in a Web Worker?

Layout and math code, such as force simulations, tree layouts and data grouping, does not need the DOM, so it can run in a worker. Send the data to the worker, compute the positions, and send back the results. Do the drawing on the main thread, or use `OffscreenCanvas` in the worker if the browser supports it.

## 138: How do you avoid layout thrashing when D3 measures text?

Reading layout values such as `getBBox`, `getComputedTextLength` or `offsetWidth` forces the browser to calculate layout. If you read and write in turns, each write invalidates the layout and the next read is slow. Measure all the text first in one loop, store the values, and then set the attributes in a second loop.

## 139: Why does my D3 chart show nothing?

The most common causes are an SVG with no size, a `NaN` value in an attribute, and an element that was appended to the wrong parent. Check that the `svg` has a width and height, log the scale outputs for the first datum, and inspect the elements in the browser DevTools. A scale with an empty or invalid domain often returns `NaN`, which the browser ignores.

## 140: What does it mean when an attribute is NaN in D3?

It means a value in your calculation was not a number, usually because the data was a string, a date that did not parse, or a missing field. Use `+d.value` or `d3.autoType` to convert the data, and check your `d3.timeParse` formats. The browser does not show an error for a `NaN` attribute, which is why it can be hard to spot.

## 141: How do you localize number and date formats in D3?

Use `d3.formatLocale` to create number formats for a locale, and `d3.timeFormatLocale` for date names and patterns. Both take an object with the decimal point, the thousands separator and the names of the months and days. This lets you show `1.234,5` for German users without changing the chart code.

## 142: How do you use TypeScript with D3?

Install the community type definitions with `npm install --save-dev @types/d3` and import from `d3` as usual. Typed selections and accessors can catch mistakes, such as a wrong datum type inside `attr`, but you may need to add generic types for complex joins. Keep the datum type in one interface and use it in every accessor.

## 143: When should you not use D3?

D3 is a low level toolkit, so it takes more code than a chart library for simple charts. If you need a standard bar or line chart quickly, a higher level library such as Chart.js, Recharts or Observable Plot is usually faster to build and maintain. Use D3 when you need custom visuals, unusual layouts or full control over every element.

## 144: How does D3 compare with a React chart library like Recharts?

Recharts renders the chart as React components, so it fits well with React state and props. D3 gives you the math and the DOM control, and you choose whether React or D3 owns the DOM. For custom visuals, D3 is more flexible. For standard charts inside a React app, a React chart library is usually simpler to maintain.

## 145: How do you add a new element with an animation when it enters?

In the enter function of `join`, set the starting attributes, then transition to the final values. The element appears with the start state and animates to its place.

```js
svg
  .selectAll("circle")
  .data(items, (d) => d.id)
  .join((enter) =>
    enter
      .append("circle")
      .attr("r", 0)
      .call((c) => c.transition().duration(400).attr("r", 8)),
  );
```

## 146: How do you animate a value that is not an attribute?

Use `transition.tween` to run your own interpolation. The tween function gets the datum and returns a function that receives the eased time `t`. Use it for values such as a counter, a text label or a custom property.

```js
d3.select("#total")
  .transition()
  .duration(1000)
  .tween("text", function () {
    const start = 0;
    const end = 1234;
    const mix = d3.interpolateNumber(start, end);
    return (t) => {
      this.textContent = d3.format(",.0f")(mix(t));
    };
  });
```

## 147: How do you make a force layout with a fixed center and a ring of nodes?

Use `d3.forceRadial` to pull nodes to a circle of a given radius around the center, and `d3.forceCollide` to stop them overlapping. Combine it with `d3.forceX` and `d3.forceY` if you need nodes pulled toward a specific position for each category.

## 148: How do you test an animation in D3?

Transitions depend on time, so tests can be slow or flaky. Make the duration a parameter, and set it to zero in tests. Or use fake timers in the test runner and advance them. Test the end state of the attributes rather than the frames in between.

## 149: How would you design a D3 component that other developers can reuse?

Expose a function that returns a chart, the same pattern used in the D3 examples. The function takes the container and options, and it returns an object with methods such as `update(data)` and `destroy()`. Keep the data, the size and the colors as options, and avoid global state, so several instances can live on one page.

```js
export function barChart(container, options = {}) {
  const svg = d3.select(container).append("svg");
  function update(data) {
    // join and draw here
  }
  function destroy() {
    svg.remove();
  }
  return { update, destroy };
}
```

## 150: How do you choose between D3 transitions and CSS transitions?

CSS transitions are simple and good for a single property on one element, such as a hover color. D3 transitions are better when you need to change many elements from data, use custom easing, chain or sequence animations, or interpolate values that CSS cannot handle, such as path data. Mixing both on the same property causes conflicts, so pick one owner for each property.
