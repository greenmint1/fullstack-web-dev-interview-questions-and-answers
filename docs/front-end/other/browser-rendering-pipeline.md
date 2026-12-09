# Browser Rendering Pipeline (Reflow, Repaint, Compositing) Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about how browsers turn HTML, CSS and JavaScript into pixels. There are 50 easy, 50 moderate and 50 advanced questions. The answers describe modern evergreen browsers (Chromium, Firefox and Safari) as of 2026, and they point out where engines differ.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is the browser rendering pipeline?](#1-what-is-the-browser-rendering-pipeline)
- [2: What is the DOM?](#2-what-is-the-dom)
- [3: What is the CSSOM?](#3-what-is-the-cssom)
- [4: What is the render tree, and how is it different from the DOM?](#4-what-is-the-render-tree-and-how-is-it-different-from-the-dom)
- [5: What is layout, and what is another name for it?](#5-what-is-layout-and-what-is-another-name-for-it)
- [6: What is paint?](#6-what-is-paint)
- [7: What is rasterization?](#7-what-is-rasterization)
- [8: What is compositing?](#8-what-is-compositing)
- [9: What is a reflow?](#9-what-is-a-reflow)
- [10: What is a repaint, and how is it different from a reflow?](#10-what-is-a-repaint-and-how-is-it-different-from-a-reflow)
- [11: Which CSS properties usually trigger layout?](#11-which-css-properties-usually-trigger-layout)
- [12: Which CSS properties usually trigger paint only?](#12-which-css-properties-usually-trigger-paint-only)
- [13: Which CSS properties can skip layout and paint?](#13-which-css-properties-can-skip-layout-and-paint)
- [14: Why is CSS in the head render-blocking?](#14-why-is-css-in-the-head-render-blocking)
- [15: What does a script tag do to HTML parsing by default?](#15-what-does-a-script-tag-do-to-html-parsing-by-default)
- [16: What does the defer attribute do on a script?](#16-what-does-the-defer-attribute-do-on-a-script)
- [17: What does the async attribute do on a script?](#17-what-does-the-async-attribute-do-on-a-script)
- [18: What is the difference between display none and visibility hidden for rendering?](#18-what-is-the-difference-between-display-none-and-visibility-hidden-for-rendering)
- [19: What is the critical rendering path?](#19-what-is-the-critical-rendering-path)
- [20: What is a frame budget?](#20-what-is-a-frame-budget)
- [21: What is requestAnimationFrame?](#21-what-is-requestanimationframe)
- [22: How does the event loop relate to rendering?](#22-how-does-the-event-loop-relate-to-rendering)
- [23: What is forced synchronous layout?](#23-what-is-forced-synchronous-layout)
- [24: What is layout thrashing?](#24-what-is-layout-thrashing)
- [25: How do you see rendering work in Chrome DevTools?](#25-how-do-you-see-rendering-work-in-chrome-devtools)
- [26: What is paint flashing?](#26-what-is-paint-flashing)
- [27: Why is transform better than top and left for moving an element?](#27-why-is-transform-better-than-top-and-left-for-moving-an-element)
- [28: Why is opacity usually cheap to animate?](#28-why-is-opacity-usually-cheap-to-animate)
- [29: What is a compositing layer?](#29-what-is-a-compositing-layer)
- [30: Why does GPU acceleration help rendering?](#30-why-does-gpu-acceleration-help-rendering)
- [31: What is a stacking context?](#31-what-is-a-stacking-context)
- [32: Does position absolute cause reflow of the siblings?](#32-does-position-absolute-cause-reflow-of-the-siblings)
- [33: How does the box model affect layout?](#33-how-does-the-box-model-affect-layout)
- [34: How does box-sizing: border-box affect layout?](#34-how-does-box-sizing-border-box-affect-layout)
- [35: What is the difference between vh and dvh?](#35-what-is-the-difference-between-vh-and-dvh)
- [36: What is the difference between block and inline layout?](#36-what-is-the-difference-between-block-and-inline-layout)
- [37: What happens when you add a DOM node?](#37-what-happens-when-you-add-a-dom-node)
- [38: Why use DocumentFragment when adding many nodes?](#38-why-use-documentfragment-when-adding-many-nodes)
- [39: Why should images have width and height attributes?](#39-why-should-images-have-width-and-height-attributes)
- [40: What is Cumulative Layout Shift (CLS)?](#40-what-is-cumulative-layout-shift-cls)
- [41: What is the difference between getComputedStyle and getBoundingClientRect?](#41-what-is-the-difference-between-getcomputedstyle-and-getboundingclientrect)
- [42: Why does reading offsetHeight cost performance?](#42-why-does-reading-offsetheight-cost-performance)
- [43: Why is animating width slower than animating transform?](#43-why-is-animating-width-slower-than-animating-transform)
- [44: What is a janky frame?](#44-what-is-a-janky-frame)
- [45: What is a long task?](#45-what-is-a-long-task)
- [46: What happens when the window is resized?](#46-what-happens-when-the-window-is-resized)
- [47: Why is the page slow when a script runs for a long time?](#47-why-is-the-page-slow-when-a-script-runs-for-a-long-time)
- [48: What happens when you change a background color on hover?](#48-what-happens-when-you-change-a-background-color-on-hover)
- [49: What does the browser do on the first page load?](#49-what-does-the-browser-do-on-the-first-page-load)
- [50: What is the difference between first paint and first contentful paint?](#50-what-is-the-difference-between-first-paint-and-first-contentful-paint)

### Moderate Questions (51-100)

- [51: Why can a class change on one element restyle many others?](#51-why-can-a-class-change-on-one-element-restyle-many-others)
- [52: How do CSS selectors affect style recalculation cost?](#52-how-do-css-selectors-affect-style-recalculation-cost)
- [53: Why can :has() be expensive?](#53-why-can-has-be-expensive)
- [54: What is will-change, and when should you use it?](#54-what-is-will-change-and-when-should-you-use-it)
- [55: Is translate3d(0, 0, 0) still needed to force GPU layers?](#55-is-translate3d0-0-0-still-needed-to-force-gpu-layers)
- [56: What does the CSS contain property do for rendering?](#56-what-does-the-css-contain-property-do-for-rendering)
- [57: What does contain: strict do?](#57-what-does-contain-strict-do)
- [58: What does content-visibility: auto do?](#58-what-does-content-visibility-auto-do)
- [59: Why do you need contain-intrinsic-size with content-visibility?](#59-why-do-you-need-contain-intrinsic-size-with-content-visibility)
- [60: How can you tell when a content-visibility: auto element is skipped?](#60-how-can-you-tell-when-a-content-visibility-auto-element-is-skipped)
- [61: How does IntersectionObserver help rendering performance?](#61-how-does-intersectionobserver-help-rendering-performance)
- [62: When does ResizeObserver run in a frame?](#62-when-does-resizeobserver-run-in-a-frame)
- [63: Why is animating height more costly than transform?](#63-why-is-animating-height-more-costly-than-transform)
- [64: What is the FLIP technique?](#64-what-is-the-flip-technique)
- [65: What is the Web Animations API, and how does it help rendering?](#65-what-is-the-web-animations-api-and-how-does-it-help-rendering)
- [66: Which animations can run on the compositor thread?](#66-which-animations-can-run-on-the-compositor-thread)
- [67: What is font-display, and how does font loading affect layout?](#67-what-is-font-display-and-how-does-font-loading-affect-layout)
- [68: What is FOIT and FOUT?](#68-what-is-foit-and-fout)
- [69: How do you reduce the layout shift caused by a font swap?](#69-how-do-you-reduce-the-layout-shift-caused-by-a-font-swap)
- [70: Why can a large box-shadow or filter slow down paint?](#70-why-can-a-large-box-shadow-or-filter-slow-down-paint)
- [71: What is the cost of backdrop-filter?](#71-what-is-the-cost-of-backdrop-filter)
- [72: Why should you use passive event listeners for scroll and touch?](#72-why-should-you-use-passive-event-listeners-for-scroll-and-touch)
- [73: What is compositor-driven scrolling?](#73-what-is-compositor-driven-scrolling)
- [74: What are scroll-driven animations, and why are they cheaper than scroll listeners?](#74-what-are-scroll-driven-animations-and-why-are-they-cheaper-than-scroll-listeners)
- [75: How do you batch DOM writes with requestAnimationFrame?](#75-how-do-you-batch-dom-writes-with-requestanimationframe)
- [76: How does scheduler.yield() help rendering?](#76-how-does-scheduleryield-help-rendering)
- [77: What is scheduler.postTask, and how does it differ from setTimeout?](#77-what-is-schedulerposttask-and-how-does-it-differ-from-settimeout)
- [78: What are Long Animation Frames (LoAF)?](#78-what-are-long-animation-frames-loaf)
- [79: What is Interaction to Next Paint (INP)?](#79-what-is-interaction-to-next-paint-inp)
- [80: Why does presentation delay matter for INP?](#80-why-does-presentation-delay-matter-for-inp)
- [81: Why is replacing a large list with innerHTML costly?](#81-why-is-replacing-a-large-list-with-innerhtml-costly)
- [82: How do virtual lists help rendering?](#82-how-do-virtual-lists-help-rendering)
- [83: How are video and canvas elements handled by compositing?](#83-how-are-video-and-canvas-elements-handled-by-compositing)
- [84: How is canvas rendering different from DOM rendering?](#84-how-is-canvas-rendering-different-from-dom-rendering)
- [85: What is OffscreenCanvas, and why use it?](#85-what-is-offscreencanvas-and-why-use-it)
- [86: How does server-side rendering change the first paint?](#86-how-does-server-side-rendering-change-the-first-paint)
- [87: Can hydration cause a repaint or layout shift?](#87-can-hydration-cause-a-repaint-or-layout-shift)
- [88: How does loading="lazy" affect rendering?](#88-how-does-loadinglazy-affect-rendering)
- [89: What does decoding="async" do for images?](#89-what-does-decodingasync-do-for-images)
- [90: What does fetchpriority do, and how does it relate to rendering?](#90-what-does-fetchpriority-do-and-how-does-it-relate-to-rendering)
- [91: What is the Largest Contentful Paint element?](#91-what-is-the-largest-contentful-paint-element)
- [92: How do preload and preconnect help the first render?](#92-how-do-preload-and-preconnect-help-the-first-render)
- [93: What is style recalculation, and what makes it expensive?](#93-what-is-style-recalculation-and-what-makes-it-expensive)
- [94: Why can updating a CSS custom property on :root restyle the whole page?](#94-why-can-updating-a-css-custom-property-on-root-restyle-the-whole-page)
- [95: What does display: contents do to the render tree?](#95-what-does-display-contents-do-to-the-render-tree)
- [96: What is the View Transitions API?](#96-what-is-the-view-transitions-api)
- [97: What is @starting-style used for?](#97-what-is-starting-style-used-for)
- [98: How do you measure unexpected layout shifts in the browser?](#98-how-do-you-measure-unexpected-layout-shifts-in-the-browser)
- [99: Why does a ResizeObserver callback sometimes show a loop error?](#99-why-does-a-resizeobserver-callback-sometimes-show-a-loop-error)
- [100: How would you find the cause of a slow frame in a production app?](#100-how-would-you-find-the-cause-of-a-slow-frame-in-a-production-app)

### Advanced Questions (101-150)

- [101: How does the multi-process architecture affect rendering?](#101-how-does-the-multi-process-architecture-affect-rendering)
- [102: What are Blink, WebKit and Gecko?](#102-what-are-blink-webkit-and-gecko)
- [103: Which threads take part in rendering in Chromium?](#103-which-threads-take-part-in-rendering-in-chromium)
- [104: What is BeginMainFrame?](#104-what-is-beginmainframe)
- [105: What is a commit in the rendering pipeline?](#105-what-is-a-commit-in-the-rendering-pipeline)
- [106: What are property trees in Chromium's compositor?](#106-what-are-property-trees-in-chromiums-compositor)
- [107: What is a display list or paint record?](#107-what-is-a-display-list-or-paint-record)
- [108: What is damage tracking, and why does it matter?](#108-what-is-damage-tracking-and-why-does-it-matter)
- [109: What is partial raster?](#109-what-is-partial-raster)
- [110: Why does the browser split layers into tiles?](#110-why-does-the-browser-split-layers-into-tiles)
- [111: How does the browser decide which tiles to raster first?](#111-how-does-the-browser-decide-which-tiles-to-raster-first)
- [112: What is occlusion culling, and why does it matter?](#112-what-is-occlusion-culling-and-why-does-it-matter)
- [113: What is overdraw, and how do you reduce it?](#113-what-is-overdraw-and-how-do-you-reduce-it)
- [114: What is layer explosion, and how do you prevent it?](#114-what-is-layer-explosion-and-how-do-you-prevent-it)
- [115: Why does an element sometimes get a layer because of an element above it?](#115-why-does-an-element-sometimes-get-a-layer-because-of-an-element-above-it)
- [116: What is the paint order inside a stacking context?](#116-what-is-the-paint-order-inside-a-stacking-context)
- [117: How does contain: layout limit the layout work?](#117-how-does-contain-layout-limit-the-layout-work)
- [118: What is a block formatting context, and how does it affect layout?](#118-what-is-a-block-formatting-context-and-how-does-it-affect-layout)
- [119: Why can flexbox and grid layouts cost more than normal flow?](#119-why-can-flexbox-and-grid-layouts-cost-more-than-normal-flow)
- [120: Why can intrinsic sizing be expensive?](#120-why-can-intrinsic-sizing-be-expensive)
- [121: How do text shaping and line breaking affect layout?](#121-how-do-text-shaping-and-line-breaking-affect-layout)
- [122: What is the cost of font fallback, and how does unicode-range help?](#122-what-is-the-cost-of-font-fallback-and-how-does-unicode-range-help)
- [123: What is the difference between style, layout and paint invalidation?](#123-what-is-the-difference-between-style-layout-and-paint-invalidation)
- [124: How does the browser decide what to paint for a frame?](#124-how-does-the-browser-decide-what-to-paint-for-a-frame)
- [125: What is the preload scanner?](#125-what-is-the-preload-scanner)
- [126: Why do document.write and synchronous XHR hurt rendering?](#126-why-do-documentwrite-and-synchronous-xhr-hurt-rendering)
- [127: How do iframes affect rendering?](#127-how-do-iframes-affect-rendering)
- [128: How does site isolation affect rendering?](#128-how-does-site-isolation-affect-rendering)
- [129: What happens when the GPU context is lost?](#129-what-happens-when-the-gpu-context-is-lost)
- [130: How does WebGPU work with the compositor?](#130-how-does-webgpu-work-with-the-compositor)
- [131: What is the cost of reading pixels back from the GPU?](#131-what-is-the-cost-of-reading-pixels-back-from-the-gpu)
- [132: How does requestVideoFrameCallback help with video rendering?](#132-how-does-requestvideoframecallback-help-with-video-rendering)
- [133: What is the difference between when JavaScript changes the DOM and when the user sees it?](#133-what-is-the-difference-between-when-javascript-changes-the-dom-and-when-the-user-sees-it)
- [134: How does the Visual Viewport affect rendering?](#134-how-does-the-visual-viewport-affect-rendering)
- [135: How does scroll anchoring affect layout?](#135-how-does-scroll-anchoring-affect-layout)
- [136: What does content-visibility: hidden do differently from auto?](#136-what-does-content-visibility-hidden-do-differently-from-auto)
- [137: Why is a large inline SVG expensive to render?](#137-why-is-a-large-inline-svg-expensive-to-render)
- [138: What is the rendering cost of CSS filters and mix-blend-mode?](#138-what-is-the-rendering-cost-of-css-filters-and-mix-blend-mode)
- [139: A chart animates smoothly, but the page janks when a table updates. How do you investigate?](#139-a-chart-animates-smoothly-but-the-page-janks-when-a-table-updates-how-do-you-investigate)
- [140: A carousel is smooth on desktop but drops frames on a low-end Android phone. How do you narrow the cause?](#140-a-carousel-is-smooth-on-desktop-but-drops-frames-on-a-low-end-android-phone-how-do-you-narrow-the-cause)
- [141: A hero image loads late, even though it is in the HTML. Why could that happen?](#141-a-hero-image-loads-late-even-though-it-is-in-the-html-why-could-that-happen)
- [142: How do React state updates connect to the rendering pipeline?](#142-how-do-react-state-updates-connect-to-the-rendering-pipeline)
- [143: How do input events line up with frames?](#143-how-do-input-events-line-up-with-frames)
- [144: What does the browser do when JavaScript produces frames faster than the display can show them?](#144-what-does-the-browser-do-when-javascript-produces-frames-faster-than-the-display-can-show-them)
- [145: What are the trade-offs between CSS animations and JavaScript animations?](#145-what-are-the-trade-offs-between-css-animations-and-javascript-animations)
- [146: How do you handle rendering for a list of 10,000 rows that updates every 100 ms?](#146-how-do-you-handle-rendering-for-a-list-of-10000-rows-that-updates-every-100-ms)
- [147: How would you prevent rendering regressions in a large team?](#147-how-would-you-prevent-rendering-regressions-in-a-large-team)
- [148: What is the role of the compositor in scrolling a page with a fixed header?](#148-what-is-the-role-of-the-compositor-in-scrolling-a-page-with-a-fixed-header)
- [149: How do you measure the real cost of a layout change in the browser?](#149-how-do-you-measure-the-real-cost-of-a-layout-change-in-the-browser)
- [150: How would you explain the rendering pipeline to a new developer in one short session?](#150-how-would-you-explain-the-rendering-pipeline-to-a-new-developer-in-one-short-session)

---

# Easy Questions (1-50)

## 1: What is the browser rendering pipeline?

It is the sequence of steps a browser runs to turn HTML, CSS and JavaScript into the pixels you see. In short, the browser parses HTML into the DOM and CSS into the CSSOM, combines them into a render tree, works out layout (size and position), paints the boxes into drawing instructions, rasterizes those instructions into pixels, and composites the layers on the GPU. The browser does not redo every step on every frame. It only repeats the steps that a change affects.

## 2: What is the DOM?

The DOM (Document Object Model) is the tree of objects the browser builds from the HTML. Each element, text node and comment is a node in that tree. JavaScript reads and changes the page through the DOM, for example with `document.querySelector()` and `element.append()`. Any DOM change can make the browser redo style, layout, paint or compositing work.

## 3: What is the CSSOM?

The CSSOM (CSS Object Model) is the tree the browser builds from all the CSS rules that apply to the page. It holds the styles for each node after the cascade and inheritance are resolved. The browser needs both the DOM and the CSSOM before it can know how the page looks. From JavaScript you can read styles with `window.getComputedStyle(element)` and the rules with `document.styleSheets`.

## 4: What is the render tree, and how is it different from the DOM?

The render tree combines the DOM with the computed styles. It only contains things that need a box on the screen. Elements with `display: none` are left out, while pseudo-elements such as `::before` (when they have `content`) and text nodes are included. The render tree is what the browser lays out. Its exact internal name differs between engines, so in interviews it is fine to just describe it as the tree of visible boxes.

## 5: What is layout, and what is another name for it?

Layout calculates the position and size of every box in the render tree. It depends on the viewport size, parent sizes, fonts and the content inside each box. People often call it reflow, and the browser repeats it when a change affects geometry. The result is the geometry that paint uses next.

## 6: What is paint?

Paint turns the laid-out boxes into drawing instructions. These cover backgrounds, borders, text, images, shadows and outlines. The browser records them in a list of paint operations, grouped by layer, but it does not produce pixels yet. Pixels come later, in raster.

## 7: What is rasterization?

Rasterization converts the paint instructions into pixels. Browsers split each layer into tiles and raster the tiles, often on worker threads or on the GPU. Chromium uses Skia for this work, and Firefox uses WebRender. Only tiles that changed or are near the viewport usually need work.

## 8: What is compositing?

Compositing combines the rasterized layers into one final frame, in the right order, and applies transforms, opacity and clipping while doing it. The compositor runs on its own thread and the GPU does most of the work. If a change only affects compositing, the browser can skip layout and paint for that frame.

## 9: What is a reflow?

A reflow is a layout pass. It happens when something changes the size or position of boxes, such as changing the width of an element, adding or removing DOM nodes, changing the font size, or resizing the window. A reflow can affect only one subtree, or it can spread to the whole page. Because it changes geometry, it usually also means paint and compositing have to run again.

## 10: What is a repaint, and how is it different from a reflow?

A repaint happens when the visual look of an element changes but its size and position stay the same. Examples are changing `color`, `background-color` or `box-shadow`. A repaint skips layout, so it is usually cheaper than a reflow. Both can happen in the same frame, but a reflow always implies a repaint of the affected area.

## 11: Which CSS properties usually trigger layout?

Properties that change geometry trigger layout. Common examples are `width`, `height`, `margin`, `padding`, `top`, `left`, `font-size`, `display` and `border-width`. Changing any of them can move or resize other elements, so the browser has to recalculate the layout.

## 12: Which CSS properties usually trigger paint only?

Properties that change how something looks, but not where it is or how big it is, usually trigger paint only. Examples are `color`, `background-color`, `background-image`, `border-color`, `box-shadow`, `outline` and `visibility`. The browser repaints the affected area and skips layout.

## 13: Which CSS properties can skip layout and paint?

`transform` and `opacity` are the usual examples. When these change on an element that already has its own compositing layer, the browser can update the frame on the compositor without running layout or paint again. Other properties, such as `filter`, can sometimes be composited too, but that depends on the engine and on the effect.

## 14: Why is CSS in the head render-blocking?

The browser will not paint anything useful until it knows the styles, so it waits for the CSS in the `<head>` before it renders. Scripts that come after CSS also wait for it, because a script can ask for computed styles. You can avoid blocking by loading non-critical CSS in another way, such as with `media` attributes that only match in certain conditions.

## 15: What does a script tag do to HTML parsing by default?

A plain `<script src="...">` stops the HTML parser. The browser downloads the script, runs it, and then keeps parsing. This is why scripts at the bottom of the body or with `defer` or `async` usually give a faster first render.

## 16: What does the defer attribute do on a script?

`defer` downloads the script in parallel with HTML parsing and runs it after the document is parsed, in the order the scripts appear in the page. It does not block parsing. It is the right choice for scripts that need the DOM to exist.

## 17: What does the async attribute do on a script?

`async` downloads the script in parallel and runs it as soon as it is ready. This can happen in the middle of parsing, and the execution order is not guaranteed. Use it for independent scripts, such as analytics, that do not depend on other scripts or on the DOM being complete.

## 18: What is the difference between display none and visibility hidden for rendering?

`display: none` removes the element from the render tree. It takes no space, has no layout and is not painted. `visibility: hidden` keeps the element in layout, so it still takes its space, but it is not painted. Its children can still be made visible with `visibility: visible`.

## 19: What is the critical rendering path?

It is the set of steps the browser must finish before the first useful pixels appear. It includes parsing the HTML, loading and parsing the CSS that blocks rendering, building the render tree, layout and paint. Reducing render-blocking resources and the amount of CSS needed for the first view shortens this path.

## 20: What is a frame budget?

A frame budget is the time available to produce one frame. On a 60 Hz display, the browser has about 16.7 ms per frame. On a 120 Hz display it has about 8.3 ms. If the work for a frame takes longer, the browser drops frames and the animation looks janky.

## 21: What is requestAnimationFrame?

`requestAnimationFrame(callback)` schedules a function to run just before the browser renders the next frame. Use it for animations and other visual updates, because the callback runs in step with the display. It also pauses in background tabs, which saves power.

```js
function step(timestamp) {
  box.style.transform = `translateX(${Math.min(timestamp / 10, 300)}px)`;
  requestAnimationFrame(step);
}

requestAnimationFrame(step);
```

## 22: How does the event loop relate to rendering?

The browser runs one task at a time from the event loop, then runs all queued microtasks. The browser is allowed to render between tasks when a frame is due, so a long task can delay a frame. This is why a long JavaScript loop makes the page stop responding and stop animating.

## 23: What is forced synchronous layout?

Forced synchronous layout happens when JavaScript reads a layout value, such as `offsetHeight` or `getBoundingClientRect()`, after it has changed the DOM or the styles. The browser must calculate the layout right away so it can return the correct value. The read blocks until the layout is done.

## 24: What is layout thrashing?

Layout thrashing is when code alternates writes and reads, and each read forces a new layout. For example, a loop that sets a style and then reads `offsetWidth` on every iteration runs layout once per loop. The fix is to group all reads first, then do all writes.

```js
// Thrashing: a layout is forced on each iteration
for (const item of items) {
  item.style.width = box.offsetWidth + "px";
}

// Better: read once, then write
const width = box.offsetWidth;
for (const item of items) {
  item.style.width = width + "px";
}
```

## 25: How do you see rendering work in Chrome DevTools?

Open the Performance panel, record while you interact with the page, and look for the Layout, Paint and Composite Layers entries in the flame chart. The Rendering tab in the drawer has options like Paint flashing and Layer borders, which highlight the areas that get repainted or are composited. The Layers panel shows each compositing layer and why it was created.

## 26: What is paint flashing?

Paint flashing is a DevTools option that highlights every area of the screen the browser repaints. Green or colored rectangles show where the work happened. It is a quick way to check whether a hover or animation repaints more than you expected.

## 27: Why is transform better than top and left for moving an element?

Changing `top` or `left` affects layout, so the browser runs layout, paint and composite each frame. Changing `transform: translate()` only affects compositing, so the browser can skip the first two steps. This usually gives smoother animations, especially on busy pages.

```css
/* Triggers layout on every frame */
.box.moving {
  left: 300px;
}

/* Usually compositing only */
.box.moving {
  transform: translateX(300px);
}
```

## 28: Why is opacity usually cheap to animate?

Changing `opacity` does not change layout, so the browser can skip layout. When the element is on its own layer, the compositor can apply the new opacity to the existing texture. This makes fades much cheaper than animating `background-color` or `visibility`.

## 29: What is a compositing layer?

A compositing layer is a part of the page that the browser draws separately, so it can be moved, faded or transformed without repainting the rest of the page. The browser creates layers for things such as `<video>`, `<canvas>` and elements with active `transform` or `opacity` animations. Each layer uses GPU memory, so too many layers can slow a page down.

## 30: Why does GPU acceleration help rendering?

The GPU is built for drawing many pixels in parallel. Browsers send rasterized tiles and layers to the GPU, and the GPU combines them into the final frame. Work that is still done on the CPU, such as layout, runs on the main thread, so the GPU alone does not fix slow JavaScript or layout.

## 31: What is a stacking context?

A stacking context is an area with its own z-order. Elements create one when they have `position` with a `z-index` other than `auto`, `opacity` less than 1, a `transform` that is not `none`, or some other properties. Children are painted inside their parent's stacking context. This affects paint order, not layout.

## 32: Does position absolute cause reflow of the siblings?

An absolutely positioned element is removed from normal flow. Its siblings do not need to make room for it, so they usually do not move. The element itself is still laid out, and changing its size or position still triggers layout work, but the work is often smaller than for a normal block element.

## 33: How does the box model affect layout?

Every box has content, padding, border and margin. The layout engine calculates the size of each part, and the sum decides the space the box takes up. Changing any of these values changes the layout, which is why margin and padding changes can cause reflow.

## 34: How does box-sizing: border-box affect layout?

With `border-box`, the `width` and `height` include padding and border. With the default `content-box`, they only cover the content. The choice does not change the cost of layout, but it changes the numbers the layout uses, so it can cause unexpected sizes if the code mixes the two models.

## 35: What is the difference between vh and dvh?

`vh` is 1% of the initial viewport height. On mobile browsers, the address bar can hide or show, so `100vh` can be taller than the visible area. `dvh` (dynamic viewport height) follows the visible height as the toolbar changes. Changing the viewport height can cause a reflow, so avoid animating these units when you can.

## 36: What is the difference between block and inline layout?

A block element starts on a new line and takes the full width of its container by default. An inline element sits in a line of text and only takes the space of its content. The layout engine handles these two formats in different ways, so changing `display` from `inline` to `block` causes a reflow.

## 37: What happens when you add a DOM node?

Adding a node invalidates the style for the new node and its parent, and the browser then runs style, layout and paint for the affected part of the page. The exact work depends on where the node goes and what it changes. Inserting many nodes one at a time can cause many reflows, so batch them when you can.

## 38: Why use DocumentFragment when adding many nodes?

A `DocumentFragment` is an off-document container. You build the nodes inside it and append the fragment once, which inserts all the children in one operation. This avoids a layout pass for each node.

```js
const fragment = document.createDocumentFragment();
for (const name of names) {
  const li = document.createElement("li");
  li.textContent = name;
  fragment.append(li);
}
list.append(fragment);
```

## 39: Why should images have width and height attributes?

When the browser knows the size of an image before it loads, it can reserve the space in layout. Without the size, the page moves when the image arrives, which causes a layout shift. Setting `width` and `height` (or using CSS `aspect-ratio`) keeps the layout stable.

```html
<img src="hero.jpg" width="1200" height="600" alt="Team photo" />
```

## 40: What is Cumulative Layout Shift (CLS)?

CLS is a Core Web Vital that measures how much visible content moves unexpectedly during the page's life. Each layout shift gets a score based on how much of the viewport moved and how far. Good CLS keeps the total low, usually under 0.1 at the 75th percentile.

## 41: What is the difference between getComputedStyle and getBoundingClientRect?

`getComputedStyle()` returns the computed style values for an element. `getBoundingClientRect()` returns the size and position of the element in the viewport. Both can force the browser to calculate style or layout before they return, so reading them after DOM changes can be expensive.

## 42: Why does reading offsetHeight cost performance?

`offsetHeight` returns a layout value. If the layout is dirty (out of date), the browser must run layout before it can answer. Doing this after each change forces repeated layouts. Batching reads together, or using `ResizeObserver` for size changes, avoids most of the cost.

## 43: Why is animating width slower than animating transform?

Changing `width` changes the layout of the element and often its neighbors, so the browser runs layout, paint and composite each frame. Changing `transform: scale()` only affects compositing when the element is on its own layer. The visual effect can look similar, but the work per frame is very different.

## 44: What is a janky frame?

A janky frame is a frame that takes longer than the frame budget. The user sees it as stutter, uneven motion or a delay after input. Common causes are long JavaScript tasks, forced layouts and expensive paint work.

## 45: What is a long task?

A long task is a task on the main thread that runs for 50 ms or more. While it runs, the browser cannot handle input or render the next frame. Long tasks show up in the Performance panel and in the Long Tasks API.

## 46: What happens when the window is resized?

Resizing changes the viewport size, so the browser has to run layout again for the parts of the page that depend on it. This can cause a lot of work for responsive pages. Repaint and compositing usually follow. Use `ResizeObserver` on elements rather than listening to `resize` on every element.

## 47: Why is the page slow when a script runs for a long time?

The browser uses the main thread for JavaScript, style, layout and paint. When a script keeps the thread busy, none of those steps can run, so the page cannot respond or draw new frames. The fix is to split the work into smaller tasks or move it into a Web Worker.

## 48: What happens when you change a background color on hover?

The browser recalculates style for the element, skips layout because the size did not change, and repaints the element's area. It then composites the frame. This is a paint-only change, so it is usually inexpensive, though a large area can still take time.

## 49: What does the browser do on the first page load?

It requests the HTML, parses it into the DOM, loads and parses the CSS, and runs the scripts according to their attributes. Then it builds the render tree, runs layout, paints the page and composites the first frame. Each step can be started before the previous one finishes, so the browser parses HTML while it downloads other resources.

## 50: What is the difference between first paint and first contentful paint?

First paint is the first time the browser paints anything that differs from the blank page. First contentful paint is the first time it paints text, an image or another element that has content. Both are shown in the Performance panel and can be measured with the Paint Timing API.

```js
const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log(entry.name, entry.startTime);
  }
});
observer.observe({ type: "paint", buffered: true });
```

# Moderate Questions (51-100)

## 51: Why can a class change on one element restyle many others?

Style recalculation has to revisit every element that a change could affect. Changes near the top of the tree, such as a class on `<body>`, can make the browser check a large part of the page. Inherited properties and descendant selectors widen the scope even more. Keeping the DOM shallow and selectors simple reduces the work.

## 52: How do CSS selectors affect style recalculation cost?

The browser matches selectors from right to left, so `.list li span` first checks every span, then looks for `li` and `.list` above it. Long chains and broad selectors cost more to match, especially when the DOM is large. Class-based selectors that match one element are the cheapest to keep up to date.

## 53: Why can :has() be expensive?

`:has()` lets a parent match based on its descendants, so a change to a child can affect the style of its ancestors. The browser has to track those relationships and invalidate more elements when the DOM changes. Use it for targeted cases, not for broad selectors such as `body:has(*)`.

```css
/* Targeted: only cards with a checked box get the style */
.card:has(input:checked) {
  border-color: teal;
}
```

## 54: What is will-change, and when should you use it?

`will-change` tells the browser that a property is about to change, so it can prepare, for example by creating a compositing layer ahead of time. Use it on an element that is about to animate. Adding it to many elements, or leaving it on after the animation ends, uses extra memory and can slow the page.

```css
.menu-panel {
  will-change: transform;
}
```

## 55: Is translate3d(0, 0, 0) still needed to force GPU layers?

No. This was a common hack in the past, when browsers did not promote elements to layers on their own. Modern browsers create layers for active transform and opacity animations. Using the hack on many elements just wastes memory, so prefer `will-change` on the element that really animates.

## 56: What does the CSS contain property do for rendering?

`contain` tells the browser that an element's subtree is isolated from the rest of the page in some way. For example, `contain: layout` means changes inside the element do not affect the layout of anything outside it. `contain: paint` clips the content and lets the browser skip painting outside it. This reduces the scope of layout and paint work.

## 57: What does contain: strict do?

`contain: strict` is shorthand for `size layout paint style`. The element's size does not depend on its children, its children do not affect the layout outside it, and it is painted and styled in isolation. Because the size does not depend on the children, you need to give it a fixed size or use `contain-intrinsic-size` if it is empty.

## 58: What does content-visibility: auto do?

It lets the browser skip the rendering work for an element's contents when the element is off-screen. Layout, paint and style for the content are deferred until the element is near the viewport. This can cut the first render time of long pages a lot.

## 59: Why do you need contain-intrinsic-size with content-visibility?

When the contents are skipped, the element has no real height, so the scrollbar and layout would be wrong. `contain-intrinsic-size` gives the element a placeholder size. Using `auto 500px` tells the browser to remember the last real size once the content has been rendered.

```css
.article-section {
  content-visibility: auto;
  contain-intrinsic-size: auto 500px;
}
```

## 60: How can you tell when a content-visibility: auto element is skipped?

The element fires a `contentvisibilityautostatechange` event when it starts or stops being skipped. The event has a `skipped` property. You can use it to start or pause work, such as a video, when the element comes into view.

```js
section.addEventListener("contentvisibilityautostatechange", (event) => {
  if (event.skipped) {
    pauseVideo();
  } else {
    playVideo();
  }
});
```

## 61: How does IntersectionObserver help rendering performance?

`IntersectionObserver` tells you when an element enters or leaves the viewport, without you reading layout values in a scroll handler. Use it for lazy loading, infinite lists and pausing work that is off-screen. The callbacks run asynchronously and do not force a layout.

```js
const io = new IntersectionObserver((entries) => {
  for (const entry of entries) {
    if (entry.isIntersecting) {
      entry.target.classList.add("visible");
      io.unobserve(entry.target);
    }
  }
});

document.querySelectorAll(".lazy").forEach((el) => io.observe(el));
```

## 62: When does ResizeObserver run in a frame?

`ResizeObserver` callbacks run after layout and before paint in the frame. The browser gives you the new size without you reading `offsetWidth`, so you avoid forced layouts. If a callback changes sizes that were already observed, the browser delivers another round of callbacks, and it stops with an error event when the loop does not settle.

```js
const ro = new ResizeObserver((entries) => {
  for (const entry of entries) {
    const { width } = entry.contentRect;
    entry.target.dataset.compact = String(width < 480);
  }
});

ro.observe(document.querySelector(".panel"));
```

## 63: Why is animating height more costly than transform?

Height changes the layout of the element and the boxes after it, so each frame runs layout and paint. A transform only moves or scales the already painted layer. When you need to animate height, the grid trick (`grid-template-rows` from `0fr` to `1fr`) is a common option. It still runs layout, but it works for auto heights.

## 64: What is the FLIP technique?

FLIP stands for First, Last, Invert, Play. You measure an element's position before a change, make the DOM change, measure the new position, then use `transform` to move the element back to its old place. Finally you animate the transform to nothing. The animation runs on transform, so the browser only has to composite it.

```js
const first = el.getBoundingClientRect();

container.append(el); // DOM change that moves the element

const last = el.getBoundingClientRect();
const dx = first.left - last.left;
const dy = first.top - last.top;

el.animate(
  [{ transform: `translate(${dx}px, ${dy}px)` }, { transform: "none" }],
  { duration: 300, easing: "ease-out" },
);
```

## 65: What is the Web Animations API, and how does it help rendering?

The Web Animations API lets you create and control animations from JavaScript with `element.animate()`. It is backed by the same engine as CSS animations, so the browser can run the work off the main thread when the animated properties allow it. You can also read the running animations with `element.getAnimations()`.

## 66: Which animations can run on the compositor thread?

In Chromium, animations of `transform` and `opacity` can run on the compositor thread when they do not need JavaScript on each frame. Some `filter` animations are also supported. Animations of layout properties, such as `top` or `width`, run on the main thread. Main-thread animations stop when JavaScript is busy, so they look janky under load.

## 67: What is font-display, and how does font loading affect layout?

`font-display` decides what the browser shows while a web font loads. With `swap`, the browser shows fallback text first and then swaps to the web font when it is ready. That swap can change text width and line breaks, which causes reflow and layout shift. With `optional`, the browser may skip the web font if it is not ready quickly, which avoids the swap.

```css
@font-face {
  font-family: "Brand";
  src: url("/fonts/brand.woff2") format("woff2");
  font-display: swap;
}
```

## 68: What is FOIT and FOUT?

FOIT is a flash of invisible text. The browser hides text until the web font loads. FOUT is a flash of unstyled text, where the browser shows the fallback font first and then swaps. Both are about font loading. `font-display` controls which one you get.

## 69: How do you reduce the layout shift caused by a font swap?

Use the `size-adjust`, `ascent-override`, `descent-override` and `line-gap-override` descriptors in `@font-face`. They make the fallback font match the metrics of the web font, so the swap changes less. Combine this with `font-display` and a preload for the font file.

```css
@font-face {
  font-family: "Brand Fallback";
  src: local("Arial");
  size-adjust: 104%;
  ascent-override: 90%;
}
```

## 70: Why can a large box-shadow or filter slow down paint?

Shadows, blurs and filters need the browser to compute pixels for the whole area they cover, not only the edges. Large blur radii are costly to raster and repaint, especially when they update each frame. Animating a blur is often more expensive than animating a transform, so test them in the Performance panel.

## 71: What is the cost of backdrop-filter?

`backdrop-filter` blurs or changes whatever is behind the element. The browser has to read the content underneath, combine it with the filter and composite the result. When the content behind it changes often, such as during scroll or video playback, this can be expensive. Use it sparingly on small areas.

## 72: Why should you use passive event listeners for scroll and touch?

A passive listener tells the browser that the handler will not call `preventDefault()`. The browser can then scroll without waiting for JavaScript to finish. Scroll and touch listeners on `window`, `document` and `body` are passive by default in Chromium, but you should set `passive: true` on other elements.

```js
window.addEventListener("touchmove", onTouchMove, { passive: true });
```

## 73: What is compositor-driven scrolling?

When a page scrolls, the compositor thread can move the existing layers without asking the main thread to run layout or paint. This keeps scrolling smooth even when JavaScript is busy. The main thread is still needed for scroll handlers that change the page, for scroll-linked JavaScript, and for content that is not yet painted.

## 74: What are scroll-driven animations, and why are they cheaper than scroll listeners?

Scroll-driven animations use CSS `animation-timeline` to tie an animation to the scroll position. The browser runs the animation without a scroll listener on the main thread. Use `animation-timeline: view()` to tie an element's animation to how much it is in view. Check current browser support before using them in production.

```css
.reveal {
  animation: fade-in linear both;
  animation-timeline: view();
  animation-range: entry 0% cover 40%;
}
```

## 75: How do you batch DOM writes with requestAnimationFrame?

Collect the changes and apply them inside one `requestAnimationFrame` callback. The browser then runs style and layout once for all of them, right before it draws the frame. This is a simple way to avoid many small writes spreading across a frame.

```js
let pending = null;

function queueStyleUpdate(el, styles) {
  if (!pending) {
    pending = new Map();
    requestAnimationFrame(flush);
  }
  pending.set(el, styles);
}

function flush() {
  for (const [el, styles] of pending) {
    Object.assign(el.style, styles);
  }
  pending = null;
}
```

## 76: How does scheduler.yield() help rendering?

`scheduler.yield()` lets you split long JavaScript work into smaller tasks. After each chunk it returns control to the browser, so the browser can handle input and render a frame before the rest of the work runs. It is available in Chromium-based browsers, and you should fall back to `setTimeout` elsewhere.

```js
const yieldToMain = () =>
  globalThis.scheduler?.yield
    ? scheduler.yield()
    : new Promise((resolve) => setTimeout(resolve, 0));

async function processRows(rows) {
  for (let i = 0; i < rows.length; i++) {
    renderRow(rows[i]);
    if (i % 100 === 99) await yieldToMain();
  }
}
```

## 77: What is scheduler.postTask, and how does it differ from setTimeout?

`scheduler.postTask(callback, { priority })` queues a task with a priority, such as `user-blocking`, `user-visible` or `background`. This lets input handling and rendering go first, while background work waits. It returns a promise, and you can cancel the work with an abort signal. `setTimeout` has no priority.

## 78: What are Long Animation Frames (LoAF)?

Long Animation Frames is a performance API that reports frames that take longer than 50 ms to produce. Each entry includes the duration, the blocking time, and the scripts that ran during the frame. It helps you find the scripts and the causes of janky frames in real user sessions.

```js
const loafObserver = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log(
      entry.duration,
      entry.scripts.map((s) => s.sourceURL),
    );
  }
});

loafObserver.observe({ type: "long-animation-frame", buffered: true });
```

## 79: What is Interaction to Next Paint (INP)?

INP is a Core Web Vital that measures the delay between a user interaction and the next frame that shows its result. It is the worst or near-worst interaction during the visit. It covers input delay, the time the event handlers take, and the time the browser takes to paint the result.

## 80: Why does presentation delay matter for INP?

Presentation delay is the time between the end of the event handlers and the next painted frame. Even fast handlers can give a poor INP if the browser has to do heavy style, layout or paint work before it can show the result. Reducing DOM size and layout work helps this part of the score.

## 81: Why is replacing a large list with innerHTML costly?

Setting `innerHTML` parses the HTML string, creates all the nodes, and then the browser has to restyle and lay out the new content. Old nodes are removed and garbage collected. If you update the same list often, this can cause long tasks. Changing only the rows that changed, or using keyed updates in a framework, usually costs less.

## 82: How do virtual lists help rendering?

A virtual list (also called windowing) only renders the rows that are visible, plus a small buffer. The rest of the list is represented by a spacer with the total height. This keeps the number of DOM nodes small, which reduces style, layout and paint work for long lists.

## 83: How are video and canvas elements handled by compositing?

The browser often gives a `<video>` element its own compositing layer, because the decoded frames change constantly and can be displayed by the GPU. A `<canvas>` with a hardware-accelerated context is also often a separate layer. Many video or canvas elements on one page can use a lot of GPU memory.

## 84: How is canvas rendering different from DOM rendering?

The DOM keeps a tree of elements that the browser styles and paints. A 2D canvas is an immediate-mode drawing surface, so you issue draw calls and the browser does not remember the shapes. To update the picture, you redraw the part that changed. The browser does not run layout or style on what you draw.

## 85: What is OffscreenCanvas, and why use it?

`OffscreenCanvas` can be drawn in a Web Worker, so heavy drawing does not block the main thread. You transfer control of a canvas to the worker once, then the worker draws into it. This keeps the page responsive while the drawing runs.

```js
// main.js
const canvas = document.querySelector("canvas");
const offscreen = canvas.transferControlToOffscreen();
const worker = new Worker("draw-worker.js");
worker.postMessage({ canvas: offscreen }, [offscreen]);

// draw-worker.js
self.onmessage = (event) => {
  const ctx = event.data.canvas.getContext("2d");
  ctx.fillRect(0, 0, 100, 100);
};
```

## 86: How does server-side rendering change the first paint?

With server-side rendering, the browser gets HTML that already contains the content, so it can paint before the JavaScript loads. This usually improves first contentful paint. The page is not interactive until hydration finishes, so the gap between paint and interactivity can still be large. Streaming HTML lets the browser start painting earlier.

## 87: Can hydration cause a repaint or layout shift?

Yes. If the markup that the client renders does not match the server HTML, the framework has to replace nodes. This can change the layout and cause a shift. Hydration also runs JavaScript on the main thread, which can delay input handling and frames.

## 88: How does loading="lazy" affect rendering?

`loading="lazy"` on an image or iframe delays the request until the element is near the viewport. The browser also avoids decoding the image until it is needed. Give the element a size, so the layout does not move when it loads.

```html
<img
  src="photo.jpg"
  width="800"
  height="500"
  loading="lazy"
  alt="Mountain lake"
/>
```

## 89: What does decoding="async" do for images?

`decoding="async"` lets the browser decode the image off the main thread, when possible. Decoding a large image on the main thread can cause a long task. The image still appears when it is ready, so it does not change the layout. It is a hint, so the browser can decide to decode synchronously.

## 90: What does fetchpriority do, and how does it relate to rendering?

`fetchpriority` gives the browser a hint about how important a resource is. Setting `fetchpriority="high"` on the main hero image can make it load sooner, which helps the Largest Contentful Paint. Use it only for the one or two resources that matter most for the first view.

```html
<img
  src="hero.avif"
  width="1200"
  height="600"
  fetchpriority="high"
  alt="Product photo"
/>
```

## 91: What is the Largest Contentful Paint element?

LCP is the time until the largest image or text block in the viewport is painted. The browser reports the element that is largest when the page is shown. Late loading of the image, slow fonts, or heavy rendering all delay it. Check the LCP element in the Performance panel to see which part is slow.

## 92: How do preload and preconnect help the first render?

`<link rel="preload">` asks the browser to fetch a critical resource early, such as a font or the hero image. `<link rel="preconnect">` opens the connection to another origin before the request is made. Both reduce the time the page waits before the content can be painted. Do not preload too many resources, or you will compete for bandwidth.

```html
<link
  rel="preload"
  href="/fonts/brand.woff2"
  as="font"
  type="font/woff2"
  crossorigin
/>
<link rel="preconnect" href="https://cdn.example.com" />
```

## 93: What is style recalculation, and what makes it expensive?

Style recalculation computes the final styles for elements that changed or might be affected by a change. Its cost grows with the number of elements that need checking and the complexity of the selectors. Large DOM trees, deep nesting and broad selectors make it slower.

## 94: Why can updating a CSS custom property on :root restyle the whole page?

Custom properties are inherited, so a change on `:root` can affect every element that uses the property. The browser has to recalculate style for all of them. If you update many elements with a custom property, set it on the closest parent, or set the style on the element that needs it.

## 95: What does display: contents do to the render tree?

`display: contents` removes the element's own box from the render tree. Its children are laid out as if they were direct children of the element's parent. The element still exists in the DOM and still matches selectors, so it can be useful for semantic wrappers, but it changes layout rules and can affect accessibility.

## 96: What is the View Transitions API?

The View Transitions API takes a snapshot of the old page state, runs your DOM update, then animates between the old and new snapshots. You start it with `document.startViewTransition()`. The browser handles the snapshot and the animation, so the work is mostly compositing. Support differs by browser, so check before you rely on it.

```js
function showDetails(next) {
  if (!document.startViewTransition) {
    renderDetails(next);
    return;
  }

  document.startViewTransition(() => renderDetails(next));
}
```

## 97: What is @starting-style used for?

`@starting-style` defines the style an element has right before its first style update. It lets you animate elements that are added to the DOM or that change from `display: none`. Without it, there is no old state to animate from, so the element just appears.

```css
dialog[open] {
  opacity: 1;
  transform: none;

  @starting-style {
    opacity: 0;
    transform: translateY(-10px);
  }
}
```

## 98: How do you measure unexpected layout shifts in the browser?

Use a `PerformanceObserver` with the `layout-shift` type. Each entry has a `value` and a `hadRecentInput` flag. Ignore entries with `hadRecentInput` set to true, because those are shifts after user input and do not count toward CLS.

```js
new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    if (!entry.hadRecentInput) {
      console.log("Layout shift", entry.value);
    }
  }
}).observe({ type: "layout-shift", buffered: true });
```

## 99: Why does a ResizeObserver callback sometimes show a loop error?

If the callback changes the size of an observed element, the browser has to run layout again and notify the observer again. The browser stops when it cannot settle within the frame and reports a `ResizeObserver loop` error. Fix it by moving the size change into the next frame, or by changing the size of a different element.

## 100: How would you find the cause of a slow frame in a production app?

Start with field data. Use Real User Monitoring with Long Animation Frames and INP attribution to find the slow interactions and scripts. Then reproduce the case in Chrome DevTools, record a trace with the Performance panel, and look for forced layouts, long style or paint times and long scripts. Fix the largest cost first, and measure again.

# Advanced Questions (101-150)

## 101: How does the multi-process architecture affect rendering?

Chromium splits work across processes. The browser process handles the UI and navigation, renderer processes run the page code (Blink and V8), and the GPU process runs the GPU work. Each site usually gets its own renderer process because of site isolation. Rendering results move between processes as compositor frames, so an extra hop adds latency and memory use.

## 102: What are Blink, WebKit and Gecko?

They are the rendering engines behind the main browsers. Blink is the engine in Chromium, and it is used by Chrome and Edge. WebKit is used by Safari. Gecko is used by Firefox, which also uses WebRender for GPU rendering. The pipeline stages are similar across engines, but the internal trees, threads and scheduling differ.

## 103: Which threads take part in rendering in Chromium?

The main thread runs JavaScript, style, layout, paint recording and DOM updates. The compositor thread handles scrolling, pinch zoom, and combining layers into frames. Raster worker threads turn tiles into pixels, and the GPU process or the display compositor (Viz) draws the final frame to the screen.

## 104: What is BeginMainFrame?

In Chromium, the compositor sends a BeginMainFrame request to the main thread when it needs a new frame. The main thread runs the animation callbacks, style, layout and paint for that frame, then commits the result to the compositor. If the main thread is busy, the compositor may show the last committed frame, and it can still scroll on its own.

## 105: What is a commit in the rendering pipeline?

A commit copies the main thread's results, such as the layer tree, property trees and paint records, to the compositor thread. After the commit, the main thread can start working on the next frame while the compositor rasters and draws the committed one. This split is what lets scrolling and some animations keep moving during long JavaScript work.

## 106: What are property trees in Chromium's compositor?

Property trees store the transform, clip, effect (opacity and filters) and scroll information for each layer, as separate trees. Because they are separate, the compositor can update a transform or opacity without repainting the layers. This is why changing those values during animation is cheaper than changing the paint output.

## 107: What is a display list or paint record?

Paint produces a list of drawing operations, such as draw a rectangle, draw text or draw an image, in the right order for each layer. The browser can replay this list when it rasters the tiles. If only part of the page changed, the browser can re-record only the changed part and reuse the rest.

## 108: What is damage tracking, and why does it matter?

Damage tracking records the screen area that changed since the last frame. The browser only redraws that area, which saves GPU and CPU time. Small changes, such as a blinking caret, then cost much less than a full-page redraw.

## 109: What is partial raster?

Partial raster means the browser only rasters the tiles that were invalidated, not the full layer. When one part of a layer changes, the other tiles keep their rasterized pixels. Combined with damage tracking, this keeps small updates cheap on large pages.

## 110: Why does the browser split layers into tiles?

Tiles limit the amount of memory and work for each raster task. The browser can raster tiles in parallel, drop tiles far from the viewport, and give higher priority to tiles near it. Very large layers, such as a long page in one layer, would need a huge texture, which is hard for the GPU to handle.

## 111: How does the browser decide which tiles to raster first?

It assigns priorities based on distance from the viewport, scroll direction and the current animation. Tiles that are on screen or about to be visible get raster priority. Tiles far away can wait or be dropped, and they are rasterized again when the user scrolls close to them.

## 112: What is occlusion culling, and why does it matter?

Occlusion culling skips painting or drawing parts of the page that are fully covered by something on top, such as an opaque element above a large background. The browser can avoid raster and GPU work for those parts. Opaque backgrounds on top of large areas can make this work easier.

## 113: What is overdraw, and how do you reduce it?

Overdraw is when the GPU draws the same pixels more than once, for example when several stacked, semi-transparent layers cover the same area. It costs fill rate and bandwidth. Reduce it by removing unneeded backgrounds, using opaque backgrounds where you can, and avoiding large stacked translucent layers.

## 114: What is layer explosion, and how do you prevent it?

Layer explosion happens when a page creates a very large number of compositing layers, often because each animated element gets its own layer. Each layer uses GPU memory and extra compositing work. Limit the number of animated elements, avoid `will-change` on large lists, and check the Layers panel for unexpected layers.

## 115: Why does an element sometimes get a layer because of an element above it?

If an element on a composited layer overlaps with something that should draw above or below it, the browser may need to promote the other elements to keep the paint order correct. This is called overlap or assumed overlap. A single promoted element can cause several other elements to be promoted too, so check what the Layers panel says about the reason.

## 116: What is the paint order inside a stacking context?

Within a stacking context, the browser paints in this order: the background and borders of the context, child stacking contexts with negative z-index, in-flow non-positioned blocks, floats, inline content, positioned elements with `z-index: auto` or `0`, and then children with positive z-index. Understanding this order explains many z-index bugs.

## 117: How does contain: layout limit the layout work?

`contain: layout` makes the element a boundary for layout. Its children cannot change the layout of the page outside it, and the page cannot change the layout inside it except through the element's own size. Inside the element, the browser can lay out just that subtree. This reduces the scope of reflow for widgets that change often.

## 118: What is a block formatting context, and how does it affect layout?

A block formatting context (BFC) is a layout container where block boxes are laid out as a separate group. Floats are contained within it, and margins do not collapse across its edge. Elements such as `display: flow-root`, any `overflow` value other than `visible`, and `contain: layout` create one. It helps when you want to isolate a float or margin change from the rest of the page.

## 119: Why can flexbox and grid layouts cost more than normal flow?

Flexbox and grid often need several passes to find sizes. The browser may measure the intrinsic sizes of children, then lay them out again when the free space is known. Nested flex or grid containers can multiply this work. Keeping the nesting shallow and avoiding unnecessary `auto` sizes helps.

## 120: Why can intrinsic sizing be expensive?

Intrinsic sizes such as `min-content` and `max-content` need the browser to measure the content, sometimes more than once. Text and images make this work bigger, and content that depends on its own size can trigger extra passes. Fixed sizes or `aspect-ratio` give the layout engine a shortcut.

## 121: How do text shaping and line breaking affect layout?

Before layout, the browser shapes text into glyphs, which means it maps characters to glyphs and applies kerning and ligatures. Chromium uses HarfBuzz for this. Line breaking then decides where lines end. Long paragraphs, many languages, and unusual fonts make this work bigger. Engines cache shaped text, so reusing the same text and font helps.

## 122: What is the cost of font fallback, and how does unicode-range help?

When a font does not have a character, the browser looks through the fallback list to find one that does. Many fallback lookups on a large page can slow down text layout. The `unicode-range` descriptor in `@font-face` lets you split a font into subsets, so the browser only downloads the subsets it needs.

```css
@font-face {
  font-family: "Brand";
  src: url("/fonts/brand-latin.woff2") format("woff2");
  unicode-range: U+0000-00FF, U+0131, U+2000-206F;
}
```

## 123: What is the difference between style, layout and paint invalidation?

When the DOM or styles change, the browser marks nodes as dirty for the stage that the change affects. A style-dirty node may need its style recalculated, a layout-dirty node needs its geometry updated, and a paint-invalidated node needs its paint records rebuilt. Each stage only runs for the dirty parts, and later stages may still run for nodes that depend on them.

## 124: How does the browser decide what to paint for a frame?

It uses the visible rectangle of the viewport, plus some margin, to choose what needs raster. It culls layers and tiles outside that area and skips parts with `display: none` or `visibility: hidden`. Content with `content-visibility: hidden` is also skipped until it is needed.

## 125: What is the preload scanner?

The preload scanner is a lightweight parser that looks ahead in the HTML while the main parser is blocked by a script. It finds resources such as images, CSS and scripts and starts their downloads early. This is why scripts in the middle of a page do not stop all resource loading, but it cannot see resources added by JavaScript or hidden in CSS.

## 126: Why do document.write and synchronous XHR hurt rendering?

`document.write` can insert content into the parser, so the browser cannot parse ahead safely. Synchronous XHR blocks the main thread until the request finishes, which freezes the page. Both are discouraged, and browsers have deprecated synchronous XHR on the main thread. Use `fetch` with async code and avoid `document.write` in new code.

## 127: How do iframes affect rendering?

An iframe contains a separate document with its own DOM, styles and layout. Cross-origin iframes often run in their own renderer process because of site isolation. The browser composites the iframe's output as a surface inside the parent page. This adds memory cost, and a slow iframe can still affect input and scroll if the parent waits for it.

## 128: How does site isolation affect rendering?

Site isolation puts different sites into different processes. This improves security but adds processes and memory use. Rendering a page with many cross-site iframes means the browser has to combine frames from several processes. That work runs in the compositor and GPU, so it can add latency on busy pages.

## 129: What happens when the GPU context is lost?

When the GPU process crashes or the GPU driver resets, the browser loses the GPU resources it uses for rendering. The browser recreates the context, re-rasters the visible content and reuploads textures. Your page may flicker or lose canvas contents. Canvas code should listen for `webglcontextlost` and `webglcontextrestored`, and redraw its state when the context returns.

```js
canvas.addEventListener("webglcontextlost", (event) => {
  event.preventDefault();
});

canvas.addEventListener("webglcontextrestored", () => {
  initScene(); // recreate buffers, textures and shaders
});
```

## 130: How does WebGPU work with the compositor?

WebGPU renders into a canvas through `GPUCanvasContext`. You get a texture from `context.getCurrentTexture()` each frame and render into it. The browser presents that texture to the compositor when the frame ends. Keep the work per frame small, and avoid reading back data to the CPU during the frame.

## 131: What is the cost of reading pixels back from the GPU?

Reading pixels with `getImageData` or `readPixels` requires the GPU to finish the work and copy the data to the CPU. This creates a sync point, so the CPU waits for the GPU and the frame stalls. Avoid reading back every frame, or read asynchronously when you can.

## 132: How does requestVideoFrameCallback help with video rendering?

`requestVideoFrameCallback` runs a callback each time a new video frame is presented to the screen. It gives the frame's timing, so you can draw the video onto a canvas or sync overlays exactly with the video. A `requestAnimationFrame` loop runs at the display rate, so it can miss or repeat video frames.

```js
const video = document.querySelector("video");

function onVideoFrame(now, metadata) {
  drawOverlay(metadata.mediaTime);
  video.requestVideoFrameCallback(onVideoFrame);
}

video.requestVideoFrameCallback(onVideoFrame);
```

## 133: What is the difference between when JavaScript changes the DOM and when the user sees it?

A DOM change is applied on the main thread, but the user sees it only after style, layout, paint, raster and compositing finish for a frame that is then presented on screen. That presentation can be a frame later. This gap is why `requestAnimationFrame` plus a second frame is sometimes needed to measure real visual timing.

## 134: How does the Visual Viewport affect rendering?

Pinch zoom is handled by the compositor, so the browser can zoom without changing the layout of the page. The Visual Viewport API (`window.visualViewport`) gives the size and offset of the part you see. Use it to position fixed UI on mobile devices when the keyboard or zoom changes the visible area.

## 135: How does scroll anchoring affect layout?

Scroll anchoring keeps the content you are looking at in place when content above it changes size. The browser picks an anchor node and adjusts the scroll offset after layout. It is enabled by default in modern browsers through `overflow-anchor`. Set `overflow-anchor: none` only when the anchoring causes problems, such as jumps in chat lists.

## 136: What does content-visibility: hidden do differently from auto?

`content-visibility: auto` skips the contents when they are off-screen and renders them when they come close. `content-visibility: hidden` always skips the contents, but keeps their state and lets you show them again with a different value. It is useful for tabs or panels that are hidden but should keep their layout state.

## 137: Why is a large inline SVG expensive to render?

Each SVG element is a DOM node that needs style, layout and paint work. Large SVGs with many paths, filters or animated attributes can make the main thread busy. Simplify the shapes, use a `<canvas>` for thousands of moving shapes, or cache the SVG as an image when it does not change.

## 138: What is the rendering cost of CSS filters and mix-blend-mode?

Filters and blend modes often need an offscreen buffer. The browser draws the element into a temporary surface, applies the filter or blend, and composites the result. Each buffer costs memory and GPU work. Use them on small areas, and avoid stacking many of them on the same element.

## 139: A chart animates smoothly, but the page janks when a table updates. How do you investigate?

Record a trace in the Performance panel and check whether the table update creates a long task, forced layouts or a large paint. Split the update into batches with `scheduler.yield()` or a virtual list, and move the chart into its own layer with `contain` so the table changes do not restyle it. Measure the result with Long Animation Frames to confirm the fix.

## 140: A carousel is smooth on desktop but drops frames on a low-end Android phone. How do you narrow the cause?

Check whether the carousel animates layout properties such as `left` or `width` instead of `transform`. Look at the layers that are created and how many, because low-end GPUs struggle with many large layers. Use CPU throttling in DevTools to reproduce the issue and see which step grows, then reduce the layer count and the size of the images.

## 141: A hero image loads late, even though it is in the HTML. Why could that happen?

The image may be lazy loaded, which delays the request, or it may be a CSS background image, which the preload scanner does not find in the HTML. It may also lack `fetchpriority`, or it may be rendered by JavaScript after the bundle loads. Fix it by removing `loading="lazy"`, using an `<img>` with `fetchpriority="high"`, and preloading the image if needed.

## 142: How do React state updates connect to the rendering pipeline?

React updates the DOM in a commit phase after it renders the component tree. The browser then runs style, layout and paint for that commit. Use `startTransition` for non-urgent updates, so input and frames can run between rendering chunks. Large commits still cost layout and paint, so keep the amount of DOM that changes small.

```js
import { startTransition, useState } from "react";

function SearchResults({ items }) {
  const [query, setQuery] = useState("");
  const [filtered, setFiltered] = useState(items);

  function onChange(event) {
    setQuery(event.target.value); // urgent: keeps the input responsive
    startTransition(() => {
      setFiltered(
        items.filter((item) => item.name.includes(event.target.value)),
      );
    });
  }

  return (
    <>
      <input value={query} onChange={onChange} />
      <ul>
        {filtered.map((item) => (
          <li key={item.id}>{item.name}</li>
        ))}
      </ul>
    </>
  );
}
```

## 143: How do input events line up with frames?

In Chromium, pointer and touch move events are aligned to animation frames, so you get one move event per frame. `pointerrawupdate` gives the unaligned events when you need every sample, for example in drawing apps. Input handlers run before `requestAnimationFrame` callbacks in the same frame.

## 144: What does the browser do when JavaScript produces frames faster than the display can show them?

The browser does not show every frame. The compositor uses the most recent committed frame when a new one is not ready, and it drops older work that is no longer needed. On a 60 Hz display, extra frames above 60 are not shown. Animations that keep doing work each frame waste CPU and GPU even when the result is never displayed.

## 145: What are the trade-offs between CSS animations and JavaScript animations?

CSS and Web Animations can run on the compositor thread for transform and opacity, so they stay smooth when JavaScript is busy. JavaScript animations give full control over timing, easing and state, but they run on the main thread and can drop frames. Use CSS or the Web Animations API for simple effects, and use JavaScript when the animation depends on changing data or interaction.

## 146: How do you handle rendering for a list of 10,000 rows that updates every 100 ms?

Do not render all the rows. Use a virtual list so only visible rows are in the DOM. Batch the data changes and apply them once per frame with `requestAnimationFrame`, or once per 100 ms tick with `startTransition` for the lower-priority part. Keep row markup simple, and avoid heavy styles such as shadows on every row.

## 147: How would you prevent rendering regressions in a large team?

Set performance budgets for INP, CLS and bundle size, and track them with real user data. Add a check in CI that measures key pages with Lighthouse or a browser automation tool, and fail the build when the numbers pass the budget. Add lint rules or review checklists for layout-triggering animations and large DOM trees. Use Long Animation Frames alerts to find regressions after release.

## 148: What is the role of the compositor in scrolling a page with a fixed header?

The compositor can keep fixed elements in place while it moves the scrolling content layer. This happens without running layout or paint on the main thread. If a fixed element depends on JavaScript scroll handlers, the main thread must run each time you scroll, and the header can lag behind the content.

## 149: How do you measure the real cost of a layout change in the browser?

Use the Performance panel in DevTools to see the layout and paint times for the frame. In the code, measure with `performance.now()` around the DOM change and a forced layout read, but remember that the real cost shows up across frames. Use Long Animation Frames or INP attribution in the field to see the cost on real devices.

## 150: How would you explain the rendering pipeline to a new developer in one short session?

Start with the steps: parse, style, layout, paint, raster and composite. Then show which CSS properties hit which steps, using a demo with `transform` and `left`. Use DevTools paint flashing and the Layers panel to show the cost in real time. Finish with the rule of thumb: change compositing-only properties for animations, batch DOM reads and writes, and measure with real user data.
