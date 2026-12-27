# Animation and Rendering Performance Interview Questions and Answers

_Last updated: December 7, 2026_

This file has 150 interview questions and answers about animation and rendering performance in web apps: 50 easy, 50 moderate and 50 advanced. The answers cover the browser rendering pipeline, compositor-friendly animations, requestAnimationFrame, the Web Animations API, View Transitions, scroll-driven animations, canvas and WebGL. Code examples use plain browser JavaScript and current APIs.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is the browser rendering pipeline?](#1-what-is-the-browser-rendering-pipeline)
- [2: What is a frame in animation?](#2-what-is-a-frame-in-animation)
- [3: How much time does the browser have to draw one frame?](#3-how-much-time-does-the-browser-have-to-draw-one-frame)
- [4: What is layout and why is it expensive?](#4-what-is-layout-and-why-is-it-expensive)
- [5: What is paint?](#5-what-is-paint)
- [6: What is compositing?](#6-what-is-compositing)
- [7: Which CSS properties can animate without layout or paint?](#7-which-css-properties-can-animate-without-layout-or-paint)
- [8: Why is animating left and top slower than animating transform?](#8-why-is-animating-left-and-top-slower-than-animating-transform)
- [9: What is a composited layer?](#9-what-is-a-composited-layer)
- [10: What is jank?](#10-what-is-jank)
- [11: How can you check whether an animation is smooth?](#11-how-can-you-check-whether-an-animation-is-smooth)
- [12: What is requestAnimationFrame and why use it instead of setInterval?](#12-what-is-requestanimationframe-and-why-use-it-instead-of-setinterval)
- [13: How do you write a frame rate independent animation loop?](#13-how-do-you-write-a-frame-rate-independent-animation-loop)
- [14: Does requestAnimationFrame run in background tabs?](#14-does-requestanimationframe-run-in-background-tabs)
- [15: How do you stop a requestAnimationFrame loop?](#15-how-do-you-stop-a-requestanimationframe-loop)
- [16: What is the difference between CSS transitions and CSS animations?](#16-what-is-the-difference-between-css-transitions-and-css-animations)
- [17: What does will-change do?](#17-what-does-will-change-do)
- [18: Should you add will-change to every animated element?](#18-should-you-add-will-change-to-every-animated-element)
- [19: Why is transform scale cheaper than animating width and height?](#19-why-is-transform-scale-cheaper-than-animating-width-and-height)
- [20: Why does a repaint cost time when nothing moves?](#20-why-does-a-repaint-cost-time-when-nothing-moves)
- [21: What does the prefers-reduced-motion media query do?](#21-what-does-the-prefers-reduced-motion-media-query-do)
- [22: What counts as a long task?](#22-what-counts-as-a-long-task)
- [23: Why does blocking the main thread cause jank?](#23-why-does-blocking-the-main-thread-cause-jank)
- [24: What is the difference between CSS animations and JavaScript animations for performance?](#24-what-is-the-difference-between-css-animations-and-javascript-animations-for-performance)
- [25: What role does the GPU play in animation?](#25-what-role-does-the-gpu-play-in-animation)
- [26: Why is animating box-shadow expensive?](#26-why-is-animating-box-shadow-expensive)
- [27: Why can filter blur animations hurt performance?](#27-why-can-filter-blur-animations-hurt-performance)
- [28: Why can a large image cause a hitch during an animation?](#28-why-can-a-large-image-cause-a-hitch-during-an-animation)
- [29: How do the loading and decoding attributes help animation?](#29-how-do-the-loading-and-decoding-attributes-help-animation)
- [30: Why should you pause animations that are off screen?](#30-why-should-you-pause-animations-that-are-off-screen)
- [31: What is the cost of an infinite CSS animation?](#31-what-is-the-cost-of-an-infinite-css-animation)
- [32: Why should scroll listeners be passive?](#32-why-should-scroll-listeners-be-passive)
- [33: Why is scroll-driven JavaScript animation often janky?](#33-why-is-scroll-driven-javascript-animation-often-janky)
- [34: What is the cost of having hundreds of DOM elements in one animation?](#34-what-is-the-cost-of-having-hundreds-of-dom-elements-in-one-animation)
- [35: When should you use canvas instead of DOM elements for animation?](#35-when-should-you-use-canvas-instead-of-dom-elements-for-animation)
- [36: What is a sprite sheet and why is it useful for animation?](#36-what-is-a-sprite-sheet-and-why-is-it-useful-for-animation)
- [37: What does the display refresh rate mean for your code?](#37-what-does-the-display-refresh-rate-mean-for-your-code)
- [38: What is a dropped frame?](#38-what-is-a-dropped-frame)
- [39: What does transform translateZ(0) do, and is it still used?](#39-what-does-transform-translatez0-do-and-is-it-still-used)
- [40: Why is transition: all a performance problem?](#40-why-is-transition-all-a-performance-problem)
- [41: What does content-visibility do?](#41-what-does-content-visibility-do)
- [42: What does contain: paint do?](#42-what-does-contain-paint-do)
- [43: What does a layout shift have to do with animation?](#43-what-does-a-layout-shift-have-to-do-with-animation)
- [44: Why should you use element.animate instead of a setTimeout loop?](#44-why-should-you-use-elementanimate-instead-of-a-settimeout-loop)
- [45: How do you start an animation with the Web Animations API?](#45-how-do-you-start-an-animation-with-the-web-animations-api)
- [46: What does the finished promise on an Animation do?](#46-what-does-the-finished-promise-on-an-animation-do)
- [47: What is the Layers panel in Chrome DevTools used for?](#47-what-is-the-layers-panel-in-chrome-devtools-used-for)
- [48: Why does removing an animation listener on unmount matter?](#48-why-does-removing-an-animation-listener-on-unmount-matter)
- [49: What does contain: layout do?](#49-what-does-contain-layout-do)
- [50: Why should animated values be stored in one place instead of read from the DOM each frame?](#50-why-should-animated-values-be-stored-in-one-place-instead-of-read-from-the-dom-each-frame)

### Moderate Questions (51-100)

- [51: What is forced synchronous layout?](#51-what-is-forced-synchronous-layout)
- [52: What is layout thrashing and how do you avoid it?](#52-what-is-layout-thrashing-and-how-do-you-avoid-it)
- [53: Why is getBoundingClientRect costly inside an animation loop?](#53-why-is-getboundingclientrect-costly-inside-an-animation-loop)
- [54: How does will-change affect memory use?](#54-how-does-will-change-affect-memory-use)
- [55: Can a transform animation still cause a repaint?](#55-can-a-transform-animation-still-cause-a-repaint)
- [56: How do overlapping elements affect compositing?](#56-how-do-overlapping-elements-affect-compositing)
- [57: What is layer explosion and how do you find it?](#57-what-is-layer-explosion-and-how-do-you-find-it)
- [58: How do you stagger a group of animations efficiently?](#58-how-do-you-stagger-a-group-of-animations-efficiently)
- [59: How do you animate a card in with the Web Animations API?](#59-how-do-you-animate-a-card-in-with-the-web-animations-api)
- [60: How do you control a running Animation object?](#60-how-do-you-control-a-running-animation-object)
- [61: How do you wait for several animations to end?](#61-how-do-you-wait-for-several-animations-to-end)
- [62: What does Animation.commitStyles do?](#62-what-does-animationcommitstyles-do)
- [63: What is the difference between cancel and finish on an Animation?](#63-what-is-the-difference-between-cancel-and-finish-on-an-animation)
- [64: How do you animate an element's height smoothly?](#64-how-do-you-animate-an-elements-height-smoothly)
- [65: What does contain: layout change about layout work?](#65-what-does-contain-layout-change-about-layout-work)
- [66: How does content-visibility: auto help long lists?](#66-how-does-content-visibility-auto-help-long-lists)
- [67: How do scroll-driven animations work in CSS?](#67-how-do-scroll-driven-animations-work-in-css)
- [68: What is the difference between scroll() and view() timelines?](#68-what-is-the-difference-between-scroll-and-view-timelines)
- [69: Why are CSS scroll-driven animations cheaper than JavaScript ones?](#69-why-are-css-scroll-driven-animations-cheaper-than-javascript-ones)
- [70: How do View Transitions work at a high level?](#70-how-do-view-transitions-work-at-a-high-level)
- [71: How do you call document.startViewTransition safely?](#71-how-do-you-call-documentstartviewtransition-safely)
- [72: What makes View Transitions expensive?](#72-what-makes-view-transitions-expensive)
- [73: How do you keep a canvas sharp on high-DPI screens?](#73-how-do-you-keep-a-canvas-sharp-on-high-dpi-screens)
- [74: Why should you not resize a canvas on every frame?](#74-why-should-you-not-resize-a-canvas-on-every-frame)
- [75: How do you draw many sprites on canvas efficiently?](#75-how-do-you-draw-many-sprites-on-canvas-efficiently)
- [76: What is OffscreenCanvas and why use it?](#76-what-is-offscreencanvas-and-why-use-it)
- [77: Why should you reuse one WebGL context?](#77-why-should-you-reuse-one-webgl-context)
- [78: What are the main ways to reduce GPU work in WebGL?](#78-what-are-the-main-ways-to-reduce-gpu-work-in-webgl)
- [79: Why are WebGL draw calls expensive?](#79-why-are-webgl-draw-calls-expensive)
- [80: What is instanced drawing in WebGL?](#80-what-is-instanced-drawing-in-webgl)
- [81: Why is readPixels inside a render loop a problem?](#81-why-is-readpixels-inside-a-render-loop-a-problem)
- [82: What does getImageData cost on canvas?](#82-what-does-getimagedata-cost-on-canvas)
- [83: How can you sync canvas drawing with a video?](#83-how-can-you-sync-canvas-drawing-with-a-video)
- [84: How does a 120Hz display change the requirements for a canvas loop?](#84-how-does-a-120hz-display-change-the-requirements-for-a-canvas-loop)
- [85: What is the difference between INP and FID?](#85-what-is-the-difference-between-inp-and-fid)
- [86: What is the cost of setting React state on every animation frame?](#86-what-is-the-cost-of-setting-react-state-on-every-animation-frame)
- [87: How do you animate in React without re-rendering on each frame?](#87-how-do-you-animate-in-react-without-re-rendering-on-each-frame)
- [88: Why can a transform animation still jank inside a scroll container?](#88-why-can-a-transform-animation-still-jank-inside-a-scroll-container)
- [89: Why do animated elements sometimes look blurry after the animation ends?](#89-why-do-animated-elements-sometimes-look-blurry-after-the-animation-ends)
- [90: What is tile-based rendering?](#90-what-is-tile-based-rendering)
- [91: Why does a large animated element cost more than a small one?](#91-why-does-a-large-animated-element-cost-more-than-a-small-one)
- [92: How do you animate an element that must stay in the page flow without causing layout?](#92-how-do-you-animate-an-element-that-must-stay-in-the-page-flow-without-causing-layout)
- [93: What is the cost of a window resize listener in an animation?](#93-what-is-the-cost-of-a-window-resize-listener-in-an-animation)
- [94: How do you find expensive code in an animation loop?](#94-how-do-you-find-expensive-code-in-an-animation-loop)
- [95: How do you check that an animation keeps working when the device is in low power mode?](#95-how-do-you-check-that-an-animation-keeps-working-when-the-device-is-in-low-power-mode)
- [96: Why is requestAnimationFrame a poor place for heavy calculations?](#96-why-is-requestanimationframe-a-poor-place-for-heavy-calculations)
- [97: What is scheduler.yield and when should you use it?](#97-what-is-scheduleryield-and-when-should-you-use-it)
- [98: How do you measure long tasks in production?](#98-how-do-you-measure-long-tasks-in-production)
- [99: Why should animation code avoid creating new objects in every frame?](#99-why-should-animation-code-avoid-creating-new-objects-in-every-frame)
- [100: What is a good process for fixing a janky animation?](#100-what-is-a-good-process-for-fixing-a-janky-animation)

### Advanced Questions (101-150)

- [101: What reasons make Chrome create a composited layer?](#101-what-reasons-make-chrome-create-a-composited-layer)
- [102: What is layer squashing?](#102-what-is-layer-squashing)
- [103: How do the main thread and the compositor thread split the work?](#103-how-do-the-main-thread-and-the-compositor-thread-split-the-work)
- [104: Why do non-passive touch listeners cause scroll jank?](#104-why-do-non-passive-touch-listeners-cause-scroll-jank)
- [105: Why is backdrop-filter costly on scrolling pages?](#105-why-is-backdrop-filter-costly-on-scrolling-pages)
- [106: How does rasterization scale affect an animated transform?](#106-how-does-rasterization-scale-affect-an-animated-transform)
- [107: What happens when GPU memory runs out?](#107-what-happens-when-gpu-memory-runs-out)
- [108: How would you design an animation system that avoids main thread work?](#108-how-would-you-design-an-animation-system-that-avoids-main-thread-work)
- [109: What is the Long Animation Frame API?](#109-what-is-the-long-animation-frame-api)
- [110: Why do you need to test on 120Hz screens?](#110-why-do-you-need-to-test-on-120hz-screens)
- [111: How do View Transitions scale with many named elements?](#111-how-do-view-transitions-scale-with-many-named-elements)
- [112: What is a cross-document view transition?](#112-what-is-a-cross-document-view-transition)
- [113: How do scroll-driven animations run on the compositor?](#113-how-do-scroll-driven-animations-run-on-the-compositor)
- [114: What is the cost of getImageData on a GPU-backed canvas?](#114-what-is-the-cost-of-getimagedata-on-a-gpu-backed-canvas)
- [115: How does WebGPU change the cost model compared to WebGL?](#115-how-does-webgpu-change-the-cost-model-compared-to-webgl)
- [116: Why do GPU sync points hurt animation?](#116-why-do-gpu-sync-points-hurt-animation)
- [117: How do you schedule animation updates after a network request?](#117-how-do-you-schedule-animation-updates-after-a-network-request)
- [118: How do you handle many concurrent Web Animations API animations?](#118-how-do-you-handle-many-concurrent-web-animations-api-animations)
- [119: What is the cost of creating a new Animation object for each frame?](#119-what-is-the-cost-of-creating-a-new-animation-object-for-each-frame)
- [120: When is a JavaScript spring loop better than a CSS transition?](#120-when-is-a-javascript-spring-loop-better-than-a-css-transition)
- [121: How does the linear() easing function help performance?](#121-how-does-the-linear-easing-function-help-performance)
- [122: How do you decode image frames ahead of time for a canvas animation?](#122-how-do-you-decode-image-frames-ahead-of-time-for-a-canvas-animation)
- [123: Why is a long-running script inside a Web Worker still a concern for animation?](#123-why-is-a-long-running-script-inside-a-web-worker-still-a-concern-for-animation)
- [124: How does the will-change property interact with stacking contexts?](#124-how-does-the-will-change-property-interact-with-stacking-contexts)
- [125: How do you animate a list when items are added or removed?](#125-how-do-you-animate-a-list-when-items-are-added-or-removed)
- [126: How do you animate a large SVG without repainting it all?](#126-how-do-you-animate-a-large-svg-without-repainting-it-all)
- [127: How do Lottie animations affect performance?](#127-how-do-lottie-animations-affect-performance)
- [128: How do you know where GPU time goes in Chrome?](#128-how-do-you-know-where-gpu-time-goes-in-chrome)
- [129: How do you stop a small widget from repainting the whole page?](#129-how-do-you-stop-a-small-widget-from-repainting-the-whole-page)
- [130: Why can an animation drop to a lower frame rate on a phone?](#130-why-can-an-animation-drop-to-a-lower-frame-rate-on-a-phone)
- [131: What is the battery cost of a requestAnimationFrame loop?](#131-what-is-the-battery-cost-of-a-requestanimationframe-loop)
- [132: How do you test animation performance in automated tests?](#132-how-do-you-test-animation-performance-in-automated-tests)
- [133: Why do transform animations not count toward Cumulative Layout Shift?](#133-why-do-transform-animations-not-count-toward-cumulative-layout-shift)
- [134: How does content-visibility affect running animations?](#134-how-does-content-visibility-affect-running-animations)
- [135: Why does a compositor animation fall back to the main thread?](#135-why-does-a-compositor-animation-fall-back-to-the-main-thread)
- [136: How do you animate a 3D card flip smoothly?](#136-how-do-you-animate-a-3d-card-flip-smoothly)
- [137: Why is cloning Animation objects in a loop a bad pattern?](#137-why-is-cloning-animation-objects-in-a-loop-a-bad-pattern)
- [138: How do you handle a long list of animated items with virtualization?](#138-how-do-you-handle-a-long-list-of-animated-items-with-virtualization)
- [139: How do you animate a chart with thousands of points?](#139-how-do-you-animate-a-chart-with-thousands-of-points)
- [140: Why is a fixed frame time in a physics simulation a risk?](#140-why-is-a-fixed-frame-time-in-a-physics-simulation-a-risk)
- [141: How do you keep a canvas game smooth on low-end Android phones?](#141-how-do-you-keep-a-canvas-game-smooth-on-low-end-android-phones)
- [142: How do you choose between CSS, Web Animations API and canvas for an animation?](#142-how-do-you-choose-between-css-web-animations-api-and-canvas-for-an-animation)
- [143: What is the performance impact of a page-level animation that changes a CSS custom property?](#143-what-is-the-performance-impact-of-a-page-level-animation-that-changes-a-css-custom-property)
- [144: How do you animate in a page with many iframes or embedded widgets?](#144-how-do-you-animate-in-a-page-with-many-iframes-or-embedded-widgets)
- [145: What should you check when an animation looks fine locally but slow in production?](#145-what-should-you-check-when-an-animation-looks-fine-locally-but-slow-in-production)
- [146: How do you tell whether jank comes from JavaScript, style, layout or paint?](#146-how-do-you-tell-whether-jank-comes-from-javascript-style-layout-or-paint)
- [147: Scenario: a dashboard with 200 animated charts janks when the user scrolls. How do you approach it?](#147-scenario-a-dashboard-with-200-animated-charts-janks-when-the-user-scrolls-how-do-you-approach-it)
- [148: Scenario: a marketing page with parallax effects stutters on mobile. What do you do?](#148-scenario-a-marketing-page-with-parallax-effects-stutters-on-mobile-what-do-you-do)
- [149: Scenario: a single page app animates route changes but the app feels slow during the transition. What do you check?](#149-scenario-a-single-page-app-animates-route-changes-but-the-app-feels-slow-during-the-transition-what-do-you-check)
- [150: Scenario: a game-like canvas drops below 60fps on a low-end Android phone. How do you plan the fix?](#150-scenario-a-game-like-canvas-drops-below-60fps-on-a-low-end-android-phone-how-do-you-plan-the-fix)

---

# Easy Questions (1-50)

## 1: What is the browser rendering pipeline?

The browser turns HTML, CSS and JavaScript into pixels in steps. It runs JavaScript, works out the style of each element, computes layout (size and position), paints the pixels, and then composites the painted layers into the final frame. Each step costs time, so animations that skip the expensive steps run more smoothly.

## 2: What is a frame in animation?

A frame is one picture the browser draws to the screen. To look smooth, the browser must produce a new frame each time the display refreshes, usually 60 times per second. Each frame is a snapshot of the animation at that moment.

## 3: How much time does the browser have to draw one frame?

At 60 frames per second, the budget is about 16.7 ms per frame. At 120 frames per second, which many phones and laptops support, the budget is about 8.3 ms. JavaScript, style, layout, paint and compositing all share that budget, so each frame must do very little work.

## 4: What is layout and why is it expensive?

Layout works out the size and position of elements. A change to one element can move its neighbors, its children or the whole page, so the browser may recalculate a large part of the page. Animating width, height, margin, top or left usually triggers layout on every frame.

## 5: What is paint?

Paint fills in the pixels of each element: colors, text, borders, shadows and images. Large areas and heavy effects, such as big shadows or blur, take longer to paint. A change that only needs a repaint, like a new background color, still costs paint time even when nothing moves.

## 6: What is compositing?

Compositing joins the painted layers in the right order and sends them to the screen. The compositor can move, scale or fade a layer that is already painted, without painting it again. This is why transform and opacity animations are cheap once an element has its own layer.

## 7: Which CSS properties can animate without layout or paint?

The main ones are transform and opacity. When an element is composited, the browser can change these values on the compositor, often on a separate thread, without running layout or paint. Other properties, such as filter, may skip layout but still need paint.

```css
.card {
  transition:
    transform 300ms ease-out,
    opacity 300ms ease-out;
}

.card.is-open {
  transform: translateX(200px);
  opacity: 1;
}
```

## 8: Why is animating left and top slower than animating transform?

Changing left or top moves the element through layout, so the browser must recalculate positions on every frame. A transform moves the painted result after layout, so the layout tree stays the same. Use transform for movement.

```js
// Slower: changes layout on every frame
box.style.left = `${x}px`;

// Faster: moves the element without running layout
box.style.transform = `translate(${x}px, 0)`;
```

## 9: What is a composited layer?

A composited layer is a part of the page that the browser paints into its own surface. The compositor can move, scale, rotate or fade that surface without repainting it. Browsers create layers for elements with 3D transforms, will-change, video, canvas, running transform or opacity animations, and some overlapping elements. Layers use memory, so more layers is not always faster.

## 10: What is jank?

Jank is the visible stutter that appears when frames arrive late or get skipped. The animation looks like it hitches or freezes for a moment. Common causes are long JavaScript tasks, layout or paint on every frame, and large images that decode at the wrong time.

## 11: How can you check whether an animation is smooth?

Open Chrome DevTools, go to the Performance panel, record while the animation runs, and check the frames and the main thread. Long blocks of scripting show where time goes, and frames marked as dropped show jank. The Rendering tab has a frame rate meter and a Paint flashing option that highlights areas being repainted.

## 12: What is requestAnimationFrame and why use it instead of setInterval?

requestAnimationFrame(callback) runs your callback just before the browser paints the next frame. It lines up your code with the display refresh, so updates do not run late or twice in one frame. setInterval runs on a fixed timer that does not match the screen, so it can cause uneven motion and wasted work.

## 13: How do you write a frame rate independent animation loop?

Use the timestamp the browser passes to the callback, not a count of frames. Work out how much time passed since the last frame, then move the element by speed multiplied by that time. This keeps the motion the same speed on 60Hz and 120Hz screens.

```js
const box = document.querySelector("#box");
const speed = 300; // pixels per second
let x = 0;
let lastTime = null;

function step(now) {
  if (lastTime !== null) {
    const seconds = (now - lastTime) / 1000;
    x += speed * seconds;
  }
  lastTime = now;

  box.style.transform = `translate(${x}px, 0)`;

  if (x < 600) {
    requestAnimationFrame(step);
  }
}

requestAnimationFrame(step);
```

## 14: Does requestAnimationFrame run in background tabs?

No. Browsers pause requestAnimationFrame callbacks when the tab is hidden, so the work stops and does not drain the battery. When the tab is visible again, the loop continues. Do not rely on background work in a rAF loop, because it will not run.

## 15: How do you stop a requestAnimationFrame loop?

Keep the id that requestAnimationFrame returns and pass it to cancelAnimationFrame. Stopping an animation that nobody can see saves CPU time and battery.

```js
let frameId = null;

function tick(now) {
  // update and draw here
  frameId = requestAnimationFrame(tick);
}

function start() {
  frameId = requestAnimationFrame(tick);
}

function stop() {
  cancelAnimationFrame(frameId);
}
```

## 16: What is the difference between CSS transitions and CSS animations?

A transition runs between two states when a property changes, such as on hover or when a class is toggled. A CSS animation uses @keyframes, can run on its own, can loop, and can have many steps. When both animate transform or opacity, they cost about the same, so choose based on what triggers the motion.

## 17: What does will-change do?

will-change tells the browser that an element will change a property soon, so the browser can prepare ahead of time, often by creating a layer. It is a hint, not a command. Use it on elements that really animate, and remove it when the animation ends.

```css
.menu.is-animating {
  will-change: transform;
}
```

## 18: Should you add will-change to every animated element?

No. Each element with will-change may get its own layer, which uses memory. A page with hundreds of layers can slow down compositing and use a lot of GPU memory on phones. Add it to a few elements that will really animate, or add it just before an animation and remove it after.

## 19: Why is transform scale cheaper than animating width and height?

Scale changes how an already painted layer is drawn, so the browser can reuse the painted image. Width and height change the size of the box, so layout runs on every frame. Scaling a layer that is not re-rasterized can look blurry at large sizes, so check the visual result.

## 20: Why does a repaint cost time when nothing moves?

A repaint happens when visual details change, such as color, shadow, border or background, even if the box does not move. The browser repaints the changed area, and large or complex areas take longer. Animating box-shadow, background-color or border-radius on big elements is a common cause of paint cost.

## 21: What does the prefers-reduced-motion media query do?

It lets CSS detect when the user has asked their system to reduce motion. You can keep essential state changes but turn off large motion, parallax and looping effects for those users. Fewer animations also means less work for the browser.

```css
@media (prefers-reduced-motion: reduce) {
  .hero-image {
    animation: none;
    transition: none;
  }
}
```

## 22: What counts as a long task?

A long task is any task on the main thread that runs for more than 50 ms. While it runs, the browser cannot handle input or draw frames, so animations stutter. Breaking big jobs into small pieces keeps the page responsive.

## 23: Why does blocking the main thread cause jank?

The main thread runs JavaScript, style and layout, and it also drives most animation updates written in JavaScript. If a script runs for 100 ms, no frame can be drawn in that time, so the animation freezes. Transform and opacity animations that run on the compositor can keep moving even when the main thread is busy.

## 24: What is the difference between CSS animations and JavaScript animations for performance?

CSS animations and Web Animations API animations of transform and opacity can run on the compositor. JavaScript animations that set styles each frame run on the main thread, so they can stutter when other scripts run. JavaScript is still useful for logic, but for simple motion, let the browser run the animation.

## 25: What role does the GPU play in animation?

The GPU draws composited layers and applies transforms and opacity quickly. Browsers also use it for video decoding and for WebGL. Large or many layers use GPU memory, which can hurt on low-end devices, so the GPU is not free.

## 26: Why is animating box-shadow expensive?

A box-shadow change is a paint change, so the browser redraws the shadow on each frame. The cost grows with the size of the element and the blur radius. A common fix is to put the shadow on a pseudo-element and animate only its opacity, which is a compositor-friendly change.

```css
.button::after {
  content: "";
  position: absolute;
  inset: 0;
  box-shadow: 0 8px 24px rgb(0 0 0 / 0.2);
  opacity: 0;
  transition: opacity 200ms ease-out;
  z-index: -1;
}

.button:hover::after {
  opacity: 1;
}
```

## 27: Why can filter blur animations hurt performance?

Blur must read the pixels under the element and process them on every frame. On large elements, and especially on mobile GPUs, this can cost much more than a transform. Keep the blurred area small, or animate it only for a short time.

## 28: Why can a large image cause a hitch during an animation?

The browser decodes compressed image data into pixels, and a large photo can take several milliseconds to decode. If decoding happens during an animation frame, the frame runs late. Decode the image before you start the animation.

```js
const img = new Image();
img.src = "/images/hero.jpg";

await img.decode();

hero.append(img);
startIntroAnimation();
```

## 29: How do the loading and decoding attributes help animation?

loading="lazy" delays loading images that are far from the viewport, so they do not compete with the animation. decoding="async" lets the browser decode the image off the critical path where possible. Use them together with decode() for images that appear during motion.

```html
<img
  src="/images/gallery-1.jpg"
  loading="lazy"
  decoding="async"
  alt="Gallery photo"
  width="800"
  height="600"
/>
```

## 30: Why should you pause animations that are off screen?

An animation that nobody can see still costs CPU or GPU time if it keeps running. An IntersectionObserver can tell you when an element leaves the viewport, so you can pause its animation. This saves work and battery on long pages.

```js
const observer = new IntersectionObserver((entries) => {
  for (const entry of entries) {
    entry.target.classList.toggle("is-paused", !entry.isIntersecting);
  }
});

document.querySelectorAll(".spinner").forEach((el) => observer.observe(el));
```

```css
.spinner.is-paused {
  animation-play-state: paused;
}
```

## 31: What is the cost of an infinite CSS animation?

An infinite animation wakes the browser every frame for as long as the page is open. If it animates paint-heavy properties, it repaints the same area over and over. Keep infinite loops small, use transform and opacity, and stop them when the element is hidden or the user does not need them.

## 32: Why should scroll listeners be passive?

By default, the browser waits for a touch or wheel listener to finish before it scrolls, in case the listener calls preventDefault. Marking the listener as passive tells the browser that it will not cancel the scroll, so scrolling can start right away.

```js
window.addEventListener(
  "scroll",
  () => {
    updateHeader(window.scrollY);
  },
  { passive: true },
);
```

## 33: Why is scroll-driven JavaScript animation often janky?

A scroll handler runs on the main thread for every scroll event, and it often writes styles that cause layout or paint. On a slow phone, the handler can finish after the frame is due, which causes stutter. Use IntersectionObserver for visibility checks, or CSS scroll-driven animations where they fit.

## 34: What is the cost of having hundreds of DOM elements in one animation?

Each element needs style calculation, and moving elements may need layout and paint. A large number of elements means more work each frame, even if only a few move. Reduce the number of animated elements, animate a group with one transform, or move many small objects to canvas.

## 35: When should you use canvas instead of DOM elements for animation?

Canvas is a good choice when you draw many small moving objects, such as particles, sprites or charts with thousands of points. It draws pixels directly, so it avoids creating and styling a DOM node per object. For a few large elements with CSS effects, the DOM is usually simpler and fast enough.

## 36: What is a sprite sheet and why is it useful for animation?

A sprite sheet is one image that holds many frames of an animation, such as a character walking. Using one image means fewer network requests and fewer image decodes than one file per frame. You draw one part of the image at a time, either with CSS background-position or with the canvas drawImage method.

## 37: What does the display refresh rate mean for your code?

The refresh rate is how often the screen can show a new image, such as 60Hz or 120Hz. requestAnimationFrame runs at the display rate, so the same code runs more often on a 120Hz screen. Do not hardcode 16 ms as the frame time, and always use the timestamp for movement.

## 38: What is a dropped frame?

A dropped frame is a frame that the browser could not finish before the screen needed it. The screen then shows the previous frame again, which looks like a stutter. Dropped frames are the most common symptom of jank.

## 39: What does transform translateZ(0) do, and is it still used?

translateZ(0) is an old trick that forces the browser to create a composited layer. It can make transform animations smoother, but it also costs memory and is often unnecessary. Modern code uses will-change or simply animates transform, and browsers create the layer when they need it.

## 40: Why is transition: all a performance problem?

transition: all tells the browser to animate every property that changes, including layout properties such as width, padding and margin. A small class change can then trigger layout and paint transitions that you did not plan. Name the properties you want, such as transform and opacity.

```css
/* Risky: every change animates, including layout */
.panel {
  transition: all 300ms ease;
}

/* Better: only compositor-friendly properties */
.panel {
  transition:
    transform 300ms ease,
    opacity 300ms ease;
}
```

## 41: What does content-visibility do?

content-visibility: auto tells the browser to skip rendering of an element while it is off screen. This saves style, layout and paint time for long pages and lists. You should set contain-intrinsic-size so the scroll bar stays stable while the content is skipped.

```css
.article-section {
  content-visibility: auto;
  contain-intrinsic-size: auto 600px;
}
```

## 42: What does contain: paint do?

contain: paint tells the browser that nothing inside the element will paint outside its box. The browser can then limit repaints to that element and its contents. Use it on widgets that animate in place, such as a card with a loading spinner.

## 43: What does a layout shift have to do with animation?

A layout shift happens when visible content moves in a way the user did not start. Animating top, margin or height can cause layout shifts, which hurts the Cumulative Layout Shift score. Transform animations do not count toward that score, so they are a safer way to move content.

## 44: Why should you use element.animate instead of a setTimeout loop?

element.animate runs the animation on the browser's own timeline, which is aligned with frames and can run on the compositor for transform and opacity. A setTimeout loop runs JavaScript on the main thread at fixed times, so it can drift and stutter. The Web Animations API also gives you play, pause and cancel controls without a loop.

## 45: How do you start an animation with the Web Animations API?

Call animate on an element with a list of keyframes and an options object. The method returns an Animation object that you can control. Animate transform and opacity to keep the work cheap.

```js
const card = document.querySelector(".card");

const animation = card.animate(
  [
    { transform: "translateY(20px)", opacity: 0 },
    { transform: "translateY(0)", opacity: 1 },
  ],
  { duration: 300, easing: "ease-out", fill: "both" },
);
```

## 46: What does the finished promise on an Animation do?

Animation.finished is a promise that resolves when the animation completes. It is useful for running code after an animation, such as removing an element or starting the next step. If the animation is cancelled, the promise rejects, so handle that case.

```js
const animation = card.animate([{ opacity: 1 }, { opacity: 0 }], {
  duration: 200,
  fill: "forwards",
});

try {
  await animation.finished;
  card.remove();
} catch {
  // the animation was cancelled
}
```

## 47: What is the Layers panel in Chrome DevTools used for?

The Layers panel shows the composited layers the browser has created for the page and why each one exists. You can see how much memory the layers use and spot layers you did not expect. It helps find cases where too many layers slow the page down.

## 48: Why does removing an animation listener on unmount matter?

If a component is removed but its animation loop or listener keeps running, the work continues and the memory stays in use. In single page apps this shows up as slow pages after many route changes. Cancel the frame loop and remove listeners when the component is removed.

```js
function mountSpinner(el) {
  let frameId = requestAnimationFrame(spin);

  function spin() {
    el.style.transform = `rotate(${performance.now() / 5}deg)`;
    frameId = requestAnimationFrame(spin);
  }

  return function unmount() {
    cancelAnimationFrame(frameId);
  };
}
```

## 49: What does contain: layout do?

contain: layout tells the browser that the layout of the element's children does not affect anything outside it. When something inside changes size, the browser only relayouts that element's subtree. This limits the cost of animated widgets in a large page.

## 50: Why should animated values be stored in one place instead of read from the DOM each frame?

Reading values from the DOM, such as offsetWidth or getComputedStyle, can force the browser to finish layout right away. If you do this on every frame, the work adds up. Keep the animation state in plain JavaScript variables and write it to the DOM once per frame.

# Moderate Questions (51-100)

## 51: What is forced synchronous layout?

Normally the browser batches style and layout work and runs it once per frame. If your code changes a style and then reads a layout value, such as offsetHeight or getBoundingClientRect, the browser must finish the layout right then. This is called forced synchronous layout, and it can happen many times in one frame.

## 52: What is layout thrashing and how do you avoid it?

Layout thrashing is a loop where code writes a style, reads a layout value, writes again, and reads again. Each read forces a new layout. Avoid it by reading all the values first, then writing all the changes together.

```js
// Thrashing: layout runs once per loop iteration
for (const item of items) {
  const height = item.offsetHeight;
  item.style.width = `${height * 2}px`;
}

// Better: read everything first, then write
const heights = items.map((item) => item.offsetHeight);
items.forEach((item, i) => {
  item.style.width = `${heights[i] * 2}px`;
});
```

## 53: Why is getBoundingClientRect costly inside an animation loop?

getBoundingClientRect returns the element's position and size, so the browser must have up-to-date layout first. If the loop changed a style earlier in the same frame, the browser must recalculate layout before it can answer. Measure once at the start or when the layout changes, and store the result.

## 54: How does will-change affect memory use?

Each element with will-change: transform or will-change: opacity may become its own layer. A layer keeps a copy of its pixels in memory, often in GPU memory. A page with many of these layers can hit memory limits on phones, which makes the browser drop layers and repaint, so the page gets slower.

## 55: Can a transform animation still cause a repaint?

Yes. If the browser does not composite the element, a transform change can require repainting the element on each frame. Some cases also re-rasterize the element when its scale changes, which costs paint time. Check the Paint flashing option and the Layers panel to see what is happening.

## 56: How do overlapping elements affect compositing?

When an element that is already composited overlaps elements that are not, the browser may promote those elements too, so that the drawing order stays correct. This is called an overlap compositing reason. One animated element can therefore cause many nearby elements to get layers, which increases memory use.

## 57: What is layer explosion and how do you find it?

Layer explosion is when a page ends up with far more composited layers than it needs. It usually happens when many elements have will-change, 3D transforms or overlap an animated element. Open the Layers panel in Chrome DevTools to see the layer count, the memory used and the reason for each layer.

## 58: How do you stagger a group of animations efficiently?

Set a custom property with the index on each element, then use it in a calc() expression for animation-delay. This keeps the timing in CSS, so the browser runs the animations without JavaScript for each frame. Only animate transform and opacity so the stagger stays cheap.

```css
.list-item {
  opacity: 0;
  animation: fade-in 300ms ease-out forwards;
  animation-delay: calc(var(--i) * 60ms);
}

@keyframes fade-in {
  to {
    opacity: 1;
  }
}
```

```js
document.querySelectorAll(".list-item").forEach((el, i) => {
  el.style.setProperty("--i", i);
});
```

## 59: How do you animate a card in with the Web Animations API?

Use element.animate with keyframes that change only transform and opacity. Pick a short duration and an easing that feels natural. Wait for the finished promise if you need to run code after the motion ends.

```js
const card = document.querySelector(".card");

await card.animate(
  [
    { transform: "translateY(16px) scale(0.98)", opacity: 0 },
    { transform: "translateY(0) scale(1)", opacity: 1 },
  ],
  { duration: 240, easing: "cubic-bezier(0.2, 0.8, 0.2, 1)", fill: "both" },
).finished;
```

## 60: How do you control a running Animation object?

An Animation object has play(), pause(), reverse(), cancel() and finish(). You can change playbackRate to speed it up or slow it down, and set currentTime to jump to a point. Reusing one Animation object is cheaper than creating a new one each time the user interacts.

```js
const anim = card.animate([{ opacity: 0 }, { opacity: 1 }], {
  duration: 300,
  fill: "both",
});

anim.pause();
anim.currentTime = 150;
anim.playbackRate = 2;
anim.play();
```

## 61: How do you wait for several animations to end?

Use element.getAnimations() to get the animations running on an element, then wait for all their finished promises. Promise.all lets you run code once the last one ends. Note that getAnimations is also available on the document to get every running animation.

```js
const animations = panel.getAnimations({ subtree: true });

await Promise.all(animations.map((animation) => animation.finished));
panel.classList.add("is-ready");
```

## 62: What does Animation.commitStyles do?

commitStyles writes the current animated values into the element's inline style. You can then cancel the animation, which removes its work from the browser, and the element keeps its final look. Use it for effects that end in a fixed state, such as a highlight that stays.

```js
const anim = badge.animate(
  [{ transform: "scale(1)" }, { transform: "scale(1.2)" }],
  { duration: 200, fill: "forwards" },
);

await anim.finished;
anim.commitStyles();
anim.cancel();
```

## 63: What is the difference between cancel and finish on an Animation?

cancel removes the animation's effect, so the element goes back to its normal styles, unless the styles were committed. finish jumps the animation to its end state immediately and keeps that state if the fill mode holds it. Both free up work, but they give different final looks.

## 64: How do you animate an element's height smoothly?

Animating height runs layout on each frame, so the cost depends on how much of the page the change affects. Measure the target height once with scrollHeight, animate to it, and set the final height when done. Put the content in a container with contain: layout, so the layout work stays local.

## 65: What does contain: layout change about layout work?

contain: layout means that layout inside the element is independent of the rest of the page. The browser does not need to check the outside when the inside changes. This keeps the cost of a changing widget small even when the page is large.

## 66: How does content-visibility: auto help long lists?

It tells the browser to skip layout and paint for items that are off screen. A list of 5,000 rows then only renders the rows the user can see, plus a few around them. You must set contain-intrinsic-size, so the scroll height stays correct while items are skipped.

## 67: How do scroll-driven animations work in CSS?

You assign an animation to a scroll timeline using animation-timeline. The animation then moves with the scroll position instead of time. Because the browser ties the animation to scrolling directly, the page does not need a scroll handler for each frame.

```css
.progress-bar {
  transform-origin: left;
  animation: grow-width linear both;
  animation-timeline: scroll(root);
}

@keyframes grow-width {
  from {
    transform: scaleX(0);
  }
  to {
    transform: scaleX(1);
  }
}
```

## 68: What is the difference between scroll() and view() timelines?

scroll() uses the scroll position of a scroll container, so the animation goes from start to end as the whole container scrolls. view() uses how much of an element is visible inside the scrollport, so an animation can run as an element enters and leaves the screen. Pick scroll() for page progress bars and view() for reveal effects.

## 69: Why are CSS scroll-driven animations cheaper than JavaScript ones?

With CSS, the browser knows the link between the scroll position and the animation, so it can update the animation without running JavaScript on every scroll event. When the animation uses transform or opacity, it can also run on the compositor. A JavaScript handler has to run on the main thread each time the user scrolls.

## 70: How do View Transitions work at a high level?

You call document.startViewTransition with a callback that changes the DOM. The browser takes a snapshot of the old page, runs the callback, takes a snapshot of the new page, and animates between the two snapshots. You can style the animation with CSS pseudo-elements.

## 71: How do you call document.startViewTransition safely?

Check that the API exists, and skip it when the user prefers reduced motion. Keep the DOM update in a plain function, so the fallback can run it directly. This avoids a broken page in browsers that do not support the API.

```js
function updateView(render) {
  const reduceMotion = window.matchMedia(
    "(prefers-reduced-motion: reduce)",
  ).matches;

  if (!document.startViewTransition || reduceMotion) {
    render();
    return;
  }

  document.startViewTransition(render);
}
```

## 72: What makes View Transitions expensive?

The browser captures snapshots of the old and new states as images, and each named element gets its own pair of snapshots. A page with hundreds of elements that have view-transition-name can make the transition slow. Name only the elements that really need to morph, like a hero image or a card.

## 73: How do you keep a canvas sharp on high-DPI screens?

Set the canvas backing store size with the device pixel ratio, and use CSS to set the displayed size. Scale the drawing context once, so your drawing code uses CSS pixels. Do this on setup and on resize, not on every frame.

```js
function fitCanvas(canvas) {
  const dpr = window.devicePixelRatio || 1;
  const rect = canvas.getBoundingClientRect();

  canvas.width = Math.round(rect.width * dpr);
  canvas.height = Math.round(rect.height * dpr);

  const ctx = canvas.getContext("2d");
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
  return ctx;
}
```

## 74: Why should you not resize a canvas on every frame?

Setting canvas.width or canvas.height reallocates the drawing buffer and clears it. Doing this 60 times per second wastes memory and CPU time. Change the size only when the container size changes, and check that the new size is different from the old one first.

## 75: How do you draw many sprites on canvas efficiently?

Pre-render sprites once to offscreen canvases or an image atlas, then draw them with drawImage. Group draws that share the same image, and avoid changing context state, such as fillStyle, for every object. Clear and draw once per frame instead of drawing each object in its own loop.

## 76: What is OffscreenCanvas and why use it?

OffscreenCanvas lets you draw on a canvas inside a Web Worker, so heavy drawing does not block the main thread. You transfer control of a canvas element to the worker with transferControlToOffscreen. The main thread then stays free for input and layout while the worker draws.

```js
// main.js
const canvas = document.querySelector("canvas");
const offscreen = canvas.transferControlToOffscreen();
const worker = new Worker("/render-worker.js");

worker.postMessage({ canvas: offscreen }, [offscreen]);
```

```js
// render-worker.js
self.onmessage = (event) => {
  const ctx = event.data.canvas.getContext("2d");

  function draw() {
    ctx.clearRect(0, 0, 800, 600);
    // draw the frame here
    setTimeout(draw, 16);
  }

  draw();
};
```

## 77: Why should you reuse one WebGL context?

Each WebGL context holds its own GPU resources, and browsers limit how many can be active at once. Creating a new context for each widget or each frame is slow and can cause the oldest context to be lost. Create one context, then reuse it for all drawing.

## 78: What are the main ways to reduce GPU work in WebGL?

Draw at a lower resolution when the detail is not needed, reduce the number of draw calls, and avoid uploading large textures every frame. Use simpler shaders for distant objects, and cull objects that are not visible. Measure before you change anything, because the bottleneck is not always the GPU.

## 79: Why are WebGL draw calls expensive?

Each draw call has CPU-side cost in the browser and the graphics driver, even if the GPU work is small. A scene with 10,000 separate draw calls can be slower than one with 100 larger ones. Batch geometry that shares the same material, or use instanced drawing.

## 80: What is instanced drawing in WebGL?

Instanced drawing draws many copies of one mesh in a single call, with a per-instance attribute such as position or color. In WebGL 2 you use drawArraysInstanced or drawElementsInstanced. It replaces thousands of draw calls with one, which cuts CPU overhead.

## 81: Why is readPixels inside a render loop a problem?

readPixels copies data from the GPU to the CPU. The CPU has to wait until the GPU finishes all pending work, which stalls the pipeline. Doing this every frame can drop the frame rate sharply. Avoid it in the loop, or read results only when you really need them.

## 82: What does getImageData cost on canvas?

getImageData also reads pixels back from the GPU when the canvas is GPU-backed, so it causes the same stall as readPixels. If you read the canvas often, create the context with willReadFrequently: true, which keeps the canvas in CPU memory. That makes reads cheaper but drawing slower, so use it only for canvases you read often.

```js
const ctx = canvas.getContext("2d", { willReadFrequently: true });
```

## 83: How can you sync canvas drawing with a video?

requestVideoFrameCallback runs your callback when the browser presents a new video frame. Drawing inside that callback keeps your canvas in step with the video, and it avoids drawing frames that never appear. Check browser support on MDN before you rely on it, since older browsers may not have it.

```js
const video = document.querySelector("video");
const canvas = document.querySelector("canvas");
const ctx = canvas.getContext("2d");

function drawVideoFrame(now, metadata) {
  ctx.drawImage(video, 0, 0, canvas.width, canvas.height);
  video.requestVideoFrameCallback(drawVideoFrame);
}

video.requestVideoFrameCallback(drawVideoFrame);
```

## 84: How does a 120Hz display change the requirements for a canvas loop?

On a 120Hz display, the loop has half the time per frame, about 8.3 ms. Work that fits in 16 ms can now drop frames. Keep per-frame work small, and skip drawing when nothing has changed.

## 85: What is the difference between INP and FID?

First Input Delay (FID) measured the delay before the first input was handled. Interaction to Next Paint (INP) replaced it in March 2024, and it measures the time from input to the next painted frame across the whole visit. Long main thread work during an animation can make INP worse, so keep animation work light during user input.

## 86: What is the cost of setting React state on every animation frame?

Each state update re-renders the component and possibly its children. Doing that 60 times per second costs a lot of JavaScript and can cause layout and paint. Keep frame-by-frame values in a ref or write styles directly to the DOM, and use state only for changes the UI must render.

## 87: How do you animate in React without re-rendering on each frame?

Store the element in a ref, run a requestAnimationFrame loop in an effect, and update the style property directly. Clean up the loop in the effect's return function. This keeps React out of the frame path while still letting it manage the component's mount and unmount.

```js
import { useEffect, useRef } from "react";

export function Spinner() {
  const ref = useRef(null);

  useEffect(() => {
    let frameId;

    function spin(now) {
      ref.current.style.transform = `rotate(${now / 5}deg)`;
      frameId = requestAnimationFrame(spin);
    }

    frameId = requestAnimationFrame(spin);
    return () => cancelAnimationFrame(frameId);
  }, []);

  return <div ref={ref} className="spinner" />;
}
```

## 88: Why can a transform animation still jank inside a scroll container?

The scroll container may need to repaint or re-rasterize its contents while it scrolls, and a transform on a child can add to that work. If the child is not composited, the browser may repaint it during the scroll. Give the animated element its own layer with will-change when it really animates, and check the Layers panel.

## 89: Why do animated elements sometimes look blurry after the animation ends?

When an element is scaled during an animation, the browser may keep a low-resolution raster to stay fast. When the animation ends, the browser usually re-rasterizes at the final size, but while a layer is kept with will-change, the image can stay soft. Remove will-change after the animation so the browser can re-render the layer sharply.

## 90: What is tile-based rendering?

The browser splits large layers into tiles, usually a few hundred pixels square, and rasterizes only the tiles that are visible or near the viewport. This keeps large pages fast. Scrolling and animation then depend on which tiles need new raster work, so large animated layers can still cost time.

## 91: Why does a large animated element cost more than a small one?

A large layer needs more memory and more raster work when it changes. Even for transform changes, the browser may need to re-rasterize larger tiles when the scale or contents change. Keep animated elements as small as the design allows.

## 92: How do you animate an element that must stay in the page flow without causing layout?

Keep the element in place for layout, and animate a transform to move its visual position. The layout box stays the same, so neighbors do not move, and the animation runs on the compositor. This is a common way to do slide and fade effects inside a list.

## 93: What is the cost of a window resize listener in an animation?

A resize event can fire many times during a drag. If the handler reads and writes layout, each event causes forced layout. Use ResizeObserver for element size changes, and process it once per frame, or debounce the work.

```js
const observer = new ResizeObserver((entries) => {
  const { width, height } = entries[0].contentRect;
  canvas.width = Math.round(width * devicePixelRatio);
  canvas.height = Math.round(height * devicePixelRatio);
});

observer.observe(canvas);
```

## 94: How do you find expensive code in an animation loop?

Record a profile in the Performance panel while the loop runs, then open the flame chart. Look for functions that take a large share of each frame, and for layout or style calculation labels inside the loop. Fix the largest item first, then measure again.

## 95: How do you check that an animation keeps working when the device is in low power mode?

Test on a real low-end device, since desktop Chrome with a fast GPU hides many problems. Browsers and phones often lower the frame rate or limit GPU use in low power mode. Use Chrome DevTools CPU and network throttling for a rough check, then test on hardware before release.

## 96: Why is requestAnimationFrame a poor place for heavy calculations?

A frame callback has only a few milliseconds before the browser must paint. If you do heavy math in the callback, the frame is late and the animation stutters. Move heavy work to a Web Worker, or split it into chunks that run across several frames.

## 97: What is scheduler.yield and when should you use it?

scheduler.yield returns control to the browser so input and rendering can happen, then your code continues. It is useful for splitting long jobs that run in response to a user action. It is available in Chromium-based browsers, so use setTimeout as a fallback.

```js
async function processItems(items) {
  for (const item of items) {
    handle(item);
    if (globalThis.scheduler?.yield) {
      await scheduler.yield();
    } else {
      await new Promise((resolve) => setTimeout(resolve, 0));
    }
  }
}
```

## 98: How do you measure long tasks in production?

Use a PerformanceObserver for the longtask entry type. Each entry includes the duration of a task that ran over 50 ms. Send the numbers to your analytics tool with a sample of page views, so you can see which pages and devices suffer most. This API is supported in Chromium-based browsers only.

```js
const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    reportLongTask(entry.duration, entry.startTime);
  }
});

observer.observe({ type: "longtask", buffered: true });
```

## 99: Why should animation code avoid creating new objects in every frame?

Creating objects each frame adds garbage collection work, and a collection can pause the main thread for a short time. This can show up as a single dropped frame every few seconds. Reuse arrays, vectors and objects, and update their values in place.

## 100: What is a good process for fixing a janky animation?

Start by recording a trace and confirming where the frame time goes, such as script, style, layout, paint or compositing. Change the animated properties to transform and opacity, or fix the cause of layout or paint. Then measure again on a real low-end device, and check that the change did not add layers or memory use.

# Advanced Questions (101-150)

## 101: What reasons make Chrome create a composited layer?

Chrome records a compositing reason for each layer. Common ones are a 3D transform, a running transform or opacity animation, will-change, video, canvas, an iframe, and overlap with an element that is already composited. Knowing the reason tells you whether the layer is needed or a side effect of something else on the page.

## 102: What is layer squashing?

Layer squashing is when the browser merges several overlapping elements that are not composited into one shared layer. It keeps the layer count down, but the shared layer must repaint as a whole when any of its parts change. An animation on one squashed element can cause a repaint of the other elements in the same layer.

## 103: How do the main thread and the compositor thread split the work?

The main thread runs JavaScript, style, layout and paint recording. The compositor thread takes the layers and handles scrolling and compositor-driven animations. The main thread sends a commit with the updated layer tree, so the compositor can keep moving transform and opacity while the main thread is busy.

## 104: Why do non-passive touch listeners cause scroll jank?

When a touchstart or touchmove listener is not passive, the compositor has to wait for the main thread to run the listener, because it might call preventDefault. Scrolling then depends on JavaScript speed. Passive listeners remove that wait, so the scroll can run on the compositor.

## 105: Why is backdrop-filter costly on scrolling pages?

backdrop-filter reads the content behind an element and applies a filter, such as blur, to it. When the page scrolls, the content behind the element changes, so the blur must be recomputed each frame. A large fixed header with a blur on a low-end GPU can drop frames during every scroll.

## 106: How does rasterization scale affect an animated transform?

When the browser rasterizes a layer, it draws it at a chosen scale. A transform that changes the scale can make the browser re-rasterize to keep text and edges sharp. will-change: transform keeps the raster scale fixed while the animation runs, which can cause blur, but avoids repeated raster work. The trade-off depends on the animation.

## 107: What happens when GPU memory runs out?

The browser evicts textures and layer tiles to free space. When those tiles are needed again, they must be re-uploaded or re-rasterized, which causes flicker and dropped frames. Reducing the number and size of layers is the main way to keep the page within the memory budget.

## 108: How would you design an animation system that avoids main thread work?

Use transform and opacity, and let the browser run them through CSS animations or the Web Animations API. Precompute keyframes, avoid reading layout in the loop, and use scroll-driven animations for scroll effects. Keep JavaScript for triggers and state, and measure long tasks in production to check the result.

## 109: What is the Long Animation Frame API?

The Long Animation Frame API (LoAF) reports frames that take longer than 50 ms, with details about the scripts that ran during them. It helps find which scripts and style or layout work delay frames in real user sessions. It is available in Chromium-based browsers.

```js
const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    reportSlowFrame(entry.duration, entry.scripts);
  }
});

observer.observe({ type: "long-animation-frame", buffered: true });
```

## 110: Why do you need to test on 120Hz screens?

Timing bugs can appear only at higher frame rates, such as code that assumes one callback per 16 ms or animations that finish too early when they count frames. On 120Hz screens the per-frame time is half, so work that is almost fine at 60Hz can drop frames. Test on both refresh rates when you have them.

## 111: How do View Transitions scale with many named elements?

Each element with view-transition-name becomes its own pair of snapshots and its own animation. The browser must compute a layout and an animation for each one, so the cost grows with the number of named elements. Keep names to a small set of key elements, and use a single shared transition for the rest of the page.

## 112: What is a cross-document view transition?

A cross-document view transition animates between two pages on the same origin during navigation. You enable it with the CSS @view-transition rule and navigation set to auto. Chromium supports it, so check support on MDN before you use it in a multi-page app, and keep the snapshot cost small.

```css
@view-transition {
  navigation: auto;
}
```

## 113: How do scroll-driven animations run on the compositor?

In Chromium, a scroll-linked CSS animation that animates transform or opacity can run on the compositor thread. The compositor already tracks the scroll position, so it can compute the animation's progress without waiting for the main thread. Animations that touch layout or paint still run on the main thread.

## 114: What is the cost of getImageData on a GPU-backed canvas?

The browser must flush pending drawing commands to the GPU and copy the pixels back to the CPU. The call waits for the GPU, so it stalls the frame. For canvases you read often, use willReadFrequently, or draw the data on the CPU side in the first place.

## 115: How does WebGPU change the cost model compared to WebGL?

WebGPU is designed with lower CPU overhead per draw and with explicit command buffers, so more work can be prepared ahead of time. It also gives compute shaders, which WebGL does not have. Availability depends on the browser and device, so check support and fall back to WebGL when needed.

## 116: Why do GPU sync points hurt animation?

A sync point makes the CPU wait for the GPU to finish earlier work. Readbacks, mapping buffers, and some queries create sync points. Each one can add a full GPU frame of latency, so code that does this often looks like jank even when the CPU is idle.

## 117: How do you schedule animation updates after a network request?

Keep the network result in memory, then update the animated values on the next frame. Do not start a layout-heavy animation in the same task as the response, because the browser may be busy with parsing. Split the work so the first frame after the response is small.

## 118: How do you handle many concurrent Web Animations API animations?

Each Animation object adds bookkeeping, so hundreds of them can add cost. Group them into one timeline with a shared Animation or reuse Animation objects with new keyframes when possible. Cancel finished animations and remove their references so they can be freed.

## 119: What is the cost of creating a new Animation object for each frame?

Creating an Animation object allocates memory and registers it with the timeline. Doing that for each frame adds CPU work and garbage collection. Create the animation once, then update its effect or playbackRate when the input changes.

## 120: When is a JavaScript spring loop better than a CSS transition?

A JavaScript spring loop can be interrupted smoothly, because it keeps velocity and resumes from its current state. CSS transitions restart from the start when the target changes, which can look jerky. The cost is that a JavaScript loop runs on the main thread, so keep it on transform and opacity and stop it when it settles.

## 121: How does the linear() easing function help performance?

linear() lets you define a custom curve with many points, which the browser evaluates for the animation without JavaScript. Because the curve is part of the CSS animation, it can be run by the same engine that handles transform and opacity. It is supported in current versions of Chromium, Firefox and Safari.

```css
.ball {
  animation: drop 600ms linear(0, 0.6 40%, 1 70%, 0.9 85%, 1);
}

@keyframes drop {
  from {
    transform: translateY(-120px);
  }
  to {
    transform: translateY(0);
  }
}
```

## 122: How do you decode image frames ahead of time for a canvas animation?

Use createImageBitmap to decode an image off the main thread, then draw the ImageBitmap in the loop. The bitmap is already decoded, so the first draw does not need decode work. Call close() on bitmaps you no longer need to free their memory.

```js
async function loadFrames(urls) {
  const blobs = await Promise.all(
    urls.map((url) => fetch(url).then((res) => res.blob())),
  );
  return Promise.all(blobs.map((blob) => createImageBitmap(blob)));
}
```

## 123: Why is a long-running script inside a Web Worker still a concern for animation?

Moving work to a worker frees the main thread, but results must be sent back by message, and large messages copy data. If the worker sends a full frame of pixels each time, the copy can cost more than the work saved. Use transferable objects, such as OffscreenCanvas or ArrayBuffer, to avoid copies.

## 124: How does the will-change property interact with stacking contexts?

A stacking context is created by properties such as opacity below 1, transform, filter and will-change for certain values. An element that creates a stacking context can change how the browser orders layers, which may create extra layers. Check the Layers panel after adding stacking-context properties to animated elements.

## 125: How do you animate a list when items are added or removed?

Use a View Transition or a FLIP approach, where you measure the old and new positions, then animate transform from the old position to the new one. FLIP keeps layout work to one measurement per change and runs the motion on transform. Batch the measurements before any writes, so you avoid layout thrashing.

## 126: How do you animate a large SVG without repainting it all?

Put the animated parts in their own groups and animate transform on each group, so the browser can composite them. Changing path data or attributes such as d, fill or stroke on every frame repaints the SVG. Simplify paths, reuse shapes with use, and split very large illustrations into several SVGs.

## 127: How do Lottie animations affect performance?

Lottie plays a JSON file exported from After Effects, and the player draws each frame with SVG, canvas or HTML. Large files and many shape layers cost parsing time and per-frame work. Choose the renderer based on the content, since canvas is often cheaper for many shapes, and measure on a real device.

## 128: How do you know where GPU time goes in Chrome?

Chrome has a GPU process, and tracing with the Performance panel shows GPU activity in some views. The chrome://gpu page reports which GPU features are enabled and whether hardware acceleration is active. Use both to see if a problem is in the GPU driver, the layer count or the draw work.

## 129: How do you stop a small widget from repainting the whole page?

Give the widget its own layer, and isolate it with contain: layout paint, so its changes do not affect the rest of the page. Use position: absolute or fixed where it fits the design, so the widget is not part of the normal flow. Verify with Paint flashing that only the widget area flashes.

## 130: Why can an animation drop to a lower frame rate on a phone?

Phones lower the frame rate or clock speed when they get hot, when power saving is on, or when the battery is low. The GPU or CPU may also be busy with other apps. Your animation may look fine on a laptop but drop frames on the same phone after a few minutes of use.

## 131: What is the battery cost of a requestAnimationFrame loop?

A loop wakes the CPU and GPU every frame while it runs. Even small work per frame adds up over time, and it keeps the device from sleeping. Stop loops when the animation is not visible, and prefer CSS or Web Animations API animations, which the browser can manage more efficiently.

## 132: How do you test animation performance in automated tests?

Use Playwright or a similar tool to record a trace, count long tasks, and check frame timing with performance.now in the page. Keep the test environment steady, and compare against a baseline rather than a fixed number, since machines vary. Timing tests are flaky, so set thresholds with room for noise.

## 133: Why do transform animations not count toward Cumulative Layout Shift?

The layout shift score tracks elements whose position in the layout changes, which a transform does not do. A transformed element looks like it moved, but its layout box stays put. This is why transform is a safe choice for motion that should not hurt the score.

## 134: How does content-visibility affect running animations?

Elements skipped by content-visibility are not rendered, so their animations do not run while they are skipped. When they come back on screen, the browser must lay them out again, which can cause a one-time cost. Use contain-intrinsic-size to avoid layout shifts when this happens.

## 135: Why does a compositor animation fall back to the main thread?

A transform animation can fall back when the browser cannot composite the element, for example when it uses certain filters, unsupported properties or effects that need the main thread. The fallback runs the animation in JavaScript on each frame, which is slower. Check the animation in DevTools and simplify the effect if it falls back.

## 136: How do you animate a 3D card flip smoothly?

Animate transform with rotateY on the card, and use transform-style: preserve-3d on the wrapper. Hide the back face with backface-visibility: hidden. This keeps the work on transform, so the browser can composite it, though the layer count rises while the card is 3D.

```css
.flip-card {
  perspective: 1000px;
}

.flip-card-inner {
  transition: transform 500ms ease;
  transform-style: preserve-3d;
}

.flip-card.is-flipped .flip-card-inner {
  transform: rotateY(180deg);
}

.flip-card-face {
  backface-visibility: hidden;
}
```

## 137: Why is cloning Animation objects in a loop a bad pattern?

Each clone creates a new animation with its own bookkeeping and timeline entry. Cloning in a loop leaks memory if you do not cancel the old ones, and it can cause a burst of work in one frame. Reuse one animation per element, and change the keyframes or the playbackRate instead.

## 138: How do you handle a long list of animated items with virtualization?

Render only the visible rows, and animate only those rows. When the list scrolls, recycle DOM nodes and set their transform to the new row position. Do not animate rows that are off screen, and keep the row height fixed where possible, so the browser can skip layout.

## 139: How do you animate a chart with thousands of points?

Use canvas or WebGL for the drawing, and keep the data in typed arrays. Update only the points that changed, and reduce the number of points by sampling or bucketing when the screen cannot show them all. Animate the transition between data sets with a single timeline rather than one animation per point.

## 140: Why is a fixed frame time in a physics simulation a risk?

If the simulation step assumes a fixed frame time, it runs too fast or too slow on devices with different refresh rates or when frames are late. A fixed-step loop with an accumulator keeps physics stable while the rendering varies. Keep the simulation step small and cap the number of steps per frame so it cannot spiral.

```js
const STEP = 1 / 120; // seconds per physics step
let accumulator = 0;
let lastTime = null;

function frame(now) {
  if (lastTime !== null) {
    accumulator += Math.min((now - lastTime) / 1000, 0.25);
  }
  lastTime = now;

  while (accumulator >= STEP) {
    stepPhysics(STEP);
    accumulator -= STEP;
  }

  render();
  requestAnimationFrame(frame);
}

requestAnimationFrame(frame);
```

Note that stepPhysics and render are functions defined elsewhere in the app.

## 141: How do you keep a canvas game smooth on low-end Android phones?

Lower the canvas resolution or render scale when frame time is high, and keep the number of draw calls and state changes low. Pre-render static background layers to a separate canvas, and move expensive work out of the frame loop. Measure frame time on a real device with thermal throttling in mind, since the first minute is not the whole story.

## 142: How do you choose between CSS, Web Animations API and canvas for an animation?

Use CSS for simple state-based motion, such as hover and enter effects. Use the Web Animations API when code needs to control playback, wait for the end, or mix several animations. Use canvas or WebGL for many objects, per-pixel effects or custom drawing. Pick the simplest option that meets the frame budget, and measure it.

## 143: What is the performance impact of a page-level animation that changes a CSS custom property?

Changing a custom property on the root element can affect style on every element that uses it, which can cause a large style recalculation each frame. Set the property on a small container instead, so the style work stays local. Inherited custom properties are a common hidden cost in animation loops.

```js
// Costly on large pages: style for many elements may change
document.documentElement.style.setProperty("--progress", value);

// Cheaper: only the widget's subtree is recalculated
progressWidget.style.setProperty("--progress", value);
```

## 144: How do you animate in a page with many iframes or embedded widgets?

Each iframe can have its own rendering and compositing work, so animations that cross frame boundaries can cost more. Keep animation inside one document where you can, and lazy-load iframes with loading="lazy". Avoid animating the iframe element itself with paint-heavy effects.

## 145: What should you check when an animation looks fine locally but slow in production?

Check the device and browser mix, the real network conditions, third-party scripts, and the amount of DOM on the page. Production pages often have ad scripts, analytics and large component trees that compete for the main thread. Test on the real page with real data, and record traces from actual users if you can.

## 146: How do you tell whether jank comes from JavaScript, style, layout or paint?

Record a trace in the Performance panel and read the summary for each frame. Scripting time points to JavaScript, Recalculate Style and Layout point to layout problems, and Paint points to repaint cost. Then fix the phase with the largest share, and measure again.

## 147: Scenario: a dashboard with 200 animated charts janks when the user scrolls. How do you approach it?

First record a trace to see whether the cost is in scripts, style, layout or paint. Pause or unmount charts that are off screen with IntersectionObserver, and use content-visibility for their containers. Move the chart drawing to canvas if the charts are simple, and batch data updates so they happen once per frame.

## 148: Scenario: a marketing page with parallax effects stutters on mobile. What do you do?

Move the parallax to transform on a few layers, and use CSS scroll-driven animations where the browser supports them. Remove scroll listeners that read layout values, and mark the remaining listeners as passive. Turn off the effect for users with prefers-reduced-motion, and test on a mid-range Android phone.

## 149: Scenario: a single page app animates route changes but the app feels slow during the transition. What do you check?

Check whether the route change does too much work in the same frame, such as rendering a large new tree. Use View Transitions with a small set of named elements, and split the new page render across frames if it is heavy. Keep the old page visible until the new one is ready, so the user does not see a blank frame.

## 150: Scenario: a game-like canvas drops below 60fps on a low-end Android phone. How do you plan the fix?

Start with a profile to see whether the cost is in the game logic, the draw calls, the GPU work or the garbage collection. Reduce the draw resolution, batch sprites into fewer draw calls, and pre-render static parts of the scene. Move heavy logic to a Web Worker with OffscreenCanvas if needed, and test again on the same device with the same throttling profile.
