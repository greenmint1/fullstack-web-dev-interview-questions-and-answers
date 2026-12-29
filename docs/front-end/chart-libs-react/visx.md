# visx Interview Questions and Answers

_Last updated: December 29, 2026_

This file has 150 interview questions and answers about visx: 50 easy, 50 moderate, and 50 advanced. The answers target visx 4.0.0, the `@visx/*` packages and `@visx/xychart`, which require React 18 or 19. Code examples use TypeScript with React 19 function components and hooks.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is visx and who maintains it?](#1-what-is-visx-and-who-maintains-it)
- [2: How is visx different from Recharts or Chart.js?](#2-how-is-visx-different-from-recharts-or-chartjs)
- [3: Why does visx describe itself as low-level?](#3-why-does-visx-describe-itself-as-low-level)
- [4: What is the difference between installing @visx/visx and installing individual @visx packages?](#4-what-is-the-difference-between-installing-visxvisx-and-installing-individual-visx-packages)
- [5: Which React versions does visx 4 support?](#5-which-react-versions-does-visx-4-support)
- [6: What license is visx released under?](#6-what-license-is-visx-released-under)
- [7: Which @visx packages would you install for a basic bar chart?](#7-which-visx-packages-would-you-install-for-a-basic-bar-chart)
- [8: How do you import a scale from @visx/scale?](#8-how-do-you-import-a-scale-from-visxscale)
- [9: What does scaleLinear return in visx, and how is it used?](#9-what-does-scalelinear-return-in-visx-and-how-is-it-used)
- [10: What is the difference between a band scale and a point scale?](#10-what-is-the-difference-between-a-band-scale-and-a-point-scale)
- [11: What does the nice option do on a linear scale?](#11-what-does-the-nice-option-do-on-a-linear-scale)
- [12: How do you get tick values from a scale?](#12-how-do-you-get-tick-values-from-a-scale)
- [13: What is the Group component and why use it for margins?](#13-what-is-the-group-component-and-why-use-it-for-margins)
- [14: How do you draw a bar with @visx/shape Bar?](#14-how-do-you-draw-a-bar-with-visxshape-bar)
- [15: How do you draw a line with LinePath?](#15-how-do-you-draw-a-line-with-linepath)
- [16: What does AxisBottom do and how do you pass a scale to it?](#16-what-does-axisbottom-do-and-how-do-you-pass-a-scale-to-it)
- [17: How do you hide or format axis ticks?](#17-how-do-you-hide-or-format-axis-ticks)
- [18: How does ParentSize make a chart responsive?](#18-how-does-parentsize-make-a-chart-responsive)
- [19: What is useParentSize and how does it differ from ParentSize?](#19-what-is-useparentsize-and-how-does-it-differ-from-parentsize)
- [20: Why is withParentSize considered legacy?](#20-why-is-withparentsize-considered-legacy)
- [21: How do you add a linear gradient fill in visx?](#21-how-do-you-add-a-linear-gradient-fill-in-visx)
- [22: How do you create a tooltip with useTooltip?](#22-how-do-you-create-a-tooltip-with-usetooltip)
- [23: What does localPoint do?](#23-what-does-localpoint-do)
- [24: What is the difference between localPoint(event) and localPoint(svg, event)?](#24-what-is-the-difference-between-localpointevent-and-localpointsvg-event)
- [25: What does the Text component add over a plain SVG text element?](#25-what-does-the-text-component-add-over-a-plain-svg-text-element)
- [26: How do you render a legend with LegendOrdinal?](#26-how-do-you-render-a-legend-with-legendordinal)
- [27: What is a color scale in visx and how do you create an ordinal one?](#27-what-is-a-color-scale-in-visx-and-how-do-you-create-an-ordinal-one)
- [28: What is scaleOrdinal and scalePoint?](#28-what-is-scaleordinal-and-scalepoint)
- [29: How do you use scaleTime for a date axis?](#29-how-do-you-use-scaletime-for-a-date-axis)
- [30: What is the difference between scaleUtc and scaleTime?](#30-what-is-the-difference-between-scaleutc-and-scaletime)
- [31: What is scaleQuantize and when is it used?](#31-what-is-scalequantize-and-when-is-it-used)
- [32: How do you compute a stack with d3 helpers from @visx/shape?](#32-how-do-you-compute-a-stack-with-d3-helpers-from-visxshape)
- [33: What is the Arc component and how do you draw a donut?](#33-what-is-the-arc-component-and-how-do-you-draw-a-donut)
- [34: What does Pie do and how does it differ from Arc?](#34-what-does-pie-do-and-how-does-it-differ-from-arc)
- [35: How do you create a line with LinePath and a curve?](#35-how-do-you-create-a-line-with-linepath-and-a-curve)
- [36: What is the role of the @visx/curve package?](#36-what-is-the-role-of-the-visxcurve-package)
- [37: How do you make an AreaClosed shape?](#37-how-do-you-make-an-areaclosed-shape)
- [38: How do you use the Grid component?](#38-how-do-you-use-the-grid-component)
- [39: What is the difference between Axis props tickFormat and tickLabelProps?](#39-what-is-the-difference-between-axis-props-tickformat-and-ticklabelprops)
- [40: How do you set a tooltip position with showTooltip?](#40-how-do-you-set-a-tooltip-position-with-showtooltip)
- [41: How do you hide a tooltip on mouse leave?](#41-how-do-you-hide-a-tooltip-on-mouse-leave)
- [42: What is the Tooltip from @visx/tooltip and how do you style it with defaultStyles?](#42-what-is-the-tooltip-from-visxtooltip-and-how-do-you-style-it-with-defaultstyles)
- [43: How do you attach pointer events to an SVG rect?](#43-how-do-you-attach-pointer-events-to-an-svg-rect)
- [44: What does the Group component render?](#44-what-does-the-group-component-render)
- [45: How does @visx/mock-data help in examples and tests?](#45-how-does-visxmock-data-help-in-examples-and-tests)
- [46: What does @visx/point provide?](#46-what-does-visxpoint-provide)
- [47: What is the purpose of the @visx/clip-path package?](#47-what-is-the-purpose-of-the-visxclip-path-package)
- [48: How do you clip a chart to its plotting area?](#48-how-do-you-clip-a-chart-to-its-plotting-area)
- [49: How do you use the Pattern component?](#49-how-do-you-use-the-pattern-component)
- [50: What is the Marker component used for, such as arrowheads?](#50-what-is-the-marker-component-used-for-such-as-arrowheads)

### Moderate Questions (51-100)

- [51: How do you build a basic XYChart with @visx/xychart?](#51-how-do-you-build-a-basic-xychart-with-visxxychart)
- [52: What are xScale and yScale in XYChart and what types can they take?](#52-what-are-xscale-and-yscale-in-xychart-and-what-types-can-they-take)
- [53: How do you add LineSeries and BarSeries inside XYChart?](#53-how-do-you-add-lineseries-and-barseries-inside-xychart)
- [54: What does dataKey do in XYChart series?](#54-what-does-datakey-do-in-xychart-series)
- [55: How do accessors xAccessor and yAccessor work?](#55-how-do-accessors-xaccessor-and-yaccessor-work)
- [56: How does XYChart Tooltip work with renderTooltip?](#56-how-does-xychart-tooltip-work-with-rendertooltip)
- [57: What does snapTooltipToDatumX do?](#57-what-does-snaptooltiptodatumx-do)
- [58: How do you add animated series with AnimatedLineSeries?](#58-how-do-you-add-animated-series-with-animatedlineseries)
- [59: How do you use the theme with XYChart and buildChartTheme?](#59-how-do-you-use-the-theme-with-xychart-and-buildcharttheme)
- [60: What is the difference between XYChart and building the same chart from primitives?](#60-what-is-the-difference-between-xychart-and-building-the-same-chart-from-primitives)
- [61: How do you make a horizontal bar chart with XYChart?](#61-how-do-you-make-a-horizontal-bar-chart-with-xychart)
- [62: How do you use GlyphSeries for scatter plots?](#62-how-do-you-use-glyphseries-for-scatter-plots)
- [63: How do you add a callout annotation with @visx/annotation?](#63-how-do-you-add-a-callout-annotation-with-visxannotation)
- [64: How do you use the Brush component to select a range?](#64-how-do-you-use-the-brush-component-to-select-a-range)
- [65: How do you use onChange in Brush to filter data?](#65-how-do-you-use-onchange-in-brush-to-filter-data)
- [66: How do you reset a brush?](#66-how-do-you-reset-a-brush)
- [67: How do you use the Zoom component with transform matrices?](#67-how-do-you-use-the-zoom-component-with-transform-matrices)
- [68: How do you implement mouse wheel zoom with Zoom?](#68-how-do-you-implement-mouse-wheel-zoom-with-zoom)
- [69: How do you use Zoom with pinch gestures?](#69-how-do-you-use-zoom-with-pinch-gestures)
- [70: How do you draw a tree with the Tree layout from @visx/hierarchy?](#70-how-do-you-draw-a-tree-with-the-tree-layout-from-visxhierarchy)
- [71: How do you draw a treemap with @visx/hierarchy?](#71-how-do-you-draw-a-treemap-with-visxhierarchy)
- [72: How do you use hierarchy with stratify or hierarchy function?](#72-how-do-you-use-hierarchy-with-stratify-or-hierarchy-function)
- [73: How do you use @visx/network Graph to draw nodes and links?](#73-how-do-you-use-visxnetwork-graph-to-draw-nodes-and-links)
- [74: How do you draw a world map with @visx/geo Mercator?](#74-how-do-you-draw-a-world-map-with-visxgeo-mercator)
- [75: How do you use the Graticule in a geo map?](#75-how-do-you-use-the-graticule-in-a-geo-map)
- [76: How do you use Voronoi from @visx/voronoi for hover?](#76-how-do-you-use-voronoi-from-visxvoronoi-for-hover)
- [77: How do you create a word cloud with @visx/wordcloud?](#77-how-do-you-create-a-word-cloud-with-visxwordcloud)
- [78: How do you draw a heatmap with @visx/heatmap?](#78-how-do-you-draw-a-heatmap-with-visxheatmap)
- [79: How do you use Legend with LegendQuantile or LegendLinear?](#79-how-do-you-use-legend-with-legendquantile-or-legendlinear)
- [80: How do you use the Drag component from @visx/drag?](#80-how-do-you-use-the-drag-component-from-visxdrag)
- [81: How do you use the Glyph component?](#81-how-do-you-use-the-glyph-component)
- [82: How do you add a Threshold area with @visx/threshold?](#82-how-do-you-add-a-threshold-area-with-visxthreshold)
- [83: What is useText and how do you measure text width?](#83-what-is-usetext-and-how-do-you-measure-text-width)
- [84: How does getStringWidth help with label placement?](#84-how-does-getstringwidth-help-with-label-placement)
- [85: How do you handle touch events with touchPoint?](#85-how-do-you-handle-touch-events-with-touchpoint)
- [86: How do you use useTooltipInPortal to avoid clipping?](#86-how-do-you-use-usetooltipinportal-to-avoid-clipping)
- [87: What is the detectBounds option in useTooltipInPortal?](#87-what-is-the-detectbounds-option-in-usetooltipinportal)
- [88: How do you use the Bounds package?](#88-how-do-you-use-the-bounds-package)
- [89: How do you use the Responsive ScaleSVG component?](#89-how-do-you-use-the-responsive-scalesvg-component)
- [90: How do you use Circle, Polygon, and Line shapes?](#90-how-do-you-use-circle-polygon-and-line-shapes)
- [91: How do you animate a donut made with Pie?](#91-how-do-you-animate-a-donut-made-with-pie)
- [92: How do you combine BarGroup with a band scale?](#92-how-do-you-combine-bargroup-with-a-band-scale)
- [93: How do you build BarStack from a series of data?](#93-how-do-you-build-barstack-from-a-series-of-data)
- [94: How do you format numbers and dates on axes?](#94-how-do-you-format-numbers-and-dates-on-axes)
- [95: How do you respond to resize with useParentSize and ignoreDimensions?](#95-how-do-you-respond-to-resize-with-useparentsize-and-ignoredimensions)
- [96: How do you use the withTooltip enhancer?](#96-how-do-you-use-the-withtooltip-enhancer)
- [97: How do you add a gradient and pattern to bars?](#97-how-do-you-add-a-gradient-and-pattern-to-bars)
- [98: How do you use the Brush in a chart with its own scale?](#98-how-do-you-use-the-brush-in-a-chart-with-its-own-scale)
- [99: How do you pass a custom ResizeObserver polyfill?](#99-how-do-you-pass-a-custom-resizeobserver-polyfill)
- [100: How do you use visx with Next.js App Router?](#100-how-do-you-use-visx-with-nextjs-app-router)

### Advanced Questions (101-150)

- [101: How do you update large data without re-rendering all of the chart?](#101-how-do-you-update-large-data-without-re-rendering-all-of-the-chart)
- [102: How do you memoize scales and accessors to avoid re-renders?](#102-how-do-you-memoize-scales-and-accessors-to-avoid-re-renders)
- [103: Why do scales need recreating when data changes?](#103-why-do-scales-need-recreating-when-data-changes)
- [104: How does visx handle SSR and what is the hydration risk with ParentSize?](#104-how-does-visx-handle-ssr-and-what-is-the-hydration-risk-with-parentsize)
- [105: How do you mitigate hydration mismatch with initialSize?](#105-how-do-you-mitigate-hydration-mismatch-with-initialsize)
- [106: How do you test visx components with Vitest or Jest in jsdom?](#106-how-do-you-test-visx-components-with-vitest-or-jest-in-jsdom)
- [107: Why does jsdom need a ResizeObserver mock for ParentSize?](#107-why-does-jsdom-need-a-resizeobserver-mock-for-parentsize)
- [108: How do you snapshot test the SVG output of a chart?](#108-how-do-you-snapshot-test-the-svg-output-of-a-chart)
- [109: How do you make the chart accessible with accessibilityLabel and ARIA?](#109-how-do-you-make-the-chart-accessible-with-accessibilitylabel-and-aria)
- [110: What accessibility gaps exist in SVG charts and how do you fill them?](#110-what-accessibility-gaps-exist-in-svg-charts-and-how-do-you-fill-them)
- [111: How do you provide a data table alternative for screen readers?](#111-how-do-you-provide-a-data-table-alternative-for-screen-readers)
- [112: How do you handle keyboard navigation for a visx tooltip?](#112-how-do-you-handle-keyboard-navigation-for-a-visx-tooltip)
- [113: How do you prevent XSS when rendering tooltips and labels with HTML?](#113-how-do-you-prevent-xss-when-rendering-tooltips-and-labels-with-html)
- [114: How do you use the Zoom constrain option to limit panning?](#114-how-do-you-use-the-zoom-constrain-option-to-limit-panning)
- [115: How do you separate d3 math from React rendering in visx?](#115-how-do-you-separate-d3-math-from-react-rendering-in-visx)
- [116: Which parts of d3 does visx reuse, and why does it not own the DOM?](#116-which-parts-of-d3-does-visx-reuse-and-why-does-it-not-own-the-dom)
- [117: How do you use d3-shape v3 APIs through visx in v4?](#117-how-do-you-use-d3-shape-v3-apis-through-visx-in-v4)
- [118: What changed in visx 4 regarding React support?](#118-what-changed-in-visx-4-regarding-react-support)
- [119: Why did visx 4 require React 18 or 19 and what does it mean for peer dependencies?](#119-why-did-visx-4-require-react-18-or-19-and-what-does-it-mean-for-peer-dependencies)
- [120: What changed in visx 4 about @types/react?](#120-what-changed-in-visx-4-about-typesreact)
- [121: What changed in visx 4 about prop-types and lodash?](#121-what-changed-in-visx-4-about-prop-types-and-lodash)
- [122: What changed in visx 4 about the test runner?](#122-what-changed-in-visx-4-about-the-test-runner)
- [123: How do you replace withParentSize with a hook?](#123-how-do-you-replace-withparentsize-with-a-hook)
- [124: How do you upgrade to visx 4 safely?](#124-how-do-you-upgrade-to-visx-4-safely)
- [125: When should you pick visx over a higher-level library?](#125-when-should-you-pick-visx-over-a-higher-level-library)
- [126: How do you build a custom chart theme with buildChartTheme?](#126-how-do-you-build-a-custom-chart-theme-with-buildcharttheme)
- [127: How do you support dark mode in visx?](#127-how-do-you-support-dark-mode-in-visx)
- [128: How do you export a visx chart as an SVG or PNG?](#128-how-do-you-export-a-visx-chart-as-an-svg-or-png)
- [129: How do you add a custom series type to XYChart?](#129-how-do-you-add-a-custom-series-type-to-xychart)
- [130: How do you use the EventEmitterContext to sync tooltips across charts?](#130-how-do-you-use-the-eventemittercontext-to-sync-tooltips-across-charts)
- [131: How do you use DataContext to read scales in a child component?](#131-how-do-you-use-datacontext-to-read-scales-in-a-child-component)
- [132: How do you build a crosshair with pointer events and a Zoom?](#132-how-do-you-build-a-crosshair-with-pointer-events-and-a-zoom)
- [133: How do you handle very large datasets with canvas and visx scales?](#133-how-do-you-handle-very-large-datasets-with-canvas-and-visx-scales)
- [134: How do you animate with react-spring in visx?](#134-how-do-you-animate-with-react-spring-in-visx)
- [135: How do you handle window resize debouncing with the debounceTime option?](#135-how-do-you-handle-window-resize-debouncing-with-the-debouncetime-option)
- [136: What is enableDebounceLeadingCall and when do you use it?](#136-what-is-enabledebounceleadingcall-and-when-do-you-use-it)
- [137: How do you bundle visx for tree-shaking?](#137-how-do-you-bundle-visx-for-tree-shaking)
- [138: Why does importing from @visx/visx pull more code than individual packages, and how do you avoid it?](#138-why-does-importing-from-visxvisx-pull-more-code-than-individual-packages-and-how-do-you-avoid-it)
- [139: What should you check when a bundler cannot resolve visx packages?](#139-what-should-you-check-when-a-bundler-cannot-resolve-visx-packages)
- [140: How do you secure the data pipeline from untrusted datasets?](#140-how-do-you-secure-the-data-pipeline-from-untrusted-datasets)
- [141: When would you pick Recharts vs visx?](#141-when-would-you-pick-recharts-vs-visx)
- [142: How do you pick between visx and D3 directly?](#142-how-do-you-pick-between-visx-and-d3-directly)
- [143: What are the drawbacks of building charts with visx?](#143-what-are-the-drawbacks-of-building-charts-with-visx)
- [144: How do you troubleshoot a chart that renders with zero width?](#144-how-do-you-troubleshoot-a-chart-that-renders-with-zero-width)
- [145: How do you debug misplaced elements caused by margins?](#145-how-do-you-debug-misplaced-elements-caused-by-margins)
- [146: How do you implement a brush-and-zoom overview chart?](#146-how-do-you-implement-a-brush-and-zoom-overview-chart)
- [147: Design a dashboard with 10 charts using visx: how to keep it fast?](#147-design-a-dashboard-with-10-charts-using-visx-how-to-keep-it-fast)
- [148: How do you implement custom tooltip position logic with clamping?](#148-how-do-you-implement-custom-tooltip-position-logic-with-clamping)
- [149: How do you handle the scale domain when data is empty?](#149-how-do-you-handle-the-scale-domain-when-data-is-empty)
- [150: How do you version-pin visx packages in a monorepo?](#150-how-do-you-version-pin-visx-packages-in-a-monorepo)

---

# Easy Questions (1-50)

## 1: What is visx and who maintains it?

visx is a collection of low-level React and SVG visualization primitives from Airbnb. It gives you scales, shapes, axes, layout math, and interaction helpers, but it does not ship a finished chart. You compose the SVG yourself in React, which keeps the rendering in your hands and the math in visx.

## 2: How is visx different from Recharts or Chart.js?

Recharts and Chart.js give you complete charts that you configure through props or options. visx gives you the building blocks those libraries are made of, so you write the JSX for each mark, axis, and tooltip. Choose visx when the chart design is unusual or when you need full control over every SVG element.

## 3: Why does visx describe itself as low-level?

Each package solves one narrow job, such as computing a scale, generating a path, or positioning a tooltip. None of them owns the page, the data fetching, or the component lifecycle. That makes the pieces reusable across different charts, but it also means you must assemble them yourself.

## 4: What is the difference between installing @visx/visx and installing individual @visx packages?

@visx/visx is an umbrella package that re-exports every visx module under a namespace, for example `import { Scale, Shape } from '@visx/visx'`. Installing the individual packages, such as @visx/scale and @visx/shape, gives you a smaller dependency tree and clearer imports. Most production projects install only the packages they use.

```ts
// Umbrella package, one install but larger dependency tree
import { Scale, Shape, Group } from "@visx/visx";

// Individual packages, explicit and smaller
import { scaleLinear } from "@visx/scale";
import { Bar } from "@visx/shape";
import { Group as VisxGroup } from "@visx/group";
```

## 5: Which React versions does visx 4 support?

visx 4 requires React 18 or React 19. Its peer dependencies list react and react-dom as `^18.0.0 || ^19.0.0`, along with the matching @types packages. Older React 16 and React 17 projects must stay on visx 3.

## 6: What license is visx released under?

visx is released under the MIT license. You can use it in commercial products without paying a fee, but you must keep the copyright and license notice in distributed copies. Check the LICENSE file in the package you install, since each package ships its own copy.

## 7: Which @visx packages would you install for a basic bar chart?

A bar chart usually needs a scale package, a shape package, a group package for margins, and an axis package. A responsive wrapper is optional but common. The install line looks like this:

```bash
npm install @visx/scale @visx/shape @visx/group @visx/axis @visx/responsive
```

## 8: How do you import a scale from @visx/scale?

Each scale is a named export from @visx/scale. The factory functions are named in camel case, such as `scaleLinear`, `scaleBand`, and `scaleTime`. Calling the factory with a config object returns a configured scale that you can call with a data value.

```ts
import { scaleLinear, scaleBand } from "@visx/scale";

const yScale = scaleLinear<number>({
  domain: [0, 100],
  range: [300, 0],
  nice: true,
});

const xScale = scaleBand<string>({
  domain: ["Mon", "Tue", "Wed"],
  range: [0, 400],
  padding: 0.2,
});
```

## 9: What does scaleLinear return in visx, and how is it used?

`scaleLinear` returns a d3-style linear scale that maps a numeric domain to a numeric range. You call the scale like a function, `yScale(42)`, to get a pixel value. The scale also has a `ticks(count)` method that returns tick values, which you can use for grid lines or custom labels.

## 10: What is the difference between a band scale and a point scale?

A band scale divides the range into equal bands and gives each category a width, which suits bar charts. A point scale places categories at single positions with no width, which suits line charts and dot plots. Both take a discrete domain of category values.

## 11: What does the nice option do on a linear scale?

The `nice` option extends the domain to round numbers so the axis ends on clean tick values. For example, a domain of `[3, 97]` becomes `[0, 100]`. Keep it on for axes that a reader will scan, and turn it off when the exact data extent matters.

## 12: How do you get tick values from a scale?

Call `scale.ticks(count)` to get an array of tick values near the requested count. Axis components call this internally, so you only need it when you draw your own grid lines or labels. Pass the same count to the axis and the grid so the two line up.

```ts
const ticks = yScale.ticks(5); // e.g. [0, 20, 40, 60, 80, 100]
```

## 13: What is the Group component and why use it for margins?

`Group` from @visx/group renders an SVG `<g>` element with a `top` and `left` offset. Wrapping the plotting area in a group lets you subtract margins once and draw everything in inner coordinates. This keeps axis labels outside the plot without manual math on every element.

```tsx
import { Group } from "@visx/group";

const margin = { top: 20, right: 20, bottom: 40, left: 50 };

export function Plot({ width, height }: { width: number; height: number }) {
  const innerWidth = width - margin.left - margin.right;
  const innerHeight = height - margin.top - margin.bottom;
  return (
    <svg width={width} height={height}>
      <Group top={margin.top} left={margin.left}>
        {/* draw marks in innerWidth x innerHeight space */}
      </Group>
    </svg>
  );
}
```

## 14: How do you draw a bar with @visx/shape Bar?

The `Bar` component renders an SVG `<rect>` and passes through any rect props, such as `x`, `y`, `width`, `height`, and `fill`. You compute the geometry from your scales and render one `Bar` per datum. The component itself has no data awareness.

```tsx
import { Bar } from "@visx/shape";

<Bar
  x={xScale(d.label)}
  y={yScale(d.value)}
  width={xScale.bandwidth()}
  height={innerHeight - yScale(d.value)}
  fill="#4a7bd0"
/>;
```

## 15: How do you draw a line with LinePath?

`LinePath` takes a `data` array and accessor functions `x` and `y`, then builds an SVG path using d3-shape. The `x` and `y` accessors return pixel positions, so you pass the scaled values. Set `stroke` and `fill="none"` to draw a plain line.

```tsx
import { LinePath } from "@visx/shape";

<LinePath
  data={points}
  x={(d) => xScale(d.date) ?? 0}
  y={(d) => yScale(d.value) ?? 0}
  stroke="#2b6cb0"
  strokeWidth={2}
/>;
```

## 16: What does AxisBottom do and how do you pass a scale to it?

`AxisBottom` from @visx/axis draws a horizontal axis with ticks, labels, and a line along the bottom of its container. You pass the scale in the `scale` prop and optionally set `top` to place it. The axis reads the scale's ticks and formats them for you.

```tsx
import { AxisBottom } from "@visx/axis";

<AxisBottom top={innerHeight} scale={xScale} numTicks={5} />;
```

## 17: How do you hide or format axis ticks?

Use `tickFormat` to change tick labels and `numTicks` to control how many ticks appear. To hide the axis line or the tick marks, use `hideAxisLine` and `hideTicks`. Formatting is a plain function, so you can use `Intl.NumberFormat` or any date formatter you already have.

```tsx
const currency = new Intl.NumberFormat("en-US", {
  style: "currency",
  currency: "USD",
  maximumFractionDigits: 0,
});

<AxisLeft
  scale={yScale}
  tickFormat={(v) => currency.format(Number(v))}
  hideAxisLine
  hideTicks
/>;
```

## 18: How does ParentSize make a chart responsive?

`ParentSize` from @visx/responsive renders a `div` that fills its parent and measures it with a ResizeObserver. It calls your render function with the current `width` and `height`, so you draw the SVG at the measured size. Re-renders happen when the container changes size.

```tsx
import { ParentSize } from "@visx/responsive";

export function ResponsiveChart() {
  return (
    <div style={{ height: 320 }}>
      <ParentSize>
        {({ width, height }) => <BarChart width={width} height={height} />}
      </ParentSize>
    </div>
  );
}
```

## 19: What is useParentSize and how does it differ from ParentSize?

`useParentSize` is the hook form of the same measurement. It returns `parentRef`, `width`, `height`, and other values, so you attach the ref to any element you control. Use the hook when you need the size in your own component, and use `ParentSize` when a render function fits better.

```tsx
import { useParentSize } from "@visx/responsive";

export function Card() {
  const { parentRef, width, height } = useParentSize({ debounceTime: 150 });
  return (
    <div ref={parentRef} style={{ height: 300 }}>
      <BarChart width={width} height={height} />
    </div>
  );
}
```

## 20: Why is withParentSize considered legacy?

`withParentSize` is a higher-order component, and the package marks it as deprecated in favor of the hook and the `ParentSize` component. Wrapping components with HOCs adds nesting and makes prop types harder to read. New code should use `useParentSize` or `ParentSize`.

## 21: How do you add a linear gradient fill in visx?

Use `LinearGradient` from @visx/gradient inside an SVG `<defs>` block, give it an `id`, and reference it with `url(#id)` as the fill. The gradient takes `from` and `to` colors and optional `vertical` and `fromOpacity` settings. Keep the id unique on the page when you render several charts.

```tsx
import { LinearGradient } from "@visx/gradient";

<svg width={width} height={height}>
  <LinearGradient id="area-fill" from="#63b3ed" to="#ebf8ff" />
  <rect width={width} height={height} fill="url(#area-fill)" />
</svg>;
```

## 22: How do you create a tooltip with useTooltip?

`useTooltip` from @visx/tooltip returns state and setters: `tooltipOpen`, `tooltipData`, `tooltipLeft`, `tooltipTop`, `showTooltip`, and `hideTooltip`. You call `showTooltip` from a pointer handler with the position and datum. Render the tooltip only when `tooltipOpen` is true.

```tsx
import { useTooltip, Tooltip, defaultStyles } from "@visx/tooltip";

const {
  tooltipOpen,
  tooltipLeft,
  tooltipTop,
  tooltipData,
  showTooltip,
  hideTooltip,
} = useTooltip<Point>();

// later in JSX
{
  tooltipOpen && tooltipData && (
    <Tooltip top={tooltipTop} left={tooltipLeft} style={defaultStyles}>
      {tooltipData.label}: {tooltipData.value}
    </Tooltip>
  );
}
```

## 23: What does localPoint do?

`localPoint` from @visx/event converts a pointer event's client coordinates into coordinates relative to an SVG element. Without the SVG argument, it uses the event target's owner SVG. The function returns `null` when it cannot find an SVG parent, so check for it before using the result.

## 24: What is the difference between localPoint(event) and localPoint(svg, event)?

`localPoint(event)` finds the nearest SVG ancestor of the event target and measures from it. `localPoint(svg, event)` uses the SVG you pass, which is safer when the event fires on a child that is not inside the SVG you want, such as a tooltip portal. Passing the SVG explicitly avoids surprises when you move elements around.

```ts
import { localPoint } from "@visx/event";

function handlePointer(
  event: React.PointerEvent<SVGRectElement>,
  svg: SVGSVGElement,
) {
  const point = localPoint(svg, event);
  if (point) console.log(point.x, point.y);
}
```

## 25: What does the Text component add over a plain SVG text element?

The `Text` component from @visx/text wraps SVG `<text>` and splits long strings into lines that fit a given `width`. It also handles vertical anchors and `verticalAnchor` alignment, which are awkward to do by hand. Use it for axis labels and annotations that wrap.

```tsx
import { Text } from "@visx/text";

<Text x={10} y={20} width={120} verticalAnchor="start" fill="#1a202c">
  A label long enough to wrap onto more than one line
</Text>;
```

## 26: How do you render a legend with LegendOrdinal?

`LegendOrdinal` from @visx/legend takes an ordinal color scale and renders one item per domain value with its swatch and label. Pair it with `scaleOrdinal` so the legend and the chart read colors from the same source. Pass `direction` to lay the items out in a row or column.

```tsx
import { scaleOrdinal } from "@visx/scale";
import { LegendOrdinal } from "@visx/legend";

const colorScale = scaleOrdinal<string, string>({
  domain: ["Apples", "Pears", "Plums"],
  range: ["#e53e3e", "#38a169", "#3182ce"],
});

<LegendOrdinal scale={colorScale} direction="row" labelMargin="0 16px 0 0" />;
```

## 27: What is a color scale in visx and how do you create an ordinal one?

A color scale is a scale whose output is a color string instead of a pixel position. visx provides `scaleOrdinal` for discrete categories and sequential or threshold scales for numeric data. The ordinal form maps each category to one entry in the range, cycling if there are more categories than colors.

## 28: What is scaleOrdinal and scalePoint?

`scaleOrdinal` maps discrete domain values to any output values you choose, such as colors or symbols. `scalePoint` maps discrete values to evenly spaced pixel positions across a numeric range. Use `scaleOrdinal` for categories that need a style and `scalePoint` for categories that need a position.

## 29: How do you use scaleTime for a date axis?

`scaleTime` maps `Date` objects to a numeric range, and its ticks land on sensible calendar boundaries. Give it a domain of two dates and a pixel range, then pass it to `AxisBottom`. The axis picks date labels automatically.

```ts
import { scaleTime } from "@visx/scale";

const dateScale = scaleTime<number>({
  domain: [new Date("2026-01-01"), new Date("2026-12-31")],
  range: [0, innerWidth],
});
```

## 30: What is the difference between scaleUtc and scaleTime?

`scaleTime` works in the local time zone, so tick labels shift with the user's offset. `scaleUtc` works in UTC, so ticks stay the same for every reader. Pick `scaleUtc` for data recorded in UTC, such as server metrics, to avoid confusing day boundaries across time zones.

## 31: What is scaleQuantize and when is it used?

`scaleQuantize` splits a continuous numeric domain into equal bins and maps each bin to one value in the range. It suits choropleth maps and heatmap buckets, where the reader needs a few color steps rather than a smooth gradient. The number of range values sets the number of bins.

## 32: How do you compute a stack with d3 helpers from @visx/shape?

visx re-exports the `stackOrder` and `stackOffset` helpers, plus the `Stack` component. `stackOrder` decides the layer order and `stackOffset` decides the baseline, and each accepts a name from `STACK_ORDER_NAMES` or `STACK_OFFSET_NAMES`. Use `BarStack` or `AreaStack` for the common cases and reach for `Stack` when you need full control.

## 33: What is the Arc component and how do you draw a donut?

`Arc` from @visx/shape draws a single circular sector from a start angle, end angle, inner radius, and outer radius. A donut is an `Arc` per slice with a non-zero `innerRadius`. You compute the angles yourself when you use `Arc` directly.

```tsx
import { Arc } from "@visx/shape";

<Arc
  startAngle={0}
  endAngle={Math.PI / 2}
  innerRadius={60}
  outerRadius={100}
  fill="#4c51bf"
/>;
```

## 34: What does Pie do and how does it differ from Arc?

`Pie` takes an array of data and an accessor for each value, then computes the angles for every slice and calls your render prop with `arcs`. `Arc` draws one slice with angles you already calculated. Use `Pie` for a complete chart and `Arc` for custom geometry.

```tsx
import { Pie } from "@visx/shape";

<Pie data={slices} pieValue={(d) => d.value} outerRadius={100} innerRadius={60}>
  {(pie) =>
    pie.arcs.map((arc) => (
      <g key={arc.data.label}>
        <path d={pie.path(arc) ?? ""} fill={arc.data.color} />
      </g>
    ))
  }
</Pie>;
```

## 35: How do you create a line with LinePath and a curve?

`LinePath` accepts a `curve` prop that comes from @visx/curve, such as `curveMonotoneX` or `curveStep`. The curve controls how the path interpolates between points. Pick monotone curves for data that should not overshoot and step curves for discrete changes.

```tsx
import { curveMonotoneX } from "@visx/curve";

<LinePath
  data={points}
  x={(d) => xScale(d.x)}
  y={(d) => yScale(d.y)}
  curve={curveMonotoneX}
/>;
```

## 36: What is the role of the @visx/curve package?

@visx/curve re-exports the interpolation functions from d3-shape, such as `curveLinear`, `curveStep`, `curveBasis`, and `curveCardinal`. You pass them to any shape component that takes a `curve` prop. It is a separate package so you can import only the curves you need.

## 37: How do you make an AreaClosed shape?

`AreaClosed` from @visx/shape draws a filled area between a line and a baseline. You give it data, `x`, and `y` accessors, plus a `yScale` so it knows the baseline. Add a `LinearGradient` fill to create the common shaded area chart look.

```tsx
import { AreaClosed } from "@visx/shape";

<AreaClosed
  data={points}
  x={(d) => xScale(d.x) ?? 0}
  y={(d) => yScale(d.y) ?? 0}
  yScale={yScale}
  fill="url(#area-fill)"
/>;
```

## 38: How do you use the Grid component?

`Grid` from @visx/grid draws horizontal and vertical reference lines based on a scale. Set `rows`, `columns`, `numTicks`, and `stroke` to control what appears. Render it before your data so the lines sit behind the marks.

```tsx
import { GridRows } from "@visx/grid";

<GridRows scale={yScale} width={innerWidth} stroke="#e2e8f0" numTicks={5} />;
```

## 39: What is the difference between Axis props tickFormat and tickLabelProps?

`tickFormat` is a function that turns a tick value into the string shown on the axis. `tickLabelProps` is a function or object of SVG text props, such as `fill`, `fontSize`, or `textAnchor`, applied to each label. Use `tickFormat` for text and `tickLabelProps` for styling.

## 40: How do you set a tooltip position with showTooltip?

`showTooltip` takes an object with `tooltipData`, `tooltipLeft`, and `tooltipTop`, and it sets `tooltipOpen` to true. Call it from a pointer handler with the datum and the coordinates you computed from `localPoint`. The position is relative to the SVG, so add your margins if you render the tooltip inside the group.

```ts
showTooltip({
  tooltipData: datum,
  tooltipLeft: point.x,
  tooltipTop: point.y,
});
```

## 41: How do you hide a tooltip on mouse leave?

Call `hideTooltip` from an `onPointerLeave` handler on the element that owns the interaction. The hook sets `tooltipOpen` to false, and the tooltip unmounts on the next render. Attach the handler to the overlay that covers the plot, not to each mark.

```tsx
<rect
  width={innerWidth}
  height={innerHeight}
  fill="transparent"
  onPointerLeave={hideTooltip}
/>
```

## 42: What is the Tooltip from @visx/tooltip and how do you style it with defaultStyles?

The `Tooltip` component renders a positioned `div` at `top` and `left` with a default style set. `defaultStyles` is an exported style object that gives it a white background, a border, and a shadow. Spread it into the `style` prop and override only the values you need.

```tsx
import { Tooltip, defaultStyles } from "@visx/tooltip";

<Tooltip
  top={120}
  left={80}
  style={{ ...defaultStyles, background: "#1a202c", color: "#fff" }}
>
  Revenue: 420
</Tooltip>;
```

## 43: How do you attach pointer events to an SVG rect?

Use the standard React pointer props such as `onPointerMove` and `onPointerLeave`, which work on SVG elements. Compute the local point with `localPoint` inside the handler and then find the nearest datum. A transparent rect over the plot area is the usual way to catch every pointer position.

## 44: What does the Group component render?

`Group` renders an SVG `<g>` element and applies a `transform` of `translate(left, top)` based on its props. It adds no extra attributes beyond what you pass, so it behaves like a plain group with an offset. Use it to shift a subtree without repeating the translate string.

## 45: How does @visx/mock-data help in examples and tests?

@visx/mock-data generates deterministic sample data such as random walks, categories, and dates. You can seed it so the same numbers come back on every run. This keeps stories, demos, and snapshot tests stable without shipping fixtures.

## 46: What does @visx/point provide?

@visx/point exports a `Point` class with `x` and `y` fields and helper methods for simple arithmetic. Several visx packages use it for their internal coordinate math. For application code, plain `{ x, y }` objects work just as well.

## 47: What is the purpose of the @visx/clip-path package?

@visx/clip-path renders an SVG `<clipPath>` with a unique id and returns the reference you use in the `clipPath` attribute. It stops marks from drawing outside the plot area when a zoom or pan moves them. Give each chart its own clip id so the references do not collide.

## 48: How do you clip a chart to its plotting area?

Define a clip path the size of the inner plot, then reference it on the group that holds the marks. Marks outside the rectangle are hidden instead of spilling over the axes. Clipping is most important when you pan or zoom.

```tsx
import { ClipPath } from "@visx/clip-path";

<svg width={width} height={height}>
  <ClipPath id="plot-clip">
    <rect width={innerWidth} height={innerHeight} />
  </ClipPath>
  <Group top={margin.top} left={margin.left} clipPath="url(#plot-clip)">
    {/* marks */}
  </Group>
</svg>;
```

## 49: How do you use the Pattern component?

`Pattern` from @visx/pattern defines an SVG pattern such as lines, circles, or squares that you use as a fill. Give it an id, a width and height, and a pattern type. Reference it with `fill="url(#id)"` on any mark that should show the texture.

## 50: What is the Marker component used for, such as arrowheads?

`Marker` from @visx/marker defines an SVG `<marker>` element that you attach to the start or end of a line or path. The common use is an arrowhead on a connector in a network or flow chart. Reference it with `markerEnd="url(#arrow)"`.

# Moderate Questions (51-100)

## 51: How do you build a basic XYChart with @visx/xychart?

`XYChart` takes `xScale` and `yScale` configs, a height, and child series components. Series, axes, grids, and tooltips go inside it as children, and the component wires their scales and data together through React context. Install @visx/xychart alongside the React peers.

```tsx
import { XYChart, LineSeries, AnimatedAxis } from "@visx/xychart";

type Point = { x: Date; y: number };
const data: Point[] = [
  { x: new Date("2026-01-01"), y: 12 },
  { x: new Date("2026-02-01"), y: 18 },
];

export function Trend() {
  return (
    <XYChart height={300} xScale={{ type: "time" }} yScale={{ type: "linear" }}>
      <AnimatedAxis orientation="bottom" />
      <AnimatedAxis orientation="left" />
      <LineSeries
        dataKey="Revenue"
        data={data}
        xAccessor={(d) => d.x}
        yAccessor={(d) => d.y}
      />
    </XYChart>
  );
}
```

## 52: What are xScale and yScale in XYChart and what types can they take?

`xScale` and `yScale` are plain config objects with a `type` field, such as `'band'`, `'linear'`, or `'time'`. XYChart builds the scale from the config and the data extent, so you do not construct d3 scales yourself. Options such as `domain`, `nice`, and `padding` go in the same object.

## 53: How do you add LineSeries and BarSeries inside XYChart?

Each series is a child component with a unique `dataKey`, a `data` array, and the same accessor props. `LineSeries` draws a path and `BarSeries` draws one bar per datum. Give every series a distinct `dataKey` because the tooltip and legend use it to identify the series.

```tsx
<XYChart height={300} xScale={{ type: "band" }} yScale={{ type: "linear" }}>
  <BarSeries
    dataKey="Sales"
    data={sales}
    xAccessor={(d) => d.month}
    yAccessor={(d) => d.value}
  />
  <LineSeries
    dataKey="Target"
    data={targets}
    xAccessor={(d) => d.month}
    yAccessor={(d) => d.value}
  />
</XYChart>
```

## 54: What does dataKey do in XYChart series?

`dataKey` is the identity of a series. Tooltips, legends, the event emitter, and the color scale all look up a series by this key. Two series with the same key share state, so they will confuse the tooltip and the colors.

## 55: How do accessors xAccessor and yAccessor work?

The accessors pull the x and y values out of each datum, and XYChart passes those values to the scales. They are required on every series and should return the same type the scale expects, such as a `Date` for a time scale. Keep them stable or memoized so the series does not reprocess data on every render.

## 56: How does XYChart Tooltip work with renderTooltip?

The `Tooltip` component inside XYChart tracks the nearest datum to the pointer across the series. You provide a `renderTooltip` function that receives the nearest datum for each series and returns the content. The tooltip renders its own positioned element, so you do not call `useTooltip` yourself.

```tsx
<Tooltip
  snapTooltipToDatumX
  snapTooltipToDatumY
  showVerticalCrosshair
  renderTooltip={({ tooltipData }) => {
    const datum = tooltipData?.nearestDatum?.datum as Point | undefined;
    return datum ? <div>{datum.y}</div> : null;
  }}
/>
```

## 57: What does snapTooltipToDatumX do?

`snapTooltipToDatumX` moves the tooltip anchor to the x position of the nearest datum instead of the raw pointer position. The result is a tooltip that locks to the data points as the reader moves along a line. Pair it with `snapTooltipToDatumY` to lock both axes.

## 58: How do you add animated series with AnimatedLineSeries?

The `Animated` variants, such as `AnimatedLineSeries`, `AnimatedBarSeries`, and `AnimatedAxis`, are drop-in replacements for the plain components that transition between data updates. Use them when data changes over time, and use the plain versions when you want the lowest render cost.

```tsx
import { XYChart, AnimatedLineSeries, AnimatedAxis } from "@visx/xychart";

<XYChart height={300} xScale={{ type: "band" }} yScale={{ type: "linear" }}>
  <AnimatedAxis orientation="bottom" />
  <AnimatedLineSeries
    dataKey="Visits"
    data={visits}
    xAccessor={(d) => d.day}
    yAccessor={(d) => d.count}
  />
</XYChart>;
```

## 59: How do you use the theme with XYChart and buildChartTheme?

`buildChartTheme` takes a config with your background color, series colors, grid colors, and tick length, and returns a full `XYChartTheme`. Pass the result to the `theme` prop of XYChart. The package also exports the `lightTheme` and `darkTheme` objects for quick use.

```tsx
import { XYChart, AnimatedAxis, buildChartTheme } from "@visx/xychart";

const theme = buildChartTheme({
  backgroundColor: "#ffffff",
  colors: ["#3182ce", "#dd6b20", "#38a169"],
  gridColor: "#e2e8f0",
  gridColorDark: "#a0aec0",
  tickLength: 6,
});

<XYChart
  theme={theme}
  height={300}
  xScale={{ type: "band" }}
  yScale={{ type: "linear" }}
>
  <AnimatedAxis orientation="bottom" />
  {/* series */}
</XYChart>;
```

## 60: What is the difference between XYChart and building the same chart from primitives?

XYChart manages the scales, margins, event dispatch, and tooltip context for you, so a standard line or bar chart takes fewer lines. Primitives give you complete control over each element and avoid the context layer, which helps with unusual layouts. Start with XYChart for standard cartesian charts and drop to primitives when XYChart gets in the way.

## 61: How do you make a horizontal bar chart with XYChart?

Set `horizontal` on XYChart and swap the axis orientations, so the category scale runs down the left side. Add `orientation="left"` on the category axis and `orientation="bottom"` on the value axis. Keep the same accessors, but read the category from the y-side.

```tsx
<XYChart
  height={300}
  xScale={{ type: "linear" }}
  yScale={{ type: "band" }}
  horizontal
>
  <AnimatedAxis orientation="left" />
  <AnimatedAxis orientation="bottom" />
  <BarSeries
    dataKey="Count"
    data={rows}
    xAccessor={(d) => d.value}
    yAccessor={(d) => d.label}
  />
</XYChart>
```

## 62: How do you use GlyphSeries for scatter plots?

`GlyphSeries` draws one glyph per datum, using a shape such as a circle, a star, or a custom component. Set `renderGlyph` to pick the shape for each datum, and the series places it at the scaled coordinates. It is the scatter plot equivalent in XYChart.

```tsx
import { GlyphSeries } from "@visx/xychart";

<GlyphSeries
  dataKey="Points"
  data={points}
  xAccessor={(d) => d.x}
  yAccessor={(d) => d.y}
  renderGlyph={() => <circle r={4} fill="#805ad5" />}
/>;
```

## 63: How do you add a callout annotation with @visx/annotation?

The `Annotation` component from @visx/annotation positions a callout at an x and y point, with `dx` and `dy` offsets for the label. Its children are `Label` for the text, `CircleSubject` for a marker on the point, and `Connector` for the line between them. Inside XYChart, use the `AnnotationLabel` export from @visx/xychart instead, which reads the scales for you.

```tsx
import { Annotation, Connector, CircleSubject, Label } from "@visx/annotation";

<Annotation x={xScale(peak.x)} y={yScale(peak.y)} dx={20} dy={-30}>
  <Connector />
  <CircleSubject radius={5} />
  <Label title="Peak" subtitle="Record traffic day" width={160} />
</Annotation>;
```

## 64: How do you use the Brush component to select a range?

`Brush` from @visx/brush draws a selection rectangle that the reader drags to pick an area of the chart. It is positioned with a scale and reports its bounds through an `onChange` callback. Render it on top of the chart and keep it in sync with the zoom or filter state.

```tsx
import { Brush } from "@visx/brush";

<Brush
  xScale={xScale}
  yScale={yScale}
  width={innerWidth}
  height={innerHeight}
  handleSize={8}
  resizeTriggerAreas={["left", "right"]}
  brushDirection="horizontal"
  onChange={(bounds) => setRange(bounds)}
/>;
```

## 65: How do you use onChange in Brush to filter data?

`onChange` receives the brush bounds in pixel space, or `null` when the brush is cleared. Convert the bounds back to data values with `xScale.invert` and filter the array to that range. Update state only on `onBrushEnd` if filtering every pixel move is too slow.

## 66: How do you reset a brush?

Remount the brush with a new `key` to reset it, and clear your own state in the same handler. Brush also accepts a `resetOnEnd` prop that clears the selection when the drag finishes. Clearing your state alone is not enough, because the visible selection lives inside the brush component.

## 67: How do you use the Zoom component with transform matrices?

`Zoom` from @visx/zoom is a render-prop component that gives you a `transformMatrix` and handler functions. You apply the matrix to a `<g>` with `transform` and use the handlers to wire up wheel, drag, and pinch input. The matrix holds scale and translation values that you read or update directly.

```tsx
import { Zoom } from "@visx/zoom";

<Zoom
  width={innerWidth}
  height={innerHeight}
  scaleXMin={1}
  scaleXMax={8}
  scaleYMin={1}
  scaleYMax={8}
>
  {(zoom) => (
    <svg width={innerWidth} height={innerHeight}>
      <g transform={zoom.toString()}>{/* marks */}</g>
    </svg>
  )}
</Zoom>;
```

## 68: How do you implement mouse wheel zoom with Zoom?

The render prop of `Zoom` receives a `handleWheel` callback that updates the transform based on the `wheelDelta` option. Attach it to the element with `onWheel`, and attach `containerRef` as the ref so Zoom can measure the element. Set `wheelDelta` to control how fast the zoom moves.

```tsx
<Zoom
  width={innerWidth}
  height={innerHeight}
  scaleXMin={1}
  scaleXMax={8}
  scaleYMin={1}
  scaleYMax={8}
>
  {(zoom) => (
    <svg
      ref={zoom.containerRef}
      width={innerWidth}
      height={innerHeight}
      onWheel={zoom.handleWheel}
    >
      <g transform={zoom.toString()}>{/* marks */}</g>
    </svg>
  )}
</Zoom>
```

## 69: How do you use Zoom with pinch gestures?

Zoom has a `pinchDelta` option and a `handlePinch` callback that convert two-finger gestures into a scale change. Attach the handler to the same element that holds the chart. Set `touchAction: 'none'` on that element so the browser does not scroll the page during the gesture.

## 70: How do you draw a tree with the Tree layout from @visx/hierarchy?

`Tree` takes a `root` created with `hierarchy` from @visx/hierarchy and a `size` tuple. Its render prop receives the laid-out root node, and that node has `descendants()` and `links()` methods. You draw nodes and links from those results.

```tsx
import { Tree, hierarchy } from "@visx/hierarchy";
import { Group } from "@visx/group";

const root = hierarchy(data); // data: { name: string; children?: ... }

<svg width={width} height={height}>
  <Tree
    root={root}
    size={[innerWidth, innerHeight]}
    top={margin.top}
    left={margin.left}
  >
    {(tree) => (
      <Group>
        {tree.links().map((link, i) => (
          <line
            key={i}
            x1={link.source.x}
            y1={link.source.y}
            x2={link.target.x}
            y2={link.target.y}
            stroke="#a0aec0"
          />
        ))}
        {tree.descendants().map((node, i) => (
          <circle key={i} cx={node.x} cy={node.y} r={4} />
        ))}
      </Group>
    )}
  </Tree>
</svg>;
```

## 71: How do you draw a treemap with @visx/hierarchy?

`Treemap` takes the same `root` input as `Tree` and a `size` tuple. Its render prop gives you the laid-out nodes with rectangle coordinates from `descendants()`. Draw a `<rect>` for each leaf node and label the largest ones, since small labels will not fit.

## 72: How do you use hierarchy with stratify or hierarchy function?

`hierarchy` from @visx/hierarchy builds a tree from nested objects that have a `children` field. `stratify` builds the tree from a flat table with `id` and `parentId` fields. Choose `stratify` for database rows and `hierarchy` for JSON that is already nested.

## 73: How do you use @visx/network Graph to draw nodes and links?

`Graph` from @visx/network takes a `graph` object with `nodes` and `links` arrays, plus `nodeComponent` and `linkComponent` render components. Each component receives its node or link as a prop. The graph does not compute positions, so the nodes must already have `x` and `y` values from your own layout.

```tsx
import { Graph } from "@visx/network";

const nodeComponent = ({ node }: { node: { x: number; y: number } }) => (
  <circle r={6} cx={node.x} cy={node.y} fill="#2b6cb0" />
);

<svg width={width} height={height}>
  <Graph graph={{ nodes, links }} nodeComponent={nodeComponent} />
</svg>;
```

## 74: How do you draw a world map with @visx/geo Mercator?

`Mercator` from @visx/geo is a projection component that takes GeoJSON `data`, plus `scale` and `translate` props. Its render prop gives you the `features` array and a `path` generator that turns each feature into an SVG path string. Draw each feature as a `<path>` with that string.

```tsx
import { Mercator } from "@visx/geo";

<svg width={width} height={height}>
  <Mercator
    data={countries}
    scale={width / 6.5}
    translate={[width / 2, height / 1.6]}
  >
    {({ features, path }) => (
      <g>
        {features.map(({ feature }, i) => (
          <path
            key={i}
            d={path(feature) ?? ""}
            fill="#cbd5e0"
            stroke="#ffffff"
          />
        ))}
      </g>
    )}
  </Mercator>
</svg>;
```

## 75: How do you use the Graticule in a geo map?

`Graticule` from @visx/geo draws the latitude and longitude grid lines for a projection. Pass it the same projection props as the map, then render its path. It gives the reader a sense of scale and orientation.

## 76: How do you use Voronoi from @visx/voronoi for hover?

`voronoi` from @visx/voronoi builds a Voronoi diagram from a set of points, and each cell belongs to its nearest point. Render each cell as a transparent path with a pointer handler so the entire area around a point responds to hover. It makes small scatter points easy to target.

## 77: How do you create a word cloud with @visx/wordcloud?

`Wordcloud` from @visx/wordcloud takes a list of words with sizes and lays them out with a spiral placement algorithm. Its render prop gives you positioned words that you draw as SVG `<text>` elements. Layout is computed on the client, so keep the word list to a size the browser can handle.

## 78: How do you draw a heatmap with @visx/heatmap?

@visx/heatmap provides `HeatmapRect` and `HeatmapCircle`, which take bins of data, a color scale, and x and y scales. You pass the bins as a nested array and the components draw one cell per value. Use a sequential color scale so the magnitude reads correctly.

## 79: How do you use Legend with LegendQuantile or LegendLinear?

`LegendLinear` and `LegendQuantile` render a legend for continuous and binned color scales. They read the scale's ticks or quantiles and draw swatches with labels. Use `LegendLinear` for a continuous ramp and `LegendQuantile` for a scale built with `scaleQuantile`.

## 80: How do you use the Drag component from @visx/drag?

`Drag` from @visx/drag tracks pointer drags and reports the start, move, and end positions through callbacks. It works with the local point of the event, so the coordinates match the SVG. Use it for draggable nodes or handles on a chart.

## 81: How do you use the Glyph component?

`Glyph` from @visx/glyph renders one shape, such as a circle, star, or triangle, at a given position with a `top` and `left` offset. It is a thin wrapper that you use inside a series or on its own. Pass `size` and `fill` to style it.

## 82: How do you add a Threshold area with @visx/threshold?

The `Threshold` component from @visx/threshold fills the area of a line that lies above or below a clip value, which is useful for shading a target band. It takes `data`, `x` and `y` accessors, the `clipAboveTo` and `clipBelowTo` values, and an `id` that must be unique on the page. Use it to highlight a range that is above or below a limit.

## 83: What is useText and how do you measure text width?

`useText` from @visx/text is a hook that measures a string with the font styles you pass and returns its dimensions. It uses the same measurement as `getStringWidth`, so the result matches what the browser renders. Use it when you need to size a label box before drawing it.

## 84: How does getStringWidth help with label placement?

`getStringWidth` measures the rendered width of a string with a given set of SVG font styles. You use the result to decide whether a label fits between two ticks, to truncate it, or to move it to a new line. Measuring before render avoids overlapping labels.

```ts
import { getStringWidth } from "@visx/text";

const width = getStringWidth("Quarterly revenue", {
  fontSize: 12,
  fontFamily: "system-ui",
});
```

## 85: How do you handle touch events with touchPoint?

`touchPoint` from @visx/event returns the coordinates of the first touch in a touch event, relative to an SVG. It works like `localPoint` but reads from `TouchEvent` objects. Use it in `onTouchStart` and `onTouchMove` handlers so touch input updates the tooltip.

## 86: How do you use useTooltipInPortal to avoid clipping?

`useTooltipInPortal` renders the tooltip in a portal attached to `document.body`. That lets it escape any container with `overflow: hidden` that would otherwise cut it off. Call the hook, attach the returned `containerRef` to the chart's root element, and render `TooltipInPortal` where you want the tooltip to appear.

```tsx
import { useTooltipInPortal } from "@visx/tooltip";

const { containerRef, TooltipInPortal } = useTooltipInPortal({
  detectBounds: true,
  scroll: true,
});

<div ref={containerRef}>
  <svg width={width} height={height} />
  {tooltipOpen && tooltipData && (
    <TooltipInPortal top={tooltipTop} left={tooltipLeft}>
      {tooltipData.label}: {tooltipData.value}
    </TooltipInPortal>
  )}
</div>;
```

## 87: What is the detectBounds option in useTooltipInPortal?

`detectBounds` makes the tooltip use `TooltipWithBounds` logic, which measures the viewport and flips the tooltip when it would overflow. Without it, a tooltip near the edge of the screen can be clipped. Turn it on for charts near the page edges or in scrolling dashboards.

## 88: How do you use the Bounds package?

@visx/bounds provides helpers that measure rendered children and return their bounding rectangles, such as `withBoundingRects`. Use them when a layout depends on the real size of rendered content, for example to place a label next to a bar whose width depends on its text. Check the package readme for the current helper names before you rely on one.

## 89: How do you use the Responsive ScaleSVG component?

`ScaleSVG` from @visx/responsive wraps an SVG and scales its content to fit the parent while keeping the aspect ratio. Use it for charts that should shrink proportionally as the container changes, rather than re-laying out at each size. Check its props in the package typings before you rely on them, since they differ from `ParentSize`.

## 90: How do you use Circle, Polygon, and Line shapes?

`Circle`, `Polygon`, and `Line` from @visx/shape are small SVG wrappers that take position and size props. `Polygon` takes a `points` array and `Line` takes start and end coordinates. Use them when a plain SVG element would require repeated attribute math.

## 91: How do you animate a donut made with Pie?

The `Pie` component computes the angles from your data but does not animate them on its own. To animate, interpolate the arc values in your own state with a library such as react-spring, and pass the interpolated angles to `Arc` shapes. Install react-spring as a direct dependency of your app, since visx does not require it.

## 92: How do you combine BarGroup with a band scale?

`BarGroup` from @visx/shape draws grouped bars, where each category holds several bars side by side. It needs an outer band scale for the categories and an inner band scale for the keys. Compute both from your data and pass them in, so each bar gets its own x position.

## 93: How do you build BarStack from a series of data?

`BarStack` from @visx/shape takes `data`, the `keys` to stack, an `x` accessor, and the `xScale` and `yScale` that position the bars. It stacks the values and draws each segment for you. Pass a `color` function that maps each key to a fill so the segments are distinguishable.

## 94: How do you format numbers and dates on axes?

Use `tickFormat` on the axis and format each value with `Intl.NumberFormat` or `Intl.DateTimeFormat`. Build the formatter once outside the render so you do not recreate it on every tick. Locale and time zone are set in the formatter, so pin them for consistent output.

```ts
const dateFmt = new Intl.DateTimeFormat("en-US", {
  month: "short",
  day: "numeric",
  timeZone: "UTC",
});
```

## 95: How do you respond to resize with useParentSize and ignoreDimensions?

The `ignoreDimensions` option tells the hook to skip state updates for a dimension you do not need, such as height. This cuts re-renders when only one axis changes, for example in a chart that has a fixed height. Pass the names of the dimensions to ignore as an array.

## 96: How do you use the withTooltip enhancer?

`withTooltip` is a higher-order component that injects tooltip props into a wrapped component. It is the older pattern compared with `useTooltip`. New code should use the hook directly so the state lives next to the markup that reads it.

## 97: How do you add a gradient and pattern to bars?

Define a `LinearGradient` or a `Pattern` in an SVG `<defs>` block and reference it in the bar's `fill`. Give each definition a unique id, because duplicate ids on the same page break the references. The same definition can be reused across every bar in one chart.

## 98: How do you use the Brush in a chart with its own scale?

The brush needs its own x and y scales that match the overview chart, not the main chart's scales. Create the overview scales with the full data domain and the brush's pixel size. When the brush changes, compute the new domain for the main chart from the brush bounds.

## 99: How do you pass a custom ResizeObserver polyfill?

Pass a polyfill to the `resizeObserverPolyfill` prop on `ParentSize`, `useParentSize`, or `XYChart`. Use it in environments that lack a native ResizeObserver, such as older test runners. Without a polyfill or a global ResizeObserver, the measurement does not run.

## 100: How do you use visx with Next.js App Router?

Mark any file that uses visx hooks, events, or browser measurement with `'use client'` at the top, because visx depends on browser APIs. Server components can import the data and pass it as props to the client chart. Give `ParentSize` an `initialSize` so the server render has a stable size.

```tsx
"use client";

import { ParentSize } from "@visx/responsive";

export default function Chart({ data }: { data: number[] }) {
  return (
    <ParentSize initialSize={{ width: 600, height: 300 }}>
      {({ width, height }) => (
        <Bars width={width} height={height} data={data} />
      )}
    </ParentSize>
  );
}
```

# Advanced Questions (101-150)

## 101: How do you update large data without re-rendering all of the chart?

Keep the chart's data array stable across renders and memoize the derived scales and path strings with `useMemo`. Only the series whose inputs change should recompute. For very large arrays, downsample or aggregate before the data reaches the SVG, because the DOM cost grows with the number of marks.

## 102: How do you memoize scales and accessors to avoid re-renders?

Create scales inside `useMemo` keyed on the domain and range inputs, and define accessors outside the component or wrap them in `useCallback`. A new function or scale object on each render makes child components re-render even when nothing changed. Memoized props let `React.memo` skip work.

```tsx
const xScale = useMemo(
  () =>
    scaleBand<string>({ domain: labels, range: [0, innerWidth], padding: 0.2 }),
  [labels, innerWidth],
);
```

## 103: Why do scales need recreating when data changes?

A scale stores its domain, which is derived from the data extent. When the data changes, the domain may change, so the scale must be rebuilt or updated with `updateScale`. Reusing a stale scale silently places marks at the wrong positions.

## 104: How does visx handle SSR and what is the hydration risk with ParentSize?

On the server there is no DOM and no ResizeObserver, so `ParentSize` renders with zero or the `initialSize` you give it. The client then measures the real width and re-renders, which can produce a hydration mismatch if the first client render differs from the server markup. Give a fixed `initialSize` that matches the server output to keep hydration stable.

## 105: How do you mitigate hydration mismatch with initialSize?

Pass `initialSize` with the width and height you expect on the first paint. The server and first client render then produce identical SVG, and the measured size applies after hydration. Choose a size close to the real layout so the shift is small.

```tsx
<ParentSize initialSize={{ width: 640, height: 320 }}>
  {({ width, height }) => <Chart width={width} height={height} />}
</ParentSize>
```

## 106: How do you test visx components with Vitest or Jest in jsdom?

Use a jsdom environment, render the component with Testing Library, and assert on the SVG elements it produces. Pass explicit `width` and `height` to chart components so you do not depend on layout, which jsdom does not compute. Test the scale and path math as plain functions outside the component.

## 107: Why does jsdom need a ResizeObserver mock for ParentSize?

jsdom does not implement ResizeObserver, so `ParentSize` and `useParentSize` throw when they try to measure. Install a small stub in the test setup file that implements `observe`, `unobserve`, and `disconnect`. Alternatively, pass the polyfill through `resizeObserverPolyfill` in tests.

```ts
// vitest.setup.ts
class ResizeObserverStub {
  observe() {}
  unobserve() {}
  disconnect() {}
}
globalThis.ResizeObserver =
  ResizeObserverStub as unknown as typeof ResizeObserver;
```

## 108: How do you snapshot test the SVG output of a chart?

Render the chart with fixed dimensions and fixed data, then compare the container's `innerHTML` or the serialized SVG to a stored snapshot. Seed any random data with @visx/mock-data so the output is stable. Snapshots catch unintended changes to scale math, but they do not prove the chart reads well, so pair them with a few behavior tests.

## 109: How do you make the chart accessible with accessibilityLabel and ARIA?

`XYChart` accepts an `accessibilityLabel` prop that becomes the label of the SVG. For custom charts, set `role="img"` and an `aria-label` or `aria-labelledby` on the root `<svg>`. Describe the main takeaway in the label, not only the chart type.

```tsx
<svg
  role="img"
  aria-labelledby="chart-title chart-desc"
  width={width}
  height={height}
>
  <title id="chart-title">Monthly revenue</title>
  <desc id="chart-desc">
    Revenue rose from 12 to 18 between January and February.
  </desc>
</svg>
```

## 110: What accessibility gaps exist in SVG charts and how do you fill them?

SVG marks have no native semantics, so screen readers skip them unless you label them. Common gaps are missing text alternatives, color-only encoding, and tooltips that appear only on hover. Fill them with labels, pattern or shape encoding, a visible legend, and keyboard-reachable interactions.

## 111: How do you provide a data table alternative for screen readers?

Render a real HTML table with the same data and either show it beside the chart or put it in a visually hidden block that the chart references with `aria-describedby`. Readers who cannot perceive the marks still get the values. Keep the table and the chart driven by the same array so they cannot drift apart.

## 112: How do you handle keyboard navigation for a visx tooltip?

Pointer-only tooltips are invisible to keyboard users. Make each data point focusable with `tabIndex` and show the tooltip on `onFocus` as well as `onPointerMove`. Use arrow key handlers to move between points and `Escape` to hide the tooltip.

## 113: How do you prevent XSS when rendering tooltips and labels with HTML?

Render labels and tooltip content as React text nodes, which escape strings by default. Avoid `dangerouslySetInnerHTML` for data from users or external APIs. If you must render HTML, sanitize it with a library such as DOMPurify first.

```tsx
// Safe: React escapes the string
<Tooltip>{datum.label}</Tooltip>

// Unsafe for untrusted input
<Tooltip><span dangerouslySetInnerHTML={{ __html: datum.label }} /></Tooltip>
```

## 114: How do you use the Zoom constrain option to limit panning?

The `constrain` option receives the proposed transform matrix and the previous one, and returns the matrix to actually apply. Use it to keep the content inside the plot so the reader cannot pan into empty space. Clamp the translation values against the content size.

## 115: How do you separate d3 math from React rendering in visx?

visx computes layouts and scale values with d3 functions, then returns plain values that React renders as JSX. Keep the d3 calls in memoized helpers that take data and return coordinates, and keep the JSX focused on rendering. This split makes the math testable without a DOM.

## 116: Which parts of d3 does visx reuse, and why does it not own the DOM?

visx reuses d3-scale, d3-shape, d3-hierarchy, d3-geo, and related packages for the math. It does not use d3 selections or `d3.select` to write DOM, because React owns the element tree. Letting d3 mutate the DOM would conflict with React reconciliation.

## 117: How do you use d3-shape v3 APIs through visx in v4?

visx 4 moved d3-shape to v3, so the shape generators follow the v3 API. Import the curve and shape helpers from the visx packages rather than from d3 directly, so the versions match. If you call d3 yourself, install the same major version to avoid two copies in the bundle.

## 118: What changed in visx 4 regarding React support?

visx 4 requires React 18 or 19 and adds React 19 support. Projects still on React 16 or 17 must stay on visx 3. Check your React version before you upgrade the visx packages.

## 119: Why did visx 4 require React 18 or 19 and what does it mean for peer dependencies?

The release drops support for older React versions in the peer dependency range, so the install may fail on an older React. Upgrade React first or pin visx 3 if you cannot. The peer ranges for react and react-dom now say `^18.0.0 || ^19.0.0`.

## 120: What changed in visx 4 about @types/react?

@types/react is now an optional peer dependency in visx 4. Projects that use TypeScript still need the types installed, but a JavaScript-only consumer no longer needs them. Install @types/react with your TypeScript setup as usual.

## 121: What changed in visx 4 about prop-types and lodash?

visx 4 removed the prop-types dependency and its use of lodash, which reduces the install footprint. Components now rely on TypeScript types for prop checking. If your own code used prop-types validation on visx components, you can remove it.

## 122: What changed in visx 4 about the test runner?

The visx project moved its own test suite from Jest to Vitest. This does not change how you test your app, but it is a useful signal when you compare examples from older blog posts. Keep your own test runner unless you have a reason to switch.

## 123: How do you replace withParentSize with a hook?

Swap the higher-order component for `useParentSize`, attach the returned `parentRef` to the container, and pass `width` and `height` down. The hook keeps the measurement in the component that renders the chart. Remove the wrapping call so the props are read directly.

```tsx
// Before: withParentSize(Chart)
// After:
const { parentRef, width, height } = useParentSize();
return (
  <div ref={parentRef}>
    <Chart width={width} height={height} />
  </div>
);
```

## 124: How do you upgrade to visx 4 safely?

Check React is 18 or 19, then update every @visx package to the same 4.x version in one change, since mixed versions can produce duplicate copies of shared code. Run your tests and check each chart visually, because the default rendering of the layout may differ in small ways. Read the release notes before you merge.

## 125: When should you pick visx over a higher-level library?

Pick visx when the chart design is custom, when you need precise control over SVG, or when you want to build a chart library of your own. Pick a higher-level library when a standard bar or line chart is enough and speed of delivery matters more. visx is a good fit for design systems and editorial graphics.

## 126: How do you build a custom chart theme with buildChartTheme?

`buildChartTheme` takes a partial theme object and fills the missing values with defaults. Define your palette, grid color, and font in one place, then pass the result to XYChart. Keep the theme in a module so every chart in the app uses the same values.

## 127: How do you support dark mode in visx?

Build two themes, one with a light background and one with a dark background, then pick between them based on the app's color scheme. Pass the active theme to XYChart or your custom components. Test grid lines and labels in both themes because contrast often breaks first.

## 128: How do you export a visx chart as an SVG or PNG?

Serialize the chart's `<svg>` element with `XMLSerializer` to produce an SVG file. For PNG, draw the serialized SVG onto a canvas with an `Image` element and call `toBlob`. Inline the fonts and styles the chart uses, because external CSS does not travel with the file.

```ts
export function serializeSvg(svg: SVGSVGElement): string {
  return new XMLSerializer().serializeToString(svg);
}
```

## 129: How do you add a custom series type to XYChart?

Write a component that reads the scales and data from the XYChart context and renders its own marks. Use `DataContext` to read the scales and `EventEmitterContext` to subscribe to pointer events. This keeps your series in step with the other series, the axes, and the tooltip.

## 130: How do you use the EventEmitterContext to sync tooltips across charts?

Wrap the charts in one `EventEmitterProvider` and emit pointer events from one chart while the others listen. Each chart can then show its tooltip at the same x value, which helps readers compare charts stacked on a page. Share the emitter through context rather than global state.

## 131: How do you use DataContext to read scales in a child component?

Call `useContext(DataContext)` inside a child component of XYChart to read the current scales and data. Use this to draw an overlay, such as a target line, that matches the chart's coordinate system. Guard the read because the context is undefined outside an XYChart.

## 132: How do you build a crosshair with pointer events and a Zoom?

Track the pointer's local x coordinate with `localPoint` and draw a vertical line at that position inside the plot group. Invert the x scale to find the nearest datum and show its tooltip. If Zoom transforms the group, invert the transform matrix first so the line lands under the pointer.

## 133: How do you handle very large datasets with canvas and visx scales?

Use visx scales to compute positions and draw the marks on a `<canvas>` with the 2D context. Canvas avoids creating one DOM node per point, which is the main cost for large data. Keep axes and labels in SVG so they stay crisp and accessible.

## 134: How do you animate with react-spring in visx?

Use the `Animated` components in @visx/xychart, which apply react-spring transitions to data changes. For custom shapes, call `useSpring` or `useTransition` with the target values and render the interpolated values. Keep animation durations short so the chart does not feel slow.

## 135: How do you handle window resize debouncing with the debounceTime option?

The `debounceTime` option on `ParentSize` and `useParentSize` delays the size update until resize events settle. A value of 100 to 200 milliseconds avoids re-rendering the chart on every pixel of a drag. Set it higher for heavy charts and lower for light ones.

## 136: What is enableDebounceLeadingCall and when do you use it?

`enableDebounceLeadingCall` is an option on `ParentSize` and `useParentSize` that controls whether the debounced measurement runs on the first resize event right away. Turn it on when the first size matters, such as the initial layout, and let later changes wait. Leave it off when only the final size matters.

## 137: How do you bundle visx for tree-shaking?

Import from the individual @visx packages, such as `import { scaleLinear } from '@visx/scale'`, rather than the umbrella package. The packages declare `sideEffects: false`, so unused exports can be dropped by modern bundlers. Check the bundle with your analyzer after each change.

## 138: Why does importing from @visx/visx pull more code than individual packages, and how do you avoid it?

The umbrella package re-exports every namespace, so a bundler may keep more code than you use, depending on its tree-shaking setup. Importing the specific packages keeps the dependency graph explicit. Use the umbrella only for prototypes or when bundle size is not a concern.

## 139: What should you check when a bundler cannot resolve visx packages?

Most failures come from an old bundler or a resolver that does not read the `exports` field, or from two installed copies of the same package. Check that the bundler supports modern package resolution, and look for duplicate @visx entries in the lockfile. Fix the root cause rather than adding aliases by hand.

## 140: How do you secure the data pipeline from untrusted datasets?

Validate the shape of the data before it reaches the chart, for example with a schema library such as Zod. Reject or clamp NaN, Infinity, and dates that fail to parse, because they make scales return NaN and break paths. Never pass untrusted strings into `dangerouslySetInnerHTML` inside a tooltip.

## 141: When would you pick Recharts vs visx?

Pick Recharts when you want standard charts with a declarative API and sensible defaults. Pick visx when the design needs custom marks, unusual layouts, or fine control over the SVG tree. Recharts is faster to start with, and visx is more flexible for bespoke work.

## 142: How do you pick between visx and D3 directly?

Use visx when you want React components that wrap the d3 math, so you keep JSX and the React lifecycle. Use d3 directly when you want full control over the DOM and transitions, or when the rendering code is already written in d3. Mixing both in one component usually creates confusion, so choose one rendering model per chart.

## 143: What are the drawbacks of building charts with visx?

You write more code than with a complete chart library, and you own the accessibility, tooltips, and responsive behavior. Documentation is spread across packages, and some examples depend on older APIs. Plan time for testing and for design details that a higher-level library would handle for you.

## 144: How do you troubleshoot a chart that renders with zero width?

A zero width usually means the parent has no height or width set when `ParentSize` measures it. Give the container an explicit height in CSS, and check that it is not inside a hidden tab or a flex item with no size. Log the measured size once to confirm the fix.

## 145: How do you debug misplaced elements caused by margins?

Draw a temporary outline around the group and the plot area to see where each coordinate lands. The usual cause is applying a margin to both the group and the scale range, which shifts everything twice. Keep the margin in one place and derive the inner size from it.

## 146: How do you implement a brush-and-zoom overview chart?

Draw an overview chart with the full data and a Brush on it, then draw the detail chart with the brushed domain. Each brush change updates the detail chart's x scale domain. Keep the overview scales fixed so the brush selection stays meaningful.

## 147: Design a dashboard with 10 charts using visx: how to keep it fast?

Share a single theme and scale helpers across charts, and memoize data transforms per chart. Render each chart inside its own `ParentSize` with a fixed height so layout does not shift. Lazy load charts that sit below the fold and throttle resize with `debounceTime`.

## 148: How do you implement custom tooltip position logic with clamping?

Compute the desired tooltip position from the pointer, then clamp it so the tooltip stays inside the chart's bounds. Subtract the tooltip's measured width and height when the pointer is near the right or bottom edge. Pass the clamped values to `showTooltip`.

```ts
const left = Math.min(point.x + 12, width - tooltipWidth);
const top = Math.max(point.y - tooltipHeight - 12, 0);
showTooltip({ tooltipData: datum, tooltipLeft: left, tooltipTop: top });
```

## 149: How do you handle the scale domain when data is empty?

An empty array gives a scale with no domain, so ticks and positions become undefined or NaN. Check for empty data before rendering the marks and show an empty-state message instead. Give scales a fallback domain, such as `[0, 1]`, when you need the axes to render.

## 150: How do you version-pin visx packages in a monorepo?

Pin every @visx package to the same exact version in a shared package.json or a workspace catalog, so all apps resolve one copy. Use your package manager's overrides or resolutions field to force a single version when a transitive dependency asks for another. Check the lockfile after each upgrade.
